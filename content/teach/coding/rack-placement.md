---
title: "Place Jobs on Racks"
date: 2026-09-19T09:00:00-07:00
difficulty: "Medium. A greedy rule with two phases, and tie-breaks that decide the tests"
tags: ["Coding", "Practical", "Greedy", "Scheduling", "GPU"]
summary: "A job needs n whole nodes and wants to touch as few racks as possible. Take whole big racks until one rack can finish the job, then finish in the tightest rack that fits. The rule is two sentences. Writing it without mutating the input, with fixed tie-breaks, and proving it against brute force is the exercise."
mermaid: true
draft: false
---

## The question

You are given the free nodes in each rack, as a dict from rack name to a list of node names. A training job needs `n` whole nodes. The fewer racks it spans the better. Write `place(n, racks)` that returns a list of `n` free nodes, or `None` if there are not enough.

The interviewer will then pin the rule down: among answers that use the fewest racks, leave the big racks as whole as you can for the next job. And the output must be the same on every run.

## Explain it to a ten-year-old

A school trip needs seats for a group that wants to sit together. There are several coaches, each with some empty seats. If the group is bigger than any one coach, fill the emptiest coach completely, then look again with the children who are left. As soon as the children who are left fit on one coach, do not pick the emptiest one. Pick the coach they only just fit on, and keep the roomy coach free for the next big group.

```mermaid
flowchart TB
  s["need n nodes"] --> e{"enough free<br/>nodes in total?"}
  e -- no --> none["return None"]
  e -- yes --> f{"can one rack<br/>finish the job?"}
  f -- no --> big["take the whole<br/>biggest rack"]
  big --> f
  f -- yes --> tight["take from the smallest<br/>rack that still fits"]
  tight --> done["return the nodes"]
  style tight fill:#fed7aa,stroke:#ea580c
```

Racks: r1 has 3 free, r2 has 2, r3 has 4, r4 has 1.

- Need 2. One rack can finish. The tightest fit is r2. Answer: both nodes of r2.
- Need 1. Tightest fit is r4, not the first rack.
- Need 5. No rack has 5. Take all of r3 (4). Now 1 is left, and r4 fits exactly. Two racks.
- Need 11. Only 10 free in total. `None`.

## The trick

Two phases, two different greedy choices. While no single rack can finish the job, biggest first: any answer must use several racks, and big racks get you there in the fewest. Once one rack can finish, best fit: the smallest rack that is big enough, which keeps large holes for large jobs.

Biggest first is what makes the rack count minimal. If the k biggest racks together cannot hold n nodes, no other k racks can. Best fit at the end does not change the count. It only chooses which rack is the last.

Then fix the ties. Equal sizes go by rack name. Nodes inside a rack are taken in name order. Without that, two correct programs disagree and the tests cannot tell who is right.

## The steps

**Stage 1. The simple version.**

1. `n < 0` is an error. `n == 0` is an empty list.
2. Make your own copy of the input with nodes sorted. Drop empty racks. Never change the caller's dict.
3. If the total is less than `n`, return `None` before taking anything.
4. Loop: find the tightest rack that can finish. If there is one, take what you need and return. Otherwise take the whole biggest rack, remove it, and go round again.

```python
def place(n, racks):
    if n < 0:
        raise ValueError("n must be >= 0")
    if n == 0:
        return []
    free = {name: sorted(nodes) for name, nodes in racks.items() if nodes}
    if sum(len(nodes) for nodes in free.values()) < n:
        return None

    chosen = []
    remaining = n
    while remaining > 0:
        # Tightest rack that can finish. sorted() gives name order,
        # and strict < keeps the earlier name on a tie.
        fit = None
        for name in sorted(free):
            size = len(free[name])
            if size >= remaining and (fit is None or size < len(free[fit])):
                fit = name
        if fit is not None:
            chosen.extend(free[fit][:remaining])
            return chosen

        # Nobody can finish, so take the whole biggest rack.
        biggest = None
        for name in sorted(free):
            if biggest is None or len(free[name]) > len(free[biggest]):
                biggest = name
        chosen.extend(free[biggest])
        remaining -= len(free[biggest])
        del free[biggest]                      # a rack is used once
    return chosen
```

With R racks and N nodes this is O(R² log R + N log N): up to R rounds, each sorting the names. It is easy to read, and easy to check line by line against the rule. Write this one first.

**Stage 2. Sort once.** "Can you avoid scanning every round?" Order the racks once by size descending, then name. Walk it taking whole racks while the next one is too small to finish. The racks from there on are in falling size, so the ones that fit are at the front, and the tightest is the smallest of those.

