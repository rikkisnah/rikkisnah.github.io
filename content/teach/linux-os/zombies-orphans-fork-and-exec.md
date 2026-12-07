---
title: "Zombies, Orphans, fork and exec"
date: 2026-11-09T09:00:00-08:00
difficulty: "Easy definitions, medium follow-ups"
tags: ["Linux and OS", "Concepts", "Processes", "Signals", "Threads"]
summary: "How a process is born, how it dies, and what is left behind when nobody collects it. Zombie against orphan, process against thread, what kill sends by default, and the short list of things that even SIGKILL cannot remove."
mermaid: true
draft: false
---

## The question

A cluster of short questions that arrive together. What is a zombie process and how do you get rid of one? What is an orphan? What do `fork` and `exec` do? How is a thread different from a process? What signal does `kill` send by default, and how is `SIGKILL` different?

## Explain it to a ten-year-old

A parent sends a child to the shop and says "come back and tell me how it went". The child finishes and stands at the front door holding a note with the result. If the parent never comes to the door to read the note, the child just stands there. They are not shopping, not eating, not using anything in the house, only waiting to hand over the note. That is a zombie.

An orphan is the other way round. The parent leaves the house while the child is still at the shop. A guardian, the very first process on the system, adopts the child and will read the note when they come back.

```mermaid
flowchart TB
  p[Parent] -- fork --> c[Child, a copy<br/>new PID]
  c -- execve --> n[Same PID<br/>new program]
  n -- exit --> z[Zombie, state Z<br/>holds exit status only]
  z -- parent calls wait --> g[Gone, PID free]
  n -- parent dies first --> o[Orphan<br/>adopted by PID 1]
  o -- exit --> r[Reaped by PID 1]
```

## The trick

A zombie is already dead, so you cannot kill it. It has no memory, no open files and no code running. All that remains is a slot in the process table holding its PID and exit status. The only ways to clear it are for the parent to call `wait`, or for the parent to go away so that PID 1 adopts the zombie and reaps it. The bug is always in the parent.

## The steps

1. **`fork` makes a copy.** The child gets a new PID and a copy of the parent's address space, file descriptors, environment and signal settings. The memory copy is lazy: both share the same pages, marked read-only, and a page is copied only when one side writes to it. This is copy-on-write. `fork` returns twice: the child's PID in the parent, and 0 in the child.
2. **`exec` replaces the program.** `execve` loads a new binary into the current process. Code, data, heap and stack are replaced. The PID, the parent, and open file descriptors without the close-on-exec flag are kept. That is how a shell sets up a pipe or a redirect: it arranges the descriptors after `fork` and before `exec`.
3. **Exit and `wait`.** When the child exits, the kernel frees its resources, keeps the exit status, marks it a zombie, and sends `SIGCHLD` to the parent. The parent calls `wait` or `waitpid` to read the status, and the entry is removed. A short-lived zombie is normal. A zombie that stays means the parent is not waiting.
4. **Find zombies.**

   ```bash
   ps -eo pid,ppid,stat,comm | awk '$3 ~ /^Z/'
   ```

   ```text
     PID    PPID STAT COMMAND
    4412    2317 Z    worker <defunct>
    4413    2317 Z    worker <defunct>
   ```

   I read `PPID`. That is the process with the bug. `top` shows the count on its `Tasks:` line.
