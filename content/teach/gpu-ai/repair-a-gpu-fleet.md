---
title: "Repair a GPU Fleet"
date: 2026-12-03T09:00:00-08:00
difficulty: "Hard. The loop is easy to draw, and every follow-up is a fault that does not announce itself"
tags: ["GPU", "Repair", "Fleet Health", "Spares", "Silent Data Corruption", "Liquid Cooling"]
summary: "At a hundred thousand GPUs, something is broken every hour of every day. Repair is one loop and one ladder, and three decisions set its quality: when to act, what to remove, and how to prove it worked. Then come the hard cases: a GPU that is slow with no errors, a wrong answer with no report, and a part that tests fine on the bench."
mermaid: true
draft: false
---

## The question

You run a fleet of a hundred thousand GPUs, rented to customers as whole racks. Design repair. When do you act on a fault, what do you take out, how many spares do you hold, and how do you prove a repair worked?

## Explain it to a ten-year-old

A bus company has a bus that breaks down on its route. The company does not make the passengers wait while a mechanic lies under it and thinks. It sends a spare bus straight away, and the broken one is towed to the garage, where the mechanic can take as long as it needs. How many spare buses? Count how many break each day, and multiply by how many days a repair takes. And a mended bus does not go back out because the mechanic says so. It drives the test loop and has to match its own old lap time first.

```mermaid
flowchart LR
  det[Detect] --> cls[Classify] --> dec[Decide] --> iso[Isolate] --> act[Act:<br/>one rung of the ladder] --> ver{Verify against<br/>the rack's baseline}
  ver -- pass --> ret[Return to the customer]
  ver -- fail --> up[Up one rung]
  up --> act
  style ver fill:#fed7aa,stroke:#ea580c
  style up fill:#fecaca,stroke:#dc2626
```

## The trick

One loop with seven steps: detect, classify, decide, isolate, act, verify, return. One ladder with six rungs, cheapest first. The customer's clock stops when capacity is back, so swap the tray first and find the cause afterwards on a bench. And passing means "within tolerance of this rack's own baseline". "No errors" is a weaker claim.

## The steps

1. **Draw the ladder.** The times are my assumptions.

   | Rung | Action | Who | Time |
   |---|---|---|---|
   | 0 | Reset the GPU, reboot the tray, re-flash to the bundle | Automation | Minutes |
   | 1 | Reseat; replace a cable or connector | Technician | An hour or two |
   | 2 | Swap the tray for a spare | Technician | An hour or two, plus test |
   | 3 | Bench diagnosis; replace a board | Depot | Days |
   | 4 | Return to the vendor | Vendor | Weeks |
   | 5 | A pattern across a lot | Vendor engineering and the fleet team | A programme |

2. **Swap the tray, or diagnose in place?** Swap. Diagnosing in place needs no spare, and the customer waits while engineers learn. Swapping gives capacity back in an hour or two, and costs a pool of spares, a second flow to track, and some faults that do not reproduce on the bench. I diagnose in place only when the fault follows the slot and not the tray, which the second swap proves.

3. **How many spares?** Daily failures times the days a part takes to come back. The numbers here are made up. Say one GPU in 20 needs a hardware action each year. For 100,000 GPUs that is 5,000 a year, about 14 a day. If a removed tray takes 14 days to be repaired and returned, you need about 200 spare trays, which is 0.8% of 25,000 trays. Hold them per site: a spare in another country is not a spare. Trays in a store room are cheap but cold, untested since they arrived. Spare racks inside the customer's fabric are hot and tested, at the price of whole racks sitting idle. I pick both: a few percent of hot spare racks for a large cluster, sized with the customer, and trays on site for the swap.

4. **How do you prove a repair worked?** With a test sized to the repair, compared with this rack's own baseline. A tray swap gets the tray test, NVLink link training and a topology check, then a short rack-level run. A switch tray gets the full rack-level test. A failed verify sends the tray up one rung. It never goes back to the customer.

5. **What do you measure?** Five numbers. Time from suspect to healthy, at the median and the 95th percentile. Repeat rate on the same serial within 30 days. Share of removed parts with no fault found. Share of faults the customer found before the provider did. Share of the fleet that is sellable.

## How the facts change

