---
title: "Longest Substring Without Repeating Characters"
date: 2026-08-19T09:00:00-07:00
difficulty: "Medium. The first variable-size sliding window"
tags: ["Coding", "Sliding Window", "Hash Map", "Strings"]
summary: "Find the longest stretch of a string in which no character appears twice. Grow a window to the right, and when a repeat arrives, jump the left edge past the earlier copy. One pass, one small map."
mermaid: true
draft: false
---

## The question

You are given a string. Return the length of the longest substring that contains no repeated character. A substring is a contiguous piece: you may not skip characters.

## Explain it to a ten-year-old

You are threading beads onto a string, and the rule is that no two beads on it may be the same colour. You add beads on the right, one at a time. When the next bead is a colour you already have, you slide beads off the left end until the earlier bead of that colour is gone. Then the new one fits. All the way along, you remember the longest the string ever got.

The quick way to slide is to keep a note of where you last put each colour. Then you do not take beads off one by one. You jump the left end straight to just after the old bead.

```mermaid
flowchart TB
  a["read d at 0<br/>window d, best 1"] --> b["read v at 1<br/>window dv, best 2"]
  b --> c["read d at 2<br/>d was last seen at 0<br/>left jumps to 1"]
  c --> d["window vd<br/>best stays 2"]
  d --> e["read f at 3<br/>window vdf, best 3"]
  style e fill:#fed7aa,stroke:#ea580c
```

That is the string `dvdf`. The answer is 3, for `vdf`. People who throw the whole window away on a repeat get 2 here, which is why I like this example.

## The trick

A window with two edges, `lo` and `hi`. The right edge moves one step every turn. The left edge only ever moves right, and only when it must.

Keep a map from each character to the index where it was last seen. When the character at `hi` was last seen **inside** the current window, move `lo` to one past that index. "Inside the window" is the important part. An old sighting to the left of `lo` is already gone and must not drag `lo` backwards.

## The steps

1. `last = {}`, `lo = 0`, `best = 0`.
2. For each index `hi` and character `ch`:
   - If `ch` is in `last` and `last[ch] >= lo`, set `lo = last[ch] + 1`.
   - Record `last[ch] = hi`.
   - `best = max(best, hi - lo + 1)`.
3. Return `best`.

```python
def length_of_longest_substring(s):
    last = {}
    lo = best = 0
    for hi, ch in enumerate(s):
        if ch in last and last[ch] >= lo:
            lo = last[ch] + 1
        last[ch] = hi
        best = max(best, hi - lo + 1)
    return best
```

Time O(n). Space O(k), where k is the number of distinct characters.

Run it on `abba` to see why the `>= lo` check exists. At the second `b`, `lo` jumps to 2. At the final `a`, the map says `a` was last seen at index 0. That is left of the window. Without the check, `lo` would go back to 1 and the window `bba` would be counted as valid.

To return the substring and not just its length, remember `lo` whenever `best` improves, and slice at the end:

```python
def longest_substring(s):
    last = {}
    lo = best = best_lo = 0
    for hi, ch in enumerate(s):
        if ch in last and last[ch] >= lo:
            lo = last[ch] + 1
        last[ch] = hi
        if hi - lo + 1 > best:
            best, best_lo = hi - lo + 1, lo
    return s[best_lo:best_lo + best]
```

## The template

The variable-size window, "longest valid stretch" flavour:

```python
lo = 0
best = 0
state = EMPTY                             # what you know about the window
for hi, item in enumerate(items):
    ADD(state, item)                      # the right edge always moves
    while not VALID(state):               # shrink only while the rule is broken
        REMOVE(state, items[lo])
        lo += 1
    best = max(best, hi - lo + 1)         # record after the window is valid again
```

The parts in capitals change: what the state is, how an item enters and leaves, and what "valid" means. This problem has a shortcut because the map tells you exactly where to jump, so the `while` becomes a single assignment. Longest Substring with At Most K Distinct Characters uses a count map and the real `while`. Longest Repeating Character Replacement tracks the most common letter in the window. [Minimum Window Substring](/teach/coding/minimum-window-substring/) flips it: shrink while valid and record the shortest.

Why it is linear: each index enters the window once and leaves at most once. Two edges, each moving only right, is 2n steps at worst.

## In GPU infrastructure

Alert streams repeat themselves. When I read the event log from a misbehaving host, I often want the longest stretch in which every event was a different kind, because a run of distinct errors in a row usually means one fault cascading through several subsystems. A stretch of the same error repeating means something else. That is this window, with event codes in place of characters. The same last-seen map is how a deduplication stage decides whether an alert is new within the current window or a repeat that should be folded into the earlier one.

## What I am listening for

- Whether you say the brute force first: every start, extend until a repeat, O(n squared). Then improve it.
- The `last[ch] >= lo` check. Miss it and `abba` returns 3.
- Whether `lo` can ever move left in your code. It must not.
- Updating `best` in the right place, after the left edge has moved.
- Empty string. The loop does not run and the answer is 0. Say it before I ask.

## Where it leads

- [Sliding Window, Fixed Length](/teach/coding/sliding-window-fixed-length/). The simpler sibling where both edges move together.
- [Minimum Window Substring](/teach/coding/minimum-window-substring/). The same two edges, hunting for the shortest window, not the longest.
- [Longest Repeating Character Replacement](https://leetcode.com/problems/longest-repeating-character-replacement/). Same window, a subtler validity rule.
- A stream version: characters arrive one at a time. The code above already handles it, because it never looks ahead.

{{< remember >}}
- **Right edge moves every step. Left edge moves only when it must.**
- **Map of last seen index.** Jump `lo` to one past the earlier copy.
- **Only if the earlier copy is inside the window.** `last[ch] >= lo`.
- **Each index enters once and leaves once.** That is why it is O(n).
{{< /remember >}}

## Go deeper

- The problem statement: [Longest Substring Without Repeating Characters on LeetCode](https://leetcode.com/problems/longest-substring-without-repeating-characters/).
- The follow-up with a count map: [Longest Substring with At Most K Distinct Characters on LeetCode](https://leetcode.com/problems/longest-substring-with-at-most-k-distinct-characters/).

**With AI on the table.** The assistant writes this correctly most of the time. I hand you `abba` and `dvdf` and ask you to trace both by hand against its code. Then I say the input is lowercase letters only and ask what you would change. A fixed array of 26 slots in place of the map is the answer, and "it is the same complexity, just a smaller constant" is the honest comment to add.
