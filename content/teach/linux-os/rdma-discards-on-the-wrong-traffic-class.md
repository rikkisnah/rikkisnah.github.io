---
title: "RDMA Discards on the Wrong Traffic Class"
date: 2026-12-05T09:00:00-08:00
difficulty: "Hard. Three faults that look the same until you read them per priority"
tags: ["Linux and OS", "Troubleshooting", "RDMA", "RoCE", "PFC", "Networking"]
summary: "The cable is clean, flow control is on, the switch drops nothing, and the network card still throws packets away. The answer is in which priority is dropping. Learn to tell a marking fault from a headroom fault from a host that cannot drain, and why cable length is a buffer setting."
mermaid: true
draft: false
---

## The question

You found the slow machine. The bit error rate on its link is fine. Priority flow control is on for the lossless class. The switch shows no discards. The NIC shows receive discards. Where do you go next?

Then I add a fact. The lossless class is class 2, and the discards are on class 4. What does that mean?

## Explain it to a ten-year-old

A road has eight lanes. One lane has a guard with a stop sign. When the car park at the end fills up, the guard holds the cars back, so no car in that lane is ever turned away. The other lanes have no guard. If the car park is full, cars in those lanes are pushed off the road. Your school bus was meant to use the guarded lane. Someone put the wrong sticker on it, so it drove down an unguarded lane and got pushed off. The guard did nothing wrong. The sticker did.

```mermaid
flowchart TB
  d[NIC receive discards<br/>clean link, switch drops nothing] --> q{Which priority<br/>is dropping?}
  q -- a class with no PFC --> mark[Marking fault<br/>trust mode, DSCP map,<br/>what the job marks]
  q -- the lossless class,<br/>pauses flowing --> head[Headroom fault<br/>pause came too late<br/>for this cable and speed]
  q -- any class, PCIe<br/>counters rising --> host[Host cannot drain<br/>NIC PCIe link is degraded]
  style mark fill:#fed7aa,stroke:#ea580c
```

## The trick

A total discard count hides the answer. Read the counters per priority. Flow control protects one class, so the first thing to learn is which class is dropping. Drops on an unprotected class mean the RDMA traffic is in the wrong class. Drops on the protected class mean the pause arrived too late. Those two faults have different fixes, and more buffer cures only the second.

## The steps

The interface name is an example. Class 2 is the lossless class in this question. Use yours.

1. **Read per priority, twice.** I run this a minute apart and work with the difference.

```
$ ethtool -S ens1f0np0 | grep -E 'prio[0-7]_(discards|pause)|rx_out_of_buffer|rx_buffer_passed_thres_phy'
     rx_out_of_buffer: 0
     rx_buffer_passed_thres_phy: 0
     rx_prio2_discards: 0
     rx_prio2_pause: 310
     tx_prio2_pause: 122
     rx_prio4_discards: 48213
     rx_prio4_pause: 0
     tx_prio4_pause: 0
```

The numbers here are made up. `rx_prioN_discards` counts frames dropped at the port for lack of buffer, per priority. `tx_prioN_pause` is this NIC asking the switch to stop. `rx_out_of_buffer` is a different fault: the receive queue had no software buffers, so the host side is short. In this output class 2 is quiet and class 4 is dropping with no pauses at all.

2. **Case one: the drops are on a class with no PFC.** The RDMA traffic is landing in class 4. This is a classification fault. Nothing is congested. I check five places where the mark can go wrong.
   - The NIC trust mode. `mlnx_qos -i <if>` prints whether the card trusts PCP or DSCP, and the PFC enabled row.
   - The DSCP to priority map on the NIC, which `mlnx_qos` sets with `--dscp2prio`.
   - What the job marks. NCCL sets the traffic class with `NCCL_IB_TC`. A common value is 106, which is DSCP 26.
   - A switch that rewrites DSCP on the way.
   - A VLAN tag that was stripped, so the PCP bits are gone and a card that trusts PCP has nothing to read.

   Fix the marking and the map. Then check again that the switch's lossless priority matches the NIC's.

