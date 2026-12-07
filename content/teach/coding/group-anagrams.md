---
title: "Group Anagrams"
date: 2026-08-12T09:00:00-07:00
difficulty: "Medium. A hash map question where the only real decision is the key"
tags: ["Coding", "Hash Map", "Strings", "Sorting"]
summary: "Put words made of the same letters into the same group. The work is choosing a label that every anagram of a word shares: its letters sorted, or a count of each letter. Once two things that should match produce the same key, a dictionary does the rest."
mermaid: true
draft: false
---

## The question

You are given a list of words. Group together the words that are anagrams of each other, meaning they use exactly the same letters the same number of times in a different order. Return the groups in any order.

## Explain it to a ten-year-old

You have a pile of word cards and some boxes. Words made of the same letters belong in the same box. "eat", "tea" and "ate" all go together. Comparing each new card against every card already sorted is slow. So give every box a label, and make up a rule that turns any word into its label. A good rule: put the word's letters in alphabetical order. "eat" becomes "aet". "tea" becomes "aet". "tan" becomes "ant". Now you never compare two cards. You work out the label and drop the card in the box with that label.

```mermaid
flowchart LR
  w1["eat"] --> k1["key aet"]
  w2["tea"] --> k1
  w3["ate"] --> k1
  w4["tan"] --> k2["key ant"]
  w5["nat"] --> k2
  w6["bat"] --> k3["key abt"]
  style k1 fill:#fed7aa,stroke:#ea580c
  style k2 fill:#bfdbfe,stroke:#2563eb
  style k3 fill:#bbf7d0,stroke:#16a34a
```

Input `["eat", "tea", "tan", "ate", "nat", "bat"]`. Three labels, three boxes: `["eat", "tea", "ate"]`, `["tan", "nat"]`, `["bat"]`.

## The trick

Find a canonical form: one value that every member of a group maps to and no outsider does. Then the problem is a dictionary from that value to a list. There are two good choices here.

- **Sorted letters.** `"".join(sorted(word))`. Short to write and works for any characters. Costs K log K for a word of length K.
- **Letter counts.** A tuple of 26 numbers, one per letter. Costs K to build, with no sort. It must be a tuple, because a list cannot be a dictionary key.

Either passes. What I want is the trade said out loud: the sorted key is simpler and general, the count key is asymptotically faster and tied to a fixed alphabet. For short words the difference is nothing. For very long strings it is real.

## The steps

1. Make a dictionary whose values are lists.
2. For each word, compute its key.
3. Append the word to the list stored under that key.
4. Return the lists.

```python
from collections import defaultdict

def count_key(word):
    counts = [0] * 26
    for ch in word:
        counts[ord(ch) - ord("a")] += 1
    return tuple(counts)

def group_anagrams(words):
    groups = defaultdict(list)
    for word in words:
        groups[count_key(word)].append(word)
    return list(groups.values())
```

With N words of length at most K: time O(N × K) with the count key, or O(N × K log K) with the sorted key. Space O(N × K), because every word ends up stored in some group.

The count key above assumes lowercase a to z. Swap the helper for `"".join(sorted(word))` and the rest of the code does not change.

## The template

Group by canonical key.

```python
groups = defaultdict(list)
for item in ITEMS:
    groups[KEY(item)].append(item)       # KEY is the whole problem
return list(groups.values())
```

Everything interesting is in `KEY`.

- Anagrams: sorted letters, or letter counts.
- Strings that are shifts of each other, like "abc" and "bcd": the gaps between neighbouring letters, modulo 26.
- Isomorphic strings: replace each letter by the position where it first appeared.
- Duplicate files: a hash of the contents.
- Points on the same line through a fixed point: the slope, reduced to lowest terms.

The follow-ups stretch the same idea in four directions.

- **Any characters, not just a to z.** The 26-slot array breaks. The sorted key still works, and so does a sorted tuple of `(character, count)` pairs. Say what you are not handling: an accented letter can be stored as one character or as a letter plus a combining mark, and the two will not match unless you normalise the text first.
- **Millions of words, tight memory.** Store indices in the groups, not copies of the words. Replace the bulky tuple key with a fixed-width hash of it and accept a tiny collision risk, or verify on output. If it still does not fit, write `(key, index)` records to disk, sort them by key externally, and read the groups off as runs.
- **A stream, emitting each group when it is complete.** Not possible in general. "Complete" is a claim about words that have not arrived. You need an end marker, input already ordered by key, counts known in advance, or a time window after which late arrivals start a new group.
- **Only the largest group.** Count keys in a first pass without storing any words, find the winning key, then collect its members in a second pass. Time is unchanged. Memory drops to one counter per distinct key plus the winner.

## In GPU infrastructure

Most failure triage is this problem. Ten thousand hosts report errors, and the question is never "what are the errors" but "how many different kinds are there". The key is the signature: the set of failing checks, sorted, so that a host that failed link then memory lands in the same bucket as one that failed memory then link. Or the log line with the device index, address and timestamp stripped out. Choose the key well and ten thousand lines become a dozen buckets with counts, which is something a person can act on. Choose it badly and two different faults merge, or one fault splits into hundreds. The engineering is all in the key.

## What I am listening for

- Whether you say "canonical key" or something like it, and offer both keys with the cost of each.
- Whether the key is hashable. A list of counts raises `TypeError: unhashable type`. Convert it to a tuple.
- Whether you avoid comparing every pair. That is N squared comparisons, each costing K.
- Whether you ask about the alphabet, upper and lower case, and empty strings. The empty string is a valid word and forms its own group.
- Whether you can answer the streaming follow-up honestly. "It cannot be done without more information, and here is what would be enough" is a strong answer.

## Where it leads

- [Two Sum](/teach/coding/two-sum/). The first hash map lesson: remember what you have seen.
- [Valid Anagram](https://leetcode.com/problems/valid-anagram/). The two-word warm-up for this problem.
- [Find All Anagrams in a String](https://leetcode.com/problems/find-all-anagrams-in-a-string/). The count key again, kept up to date across a [sliding window](/teach/coding/sliding-window-fixed-length/).

{{< remember >}}
- **Same group, same key.** Find the canonical form and a dictionary does the rest.
- **Sorted letters or letter counts.** K log K and general, or K and tied to the alphabet.
- **Keys must be hashable.** Tuple, not list.
- **The follow-ups all change the key or what you store.** Never the loop.
{{< /remember >}}

## Go deeper

- [Group Anagrams on LeetCode](https://leetcode.com/problems/group-anagrams/). The problem page.
- [Python `collections.defaultdict`](https://docs.python.org/3/library/collections.html#collections.defaultdict). The container that removes the "is the key there yet" check.
- [Unicode equivalence on Wikipedia](https://en.wikipedia.org/wiki/Unicode_equivalence). Why two strings that look identical can differ, and what normalisation does about it.

**With AI on the table.** The tool gives you the sorted-key version in four lines. That is fine. I then ask for the largest group only, with memory tight, and see whether you reach for a second pass or try to keep everything. And I ask the streaming question, where the right answer is that the problem as stated has no solution. A tool will often produce code anyway. I am looking for the person who says no and explains why.
