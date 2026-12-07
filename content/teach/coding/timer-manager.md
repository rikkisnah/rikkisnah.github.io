---
title: "Build a Timer Manager"
date: 2026-09-18T09:00:00-07:00
difficulty: "Medium to hard. A heap first, then a timing wheel, then a wheel of wheels"
tags: ["Coding", "Practical", "Heap", "Timing Wheel", "Design"]
summary: "Millions of pending timers, each with a callback to fire when its delay runs out. Add, cancel and tick. The heap answer takes ten minutes and is correct. The timing wheel makes add and cancel constant time. The hierarchical wheel is what operating systems use. Offer them in that order."
mermaid: true
draft: false
---

## The question

Implement a timer manager that can hold millions of pending timers efficiently. Three operations:

- `add_timer(delay, callback)` returns an id. The callback fires `delay` ticks from now.
- `cancel_timer(id)` stops a timer that has not fired. It returns whether it cancelled anything.
- `tick()` moves time forward one tick and fires every timer that is now due.

## Explain it to a ten-year-old

You run the kitchen at a big party. Hundreds of dishes are cooking and each needs taking out at a different minute. One way: a list sorted by time, and you only ever look at the top. That is the heap. Another way: a wall of sixty pigeonholes, one per minute. Each dish's ticket goes in the hole for its minute. Every minute you empty one hole. No sorting at all. That is the timing wheel.

The wheel has a catch. A dish due in ninety minutes lands in the same hole as one due in thirty, because the clock goes round. So each ticket has the full time written on it, and you leave it in the hole if it is not for this lap.

```mermaid
flowchart LR
  add["add_timer<br/>delay 3"] --> slot["bucket<br/>now + 3 mod size"]
  tick["tick<br/>now + 1"] --> cur["bucket now mod size"]
  cur --> chk{"expiry == now?"}
  chk -- yes --> fire["remove, then<br/>call the callback"]
  chk -- no --> stay["leave for a<br/>later lap"]
  cancel["cancel_timer id"] --> del["id to expiry map<br/>finds the bucket"]
  style fire fill:#fed7aa,stroke:#ea580c
```

A wheel of 8 slots, now 0. Timers a (delay 1), b and c (delay 3), far (delay 11). Tick 1 fires a. Cancel b. Tick 3 looks in slot 3 and finds c and far, because 11 mod 8 is 3. It fires c only. Far waits eight more ticks and fires at tick 11.

## The trick

Start with what is true of timers and not of general priority queues: time only moves forward, one tick at a time, and most timers are cancelled before they fire (think of network timeouts). So removal must be cheap, and you never need the full sorted order, only "what is due now".

Two rules hold in every version. Remove a timer from your structures before you call its callback, because the callback may add or cancel timers. And cancelling a fired, cancelled or unknown id returns false and does nothing.

## The steps

**Stage 1. Min-heap with lazy cancel.** The heap holds `(expire_at, id)`. A dict holds `id -> callback`. Cancel deletes from the dict only. The dead heap entry is thrown away when it reaches the top.

```python
import heapq
class HeapTimers:
    def __init__(self):
        self.now = 0
        self.next_id = 1
        self.heap = []          # (expire_at, id): earliest on top, id breaks ties in add order
        self.callbacks = {}     # id -> callback; missing means fired or cancelled
    def add_timer(self, delay, callback):
        if delay < 1:
            raise ValueError("delay must be at least 1 tick")
        timer_id = self.next_id
        self.next_id += 1
        self.callbacks[timer_id] = callback
        heapq.heappush(self.heap, (self.now + delay, timer_id))
        return timer_id
    def cancel_timer(self, timer_id):
        return self.callbacks.pop(timer_id, None) is not None
    def tick(self):
        self.now += 1
        fired = 0
        while self.heap and self.heap[0][0] <= self.now:
            _, timer_id = heapq.heappop(self.heap)
            callback = self.callbacks.pop(timer_id, None)   # remove before calling
            if callback is not None:                        # None means cancelled
                callback()
                fired += 1
        return fired
```

Add is O(log n). Cancel is O(1). Tick is O(k log n) for k due timers. Say the weakness: cancelled timers sit in the heap until their time comes, so memory holds the dead as well as the living.

**Stage 2. One timing wheel.** "Can add be constant time?" An array of buckets, each a dict so that cancel is a real delete. A second dict remembers each id's expiry so cancel can find the bucket.

