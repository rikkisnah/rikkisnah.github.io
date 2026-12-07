---
title: "Design a GPU Fleet Scheduler"
date: 2026-10-13T09:00:00-07:00
difficulty: "Hard. Placing jobs is the easy half. The fleet is failing underneath you the whole time"
tags: ["Systems", "GPU", "Scheduling", "Fencing", "Capacity", "Fault Tolerance"]
summary: "A scheduler that hands out GPUs while nodes fail, health data goes stale and the scheduler itself can crash half way through a reservation. Keep one fenced view of every node, reserve a whole gang in one transaction, hold spare capacity for recovery, and state the recovery promise together with what it assumes."
mermaid: true
draft: false
---

## The question

Design a scheduler for a fleet of GPU servers. Jobs need between 8 and a few hundred GPUs on a fast, low-latency network, and run for hours or days. The interviewer then narrows it: "I care about the failure-aware parts. How do you keep it correct and available while hardware fails?"

Expect three probes. A node reports a hard fault while you are allocating, and a second scheduler instance reaches for the same GPUs. The scheduler crashes while holding a large reservation. And: how do you know the system is working?

Where a job lands on the network is its own lesson, [Design a Topology-Aware GPU Scheduler](/teach/gpu-ai/design-a-topology-aware-gpu-scheduler/). This lesson assumes that placement logic exists and designs everything around it: the state, the safety, the spare capacity and the recovery.

## Explain it to a ten-year-old

A school lends out a set of thirty tablets for a class project. There is one sign-out book, and only the librarian writes in it. To lend a set, she writes all thirty lines at once. If even one tablet is already taken or broken, she crosses out nothing and picks a different set. A caretaker also writes in the book when a tablet breaks. If the caretaker's line gets there first, the librarian's entry does not fit any more and she starts again. If the librarian goes home ill half way through the day, the new librarian does not trust her memory. She reads the book, then walks round and asks each tablet what it is doing. And there are always a few spare tablets in the cupboard, already tested, so a broken one is swapped in minutes.

```mermaid
flowchart LR
  agent[Node agent<br/>health and pre-start check] --> log[Telemetry log]
  log --> cls[Fault classifier<br/>hard or soft]
  cls -- compare-and-set --> store[(Node state store<br/>one shard per cell)]
  q[Job queue<br/>quota and priority] --> lead[Scheduler leader<br/>one per cell]
  lead -- gang reserve in one transaction --> store
  lead -- launch with epoch --> agent
  store --> spare[Spare pool<br/>burned-in hosts]
  style store fill:#fed7aa,stroke:#ea580c
```

## The trick

Throughput is not the problem. A fleet like this sees a job submitted every few seconds at most. Correctness is the problem, so you can afford the simple, strict design: one strongly consistent record per node, one scheduler leader per cell, and every writer meeting every other writer only at the store, through a version check.

Two writers touch a node record: the scheduler, which reserves it, and the fault classifier, which fences it. Neither holds a lock. Each does a compare-and-set on the node's version. Whichever lands second fails and re-reads. That one rule turns every race in the question into "one of them retries".

## The steps

1. **Say the core problem early.** "Placing jobs is easy at this rate. The hard part is that the fleet is failing underneath the scheduler. I need one accurate, fenced view of node health, an atomic gang reservation against it, and a way to get an interrupted job running again in minutes from a checkpoint, without draining healthy nodes on a false alarm."

2. **Requirements with two separate promises.** Submit a job for N GPUs and see its status. Never give one GPU to two jobs. Never place on a fenced node. Recover an interrupted job by swapping in a spare and restarting from a checkpoint. Then the numbers. Running jobs keep running if the scheduler or its store is down. The control plane may pause for minutes; that only delays queued jobs. Recovery time: running again in about ten minutes at the median. Lost work: at most one checkpoint interval. Say those two separately. They are different promises, and candidates blur them.

3. **Numbers that drive decisions.** Take 40,000 GPUs at 8 per host: 5,000 hosts. A heartbeat every ten seconds is 500 a second, which is nothing. Fifty metrics per GPU every ten seconds is 200,000 samples a second, so telemetry goes through a partitioned log keyed by host, not through the state store. Job submissions are far below one a second, so a single writer per cell is affordable. Hard faults arrive every day, so size a spare pool from fault rate times repair time, roughly one per cent of hosts, spread across network blocks so a swap stays local.

4. **The node record.** `node_id, cell, block, state, health_epoch, allocation_id, lease_expiry, version`. States on the main line: HEALTHY, RESERVED, RUNNING. On the side loop: SUSPECT, FENCED, IN_REPAIR, BURN_IN, SPARE, back to HEALTHY.

5. **The happy path.** Submit. Queue by team quota and priority. The leader picks a gang in one block. One transaction reserves every node. The leader sends launch to each agent with the allocation id and its own epoch. Each agent runs a pre-start check, starts, and acknowledges. The job checkpoints on its own interval.

6. **Probe one: double allocation and the failing node.** The reservation is a single transaction over one shard: for every node, require HEALTHY, no allocation, and the version you read; then set RESERVED with a 60 second lease. All or nothing. If a second scheduler overlaps during a failover, its transaction fails on the version and it re-plans. If the fence lands first, the reservation fails and the leader plans again without that node. If the reservation lands first, the fence still succeeds, the allocation is marked degraded, and a spare from the same block is swapped in before launch. The agent's pre-start check is the last line of defence, not the main one.

