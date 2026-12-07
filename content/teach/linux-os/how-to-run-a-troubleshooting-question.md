---
title: "How to Run a Troubleshooting Question"
date: 2026-11-02T09:00:00-08:00
difficulty: "Easy to understand, hard to do when the first three guesses are wrong"
tags: ["Linux and OS", "Troubleshooting", "USE Method", "Method"]
summary: "The method behind every other lesson in this track. Limit the harm first, ask a few questions with a default for each, check every resource the same way, cheapest and widest first, and say what you expect before you run anything."
mermaid: true
draft: false
---

## The question

"You are paged. A server is misbehaving. Walk me through what you do." There is no single right answer and the interviewer will keep changing the facts. What is being marked is the order you do things in, and whether that order survives when your first guess is wrong.

## Explain it to a ten-year-old

Your bike makes a horrible noise on the way to school. You do not take the whole bike apart on the pavement. First you get off the road so nobody runs into you. Then you ask two quick things: did it start today, and does it happen when I pedal or when I brake? Then you look at the cheap things: is something stuck in the wheel, is the chain off? Only after that do you get the spanners out. And before you spin the wheel you say "I think it will rub here". If it does, you learned something. If it does not, you learned something too.

```mermaid
flowchart TB
  a[Page arrives] --> b[Limit the harm<br/>drain, roll back, fail over]
  b --> c[Ask 3 to 5 questions<br/>each with a default]
  c --> d[Logs and dmesg<br/>cheap and wide]
  d --> e[USE per resource<br/>CPU, memory, disk, network]
  e --> f[The process<br/>strace, perf]
  f --> g[Compare with<br/>a healthy peer]
  g --> h[Mitigation, root cause,<br/>durable fix]
```

## The trick

Say the expected output before you run the command. "I suspect the disk, so I run `iostat -xz 1`, I read `%util` and `aqu-sz`, and I expect `%util` near 100 with a queue above 1." A command with a prediction is an experiment. A command without one is typing. The interviewer plays the machine and tells you what came back, and a prediction that turns out wrong moves you forward just as fast as one that turns out right.

## The steps

1. **Limit the harm first.** Before any digging, ask what is hurting and stop it. Take the host out of the load balancer, drain it, fail over to the replica, roll back the deploy that went out twenty minutes ago, or add capacity. One or two sentences. If the host is one of many identical ones, removing it costs nothing and buys you time to look properly. Keep it powered on so the evidence stays.
2. **Ask three to five clarifying questions, each with a default.** Never wait in silence for answers. Say the assumption and move on.
   - What does "slow" or "down" mean, and who noticed? Default: user latency has gone up, an alert fired.
   - One host or many? Default: one host, its neighbours are fine.
   - When did it start, and what changed then? Default: within the hour, and I will check for a deploy, a config push or a kernel update.
   - What does the host do? Default: a stateless service behind a load balancer.
   - Can I log in? Default: yes, with root.
3. **Start cheap and wide: the logs.** The kernel often tells you the answer for free.

   ```bash
   uptime                      # load averages: 1, 5, 15 minutes. Rising or falling?
   dmesg -T | tail -n 30       # OOM kills, I/O errors, link flaps, hardware errors
   journalctl -p err -b        # everything logged at error or worse since boot
   systemctl --failed          # units that are down
   ```

4. **Then USE, one resource at a time.** For CPU, memory, disk and network, ask the same three things: utilisation (how busy), saturation (how much work is waiting), errors.

   | Resource | Utilisation | Saturation | Errors |
   |---|---|---|---|
   | CPU | `mpstat -P ALL 1`, `%idle` | `vmstat 1`, `r` above the CPU count | `dmesg -T` for machine checks |
   | Memory | `free -h`, `available` | `vmstat 1`, `si` and `so` not zero | `dmesg -T` for oom-killer |
   | Disk | `iostat -xz 1`, `%util` | `iostat -xz 1`, `aqu-sz`, and `df -h`, `df -i` | `dmesg -T` for I/O errors |
   | Network | `sar -n DEV 1`, `rxkB/s`, `txkB/s` | `nstat -az TcpExtListenOverflows` | `ip -s link`, errors and dropped |

   A resource that is 60 percent used can still be saturated. Saturation is the queue, and the queue is what users feel.
