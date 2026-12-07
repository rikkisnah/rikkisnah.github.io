---
title: "Find the Straggler in a Batch of Timings"
date: 2026-09-29T09:00:00-07:00
difficulty: "Easy to medium. A median, a counter and a lot of edge cases"
tags: ["Coding", "Practical", "Median", "Arrays", "Stragglers"]
summary: "Every worker reports how long each step took. Find the workers that are slower than the pack again and again. Compare each one to the median of its own step, count the offences, and keep only the repeat offenders."
mermaid: true
draft: false
---

## The question

A training job runs in steps. On every step, each rank (one worker, usually one GPU) reports its step time in milliseconds. A rank is slow for a step if its time is strictly greater than `factor` times the median of all ranks for that step. For an even number of ranks, the median is the average of the two middle values.

Write `find_stragglers(step_times, factor=1.5, min_steps=3)`. `step_times` is a list of steps, and each step is a list of times where index `i` is rank `i`. Return the sorted rank indexes that were slow in at least `min_steps` steps. Empty input returns an empty list. Steps of different lengths, a `factor` of zero or less, or `min_steps` below one raise `ValueError`.

## Explain it to a ten-year-old

Four children run a lap, three times. After each lap you line up the times and find the middle one. Anyone who took more than one and a half times the middle time gets a mark for that lap. One slow lap could be a shoelace. Three marks means that child is the slow one. You compare to the middle child, not to a number on a stopwatch, because a lap in the rain is slow for everybody.

```mermaid
flowchart TB
  s[One step of timings] --> m[Median of the step]
  m --> l["limit = factor x median"]
  l --> c{Rank time<br/>above limit?}
  c -- yes --> inc["slow count for that rank + 1"]
  c -- no --> nxt[Next rank]
  inc --> nxt
  nxt --> done[After all steps keep ranks<br/>with count at least min_steps]
  style done fill:#fed7aa,stroke:#ea580c
```

A tiny run with `factor=1.5`, `min_steps=3`:

| Step | Times | Median | Limit | Slow ranks |
|---|---|---|---|---|
| 1 | 10, 10, 10, 30 | 10 | 15 | 3 |
| 2 | 10, 10, 10, 31 | 10 | 15 | 3 |
| 3 | 10, 10, 10, 29 | 10 | 15 | 3 |

Rank 3 has three marks. The answer is `[3]`.

## The trick

Two ideas. First, the baseline is the median of the same step, not the mean and not a fixed number. The mean is dragged up by the very outlier you are hunting. With times 10, 10, 18 the median is 10, the limit is 15 and rank 2 is caught. The mean is about 12.7, the limit is 19 and rank 2 escapes. Second, one slow step proves nothing, so you count per rank and only report persistence. That gives one small array of counters, and it is all the state you need.

## The steps

**Stage 1, the minimal correct version.** For each step, find the median, compute the limit, and bump a counter for each rank above it. Return the ranks whose counter reaches `min_steps`.

**Stage 2, the extension.** The interviewer adds the rules: validate the arguments, reject ragged input, return `[]` for nothing, and do not change the caller's data. `statistics.median` sorts a copy and averages the two middle values for an even count, which is exactly the rule in the question.

```python
from statistics import median

def find_stragglers(step_times, factor=1.5, min_steps=3):
    if factor <= 0 or min_steps < 1:
        raise ValueError("factor must be positive and min_steps at least 1")
    if not step_times:
        return []
    n = len(step_times[0])
    if any(len(step) != n for step in step_times):
        raise ValueError("every step needs the same number of ranks")
    if n == 0:
        return []
    slow = [0] * n
    for step in step_times:
        limit = factor * median(step)
        for rank, t in enumerate(step):
            if t > limit:
                slow[rank] += 1
    return [rank for rank, count in enumerate(slow) if count >= min_steps]
```

Time O(s · n log n) for `s` steps of `n` ranks, because each median sorts. Space O(n) for the counters. The result is already sorted because you walk the ranks in order.

