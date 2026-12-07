---
title: "How GPUs Share Memory Across Nodes"
date: 2026-11-19T09:00:00-08:00
difficulty: "Hard. The follow-up that separates reading from understanding"
tags: ["Linux and OS", "GPU", "NVLink", "RDMA", "Memory", "Rack-Scale"]
summary: "In a rack-scale system a GPU on one server can read memory on a GPU in another server. Two different things make that work, and people blur them. A service decides who may share with whom. The hardware carries the bytes. Know which is which, and know where the network card still does the job."
mermaid: true
draft: false
---

## The question

In a 72-GPU rack, how does a GPU in one node access memory that belongs to a GPU in another node? What does the memory-exchange service do, and what does it not do? And is GPUDirect RDMA still needed on such a rack?

## Explain it to a ten-year-old

A big library with many rooms. You want a book from another room. There are two separate things going on. First, a librarian at the desk checks your card, looks up which shelf the book is on, and gives you a slip that says you may fetch it. That happens once. Second, you walk down the corridor and fetch the book, as many times as you like, without going back to the desk. The librarian never carries a single book. The corridor never checks a single card.

The librarian is the memory-exchange service. The corridor is the GPU fabric.

```mermaid
flowchart LR
  subgraph n1["Node A"]
    a[Application] --> s1[Memory-exchange service]
    g1[GPU on node A]
  end
  subgraph n2["Node B"]
    s2[Memory-exchange service]
    g2[GPU memory on node B]
  end
  s1 -. control path, handles and permission .-> s2
  g1 == data path, loads and stores ==> g2
  style s1 fill:#fed7aa,stroke:#ea580c
  style s2 fill:#fed7aa,stroke:#ea580c
```

## The trick

Split the answer into a control path and a data path, and say out loud which is which. The service is control only. It runs on the CPU, it is slow, and it is used at setup. The data path is hardware. It runs at the full speed of the link and no host software touches the bytes. Every wrong answer to this question comes from putting software in the data path.

## The steps

1. **Start with one node.** Inside a single server, one GPU can already read another GPU's memory directly over the GPU links. The application asks the driver to map the peer's memory, and after that a read is just a read. The existing lesson [NVLink versus PCIe](/teach/gpu-ai/nvlink-vs-pcie/) covers this road.
2. **Now cross a node boundary.** In a rack-scale system the GPU links run through switch trays, so a GPU on node A has a physical path to a GPU on node B. See [What Runs on the Switch Trays of a 72-GPU Rack](/teach/linux-os/what-runs-on-the-switch-trays/). The hardware path exists. What is missing is agreement: two different operating systems and two different driver instances have to agree that this memory on B may be mapped on A.
3. **The memory-exchange service is that agreement.** A daemon runs on every compute node in the domain. The daemons know about each other from a shared list of nodes. When an application on B exports a piece of GPU memory, it gets a handle. When an application on A imports that handle, the services on both sides check it and the drivers set up the mapping. The vendor's documents call this the IMEX service.
4. **Access control lives here too.** The service groups nodes into domains and offers separate channels, so two tenants in the same rack cannot import each other's memory. That is the isolation boundary for shared GPU memory, which is why the service is a security component and not just plumbing.
5. **Then the data flows without it.** After the mapping exists, loads and stores travel from GPU to switch chip to GPU. The fabric handles routing, flow control and error recovery at the link level, in hardware. Nothing is wrapped in packets by host software, and no kernel network stack is involved. This is why it runs at line rate.
6. **What breaks without the service.** Each node still works on its own. Jobs inside one node are fine. A job that expects to span nodes over the GPU fabric fails at start, or falls back to the network cards and runs slower. I suspect this when a multi-node job is slow and single-node tests are clean. I run `systemctl status nvidia-imex` on each node and I expect active and running everywhere, with the same node list in the configuration on all of them.
7. **Where GPUDirect RDMA still applies.** The GPU fabric ends at the edge of the domain. Anything that leaves the rack, to another rack or to storage, goes out through the network card. GPUDirect RDMA is what lets that card read and write GPU memory directly, with no copy through host memory. So a rack-scale system uses both: the GPU fabric inside the domain, and RDMA with GPUDirect between domains. The existing lesson [RDMA Explained](/teach/gpu-ai/rdma-explained/) covers the second half.

A simple table to say out loud:

| Traffic | Path | Who sets it up | Who carries the bytes |
|---|---|---|---|
| GPU to GPU, same node | GPU links | The driver | GPU hardware |
| GPU to GPU, same rack, other node | GPU links through switch trays | Memory-exchange service plus fabric manager | GPU and switch hardware |
| GPU to another rack | Network card, RDMA | The application and the RDMA stack | NIC, with GPUDirect reading GPU memory |
| GPU to storage | Network card | The storage client | NIC, optionally direct to GPU memory |

The collectives library makes this choice for you. Inside the domain it uses the GPU links. Across domains it uses the network cards. That is why a broken control path does not produce an error. The library finds the GPU path unavailable, picks the other road, and the job runs slower.

Keep the three parts apart for the fault in step 6. Mitigation: run the job inside one node, or let it use the network path, and tell the user it will be slower. Root cause: the service is down on one node, or the node lists disagree, or a firmware mismatch kept the fabric from completing. Durable fix: a pre-job check that the service is active on every node of the allocation and that all GPUs report the same domain IDs.

## In GPU infrastructure

On the fleet I work on, the tell for this class of fault is a job that is fast on four GPUs and slow on eight, when the eight span two trays. Every single-node test passes. Engineers then spend a day on the network cards, which are innocent, because the job quietly fell back to them. I now check the fabric state and the memory-exchange service before I look at any network counter on a rack-scale system. It takes a minute, and it removes the most confusing failure first. The second thing I learned is to treat that service's configuration as part of rack identity. When a tray is replaced, its entry in the node list has to be right, or the new tray is a healthy island.

## What I am listening for

- The words "control path" and "data path", or the same idea in your own words.
- That the service handles export, import and permission. It does not move data.
- That the hardware carries loads and stores at line rate, with no software packet wrapping.
- That GPUDirect RDMA is still in use, for everything that crosses the domain boundary.
- What the user sees when the service is down. A fallback that is slow and silent is the right answer.

{{< remember >}}
- **Librarian and corridor.** The service grants access, the fabric carries the bytes.
- **Control path is software, once.** Export a handle, import a handle, check permission.
- **Data path is hardware, always.** Loads and stores over the GPU links at line rate.
- **The service is also the isolation boundary.** Domains and channels keep tenants apart.
- **GPUDirect RDMA still matters.** It is the road out of the rack.
{{< /remember >}}

**With AI on the table.** The assistant will explain export and import. I tell you a two-tray job runs at a third of the expected speed, every link is active, and the network card counters are busy when they should be idle. Tell me what happened and the one command that confirms it.

## Go deeper

- [CUDA C++ Programming Guide](https://docs.nvidia.com/cuda/cuda-c-programming-guide/). The sections on peer-to-peer access and inter-process sharing of GPU memory.
- [NCCL user guide](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/index.html). How the collectives library chooses between GPU links and the network.
- [GPU and RDMA cluster debugging on Linux](/posts/gpu-rdma-cluster-debugging-on-linux/). My longer post. The GPUDirect section shows how to prove the direct path with two runs.
