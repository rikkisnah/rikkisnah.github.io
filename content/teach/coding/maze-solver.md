---
title: "Solve a Maze With Keys and Doors"
date: 2026-09-22T09:00:00-07:00
difficulty: "Medium to hard. Breadth-first search where the state grows at each stage"
tags: ["Coding", "Practical", "BFS", "Graphs", "Bitmask"]
summary: "A maze codebase with a printing bug. Fix it, then build shortest path in stages: plain moves, arrow tiles that force the next move, then keys and doors where you may have to walk back. One breadth-first search does all of it. The only thing that changes is what you call a state."
mermaid: true
draft: false
---

## The question

A maze is a grid of characters. `S` is the start, `E` the end, `#` a wall, `.` open floor. You move up, down, left or right, one cell per step. You are given a `Maze` class, a `parse` function, a `render` function that draws a path, stubs for the search, and tests. The stages:

1. Shortest path with plain moves.
2. Arrow cells `>` `<` `^` `v`. After you step onto one, your next move must go that way.
3. Keys and doors. A lowercase letter is a key, picked up by stepping on it. An uppercase letter other than `S` and `E` is a door that needs the matching key.
4. The same search on a 200 by 200 grid with three keys, in a few seconds.

A path is the list of `(row, col)` cells from `S` to `E`, both included. Return `None` if `E` cannot be reached.

## Explain it to a ten-year-old

Drop a stone in a pond and the ripple spreads one ring at a time. Breadth-first search is that ripple. It visits every cell one step away, then every cell two steps away, and so on. The first time the ripple touches the exit, it got there by the shortest way, because all shorter ways were tried first.

Now add a locked door. Standing in the hallway without the key and standing in the same hallway with the key are two different situations. One of them can go through the door. So the search must remember both where you are and what is in your pocket.

```mermaid
flowchart LR
  s["S<br/>no keys"] --> a["walk to key a<br/>state row, col, keys 0"]
  a --> k["on a<br/>keys becomes 1"]
  k --> b["walk back past S<br/>same cells, new states"]
  b --> d["door A<br/>bit 0 is set, enter"]
  d --> e["E"]
  style k fill:#fed7aa,stroke:#ea580c
```

One row: `a . S . A . E`. From `S` at column 2 the door at column 4 is shut. Go left two steps to `a`. Now walk right six steps to `E`. Eight steps, nine cells in the path, and columns 1 and 2 appear twice.

## The trick

Write one search and decide the state. For stages 1 and 2 the state is the cell. For stage 3 it is `(row, col, keys)`, where `keys` is a bitmask: bit 0 for key `a`, bit 1 for `b`. The visited set is over states, not cells, which is exactly what lets you walk back over the same floor once you hold something new.

Arrows do not add to the state. The forced move depends only on the cell you are standing on, so the cell already tells you everything.

## The steps

**Stage 0. Run the tests, fix the printing.** Three provided tests fail: the drawn path paints `*` over `S` and `E`. The fix is a guard in `render`.

```python
def render(maze, path):
    """Return the maze as text with the path drawn as '*'. S and E stay visible."""
    grid = [row[:] for row in maze.rows]
    for r, c in path:
        if grid[r][c] not in "SE":
            grid[r][c] = "*"
    return "\n".join("".join(row) for row in grid)
```

A small bug, placed there to see whether you read the provided code and the failing test before writing your own.

**Stages 1 to 3. One search, two switches.**

```python
from collections import deque

DIRS = {">": (0, 1), "<": (0, -1), "^": (-1, 0), "v": (1, 0)}
STEPS = ((1, 0), (-1, 0), (0, 1), (0, -1))

def _search(maze, use_arrows, use_keys):
    start = (maze.start[0], maze.start[1], 0)
    parent = {start: None}                     # visited set and path memory in one
    queue = deque([start])
    while queue:
        state = queue.popleft()
        r, c, keys = state
        if (r, c) == maze.end:
            path = []
            while state is not None:
                path.append((state[0], state[1]))
                state = parent[state]
            return path[::-1]
        ch = maze.rows[r][c]
        moves = (DIRS[ch],) if use_arrows and ch in DIRS else STEPS
        for dr, dc in moves:
            nr, nc = r + dr, c + dc
            if not maze.in_bounds(nr, nc):
                continue
            cell = maze.rows[nr][nc]
            if cell == "#":
                continue
            new_keys = keys
            if use_keys:
                if cell.isupper() and cell not in "SE" and not (keys >> (ord(cell) - 65)) & 1:
                    continue                   # a door without its key
                if cell.islower():
                    new_keys |= 1 << (ord(cell) - 97)
            nxt = (nr, nc, new_keys)
            if nxt not in parent:
                parent[nxt] = state
                queue.append(nxt)
    return None

def shortest_path(maze):
    return _search(maze, use_arrows=False, use_keys=False)

def shortest_path_arrows(maze):
    return _search(maze, use_arrows=True, use_keys=False)

def shortest_path_keys(maze):
    return _search(maze, use_arrows=True, use_keys=True)
```

