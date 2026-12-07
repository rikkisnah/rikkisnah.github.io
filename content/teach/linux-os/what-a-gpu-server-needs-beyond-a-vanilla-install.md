---
title: "What a GPU Server Needs Beyond a Vanilla Install"
date: 2026-11-17T09:00:00-08:00
difficulty: "Medium. A list question that turns into a debugging question"
tags: ["Linux and OS", "GPU", "Drivers", "DKMS", "CUDA", "Firmware"]
summary: "A fresh Linux install sees the GPUs as unknown PCIe devices and nothing more. Seven layers have to be added, in order, and every layer must match the one below it. Learn the layers, the one command that proves each is alive, and why a mismatch gives you a slow node and no error."
mermaid: true
draft: false
---

## The question

The operating system is installed and you can SSH in. What else does this server need before the GPUs and the GPU-to-GPU links do useful work? Why is a plain install not enough?

## Explain it to a ten-year-old

You buy a racing car and it arrives on a lorry. It has an engine and four wheels, so it is a car. It still cannot race. It needs the right fuel, tyres that fit this track, a radio so the driver can hear the pit crew, and a pit crew who all read the same rule book. If one mechanic has last year's rule book, nothing breaks. The car is just slower, and nobody can say why.

A GPU server after a plain install is the car on the lorry.

```mermaid
flowchart TB
  fw[Matched firmware set<br/>BIOS, BMC, GPU, NIC, switches] --> k[Kernel the vendor supports<br/>plus matching headers]
  k --> drv[GPU kernel driver<br/>rebuilt by DKMS on kernel change]
  drv --> cuda[CUDA libraries<br/>in user space]
  k --> nic[NIC and RDMA driver stack]
  drv --> fab[Fabric manager and<br/>memory-exchange services]
  cuda --> ctr[Container runtime<br/>with GPU access]
  nic --> ctr
  fab --> ctr
  style fw fill:#fed7aa,stroke:#ea580c
```

## The trick

Answer in layers, bottom up, and for each layer give one command that proves it is alive. Then say the word that matters most: matched. Each layer has a version, and the versions are tested together as a set. The interesting failures are never "it is missing". They are "it is there, and it is the wrong one".

## The steps

1. **Kernel.** Use a kernel the GPU vendor supports, with its headers installed. On the Arm-based rack-scale trays the vendor documents a kernel built with 64K memory pages. Check with `uname -r` and `getconf PAGESIZE`, which prints 65536 on such a kernel and 4096 on a standard one.
2. **GPU driver and DKMS.** The driver is a set of kernel modules built against one exact kernel. DKMS rebuilds them when the kernel changes, which only works if the headers for the new kernel are present. The newest GPU generations need the open-source flavour of the kernel modules. The stock `nouveau` driver must be kept out of the way. Check with `dkms status`, `lsmod | grep nvidia` and `cat /proc/driver/nvidia/version`.
3. **CUDA.** The user-space libraries that applications call. The driver sets the newest CUDA version it can serve, so the pair must be compatible. Plain `nvidia-smi` prints both the driver version and the highest CUDA version that driver supports.
4. **NIC driver stack.** The kernel ships a working driver for the common RDMA cards. Fleets usually install the vendor's driver and tools bundle instead, to get matching firmware tools and the newest RDMA features. If it is installed, `ofed_info -s` prints its version. `rdma link show` proves the RDMA devices exist and `ethtool -i <if>` prints the driver and firmware versions. GPUDirect RDMA also needs the piece that lets the NIC driver see GPU memory. See [RDMA Explained](/teach/gpu-ai/rdma-explained/).
5. **Fabric manager.** On a server whose GPUs are joined by switch chips on the board, a fabric manager service on the host must be running, or the GPUs do not form the NVLink fabric. On a rack-scale system that job moves to the switch trays. See [What Runs on the Switch Trays of a 72-GPU Rack](/teach/linux-os/what-runs-on-the-switch-trays/).
6. **Memory-exchange service.** On a rack-scale system a service on each compute node manages which nodes may share GPU memory with which. Without it every node is an island. See [How GPUs Share Memory Across Nodes](/teach/linux-os/how-gpus-share-memory-across-nodes/).
7. **Container runtime GPU access.** Containers do not see GPUs by default. The vendor's container toolkit injects the device files and the driver libraries into the container at start. The test is `nvidia-smi` run inside a container.
8. **Matched firmware set.** BIOS, BMC, GPU firmware, NIC firmware, and on a rack-scale system the switch trays and the top-of-rack switch. The vendor publishes which versions were tested together. Treat that list as part of the software stack.

The symptom that sends you here looks like this:

```
$ nvidia-smi
NVIDIA-SMI has failed because it couldn't communicate with the NVIDIA driver.
Make sure that the latest NVIDIA driver is installed and running.

$ dkms status
nvidia/580.95.05, 6.8.0-71-generic, x86_64: installed

$ uname -r
6.8.0-79-generic
```

Read the kernel version on the `dkms status` line against `uname -r`. They differ. An unattended update installed a new kernel, the node rebooted into it, and the module was only ever built for the old one. The version numbers above are made up. The shape is real and common.

Keep the three parts apart. Mitigation: drain the node, or boot the previous kernel. Root cause: the kernel moved and the headers for it were not there, so DKMS could not rebuild. Durable fix: pin the kernel, ship kernel, headers and driver as one tested image, and run a boot-time check that refuses to join the pool if `nvidia-smi` fails or the GPU count is short.

## In GPU infrastructure

In my day job the question I ask of a slow node is not "is the driver installed". It is "is this node the same as its neighbours". I compare kernel, driver, NIC firmware and BIOS across the rack and look for the one that is different. A node rebuilt after a repair is the usual odd one out, because the replaced part arrived with factory firmware. On a rack-scale system this is sharper. All the trays share one GPU fabric, so one tray on a different firmware level is a problem for the other seventeen. That is why [Design a Rack as One Computer](/teach/gpu-ai/design-a-rack-as-one-computer/) puts firmware consistency at the launch gate.

## What I am listening for

- Layers in order, not a shopping list. Kernel before driver, driver before CUDA.
- A command for each layer. "I would check the driver" is not an answer. `dkms status` and `lsmod` are.
- Whether you know why DKMS exists and what breaks it.
- The word "matched", and an example of what a mismatch looks like: slower, with no error.
- Whether containers come up without a prompt. Most GPU work runs in one.

{{< remember >}}
- **A plain install sees PCIe devices, not GPUs.** Seven layers go on top.
- **Kernel, headers, driver.** DKMS rebuilds the driver only if the headers are there.
- **The fabric and memory-exchange services are part of the stack.** No service, no shared fabric.
- **Matched is the word.** Versions are tested as a set, firmware included.
- **One command per layer.** If you cannot prove it is alive, you have not checked it.
{{< /remember >}}

**With AI on the table.** The assistant will produce the install list. I hand you the output of five commands from two nodes in the same rack, one fast and one slow, and ask you to find the difference. The list is easy. The diff is the job.

## Go deeper

- [NVIDIA Container Toolkit documentation](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/index.html). How a container gets its GPU.
- [NVIDIA open GPU kernel modules](https://github.com/NVIDIA/open-gpu-kernel-modules). The source of the kernel half of the driver, with the supported-GPU notes.
- [Boot a GPU Server From Power-On to Login](/teach/linux-os/boot-a-gpu-server-from-power-on-to-login/). The stages that run before any of this.
- [GPU command cheat sheet](/teach/gpu-command-cheat-sheet/). The checks from this lesson on one page.