7. **Probe two: the leader crashes mid-reservation.** Do not just say "atomic" and "idempotent". Walk the timeline and name who enforces each step.

   | Step | What happens | Enforced by |
   |---|---|---|
   | 1 | Leader A, epoch 7, commits the gang reservation | The store: one transaction, version check |
   | 2 | A sends launch to the agents, some start, A dies | Nobody. This is the window that matters |
   | 3 | A's leader lease lapses, B wins with epoch 8 | The store: compare-and-set on the leader record |
   | 4 | B finds reservations with an expired lease or an old epoch and asks each agent what it is running | The agents are the truth for "running" |
   | 5 | Nothing started: release. Some started: relaunch the rest, and the running ones do nothing | Start is keyed by allocation id |
   | 6 | A wakes from a long pause and sends its old launch | Agents and store reject the lower epoch |

   Then name the honest gap. An agent that was cut off and never saw epoch 8 might accept A's stale launch. So the pre-start check reads the allocation from the store, and if it cannot reach the store it does not start. Launching needs the store. Running does not.

8. **Probe three: stale health, both directions.** Health is always a little old. In the dangerous direction, the node went bad and you have not noticed: refuse any node whose last report is older than three heartbeats, and let the agent re-check locally before it starts. In the expensive direction, the node is fine and the signal is wrong: a soft signal never fences. It moves the node to SUSPECT, which means no new placements while the running job continues. Test or reset at the next checkpoint. Repeated soft events become hard. And if a large share of one block is flagged within minutes, suspect the telemetry, stop auto-fencing that block and page a person. A fence storm can kill more jobs than the faults would.

9. **Capacity: spares and stranded GPUs.** Spares are capacity you cannot sell, so derive the number, do not guess it. Track stranded capacity too: healthy idle GPUs while the queue is not empty, split by cause (fragmentation, topology, quota). Strict locality strands capacity, so relax it after a wait threshold and backfill small jobs into the gaps.

10. **The recovery promise and what it assumes.** "Ten minutes" holds only if detection takes seconds, a burned-in spare exists in the same block, the last checkpoint is complete and readable, and the image is already on the spare. No spare in the block: recovery becomes capacity-bound, and you say so. A rack-level event bigger than the spare pool: recovery is queue priority, not ten minutes. The checkpoint interval is a price, not a constant. Faults land at random, so each interruption loses about half an interval. Fifty interruptions a day on 40-GPU jobs with a 20 minute interval is 50 × 10 minutes × 40 GPUs, about 330 GPU-hours a day. Halving the interval halves that and costs step time and storage.

11. **How we know it works.** Customer experience first: time from submit to running, recovery time, lost training progress, goodput. Then the machinery: stranded capacity by cause, spare depth per block, and fencing precision (fenced nodes that then fail burn-in) against recall (job crashes from hardware nobody had flagged). Safety counters must be zero: double allocations and placements on fenced nodes, checked by an auditor that compares the store with the agents. Stale-epoch rejections should be small and non-zero. They prove the fence works.

## In GPU infrastructure

This is my day job seen from the scheduler's side. The lesson I would bring is that the health check can be wrong too. I have seen a diagnostic wrapper report good GPUs as failed because its own timer was shorter than a healthy run. "Slow", "failed" and "missing" are three different results and need three different actions. That is why SUSPECT exists as a state, why burn-in is the only gate back into the pool, as in [Design a Burn-In Pipeline](/teach/gpu-ai/design-a-burn-in-pipeline/), and why I ask what [kind of fault](/teach/gpu-ai/gpu-fault-taxonomy/) it was before I let automation pull a node from under a running job. A GPU is exclusive. Given twice, it corrupts both jobs. And a training job is not a web request: you do not retry it, you restore it from a [checkpoint](/teach/gpu-ai/checkpointing-at-scale/).

## What I am listening for

- Whether you separate recovery time from lost work. Two numbers, two mechanisms.
- Whether "atomic" comes with an enforcer. Which component refuses the second write?
- Whether fencing tokens appear for the scheduler itself, not only for workers. A paused leader is the nastiest case.
- Whether you can name where your guarantee stops, such as the partitioned agent.
- Whether false positives worry you as much as missed faults.
- Whether the numbers on the board agree with each other. A thousand concurrent jobs of 8 to 40 GPUs cannot fill a hundred thousand GPUs.

{{< remember >}}
- **Writers meet only at the store.** Scheduler and fault classifier both compare-and-set on the node version.
- **Gang reservation is one transaction with a short lease.** A crashed reservation strands GPUs for a minute, not for ever.
- **Epochs fence the leader.** Agents and store reject anything older, and a launch needs the store reachable.
- **Soft signal means SUSPECT, not FENCED.** Fence storms kill more jobs than faults.
- **State the promise with its assumptions.** Spare in the block, readable checkpoint, fast detection.
{{< /remember >}}

**With AI on the table.** An assistant will give you leader election, a state store and the word "idempotent". I ask it nothing. I ask you who rejects the old leader's launch on a node that never heard about the new one, and what your ten minute promise becomes when a whole rack fails at once. Those answers come from having watched it happen.

## Go deeper

- [How to do distributed locking](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html), on fencing tokens and why a lease alone is not enough.
- [The Raft consensus algorithm](https://raft.github.io/), terms are the same idea as the leader epoch here.
- [Kubernetes Leases](https://kubernetes.io/docs/concepts/architecture/leases/), a production example of lease-based leader election and node heartbeats.
- [Design a Distributed Lock](/teach/systems/design-a-distributed-lock/) and [Design a Quota and Capacity System](/teach/systems/design-a-quota-system/) for the reservation and quota halves in more depth.
