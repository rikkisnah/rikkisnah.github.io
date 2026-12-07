---
title: "Reserve the Nearest Free Machines"
date: 2026-10-27T09:00:00-07:00
difficulty: "Hard. A search, a reservation and a race, all done by neighbours passing messages"
tags: ["Systems", "Distributed Protocols", "Graphs", "Scheduling", "Message Complexity"]
summary: "No scheduler, no map. A job lands on one machine and needs k free machines nearby, reserved for it alone. Search in growing rings, let each free machine hold itself as the search passes, then keep exactly k and let the rest go."
mermaid: true
draft: false
---

## The question

A network of GPU machines. Each machine knows only its direct neighbours and can send messages only to them. There is no central scheduler. Each machine knows whether it is free or busy. A job arrives at one machine and needs k free machines, as close to that machine as possible, counted in hops. The k machines must be reserved for this job and for no other. Design the protocol. Then say how many messages it sends and how long it takes.

## Explain it to a ten-year-old

You need three friends for a game, and you want the ones sitting closest. You may only talk to the children next to you. First you ask just them: "if you are free, put your hand up and keep it up for me." Not enough hands. So you ask again, and this time they also ask the children next to them. Each child tells whoever asked them how many hands are up behind them. Now you count four hands, one more than you need. You say "you two, and one from over there, come and play", and the fourth child puts their hand down. If you had run off without saying anything, every hand would drop by itself after a few seconds.

```mermaid
flowchart TB
  A[A starts<br/>busy, needs 3] --> B[B<br/>busy]
  A --> C[C<br/>free, HELD then COMMITTED]
  B --> D[D<br/>free, COMMITTED]
  B --> E[E<br/>free, HELD then RELEASED]
  C --> F[F<br/>busy]
  C --> G[G<br/>free, COMMITTED]
  E -.-> H[H<br/>never asked]
  F -.-> I[I<br/>never asked]
```

## The trick

Three small ideas stacked. Search in rings that double in radius, so the cost grows with the area searched and not with the size of the network. Make the search itself place a temporary hold with a short lease, so nothing can be stolen between "found" and "taken". Then run a second pass down the same tree that commits exactly k and releases the rest. A machine holds for one job at a time, and only a held machine can be committed. That one sentence is the whole safety argument.

## The steps

1. **Ask what you may assume.** Connected network? Reliable two-way links? Unique IDs? Can machines crash mid-protocol? One job at a time or several? What if fewer than k are free? If told to decide: connected, reliable but slow, unique IDs, 100,000 machines with about 10 links each and about 30 percent free, k of 8 and later 1,000. If there are not k, answer "not available" and keep nothing.
2. **Requirements, with the numbers to say out loud.**
   - Exactly k machines, or a clear "not available".
   - No machine is ever given to two jobs.
   - The machines are as near to the starter as possible. Extra holds become free again.
   - Messages grow with the area searched. Time grows with the radius.
   - Nothing stays reserved for ever when a machine dies.
3. **Say why the simple ideas fail.**
   - Flood the whole network and collect the free machines: that is [counting by flood and echo](/teach/systems/count-the-machines-in-a-network/), about a million messages to find 8 machines.
   - Search first, then tell the k winners: between the search and the telling, another job takes one of them.
   - Grab every free machine the search touches and keep them: safe, but it takes far more than k and starves other jobs.
4. **Entities: state and messages.** Each machine is FREE, HELD for a job with a lease of about 5 seconds, or COMMITTED to a job. For each open job it remembers its parent, who it is waiting for, and the count each child reported.

| Message | Meaning |
|---|---|
| `PROBE(job, round, hops_left)` | Join my tree. Hold yourself if you are free |
| `REPORT(job, round, held)` | My subtree holds this many |
| `COMMIT(job, quota)` | Keep this many below you |
| `RELEASE(job)` | Free everything below you |

   The job ID is the start time plus the starter's ID. An older job has priority.
5. **The protocol.**

```text
starter, round with radius r: send PROBE(j, rd, r - 1) to every neighbour

on PROBE(j, rd, h) from s:
  if (j, rd) already seen: send REPORT(j, rd, 0) to s; return
  parent = s; held = 0
  if state is FREE or HELD(j):
    state = HELD(j); lease = now + 5 s; held = 1
  waiting = neighbours - {s} if h > 0 else {}
  send PROBE(j, rd, h - 1) to waiting
  if waiting is empty: send REPORT(j, rd, held) to s

on REPORT(j, rd, c) from s:
  child[s] = c; waiting.remove(s)
  if waiting is empty: send REPORT(j, rd, held + sum(child)) to parent

on COMMIT(j, q) from parent:
  if held and q > 0: state = COMMITTED(j); q -= 1
  elif held: state = FREE
  for each child s with child[s] > 0:
    give = min(q, child[s]); q -= give
    send COMMIT(j, give) to s if give > 0 else RELEASE(j)

on RELEASE(j) or lease expiry:
  if state is HELD(j): state = FREE
  pass RELEASE(j) to children that hold
```

   A busy machine still passes the PROBE on. Busy means its GPUs are in use, not its network. A repeated PROBE gets a zero, which closes the link and breaks cycles. When every neighbour of the starter has reported, the round is complete, with no timeout. If the total is k or more, commit. If not, double r and probe again, leaving holds in place. If r hits its limit, release everything and answer "not available".
