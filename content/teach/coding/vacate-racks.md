---
title: "Vacate Racks Within a Budget"
date: 2026-11-30T09:00:00-08:00
difficulty: "Medium. Logic dense: one exclusion rule, one greedy, and a follow-up where the greedy stops working"
tags: ["Coding", "Practical", "Greedy", "Hash Map", "GPU"]
summary: "Empty as many racks as you can for a migration budget. A rack that runs any other service can never be emptied, so remove those first. Then take the cheapest racks until the money runs out. Two hash structures and one sort. Change the goal from racks to hosts and it becomes a knapsack."
mermaid: true
draft: false
---

## The question

A fleet is a list of hosts. Each host is a dict:

```python
{"host": "h1", "rack": "r1", "service": "train", "cost": 3}
```

`service` is `None` for an idle host. `cost` is the price of migrating that host's workload off the rack. You are given a target service and a budget. Vacate as many racks as you can, so they can be repurposed.

The rules, which you get by asking: a rack can be vacated only if every host on it runs the target service or is idle. The cost of a rack is the sum of the costs of its target-service hosts. A rack with no target-service host is not a candidate, because there is nothing to move.

- Part 1: `max_racks_vacated(hosts, target, budget)` returns the count.
- Part 2: `racks_to_vacate(hosts, target, budget)` returns the rack IDs in the order chosen.
- Part 3: the same host may be reported twice, a cost may be missing, and the budget may be negative.

## Explain it to a ten-year-old

You have some pocket money and you want to clear as many shelves as you can by paying your sister to carry the toys away. She charges per toy. Some shelves also hold your brother's things, and nobody may touch those, so those shelves can never be cleared. Cross them off first. Then clear the cheapest shelf, then the next cheapest, until the money runs out.

```mermaid
flowchart TB
  h["every host, one pass"] --> s{"service?"}
  s -- idle --> skip["ignore"]
  s -- "other service" --> b["add rack to blocked"]
  s -- target --> c["add cost to<br/>cost_by_rack"]
  b --> e["candidates = racks with<br/>target hosts, minus blocked"]
  c --> e
  skip --> e
  e --> g["sort by cost, then rack ID<br/>take while it fits the budget"]
  style g fill:#fed7aa,stroke:#ea580c
```

Five racks, target `train`:

```
A: a1 train cost 2, a2 idle
B: b1 train cost 1, b2 infer cost 1
C: c1 train cost 4
D: d1 train cost 1, d2 train cost 1
E: e1 idle
```

B runs `infer`, so it is blocked. E has nothing to vacate. That leaves A at 2, D at 2 and C at 4. With a budget of 4: A and D, in that order, because ties go to the smaller rack ID. With 7: still A and D. With 8: A, D and C.

## The trick

Two ideas, in this order.

First, the exclusion. A rack running any non-target service can never be emptied, whatever the budget. Remove those racks before you think about cost, and say so without being asked.

Second, the greedy. To get the most items under a budget, take the cheapest first. The reason is an exchange argument: if a best answer holds a dearer rack and skips a cheaper one, swap them. The count is the same and the cost is no higher. So some best answer is exactly the cheapest racks, and sorting finds it.

The slow version, for comparison: try every subset of the eligible racks, O(2^r × r). That is too slow past about 25 racks.

Six questions before code. Is a rack's cost the sum over its hosts, or fixed per rack? Do idle hosts block a rack? Does a rack with no target hosts count as emptied? How are ties broken? Can a host appear twice? Can the budget be zero?

## The steps

1. One pass over the hosts. An idle host is skipped. A host on another service puts its rack in `blocked`. A target host adds its cost to `cost_by_rack` and puts its rack in `has_target`.
2. Candidates are the racks in `has_target` that are not in `blocked`.
3. Sort the candidates as `(cost, rack)` pairs. That gives cheapest first with ties by rack ID.
4. Walk the sorted list. Take a rack while the running total stays within the budget. Stop at the first one that does not fit: everything after it costs at least as much.
5. Part 3: keep the last record for a repeated host before the pass. A target host with a missing or invalid cost blocks its rack, because you cannot price it. A negative budget raises `ValueError`.

