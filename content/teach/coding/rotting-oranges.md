---
title: "Rotting Oranges"
date: 2026-09-05T09:00:00-07:00
difficulty: "Medium. Breadth-first search that starts from many places at once"
tags: ["Coding", "Graph", "BFS", "Grid"]
summary: "Rot spreads from every rotten orange to its neighbours once a minute. How long until none are fresh? Put all the rotten ones in the queue before you start, then run one breadth-first search in rounds. Each round is one minute."
mermaid: true
draft: false
---

## The question

A grid holds three kinds of cell: 0 is empty, 1 is a fresh orange, 2 is a rotten orange. Every minute, each fresh orange that touches a rotten one, up, down, left or right, becomes rotten. Return the number of minutes until no fresh orange is left. If some fresh orange can never be reached, return -1.

## Explain it to a ten-year-old

A tray of oranges, and a few have gone bad. Rot spreads like a rumour in a playground. In the first minute, everyone standing next to someone who knows the rumour hears it. In the second minute, everyone next to them hears it. It moves outwards one ring at a time, and it moves from every starting child at the same moment.

So do not follow one bad orange all the way across the tray. Take all the bad ones together, find everything they touch, and call that minute one. Take those new bad ones, find what they touch, minute two. Count the rings. If an orange is walled off by empty cells, the rot never arrives.

```mermaid
flowchart LR
  a["minute 0<br/>2 1 1<br/>1 1 0<br/>0 1 1"] --> b["minute 1<br/>2 2 1<br/>2 1 0<br/>0 1 1"]
  b --> c["minute 2<br/>2 2 2<br/>2 2 0<br/>0 1 1"]
  c --> d["minute 3<br/>2 2 2<br/>2 2 0<br/>0 2 1"]
  d --> e["minute 4<br/>2 2 2<br/>2 2 0<br/>0 2 2"]
  style e fill:#fed7aa,stroke:#ea580c
```

Worked example: the grid above starts with one rotten orange in the top-left corner and six fresh ones. The fresh count goes 6, 4, 2, 1, 0 over four minutes. The answer is 4.

## The trick

Breadth-first search visits things in order of distance from the start. It does not care whether "the start" is one cell or twenty. **Put every rotten orange in the queue before the loop begins.** From then on it is an ordinary BFS, and the distance it measures is "minutes from the nearest rotten orange", which is exactly what the question asks.

Two more pieces make it clean:

- **Process the queue in rounds.** Note the queue's length, pop that many, and you have handled one minute. The cells added during the round belong to the next minute.
- **Count the fresh oranges at the start.** Decrement on each infection. At the end, zero means success and anything else means -1. No second scan of the grid.

## The steps

1. Scan the grid. Queue every rotten cell. Count the fresh ones.
2. While the queue is not empty and fresh oranges remain: add one to `minutes`, and process exactly the cells that were in the queue at the start of the round.
3. For each, look at the four neighbours. A fresh neighbour becomes rotten at once, the fresh count drops, and it joins the queue.
4. Return `minutes` if the fresh count is zero, otherwise -1.

```python
from collections import deque

def oranges_rotting(grid):
    rows, cols = len(grid), len(grid[0])
    queue = deque()
    fresh = 0
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == 2:
                queue.append((r, c))
            elif grid[r][c] == 1:
                fresh += 1

    minutes = 0
    while queue and fresh:
        minutes += 1
        for _ in range(len(queue)):            # one round is one minute
            r, c = queue.popleft()
            for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)):
                nr, nc = r + dr, c + dc
                if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == 1:
                    grid[nr][nc] = 2           # mark when queued, not when popped
                    fresh -= 1
                    queue.append((nr, nc))
    return minutes if fresh == 0 else -1
```

Time O(rows × cols): each cell is queued at most once. Space O(rows × cols) for the queue in the worst case.

This version writes to the input grid, which doubles as the visited set. Tell the interviewer. If the caller needs the grid untouched, copy it or keep a separate set.

## The template

Multi-source BFS in rounds. Three places change.

```python
queue = deque(ALL_SOURCES)                     # every starting cell, not one
seen = set(ALL_SOURCES)
rounds = 0
while queue and NOT_DONE():
    rounds += 1
    for _ in range(len(queue)):                # freeze the round size
        node = queue.popleft()
        for nxt in NEIGHBOURS(node):
            if nxt not in seen and ALLOWED(nxt):
                seen.add(nxt)                  # mark on the way in
                queue.append(nxt)
return ANSWER(rounds)
```

The same shape answers 01 Matrix (distance from each cell to the nearest zero: the zeros are the sources), Walls and Gates (the gates are the sources), and As Far from Land as Possible. Single-source cousins on this site: [Flood Fill](/teach/coding/flood-fill/) for the grid walk and [Clone Graph](/teach/coding/clone-graph/) for BFS with a visited map.

## In GPU infrastructure

When several switches in a fabric start flapping at once, I want to know which hosts are within one hop, two hops, three hops of any bad switch. That is a multi-source BFS over the topology graph, with every bad switch in the queue at the start. The rounds give me the blast radius in rings, which is the order in which I check hosts. The same shape tells me how many rounds a staged change needs to reach every node when each round may only touch neighbours of nodes already done, and whether some island of the fleet can never be reached at all.

## What I am listening for

- Whether you start from all rotten oranges together. Running a separate BFS from each one and taking the minimum is correct and far too slow. I want to hear why one queue is enough.
- Whether you mark a cell when you queue it. Mark it when you pop it and the same orange is queued by two neighbours, the fresh count goes wrong, and the queue grows.
- The `and fresh` in the loop condition. Without it, the last ring of rotten oranges costs one extra minute and every answer is one too big.
- The edge cases. No fresh oranges at all: 0. Fresh oranges and nothing rotten: -1. Say both before I ask.
- Bounds before lookup. `grid[nr][nc]` with `nr = -1` does not crash in Python. It quietly reads the last row.

{{< remember >}}
- **All sources in the queue before the loop.** One BFS, not many.
- **One round is one minute.** Freeze `len(queue)` at the start of the round.
- **Mark when you queue.** Never when you pop.
- **Count fresh up front.** Zero at the end, or return -1.
{{< /remember >}}

## Go deeper

- [Rotting Oranges](https://leetcode.com/problems/rotting-oranges/) on LeetCode.
- [01 Matrix](https://leetcode.com/problems/01-matrix/), the cleanest second problem for multi-source BFS.
- [Breadth-first search](https://en.wikipedia.org/wiki/Breadth-first_search) on Wikipedia.

**With AI on the table.** The assistant writes a working BFS. I ask whether it counts minutes by rounds or by storing a time in each queue entry, and what each choice costs. Then I ask it to return, for every orange, the minute it rotted. If you can make that change yourself in three lines, you own the code.
