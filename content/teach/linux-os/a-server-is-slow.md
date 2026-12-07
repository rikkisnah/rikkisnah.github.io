---
title: "A Server Is Slow. Find Out Why"
date: 2026-11-03T09:00:00-08:00
difficulty: "Medium. The commands are easy, the order is the test"
tags: ["Linux and OS", "Troubleshooting", "Performance", "USE Method"]
summary: "The most common question in the systems round. One host is slow and you have a shell. Eight commands in the first minute, the one column to read in each, and what to do when the interviewer says the thing you just checked is fine."
mermaid: true
draft: false
---

## The question

"Users say the service is slow. You have narrowed it to one server. You can log in. Find out why." The interviewer plays the machine. You name a command, they tell you what it printed, and they will change the facts at least twice.

## Explain it to a ten-year-old

A kitchen is sending food out late. There are only four reasons. The cooks are all busy (CPU). The worktop is so full that they keep putting things away and getting them out again (memory). The fridge door has a queue in front of it (disk). Or the waiters cannot get through the door (network). You do not guess. You stand in the middle, look at each of the four for five seconds, and see which one has a queue. Then you ask who is causing the queue.

```mermaid
flowchart TB
  s[Server is slow] --> l[uptime and dmesg<br/>anything obvious?]
  l --> c{CPU<br/>vmstat r, mpstat}
  c -- queue --> p[pidstat<br/>which process]
  c -- fine --> m{Memory<br/>free, vmstat si so}
  m -- fine --> d{Disk<br/>iostat, df}
  d -- fine --> n{Network<br/>sar, nstat, ss}
  m -- pressure --> p
  d -- queue --> p
  n -- fine --> h[Compare with<br/>a healthy peer]
```

## The trick

Load average is not CPU. On Linux it counts tasks that are running, tasks waiting for a CPU, and tasks blocked in uninterruptible sleep, which is nearly always disk or network filesystem I/O. So a load of 40 on an 8-core box with idle CPUs is not a contradiction. It means forty things are stuck waiting for storage. Say that sentence and you have already split the problem in two.

## The steps

Before any of this: take the host out of rotation if its neighbours can carry the traffic. Then go cheapest and widest first.

1. **I suspect nothing yet, so I run `uptime`.** I read the three load averages and compare them with the CPU count from `nproc`. I expect the 1 minute figure to be higher than the 15 minute figure if the problem is new and still growing.
2. **I suspect the kernel already knows, so I run `dmesg -T | tail -n 30`.** I look for `Out of memory: Killed process`, I/O errors, a filesystem remounted read-only, or a network link going down and up. I expect nothing, and I am glad when I am wrong.
3. **I suspect CPU or memory saturation, so I run `vmstat 1 5`.** I skip the first line, which is the average since boot.

   ```text
   procs -----------memory---------- ---swap-- -----io---- -system-- ------cpu-----
    r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
    1 14      0 812340  10240 9211200    0    0  6120 48210 2210 3890  3  4 31 62  0
    0 16      0 809112  10240 9213900    0    0  5980 51400 2188 3912  2  4 30 64  0
   ```

   I read `r` (wanting CPU), `b` (blocked on I/O), `si` and `so` (swap in and out) and `wa` (CPU idle while I/O is pending). Here `r` is tiny, `b` is 14 to 16 and `wa` is over 60. CPU is not the problem. Something is waiting on storage.
4. **I suspect one core, not all of them, so I run `mpstat -P ALL 1`.** I read `%usr`, `%sys`, `%iowait`, `%soft` and `%steal` per CPU. One core at 100 percent with the rest idle means a single-threaded process, or interrupts landing on one core. High `%steal` means the hypervisor is giving my CPU to someone else.
5. **I suspect memory, so I run `free -h`.** I read the `available` column, not `free`. Page cache makes `free` look small on a healthy host. I expect `available` to be a comfortable share of `total` and swap `used` near zero.
6. **I suspect the disk, so I run `iostat -xz 1`.**

   ```text
   Device      r/s     w/s   rkB/s    wkB/s  r_await  w_await  aqu-sz  %util
   nvme0n1    12.0   410.0   480.0  51200.0     0.40   180.20   74.10  99.80
   ```

   I read `r_await` and `w_await` (milliseconds per request, queue time included), `aqu-sz` (average queue length) and `%util`. A write wait of 180 ms on an NVMe drive with a queue of 74 is a saturated device. On devices that serve many requests in parallel, `%util` at 100 only says the device was never idle, so I trust the wait time and the queue more. In the same breath I run `df -h` and `df -i`, because a full filesystem makes everything slow and odd.
