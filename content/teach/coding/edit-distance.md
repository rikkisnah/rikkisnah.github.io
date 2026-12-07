---
title: "Edit Distance"
date: 2026-08-10T09:00:00-07:00
difficulty: "Hard. The two-string dynamic programming table, and worth learning properly once"
tags: ["Coding", "Dynamic Programming", "Strings", "Grid"]
summary: "How many single-letter changes turn one word into another? Compare the words one prefix at a time in a grid. Each cell looks at three neighbours: delete, insert, replace. Learn this table and most two-string problems become variations."
mermaid: true
draft: false
---

## The question

You are given two words. In one step you may insert a letter, delete a letter, or replace a letter with a different one. Return the smallest number of steps needed to turn the first word into the second.

## Explain it to a ten-year-old

You wrote "cat" on the board and the teacher wanted "cars". You can rub out a letter, squeeze in a letter, or change a letter. What is the fewest fixes? Change the `t` to `r`, then add an `s`. Two.

For long words you cannot just see it, so you ask a smaller question many times: how many fixes to turn the first few letters of my word into the first few letters of theirs? Look at the last letter of each piece. If they match, they cost nothing, and the answer is whatever it took for the pieces without them. If they do not match, you have three choices, each costing one fix, and you take the cheapest.

```mermaid
flowchart TB
  d["diagonal cell<br/>replace the last letter"] --> x["this cell<br/>1 + smallest of the three<br/>or the diagonal if letters match"]
  u["cell above<br/>delete from my word"] --> x
  l["cell to the left<br/>insert into my word"] --> x
  style x fill:#fed7aa,stroke:#ea580c
```

Here is the full grid for "cat" to "cars". Rows are prefixes of "cat", columns are prefixes of "cars".

|   | "" | c | a | r | s |
|---|---|---|---|---|---|
| **""** | 0 | 1 | 2 | 3 | 4 |
| **c** | 1 | 0 | 1 | 2 | 3 |
| **a** | 2 | 1 | 0 | 1 | 2 |
| **t** | 3 | 2 | 1 | 1 | 2 |

The top row says turning nothing into "cars" takes four inserts. The left column says turning "cat" into nothing takes three deletes. The cell for `t` and `r` has a mismatch, so it is 1 plus the smallest of its three neighbours, which is the 0 on the diagonal. The answer is the bottom right cell: 2.

## The trick

Define `dp[i][j]` as the cost of turning the first `i` letters of word one into the first `j` letters of word two. Then:

- If the last letters match, `dp[i][j] = dp[i-1][j-1]`. Nothing to pay.
- If they differ, `dp[i][j] = 1 + min(dp[i-1][j], dp[i][j-1], dp[i-1][j-1])`.

The three neighbours are the three operations. Up is a delete: drop the last letter of my prefix, then solve the rest. Left is an insert: solve for a shorter target, then add its last letter. Diagonal is a replace: solve both shorter prefixes, then swap the last letter.

The base cases are the empty prefix. Turning `i` letters into nothing takes `i` deletes. Turning nothing into `j` letters takes `j` inserts. The grid has one more row and column than the words have letters, and forgetting that is where the off-by-one errors live.

## The steps

1. Let `m` and `n` be the two lengths. Make a grid of `m + 1` rows and `n + 1` columns.
2. Fill the first column with 0 to m and the first row with 0 to n.
3. For each `i` from 1 to m and each `j` from 1 to n, apply the rule. Letter `i` of word one is `word1[i - 1]`.
4. Return `dp[m][n]`.

```python
def edit_distance(word1, word2):
    m, n = len(word1), len(word2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    for i in range(m + 1):
        dp[i][0] = i
    for j in range(n + 1):
        dp[0][j] = j
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if word1[i - 1] == word2[j - 1]:
                dp[i][j] = dp[i - 1][j - 1]
            else:
                dp[i][j] = 1 + min(dp[i - 1][j],      # delete
                                   dp[i][j - 1],      # insert
                                   dp[i - 1][j - 1])  # replace
    return dp[m][n]
```

Time O(m × n). Space O(m × n).

Each row only reads the row above it, so two rows are enough. That brings the space down to O(n), or O(min(m, n)) if you put the shorter word along the columns:

