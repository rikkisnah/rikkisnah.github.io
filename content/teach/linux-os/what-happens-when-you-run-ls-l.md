---
title: "What Happens When You Run ls -l"
date: 2026-11-07T09:00:00-08:00
difficulty: "Medium. Everyone knows the start, few know the middle"
tags: ["Linux and OS", "Concepts", "System Calls", "Filesystems", "Processes"]
summary: "Two characters and a flag, and underneath them the shell, fork and exec, the dynamic loader, a directory read, one stat per file, a name lookup for every owner, and a write to the terminal. The layers, the system calls, and where each one gets slow."
mermaid: true
draft: false
---

## The question

"You type `ls -l` in a shell and press Enter. Tell me everything that happens until the output is on the screen." It is an open door. The interviewer will stop you at whichever layer they want to dig into: the shell, the kernel, the filesystem or permissions.

## Explain it to a ten-year-old

You ask a helper to list everything in a cupboard. The helper cannot do it alone, so they make a copy of themselves, and the copy turns into a specialist called `ls`. The specialist opens the cupboard and reads the labels on the boxes, which only gives the names. To learn who owns each box, how big it is and when it was last touched, the specialist has to look up each box's record card, one by one. The cards have owner numbers, not names, so there is one more trip to the address book to turn 1001 into "sam". Then the specialist reads the list out and goes home, and the first helper, who was waiting, says "ready for the next job".

```mermaid
sequenceDiagram
  participant S as Shell
  participant K as Kernel
  participant L as ls
  S->>K: fork, then execve /usr/bin/ls
  K->>L: load program and libraries
  L->>K: openat the directory
  L->>K: getdents64, read the names
  L->>K: statx each name
  K-->>L: inode data, mode, owner, size, time
  L->>K: write lines to the terminal
  L->>K: exit
  K-->>S: SIGCHLD, wait returns the status
```

## The trick

A directory is a file that holds a list of names and inode numbers, and nothing else. Size, owner, permissions and times live in the inode. That is why plain `ls` is one cheap read of the directory, and `ls -l` is that read plus one `stat` call per entry. Every interesting follow-up, from slow listings on a network filesystem to odd permission errors, comes from that split.

## The steps

1. **The terminal and the shell.** The keystrokes arrive through the terminal device. The shell reads the line when you press Enter, splits it into words, and expands anything that needs it (aliases, variables, globs). On many systems `ls` is an alias for `ls --color=auto`. `type ls` shows what the shell will really run.
2. **Finding the program.** `ls` is not a shell builtin, so the shell searches each directory in `PATH`, and remembers the result in its hash table for next time. It finds `/usr/bin/ls`.
3. **`fork`.** The shell creates a child process, a copy of itself. The copy is cheap because memory pages are shared and only copied when one side writes to them. The child inherits the open file descriptors, so 0, 1 and 2 still point at the terminal.
4. **`execve`.** The child asks the kernel to replace its program with `/usr/bin/ls`. The kernel checks execute permission, reads the ELF header, maps the binary, sets up a new stack with the arguments and environment, and hands control to the dynamic loader, which maps the shared libraries such as libc. The process ID stays the same. The program is new.
5. **`ls` starts.** It reads the locale, parses `-l`, and since no path was given it will list `.`, the current directory.
6. **Open and read the directory.** `openat(AT_FDCWD, ".", O_RDONLY|O_DIRECTORY...)` then `getdents64` in a loop until it returns 0. Each record carries a name, an inode number and a type hint. In the kernel this goes through the VFS, the common layer that lets one set of system calls work on ext4, XFS, NFS or `/proc`, and then into that filesystem's own directory code. Reading a directory needs **read** permission on it.
7. **One `statx` per entry.** For `-l`, `ls` needs the inode for each name: file type and mode bits, link count, owner and group IDs, size, modification time. The kernel walks the path, uses its dentry and inode caches when it can, and reads the inode from disk when it cannot. Looking up a name inside a directory needs **execute** (search) permission on the directory. `ls` also checks for extended attributes so it can print the `+` or `.` after the mode when an ACL or security label is present, and calls `readlink` for symbolic links to print the target.
8. **Numbers to names.** The inode stores a numeric UID and GID. `ls` asks the C library, which follows `/etc/nsswitch.conf`: usually `/etc/passwd` and `/etc/group` first, then perhaps a directory service over the network. `ls -n` skips this and prints the numbers.
9. **Sort, format, write.** `ls` sorts the names by the locale's rules, converts times using the local time zone, computes the `total` line (the sum of allocated blocks), lines up the columns and calls `write` on file descriptor 1. The terminal draws it.
10. **Exit and reap.** `ls` calls `exit_group`. The kernel frees its memory, keeps a small record with the exit status, and sends `SIGCHLD` to the shell. The shell was blocked in `wait4`. It collects the status, stores it in `$?`, and prints the prompt.

