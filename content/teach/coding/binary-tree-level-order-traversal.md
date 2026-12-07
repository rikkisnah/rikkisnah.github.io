---
title: "Binary Tree Level Order Traversal"
date: 2026-08-05T09:00:00-07:00
difficulty: "Medium. Breadth-first search with one extra line that makes the levels visible"
tags: ["Coding", "Trees", "BFS", "Queue"]
summary: "Read a tree one floor at a time, top to bottom, left to right. A queue gives you the order. Measuring the queue before each round gives you the floors. A dozen tree questions are this loop with a different last line."
mermaid: true
draft: false
---

## The question

You are given the root of a binary tree. Return the values of its nodes level by level: first the root, then all of its children from left to right, then all of their children, and so on. The answer is a list of lists, one inner list per level.

## Explain it to a ten-year-old

Think of a block of flats seen from the side. The root lives alone on the top floor. You want to visit every flat, one floor at a time, left to right. The rule is simple. Everyone you are about to visit stands in a queue. When you visit someone, their children join the back of the queue. The clever part: before you start a floor, count how many people are in the queue. That is exactly the number of people on this floor. Visit that many and stop. Everyone still in the queue lives on the floor below.

```mermaid
flowchart TB
  n3["3"] --> n9["9"]
  n3 --> n20["20"]
  n20 --> n15["15"]
  n20 --> n7["7"]
  style n3 fill:#fed7aa,stroke:#ea580c
  style n9 fill:#bfdbfe,stroke:#2563eb
  style n20 fill:#bfdbfe,stroke:#2563eb
  style n15 fill:#bbf7d0,stroke:#16a34a
  style n7 fill:#bbf7d0,stroke:#16a34a
```

Walk it through.

- Queue is `[3]`. Count is 1. Visit 3, add 9 and 20. Level: `[3]`.
- Queue is `[9, 20]`. Count is 2. Visit 9, which has no children. Visit 20, add 15 and 7. Level: `[9, 20]`.
- Queue is `[15, 7]`. Count is 2. Visit both. Nobody joins. Level: `[15, 7]`.
- Queue is empty. Done.

Answer: `[[3], [9, 20], [15, 7]]`.

## The trick

A plain breadth-first search gives you the right order but loses the floor boundaries. The fix is one line: take `len(queue)` at the top of each round and loop exactly that many times. At that moment the queue holds one whole level and nothing else. Anything added during the round belongs to the next level and waits its turn.

Use `collections.deque`. Popping from the front of a Python list is O(n), which quietly turns a linear algorithm into a quadratic one on a wide tree.

## The steps

1. If the root is `None`, return an empty list.
2. Put the root in a queue.
3. While the queue is not empty:
   - Record its length. That is the size of this level.
   - Pop that many nodes. Append each value to the level list. Push each node's left child, then its right child, if they exist.
   - Append the level list to the answer.
4. Return the answer.

```python
from collections import deque

class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right

def level_order(root):
    if root is None:
        return []
    levels = []
    queue = deque([root])
    while queue:
        level = []
        for _ in range(len(queue)):
            node = queue.popleft()
            level.append(node.val)
            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)
        levels.append(level)
    return levels
```

`range(len(queue))` is evaluated once, before the loop body runs, so appending inside the loop does not change how many times it goes round.

Time O(n): every node is pushed once and popped once. Space O(w) for the queue, where w is the widest level. In a full tree the bottom level holds about half the nodes, so that is O(n) in the worst case.

## The template

```python
queue = deque([START])
while queue:
    level = INITIAL                     # an empty list, a running max, a counter
    for _ in range(len(queue)):         # one whole level, nothing more
        node = queue.popleft()
        UPDATE level WITH node          # the line that changes
        for child in CHILDREN(node):
            queue.append(child)
    EMIT level                          # append it, reverse it, keep only the last value
```

The loop is fixed. The update and the emit are the problem.

- Zigzag order: reverse every second level before you emit it.
- Right side view: emit only the last value of each level.
- Bottom-up order: build the answer as usual and reverse it at the end.
- Largest value in each row, or the average of each row: keep a running number in place of the list.
- Minimum depth: return the level count the first time you pop a leaf.
- A tree where nodes have many children: loop over a list of children instead of left and right.
- Shortest path in an unweighted grid or graph: the same loop with a visited set, and the level number is the distance.

There is also a depth-first way. Carry the depth down the recursion and append each value to `levels[depth]`. It gives the same answer and uses the call stack instead of a queue. Know it exists, because "can you do it recursively" is a common follow-up.

## In GPU infrastructure

A data centre is a tree: site, hall, row, rack, host, GPU. When a power feed or a top-of-rack switch misbehaves, the first thing I want is the blast radius by level. How many rows, how many racks, how many hosts sit under it. That is a level order walk from the failed node. Rollouts use the same order in reverse spirit: push a firmware change to one host, then one rack, then one row, widening a level at a time and stopping the moment a level looks unhealthy. The network fabric is layered the same way, and "how many hops from this host" is the level number.

## What I am listening for

- Whether you take the level size before the inner loop. Checking `len(queue)` inside the loop condition mixes two levels together.
- Whether you handle the empty tree. Pushing `None` onto the queue and then reading `.val` is the most common crash.
- Whether you reach for `deque`. If you use `list.pop(0)`, I will ask what it costs.
- Whether you can state the space honestly. It is the width of the tree, not its height. That is the opposite of a depth-first walk.
- Whether you can turn it into zigzag or right side view by changing one or two lines, without starting again.

## Where it leads

- [Invert a Binary Tree](/teach/coding/invert-a-binary-tree/). The simplest tree recursion, if trees are new.
- [Flood Fill](/teach/coding/flood-fill/). The same queue on a grid.
- [Binary Tree Maximum Path Sum](/teach/coding/binary-tree-maximum-path-sum/). The depth-first side of tree questions.
- [Binary Tree Zigzag Level Order Traversal](https://leetcode.com/problems/binary-tree-zigzag-level-order-traversal/) and [Binary Tree Right Side View](https://leetcode.com/problems/binary-tree-right-side-view/). The two follow-ups to practise.

{{< remember >}}
- **A queue gives the order.** First in, first out, so parents come before children.
- **`len(queue)` at the top of the round is the level.** One line turns a walk into floors.
- **Use `deque`, not `list.pop(0)`.** Linear stays linear.
- **Space is the width of the tree.** Up to half the nodes on the bottom floor.
{{< /remember >}}

## Go deeper

- [Binary Tree Level Order Traversal on LeetCode](https://leetcode.com/problems/binary-tree-level-order-traversal/). The problem page.
- [Breadth-first search on Wikipedia](https://en.wikipedia.org/wiki/Breadth-first_search). The general algorithm this is a special case of.
- [Python `collections.deque`](https://docs.python.org/3/library/collections.html#collections.deque). Why popping from the left is constant time.

**With AI on the table.** The tool produces this loop instantly. So I change the question mid-flight: now zigzag, now only the rightmost node per level, now a tree with any number of children. I am watching whether you edit two lines or ask for a fresh solution each time. The first tells me you own the template. The second tells me the tool does.
