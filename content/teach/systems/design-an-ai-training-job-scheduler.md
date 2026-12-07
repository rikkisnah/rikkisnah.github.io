---
title: "Design an AI Training Job Scheduler"
date: 2026-10-14T09:00:00-07:00
difficulty: "Hard. The scheduler is not slow. The question is how much of the time you paid for was useful training"
tags: ["Systems", "GPU", "Scheduling", "Preemption", "Fairness", "Goodput", "Checkpointing"]
summary: "Hundreds of thousands of accelerators, a few giant training jobs and thousands of small ones, and teams that all want their share. Split the scheduler into a thin global layer for quota and a cell layer for placement, start whole jobs or nothing, preempt politely, and measure success as goodput: useful training minutes over allocated minutes."
mermaid: true
draft: false
---

## The question

Design the scheduler for an AI training fleet. Teams submit jobs that need anything from eight accelerators to tens of thousands. Each team has a quota. Hardware fails all the time. The fleet should stay full, big jobs should not starve, and a failure should cost minutes, not hours.

This is a different question from [Design a Distributed Job Scheduler](/teach/systems/design-a-distributed-job-scheduler/). That lesson runs many small jobs that are safe to run twice, and its three words are lease, retry and idempotent. Here a job runs for days, holds thousands of machines at once, and cannot simply be retried. Its three words are gang, preempt and checkpoint.

## Explain it to a ten-year-old

A sports centre has forty halls. Each club owns a number of hours a week. The front desk only checks whether a club still has hours and which hall has room. Each hall has its own caretaker who decides where teams stand, and the caretaker keeps working even when the front desk phone is dead. A football match needs a whole pitch at once: half a pitch is no use, so the caretaker never gives half. If a club with unused hours turns up and the hall is full of people playing on borrowed time, the caretaker says "save your score, you have three minutes", and only then moves them. And every few minutes each team writes its score on the wall, so if the lights go out the game restarts from the last score, not from nil-nil.

```mermaid
flowchart TB
  api[Job API<br/>idempotent submit] --> adm[Global admission<br/>quota and priority]
  adm --> cell[Cell scheduler<br/>placement and gang start]
  cell --> lease[(Lease store<br/>slices and epochs)]
  cell --> agent[Host agents]
  agent --> hc[Health controller<br/>suspect and drain]
  hc --> jc[Job controller<br/>restart from checkpoint]
  jc --> cell
  agent --> ckpt[(Checkpoint store)]
  style adm fill:#fed7aa,stroke:#ea580c
```

## The trick

Count before you draw. Ten thousand jobs a day plus restarts is well under ten scheduling decisions a second. The scheduler is not a throughput problem. It is a correctness, packing and recovery problem. Say that sentence and the whole design leans the right way: a strongly consistent store is affordable, and the interesting number is not latency.

The interesting number is **goodput**: useful training minutes divided by allocated minutes. Goodput is lost in five places: queue wait, the start handshake, checkpoint overhead, work lost on failure, and restart time. A good answer says which of those each design choice shrinks.

## The steps

1. **Ask, and state a default for each.** How big is the fleet and how is it cut into clusters? What is the job mix? Who owns quota and in what unit? What failure rate should I plan for? Does the training framework support checkpoints? What are the targets? My defaults, as round interview numbers: about 300,000 accelerators in about 40 cells, 8 per host. About 10,000 jobs a day, 90% of them under 512 accelerators, and a handful of giants that use most of the fleet. Teams hold quota in accelerator-hours.

2. **Requirements.** Must have: submit a job with a shape (count, locality, hardware generation), a priority, a team and a restart policy. Place it and start every worker together, or not at all. Detect failed or slow hardware and restart from the last checkpoint with no human. Enforce quota and priority with preemption. Later: reservations for a big job at a future time with small jobs backfilled into the gap, and elastic jobs. Targets: goodput of at least 90% for large jobs, more than 90% of healthy accelerators in use, and a cell that keeps scheduling when the global layer is unreachable. No two jobs ever hold the same accelerator, even during a network partition. Safety wins over liveness.

3. **Do the failure arithmetic out loud.** Assume one failure per accelerator every five years. Across 300,000 accelerators that is about 7 failures an hour. A 32,000-accelerator job sees about 0.75 an hour, so one roughly every 80 to 90 minutes. Checkpoint every 10 minutes and each failure costs on average 5 minutes of lost work plus about 5 minutes to detect, reschedule and reload. That is 10 minutes lost in every 85, about 12%. So 90% goodput does not come from a faster scheduler. It comes from faster detection, a warm spare, and a shorter checkpoint interval.

4. **Entities.** Job. Slice: a set of accelerators in one network domain, with a lease and a fencing epoch. Accelerator and host, with a health state (HEALTHY, SUSPECT, DRAINING, REPAIR). Quota per team, with a lend and borrow policy. Checkpoint: job, step, location and a completeness marker. Reservation.

5. **API.** `POST /v1/jobs` with shape, priority, team, restart policy and a client token, so a retried submit creates one job. `GET /v1/jobs/{id}` returns state, placement, goodput so far, and the reason it is waiting. That last field saves more support tickets than any other. Cancel, pause and resume. `PUT /v1/quotas/{team}`, reviewed and audited. Inside the cell: agents send heartbeats, and every start and stop carries the slice epoch. A host rejects an instruction with an older epoch than it has seen.

6. **Two layers, and why.** A thin global layer owns intent: jobs, quota, priorities. It never talks to a host. Each cell owns decisions on real hardware: placement, leases, health, restart. A single global scheduler would be a single point of failure far from the hosts. With cells, a global outage stops new admissions and nothing else. The cost is that cells fill unevenly, so admission has to balance where new jobs go.

