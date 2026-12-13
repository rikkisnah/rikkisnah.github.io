---
title: "Upgrade Firmware and Drivers Under Running Jobs"
date: 2026-12-07T09:00:00-08:00
difficulty: "Hard. The pipeline is the easy half. The customer who cannot stop is the question"
tags: ["GPU", "Firmware", "Drivers", "Rollouts", "Rollback", "Fleet Operations"]
summary: "A training job runs for three months and the firmware under it has a known bug. You cannot wait and you cannot stop the job. The way through is the job's own checkpoint rhythm: a planned restart of one rack is smaller than the faults the job already survives. Then the follow-ups: a customer fork, an urgent fix, rollback, and a bad bundle that got past the canary."
mermaid: true
draft: false
---

## The question

A large training customer holds a few thousand GPUs on bare metal. Their job runs for three months and, they say, cannot stop. The vendor ships new firmware. How do you update the hosts under that job, and how do you update the whole fleet safely?

## Explain it to a ten-year-old

A choir is singing a concert that lasts all day, and the songbooks have a misprint. Nobody stops the concert. In the short pause between two songs, one row of singers steps out and a spare row steps in. The row that stepped out gets the corrected books and becomes the spare. Then the next row, at the next pause. If the first row sings worse with the new books, the swapping stops, and the old books are still in the cupboard.

```mermaid
flowchart TB
  b["New bundle<br/>lab, then canary"] --> sp[Flash a spare rack<br/>test against its baseline]
  sp --> ck[Customer reaches a checkpoint]
  ck --> mv[Move one rack's work<br/>onto the updated spare]
  mv --> fl[Flash the freed rack<br/>it becomes the spare]
  fl --> gate{Updated racks no worse<br/>than the racks not yet updated?}
  gate -- yes --> ck
  gate -- no --> halt[Halt the wave<br/>a person decides on rollback]
  style gate fill:#fed7aa,stroke:#ea580c
  style halt fill:#fecaca,stroke:#dc2626
```

## The trick

Three months of one job is three months of checkpoints, because hardware will stop that job more often than I will. So the update rides on the customer's own checkpoint rhythm. Do the sum aloud, with an assumed rate: one job-stopping fault per GPU every five years. A 4,096-GPU job then sees one about every 11 hours. A planned, announced restart of one rack between checkpoints is a smaller event than what the job already survives daily.

## The steps

1. **What is the unit of change?** A bundle: a signed, immutable manifest of versions tested together, with the driver range it supports. It moves through lab, internal canary, customer canary and fleet waves, with a gate at each. [Design a Bare-Metal GPU Lifecycle Service](/teach/systems/design-a-bare-metal-gpu-lifecycle-service/) covers the bundle and the pipeline, so I will not repeat them.

2. **Driver, firmware, kernel: who owns which?** On bare metal the customer owns everything in the operating system, including the GPU driver. The provider owns everything below it. The bundle states the driver range it was tested with, and the API warns when a customer's driver falls outside the range of the bundle on their rack. On VMs the provider also owns the host kernel and hypervisor, and those updates stop a GPU guest, because it cannot be moved live.

3. **When do you flash a host?**

   | When | Gains | Costs |
   |---|---|---|
   | At launch | Always the newest version | The customer waits about an hour |
   | At hand-back | Nobody waits | A rack that is never returned is never updated |
   | In place, under the customer | No hand-back needed | The component restarts, so the job is disturbed |

   Hand-back is the default. For long-lived allocations, an agreed window per rack. In place only for components that can restart without the GPUs noticing, and I would confirm which those are per platform.

4. **The three-month job.**

   | Option | Gains | Costs |
   |---|---|---|
   | Never update until release | No disturbance | The fleet carries known bugs and security holes for months |
   | Rolling, one rack at a time, into the cluster's spare racks | The job keeps its size | Needs spares in the fabric and a scheduler that can move work |
   | One window for the whole cluster | One short outage, every rack on one version | Everything stops at once |

   I pick rolling through the spares for routine updates, and one window when the versions cannot mix across racks.

5. **Which versions may the customer choose?** Two: `current` and `previous`, pinned per rack group. One version leaves no way back for the customer whose workload regressed. Every version ever released is an untestable matrix, and old versions carry known faults. Two is a way back, and few enough to test every pair with every driver in range. A pin has an expiry date, shown in the API.

