---
title: "Koko Eating Bananas"
date: 2026-08-14T09:00:00-07:00
difficulty: "Medium. Binary search with nothing sorted to search, until you see what to search over"
tags: ["Coding", "Binary Search", "Arrays"]
summary: "Find the slowest eating speed that still finishes every pile of bananas in time. The piles are not sorted and it does not matter. The thing you search is the list of possible answers, because once a speed is fast enough, every faster speed is too."
mermaid: true
draft: false
---

## The question

Koko has several piles of bananas and `h` hours before the guards return. Each hour she picks one pile and eats up to `k` bananas from it. If the pile has fewer than `k` left, she finishes it and waits for the next hour. Return the smallest whole number `k` that lets her finish every pile within `h` hours. There are never more piles than hours.

## Explain it to a ten-year-old

Koko wants to eat slowly, but not so slowly that she gets caught. You could try speed 1, then 2, then 3, and stop at the first one that works. That is fine for small piles and hopeless when a pile has a billion bananas.

Here is the thing to notice. If speed 4 is fast enough, then 5, 6 and every faster speed is fast enough too. If speed 3 is too slow, so is 2 and so is 1. So the speeds line up as a row of "too slow, too slow, too slow, fine, fine, fine", with one place where it flips. Finding the flip in a row like that is the guessing game: pick the middle, ask "is this fast enough?", and throw away half.

Piles `[3, 6, 7, 11]`, 8 hours. At speed 4 the piles take 1, 2, 2 and 3 hours. That is 8. Fine. At speed 3 they take 1, 2, 3 and 4 hours. That is 10. Too slow.

```mermaid
flowchart TB
  a["lo 1, hi 11<br/>try 6: 6 hours, fine"] --> b["lo 1, hi 6<br/>try 3: 10 hours, too slow"]
  b --> c["lo 4, hi 6<br/>try 5: 8 hours, fine"]
  c --> d["lo 4, hi 5<br/>try 4: 8 hours, fine"]
  d --> e["lo 4, hi 4<br/>answer 4"]
  style e fill:#fed7aa,stroke:#ea580c
```

Four guesses, not eleven.

## The trick

Binary search does not need a sorted array. It needs a question whose answer goes from no to yes exactly once as the candidate grows. Here the candidates are speeds, from 1 up to the largest pile, and the question is "can she finish in `h` hours at this speed?" Answering it for one speed is easy: add up the hours each pile takes, rounding up.

The upper limit is the largest pile, because at that speed every pile takes one hour, and going faster cannot help. The lower limit is 1.

So there are two parts. A feasibility check that costs one pass over the piles. And a binary search for the smallest candidate that passes it.

## The steps

1. Write `hours_needed(speed)`: the sum over piles of the pile divided by the speed, rounded up.
2. Set `lo = 1` and `hi = max(piles)`.
3. While `lo < hi`:
   - `mid = (lo + hi) // 2`.
   - If `hours_needed(mid) <= h`, then `mid` works and might be the answer. Set `hi = mid`.
   - Otherwise `mid` is too slow. Set `lo = mid + 1`.
4. Return `lo`.

```python
def min_eating_speed(piles, h):
    def hours_needed(speed):
        return sum((pile + speed - 1) // speed for pile in piles)

    lo, hi = 1, max(piles)
    while lo < hi:
        mid = (lo + hi) // 2
        if hours_needed(mid) <= h:
            hi = mid
        else:
            lo = mid + 1
    return lo
```

`(pile + speed - 1) // speed` is rounding up using whole numbers only. `math.ceil(pile / speed)` also works for ordinary sizes, but it goes through floating point, which can round wrongly once the numbers are very large. The integer form is never wrong.

Time O(n log m), where n is the number of piles and m is the largest pile: about log m guesses, each costing one pass. Space O(1).

## The template

Binary search on the answer, looking for the smallest value that works.

```python
def feasible(x):
    return CHECK(x)                  # must go False, False, True, True as x grows

lo, hi = SMALLEST_POSSIBLE, LARGEST_NEEDED
while lo < hi:
    mid = (lo + hi) // 2
    if feasible(mid):
        hi = mid                     # mid works, keep it in play
    else:
        lo = mid + 1                 # mid fails, discard it
return lo
```

The loop is always the same. The problem is the check and the two bounds.

- Smallest ship capacity to deliver all packages within D days: the check loads packages in order and counts days. Bounds are the heaviest package and the total weight.
- Split an array into k parts so that the largest part's sum is as small as possible: the same check, counting parts.
- Smallest divisor so that the rounded-up quotients add to at most a threshold: nearly this exact lesson.
- Fewest days to make m bouquets: the check counts runs of flowers that have bloomed.
- Looking for the largest value that works, where the pattern is yes, yes, no, no: flip it. Use `mid = (lo + hi + 1) // 2`, set `lo = mid` on success and `hi = mid - 1` on failure. The rounded-up midpoint is what stops the loop sticking when two candidates are left.

The way to spot these in the wild: the question asks for "the minimum something such that" or "the maximum something such that", checking one candidate is easy, and bigger candidates are always at least as feasible.

## In GPU infrastructure

This is how I size anything against a deadline. A few thousand hosts need a firmware update inside a maintenance window. How many can be flashed in parallel? More is faster but riskier, so I want the smallest number that finishes in time. I cannot solve that with a formula, because hosts come in batches by rack and each batch has a fixed overhead. But I can simulate "at parallelism p, how long does it take", and more parallelism never makes it slower. So I binary search p. The same goes for the smallest number of burn-in stations that clears a delivery in a week, or the smallest repair rate that keeps a backlog from growing. Write the check, then search.

## What I am listening for

- Whether you see that the search is over speeds, not over the piles. Sorting the piles is a sign you have not.
- Whether you can say why it is monotonic. "A faster speed never needs more hours" is the sentence.
- Whether the bounds are right. `lo = 0` divides by zero. `hi = sum(piles)` works but is wasteful, and `hi = max(piles)` is the tight one.
- Whether the loop ends. `while lo < hi` with `hi = mid` and `lo = mid + 1` always shrinks. Mixing `lo <= hi` with `hi = mid` loops for ever.
- Whether the rounding up is correct. Plain `//` rounds down and gives a speed that is too slow.

## Where it leads

- [Binary Search](/teach/coding/binary-search/). The classic version on a sorted array, and the boundary rules in detail.
- [Capacity to Ship Packages Within D Days](https://leetcode.com/problems/capacity-to-ship-packages-within-d-days/). The same template with a slightly harder check.
- [Split Array Largest Sum](https://leetcode.com/problems/split-array-largest-sum/). The hard one in this family.

{{< remember >}}
- **Search the answers, not the input.** Speeds from 1 to the largest pile.
- **It works because the check flips once.** Too slow, too slow, fine, fine.
- **`hi = mid` when it works, `lo = mid + 1` when it fails.** Loop while `lo < hi`.
- **Round up with integers.** `(pile + speed - 1) // speed`.
{{< /remember >}}

## Go deeper

- [Koko Eating Bananas on LeetCode](https://leetcode.com/problems/koko-eating-bananas/). The problem page.
- [Binary search on Wikipedia](https://en.wikipedia.org/wiki/Binary_search). Including the variations that find a boundary and not an exact value.
- [Binary Search](/teach/coding/binary-search/). The lesson on this site to read first.

**With AI on the table.** The tool recognises this one and writes it correctly. So I take the story away. I describe a deadline, a set of jobs and a knob, in the language of my day job, and see whether you recognise the same shape without the bananas. Then I ask what property the check must have for the search to be valid, and for an example where it does not hold. Recognising when the template does not apply is worth more than applying it.
