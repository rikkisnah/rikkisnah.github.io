---
title: "The Machine Is Out of Memory"
date: 2026-11-05T09:00:00-08:00
difficulty: "Medium. Four different things are all called out of memory"
tags: ["Linux and OS", "Troubleshooting", "Memory", "OOM Killer", "cgroups"]
summary: "A process vanished, or the host is crawling. Find who is using the memory, tell a leak from a cache, read what the OOM killer wrote in the kernel log, and spot the case where the machine has plenty and the container limit is the real wall."
mermaid: true
draft: false
---

## The question

"A process is using too much memory", or "the service keeps getting killed", or "the machine is out of memory". Find the culprit, say how you would profile a leak, and explain what the OOM killer does.

## Explain it to a ten-year-old

A classroom has thirty desks. Children keep arriving and spreading their things out. At first the teacher tidies: library books that nobody is reading go back on the shelf, because they can be fetched again later. That is the page cache being dropped. When tidying is not enough, the teacher starts putting bags out in the corridor and fetching them when asked, which is slow. That is swap. When the corridor is full too, the teacher has one move left: pick the child taking up the most desks and send them home. That is the OOM killer. It is not a bug. It is the last resort that keeps the classroom open.

```mermaid
flowchart TB
  a[Allocation needs a page] --> b{Free page?}
  b -- yes --> ok[Hand it over]
  b -- no --> c[Reclaim<br/>drop clean page cache]
  c --> d{Enough?}
  d -- yes --> ok
  d -- no --> e[Swap out anonymous pages<br/>if swap exists]
  e --> f{Enough?}
  f -- yes --> ok
  f -- no --> g[OOM killer<br/>highest oom_score dies]
```

## The trick

Decide which wall was hit before you look for a culprit. There are two. The whole machine ran out, and the kernel log says `Out of memory: Killed process`. Or one cgroup hit its own limit while the host had gigabytes spare, and the log says `Memory cgroup out of memory`. The second is far more common on anything that runs containers, and `free -h` on the host will look perfectly healthy.

## The steps

Limit the harm first. If the host is thrashing, drain it. If one service is being killed in a loop, shift its traffic or, as a stopgap, restart it on a schedule you control while you find the leak.

1. **I suspect the kernel killed something, so I run `dmesg -T | grep -i -E 'out of memory|oom'`.** `journalctl -k -b` has the same lines, and `journalctl -k -b -1` has the previous boot if the host restarted.

   ```text
   [Tue Nov  3 02:14:07 2026] appd invoked oom-killer: gfp_mask=0x140cca(...), order=0, oom_score_adj=0
   [Tue Nov  3 02:14:07 2026] Out of memory: Killed process 2317 (appd) total-vm:71303168kB, anon-rss:61034496kB, file-rss:4096kB, shmem-rss:0kB, UID:1001 pgtables:120320kB oom_score_adj:0
   ```

   I read who was killed, its `anon-rss` (58 GB of private memory here), and whether the line says `Memory cgroup`. The process that invoked the killer is only the one that asked for the last page. It is not always the one to blame.
2. **I suspect the host is short right now, so I run `free -h`.** I read `available`, not `free`. A large `buff/cache` is normal and gives itself back under pressure. Low `available` plus swap `used` climbing is real pressure.
3. **I suspect swapping, so I run `vmstat 1`.** I read `si` and `so`. Zeros mean no swapping. Steady non-zero values mean the host is paying for memory with disk I/O. `cat /proc/pressure/memory` gives the same story as a percentage of time tasks were stalled.
4. **I suspect one process, so I run `ps aux --sort=-rss | head`.** I read `RSS` (resident memory, in kB). `VSZ` is address space the process has reserved and means little on its own. For one PID, `grep -E 'VmRSS|VmHWM|VmSwap' /proc/PID/status` gives the current resident size, its peak and how much is in swap.
5. **I suspect it is not a process at all.** If the top processes do not add up to the memory in use, I read `/proc/meminfo`: `Shmem` (tmpfs and shared memory, which looks like cache but cannot be dropped), `SUnreclaim` (kernel slab that cannot be freed, then `slabtop` to see which cache), `PageTables`, and `HugePages_Total`, since reserved huge pages are taken out of the pool whether or not anything uses them.
6. **I suspect a container limit, so I read the cgroup.** `cat /proc/PID/cgroup` gives the path. In that directory under `/sys/fs/cgroup`:

   ```text
   $ cat memory.max memory.current
   8589934592
   8581246976
   $ cat memory.events
   low 0
   high 0
   max 48213
   oom 12
   oom_kill 12
   ```

   `memory.current` pressed against `memory.max` and `oom_kill` above zero is the proof. `memory.stat` splits the usage into `anon`, `file` and `shmem`. For a systemd service, `systemctl show UNIT -p MemoryMax -p MemoryCurrent` reads the same limit.
