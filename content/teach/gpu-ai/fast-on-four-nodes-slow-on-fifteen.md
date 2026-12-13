---
title: "Fast on Four Nodes, Slow on Fifteen"
date: 2026-12-08T09:00:00-08:00
difficulty: "Hard. The numbers in the question tell you where to look"
tags: ["GPU", "RDMA", "RoCE", "NCCL", "Troubleshooting", "GPUDirect", "Performance"]
summary: "A job runs well on four nodes and about 30 percent slower on fifteen, and every link counter is clean. The jump from four to fifteen is the clue: the traffic has left one switch. Learn the order to test in, how to prove GPUDirect RDMA is really on, and why one PCIe setting sends traffic the long way round."
mermaid: true
draft: false
---

## The question

A 15-node RoCE v2 cluster. A job runs fine on 4 nodes. On all 15 it is about 30 percent slower. The link counters are clean. Debug it.

Two questions follow. How do you confirm GPUDirect RDMA is really on? And why does a PCIe ACS misconfiguration cost performance?

## Explain it to a ten-year-old

Four friends sit in one classroom and pass notes across the desks. It is quick. Now fifteen friends play, spread over several classrooms, so most notes go out through the corridor. Nobody drops a note. But the corridor has a few doors, and if everyone is sent through the same door there is a queue while the other doors stand empty. Or one child in one room is slow to pass notes on, and everyone waits for that child. First find out whether the corridor is slow or a child is slow.

```mermaid
flowchart TB
  s[Fine on 4, slow on 15<br/>link counters clean] --> t{Same-leaf pairs versus<br/>cross-leaf pairs}
  t -- only cross-leaf slow --> fab[Fabric<br/>uplink balance,<br/>PFC, ECN, CNP]
  t -- a same-leaf pair is slow --> m[Pairwise matrix<br/>names one node]
  m --> host[On that node<br/>GPUDirect, ACS,<br/>MTU, NIC choice]
  t -- all pairs fast --> lib[Library<br/>ring versus tree<br/>at 15 ranks]
  style t fill:#fed7aa,stroke:#ea580c
```

## The trick

Read the question before you reach for a tool. Clean link counters rule out bad cables and optics. That leaves congestion, path choice and host configuration. The jump from 4 to 15 says where to look first: four nodes fit under one leaf switch, and fifteen do not. At fifteen the traffic uses the uplinks. One test splits the problem in two: pairs under the same leaf against pairs across leaves.

## The steps

1. **Split fabric from host.** Run a bandwidth test between two nodes under one leaf, then between two nodes under different leaves. If only the cross-leaf pair is slow, it is the fabric. If a same-leaf pair is slow, it is a host.
2. **Fabric: are the uplinks balanced?** RoCE flows are few and large. ECMP hashes each flow to one uplink, so several flows can land on one uplink while another sits idle. Compare utilisation per uplink on the leaf switch.
3. **Fabric: read the congestion counters.** These are separate from the link counters. PFC pause frames: `ethtool -S <if> | grep -E 'prio[0-7]_pause'`. ECN marks and congestion notification packets on the NIC: `np_ecn_marked_roce_packets`, `np_cnp_sent` and `rp_cnp_handled` under `/sys/class/infiniband/<dev>/ports/1/hw_counters/`. Many pauses on clean links mean flow control is doing the throttling.
4. **Host: find the slow node.** A collective runs at the speed of its slowest member. Run a pairwise bandwidth matrix across the fifteen. A slow row or column names the node.
5. **Host: four checks on that node.**
   - GPUDirect is really on. See below.
   - ACS is off, so GPU to NIC traffic stays inside the PCIe switch.
   - The MTU is the same end to end. `ip link show <if>` on each host, and the same value on the switch.
   - NCCL picked the right NIC for each GPU. Run with `NCCL_DEBUG=INFO` and read the `NET/IB : Using` line.
6. **Library.** Fifteen is not a power of two. Run `all_reduce_perf` with `NCCL_ALGO=Ring` and then `NCCL_ALGO=Tree` to see whether the algorithm choice explains part of the gap.

I bisect in that order because step 1 is one test and removes half the search.

## How the facts change

