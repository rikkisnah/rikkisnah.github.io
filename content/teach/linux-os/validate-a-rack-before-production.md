---
title: "Validate a Rack Before Production"
date: 2026-11-20T09:00:00-08:00
difficulty: "Hard. Easy to list tests, hard to say what passing means"
tags: ["Linux and OS", "GPU", "Validation", "Rack-Scale", "Monitoring"]
summary: "Three levels of test: the tray, the rack, and between racks. The tests are the easy part. The hard part is the pass line: the exact numbers that mean yes, written down before the run, and the watch you keep afterwards so a rack that passed on Monday is still good on Friday."
mermaid: true
draft: false
---

## The question

A rack of GPU servers has been installed and cabled. How do you decide it is good enough to carry production work? What exactly has to be true for it to pass? And once it is in production, how do you know it is still good?

This lesson is about the pass criteria and the monitoring. The pipeline that runs the tests, with its gates and repair loop, is in [Design a Burn-In Pipeline](/teach/gpu-ai/design-a-burn-in-pipeline/). Read that first. I do not repeat it here.

## Explain it to a ten-year-old

A new school bus. First you check each seat belt clicks. Then you fill every seat and drive round the car park, because a bus can be fine empty and wobble when it is full. Then you drive it on the real road with the other buses. Before any of that, you write down what "fine" means: every belt clicks, no warning light, and it reaches the top of the hill in under two minutes like the other buses do. Without that list, the driver decides by feel, and feel changes when everyone is in a hurry.

And you do not stop checking once the bus is in service. You look at the dashboard every morning.

```mermaid
flowchart TB
  t[Tray level<br/>each GPU, memory, links to the host] -->|pass line| r[Rack level<br/>GPU fabric, all GPUs together]
  r -->|pass line| b[Between racks<br/>network bandwidth on every rail]
  b -->|pass line| prod[Production]
  base[(Golden baseline<br/>per hardware type and firmware)] -.-> t
  base -.-> r
  base -.-> b
  prod --> mon[Monitoring<br/>same signals, all the time]
  mon -. drift .-> t
  style base fill:#fed7aa,stroke:#ea580c
```

## The trick

Two ideas. First, layer the tests so that drilling down stays cheap: when the rack test fails, you already know every tray passed, so you look at what is between the trays. Second, a test without a pass line is a demo. Every measurement is compared with a golden baseline for that exact hardware type and firmware, and the allowed band is written before the run.

## The steps

1. **Tray level.** One compute tray on its own. Health checks first: every GPU present, PCIe links at full width and speed, no pending memory repairs. Then load: a matrix multiply stress on every GPU, and a memory bandwidth test. `dcgmi diag -r 3` covers much of this. I read the result line for each test and expect pass on all of them, and I read the kernel log afterwards for any Xid line.
2. **Rack level.** All trays together. This is the first time the shared GPU fabric is tested. Check that every link is active and that every GPU reports the same domain IDs, as in [What Runs on the Switch Trays of a 72-GPU Rack](/teach/linux-os/what-runs-on-the-switch-trays/). Then run an all-reduce test across every GPU in the rack and read the bandwidth at the large message sizes. [All-Reduce Explained](/teach/gpu-ai/all-reduce-explained/) says why the slowest link sets that number.
3. **Between racks.** Now the network cards and the switches. Test every rail separately with an RDMA bandwidth test, then all rails together, then a collective across racks. The existing lesson [Design the Training Network](/teach/gpu-ai/design-the-training-network/) covers the fabric shapes. The test changes with the shape: on a multi-plane network each plane must be tested alone, because three healthy planes hide a dead fourth.
4. **Write the pass line.** This is the answer the interviewer wants.

| Signal | Pass line |
|---|---|
| Xid errors in the kernel log | Zero during the run |
| Uncorrectable memory errors | Zero |
| GPU links and network links | All active, at full speed and width |
| Fabric domain IDs | One value across the rack |
| Bandwidth, each level | Within an agreed band of the golden baseline |
| Throttling | No thermal or power throttle reasons set |
| Step time under sustained load | Stable from first minute to last |

5. **Set the band so a real fault fails.** If a node has four network planes and the pass mark is 70 percent of expected bandwidth, a node with one dead plane passes, because three planes give about 75 percent. Put the mark above what the worst single fault can still deliver.
6. **Build the baseline properly.** One baseline per hardware type and per firmware set, taken as a percentile over many known-good units, not from one lucky run. Refresh it when firmware changes. A new firmware that is five percent slower should fail loudly once, be accepted on purpose, and become the new baseline.
7. **Monitor afterwards with the same signals.** Export GPU health continuously. Watch the kernel log for Xid lines. Run a seconds-long check before each job and after it. Re-run the light tray test on idle nodes on a schedule. Alert on drift from the baseline, not on fixed thresholds alone.

A result line from the rack-level collective test, trimmed to the first set of columns, with made-up numbers. Time is in microseconds and bandwidth in gigabytes per second:

```
#       size         count      type   redop    root     time   algbw   busbw
  4294967296            20     float     sum      -1   6100.2  704.1  1388.4
# Avg bus bandwidth    : 1101.3
```

Read `busbw` on the largest sizes, not the average line, because small messages drag the average down. Compare it with the baseline for this rack type. The absolute number means nothing alone.

Keep the three parts apart when a rack fails. Mitigation: it does not ship, and the failing tray is isolated so the rest can be retested. Root cause: found by dropping one level and comparing with a healthy peer. Durable fix: if the fault escaped an earlier level, add the check there.

## In GPU infrastructure

This is my day job, so here is the honest version. The tests are mostly standard. The value is in three unglamorous things. A baseline that people trust. A pass line nobody can argue with late at night. And the discipline to hold a rack back when 71 GPUs are perfect and one is marginal. I have also learned to keep the validation suite versioned separately from the machine image and to roll it out in stages. A bad test version can fail a healthy fleet as easily as bad firmware can.

## What I am listening for

- Three levels, and what each one can see that the level below cannot.
- A pass line with numbers and zeros in it, said without prompting.
- The phrase "compared with a baseline". A bandwidth figure on its own is not a result.
- How long the tests take, roughly, and what you would cut if you had ten minutes.
- Monitoring after production as part of the same answer, using the same signals.

{{< remember >}}
- **Tray, rack, between racks.** Each level tests what the last could not.
- **Pass line before the run.** Zero Xid, zero uncorrectable errors, all links up, one domain ID, bandwidth in band, no throttle.
- **Baseline per hardware type and firmware.** A percentile over good units, refreshed on change.
- **Set the mark where one dead plane fails.**
- **Validation never ends.** The same signals become the monitoring.
{{< /remember >}}

**With AI on the table.** The assistant will list tests for each level. I give you a rack where every tray passed alone and the rack-level bandwidth is 12 percent under baseline with no errors anywhere. Tell me the next three checks in order and what result would send you back to the tray level.

## Go deeper

- [NVIDIA DCGM documentation](https://docs.nvidia.com/datacenter/dcgm/latest/). The diagnostic levels and what each adds.
- [nccl-tests](https://github.com/NVIDIA/nccl-tests). The collective benchmarks and the meaning of the bandwidth columns.
- [GPU and RDMA cluster debugging on Linux](/posts/gpu-rdma-cluster-debugging-on-linux/). My longer post, with a section on what healthy means.