```python
from collections import defaultdict


def _dedupe(hosts):
    latest = {}
    for h in hosts:
        latest[h["host"]] = h            # the same host reported twice: last record wins
    return list(latest.values())


def racks_to_vacate(hosts, target, budget):
    if budget < 0:
        raise ValueError("budget must be >= 0")
    cost_by_rack = defaultdict(int)     # rack -> total cost of its target hosts
    has_target = set()
    blocked = set()                     # racks running a non-target service, or bad data
    for h in _dedupe(hosts):
        rack, svc = h["rack"], h.get("service")
        if svc is None:
            continue                    # idle hosts neither block nor cost
        if svc != target:
            blocked.add(rack)
            continue
        cost = h.get("cost")
        if not isinstance(cost, (int, float)) or isinstance(cost, bool) or cost < 0:
            blocked.add(rack)           # cannot price this rack, so do not offer it
            continue
        has_target.add(rack)
        cost_by_rack[rack] += cost
    candidates = sorted((cost_by_rack[r], r) for r in has_target - blocked)
    chosen, spent = [], 0
    for cost, rack in candidates:
        if spent + cost > budget:
            break                       # sorted ascending: nothing later fits either
        spent += cost
        chosen.append(rack)
    return chosen


def max_racks_vacated(hosts, target, budget):
    return len(racks_to_vacate(hosts, target, budget))
```

With n host rows and r racks this is O(n + r log r) time. Space is O(r) for the maps, plus O(n) for the dedupe in Part 3. Every host row must be read once, so the pass cannot be cheaper. Part 1 is one line on top of Part 2, so write Part 2 first.

**The follow-ups.**

- **Maximise freed hosts.** Now each rack has a weight (its cost) and a value (its host count), and this is 0/1 knapsack. Greedy fails. Budget 10: rack A costs 6 and frees 12 hosts, racks B and C cost 5 each and free 5 hosts each. Cheapest first takes B and C for 10 hosts. The best is A alone for 12. The fix is dynamic programming over the budget, O(r × budget), a table indexed by budget, in the family of [Coin Change](/teach/coding/coin-change/).
- **Others to expect.** Destination capacity for the migrated hosts, racks that share a power domain, streaming input, and several target services at once.

**The clock, for a 40 minute target.** The first five minutes are talk only: restate, the six questions, the two constraints, the data structures, the complexity. Then code, run the five-rack example, and ask which part I want more depth on.

## The template

```python
total = defaultdict(int)                         # group -> cost
blocked = set()                                  # groups that can never be chosen
for item in ITEMS:
    if DISQUALIFIES(item):
        blocked.add(GROUP(item)); continue
    total[GROUP(item)] += COST(item)

chosen, spent = [], 0
for cost, group in sorted((c, g) for g, c in total.items() if g not in blocked):
    if spent + cost > BUDGET:
        break
    spent += cost; chosen.append(group)
```

Group, exclude, sort, take while it fits. The proof technique is the same as for interval scheduling. [Drain Nodes Within a Budget](/teach/coding/drain-budget/) is the other budget question on this site, with time in place of money.

## In GPU infrastructure

This is a real planning job. A new GPU generation needs floor space and power, and one way to get both is to empty racks of an older one. A rack is only free when every host is off it, so a rack that also holds a storage or control-plane host is out of the plan, however cheap its GPU hosts are to move. Count racks when whole racks are what the new hardware needs.

## What I am listening for

- Whether you say "a rack with any other service is out" before I hint at it.
- Whether you can say why cheapest first is right, in two sentences.
- Whether the names carry the design: `cost_by_rack`, `blocked`, `has_target`.
- Whether ties are fixed, so two correct programs print the same list.
- Whether you see that freed hosts is a different problem, and can give a case where the greedy loses.

{{< remember >}}
- **Exclude first.** Any non-target service on a rack blocks it for good.
- **Cheapest first maximises the count.** Exchange argument: swap a dear rack for a cheap one.
- **A dict for cost, a set for blocked.** One pass over the hosts.
- **Sort `(cost, rack)`.** The tuple gives the tie-break for free.
- **Count is greedy, value is knapsack.** Know the example that breaks the greedy.
{{< /remember >}}

## Go deeper

- [Greedy algorithm](https://en.wikipedia.org/wiki/Greedy_algorithm) on Wikipedia, for when a local choice is safe.
- [Knapsack problem](https://en.wikipedia.org/wiki/Knapsack_problem) on Wikipedia, for the follow-up.
- The other rack question here, with a two-phase greedy: [Place Jobs on Racks](/teach/coding/rack-placement/).

**With AI on the table.** The assistant will sort racks by cost and take while they fit. Often it sums the cost of every host on the rack and never asks whether the rack can be emptied at all. I ask you to run it on rack B from the example. Then I change the goal to freed hosts and ask whether the same code is still right.
