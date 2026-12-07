---
title: "Alien Dictionary"
date: 2026-08-04T09:00:00-07:00
difficulty: "Hard. Topological sort, once you have worked out where the graph is hiding"
tags: ["Coding", "Graphs", "Topological Sort", "BFS", "Strings"]
summary: "You are handed a list of words sorted in an alphabet you have never seen, and asked to work out the order of the letters. Each pair of neighbouring words gives away one fact: this letter comes before that one. Collect the facts into a graph and topologically sort it."
mermaid: true
draft: false
---

## The question

A language uses the same lowercase letters as English, but in a different order. You are given a list of words that is already sorted by that language's rules. Return a string of the letters in an order that agrees with the list. If the list contradicts itself, return an empty string. If more than one order fits, any of them will do.

## Explain it to a ten-year-old

Imagine a dictionary from another planet. You cannot read it, but you know the words are in dictionary order. Look at two words that sit next to each other. Run your finger along both until the letters differ. The letter in the top word must come earlier in their alphabet than the letter in the bottom word. That is one clue. Nothing after that first difference tells you anything, just as "cat" before "dog" tells you c comes before d and nothing at all about a and o.

Write each clue as an arrow. Then find a letter with no arrows pointing at it. Nothing has to come before it, so it goes first. Cross it out, rub out its arrows, and look again.

Words: `wrt`, `wrf`, `er`, `ett`, `rftt`.

- `wrt` and `wrf`: first difference is `t` and `f`. So t comes before f.
- `wrf` and `er`: w comes before e.
- `er` and `ett`: r comes before t.
- `ett` and `rftt`: e comes before r.

```mermaid
flowchart LR
  w["w"] --> e["e"]
  e --> r["r"]
  r --> t["t"]
  t --> f["f"]
  style w fill:#fed7aa,stroke:#ea580c
```

Only `w` has no arrow coming in, so it is first. Remove it and `e` is free. Then `r`, `t`, `f`. The alphabet is `wertf`.

## The trick

The problem never says the word "graph". The trick is seeing that the sorted list is a pile of ordering constraints, that each neighbouring pair gives you at most one, and that "put things in an order that respects every constraint" is exactly topological sort. A contradiction in the list is a cycle in the graph, and topological sort detects cycles for free: if you run out of letters with nothing in front of them before you have placed every letter, there is a cycle.

Two details separate a pass from a near miss. Every letter that appears anywhere is a node, even if no clue mentions it. And if a longer word comes before its own prefix, like `abc` before `ab`, the list is invalid no matter what the alphabet is.

## The steps

1. Make a node for every letter that appears in any word, with an in-degree of zero.
2. For each pair of neighbouring words, find the first position where they differ. Add an edge from the first word's letter to the second word's letter. Count it in the in-degree only if the edge is new. Then stop looking at that pair.
3. If a pair never differs and the first word is longer, return `""`.
4. Put every letter with in-degree zero into a queue.
5. Pop a letter, add it to the answer, and lower the in-degree of each letter it points to. Any that reach zero join the queue.
6. If the answer holds every letter, return it. Otherwise there was a cycle. Return `""`.

```python
from collections import deque

def alien_order(words):
    graph = {c: set() for w in words for c in w}
    indegree = {c: 0 for c in graph}

    for first, second in zip(words, words[1:]):
        for x, y in zip(first, second):
            if x != y:
                if y not in graph[x]:
                    graph[x].add(y)
                    indegree[y] += 1
                break
        else:
            if len(first) > len(second):
                return ""

    queue = deque(c for c in indegree if indegree[c] == 0)
    order = []
    while queue:
        c = queue.popleft()
        order.append(c)
        for nxt in graph[c]:
            indegree[nxt] -= 1
            if indegree[nxt] == 0:
                queue.append(nxt)

    return "".join(order) if len(order) == len(graph) else ""
```

The `else` on the inner `for` runs only when the loop finished without a `break`, which means one word is a prefix of the other.

Time O(C) where C is the total number of characters in all words, plus the size of the graph, which is at most 26 letters and 26 × 25 edges. Space O(1) in terms of the input, for the same reason: the graph is bounded by the alphabet.

## The template

Topological sort by in-degree, often called Kahn's algorithm.

```python
graph    = {NODE: set() for NODE in ALL_NODES}
indegree = {NODE: 0 for NODE in ALL_NODES}
for BEFORE, AFTER in CONSTRAINTS:          # the part that changes
    if AFTER not in graph[BEFORE]:
        graph[BEFORE].add(AFTER)
        indegree[AFTER] += 1

queue = deque(n for n in indegree if indegree[n] == 0)
order = []
while queue:
    n = queue.popleft()
    order.append(n)
    for nxt in graph[n]:
        indegree[nxt] -= 1
        if indegree[nxt] == 0:
            queue.append(nxt)

VALID = len(order) == len(graph)           # False means a cycle
```

The loop at the bottom never changes. What changes is where the constraints come from. In [Course Schedule](/teach/coding/course-schedule/) they are handed to you as pairs. Here you have to dig them out of neighbouring words. In a build system they are "this target depends on that one". If the interviewer asks whether the order is unique, the answer is in the queue: the order is unique exactly when the queue never holds more than one node at a time.

## In GPU infrastructure

This is the shape of working out an order nobody wrote down. When a rack bring-up fails in odd ways, I sometimes have only logs from many hosts, each showing a few steps in the order they happened. Each log gives me "this step ran before that step" pairs. Merge the pairs into a graph, sort it, and I have the real sequence the automation follows. If the sort finds a cycle, two hosts ran the steps in opposite orders, and that disagreement is usually the bug I was looking for.

## What I am listening for

- Whether you say "topological sort" before you write anything, and can explain where the edges come from.
- Whether you stop at the first differing letter. Comparing further invents clues that are not there.
- Whether you handle the prefix case. `["abc", "ab"]` must return an empty string.
- Whether letters with no constraints still appear in the answer. `["z", "z"]` should return `z`.
- Whether a repeated clue is counted once. Add the same edge twice to the in-degree and that letter never reaches zero.

## Where it leads

- [Course Schedule](/teach/coding/course-schedule/). The same sort with the edges given to you. Do it first.
- [Clone Graph](/teach/coding/clone-graph/). Graph traversal with a memory, if adjacency maps are still new.
- [Course Schedule II](https://leetcode.com/problems/course-schedule-ii/). Return the order, not just yes or no.

{{< remember >}}
- **Neighbouring words, first difference, one edge.** That is where the graph comes from.
- **Every letter is a node.** Even the ones no clue mentions.
- **Longer word before its own prefix is invalid.** Check it explicitly.
- **Fewer letters out than in means a cycle.** Return the empty string.
{{< /remember >}}

## Go deeper

- [Alien Dictionary on LeetCode](https://leetcode.com/problems/alien-dictionary/). The problem page. It may need a subscription to open.
- [Topological sorting on Wikipedia](https://en.wikipedia.org/wiki/Topological_sorting). Kahn's algorithm and the depth-first version side by side.
- [Course Schedule](/teach/coding/course-schedule/). The gentler lesson on the same template.

**With AI on the table.** The tool knows this problem by heart and often still forgets the prefix check, because many published solutions forget it too. I ask you to write three test inputs before you accept the code: a normal one, a cycle, and a prefix violation. Then I ask whether the answer is unique for your first input and how the code could tell. Reading generated code against cases you chose yourself is the skill.
