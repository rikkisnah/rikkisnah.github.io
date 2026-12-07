---
title: "Binary Tree Maximum Path Sum"
date: 2026-08-06T09:00:00-07:00
difficulty: "Hard. Ten lines of code, and one idea that takes a while to trust"
tags: ["Coding", "Trees", "DFS", "Recursion"]
summary: "Find the path through a tree with the largest sum, where the path can start and end anywhere. Each node answers two different questions: what is the best path that bends here, and what is the best single arm I can offer my parent. Keep those two apart and the problem is short."
mermaid: true
draft: false
---

## The question

You are given the root of a binary tree. Node values can be negative. A path is a chain of nodes joined by edges, with no node used twice. It does not have to pass through the root and it does not have to reach a leaf. Return the largest possible sum of the values along any path. The path must contain at least one node.

## Explain it to a ten-year-old

Picture a tree of rope with a bag of coins tied at every knot. Some bags have coins in them. Some bags are debts, and holding them costs you coins. You may grab any stretch of rope that goes down one branch, up to a knot, and down another branch, like an upside down V. Or just a straight piece. You want the stretch with the most coins.

Every knot does two jobs. First it asks, "if the top of the V is me, what is the best V?" That is its own bag plus the best arm on the left plus the best arm on the right. Then it tells its parent, "if you want to pass through me, the best single arm I can give you is my bag plus my better side." It can only offer one side, because a path cannot split in two. And if an arm is worth less than nothing, leave it out and count zero.

```mermaid
flowchart TB
  a["-10"] --> b["9"]
  a --> c["20"]
  c --> d["15"]
  c --> e["7"]
  style c fill:#fed7aa,stroke:#ea580c
  style d fill:#fed7aa,stroke:#ea580c
  style e fill:#fed7aa,stroke:#ea580c
```

Work from the bottom up.

- Node 15: best V here is 15. Offers 15 upward.
- Node 7: best V here is 7. Offers 7 upward.
- Node 9: best V here is 9. Offers 9 upward.
- Node 20: best V is 20 + 15 + 7 = 42. Offers 20 + 15 = 35 upward.
- Node -10: best V is -10 + 9 + 35 = 34. Offers 25 upward, but nobody is above it.

The best V anywhere was 42, the path 15, 20, 7. The root is not on it.

## The trick

What a node returns and what a node records are different things. It returns the best downward arm: its value plus the larger of its two child arms. It records, in a variable shared by the whole walk, the best bent path: its value plus both child arms. Mix those up and you either return a V to the parent, which builds a path that forks, or you never consider a V at all.

The second half of the trick is `max(0, ...)`. A child arm with a negative sum is worse than no arm, so clamp it to zero. That one clamp handles every negative case except a tree where everything is negative, which is why the running best must start at negative infinity and not at zero.

## The steps

1. Keep `best`, starting at negative infinity.
2. Write a helper `gain(node)` that returns the best downward arm starting at `node`.
3. For an empty node, return 0.
4. Compute `left = max(0, gain(node.left))` and `right = max(0, gain(node.right))`.
5. Update `best` with `node.val + left + right`.
6. Return `node.val + max(left, right)`.
7. Call the helper on the root and return `best`.

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right

def max_path_sum(root):
    best = float("-inf")

    def gain(node):
        nonlocal best
        if node is None:
            return 0
        left = max(0, gain(node.left))
        right = max(0, gain(node.right))
        best = max(best, node.val + left + right)
        return node.val + max(left, right)

    gain(root)
    return best
```

Time O(n): each node is visited once. Space O(h) for the recursion, where h is the height of the tree. That is O(log n) for a balanced tree and O(n) for a tree that is one long chain.

## The template

Post-order walk that returns one thing and records another.

```python
best = WORST_POSSIBLE

def walk(node):
    nonlocal best
    if node is None:
        return BASE
    left = walk(node.left)
    right = walk(node.right)
    best = BETTER(best, COMBINE_BOTH(node, left, right))   # the answer that bends here
    return EXTEND_ONE(node, left, right)                   # what the parent may use
```

Several well-known problems are this function with different capitals.

- Diameter of a binary tree: return `1 + max(left, right)`, record `left + right`.
- Longest path where every node has the same value: the arm resets to zero when the child's value differs.
- Is the tree height-balanced: return the height, record whether any node's two heights differ by more than one.
- House Robber on a tree: return a pair, the best if you take this node and the best if you skip it.

## In GPU infrastructure

The fabric that connects GPU hosts is close to a tree: hosts under leaf switches, leaves under spines. The worst-case latency between any two hosts is the longest path through that tree, and it has the same V shape, up from one host to a common switch and down to the other. Finding it is this walk with link latency in place of node value. I use the same pattern on a power tree, where each node reports upward the heaviest single branch below it while I record, at every node, the total load that meets there. One function, one pass, two different numbers.

## What I am listening for

- Whether you can say the two roles in plain words before coding: "the best path that turns at this node" and "the best arm I can hand to my parent".
- Whether you clamp negative arms to zero. Without it, a bad subtree drags down a good node.
- Whether `best` starts at negative infinity. Start at zero and a tree holding only `-3` returns 0, which is not a path.
- Whether you return one arm, not both. Returning `node.val + left + right` is the classic wrong answer.
- Whether you mention recursion depth. A chain of a hundred thousand nodes will hit Python's recursion limit, and I want to hear that you would switch to an explicit stack.

## Where it leads

- [Invert a Binary Tree](/teach/coding/invert-a-binary-tree/) and [Validate a Binary Search Tree](/teach/coding/validate-a-binary-search-tree/). The recursion warm-ups.
- [House Robber](/teach/coding/house-robber/). The same "take it or leave it" choice on a line.
- [Diameter of Binary Tree](https://leetcode.com/problems/diameter-of-binary-tree/). This problem with every value set to one. Do it first if this one feels steep.

{{< remember >}}
- **Return one arm, record the bend.** Two different numbers at every node.
- **Clamp child arms at zero.** A negative arm is worse than no arm.
- **Start the best at negative infinity.** The path must hold at least one node.
- **O(n) time, O(height) space.** Mention the recursion limit on a deep tree.
{{< /remember >}}

## Go deeper

- [Binary Tree Maximum Path Sum on LeetCode](https://leetcode.com/problems/binary-tree-maximum-path-sum/). The problem page.
- [Tree traversal on Wikipedia](https://en.wikipedia.org/wiki/Tree_traversal). Post-order is the one this problem needs, and the article explains why the children come first.
- [Diameter of Binary Tree on LeetCode](https://leetcode.com/problems/diameter-of-binary-tree/). The easy version of the same idea.

**With AI on the table.** The generated code is ten lines and correct. So I ask the follow-up it does not volunteer: return the path itself, not just the sum. Now the helper must hand back the nodes of the best arm as well as its total, and you have to decide what that costs. Watching you extend working code, and say out loud what each return value means, tells me far more than the first ten lines.
