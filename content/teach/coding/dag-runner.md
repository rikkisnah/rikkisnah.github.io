---
title: "Run a DAG of Tasks"
date: 2026-10-05T09:00:00-07:00
difficulty: "Medium-hard. Four small problems in one hour, in code you extend in stages"
tags: ["Coding", "Practical", "Graphs", "Topological Sort", "Retries"]
summary: "A pipeline of steps that depend on each other. Work out a valid order, run it, skip whatever sits behind a failure, retry the flaky steps, and after a crash pick up where you stopped. Each stage is a classic on its own. The skill is adding them one at a time without breaking the last."
mermaid: true
draft: false
---

## The question

You are given a small multi-file project. A JSON file describes a pipeline: each step has a name, a list of steps it depends on, and a retry count. Some files are finished and some are stubs. There is a test file grouped by checkpoint. Build it in four stages.

1. **Order.** Return an order where every step comes after its dependencies. Among steps that are ready at the same time, go alphabetically. Raise on a cycle and on a dependency that does not exist.
2. **Run.** Call each step's action in that order. If a step fails, everything that depends on it, directly or not, is skipped. Unrelated branches still run.
3. **Retry.** A step with `retries = 2` gets up to three attempts, with exponential backoff between them through an injected `sleep`.
4. **Resume.** Save the results. A second run skips steps that already succeeded. The saved file must never be left half-written.

## Explain it to a ten-year-old

Getting ready for school. Socks before shoes. Breakfast before brushing teeth. Bag packed before you leave. You can write the jobs in any order that keeps those rules. If you cannot find your socks, you cannot put on shoes and you cannot leave, but you can still eat breakfast. If the toaster jams, you try it again before giving up. And if you are interrupted halfway, you do not start again from pyjamas. You look at what is ticked off and carry on.

```mermaid
flowchart LR
  p[provision] --> f[firmware]
  p --> o[os_image]
  f --> l[link_check]
  o --> l
  o --> t[thermal_soak]
  l --> c[collective_test]
  c --> h[handoff]
  t --> h
  style l fill:#fecaca,stroke:#dc2626
  style c fill:#e5e7eb,stroke:#6b7280
  style h fill:#e5e7eb,stroke:#6b7280
```

The order for this pipeline is provision, firmware, os_image, link_check, collective_test, thermal_soak, handoff. Now suppose `link_check` has two retries and fails every time. It is called three times, with sleeps of 1 and 2 seconds between. `collective_test` and `handoff` are skipped. `thermal_soak` still runs, because nothing it needs has failed. On the second run, with the fault fixed, the four steps that succeeded are not called again. Only `link_check`, `collective_test` and `handoff` run.

## The trick

One invariant carries all four stages: **a step runs only when every one of its dependencies is "ok"**. Because the order puts dependencies first, their results already exist when you reach a step. A skipped dependency is not "ok", so skipping spreads down the graph with no extra code. Retry is a loop around one call. Resume is one more way for a step to be "ok" without being called.

## The steps

**Stage 1, order.** Kahn's algorithm. Count the unmet dependencies of every step. Put the steps with a count of zero in a min-heap, so the smallest name comes out first. Pop one, append it, and lower the count of each child. If you finish with fewer steps than you started with, the rest are in a cycle.

```python
import heapq

class CycleError(ValueError): pass

def order(steps):                                # steps: name -> list of dependency names
    for name, deps in steps.items():
        for dep in deps:
            if dep not in steps:
                raise ValueError(f"{name} depends on unknown step {dep}")
    waiting = {name: len(set(deps)) for name, deps in steps.items()}
    children = {name: [] for name in steps}
    for name, deps in steps.items():
        for dep in set(deps):
            children[dep].append(name)
    ready = [name for name, count in waiting.items() if count == 0]
    heapq.heapify(ready)
    result = []
    while ready:
        name = heapq.heappop(ready)                  # alphabetical among the ready
        result.append(name)
        for child in children[name]:
            waiting[child] -= 1
            if waiting[child] == 0:
                heapq.heappush(ready, child)
    if len(result) != len(steps):
        raise CycleError("cycle among: " + ", ".join(sorted(set(steps) - set(result))))
    return result
```

**Stages 2, 3 and 4, the runner.** One loop, three branches. A fuller version first checks that every step has an action, so a typo fails before anything runs.

