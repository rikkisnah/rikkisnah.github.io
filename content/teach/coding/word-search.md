---
title: "Word Search"
date: 2026-09-06T09:00:00-07:00
difficulty: "Medium. Depth-first search on a grid, with the undo step that makes it backtracking"
tags: ["Coding", "Backtracking", "DFS", "Grid"]
summary: "Can you spell a word by walking through a grid of letters, one step at a time, never using a cell twice? Try a cell, mark it, go deeper, and unmark it on the way back. The unmark is the whole lesson."
mermaid: true
draft: false
---

## The question

You are given a grid of letters and a word. Decide whether the word can be spelled by a path through the grid. Each step moves to a neighbouring cell, up, down, left or right. A cell may be used at most once in a path.

## Explain it to a ten-year-old

A maze of letter tiles on the floor, and you want to walk the word ABCCED. Stand on an A. Put a coin on it so you remember you have used it. Look around for a B. Step on it, put a coin down. Look for a C. Keep going.

If you get stuck, step back one tile and **pick your coin up**. That tile is free again, because a different route might need it later. Then try the next direction. If you run out of directions, step back again. Either you reach the last letter, or you have picked up every coin and tried every start.

```mermaid
flowchart TB
  a["stand on a cell"] --> b{"letter matches<br/>and cell is free"}
  b -- no --> x["return false"]
  b -- yes --> c{"was that the<br/>last letter"}
  c -- yes --> y["return true"]
  c -- no --> d["mark the cell"]
  d --> e["try the four neighbours<br/>for the next letter"]
  e --> f["unmark the cell"]
  f --> g["return what the<br/>neighbours said"]
  style f fill:#fed7aa,stroke:#ea580c
```

Worked example, on this board:

```
A B C E
S F C S
A D E E
```

- `ABCCED`: A at (0,0), B at (0,1), C at (0,2), C at (1,2), E at (2,2), D at (2,1). True.
- `SEE`: S at (1,3), E at (2,3), E at (2,2). True.
- `ABCB`: A, B, C, and then the only B next to that C is the one already used. False.

## The trick

It is a depth-first search where the state is two things: **where I am** and **which letter I am looking for**. The rule "use each cell once" applies to the current path only, not to the whole search. So the marking must be temporary. Mark on the way in, unmark on the way out. Choose, explore, un-choose.

The cheapest way to mark is to overwrite the cell with a character that cannot match, such as `#`, and write the letter back afterwards. No extra set, and the "is it free" check is the same comparison as "does the letter match".

## The steps

1. For every cell, try to start the word there.
2. `dfs(r, c, i)` asks: can I spell `word[i:]` starting on cell `(r, c)`?
3. If `i` equals the word length, every letter has been placed. True.
4. If the cell is off the board or does not hold `word[i]`, false.
5. Mark the cell. Ask the four neighbours for `i + 1`. Unmark the cell. Return what they said.

```python
def exist(board, word):
    rows, cols = len(board), len(board[0])

    def dfs(r, c, i):
        if i == len(word):
            return True
        if not (0 <= r < rows and 0 <= c < cols) or board[r][c] != word[i]:
            return False
        board[r][c] = "#"                      # choose
        found = (dfs(r + 1, c, i + 1) or dfs(r - 1, c, i + 1) or
                 dfs(r, c + 1, i + 1) or dfs(r, c - 1, i + 1))
        board[r][c] = word[i]                  # un-choose, even when found
        return found

    return any(dfs(r, c, 0) for r in range(rows) for c in range(cols))
```

Time O(R × C × 3^L) for a word of length L. Each start can branch four ways on the first step and at most three ways after that, because one neighbour is the cell you came from. Space O(L) for the recursion.

The order of the two checks in step 3 and step 4 matters. Check "word finished" first. Otherwise a word that ends on the edge of the board steps off the board and is reported as not found.

## The template

Backtracking on a grid. Choose, explore, un-choose.

```python
def dfs(STATE):
    if DONE(STATE):
        return True
    if not VALID(STATE):                       # off the board, wrong value, already used
        return False
    MARK(STATE)                                # choose
    found = any(dfs(NEXT) for NEXT in MOVES(STATE))
    UNMARK(STATE)                              # un-choose
    return found
```

`any` over a generator stops at the first success, like the chain of `or`. The same skeleton, with the board swapped for a list of choices, is [Subsets](/teach/coding/subsets/), Permutations, Combination Sum and N-Queens. Without the un-choose line it is plain DFS, as in [Flood Fill](/teach/coding/flood-fill/), where a visited cell stays visited.

## In GPU infrastructure

Most graph walks I write for a fleet are plain DFS or BFS, because a visited node stays visited. The undo step appears in placement. A job needs eight GPUs that sit next to each other in the topology and all pass a health check. I pick a first candidate, reserve it tentatively, extend to a neighbour, and if the run cannot be completed I release what I reserved and try another start. A reservation that is not released on the way back is the same bug as a forgotten unmark: the search reports "no room" on a half-empty rack.

## What I am listening for

- The unmark. If you forget it, `ABCB`-style tests still pass and words that need a cell on a second attempt fail. I will hand you one of those.
- Whether the unmark happens on the success path too. Returning early from inside the loop leaves `#` characters in the caller's board.
- Whether you say that you are modifying the input, and offer a visited set if that is not allowed.
- The complexity. "Exponential" is not an answer. 3^L per start, and why three.
- Pruning, as a follow-up. Count the letters first: if the word needs more of some letter than the board has, return false at once. If the word's first letter is common on the board and its last is rare, search for the reversed word.

## Where it leads

- [Word Search II](https://leetcode.com/problems/word-search-ii/). Many words at once. Put the words in a trie and walk the board once, so shared prefixes are searched once.
- [Subsets](/teach/coding/subsets/). The same choose and un-choose on a list.

{{< remember >}}
- **State is position plus index in the word.**
- **Mark on the way in, unmark on the way out.** Every path, including success.
- **Check "finished" before "off the board".**
- **3^L per starting cell.** You never go back the way you came.
{{< /remember >}}

## Go deeper

- [Word Search](https://leetcode.com/problems/word-search/) on LeetCode.
- [Backtracking](https://en.wikipedia.org/wiki/Backtracking) on Wikipedia, for the general method and its history.
- [Trie](https://en.wikipedia.org/wiki/Trie) on Wikipedia, which you will need for the many-words follow-up.

**With AI on the table.** The assistant writes the DFS with the mark and unmark in place. I remove the unmark line, run the three examples, and two of them still pass. Then I ask you to write the smallest board and word that expose the bug. Building a failing test for a bug you understand is a better signal than writing the function.
