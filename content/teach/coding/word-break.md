---
title: "Word Break"
date: 2026-09-07T09:00:00-07:00
difficulty: "Medium. One-dimensional dynamic programming over positions in a string"
tags: ["Coding", "Dynamic Programming", "Strings", "Hash Set"]
summary: "Can a string with no spaces be cut into words from a dictionary? Do not guess where the cuts go. Ask of every position whether the text before it can be cut cleanly, and build that answer from the positions before it."
mermaid: true
draft: false
---

## The question

You are given a string with no spaces and a list of dictionary words. Decide whether the string can be split into a sequence of one or more dictionary words. A word may be used any number of times.

## Explain it to a ten-year-old

Stepping stones across a stream. The stream is the string, and there is a possible stone at every gap between letters. You stand on the near bank, before the first letter. You own a pile of planks, and each plank is a dictionary word. You may lay a plank from a stone you can already reach, but only if the letters under the plank spell exactly that word. Where the plank ends, you can now stand.

The question is whether you can reach the far bank. You do not need to remember the route. You only need to know, for each stone, whether it can be reached.

```mermaid
flowchart LR
  s0["0<br/>start"] -- cat --> s3["3"]
  s0 -- cats --> s4["4"]
  s3 -- sand --> s7["7"]
  s4 -- and --> s7
  s7 -- dog --> s10["10<br/>finish"]
  style s10 fill:#fed7aa,stroke:#ea580c
```

Worked example: `s = "catsanddog"`, dictionary `cat, cats, and, sand, dog`. Position 0 is reachable by definition. `cat` reaches 3, `cats` reaches 4. From 3, `sand` reaches 7. From 4, `and` also reaches 7. From 7, `dog` reaches 10, the end. True.

Now remove one letter: `s = "catsandog"`. Positions 0, 3, 4 and 7 are still reachable. From 7 the rest is `og`, which is not a word, and no other plank lands on 9. False. A greedy "take the longest word each time" approach fails on strings like this, which is why the problem needs a table.

## The trick

Define `reachable[i]` as: the first `i` characters can be split into dictionary words. Then:

```
reachable[i] is true  if there is some j < i
                      with reachable[j] true and s[j:i] in the dictionary
```

`reachable[0]` is true, because the empty string needs no words. The answer is `reachable[len(s)]`.

Each position is decided once and reused by every later position. That reuse is what dynamic programming means. The plain recursive version, "try every first word and recurse on the rest", asks the same question about the same suffix over and over and takes exponential time on a string like `aaaaaaaaab`.

One cheap improvement: no word is longer than the longest dictionary word, so `j` only needs to look back that far.

## The steps

1. Put the dictionary in a set. Find the longest word length.
2. `reachable = [False] * (len(s) + 1)`, `reachable[0] = True`.
3. For each `i` from 1 to `len(s)`, look at each `j` from `i - longest` up to `i - 1`.
4. If `reachable[j]` is true and `s[j:i]` is in the set, mark `reachable[i]` and stop looking for this `i`.
5. Return `reachable[len(s)]`.

```python
def word_break(s, word_dict):
    words = set(word_dict)
    longest = max(map(len, words), default=0)
    reachable = [False] * (len(s) + 1)
    reachable[0] = True                        # the empty prefix
    for i in range(1, len(s) + 1):
        for j in range(max(0, i - longest), i):
            if reachable[j] and s[j:i] in words:
                reachable[i] = True
                break
    return reachable[len(s)]
```

For a string of length n and a longest word of length L, there are O(n × L) pairs to check. Each check slices and hashes up to L characters, so the honest bound is O(n × L²). Without the look-back limit it is O(n²) pairs and O(n³) in the worst case. Space is O(n) for the table plus the dictionary.

## The template

Reachability over positions. Each position asks earlier positions a yes or no question.

```python
dp = [EMPTY] * (N + 1)
dp[0] = BASE                                   # True to decide, 1 to count, 0 to minimise
for i in range(1, N + 1):
    for j in EARLIER_POSITIONS(i):             # every j < i, or only the last few
        if dp[j] is USABLE and STEP_ALLOWED(j, i):
            dp[i] = COMBINE(dp[i], dp[j])      # or, plus, min
return dp[N]
```

This is the same table as [Climbing Stairs](/teach/coding/climbing-stairs/), where the allowed steps are 1 and 2 and the combine is a sum. It is also Coin Change (steps are coin values, combine is a minimum), Decode Ways (steps are one or two digits, combine is a sum) and Jump Game. [House Robber](/teach/coding/house-robber/) is the nearest cousin with a choice at each position.

## In GPU infrastructure

Asset names in a large fleet are often strings packed with meaning and no separators: a site code, a hall, a row, a rack, a slot. Splitting one into known tokens when the token lengths vary is this problem, and a greedy longest-match parser gets it wrong in exactly the way the example above shows. The reachability table itself is more general than strings. "Can this host get from its current firmware to the target using only supported upgrade steps" is the same table with versions for positions and supported steps for words.

## What I am listening for

- Whether you can say what `reachable[i]` means in one sentence, in terms of a prefix. If the definition is fuzzy, the indices will be off by one.
- `reachable[0] = True` and the table of size `n + 1`. Positions are gaps between letters, not letters.
- Whether you see why greedy fails. Give me a string where taking the longest word first leads to a dead end.
- The complexity with the slice included. Most people say O(n²) and forget that `s[j:i]` is not free.
- The follow-ups. Return one valid split: store, for each reachable `i`, the `j` that got you there, and walk back from the end. Return all splits: the output can be exponential, so use memoised recursion and say so. A very large dictionary: walk a trie from each reachable position.

## Where it leads

- [Word Break II](https://leetcode.com/problems/word-break-ii/). Return every split. The table tells you which positions are worth exploring, then you backtrack.
- [Climbing Stairs](/teach/coding/climbing-stairs/). The smallest example of the same table.

{{< remember >}}
- **`reachable[i]` means the first i characters split cleanly.**
- **`reachable[0]` is true.** The table has n + 1 entries.
- **Look back at most the longest word.**
- **Greedy longest-match fails.** That is why there is a table.
- **To return the split, store where each position came from.**
{{< /remember >}}

## Go deeper

- [Word Break](https://leetcode.com/problems/word-break/) on LeetCode.
- [Word Break II](https://leetcode.com/problems/word-break-ii/), the follow-up that returns the sentences.
- [Dynamic programming](https://en.wikipedia.org/wiki/Dynamic_programming) on Wikipedia, for the idea of overlapping subproblems.

**With AI on the table.** The assistant will often write the recursive version first and add a cache when asked. I ask you to give me an input that takes that uncached version minutes to run, and then to say what the cache key must be. If you can name the repeated subproblem, you understand why the table works.
