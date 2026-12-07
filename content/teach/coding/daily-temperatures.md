---
title: "Daily Temperatures"
date: 2026-08-09T09:00:00-07:00
difficulty: "Medium. The cleanest monotonic stack problem there is"
tags: ["Coding", "Stack", "Monotonic", "Arrays"]
summary: "For each day, how many days until a warmer one? Keep a stack of days that are still waiting for an answer. When a warmer day arrives, it answers everyone on the stack who is colder. One pass, and the loop inside the loop is still linear."
mermaid: true
draft: false
---

## The question

You are given a list of daily temperatures. For each day, return how many days you have to wait until a warmer temperature. If no later day is warmer, the answer for that day is 0.

## Explain it to a ten-year-old

Children are joining a line one at a time, and each child wants to know: who is the first person behind me who is taller than I am? A child who does not know yet stands in a waiting pile. When a new child arrives, look at the top of the pile. If the new child is taller, the child on top has their answer and leaves the pile. Check the next one down. Keep going until the top of the pile is someone at least as tall as the newcomer, or the pile is empty. Then the newcomer joins the pile, because they do not have an answer yet either.

Notice what the pile looks like. From bottom to top the children get shorter, or stay the same. It has to, because anyone shorter than the child above them would already have been answered by that child.

```mermaid
flowchart TB
  a["New day arrives"] --> b{"Stack empty, or<br/>top is at least as warm?"}
  b -->|"no, top is colder"| c["Pop the top day<br/>its wait is today minus that day"]
  c --> b
  b -->|"yes"| d["Push today<br/>it is now waiting too"]
  d --> a
  style c fill:#fed7aa,stroke:#ea580c
```

Temperatures `[73, 74, 75, 71, 69, 72, 76, 73]`, days numbered from 0.

- Day 0, 73. Stack empty. Push. Stack holds days `[0]`.
- Day 1, 74. Warmer than day 0. Pop it, wait is 1. Push. Stack `[1]`.
- Day 2, 75. Warmer than day 1. Pop it, wait is 1. Push. Stack `[2]`.
- Day 3, 71. Not warmer than 75. Push. Stack `[2, 3]`.
- Day 4, 69. Not warmer than 71. Push. Stack `[2, 3, 4]`.
- Day 5, 72. Warmer than day 4, wait 1. Warmer than day 3, wait 2. Not warmer than 75. Push. Stack `[2, 5]`.
- Day 6, 76. Warmer than day 5, wait 1. Warmer than day 2, wait 4. Push. Stack `[6]`.
- Day 7, 73. Not warmer. Push. Stack `[6, 7]`.

Days 6 and 7 never get an answer and stay at 0. Result: `[1, 1, 4, 2, 1, 1, 0, 0]`.

## The trick

Turn the question round. Do not stand on a day and search forward for a warmer one. Stand on a day and ask, "whose answer am I?" The days still waiting sit on a stack, and because of how they got there, their temperatures decrease from bottom to top. So the coldest unanswered day is always on top, and the moment the top is not colder than today, nobody below it is either. You can stop popping.

Store indices, not temperatures. The answer is a distance, and you can always get the temperature back from the index.

## The steps

1. Make `answer`, a list of zeros the same length as the input.
2. Make an empty stack of day indices.
3. For each day `i` with temperature `t`:
   - While the stack is not empty and the temperature of the day on top is less than `t`, pop that day `j` and set `answer[j] = i - j`.
   - Push `i`.
4. Return `answer`. Days left on the stack keep their zero.

```python
def daily_temperatures(temps):
    answer = [0] * len(temps)
    stack = []                      # indices of days still waiting, warmest at the bottom
    for i, t in enumerate(temps):
        while stack and temps[stack[-1]] < t:
            j = stack.pop()
            answer[j] = i - j
        stack.append(i)
    return answer
```

Time O(n). There is a `while` inside a `for`, but each day is pushed once and popped at most once, so the total work across the whole run is at most 2n stack operations. Space O(n) for the stack, reached when the temperatures only ever fall.

## The template

```python
answer = [DEFAULT] * len(a)
stack = []                                   # indices still waiting
for i, x in enumerate(a):
    while stack and a[stack[-1]] COMPARE x:  # < for next greater, > for next smaller
        j = stack.pop()
        answer[j] = RECORD(i, j)             # distance i - j, the value x, or an area
    stack.append(i)
```

Two things change: the comparison and what you record.

- Next greater element: record the value `x`, not the distance.
- Next smaller element: flip the comparison, and the stack is increasing.
- Circular version, where the list wraps round: run the loop over `2 * n` indices using `i % n`, and only push during the first lap.
- Previous greater element: look at what is left on top of the stack just before you push. That is the nearest warmer day to the left.
- Largest rectangle in a histogram: an increasing stack, and each pop computes the widest rectangle that the popped bar can be the shortest bar of.
- Stock span: the same stack, counting backwards.

There is also a version that scans from right to left and uses the answers already computed to jump forward, with no stack at all. It is a nice thing to mention. The stack version is the one to write.

## In GPU infrastructure

Telemetry is full of "when does this next get worse" questions. For each temperature sample from a GPU, how long until the next hotter one tells me whether a card recovers between bursts of load or just keeps climbing. For each job in a priority queue, the next job behind it with a higher priority is the one that will preempt it. Both are one pass with a stack over a time series. It matters that it is one pass. A fleet produces samples faster than a nested loop can read them, and the collector on each host must never fall behind the sensors.

## What I am listening for

- Whether you name the brute force first: for each day scan forward, n squared in the worst case.
- Whether the stack holds indices. Store temperatures and you cannot compute the distance.
- Whether the comparison is strict. Equal temperature is not warmer. Using `<=` gives wrong answers on `[70, 70, 71]`.
- Whether you can explain why the nested loop is linear. "Each index is pushed once and popped once" is the sentence I want.
- Whether you can say what is left on the stack at the end and why those days are correctly zero.

## Where it leads

- [Stacks](/teach/coding/stacks/). The pattern page, where this is one of three shapes.
- [Min Stack](/teach/coding/min-stack/). A stack that carries extra knowledge with every element.
- [Sliding Window Maximum](/teach/coding/sliding-window-maximum/). The same monotonic idea in a deque, with elements leaving from both ends.
- [Largest Rectangle in Histogram](https://leetcode.com/problems/largest-rectangle-in-histogram/). The hard one. Do it after this is automatic.

{{< remember >}}
- **The stack holds days still waiting.** Temperatures fall from bottom to top.
- **A warmer day pops everyone colder.** The wait is the difference of the indices.
- **Store indices, compare strictly.** Equal is not warmer.
- **O(n) despite the inner loop.** One push and at most one pop per day.
{{< /remember >}}

## Go deeper

- [Daily Temperatures on LeetCode](https://leetcode.com/problems/daily-temperatures/). The problem page.
- [Next Greater Element I on LeetCode](https://leetcode.com/problems/next-greater-element-i/). The same stack recording a value instead of a distance.
- [Stacks](/teach/coding/stacks/). The family this belongs to.

**With AI on the table.** The tool writes the eight lines and says O(n). I ask you to prove it, since there is a loop inside a loop. Then I ask for the circular version and watch whether you bolt on a second copy of the array or change the loop bounds. Small edits to a known template, explained as you go, are what the job looks like now.
