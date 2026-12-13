---
title: "Design a Reliability Guarantee for a Training Job"
date: 2026-12-07T09:00:00-08:00
difficulty: "Hard. The question asks for a decision and most answers give a component list"
tags: ["GPU", "Reliability", "Distributed Training", "Checkpointing", "Goodput", "Capacity"]
summary: "Leadership wants to promise that a 1,000-accelerator training job loses no more than N hours a week to infrastructure. N is the output of a calculation: interruptions a week times time lost per interruption, read at the bad week, with conditions attached. The cheapest test is a replay of your own failure history."
mermaid: true
draft: false
---

## The question

Leadership wants a reliability guarantee for long distributed training: "your 1,000-accelerator job will not lose more than N hours a week to infrastructure failure". Nobody has defined N or knows whether it can be held. Can we commit, what should the statement say, and what do we build?

Then I ask: what is the cheapest experiment that would show the direction is wrong before anything is promised in public?

## Explain it to a ten-year-old

A pizza shop wants to print "delivered in 30 minutes or it is free" on every box. Before the boxes go to the printer, the owner opens last year's order book and counts. How often did a scooter break down? How long did each breakdown cost? The average night looks fine. The worst Friday of the year does not, and the promise has to survive that Friday. So she picks the number from the bad nights, adds "within five kilometres", and tries it with a few regular customers first. A printed box cannot be taken back.

```mermaid
flowchart LR
  replay[Replay failure history<br/>against synthetic jobs<br/>one script] --> shadow[Shadow accounting<br/>on real large jobs<br/>six weeks, no promise]
  shadow --> private[Private commitment<br/>two or three customers<br/>in a contract]
  private --> public[Public statement<br/>one-way door]
  replay -. tail far above<br/>what a customer values .-> stop[Stop]
  style public fill:#fecaca,stroke:#dc2626
  style replay fill:#fed7aa,stroke:#ea580c
```

## The trick

N is an output. Answer the question in the first four sentences, then show the working: "Yes, I think we can commit, to a number we have measured, with conditions. N comes out of a calculation with four inputs, and we already hold the data for most of them. I would measure in shadow for six weeks before saying a number outside the building. The one-way door is the public promise, and everything before it is reversible."

## The steps

1. **Define lost time.** Time the job makes no progress, plus progress rolled back to the last checkpoint, plus restart and warm-up. All of it, as the customer feels it.

2. **Define infrastructure failure.** Anything the provider owns: accelerator, host, network card, cable, switch, power, cooling, firmware the provider pushed, the placement service. The customer's code and quota are outside it. An unknown cause counts as the provider's.

3. **Write the formula.** Lost hours per week = interruptions per week × lost time per interruption. Four inputs:
   - Nodes in the job. 1,000 accelerators at 8 per node is 125 nodes.
   - Interruption rate per node-week, from fleet history, per platform and age.
   - Checkpoint interval. The average loss is half of it.
   - Detect, replace and restart time, measured per stage.

4. **Do the arithmetic out loud.** The numbers here are made up to show the shape. Say 2% of nodes are interrupted in a week: 125 × 0.02 = 2.5 interruptions. Each one costs 15 minutes of rolled-back work (half of a 30-minute checkpoint interval), 5 to detect, 10 to swap in a spare and 10 to restart: 40 minutes. Expected loss is 2.5 × 40 = 100 minutes, about 1.7 hours a week.

5. **Promise the bad week.** A guarantee is a bound. Set it at the average and it is broken in nearly half the weeks. Interruptions arrive roughly at random. With a mean of 2.5, the 99th percentile week has 7. That is 7 × 40 = 280 minutes, about 4.7 hours. So with these inputs a defensible N is about 5 hours for independent faults, with a separate capped clause for declared large events, because one switch or power feed can take a whole rack at once.

6. **Say what the arithmetic shows.** N grows with job size: 2,000 accelerators doubles the interruptions. The statement must cap the size or scale N with it.

7. **Name the levers, largest first.**
   - Checkpoint interval and restart time. If the provider owns fast checkpoint and restore, the largest term shrinks. If the customer owns it, the guarantee states a maximum interval. See [Checkpointing at Scale](/teach/gpu-ai/checkpointing-at-scale/).
   - Hot spares in the same network block, already burned in. Replacement takes minutes. The cost is idle capacity, so the trade is a spare ratio against N.
   - Predict and drain. A rising corrected-error rate or a degrading link gives warning, and moving the job at its next checkpoint turns an interruption into a planned pause.
   - Placement that limits correlation: spread across power feeds and switches.
   - Change control: no provider firmware or software push into a guaranteed job outside an agreed window.

