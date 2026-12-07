---
title: "A Link Is Flapping on an RDMA Network"
date: 2026-11-22T09:00:00-08:00
difficulty: "Medium. A real ticket, with a fixed order of checks"
tags: ["Linux and OS", "Troubleshooting", "RDMA", "Networking", "RoCE", "InfiniBand"]
summary: "A link that goes down and comes back, again and again. Each flap stalls every job that uses it, and between flaps everything looks fine. Learn the four counters to read, how to tell a tired cable from a bad port from a firmware bug, and why the swap test settles the argument."
mermaid: true
draft: false
---

## The question

A training job keeps stalling for a few seconds at a time. The network team says one link on one node is flapping. You have a shell on the node. Find out whether it is the cable, the port, or the firmware, and tell me what you do about it.

## Explain it to a ten-year-old

A garden hose with a loose connector. Most of the time water flows. Every so often the connector pops off, water sprays, and you push it back on. If you look at the hose between pops, it looks fine. So you do not stare at the hose. You count: how many times has it popped today? Is water dripping at the joint even when it is on? Then you find the bad part by swapping. Put a different hose on the same tap. If the popping stops, it was the hose. If it carries on, it is the tap.

```mermaid
flowchart TB
  f[Link flaps] --> c[Count it<br/>link down counter, twice]
  c --> e{Errors rising<br/>between flaps?}
  e -- yes --> phys[Physical layer<br/>cable, optic, connector]
  e -- no --> q{Many links flapping<br/>at the same moment?}
  q -- yes --> fw[Firmware, switch<br/>or a config push]
  q -- no --> swap[Swap test]
  phys --> swap
  swap --> r{Fault follows<br/>the cable?}
  r -- yes --> cab[Replace cable or optic]
  r -- no --> port[NIC port or switch port]
  style swap fill:#fed7aa,stroke:#ea580c
```

## The trick

A flap is an event, so a single look tells you nothing. Read counters twice, a known time apart, and work with the difference. Then separate two kinds of error. Raw errors that the link corrected are normal on a fast link. Errors that got through after correction, and the count of times the link went down, are the fault. Last, do not argue about which part is bad. Swap one part and see whether the fault moves.

## The steps

Cheapest and widest first. The device and interface names are examples.

1. **Is it up right now, and at what speed?** I suspect a link that retrained slower, so I run `rdma link show` and `ethtool <if>`. I read `state` and `physical_state`, then `Speed` and `Link detected`. I expect `ACTIVE`, `LINK_UP`, the full speed, and `yes`. On InfiniBand, `ibstat` shows the same pair as `State` and `Physical state`. Down with Polling means no partner is answering: cable, optic or the far port.
2. **How often does it flap, and when?** I run `dmesg -T | grep -i -E 'link (up|down)'`. I read the timestamps. I expect either a steady drip all day, which says physical, or a burst at one moment, which says an event such as a firmware push or a switch reboot.
3. **Count flaps and errors.** I run `ethtool -S <if>` twice, a minute apart, and read these four.

```
$ ethtool -S ens1f0np0 | grep -E 'link_down_events_phy|symbol_err|corrected_bits|crc_errors'
     link_down_events_phy: 14
     rx_pcs_symbol_err_phy: 2210
     rx_corrected_bits_phy: 8842211
     rx_crc_errors_phy: 27
```

`link_down_events_phy` is the flap count. `rx_corrected_bits_phy` rising is the error correction doing its job. `rx_pcs_symbol_err_phy` and `rx_crc_errors_phy` rising mean errors got past it. I expect the last two to stay flat on a healthy link. The numbers here are made up.

4. **Read the physical layer.** I run `mlxlink -d <dev> -c -m`. The `-c` adds the counters and bit error rates, the `-m` adds the cable or optic module.

```
Physical Counters and BER Info
------------------------------
Time Since Last Clear [Min]     : 1432.6
Effective Physical Errors       : 318
Effective Physical BER          : 2E-13
Raw Physical Errors Per Lane    : 91,88,10477,95
Raw Physical BER                : 6E-9
Link Down Counter               : 14
Link Error Recovery Counter     : 3
```

