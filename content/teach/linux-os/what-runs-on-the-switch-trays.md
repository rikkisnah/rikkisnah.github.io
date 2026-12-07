---
title: "What Runs on the Switch Trays of a 72-GPU Rack"
date: 2026-11-18T09:00:00-08:00
difficulty: "Hard. A depth probe for people who say they know rack-scale systems"
tags: ["Linux and OS", "GPU", "NVLink", "Rack-Scale", "Fabric Manager"]
summary: "A rack-scale GPU system has two kinds of tray. Compute trays hold the CPUs and GPUs. Switch trays hold the chips that join every GPU to every other. The switch trays are small computers with their own operating system, and the software on them decides whether your 72 GPUs are one machine or eighteen strangers."
mermaid: true
draft: false
---

## The question

Eighteen GPU servers are built into one rack of 72 GPUs. What sits between them? How many switch trays are there, what is inside one, and what software runs on it? Then: from a compute node, how do you check that the node has really joined the rack's GPU fabric?

## Explain it to a ten-year-old

An old telephone exchange. Every house has a phone, but the phones are not wired to each other. Every wire goes to a room in the middle of town where operators sit at switchboards. The operators connect any phone to any other. The houses are the compute trays. The room is the switch trays. And there is one supervisor in that room who keeps the list of which phone is on which socket and who is allowed to call whom. If the supervisor is away, every wire is still plugged in and no call connects.

The supervisor is the fabric manager.

```mermaid
flowchart TB
  subgraph rack["One rack, one GPU fabric"]
    c1[Compute tray 1<br/>4 GPUs] --- sw
    c2[Compute tray 2<br/>4 GPUs] --- sw
    c18[Compute tray 18<br/>4 GPUs] --- sw
    sw[9 switch trays<br/>switch chips, own controller, own OS]
  end
  fm[Fabric manager software<br/>runs on the switch trays] --> sw
  host[From any compute node<br/>link state and domain IDs] -.-> c1
  style sw fill:#fed7aa,stroke:#ea580c
```

## The trick

Draw two kinds of box and never mix them up. A compute tray runs your workload. A switch tray runs no workload at all. It is network equipment that happens to live in the same rack: it has switch chips, a management controller, and its own operating system. Once you see it as a switch, the rest of the answer follows: it needs firmware, it needs a control plane, and it has its own failure domain.

## The steps

Say the contrast first. It frames everything after it.

| | Compute tray | Switch tray |
|---|---|---|
| Holds | CPUs, GPUs, network cards | Switch chips for the GPU links |
| Runs | Linux and your workload | A network operating system and the fabric manager |
| You reach it | SSH, and its BMC | Its own management controller, out-of-band |
| If it fails | The rack loses 4 GPUs | Every GPU pair in the rack loses some bandwidth |

1. **Count the trays.** In the public reference design for this class of rack there are 18 compute trays and 9 switch trays. Each compute tray has 4 GPUs and 2 CPUs, which gives 72 GPUs. The switch trays sit in the middle of the rack. A copper cable spine at the back joins every compute tray to every switch tray. No optics are involved inside the rack.
2. **Inside a switch tray.** Switch chips for the GPU links (the public documents describe two per tray, so about 18 in the rack), a management controller of its own that you reach out-of-band, and a small CPU running a network operating system. It has power, cooling and firmware like any other tray.
3. **What runs on it.** The fabric management software. It discovers every link, works out the topology, programs the routes into the switch chips, and decides which GPUs belong to which domain or partition. It also collects telemetry from the switch ports. In the vendor's documents this is the NVLink management software. Think of it as doing for the GPU fabric what a subnet manager does for InfiniBand.
4. **Contrast with an 8-GPU server.** There the switch chips are on the server's own baseboard, the domain is one node, and the fabric manager is a service on the host. Scale that idea up to a rack and the fabric manager has to move off the host, because no single host owns the fabric any more.
5. **Check link state from the host.** I suspect a link is down, so I run `nvidia-smi nvlink -s` on the compute node. I read every link line for each GPU. I expect every link to show a speed. A link that prints inactive is the finding. Then `nvidia-smi nvlink -e` for the error counters on the links that are up. The existing lesson [NVLink versus PCIe](/teach/gpu-ai/nvlink-vs-pcie/) covers what these links are for.
6. **Check domain membership from the host.** I suspect a tray has not joined, so I run `nvidia-smi -q` and read the fabric section for each GPU. I expect the state to say the fabric setup completed with success, and I expect the cluster ID and the partition ID to be identical on every GPU in the rack.

