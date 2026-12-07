---
title: "Score Node Health"
date: 2026-10-01T09:00:00-07:00
difficulty: "Easy to medium. A three-state machine with two counters"
tags: ["Coding", "Practical", "State Machine", "Hysteresis", "Design"]
summary: "Turn a stream of pass and fail health checks into one of three states: healthy, suspect or drained. It takes several failures in a row to drain a node and several passes in a row to trust it again. That gap between the two limits is hysteresis, and it is what stops a node from flickering."
mermaid: true
draft: false
---

## The question

Write a class `NodeHealth(fail_limit=3, pass_limit=2)` with two methods. `record(passed)` takes one health check result and returns the node's state. `repaired()` puts the node back in service.

The states are `"healthy"`, `"suspect"` and `"drained"`. Any failure makes the node suspect. After `fail_limit` failures in a row it is drained. A suspect node becomes healthy again after `pass_limit` passes in a row. A pass resets the failure streak and a failure resets the pass streak. A drained node ignores every result until `repaired()` is called, which resets it to healthy with both streaks at zero. Both limits must be at least one, or the constructor raises `ValueError`.

## Explain it to a ten-year-old

A football referee. One foul and you are being watched. Three fouls in a row and you are sent off. If you are being watched and you play two clean minutes in a row, the referee relaxes. But once you are sent off, playing nicely on the bench changes nothing. Only the coach can put you back on. It is easy to get into trouble and it takes a little effort to get out, so the referee is not changing his mind every minute.

```mermaid
flowchart LR
  h[healthy] -- fail --> s[suspect]
  s -- "pass_limit passes in a row" --> h
  s -- "fail_limit fails in a row" --> d[drained]
  d -- "any result: ignored" --> d
  d -- "repaired()" --> h
  style d fill:#fecaca,stroke:#dc2626
  style s fill:#fed7aa,stroke:#ea580c
```

A tiny run with the defaults, 3 and 2:

| Result | fails | passes | State |
|---|---|---|---|
| pass | 0 | 1 | healthy |
| fail | 1 | 0 | suspect |
| pass | 0 | 1 | suspect |
| fail | 1 | 0 | suspect |
| pass | 0 | 1 | suspect |
| pass | 0 | 2 | healthy |
| fail, fail, fail | 3 | 0 | suspect, suspect, drained |
| pass | 3 | 0 | drained, ignored |

## The trick

Name the state and keep two streak counters. Then the whole class is one question asked on every result: which counter resets, which one grows, and does a limit get crossed? Draw the three circles and the arrows before any code. Each arrow becomes one line. The drained state is a latch: the first line of `record` returns early, so nothing below it can ever un-drain a node by accident.

## The steps

**Stage 1, the minimal correct version.** Two counters and the three states. A pass zeroes the fails and bumps the passes. A fail does the opposite and then decides between suspect and drained.

**Stage 2, the extension.** Make drained sticky, add `repaired()`, and validate the limits. Notice that the constructor and `repaired()` set the same three fields, so one calls the other.

```python
HEALTHY, SUSPECT, DRAINED = "healthy", "suspect", "drained"

class NodeHealth:
    def __init__(self, fail_limit=3, pass_limit=2):
        if fail_limit < 1 or pass_limit < 1:
            raise ValueError("limits must be at least 1")
        self.fail_limit, self.pass_limit = fail_limit, pass_limit
        self.repaired()

    def record(self, passed):
        if self.state == DRAINED:
            return self.state
        if passed:
            self.fails = 0
            self.passes += 1
            if self.state == SUSPECT and self.passes >= self.pass_limit:
                self.state = HEALTHY
        else:
            self.passes = 0
            self.fails += 1
            self.state = DRAINED if self.fails >= self.fail_limit else SUSPECT
        return self.state

    def repaired(self):
        self.state, self.fails, self.passes = HEALTHY, 0, 0
```

Every call is O(1). Space is O(1) per node: one state and two integers.

