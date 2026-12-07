---
title: "Implement Trie"
date: 2026-08-13T09:00:00-07:00
difficulty: "Medium. A data structure to write from memory, with one flag that everyone forgets"
tags: ["Coding", "Trie", "Design", "Strings"]
summary: "A trie is a tree where each step down is one letter, so words that start the same way share the same path. Insert, exact search and prefix search are the same short walk. The one subtle part is marking where a word ends."
mermaid: true
draft: false
---

## The question

Build a prefix tree with three operations. `insert(word)` adds a word. `search(word)` returns true only if that exact word was inserted. `starts_with(prefix)` returns true if any inserted word begins with that prefix.

## Explain it to a ten-year-old

Think of a tree of signposts. You start at the gate. To look up "cat" you follow the signpost marked `c`, then the one marked `a`, then the one marked `t`. To look up "car" you take the same first two signposts and then turn at `r`. Words that begin the same way share the same road, so the road for `c` then `a` is only built once.

There is one more thing. Standing at the end of `c`, `a`, `r`, how do you know whether "car" is a real word, or just the first part of "cart"? You need a little flag planted at every spot where a word finishes. No flag, no word, even if the road carries on.

```mermaid
flowchart TB
  root["root"] -->|"c"| c["c"]
  c -->|"a"| a["a"]
  a -->|"r"| r["r<br/>word ends here"]
  a -->|"t"| t["t<br/>word ends here"]
  r -->|"t"| rt["t<br/>word ends here"]
  style r fill:#fed7aa,stroke:#ea580c
  style t fill:#fed7aa,stroke:#ea580c
  style rt fill:#fed7aa,stroke:#ea580c
```

Insert "car", "cart" and "cat". That is ten letters, but only five nodes below the root, because the paths overlap.

- `search("car")`: walk c, a, r. The flag is there. True.
- `search("ca")`: walk c, a. The road exists but there is no flag. False.
- `starts_with("ca")`: walk c, a. The road exists. True.
- `search("cab")`: walk c, a, then look for `b`. No such signpost. False.

## The trick

All three operations are the same walk: start at the root and follow one child per character. They differ only in what happens at the edges. Insert creates a child when one is missing and plants the flag at the end. Search fails when a child is missing and returns the flag at the end. Prefix search fails when a child is missing and returns true at the end, flag or no flag.

So write the walk once. The difference between `search` and `starts_with` is a single line, and that line is the end-of-word flag.

## The steps

1. A node holds a dictionary from character to child node, and a boolean `is_end`.
2. The trie holds one root node, which stands for the empty string.
3. Insert: walk from the root, creating missing children. Set `is_end` on the last node.
4. Write a helper that walks a string and returns the node it reaches, or `None` if the path breaks.
5. Search: the helper's node exists and its `is_end` is true.
6. Prefix search: the helper's node exists.

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.is_end = False

class Trie:
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word):
        node = self.root
        for ch in word:
            if ch not in node.children:
                node.children[ch] = TrieNode()
            node = node.children[ch]
        node.is_end = True

    def _walk(self, text):
        node = self.root
        for ch in text:
            node = node.children.get(ch)
            if node is None:
                return None
        return node

    def search(self, word):
        node = self._walk(word)
        return node is not None and node.is_end

    def starts_with(self, prefix):
        return self._walk(prefix) is not None
```

Each operation is O(L), where L is the length of the word or prefix. It does not depend on how many words are stored, which is the whole point. Space is O(total characters inserted) in the worst case, less when words share prefixes.

## The template

```python
node = root
for ch in KEY:
    if ch not in node.children:
        ON_MISSING                      # insert: create it. lookup: return failure
    node = node.children[ch]
AT_END(node)                            # insert: mark it. search: read the mark. prefix: True
```

Everything else is what you store on the node.

- **Count words with a prefix.** Keep a counter on every node and add one along the path on each insert. The answer is the counter at the prefix node.
- **Delete a word.** Clear the flag. To free memory as well, walk back up and remove nodes that have no children and no flag.
- **Search with a wildcard**, where `.` matches any letter. At a wildcard, try every child. That part is a depth-first search.
- **Autocomplete.** Walk to the prefix node, then collect words from the subtree. To make it fast, store the best few suggestions on each node at insert time.
- **Word Search II**, finding many words in a grid of letters. Put the words in a trie and walk the grid and the trie together, giving up the moment the trie has no matching child.
- **Longest prefix match on bits.** The keys are binary strings and each node has at most two children. This is how a routing table picks the most specific route for an address.

On the choice of children: a dictionary is flexible and handles any character. A fixed array of 26 slots is quicker for lowercase letters and wastes space when most slots are empty. When long runs of nodes have a single child each, merging them into one edge labelled with a whole substring gives a radix tree, which is what production systems usually use.

Be ready to compare with a hash set. A set answers `search` just as quickly. It cannot answer `starts_with` without scanning every word. Prefix queries are the reason a trie exists.

## In GPU infrastructure

Hostnames in a large fleet are prefixes all the way down: region, hall, row, rack, host. A trie over those names gives a command line tool instant tab completion and lets me ask "everything under this row" by walking to one node and taking its subtree. The more important one is underneath the network. Every packet a GPU host sends is routed by longest prefix match, a trie over the bits of the address, and the same structure sits behind the access rules that decide which tenant's hosts may talk to which. When route lookups are slow or wrong, knowing it is a prefix tree tells me what to look at: an overlapping, more specific entry that is winning.

## What I am listening for

- Whether the end-of-word flag is there from the start. Without it, `search("ca")` returns true after inserting "cat".
- Whether `search` and `starts_with` share code. Two copies of the same loop is where they drift apart.
- Whether you handle the empty string and can say what it does. `starts_with("")` is true. `search("")` is true only if the empty string was inserted.
- Whether inserting the same word twice is harmless. It should be.
- Whether you can state the cost in terms of word length and explain when a hash set would have been enough.

## Where it leads

- [Group Anagrams](/teach/coding/group-anagrams/). The hash map answer to a different string question.
- [Design Add and Search Words Data Structure](https://leetcode.com/problems/design-add-and-search-words-data-structure/). This trie plus the wildcard.
- [Word Search II](https://leetcode.com/problems/word-search-ii/). Trie plus backtracking on a grid. Hard.

{{< remember >}}
- **One node per letter, shared prefixes share nodes.** That is the structure.
- **Mark where words end.** The flag is the difference between a word and a prefix.
- **One walk, three endings.** Create, read the flag, or just arrive.
- **Cost is the length of the word.** Not the number of words stored.
{{< /remember >}}

## Go deeper

- [Implement Trie (Prefix Tree) on LeetCode](https://leetcode.com/problems/implement-trie-prefix-tree/). The problem page.
- [Trie on Wikipedia](https://en.wikipedia.org/wiki/Trie). Variants, including the bitwise tries used for address lookup.
- [Radix tree on Wikipedia](https://en.wikipedia.org/wiki/Radix_tree). The compressed form.

**With AI on the table.** The tool writes the class in seconds. I then ask for "how many words start with this prefix" in constant time after the walk, and for delete. Both need a decision about what to store on each node and how to keep it true on every path through the code. I am watching whether you update insert, delete and the counter together, or fix one and break another.