```
$ nvidia-smi -q | grep -A 4 "Fabric"
    Fabric
        State                             : Completed
        Status                            : Success
        CliqueId                          : 4000
        ClusterUUID                       : 0f1e2d3c-aaaa-bbbb-cccc-0123456789ab
```

The values are made up and the exact labels move a little between driver versions. What you read does not change: a state that is not completed means the fabric manager has not finished with this GPU, and an ID that differs from the neighbours means this tray is in a different domain from the rest of the rack. Run the same command across all 18 nodes and count the distinct IDs. The answer you want is one.

7. **Firmware order.** The switch trays, the compute trays and the top-of-rack switch are released as a matched set. The public rack documents update switch trays before compute trays. Never run mixed versions inside one domain for longer than the update itself takes.

Keep the three parts apart when a tray has not joined. Mitigation: mark the rack degraded so no job that needs all 72 GPUs lands on it. Root cause: usually one of three things, a seating or cable fault at the spine, the fabric manager not running or not finished, or a firmware mismatch between that tray and the switch trays. Durable fix: make "one distinct domain ID across the rack, all links active" a gate that runs before every hand-over.

## In GPU infrastructure

The mistake I see on real racks is treating the switch trays as passive metal. Nobody logs in to them, so nobody watches them. Then a switch tray reboots, the fabric manager recomputes routes, and every job in the rack stalls for a moment with no error on any compute node. On the fleet I work on, switch trays are inventory items with firmware versions, health checks and an owner, the same as compute trays. A rack with eight healthy switch trays out of nine is not a healthy rack with a spare. It is a rack with less bandwidth between every pair of GPUs. [Design a Rack as One Computer](/teach/gpu-ai/design-a-rack-as-one-computer/) covers the control plane built on top of this.

## What I am listening for

- The two numbers, 18 and 9, without hesitation, and what is in each kind of tray.
- That a switch tray has its own operating system and its own management controller. It is a managed device, not a cable.
- That the fabric manager is a control plane. It sets up routes. It does not carry data.
- A command, and the field you read, for link state and for domain membership.
- Honesty at the edge. If you have not logged in to a switch tray, say what you know from the documents and stop there.

{{< remember >}}
- **Two kinds of tray.** 18 compute, 9 switch, joined by a copper spine.
- **A switch tray is a small computer.** Switch chips, its own controller, its own OS.
- **The fabric manager runs there.** It discovers links, programs routes and sets domains.
- **Check from the host.** `nvidia-smi nvlink -s` for links, the fabric section of `nvidia-smi -q` for membership.
- **One domain ID across the rack.** Two distinct values is the fault.
{{< /remember >}}

**With AI on the table.** The assistant knows the tray counts. I give you the fabric section from all 18 nodes, where 17 share one ID and one node shows a state that never completed. Tell me the three causes you would rank and the one check that separates them.

## Go deeper

- [NVIDIA GB200 NVL72](https://www.nvidia.com/en-us/data-center/gb200-nvl72/). The public page for this class of rack, with the tray counts.
- [nvidia-smi documentation](https://docs.nvidia.com/deploy/nvidia-smi/index.html). The reference for the `nvlink` subcommand and the query output.
- [How GPUs Share Memory Across Nodes](/teach/linux-os/how-gpus-share-memory-across-nodes/). What the fabric is used for once it is up.
- [GPU command cheat sheet](/teach/gpu-command-cheat-sheet/). The link checks on one page.
