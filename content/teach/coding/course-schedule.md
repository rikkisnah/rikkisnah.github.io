---
title: "Course Schedule"
date: 2026-08-08T09:00:00-07:00
difficulty: "Medium. Cycle detection in a directed graph, and the cleanest way into topological sort"
tags: ["Coding", "Graphs", "Topological Sort", "BFS", "DFS"]
summary: "Some courses must be taken before others. Can you finish them all? Only if the requirements never loop back on themselves. Count what each course is waiting on, start with the ones waiting on nothing, and see whether you get through the whole list."
mermaid: true
draft: false
---

## The question

There are `n` courses, numbered 0 to n - 1. You are given a list of pairs `[a, b]`, each meaning "to take course a you must first take course b". Return true if it is possible to finish every course, false otherwise.

## Explain it to a ten-year-old

Getting dressed has rules. Socks before shoes. Shirt before jumper. You can always get dressed, because the rules never go in a circle. Now imagine someone adds a silly rule: shoes before socks. Socks need shoes and shoes need socks. You are stuck forever.

To check a set of rules, give every item a number: how many things it is still waiting for. Anything waiting for nothing can go on now. Put it on, and tell everything that was waiting for it to count one less. Keep going. If everything ends up on, the rules were fine. If you run out of things to put on while some are still waiting, those ones are waiting on each other in a circle.

Four courses, with pairs `[1, 0]`, `[2, 0]`, `[3, 1]`, `[3, 2]`:

```mermaid
flowchart LR
  c0["course 0<br/>waiting on 0"] --> c1["course 1<br/>waiting on 1"]
  c0 --> c2["course 2<br/>waiting on 1"]
  c1 --> c3["course 3<br/>waiting on 2"]
  c2 --> c3
  style c0 fill:#fed7aa,stroke:#ea580c
```

- Only course 0 waits on nothing. Take it. Courses 1 and 2 drop to zero.
- Take 1. Course 3 drops to one. Take 2. Course 3 drops to zero.
- Take 3. Four taken out of four. The answer is true.

Add the pair `[0, 3]` and course 0 now waits on course 3. Nothing starts at zero, nothing can be taken, zero out of four. False.

## The trick

"Can all of it be done" is the same question as "is there no cycle in the directed graph". You do not have to hunt for the cycle. Just try to build an order. Any node on a cycle can never reach an in-degree of zero, because one of the things it waits for is, a few steps round, waiting for it. So count how many nodes you managed to take. If the count equals `n`, there was no cycle.

The only place to trip is the direction of the edge. The pair `[a, b]` means b comes first, so the edge runs from b to a, and it is a whose in-degree goes up.

## The steps

1. Build an adjacency list `graph[b]` holding every course that b unlocks, and an `indegree` array.
2. Put every course with in-degree zero into a queue.
3. Pop a course and count it. For each course it unlocks, lower that in-degree by one. If it reaches zero, push it.
4. When the queue is empty, return whether the count equals `n`.

```python
from collections import deque

def can_finish(num_courses, prerequisites):
    graph = [[] for _ in range(num_courses)]
    indegree = [0] * num_courses
    for course, prereq in prerequisites:
        graph[prereq].append(course)
        indegree[course] += 1

    queue = deque(c for c in range(num_courses) if indegree[c] == 0)
    taken = 0
    while queue:
        c = queue.popleft()
        taken += 1
        for nxt in graph[c]:
            indegree[nxt] -= 1
            if indegree[nxt] == 0:
                queue.append(nxt)
    return taken == num_courses
```

Time O(V + E), where V is the number of courses and E the number of pairs. Each course enters the queue at most once and each pair is looked at once. Space O(V + E) for the graph.

## The template

```python
graph = [[] for _ in range(N)]
indegree = [0] * N
for AFTER, BEFORE in PAIRS:              # read the direction from the problem
    graph[BEFORE].append(AFTER)
    indegree[AFTER] += 1

queue = deque(i for i in range(N) if indegree[i] == 0)
order = []
while queue:
    node = queue.popleft()
    order.append(node)                   # ON_TAKE: count it, record it, or stamp a level
    for nxt in graph[node]:
        indegree[nxt] -= 1
        if indegree[nxt] == 0:
            queue.append(nxt)

NO_CYCLE = len(order) == N
```

What you do when you take a node is the part that changes.

- Count it: this problem.
- Record it: Course Schedule II, which wants the order itself.
- Process the queue one whole round at a time, as in [level order traversal](/teach/coding/binary-tree-level-order-traversal/), and the number of rounds is the fewest terms needed if you can take any number of courses at once.
- Derive the pairs from something else first: [Alien Dictionary](/teach/coding/alien-dictionary/).

The other standard answer is depth-first search with three states per node: not visited, on the current path, and finished. Reaching a node that is on the current path means a cycle. Two states are not enough, because a node reached twice by different routes is not a cycle. If the interviewer asks which courses are stuck, the in-degree version answers it directly: every node whose in-degree never reached zero is on a cycle or waiting behind one.

## In GPU infrastructure

Bringing a GPU host into service is a dependency graph. Firmware before the driver. Driver before the health checks. Network configuration before the fabric tests. Burn-in after all of them. A workflow engine runs those steps in topological order and runs steps with no path between them in parallel. The first check I want in any such engine is this lesson: refuse a workflow definition that contains a cycle, at submit time, with the names of the steps involved. The alternative is a host that sits in "pending" for ever with nothing in the logs, because every step is politely waiting for another.

## What I am listening for

- Whether you say "directed graph, looking for a cycle" in the first minute.
- Whether the edge points the right way. Draw one pair on the board and check it against your code.
- Whether courses with no prerequisites at all are counted. They never appear in the pairs, so they must come from `range(n)`.
- Whether you know both methods and can name the three states of the depth-first one.
- Whether you can extend to returning the order, or to naming the courses that cannot be finished, without a rewrite.

## Where it leads

- [Clone Graph](/teach/coding/clone-graph/). Graph traversal basics.
- [Alien Dictionary](/teach/coding/alien-dictionary/). The same sort, but you build the edges yourself.
- [Course Schedule II](https://leetcode.com/problems/course-schedule-ii/). Return the order.

{{< remember >}}
- **Can finish means no cycle.** Translate the story into a graph first.
- **`[a, b]` is an edge from b to a.** The prerequisite points at what it unlocks.
- **Start with in-degree zero, peel, count.** Count equals n means success.
- **O(V + E).** Every node and every edge is touched once.
{{< /remember >}}

## Go deeper

- [Course Schedule on LeetCode](https://leetcode.com/problems/course-schedule/). The problem page.
- [Topological sorting on Wikipedia](https://en.wikipedia.org/wiki/Topological_sorting). Kahn's algorithm is the one used here.
- [Course Schedule II on LeetCode](https://leetcode.com/problems/course-schedule-ii/). The natural next step.

**With AI on the table.** The tool will give you either version on request. I ask for the depth-first one and then ask why it needs three colours and not a plain visited set. Then I hand you a diamond-shaped graph, two routes to the same course, and ask what a two-state version would report. If you can trace that by hand, you can review generated graph code. If you cannot, you are trusting it.
