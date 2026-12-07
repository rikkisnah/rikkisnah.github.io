---
title: "Find Median from Data Stream"
date: 2026-08-11T09:00:00-07:00
difficulty: "Hard on LeetCode, medium once you have seen it. Two heaps facing each other"
tags: ["Coding", "Heap", "Design", "Streams"]
summary: "Numbers arrive one at a time and at any moment someone may ask for the middle value. Keep the smaller half in one heap and the larger half in another, the same size or one apart. The middle is always sitting on top."
mermaid: true
draft: false
---

## The question

Design a class with two methods. `add_num(x)` takes one more number from a stream. `find_median()` returns the median of every number seen so far. With an odd count, the median is the middle value. With an even count, it is the average of the two middle values. Both methods will be called many times, in any order.

## Explain it to a ten-year-old

Children keep arriving at a party and at any moment someone asks, "who is the middle one by height?" Lining everyone up again each time is slow. So split the room in two. The shorter half stands on the left, the taller half on the right. On the left, the tallest of the short ones stands at the front. On the right, the shortest of the tall ones stands at the front. Those two at the front are the middle of the whole party.

When a new child arrives, send them left. Then the front child on the left walks over to the right, so nobody on the left is taller than anybody on the right. If the right side now has more children, its front child walks back. The sides stay the same size, or the left has one extra.

```mermaid
flowchart LR
  n["new number"] --> s["small half<br/>max-heap<br/>largest on top"]
  s -->|"its top moves across"| l["large half<br/>min-heap<br/>smallest on top"]
  l -->|"if large is bigger<br/>its top moves back"| s
  s --> m["median is the top of small<br/>or the average of both tops"]
  l --> m
  style m fill:#fed7aa,stroke:#ea580c
```

Add 5, 2, 8, 1 in that order.

- Add 5. Small `[5]`, large `[]`. Median 5.
- Add 2. Small `[2]`, large `[5]`. Median (2 + 5) / 2 = 3.5.
- Add 8. Small `[2, 5]`, large `[8]`. Median 5.
- Add 1. Small `[1, 2]`, large `[5, 8]`. Median (2 + 5) / 2 = 3.5.

Check the last one: sorted, the numbers are 1, 2, 5, 8, and the middle two are 2 and 5.

## The trick

You never need the whole list in order. You only need the one or two values in the middle. A heap gives you the largest or smallest of a group in constant time and lets you add or remove in logarithmic time. So use two: a max-heap for the lower half, whose top is the largest of the small numbers, and a min-heap for the upper half, whose top is the smallest of the large numbers.

Two rules keep it honest. Every number in the small heap is no bigger than every number in the large heap. And the sizes differ by at most one, with the extra on the small side. The three-move insert, push to small, move small's top to large, move back if large is bigger, enforces both rules without a single comparison written by hand.

Python's `heapq` only provides a min-heap. Store the small half as negated values and negate them again on the way out.

## The steps

1. Keep `small`, a max-heap built from negated numbers, and `large`, a min-heap.
2. To add: push the number onto `small`. Pop `small`'s top and push it onto `large`. If `large` is now longer than `small`, pop `large`'s top and push it onto `small`.
3. To read the median: if `small` is longer, it is the top of `small`. Otherwise it is the average of the two tops.

```python
import heapq

class MedianFinder:
    def __init__(self):
        self.small = []   # max-heap of the lower half, stored negated
        self.large = []   # min-heap of the upper half

    def add_num(self, num):
        heapq.heappush(self.small, -num)
        heapq.heappush(self.large, -heapq.heappop(self.small))
        if len(self.large) > len(self.small):
            heapq.heappush(self.small, -heapq.heappop(self.large))

    def find_median(self):
        if len(self.small) > len(self.large):
            return float(-self.small[0])
        return (-self.small[0] + self.large[0]) / 2
```