5. **Then the process.** Only when a resource points at one. `pidstat 1` to find who is using it, `strace -c -p PID` for a count of system calls and the time in each, `perf top` for where the CPU time goes. `strace` slows the target down a lot, so say so before you attach it to something busy in production.
6. **Then compare with a healthy peer.** Same kernel? Same package versions? Same config, same firmware, same rack? The difference between the sick host and the well one is usually the answer, and it is the step people forget.
7. **Close in three separate parts.**
   - **Mitigation.** What stopped the pain. "I drained the host and traffic recovered."
   - **Root cause.** Why it happened, and why now. "A log file grew without rotation after a debug flag was left on in last week's release."
   - **Durable fix.** What stops the next one. An alert on the leading signal, a limit, a staged rollout, and a way to find every other host with the same condition.

## How the facts change

- **"That resource is fine."** Do not argue and do not restart. Say what is now ruled out and move to the next resource in the table. The method is the plan, so you always have a next step.
- **"You have no metrics or dashboards."** Nothing changes. Everything above runs on the host from a shell. This is why I never open with "I would look at the dashboard".
- **"You cannot log in."** Go out of band: the serial or management console, then the hypervisor or the baseboard controller. Ask what the load balancer and the neighbours can see from outside. A host that pings but refuses SSH is often out of memory, out of process IDs, or has a full root disk.
- **"It is now fifty hosts."** Stop debugging one machine. Ask what the fifty share: a release, a kernel, a rack, a switch, a dependency. Mitigation becomes a rollback or a traffic shift, and the search moves to the thing they have in common.

## In GPU infrastructure

The fleet I work on has one more resource in the table: the accelerator and the fast links between them. The method does not change. Utilisation is how busy the GPUs are, saturation is jobs waiting or memory nearly full, errors are the kernel's Xid messages and the link error counters. The first move is still to limit the harm, which for us means cordoning the node so the scheduler stops sending work to it, and the last move is still to ask how every other node with the same firmware would be found without a human looking.

## What I am listening for

- Harm first. If you spend five minutes on `strace` while users are still failing, you have told me how you behave at three in the morning.
- A prediction before each command, and the column, not only the tool. "I would check `vmstat`" is half an answer.
- Cheap and wide before narrow and expensive. Logs before tracing. One host's shell before a packet capture.
- Calm when the facts move. The good candidates say "good, that rules out the disk" and carry on.
- Three separate endings. Restarting the service is a mitigation. It is not a root cause and it is not a fix.

{{< remember >}}
- **Limit the harm first.** Drain, roll back or fail over before you dig.
- **Questions come with defaults.** Ask, assume, keep moving.
- **USE per resource.** Utilisation, saturation, errors for CPU, memory, disk, network.
- **Predict, then run.** Tool, column, expected value.
- **Three endings.** Mitigation, root cause, durable fix, never blended.
{{< /remember >}}

**With AI on the table.** An assistant will give you a fine list of twenty commands. It cannot tell you which one to run first on this host, or what you expected to see. I ask for the prediction every time, and then I change the output to something the list did not plan for.

## Go deeper

- [Brendan Gregg: The USE Method](https://www.brendangregg.com/usemethod.html). The original write-up, short and worth reading twice.
- [Brendan Gregg: USE Method Linux checklist](https://www.brendangregg.com/USEmethod/use-linux.html). The table above, complete, for every resource.
- Next: [A Server Is Slow. Find Out Why](/teach/linux-os/a-server-is-slow/) applies the method end to end, and the [Linux triage cheat sheet](/teach/linux-triage-cheat-sheet/) has the commands on one page.
