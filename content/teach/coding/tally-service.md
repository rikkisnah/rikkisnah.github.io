---
title: "Build a Tally Service"
date: 2026-09-20T09:00:00-07:00
difficulty: "Medium. A windowed counter, then threads, then bounded memory"
tags: ["Coding", "Practical", "Sliding Window", "Concurrency", "Design"]
summary: "Count events per key over the last N seconds. You are handed working code with one bug in the expiry helper, and you build the counter in stages: record and count, thread safety, busiest keys, then storage that does not grow with traffic. It is a rate limiter's engine, written with an operator's eye on time, locks and memory."
mermaid: true
draft: false
---

## The question

A service counts events per key (an endpoint, a host, a user) over a sliding window of the last `window` seconds. Callers record events and ask for the current count, from several threads.

The rule: an event at time `ts` is inside the window ending at `now` if `now - ts < window`. An event exactly `window` seconds old is already out.

You are given a small codebase: a clock module with a real clock and a fake one, a one-line expiry helper, stubs for the counter, and a test file. One provided test fails before you write anything. The stages are: fix the helper, build `record` and `count`, make it safe for threads, add `top(k)`, then change the storage so memory does not grow with the number of events.

## Explain it to a ten-year-old

A shop wants to know how many people came in during the last ten minutes. The doorman writes the time on a slip for each person and stacks the slips, oldest at the bottom. When asked, he pulls slips older than ten minutes off the bottom and counts what is left.

On a busy day the stack is enormous. So he changes method: one slip per minute, with a tally on it. Ten slips at most, however many people come. He has lost the exact second of each arrival, and kept what matters.

```mermaid
flowchart LR
  rec["record key"] --> q["deque for key<br/>timestamps, oldest first"]
  cnt["count key"] --> ev["pop from the left while<br/>now - ts >= window"]
  ev --> len["length of deque"]
  q --> ev
  len --> top["top k<br/>highest counts"]
  q -. "stage 4" .-> b["one bucket per second<br/>second + count"]
  style b fill:#fed7aa,stroke:#ea580c
```

Window 10. Events for key `a` at times 0, 3 and 9. At time 9 the count is 3. At time 10 the event from time 0 is exactly 10 old, so it is out: count 2. At time 13 the event from 3 goes too: count 1.

## The trick

Events for one key arrive in time order, so the oldest is always at the left of a deque. Expiry is "pop from the left until the left one is fresh". Each event is appended once and popped once, so the work is constant per event however long you run.

And pass the clock in. A counter that calls `time.time()` itself can only be tested by sleeping. A counter that calls `clock.now()` is tested with a fake clock you advance by hand.

## The steps

**Stage 0. Run the tests, fix the helper.** One provided test fails: an event exactly `window` old is still counted. Read the rule again, then the helper. It says `>` where the rule needs `>=`.

```python
def is_expired(ts, now, window):
    """True if an event at `ts` is outside the window that ends at `now`."""
    return now - ts >= window
```

Say why the other provided tests passed: none of them sat exactly on the boundary. Boundary bugs hide from every test that is not about the boundary.

**Stages 1 to 3. Record, count, lock, top.**

```python
import heapq
import threading
from collections import defaultdict, deque
class Tally:
    """Events per key over the last `window` seconds. `clock` has a now() method."""
    def __init__(self, window, clock):
        self.window = window
        self.clock = clock
        self._events = defaultdict(deque)       # key -> timestamps, oldest first
        self._lock = threading.Lock()
    def _evict(self, key, now):
        q = self._events[key]
        while q and is_expired(q[0], now, self.window):
            q.popleft()
        return q
    def record(self, key):
        with self._lock:
            self._events[key].append(self.clock.now())
    def count(self, key):
        with self._lock:
            return len(self._evict(key, self.clock.now()))
    def top(self, k):
        """The k keys with the highest current counts, ties by smaller key, zeros left out."""
        with self._lock:
            now = self.clock.now()
            counts = []
            for key in list(self._events):
                n = len(self._evict(key, now))
                if n:
                    counts.append((key, n))
        return [key for key, _ in heapq.nsmallest(k, counts, key=lambda kv: (-kv[1], kv[0]))]
```

Stage 1 is the code without the lock. Stage 2 adds one lock around every touch of shared state. The clock read sits inside the lock in `record`, so timestamps enter each deque in order. Stage 3 is `top`: evict, collect the non-zero counts under the lock, and rank outside it. `nsmallest` with the key `(-count, key)` gives highest count first and the smaller key on a tie. `record` is O(1). `count` is amortised O(1). `top` is O(K log k) for K keys.