- **"A GPU is 8% slow. No errors."** This is the expensive failure, because a synchronous training job runs at the speed of its slowest GPU. Error codes will not find it. Comparison will: each GPU against its own burn-in baseline and against its 71 neighbours under the same job, on step time, power, temperature, clock throttling, corrected-error rate and link width. Acting on the statistic alone is fast and removes healthy capacity on false positives. So flag on the statistic, confirm with a known-answer test at the next idle moment, and act on the confirmation. I would say plainly that quiet degradation is not solved anywhere.
- **"Silent data corruption?"** A GPU returns a wrong answer and reports nothing. The only detection is to compute something whose answer is known: in burn-in, at every hand-back and on idle capacity, with results compared across GPUs. On a mismatch, quarantine the part and tell the customer which of their jobs ran on it and when, because they may need to discard checkpoints. The test cannot cover every operation at every temperature, so a serial that fails once is watched at a lower threshold for life.
- **"Half the removed parts come back 'no fault found'."** Either the classifier is wrong or the bench cannot reproduce the fault, and both waste capacity and spares. Split the number. No fault found and no recurrence in the slot: the tray was the cause and the bench test is too weak. No fault found and the slot fails again: the tray was innocent, and the verdict belongs to the slot. Give the number a target and an owner. Too high wastes capacity. Near zero means parts are being replaced too late.
- **"An NVLink switch tray fails."** That is a rack-level event. Every GPU has links to every switch tray, so one failed tray touches all 72 GPUs, where a compute tray touches four. Whether the rack keeps running at reduced bandwidth or stops depends on the platform and its software, and I would check that per generation. Degraded keeps the job alive, with every GPU slower. Out of service is a clean repair with 72 GPUs gone. The customer chooses in advance per workload. After the swap: retrain every link, check the topology against the expected map, and run the rack-level test.
- **"A coolant leak."** A leak is a safety event before it is a repair. Leak detection is wired to an automatic power-off of the tray or rack, with no wait for a verdict. Then the neighbours in the row are inspected, because liquid travels, and the customer is told at once with the scope. The part is replaced, the loop is pressure-tested, and the rack goes through full burn-in. A false power-off costs a rack for a day. A missed leak costs a row.
- **"The technician fits the wrong part, or the right part in the wrong slot."** The work order names site, rack, slot, the serial to remove and the serial to fit, and the technician scans both. After the swap, discovery reads the serial in the slot and the link topology. A mismatch reopens the work order with what was found. The technician needs no judgement and no access to customer data.

## In GPU infrastructure

Repair stands on two things built elsewhere. A baseline per rack, taken at burn-in, is what "8% slow" and "repair proven" are measured against: see [Design a Burn-In Pipeline](/teach/gpu-ai/design-a-burn-in-pipeline/). An inventory where the serial is the identity makes "repeat rate on the same serial" computable: see [Keep a GPU Fleet Inventory True](/teach/gpu-ai/keep-a-gpu-fleet-inventory-true/). The path from an XID to a suspect tray, on a machine the customer holds, is in [Design a Bare-Metal GPU Lifecycle Service](/teach/systems/design-a-bare-metal-gpu-lifecycle-service/).

## What I am listening for

- Whether you swap first and say what the spares cost.
- Whether the spares count comes from a formula with its inputs said aloud.
- Whether "proven" means a comparison with a baseline.
- Whether you find the slow GPU by comparing it with its neighbours, and admit the limits.
- Whether a leak is handled as safety, with power off before any diagnosis.
- Whether "no fault found" is split into two cases with two different fixes.

{{< remember >}}
- **Swap first, diagnose on the bench.** The customer's clock stops at the swap.
- **Spares = failures per day × days to return.** Held per site, hot and cold.
- **Pass means within tolerance of the baseline.** A failed verify goes up a rung.
- **Quiet faults are found by comparison and known-answer tests.** Flag, confirm, then act.
- **A leak is a safety event.** Power off by automation, then inspect the row.
{{< /remember >}}

**With AI on the table.** A model is good at reading the evidence for one suspect tray and proposing a rung. So I ask the fleet question: a hundred trays are marked suspect in ten minutes. What stops the automation from removing them all, and what do you look at first? I am hoping to hear a budget on how much capacity automation may remove per hour, and a search for what the hundred have in common: one rule, one firmware version, one lot or one row.

## Go deeper

- [NVIDIA XID errors reference](https://docs.nvidia.com/deploy/xid-errors/index.html), for which codes point at hardware.
- [Silent Data Corruptions at Scale](https://arxiv.org/abs/2102.11245), a public paper on wrong answers from hardware that reports nothing. It is about CPUs, and the detection idea is the same.
- [Design a Fleet Health Score and Repair Loop](/teach/gpu-ai/design-a-fleet-health-score/), [Straggler Detection in Training Jobs](/teach/gpu-ai/straggler-detection/) and [Power and Cooling for GPU Racks](/teach/gpu-ai/power-and-cooling-for-gpu-racks/).
