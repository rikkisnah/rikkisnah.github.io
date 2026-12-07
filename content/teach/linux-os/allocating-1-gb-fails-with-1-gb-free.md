---
title: "Allocating 1 GB Fails With 1 GB Free"
date: 2026-11-11T09:00:00-08:00
difficulty: "Hard. It tests whether you know what free means"
tags: ["Linux and OS", "Troubleshooting", "Memory", "Overcommit", "cgroups", "Fragmentation"]
summary: "A program asks for one gigabyte, the machine shows a gigabyte free, and the request still fails. Four walls stand between a process and physical memory: its own limits, the overcommit ledger, the cgroup, and fragmentation. How to tell which one you hit."
mermaid: true
draft: false
---

## The question

"A process tries to allocate 1 GB and fails. `free` shows more than 1 GB free. Why?" It is a puzzle with several right answers. The interviewer wants the list, and then a way to tell them apart on a live host.

## Explain it to a ten-year-old

A car park has a hundred empty spaces, and a coach still cannot park. Maybe the driver's ticket only allows ten spaces, however empty the car park is. Maybe the spaces are all reserved for people who have booked and not arrived yet, so the attendant says no. Maybe the coach is in a fenced-off section that is full, and the empty spaces are all outside the fence. Or maybe the hundred spaces are scattered about one at a time, and a coach needs twenty in a row. "Free" was true every time. It was just not the whole question.

```mermaid
flowchart TB
  a[Allocate 1 GB] --> b{Process limit<br/>ulimit -v, ulimit -l}
  b -- over --> x1[ENOMEM at once]
  b -- ok --> c{Overcommit ledger<br/>Committed_AS vs CommitLimit}
  c -- refused --> x2[ENOMEM at once]
  c -- ok --> d[Address space granted<br/>no memory used yet]
  d --> e{Touch the pages<br/>cgroup memory.max}
  e -- over --> x3[OOM kill inside the cgroup]
  e -- ok --> f{Need contiguous memory?<br/>huge pages, kernel buffers}
  f -- fragmented --> x4[Allocation fails<br/>or stalls in compaction]
  f -- no --> ok[Works]
```

## The trick

Split the request in two. Asking for memory (`malloc`, `mmap`) only reserves address space, and the kernel checks limits and its commitment ledger. Using the memory (touching each page) is when physical pages are found, and that is when cgroup limits and fragmentation bite. So first ask how it failed. Did the call return an error, or was the process killed later? That one question halves the list.

## The steps

No harm to limit yet beyond the failing job, so start by getting the exact failure.

1. **I want the real error, so I run the program under `strace -f -e trace=mmap,brk,mlock`.**

   ```text
   mmap(NULL, 1073745920, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANONYMOUS, -1, 0) = -1 ENOMEM (Cannot allocate memory)
   ```

   An `ENOMEM` on the call means a limit or the overcommit ledger said no (steps 2 and 3). If the call succeeds and the process dies later, go to step 4. A request this large goes straight to `mmap`, not the heap.
2. **I suspect a per-process limit, so I run `cat /proc/PID/limits`.**

   ```text
   Limit                     Soft Limit           Hard Limit           Units
   Max address space         4294967296           4294967296           bytes
   Max locked memory         8388608              8388608              bytes
   ```

   I read `Max address space` (`ulimit -v`). If the process already has 3.5 GB of address space mapped, counting libraries and thread stacks, another 1 GB breaks a 4 GB cap however much memory the host has. `Max locked memory` (`ulimit -l`) is the same story for `mlock` and for memory pinned for devices. I also check `vm.max_map_count`: a process that has made tens of thousands of separate mappings is refused the next one with the same `ENOMEM`.
3. **I suspect strict overcommit, so I run `sysctl vm.overcommit_memory` and read two lines of `/proc/meminfo`.**

   ```text
   vm.overcommit_memory = 2

   CommitLimit:    32823148 kB
   Committed_AS:   32411020 kB
   ```

   Mode 0 is the default heuristic: almost anything is granted, except a single request bigger than all of RAM and swap together. Mode 1 always says yes. Mode 2 is strict accounting: the total promised to all processes (`Committed_AS`) may not exceed `CommitLimit`, which is swap plus `vm.overcommit_ratio` percent of RAM (50 by default). Here only about 400 MB of promise is left, so 1 GB is refused. `free` is irrelevant in this mode. Other processes have reserved memory they are not using, and reservations are what the ledger counts.
