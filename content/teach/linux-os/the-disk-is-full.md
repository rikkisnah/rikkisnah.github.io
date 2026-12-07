---
title: "The Disk Is Full"
date: 2026-11-04T09:00:00-08:00
difficulty: "Easy first answer, with two twists that catch most people"
tags: ["Linux and OS", "Troubleshooting", "Disk", "Filesystems"]
summary: "No space left on device. Find what filled it with df and du, then handle the two twists: a deleted file that a process still holds open, and a filesystem that has space but no inodes left."
mermaid: true
draft: false
---

## The question

"A service is failing with `No space left on device`. Find out what is using the space and fix it." Then the twists: "`du` says the directory is small but `df` says the disk is full", and "`df -h` shows 40 percent free but writes still fail".

## Explain it to a ten-year-old

A library can be full in two ways. The shelves can be full, so there is no room for another book. Or the card catalogue can be full: every book needs one card, and when the cards run out you cannot add a book even if half the shelves are empty. Shelves are disk blocks. Cards are inodes.

There is a third trick. Someone crosses a book out of the catalogue while a reader still has it open at a desk. The catalogue says it is gone. The book still takes up room until that reader closes it and walks away.

```mermaid
flowchart TB
  e[No space left on device] --> a{"df -h<br/>Use% at 100?"}
  a -- yes --> b["du -xh, sorted<br/>find the big directory"]
  b --> c{du total matches df?}
  c -- yes --> f[Remove or rotate<br/>the big files]
  c -- no --> g["lsof +L1<br/>deleted but still open"]
  a -- no --> h{"df -i<br/>IUse% at 100?"}
  h -- yes --> i["du --inodes<br/>millions of tiny files"]
  h -- no --> j[Quota, reserved blocks<br/>or read-only mount]
```

## The trick

`df` asks the filesystem how many blocks are in use. `du` walks the directory tree and adds up the files it can see. When they disagree, the difference is something with no name in the tree: a file that was deleted while a process still has it open, or files hidden underneath a mount point. And `ENOSPC` is the same error for "out of blocks" and "out of inodes", so always run both forms of `df`.

## The steps

Limit the harm first. If the service is one of many, drain this host. If it is the only one, free a little space fast (old rotated logs, the package cache) so it can breathe while you find the real cause.

1. **I suspect a full filesystem, so I run `df -h`.** I read `Use%` and `Mounted on`. I expect one mount at 100 percent, and I note which one, because `/`, `/var` and `/tmp` are often separate.

   ```text
   Filesystem      Size  Used Avail Use% Mounted on
   /dev/nvme0n1p2   50G   50G     0 100% /
   /dev/nvme1n1    1.8T  420G  1.3T  25% /data
   ```

2. **I suspect one large directory, so I run `du -xh --max-depth=1 / | sort -h | tail`.** The `-x` keeps `du` on this one filesystem so it does not wander into `/data` or `/proc`. I repeat one level down in the biggest directory until I reach the files. I expect `/var/log`, `/var/lib` or `/tmp`.
3. **I suspect the numbers do not add up.** If `df` says 50G used and `du -x /` finds 12G, I run `lsof +L1`. It lists open files whose link count is below one: deleted, but still held.

   ```text
   COMMAND   PID USER   FD   TYPE DEVICE    SIZE/OFF NLINK    NODE NAME
   appd     2317 svc     7w   REG  259,2 40802189312     0 1311094 /var/log/appd/debug.log (deleted)
   ```

   I read `SIZE/OFF` (38 GB here), `PID` and `FD`. Somebody ran `rm` on a log that the process still writes to. The space comes back only when that file descriptor closes.
4. **I free it without losing the process.** Either ask the service to reopen its logs (many do on `SIGHUP`, or `systemctl reload`), or restart it, or truncate through the descriptor: `: > /proc/2317/fd/7`. Truncating frees the blocks at once and the process keeps running.
5. **I suspect inodes, so I run `df -i`.** I read `IUse%`.

   ```text
   Filesystem      Inodes   IUsed IFree IUse% Mounted on
   /dev/nvme0n1p2 3276800 3276800     0  100% /
   ```

   Space is free but every inode is taken. That is millions of small files: session files, a mail spool, a cache of tiny objects, a job that writes one file per request.