3. **Case two: the drops are on the lossless class, with pauses flowing.** The pause arrived too late. A pause frame is sent when the buffer reaches the xoff threshold. After that, bytes keep arriving: the ones already on the wire in both directions, plus the ones sent while the far end reacts. All of them must fit in the space above the threshold. That space is the headroom. `mlnx_qos` takes the cable length in metres as `--cable_len` and derives the threshold from it. It also takes buffer sizes with `--buffer_size` and the priority to buffer map with `--prio2buffer`. A longer cable or a faster link holds more bytes in flight and needs more headroom. With any option beyond `-i`, `mlnx_qos` changes state, so treat those as changes to a live node.

4. **Case three: the host cannot drain.** If the NIC's PCIe link has trained below its full speed or width, the card cannot move packets to host memory fast enough and they pile up behind it. The counters `outbound_pci_stalled_rd`, `outbound_pci_stalled_wr`, `outbound_pci_buffer_overflow` and `rx_pci_signal_integrity` climb. That case has its own lesson: [The PCIe Link Is Degraded: Which NIC Counters Move?](/teach/linux-os/the-pcie-link-is-degraded-which-nic-counters-move/).

5. **Verify after the fix.** Two readings under load. The discard counter on every class stays flat, and pauses on the lossless class are occasional.

## How the facts change

- **"How do you confirm the DSCP end to end?"** Capture the RoCE packets with `tcpdump` and read the DSCP field, or read the switch's QoS counters per DSCP. The mark must be the same when it leaves the sender, crosses each switch and reaches the receiver.
- **"Why not turn PFC on for every class?"** Pauses spread upstream and can deadlock, and a paused queue blocks everything behind its head. Lossy classes exist on purpose.
- **"Where does ECN fit?"** DCQCN marks packets at a threshold lower than xoff, so senders slow down before any pause fires. Pauses are the rare backstop.
- **"The discards started the day a cable was replaced."** Case two. The new cable or transceiver has a different length and the headroom was set for the old one. Check it after every cable or transceiver change.

## In GPU infrastructure

RDMA assumes the network does not drop. A lossy RoCE fabric is slower than plain TCP, and a collective waits for its slowest member, so discards on one node slow the whole job. See [RDMA Explained](/teach/gpu-ai/rdma-explained/). On the fleet I work on, the marking fault usually appears after a change: a replaced card with factory settings, or a host image where the trust mode was never applied. Trust and PFC settings made with `mlnx_qos` do not survive a reboot, so "it worked yesterday" is a real failure mode here. The durable fix is a check in the pre-job test that reads trust mode, the PFC row and the cable length setting, and compares them with a healthy neighbour.

## What I am listening for

- Per-priority counters before any theory.
- The words "wrong class" within a minute of hearing class 2 and class 4.
- That more buffer does nothing for a marking fault.
- Headroom explained as bytes in flight after the pause is sent, with cable length and speed as the inputs.
- ECN first, pause as the backstop.

{{< remember >}}
- **Read discards per priority.** The class that drops names the fault.
- **Drops on an unprotected class are a marking fault.** Trust mode, DSCP map, what the job marks, what the switch rewrites.
- **Drops on the lossless class mean the pause came too late.** Headroom is too small for the cable and the speed.
- **Cable length is a buffer setting.** Re-check it after any cable or transceiver change.
- **ECN slows senders first.** Pauses are the backstop.
{{< /remember >}}

**With AI on the table.** The assistant will define PFC, ECN and headroom. I paste two `ethtool -S` readings a minute apart, with discards on one priority and pauses on another, and ask which of the three faults it is and what you would change first. You have one minute.

## Go deeper

- [mlx5 ethtool counters](https://docs.kernel.org/networking/device_drivers/ethernet/mellanox/mlx5/counters.html). The kernel's definition of every counter in step 1 and step 4.
- [NIC and RDMA command cheat sheet](/teach/nic-and-rdma-cheat-sheet/). The pause, ECN and congestion notification counters on one page.
- [A Link Is Flapping on an RDMA Network](/teach/linux-os/a-link-is-flapping-on-an-rdma-network/). The physical-layer checks that come before this lesson.
- [GPU and RDMA cluster debugging on Linux](/posts/gpu-rdma-cluster-debugging-on-linux/). My longer post, with this scenario in the worked examples.
