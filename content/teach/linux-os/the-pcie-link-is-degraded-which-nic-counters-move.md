---
title: "The PCIe Link Is Degraded: Which NIC Counters Move?"
date: 2026-12-06T09:00:00-08:00
difficulty: "Medium. A short question with an exact answer"
tags: ["Linux and OS", "Troubleshooting", "PCIe", "RDMA", "Networking"]
summary: "A network card whose PCIe link trained at half its width looks like a network problem. The cable is clean and the card still drops packets. Learn the handful of counters that say the slow part is between the card and the host, and how to confirm it from the NIC side and the GPU side."
mermaid: true
draft: false
---

## The question

Suppose the PCIe link status on a NIC is wrong: the link trained at a lower speed or a narrower width than the card supports. Which counters on the NIC would be going up? Then tell me how you confirm it, from the NIC side and from the GPU side.

## Explain it to a ten-year-old

A parcel depot has a wide front door and a back door with sixteen conveyor belts into the warehouse. Today only eight belts are running. Lorries keep arriving at the front at full speed. The parcels pile up inside the depot, and when the floor is full the new ones are turned away. From the street it looks as if the lorries are the problem. The problem is the back door.

```mermaid
flowchart LR
  w[Wire<br/>full speed, clean] --> n[NIC buffer<br/>fills up]
  n --> p[PCIe link<br/>trained below full]
  p --> h[Host memory]
  p -.-> c1[outbound_pci_stalled_rd / wr<br/>outbound_pci_buffer_overflow<br/>rx_pci_signal_integrity]
  n -.-> c2[rx_out_of_buffer<br/>rx_prioN_discards]
  style p fill:#fed7aa,stroke:#ea580c
```

## The trick

A NIC has two links: the cable on the front and the PCIe link on the back. Both have counters. When the back link is slow, the NIC cannot drain to host memory fast enough, so the first counters to move are the PCIe ones, and the receive discards follow as a result. Read the cause before the effect.

## The steps

1. **Read the PCIe counters on the NIC.** I run `ethtool -S <if>` twice, a minute apart, and read these.

```
$ ethtool -S ens1f0np0 | grep -E 'pci|out_of_buffer|prio[0-7]_discards'
     rx_out_of_buffer: 9120
     rx_prio2_discards: 30417
     outbound_pci_stalled_rd: 41
     outbound_pci_stalled_wr: 38
     outbound_pci_buffer_overflow: 2207
     rx_pci_signal_integrity: 16
     tx_pci_signal_integrity: 3
```

The numbers here are made up. `outbound_pci_stalled_rd` and `outbound_pci_stalled_wr` are percentages: the share of the last second the NIC was stalled waiting for PCIe credits. `outbound_pci_buffer_overflow` counts packets dropped because traffic arrives faster than the PCIe bus can take it. `rx_pci_signal_integrity` and `tx_pci_signal_integrity` count physical errors on the PCIe link itself. I expect all of them to sit at zero on a healthy card.

2. **Read the effect.** `rx_out_of_buffer` and the per-priority `rx_prioN_discards` rise because packets queue behind the slow link. These two also rise for other reasons, so they are evidence only next to the PCIe counters.

3. **Confirm from the NIC side.** `ethtool -i <if>` gives the PCI address as `bus-info`. Then I run `sudo lspci -vvv -s <bdf>` and read `LnkSta` against `LnkCap`. On a Gen5 x16 card I expect 32 GT/s and x16. A degraded link says so. The format is real and the values are made up:

```
LnkSta: Speed 8GT/s (downgraded), Width x8 (downgraded)
```

`mlxlink -d <dev> --port_type PCIE -c -e` gives the card's own view of the same link, with its counters.

4. **Confirm from the GPU side.** The GPU has its own PCIe link, and GPUDirect traffic crosses both. I run `nvidia-smi -q -d PCIE` and read the current link generation and width against the maximum, and the replay counter. Current below maximum, or a replay counter that keeps rising, is the same fault on the other device.

5. **Act.** Mitigation: drain the node. Root cause: the kernel documentation's advice for a rising signal integrity counter is to move the card to a different slot to rule out the slot, and to run current firmware and BIOS. Durable fix: compare `LnkSta` with `LnkCap` on every NIC and GPU in the pre-job check, and alert on the PCIe counters.

## How the facts change

- **"`LnkSta` is at full speed and width, and the stall counters still rise."** The link trained properly and is still congested or marginal. Read `rx_pci_signal_integrity` and the GPU replay counter for a link that keeps recovering.
- **"Discards rise and every PCIe counter is zero."** Then the host link is innocent. Read the discards per priority and go to [RDMA Discards on the Wrong Traffic Class](/teach/linux-os/rdma-discards-on-the-wrong-traffic-class/).

## In GPU infrastructure

A link that trained at half width passes every functional test. The device is present, the driver loads, small transfers work. It fails only on throughput, so it surfaces as "this node is slow" weeks later. In my experience `LnkSta` below `LnkCap` explains more slow nodes than any other single check, and it takes one command to read. That is why it belongs in burn-in and in the pre-job check. See [NVLink versus PCIe](/teach/gpu-ai/nvlink-vs-pcie/) for where PCIe sits in the data path.

## What I am listening for

- The PCIe stall and overflow counters named before the discards.
- Cause and effect kept in order: the slow link first, the full buffer second.
- `LnkSta` against `LnkCap`, with the expected speed and width said out loud.
- The GPU side checked without being asked twice.

{{< remember >}}
- **A NIC has two links.** The cable and the PCIe link each have counters.
- **Stall, overflow, signal integrity.** `outbound_pci_stalled_rd`, `outbound_pci_stalled_wr`, `outbound_pci_buffer_overflow`, `rx_pci_signal_integrity`.
- **Discards are the effect.** `rx_out_of_buffer` and `rx_prioN_discards` follow the PCIe counters.
- **Confirm with `LnkSta` against `LnkCap`.** Then `nvidia-smi -q -d PCIE` for the GPU.
{{< /remember >}}

**With AI on the table.** The assistant will list the counters. I paste `ethtool -S` from two nodes, one with discards and PCIe stalls and one with discards alone, and ask which node gets a technician and which gets a config change.

## Go deeper

- [mlx5 ethtool counters](https://docs.kernel.org/networking/device_drivers/ethernet/mellanox/mlx5/counters.html). The kernel's definition of every counter in step 1.
- [lspci(8)](https://man7.org/linux/man-pages/man8/lspci.8.html). It needs root to show the link fields.
- [NIC and RDMA command cheat sheet](/teach/nic-and-rdma-cheat-sheet/) and [GPU command cheat sheet](/teach/gpu-command-cheat-sheet/). The commands in this lesson on two pages.
- [GPU and RDMA cluster debugging on Linux](/posts/gpu-rdma-cluster-debugging-on-linux/). My longer post, with the PCIe layer in full.
