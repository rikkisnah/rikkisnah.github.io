---
title: "3Sum"
date: 2026-08-03T09:00:00-07:00
difficulty: "Medium. Two Sum's sorted cousin with one more loop, and the duplicates are the real question"
tags: ["Coding", "Arrays", "Two Pointers", "Sorting"]
summary: "Find every set of three numbers that adds up to zero, with no repeated sets. Sort the list, pin one number, and run two pointers on the rest. The algorithm takes five minutes. Skipping duplicates correctly takes the other fifteen."
mermaid: true
draft: false
---

## The question

You are given a list of whole numbers. Return every group of three numbers that adds up to zero. Each group must use three different positions in the list, and the answer must not contain the same group twice, even if the list has repeated values.

## Explain it to a ten-year-old

You have a line of children holding number cards, some negative and some positive. You want every team of three whose cards cancel out to zero. Trying every possible team takes forever. So first, line the children up from smallest card to biggest. Now pick one child and ask them to step forward. The job that is left is easier: find two children in the rest of the line whose cards add up to the opposite of the first card. Put one finger on the left end of the rest and one on the right end. Too small, move the left finger. Too big, move the right finger. When you have tried everything for that first child, the next child steps forward.

```mermaid
flowchart TB
  a["Sort the list<br/>-4, -1, -1, 0, 1, 2"] --> b["Pin one number i<br/>skip it if it equals the one before"]
  b --> c["lo just after i, hi at the end"]
  c --> d{"sum of the three"}
  d -->|"below zero"| e["lo moves right"]
  d -->|"above zero"| f["hi moves left"]
  d -->|"zero"| g["Record the triple<br/>move both, skip repeats of lo"]
  e --> d
  f --> d
  g --> d
  style g fill:#fed7aa,stroke:#ea580c
```

Take `[-1, 0, 1, 2, -1, -4]`. Sorted, it is `[-4, -1, -1, 0, 1, 2]`.

- Pin `-4`. The two biggest numbers left are 1 and 2, which make 3, not 4. No triple.
- Pin the first `-1`. `lo` is on the second `-1`, `hi` is on `2`. Sum is 0. Record `[-1, -1, 2]`. Move both. Now `lo` is on `0` and `hi` is on `1`. Sum is 0. Record `[-1, 0, 1]`.
- The next number is `-1` again. It would find the same triples, so skip it.
- Pin `0`. The rest is `1, 2`. Sum is 3. Too big, and the pointers meet.

Answer: `[[-1, -1, 2], [-1, 0, 1]]`.

## The trick

Sorting does two jobs at once. It makes the two-pointer walk legal, because moving `lo` right can only raise the sum and moving `hi` left can only lower it. And it puts equal values next to each other, so "have I already used this value in this slot" becomes "is it the same as its left neighbour". That turns duplicate removal from a set of tuples into two one-line checks.

The duplicate rule is the part to say out loud: a value may be pinned once, and after a hit, `lo` must move past every copy of the value it just used. You do not need the same loop for `hi`. Once `lo` lands on a bigger value, an unchanged `hi` value gives a sum above zero and `hi` moves on its own.

## The steps

1. Sort the numbers.
2. For each index `i` from the left:
   - If `nums[i]` is positive, stop. Three positive numbers cannot make zero.
   - If `nums[i]` equals `nums[i - 1]`, skip it.
   - Set `lo = i + 1` and `hi = n - 1`.
   - While `lo < hi`, compare the sum with zero. Below: `lo += 1`. Above: `hi -= 1`. Equal: record, move both, then move `lo` past repeats.
3. Return the list of triples.

```python
def three_sum(nums):
    nums = sorted(nums)
    out = []
    n = len(nums)
    for i in range(n - 2):
        if nums[i] > 0:
            break
        if i > 0 and nums[i] == nums[i - 1]:
            continue
        lo, hi = i + 1, n - 1
        while lo < hi:
            s = nums[i] + nums[lo] + nums[hi]
            if s < 0:
                lo += 1
            elif s > 0:
                hi -= 1
            else:
                out.append([nums[i], nums[lo], nums[hi]])
                lo += 1
                hi -= 1
                while lo < hi and nums[lo] == nums[lo - 1]:
                    lo += 1
    return out
```

