---
title: "Linux triage cheat sheet"
tagline: "The first sixty seconds on a sick host. One command per resource, and the one column to read in each."
icon: "🩺"
date: 2026-11-14T09:00:00-08:00
mermaid: true
weight: 2
draft: false
---

This is the page I want in your head when someone says "the server is slow" and looks at you. It is grouped by resource, because that is how you should think: for CPU, memory, disk and network, ask how busy it is, what is queueing, and whether there are errors. Every line names the command and then the column to read. Say the value you expect before you run it. The method behind the order is in [How to Run a Troubleshooting Question](/teach/linux-os/how-to-run-a-troubleshooting-question/).

## The order

```mermaid
flowchart LR
  a[Limit the harm] --> b[Logs<br/>dmesg, journalctl]
  b --> c[CPU]
  c --> d[Memory]
  d --> e[Disk]
  e --> f[Network]
  f --> g[The process]
  g --> h[A healthy peer]
```

## First look and logs

```bash
uptime                          # load average 1, 5, 15 min. Compare with nproc. Rising or falling?
dmesg -T | tail -n 30           # "Out of memory: Killed process", I/O error, link down, read-only remount
journalctl -p err -b            # errors since boot, all units
journalctl -k -b -1             # kernel log from the PREVIOUS boot, after an unexplained restart
systemctl --failed              # units in failed state
who -b; last -x reboot | head   # when it last booted, and the reboot history
```

## CPU

```bash
vmstat 1                        # skip line 1. r > CPU count = saturated. us, sy, id, wa, st
mpstat -P ALL 1                 # per core: %usr %sys %iowait %soft %steal. One hot core?
pidstat -u 1                    # per process: %usr %system %CPU. Who is using it
top                             # press 1 for per-core, H for threads. Read %CPU and S (state)
pidstat -w 1                    # cswch/s voluntary, nvcswch/s involuntary context switches
cat /sys/fs/cgroup/PATH/cpu.stat   # nr_throttled, throttled_usec climbing = hitting the CPU quota
perf top                        # which functions burn CPU, kernel and user
```

## Memory

```bash
free -h                         # read "available", not "free". Swap used
vmstat 1                        # si, so steadily non-zero = swapping = short of memory
cat /proc/pressure/memory       # some/full avg10: share of time tasks stalled on memory
ps aux --sort=-rss | head       # RSS in kB. VSZ is only address space
grep -E 'VmRSS|VmHWM|VmSwap' /proc/PID/status    # resident now, peak, swapped
grep -E 'MemAvailable|Shmem|SUnreclaim|PageTables|HugePages_Total|Committed_AS|CommitLimit' /proc/meminfo
dmesg -T | grep -i -E 'out of memory|oom'        # "Memory cgroup out of memory" = a limit, not the host
cat /sys/fs/cgroup/PATH/memory.max /sys/fs/cgroup/PATH/memory.current
cat /sys/fs/cgroup/PATH/memory.events            # oom_kill count for that group
slabtop -o | head -n 15         # kernel caches by size, when no process owns the memory
```

## Disk and filesystems

```bash
df -h                           # Use% per mount. Which filesystem is full
df -i                           # IUse%. Inodes can run out with space to spare
du -xh --max-depth=1 /var | sort -h | tail       # biggest directories, staying on one filesystem
du --inodes -x --max-depth=1 /var | sort -n | tail   # where the millions of small files are
lsof +L1                        # deleted files still held open: SIZE/OFF, PID, FD
iostat -xz 1                    # r_await, w_await (ms), aqu-sz (queue), %util
pidstat -d 1                    # kB_rd/s, kB_wr/s, iodelay per process
findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS          # is it mounted, and is it "ro"
lsblk                           # devices, sizes, mount points
```

## Network

