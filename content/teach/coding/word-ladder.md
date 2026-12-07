---
title: "Word Ladder"
date: 2026-09-08T09:00:00-07:00
difficulty: "Hard on paper. Medium once you see that the words are a graph"
tags: ["Coding", "Graph", "BFS", "Strings"]
summary: "Change one word into another, one letter at a time, with every step a real word. What is the shortest chain? Nobody hands you a graph, but there is one: words are nodes and one-letter changes are edges. Shortest path with equal steps is breadth-first search."
mermaid: true
draft: false
---

## The question

You are given a start word, an end word and a list of allowed words, all the same length. In one step you may change exactly one letter, and the result must be in the list. Return the number of words in the shortest chain from start to end, counting both ends. Return 0 if there is no chain. The start word does not need to be in the list. The end word does.

## Explain it to a ten-year-old

A word game. Turn HIT into COG. Each move you swap one letter, and what you get must be a real word from the list. HIT to HOT is allowed. HIT to HOG is not, if HOG is not on the list.

Think of every word as a house, with a path between two houses when the words differ by one letter. You want the fewest houses on a walk from HIT to COG. So explore in rings: first every house one step away, then every house two steps away. The first time you arrive at COG, you have found the shortest walk, because you looked at all the shorter walks first.

```mermaid
flowchart LR
  hit["hit"] --> hot["hot"]
  hot --> dot["dot"]
  hot --> lot["lot"]
  dot --> dog["dog"]
  lot --> log["log"]
  dot --- lot
  dog --- log
  dog --> cog["cog"]
  log --> cog
  style cog fill:#fed7aa,stroke:#ea580c
```

Worked example: start `hit`, end `cog`, list `hot, dot, dog, lot, log, cog`. Ring 1 is `hit`. Ring 2 is `hot`. Ring 3 is `dot` and `lot`. Ring 4 is `dog` and `log`. Ring 5 is `cog`. The answer is 5: `hit, hot, dot, dog, cog`.

## The trick

Two steps, and the first is the one that is hard to see.

**See the graph.** The problem never says "graph". But "states, and legal moves between states, find the fewest moves" is always a graph, and fewest moves with every move costing the same is always breadth-first search. Depth-first search finds a chain, not the shortest one.

**Generate neighbours, do not search for them.** Comparing a word against every other word in the list costs O(N) per word. Instead, take the word, replace each position with each of the 26 letters, and check whether the result is in a set. That is 26 × L candidates per word, however long the list is.

## The steps

1. Put the list in a set. If the end word is not in it, return 0.
2. Queue the start word with a length of 1. Mark it seen.
3. Pop a word. If it is the end word, return its length.
4. For each position and each letter, build the candidate. If it is in the set and not seen, mark it seen and queue it with length + 1.
5. Queue empty: return 0.

```python
from collections import deque
from string import ascii_lowercase

def ladder_length(begin, end, word_list):
    words = set(word_list)
    if end not in words:
        return 0
    queue = deque([(begin, 1)])
    seen = {begin}
    while queue:
        word, steps = queue.popleft()
        if word == end:
            return steps
        for i in range(len(word)):
            for ch in ascii_lowercase:
                nxt = word[:i] + ch + word[i + 1:]
                if nxt in words and nxt not in seen:
                    seen.add(nxt)              # mark when queued
                    queue.append((nxt, steps + 1))
    return 0
```

For N words of length L: each word is expanded once, into 26 × L candidates, and building and hashing each candidate costs O(L). Time O(N × L² × 26). Space O(N × L) for the set, the seen set and the queue.

## The template

Shortest path on a graph you build as you go.

```python
queue = deque([(START, 0)])
seen = {START}
while queue:
    state, dist = queue.popleft()
    if IS_GOAL(state):
        return dist
    for nxt in MOVES(state):                   # generate neighbours from the state itself
        if nxt not in seen and LEGAL(nxt):
            seen.add(nxt)
            queue.append((nxt, dist + 1))
return NO_PATH
```

The state can be anything you can hash. Open the Lock (state is four digits, moves turn one wheel), Minimum Genetic Mutation (the same problem with four letters), Sliding Puzzle (state is the board) and Shortest Path in Binary Matrix all fill in this template. On an explicit graph it is the BFS in [Clone Graph](/teach/coding/clone-graph/).

## In GPU infrastructure

Changing a fleet from one configuration to another is a walk through a graph of states. I am not allowed to jump: each step changes one thing, a firmware component, a driver, a kernel setting, and every state in between has to be a combination that has been validated. "What is the shortest sequence of single changes from what this host runs now to the target, passing only through validated combinations" is Word Ladder with configurations for words. The answer of zero matters too: it means no safe path exists and somebody has to validate a new combination first.

## What I am listening for

- Whether you name the graph. Nodes are words, edges join words one letter apart. Say it before any code.
- Whether you choose BFS and can say why DFS is wrong here. First arrival is shortest only when you explore in rings.
- Marking a word as seen when you queue it, not when you pop it. Otherwise the same word enters the queue many times.
- The count. The answer is words in the chain, not steps. Start at 1.
- The early exit when the end word is not in the list.
- The follow-ups. Speed: search from both ends at once, always expanding the smaller ring, and stop when the two meet. Return the chain itself: keep a map from each word to the word it was reached from, and walk it backwards. Return all shortest chains: that is Word Ladder II, BFS for the layers and then backtracking.
- The other way to find neighbours: index every word under patterns with one letter blanked, such as `h*t`, and look up the bucket. Better when the alphabet is large.

## Where it leads

- [Rotting Oranges](/teach/coding/rotting-oranges/). BFS in rings again, from many starts at once.
- [Word Ladder II](https://leetcode.com/problems/word-ladder-ii/). Every shortest chain. Much harder to get within the time limit.

{{< remember >}}
- **Words are nodes, one-letter changes are edges.** The graph is hidden.
- **Fewest equal-cost steps means BFS.** Never DFS.
- **Generate neighbours: L positions times 26 letters.** Check them in a set.
- **Mark seen when you queue.**
- **Both ends at once is the speed-up.** Expand the smaller side.
{{< /remember >}}

## Go deeper

- [Word Ladder](https://leetcode.com/problems/word-ladder/) on LeetCode.
- [Breadth-first search](https://en.wikipedia.org/wiki/Breadth-first_search) on Wikipedia.
- [Bidirectional search](https://en.wikipedia.org/wiki/Bidirectional_search) on Wikipedia, for the follow-up.
- [Word ladder](https://en.wikipedia.org/wiki/Word_ladder) on Wikipedia. The puzzle is older than computers.

**With AI on the table.** The assistant writes single-ended BFS without trouble. I ask for the bidirectional version and watch what you check in its output: does it expand the smaller frontier, and does it detect the meeting point when a candidate appears in the other side's set? Those two lines are where generated code goes wrong, and where a reviewer earns their place.
