---
title: "Search in Rotated Sorted Array"
date: 2026-09-01T09:00:00-07:00
difficulty: "Medium. Binary search with one extra question at every step"
tags: ["Coding", "Binary Search", "Arrays"]
summary: "A sorted list was cut somewhere and the two pieces were swapped. Find a target in O(log n). The trick is that whichever way you cut it in half, one half is still perfectly sorted, and a sorted half can tell you whether the target is inside it."
mermaid: true
draft: false
---

## The question

A list of distinct integers was sorted in ascending order, then rotated: some number of items were moved from the front to the back. For example `[0, 1, 2, 4, 5, 6, 7]` became `[4, 5, 6, 7, 0, 1, 2]`. Given the rotated list and a target, return the index of the target, or -1 if it is not there. It must run in O(log n).

## Explain it to a ten-year-old

A book with numbered pages. The spine broke, and someone put the back chunk of pages in front of the first chunk. The pages inside each chunk are still in order.

You want page 0. Open the book in the middle. Look at the first page of the left part and the page you opened at. If the numbers go up from one to the other, the left part is a clean run with no break in it. A clean run is easy: you know its smallest and its largest page, so you know at once whether your page is in there. If it is, search there. If it is not, your page must be in the other part. Either way you throw half the book away.

```mermaid
flowchart TB
  a["look at the middle"] --> b{"is it the target"}
  b -- yes --> z["return the index"]
  b -- no --> c{"is the left half sorted<br/>first item not bigger than middle"}
  c -- yes --> d{"target inside left range"}
  c -- no --> e{"target inside right range"}
  d -- yes --> l["keep the left half"]
  d -- no --> r["keep the right half"]
  e -- yes --> r
  e -- no --> l
  style z fill:#fed7aa,stroke:#ea580c
```

Worked example: `[4, 5, 6, 7, 0, 1, 2]`, target 0.

- `lo = 0`, `hi = 6`, `mid = 3`, value 7. Left half runs 4 to 7, sorted. Is 0 between 4 and 7? No. Go right: `lo = 4`.
- `lo = 4`, `hi = 6`, `mid = 5`, value 1. Left half runs 0 to 1, sorted. Is 0 in it? Yes. Go left: `hi = 4`.
- `lo = 4`, `hi = 4`, `mid = 4`, value 0. Found, index 4.

## The trick

There is only one break in the list. Cut the list anywhere and the break can be in at most one of the two halves. So **at least one half is always sorted**, and you can tell which with one comparison: if `a[lo] <= a[mid]`, the left half is sorted. Otherwise the right half is.

A sorted half is trustworthy. Its ends are its minimum and maximum, so a range check tells you for certain whether the target is inside. If it is, go there. If it is not, go to the other half, even though that half is messy. You never need to find the break.

## The steps

1. `lo = 0`, `hi = len(a) - 1`.
2. While `lo <= hi`, take `mid`. If `a[mid]` is the target, return `mid`.
3. If `a[lo] <= a[mid]`, the left half is sorted. If `a[lo] <= target < a[mid]`, set `hi = mid - 1`. Otherwise `lo = mid + 1`.
4. Otherwise the right half is sorted. If `a[mid] < target <= a[hi]`, set `lo = mid + 1`. Otherwise `hi = mid - 1`.
5. Loop ended: return -1.

```python
def search(a, target):
    lo, hi = 0, len(a) - 1
    while lo <= hi:
        mid = (lo + hi) // 2
        if a[mid] == target:
            return mid
        if a[lo] <= a[mid]:                    # left half is sorted
            if a[lo] <= target < a[mid]:
                hi = mid - 1
            else:
                lo = mid + 1
        else:                                  # right half is sorted
            if a[mid] < target <= a[hi]:
                lo = mid + 1
            else:
                hi = mid - 1
    return -1
```

Time O(log n). Space O(1).

The `<=` in `a[lo] <= a[mid]` matters. When the window is two items wide, `lo` and `mid` are the same index, and the left "half" is one item. One item is sorted. With a strict `<` the code takes the wrong branch and misses targets.

## The template

Binary search on something that is not plainly sorted. The loop is the same as ever. What changes is the question you ask at `mid` to decide which side is safe to throw away.

```python
lo, hi = 0, len(a) - 1
while lo <= hi:
    mid = (lo + hi) // 2
    if FOUND(a[mid]):
        return mid
    if TARGET_IS_LEFT(lo, mid, hi):            # the only line that carries the idea
        hi = mid - 1
    else:
        lo = mid + 1
return NOT_FOUND
```

The same shape, with a different question at `mid`: Find Minimum in Rotated Sorted Array (compare `a[mid]` with `a[hi]`), Find Peak Element (compare `a[mid]` with its right neighbour), and Search a 2D Matrix (treat the grid as one long sorted list). The plain version is in [Binary Search](/teach/coding/binary-search/).

## In GPU infrastructure

A ring buffer is a rotated sorted array. A host agent that keeps the last few thousand timestamped samples in a fixed-size circular buffer has its oldest entry somewhere in the middle and its newest just before it. "Find the sample nearest to 03:12" on that buffer is this problem, and I would rather do it in a dozen comparisons than copy and sort the buffer on a machine that is already struggling. The same reasoning applies to a rotated log file set, where the newest file wraps back round to the lowest number.

## What I am listening for

- Whether you say "one half is always sorted" before you write code. That sentence is the whole solution.
- The boundaries. `a[lo] <= target < a[mid]` on the left, `a[mid] < target <= a[hi]` on the right. Get one of the four signs wrong and it fails on a two-item list.
- Whether you test on the small cases: one item, two items, not rotated at all, target missing.
- The follow-up: duplicates are allowed. Now `a[lo] == a[mid] == a[hi]` tells you nothing, so you can only step `lo` and `hi` inwards by one, and the worst case becomes O(n). I want you to say that the guarantee is lost, and why.
- The other follow-up: find how far it was rotated. That is the index of the minimum, a binary search of its own.

{{< remember >}}
- **One half is always sorted.** Check `a[lo] <= a[mid]` to find which.
- **Ask the sorted half.** A range check on it is certain.
- **Four comparison signs.** Trace a two-item list before you say done.
- **Duplicates break the guarantee.** Worst case goes to O(n).
{{< /remember >}}

## Go deeper

- [Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/) on LeetCode.
- [Find Minimum in Rotated Sorted Array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/), the companion problem that finds the break itself.
- [Search in Rotated Sorted Array II](https://leetcode.com/problems/search-in-rotated-sorted-array-ii/), the duplicates follow-up.
- [Binary search](https://en.wikipedia.org/wiki/Binary_search) on Wikipedia, including the history of how often it is implemented wrongly.

**With AI on the table.** The assistant produces this loop from memory and usually gets it right. I ask you to change one `<=` to `<` and tell me, without running it, which input now fails. If you can find the two-item case in your head, you understand the code. If you need to run it, we run it together and you explain what you see.