4. **I suspect a cgroup, so I check how it died.** `dmesg -T | grep -i 'memory cgroup out of memory'`, then in the process's cgroup directory I read `memory.max`, `memory.current` and the `oom_kill` count in `memory.events`. `free` reports the whole host. The container may be allowed 2 GB of a 512 GB machine. Here `malloc` succeeds, and the kill comes when the pages are touched and the group goes over its limit.
5. **I suspect fragmentation, if the request needs contiguous physical memory.** Ordinary `malloc` does not. It is backed by 4 KiB pages from anywhere. But huge pages, some device and kernel buffers, and DMA regions do. I run `cat /proc/buddyinfo`.

   ```text
   Node 0, zone   Normal  41210  20311   8120   2204    310     42      3      0      0      0      0
   ```

   The eleven columns count free blocks of 1, 2, 4 and so on up to 1024 contiguous pages. Plenty of small blocks on the left and zeros on the right means lots of free memory in pieces too small to use. A 2 MiB huge page needs a block from the tenth column. A 1 GiB huge page almost never succeeds on a host that has been up a while. In `dmesg -T` the kernel-side form is `page allocation failure: order:N`.
6. **I suspect the wrong reading of "free".** Memory in `Shmem` (tmpfs, `/dev/shm`) is listed under cache but cannot simply be dropped. Reserved huge pages (`HugePages_Total`) are counted as used and cannot serve an ordinary allocation, and ordinary free memory cannot serve a request for huge pages from an empty pool. On a NUMA host with a strict binding (`numactl --membind`), one node can be full while another is empty: `numastat -m` shows free memory per node.
7. **Last, a 32-bit process.** It has 4 GB of address space at most, less in practice, and can fail to find a 1 GB hole in its own address space on a machine with hundreds of gigabytes of RAM.

Close in three parts. **Mitigation:** raise the limit that was hit, or for fragmentation run `echo 1 > /proc/sys/vm/compact_memory` and retry. **Root cause:** which of the four walls, and why the limit was set there. **Durable fix:** reserve huge pages at boot before memory fragments, size cgroup limits from measured peaks, and make the application report the error code and the limit it hit instead of a bare "out of memory".

## How the facts change

- **"There are no ulimits and overcommit is the default."** Then the call most likely succeeded and the failure is at touch time. Look for the cgroup OOM line, and ask whether it was really `malloc` that failed or a huge page, pinned or device allocation.
- **"It works after a reboot and fails after two weeks."** Fragmentation. Compare `/proc/buddyinfo` on a fresh host and an old one.
- **"It is `mlock` that fails."** `ulimit -l`. The default locked memory limit for an ordinary user is small. For a systemd service, set `LimitMEMLOCK=` in the unit.
- **"It fails for one user and works as root."** Per-user limits from `/etc/security/limits.conf`, or the unit's `Limit` settings. `/proc/PID/limits` of the failing process, not of your own shell.

## In GPU infrastructure

This is a weekly question on GPU nodes, in a different costume. RDMA and GPU libraries pin host memory so that devices can read it directly, and pinned memory counts against the locked memory limit, so a job fails to register memory on a host with hundreds of gigabytes free until `ulimit -l` is raised. Explicit huge pages for a fast data path must be reserved at boot, since two weeks of uptime leaves too few large free blocks. And every job runs in a cgroup, so the number that `free` prints is never the number the job is held to.

## What I am listening for

- "How did it fail?" as your first question: an error code or a kill.
- Reserve against touch. Address space against physical pages.
- Overcommit mode 2 and the `Committed_AS` against `CommitLimit` comparison.
- Knowing that ordinary allocations do not need contiguous physical memory, and what does.
- A file or command for each cause, not only the list.

{{< remember >}}
- **Four walls.** Process limits, the overcommit ledger, the cgroup, fragmentation.
- **`ENOMEM` on the call** is a limit or strict overcommit. **A kill on touch** is the cgroup.
- **`free` is host-wide.** Limits are per process and per cgroup.
- **`/proc/buddyinfo`.** Zeros on the right mean free memory in useless small pieces.
- **Reserve huge pages at boot.** Later the memory is too fragmented.
{{< /remember >}}

**With AI on the table.** An assistant lists the causes in seconds. So I give you one host and four facts, and only one cause fits all four. Then I ask you to write the one-line error message the program should have printed, so that the next engineer does not need this lesson.

## Go deeper

- [Kernel docs: Overcommit Accounting](https://www.kernel.org/doc/html/latest/mm/overcommit-accounting.html). The three modes and how the commit limit is worked out.
- [getrlimit(2)](https://man7.org/linux/man-pages/man2/getrlimit.2.html). `RLIMIT_AS`, `RLIMIT_DATA`, `RLIMIT_MEMLOCK` and which calls each one fails.
- [Kernel docs: Control Group v2](https://www.kernel.org/doc/html/latest/admin-guide/cgroup-v2.html). The memory controller and what happens at `memory.max`.
- Related: [The Machine Is Out of Memory](/teach/linux-os/the-machine-is-out-of-memory/) and [Virtual Memory, Page Faults and Huge Pages](/teach/linux-os/virtual-memory-page-faults-and-huge-pages/).
