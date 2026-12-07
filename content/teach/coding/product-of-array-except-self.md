---
title: "Product of Array Except Self"
date: 2026-08-27T09:00:00-07:00
difficulty: "Medium. Simple once you stop reaching for division"
tags: ["Coding", "Arrays", "Prefix Sum"]
summary: "For every position in a list, return the product of all the other numbers, without dividing. Everything except me is everything to my left times everything to my right. Two passes, one from each end, build both."
mermaid: true
draft: false
---

## The question

You are given a list of numbers. Return a list of the same length where each entry is the product of every number in the input **except** the one at that position. Do it in linear time and do not use division.

## Explain it to a ten-year-old

Children stand in a line, each holding a number. Every child wants to know: "What do you get if you multiply everyone's number except mine?"

Send a messenger down the line from the left. The messenger carries a running product. At each child, the messenger first whispers "everyone to your left multiplies to this", and only then multiplies in that child's number and moves on. Then send a second messenger from the right doing the same thing. Now every child has two numbers, left and right. Multiply them together. That is everyone except you.

```mermaid
flowchart TB
  a["input<br/>1, 2, 3, 4"] --> b["product of everything to the left<br/>1, 1, 2, 6"]
  a --> c["product of everything to the right<br/>24, 12, 4, 1"]
  b --> d["multiply position by position"]
  c --> d
  d --> e["answer<br/>24, 12, 8, 6"]
  style e fill:#fed7aa,stroke:#ea580c
```

Check one. For the 3 at position 2, everything to the left is 1 times 2, which is 2. Everything to the right is 4. Two times four is 8, and 1 times 2 times 4 is indeed 8.

## The trick

"Everything except me" splits cleanly into "everything before me" and "everything after me". Each of those is a running product, and a running product costs one pass.

The first and last positions need no special case if you say that the product of nothing is 1. Nothing is to the left of position 0, so its left product is 1.

You do not need two extra lists. Write the left products straight into the output. Then walk back from the right with a single variable holding the running right product, and multiply it in.

## The steps

1. `out = [1] * n`.
2. Left pass: for `i` from 1 to `n - 1`, `out[i] = out[i - 1] * nums[i - 1]`. Now `out[i]` holds the product of everything to the left of `i`.
3. Right pass: `right = 1`. For `i` from `n - 1` down to 0: `out[i] *= right`, then `right *= nums[i]`.
4. Return `out`.

```python
def product_except_self(nums):
    n = len(nums)
    out = [1] * n
    for i in range(1, n):
        out[i] = out[i - 1] * nums[i - 1]
    right = 1
    for i in range(n - 1, -1, -1):
        out[i] *= right
        right *= nums[i]
    return out
```

Time O(n). Space O(1) beyond the output list.

The order inside the right pass matters. Use `right` first, then update it. Swap those two lines and every entry includes its own number.

Zeros need no special handling. With `[1, 2, 0, 4]` the answer is `[0, 0, 8, 0]`: every position except the zero's own has a zero among "the others". With two zeros, every answer is zero. The code above gets both right without knowing zeros exist.

That is also why the division shortcut is a trap. "Multiply everything, then divide by each number" fails the moment there is a zero. You can rescue it by counting zeros, and it is worth being able to say how:

```python
def product_except_self_division(nums):
    zeros = nums.count(0)
    if zeros > 1:
        return [0] * len(nums)
    total = 1
    for x in nums:
        if x != 0:
            total *= x
    if zeros == 1:
        return [total if x == 0 else 0 for x in nums]
    return [total // x for x in nums]
```

It works for integers. It is more code, has three cases, and does not survive the follow-up below.

## The template

The prefix and suffix shape:

```python
n = len(items)
out = [IDENTITY] * n                      # 1 for product, 0 for sum, -infinity for max
for i in range(1, n):                     # left to right: everything BEFORE i
    out[i] = COMBINE(out[i - 1], items[i - 1])
right = IDENTITY
for i in range(n - 1, -1, -1):            # right to left: everything AFTER i
    out[i] = COMBINE(out[i], right)
    right = COMBINE(right, items[i])
```

The parts in capitals change: the operation and its identity, the value that changes nothing. Swap in addition and zero and you have "sum of all others". Swap in `max` and negative infinity and you have "largest of all others". Trapping Rain Water uses a prefix maximum and a suffix maximum at every position. Range Sum Query keeps the prefix list and subtracts two entries. Subarray Sum Equals K puts prefix sums in a hash map.

The reason this shape matters more than division: it works for operations that cannot be undone. You can subtract a number back out of a sum. You cannot take a number back out of a maximum.

## In GPU infrastructure

The question "what does the group look like without this one member" comes up constantly in capacity work. If I drain this rack, what is the highest inlet temperature among the racks that remain? If this one job is excluded, what is the peak power of everything else on the feed? Those are maximums, so there is no inverse and no division trick. A prefix pass and a suffix pass answer it for every member at once. The product form is real too. If each of several independent links is up with some probability, the chance that all the **others** are up, for each link in turn, is this problem exactly, and a single link with probability zero is the zero case.

## What I am listening for

- Whether you reach for division and then find the zero yourself. Finding it before I point at it is a strong signal.
- Brute force stated first: for each position, multiply all the others. O(n squared).
- The identity. Starting the running product at 0 gives a list of zeros.
- The order of the two lines in the right pass.
- Whether you count the output list as extra space. It is conventional not to, but say which convention you are using.

## Where it leads

- [Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/). Prefix maximum and suffix maximum. Hard, and this lesson is the warm-up.
- [Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/). Prefix sums meet the hash map from [Two Sum](/teach/coding/two-sum/).
- [Maximum Subarray](/teach/coding/maximum-subarray/). Another single pass that carries a running value.
- [Best Time to Buy and Sell Stock](/teach/coding/best-time-to-buy-and-sell-stock/). A running minimum from the left is a prefix too.

{{< remember >}}
- **Except me is left of me times right of me.**
- **Two passes.** Left products into the output, then a running right product.
- **The product of nothing is 1.** That handles both ends.
- **Use `right`, then update it.** The order matters.
- **No division.** Zeros break it, and maximums have no inverse.
{{< /remember >}}

## Go deeper

- The problem statement: [Product of Array Except Self on LeetCode](https://leetcode.com/problems/product-of-array-except-self/).
- [Prefix sum on Wikipedia](https://en.wikipedia.org/wiki/Prefix_sum), which covers the general idea for any associative operation and how it runs in parallel.

**With AI on the table.** The assistant writes the two-pass version without trouble. I change one word: "product" becomes "maximum". If you see that only the operation and its identity change, you learnt the shape. If you start again from a blank page, or ask the tool to, you learnt one answer. Then I ask about overflow in a language with fixed-width integers, which Python hides from you.
