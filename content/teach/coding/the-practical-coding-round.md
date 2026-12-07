---
title: "The Practical Coding Round"
date: 2026-09-14T09:00:00-07:00
difficulty: "An overview. No algorithm to learn, a way of working to practise"
tags: ["Coding", "Practical", "Interview Format", "Testing", "AI Assistant"]
summary: "Some coding rounds hand you a small working codebase and ask you to extend it in stages, often with an AI assistant in the editor. It is a different game from a puzzle on a blank page. Read first, run the tests, fix what is broken, build one checkpoint at a time, and prove each one. This page is the plan, and the lessons after it are the practice."
mermaid: true
draft: false
---

## The question

There is no single question. There is a format. You open a shared editor and find several files: some provided code, a data file, a test file, a problem statement, and a few functions that only raise `NotImplementedError`. You have 45 to 60 minutes. The task comes in stages, usually four or five:

- Something in the provided code is wrong. Find it and fix it.
- Add the first feature, the simple and correct way.
- Add the second feature, which changes what the first one assumed.
- Make it fast enough for a large test, or bound its memory.
- Measure it, or talk through what breaks at ten times the size.

Often an AI assistant sits in a side panel, and you are allowed to use it for some or all stages.

## Explain it to a ten-year-old

A puzzle round is like being asked to build a paper aeroplane from one blank sheet. A practical round is like being handed a half-built model kit. Some pieces are already glued. One is glued on backwards. The instructions are in the box. A good builder does not start gluing. They tip out the box, read the instructions, look at the picture on the lid, find the backwards piece, and then build one section at a time, checking each against the picture.

```mermaid
flowchart TB
  r["read the statement,<br/>the code and the tests"] --> t["run the tests<br/>see what is red"]
  t --> b["fix the provided bug"]
  b --> p["say the plan<br/>get a yes"]
  p --> c["build one checkpoint"]
  c --> v["run the tests<br/>add your own"]
  v --> n{"more<br/>checkpoints?"}
  n -- yes --> p
  n -- no --> e["close: cost, limits,<br/>what changes at 10x"]
  style t fill:#fed7aa,stroke:#ea580c
```

A tiny example of the loop. The tests show 3 failures and 20 errors. The 20 errors are stubs, expected. The 3 failures are all in one class of tests about the provided helper. You open the helper, find a `>` that should be `>=`, fix it, run again: 0 failures, 20 errors. Now you start building.

## The trick

In a puzzle round the algorithm is the hard part and the code is twenty lines. Here the algorithms are mostly ordinary: a counter, a queue, a breadth-first search, a sort with a tie-break. What is being judged is how you work in code you did not write.

So the tests are your map. The docstring above each stub is the specification. The test names tell you the stages and the edge cases the author cares about. Running them before reading everything tells you where the seeded bug lives, because it shows which provided-code tests are red.

The second half of the trick: never be more than one small step from green. Small change, run, small change, run. When something breaks, you know which five lines did it.

## The steps

1. **Read, five minutes.** The statement first, then the file list, then the tests, then the provided code. Skim what is marked as plumbing. Say back, in three sentences: what the thing is, what you do to it, what counts as passing. Note the most surprising rule in a docstring. There is always one: a boundary that is exclusive, a tie-break, a division by `k` and not by the number returned.

2. **Run the tests before changing anything.** Read the summary line and the names of the failures.

```
$ python3 tests.py
...
FAILED (failures=1, errors=23)
```

Errors from `NotImplementedError` are your to-do list. A failure in a test of provided code is the bug.

3. **Fix the provided bug yourself.** This stage is commonly the one where the assistant is off limits. Name the failing test, say why it fails, make the one-line fix, run again. Then say why the other provided tests were passing all along. That sentence shows you understood the bug and did not just flip an operator until the light went green.

4. **Plan each checkpoint out loud, then ask.** Under a minute: the simple approach and its cost, the better idea in one phrase, the state you will keep and the rule that is always true of it, four to six edge cases as labels, the cost. Then: "That is my plan. Shall I start, or would you change anything?" Agreement before code is the cheapest insurance in the room.

5. **Build one checkpoint.** Follow the style of the code that is there: its names, its types, its helpers. If the graph object has a `friends()` method, use it. Do not rebuild it as a dict. Keep diffs small.

6. **Prove it, in rungs.** The provided tests for this checkpoint go green. Then your tiny hand example as a test. Then the two or three edge cases most likely to catch a real bug. Then, when you have written a faster version of something, a cross-check against the slow version on small random inputs with a fixed seed. Code you have not run is "not run yet", never "works".