6. **How fast can the fleet be updated?** The limit is how much capacity may be out at once. How fast a rack flashes matters much less. The numbers here are made up: a rack takes about an hour, and at most 2% of a customer's racks may be out at a time. A 1,400-rack fleet at 2% is 28 racks an hour, so about 50 hours of continuous rolling, and about a week in practice with waves and soak time. An urgent fix raises the percentage, and the cost is said aloud.

## How the facts change

- **"The customer wants their own fork of the firmware."** A vendor fork for one customer goes through the same pipeline as a private bundle, visible only to that tenant. Shorter, never skipped. The customer may change anything in their operating system, including drivers inside the supported range. They may not flash the BMC, the switches or the DPU, because those protect the next tenant. Every scrub returns the rack to a public bundle. A fork that breaks the rack is the provider's repair to do, which is why the lab stage stays even for a fork the customer has "already tested".
- **"An urgent security fix, and the customer will not give a window."** The contract already says what happens: notice, a deadline, then a forced window. Waiting for consent keeps trust, and one tenant's refusal leaves a hole next to other tenants. Forcing at once is fastest and breaks a running job with no warning. A deadline by severity is predictable, and it must be negotiated before the first incident. For example 30 days, 7 days and 24 hours, which are illustrative figures. Components that guard isolation, the BMC and the DPU, get the shortest.
- **"How do you roll back?"** The previous bundle is still in the second firmware slot, so rollback is the same workflow with the other manifest. Halt and rollback are separate decisions. Halt is automatic on a rise in errors within a wave. Rolling back racks already updated is a human decision with the evidence, because a rollback also costs a restart.
- **"This update cannot be rolled back."** Some changes to a device are one-way. Those are marked in the bundle, get a longer canary, and never ship in the same bundle as a routine change.
- **"A bad bundle passed the lab and the canary."** Then the waves are what is left. Wave sizes grow: 1 rack, 10, 1%, 5%, 25%, the rest. Each wave soaks for a set time. The halt signal is relative: error and performance rates of the updated racks against the not-yet-updated ones under similar load. A lab cannot reproduce every workload. A customer canary can.

## In GPU infrastructure

The reason a bundle exists is the rack. GPU firmware, BMC, BIOS, NVLink switch software, DPU and NIC have to match each other, and the customer's driver has to sit inside the range they were tested with. A mismatch inside one rack is a hard fail in [Design a Fleet Health Score and Repair Loop](/teach/gpu-ai/design-a-fleet-health-score/). The rolling update also leans on two things the customer controls: how often they checkpoint, which is [Checkpointing at Scale](/teach/gpu-ai/checkpointing-at-scale/), and whether their scheduler can move one rack's work to a spare. Ask about both before promising an update with no window.

## What I am listening for

- Whether you do the failure arithmetic before agreeing that the job "cannot stop".
- Whether you offer rolling through spares and say what it needs.
- Whether the customer gets two versions and a pin that expires.
- Whether halt is automatic and rollback is a person's decision, and why they differ.
- Whether the urgent-fix answer was written into the contract before the incident.
- Whether the halt signal compares updated racks with racks not yet updated.

{{< remember >}}
- **Use the customer's checkpoint rhythm.** A planned rack restart is smaller than the faults the job already survives.
- **Flash at hand-back by default.** Roll through spare racks for jobs that never hand back.
- **Two versions, `current` and `previous`.** A pin has an expiry date.
- **Halt is automatic, rollback is a human decision.** One-way changes ship alone.
- **Deadlines by severity, agreed in advance.** Isolation components get the shortest.
{{< /remember >}}

**With AI on the table.** The assistant will draw the wave plan and the gates. I ask it, and you, a narrower thing: the updated racks are 2% slower than the others, the error rates are the same, and the two groups are running different customers' jobs. Is that the bundle or the workload? Tell me what comparison would settle it and whether the wave moves while you find out.

## Go deeper

- [Design a Safe Deployment System](/teach/systems/design-a-safe-deployment-system/), the waves, gates and bake times this lesson assumes.
- [Design a Burn-In Pipeline](/teach/gpu-ai/design-a-burn-in-pipeline/), where the baseline that each updated rack is compared with comes from.
- [Redfish](https://www.dmtf.org/standards/redfish), the standard out-of-band API, which includes a firmware update service.