Build it in order. Stage 1 is the loop with `STEPS` only and `keys` always 0. Mark a state as seen when you put it in the queue, not when you take it out, or the same cell is queued many times. Stage 2 is the one `moves` line: on an arrow there is a single allowed move, and if it hits a wall or the edge the cell is a dead end. One trap to raise: `v` is both an arrow and a lowercase letter. In this code stepping on it also sets a key bit, which is harmless as long as the maze has no door `V`. Ask whether it can. Stage 3 is the `use_keys` block and the third field of the state.

The `parent` dict does two jobs. A state is visited if it is a key in the dict, and following the values back from the end gives the path. No separate visited set, no path copied into every queue entry.

**Stage 4. Scale.** With R rows, C columns and k keys there are at most R × C × 2^k states, and each is expanded once with four moves. For 200 by 200 and three keys that is 320,000 states, which a `deque` and tuple states handle in well under the limit. What would be slow: a list used as a queue (`pop(0)` is linear), or storing the whole path in each queue entry. Ask how many kinds of key there can be before you start. Twenty keys is a million times the grid, and a different conversation.

**The 60 minutes.** Five to read and run the tests. Five on `render`. Before each stage, say the state out loud and get a nod. Ten for stage 1, five for arrows, fifteen for keys, five for the big grid, and the rest for follow-ups: weighted cells mean Dijkstra with a heap, bombs that remove walls mean more state, counting all shortest paths means a count beside each parent.

## The template

```python
start = START_STATE                       # STATE: everything that changes what you can do next
parent = {start: None}
queue = deque([start])
while queue:
    state = queue.popleft()
    if IS_GOAL(state):
        return REBUILD(parent, state)
    for nxt in MOVES(state):              # MOVES: the rules of the world live here
        if nxt not in parent:
            parent[nxt] = state
            queue.append(nxt)
return None
```

The test for what belongs in the state: would two situations with the same position but a different value of this thing have different futures? Keys, yes. The arrow under your feet, no, it comes with the position. The grid ripple alone is [Flood Fill](/teach/coding/flood-fill/). The classic with all the keys required is "Shortest Path to Get All Keys".

## In GPU infrastructure

Bringing a rack into service is a walk through a state space with locked doors. The node cannot join the cluster until its firmware is at the right level. Firmware cannot be flashed until the node is drained. Draining needs the scheduler to agree. "Position" is the step in the runbook and "keys" are the conditions already met. When I write automation for that, the bug is almost always the one from stage 3: the code remembered where the node was and forgot what it had already been given, so it either repeats work or walks through a door that should be shut.

## What I am listening for

- Whether you say the state before you type. Every stage of this question is a question about state.
- Whether you mark visited on enqueue. Marking on dequeue still finds the answer and blows up the queue.
- Whether the path can revisit a cell at stage 3. If your visited set is cells only, the walk-back case returns `None`.
- Whether `S` and `E` are treated as doors. They are uppercase letters.
- Whether you can give the state count and say what breaks at twenty keys.

{{< remember >}}
- **BFS finds the shortest path** when every step costs the same.
- **State is position plus what you carry.** Keys are a bitmask.
- **Visited is over states.** That is what allows walking back.
- **One `parent` dict.** Visited set and path in one structure.
- **Arrows change the moves, not the state.**
{{< /remember >}}

## Go deeper

- The keys version as a classic: [Shortest Path to Get All Keys](https://leetcode.com/problems/shortest-path-to-get-all-keys/) on LeetCode.
- The plain grid version: [Shortest Path in Binary Matrix](https://leetcode.com/problems/shortest-path-in-binary-matrix/) on LeetCode.
- [Breadth-first search](https://en.wikipedia.org/wiki/Breadth-first_search) on Wikipedia, for the proof that the first arrival is the shortest.

**With AI on the table.** The assistant writes plain BFS perfectly. On the keys stage it often keeps the visited set on cells, and the walk-back test fails. If you told it the state first, "visited is over row, col and key mask", it gets it right, and that sentence is yours to say. I am grading the sentence.
