---
title: "Coin Change"
date: 2026-08-07T09:00:00-07:00
difficulty: "Medium. The dynamic programming problem where greedy looks right and is wrong"
tags: ["Coding", "Dynamic Programming", "Arrays"]
summary: "Make an amount of money with the fewest coins. Grabbing the biggest coin first feels right and fails on the wrong set of coins. The fix is to solve every smaller amount first and build up, one cell at a time."
mermaid: true
draft: false
---

## The question

You are given a list of coin values and a target amount. You have as many of each coin as you like. Return the smallest number of coins that adds up to exactly the amount. If it cannot be done, return -1.

## Explain it to a ten-year-old

You are at a shop on a strange island where the coins are worth 1, 3 and 4. You owe 6. The quick idea is to hand over the biggest coin you can each time: a 4, then a 1, then a 1. Three coins. But two 3s also make 6, and that is only two coins. The biggest-first idea let you down.

So do it the careful way. Make a little table of the best answer for every amount from 0 up to 6. To fill in an amount, ask one question for each coin: "if the last coin I hand over is this one, how many coins did the rest take?" You already wrote that down, because the rest is a smaller amount. Add one and keep the smallest.

```mermaid
flowchart LR
  a2["amount 2<br/>needs 2 coins"] -->|"add a 4"| a6["amount 6<br/>best is 2 coins"]
  a3["amount 3<br/>needs 1 coin"] -->|"add a 3"| a6
  a5["amount 5<br/>needs 2 coins"] -->|"add a 1"| a6
  style a3 fill:#fed7aa,stroke:#ea580c
  style a6 fill:#fed7aa,stroke:#ea580c
```

The whole table for coins 1, 3, 4:

| amount | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| fewest coins | 0 | 1 | 2 | 1 | 1 | 2 | 2 |

For 6 the three choices are: last coin 1, so 1 + table[5] = 3. Last coin 3, so 1 + table[3] = 2. Last coin 4, so 1 + table[2] = 3. The smallest is 2.

## The trick

The best way to make an amount ends with some last coin. Take that coin away and what is left must itself be the best way to make the smaller amount, or you could improve the whole thing. That gives the rule:

`dp[a] = 1 + min(dp[a - c])` over every coin `c` that fits.

Start with `dp[0] = 0`, because zero coins make zero. Mark everything else as "impossible so far" with a value bigger than any real answer. Fill the table left to right. Each cell only looks backwards, at cells already filled.

Greedy works for everyday currencies because their coin values happen to be built for it. It is not safe for an arbitrary list, and the interviewer picked this problem to see whether you notice.

## The steps

1. Make `dp` of length `amount + 1`, filled with infinity. Set `dp[0] = 0`.
2. For each amount `a` from 1 up to the target:
   - For each coin `c` no bigger than `a`, set `dp[a] = min(dp[a], dp[a - c] + 1)`.
3. If `dp[amount]` is still infinity, return -1. Otherwise return it.

```python
def coin_change(coins, amount):
    INF = float("inf")
    dp = [INF] * (amount + 1)
    dp[0] = 0
    for a in range(1, amount + 1):
        for c in coins:
            if c <= a and dp[a - c] + 1 < dp[a]:
                dp[a] = dp[a - c] + 1
    return dp[amount] if dp[amount] != INF else -1
```

Infinity plus one is still infinity, so an unreachable smaller amount never produces a false answer.

Time O(amount × number of coins). Space O(amount). Note that the running time depends on the size of the amount, not the length of the input. An amount of a billion with three coins is a billion-cell table.

## The template

One-dimensional dynamic programming where each state chooses its last step from a menu.

```python
dp = [WORST] * (TARGET + 1)
dp[0] = BASE
for state in range(1, TARGET + 1):
    for step in CHOICES:
        if step <= state:
            dp[state] = COMBINE(dp[state], dp[state - step] + COST)
return dp[TARGET]
```

Change the capitals and you have a different problem.

- Fewest coins: `WORST` is infinity, `COMBINE` is `min`, `COST` is 1. This lesson.
- [Climbing Stairs](/teach/coding/climbing-stairs/): the choices are steps of 1 and 2, `BASE` is 1, and you add the ways instead of taking a minimum.
- Perfect Squares: the choices are 1, 4, 9, 16 and so on.
- Word Break: the state is a position in the string, the choices are dictionary words that end there, and you combine with `or`.
- Number of ways to make the amount (Coin Change II): add instead of `min`, and put the coin loop on the outside so that 1 + 3 and 3 + 1 are counted once, not twice. The loop order is the entire difference, and it is a favourite follow-up.

To return the coins themselves, keep a second array holding the coin that gave each cell its best value, then walk it backwards from the target.

There is another way to see this problem. Every amount is a node, every coin is an edge to a smaller amount, and you want the shortest path from the target to zero. Breadth-first search finds it, with the same worst-case cost.

## In GPU infrastructure

A request comes in for a number of GPUs and the cluster offers hosts in a few shapes: 8 GPUs, 4, 2, 1. Filling the request with the fewest hosts keeps the job's network footprint small. With those shapes greedy is fine, because each divides the next. It stops being fine the moment the menu is irregular. Say the free blocks come in sizes 1, 6 and 8 because of how earlier jobs fragmented the hosts. A request for 12 done greedily takes an 8 and four 1s, five pieces. Two 6s is better. A placement tool that assumed greedy is the kind of bug that only shows up on a fragmented cluster on a busy day.

## What I am listening for

- Whether you try greedy, and whether you can break it yourself with a small example. Coins 1, 3, 4 and amount 6 is enough.
- Whether you state the recurrence in words before writing the loops.
- Whether the impossible case is handled. Coins `[2]`, amount 3, must return -1, not infinity and not 0.
- Whether amount 0 returns 0. It falls out of the base case if you set it up properly.
- Whether you know the cost depends on the amount. If I say the amount is huge, tell me the table does not fit and we need to talk about the structure of the coins.

## Where it leads

- [Climbing Stairs](/teach/coding/climbing-stairs/) and [House Robber](/teach/coding/house-robber/). The two gentler one-dimensional problems.
- [Unique Paths](/teach/coding/unique-paths/) and [Edit Distance](/teach/coding/edit-distance/). The same idea on a grid.
- [Coin Change II](https://leetcode.com/problems/coin-change-ii/). Count the ways. Mind the loop order.

{{< remember >}}
- **Greedy fails on arbitrary coins.** Have the counter-example ready: 1, 3, 4 and amount 6.
- **`dp[a] = 1 + min(dp[a - c])`.** Best answer for an amount is one coin plus the best for what is left.
- **`dp[0] = 0`, everything else infinity.** Infinity at the end means -1.
- **Time is amount times coins.** It grows with the number, not the input length.
{{< /remember >}}

## Go deeper

- [Coin Change on LeetCode](https://leetcode.com/problems/coin-change/). The problem page.
- [Change-making problem on Wikipedia](https://en.wikipedia.org/wiki/Change-making_problem). Includes when the greedy method is safe.
- [Dynamic programming on Wikipedia](https://en.wikipedia.org/wiki/Dynamic_programming). The idea of optimal substructure, stated properly.

**With AI on the table.** The tool writes the table version without a pause. I ask it, through you, for the number of ways instead of the fewest coins, and then I ask you why the two loops swapped places. If you cannot explain why coin-outside counts combinations and amount-outside counts orderings, the code on the screen is not yours yet. That explanation is the interview.