6. **Walk one example.** Nine machines, k = 3. A is the starter. A, B and F are busy.
   - Radius 1. A probes B and C. B is busy and reports 0. C is free, holds, reports 1. Total 1, not enough.
   - Radius 2. A probes B and C again. C keeps its hold. B probes C, D and E. C probes B, F and G. B and C answer each other with 0.
   - D, E and G are free: each holds and reports 1. F is busy and reports 0. Nobody asks H or I.
   - B reports 2. C reports 1 for itself plus 1 for G, so 2. A has 4, which is enough.
   - A sends COMMIT(2) to C and COMMIT(1) to B. C keeps itself and commits G. B commits D and releases E.
   - Result: C, D and G are committed. E is free again.
7. **Why it is correct.** One hold at a time per machine, and only held machines commit, so no double assignment. The first PROBE fixes the parent, so the probed machines form a tree and each hold is counted once. The quotas handed down add up to k, so exactly k commit. All of them are within r hops, and because r doubles, r is less than twice the smallest radius that would have worked.
8. **Complexity.** Let n_r be the machines within r hops and E_r the links among them.
   - Search: at most 2 messages per link inside the radius, when a crossing PROBE counts as the reply. Commit and release: at most one per tree link, n_r - 1.
   - All rounds together are O(E_r) for the final radius, because each ring is much bigger than the ones before it.
   - Time per round: r hops out, r back, r for the commit. 3r hops.
   - The small example costs about two dozen messages. A tiny network saves nothing. The saving shows at scale.
9. **Scale it.** For k = 8 at 30 percent free, the search must reach about 27 machines. Radius 1 reaches 10. Radius 2 reaches about 100. So two rounds, roughly 110 machines and 550 links: about 1,100 search messages plus about 110 to commit or release. Around 1,200 messages and about 10 ms at 1 ms per hop, against a million for the full flood. For k = 1,000 you need about 3,300 machines, radius 4, on the order of 100,000 messages. Reports carry counts, never lists of machines.

| Design | Messages | Time | Safe with two jobs | Takes only k |
|---|---|---|---|---|
| Flood all, then pick | About 1,000,000 | O(D) | No | Yes |
| Flood all with holds | A little more | O(D) | Yes | Holds everything first |
| Ring search, hold, commit | About 1,200 | 3r hops | Yes | Yes |
| Central scheduler | k plus 2 | One round trip | Yes | Yes, but it needs an inventory |

10. **Deep dive: two jobs at once.** A machine held for job 1 reports 0 to job 2 and still passes job 2's PROBE on. If both jobs fall short, both release. Without a rule they retry together and fail together for ever: a livelock. The rule: the older job retries at once, the younger waits a random time first. One of them always makes progress.
11. **Deep dive: failures.**
    - Lost or repeated message: the link retries, and job ID plus round removes repeats. Hold, commit and release are all safe to apply twice.
    - The starter dies: no COMMIT ever arrives, and every hold expires with its lease.
    - A child dies while its parent waits: keep-alives while a job is open. The parent drops the silent child and reports what it has.
    - A held machine dies before COMMIT: the job is one short. Use a spare hold from the tree or run another round.
    - A PROBE arrives later by a shorter path with more hops left: pass it on again, so the ring is not cut short.

## In GPU infrastructure

On a real fleet there is a scheduler with an inventory, and it should stay that way. A central scheduler sees every free machine and is far simpler to reason about. But two parts of this protocol are things I rely on. Hold, then commit, with a lease on the hold, is exactly how a gang of GPU hosts gets reserved for one training job: all of them or none, and a crashed requester never strands capacity. And "near" on a real fabric is not hops in a flat graph. It is the same rack, then the same leaf switch, then the same pod, so the rings become a walk up the switch tree. See [Design a GPU Allocator](/teach/systems/design-a-gpu-allocator/) for the centralised answer to the same need.

## What I am listening for

- That search and reservation cannot be two separate steps. The gap between them is the bug.
- A lease on every hold, before I kill the starter.
- How the starter knows a round is complete without a timeout.
- The livelock between two jobs, and a rule that breaks it.
- The honest comparison with a central scheduler, and when you would stop using this.

{{< remember >}}
- **Search in rings: 1, 2, 4.** Cost follows the area, not the network.
- **The search places the hold.** No gap between found and taken.
- **Commit exactly k down the tree, release the rest.** Holds expire on their own.
- **One hold per machine.** That is why no machine serves two jobs.
- **Older job first, younger backs off.** Or two jobs starve each other for ever.
{{< /remember >}}

**With AI on the table.** The assistant will propose two-phase commit and stop. I ask for the message count for k = 8 in a network of 100,000, and then I start a second job next door at the same instant. Show me which machine each job ends up with.

## Go deeper

- [Wikipedia: Two-phase commit protocol](https://en.wikipedia.org/wiki/Two-phase_commit_protocol). Hold then commit, in its database form.
- [Wikipedia: Breadth-first search](https://en.wikipedia.org/wiki/Breadth-first_search). The ring search is BFS with a hop limit.
- [Design Failure Detection](/teach/systems/design-failure-detection/). How a parent notices the silent child.
