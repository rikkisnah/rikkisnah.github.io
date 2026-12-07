---
title: "Recommend Friends From a Graph"
date: 2026-09-21T09:00:00-07:00
difficulty: "Medium. Friends of friends with a counter, then a fallback, then a score"
tags: ["Coding", "Practical", "Graphs", "Hash Map", "Top K"]
summary: "A small social graph codebase with one bug in a helper. Fix it, then build three recommenders: random, mutual friends, and mutual friends with a popularity fallback. Then measure them with precision at k. The algorithm is a counter over friends of friends. The round is about reading the contract and proving which recommender is better."
mermaid: true
draft: false
---

## The question

You are given a small codebase: a `Graph` class with `add_friend`, `friends(u)` and `users()`, a loader that reads `u v` pairs from a file, a helper `valid_recommend(graph, user, candidate)`, stubs, and tests. Friendship goes both ways.

The rules for a recommendation to `user`: never the user, never an existing friend. The mutual-friend score of a candidate is the number of friends they share with the user. Sort by score descending, then by id ascending. Candidates with zero mutual friends are not mutual-friend recommendations. Return at most `k` ids.

The stages: fix the helper, write a random recommender, write the mutual-friend one, add a popularity fallback when there are too few, then write a metric that scores a recommender.

## Explain it to a ten-year-old

You are new at school and have two friends. Who else might you like? Ask each friend to list their friends. Any name that comes up twice is someone two of your friends both know, which is a good sign. Make a tally of the names, cross out yourself and the friends you already have, and the names with the most marks come first.

```mermaid
flowchart LR
  u["user 0"] --> f1["friend 1"]
  u --> f2["friend 2"]
  f1 --> c3["3"]
  f2 --> c3
  f2 --> c4["4"]
  c3 --> t["tally<br/>3 has 2, 4 has 1"]
  c4 --> t
  t --> out["recommend 3 then 4"]
  style out fill:#fed7aa,stroke:#ea580c
```

Pairs (0,1) (0,2) (1,3) (2,3) (2,4). For user 0 with k of 3: friend 1 knows 0 and 3. Friend 2 knows 0, 3 and 4. Drop 0. The tally is 3 with two marks and 4 with one. Answer `[3, 4]`. Only two, because nobody else is reachable.

## The trick

Do not score every user in the graph. A candidate with at least one mutual friend is, by definition, a friend of one of your friends. So walk your friends, walk their friends, and count. Users with zero mutual friends never enter the counter, which is exactly the rule.

The cost is the sum of your friends' friend counts, not the size of the graph. That is why it stays fast on tens of thousands of users, and why one friend with millions of friends is the case to ask about.

## The steps

**Stage 0. Run the tests, fix the helper.** One provided test fails: a user is offered themselves. The helper only checks "not already a friend". The fix is one clause.

```python
def valid_recommend(graph, user, candidate):
    """True if `candidate` may be recommended to `user`: not the user, not already a friend."""
    return candidate != user and candidate not in graph.friends(user)
```

Why did the other provided tests pass? They asked about friends and strangers, never about the user. And note what the graph already does for you: `add_friend` ignores self-pairs and stores sets, so duplicate lines in the data are harmless. Read that before you write a guard for it.

**Stage 1. Random.** The baseline every later version must beat. Take the random source as an argument so tests can seed it.

```python
def random_recommend(graph, user, k, rng):
    pool = [u for u in graph.users() if valid_recommend(graph, user, u)]
    return rng.sample(pool, min(k, len(pool)))
```

**Stage 2. Mutual friends.**

```python
import heapq
from collections import Counter

def recommend_mutual(graph, user, k):
    counts = Counter()
    for friend in graph.friends(user):
        for candidate in graph.friends(friend):
            if valid_recommend(graph, user, candidate):
                counts[candidate] += 1
    top = heapq.nsmallest(k, counts.items(), key=lambda item: (-item[1], item[0]))
    return [u for u, _ in top]
```

The key `(-score, id)` turns "highest score, then lowest id" into "smallest tuple". `nsmallest` is O(C log k) for C candidates, better than a full sort when k is small.

**Stage 3. Popularity fallback.** A new user with one friend gets a short list. Fill the rest with the most connected users who are valid and not already chosen.

