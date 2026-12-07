---
title: "Task Scheduler"
date: 2026-09-04T09:00:00-07:00
difficulty: "Medium. A greedy argument you must be able to draw, then a one-line formula"
tags: ["Coding", "Greedy", "Heap", "Counting"]
summary: "Tasks of the same kind need a cooling gap between them. What is the shortest schedule? The most frequent task builds a frame with gaps, everything else fills the gaps, and the answer is the larger of the frame and the number of tasks."
mermaid: true
draft: false
---

## The question

You are given a list of tasks, each named by a letter, and a number `n`. Each task takes one unit of time. Two tasks with the same letter must have at least `n` units between them. In each unit the machine either runs one task or sits idle. Return the smallest number of units needed to finish every task.

## Explain it to a ten-year-old

You have chores: three lots of washing up and three lots of sweeping. The rule is that after doing a chore you must do two other things before you may do that same chore again. Standing still counts as a thing.

Start with the chore you have most of. Lay the washing up out first, leaving the gaps the rule demands: wash, gap, gap, wash, gap, gap, wash. That is the frame. Now drop the sweeping into the gaps. Whatever gaps are still empty at the end are the times you stand still. The frame has no gap after the last wash, because nothing needs to wait there.

```mermaid
flowchart LR
  a["A"] --> b["B"] --> c["idle"] --> d["A"] --> e["B"] --> f["idle"] --> g["A"] --> h["B"]
  style a fill:#fed7aa,stroke:#ea580c
  style d fill:#fed7aa,stroke:#ea580c
  style g fill:#fed7aa,stroke:#ea580c
```

Worked example: tasks `A A A B B B`, `n = 2`. The most frequent task appears 3 times. That makes 2 full blocks of length `n + 1 = 3`, which is 6 units, plus a last row holding every task that ties for most frequent, here A and B, which is 2 more. Total 8: `A B idle A B idle A B`.

## The trick

The most frequent task decides everything. If it appears `top` times, its copies split the schedule into `top - 1` blocks, each `n + 1` long: the task itself and `n` slots after it. After the last block comes one final slot for each task that also appears `top` times.

```
frame = (top - 1) * (n + 1) + ties
```

Two cases follow:

- **Few kinds of task.** The gaps cannot all be filled, the machine idles, and the answer is `frame`.
- **Many kinds of task.** The gaps fill up and overflow. Extra tasks can always be slipped into the blocks, making them wider, without breaking any cooling rule. No idle time is needed and the answer is simply the number of tasks.

So the answer is `max(len(tasks), frame)`. I want you to be able to draw the frame, because the formula without the picture is a magic trick.

## The steps

1. Count each letter.
2. `top` is the largest count. `ties` is how many letters have that count.
3. Return `max(len(tasks), (top - 1) * (n + 1) + ties)`.

```python
from collections import Counter, deque
import heapq

def least_interval(tasks, n):
    counts = Counter(tasks).values()
    top = max(counts)
    ties = sum(1 for c in counts if c == top)
    return max(len(tasks), (top - 1) * (n + 1) + ties)
```

Time O(t) for t tasks. Space O(1), since there are at most 26 letters.

The formula gives the length. The usual follow-up is "print the schedule". For that, simulate it: always run the available task with the most copies left, and park it in a cooling queue until it may run again.

```python
def schedule(tasks, n):
    heap = [(-c, t) for t, c in Counter(tasks).items()]    # max-heap by remaining count
    heapq.heapify(heap)
    cooling = deque()                                      # (time it may run again, -count, task)
    order, time = [], 0
    while heap or cooling:
        if cooling and cooling[0][0] <= time:
            _, c, t = cooling.popleft()
            heapq.heappush(heap, (c, t))
        if heap:
            c, t = heapq.heappop(heap)
            order.append(t)
            if c + 1 < 0:                                  # copies left: start cooling
                cooling.append((time + n + 1, c + 1, t))
        else:
            order.append("idle")
        time += 1
    return order
```

One task enters the cooling queue per unit of time, so at most one comes out per unit, and a single `if` is enough. Time O(L log 26) where L is the length of the schedule.

## The template

Greedy with a cooldown: a heap for "who is most urgent now" and a queue for "who is resting".

```python
ready = HEAP_OF(ITEMS by URGENCY)              # most copies left, highest priority, earliest deadline
resting = deque()                              # (time it wakes, item), in wake order
time = 0
while ready or resting:
    while resting and resting[0][0] <= time:   # wake whoever has finished cooling
        heapq.heappush(ready, resting.popleft()[1])
    if ready:
        item = heapq.heappop(ready)
        RUN(item)
        if STILL_HAS_WORK(item):
            resting.append((time + COOLDOWN + 1, UPDATED(item)))
    time += 1
```

The same shape solves Reorganize String (cooldown of one, and report failure instead of idling) and Rearrange String k Distance Apart. The "biggest group sets the frame" argument on its own solves both in their yes or no form.

## In GPU infrastructure

Repair actions have cooldowns. I will not reboot two hosts in the same rack back to back, and I will not drain two racks that share a power feed in the same window, because if the first action went badly I want time to notice before the second starts. Swap "letter" for "failure domain" and this is the problem: the domain with the most pending work sets the minimum length of the whole maintenance, and work in other domains fills the gaps. The frame also tells me early when a plan cannot fit its window, before anyone starts.

## What I am listening for

- Whether you draw the frame. Blocks of `n + 1`, last row shorter. If you can draw it you can derive the formula. If you recite it you cannot defend it.
- The `ties` term. Forgetting that several tasks can share the top count gives 7 instead of 8 on the example.
- The `max` with `len(tasks)`. Try `A B C D E F` with `n = 2`. The frame gives 6, the same as the task count. Then try `A A B B C C D D` with `n = 1` and say why no idle is needed.
- `n = 0`. The answer is the number of tasks, and the formula agrees.
- In the simulation, whether you understand why the greedy choice, most copies left first, is safe. The task with most copies is the one most likely to force idling later.

{{< remember >}}
- **The most frequent task builds the frame.** `(top - 1) * (n + 1) + ties`.
- **Answer is `max(len(tasks), frame)`.** Many kinds of task means no idling.
- **Count ties for the top spot.** They all sit in the last row.
- **To print the order: heap plus cooling queue.** Most copies left goes first.
{{< /remember >}}

## Go deeper

- [Task Scheduler](https://leetcode.com/problems/task-scheduler/) on LeetCode.
- [Reorganize String](https://leetcode.com/problems/reorganize-string/), the same frame argument with a cooldown of one.
- [heapq](https://docs.python.org/3/library/heapq.html) in the Python standard library, for the simulation.

**With AI on the table.** The assistant gives the one-line formula. I ask you to prove the overflow case: why is it always possible to fit the extra tasks without idling? Then I ask for the actual schedule, which the formula cannot produce. The simulation is where I see whether you can turn an argument into a loop.
