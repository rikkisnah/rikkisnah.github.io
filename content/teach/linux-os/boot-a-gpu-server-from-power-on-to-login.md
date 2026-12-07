---
title: "Boot a GPU Server From Power-On to Login"
date: 2026-11-16T09:00:00-08:00
difficulty: "Medium. Everyone knows the middle, few know both ends"
tags: ["Linux and OS", "Boot", "UEFI", "BMC", "Kernel", "GPU"]
summary: "Seven stages between the power button and the login prompt, and each one hands a baton to the next. Learn who runs at each stage, what it hands over, and where you look when the baton is dropped. On a GPU server the early stages take longer and fail more often than on a laptop."
mermaid: true
draft: false
---

## The question

Walk me through what happens on a GPU server from power-on to a login prompt. Include the firmware and the Linux kernel. Then tell me where you would look if it never reached the prompt.

Before answering, ask one thing: which box? A compute tray and a switch tray boot differently. This lesson is the compute tray, the one with CPUs and GPUs in it.

## Explain it to a ten-year-old

Think of opening a school in the morning. The caretaker is there all night and never leaves. He turns on the lights in the right order. Then the head teacher arrives, walks every corridor, counts the classrooms and writes a map. She hands the map to the teachers. The teachers unlock a small store cupboard first, because the keys to the real classrooms are inside it. Only then do the classrooms open and the children come in.

The caretaker is the BMC. The head teacher is the firmware. The map is ACPI. The store cupboard is the initramfs. The children are your services.

```mermaid
flowchart TB
  bmc[BMC on standby power<br/>sequences the power rails] --> rom[Boot ROM in the chip<br/>verifies the next stage]
  rom --> uefi[UEFI firmware<br/>memory training, PCIe enumeration, ACPI tables]
  uefi --> bl[Boot loader from disk<br/>or network boot]
  bl --> k[Kernel early boot<br/>page tables, MMU, all cores up]
  k --> ird[initramfs<br/>drivers needed to find the real root]
  ird --> init[systemd as PID 1<br/>targets, services, login]
  style uefi fill:#fed7aa,stroke:#ea580c
```

## The trick

Tell it as a relay race. For every stage say three things: who is running, what they hand over, and where their log is. An answer that is only a list of names (BIOS, GRUB, kernel, systemd) is the junior answer. The hand-overs are where boots fail, so the hand-overs are the answer.

## The steps

1. **BMC and power rails.** The baseboard management controller is a small computer on standby power. It is alive whenever the server is plugged in. On power-on it brings the voltage rails up in a fixed order, checks power-good signals, fans or coolant, and releases the CPU from reset. If a rail fails, the server never starts and only the BMC knows why.
2. **Boot ROM.** The first code the CPU runs lives in read-only memory. It does very little: it loads the next stage of firmware from flash and checks its signature before jumping to it. This is the root of trust. Every later stage is verified by the stage before it.
3. **UEFI firmware.** Three jobs matter. Memory training: the firmware tunes signal timing for every DIMM, which is why a server with a lot of memory sits for minutes with a blank screen. PCIe enumeration: it walks every bus, finds every GPU and NIC, trains each link and assigns address space. GPUs ask for very large address windows, so a firmware setting that is wrong here means a GPU that never appears. ACPI tables: the firmware writes the map of CPUs, memory, NUMA nodes and devices that the kernel will read.
4. **Boot loader, or network boot.** From disk, with secure boot, the chain is usually a small signed shim, then GRUB, which loads the kernel and the initramfs into memory and passes the kernel command line. At fleet scale nobody boots from a local installer. The firmware asks DHCP for an address and a boot file, fetches a network boot loader over TFTP or HTTP, and that fetches the kernel and initramfs.
5. **Kernel early boot.** The kernel unpacks itself, builds its first page tables, turns on the MMU, reads the ACPI tables, starts the other CPU cores, and sets up memory management and the scheduler. Then it starts built-in drivers.
6. **initramfs.** A small filesystem held in memory. It exists to solve one puzzle: the driver needed to read the real root disk may live on the real root disk. The initramfs carries those drivers, finds the root filesystem (local disk, RAID, or network), mounts it, and switches to it.
7. **init.** The kernel starts PID 1, which on most servers is systemd. It mounts the rest, brings up the network, and starts units in dependency order until it reaches the default target. `sshd` and the console login come up. On a GPU server the GPU driver modules and the GPU services load here, late, which is covered in [What a GPU Server Needs Beyond a Vanilla Install](/teach/linux-os/what-a-gpu-server-needs-beyond-a-vanilla-install/).

