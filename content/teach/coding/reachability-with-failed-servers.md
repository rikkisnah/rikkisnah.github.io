---
title: "Reachability With Failed Servers"
date: 2026-12-07T09:00:00-08:00
difficulty: "Medium. One breadth-first search, asked four ways"
tags: ["Coding", "Graphs", "BFS", "Shortest Path", "Multi-source BFS"]
summary: "A network of servers, revealed in four parts: the shortest path, the path that avoids broken servers, the distance to everything, and then failures that take down every server within a radius. Write one search with three knobs and each new part is one line."
mermaid: true
draft: false
---

## The question

Servers pass messages over a network. The network is undirected and is given as adjacency lists.

```
connections = {
    1: [2, 3],   2: [1, 5],   3: [1, 4],   4: [3, 8],
    5: [2, 6],   6: [5, 8],   8: [4, 6],   9: [],
}
```

I reveal the parts one at a time. Only part 1 is on the screen at first.

1. Return the smallest number of hops from `start` to `end`, or -1 if there is no way. From 1 to 8 is 3 (1, 3, 4, 8). From 1 to 9 is -1.
2. Some servers are broken. Can a message get from `start` to `end` without passing through a broken one? From 1 to 8 with 4 broken: yes. With 4 and 6 broken: no.
3. Return the distance from `start` to every healthy server it can reach, as a dictionary. From 1 with 4 broken: `{1: 0, 2: 1, 3: 1, 5: 2, 6: 3, 8: 4}`.
4. A failed server also takes down every server within `radius` hops of it. Return the distances from `start` to every server that is still healthy and reachable. From 1 with 4 failed and a radius of 1: `{1: 0, 2: 1, 5: 2, 6: 3}`.

## Explain it to a ten-year-old

A note is passed around a classroom. You can only hand it to someone sitting next to you. Take the way that passes through the fewest hands. Now some pupils are off sick. An empty chair cannot pass a note, so the note has to go round. Then the cold spreads: everyone sitting next to a sick pupil has gone home too. So first work out which chairs are empty. Then find the way through the ones that are left.

```mermaid
flowchart LR
  n1["1<br/>d 0"] --- n2["2<br/>d 1"]
  n1 --- n3["3<br/>down"]
  n2 --- n5["5<br/>d 2"]
  n3 --- n4["4<br/>failed"]
  n4 --- n8["8<br/>down"]
  n5 --- n6["6<br/>d 3"]
  n6 --- n8
  n9["9<br/>no links"]
  style n4 fill:#fecaca,stroke:#dc2626
  style n3 fill:#e5e7eb,stroke:#6b7280
  style n8 fill:#e5e7eb,stroke:#6b7280
```

This is part 4. Server 4 has failed, and 3 and 8 are one hop from it, so they are down as well. From server 1 the message still reaches 2, 5 and 6, and stops there.

## The trick

Write one breadth-first search with three knobs, and use it for every part:

- **a list of sources**, so the search can start from many servers at once,
- **a blocked set**, which the search never enters,
- **an optional hop limit**, past which it stops spreading.

Parts 1 to 3 are one call each. Part 4 is two. The first starts from all the failed servers with the radius as the limit, and every server it reaches is disabled. The second starts from `start` with that set blocked.

A search written for part 1 alone, with `start` and `end` baked in, gets rewritten three times in the next half hour. So make the first version return the whole distance dictionary.

## The steps

Ask before coding. Can a server have no links? Can `start` or `end` be broken, or missing from the network? Do I return distances only for the servers I can reach? And for part 4: is the radius measured on the original network, before anything is removed?

```python
from collections import deque

def bfs(connections, sources, blocked, limit=None):
    """Hops from the nearest source to every server it can reach.
    Never enters a blocked server. Stops expanding at `limit` hops."""
    dist = {}
    queue = deque()
    for s in sources:
        if s in connections and s not in blocked and s not in dist:
            dist[s] = 0
            queue.append(s)
    while queue:
        node = queue.popleft()
        if limit is not None and dist[node] == limit:
            continue                   # at the edge of the radius: do not spread
        for nxt in connections[node]:
            if nxt not in dist and nxt not in blocked:
                dist[nxt] = dist[node] + 1
                queue.append(nxt)
    return dist


def shortest_distance(connections, start, end):                 # part 1
    return bfs(connections, [start], set()).get(end, -1)

def can_reach(connections, start, end, broken):                 # part 2
    return end in bfs(connections, [start], set(broken))

def all_distances(connections, start, broken):                  # part 3
    return bfs(connections, [start], set(broken))

def distances_with_radius(connections, start, failed, radius):  # part 4
    disabled = set(bfs(connections, failed, set(), radius))
    return bfs(connections, [start], disabled)
```