Time O(n²): the sort is n log n, then one linear two-pointer walk for each pinned number. Extra space O(1) beyond the output and whatever the sort uses.

## The template

Pin one, then solve the smaller problem on the rest.

```python
a.sort()
for i in range(len(a)):
    if i > 0 and a[i] == a[i - 1]:      # DEDUPE the pinned slot
        continue
    lo, hi = i + 1, len(a) - 1
    while lo < hi:
        s = a[i] + a[lo] + a[hi]        # MEASURE
        if s < TARGET:
            lo += 1
        elif s > TARGET:
            hi -= 1
        else:
            ON_HIT                      # record, count, or track the closest
            # then move both and DEDUPE lo
```

What changes is the target, what you do on a hit, and how many numbers you pin. 3Sum Closest keeps the best sum seen and never needs the dedupe. 3Sum Smaller counts `hi - lo` triples in one go when the sum is below the target. 4Sum pins two numbers with two nested loops and runs the same walk inside, which is O(n³). The general k-sum is recursion that pins one number per level until two are left.

## In GPU infrastructure

I will be honest: I have never needed three numbers that add to zero at work. What I do use is the habit underneath it. Sort first, then sweep with pointers, and deal with equal values by comparing neighbours. A placement tool that needs to fill a 24-GPU request from three partly used hosts is this problem with a different target: sort the hosts by free GPUs, pin one, and close in on the other two from both ends. And any report that lists "combinations of hosts" needs the same duplicate discipline, or the on-call engineer sees the same three machines listed six times in six orders.

## What I am listening for

- Whether you start from Two Sum. "Sort, pin one, two pointers on the rest" in one sentence tells me you see the family, not a new problem.
- Whether duplicates are handled by position, not by a set of tuples bolted on at the end. The set works, but I will ask you to remove it.
- Whether the dedupe check is `i > 0 and nums[i] == nums[i - 1]`. Comparing with `nums[i + 1]` instead skips the first copy and loses `[-1, -1, 2]`.
- Whether you move both pointers after a hit. Move only one and you either loop forever or record the triple twice.
- Whether you can say why it is n squared and not n cubed, and that sorting did not cost you anything that matters.

## Where it leads

- [Two Sum](/teach/coding/two-sum/). The two shapes this one is built from.
- [Container With Most Water](/teach/coding/container-with-most-water/). Same pointers, a different reason to move.
- [3Sum Closest](https://leetcode.com/problems/3sum-closest/) and [4Sum](https://leetcode.com/problems/4sum/). The two follow-ups I would expect in the room.

{{< remember >}}
- **Sort, pin one, two pointers on the rest.** That sentence is the whole algorithm.
- **Duplicates are neighbours after sorting.** Skip a pinned value equal to the one before it.
- **After a hit, move both pointers.** Then walk `lo` past its repeats.
- **O(n²) time.** Nobody has found a way to do much better in general.
{{< /remember >}}

## Go deeper

- [3Sum on LeetCode](https://leetcode.com/problems/3sum/). The problem page, with the test cases that catch the duplicate bugs.
- [3SUM on Wikipedia](https://en.wikipedia.org/wiki/3SUM). Why this little problem matters to people who study the limits of algorithms.
- [Two Sum](/teach/coding/two-sum/). Read it first if the pointer walk is not yet automatic.

**With AI on the table.** The tool writes this correctly on the first try, so the code is not the test. I ask you to give me an input where a missing dedupe line returns a wrong answer, and to tell me which line it is before running anything. `[0, 0, 0, 0]` and `[-2, 0, 0, 2, 2]` are the two I keep in my pocket. If you can predict the output with one line deleted, you understand it.
