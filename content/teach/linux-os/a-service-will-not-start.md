---
title: "A Service Will Not Start"
date: 2026-11-13T09:00:00-08:00
difficulty: "Medium. The log usually says why, if you know which log"
tags: ["Linux and OS", "Troubleshooting", "systemd", "Permissions", "IPC"]
summary: "systemctl start returns an error and the service is down. Read the status line, read the journal for that unit, then work through the short list of real causes: the command, the user, the files, the dependencies, the port and the security policy."
mermaid: true
draft: false
---

## The question

"You deploy a service and it will not start", or "the host rebooted and one service did not come back. Find out why." Often paired with short concept questions on how processes talk to each other and what the VFS is, because both show up in the causes.

## Explain it to a ten-year-old

A shop does not open one morning. You do not rebuild the shop. You check a short list. Is there a note on the door saying why? Did the shopkeeper turn up, and are they the right person? Do they have the key? Is the delivery they need already here? Is somebody else already trading from the same stall? Did a guard stop them at the gate? One of those is the answer nearly every time, and the note on the door is the journal.

```mermaid
flowchart TB
  a[Service will not start] --> b["systemctl status<br/>Active, Result, exit status"]
  b --> c["journalctl -u UNIT -b<br/>the last lines before it died"]
  c --> d{What does it say?}
  d --> e[Cannot execute<br/>path, mode, interpreter]
  d --> f[Permission denied<br/>user, files, policy]
  d --> g[Dependency<br/>mount, network, another unit]
  d --> h[Address in use<br/>or config error]
  d --> i[Timeout or start limit<br/>never reported ready]
```

## The trick

systemd tells you two different things, and you need both. `systemctl status` says what systemd saw: how the process ended and with which code. `journalctl -u` says what the service printed before it died. The first narrows it to a class of failure. The second usually has the sentence that names the file or the port.

## The steps

Limit the harm first. If this is a deploy, roll back to the version that started. If it is one host of many after a reboot, keep it out of rotation.

1. **I run `systemctl status appd`.**

   ```text
   × appd.service - Example application daemon
        Loaded: loaded (/etc/systemd/system/appd.service; enabled; preset: enabled)
        Active: failed (Result: exit-code) since Mon 2026-11-09 02:14:07 UTC; 3min ago
       Process: 4412 ExecStart=/usr/local/bin/appd --config /etc/appd/appd.conf (code=exited, status=203/EXEC)
      Main PID: 4412 (code=exited, status=203/EXEC)
   ```

   I read three things. `Loaded:` gives the unit file path and whether it is `enabled`, since a service that is not enabled will not start at boot and nothing is broken. `Active:` gives the `Result`. And the `status=` code.

   | What you see | What it means |
   |---|---|
   | `status=203/EXEC` | systemd could not execute the command: wrong path, not executable, bad interpreter line |
   | `status=217/USER` | The `User=` in the unit does not exist on this host |
   | `status=200/CHDIR` | The `WorkingDirectory=` is missing or not accessible |
   | `status=1/FAILURE` or another small number | The program ran and chose to exit. The journal says why |
   | `code=killed, signal=KILL` | Something killed it. Check for the OOM killer |
   | `Result: timeout` | It started but never told systemd it was ready |
   | `Result: start-limit-hit` | It failed several times quickly and systemd stopped retrying |

2. **I run `journalctl -u appd -b --no-pager -n 50`.** `-u` filters to the unit, `-b` to this boot, `-n 50` to the last fifty lines. `journalctl -u appd -b -1` reads the previous boot if the host has restarted since. I expect one line that names a file, a port or a permission.
3. **I suspect the unit file, so I run `systemctl cat appd`.** It prints the unit and every drop-in override that applies. I check `ExecStart`, `User`, `WorkingDirectory`, `EnvironmentFile` and `Type`. `systemd-analyze verify /etc/systemd/system/appd.service` catches syntax errors. If the file was edited, `systemctl daemon-reload` is needed before the change is seen.
4. **I suspect permissions, so I run the command as the service user.** `sudo -u appd /usr/local/bin/appd --config /etc/appd/appd.conf` often shows the error directly. For a path, `namei -l /etc/appd/appd.conf` prints the owner and mode of every directory on the way down, which finds the one directory missing its execute bit. Binding a port below 1024 needs root or the `CAP_NET_BIND_SERVICE` capability.
5. **I suspect a security policy, if the classic permissions look right.** On an SELinux host, `ausearch -m avc -ts recent` lists denials. On an AppArmor host, `dmesg -T | grep -i apparmor` shows lines with `DENIED`. The unit's own sandboxing can also be the cause: `ProtectSystem=`, `ReadOnlyPaths=` or `PrivateTmp=` make a path read-only or invisible to this service alone.
6. **I suspect a dependency, so I run `systemctl list-dependencies appd` and `systemctl --failed`.** `After=` only sets order. `Requires=` makes this unit fail if the other one fails. If the service needs a mounted filesystem, I check with `findmnt /data`, and I check whether that filesystem went read-only after an error. If it needs the network to be up and not only configured, it should order itself after `network-online.target`.
7. **I suspect a resource, so I check the usual three.** The port is taken: `ss -ltnp`. The disk is full, so it cannot write its PID file or log: `df -h` and `df -i`. A limit: too many open files (`LimitNOFILE=` in the unit, `/proc/PID/limits` on a live process).
8. **I suspect the readiness protocol, if `Result` is `timeout`.** With `Type=notify` the service must send a ready message, and with `Type=forking` systemd waits for the parent to exit and may need `PIDFile=`. The wrong `Type` makes a healthy process look like a failed start, and it is killed after `TimeoutStartSec`.
9. **After the fix.** If the unit hit its start limit, `systemctl reset-failed appd` clears the counter, then `systemctl start appd`, then `systemctl status` again to confirm it stays `active (running)` for more than a few seconds.

