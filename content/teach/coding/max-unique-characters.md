---
title: "Maximum Unique Characters From a Word List"
date: 2026-09-23T09:00:00-07:00
difficulty: "Medium to hard. Backtracking, then bitmasks, then pruning for 20,000 words"
tags: ["Coding", "Practical", "Backtracking", "Bitmask", "Pruning"]
summary: "Pick words from a list so that no letter is used twice, and use as many letters as you can. A helper has a bug, the first solution is plain backtracking, the second turns each word into a 26-bit number, and the last must handle twenty thousand words in two seconds. Each stage is the previous one with one idea added."
mermaid: true
draft: false
---

## The question

Given a list of lowercase words, choose some of them, each at most once, so that no letter appears twice across the chosen words. Make the total number of letters as large as possible and return that number. A word that repeats a letter inside itself can never be chosen.

`["un", "iq", "ue"]` gives 4: "un" and "iq". `["cha", "r", "act", "ers"]` gives 6: "cha" and "ers". The list can hold tens of thousands of words. The answer can never be more than 26.

You are given helpers (`to_mask`, `has_unique_letters`, `popcount`, a random word maker), stubs and tests. The stages: fix a helper, solve it for a dozen words, solve it for hundreds, return the chosen words and not only the count, then make it fast for 20,000 words.

## Explain it to a ten-year-old

You have a box of alphabet stickers, one of each letter. Each word on the list is a little card that uses up some stickers. You want to stick down as many letters as you can, and you cannot use a sticker twice. "un" uses u and n. "ue" wants u again, so you cannot have both.

To check quickly whether two cards clash, give every card a row of 26 light switches, one per letter, on for the letters it uses. Two cards clash if any switch is on in both rows. A computer checks all 26 at once.

```mermaid
flowchart TB
  w["words"] --> v{"letter repeated<br/>inside the word?"}
  v -- yes --> drop["drop it"]
  v -- no --> m["26-bit mask<br/>one bit per letter"]
  m --> d["dedupe masks<br/>biggest first"]
  d --> s["search: take or skip<br/>clash test is used AND mask"]
  s --> p["prune when letters still<br/>available cannot beat best"]
  style p fill:#fed7aa,stroke:#ea580c
```

"un" is bits for u and n. "iq" is bits for i and q. AND them: zero, no clash, together 4 letters. "ue" AND "un" is the u bit, not zero, clash.

## The trick

A word is a set of letters, and a set of at most 26 things is one integer. `used & mask == 0` means disjoint. `used | mask` is the union. The number of letters is the number of one bits. Words with the same letters in a different order have the same mask and are interchangeable, so 20,000 words usually collapse to far fewer masks. Then the bound that makes it fast: the answer cannot exceed the number of distinct letters that appear anywhere. If you hit that ceiling, stop. And if the letters you hold plus every letter still on offer cannot beat your best, turn back.

## The steps

**Stage 0. Run the tests, fix the helper.** One provided test fails: a word with a repeated letter is accepted. The helper compares with `<=`. A set is never larger than its word, so that is always true.

```python
def to_mask(word):
    mask = 0
    for ch in word:
        mask |= 1 << (ord(ch) - ord("a"))
    return mask
def has_unique_letters(word):
    return len(set(word)) == len(word)
def popcount(mask):
    return bin(mask).count("1")
```

**Stage 1. Backtracking.** For each usable word, take it if it does not clash, and recurse on the words after it. Fine for about a dozen words. The worst case is O(2^n) for n words. Say that number, then say why it must improve.

```python
def max_unique_small(words):
    usable = [w for w in words if has_unique_letters(w)]
    best = 0
    def go(start, used, count):
        nonlocal best
        best = max(best, count)
        for j in range(start, len(usable)):
            m = to_mask(usable[j])
            if used & m == 0:
                go(j + 1, used | m, count + len(usable[j]))
    go(0, 0, 0)
    return best
```

**Stage 2. Reachable letter sets.** Keep every set of letters you can reach, as a set of masks. Extend it one distinct word mask at a time.

```python
def max_unique(words):
    masks = {to_mask(w) for w in words if has_unique_letters(w)}
    reached = {0}
    for m in masks:
        for cur in list(reached):
            if cur & m == 0:
                reached.add(cur | m)
    return max(popcount(x) for x in reached)
```

Many different choices of words land on the same letter set, and they are merged. The work is the number of distinct masks times the number of reachable sets. Be honest about the limit: reachable sets can approach 2^26, about 67 million, so this is for hundreds of words, not for anything.

**Stage 3. Return the words.** Same loop, but remember how each set was first reached: a parent pointer `(previous set, word added)`. Keep one word per mask. At the end pick the largest set and walk the pointers back to zero. It is the `parent` dict from [Solve a Maze With Keys and Doors](/teach/coding/maze-solver/), on letter sets.