6. **I find them with `du --inodes -x --max-depth=1 /var | sort -n | tail`.** It counts inodes instead of bytes. When I reach the directory, I delete with `find DIR -xdev -type f -mtime +7 -delete`, not `rm *`, because the shell cannot expand a million names into one command line.
7. **I suspect neither, if both `df` forms look fine.** Then I check: a user or project quota, a filesystem remounted read-only after an error (`findmnt -o TARGET,OPTIONS` and `dmesg -T`), or the reserved blocks. ext4 keeps a share of blocks, 5 percent by default, for root only. An ordinary user sees `Avail` as 0 while root can still write.

Close in three parts. **Mitigation:** space freed, service back in rotation. **Root cause:** why it filled now. A debug flag left on, log rotation that renames the file but never tells the process to reopen it, a retention job that stopped running. **Durable fix:** rotation that signals the process, a size cap on the journal (`SystemMaxUse=` in `journald.conf`), logs on their own filesystem so they cannot take down `/`, and an alert on both `Use%` and `IUse%` that fires on the rate of growth, not only at 95 percent.

## How the facts change

- **"`du` and `df` disagree and `lsof +L1` shows nothing."** Then files are hidden under a mount point. Something wrote to `/data` before the real disk was mounted there, and those files sit on `/` underneath. I bind-mount the root somewhere else to look: `mount --bind / /mnt`, then `du -sh /mnt/data`.
- **"You deleted 20 GB and `df` did not move."** Same cause as step 3. The files I deleted were open. `lsof +L1` again.
- **"It fills up again in ten minutes."** Now mitigation is not enough. I find the writer with `pidstat -d 1`, reading `kB_wr/s`, and stop or throttle that process while I work out why it is writing.
- **"The disk is full and you cannot log in."** SSH may fail because it cannot write. I use the console, or ask whether another path can free space, such as stopping the writer remotely. On a fleet, I replace the host and keep it aside to study.

## In GPU infrastructure

GPU nodes fill their local disks in their own ways. A crashed training job can leave a core file as large as its memory, and checkpoints, container image layers and dataset caches each take tens or hundreds of gigabytes. An error storm from a failing device can write kernel log lines fast enough to fill `/var` in hours. The fix is the same shape: local scratch on its own filesystem with a cleanup policy, a cap on core file size, and the node cordoned automatically when the root filesystem crosses a threshold, because a node with a full disk fails every job it is given.

## What I am listening for

- Both `df -h` and `df -i` without being asked.
- `-x` on `du`, and knowing why the two tools can disagree.
- `lsof +L1`, and a way to free the space that does not need a restart.
- Not `rm -rf` on something you have not identified. Tell me what the file is first.
- A durable fix that is more than "add a bigger disk".

{{< remember >}}
- **Two ways to be full.** Blocks (`df -h`) and inodes (`df -i`). Same error for both.
- **`du -xh --max-depth=1 | sort -h`.** Walk down one level at a time.
- **`df` and `du` disagree?** `lsof +L1` for deleted files still held open.
- **Free it through the descriptor.** `: > /proc/PID/fd/N`, or make the process reopen its logs.
- **Fix the rotation**, not the symptom.
{{< /remember >}}

**With AI on the table.** An assistant knows `lsof +L1`. What I ask instead: your log rotation renames the file and creates a new one, and the process keeps writing to the old name. Explain, in terms of inodes and file descriptors, why. That answer tells me whether you understand the file model or remember a command.

## Go deeper

- [lsof(8)](https://man7.org/linux/man-pages/man8/lsof.8.html). See `+L` for link counts.
- [df(1)](https://man7.org/linux/man-pages/man1/df.1.html) and [du(1)](https://man7.org/linux/man-pages/man1/du.1.html). Including `-i`, `-x` and `--inodes`.
- [unlink(2)](https://man7.org/linux/man-pages/man2/unlink.2.html). The rule that a file lives until the last descriptor closes.
- Related: [What Happens When You Run ls -l](/teach/linux-os/what-happens-when-you-run-ls-l/) for inodes and directory entries.
