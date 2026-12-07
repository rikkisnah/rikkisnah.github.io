---
title: "Trapping Rain Water"
date: 2026-09-09T09:00:00-07:00
difficulty: "Hard by label. One sentence about a single column makes it easy"
tags: ["Coding", "Two Pointers", "Arrays", "Prefix Max"]
summary: "Bars of different heights stand in a row and it rains. How much water stays? Think about one column at a time: the water above it reaches the lower of the tallest wall to its left and the tallest wall to its right. Then make that cheap to compute."
mermaid: true
draft: false
---

## The question

You are given a list of non-negative integers. Each is the height of a bar of width 1, standing side by side. After rain, how many units of water are held between the bars?

## Explain it to a ten-year-old

A row of towers made of building blocks, and you pour water over the lot. Water runs off the two ends. In the middle, it pools in the dips.

Pick one column and ask how deep the water is right there. Look left and find the tallest tower. Look right and find the tallest tower. The water can only rise as high as the shorter of those two, because any higher and it spills over that side. Take away the height of the blocks already in your column, and what is left is water.

```mermaid
flowchart TB
  a["pick one column"] --> b["tallest wall to the left"]
  a --> c["tallest wall to the right"]
  b --> d["water level is<br/>the lower of the two"]
  c --> d
  d --> e["water here is<br/>level minus own height"]
  e --> f["add up every column"]
  style d fill:#fed7aa,stroke:#ea580c
```

Worked example: heights `[3, 0, 2, 0, 4]`. The tallest on the left is 3 and the tallest on the right is 4 for every middle column, so the level is 3.

| column | height | level | water |
|---|---|---|---|
| 0 | 3 | 3 | 0 |
| 1 | 0 | 3 | 3 |
| 2 | 2 | 3 | 1 |
| 3 | 0 | 3 | 3 |
| 4 | 4 | 4 | 0 |

Total 7.

## The trick

Stop thinking about puddles. Puddles have shapes, and shapes are hard. **Think about one column.** The rule for one column is a single line:

```
water[i] = min(tallest at or left of i, tallest at or right of i) - height[i]
```

Everything after that is about getting the two "tallest" values cheaply.

- **Brute force.** Scan left and right from every column. O(n²).
- **Two arrays.** Compute the running maximum from the left once, and from the right once. Then one pass to add up. O(n) time, O(n) space. This is a fine answer.
- **Two pointers.** One pointer at each end, each carrying the tallest bar it has passed. Always advance the pointer standing on the shorter bar. O(n) time, O(1) space.

Why the two-pointer version is safe: when `height[lo] < height[hi]`, there is a bar on the right, at `hi`, taller than the one at `lo`. And every bar the left pointer has already passed was also shorter than some bar still to its right, or the left pointer would not have moved past it. So the right side is guaranteed to be at least as tall as `lo_max`, which means `lo_max` alone sets the level at `lo`. The mirror argument holds on the other side.

## The steps

1. `lo = 0`, `hi = len(height) - 1`. `lo_max = hi_max = 0`.
2. While `lo < hi`: if `height[lo] < height[hi]`, work on the left. Update `lo_max`, add `lo_max - height[lo]`, move `lo` right.
3. Otherwise work on the right. Update `hi_max`, add `hi_max - height[hi]`, move `hi` left.
4. Return the total.

```python
def trap(height):
    lo, hi = 0, len(height) - 1
    lo_max = hi_max = water = 0
    while lo < hi:
        if height[lo] < height[hi]:
            lo_max = max(lo_max, height[lo])
            water += lo_max - height[lo]       # the right side is known to be at least lo_max
            lo += 1
        else:
            hi_max = max(hi_max, height[hi])
            water += hi_max - height[hi]
            hi -= 1
    return water

def trap_two_arrays(height):
    n = len(height)
    if n == 0:
        return 0
    left, right = height[:], height[:]
    for i in range(1, n):
        left[i] = max(left[i - 1], height[i])
    for i in range(n - 2, -1, -1):
        right[i] = max(right[i + 1], height[i])
    return sum(min(left[i], right[i]) - height[i] for i in range(n))
```

Two pointers: time O(n), space O(1). Two arrays: time O(n), space O(n). On the classic input `[0, 1, 0, 2, 1, 0, 1, 3, 2, 1, 2, 1]` both return 6.

Updating the maximum before subtracting means the amount added is never negative: a bar that is a new maximum adds zero.

## The template

Two pointers from the ends, moving the side that limits the answer.

```python
lo, hi = 0, len(a) - 1
BEST_LEFT = BEST_RIGHT = START
while lo < hi:
    if a[lo] < a[hi]:                          # the left side is the limit
        BEST_LEFT = UPDATE(BEST_LEFT, a[lo])
        ANSWER = COMBINE(ANSWER, BEST_LEFT, a[lo])
        lo += 1
    else:                                      # the right side is the limit
        BEST_RIGHT = UPDATE(BEST_RIGHT, a[hi])
        ANSWER = COMBINE(ANSWER, BEST_RIGHT, a[hi])
        hi -= 1
```

[Container With Most Water](/teach/coding/container-with-most-water/) is the same walk with no running maximum: the shorter side limits the area, so the shorter side moves. The two-array version is the prefix and suffix idea from Product of Array Except Self. A third solution uses a monotonic stack, the last shape in [Stacks](/teach/coding/stacks/), and fills the water in horizontal layers.

## In GPU infrastructure

Draw power demand for a row of racks against time and you get this picture. The peaks are when large training jobs are running flat out. The dips between them are capacity that is paid for and idle. How much short, interruptible work can I pour into a dip? Up to the lower of the peaks on either side, because above that level I would be raising the peak and breaking the power budget. Summing "lower neighbouring peak minus current draw" across the timeline is the trapped water, and it is the number that tells me how much backfill a scheduler could have run.

## What I am listening for

- The one-column sentence, before any code. Water at a column is the lower of the two tallest walls, minus its own height.
- Whether you offer the two-array version first. It is correct, linear, and easy to get right. Then improve the space.
- Why the pointer on the shorter bar moves. If you cannot argue it, you have memorised it, and I will find out with the next question.
- Edge cases: empty list, one or two bars, a staircase going only up or only down. All zero.
- The follow-up in two dimensions, a grid of heights. Two pointers do not extend. You need a priority queue that works inwards from the border, lowest wall first.

{{< remember >}}
- **One column at a time.** Level is the lower of the tallest wall each side.
- **Two running maximums give O(n).** Arrays first, then pointers.
- **Move the pointer on the shorter bar.** The other side is known to be tall enough.
- **Update the maximum, then subtract.** Never a negative amount.
{{< /remember >}}

## Go deeper

- [Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/) on LeetCode.
- [Container With Most Water](https://leetcode.com/problems/container-with-most-water/), the easier relative. Do it first.
- [Trapping Rain Water II](https://leetcode.com/problems/trapping-rain-water-ii/), the grid version with a heap.

**With AI on the table.** The assistant writes the two-pointer loop from memory, and a small slip, such as starting both pointers at the same end, still looks plausible on the page. I ask you to trace `[3, 0, 2, 0, 4]` by hand through whatever it wrote and tell me the total. Seven, or the code is wrong. Tracing five numbers is the cheapest review there is.
