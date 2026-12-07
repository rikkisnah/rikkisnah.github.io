---
title: "Design a GPU Allocator"
date: 2026-10-26T09:00:00-07:00
difficulty: "Hard. Two kinds of data with opposite needs, and one race you must close"
tags: ["Systems", "GPU", "Scheduling", "Consistency", "Distributed Systems"]
summary: "Track every GPU across many regions and hand a job the best ones in under five seconds. Keep the exact data (who holds which GPU) apart from the noisy data (temperatures and utilisation), reserve in one all-or-nothing write, and let each region stand alone."
mermaid: true
draft: false
---

## The question

Design a system that tracks GPUs across regions and zones and assigns a job to the best GPUs in under 5 seconds. Start with 100,000 GPUs in 20 regions. A job needs between 1 and 1,000 GPUs. Then grow to 1 million GPUs.

## Explain it to a ten-year-old

A huge hotel chain. At the front desk of each hotel there is one book that says who has which room. It must never be wrong, because two families cannot share a room. Separately, every room has a little thermometer and a smoke alarm that send readings all day long. There are far too many readings to write in the book, and it does not matter if a reading is half a minute old. So the readings go to a different office. That office has one job that touches the book: when a room is broken, it walks over and writes "out of service". When a family arrives, the desk looks in the book only, picks rooms next to each other, and writes all the names in one go. If it cannot fit the whole family, it writes none.

```mermaid
flowchart TB
  c[Client] --> api[Regional API<br/>auth, quota, validation]
  api --> q[Durable job queue]
  q --> s[Scheduler leader<br/>inventory in memory]
  s -->|one conditional transaction| db[(Allocation database<br/>exact)]
  s -->|start job J with token T| ag[Node agents<br/>one per host]
  ag -->|heartbeat every 10 s| s
  ag -->|metrics| ts[(Time-series store<br/>may be stale)]
  ts --> h[Health evaluator]
  h -->|mark UNHEALTHY or DRAINING| db
```

## The trick

There are two kinds of data here and they want opposite things. Allocation state is small and must be exact. Telemetry is enormous and may be 10 to 30 seconds old. Put them in different stores and never let telemetry sit on the reservation path. Then the whole "never give one GPU to two jobs" requirement collapses into one conditional, all-or-nothing write against the small exact store.

## The steps

1. **Ask what you may assume.**
   - What is a job? One GPU type, 1 to 1,000 GPUs, in one zone.
   - What does "best" mean? Healthy, free, close together on the network, least wasted capacity.
   - What do the 5 seconds cover? The decision and the reservation, not the job's start-up.
   - May a job span regions? No. Training needs its GPUs close together.
2. **Requirements, with the numbers to say out loud.**
   - Track every GPU: region, zone, rack, host, type, state. Health from every host every 10 seconds.
   - Answer a job in under 5 seconds at P99: assigned, queued, or no capacity.
   - Never one GPU to two jobs. A multi-GPU job gets all of its GPUs or none.
   - A region fails alone. Running jobs survive a scheduler outage.
   - Out of scope, and say why: billing, image pulls, preemption policy. None of them changes tracking or reservation.
3. **Numbers that drive decisions.**

| Quantity | Arithmetic | What it decides |
|---|---|---|
| Hosts | 100,000 GPUs / 8 per host = 12,500, about 625 per region | One scheduler can hold a region |
| Heartbeats | 12,500 hosts every 10 s = 1,250 per second worldwide | Heartbeats are cheap |
| Metric samples | 20 metrics per GPU = 2 million series, every 10 s = 200,000 samples per second | A time-series store, not a cache |
| Inventory | 100,000 rows × 1 KB = 100 MB | Fits in memory. Scoring is an in-memory scan |
| The 5 seconds | Queue 1 s, filter and score 50 ms, reserve 100 ms, tell agents 1 to 2 s: about 3 s | No cross-region call fits on the path |

4. **Entities.**
   - GPU: id, host, rack, zone, region, type, state, job id, version. States: AVAILABLE, RESERVED, RUNNING, DRAINING, UNHEALTHY.
   - Host: id, rack, zone, agent version, last heartbeat.
   - Job: id, tenant, GPU type, count, zone, priority, state.
   - Reservation: job id, GPU ids, token, expiry.
5. **API.**

```text
POST   /v1/jobs       {gpu_type, count, region, zone?, priority, idempotency_key} -> 202 {job_id, state}
GET    /v1/jobs/{id}  -> state, assigned GPUs, reason if pending
DELETE /v1/jobs/{id}  -> releases the GPUs
GET    /v1/capacity?region=&gpu_type=   -> free count per zone

Agent to control plane:
Heartbeat(host, gpu states, running jobs) -> commands: start job J with token T, stop job J
ReportMetrics(batch of samples)
```

   The idempotency key means a client that retries a timed-out request does not create a second job.
