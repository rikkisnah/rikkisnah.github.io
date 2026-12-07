---
title: "Check Network Reachability"
date: 2026-10-25T09:00:00-07:00
difficulty: "Medium. Three classic graph algorithms, then the interviewer takes the map away"
tags: ["Systems", "Graphs", "BFS", "Networking", "Message Complexity"]
summary: "A datacentre network is a graph. Who is cut off after a link fails, how far a signal travels, and which single links would split the network are one BFS, one Dijkstra and one DFS. The real risk is not the algorithm. It is a stale map."
mermaid: true
draft: false
---

## The question

Here is a datacentre network. Machines and switches are nodes, links are edges. Four parts:

- A link has failed. Which machines can no longer reach the control plane?
- How long does a signal from one machine take to reach every other machine?
- Which single links, if they failed, would cut the network in two?
- Now nobody has the whole map. Each node knows only its neighbours. How does each one learn its routes, and what does that cost in messages?

## Explain it to a ten-year-old

A town of houses joined by roads. Start at the town hall and walk every road, one ring of houses at a time: first the houses one road away, then two roads away, then three. Any house you never reach is cut off. The number of the last ring is how long news takes to reach everyone. Now look for the dangerous roads. A road that is part of a loop is safe, because if it floods you can go round the other way. A road that is on no loop is a bridge. Lose it, and the houses behind it are an island.

```mermaid
flowchart TB
  A[A control plane<br/>d 0] --- B[B<br/>d 1]
  A --- C[C<br/>d 1]
  B --- C
  B --- D[D<br/>d 2]
  B --- E[E<br/>d 2]
  C --- F[F<br/>d 2]
  D --- H[H<br/>d 3]
  E --- H
  E --- F
  C ==>|bridge| G[G<br/>d 2]
  F ==>|bridge| I[I<br/>d 3]
```

## The trick

Pick the representation first and justify it with a number, then match each part of the question to the cheapest algorithm that answers it: breadth-first search for reachability and hop count, Dijkstra when links have different costs, one depth-first search for bridges. Each is linear or close to it, so at this size you recompute from scratch on every link event. That leaves the hard part where it really is: keeping the map fresh.

## The steps

1. **Ask what you may assume.** Are links two-way? Do they have a cost? Does one program see the whole graph? How big is it, how often does it change, and how fresh must answers be? If told to decide: two-way, equal cost first and latency later, whole graph first and then not, 100,000 machines plus 5,000 switches and 250,000 links, a few link events a minute, answers within a second.
2. **Requirements, with the numbers to say out loud.**
   - Each answer in O(V + E) or O(E log V), under one second at this size. Memory O(V + E).
   - No recursion deep enough to overflow the stack.
3. **Representation.** V = 105,000 and E = 250,000.
   - Adjacency matrix: V × V is about 11 billion cells. No.
   - Adjacency list: V + 2E = 605,000 entries. At 8 bytes each, about 5 MB. Yes.
   - One search touches each node and each link end once: 605,000 steps, a few milliseconds.
4. **Who is cut off, and how far: BFS from the control plane.**

```python
from collections import deque

def hops_from(adj, source):
    dist = {source: 0}
    queue = deque([source])
    while queue:
        u = queue.popleft()
        for v in adj[u]:
            if v not in dist:
                dist[v] = dist[u] + 1
                queue.append(v)
    return dist
```

   Every node missing from `dist` is cut off. BFS visits nodes in order of distance, so `dist` is also the hop count, and the largest value is how many hops a signal needs to reach everyone. On the drawing: A, then B and C, then D, E, F and G, then H and I. Three hops. Time O(V + E), space O(V).
5. **Links with different latency: Dijkstra.** Replace the queue with a min-heap keyed on distance so far. Pop the nearest node, relax its edges, skip stale heap entries. O((V + E) log V), and weights must not be negative. Why it matters: give A to B 1 ms, B to C 1 ms and A to C 5 ms. BFS says C is one hop away, over the 5 ms link. Dijkstra finds A, B, C at 2 ms. Fewest hops is not always fastest.
6. **Critical links: bridges in one DFS.** The naive way removes each link and runs a search: O(E × (V + E)), about 150 billion steps here. The better way, due to Tarjan, is one depth-first search. Give each node `disc`, the order it was discovered, and `low`, the earliest `disc` reachable from its subtree using at most one back edge. A tree edge from u down to v is a bridge when `low[v] > disc[u]`: nothing below v can get back to u or above without that link.