```python
def edit_distance_two_rows(word1, word2):
    if len(word1) < len(word2):
        word1, word2 = word2, word1
    prev = list(range(len(word2) + 1))
    for i in range(1, len(word1) + 1):
        cur = [i] + [0] * len(word2)
        for j in range(1, len(word2) + 1):
            if word1[i - 1] == word2[j - 1]:
                cur[j] = prev[j - 1]
            else:
                cur[j] = 1 + min(prev[j], cur[j - 1], prev[j - 1])
        prev = cur
    return prev[-1]
```

Swapping the words is safe because the distance is the same in both directions: an insert one way is a delete the other way.

## The template

Two sequences, a grid indexed by prefix lengths.

```python
dp = [[0] * (n + 1) for _ in range(m + 1)]
BASE_ROW_AND_COLUMN                          # what an empty prefix costs
for i in range(1, m + 1):
    for j in range(1, n + 1):
        if a[i - 1] == b[j - 1]:
            dp[i][j] = ON_MATCH(dp[i - 1][j - 1])
        else:
            dp[i][j] = ON_MISMATCH(dp[i - 1][j], dp[i][j - 1], dp[i - 1][j - 1])
return dp[m][n]
```

- Longest common subsequence: base is zeros, a match is diagonal plus one, a mismatch is the larger of up and left.
- Fewest deletions to make two strings equal: like edit distance without the replace option.
- Is one string an interleaving of two others, wildcard matching, regular expression matching: the cells hold true or false.
- Different prices for insert, delete and replace: change the `1 +` into three separate costs. The shape is untouched.

If the interviewer wants the edits themselves, keep the full grid and walk back from the bottom right corner, at each cell stepping to whichever neighbour produced its value. That is why the two-row version is a trade: you save memory and lose the path.

## In GPU infrastructure

Serial numbers and hostnames get typed by hand on a data hall floor, and a ticket that says a part was swapped in "gpu-r12-h07" when the host is "gpu-r21-h07" is an everyday event. A lookup that suggests the nearest real hostname within one or two edits saves a wasted walk to the wrong rack. The same measure groups log lines: two error messages that differ only in a device index or an address are a small edit distance apart, so they collapse into one bucket and the triage view shows fifty kinds of failure, not fifty thousand lines. In both cases I cap the distance and stop early, because I only care about near matches.

## What I am listening for

- Whether you define the cell in a full sentence before you write a loop. If you cannot say what `dp[i][j]` means, the code will not come out right.
- Whether the grid is `(m + 1)` by `(n + 1)` and the letters are read with `i - 1` and `j - 1`.
- Whether the first row and column are filled. Leave them at zero and every answer is too small.
- Whether you can say which neighbour is which operation.
- Whether you offer the space saving, and know what it costs you.

## Where it leads

- [Unique Paths](/teach/coding/unique-paths/). The gentlest grid problem. Start there if tables are new.
- [Coin Change](/teach/coding/coin-change/). One-dimensional, and the same habit of choosing the last step.
- [Longest Common Subsequence](https://leetcode.com/problems/longest-common-subsequence/) and [One Edit Distance](https://leetcode.com/problems/one-edit-distance/). The easier neighbours.

{{< remember >}}
- **`dp[i][j]` is prefix against prefix.** First i letters into first j letters.
- **Match costs nothing, take the diagonal.** Mismatch is 1 plus the smallest of three.
- **Up is delete, left is insert, diagonal is replace.** Say it out loud.
- **One extra row and column for the empty prefix.** Filled with 0, 1, 2, 3 and so on.
{{< /remember >}}

## Go deeper

- [Edit Distance on LeetCode](https://leetcode.com/problems/edit-distance/). The problem page.
- [Levenshtein distance on Wikipedia](https://en.wikipedia.org/wiki/Levenshtein_distance). The proper name for this measure, with the recurrence and worked tables.
- [Wagner-Fischer algorithm on Wikipedia](https://en.wikipedia.org/wiki/Wagner%E2%80%93Fischer_algorithm). The table-filling method used in this lesson.

**With AI on the table.** The tool fills in the grid perfectly. I ask you to point at one cell and tell me, in words, which edit it represents and which three cells it read. Then I make replace cost two and ask what changes. A person who understands the table changes one number. A person who does not asks the tool to start again, and I notice.
