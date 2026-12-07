---
title: "Build and Benchmark a Card Game Solver"
date: 2026-09-24T09:00:00-07:00
difficulty: "Medium to hard. Brute force, then a histogram, then proof that it is better"
tags: ["Coding", "Practical", "Greedy", "Histogram", "Benchmarking"]
summary: "A solitaire engine with one bug. Fix it, write a bot that plays the first move it finds, then a bot that looks one move ahead on a histogram of card values, then a benchmark that proves the second bot is better on the same seeds. The lesson inside it: positions are noise, only values matter, and a claim of better needs a measurement."
mermaid: true
draft: false
---

## The question

A solitaire game. Cards sit face up in numbered cells on a board. One move removes any three cards whose values add up to a target. The deck then refills the empty cells. The game ends when no three cards on the board sum to the target. The score is the number of turns played.

You are given the engine (`get_grid()` returns a dict of position to value, `play_move(positions)` removes three cards or raises, `turns_played` counts), two game builders that take a seed, stubs and tests. One builder makes a small game: values 1 to 9, twelve cells, target 15. The other makes a large one: a hundred cards with values 1 to 25 all on the board at once, target 39, built so that a perfect player can clear nearly everything.

The stages: fix the engine, find one legal move, play until stuck, play better than "first move found", and write a benchmark that shows it.

## Explain it to a ten-year-old

A table of number cards. You may pick up any three that add to 15. Keep going until no three do. The lazy way is to grab the first three you see. But grab the wrong three and you can strand cards that needed one of those to make their own 15. A careful player asks, before each move: "if I take these, how many moves are left on the table?" and takes the three that leave the most. To count quickly, the careful player ignores where the cards lie. Only the numbers matter. So they sort the cards into piles by value and count the piles. Three 5s, two 9s, four 1s. That is a histogram.

```mermaid
flowchart LR
  g["board<br/>position to value"] --> h["histogram<br/>how many of each value"]
  h --> c["each value triple<br/>that sums to target"]
  c --> r["remove it, count the<br/>triples that remain"]
  r --> b["keep the move that<br/>leaves the most"]
  b --> p["map values back to<br/>positions, play"]
  p --> g
  style r fill:#fed7aa,stroke:#ea580c
```

Board values 1, 5, 9, 5, 5, target 15. The histogram is one 1, three 5s, one 9. Two kinds of move: (1, 5, 9) and (5, 5, 5). Play (5, 5, 5) and what remains is 1 and 9: no move left. Play (1, 5, 9) and what remains is 5, 5: no move either. A tie here, but on a full board the counts differ a lot.

## The trick

The sum does not care about positions. A hundred cards have about 160,000 position triples. Twenty-five values have fewer than a hundred value triples that sum to 39. Work on the histogram and convert back to positions only at the moment you play. Counting from a histogram is small combinatorics. For values a < b < c the number of position triples is `hist[a] * hist[b] * hist[c]`. If two values are equal, choose two from that pile. If all three are equal, choose three.

The second trick is not code. "Better" is a claim. Run both bots on the same seeded games and print the numbers.

## The steps

**Stage 0. Run the tests, fix the engine.** One group of provided tests fails: a move that sums to less than the target is accepted. The check in `play_move` says `total > target`. It must be `total != target`. The other engine tests passed because they only tried sums that were equal or too large. Say that. It shows you read the tests and not only the code.

**Stages 1 and 2. First move found, then play until stuck.** Scan positions in sorted order and return the first three that sum to the target, or `None`.

```python
from collections import defaultdict
from itertools import combinations
from math import comb
def find_triple(game):
    grid = game.get_grid()
    for combo in combinations(sorted(grid), 3):
        if sum(grid[p] for p in combo) == game.TARGET_SUM:
            return list(combo)
    return None
```

`play_game` is a loop around it: find a triple, play it, and return `game.turns_played` when there is none. O(n³) per move for n cards on the board. This is the baseline. Do not improve it. You need it unchanged to measure against.

**Stage 3. Look one move ahead on the histogram.** `value_triples` yields every a ≤ b ≤ c that sums to the target and that the counts can supply. `count_triples` turns those into a number of position triples.

