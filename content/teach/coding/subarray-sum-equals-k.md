---
title: "Subarray Sum Equals K"
date: 2026-09-03T09:00:00-07:00
difficulty: "Medium. Easy to brute force, and the linear answer needs one idea you must have seen"
tags: ["Coding", "Prefix Sum", "Hash Map", "Arrays"]
summary: "Count the contiguous runs in a list that add up to exactly k. Keep a running total, and at each step ask how many earlier running totals were exactly k smaller. A hash map of totals seen so far answers that in constant time."
mermaid: true
draft: false
---

## The question

You are given a list of integers, which may include negatives and zeros, and a number `k`. Count how many contiguous subarrays have a sum of exactly `k`.

## Explain it to a ten-year-old

The mileage counter in a car. It only shows the total since the car was new. To know how far you drove between the shop and school, you take the reading at school and subtract the reading at the shop.

Now the game: find every stretch of the trip that was exactly 3 miles long. Write down the reading at every stop. At each new stop, look at the reading, take 3 away, and ask "did I write that number down earlier, and how many times?" Each time you did, there is one stretch of exactly 3 miles ending right here.

Why "how many times"? Because this car can reverse. Negative numbers pull the reading back down, so the same reading can turn up more than once.

```mermaid
flowchart LR
  a["read next number"] --> b["add it to the running total"]
  b --> c["need = total minus k"]
  c --> d["count += times need<br/>was seen before"]
  d --> e["record this total<br/>in the map"]
  e --> a
  style d fill:#fed7aa,stroke:#ea580c
```

Worked example: `nums = [1, 2, 3, -3, 4]`, `k = 3`. The map starts as `{0: 1}`.

| number | total | need (total - 3) | seen before | count | map after |
|---|---|---|---|---|---|
| 1 | 1 | -2 | 0 | 0 | 0:1, 1:1 |
| 2 | 3 | 0 | 1 | 1 | 0:1, 1:1, 3:1 |
| 3 | 6 | 3 | 1 | 2 | 0:1, 1:1, 3:1, 6:1 |
| -3 | 3 | 0 | 1 | 3 | 0:1, 1:1, 3:2, 6:1 |
| 4 | 7 | 4 | 0 | 3 | 0:1, 1:1, 3:2, 6:1, 7:1 |

The answer is 3: `[1, 2]`, `[3]` and `[1, 2, 3, -3]`.

## The trick

The sum of any subarray is the difference of two running totals. If the total after index `i` is `T`, and the total just before index `j` was `T - k`, then the items from `j` to `i` add up to `k`. So instead of looking for subarrays, look for **pairs of running totals that differ by k**. That is [Two Sum](/teach/coding/two-sum/) on the running totals: a hash map of what you have seen, one lookup per step.

Two details carry the whole solution:

- **Seed the map with `{0: 1}`.** A total of zero has been seen once, before any item. Without it you miss every subarray that starts at index 0.
- **Look up before you record.** If you record the current total first and `k` is 0, you count the empty subarray.

A sliding window does not work here. A window relies on "adding an item makes the sum bigger, removing one makes it smaller". Negatives break that.

## The steps

1. `seen = {0: 1}`, `total = 0`, `count = 0`.
2. For each number, add it to `total`.
3. Add `seen[total - k]` to `count`, if it is there.
4. Add one to `seen[total]`.
5. Return `count`.

```python
def subarray_sum(nums, k):
    seen = {0: 1}                              # running total -> how many times it has occurred
    total = 0
    count = 0
    for x in nums:
        total += x
        count += seen.get(total - k, 0)        # look up first
        seen[total] = seen.get(total, 0) + 1   # then record
    return count
```

Time O(n). Space O(n) for the map. The brute force, every start with every end, is O(n²) time and O(1) space. Say it first, then improve it.

## The template

Running total plus a map of what you have seen. Three pieces change.

```python
seen = {START: BASE}                           # {0: 1} to count, {0: -1} to remember an index
total = 0
for i, x in enumerate(INPUT):
    total = UPDATE(total, x)                   # add, or add then take the remainder mod k
    if WANTED(total) in seen:                  # total - k, or the same remainder
        USE(seen[WANTED(total)], i)            # add to a count, or measure a length
    RECORD(seen, total, i)                     # count it, or keep the earliest index only
```

Wearing this shape: Subarray Sums Divisible by K (store remainders), Continuous Subarray Sum (remainders, and keep the earliest index), Contiguous Array (treat 0 as -1 and look for a total seen before), and the "longest subarray with sum k" variant (store the earliest index of each total, never overwrite it).

## In GPU infrastructure

Most hardware counters are running totals. Corrected memory errors, link retrains, energy used: each is a number that started at zero when the driver loaded and has been adding ever since. Any question about a window of time is a subtraction of two readings, which is this lesson's first idea. The second idea turns up in audits: given a day of samples from a counter, how many windows saw exactly the number of errors that trips an alert rule. One pass over the samples with a map of earlier readings answers it. Checking every window against every other does not finish on a fleet.

## What I am listening for

- Whether you ask if the numbers can be negative. The answer decides between a window and a map, and I want to hear you make that choice on purpose.
- The `{0: 1}` seed, and a reason for it in one sentence.
- Lookup before record. I will ask for `k = 0` on `[1]`. The right answer is 0.
- A count, not a set. With negatives and zeros a total can repeat, and each repeat is a different subarray.
- The follow-ups. Return the indices of one such subarray: store the earliest index for each total. Return all of them: store a list of indices, and say that the output alone can be O(n²). Non-negative numbers only: now a sliding window works in O(1) space.

{{< remember >}}
- **Subarray sum is a difference of two running totals.**
- **Map of totals seen, with counts.** Look for `total - k`.
- **Seed with `{0: 1}`.** Otherwise subarrays from index 0 are missed.
- **Look up, then record.** The order matters when k is 0.
- **Negatives rule out the sliding window.** Ask before you choose.
{{< /remember >}}

## Go deeper

- [Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/) on LeetCode.
- [Subarray Sums Divisible by K](https://leetcode.com/problems/subarray-sums-divisible-by-k/), the same shape with remainders in the map.
- [Prefix sum](https://en.wikipedia.org/wiki/Prefix_sum) on Wikipedia, for the idea on its own and its parallel form.

**With AI on the table.** The assistant knows this solution by heart. I delete the `{0: 1}` and ask you which test now fails, before either of us runs anything. Then I swap the two lines inside the loop and ask again. Both bugs pass most casual tests, which is exactly why I want a person who can see them by reading.