**Stage 3, the edge-case follow-up.** "A node that goes fail, pass, fail, pass for ever. What does your class do?" It stays suspect for ever. The streak never reaches three, so it never drains, and a flapping node is often the sickest one in the rack. The fix is to judge a recent window instead of a streak: drain on three failures in the last five checks.

```python
from collections import deque

class WindowedHealth(NodeHealth):
    def __init__(self, fail_limit=3, pass_limit=2, window=5):
        self.recent = deque(maxlen=window)
        super().__init__(fail_limit, pass_limit)

    def record(self, passed):
        if self.state == DRAINED:
            return self.state
        self.recent.append(passed)
        super().record(passed)
        if self.recent.count(False) >= self.fail_limit:
            self.state = DRAINED
        return self.state

    def repaired(self):
        super().repaired()
        self.recent.clear()
```

Fail, pass, fail, pass, fail now drains on the fifth check. Say what it costs: memory grows from two integers to `window` booleans per node, and a longer window catches slower flapping but remembers one bad minute for longer.

**The 45 minutes.** Five to restate and draw the three states. Twenty to code. Ten to run, fix and add one test, and make it the flapping sequence. Ten for the follow-up. While typing, say "a pass while healthy changes nothing" and "with `fail_limit=1` the first failure drains, so suspect is never seen".

## The template

```python
def record(self, event):
    if self.state == TERMINAL:            # LATCH: only an explicit reset leaves it
        return self.state
    if GOOD(event):
        self.bad = 0; self.good += 1      # one streak resets, the other grows
        if self.state == WARN and self.good >= GOOD_LIMIT:
            self.state = OK
    else:
        self.good = 0; self.bad += 1
        self.state = TERMINAL if self.bad >= BAD_LIMIT else WARN
    return self.state
```

A circuit breaker has the same bones: closed, open, half-open, with a failure count one way and a success count the other. So does a load balancer's health check, with a "rise" and a "fall" setting. Different names, same two counters.

## In GPU infrastructure

Every node in a fleet has something like this sitting between the health checks and the scheduler. A single failed check must not pull a node, because checks are noisy and a drain kills a running job. A single pass must not return it, because an overheating GPU passes for a while once the job that heated it is gone. And drained must be sticky. If a node that was pulled for a hardware fault walked itself back into service because the idle checks passed, the next job would find the fault for you. A human or a repair workflow calls `repaired()`.

## What I am listening for

- **No reset of the opposite counter.** Then fail, pass, fail, pass, fail drains by total count, which is not what the question said.
- **Drained that can recover.** If the early return is missing, two passes quietly bring a broken node back.
- **Passes counted while healthy that leak into suspect.** Trace pass, pass, fail, pass: is the node healthy after one pass? It should not be, and the reset on failure is why.
- **States as bare strings scattered through the code.** Name them once as constants.
- **The flapping case, unprompted.** The best candidates raise it before I do.

## Where it leads

- [Drain Nodes Within a Budget](/teach/coding/drain-budget/): what stops every node deciding to drain at once.
- [Fire Alerts From a Metrics Stream](/teach/coding/metrics-alerts/): the same idea with time instead of counts.

{{< remember >}}
- **Three states, two streak counters.** Draw the arrows first.
- **A pass resets fails, a fail resets passes.**
- **Drained is a latch.** Only `repaired()` opens it.
- **Different limits in and out.** That gap is the hysteresis.
- **Streaks miss flapping.** A window over recent checks catches it.
{{< /remember >}}

## Go deeper

- [Hysteresis](https://en.wikipedia.org/wiki/Hysteresis), the general idea, from thermostats to electronics.
- [Kubernetes liveness, readiness and startup probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/), where `failureThreshold` and `successThreshold` are these two limits.
- [Design a Fleet Health Score](/teach/gpu-ai/design-a-fleet-health-score/), the system design version of this class.

**With AI on the table.** The assistant writes the class correctly more often than not. So I ask what the state is after fail, pass, fail, pass, fail, and whether that is what an operator wants. Then I ask for the windowed version and what `repaired()` must also clear. Reading a state machine you did not write is the skill I am checking.