```python
def bridges(adj, root):
    disc, low, out, clock = {root: 1}, {root: 1}, [], 1
    stack = [(root, None, iter(adj[root]))]
    while stack:
        u, parent, it = stack[-1]
        for v in it:
            if v == parent:
                continue
            if v in disc:
                low[u] = min(low[u], disc[v])      # back edge
            else:
                clock += 1
                disc[v] = low[v] = clock
                stack.append((v, u, iter(adj[v])))
                break
        else:                                      # u is finished
            stack.pop()
            if parent is not None:
                low[parent] = min(low[parent], low[u])
                if low[u] > disc[parent]:
                    out.append((parent, u))
    return out
```

   It uses an explicit stack because the search can be 100,000 deep, and Python's default recursion limit is 1,000. It assumes at most one link between any two nodes. With parallel links, skip the parent by link ID instead of by node.
7. **Trace it on the drawing.** One possible DFS from A, the order depends on how neighbours are listed, visits B, D, H, E, F, C, G, then I.

| Node | disc | low | Why |
|---|---|---|---|
| A | 1 | 1 | Root |
| B | 2 | 1 | Its subtree gets back to A through C |
| D, H, E, F | 3, 4, 5, 6 | 1 | All sit on loops that lead back to A |
| C | 7 | 1 | Back edge straight to A |
| G | 8 | 8 | 8 is more than disc of C, 7. Bridge |
| I | 9 | 9 | 9 is more than disc of F, 6. Bridge |

   In a well-built fabric there should be no bridge above the host.
8. **Nobody has the whole graph.** Three protocols, and the cost of each.

| Protocol | How | Cost | Weakness |
|---|---|---|---|
| Distance vector | Each node tells neighbours "my distance to X is d" and keeps the best | O(V) state per node, O(E × V) entries per full exchange | Slow to notice a loss. Counts to infinity |
| Link state | Each node floods its own links. Everyone rebuilds the graph and runs Dijkstra | O(n × E) messages at start, one flood per change | Every node holds the whole map |
| Central controller | Each node reports its links to a controller, which computes and pushes routes | O(n) reports | The controller must be replicated |

9. **The choice for a datacentre.** A replicated controller holds the 5 MB graph and recomputes on each link event. Forwarding keeps working on the last routes if the controller is down: keep the control plane and the data plane separate. A node that goes silent is caught by [failure detection](/teach/systems/design-failure-detection/), not by this code.
10. **Deep dive: the map is the weak point.**
    - A link event arrives during a computation: version the graph, finish on the old version, then run again.
    - A flapping link: hold it down for a while, say 30 seconds, before trusting it again.
    - A one-way failure, where A hears B and B does not hear A: a link counts as up only when both ends report it up.
    - The graph was never connected to begin with: BFS finds that too. Report the components.

## The board

{{< excalidraw png="/teach/systems/network-reachability-board.png" src="/teach/systems/network-reachability-board.excalidraw" title="Network reachability: BFS layers from the control plane, with the bridges marked" >}}

## In GPU infrastructure

I use this graph for two jobs. The first is blast radius. Before anyone touches a switch, we ask which hosts sit behind it with no second path, and a bridge in the answer means the maintenance is an outage for those hosts. On a training fabric a host that loses one of its links does not fall off the map, it just gets slower, so the graph needs per-link state and not only per-host state. The second job is placement. A breadth-first search outwards from one rack visits hosts in order of network distance, so the first N free GPUs it finds are the N closest together. That is the heart of [a topology-aware scheduler](/teach/gpu-ai/design-a-topology-aware-gpu-scheduler/).

## What I am listening for

- List or matrix, chosen with a number, in the first five minutes.
- Time and space for each algorithm, said without being asked.
- The bridge rule stated exactly, and a trace on a small graph to back it.
- The recursion depth problem, noticed before I point at it.
- That a confident answer from a stale or one-sided map is the real failure.

{{< remember >}}
- **Adjacency list.** 5 MB against 11 billion matrix cells.
- **BFS answers who is cut off and how many hops.** O(V + E).
- **Dijkstra when links differ.** Fewest hops is not always fastest.
- **Bridge: low of the child is greater than disc of the parent.** One DFS, explicit stack.
- **The risk is the map, not the maths.** Version it, and make both ends agree.
{{< /remember >}}

**With AI on the table.** The assistant writes all three algorithms correctly in a minute. So I hand you its bridge finder and a graph with two parallel links between the same pair of switches, and ask whether the output is right and why.

## Go deeper

- [LeetCode 1192: Critical Connections in a Network](https://leetcode.com/problems/critical-connections-in-a-network/). The bridge question as a coding problem.
- [LeetCode 743: Network Delay Time](https://leetcode.com/problems/network-delay-time/). Dijkstra, asked as "how long until everyone has the signal".
- [Wikipedia: Bridge in graph theory](https://en.wikipedia.org/wiki/Bridge_(graph_theory)). Tarjan's algorithm with the proof.
- [Wikipedia: Link-state routing protocol](https://en.wikipedia.org/wiki/Link-state_routing_protocol). How real networks flood the map.