I read three things. Effective Physical Errors: I expect zero, because these are errors after correction. Link Down Counter: I expect zero since the last clear. Raw errors per lane: I expect the lanes to look alike. Here lane 3 is a hundred times worse than its siblings, which points at one fibre or one pin, not at software.

5. **Read the optic.** I run `ethtool -m <if>`. I read receive power per lane and temperature against the warning thresholds printed beside them. Receive power near the low threshold on one lane is a dirty or bent fibre.
6. **Read the far end.** A link has two ends, and the fault can be at either one. On InfiniBand, `perfquery` can read a remote port: `SymbolErrorCounter` points at this cable, `LinkDownedCounter` counts real flaps, and `LinkErrorRecoveryCounter` is the early warning. On Ethernet, ask for the switch port counters or use the switch telemetry.
7. **Cable, port or firmware.** Check `ethtool -i <if>` for the firmware version and compare it with a healthy neighbour. Then the swap test. Move the suspect cable to a known-good port pair. If the errors follow the cable, replace the cable or optic. If they stay with the NIC port, it is the card. If they stay with the switch port, it is the switch. If links on many nodes flap at the same second, stop swapping parts: that is firmware, a switch, or a config change.

Keep the three parts apart. Mitigation: take the node or that one rail out of service so jobs stop stalling. Root cause: the part the swap test convicts, with the counters as evidence. Durable fix: an alert on the flap counter and on effective errors, and a link check in the pre-job test.

## How the facts change

- **"The counters are all zero."** Someone cleared them, or the driver reloaded. Check `Time Since Last Clear` in `mlxlink`. Take two readings ten minutes apart under load before you call the link clean.
- **"You replaced the cable and it still flaps."** The swap test now points at a port. Read the far end. Check both ends for firmware that differs from the neighbours, and check whether the port sits on a switch that has other flapping ports.
- **"It only flaps in the afternoon."** Environment. Read the module temperature in `ethtool -m` and the BMC temperature sensors, and line the flaps up against inlet temperature.
- **"Forty links flapped at 02:10."** Not forty cables. Find what they share: one switch, one firmware wave, one config push. This is now [Investigate a Fleet-Wide Problem](/teach/linux-os/investigate-a-fleet-wide-problem/).

## In GPU infrastructure

One flapping link is expensive out of all proportion. A collective such as all-reduce waits for its slowest member, so one link stalling for three seconds stalls every GPU in the job for three seconds. See [All-Reduce Explained](/teach/gpu-ai/all-reduce-explained/). On the fleet I work on, a marginal link is the single most common answer to "the job is slow and nothing is broken". The cure I trust is boring. Record link error rates at burn-in, alert on change, and pull a cable at the first sign of effective errors. A link that recovers is tired. Replace it before it fails.

## What I am listening for

- Two readings and a difference. One snapshot of a counter is not evidence.
- That corrected errors are normal and uncorrected ones are not.
- A lane that stands apart from its siblings, spotted without help.
- The swap test, named as the way to end the argument.
- "Many at once" recognised as a different problem from "one all day".

{{< remember >}}
- **Count, wait, count again.** The difference is the evidence.
- **Corrected errors are the design working.** Effective errors and link-down counts are the fault.
- **One bad lane means one bad fibre or pin.**
- **Swap one part.** The fault follows the guilty one.
- **Many links at one moment is not a cable.** Look for what they share.
{{< /remember >}}

**With AI on the table.** The assistant will explain every counter. I paste two `mlxlink` outputs taken an hour apart from each end of one link and ask which end you would send a technician to. You have one minute.

## Go deeper

- [mlx5 ethtool counters](https://docs.kernel.org/networking/device_drivers/ethernet/mellanox/mlx5/counters.html). The kernel's definition of every counter in step 3.
- [ethtool(8)](https://man7.org/linux/man-pages/man8/ethtool.8.html) and [rdma(8)](https://man7.org/linux/man-pages/man8/rdma.8.html). The two vendor-neutral tools.
- [NIC and RDMA command cheat sheet](/teach/nic-and-rdma-cheat-sheet/). Every command in this lesson on one page.
- [GPU and RDMA cluster debugging on Linux](/posts/gpu-rdma-cluster-debugging-on-linux/). My longer post, with the cables and optics layer in full.
