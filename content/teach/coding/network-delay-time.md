---
title: "Network Delay Time"
date: 2026-08-25T09:00:00-07:00
difficulty: "Medium. Dijkstra's algorithm with a thin story on top"
tags: ["Coding", "Graphs", "Shortest Path", "Heap", "Dijkstra"]
summary: "A signal leaves one node and spreads along one-way links that each take some time. How long until every node has heard it? Find the shortest travel time to every node with Dijkstra's algorithm, then take the largest. If any node is never reached, the answer is -1."
mermaid: true
draft: false
---

## The question

A network has `n` nodes, numbered 1 to `n`. You are given a list of one-way links, each as `(u, v, w)`: a signal takes `w` time units to travel from `u` to `v`. A signal starts at node `k`. Return the time at which the last node receives it. If some node can never receive it, return -1.

## Explain it to a ten-year-old

You whisper a secret to one friend. Each friend passes it on to certain other friends, and each passing takes a known number of minutes. A friend hears the secret at the earliest moment any route gets it to them. You want to know when the **last** friend hears it.

The way to work it out is to always deal with whoever hears it next. Keep a list of "this friend could hear it at this time", sorted by time. Take the earliest. That time is final for them, because nobody else could get it to them sooner. Then add the friends they will tell. Repeat.

```mermaid
flowchart LR
  n2["node 2<br/>start, time 0"] -->|1| n1["node 1<br/>time 1"]
  n2 -->|1| n3["node 3<br/>time 1"]
  n3 -->|1| n4["node 4<br/>time 2"]
  style n2 fill:#bbf7d0,stroke:#16a34a
  style n4 fill:#fed7aa,stroke:#ea580c
```

Links `(2, 1, 1)`, `(2, 3, 1)`, `(3, 4, 1)`, with `n = 4` and `k = 2`. Node 2 has it at time 0. Nodes 1 and 3 at time 1. Node 4 at time 2. The last node hears it at 2, so the answer is 2.

## The trick

Strip the story away. "Earliest time each node hears it" is the shortest path from `k` to every node. "When the last one hears it" is the maximum of those. "Someone never hears it" is a node with no path.

Shortest paths with non-negative weights is Dijkstra's algorithm. Keep a min-heap of `(time, node)`. The first time a node comes out of the heap, that time is its shortest. Any later copy of the same node in the heap is stale, so skip it.

Why the first pop is final: every other entry in the heap has a time at least as large, and links only add time. No route through them can come in earlier. That argument fails if a weight is negative, which is why Dijkstra needs non-negative weights.

## The steps

1. Build an adjacency list: for each node, the list of `(neighbour, weight)`.
2. `dist = {}`. Heap starts as `[(0, k)]`.
3. Pop `(d, u)`. If `u` is already in `dist`, skip it. Otherwise `dist[u] = d`.
4. For each `(v, w)` out of `u`, if `v` is not settled, push `(d + w, v)`.
5. When the heap is empty: if `dist` holds all `n` nodes, return the largest value. Otherwise return -1.

```python
import heapq
from collections import defaultdict

def network_delay_time(times, n, k):
    graph = defaultdict(list)
    for u, v, w in times:
        graph[u].append((v, w))

    dist = {}                             # node -> final shortest time
    heap = [(0, k)]
    while heap:
        d, u = heapq.heappop(heap)
        if u in dist:
            continue                      # stale entry, already settled
        dist[u] = d
        for v, w in graph[u]:
            if v not in dist:
                heapq.heappush(heap, (d + w, v))

    return max(dist.values()) if len(dist) == n else -1
```

Time O(E log E), where E is the number of links. That is the same as O(E log V), since E is at most V squared. Space O(V + E).

This is the "lazy" form. A node can sit in the heap several times with different times, and the `if u in dist` line throws the late copies away. It is simpler than updating entries in place, and it is the form to write under time pressure.

## The template

Dijkstra, the shape to memorise:

```python
import heapq

best = {}                                 # node -> final cost
heap = [(START_COST, SOURCE)]
while heap:
    cost, node = heapq.heappop(heap)
    if node in best:
        continue                          # already settled with a cheaper cost
    best[node] = cost
    # if node == TARGET: return cost      # single target: stop here
    for nxt, weight in NEIGHBOURS(node):
        if nxt not in best:
            heapq.heappush(heap, (COMBINE(cost, weight), nxt))
```

The parts in capitals change. This problem has no single target and combines by adding. Path With Minimum Effort combines with `max` and the neighbours are grid cells. Cheapest Flights Within K Stops adds the number of stops to the state, so the "node" becomes a pair. Swim in Rising Water is the `max` version again.

Know the neighbours of this algorithm too. If every weight is 1, a plain queue does the job and that is breadth-first search. If weights can be negative, use Bellman-Ford, which relaxes every edge V minus 1 times and costs O(V times E).

## In GPU infrastructure

A change rolls out through a fleet in stages: a controller tells regional managers, managers tell rack agents, agents apply it to hosts. Each hop has a delay. "How long until the last host has the new configuration?" is this question exactly, and the answer is set by the slowest shortest path, not the average. The other half matters as much. A host that returns -1 is a host no path reaches, and finding those before a rollout is better than finding them after. I also think in this shape when reasoning about the worst-case hop latency between two GPUs across a multi-tier fabric.

## What I am listening for

- Whether you see through the story. Say "single-source shortest path, then take the maximum" in the first minute.
- Directed edges. Adding the reverse link by habit gives wrong answers.
- The stale-entry check. Without it, a late copy of a node comes out of the heap and overwrites the correct time with a larger one.
- Marking a node visited when you **push** it. That is the breadth-first habit and it breaks Dijkstra, because the first push is not always the cheapest.
- The unreachable case, and that nodes are numbered from 1.
- What you would do with negative weights. "Not Dijkstra" is the start of the answer.

## Where it leads

- [Clone Graph](/teach/coding/clone-graph/). Plain graph traversal, the step before weighted graphs.
- [Kth Largest Element in an Array](/teach/coding/kth-largest-element-in-array/). If the heap itself is the shaky part, start there.
- [Cheapest Flights Within K Stops](https://leetcode.com/problems/cheapest-flights-within-k-stops/). Shortest path with a budget on hops.
- [Path With Minimum Effort](https://leetcode.com/problems/path-with-minimum-effort/). Dijkstra on a grid where the cost of a path is its worst step.

{{< remember >}}
- **Shortest path to every node, then the maximum.** That is the whole problem.
- **Min-heap of `(time, node)`.** The first pop of a node is its final time.
- **Skip stale entries.** `if u in dist: continue`.
- **Fewer than n nodes reached means -1.**
- **Non-negative weights only.** Negative weights need Bellman-Ford.
{{< /remember >}}

## Go deeper

- The problem statement: [Network Delay Time on LeetCode](https://leetcode.com/problems/network-delay-time/).
- [Dijkstra's algorithm on Wikipedia](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm), with the proof of correctness and the running times for different heaps.
- [Bellman-Ford algorithm on Wikipedia](https://en.wikipedia.org/wiki/Bellman%E2%80%93Ford_algorithm), for when weights can be negative.

**With AI on the table.** The assistant knows Dijkstra by heart. I ask it to also return the route to the slowest node, which needs a parent map, and I watch whether you check that the parent is recorded when the node is settled and not when it is first pushed. Then I make one weight negative and ask what the code returns. It still returns a number, confidently, and that number can no longer be trusted. I want you to be the one who says so.