```python
import time

def run(steps, actions, retries=None, done=(), sleep=time.sleep, base_delay=1.0):
    retries = retries or {}
    sequence = order(steps)
    done = set(done)
    results = {}                                     # name -> (status, attempts)
    for name in sequence:
        if any(results[dep][0] != "ok" for dep in steps[name]):
            results[name] = ("skipped", 0)
        elif name in done:
            results[name] = ("ok", 0)                # finished in an earlier run
        else:
            failures = 0
            while True:
                try:
                    actions[name]()
                except Exception:
                    failures += 1
                    if failures > retries.get(name, 0):
                        results[name] = ("failed", failures)
                        break
                    sleep(base_delay * 2 ** (failures - 1))
                else:
                    results[name] = ("ok", failures + 1)
                    break
    return results
```

**Stage 4, the state file.** Write to a temporary file, then rename it over the real one. `os.replace` is atomic, so a reader sees the old file or the new one, never half of each. Loading is the mirror image: read the JSON and keep the names whose status is "ok". A missing or corrupt file means "nothing done", so catch the error and return an empty set.

```python
import json, os

def save_state(path, results):
    tmp = path + ".tmp"
    with open(tmp, "w") as f:
        json.dump(results, f)
        f.flush()
        os.fsync(f.fileno())
    os.replace(tmp, path)                            # atomic swap
```

Ordering is O((V + E) log V) with the heap. The run is O(V + E) plus the actions. Space is O(V + E).

**The 60 minutes.** Five to read every file and run the tests so you see the starting state. Ten to plan and ask questions. Thirty to code, one checkpoint at a time, running the tests after each. Ten to test and fix. Five for follow-ups: parallel steps with a worker limit, a step that hangs and needs a timeout, retrying only transient errors, two runners sharing one state file. While typing, say the invariant, and say what "ok with zero attempts" means in your results.

## The template

```python
for name in TOPOLOGICAL_ORDER:
    if any(results[dep] is not OK for dep in DEPS[name]):
        results[name] = SKIPPED          # failure spreads through the invariant
    elif name in ALREADY_DONE:
        results[name] = OK               # resume
    else:
        results[name] = ATTEMPT(name)    # retry loop lives in here
```

Build systems, package installers, database migrations and course prerequisites are all this loop. The classic interview form is Course Schedule, which is stage 1 alone.

## In GPU infrastructure

Bringing a new rack of GPU servers into service is exactly this pipeline: provision, flash firmware, image, check links, soak, run a collective across the nodes, hand off. Steps fail for dull reasons and deserve a retry. A link check that fails three times is a real fault, and nothing behind it should run. And a burn-in that takes many hours must survive the runner itself restarting, without repeating a soak that already passed. Resume is only safe if a step can be run twice without harm, so I ask about idempotency whenever I see a "done" file.

## What I am listening for

- **A skip that does not spread.** Checking only for "failed" lets a step run behind a skipped parent. Check for "not ok".
- **An extra attempt, or a sleep after the last failure.** `retries = 2` means three calls and two sleeps.
- **Writing the state file in place.** A crash mid-write leaves broken JSON, and the next run crashes reading it.
- **No cycle check.** A plain loop over the heap just ends early. Compare the lengths.

{{< remember >}}
- **Run a step only when every dependency is ok.** One invariant, four stages.
- **Kahn's algorithm with a heap.** Deterministic order, cycle check by count.
- **Retries means extra attempts.** No sleep after the last one.
- **Temp file, then `os.replace`.** Never a half-written state.
- **Resume needs idempotent steps.** Say the assumption out loud.
{{< /remember >}}

## Go deeper

- [Course Schedule II on LeetCode](https://leetcode.com/problems/course-schedule-ii/), stage 1 on its own.
- [Topological sorting](https://en.wikipedia.org/wiki/Topological_sorting), including Kahn's algorithm.
- [Python `os.replace`](https://docs.python.org/3/library/os.html#os.replace), and what it promises about atomicity.
- [Retry With Backoff and Jitter](/teach/coding/retry-with-backoff/) and [Design a Burn-in Pipeline](/teach/gpu-ai/design-a-burn-in-pipeline/), the small piece and the large one.

**With AI on the table.** I am happy for the assistant to write the JSON loading and the topological sort. Then I ask you to prove the sort is deterministic, and to tell me what the runner does when a step's parent was skipped rather than failed. Checkpoints 2 and 4 are where generated code is quietly wrong, so those are the ones to write, or at least read, line by line.
