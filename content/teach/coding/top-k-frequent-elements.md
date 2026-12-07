---
title: "Top K Frequent Elements"
date: 2026-08-31T09:00:00-07:00
difficulty: "Medium. Counting is the easy half, choosing the top k is the interview"
tags: ["Coding", "Hash Map", "Heap", "Bucket Sort"]
summary: "Return the k values that appear most often in a list. Count with a hash map, then pick the winners. Sorting works, a heap of size k is better, and buckets indexed by count do it in one linear pass."
mermaid: true
draft: false
---

## The question

You are given a list of integers and a number `k`. Return the `k` values that appear most often. The order of the answer does not matter, and you may assume the answer is unique.

## Explain it to a ten-year-old

A jar of sweets in different colours. Which two colours are there the most of? First make a tally chart: one mark per sweet, next to its colour. Now you have a count for every colour.

The slow way to finish is to sort the whole chart. The clever way is a row of numbered boxes. Box 1 is for colours you saw once, box 2 for colours you saw twice, and so on. Drop each colour into the box that matches its count. Then walk the boxes from the highest number down and pick up colours until you have two.

```mermaid
flowchart LR
  a["nums<br/>1 1 1 2 2 3"] --> b["count<br/>1 x3, 2 x2, 3 x1"]
  b --> c["bucket 3 holds 1"]
  b --> d["bucket 2 holds 2"]
  b --> e["bucket 1 holds 3"]
  c --> f["walk from the top<br/>take 1, then 2"]
  d --> f
  f --> g["answer 1 and 2"]
  style g fill:#fed7aa,stroke:#ea580c
```

Worked example: `nums = [1, 1, 1, 2, 2, 3]`, `k = 2`. The counts are 1 three times, 2 twice, 3 once. Bucket 3 holds `[1]`, bucket 2 holds `[2]`, bucket 1 holds `[3]`. Walking down from bucket 6, the first two values I meet are 1 and 2. Done.

## The trick

Two phases, and they are separate decisions. **Count**, then **select**.

Counting is always a hash map, one pass. Selecting has three answers and I want you to know all three:

1. **Sort the counts.** O(m log m) for m distinct values. Fine as an opening line.
2. **Heap of size k.** Keep a min-heap of the k best so far. A newcomer that beats the smallest pushes it out. O(m log k), and it works on a stream.
3. **Buckets by count.** A count can never exceed n, the length of the list. So counts are small integers in a known range, and you can use them as array indices. O(n), no comparisons.

The bucket idea is the one people do not find on their own. The signal that it applies is "the key I am sorting by is bounded by the input size".

## The steps

1. Count every value with a hash map.
2. Make `n + 1` empty buckets. Index is the count.
3. Put each value into the bucket for its count.
4. Walk the buckets from high to low, collecting values until you have `k`.

```python
from collections import Counter
import heapq

def top_k_frequent(nums, k):
    counts = Counter(nums)
    buckets = [[] for _ in range(len(nums) + 1)]
    for value, c in counts.items():
        buckets[c].append(value)
    out = []
    for c in range(len(nums), 0, -1):
        for value in buckets[c]:
            out.append(value)
            if len(out) == k:
                return out
    return out

def top_k_frequent_heap(nums, k):
    counts = Counter(nums)
    heap = []                                  # min-heap of (count, value), never more than k items
    for value, c in counts.items():
        heapq.heappush(heap, (c, value))
        if len(heap) > k:
            heapq.heappop(heap)                # drop the least frequent of the k + 1
    return [value for _, value in heap]
```

Buckets: time O(n), space O(n). Heap: time O(n + m log k) for m distinct values, space O(m) for the counts plus O(k) for the heap.

In real Python I would write `Counter(nums).most_common(k)` and move on. In an interview, say that you know it exists, then show what is underneath.

## The template

Count, then select. The capitals change, the two phases do not.

```python
counts = Counter(KEY(x) for x in INPUT)        # KEY: the value, a word, a character, a host name
heap = []
for item, score in counts.items():             # SCORE: the count, or a distance, or a size
    heapq.heappush(heap, (score, item))
    if len(heap) > K:
        heapq.heappop(heap)                    # min-heap keeps the K largest. Negate the score for the K smallest
return [item for _, item in heap]
```

The same shape is Top K Frequent Words (add a tie-break on the word), Sort Characters By Frequency (buckets, then print every bucket), K Closest Points to Origin (score is distance, no counting phase) and Kth Largest Element in an Array (the heap alone).

## In GPU infrastructure

"Which ten hosts logged the most Xid errors in the last hour" is this problem, and I run some version of it most weeks. The count phase is a hash map keyed by host or by error code. The select phase is a small heap, because the stream of events never ends and I cannot sort it. When the key space is too large to count exactly, say every distinct log line across a fleet, the count phase becomes an approximate sketch, and the select phase stays the same heap.

## What I am listening for

- Whether you separate counting from selecting out loud. Candidates who blur the two cannot explain their own complexity.
- Whether you use a min-heap for the k largest. A max-heap of everything is a sort with extra steps.
- Whether you can say why buckets are legal here. The count is bounded by n. Without that sentence the bucket solution looks memorised.
- What you do with ties, and with `k` larger than the number of distinct values. Ask me. Do not guess.
- The follow-up: the input is a stream that never ends. Counts in a map, a heap of size k, and if memory is the limit, an approximate counter such as a count-min sketch.

## Where it leads

- [Two Sum](/teach/coding/two-sum/), the first problem where a hash map buys you a pass.
- [Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/). The heap half on its own.
- [Top K Frequent Words](https://leetcode.com/problems/top-k-frequent-words/). Same shape, with a tie-break that punishes sloppy heap keys.

{{< remember >}}
- **Count, then select.** Two phases, two decisions.
- **Min-heap of size k for the k largest.** O(m log k), and it works on a stream.
- **Counts are bounded by n.** That is why buckets give O(n).
- **Ask about ties.** The problem statement usually hides the answer.
{{< /remember >}}

## Go deeper

- [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/) on LeetCode.
- [heapq](https://docs.python.org/3/library/heapq.html) in the Python standard library, including `nlargest`.
- [Bucket sort](https://en.wikipedia.org/wiki/Bucket_sort) on Wikipedia, for why bounded keys beat comparison sorting.
- [Count-min sketch](https://en.wikipedia.org/wiki/Count%E2%80%93min_sketch) on Wikipedia, for the streaming follow-up.

**With AI on the table.** The assistant writes `Counter(nums).most_common(k)` and it is correct. So I ask what that call costs, and what you would change if the list were an endless stream of events and memory were fixed. The one-liner is where the conversation starts.