5. **Clear zombies.** Fix the parent so it handles `SIGCHLD` and calls `waitpid` in a loop. As a mitigation, restart or stop the parent: its zombies are adopted by PID 1 and reaped at once. `kill -9` on the zombie itself does nothing.
6. **Why they matter.** One zombie costs almost nothing. Thousands use up PIDs. When the PID space (`/proc/sys/kernel/pid_max`), a cgroup's `pids.max` or a user's process limit (`ulimit -u`) is reached, `fork` fails with `Resource temporarily unavailable`, and then nothing new can start, a login shell included.
7. **Orphans.** A process whose parent has exited. It is re-parented to PID 1, or to the nearest ancestor that has marked itself a subreaper. Orphans are healthy running processes. Daemons used to be made this way on purpose. The risk is a leaked one that nobody remembers.
8. **Process against thread.** To the kernel both are tasks, created by `clone` with different sharing flags. A new process gets its own address space and file descriptor table. A new thread shares the address space, descriptors and signal handlers of its process, and has its own stack and registers. All threads of a process share one process ID (the thread group ID) and each has its own thread ID. `ps -eLf` shows one line per thread, with the `LWP` and `NLWP` columns. A crash in one thread takes the whole process down. Separate processes are isolated from each other and pay for it with more costly communication.
9. **Signals.** A signal is a small asynchronous message to a process. Each has a default action, and most can be caught, blocked or ignored.

   | Signal | Number | Default | Notes |
   |---|---|---|---|
   | `SIGHUP` | 1 | Terminate | Terminal closed. Many daemons reload on it |
   | `SIGINT` | 2 | Terminate | Ctrl-C |
   | `SIGQUIT` | 3 | Core dump | Ctrl-backslash |
   | `SIGKILL` | 9 | Terminate | Cannot be caught, blocked or ignored |
   | `SIGSEGV` | 11 | Core dump | Invalid memory access |
   | `SIGTERM` | 15 | Terminate | What `kill PID` sends |
   | `SIGCHLD` | 17 | Ignore | A child stopped or exited |
   | `SIGSTOP` | 19 | Stop | Cannot be caught, blocked or ignored |

   Numbers are for x86-64 and Arm. `kill -l` lists them on the host in front of you.
10. **`kill` default against `SIGKILL`.** `kill PID` sends `SIGTERM`, a polite request. The process can catch it, finish the request in hand, flush its buffers, remove its lock file and exit. `kill -9 PID` sends `SIGKILL`. The process never sees it: the kernel ends it, with no handler, no flush, no cleanup. So the order is `SIGTERM`, wait, and only then `SIGKILL`. systemd does the same on `systemctl stop`, waiting `TimeoutStopSec` between the two.
11. **What `SIGKILL` cannot do.** It cannot remove a zombie, which is already dead. It does not take effect while a task is stuck in an uninterruptible kernel wait (state `D`), for example on a dead storage device: the signal stays pending until the wait ends. And PID 1 in a PID namespace is protected from signals it has not set a handler for when they come from inside that namespace, which is why `kill -9 1` inside a container does nothing.

## In GPU infrastructure

Containers make zombies common. The first process in a container is PID 1 for that namespace, so it inherits every orphan inside, and many applications were never written to reap children they did not start. A training launcher that starts data loader workers and then crashes can leave orphaned workers behind, still holding GPU memory, so the next job on that node fails with an out-of-memory error on a GPU that looks idle. On a node like that I look for the leftover PIDs before I suspect the hardware, and I run a small init process as PID 1 in the container so that reaping is somebody's job.

## What I am listening for

- "You cannot kill a zombie", and that the fix is in the parent.
- Zombie and orphan not mixed up. One is dead and uncollected. The other is alive and adopted.
- Copy-on-write when you describe `fork`.
- `SIGTERM` as the default, and why you send it first.
- One limit of `SIGKILL` without being asked.

{{< remember >}}
- **Zombie: dead, waiting to be reaped.** Only a PID and an exit status remain.
- **Orphan: alive, parent gone.** PID 1 adopts it.
- **`fork` copies, `exec` replaces.** Same PID across `exec`.
- **`kill` sends `SIGTERM` (15).** `SIGKILL` (9) cannot be caught, so nothing is cleaned up.
- **Threads share an address space.** Processes do not.
{{< /remember >}}

**With AI on the table.** Definitions are free now. So I describe a host: `fork` fails with `Resource temporarily unavailable`, memory and CPU are fine, and `ps` shows nine thousand `<defunct>` lines with the same parent. You cannot restart the parent during business hours. What are your options, in order?

## Go deeper

- [signal(7)](https://man7.org/linux/man-pages/man7/signal.7.html). Every signal, its number and default action.
- [fork(2)](https://man7.org/linux/man-pages/man2/fork.2.html), [execve(2)](https://man7.org/linux/man-pages/man2/execve.2.html) and [wait(2)](https://man7.org/linux/man-pages/man2/wait.2.html). The three calls behind every command you run.
- [Wikipedia: Zombie process](https://en.wikipedia.org/wiki/Zombie_process). A short, clear summary with the orphan case next to it.
- Related: [What Happens When You Run ls -l](/teach/linux-os/what-happens-when-you-run-ls-l/).
