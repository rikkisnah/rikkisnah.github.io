---
title: "Plug a Strategy Into a Triplet Game"
date: 2026-09-25T09:00:00-07:00
difficulty: "Hard. Reading an engine, then an exact search over chance with memoisation"
tags: ["Coding", "Practical", "Memoisation", "Probability", "Game Search"]
summary: "A working card game engine with a strategy interface. Your job is the strategy. Stage one returns any legal move. Stage two measures it over many games. Stage three plays to maximise the chance of clearing the whole deck, by searching over counts of card values and averaging over what the deck might deal next. Most of the hour is reading code you did not write."
mermaid: true
draft: true
---

## The question

You are given a small game in several files. A deck holds 36 cards: ace to nine in four suits, where an ace counts as 1. Sixteen are dealt face up in a 4 by 4 table. Each turn the game asks a `Strategy` object to `choose_cards(table)`. If it returns three cards from the table that sum to exactly 15, they score 15 points and their slots are refilled from the deck. Anything else, including an empty list, ends the game. Clearing all 36 cards is twelve triplets, 180 points.

There is a deck module marked "ignore", the engine, a display loop, and two tests. Write the strategy. Then show how good it is. Then make it as good as it can be.

## Explain it to a ten-year-old

Sixteen number cards on the table, a face-down pile beside them. Pick three that add to 15 and three new ones are dealt into the gaps. You win if you finish every card.

A careless player takes any three that work. A careful player thinks: "the 9s are hard to use, they need a 1 and a 5, or a 2 and a 4, or two 3s. If I waste my 1s now, the 9s still in the pile will be stuck." The most careful player goes further. For each possible move they imagine every way the next three cards could come off the pile, how likely each is, and what they would do then, all the way to the end. Then they pick the move with the best chance of winning.

```mermaid
flowchart TB
  s["state<br/>table counts + deck counts"] --> m["each legal value triple"]
  m --> d["each possible refill<br/>with its probability"]
  d --> n["next state"]
  n --> w["win probability<br/>memoised"]
  w --> avg["average over refills"]
  avg --> best["take the move with<br/>the highest average"]
  n -. "same question again" .-> s
  style w fill:#fed7aa,stroke:#ea580c
```

A tiny end game. Table: 1, 5, 9, 5, 5, 5. Deck: empty. Take (1, 5, 9) and 5, 5, 5 remains, which is a triplet: win. Take (5, 5, 5) first and 1, 5, 9 remains: also a win. Now change the last 5 to a 6. Six cards that total 31 cannot be two triplets of 15, so the game is already lost, and the search can say so before playing a card.

## The trick

Three ideas, in the order you will need them.

Suits do not matter and positions do not matter. The state of the game is nine numbers for the table (how many 1s, 2s, up to 9s) and nine for the deck. There are only 13 value triples from 1 to 9 that sum to 15, so there are at most 13 moves in any state.

You cannot see the deck, but you can know it. The game starts with four of each value. Whatever is not on the table and has not been removed is in the deck.

The refill is chance, so score a move by its average: for each way the deck could deal three cards, probability times the best you can do from there. States repeat constantly, so cache them. That is memoised search over a game with chance in it.

## The steps

**Stage 0. Read before writing.** A quarter of the hour can go here and be well spent. Read the two tests first: they show how a strategy is plugged in and how a deck is stacked for a known table. Then the turn function. Things worth saying out loud as you find them: an empty or illegal play ends the game and scores zero, so "no move" is a legal thing to return. The engine finds a chosen card on the table by equality, which is fine for 36 distinct cards and would misbehave on a larger grid where the deck holds duplicates. The display loop redraws before it plays the turn, so the screen is one move behind when you debug.

**Stage 1. Any legal move.** Flatten the table, drop the `None` slots that appear once the deck runs out, try `itertools.combinations(cards, 3)`, and return the first trio whose `get_value()` sum is 15, or `[]`. Forget the `None` filter and the sum raises on the last few turns.

**Stage 2. Measure.** Write a headless runner: play N games with the printing silenced (`contextlib.redirect_stdout`), and report how many reached 180, the mean, the minimum. When I ran first-found over 2,000 shuffles it cleared the table in a little under half of them. That is the number to beat.

**Stage 3. Maximise the chance of clearing the deck.** Counts are tuples of nine, `counts[v - 1]` cards of value `v`. One helper is described, not shown: `draws(deck, 3)` returns every multiset of three cards the deck could deal, each with its probability. That probability is the product of `comb(deck[v - 1], n)` over the values, for `n` cards of value `v` drawn, divided by `comb(cards in the deck, 3)`. It deals fewer when the deck is nearly empty, and it is cached.

