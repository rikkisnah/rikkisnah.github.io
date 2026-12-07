---
title: "Merge k Sorted Lists"
date: 2026-08-23T09:00:00-07:00
difficulty: "Hard on paper. Medium once you have merged two"
tags: ["Coding", "Heap", "Linked List", "Divide and Conquer"]
summary: "Combine k sorted linked lists into one sorted list. Only the front of each list can be the next smallest, so keep those k fronts in a min-heap and pull from it. The same idea merges sorted files that are too big for memory."
mermaid: true
draft: false
---

## The question

You are given `k` linked lists, each already sorted from smallest to largest. Merge them into one sorted linked list and return its head. Some of the lists may be empty.

## Explain it to a ten-year-old

Three queues of children, and in each queue the children already stand shortest first. You want one big queue, shortest first. You do not need to look at every child. The shortest child overall must be standing at the front of one of the three queues. So you look only at the three fronts, take the shortest, and send them to the big queue. The child behind them steps forward and becomes a new front. Repeat until every queue is empty.

With three queues you can compare the fronts by eye. With a thousand queues you want a helper who always knows which front is shortest. That helper is a heap.

```mermaid
flowchart LR
  a["list A<br/>1, 4, 5"] --> h["min-heap<br/>one front per list"]
  b["list B<br/>1, 3, 4"] --> h
  c["list C<br/>2, 6"] --> h
  h --> p["pop the smallest"]
  p --> o["append to output<br/>1, 1, 2, 3, 4, 4, 5, 6"]
  p --> r["push that node's next<br/>back into the heap"]
  r --> h
  style h fill:#fed7aa,stroke:#ea580c
```

The heap starts as 1, 1, 2. Pop a 1 from list A, push 4. Pop the 1 from list B, push 3. Pop 2 from list C, push 6. And so on. The heap never holds more than three nodes.

## The trick

At any moment there are only `k` candidates for "next smallest": the current front of each list. A min-heap of those `k` fronts gives you the smallest in log k time, and replacing it with its successor costs log k too.

One Python detail matters. The heap compares tuples, and when two values tie it moves on to the next field. A list node cannot be compared with another list node, so that tie would raise an error. Put the list's index in the middle of the tuple as a tie-breaker: `(value, index, node)`.

## The steps

1. Push the head of every non-empty list into a heap as `(value, list index, node)`.
2. Make a dummy node. Keep a `tail` pointer on the output.
3. While the heap is not empty: pop the smallest, attach its node to `tail`, advance `tail`.
4. If that node has a `next`, push the `next` with the same list index.
5. Return `dummy.next`.

```python
import heapq

class ListNode:
    def __init__(self, val=0, next=None):
        self.val, self.next = val, next

def merge_k_lists(lists):
    heap = []
    for i, node in enumerate(lists):
        if node:
            heap.append((node.val, i, node))
    heapq.heapify(heap)

    dummy = tail = ListNode()
    while heap:
        val, i, node = heapq.heappop(heap)
        tail.next = node
        tail = node
        if node.next:
            heapq.heappush(heap, (node.next.val, i, node.next))
    return dummy.next
```

Time O(N log k), where N is the total number of nodes. Space O(k) for the heap. The output reuses the input nodes.

There is a second good answer with no heap. Merge the lists in pairs, then merge the results in pairs, until one is left. Each round halves the number of lists and touches every node once, so it is also O(N log k).

```python
def merge_two(a, b):
    dummy = tail = ListNode()
    while a and b:
        if a.val <= b.val:
            tail.next, a = a, a.next
        else:
            tail.next, b = b, b.next
        tail = tail.next
    tail.next = a or b
    return dummy.next

def merge_k_lists_pairwise(lists):
    lists = [node for node in lists if node]
    while len(lists) > 1:
        merged = []
        for i in range(0, len(lists), 2):
            second = lists[i + 1] if i + 1 < len(lists) else None
            merged.append(merge_two(lists[i], second))
        lists = merged
    return lists[0] if lists else None
```

The answer to avoid is merging list 1 with list 2, then the result with list 3, and so on. The growing result is walked again on every merge, which costs O(N times k).

## The template

The k-way merge shape:

```python
import heapq

heap = [(KEY(src.first), i, src) for i, src in enumerate(SOURCES) if src.has_items]
heapq.heapify(heap)
while heap:
    key, i, src = heapq.heappop(heap)
    EMIT(src.current)                     # the globally smallest item
    if src.advance():                     # that source has another item
        heapq.heappush(heap, (KEY(src.current), i, src))
```

The parts in capitals change: what the sources are, what key orders them, and what you do with each item as it comes out. Kth Smallest Element in a Sorted Matrix treats each row as a source and stops after k pops. Find K Pairs with Smallest Sums starts with a few candidates and pushes neighbours. Smallest Range Covering Elements from K Lists keeps one item per list in the heap and tracks the largest alongside.

The idea to hold on to: when each source is sorted, you never need more than one item per source in memory.

## In GPU infrastructure

This is how I build a single timeline for an incident. Each host writes its own log in time order. So does each switch and each management controller. To see what happened across a rack, I merge those streams by timestamp with exactly this heap, one line per source in memory, no matter how large the files are. It is also the merge step of an external sort. When a day of telemetry does not fit in memory, you sort it in chunks, write each chunk to disk, and k-way merge the chunks. Storage engines built on sorted files do the same thing every time they compact.

## What I am listening for

- Whether you know [Merge Two Sorted Lists](/teach/coding/merge-two-sorted-lists/) cold. This question is built on it.
- The tuple tie-break. Without the index, two equal values make Python compare nodes and the code crashes on the second test case.
- Empty input and empty lists inside the input. `[]` and `[None, None]` both return `None`.
- Whether you can explain why sequential merging is O(N times k) and pairwise is O(N log k).
- The dummy node. Building the head by hand with an `if` is where the pointer bugs come from.

{{< remember >}}
- **Only the k fronts can be next.** Keep them in a min-heap.
- **Pop one, push its successor.** The heap never exceeds k.
- **`(value, index, node)`.** The index breaks ties so nodes are never compared.
- **O(N log k) time, O(k) space.** Pairwise merging matches it without a heap.
- **Do not merge one after another.** That is O(N times k).
{{< /remember >}}

## Go deeper

- The problem statement: [Merge k Sorted Lists on LeetCode](https://leetcode.com/problems/merge-k-sorted-lists/).
- [K-way merge algorithm on Wikipedia](https://en.wikipedia.org/wiki/K-way_merge_algorithm), including its use in external sorting.
- The Python [heapq documentation](https://docs.python.org/3/library/heapq.html). See `heapq.merge`, which does this for any sorted iterables.

**With AI on the table.** The assistant will write the heap version and usually remembers the tie-break. I ask you to make it work on k log files of a hundred gigabytes each, lazily, without loading any of them. If you reach for a generator per file and say that only k lines are in memory at once, you have shown me you understand why the heap is the right structure and not just that it passes.