Each search is O(V + E) time and O(V) space. Part 4 is two of them.

**The edge cases live in the first loop.** A source that is missing from the network or is blocked never enters the queue. That one check answers a run of questions:

- `start == end` and `start` is broken: part 2 returns False. A shortcut that returns True when the two are equal, placed before the health check, gets this wrong.
- `start` or `end` is not in the network: -1 in part 1.
- A failed server that is not in the network disables nothing.

**Trace part 4.** From 4 with a limit of 1: 4 at distance 0, then 3 and 8 at distance 1. Both are at the limit, so neither spreads. Disabled is {3, 4, 8}. From 1 with those blocked: 2 at 1, then 5 at 2, then 6 at 3. From 6 the only new neighbour is 8, which is blocked. Result `{1: 0, 2: 1, 5: 2, 6: 3}`. With 3 failed and a radius of 1, server 1 itself is down and the answer is `{}`.

**The follow-ups.**

- **Do servers taken down by the radius take down their own neighbours in turn?** Ask. In this version they do not: the radius is counted from the servers that failed, on the original network, which is why the first search has an empty blocked set and a hop limit.
- **There are many failed servers. What does the disabled set cost?** Still one search, O(V + E), because all the failed servers go into the queue before it starts, as in [Rotting Oranges](/teach/coding/rotting-oranges/).
- **Return the route, not the length.** Store a parent for each server when it is first seen, then walk the parents back from `end` and reverse the list.
- **Links have latencies.** Replace the queue with a min-heap, as in [Network Delay Time](/teach/coding/network-delay-time/).

## The template

```python
def bfs(GRAPH, SOURCES, BLOCKED, LIMIT=None):
    dist = {s: 0 for s in SOURCES if ALLOWED(s)}
    queue = deque(dist)
    while queue:
        node = queue.popleft()
        if LIMIT is not None and dist[node] == LIMIT:
            continue
        for nxt in GRAPH[node]:
            if nxt not in dist and nxt not in BLOCKED:
                dist[nxt] = dist[node] + 1
                queue.append(nxt)
    return dist
```

Several sources give the distance to the nearest one. A blocked set removes nodes without rebuilding the graph. A limit gives "everything within k hops".

## In GPU infrastructure

Part 4 is blast radius written as code. One device fails, the outage is everything within reach of it, and the question is what the remaining hosts can still talk to. I ask it before maintenance too: mark the switch as blocked, run the search from the control plane, and every host missing from the result will be cut off. [Check Network Reachability](/teach/systems/check-network-reachability/) takes the same graph into the design round: bridges, link latency, and a map that has gone stale.

## What I am listening for

- One search reused four times.
- The health of `start` checked before any `start == end` shortcut.
- The radius question: measured on which network, and does it chain?
- Marking a server when it is queued, so it is never queued twice.
- O(V + E) for each part, and "two searches" for part 4.

{{< remember >}}
- **One BFS, three knobs.** Sources, blocked set, hop limit.
- **Part 4 is two searches.** From the failed servers with a limit, then from start with the result blocked.
- **Check that start is present and healthy first.** Before any shortcut.
- **Many failures, one search.** Put them all in the queue at the beginning.
- **BFS is for equal links.** Latencies mean Dijkstra.
{{< /remember >}}

## Go deeper

- [Check Network Reachability](/teach/systems/check-network-reachability/), the design-round version of this network.
- [Rotting Oranges](/teach/coding/rotting-oranges/) for many sources at once, and [Network Delay Time](/teach/coding/network-delay-time/) for links with a cost.
- [`collections.deque` in the Python docs](https://docs.python.org/3/library/collections.html#collections.deque). `popleft` is O(1), and `list.pop(0)` is not.

**With AI on the table.** The assistant writes part 1 in seconds, usually as a function that returns one number. Then I reveal part 2, and I watch whether you ask it for a second function or change the first. By part 4 I ask for the output with a radius of 0, and with `start` inside the radius. If you have one search and you know its first loop, you can answer both without running anything.