**Stage 4. Bounded memory.** The weakness of the deque of timestamps: a hot key stores every event. A million events a second for sixty seconds is sixty million numbers for one key. Store one `[second, count]` bucket per second instead.

```python
class BucketTally:
    """Same answers for whole-second timestamps. Memory per key is bounded by the window."""
    def __init__(self, window, clock):
        self.window = window
        self.clock = clock
        self._buckets = defaultdict(deque)      # key -> deque of [second, count]
        self._lock = threading.Lock()
    def record(self, key):
        with self._lock:
            sec = int(self.clock.now())
            q = self._buckets[key]
            if q and q[-1][0] == sec:
                q[-1][1] += 1
            else:
                q.append([sec, 1])
    def count(self, key):
        with self._lock:
            now_sec = int(self.clock.now())
            q = self._buckets[key]
            while q and now_sec - q[0][0] >= self.window:
                q.popleft()
            return sum(c for _, c in q)
```

At most `window` buckets per key. The price is one-second resolution, and `count` now sums up to `window` small numbers. Keep a running total per key if that matters.

**What is still wrong, said out loud.** One lock serialises everything. If it shows up as contention, shard the keys across several locks by hash. Idle keys are only cleaned when someone reads them, so a million keys that were touched once stay for ever. Add a periodic sweep. And what would I alert on? The number of keys, the total number of buckets, and time spent waiting for the lock.

**The 45 to 60 minutes.** Five to read the code and run the tests. Five on the helper. Ten for record and count. Five for the lock, with a test that hammers `record` from several threads and checks the total. Ten for `top`. Ten for buckets. Keep five for follow-ups. Say the contract each time: "inside means strictly less than window".

## The template

```python
class WINDOWED:
    def __init__(self, WINDOW, CLOCK):           # the clock is injected
        self.store = defaultdict(deque)          # key -> items in time order
        self.lock = threading.Lock()
    def write(self, key):
        with self.lock:
            APPEND_OR_MERGE(self.store[key], self.clock.now())   # raw event, or a bucket
    def read(self, key):
        with self.lock:
            EVICT_LEFT_WHILE_EXPIRED(self.store[key])            # the boundary rule lives here
            return AGGREGATE(self.store[key])                    # len, sum, max
```

A rate limiter is this with one more line: refuse the call when the count has reached the limit. See [Design a Rate Limiter](/teach/systems/design-a-rate-limiter/) for the system around it. The eviction loop is the one in [Watch a GPU Error Log](/teach/coding/gpu-error-log-watcher/), and the deque discipline is [Sliding Window Maximum](/teach/coding/sliding-window-maximum/).

## In GPU infrastructure

"How many correctable memory errors has this GPU had in the last hour" is a tally. So is "how many times has this host failed its health check today", which decides whether it goes back in the pool or to repair. The bucket version is what runs in practice, because a flapping link can emit thousands of events a second and the monitoring agent must not eat the host's memory while reporting that the host is sick. The boundary rule matters too: an alert that fires at "five in five minutes" needs everyone to agree whether the event exactly five minutes old still counts.

## What I am listening for

- Whether you run the tests before reading everything. The failing test points at the bug faster than your eyes do.
- Whether you can state the boundary contract in one sentence and tell me which test proves it.
- Whether `top` iterates the dict while another thread writes to it. Take the lock, or copy the keys.
- Whether the tests sleep. With a fake clock they should run in milliseconds.

{{< remember >}}
- **Deque per key.** Append right, evict left, each event touched twice.
- **The boundary is the contract.** `now - ts < window` is inside. Test the edge.
- **Inject the clock.** Tests advance time by hand.
- **One lock first.** Shard it when you can show contention.
- **Buckets bound memory.** Per second, not per event.
{{< /remember >}}

## Go deeper

- The classic small version: [Design Hit Counter](https://leetcode.com/problems/design-hit-counter/) on LeetCode.
- [threading in the Python docs](https://docs.python.org/3/library/threading.html), for `Lock` and the `with` form.
- [time.monotonic](https://docs.python.org/3/library/time.html#time.monotonic), the clock to use for intervals because it never goes backwards.

**With AI on the table.** The first stage is often fenced off: find the bug yourself. After that the assistant can write the class, and it will usually put the lock in. I ask where the lock is not: is the clock read inside it, is `top` iterating a dict that another thread is growing. Then I ask you to have it write the thread test, and I watch whether you read what the test asserts.