7. **The main path.** Submit. Admission checks quota and picks a cell by free capacity and hardware generation. No quota: the job waits, or runs as preemptible on lent capacity. The cell scores candidate slices: fewest network domains spanned, best fit, away from SUSPECT hosts. It reserves the whole slice in one transaction with a new epoch, then sends start. If any host fails to confirm in time, the whole reservation is released. Letting jobs collect accelerators one by one is how two big jobs deadlock, each holding half of what the other needs.

8. **Deep dive: preemption and fairness.** Priority classes, for example production training, research training, batch evaluation, preemptible. Inside a class, share by weighted fair share measured in accelerator-hours over a rolling window. Unused quota is lent out, and the borrower is preemptible. A team under its quota may preempt a team over its quota in the same or a lower class. Preempt politely: send "checkpoint now" with a grace period, then stop. Choose victims by lowest priority first, then least work since their last checkpoint. Do not preempt a job that has only just checkpointed and restarted unless the preemptor is in a higher class, or two jobs will take turns evicting each other. Cap placements per team per minute so one team's burst cannot starve the queue.

9. **Deep dive: fragmentation.** Keep a tree per cell: cell, network domain, rack, host. Large jobs take whole domains. Small jobs are packed best-fit into domains that are already partly used, so empty ones stay empty. When a large reservation is waiting, a background defragmenter checkpoints and moves small, short, preemptible jobs. Put "largest free slice" on the dashboard next to utilisation. A fleet can be 92% busy and still unable to start anything big. The placement side is covered in [Design a Topology-Aware GPU Scheduler](/teach/gpu-ai/design-a-topology-aware-gpu-scheduler/).

10. **Deep dive: failures, slow chips and wrong chips.** Three signals with three delays. Hard faults arrive from the agent in seconds. A [straggler](/teach/gpu-ai/straggler-detection/) shows as one worker's step time sitting above the job median for several steps, and it is a failure too, because one slow chip slows every other chip in the job. Silent corruption is the hard one: a chip returns wrong numbers without crashing. Run known-answer tests on idle chips and between jobs, and flag a worker whose gradients disagree with its peers. A SUSPECT accelerator is left out of the next placement before it is proven bad. A false positive costs one spare swap. A false negative costs corrupted training. So lean towards quarantine.

11. **Deep dive: spares and checkpoints.** Hold two to three per cent of each cell as spare slices. That is idle capacity, and it turns a restart from hours into minutes. Checkpoint to host memory first, then to the object store asynchronously, and restart from the newest complete copy. Keep the last three, because the newest may be half written. A model with a trillion parameters carries roughly 12 TB of state with its optimiser, so burst write bandwidth, not the scheduler, decides how often you can checkpoint. See [Checkpointing at Scale](/teach/gpu-ai/checkpointing-at-scale/).

12. **Close the list.** Read your hard parts back and tick each one: gang start, fragmentation, failures, silent corruption, fairness, split brain. Then say what you would build next, such as a simulator that replays a month of job traces against a new placement policy before it ships.

## In GPU infrastructure

On the fleet I work on, the argument is never about the scheduler's speed. It is about who gets evicted and how long a repaired host takes to come back. Two habits carry over to any design. First, hardware never returns to the pool without passing burn-in, however full the queue is. A host that fails twice in a week costs more goodput than it adds. Second, change is a scheduling event. A firmware or driver rollout drains hosts, so it goes one cell at a time, a small percentage of a cell at once, never below what quota has promised, and it prefers hosts that are idle or have just checkpointed. Both of these belong in the scheduler's view of capacity, not in a separate tool that fights it.

## What I am listening for

- Whether goodput, or the same idea in other words, is the headline. Utilisation alone rewards a fleet that is busy restarting.
- Whether you do the failure arithmetic before choosing a checkpoint interval.
- Whether preemption includes a checkpoint and a grace period. Eviction that throws away hours of work is not a policy.
- Whether a slow chip and a wrong chip are treated as failures, not only a dead one.
- Whether the waiting job is told why it waits. "Largest free slice is 12,000" is an answer. "Pending" is not.
- How it changes for inference. Smaller replicated slices, spread across failure domains, and traffic shifts on failure. The lease store and health loop carry over. The gang scheduler and checkpoint loop do not.

{{< remember >}}
- **Gang, preempt, checkpoint.** A training job is all or nothing, evicted politely, resumed from a saved step.
- **Global layer owns quota. Cells own hardware.** A global outage stops admissions, not jobs.
- **Goodput is the metric.** Useful minutes over allocated minutes, split by where the time went.
- **Do the failure maths.** A giant job fails about every hour and a half, so detection, spares and checkpoint cadence set the result.
- **Pack small jobs, keep whole domains free,** and show the largest free slice.
{{< /remember >}}

**With AI on the table.** An assistant will list priority classes and fair share without effort. I give you two teams, one over quota with a job eleven hours in and nine minutes past its last checkpoint, and one under quota with a job that needs that exact slice. Then I ask who waits, for how long, and what each team is told. The policy is the answer, and you have to be willing to defend it.

## Go deeper

- [Slurm preemption](https://slurm.schedmd.com/preempt.html), how a real batch scheduler chooses and stops victims.
- [Kubernetes pod priority and preemption](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/), priority classes and graceful termination in practice.
- [Fair-share scheduling](https://en.wikipedia.org/wiki/Fair-share_scheduling), the idea behind weighted share across teams.
- [Design a GPU Fleet Scheduler](/teach/systems/design-a-gpu-fleet-scheduler/) for the failure-safety side: fencing, crashed reservations and stale health.
