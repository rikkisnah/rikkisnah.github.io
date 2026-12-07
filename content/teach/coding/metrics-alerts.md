---
title: "Fire Alerts From a Metrics Stream"
date: 2026-10-07T09:00:00-07:00
difficulty: "Medium-hard. Starts with a bug in code you did not write, ends with a two-timer state machine"
tags: ["Coding", "Practical", "Time Series", "State Machine", "Debugging"]
summary: "An existing codebase stores temperature samples per node. First find the off-by-one someone left in it. Then downsample into buckets, and fire an alert only when a reading stays high for a while and resolve it only when it stays low for a while. Two timers, and knowing which event resets which."
mermaid: true
draft: false
---

## The question

You are given a small multi-file project that stores metric samples, such as GPU temperature, per node. One file is finished but has a bug. The others are stubs. The tests are grouped by checkpoint, and one of them fails before you write a line.

0. **Find the bug.** `Series.range(start, end)` is documented as half open: `start <= ts < end`. One test says it is not.
1. **Load.** Read a CSV of `ts, node, metric, value`. Reject bad rows by line number, including values that are `nan` or `inf`.
2. **Roll up.** Downsample a series into fixed buckets of `step` seconds, aligned to `start`. Each bucket has a start, count, max and average. Empty buckets are left out.
3. **Alert with a hold time.** `evaluate(points, threshold, for_secs)` fires only once the value has been above the threshold for `for_secs`. A dip restarts the timer. It resolves when the value drops.
4. **Add a clear time.** With `clear_secs`, a firing alert resolves only after the value has stayed at or below the threshold that long.

## Explain it to a ten-year-old

A smoke alarm that goes off the instant you make toast is an alarm people take the battery out of. So you make a rule: the alarm sounds only if there has been smoke for a whole minute. A puff that clears starts the minute again. And once it is sounding, it does not stop the moment the air looks clear, because smoke comes in waves. It stops after a whole clear minute. Slow to start, slow to stop, and so nobody is rung twenty times for one fire.

```mermaid
flowchart LR
  idle[idle] -- "value above threshold" --> br[breaching<br/>hold timer running]
  br -- "dips: timer reset" --> idle
  br -- "high for for_secs" --> fire[firing]
  fire -- "value drops" --> cl[clearing<br/>clear timer running]
  cl -- "spikes: timer reset" --> fire
  cl -- "low for clear_secs" --> idle
  style fire fill:#fecaca,stroke:#dc2626
  style br fill:#fed7aa,stroke:#ea580c
```

A tiny run. Threshold 85, a sample every 30 seconds:

| ts | 0 | 30 | 60 | 90 | 120 | 150 | 180 | 210 | 240 | 270 |
|---|---|---|---|---|---|---|---|---|---|---|
| value | 70 | 70 | 90 | 90 | 90 | 80 | 90 | 80 | 80 | 80 |

- No hold, no clear: fire 60, resolve 150, fire 180, resolve 210. Two pages for one event.
- `for_secs=60`: the breach starts at 60 and fires at 120. Resolves at 150. The spike at 180 never lasts 60 seconds, so it is ignored.
- `for_secs=60, clear_secs=60`: fires at 120. The drop at 150 starts the clear timer, the spike at 180 resets it, the drop at 210 starts it again, and it resolves at 270. One fire, one resolve.

## The trick

The alert is always in one of three places: idle, breaching with a hold timer, or firing with perhaps a clear timer. Hold that in two variables and a flag. Each sample asks one question, "is it high?", and the answer either starts a timer, resets a timer or lets a timer finish. Equal to the threshold is not a breach. For the bug, the habit is the same one that makes the rest easy: half-open ranges. If windows are `[start, end)`, two windows side by side never count the same sample twice.

## The steps

**Checkpoint 0, the bug.** Run the tests before reading anything. One fails: a sample at exactly `end` is being returned. The series keeps sorted timestamps and uses binary search for both ends. The upper bound uses `bisect_right`, which lands after an equal element. It should be `bisect_left`.

```python
from bisect import bisect_left

def range(self, start, end):
    lo = bisect_left(self._ts, start)
    hi = bisect_left(self._ts, end)      # was bisect_right: that let ts == end in
    return list(zip(self._ts[lo:hi], self._vals[lo:hi]))
```

Then say why the other provided tests still passed: none of them had a sample sitting exactly on `end`. A bug that only shows on a boundary survives until someone tests the boundary.

**Checkpoint 2, roll up.** Integer division gives the bucket number. Group, then summarise.

```python
def rollup(series, start, end, step):
    if step <= 0:
        raise ValueError("step must be positive")
    groups = {}
    for ts, value in series.range(start, end):
        groups.setdefault((ts - start) // step, []).append(value)
    return [(start + i * step, len(v), max(v), sum(v) / len(v))
            for i, v in sorted(groups.items())]
```

