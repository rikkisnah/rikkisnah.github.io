---
title: "Read This vmstat Output"
date: 2026-11-06T09:00:00-08:00
difficulty: "Easy once you know five columns"
tags: ["Linux and OS", "Troubleshooting", "vmstat", "Performance", "Memory"]
summary: "The interviewer pastes a few lines of vmstat and asks what is wrong with the machine. Five columns answer it: r, b, si, so and wa. Three sample outputs, three different sick hosts, and the difference between paging and swapping."
mermaid: true
draft: false
---

## The question

"Here is some `vmstat 1` output from a slow host. What do you see?" Follow-ups: what do `r` and `b` mean, what are `si` and `so`, what is I/O wait, and what is the difference between paging and swapping?

## Explain it to a ten-year-old

Picture a post office. `r` is the number of people who are at a counter or queueing for one. `b` is the number of people sitting on the bench because they are waiting for a parcel to be fetched from the back room. `wa` is how much of the time the counter staff stood idle because everyone was on the bench. `si` and `so` are the staff carrying boxes to and from a shed down the road because the shop ran out of floor. A healthy post office has a short queue, an empty bench, and nobody walking to the shed.

```mermaid
flowchart LR
  v[vmstat 1] --> r["r above CPU count"]
  v --> b["b and wa high"]
  v --> s["si and so not zero"]
  r --> rc[CPU saturated<br/>next: pidstat -u, mpstat]
  b --> bc[Blocked on I/O<br/>next: iostat -xz, pidstat -d]
  s --> sc[Memory pressure<br/>next: free -h, ps by RSS]
```

## The trick

Ignore the first line. It is the average since the machine booted, and it has nothing to do with the last second. Then read five columns in this order: `r`, `b`, `si`, `so`, `wa`. Each one points at exactly one resource, so within five seconds you know which of CPU, memory or disk to chase.

## The steps

Run it as `vmstat 1` (one sample a second) or `vmstat 1 10` (ten samples and stop). The columns:

| Column | Meaning | Worry when |
|---|---|---|
| `r` | Tasks running or waiting for a CPU | Stays above the CPU count |
| `b` | Tasks blocked in uninterruptible sleep, usually I/O | Stays above zero |
| `swpd` | Swap space in use | Not a problem alone. It may be old |
| `free` | Memory nobody is using | Rarely. Low is normal |
| `buff`, `cache` | Buffers and page cache | Shrinking fast under pressure |
| `si`, `so` | Memory swapped in from disk, out to disk, per second | Either is steadily non-zero |
| `bi`, `bo` | Blocks read from, written to block devices per second | Read with `b` and `wa` |
| `in`, `cs` | Interrupts and context switches per second | A sudden jump from normal |
| `us`, `sy` | CPU time in user code, in the kernel | `sy` high means system calls or kernel work |
| `id`, `wa` | Idle, and idle while I/O is outstanding | `wa` high with `b` high |
| `st` | Time stolen by the hypervisor | More than a few percent |

1. **Host one. I read `r` first.**

   ```text
   procs -----------memory---------- ---swap-- -----io---- -system-- ------cpu-----
    r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
   31  0      0 4102340  81200 9211200    0    0     0    12 9210 4120 96  4  0  0  0
   29  0      0 4101112  81200 9211260    0    0     0     0 9188 4098 95  5  0  0  0
   ```

   I compare `r` with `nproc`. If this box has 8 CPUs, about thirty tasks want one, `id` is 0 and `us` is 96. This is CPU saturation from user code. Memory and disk are quiet. Next: `pidstat -u 1` to find the process, `mpstat -P ALL 1` to see whether all cores are busy.
2. **Host two. `r` is small, so I read `b` and `wa`.**

   ```text
    r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
    1 18      0 902340  10240 9811200    0    0  7120 46210 2210 3890  3  4 28 65  0
    0 21      0 899112  10240 9813900    0    0  6890 49400 2188 3912  2  3 29 66  0
   ```

   Twenty tasks are blocked, `wa` is 65, and `bo` is large. The CPUs are idle because the work is stuck waiting on storage. The load average on this host will be about 20 even though nothing is using the CPU. Next: `iostat -xz 1` for the device, `pidstat -d 1` for the writer.