Now the half of the answer most people skip: where to look at each stage.

| Stage that failed | Where I look |
|---|---|
| Power, rails, reset | BMC event log: `ipmitool sel elist` from another host, or the same log over Redfish |
| Firmware, memory training, enumeration | Serial-over-LAN console through the BMC, and the BMC event log |
| Boot loader or network boot | Serial console, then the DHCP and boot server logs |
| Kernel and initramfs | Serial console. A `console=` kernel argument must point at the serial port |
| init and services | `journalctl -b`, `systemctl --failed`, and `journalctl -b -1` for the previous boot |

Once the machine is up, one command shows how the time was split:

```
$ systemd-analyze
Startup finished in 3min 41.2s (firmware) + 4.1s (loader) + 9.8s (kernel)
                    + 12.5s (initrd) + 38.6s (userspace) = 4min 46.2s
multi-user.target reached after 38.4s in userspace.
```

Read the first number. On a big server the firmware stage is most of the boot. If userspace is the large number, run `systemd-analyze blame` and read the top three lines. It lists units by how long each took to start.

Keep three things apart when a boot fails. The mitigation is to take the node out of the pool so no job lands on it. The root cause is whichever stage dropped the baton, proven from that stage's log. The durable fix is usually a check: a firmware setting enforced by automation, or a boot-time test that counts GPUs and refuses to join the pool if one is missing.

## In GPU infrastructure

On the fleet I work on, the boots that fail almost never fail in Linux. They fail before it. A GPU that did not enumerate. A PCIe link that trained at a lower speed. A memory training failure after a part was replaced. A network boot that timed out because the firmware picked the wrong port. That is why I go to the BMC first when a node is dark. The node cannot tell me anything, and the caretaker saw everything. The second most common place is the very end: the operating system is up, but a GPU service did not start, so the node looks alive and is useless.

## What I am listening for

- Whether you start before the firmware. The BMC and the power rails are the first stage, and most candidates begin at "the BIOS runs".
- Whether you say what each stage hands to the next: verified firmware, ACPI tables, kernel plus initramfs plus command line, a mounted root, a running PID 1.
- Whether you can explain why the initramfs exists in one sentence.
- Whether you name a place to look for each stage. Out-of-band first when the node is dark.
- Whether you asked which kind of tray before you began.

{{< remember >}}
- **Seven stages.** BMC, boot ROM, UEFI, boot loader, kernel, initramfs, init.
- **UEFI does three things.** Memory training, PCIe enumeration, ACPI tables.
- **The initramfs holds the keys.** It carries the drivers needed to reach the real root.
- **Dark node, BMC first.** Event log and serial console before anything in-band.
- **Say the hand-over.** Who runs, what they pass on, where their log is.
{{< /remember >}}

**With AI on the table.** The assistant will recite the stages in order. I give you a serial console capture that stops after the firmware banner on one node in a rack of eighteen, and the BMC event log beside it. Which stage is it, and what is your next command? Reading the capture is the skill.

## Go deeper

- [bootup(7)](https://man7.org/linux/man-pages/man7/bootup.7.html). The systemd view of the last stage, with the target diagram.
- [Using the initial RAM disk](https://docs.kernel.org/admin-guide/initrd.html). The kernel's own explanation of why the early filesystem exists.
- [GPU and RDMA cluster debugging on Linux](/posts/gpu-rdma-cluster-debugging-on-linux/). My longer post. The section on what was decided before Linux started picks up where step 3 ends.
- [GPU command cheat sheet](/teach/gpu-command-cheat-sheet/). The BMC and PCIe checks on one page.