7. **I suspect a process, so I run `pidstat -d 1`.** I read `kB_wr/s` and `iodelay` to find who is writing. For CPU it is `pidstat -u 1` or `top`, sorted by `%CPU`. For memory, `ps aux --sort=-rss | head`.
8. **I suspect the network, so I run `sar -n DEV 1` and `nstat -az TcpRetransSegs`.** I read `rxkB/s` and `txkB/s` against the link speed, then the retransmit counter twice, a few seconds apart, to see whether it is climbing. `ip -s link` shows errors and drops per interface.
9. **I suspect a limit, not a shortage.** A container can be slow on an idle host. In its cgroup directory under `/sys/fs/cgroup`, I read `cpu.stat` and look at `nr_throttled` and `throttled_usec`. If they climb, the service is hitting its CPU quota.
10. **Then one process, closely.** `strace -c -p PID` for ten seconds gives a table of system calls by time. `perf top` shows which functions burn CPU. `strace` has a real cost, so I say so first.
11. **Then a healthy peer.** Same checks on a neighbour. What differs is the lead.

Close in three parts. **Mitigation:** the host is drained, or the noisy job is stopped. **Root cause:** in the sample above, a backup job writing flat out to the same disk as the service, started by a schedule change. **Durable fix:** an I/O limit on the backup's cgroup (`io.max`), a move to another device, and an alert on write latency, not on disk space alone.

## How the facts change

- **"CPU, memory and disk are all fine."** Good, that rules out the host's own resources. Next is what the service waits on. `ss -s` for socket counts, `ss -ti` for retransmits to its dependencies, and `strace -c -p PID` to see whether the time goes in `read`, `futex`, `poll` or `connect`. Slow DNS is a classic: time `getent hosts NAME`.
- **"There are no metrics."** Nothing I ran needs a dashboard. If `sysstat` history is enabled, `sar -u`, `sar -r` and `sar -d` with `-f` on yesterday's file tell me when it started.
- **"SSH hangs."** Console or out-of-band access. From outside: does it ping, does the port accept a connection? Hanging at login often means memory exhaustion, a hung network filesystem under the home directory, or no process IDs left.
- **"Now it is fifty hosts."** Stop looking at one. What do they share: a release, a kernel, a switch, a storage backend, a dependency that got slow? Mitigate by rolling back or shifting traffic, then debug one host as the sample.

## In GPU infrastructure

On a training node, "slow" is usually reported as low GPU utilisation, and the cause is often on the CPU side. The data loader cannot feed the GPUs fast enough. The same steps find it: `vmstat` shows `r` above the core count when decoding is starved of CPU, or high `wa` and `b` when the dataset is read from a slow network filesystem. I check the host this way before I look at a single GPU counter, because an idle GPU is very often a symptom.

## What I am listening for

- Load average explained correctly, with blocked I/O included.
- `available`, not `free`. And skipping the first line of `vmstat`.
- A column and an expected value for each command.
- Limits as well as shortages: cgroup throttling, steal time.
- The peer comparison, and three separate endings.

{{< remember >}}
- **Load counts I/O waiters.** High load with idle CPU means blocked on storage.
- **`vmstat 1` first.** `r` for CPU, `b` and `wa` for I/O, `si` and `so` for memory.
- **`iostat -xz 1`.** Read the wait times and `aqu-sz`, then `%util`.
- **A limit looks like a shortage.** Check `cpu.stat` `nr_throttled` and `%steal`.
- **Compare with a healthy peer** before you theorise.
{{< /remember >}}

**With AI on the table.** An assistant can explain every column of `iostat` better than most people. So I hand over real output with two things wrong at once, a throttled cgroup and a slow disk, and ask which one the users are feeling and how you would prove it.

## Go deeper

- [Brendan Gregg: Linux Load Averages](https://www.brendangregg.com/blog/2017-08-08/linux-load-averages.html). Why the number includes uninterruptible tasks, with the history.
- [Brendan Gregg: USE Method Linux checklist](https://www.brendangregg.com/USEmethod/use-linux.html). Every resource, every command.
- [vmstat(8)](https://man7.org/linux/man-pages/man8/vmstat.8.html). The columns, from the source.
- The method on its own: [How to Run a Troubleshooting Question](/teach/linux-os/how-to-run-a-troubleshooting-question/). The columns in depth: [Read This vmstat Output](/teach/linux-os/read-this-vmstat-output/).