`add_num` is O(log n). `find_median` is O(1). Space O(n), because every number is kept. Calling `find_median` before any number has been added raises an `IndexError`. Say so, and ask what the caller would prefer.

## The template

Two heaps that split a stream at a chosen point.

```python
low  = []     # max-heap, negated: everything BELOW the split
high = []     # min-heap:          everything ABOVE the split

def add(x):
    heapq.heappush(low, -x)
    heapq.heappush(high, -heapq.heappop(low))     # ORDER rule
    if SIZE_RULE_BROKEN(low, high):               # the part that changes
        heapq.heappush(low, -heapq.heappop(high))
```

- Median: the size rule is "the halves are equal, or low has one more".
- Any other percentile: keep `low` at a fixed fraction of the total. For the 90th percentile, `low` holds nine tenths of the values and the answer is near its top.
- Sliding window median: values also leave. Heaps cannot remove from the middle, so record departures in a map and throw stale values away lazily when they reach the top. It is fiddly. Know the idea.
- Maximising capital across a fixed number of projects (the problem usually called IPO): two heaps again, one ordered by cost and one by profit, with items moving across as they become affordable.

The follow-ups I would expect are about the data, not the code. If every value is a whole number from 0 to 100, drop the heaps. Keep 101 counters and walk them to the middle: constant time and constant memory. If nearly all values are in that range with a few outside, add two more counters for "below" and "above". If the stream is too big to keep at all, an exact median is no longer possible and you move to an approximation.

## In GPU infrastructure

Median job wait time, median GPU temperature across a cluster, median time for a host to pass burn-in. All of them are streams, and the median is the number I trust, because one stuck job or one failed sensor wrecks an average. On a single host, two heaps over the last few thousand samples is a perfectly good answer. Across a fleet it is not, and I would say so in the interview: nobody stores every sample from every GPU. Real monitoring systems keep histograms with fixed buckets, or a compact sketch, and accept a median that is approximately right in exchange for memory that does not grow. Knowing where the exact method stops is part of the answer.

## What I am listening for

- Whether you start with the simple versions and price them. Sort on every query is n log n per query. Keep a sorted list and insert in place: finding the spot is log n, but shifting the elements is n.
- Whether you can state the two rules, order and balance, before writing the insert.
- Whether the negation is right in every place. One missing minus sign and the heap is quietly upside down.
- Whether the even case returns a float average and the odd case reads from the correct heap.
- Whether you move from "exact" to "approximate" on your own when I make the stream unbounded.

## Where it leads

- [Meeting Rooms](/teach/coding/meeting-rooms/). A single heap doing a simpler job.
- [Sliding Window Maximum](/teach/coding/sliding-window-maximum/). The other "answer a question about a moving stream" problem.
- [Sliding Window Median](https://leetcode.com/problems/sliding-window-median/). This lesson plus removal. Hard for a reason.

{{< remember >}}
- **Two heaps, tops facing each other.** Max-heap for the small half, min-heap for the large half.
- **Push, move across, move back if needed.** Three steps keep order and balance.
- **The median is on top.** One top, or the average of two.
- **Bounded values need no heap.** Counters are faster and smaller.
{{< /remember >}}

## Go deeper

- [Find Median from Data Stream on LeetCode](https://leetcode.com/problems/find-median-from-data-stream/). The problem page, with the two bounded-range follow-ups in the description.
- [Python `heapq` documentation](https://docs.python.org/3/library/heapq.html). The min-heap you are building on, and why index 0 is always the smallest.
- [Heap on Wikipedia](https://en.wikipedia.org/wiki/Heap_%28data_structure%29). How push and pop stay logarithmic.

**With AI on the table.** The tool will write the two heaps. I am interested in what you do when I change the facts. All values between 0 and 100. A window of the last thousand values only. A billion values a day. Each one should change your design, and only the first can be done by editing the code you have. Deciding which requirement breaks which structure is the part no tool does for you.
