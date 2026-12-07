---
title: "GPU command cheat sheet"
tagline: "The commands that tell you whether a GPU is present, healthy and at full speed, and the one field to read in each. Read-only first. Anything that changes state is marked."
icon: "🖥️"
date: 2026-11-26T09:00:00-08:00
mermaid: true
weight: 4
draft: false
---

This page is for the moment someone says "a GPU is missing" or "this node is slow" and you have a shell. It walks from the outside in: is the device on the bus, does the driver see it, has it logged an error, is its memory healthy, are its links up, and what did the BMC see. Every command has one line on what to read. What the errors mean is in [GPU Faults: XID, ECC, and What They Mean](/teach/gpu-ai/gpu-fault-taxonomy/). This page is only the commands.

## Where to start

```mermaid
flowchart TB
  q1{"Does lspci show<br/>every GPU?"} -- no --> oob["Out-of-band<br/>ipmitool sel elist"]
  q1 -- yes --> q2{"Does nvidia-smi<br/>list every GPU?"}
  q2 -- no --> log["Kernel log<br/>Xid lines, driver load"]
  q2 -- yes --> q3{"Any Xid, ECC or<br/>remap pending?"}
  q3 -- yes --> mem["Memory and recovery action<br/>nvidia-smi -q"]
  q3 -- no --> q4{"Links at full<br/>width and speed?"}
  q4 -- no --> link["lspci LnkSta<br/>nvidia-smi nvlink -s"]
  q4 -- yes --> diag["Active test<br/>dcgmi diag"]
  style oob fill:#fed7aa,stroke:#ea580c
```

## Is it on the bus (read-only)

```bash
lspci -nn -d 10de:               # every NVIDIA device. Count the GPUs. One short is the whole diagnosis
lspci -tv                        # the tree: which root port and switch each GPU hangs from
lspci -k -s <bdf>                # read "Kernel driver in use". It should say nvidia
sudo lspci -vv -s <bdf> | grep -E 'LnkCap|LnkSta'
                                 # LnkCap is what the link can do, LnkSta is what it trained to. Speed and Width must match
dmesg -T | grep -E 'AER:|PCIe Bus Error'
                                 # PCIe errors the kernel logged, with severity and the device
```

`lspci` needs root to print the link lines. A line such as `LnkSta: Speed 8GT/s (downgraded), Width x8 (downgraded)` on the GPU is the finding. Read the GPU itself, not the slot above it.

## Summary and inventory (read-only)

```bash
nvidia-smi                       # the table: one row per GPU, temperature, power, memory, utilisation, processes
nvidia-smi -L                    # one line per GPU with its UUID. Count the lines
nvidia-smi -q                    # everything about every GPU. Long. Save it to a file
nvidia-smi -q -i 0               # the same for GPU 0 only
nvidia-smi --help-query-gpu      # the list of field names you may ask for below
nvidia-smi --query-gpu=index,name,serial,uuid,pci.bus_id --format=csv
                                 # identity. Use this to match a GPU to a slot and a serial number
nvidia-smi --query-gpu=index,temperature.gpu,power.draw,utilization.gpu,memory.used,memory.total --format=csv -l 5
                                 # live readings every 5 seconds
nvidia-smi --query-gpu=index,pcie.link.gen.current,pcie.link.gen.max,pcie.link.width.current,pcie.link.width.max --format=csv
                                 # PCIe link as the driver sees it. Current must equal max under load
nvidia-smi dmon                  # one line per GPU per second: power, temperature, utilisation, clocks
nvidia-smi pmon                  # one line per process per GPU
cat /proc/driver/nvidia/version  # the loaded kernel module version
```

The exit code of plain `nvidia-smi` is worth reading in a script. Zero is success. Non-zero means a GPU or the driver has a problem, and the documented codes say which.

## Xid lines in the kernel log (read-only)

```bash
dmesg -T | grep -i xid           # GPU errors from the driver, with a readable timestamp
journalctl -k -b | grep -E 'NVRM|Xid'    # the same, this boot
journalctl -k -b -1 | grep -E 'NVRM|Xid' # the previous boot. Use it after a crash and reboot
dmesg -T | grep -i sxid          # errors from the GPU link switch chips, on servers that have them
```

A line looks like `NVRM: Xid (PCI:0000:5a:00): 79, GPU has fallen off the bus.` Read three things: the PCI address, which tells you the GPU, the number after the colon, which tells you the error, and the timestamp. Read the lines round it too. Memory errors arrive as a group.

## Memory health (read-only)

```bash
nvidia-smi -q -d ECC             # corrected and uncorrected counts, volatile (since driver load) and aggregate (lifetime)
nvidia-smi -q -d ROW_REMAPPER    # read Pending and Remapping Failure Occurred
nvidia-smi -q -d PAGE_RETIREMENT # the older mechanism, on GPUs that predate row remapping
nvidia-smi --query-gpu=index,ecc.errors.uncorrected.volatile.total,ecc.errors.corrected.volatile.total --format=csv
                                 # one line per GPU. Uncorrected should be zero
nvidia-smi --query-remapped-rows=gpu_bus_id,remapped_rows.correctable,remapped_rows.uncorrectable,remapped_rows.pending,remapped_rows.failure --format=csv
                                 # remapped rows per GPU in one table
nvidia-smi -q | grep -i "recovery action"
                                 # on recent drivers, what the driver says to do: none, reset, reboot, drain
```

`Pending: Yes` means a repair is queued for the next GPU reset, and the job can keep running. `Remapping Failure Occurred: Yes` is the one that sends a card for replacement.

## Throttling (read-only)

