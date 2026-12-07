---
title: "Virtual Memory, Page Faults and Huge Pages"
date: 2026-11-10T09:00:00-08:00
difficulty: "Medium. One idea, four follow-ups"
tags: ["Linux and OS", "Concepts", "Memory", "Virtual Memory", "TLB", "Huge Pages"]
summary: "Every process believes it owns a huge private stretch of memory. The kernel keeps that story true one page at a time. What a page fault is and why most are harmless, what the TLB caches, what swappiness really controls, and when huge pages help or hurt."
mermaid: true
draft: false
---

## The question

"Explain virtual memory." Then, depending on how it goes: what is a page fault, and what is the difference between a minor and a major one? What is the TLB? What does swappiness do? What are huge pages and why would you use them?

## Explain it to a ten-year-old

Every child in a school is told they have a locker row all to themselves, numbered 1 to a million. Nobody could build that many lockers. So the caretaker keeps a notebook for each child: "your locker 7 is really the school's locker 4,312". A real locker is only handed out the first time a child opens one. Until then the number is just a promise.

Looking in the notebook for every single locker is slow, so the caretaker keeps a sticky note with the last few answers. That sticky note is the TLB. And if the notebook has no entry for a locker, the caretaker stops, sorts it out, and writes one in. That pause is a page fault.

```mermaid
flowchart TB
  a[CPU uses a virtual address] --> t{In the TLB?}
  t -- hit --> m[Physical memory]
  t -- miss --> w[Walk the page tables]
  w --> v{Valid entry?}
  v -- yes --> f[Fill the TLB] --> m
  v -- no --> pf[Page fault<br/>kernel takes over]
  pf --> mi[Minor<br/>map a page already in RAM]
  pf --> ma[Major<br/>read the page from disk]
  pf --> se[Invalid address<br/>SIGSEGV]
```

## The trick

A page fault is not an error. It is how memory gets allocated at all. `malloc` hands out address space, and the first touch of each page faults and the kernel quietly backs it with real memory. A running program takes thousands of minor faults and nobody notices. The fault to worry about is the major one, because it waits for a disk.

## The steps

1. **Virtual addresses.** Each process has its own address space. The kernel and the CPU's memory management unit translate virtual addresses to physical ones in fixed-size pages, 4 KiB by default on x86-64. This buys isolation (one process cannot see another's memory), sharing (one copy of libc mapped into every process) and overcommit (promise now, pay on first use).
2. **Page tables.** The mapping is a tree, four levels deep on x86-64, five on the newest large-memory systems. Each process has its own tree. The kernel fills it in lazily. `grep VmPTE /proc/PID/status` shows how much memory one process's page tables use, and `PageTables` in `/proc/meminfo` is the total.
3. **The TLB.** Walking four levels for every memory access would be far too slow, so the CPU caches recent translations in the translation lookaside buffer. A hit costs nothing extra. A miss costs a page-table walk. The TLB is small, on the order of a thousand or two entries, so with 4 KiB pages it covers only a few megabytes at a time. A program that jumps around tens of gigabytes misses constantly.
4. **Page faults.** When the page tables have no valid entry, the CPU traps into the kernel.
   - **Minor fault.** The data is already in memory or needs no disk: the first touch of fresh anonymous memory (a zeroed page is handed out), a file page that is already in the page cache, or a copy-on-write after `fork`. Cost: microseconds or less.
   - **Major fault.** The page has to come from disk: a file page not yet cached, or a page that was swapped out. Cost: a disk read, which can be milliseconds.
   - **Invalid.** The address is not mapped at all, or the access breaks its permissions. The process gets `SIGSEGV`.
5. **See the faults.**

   ```bash
   ps -o pid,min_flt,maj_flt,rss,comm -p 2317
   pidstat -r -p 2317 1
   ```

   ```text
       PID  MINFL  MAJFL    RSS COMMAND
      2317 918234     12 812340 appd

   09:14:01   UID   PID  minflt/s  majflt/s      VSZ     RSS  %MEM  Command
   09:14:02  1001  2317    412.00      0.00  2104320  812340  2.5   appd
   09:14:03  1001  2317    398.00      0.00  2104320  812352  2.5   appd
   ```

   I read `majflt/s`. I expect it near zero on a warm service. A steady stream of major faults means the process is reading through cold file mappings or is being swapped. `perf stat -e page-faults,dTLB-load-misses -p PID` counts faults and TLB misses together.