See it yourself. The first command shows the calls in order, the second counts them:

```bash
strace -f -e trace=execve,openat,getdents64,statx,write ls -l /etc | head -n 40
strace -c ls -l /usr/bin > /dev/null
```

Older builds of `ls` use `lstat` or `newfstatat` where newer ones use `statx`. The idea is the same.

**Where it gets slow or breaks.**

- **A directory with a million entries.** `ls` reads everything and sorts before printing a line, so it looks hung. `ls -f` turns off sorting and prints as it reads.
- **A network filesystem.** Each `stat` can be a round trip to the server. `ls` is quick and `ls -l` crawls. A coloured `ls` has the same cost, because colouring needs the file type and mode.
- **A slow directory service.** Each new owner ID is a lookup. If `ls -n` is fast and `ls -l` is slow, the name service is the problem.
- **Read without execute on the directory.** `ls` can list the names but every `stat` fails, so `ls -l` prints `Permission denied` per file and a row of question marks.
- **Execute without read.** You can open a file whose name you already know. You cannot list the directory.

## In GPU infrastructure

Training datasets are often millions of small files on a shared parallel filesystem. The listing-against-stat split is exactly why a data loader that calls `stat` on every sample at start-up takes twenty minutes before the first batch, and why one user running a recursive long listing can slow the metadata servers for a whole cluster. The fix is at the same layer: pack samples into large archive or shard files, and keep an index so nothing has to walk the tree.

## What I am listening for

- `fork` then `exec`, with the shell waiting, and what is inherited.
- The directory against the inode: names in one, metadata in the other.
- Real system call names: `openat`, `getdents64`, `statx` or `stat`, `write`, `wait4`.
- The two directory permissions, read to list and execute to look up.
- One layer deeper when asked: the dentry cache, copy-on-write, or name service lookups.

{{< remember >}}
- **`fork`, `execve`, `wait`.** The shell copies itself, the copy becomes `ls`, the shell reaps it.
- **A directory holds names and inode numbers.** Everything else is in the inode.
- **`ls -l` is one `stat` per entry.** That is the cost on big or remote directories.
- **Read lists, execute looks up.** Two different permissions on a directory.
- **`strace -c ls -l`** shows the whole story in a table.
{{< /remember >}}

**With AI on the table.** An assistant recites this list well. I pick one arrow and ask for the next layer down: the `stat` call missed the dentry cache, so what does the kernel do now, and on a filesystem served over the network, who decides whether the cached answer is still true?

## Go deeper

- [execve(2)](https://man7.org/linux/man-pages/man2/execve.2.html) and [fork(2)](https://man7.org/linux/man-pages/man2/fork.2.html). What is kept and what is replaced.
- [getdents(2)](https://man7.org/linux/man-pages/man2/getdents.2.html) and [statx(2)](https://man7.org/linux/man-pages/man2/statx.2.html). The two calls that make up a long listing.
- [path_resolution(7)](https://man7.org/linux/man-pages/man7/path_resolution.7.html). How the kernel walks a path and checks permission at each step.
- Related: [Zombies, Orphans, fork and exec](/teach/linux-os/zombies-orphans-fork-and-exec/).
