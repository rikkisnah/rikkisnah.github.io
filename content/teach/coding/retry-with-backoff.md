---
title: "Retry With Backoff and Jitter"
date: 2026-09-30T09:00:00-07:00
difficulty: "Easy to medium. Twelve lines, five ways to get it wrong"
tags: ["Coding", "Practical", "Retries", "Reliability", "Testing"]
summary: "Call a task, and if it fails in a way that might pass next time, wait and try again. Wait longer each time, never longer than a cap, and add randomness so a crowd of callers does not retry in step. Pass the clock in so the tests run in milliseconds."
mermaid: true
draft: false
---

## The question

Write `run_with_retries(task, max_attempts=4, base_delay=0.5, max_delay=8.0, sleep=time.sleep, rand=random.random)`.

Call `task()`. If it returns, return its value. If it raises `TransientError`, wait and try again. Any other exception goes straight to the caller with no wait. The wait before retry `k` (the first retry is `k = 1`) is `min(max_delay, base_delay * 2**(k-1))`, multiplied by `0.5 + rand() / 2`, so between 50 and 100 percent of that figure. After `max_attempts` failures, re-raise the last `TransientError`, and do not sleep after the final attempt. `max_attempts` below one raises `ValueError`.

## Explain it to a ten-year-old

You knock on a friend's door and nobody answers. You do not hammer on it without stopping. You wait a little and knock again. Still nothing, so you wait twice as long. But you never wait more than a few minutes, and after four knocks you go home. Now imagine thirty children all waiting for the same door. If they all count to the same number, they all knock together and the door falls off. So each child waits a slightly different time. That last part is jitter.

```mermaid
flowchart TB
  attempt[Call the task] --> r{Result?}
  r -- returned --> ok[Return the value]
  r -- other error --> up[Raise at once]
  r -- transient error --> last{Was that the<br/>last attempt?}
  last -- yes --> fail[Re-raise it]
  last -- no --> wait["Sleep min(cap, base x 2^(k-1))<br/>scaled by jitter"]
  wait --> attempt
  style wait fill:#fed7aa,stroke:#ea580c
```

A tiny run with the defaults and `rand()` pinned to 1.0, so jitter is 100 percent. The task fails three times and then works:

| Attempt | Outcome | Sleep before the next |
|---|---|---|
| 1 | transient | 0.5 |
| 2 | transient | 1.0 |
| 3 | transient | 2.0 |
| 4 | returns | none |

With `max_attempts=6`, `rand()` pinned to 0.0 and a task that never works, the sleeps are 0.25, 0.5, 1.0, 2.0, 4.0. Five sleeps for six attempts, each half of 0.5, 1, 2, 4, 8.

## The trick

Three small decisions, and one testing idea. Double the wait so a struggling service gets room. Cap it so the caller is not left waiting for minutes. Randomise it so callers that failed together do not come back together. The testing idea is to take `sleep` and `rand` as arguments. Then a test passes a list's `append` as the sleep and a fixed number as the random source, and checks the exact delays without waiting a single second.

## The steps

**Stage 1, the minimal correct version.** A loop over attempts. Return on success. Catch only the transient error. Re-raise on the last attempt.

**Stage 2, the extension.** Add the delay rule: exponent from the attempt number, cap, jitter, and no sleep after the last failure. Inject `sleep` and `rand`.

```python
import random
import time

class TransientError(Exception):
    pass

def run_with_retries(task, max_attempts=4, base_delay=0.5, max_delay=8.0,
                     sleep=time.sleep, rand=random.random):
    if max_attempts < 1:
        raise ValueError("max_attempts must be at least 1")
    for attempt in range(1, max_attempts + 1):
        try:
            return task()
        except TransientError:
            if attempt == max_attempts:
                raise
            ceiling = min(max_delay, base_delay * 2 ** (attempt - 1))
            sleep(ceiling * (0.5 + rand() / 2))
```