**Stage 4. Twenty thousand words in two seconds.** Back to depth-first search, with four additions: dedupe the masks, try big words first, stop at the ceiling, prune with what is still available.

```python
def max_unique_fast(words):
    masks = sorted({to_mask(w) for w in words if has_unique_letters(w)},
                   key=lambda m: -popcount(m))
    if not masks:
        return 0
    n = len(masks)
    suffix = [0] * (n + 1)                 # suffix[i]: every letter in masks[i:]
    for i in range(n - 1, -1, -1):
        suffix[i] = suffix[i + 1] | masks[i]
    ceiling = popcount(suffix[0])          # no answer can use more letters than exist
    best = 0
    def go(start, used, count):
        nonlocal best
        if count > best:
            best = count
        for j in range(start, n):
            if best == ceiling:
                return
            if count + popcount(suffix[j] & ~used) <= best:
                return                     # even every remaining letter cannot win
            m = masks[j]
            if used & m == 0:
                go(j + 1, used | m, count + popcount(m))
    go(0, 0, 0)
    return best
```

The prune is safe because `suffix[j] & ~used` is every letter any later word could still add. If that many letters would not beat the best, nothing reached from here can. And `suffix[j]` only shrinks as `j` grows, so once the test fails at `j` it fails for every later `j`, which is why it returns and does not merely skip. The worst case is still exponential. On random words the ceiling is reached quickly and the search stops. An input built to defeat the bound needs another idea, so say that.

**Testing.** The tests should carry a brute-force checker that is independent of your code: try every subset with `itertools.combinations` on small random lists, fixed seed, and compare all four functions with it. Stage 1 is your own reference for stages 2 to 4.

**The 60 minutes.** Five to read and run the tests. Five on the helper. Five to say the mask idea and get agreement. Ten for stage 1, ten for stage 2, ten for stage 3, ten for stage 4, five to close. While typing stage 4, say each of the four additions as you add it and what it buys.

## The template

```python
items = sorted(DEDUPE(ITEMS), key=BIGGEST_FIRST)
bound_after = SUFFIX_OF(items)                 # the most the rest could still add
best = 0
def go(i, STATE, value):
    nonlocal best
    best = max(best, value)
    for j in range(i, len(items)):
        if value + OPTIMISTIC(bound_after[j], STATE) <= best:
            return                             # PRUNE: cannot beat best from here
        if COMPATIBLE(STATE, items[j]):
            go(j + 1, COMBINE(STATE, items[j]), value + GAIN(items[j]))
```

This is branch and bound. Knapsack, picking non-overlapping meetings for the most hours, and choosing tests that cover the most code wear it. The take-or-skip skeleton without the bound is [Subsets](/teach/coding/subsets/).

## In GPU infrastructure

Masks are how hardware describes itself. Which of the eight GPUs on a host are free is an eight-bit number. Which CPU cores a process may use is an affinity mask. "Can these two jobs share this host" is `a & b == 0`. Packing jobs with different GPU needs onto a host so that none overlap and the most GPUs are used is this problem with 8 bits, not 26, small enough to solve exactly every time.

## What I am listening for

- Whether you drop words with a repeated letter before anything else. Their mask looks valid and their length lies.
- Whether you see that equal masks are interchangeable. Deduping is the cheapest speed-up on the list.
- Whether you can argue the prune is safe, not only that the tests pass.
- Whether you state the worst case of the reachable-sets version before I ask.

{{< remember >}}
- **A word is a 26-bit mask.** AND is clash, OR is union, popcount is size.
- **Drop self-repeating words first.** Then dedupe masks.
- **Biggest first, then prune.** Suffix union of letters, minus what is used, must beat the best.
- **Keep a brute-force checker.** Small random inputs, fixed seed.
{{< /remember >}}

## Go deeper

- The classic small version: [Maximum Length of a Concatenated String with Unique Characters](https://leetcode.com/problems/maximum-length-of-a-concatenated-string-with-unique-characters/) on LeetCode.
- [Branch and bound](https://en.wikipedia.org/wiki/Branch_and_bound) on Wikipedia, the general method behind stage 4.
- [Bitwise operations on integers](https://docs.python.org/3/library/stdtypes.html#bitwise-operations-on-integer-types) in the Python docs.

**With AI on the table.** Ask the assistant for the fast version cold and you usually get stage 1 with a cache on it. The mask and the suffix bound have to come from you. What I hand to the tool is the brute-force test and the random word generator. What I keep is the argument for why the prune cannot throw away the best answer. If you cannot make that argument, you are shipping a guess.