**Stage 3, the scale follow-up.** "A hundred thousand ranks, and the steps arrive as a stream. You may not store them." Nothing in the loop needs an old step. Keep the counters, take each step as it arrives, throw it away.

```python
class StragglerWatch:
    def __init__(self, ranks, factor=1.5, min_steps=3):
        self.slow = [0] * ranks
        self.factor, self.min_steps = factor, min_steps

    def push(self, step):
        if len(step) != len(self.slow):
            raise ValueError("wrong number of ranks")
        limit = self.factor * median(step)
        for rank, t in enumerate(step):
            if t > limit:
                self.slow[rank] += 1

    def stragglers(self):
        return [r for r, c in enumerate(self.slow) if c >= self.min_steps]
```

Memory is O(ranks), whatever the length of the job. Say the cost that remains: sorting each step is O(n log n), and a selection algorithm such as quickselect finds the median in O(n) on average. Then say the weakness of a count that never forgets: a rank that was slow three times in the first hour is flagged for ever. A real detector counts over a recent window, or asks for consecutive slow steps.

**The 45 minutes.** Five to restate and list the edge cases. Twenty to code. Ten to run, fix and add one test. Ten for complexity and the stream. While typing, say "strictly greater, so a time exactly at the limit is fine" and "I am not sorting the caller's list in place".

## The template

```python
counts = [0] * N                       # STATE: one counter per member
for group in GROUPS:                   # one step, one minute, one batch
    baseline = BASELINE(group)         # median here; could be a percentile
    limit = FACTOR * baseline
    for member, value in enumerate(group):
        if value > limit:              # OUTLIER TEST, strict
            counts[member] += 1
return [m for m, c in enumerate(counts) if c >= PERSISTENCE]
```

Slow disks in a storage pool, slow replicas behind a load balancer, a host whose request latency is far above its peers: same shape. The baseline comes from the peers in the same moment, and persistence filters the noise.

## In GPU infrastructure

A synchronous training job runs at the speed of its slowest rank, so one throttled GPU slows hundreds of healthy ones. This function is the heart of the detector that finds it. In the fleet I work on, the cause is usually dull: a card that is thermally throttling, a link that trained at a lower width, a host with a noisy neighbour on its storage. The code cannot tell you which. It tells you where to look, and that is most of the hour saved. The design of the full system is in [Straggler Detection in Training Jobs](/teach/gpu-ai/straggler-detection/).

## What I am listening for

- **Mean instead of median.** Then tell me what one huge outlier does to your baseline.
- **`>=` instead of `>`.** With two ranks at 10 and 30, the median is 20 and the limit is 30. Rank 1 is not a straggler. Is yours?
- **Sorting the input in place.** `step.sort()` silently reorders the caller's ranks and breaks the index.
- **The even case.** Four ranks means averaging the two middle values. Off by one here is the most common bug.
- **No validation until the tests fail.** Ragged steps should raise before any counting.

{{< remember >}}
- **Median of the same step.** The baseline moves with the workload.
- **Strictly greater.** Exactly at the limit is fine.
- **Count per rank, report persistence.** One slow step is noise.
- **Streaming needs only the counters.** Memory is O(ranks).
- **Never mutate the input.** The index is the identity.
{{< /remember >}}

## Go deeper

- [Straggler Detection in Training Jobs](/teach/gpu-ai/straggler-detection/), the system this function lives inside.
- [Find Median from Data Stream on LeetCode](https://leetcode.com/problems/find-median-from-data-stream/), for a median that updates as values arrive.
- [Quickselect](https://en.wikipedia.org/wiki/Quickselect), the O(n) average way to find a median without a full sort.
- [Python `statistics.median`](https://docs.python.org/3/library/statistics.html#statistics.median), including the even-count rule.

**With AI on the table.** The assistant produces the loop at once and often reaches for the mean. I ask you to give it 10, 10, 18 and explain the answer. Then I ask for the streaming version and whether a rank can ever leave the list. The tool types. You decide what "slow" means.
