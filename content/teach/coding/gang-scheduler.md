---
title: "Schedule a Gang of GPUs"
date: 2026-10-03T09:00:00-07:00
difficulty: "Medium. Simple rules, and one rule that must never be broken"
tags: ["Coding", "Practical", "Scheduling", "Greedy", "Design"]
summary: "Place jobs on a cluster of eight-GPU nodes. A small job goes on the tightest node that fits. A big job needs whole empty nodes, all of them or none. Plan the whole placement first and only then change any state."
mermaid: true
draft: false
---

## The question

Write a class `Scheduler` for a cluster where every node has 8 GPUs.

- `Scheduler(nodes)` takes a dictionary from node name to free GPUs, 0 to 8.
- `submit(job_id, gpus)` places the job now and returns the list of node names it landed on, or `None` if it cannot be placed right now.
- `release(job_id)` gives back exactly what that job held. Releasing an unknown or already released job does nothing.
- `free()` returns a copy of the free map.

Placement rules. A job of 8 GPUs or fewer must fit on one node: pick the node with the least free GPUs that still fits, and break ties by name. A job of more than 8 must be a multiple of 8, and takes that many completely free nodes, in name order. If the job cannot be placed, return `None` and change nothing. Never place part of a job. Zero or negative GPUs, a job ID that is already running, or a request above 8 that is not a multiple of 8 raise `ValueError`.

## Explain it to a ten-year-old

A restaurant where every table seats eight. A couple is seated at the table with the fewest empty chairs that still has two, so the big empty tables are saved. A party of sixteen needs two completely empty tables. If there is only one, they wait outside. You do not seat eight of them and leave eight standing, because half a party cannot start dinner and now a table is wasted. That is a gang: everyone sits or nobody does.

```mermaid
flowchart TB
  sub["submit(job_id, gpus)"] --> v{Valid request?}
  v -- no --> err[ValueError]
  v -- yes --> size{8 or fewer?}
  size -- yes --> bf["Best fit: least free node<br/>that still fits, then name"]
  size -- no --> whole["Need gpus / 8 nodes<br/>with all 8 free"]
  bf --> plan{Complete plan<br/>found?}
  whole --> plan
  plan -- no --> none[Return None, touch nothing]
  plan -- yes --> commit[Subtract GPUs, remember<br/>the plan under job_id]
  style none fill:#fecaca,stroke:#dc2626
  style commit fill:#fed7aa,stroke:#ea580c
```

A tiny run on `{"a": 8, "b": 3, "c": 5, "d": 8}`:

| Call | Why | Result | Free after |
|---|---|---|---|
| `submit("j1", 2)` | b has 3 free, the tightest fit | `["b"]` | a 8, b 1, c 5, d 8 |
| `submit("j2", 16)` | two whole nodes, a and d | `["a", "d"]` | a 0, b 1, c 5, d 0 |
| `submit("j3", 8)` | no node has 8 free | `None` | unchanged |
| `submit("j4", 4)` | only c fits | `["c"]` | a 0, b 1, c 1, d 0 |
| `release("j2")` | gives back a and d | | a 8, b 1, c 1, d 8 |
| `submit("j3", 8)` | allowed again, it was never running | `["a"]` | a 0, b 1, c 1, d 8 |

## The trick

Plan, then commit. Build the complete list of `(node, gpus)` for the job without touching the free map. If the plan is short, return `None` and you have nothing to undo. Only a complete plan is applied. The same list, stored under the job ID, is exactly what `release` hands back, so release can never return the wrong amount. Best fit for small jobs is not about the small job. It is about keeping whole nodes empty for the next big one.

## The steps

**Stage 1, the minimal correct version.** Single-node jobs only. Scan for nodes that fit, take the minimum of `(free, name)`, subtract, record.

**Stage 2, the extension.** Whole-node gangs and `release`. This is where the all-or-nothing rule arrives, and where a partly used node must not count as whole.

```python
NODE_SIZE = 8

class Scheduler:
    def __init__(self, nodes):
        self._free = dict(nodes)     # node -> free GPUs
        self._jobs = {}              # job_id -> list of (node, gpus)

    def submit(self, job_id, gpus):
        if gpus <= 0:
            raise ValueError("gpus must be positive")
        if gpus > NODE_SIZE and gpus % NODE_SIZE:
            raise ValueError("a multi-node job must ask for whole nodes")
        if job_id in self._jobs:
            raise ValueError("job is already running")
        if gpus <= NODE_SIZE:
            fits = [(free, name) for name, free in self._free.items() if free >= gpus]
            if not fits:
                return None
            plan = [(min(fits)[1], gpus)]            # tightest fit, then name
        else:
            need = gpus // NODE_SIZE
            empty = sorted(n for n, free in self._free.items() if free == NODE_SIZE)
            if len(empty) < need:
                return None                          # all or nothing
            plan = [(name, NODE_SIZE) for name in empty[:need]]
        for name, g in plan:                         # commit only a complete plan
            self._free[name] -= g
        self._jobs[job_id] = plan
        return [name for name, _ in plan]

    def release(self, job_id):
        for name, g in self._jobs.pop(job_id, []):
            self._free[name] += g

    def free(self):
        return dict(self._free)
```

