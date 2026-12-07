---
title: "Maximum Subarray"
date: 2026-08-22T09:00:00-07:00
difficulty: "Medium. Four lines, once you see the one decision"
tags: ["Coding", "Arrays", "Dynamic Programming", "Kadane"]
summary: "Find the contiguous stretch of a list with the largest sum. Walk once, and at every number make one choice: carry on with the running total, or start again from here. This is Kadane's algorithm, and it is the smallest useful piece of dynamic programming there is."
mermaid: true
draft: false
---

## The question

You are given a list of numbers, some negative. Find the contiguous subarray with the largest sum and return that sum. The subarray must contain at least one number.

## Explain it to a ten-year-old

You are walking along a path picking up bags. Some bags have coins in them. Some have bills you must pay. You carry a purse. At each bag you ask one question: "Is my purse in debt?" If it is, throw the purse away and start a fresh one with this bag. An empty start is always better than starting in debt. If it is not, add the bag to the purse. All along the way, remember the most money the purse ever held.

```mermaid
flowchart LR
  a["-2<br/>purse -2"] --> b["1<br/>fresh start<br/>purse 1"]
  b --> c["-3<br/>purse -2"]
  c --> d["4<br/>fresh start<br/>purse 4"]
  d --> e["-1<br/>purse 3"]
  e --> f["2<br/>purse 5"]
  f --> g["1<br/>purse 6"]
  g --> h["-5<br/>purse 1"]
  h --> i["4<br/>purse 5"]
  style g fill:#fed7aa,stroke:#ea580c
```

That is the list `[-2, 1, -3, 4, -1, 2, 1, -5, 4]`. The purse peaks at 6, for the stretch `4, -1, 2, 1`. Notice the purse kept the -1. A small loss is worth carrying if the total is still positive.

## The trick

Do not think about where the best subarray starts and ends. Think about where it **ends**, one position at a time.

The best subarray ending at position `i` is one of two things. It is the best subarray ending at `i - 1` with `nums[i]` added on. Or it is `nums[i]` alone. You take whichever is bigger. The first is only worse when the running total before `i` is negative.

The overall answer is the best of those "ending here" values.

## The steps

1. `cur = best = nums[0]`.
2. For each later number `x`: `cur = max(x, cur + x)`.
3. `best = max(best, cur)`.
4. Return `best`.

```python
def max_subarray(nums):
    cur = best = nums[0]
    for x in nums[1:]:
        cur = max(x, cur + x)
        best = max(best, cur)
    return best
```

Time O(n). Space O(1), if you loop by index and skip the slice.

Start both variables at `nums[0]`, not at zero. With zero, the list `[-3, -1, -2]` returns 0, which is the sum of an empty subarray, and the question does not allow one. The right answer is -1.

The usual follow-up is to return where the subarray is, not only its sum. Track the start of the current run, and copy it when the best improves:

```python
def max_subarray_with_range(nums):
    cur = best = nums[0]
    start = best_lo = best_hi = 0
    for i in range(1, len(nums)):
        if cur < 0:
            cur, start = nums[i], i       # fresh start here
        else:
            cur += nums[i]
        if cur > best:
            best, best_lo, best_hi = cur, start, i
    return best, best_lo, best_hi
```

On the example this returns `(6, 3, 6)`.

## The template

The "extend or restart" shape:

```python
cur = best = FIRST                        # the answer for the first element alone
for x in REST:
    cur = max(START_FRESH(x), EXTEND(cur, x))     # the one decision
    best = BETTER(best, cur)                      # the answer can end anywhere
```

The parts in capitals change. For sums, extending means adding. Maximum Product Subarray extends by multiplying and has to carry both the largest and the smallest running product, because a negative number swaps them. Maximum Sum Circular Subarray runs this twice, once for the maximum and once for the minimum. [Best Time to Buy and Sell Stock](/teach/coding/best-time-to-buy-and-sell-stock/) is this problem on the day-to-day price changes. [House Robber](/teach/coding/house-robber/) has the same two-variable feel with a different choice at each step.

This is dynamic programming with the table thrown away. The full table would be `ending_here[i]`. Each entry needs only the one before it, so a single variable is enough.

## In GPU infrastructure

Take a host's power draw each minute and subtract its budget. You get a list of numbers, positive when it is over and negative when it is under. The maximum subarray of that list is the worst sustained overshoot: the stretch of time where the host ran furthest over budget in total, allowing for brief dips. A simple threshold alert misses that, because it resets on every dip. I use the same shape on error-rate deviation from baseline to find when an incident really began and ended, as opposed to when the first alert happened to fire.

## What I am listening for

- Brute force first. Every start and end pair is O(n squared) with a running sum. Then tell me what repeats.
- Initialising to zero. Ask me about all-negative input, or handle it. Do not let it surprise you.
- Whether you can state what `cur` means. "Best sum of a subarray ending exactly here." Without that sentence, the code is a memory.
- Subarray versus subsequence. If skipping were allowed, you would just add up the positives.
- Empty input. The code above raises an error. That is a reasonable choice if you say it out loud.

## Where it leads

- [Maximum Product Subarray](https://leetcode.com/problems/maximum-product-subarray/). Track both maximum and minimum.
- [Maximum Sum Circular Subarray](https://leetcode.com/problems/maximum-sum-circular-subarray/). Total minus the minimum subarray.
- The divide and conquer solution. Split in half, and the answer is in the left, in the right, or crossing the middle. O(n log n), slower, but it is the version that runs in parallel across chunks.
- [Sliding Window, Fixed Length](/teach/coding/sliding-window-fixed-length/). When the length is fixed, there is no decision to make and a window is enough.

{{< remember >}}
- **One decision per element.** Extend the run, or start again here.
- **Restart when the running total is negative.** Debt never helps.
- **`cur` is the best sum ending here.** `best` is the best `cur` ever seen.
- **Start from `nums[0]`, not zero.** All-negative input is the trap.
{{< /remember >}}

## Go deeper

- The problem statement: [Maximum Subarray on LeetCode](https://leetcode.com/problems/maximum-subarray/).
- [Maximum subarray problem on Wikipedia](https://en.wikipedia.org/wiki/Maximum_subarray_problem), with the history of Kadane's algorithm and the proof.

**With AI on the table.** The assistant will write Kadane from memory. I ask it for the start and end indices, and I watch whether you check the result on a list where two stretches tie. Then I ask for the answer over a file too large for one machine. The four-line loop does not split across chunks, and noticing that is the difference between using the tool and understanding the problem.