7. **I suspect a leak, so I watch growth, not size.** `pidstat -r -p PID 60` prints `RSS` every minute. A leak climbs and never comes down. A cache climbs and flattens. Then I profile in the cheapest way that works: the allocator's or runtime's own heap profiler if it has one (`tracemalloc` for Python), the bcc `memleak` tool to sample outstanding allocations with stacks on a live process, or `valgrind --leak-check=full` in a test environment because it is far too slow for production.

**What the OOM killer does.** When reclaim and swap cannot find a page, the kernel scores every candidate process, mostly by how much memory it uses, adjusted by `/proc/PID/oom_score_adj`, which runs from -1000 (never kill) to 1000 (kill first). The highest `/proc/PID/oom_score` gets `SIGKILL`. No handler runs and nothing is flushed. In a cgroup OOM, only processes inside that cgroup are candidates.

Close in three parts. **Mitigation:** restart or drain, or raise the limit if the workload truly grew. **Root cause:** the leak, the unbounded cache, the tmpfs that filled, or a limit set below real need. **Durable fix:** a limit on every service so one leak kills itself and not its neighbours, `OOMScoreAdjust=` to protect what must survive, an alert on memory pressure and on `oom_kill` counts, and a growth test in the release pipeline.

## How the facts change

- **"`free` shows 40 GB available and it was still killed."** A cgroup limit, step 6. Or the allocation was on one NUMA node with a strict policy: `numastat -m` shows per-node free memory.
- **"No OOM line in the log, the process is just gone."** Then something else sent the signal. A supervisor, a deploy, a health check, or the process crashed. `journalctl -u UNIT` shows the exit status. `status=9/KILL` with no kernel OOM line means a person or a program did it.
- **"Memory is high but no process owns it."** Step 5: `Shmem`, slab, page tables, huge pages. Files in `/dev/shm` and `/run` are memory.
- **"It only happens after six days."** A slow leak. Compare `pmap -x PID` now and tomorrow to see which mapping grows, and turn on heap profiling for one instance.

## In GPU infrastructure

On a GPU node the host memory fills before the GPU memory does more often than people expect. Data loader workers each hold a copy of whatever the dataset object holds, shared memory in `/dev/shm` carries batches between processes, and pinned memory for fast copies to the device cannot be swapped. A job scheduler then puts a cgroup limit around the whole job, so the usual report is "my job died with no error". The kernel log on the node has the `Memory cgroup out of memory` line, and that is the first place I look.

## What I am listening for

- Host OOM against cgroup OOM, told apart from the log line.
- `available` over `free`, and RSS over VSZ.
- Growth over time as the test for a leak.
- Knowing the victim gets `SIGKILL` and that `oom_score_adj` steers the choice.
- Memory that belongs to no process: tmpfs, slab, huge pages.

{{< remember >}}
- **Two walls.** `Out of memory` is the host. `Memory cgroup out of memory` is the limit.
- **`dmesg -T` first.** The kernel names the victim and its `anon-rss`.
- **`available`, `si`, `so`.** Pressure is low `available` plus swap activity.
- **A leak climbs and never flattens.** Watch RSS over time, then profile.
- **Limit every service** so a leak kills itself, not its neighbours.
{{< /remember >}}

**With AI on the table.** An assistant will read an OOM report for you line by line. I ask what it cannot see: the host has 512 GB, the job was killed at 64, and the user says the code did not change. What changed, and which three files do you read to prove it?

## Go deeper

- [Kernel docs: Control Group v2, memory controller](https://www.kernel.org/doc/html/latest/admin-guide/cgroup-v2.html). `memory.max`, `memory.high`, `memory.events` and `memory.stat` defined.
- [Kernel docs: PSI, pressure stall information](https://www.kernel.org/doc/html/latest/accounting/psi.html). What `/proc/pressure/memory` measures.
- [proc(5)](https://man7.org/linux/man-pages/man5/proc.5.html). `oom_score`, `oom_score_adj`, `status` and `meminfo`.
- Related: [Allocating 1 GB Fails With 1 GB Free](/teach/linux-os/allocating-1-gb-fails-with-1-gb-free/) and [Read This vmstat Output](/teach/linux-os/read-this-vmstat-output/).