```bash
nvidia-smi -q -d PERFORMANCE     # read the clock event or throttle reasons. Any reason that is active explains a slow GPU
nvidia-smi -q -d TEMPERATURE     # current temperature and the slowdown and shutdown thresholds
nvidia-smi -q -d POWER           # power draw and the power limit in force
```

## GPU links and topology (read-only)

```bash
nvidia-smi nvlink -s             # each link per GPU: a speed if active, otherwise inactive
nvidia-smi nvlink -e             # error counters per link. Take two readings and diff them
nvidia-smi nvlink -c             # link capabilities
nvidia-smi topo -m               # the matrix. NV is a GPU link. PIX, PXB and PHB are PCIe, near to far
nvidia-smi -q | grep -A 4 Fabric # on switch-based systems: fabric state, and the IDs that must match across the domain
```

[NVLink versus PCIe](/teach/gpu-ai/nvlink-vs-pcie/) explains the matrix. A GPU pair that shows a PCIe code where its neighbours show a GPU link is a finding even with zero errors.

## DCGM (read-only, then active tests)

```bash
dcgmi discovery -l               # the GPUs DCGM can see. Compare the count with nvidia-smi -L
dcgmi health -c                  # what the background watches have seen: read Overall Health and any warning rows
dcgmi dmon -e 230,202            # stream fields by ID. These two are last Xid and PCIe replay count
dcgmi diag -r 1                  # ACTIVE, seconds: software and configuration checks. Safe before a job
dcgmi diag -r 2                  # ACTIVE, minutes: adds PCIe and memory tests
dcgmi diag -r 3                  # ACTIVE, tens of minutes: adds stress, power and bandwidth. Needs idle GPUs
dcgmi diag -r 4                  # ACTIVE, an hour or more: adds the long memory tests
```

Read the result column for each test: pass, warn, fail or skip. A skip is not a pass. Ask why it skipped.

## The BMC (read-only)

```bash
sudo ipmitool sel elist          # the hardware event log with timestamps and sensor names. Read it first when a node is dark
sudo ipmitool sel info           # how full the log is, and when it was last added to
sudo ipmitool sdr type Temperature   # every temperature sensor and its status
sudo ipmitool sensor             # every sensor with its thresholds
sudo ipmitool chassis status     # power state and last power event
ipmitool -I lanplus -H <bmc> -U <user> sel elist   # the same log from another host when the node is down
```

## Collect a bundle (writes one file)

```bash
sudo nvidia-bug-report.sh        # writes nvidia-bug-report.log.gz in the current directory. Attach it to the ticket
dmesg -T > dmesg.txt             # the whole kernel log, not the one line you liked
nvidia-smi -q > smi.txt          # full GPU state at this moment
sudo ipmitool sel elist > sel.txt
```

Collect before you reset or reboot anything. The reboot is what erases the evidence.

## Commands that change state

Know these so you can recognise them. Do not run them on a node with a job on it.

```bash
nvidia-smi -r -i <id>            # CHANGES STATE: resets the GPU. It must be idle. Applies pending row remaps
nvidia-smi -pm 1                 # CHANGES STATE: persistence mode on. Keeps the driver loaded between jobs
nvidia-smi -pl <watts>           # CHANGES STATE: sets the power limit
nvidia-smi -e 1                  # CHANGES STATE: turns ECC on. Needs a reboot to take effect
nvidia-smi -c <mode>             # CHANGES STATE: sets the compute mode
dcgmi health -s a                # CHANGES STATE, mildly: turns on all background health watches
sudo ipmitool sel clear          # CHANGES STATE: wipes the event log. Save it first
sudo ipmitool chassis power cycle    # CHANGES STATE: hard power cycle. Any job dies
```

## Gotchas

1. **Count first.** Eight GPUs fitted and seven listed is a complete finding. Do not read counters on the seven until you know where the eighth went.
2. **`lspci` and `nvidia-smi` can disagree.** On the bus but not in `nvidia-smi` is a driver or firmware problem. Not on the bus is hardware, power or the slot.
3. **Volatile counters reset when the driver unloads.** Without persistence mode or the persistence daemon, that happens whenever the last client exits. Read the aggregate counts as well.
4. **A pending row remap is routine.** One remap is not a reason to pull a card. A remap failure is.
5. **Some Xid numbers are the application's fault.** 13 and 31 usually are. Check the job before you blame the card.
6. **A throttled GPU is not broken.** It is protecting itself. Swapping it fixes nothing. Find the heat or the power cap.
7. **GPU index is not stable.** Index order can change between boots. Use the UUID or the PCI address in tickets.
8. **The `(downgraded)` tag shows on the device, not the slot.** And a healthy link prints no tag at all on recent versions of `lspci`.
9. **If the kernel log is quiet, ask the BMC.** Firmware can keep PCIe error reporting for itself, and then the errors only appear in the event log.
10. **Diagnostics in production are online tests.** A vendor return usually needs their separate offline diagnostic.

{{< remember >}}
- **Outside in.** Bus, driver, kernel log, memory, links, BMC.
- **Count the GPUs before anything else.**
- **Read the Xid number and the lines round it.** The group tells the story.
- **Pending remap is fine, failed remap is not.**
- **Collect before you reset.** The reboot erases the evidence.
{{< /remember >}}

## Go deeper

- [nvidia-smi documentation](https://docs.nvidia.com/deploy/nvidia-smi/index.html). Every option and query field.
- [NVIDIA Xid errors reference](https://docs.nvidia.com/deploy/xid-errors/index.html). What each number means.
- [NVIDIA DCGM documentation](https://docs.nvidia.com/datacenter/dcgm/latest/). Health watches and the diagnostic levels.
- [GPU and RDMA cluster debugging on Linux](/posts/gpu-rdma-cluster-debugging-on-linux/). My longer post, with sample output for most of these commands.