6. **Swap and swappiness.** When free memory runs low the kernel reclaims pages. It has two sources: file-backed pages, which can be dropped or written back to their file, and anonymous pages, which can only go to swap. `vm.swappiness` sets the balance between the two. It runs from 0 to 200 on current kernels and defaults to 60. A low value prefers dropping file cache. 100 treats the two as equally costly. It is not a percentage of memory at which swapping starts, and setting it to 0 does not turn swap off. `swapoff` does that. Read it with `sysctl vm.swappiness`.
7. **Huge pages.** x86-64 also supports 2 MiB and 1 GiB pages. One TLB entry then covers 512 times, or about 262,000 times, as much memory, and the page table tree is a level or two shorter. For a process with a large heap that it touches at random, a database or an in-memory cache, this cuts TLB misses sharply.
8. **Two ways to get them.**
   - **Explicit (hugetlbfs).** Reserve a pool with `vm.nr_hugepages`. The application asks for it by name, through `mmap` with `MAP_HUGETLB` or a hugetlbfs mount. Reserved pages are taken out of general use whether used or not, and are never swapped. `grep Huge /proc/meminfo` shows `HugePages_Total`, `HugePages_Free` and `Hugepagesize`.
   - **Transparent (THP).** The kernel backs anonymous memory with 2 MiB pages by itself when it can. `cat /sys/kernel/mm/transparent_hugepage/enabled` shows `always`, `madvise` or `never`, with the active one in brackets. `AnonHugePages` in `/proc/meminfo` shows how much is in use.
9. **The cost of huge pages.** A 2 MiB page needs 2 MiB of contiguous free physical memory. On a long-running host memory is fragmented, so the kernel must compact it, and that can stall an allocation. `grep -E 'thp_fault_alloc|thp_fault_fallback|compact_stall' /proc/vmstat` shows how often huge pages were given, refused and waited for. Sparse use also wastes memory: touch one byte and 2 MiB is resident. This is why some latency-sensitive databases recommend `madvise` or `never`.

## In GPU infrastructure

Two places. First, the host side of training: data loaders and tokenisers walk very large in-memory tables, and TLB misses show up as CPU time that no profiler line explains. Huge pages are a cheap experiment there. Second, memory that is registered for direct access by a network card or a GPU has to be pinned, which means it cannot be swapped or moved. Pinned regions make fragmentation worse for everyone else on the host, and after a few weeks of uptime a request for more huge pages can fail on a machine that reports plenty of free memory. I check `/proc/buddyinfo` before I believe a "free" number.

## What I am listening for

- Faults described as normal, with minor and major told apart by whether a disk is involved.
- The TLB as a cache of translations, and why its reach matters.
- Swappiness as a balance between file and anonymous reclaim, not a threshold.
- Both kinds of huge page, and at least one cost.
- A command and a field for each claim.

{{< remember >}}
- **Memory is a promise until first touch.** The page fault keeps the promise.
- **Minor fault: no disk. Major fault: disk.** Watch `majflt/s`.
- **The TLB caches translations.** Bigger pages mean more reach per entry.
- **Swappiness balances file cache against anonymous memory.** 0 does not disable swap.
- **Huge pages need contiguous memory.** Fragmentation and compaction are the price.
{{< /remember >}}

**With AI on the table.** An assistant will draw you the four-level page walk. I ask about a real trade: transparent huge pages cut your CPU time by eight percent and your slowest requests got slower. Which counters do you read to connect those two facts, and which setting do you try first?

## Go deeper

- [Kernel docs: Transparent Hugepage Support](https://www.kernel.org/doc/html/latest/admin-guide/mm/transhuge.html). The settings, the counters and the trade-offs.
- [Kernel docs: HugeTLB Pages](https://www.kernel.org/doc/html/latest/admin-guide/mm/hugetlbpage.html). The explicit pool.
- [Kernel docs: sysctl vm](https://www.kernel.org/doc/html/latest/admin-guide/sysctl/vm.html). `swappiness`, `nr_hugepages`, `overcommit_memory` and the rest.
- [Wikipedia: Translation lookaside buffer](https://en.wikipedia.org/wiki/Translation_lookaside_buffer). Sizes, levels and miss handling.
- Related: [Allocating 1 GB Fails With 1 GB Free](/teach/linux-os/allocating-1-gb-fails-with-1-gb-free/).