**"How do you confirm GPUDirect RDMA is really on?"** Three checks and one proof.

- The peer-memory kernel module is loaded, so the NIC can register GPU memory: `lsmod | grep nvidia_peermem`. Newer stacks use the kernel's dma-buf interface in its place.
- NCCL says so. With `NCCL_DEBUG=INFO` it prints `GPU Direct RDMA Enabled for HCA` or `GPU Direct RDMA Disabled for HCA` for each NIC. "Disabled" with no other error is the whole finding.
- On the PCIe tree, the GPU and its NIC sit under the same switch with ACS disabled. `nvidia-smi topo -m` shows the distance. I want `PIX` or `PXB` between a GPU and its NIC.
- The proof: run `ib_write_bw` from host memory, then the same command with `--use_cuda=<gpu>` from GPU memory. If the GPU memory run reaches line rate too, the direct path works. If it falls far below the host memory run, the fault is between the GPU and the NIC.

**"Why does an ACS misconfiguration cost performance?"** Access Control Services is a PCIe feature. When it is on, traffic between two devices under one PCIe switch is redirected up to the root complex and back. The GPU and the NIC are neighbours, and their traffic now shares the upstream link with everything else on that switch. That shared link is the bottleneck. Nothing errors. The check is `sudo lspci -vvv | grep ACSCtl`: `SrcValid+` on a bridge means ACS may be enabled. On a virtualised host ACS is there for isolation, so the fix belongs to the platform owner.

**"The same-leaf and cross-leaf pairs are both at full speed."** Then no single path is slow and the loss appears only when all fifteen talk at once. Go back to step 2 and step 3 under the full job, and to step 6.

## In GPU infrastructure

"Fast small, slow large" is a familiar shape of performance ticket on a GPU cluster, and it wastes days when people test nodes one at a time. Every single-node test passes because the fault lives in what the nodes share. On the fleet I work on, I ask for the placement first: which leaf each node hangs off. A job that fits under one leaf never exercises the uplinks, so a four-node acceptance test proves nothing about a fifteen-node job. So the pre-job test should run cross-leaf pairs as well as same-leaf pairs. For the general method see [Diagnose a Slow NCCL Job](/teach/gpu-ai/diagnose-a-slow-nccl-job/), and for the network design see [Design the Training Network](/teach/gpu-ai/design-the-training-network/).

## What I am listening for

- The sentence "four nodes fit under one switch, fifteen do not", or a question to me about the topology.
- A diagnosis with an order. A list of every RoCE term is a weaker answer.
- That congestion counters and link counters are different things.
- One test that splits fabric from host, named first.
- For GPUDirect, a proof by measurement on top of the module check.

{{< remember >}}
- **Clean links rule out cables.** What remains is congestion, path choice and host configuration.
- **Four fit under one leaf, fifteen do not.** The uplinks are the new thing.
- **Same-leaf pair against cross-leaf pair.** One test splits fabric from host.
- **GPUDirect: module, NCCL log line, PCIe placement.** Then prove it with a GPU memory bandwidth run.
- **ACS on means the long way round.** Peer traffic goes up to the root complex and shares one upstream link.
{{< /remember >}}

## Go deeper

- [Diagnose a Slow NCCL Job](/teach/gpu-ai/diagnose-a-slow-nccl-job/). The same bisection, starting from a slow job.
- [RDMA Explained](/teach/gpu-ai/rdma-explained/). What RDMA and GPUDirect are, and why the fabric must be lossless.
- [NIC and RDMA command cheat sheet](/teach/nic-and-rdma-cheat-sheet/). The pause, ECN and bandwidth test commands.
- [GPU and RDMA cluster debugging on Linux](/posts/gpu-rdma-cluster-debugging-on-linux/). My longer post. The GPUDirect section has the full checklist.
- [NCCL troubleshooting](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/troubleshooting/gpu_troubleshooting.html). NVIDIA's ACS check.
- [GPUDirect RDMA](https://docs.nvidia.com/cuda/gpudirect-rdma/index.html). NVIDIA's description of the requirements.

**With AI on the table.** The assistant will list every RoCE counter. I give you a fifteen by fifteen bandwidth matrix with one pale row and one pale block, and ask which is the host and which is the fabric.
