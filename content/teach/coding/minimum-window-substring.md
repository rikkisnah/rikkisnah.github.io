---
title: "Minimum Window Substring"
date: 2026-08-24T09:00:00-07:00
difficulty: "Hard. A sliding window where the bookkeeping is the whole problem"
tags: ["Coding", "Sliding Window", "Hash Map", "Strings"]
summary: "Find the shortest piece of a string that contains every character you were asked for. Stretch the window right until it has everything, then squeeze it from the left until it breaks. One counter tells you in constant time whether the window is still good."
mermaid: true
draft: false
---

## The question

You are given a string `s` and a string `t`. Return the shortest substring of `s` that contains every character of `t`, including repeats: if `t` has two `A`s, the window needs two `A`s. Order does not matter. If no such substring exists, return the empty string.

## Explain it to a ten-year-old

You are walking along a shelf of sweets with a shopping list: one apple chew, one banana chew, one cola bottle. You hold a stretchy frame over the shelf. First you pull the right side of the frame along until everything on the list is inside. Now the frame is good, but probably too wide. So you push the left side in, one sweet at a time, for as long as the list is still covered. The moment something on the list falls out, you stop squeezing and go back to stretching the right side. The narrowest good frame you ever saw is the answer.

```mermaid
flowchart TB
  a["stretch right until<br/>the window has A, B and C"] --> b["first good window<br/>ADOBEC, length 6"]
  b --> c["squeeze left<br/>A falls out, window is bad"]
  c --> d["stretch right to the next A<br/>squeeze left again"]
  d --> e["stretch right to the last C<br/>squeeze down to BANC"]
  e --> f["shortest good window<br/>BANC, length 4"]
  style f fill:#fed7aa,stroke:#ea580c
```

That is `s = "ADOBECODEBANC"` and `t = "ABC"`. The answer is `BANC`.

## The trick

The window logic is the easy half: extend right until valid, shrink left while valid, record the best at every valid state.

The hard half is knowing whether the window is valid without recounting it. Keep a map `need` that says how many more of each required character the window still lacks. A value can go negative, which means the window has spares. Then keep one integer, `missing`: the number of distinct required characters that are still short. The window is valid exactly when `missing` is zero.

`missing` changes only at one edge. It drops when a character's `need` reaches zero on the way down. It rises when a character's `need` goes above zero on the way up. Spares do not touch it.

## The steps

1. Count the characters of `t` into `need`. Set `missing` to the number of distinct characters.
2. Move `hi` across `s`. If `s[hi]` is required, decrement its `need`. If that reached zero, decrement `missing`.
3. While `missing` is zero: record the window if it is the shortest so far. Then remove `s[lo]`: if it is required, increment its `need`, and if that went above zero, increment `missing`. Move `lo` right.
4. Return the best window, or the empty string.

```python
from collections import Counter

def min_window(s, t):
    if not s or not t:
        return ""
    need = Counter(t)                 # how many more of each character we still lack
    missing = len(need)               # distinct characters still short
    best_len, best_lo = float("inf"), 0
    lo = 0
    for hi, ch in enumerate(s):
        if ch in need:
            need[ch] -= 1
            if need[ch] == 0:
                missing -= 1
        while missing == 0:           # valid: record, then shrink
            if hi - lo + 1 < best_len:
                best_len, best_lo = hi - lo + 1, lo
            left = s[lo]
            if left in need:
                need[left] += 1
                if need[left] > 0:
                    missing += 1
            lo += 1
    return "" if best_len == float("inf") else s[best_lo:best_lo + best_len]
```

Time O(n + m), where n is the length of `s` and m the length of `t`. Each index of `s` enters the window once and leaves at most once. Space O(k), where k is the number of distinct characters in `t`.

Check it on `s = "AABC"`, `t = "AA"`. `need` starts as `{A: 2}` and `missing` is 1. The first `A` takes `need` to 1, still short. The second takes it to 0 and `missing` to 0. The window `AA` is recorded. Removing the left `A` lifts `need` to 1 and `missing` to 1. Nothing later beats length 2. Answer `AA`.

A common easier variant gives you a **set** of characters, each needed once. The same code handles it unchanged. Pass the set's characters as `t`.

## The template

The variable-size window, "shortest valid stretch" flavour:

```python
lo = 0
best = None
state = EMPTY
for hi, item in enumerate(items):
    ADD(state, item)                      # the right edge always moves
    while VALID(state):                   # shrink WHILE valid, not until valid
        best = SHORTER(best, (lo, hi))    # record inside the loop
        REMOVE(state, items[lo])
        lo += 1
```

Compare it with the "longest" flavour in [Longest Substring Without Repeating Characters](/teach/coding/longest-substring-without-repeating/). There you shrink while the window is **invalid** and record outside the loop. Here you shrink while it is **valid** and record inside. Mixing those two up is the most common way to get a window problem wrong.

Minimum Size Subarray Sum wears this shape with a running total as the state. Permutation in String and Find All Anagrams in a String use the same `need` and `missing` bookkeeping with a window of fixed length.

## In GPU infrastructure

When a node fails in a way I have seen before, the failure has a signature: a particular set of events that all appear close together. Say a link flap, a GPU error code and a thermal warning. Given the node's event log, the shortest window that contains all of them tells me how tightly they cluster. If the three fit inside two seconds, they are probably one fault. If the shortest window is six hours, they are probably unrelated and I should stop treating them as a pattern. That is this problem with event types in place of characters and timestamps in place of indices.

## What I am listening for

- That you talk before you type. Restate, give the brute force in one sentence (every pair of ends, check each, far too slow), name the window, state what makes it valid.
- How you check validity. Comparing two whole maps on every step works but costs k each time. The `missing` counter is what makes each step constant.
- Repeats in `t`. If your code treats `t` as a set when it is not, `"AABC"` with `"AA"` returns `A`.
- Where you record the best. It must be inside the shrink loop, before the left edge moves.
- Whether you track indices and slice once at the end. Slicing on every improvement turns a linear solution quadratic.

## Where it leads

- [Sliding Window, Fixed Length](/teach/coding/sliding-window-fixed-length/) and [Sliding Window Maximum](/teach/coding/sliding-window-maximum/). The rest of the window family on this site.
- Return every shortest window, not just the first. Collect on ties.
- The input is a stream you cannot index. Keep the window's items in a queue so you can drop from the left without going back to the source.

{{< remember >}}
- **Stretch right until valid. Squeeze left while valid.**
- **`need` counts what is still lacking.** Negative means spare.
- **`missing` is the number of characters still short.** Valid when it is zero.
- **Record inside the shrink loop.** Before the left edge moves.
- **Each index enters once and leaves once.** Linear time.
{{< /remember >}}

## Go deeper

- The problem statement: [Minimum Window Substring on LeetCode](https://leetcode.com/problems/minimum-window-substring/).
- A gentler warm-up with the same shrink-while-valid loop: [Minimum Size Subarray Sum on LeetCode](https://leetcode.com/problems/minimum-size-subarray-sum/).
- The Python [Counter documentation](https://docs.python.org/3/library/collections.html#collections.Counter).

**With AI on the table.** The assistant gets this right more often than candidates do, which changes what I ask. I have you explain why `missing` only changes when `need` crosses zero, and then I make `t` a million characters long and ask whether anything in the code gets slower per step. If you can defend the invariant without running the code, the tool was an aid. If you cannot, it was a crutch.