```python
class WheelTimers:
    def __init__(self, wheel_size=1024):
        self.size = wheel_size
        self.now = 0
        self.next_id = 1
        self.wheel = [dict() for _ in range(wheel_size)]   # bucket: id -> (expire_at, callback)
        self.expiry = {}                                   # id -> expire_at
    def add_timer(self, delay, callback):
        if delay < 1:
            raise ValueError("delay must be at least 1 tick")
        timer_id = self.next_id
        self.next_id += 1
        expire_at = self.now + delay
        self.wheel[expire_at % self.size][timer_id] = (expire_at, callback)
        self.expiry[timer_id] = expire_at
        return timer_id
    def cancel_timer(self, timer_id):
        expire_at = self.expiry.pop(timer_id, None)
        if expire_at is None:
            return False
        del self.wheel[expire_at % self.size][timer_id]
        return True
    def tick(self):
        self.now += 1
        bucket = self.wheel[self.now % self.size]
        # Snapshot the due ids: callbacks may add or cancel while we fire.
        due = [tid for tid, (expire_at, _) in bucket.items() if expire_at == self.now]
        fired = 0
        for timer_id in due:
            entry = bucket.pop(timer_id, None)             # gone: cancelled by an earlier callback
            if entry is None:
                continue
            del self.expiry[timer_id]
            entry[1]()
            fired += 1
        return fired
```

Add and cancel are O(1). Tick is O(bucket size).

**Stage 3. Long delays.** "What is wrong with one wheel?" A timer many laps away is scanned once per lap and skipped each time. With a million long timers, every tick wades through them. The fix is a hierarchy, like the hands of a clock. Level 0 has one slot per tick. A slot at level 1 covers a whole lap of level 0, and so on. A far timer waits in a coarse slot. When the lower wheel wraps, the matching coarse slot is emptied and its timers are filed again one level down. Four levels of 64 slots cover 64 to the fourth, about 16.7 million ticks, and each timer is moved at most three times before it fires. The Linux kernel used this cascading design for many years. The current kernel wheel keeps the levels and drops the cascade, giving up a little accuracy on far timers. Describe the idea, and only code it if there is time.

**Testing.** Run the same script against every version: fire, cancel twice, cancel after firing, cancel an unknown id, a timer more than one lap away, a callback that cancels a sibling and adds a child, delay zero. Then a random cross-check: feed the heap and the wheel the same operations and assert they fire the same ids on the same ticks. The heap is your reference for the wheel.

**The 45 minutes.** Five to agree the interface: is time a tick I am handed, can a callback add timers, what does cancel return. Ten for the heap with its tests. Fifteen for the wheel. Ten to talk through the hierarchy and the cost table. Five spare. Say "remove before calling" as you type that line.

## The template

```python
class SCHEDULER:
    def add(self, WHEN, WHAT):       # file under WHEN, remember id -> where it is
        ...
    def cancel(self, ID):            # LAZY (mark dead) or EAGER (delete now)
        ...
    def advance(self):               # pull everything DUE, remove first, then act
        ...
```

Three choices change: the structure ordered by time (heap, wheel, hierarchy), lazy or eager cancel, and what "due" means. Delayed job queues, cache entries with a time to live, and retry with backoff all wear it. The expiry side is the same idea as the window in [Build a Tally Service](/teach/coding/tally-service/).

## In GPU infrastructure

Every health check has a timeout, every drained host has a "come back and look" timer, and every firmware update has a deadline after which the node is declared stuck. On a large fleet that is millions of pending timers, and almost all are cancelled because the thing they guard finished on time. So cancel is the hot path, which is exactly why the wheel beats the heap in practice. The kernel's TCP stack makes the same choice for its retransmit timers.

## What I am listening for

- Whether you start with the heap. Jumping to the hierarchy and getting it wrong is worse than a correct heap and a spoken upgrade path.
- Whether the callback is removed before it is called. If not, a callback that cancels itself breaks you.
- Whether a timer more than one lap away fires once, on the right tick. Compare the absolute expiry, not the slot.
- Whether cancel on a fired or unknown id is harmless and returns false.
- Whether you can state the cost of each version without looking.

{{< remember >}}
- **Heap first.** Ten minutes, correct, O(log n) add, lazy O(1) cancel.
- **Wheel next.** Slot is expiry mod size. Store the full expiry in the bucket.
- **Remove, then call.** Callbacks may add and cancel.
- **Hierarchy for long delays.** Coarse slots cascade down when the lower wheel wraps.
- **Cross-check versions.** The simple one is the judge of the fast one.
{{< /remember >}}

## Go deeper

- [heapq in the Python docs](https://docs.python.org/3/library/heapq.html), including the notes on priority queues and removing entries.
- [Reinventing the timer wheel](https://lwn.net/Articles/646950/) on LWN explains the kernel's hierarchical wheel and why it was reworked.
- The kernel's own [timers documentation](https://docs.kernel.org/timers/index.html).

**With AI on the table.** The assistant writes a clean heap. Ask it for the wheel and it often forgets the lap problem, so a delay of eleven on an eight-slot wheel fires at tick three. I want to see you write that test before you accept the code, and I want you to be able to say which line fixes it.
