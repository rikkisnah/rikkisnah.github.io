---
title: "Kth Largest Element in an Array"
date: 2026-08-17T09:00:00-07:00
difficulty: "Medium. The first heap question most people meet"
tags: ["Coding", "Heap", "Top K", "Quickselect"]
summary: "Find the kth largest number in an unsorted list without sorting all of it. Keep a small min-heap of the k biggest values seen so far, and the answer sits on top. Then know quickselect as the faster average-case cousin."
mermaid: true
draft: false
---

## The question

You are given an unsorted list of numbers and a number `k`. Return the kth largest value. That is the value that would sit at position `k` if you sorted the list from biggest to smallest. Duplicates count as separate positions. Try to do better than sorting the whole list.

## Explain it to a ten-year-old

A talent show has a podium with only `k` steps. Children walk past one at a time, each holding a score. The podium always holds the best `k` scores so far. When a new child arrives, you only compare them with the weakest child on the podium. If the newcomer is better, the weakest steps down and the newcomer steps up. If not, the newcomer walks on. At the end, the weakest child still on the podium is the kth best in the whole show.

```mermaid
flowchart TB
  a["start with 3, 2<br/>podium 2, 3"] --> b["see 1<br/>not above 2, skip"]
  b --> c["see 5<br/>2 leaves, podium 3, 5"]
  c --> d["see 6<br/>3 leaves, podium 5, 6"]
  d --> e["see 4<br/>not above 5, skip"]
  e --> f["weakest on podium is 5<br/>that is the answer"]
  style f fill:#fed7aa,stroke:#ea580c
```

That is the list `[3, 2, 1, 5, 6, 4]` with `k = 2`. Sorted from the top it reads 6, 5, 4, 3, 2, 1, so the second largest is 5.

## The trick

To find the kth **largest**, keep a **min**-heap. That sounds backwards and it is the whole point. The heap holds the `k` largest values seen so far, and a min-heap puts the smallest of those on top. The smallest of the top `k` is exactly the kth largest. It is also the only one you ever need to compare a newcomer against.

The heap never grows past `k`, so each step costs log k, not log n.

## The steps

1. Put the first `k` numbers in a list and heapify it. Now `heap[0]` is the smallest of them.
2. For every remaining number `x`: if `x` is bigger than `heap[0]`, replace the top with `x`. Otherwise ignore it.
3. Return `heap[0]`.

```python
import heapq

def find_kth_largest(nums, k):
    heap = nums[:k]
    heapq.heapify(heap)
    for x in nums[k:]:
        if x > heap[0]:
            heapq.heapreplace(heap, x)
    return heap[0]
```

Time O(n log k). Space O(k).

The follow-up is always "can you do it in linear time?" That is quickselect: pick a pivot, partition the list around it as quicksort does, then keep only the side that contains the position you want.

```python
import random

def find_kth_largest_quickselect(nums, k):
    a = list(nums)
    target = len(a) - k              # index of the answer in ascending order
    lo, hi = 0, len(a) - 1
    while True:
        p = random.randint(lo, hi)
        a[p], a[hi] = a[hi], a[p]    # move the pivot to the end
        store = lo
        for i in range(lo, hi):
            if a[i] < a[hi]:
                a[i], a[store] = a[store], a[i]
                store += 1
        a[store], a[hi] = a[hi], a[store]
        if store == target:
            return a[store]
        if store < target:
            lo = store + 1
        else:
            hi = store - 1
```

Average time O(n), worst case O(n squared). Space O(n) here because I copy the input, O(1) if you are allowed to reorder it. The random pivot protects against sorted input. This simple partition still slows down badly when almost every value is the same, and saying so is worth more than pretending it is always linear.

## The template

The top-k shape, for any "k best of many" question:

```python
import heapq

heap = []                                 # holds at most K items
for item in STREAM:
    key = SCORE(item)                     # what "best" means
    if len(heap) < K:
        heapq.heappush(heap, (key, item))
    elif key > heap[0][0]:                # beats the weakest of the best
        heapq.heapreplace(heap, (key, item))
# heap[0] is the Kth best. The whole heap is the top K, unsorted
```

The parts in capitals change. The stream, the score, and `K`. For the k **smallest**, negate the score. Top K Frequent Elements scores by count. K Closest Points to Origin scores by negative distance. Kth Largest Element in a Stream is this exact loop with the heap kept alive between calls.

The thing to understand, not memorise: the heap is the opposite kind to the answer you want, because you need fast access to the member you would throw out next.

## In GPU infrastructure

"Show me the ten hottest GPUs in the fleet right now" is this problem. Temperature samples arrive as a stream from many thousands of devices, and sorting all of them every few seconds is wasted work. A heap of ten does it in one pass with almost no memory. I use the same shape for the hosts with the most corrected memory errors this week and the jobs that have waited longest in the queue. The stream never ends, which is why the heap version matters more to me than quickselect. Quickselect needs the whole list in hand.

## What I am listening for

- Do you say "sort and index" first. Good, it is correct and O(n log n). Then tell me what you are beating.
- Min-heap or max-heap. People who pick a max-heap of everything get O(n + k log n), which is fine, but they often cannot say why the min-heap of size `k` uses less memory.
- Off-by-one on `k`. The kth largest is index `len - k` in ascending order, not `len - k - 1`.
- Whether you know quickselect's worst case, and that a random pivot only makes it unlikely, not impossible.
- Whether you ask if `k` is always valid. `k = 0` or `k > len(nums)` should be a question, not a crash.

## Where it leads

- [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/). Count first, then the same heap.
- [Kth Largest Element in a Stream](https://leetcode.com/problems/kth-largest-element-in-a-stream/). The heap lives across calls.
- [Merge k Sorted Lists](/teach/coding/merge-k-sorted-lists/). A heap of size `k` again, this time holding the front of each list.
- [Sliding Window Maximum](/teach/coding/sliding-window-maximum/). When the "best" must also expire, a heap stops being the right tool.

{{< remember >}}
- **Kth largest, min-heap of size k.** The top of the heap is the answer.
- **Compare only with the weakest.** Bigger replaces it, smaller is ignored.
- **O(n log k) time, O(k) space.** Works on a stream.
- **Quickselect is O(n) on average.** Worst case is quadratic. Say both.
{{< /remember >}}

## Go deeper

- The problem statement: [Kth Largest Element in an Array on LeetCode](https://leetcode.com/problems/kth-largest-element-in-an-array/).
- The Python [heapq documentation](https://docs.python.org/3/library/heapq.html), including `heapreplace` and `nlargest`.
- [Quickselect on Wikipedia](https://en.wikipedia.org/wiki/Quickselect) for the partition idea and the median-of-medians variant that guarantees linear time.

**With AI on the table.** The assistant will write `heapq.nlargest(k, nums)[-1]` and it will pass. I ask what that call does inside and what it costs. Then I change the input to an endless stream and ask which line has to go. If you can turn the one-liner into the loop above and explain why the heap is a min-heap, you understood it.
