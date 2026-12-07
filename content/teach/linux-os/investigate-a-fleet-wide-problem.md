---
title: "Investigate a Fleet-Wide Problem"
date: 2026-11-21T09:00:00-08:00
difficulty: "Hard. The method is simple and almost nobody follows it under pressure"
tags: ["Linux and OS", "Troubleshooting", "Fleet Health", "GPU", "Incident Response"]
summary: "Jobs are slow or failing across many machines. The instinct is to log in to one node and start typing. That is the wrong end. Start with the fleet: what changed, how far it has spread, and what the sick machines share that the healthy ones do not. The node comes last."
mermaid: true
draft: false
---

## The question

Training jobs across the fleet are slower than last week, and some are failing. Nobody knows why. You are asked to investigate. Go.

## Explain it to a ten-year-old

Half the children in a school have a tummy ache. You could take one child to the doctor and run every test there is. That takes all day and tells you about one child. Or you could ask three questions in the playground. When did it start? Which children? What did the sick ones do that the well ones did not? If every sick child ate the fish at lunch, you know what to do before any doctor arrives. And the very first thing you do, before the questions, is stop serving the fish.

```mermaid
flowchart TB
  s[Symptom across many nodes] --> h[Stop the bleeding<br/>pause rollouts, drain the worst]
  h --> sc[Scope<br/>since when, how many, growing or not]
  sc --> co[Cohort split<br/>what do the sick share]
  co --> ch[Correlate with changes<br/>rollouts, firmware, config]
  ch --> hy[One hypothesis, one test<br/>canary or roll one rack back]
  hy --> n[Now go to a node<br/>with a healthy peer beside it]
  n --> cl[Close out<br/>fix, detector, write-up]
  style co fill:#fed7aa,stroke:#ea580c
```

## The trick

Wide to narrow: fleet, then cohort, then rack, then node, then component. A fleet-wide symptom has a fleet-wide cause until proven otherwise, and you cannot see a fleet-wide cause from inside one machine. The single most useful move is the cohort split. Put the affected nodes in one column and the healthy ones in another, and compare them on every dimension you have. A clean split points at the cause. No clean split points at the workload or at something shared.

## The steps

1. **Stop the bleeding.** Before understanding anything, limit harm. Pause any rollout that is in flight. Drain the worst-hit racks if spare capacity exists. If a change went out just before the symptom, roll it back and see whether the symptom follows. This is the mitigation. It is not the root cause and you do not pretend it is.
2. **Scope.** Ask, and if no one knows, state an assumption and move on. What is the metric and what is its normal value: job step time, collective bandwidth, failure rate? Since when? How many nodes, racks and jobs? Is it growing? Do users see it?
3. **Cohort split.** Compare affected against healthy on each of these.

| Dimension | Why |
|---|---|
| GPU firmware, driver, kernel | A rollout wave is the most common cause |
| BMC and NIC firmware, node image | The same, one layer down |
| Rack, GPU fabric domain, leaf and spine switch | Physical or fabric faults follow location |
| Hardware batch or delivery | Component faults follow the batch |
| Job type or tenant | If it follows the job, the fleet may be innocent |
| Time of day, inlet temperature, power | Environment and load follow the clock |

4. **Correlate with change.** Pull the list of everything that changed in the window: software rollouts, firmware waves, config pushes, switch changes, a new workload. Line it up against the start time and against the cohort. Read the release notes of whatever lines up.
5. **Rank hypotheses and test one.** Say them as a table: I suspect, I run, I read, I expect.

| I suspect | I run | I read | I expect if true |
|---|---|---|---|
| A firmware wave | Group nodes by firmware version | Share of slow nodes per version | Slow nodes cluster on the new version |
| One bad switch | Group by leaf switch | Share of slow nodes per leaf | One leaf holds most of them |
| Thermal throttling | `nvidia-smi -q -d PERFORMANCE` on a sample | Throttle reason fields | Set on slow nodes, clear on healthy |
| The workload changed | Run a standard benchmark on slow nodes | Bandwidth against baseline | Benchmark is normal, so the fleet is innocent |

Test with a canary. Roll one rack back, or move one job to known-good nodes. Change one variable at a time.

6. **Now go to a node.** Take one affected node and one healthy peer of the same hardware type, and run the same commands on both. In-band: the kernel log for Xid lines, GPU link state and error counters, PCIe link width and speed, network card counters. Out-of-band: the BMC event log, temperatures, power capping. The [GPU fault lesson](/teach/gpu-ai/gpu-fault-taxonomy/) sorts what you find. The difference between the two nodes is the evidence. A reading on one node alone is trivia.
7. **Close out.** Say these as separate sentences. Root cause. Immediate fix. Why now, meaning what changed. Durable fix. And a detector, so that next time a machine finds it and not a user.

## How the facts change

- **"There is no clean split. Affected nodes are everywhere."** Then the cause is shared or it is the workload. Check shared services: storage, the scheduler, a common library version in the job image. Run a standard benchmark on affected nodes. If it is healthy, the fleet is innocent.
- **"It lines up with a firmware wave, but only a third of updated nodes are slow."** The firmware is necessary and not sufficient. Split the updated nodes again by hardware revision, batch and rack position. Look for a second factor, such as one board revision or the hottest row.
- **"You rolled back and it did not get better."** The rollback was a test, and the hypothesis failed. Say so, drop it, and take the next one. Also check the rollback really applied. Some firmware needs a power cycle to take effect.
- **"It is getting worse while you investigate."** Go back to step 1. Widen the drain, freeze all changes, and say who is running the incident. Investigation continues, but harm comes first.

## In GPU infrastructure

On the fleet I work on, "GPUs are slow" is a cohort problem far more often than a node problem. The case I describe in my longer post looked like random slow nodes across many racks. Grouping the bad racks by build and by firmware showed what they shared. I drained and swapped in a spare first, compared a bad rack with a good one second, and only then opened a single node, where the evidence was quick to find because I knew what to look for. The same lesson for one job is in [Diagnose a Slow NCCL Job](/teach/gpu-ai/diagnose-a-slow-nccl-job/), and the way to spot the slow node is in [Straggler Detection](/teach/gpu-ai/straggler-detection/). This lesson is the step before both.

## What I am listening for

- Your first sentence. If it names a command on a node, you started at the wrong end.
- "What changed?" asked in the first minute.
- Harm limited before the cause is known, and the two never confused.
- A healthy peer beside every sick node. Comparison, not inspection.
- One hypothesis at a time, with what you expect to see before you look.
- A detector in the close-out. The fix is half the answer.

{{< remember >}}
- **Fleet first, node last.** Fleet, cohort, rack, node, component.
- **Stop the bleeding before you understand it.** Pause, drain, roll back.
- **What changed, and who shares it.** The cohort split finds most causes.
- **Compare with a healthy peer.** A difference is evidence, a reading is not.
- **Mitigation, root cause, durable fix.** Three sentences, never one.
{{< /remember >}}

**With AI on the table.** The assistant will write the query that groups nodes by any column you name. It cannot know which column matters. I give you a table of two hundred nodes with ten columns and a slow flag, and five minutes. Tell me which two columns you would split on first and why.

## Go deeper

- [The USE Method](https://www.brendangregg.com/usemethod.html). The checklist for the node level, once you get there.
- [NVIDIA Xid errors reference](https://docs.nvidia.com/deploy/xid-errors/index.html). What the kernel log lines mean.
- [GPU and RDMA cluster debugging on Linux](/posts/gpu-rdma-cluster-debugging-on-linux/). My longer post, with the full walk down the stack for the node level.