On the samples above, `rollup(series, 0, 240, 120)` gives two buckets: start 0 with 4 samples, max 90, average 80, and start 120 with 4 samples, max 90, average 85. With the bug still in place, the sample at 240 would have crept into the second bucket.

**Checkpoints 3 and 4, the alert.** Write the hold timer first and pass its tests. Then add the clear timer, with a default of zero so the earlier tests still pass.

```python
def evaluate(points, threshold, for_secs, clear_secs=0):
    events = []
    firing = False
    breach_start = clear_start = None
    for ts, value in points:
        high = value > threshold
        if not firing:
            if not high:
                breach_start = None                  # a dip restarts the hold timer
                continue
            if breach_start is None:
                breach_start = ts
            if ts - breach_start >= for_secs:
                events.append(("fire", ts))
                firing, clear_start = True, None
        else:
            if high:
                clear_start = None                   # a spike restarts the clear timer
                continue
            if clear_start is None:
                clear_start = ts
            if ts - clear_start >= clear_secs:
                events.append(("resolve", ts))
                firing, breach_start = False, None
    return events
```

One pass, O(n) time, O(1) state besides the output. A scan over all nodes is this function called once per series.

**The follow-ups.** Points arrive live, one at a time: the three variables become fields of a small class with `push(ts, value)`, one instance per `(node, metric)`. A node goes silent: nothing in this code notices, because it only reacts to samples. Decide whether silence resolves, keeps firing or becomes a third "no data" state, and say why. I would choose "no data", because a host that stops reporting is not a host that got better. A month of one-second samples: do not roll up on read. Pre-aggregate on write into coarser buckets and keep max as well as average, because an average hides the spike you care about.

**The 60 minutes.** Five to read and run the tests. Five on the bug. Ten to plan. Thirty to code, checkpoint by checkpoint. Ten to test and take follow-ups. While typing, name the state you are in and which timer each branch touches.

## The template

```python
for ts, value in points:
    bad = CONDITION(value)
    if not active:
        if not bad: enter_start = None; continue     # reset the way in
        enter_start = enter_start or ts              # careful if ts can be 0
        if ts - enter_start >= ENTER_HOLD: active = True; exit_start = None; EMIT("fire", ts)
    else:
        if bad: exit_start = None; continue          # reset the way out
        exit_start = exit_start or ts
        if ts - exit_start >= EXIT_HOLD: active = False; enter_start = None; EMIT("resolve", ts)
```

The comment about zero is real: `x or ts` treats a timestamp of 0 as "not set", which is why the solution above tests `is None`. Debouncing a button, deciding a link is down, autoscaling up fast and down slowly: the same two timers.

## In GPU infrastructure

GPU temperature and power are spiky by nature. A job starts, the cards go from idle to full load in seconds, and a threshold alert with no hold time pages someone for every job start. A reading that stays high for minutes is a different thing: a failed fan, a blocked cold aisle, a coolant loop losing flow. The hold time separates the two. The clear time matters just as much, because thermal throttling makes the temperature saw up and down across the threshold, and without it one sick node produces a page every few minutes all night. People mute alerts like that, and then they miss the real one.

## What I am listening for

- **Skipping the failing test.** The first checkpoint is there to see whether you read code before you write it.
- **Firing on the first high sample.** With `for_secs=60` the first breach starts the timer. It does not fire.
- **Not resetting the hold timer on a dip.** Then two short spikes ten minutes apart add up to an alert.
- **`>=` on the threshold.** Equal is not a breach. Test it.
- **Breaking checkpoint 3 while adding 4.** A default of `clear_secs=0` must behave exactly as before.

{{< remember >}}
- **Run the tests first.** The bug is on a boundary.
- **Half-open ranges.** `[start, end)` never double counts.
- **Three states, two timers.** Know which event resets which.
- **Hold to fire, hold to clear.** Flapping pages get muted.
- **Silence is not recovery.** Decide what no data means.
{{< /remember >}}

## Go deeper

- [Python `bisect` module](https://docs.python.org/3/library/bisect.html), for exactly where `bisect_left` and `bisect_right` land on equal elements.
- [Hysteresis](https://en.wikipedia.org/wiki/Hysteresis), the general idea behind separate rules for turning on and turning off.
- [Design a Device Alerting System](/teach/systems/design-a-device-alerting-system/) and [Design a Metrics Pipeline](/teach/systems/design-a-metrics-pipeline/), the systems this function sits inside.
- [Score Node Health](/teach/coding/node-health/), the same idea with counts instead of seconds.

**With AI on the table.** Ask the assistant to find the bug and it may well rewrite the whole class. I want the one-word fix and the sentence explaining why three other tests never noticed. For the alert, generated code usually handles the hold timer and forgets to reset something when the alert resolves. Feed it the ten samples above and check all three answers by hand before you trust it.