At most `max_attempts` calls and `max_attempts - 1` sleeps. Space O(1). The worst-case total wait is the sum of the capped delays, which you should be able to add up out loud: 0.5 + 1 + 2 is 3.5 seconds for the defaults.

**Stage 3, the follow-ups.** These are conversation more than code, and they are where the round is decided.

- *Why jitter?* When a service blips, every caller fails in the same instant. Without jitter they all return after exactly 0.5 seconds, then exactly 1, in waves that knock the recovering service over again.
- *A total time budget.* Attempts are the wrong unit for a caller with a deadline. Take a `deadline` and a `clock`, and before sleeping check `clock() + wait > deadline`. If so, raise now. Sleeping and then failing is the worst of both.
- *What is safe to retry?* Only calls that are idempotent. Retrying "charge the card" or "reimage the host" can do the thing twice. Either the operation is naturally repeatable or the caller sends an idempotency key.
- *Retries multiply load.* Three layers that each make four attempts can turn one request into sixty-four calls at the bottom. Retry at one layer, and give each client a retry budget, for example retries may be at most a tenth of its normal traffic.

**The 45 minutes.** Five to restate and name the edges. Twenty to code. Ten to run, fix and add a test. Ten for the follow-ups. While typing, say "bare `raise` keeps the original traceback" and "I check the last attempt before I sleep, not after".

## The template

```python
for attempt in range(1, MAX_ATTEMPTS + 1):
    try:
        return TASK()
    except RETRYABLE:                          # a narrow class, never bare Exception
        if attempt == MAX_ATTEMPTS:
            raise                              # out of attempts: surface the last error
        wait = min(CAP, BASE * 2 ** (attempt - 1))
        sleep(wait * JITTER(rand()))           # injected sleep and rand
```

The same loop sits inside lock acquisition with a timeout, polling a job until it finishes, and reconnecting a dropped stream. What changes is which errors are retryable and how the wait grows.

## In GPU infrastructure

Almost every call a fleet tool makes can fail for a moment: a management controller that is busy, an inventory service mid-deploy, a firmware download that drops. A burn-in pipeline that gives up on the first blip fails good hardware, and one that retries without limit hides real faults for hours. When a top-of-rack switch reboots, every host under it loses its calls in the same second. Without jitter they all come back in the same second too. And the question of what is safe to retry is sharp here: reading a sensor twice is harmless, power-cycling a node twice is not.

## What I am listening for

- **Sleeping after the last attempt.** The caller waits eight seconds to be told it failed.
- **`except Exception`.** A typo in the task becomes four slow attempts instead of one fast traceback.
- **Off by one in the exponent.** The first retry waits `base_delay`, not twice it.
- **Jitter before the cap.** Jitter then cap makes every late retry wait exactly the cap, in step again.
- **`time.sleep` hard-coded.** Then your tests take fifteen seconds, or you do not write them.

## Where it leads

- [Run a DAG of Tasks](/teach/coding/dag-runner/): this loop, once per step, inside a dependency graph.
- [Design a Rate Limiter](/teach/systems/design-a-rate-limiter/): the server's side of the same conversation.

{{< remember >}}
- **Double, cap, jitter.** In that order.
- **Retry only what is transient and idempotent.** Everything else raises at once.
- **No sleep after the last attempt.**
- **Inject `sleep` and `rand`.** Fast, exact tests.
- **Retries multiply.** Retry at one layer, with a budget.
{{< /remember >}}

## Go deeper

- [Exponential backoff](https://en.wikipedia.org/wiki/Exponential_backoff), the idea and where it came from in networking.
- [Thundering herd problem](https://en.wikipedia.org/wiki/Thundering_herd_problem), what jitter exists to prevent.
- [Python `time.monotonic`](https://docs.python.org/3/library/time.html#time.monotonic), the clock to use for a deadline, because it never jumps backwards.

**With AI on the table.** The assistant writes a retry loop that catches everything and sleeps after the final failure. I watch whether you read it or run it. Then I ask you to add a deadline and tell me which call sites in a burn-in pipeline must never go through this function. The loop is trivial. The judgement about what may be repeated is not.