```python
def value_triples(hist, target):
    top = len(hist) - 1
    for a in range(1, top + 1):
        for b in range(a, top + 1):
            c = target - a - b
            if c < b or c > top or not (hist[a] and hist[b] and hist[c]):
                continue
            if (a == b and hist[a] < 2) or (b == c and hist[b] < 2) or (a == c and hist[a] < 3):
                continue
            yield a, b, c
def count_triples(hist, target):
    total = 0
    for a, b, c in value_triples(hist, target):
        if a == c:                                   # all three equal
            total += comb(hist[a], 3)
        elif a == b:
            total += comb(hist[a], 2) * hist[c]
        elif b == c:
            total += hist[a] * comb(hist[b], 2)
        else:
            total += hist[a] * hist[b] * hist[c]
    return total
def play_optimized(game):
    target = game.TARGET_SUM
    while True:
        grid = game.get_grid()
        hist = [0] * (max(grid.values(), default=0) + 1)
        by_value = defaultdict(list)
        for pos in sorted(grid):
            hist[grid[pos]] += 1
            by_value[grid[pos]].append(pos)
        best, best_score = None, -1
        for triple in list(value_triples(hist, target)):
            for v in triple:
                hist[v] -= 1
            score = count_triples(hist, target)      # moves left if we play this one
            for v in triple:
                hist[v] += 1
            if score > best_score:
                best, best_score = triple, score
        if best is None:
            return game.turns_played
        game.play_move([by_value[v].pop() for v in best])
```

Because a ≤ b ≤ c, `a == c` means all three are equal. `by_value[v].pop()` hands out a different position each time, so a triple like (5, 5, 5) gets three distinct cells. With V distinct values, each turn is about V² candidate moves times a V² count, so V⁴. The same lookahead over positions would be on the order of n⁶. Be clear about what this is: a greedy rule of thumb, not the best possible play.

**Stage 4. Benchmark.**

```python
import time
def run_benchmark(play, make_game, seeds):
    start = time.perf_counter()
    turns = [play(make_game(seed)) for seed in seeds]
    return {"avg": sum(turns) / len(turns), "min": min(turns),
            "max": max(turns), "seconds": time.perf_counter() - start}
```

Same seeds for every bot, or the comparison means nothing. Report the minimum as well as the average, because a strategy that is better on average and sometimes terrible is a different thing from one that is always a little better. On the large game, the lookahead bot should average more turns than first-found and take longer to run. Both facts belong in your summary.

**The 60 minutes.** Five to read the engine and run the tests. Five on the bug. Ten to plan out loud: "first-found strands cards that other triples need, so which move I pick matters more than how fast I find it. A hundred cards, twenty-five values, so I will score moves on the histogram." Twenty-five to code stages 1 to 4, running after each. Ten for follow-ups. Finish with one sentence of result: both averages, same seeds, and the cost in time.

## The template

```python
while True:
    summary = SUMMARISE(state)                 # SUMMARISE: drop what does not matter (positions)
    best, best_score = None, -1
    for move in MOVES(summary):
        APPLY(summary, move)
        score = EVALUATE(summary)              # EVALUATE: how good is what remains
        UNDO(summary, move)
        if score > best_score:
            best, best_score = move, score
    if best is None:
        return RESULT
    PLAY(TRANSLATE(best))                      # back to the real representation
```

One-step lookahead with apply, score, undo. Board games, choosing which job to evict to free the most capacity, and picking which cache entry to drop wear this shape. The inner search for three numbers with a given sum is [3Sum](https://leetcode.com/problems/3sum/), built on [Two Sum](/teach/coding/two-sum/). When the refill is random and you want the truly best move, the same game becomes [the triplet game](/teach/coding/triplet-game/).

## In GPU infrastructure

Placing jobs on a cluster is this game. Each job removes some free GPUs. First-fit is "first move found": fast, and it strands capacity that later jobs needed. A better placer asks what remains placeable after each choice, and it does so on a histogram, hosts counted by number of free GPUs, not on the list of individual hosts. And nobody believes a new placement rule on argument alone. You replay last week's job trace through the old rule and the new one, same trace, and compare how many jobs waited.

## What I am listening for

- Whether you find the engine bug from the failing test names, and can say why the other tests still passed.
- Whether you keep the baseline. If you edit `play_game` to make it better, you have nothing to compare with.
- Whether you see that positions are redundant before you write three nested loops over a hundred cards.
- Whether "better" comes with numbers from the same seeds, and whether you call the method a heuristic.

{{< remember >}}
- **Fix the provided code first.** The failing test tells you where.
- **Only values matter.** Work on the histogram, translate back at the end.
- **Apply, score, undo.** One move of lookahead.
- **Keep the baseline, same seeds.** Report avg, min, max and time.
{{< /remember >}}

## Go deeper

- The search underneath: [3Sum](https://leetcode.com/problems/3sum/) on LeetCode.
- [Greedy algorithm](https://en.wikipedia.org/wiki/Greedy_algorithm) on Wikipedia, and why a locally best move is not always globally best.
- [itertools.combinations](https://docs.python.org/3/library/itertools.html#itertools.combinations) and [math.comb](https://docs.python.org/3/library/math.html#math.comb) in the Python docs.

**With AI on the table.** The bug stage is usually yours alone. After that, the assistant writes `find_triple` instantly, and if you ask for "a better strategy" it tends to produce a deeper search over positions that never finishes on the large board. The histogram idea is the thing you bring. Give it the benchmark to write, since that is boilerplate, then check it uses one list of seeds for both bots. If it reports an improvement you did not run, do not repeat it to me.