6. **Data flow for one job.** The client submits to the regional API. The API checks quota and queues the job. The scheduler leader pulls it, filters and scores in memory, and reserves the chosen GPUs in one transaction. It tells the agents on those hosts to start the job, with a token. The next heartbeat reports RUNNING.
7. **High-level design: three rows per region.**
   - Control plane, which decides: API, durable queue, a scheduler leader with a standby, a transactional allocation database, and a small lease store that gives the leader a token that only goes up.
   - Data plane, which does the work: an agent on every host. It heartbeats, starts and stops jobs, and reads the driver's counters. Running jobs do not need the control plane.
   - Telemetry path, which is high volume: agents to stateless collectors to a time-series store with rollups, then to dashboards and a health evaluator. The evaluator is the only bridge from telemetry to allocation: when its rules fire, it marks a GPU UNHEALTHY in the allocation database. The scheduler never reads raw metrics to decide whether a GPU is free.
8. **Deep dive: the race for the last GPUs.** Two GPUs are free. Job A wants 2, job B wants 3.

```sql
UPDATE gpu SET state = 'RESERVED', job_id = 'A'
WHERE id IN ('g1', 'g2') AND state = 'AVAILABLE';
-- commit only if exactly 2 rows changed; otherwise roll back
```

   A commits. B cannot find three, changes nothing, and stays pending with a reason. It never holds a partial set, so it cannot block a smaller job that would fit. With one leader per zone, decisions happen one after another and the race is rare. The conditional write is the safety net for the moment two schedulers both believe they lead. A reservation also expires: if the agents do not confirm RUNNING in time, the GPUs go back to AVAILABLE.
9. **Deep dive: what "best" means.** Filter first: right type, AVAILABLE, allowed zone, tenant within quota. Then score: closeness (same rack beats same cluster beats same zone) and best fit (a 2-GPU job goes to a host with 2 free, not to an empty host). Utilisation is not the test for free. A GPU reserved one second ago shows 0 percent and is taken. For a big job, treat the fleet as a tree, region to zone to rack to host, with a free count on every node. Walk down into any child that still has N free and stop when no single child does. That costs depth times fan-out, not a scan of every GPU.
10. **Deep dive: failures.** For each one say what keeps working, what stops, and how it recovers.

| Failure | Keeps working | Stops | Recovery |
|---|---|---|---|
| Scheduler leader dies | Running jobs, submissions | New placements | Standby takes the lease in seconds, rebuilds from the database |
| Old leader wakes up | Everything | Nothing | Its token is lower. Database and agents reject it |
| Agent silent for 3 heartbeats | Other hosts | Placements on that host | Host is suspect, then its jobs are re-queued |
| GPU fault | Other GPUs | That GPU | Marked UNHEALTHY, drained, repaired, burned in, returned |
| Time-series store down | Placement on last known health | New health decisions | Agents buffer and resend |
| Allocation database down in a region | Running jobs | New placements there | Choose consistency, say so. Client may try another region |

11. **Scale to a million GPUs.** Every region runs the full stack. The global layer only routes a request to its region and serves a read-only capacity view from regional rollups. What breaks first: telemetry, at 2 million samples per second, so shard collectors and the store by host. Next, one scheduler per region becomes one per zone. Then scoring: keep free counts per rack so most racks are skipped. The allocation database stays small, about 1 GB.

## In GPU infrastructure

This is close to my day job, so here is what the whiteboard version leaves out. "Free" and "healthy" are different facts from different sources, and the fleet I work on has been hurt most when they were mixed. A GPU that reports zero utilisation may be reserved, or may have fallen off the bus. The health gate has to be boring: Xid errors, memory error counts, temperature, link state, each with a fixed threshold, and a burn-in pass before a repaired host is offered again. And placement quality is not cosmetic. The same 64 GPUs can be a fast job or a slow one depending on which switches sit between them, which is the subject of [Design a Topology-Aware GPU Scheduler](/teach/gpu-ai/design-a-topology-aware-gpu-scheduler/).

## What I am listening for

- The split between exact allocation state and stale telemetry, in the first ten minutes.
- All or nothing for a multi-GPU job, and how the write enforces it.
- Whether a cache is your source of truth. A read followed by a write is not atomic.
- What still works when each box dies. Running jobs must not care.
- "Telemetry breaks first at a million", with the number.

{{< remember >}}
- **Two kinds of data.** Allocation is small and exact. Telemetry is huge and may be stale.
- **One conditional transaction.** All the GPUs or none, so no double assignment and no partial hold.
- **Utilisation is not free.** Only the allocation state says free.
- **The region is the failure domain.** The global layer routes and reports.
- **Old leaders are stopped by a token** checked at the database and the agents.
{{< /remember >}}

**With AI on the table.** The assistant draws these boxes in seconds. I would happily use it to read a sick GPU's error history and suggest a diagnosis. I would not let it near the reservation write or the health gate, and I ask you to tell me why in one sentence each.

## Go deeper

- [Design Leader Election](/teach/systems/design-leader-election/). The deep dive on "what if the scheduler dies".
- [Design a Fleet Health Score](/teach/gpu-ai/design-a-fleet-health-score/). What sits behind the UNHEALTHY flag.
- [Kubernetes scheduler](https://kubernetes.io/docs/concepts/scheduling-eviction/kube-scheduler/). Filter then score, in a production scheduler.
- [Slurm overview](https://slurm.schedmd.com/overview.html). How an HPC scheduler models nodes, partitions and jobs.