```python
from collections import defaultdict
from functools import lru_cache
from itertools import combinations_with_replacement
from triplet_game import TripletGame

TRIPLES = [t for t in combinations_with_replacement(range(1, 10), 3) if sum(t) == 15]
def add(x, y): return tuple(a + b for a, b in zip(x, y))
def sub(x, y): return tuple(a - b for a, b in zip(x, y))
def take(counts, triple):                     # remove one triple, or None if the cards are not there
    out = list(counts)
    for v in triple:
        out[v - 1] -= 1
    return tuple(out) if min(out) >= 0 else None

@lru_cache(maxsize=None)
def can_partition(counts):                    # can all these cards be split into triples of 15?
    if not any(counts):
        return True
    low = next(i + 1 for i, n in enumerate(counts) if n)    # the smallest card must go somewhere
    for t in TRIPLES:
        rest = take(counts, t) if low in t else None
        if rest is not None and can_partition(rest):
            return True
    return False

def chance(rest, deck):                       # win probability after a move, averaged over the refill
    return sum(p * win_probability(add(rest, drawn), sub(deck, drawn))
               for drawn, p in draws(deck, 3))

@lru_cache(maxsize=None)
def win_probability(table, deck):             # best chance of clearing every card from here
    if not any(table) and not any(deck):
        return 1.0
    if not can_partition(add(table, deck)):
        return 0.0                            # prune: already lost
    best = 0.0
    for t in TRIPLES:
        rest = take(table, t)
        if rest is not None:
            best = max(best, chance(rest, deck))
            if best > 1 - 1e-12:
                break
    return best

class ExactStrategy(TripletGame.Strategy):
    def __init__(self):
        self.left = [4] * 9                   # per value: cards not yet removed
    def choose_cards(self, table):
        by_value = defaultdict(list)
        for row in table:
            for card in row:
                if card is not None:
                    by_value[card.get_value()].append(card)
        on_table = tuple(len(by_value[v]) for v in range(1, 10))
        deck = sub(self.left, on_table)       # what is not on the table must be in the deck
        moves = [(chance(rest, deck), t) for t in TRIPLES
                 if (rest := take(on_table, t)) is not None]
        if not moves:
            return []
        _, best = max(moves)
        for v in best:
            self.left[v - 1] -= 1
        return [by_value[v].pop() for v in best]
```

`draws` is the hypergeometric distribution written out. `can_partition` is the cheap test that saves the search. If the cards left in the whole game cannot be grouped into 15s, no play can win, so return zero without looking further.

The cost is the number of distinct (table, deck) states reached, times up to 13 moves, times the refills for each. It is far smaller than the number of shuffles, and it is still heavy. On my laptop the very first move took tens of seconds while the cache filled, and later games took a second or two. The strategy then cleared every game I ran. Say both halves of that in the room: the result, and what it cost.

**The 60 minutes.** Fifteen to read and run the tests and the display. Ten for first-found and the headless runner. Five to state the plan for the search and get agreement, because it is a real investment. Twenty to build it bottom up, testing `take`, `can_partition` and `draws` on hand cases before joining them. Ten for results and limits. If time is short, a one-step lookahead that prefers moves keeping `can_partition` true is an honest middle answer.

## The template

```python
@lru_cache(maxsize=None)
def VALUE(state):                              # state must be hashable and minimal
    if TERMINAL(state):
        return PAYOFF(state)
    if HOPELESS(state):                        # PRUNE: a cheap test that proves a loss
        return 0.0
    return max(                                # my choice: take the best
        sum(p * VALUE(NEXT(state, move, outcome))          # chance: take the average
            for outcome, p in OUTCOMES(state, move))
        for move in MOVES(state))
```

Max over your moves, average over chance. Dice games, deciding when to retry or give up on a flaky operation, and inventory problems wear it. Without the chance layer it is the same remember-the-answer recursion as [Climbing Stairs](/teach/coding/climbing-stairs/). The greedy cousin of this game, with a benchmark, is [Build and Benchmark a Card Game Solver](/teach/coding/card-game-solver/).

## In GPU infrastructure

The assumption buried in `self.left = [4] * 9` is the part I recognise from work. The strategy is exactly right for one deck and silently wrong for any other. Repair automation is full of this: a policy tuned for one GPU model's failure rates, applied to the next model without anyone revisiting the table of constants. The search itself has a real twin too. "Reboot, reseat, or replace" is a choice between moves with uncertain outcomes, each with a probability learned from history and a cost, and the right answer is the one with the best expected result, not the one that worked last time.

## What I am listening for

- Whether you read the tests and the engine before writing a strategy. The interface and the end-of-game rule are both in there.
- Whether you reduce the state. A search over 36 distinct cards never finishes. A search over counts does.
- Whether you name your assumptions. This strategy is for the 4 by 4 game with a fair 36-card deck, and you should say so.
- Whether your result is measured. Win rate over many games, with the baseline beside it.

{{< remember >}}
- **Read the engine and the tests first.** The rules that matter are in the code.
- **State is counts, not cards.** Nine numbers for the table, nine for the deck.
- **Max over moves, average over chance.** Memoise the state.
- **Prune with a cheap proof, and state your assumptions.** If the cards cannot be grouped, stop.
{{< /remember >}}

## Go deeper

- [Expectiminimax](https://en.wikipedia.org/wiki/Expectiminimax) on Wikipedia, game search with chance nodes. With one player it reduces to max and average.
- [Hypergeometric distribution](https://en.wikipedia.org/wiki/Hypergeometric_distribution) on Wikipedia, drawing without replacement.
- [functools.lru_cache](https://docs.python.org/3/library/functools.html#functools.lru_cache) in the Python docs.

**With AI on the table.** The assistant will write first-found and the headless runner without trouble. Asked for an optimal strategy, it often searches over actual cards and hangs, or quietly ignores the deck. Tell it the state yourself: "two tuples of nine counts, table and deck, memoised". Then check the one thing it cannot check for you, which is whether the strategy's picture of the deck matches the engine's. I would rather hear "this is exact for the standard deck and wrong for a larger grid" than "it wins".
