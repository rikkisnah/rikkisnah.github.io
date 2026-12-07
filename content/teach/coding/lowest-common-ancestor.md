---
title: "Lowest Common Ancestor of a Binary Tree"
date: 2026-08-20T09:00:00-07:00
difficulty: "Medium. Six lines of recursion that reward careful thinking"
tags: ["Coding", "Trees", "Recursion", "DFS"]
summary: "Given two nodes in a binary tree, find the deepest node that sits above both. Ask each subtree one question, have you seen either of them, and the first node that hears yes from both sides is the answer."
mermaid: true
draft: false
---

## The question

You are given the root of a binary tree and two nodes in it, `p` and `q`. Return their lowest common ancestor: the deepest node that has both `p` and `q` somewhere beneath it. A node counts as its own ancestor, so if `p` sits above `q`, the answer is `p`.

## Explain it to a ten-year-old

Think of a family tree drawn with the oldest person at the top. Two cousins want to know the closest relative they both come from. Each cousin shouts "here" and the shout travels up the tree, parent by parent. Most people hear one shout or none. The first person who hears a shout from the left side of their family **and** a shout from the right side is the closest shared relative.

```mermaid
flowchart TB
  n3["3"] --> n5["5"]
  n3 --> n1["1"]
  n5 --> n6["6"]
  n5 --> n2["2"]
  n2 --> n7["7"]
  n2 --> n4["4"]
  n1 --> n0["0"]
  n1 --> n8["8"]
  style n5 fill:#fed7aa,stroke:#ea580c
  style n4 fill:#bbf7d0,stroke:#16a34a
  style n6 fill:#bbf7d0,stroke:#16a34a
```

Take the green nodes, 6 and 4. Node 2 hears about 4 from its right child and nothing from its left, so it passes 4 upwards. Node 5 hears 6 from its left and 4 from its right. Both sides answered, so 5 is the lowest common ancestor.

Now take 5 and 4. The search reaches 5, sees it is one of the targets, and stops looking deeper. Node 3 hears 5 from its left and nothing from its right, so the answer is 5. That is correct, because 4 is beneath 5.

## The trick

Write one function that answers a slightly different question: "in the subtree under this node, return `p`, `q`, or their common ancestor if you find any of them, otherwise nothing."

Then three cases cover everything:

- The node is empty, or is `p`, or is `q`: return the node itself.
- Both children returned something: `p` is on one side and `q` on the other. This node is the answer.
- Only one child returned something: pass that result up unchanged.

## The steps

1. If `root` is `None`, or is `p`, or is `q`, return `root`.
2. Recurse into the left child and the right child.
3. If both results are non-empty, return `root`.
4. Otherwise return whichever result is non-empty, or `None`.

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val, self.left, self.right = val, left, right

def lowest_common_ancestor(root, p, q):
    if root is None or root is p or root is q:
        return root
    left = lowest_common_ancestor(root.left, p, q)
    right = lowest_common_ancestor(root.right, p, q)
    if left is not None and right is not None:
        return root
    return left if left is not None else right
```

Time O(n), every node is visited at most once. Space O(h) for the recursion, where h is the height of the tree. That is O(log n) for a balanced tree and O(n) for a tree that is one long chain.

Note the comparison is `is`, not `==`. The question is about two particular nodes, not two values. A tree may hold the same value twice.

This code assumes both nodes are in the tree. If `q` is missing, it returns `p`, which is wrong. To handle that, search the whole tree without stopping early and count how many targets you saw. Only trust the answer when the count is two.

## The template

The "ask both children, combine on the way up" shape:

```python
def solve(node):
    if node is None:
        return BASE                       # what an empty subtree reports
    left = solve(node.left)
    right = solve(node.right)
    return COMBINE(node, left, right)     # the decision is made on the way back up
```

The parts in capitals change. Here the base case also covers "this node is a target", and the combine step is the three cases above. [Invert a Binary Tree](/teach/coding/invert-a-binary-tree/) combines by swapping. Maximum Depth combines with `1 + max(left, right)`. Diameter of Binary Tree and Balanced Binary Tree both return a height while updating an answer on the side. [Validate a Binary Search Tree](/teach/coding/validate-a-binary-search-tree/) pushes limits down as well as returning a verdict up.

All of them are post-order: children first, then the node. If you can say what one subtree should report to its parent, the code writes itself.

## In GPU infrastructure

A datacentre is a tree. Site, hall, row, rack, host, GPU. Power and network are trees too: feed, panel, rack power unit, power shelf. When two GPUs fail in the same minute, the first thing I want is their lowest common ancestor in each tree. If it is a single host, I suspect the host. If it is a rack power unit or a top-of-rack switch, I stop looking at GPUs and look at that shared parent. The lowest common ancestor is the smallest failure domain that explains both. With many failures at once, you run it across the whole set and the answer is your first hypothesis.

## What I am listening for

- Whether you can say what the function returns in one sentence. If you cannot, the recursion is memorised.
- The case where one target is the ancestor of the other. Trace it and show me it returns the upper one.
- `is` versus `==`. Identity, not value.
- Space. "O(1) because there is no extra data structure" is wrong. The call stack counts.
- What you assume about `p` and `q` being present. Ask, or state the assumption.

## Where it leads

- [Lowest Common Ancestor of a Binary Search Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree/). The ordering lets you walk down from the root: go left if both are smaller, right if both are larger, stop when they split. No recursion needed.
- With parent pointers. Walk up from `p` recording every ancestor in a set, then walk up from `q` until you hit one. Or treat it as finding where two linked lists join.
- Many queries on one tree. Precompute and answer each query quickly. That is where binary lifting comes in, and it is beyond a 45-minute round.

{{< remember >}}
- **One question per subtree.** "Did you find either of them?"
- **Both sides say yes: this node is the answer.**
- **One side says yes: pass it up.**
- **A node is its own ancestor.** Stopping at the first target handles that for free.
- **O(n) time, O(h) space.** The stack is the space.
{{< /remember >}}

## Go deeper

- The problem statement: [Lowest Common Ancestor of a Binary Tree on LeetCode](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/).
- [Lowest common ancestor on Wikipedia](https://en.wikipedia.org/wiki/Lowest_common_ancestor), including the methods used when there are many queries.

**With AI on the table.** The assistant will produce the six lines. I ask you what it returns when `q` is not in the tree at all, and whether that is a bug. Then I give the tree parent pointers and ask for a version with no recursion. I am checking that you can restate the problem when the data changes shape, which the tool will not do unless you ask it the right question.
