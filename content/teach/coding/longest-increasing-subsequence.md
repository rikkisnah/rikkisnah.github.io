---
title: "Longest Increasing Subsequence"
date: 2026-08-18T09:00:00-07:00
difficulty: "Medium. Easy to state, two very different solutions"
tags: ["Coding", "Dynamic Programming", "Binary Search"]
summary: "Find the length of the longest run of numbers that keeps going up, where you may skip numbers but not reorder them. The first answer is a table that asks every earlier number for help. The better answer keeps one small sorted list and uses binary search."
mermaid: true
draft: false
---

## The question

You are given a list of numbers. A subsequence is what is left after you delete some of them without changing the order of the rest. Return the length of the longest subsequence in which every number is strictly bigger than the one before it.

## Explain it to a ten-year-old

Children stand in a queue. You want to pick as many as you can for a photo so that, left to right, each one is taller than the last. You may skip children. You may not move them.

Here is a clever way to keep track. You keep a row of chairs. Chair 1 holds the shortest child who could end a photo of one. Chair 2 holds the shortest child who could end a photo of two. And so on. A shorter child at the end is always better, because it leaves more room for someone taller to come next. Each new child either sits on a new chair at the end, or takes the seat of the first child who is at least as tall as them.

```mermaid
flowchart TB
  a["see 10, 9, 2<br/>chairs 2"] --> b["see 5<br/>chairs 2, 5"]
  b --> c["see 3<br/>3 takes the seat of 5<br/>chairs 2, 3"]
  c --> d["see 7<br/>chairs 2, 3, 7"]
  d --> e["see 101<br/>chairs 2, 3, 7, 101"]
  e --> f["see 18<br/>18 takes the seat of 101<br/>chairs 2, 3, 7, 18"]
  f --> g["four chairs<br/>answer 4"]
  style g fill:#fed7aa,stroke:#ea580c
```

That is the list `[10, 9, 2, 5, 3, 7, 101, 18]`. One longest increasing subsequence is 2, 3, 7, 18. The answer is 4.

## The trick

There are two, and you should give them in order.

**The table.** Let `best[i]` be the length of the longest increasing subsequence that **ends** at position `i`. To fill it, look at every earlier position `j` with a smaller value and take the best of those plus one. The word "ends" is what makes it work. It pins down the last element, so you know what the next one must beat.

**The chairs.** Keep a list `tails` where `tails[k]` is the smallest value that can end an increasing subsequence of length `k + 1`. This list is always sorted, so you can binary search it. For each new number, find the first tail that is greater than or equal to it and overwrite that tail. If there is none, append. The length of `tails` is the answer.

## The steps

The table:

1. `best = [1] * n`. Every number alone is a subsequence of length one.
2. For each `i`, for each `j < i`: if `nums[j] < nums[i]`, then `best[i] = max(best[i], best[j] + 1)`.
3. Return the largest value in `best`.

```python
def length_of_lis_table(nums):
    if not nums:
        return 0
    best = [1] * len(nums)
    for i in range(len(nums)):
        for j in range(i):
            if nums[j] < nums[i]:
                best[i] = max(best[i], best[j] + 1)
    return max(best)
```

Time O(n squared). Space O(n).

The chairs:

1. `tails = []`.
2. For each `x`: `i = bisect_left(tails, x)`.
3. If `i` is past the end, append `x`. Otherwise `tails[i] = x`.
4. Return `len(tails)`.

```python
from bisect import bisect_left

def length_of_lis(nums):
    tails = []
    for x in nums:
        i = bisect_left(tails, x)
        if i == len(tails):
            tails.append(x)
        else:
            tails[i] = x
    return len(tails)
```

Time O(n log n). Space O(n).

One warning. `tails` is not the subsequence. For `[2, 5, 1]` it ends as `[1, 5]`, and 1 does not come before 5 in the input. Only its length is true. To return the actual subsequence, use the table and store, for each `i`, which `j` gave it its best value, then walk those links backwards.

## The template

The "best answer ending here" shape:

```python
best = [BASE] * n                         # best[i]: answer for a chain ENDING at i
for i in range(n):
    for j in range(i):
        if CAN_FOLLOW(items[j], items[i]):        # may i come after j
            best[i] = max(best[i], best[j] + GAIN(i))
answer = max(best)                        # the chain can end anywhere
```

The parts in capitals change. For this problem the base is 1, the rule is "strictly smaller", and the gain is 1. Longest String Chain changes the rule to "one letter added". Russian Doll Envelopes sorts by width first and then runs this on heights. Number of Longest Increasing Subsequence carries a count next to each length.

Two details decide whether you got it right. The answer is `max(best)`, not `best[-1]`, because the longest chain need not end at the last element. And strict versus non-strict changes one call: `bisect_left` for strictly increasing, `bisect_right` if equal neighbours are allowed.

## In GPU infrastructure

I will be honest: I rarely run this exact algorithm at work. The idea inside it is everywhere. "Keep the smallest possible ending for each length" is greedy bookkeeping, the same instinct as keeping the least loaded host for each job size so later jobs have more room. The closest direct use I have seen is trend spotting in noisy counters. Given weekly snapshots of corrected error counts for one device, the longest increasing subsequence tells you how long the underlying upward creep is, even when individual samples dip. A contiguous check would break on every dip.

## What I am listening for

- Subsequence versus subarray. If you start writing a sliding window, you have misread the question.
- What `best[i]` means. "Ending at i" must be in your sentence. Without it the recurrence does not hold.
- Returning `best[-1]`. Wrong for `[1, 2, 3, 0]`.
- Whether you claim `tails` is the answer sequence. It is not, and I will ask.
- `bisect_left` versus `bisect_right`, and whether you can say what each does to `[2, 2, 2]`.

## Where it leads

- [House Robber](/teach/coding/house-robber/) and [Climbing Stairs](/teach/coding/climbing-stairs/). The same "answer ending here" thinking with a shorter look-back.
- [Binary Search](/teach/coding/binary-search/). The chairs solution is a binary search for the first value at or above a target.
- [Russian Doll Envelopes](https://leetcode.com/problems/russian-doll-envelopes/). Sort, then this problem. Hard.
- [Longest Common Subsequence](https://leetcode.com/problems/longest-common-subsequence/). Two sequences, a two-dimensional table.

{{< remember >}}
- **`best[i]` ends at `i`.** Pinning the last element is what makes the table work.
- **Answer is the max of the table.** Not the last cell.
- **`tails[k]` is the smallest ending of length `k + 1`.** Sorted, so binary search it.
- **`tails` gives the length only.** It is not a real subsequence.
{{< /remember >}}

## Go deeper

- The problem statement: [Longest Increasing Subsequence on LeetCode](https://leetcode.com/problems/longest-increasing-subsequence/).
- [Longest increasing subsequence on Wikipedia](https://en.wikipedia.org/wiki/Longest_increasing_subsequence), with the proof that the binary search method is correct.
- [Patience sorting on Wikipedia](https://en.wikipedia.org/wiki/Patience_sorting). The card game that the chairs trick comes from.

**With AI on the table.** The assistant will give you the `bisect` version in ten lines. I ask you to print the subsequence, not just its length, and watch whether you notice that `tails` cannot do it. Then I ask for non-decreasing instead of strictly increasing. One function name changes, and you should know which one and why.