`submit` is O(n) for a small job and O(n log n) for a gang, with `n` nodes. `release` is O(nodes in the job). Space is O(nodes + running placements).

**Stage 3, the follow-ups, usually in this order.**

1. *Queue what does not fit.* Keep a FIFO of waiting jobs. On every `release`, walk the queue from the front and place what now fits.
2. *Starvation.* A 16-GPU job waits for ever behind a stream of 2-GPU jobs, because best fit keeps finding room for the small ones and two nodes are never empty together. Fix it with a reservation: once the big job has waited long enough, stop placing small jobs on the nodes it needs. Or age priorities so a long wait wins.
3. *Faster than a scan.* Bucket nodes by free count, nine buckets from 0 to 8. Best fit is "the first non-empty bucket at or above the request", and the whole-node list is bucket 8.
4. *Topology.* Sixteen GPUs across two nodes in the same rack are worth more than two nodes at opposite ends of the hall. Prefer whole nodes that share a rack, then a row.

**The 45 minutes.** Five to restate and ask "may a big job use partly free nodes?" and "is `None` an error or a wait?". Twenty to code. Ten to run, fix and add one test: a gang that almost fits, then check `free()` did not move. Ten for follow-ups. While typing, say "I build the plan first so a failure needs no rollback".

## The template

```python
plan = FIND_PLACEMENT(request, state)    # read only: never touches state
if plan is None:
    return None                          # nothing to undo
for resource, amount in plan:            # COMMIT: the only place state changes
    state[resource] -= amount
held[OWNER] = plan                       # what release must hand back, exactly
```

Booking seats for a group, reserving several meeting rooms for one event, allocating memory pages for one request: check everything, then take everything. If the take could fail halfway, you need a rollback, so arrange things so it cannot.

## In GPU infrastructure

A distributed training job is a gang by nature. Every rank must start together, and seven nodes out of eight is not a slower job, it is no job. A scheduler that hands out partial placements strands expensive GPUs holding nothing while they wait for the last node. Best fit matters for the same reason at the other end: scatter small inference jobs one per node and a fleet with half its GPUs free cannot place a single whole-node job. That is fragmentation, and it is the first thing I look at when a cluster reports plenty of free capacity and a long queue at the same time.

## What I am listening for

- **Partial placement.** Subtracting as you scan, then discovering you are one node short. Now show me the rollback, or do not need one.
- **Counting a partly used node as whole.** A node with 6 free is no use to a 16-GPU job. Only a node with all 8 free counts.
- **A failed submit that leaves a trace.** After `None`, the same job ID must be accepted later.
- **Release that recomputes.** Give back what was recorded, not what you think the job asked for.
- **First fit called best fit.** Tell me which one you wrote and what it does to the big jobs.

## Where it leads

- [Design a Topology-Aware GPU Scheduler](/teach/gpu-ai/design-a-topology-aware-gpu-scheduler/): follow-up four, as a whole design.
- [Design a Distributed Job Scheduler](/teach/systems/design-a-distributed-job-scheduler/): the queue, the leases and the retries around this class.

{{< remember >}}
- **Plan first, commit last.** A failed placement changes nothing.
- **A gang is all or nothing.** Never place part of a job.
- **Best fit protects whole nodes.** Small jobs go in the tightest gap.
- **Store the plan.** Release hands back exactly that.
- **Starvation is the next question.** Have reservations or ageing ready.
{{< /remember >}}

## Go deeper

- [Bin packing problem](https://en.wikipedia.org/wiki/Bin_packing_problem), for first fit against best fit and why neither is optimal.
- [Slurm scheduling configuration guide](https://slurm.schedmd.com/sched_config.html), for how a real scheduler handles backfill behind a waiting big job.
- [Gang scheduling](https://en.wikipedia.org/wiki/Gang_scheduling), the term and its history.

**With AI on the table.** The assistant will write a greedy loop that subtracts as it goes. I ask you to submit a 24-GPU job to a cluster with two empty nodes and show me `free()` afterwards. If the numbers moved, find out why before you fix it. Then I ask how the big job ever gets to run. Spotting the half-applied update in generated code is the whole exercise.