**A short note on IPC and the VFS.** Processes talk through pipes, FIFOs, Unix domain sockets, shared memory, message queues, semaphores, signals and network sockets. Start failures often live there: a stale socket file left by a crashed instance, a socket directory under `/run` that the service user cannot write to, a shared memory segment that was never removed. `ss -xl` lists listening Unix sockets and `ipcs` lists System V shared memory, queues and semaphores. The VFS is the kernel layer that gives every filesystem the same interface (`open`, `read`, `stat`), so a disk filesystem, `tmpfs`, `/proc` and a network mount all look like files. That is why "the file is missing" can really mean "the mount is not there yet", and why the fix is a dependency (`RequiresMountsFor=`) and not a retry loop.

Close in three parts. **Mitigation:** roll back or start it by hand with the corrected setting. **Root cause:** the missing user, the changed path, the unit ordered before its mount. **Durable fix:** the deploy checks the unit with `systemd-analyze verify` and does a start test on one host first, the unit declares its real dependencies, and an alert fires on any unit in `failed` state.

## How the facts change

- **"The journal is empty for that unit."** The process died before it logged, or it logs to its own file. Read the `status=` code, run the `ExecStart` line by hand as the service user, and check `journalctl -b -p err` for systemd's own message about it.
- **"It starts by hand and fails under systemd."** The environment differs: no login shell, a different `PATH`, a different user and working directory, sandboxing, or a lower file limit. `systemctl show appd -p Environment -p User -p LimitNOFILE` shows what the unit really gets.
- **"It starts, runs for ten seconds, and restarts forever."** Not a start failure. It is crashing. `journalctl -u appd` around each exit, `coredumpctl list` if core dumps are collected, and the OOM lines in `dmesg -T`.
- **"It only fails at boot and starts fine later."** Ordering. Something it needs is not ready yet: a mount, the network, another service. `systemd-analyze critical-chain appd.service` shows what it waited for.

## In GPU infrastructure

A GPU node has a chain of services that must come up in order: the kernel driver loads, the device files appear, a persistence or management daemon starts, then the container runtime hook, then the node agent that advertises GPUs to the scheduler. When one link fails at boot, the node joins the cluster looking healthy with zero GPUs to offer. The cause is nearly always ordering or a version mismatch after an update, and the journal for the first failed unit says so. I read the chain from the bottom up, and I want the node kept out of service automatically until the last link reports ready.

## What I am listening for

- `systemctl status` then `journalctl -u`, in that order, with the fields named.
- The exit code read, not skipped.
- Running the command as the service user.
- Dependencies and ordering understood: `After=` against `Requires=`.
- A policy layer (SELinux, AppArmor, unit sandboxing) when plain permissions look right.

{{< remember >}}
- **`systemctl status UNIT`.** Read `Loaded`, `Active`, `Result` and `status=`.
- **`journalctl -u UNIT -b`.** The service's last words. `-b -1` for the previous boot.
- **203 is the command, 217 is the user.** Small codes are the program's own exit.
- **Run it as the service user.** Most permission errors show at once.
- **`After=` orders, `Requires=` binds.** Boot-only failures are ordering.
{{< /remember >}}

**With AI on the table.** Paste a failing unit into an assistant and it will spot a typo. It cannot see the host. I ask: the unit is correct, the binary runs by hand, and it fails only under systemd on three hosts out of two hundred. List what could differ on those three, cheapest check first.

## Go deeper

- [systemd.exec(5)](https://man7.org/linux/man-pages/man5/systemd.exec.5.html). The table of exit statuses from 200 upwards, users, sandboxing and limits.
- [systemd.service(5)](https://man7.org/linux/man-pages/man5/systemd.service.5.html). `Type=`, restart behaviour and timeouts.
- [journalctl(1)](https://man7.org/linux/man-pages/man1/journalctl.1.html). Filters by unit, boot, priority and time.
- Related: [Which Process Owns This Port, and Why Are Packets Retransmitting](/teach/linux-os/ports-and-tcp-retransmits/) and [The Disk Is Full](/teach/linux-os/the-disk-is-full/).
