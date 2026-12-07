---
title: "Number of Islands"
date: 2026-08-26T09:00:00-07:00
difficulty: "Medium. The standard grid traversal question"
tags: ["Coding", "Graphs", "Grid", "BFS", "DFS"]
summary: "Count the separate patches of land on a grid map. Scan every cell, and each time you step on land you have not seen before, count one island and then walk the whole of it so you never count it again."
mermaid: true
draft: false
---

## The question

You are given a grid of characters, `"1"` for land and `"0"` for water. An island is a group of land cells joined up, down, left or right. Diagonals do not join. Return the number of islands.

## Explain it to a ten-year-old

You have a map and a pot of paint. You read the map like a book, left to right, top to bottom. Each time you find a square of land with no paint on it, you say "new island" and add one to your count. Then, before you read on, you paint that square and every square of land you can walk to from it without getting wet. Now that whole island is painted. When you meet any other part of it later, you see the paint and walk past.

```mermaid
flowchart TB
  a["scan cells in reading order"] --> b{"land and<br/>not painted?"}
  b -->|no| a
  b -->|yes| c["count plus one"]
  c --> d["paint this cell and every<br/>land cell joined to it"]
  d --> a
  a --> e["no cells left<br/>return count"]
  style c fill:#fed7aa,stroke:#ea580c
```

Try it on this map:

```
1 1 0 0 0
1 1 0 0 0
0 0 1 0 0
0 0 0 1 1
```

The top-left cell is land, so count 1 and paint the block of four. The scan finds nothing new until row three, the single cell in the middle: count 2. It touches the block above only at a corner, and corners do not join. In row four, the pair at the right: count 3. The answer is 3.

## The trick

A grid is a graph. Each cell is a node, and its neighbours are the cells above, below, left and right. An island is a connected component. Counting components is a loop over all nodes with a traversal inside it: each traversal you **start** is one component.

The traversal itself is [Flood Fill](/teach/coding/flood-fill/). The only new part is the outer scan and the counter.

Mark a cell as seen at the moment you add it to the queue, not when you take it out. Otherwise the same cell is queued by several neighbours.

## The steps

1. If the grid is empty, return 0.
2. For each cell in reading order: if it is water or already seen, move on.
3. Otherwise add one to the count, mark the cell seen and start a queue with it.
4. While the queue has cells: take one, look at its four neighbours, and for each that is inside the grid, land and unseen, mark it and add it to the queue.
5. Return the count.

```python
from collections import deque

def num_islands(grid):
    if not grid or not grid[0]:
        return 0
    rows, cols = len(grid), len(grid[0])
    seen = set()
    count = 0
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] != "1" or (r, c) in seen:
                continue
            count += 1
            seen.add((r, c))
            queue = deque([(r, c)])
            while queue:
                y, x = queue.popleft()
                for dy, dx in ((1, 0), (-1, 0), (0, 1), (0, -1)):
                    ny, nx = y + dy, x + dx
                    if (0 <= ny < rows and 0 <= nx < cols
                            and grid[ny][nx] == "1" and (ny, nx) not in seen):
                        seen.add((ny, nx))
                        queue.append((ny, nx))
    return count
```

Time O(rows times cols). Every cell is scanned once and queued at most once. Space O(rows times cols) in the worst case for the `seen` set.

Two choices worth saying out loud. First, I used a queue and not recursion. The recursive version is shorter, but one large island can make the call stack as deep as the number of cells, and Python's default recursion limit is about a thousand frames. Second, I kept a `seen` set and left the grid alone. Overwriting land with water as you go saves the set, but it destroys the caller's input. Ask whether that is allowed.

## The template

Counting connected components:

```python
seen = set()
count = 0
for node in ALL_NODES:
    if not IS_WANTED(node) or node in seen:
        continue
    count += 1                            # one traversal started = one component
    seen.add(node)
    frontier = [node]
    while frontier:
        cur = frontier.pop()
        MEASURE(cur)                      # optional: size, perimeter, shape
        for nxt in NEIGHBOURS(cur):
            if IS_WANTED(nxt) and nxt not in seen:
                seen.add(nxt)
                frontier.append(nxt)
```

The parts in capitals change. Max Area of Island measures the size of each component and keeps the largest. Number of Provinces has people for nodes and a friendship matrix for neighbours. Surrounded Regions starts its traversals from the border only. Rotting Oranges puts every starting cell in the queue at once and counts rounds.

There is a second tool for the same job. [Connected Components with Union Find](/teach/coding/connected-components-union-find/) merges cells into groups as it goes. It is the better choice when land **arrives over time** and you must report the count after each new cell, because a traversal would have to start again every time.

## In GPU infrastructure

Draw a data hall as a grid, one cell per rack, and mark the racks whose inlet temperature is above the limit. One hot rack is a rack problem. Twelve hot racks in one connected patch is a cooling problem, probably one failed unit or one blocked aisle. Twelve hot racks in twelve separate places is something else again. Counting islands, and measuring their size, turns a wall of red cells into "two hot spots, one large". I use the same grouping on a single host's memory error map, where a cluster of bad rows next to each other points at one physical defect.

## What I am listening for

- Whether you say "connected components" early. That tells me you see the graph under the grid.
- Marking seen on push, not on pop. The late version still gives the right count but queues cells many times.
- Bounds checks before indexing. In Python a row index of -1 does not fail, it silently reads the last row.
- The cells are strings. Comparing with the integer `1` finds no land at all.
- Recursion depth. If you write the recursive version, tell me its limit before I ask.
- Whether you asked before modifying the input.

## Where it leads

- [Flood Fill](/teach/coding/flood-fill/). One traversal from one start. The inner loop of this problem.
- [Connected Components with Union Find](/teach/coding/connected-components-union-find/). The other way to count groups.
- [Clone Graph](/teach/coding/clone-graph/). The same traversal on an explicit graph.
- [Max Area of Island](https://leetcode.com/problems/max-area-of-island/). Count cells per traversal.

{{< remember >}}
- **A grid is a graph.** An island is a connected component.
- **Scan every cell. Each traversal you start is one island.**
- **Mark seen when you queue a cell.** Not when you take it out.
- **Queue over recursion in Python.** A big island overflows the call stack.
- **O(rows times cols) time and space.**
{{< /remember >}}

## Go deeper

- The problem statement: [Number of Islands on LeetCode](https://leetcode.com/problems/number-of-islands/).
- [Connected component on Wikipedia](https://en.wikipedia.org/wiki/Component_(graph_theory)), for the idea behind the story.
- [Flood fill on Wikipedia](https://en.wikipedia.org/wiki/Flood_fill), including the scanline variants used in real image editors.

**With AI on the table.** The assistant will write the recursive version that overwrites the grid. It passes the tests. I ask what happens on a grid of a thousand by a thousand cells that is all land, and whether the caller still has their map afterwards. Then I say cells of land now arrive one at a time and I want the count after each. If you switch tools at that point and can say why, that is the answer I am after.