```bash
ss -s                           # socket totals: TCP estab, closed, orphaned, timewait
ss -ltnp                        # listening TCP: Local Address:Port and users:(("name",pid=..))
ss -ti dst ADDRESS              # per connection: rtt, cwnd, retrans:now/total, bytes_retrans
nstat -az TcpRetransSegs TcpOutSegs              # run twice, read the ratio of the differences
nstat -az TcpExtListenOverflows TcpExtListenDrops   # accept queue overflowed
ip -s link show dev eth0        # RX and TX: errors, dropped, missed
ethtool eth0                    # Speed, Duplex, Link detected
ethtool -S eth0 | grep -i -E 'err|drop|crc|discard'   # NIC counters. CRC = cable or optic
sar -n DEV 1                    # rxkB/s, txkB/s against link speed
ip route get ADDRESS            # which interface and gateway a packet would use
getent hosts NAME               # resolve the way applications do, /etc/hosts included
dig NAME                        # status: NOERROR, NXDOMAIN or SERVFAIL, and the TTL
ping -M do -s 1472 ADDRESS      # path MTU test for 1500. Use 8972 for 9000
curl -sv -o /dev/null URL       # connect, TLS handshake, status code
tcpdump -ni eth0 -w /tmp/c.pcap host ADDRESS and port PORT   # same sequence number twice = retransmit
```

## One process, closely

```bash
ps -o pid,ppid,stat,lstart,cmd -p PID            # state: R running, S sleeping, D uninterruptible, Z zombie
cat /proc/PID/limits            # Max open files, Max address space, Max locked memory
ls /proc/PID/fd | wc -l         # open descriptors, against Max open files
cat /proc/PID/cgroup            # which cgroup holds it
strace -c -p PID                # Ctrl-C after 10 s. Table of syscalls by time. Slows the target
strace -f -tt -T -p PID         # live calls with timestamps and time spent in each
pmap -x PID | tail -n 1         # total mapped and resident. Run twice to see what grows
ps -eo pid,ppid,stat,comm | awk '$3 ~ /^Z/'      # zombies. PPID is the process with the bug
```

## Services

```bash
systemctl status UNIT           # Loaded, Active, Result, and status= exit code (203 EXEC, 217 USER)
journalctl -u UNIT -b --no-pager -n 50           # the unit's last lines this boot
systemctl cat UNIT              # the unit file plus drop-in overrides
systemctl list-dependencies UNIT                 # what it pulls in
systemctl show UNIT -p MemoryMax -p LimitNOFILE -p User   # the limits it really runs with
```

## History, when it is not happening now

```bash
sar -u -f /var/log/sysstat/sa07    # CPU for the 7th. Path is /var/log/sa/sa07 on some distributions
sar -r                          # memory through today. %memused, kbavail
sar -d -p                       # per-device await and %util through today
sar -n DEV                      # network through today
journalctl --since "2 hours ago" -p warning      # logs by time and priority
```

## Gotchas

- **The first line of `vmstat` and `iostat` is the average since boot.** Read from the second line.
- **Load average counts tasks blocked on I/O.** High load with idle CPUs means storage, not CPU.
- **`free` is not `available`.** Page cache is given back under pressure. A low `free` number on a busy host is normal.
- **`%util` at 100 on an NVMe or RAID device does not prove saturation.** It only means the device was never idle. Read the wait times and `aqu-sz`.
- **Low `wa` does not clear the disk.** A busy CPU hides I/O wait. Check `b` in `vmstat` and `iostat`.
- **`df` and `du` disagree** when a deleted file is still open (`lsof +L1`) or files are hidden under a mount point.
- **`No space left on device` with free space** is inodes (`df -i`), a quota, or blocks reserved for root.
- **`free` on the host says nothing about a container.** The cgroup's `memory.max` is the real wall.
- **`ss -p` needs root** to show processes you do not own.
- **`nstat` without `-a` prints the change since its last run**, not totals. Know which you are reading.
- **`strace` slows the target a lot.** Say so before attaching in production, and prefer `-c` for a short window.
- **You cannot `kill -9` a zombie or a task stuck in state D.** The first needs its parent to reap it. The second needs the I/O to finish.
- **`Connection refused` is not a timeout.** Refused means the host answered and nothing is listening. A timeout means something dropped the packet.
- **A restart is a mitigation.** Write down what you saw first, because the evidence goes with the process.

{{< remember >}}
- **Harm, logs, then USE.** Utilisation, saturation, errors for CPU, memory, disk, network.
- **Five `vmstat` columns.** `r`, `b`, `si`, `so`, `wa`.
- **Both `df` forms.** `-h` for blocks, `-i` for inodes.
- **Name the column and the value you expect** before you press Enter.
- **Finish in three parts.** Mitigation, root cause, durable fix.
{{< /remember >}}