7. **Move on by saying so.** "Checkpoint two passes. Moving to three." The interviewer is keeping score by checkpoint, so make the score easy to keep.

8. **Close.** Time and space cost of what you built, the input that would hurt it, and the first thing you would change at ten times the scale.

**The clock for 60 minutes.** Five to read and run. Five for the bug. About ten per checkpoint for three or four checkpoints. Ten for the last stage and the close. If a checkpoint passes its provided tests, stop polishing and move. A finished stage three beats a beautiful stage two.

**What to say while typing.** The state ("the queue holds row, column and keys"). The contract ("inside the window means strictly less than"). The reason for each choice ("a heap because k is small"). What you are about to run and what you expect to see. Silence is the one thing that cannot be scored.

## The template

```python
READ(statement, tests, provided_code)        # say goal, pass criteria, scale
RUN(tests)                                   # red before green: know what fails and why
FIX(seeded_bug)                              # yourself, with the failing test named
for checkpoint in CHECKPOINTS:
    PLAN(checkpoint)                         # baseline, better idea, state, edge cases, cost
    ASK("shall I start?")
    BUILD(checkpoint)                        # small diffs, existing style
    RUN(tests)                               # provided tests, then your own
    SAY(f"checkpoint {checkpoint} passes")
CLOSE(cost, limits, ten_times_scale)
```

The practice lessons all wear this loop. Start with the two that parse text, [Watch a GPU Error Log](/teach/coding/gpu-error-log-watcher/) and [Analyse a JSON Log](/teach/coding/json-log-analyser/). Then a small class, [Query a CSV Table](/teach/coding/csv-table-query/) and [Build a Timer Manager](/teach/coding/timer-manager/). Then the staged codebases with a seeded bug: [Build a Tally Service](/teach/coding/tally-service/), [Recommend Friends From a Graph](/teach/coding/friend-recommendation/), [Solve a Maze With Keys and Doors](/teach/coding/maze-solver/), [Maximum Unique Characters From a Word List](/teach/coding/max-unique-characters/) and [Build and Benchmark a Card Game Solver](/teach/coding/card-game-solver/). [Place Jobs on Racks](/teach/coding/rack-placement/) and [Plug a Strategy Into a Triplet Game](/teach/coding/triplet-game/) round it off.

## In GPU infrastructure

This format is closer to my day job than any puzzle. Nobody hands me a blank file. I inherit a health-check script, a placement function, or a log parser that someone else wrote, with tests of uneven quality, and I am asked to make it handle a new GPU model or a new failure code by Friday. The work is exactly the loop above: read it, run it, find what is already wrong, change one thing, prove it on a real log from a real host. An engineer who rewrites the parser from scratch because they did not read it is a risk on a live fleet. So is one who says "it works" about code that has not run.

## What I am listening for

- Whether you run the tests in the first five minutes. It is the single clearest signal of experience in this format.
- Whether you read the contract. The surprising rule in the docstring is where the hidden test is.
- Whether you ask for agreement before you build, and adjust when you get a hint.
- Whether your claims match what ran. "Passes" means you saw it pass.
- Whether you finish stages. Breadth across checkpoints beats depth on one.

{{< remember >}}
- **Read, then run, then write.** The tests are the map.
- **Red before green.** Name the failing test and why, then fix.
- **One checkpoint at a time.** Plan, ask, build, prove, say it passed.
- **Follow the existing code.** Its names, its helpers, its style.
- **You own the design and the proof.** The assistant types.
{{< /remember >}}

## Go deeper

- The test runner these codebases almost always use: [unittest in the Python docs](https://docs.python.org/3/library/unittest.html). Know how to run one class and one method.
- Quick reference for the language itself: the [Python Cheat Sheet](/teach/python-cheat-sheet/).
- Seeded random inputs for cross-checks: [random in the Python docs](https://docs.python.org/3/library/random.html).

**With AI on the table.** Treat the assistant as a fast junior who has not read the tests. You decide the algorithm and the state, and you say so before you prompt. Hand over what is boring and checkable: parsing, a loop of boilerplate, test scaffolding, a benchmark print. Prompt in small steps that name the file and the function, state the constraints, and say what must not change. Read every diff out loud before you run it, then run it. Make at least one use of the tool visible, and make at least one catch visible too: the place where it missed a rule in the docstring and you did not. The interviewer is not grading the assistant.
