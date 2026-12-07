---
title: "Time Based Key-Value Store"
date: 2026-09-02T09:00:00-07:00
difficulty: "Medium. A design question with a binary search hidden inside"
tags: ["Coding", "Binary Search", "Design", "Hash Map"]
summary: "A key-value store that remembers every old value and can answer what a key held at any moment in the past. A hash map finds the key, an append-only list holds its history in time order, and binary search finds the newest entry that is not too new."
mermaid: true
draft: false
---

## The question

Design a store with two operations. `set(key, value, timestamp)` records that the key had this value at this time. `get(key, timestamp)` returns the value the key had at that time, meaning the value from the latest `set` whose timestamp is less than or equal to the one asked for. If there is none, return an empty string. The timestamps passed to `set` only ever go up.

## Explain it to a ten-year-old

A height chart on the kitchen wall. Every birthday someone draws a line and writes the date next to it. Nobody rubs out the old lines. Later someone asks "how tall were you on the first day of school?" There is no line for that exact day. So you find the last line drawn on or before that day. That is your answer.

The store keeps one height chart per key. New lines always go on the end, so each chart stays in date order without any effort. Finding "the last line on or before this date" in an ordered list is a binary search.

```mermaid
flowchart LR
  s["set temp 70 at t1<br/>set temp 85 at t4<br/>set temp 78 at t9"] --> m["hash map<br/>key temp"]
  m --> h["history in time order<br/>t1 70, t4 85, t9 78"]
  q["get temp at t6"] --> b["binary search<br/>last time not after 6"]
  h --> b
  b --> a["t4, so answer 85"]
  style a fill:#fed7aa,stroke:#ea580c
```

Worked example. I set `temp` to 70 at time 1, 85 at time 4 and 78 at time 9. Then:

- `get("temp", 6)` returns 85. Time 4 is the latest entry not after 6.
- `get("temp", 9)` returns 78. An exact hit counts.
- `get("temp", 0)` returns the empty string. Nothing was known that early.
- `get("fan", 5)` returns the empty string. The key was never set.

## The trick

Two structures, each doing the one thing it is good at. A **hash map** gets you to the right key in constant time. Under each key, an **append-only list** holds the history. Because timestamps only go up, appending keeps the list sorted for free.

Then `get` is the question "how many entries have a timestamp less than or equal to t". That count is exactly what `bisect_right` returns. If the count is `i`, the entry you want is at index `i - 1`. If the count is zero, there is no answer.

I keep the timestamps and the values in two parallel lists. Then the binary search compares plain integers and I never have to think about how tuples of mixed types compare.

## The steps

1. Two maps from key to list: `times` and `values`.
2. `set`: append the timestamp to `times[key]` and the value to `values[key]`.
3. `get`: if the key is unknown, return `""`.
4. `i = bisect_right(times[key], timestamp)`. This is the number of entries at or before the timestamp.
5. If `i` is 0, return `""`. Otherwise return `values[key][i - 1]`.

```python
from bisect import bisect_right
from collections import defaultdict

class TimeMap:
    def __init__(self):
        self.times = defaultdict(list)         # key -> timestamps, ascending
        self.values = defaultdict(list)        # key -> values, same positions

    def set(self, key, value, timestamp):
        self.times[key].append(timestamp)
        self.values[key].append(value)

    def get(self, key, timestamp):
        times = self.times.get(key)
        if not times:
            return ""
        i = bisect_right(times, timestamp)     # entries with time <= timestamp
        return self.values[key][i - 1] if i else ""
```

`set` is O(1) amortised. `get` is O(log n) for a key with n entries. Space is O(total number of sets), because nothing is ever thrown away.

If the interviewer bans `bisect`, write the search by hand: keep `lo` and `hi`, and move `lo` right while `times[mid] <= timestamp`. What comes out is the same count.

## The template

"Latest entry at or before X" on a sorted list. Memorise which bisect answers which question.

```python
i = bisect_right(SORTED_KEYS, X)               # how many keys are <= X
if i == 0:
    return NOTHING_THAT_EARLY
return PAYLOAD[i - 1]                          # the last one at or before X

j = bisect_left(SORTED_KEYS, X)                # how many keys are < X
# SORTED_KEYS[j], if it exists, is the first one at or after X
```

The same shape answers Snapshot Array (versions instead of timestamps), Find First and Last Position of Element in Sorted Array (both bisects together), and any "which version was live at time t" lookup. The plain search is in [Binary Search](/teach/coding/binary-search/).

## In GPU infrastructure

When a training job dies at 03:12, the first question is what the host looked like at 03:12, not what it looks like now. Which firmware was on it. Which driver. Whether it was already marked degraded. A fleet inventory that only stores the current value cannot answer that, and someone ends up digging through change tickets. A per-host history, appended on every change and searched by time, answers it in one call. Real databases do the same thing under the name multi-version concurrency control: keep every version with a timestamp, and let a reader ask for the world as of a moment.

## What I am listening for

- Whether you use the fact that timestamps only go up. That is what makes append enough. If you sort on every `set`, you have not read the question.
- `bisect_right` against `bisect_left`, and the `i - 1`. Say in words what the returned number means before you subtract.
- The three empty cases: unknown key, timestamp before the first entry, exact match. Test all three.
- The follow-up: timestamps can arrive out of order. Now append is not enough. Inserting into a sorted list is O(n), so name a balanced tree or a skip list for O(log n) inserts.
- The follow-up after that: memory grows for ever. Talk about retention: keep the last N versions or the last D days, and compact the rest.

## Where it leads

- [Design a Key-Value Store](/teach/systems/design-a-key-value-store/). The system design version, where versions and timestamps come back as conflict resolution.
- [Min Stack](/teach/coding/min-stack/). Another small class where the design choice is which extra structure to keep.

{{< remember >}}
- **Hash map to the key, sorted list under it.** Two structures, two jobs.
- **Timestamps only go up, so append keeps it sorted.**
- **`bisect_right` counts entries at or before t.** The answer is at `i - 1`.
- **Zero means nothing that early.** Return the empty string.
{{< /remember >}}

## Go deeper

- [Time Based Key-Value Store](https://leetcode.com/problems/time-based-key-value-store/) on LeetCode.
- [bisect](https://docs.python.org/3/library/bisect.html) in the Python standard library. Read the two paragraphs on `bisect_left` and `bisect_right` slowly.
- [Multiversion concurrency control](https://en.wikipedia.org/wiki/Multiversion_concurrency_control) on Wikipedia, for where this idea lives in real databases.

**With AI on the table.** The assistant writes the class in seconds. I then ask for two changes: out-of-order timestamps, and a `delete(key, timestamp)` that hides the key from that time on without losing its history. Whether you reach for a tombstone entry or start deleting list items tells me if you understood that the history is the product.