3. **Host three. I read `si` and `so`.**

   ```text
    r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
    3  9 7340032  71200    812  88200 4210 6120  4480  6340 5120 9800  6 14 20 60  0
    2 11 7402496  69800    800  87100 3980 5870  4210  6020 5010 9650  5 15 21 59  0
   ```

   `si` and `so` are in the thousands, `free` and `cache` are tiny, `swpd` is growing. The host is short of memory and is thrashing: it writes pages to swap and reads them straight back. The high `wa` and `b` here are a symptom. The disk is busy because of memory, so fixing the disk would fix nothing. Next: `free -h`, `ps aux --sort=-rss | head`, `dmesg -T` for the OOM killer.
4. **What `wa` really is.** It is idle time during which at least one task was waiting for I/O. It is not CPU being used. A busy CPU hides it: if another process takes the CPU, that time is counted as `us` and `wa` falls, though the I/O is no faster. So low `wa` does not prove the disk is fine. `b` and `iostat` do.
5. **Paging against swapping.** Paging is the normal business of moving pages between memory and disk: reading a file into the page cache on first use, writing dirty pages back, dropping clean pages when memory is needed. It shows up in `bi` and `bo` and is healthy. Swapping, on Linux today, means moving anonymous pages (heap and stack, with no file behind them) to the swap device and back. It shows up in `si` and `so`. Historically swapping meant moving a whole process out, and the name stayed. `vmstat -s` and `/proc/vmstat` have the raw counters: `pgpgin`, `pgpgout`, `pswpin`, `pswpout`, and `pgmajfault` for page faults that needed disk.
6. **Non-zero `swpd` with `si` and `so` at zero is fine.** Pages were pushed out during some past squeeze and nobody has asked for them back. The rate matters, not the amount.

This is a reading question, so the ending is short. **Mitigation** depends on the host: stop or move the CPU hog, throttle the writer, or restart the process that ate the memory. **Root cause** needs the next command. **Durable fix:** alert on saturation (run queue per CPU, swap rate, I/O queue), since utilisation alone would have missed hosts two and three.

## How the facts change

- **"`r` is 4 on a 64-core host but the service is slow."** Not host CPU. Check one hot core with `mpstat -P ALL 1`, and a cgroup CPU quota with `nr_throttled` in `cpu.stat`.
- **"`cs` jumped from 4,000 to 400,000."** Lock contention or far too many threads. `pidstat -w 1` shows `cswch/s` (voluntary) and `nvcswch/s` (involuntary) per process.
- **"`sy` is 60 percent."** The kernel is doing the work. `strace -c -p PID` for the system calls, `perf top` for the kernel functions.
- **"`st` is 25."** A noisy neighbour or an over-sold hypervisor. Nothing inside the guest fixes it. Move the workload.

## In GPU infrastructure

Low GPU utilisation with `r` above the core count means the input pipeline is short of CPU, and the GPUs are waiting for data. High `b` and `wa` on a training node usually means the dataset is being read from a network filesystem that cannot keep up. Any `si` and `so` on a GPU node is a red flag for me, because most of these hosts should run with no swap in use and pinned memory cannot be swapped anyway. It takes five seconds to read and tells me which team to call.

## What I am listening for

- You skip the first line and say why.
- `r` compared with the CPU count, not read as an absolute.
- `b` and `wa` tied to load average with idle CPU.
- Host three read as a memory problem, not a disk problem.
- A clear line between page cache activity and swapping.

{{< remember >}}
- **Skip line one.** It is the average since boot.
- **`r` over CPU count** is CPU saturation.
- **`b` and `wa`** are tasks stuck on I/O. Load can be high with idle CPUs.
- **`si` and `so`** steadily non-zero means not enough memory.
- **Paging is normal, swapping is pressure.** `bi` and `bo` against `si` and `so`.
{{< /remember >}}

**With AI on the table.** Paste `vmstat` into an assistant and it will label the columns. So I show host three and ask the harder thing: the disk is at 100 percent, the storage team wants to replace it, and you have thirty seconds to tell them why that will not help.

## Go deeper

- [vmstat(8)](https://man7.org/linux/man-pages/man8/vmstat.8.html). Every column defined in one page.
- [Brendan Gregg: Linux Load Averages](https://www.brendangregg.com/blog/2017-08-08/linux-load-averages.html). Why blocked tasks count towards load.
- [Brendan Gregg: The USE Method](https://www.brendangregg.com/usemethod.html). Why saturation gets its own column.
- Related: [A Server Is Slow. Find Out Why](/teach/linux-os/a-server-is-slow/) and [Virtual Memory, Page Faults and Huge Pages](/teach/linux-os/virtual-memory-page-faults-and-huge-pages/).