8. **Write the statement.** "For a training job of up to 1,000 accelerators, placed by us, that checkpoints at least every 30 minutes, time lost to infrastructure failure will not exceed N hours in a calendar week. Lost time is time without progress plus progress rolled back. We measure it, and you can see the evidence for every event. Events with no identified cause count as ours. If we miss, you receive credit in proportion. Declared regional events are capped separately."

9. **List what you build.** A progress signal from the job, such as steps per minute, opt-in: it is the only view of silent stalls and slow-downs. An append-only event record with cause, evidence and timestamps for every interruption: the source of truth for credits and disputes. Lost-time accounting per job per week. A spare pool with fast replace per network block. Predict-and-drain signals from health telemetry. A customer report. Keep the accounting off the job's path: a running job must not stop because the accounting service is down.

10. **Walk the doors, cheapest first.** Replay the last quarter of failure history against synthetic 1,000-accelerator jobs. One script, no new system. It gives the distribution of weekly lost hours and says at once whether N is 2 or 20. If the 99th percentile is far above what a customer would value, stop. Next, shadow accounting on real large jobs for six weeks with no promise. Then a private commitment with two or three customers, in a contract, reversible. Last, the public statement.

## The board

{{< excalidraw id="CQS0eqdIoGZZV8kRjoMf" png="/teach/gpu-ai/promise-a-training-job-its-hours-board.png" src="/teach/gpu-ai/promise-a-training-job-its-hours-board.excalidraw" title="Reliability guarantee for a training job: answer board" >}}

The top row is the job's own path, and the accounting is never on it. The middle row is the two ways of measuring. The strip at the bottom is the four doors, cheapest first. The source file also has the arithmetic and the statement in a column on the left.

## In GPU infrastructure

A spare replaces in minutes only if it has already passed burn-in and sits in the same network block. A guarantee measured on interruptions alone misses the slow chip, which stops nothing and slows every other chip in the job, as [Straggler Detection in Training Jobs](/teach/gpu-ai/straggler-detection/) explains. A check before each job start lowers the interruption rate itself: see [Design Pre-Run and Post-Repair Validation](/teach/gpu-ai/design-pre-run-and-post-repair-validation/).

## What I am listening for

- The answer to "can we commit" in the first minute, and the arithmetic behind it.
- A percentile in the promise. The mean is the wrong number to sign.
- Correlated failures, raised by you and given their own clause.
- Both ways of measuring: provider-side events, which are auditable and blind to silent slow-downs, and job progress, which matches what the customer feels and mixes in their own bugs.
- The worries, unprompted. A slow data loader will be reported as an infrastructure fault unless the progress signal and the event record line up. And the guarantee changes behaviour: teams may avoid needed firmware updates to protect the number, so the change window is part of the design.

{{< remember >}}
- **N is an output.** Interruptions a week × minutes lost per interruption.
- **Promise the bad week.** A mean of 2.5 interruptions has a 99th percentile of 7.
- **Lost time is stall plus rollback plus restart.** Unknown cause counts against the provider.
- **Conditions make it holdable:** size cap, maximum checkpoint interval, provider placement, a separate clause for large events.
- **Replay history first.** One script tells you whether N is 2 or 20.
{{< /remember >}}

**With AI on the table.** An assistant will draft the guarantee wording in seconds and it will read well. I hand you its draft and one line of fleet data: 2% of nodes interrupted a week, a 60-minute checkpoint interval, a 4,000-accelerator job. Compute the bad week and tell me whether you would sign.

## Go deeper

- [Design an AI Training Job Scheduler](/teach/systems/design-an-ai-training-job-scheduler/), for goodput and the same failure arithmetic at fleet size.
- [Design a Burn-In Pipeline](/teach/gpu-ai/design-a-burn-in-pipeline/), for what a spare must pass before it counts as a spare.
- [Poisson distribution](https://en.wikipedia.org/wiki/Poisson_distribution), the model behind "arrive roughly at random".