```python
def place_fast(n, racks):
    if n < 0:
        raise ValueError("n must be >= 0")
    if n == 0:
        return []
    order = sorted((name for name in racks if racks[name]),
                   key=lambda name: (-len(racks[name]), name))
    if sum(len(racks[name]) for name in order) < n:
        return None
    chosen, remaining, i = [], n, 0
    while len(racks[order[i]]) < remaining:
        chosen.extend(sorted(racks[order[i]]))
        remaining -= len(racks[order[i]])
        i += 1
    fits = [name for name in order[i:] if len(racks[name]) >= remaining]
    best = min(fits, key=lambda name: (len(racks[name]), name))
    chosen.extend(sorted(racks[best])[:remaining])
    return chosen
```

O(R log R + N log N). The `while` cannot run off the end, because the total check already passed.

**Stage 3. Prove it.** Two tests that carry more weight than any hand case. First, run both versions on thousands of small random inputs with a fixed seed and assert they agree. Second, check the claim itself: for each random input, find by brute force the smallest k such that some k racks hold at least n nodes (`itertools.combinations` over the sizes), and assert the greedy used exactly k racks. Also assert the input dict is unchanged afterwards.

**The 45 minutes.** Five to restate the rule and ask about ties, empty racks and `n` of zero. Fifteen for stage 1 with the four hand cases above. Ten for stage 2. Ten for the random tests. Five for follow-ups: nodes of different sizes, racks grouped into rows, a job that prefers one network domain. While typing, say which phase you are in: "nobody can finish, so biggest" and "someone can finish, so tightest".

## The template

```python
remaining = NEED
pool = COPY_OF(INPUT)                            # never mutate the caller's data
if TOTAL(pool) < remaining:
    return None                                  # fail before taking anything
while remaining > 0:
    x = BEST_FIT(pool, remaining)                # can one container finish it?
    if x is not None:
        return chosen + TAKE(x, remaining)
    y = LARGEST(pool)                            # no: take the largest whole
    chosen += TAKE_ALL(y); remaining -= SIZE(y); pool.remove(y)
```

Capitals change: what a container is, how you measure it, how ties break. Packing a backup onto the fewest disks, seating a group on the fewest coaches, and picking hosts for a multi-GPU job inside one rack are the same loop. Pairing two fragments exactly is the [Two Sum](/teach/coding/two-sum/) cousin of it.

## In GPU infrastructure

This is a real scheduler rule, simplified. A distributed training job talks to itself constantly, and traffic that stays inside one rack uses the shortest, fastest links. Every extra rack adds hops and shares uplinks with strangers. So the placer wants few racks. The best-fit half is about tomorrow: if a two-node job nibbles the only rack with eight free nodes, the next eight-node job spans two racks for no reason. Fragmentation is how a fleet that is 20 per cent empty still cannot place a big job.

## What I am listening for

- Whether you check the total first. Taking nodes and then finding there are not enough leaves a half-made answer.
- Whether the caller's dict survives. I assert on it after the call.
- Whether ties are deterministic. Two racks of equal size, names out of order in the input.
- Whether you treat "exactly fits" as a fit. `>=`, not `>`.
- Whether you can argue why biggest first gives the fewest racks, in one sentence.

{{< remember >}}
- **Two phases.** Biggest whole rack until one can finish, then tightest fit.
- **Check the total first.** `None` before taking anything.
- **Copy, never mutate.** The input belongs to the caller.
- **Name the tie-breaks.** Rack name, then node name.
- **Brute force is the judge.** Random inputs, fixed seed, compare.
{{< /remember >}}

## Go deeper

- [Bin packing problem](https://en.wikipedia.org/wiki/Bin_packing_problem) on Wikipedia, for first fit, best fit and why the general problem is hard.
- [Greedy algorithm](https://en.wikipedia.org/wiki/Greedy_algorithm) on Wikipedia, for when a local choice is safe and when it is not.
- The scheduler view of the same problem: [Design a Topology-Aware GPU Scheduler](/teach/gpu-ai/design-a-topology-aware-gpu-scheduler/).

**With AI on the table.** The assistant will give you a greedy that sorts by size and takes from the top. It passes the "need 5" case and fails "need 1", because it takes from the biggest rack. I want you to catch that from the rule, not from a failing hidden test. Then ask it for the brute-force checker. That is boilerplate worth delegating, and you read it before you trust it.
