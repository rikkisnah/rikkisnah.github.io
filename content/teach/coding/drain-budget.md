---
title: "Drain Nodes Within a Budget"
date: 2026-10-02T09:00:00-07:00
difficulty: "Medium. A sliding window with a second piece of state that tempts you to mix them up"
tags: ["Coding", "Practical", "Sliding Window", "Queue", "Rate Limiting"]
summary: "Automation may take bad nodes out of service, but only so many per cluster in any window of time. Keep a queue of recent drain times per cluster, drop the old ones from the front, and say no when the queue is full. Repairing a node does not refund the budget."
mermaid: true
draft: false
---

## The question

Write a class `DrainBudget(max_drains, window_seconds)`. It is the safety catch on automation that drains unhealthy nodes.

- `try_drain(cluster, node, now)` returns `True` and records the drain only if fewer than `max_drains` drains were allowed for that cluster in the window `(now - window_seconds, now]`. Otherwise it returns `False` and records nothing.
- `release(cluster, node)` says the node is repaired and back. It marks the node as no longer drained. It does not give any budget back.
- `drained(cluster)` returns the set of nodes currently drained in that cluster, as a copy.

`now` is passed in, in seconds, and never goes backwards within a cluster. A drain at exactly `now - window_seconds` has expired. A node that is already drained returns `True` without using budget. Clusters are independent. Zero or negative arguments to the constructor raise `ValueError`.

## Explain it to a ten-year-old

A teacher lets at most two children leave the classroom in any ten minutes. She writes the time on the board each time someone leaves. When a third child asks, she rubs out any times older than ten minutes and counts what is left. Two times still on the board means "not yet". A child coming back does not rub out a time. The rule is about how fast children leave, not how many are out. She also keeps a separate list of who is out, so she can answer that question too.

```mermaid
flowchart TB
  req["try_drain(cluster, node, now)"] --> dup{Node already<br/>drained?}
  dup -- yes --> t1[True, no budget used]
  dup -- no --> prune[Drop times at or before<br/>now minus window]
  prune --> full{Times left<br/>at the cap?}
  full -- yes --> no[False, record nothing]
  full -- no --> yes[Append now, add node<br/>to drained set, True]
  style no fill:#fecaca,stroke:#dc2626
  style yes fill:#fed7aa,stroke:#ea580c
```

A tiny run with `DrainBudget(2, 60)` on one cluster:

| Call | Times in window | Answer |
|---|---|---|
| drain a at 0 | 0 | True |
| drain b at 10 | 0, 10 | True |
| drain c at 20 | 0, 10 | False, at the cap |
| drain a at 30 | 0, 10 | True, already drained, nothing recorded |
| drain c at 60 | 10, 60 | True, the drain at 0 expired exactly now |
| drain d at 65 | 10, 60 | False |
| drain d at 70 | 60, 70 | True, the drain at 10 expired |

## The trick

Keep two things per cluster and never let one stand in for the other. A queue of timestamps answers "how many drains did I allow recently?" A set of node names answers "who is out right now?" The queue is the budget. The set is bookkeeping. `release` touches only the set. Because time only moves forward, the oldest timestamp is always at the front of the queue, so expiring old entries is popping from the left until the front is young enough.

## The steps

**Stage 1, the minimal correct version.** One deque of times per cluster. Prune, compare the length to the cap, append.

**Stage 2, the extension.** Add the drained set, `release`, the already-drained shortcut and `drained()` returning a copy. Order matters inside `try_drain`: check for a repeat first, then prune, then decide.

```python
from collections import deque

class DrainBudget:
    def __init__(self, max_drains, window_seconds):
        if max_drains <= 0 or window_seconds <= 0:
            raise ValueError("max_drains and window_seconds must be positive")
        self.max_drains, self.window = max_drains, window_seconds
        self._times = {}     # cluster -> deque of times of allowed drains
        self._drained = {}   # cluster -> set of nodes that are out right now

    def try_drain(self, cluster, node, now):
        if node in self._drained.get(cluster, ()):
            return True                              # already out: no new budget
        times = self._times.setdefault(cluster, deque())
        while times and times[0] <= now - self.window:
            times.popleft()                          # too old to count
        if len(times) >= self.max_drains:
            return False                             # refuse, record nothing
        times.append(now)
        self._drained.setdefault(cluster, set()).add(node)
        return True

    def release(self, cluster, node):
        self._drained.get(cluster, set()).discard(node)   # budget is not refunded

    def drained(self, cluster):
        return set(self._drained.get(cluster, ()))
```