```python
def recommend(graph, user, k):
    result = recommend_mutual(graph, user, k)
    if len(result) >= k:
        return result
    chosen = set(result)
    for u in sorted(graph.users(), key=lambda x: (-len(graph.friends(x)), x)):
        if valid_recommend(graph, user, u) and u not in chosen:
            result.append(u)
            chosen.add(u)
            if len(result) == k:
                break
    return result
```

Mutual results always come first. The fallback never reorders them.

**Stage 4. Measure it.** Hide some real friendships, recommend on what is left, and count how many hidden friends come back. `held_out` maps a user to the set of friends removed from the graph.

```python
def precision_at_k(graph, held_out, k, recommend_fn, users):
    scores = []
    for user in users:
        wanted = held_out.get(user)
        if not wanted:
            continue
        recs = recommend_fn(graph, user, k)
        scores.append(len(set(recs) & wanted) / k)
    return sum(scores) / len(scores) if scores else 0.0
```

Read the contract closely: divide by `k` even when fewer than `k` ids came back. A recommender that returns one perfect answer out of five asked for scores 0.2, not 1.0.

Stage 2 is O(sum of the friends' degrees + C log k) time and O(C) space. The fallback adds a sort of all users, O(U log U), so precompute that order once if it is called often.

**The 60 minutes.** Five to read the files and run the tests. Five on the helper. Ten to say the plan and the edge cases: isolated user, unknown user, k larger than the candidates, k of zero, ties. Twenty-five to code stages 1 to 4, running the tests after each. Ten for follow-ups. Before stage 2, ask the scale. "How many users, how many pairs, how big is the biggest friend list" decides whether a hub needs capping.

## The template

```python
counts = Counter()
for mid in NEIGHBOURS(start):                # one hop
    for cand in NEIGHBOURS(mid):             # two hops
        if VALID(start, cand):               # VALID: not self, not already linked
            counts[cand] += WEIGHT(mid)      # WEIGHT: 1, or less for a hub
return TOP_K(counts, key=(-SCORE, ID))       # tie-break is part of the contract
```

"People who bought this also bought", "hosts that share a switch with a failing host", and "papers cited by the papers you cite" are all two hops and a counter. Setting `WEIGHT` to one over the log of the middle node's degree is the Adamic-Adar score, which stops a hub that knows everyone from dominating. For walking a graph in general, see [Clone Graph](/teach/coding/clone-graph/).

## In GPU infrastructure

Swap people for hardware. A GPU node, its top-of-rack switch, its power feed and its cooling loop form a graph. When one node starts throwing link errors, "which other nodes share two or more components with it" is this exact loop, and the ones with the highest overlap are checked first. The precision question carries over too: before I trust a rule that predicts the next host to fail, I hold out last month's failures and count how many it would have named.

## What I am listening for

- Whether you read `graph.py` before writing guards for things it already handles.
- Whether the user can be recommended to themselves. The user is a friend of each of their own friends, so they turn up as a candidate on every two-hop walk.
- Whether your tie-break is in the sort key and not left to dict order.
- Whether you ask about scale before choosing between a sort and a heap.
- Whether you can say what precision at k rewards and what it ignores. It ignores order inside the top k.

{{< remember >}}
- **Two hops and a counter.** Only friends of friends can score above zero.
- **Never self, never a friend.** One helper owns that rule.
- **Sort key `(-score, id)`.** Ties are part of the answer.
- **Baseline first.** Random is the number to beat.
- **Divide by k.** Even when fewer came back.
{{< /remember >}}

## Go deeper

- [Adamic-Adar index](https://en.wikipedia.org/wiki/Adamic%E2%80%93Adar_index) on Wikipedia, the weighted version of the mutual-friend count.
- [Evaluation measures for information retrieval](https://en.wikipedia.org/wiki/Evaluation_measures_(information_retrieval)) on Wikipedia, for precision at k and its relatives.
- `nsmallest` and when it beats sorting: [heapq in the Python docs](https://docs.python.org/3/library/heapq.html).

**With AI on the table.** The assistant will happily score every user against every other user, which is correct and far too slow on the large test. I want you to name the two-hop idea yourself and hand over the small jobs: the seeded random graph for the speed test, the held-out split for the metric. Then read its `precision_at_k` against the docstring. The divide-by-k rule is the line it most often gets wrong.