`try_drain` is O(1) amortised: each timestamp is appended once and popped once. Memory is at most `max_drains` timestamps per cluster, plus the drained sets.

**Stage 3, the scale and safety follow-ups.**

- *Idle clusters leak.* The code above leaves an empty deque and an empty set behind for every cluster it has ever seen. Delete the dictionary entry when its deque is empty after pruning, and when its set is empty after a release.
- *Threads.* Check-then-append is a race: two threads both see one slot left. Take a lock around the body of `try_drain`. One lock per cluster keeps clusters from blocking each other.
- *Two controller processes.* Each has its own memory, so each allows `max_drains` and the real limit doubles. The count must live in a shared store with an atomic check-and-increment.
- *A second cap.* "Never more than five percent of a cluster drained at once, whatever the rate." That one uses the set, not the queue: compare `len(drained)` to the cluster size. Now `release` does matter for the second rule and still does not for the first.

**The 45 minutes.** Five to restate and ask the three questions that decide the design: per cluster or global, does a refused request use budget, does a release give budget back. Twenty to code. Ten to run, fix and add a boundary test at exactly the window. Ten for follow-ups. While typing, say "strictly fewer than the cap" and "I return a copy so the caller cannot edit my state".

## The template

```python
window = STATE.setdefault(KEY, deque())      # one queue of event times per KEY
while window and window[0] <= now - WINDOW:  # EXPIRY: decide who owns the boundary
    window.popleft()
if len(window) >= LIMIT:
    return False                             # over budget: record nothing
window.append(now)
return True
```

This is the sliding window log from rate limiting, with the user ID swapped for a cluster name. Counting recent requests, limiting log messages per second, capping pages to an on-call engineer: all the same loop.

## In GPU infrastructure

Automated remediation is the most dangerous thing a fleet team builds, because it is fast and confident. A bad health check, pushed everywhere, will mark every node unhealthy at once. Without a budget, the automation then drains a whole cluster in a minute and takes every training job with it. The budget turns a fleet-wide outage into two drained nodes and a page. I want the cap to be on rate, per failure domain, and I want a refused drain to be loud, because a budget that is constantly hit is itself the signal that the detector is wrong.

## What I am listening for

- **`release` giving budget back.** Then drain, repair, drain, repair empties the cluster as fast as repairs complete.
- **The boundary.** A drain at exactly `now - window_seconds` has expired, so the comparison is `<=`. Off by one here passes every casual test.
- **Recording a refused request.** Refusals must not fill the window, or a node that keeps asking locks everyone out.
- **Charging twice for the same node.** A repeat `try_drain` on a drained node is `True` and free.
- **Returning the internal set.** The caller adds a name to it and your state is wrong.

## Where it leads

- [Score Node Health](/teach/coding/node-health/): the thing that asks for the drain.
- [Triage a Fleet From Its Health Reports](/teach/coding/fleet-triage/): a budget per rack, inside a bigger pipeline.

{{< remember >}}
- **Queue of times is the budget. Set of names is who is out.** Two questions, two structures.
- **Prune from the left, then count.**
- **Refused means nothing recorded.**
- **Release does not refund.** The cap is on rate.
- **Shared limit needs shared, atomic state.**
{{< /remember >}}

## Go deeper

- [Number of Recent Calls on LeetCode](https://leetcode.com/problems/number-of-recent-calls/), the same deque with nothing else around it.
- [Design a Rate Limiter](/teach/systems/design-a-rate-limiter/), for sliding window against token bucket and where the shared counter lives.
- [Kubernetes disruption budgets](https://kubernetes.io/docs/tasks/run-application/configure-pdb/), the "how many may be out at once" cap as a real feature.

**With AI on the table.** The assistant gives you a clean sliding window and almost always refunds budget on release, because that feels fair. I ask you to explain why that is wrong for a blast-radius limit. Then I ask what happens when two copies of the controller run. You are being asked to protect a fleet from your own automation, and the tool does not know that.
