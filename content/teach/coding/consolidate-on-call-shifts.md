---
title: "Consolidate On-call Shifts"
date: 2026-12-02T09:00:00-08:00
difficulty: "Medium. A sweep line where the order of two lines decides everything"
tags: ["Coding", "Intervals", "Sweep Line", "Sorting"]
summary: "On-call shifts overlap. Turn them into a table of time ranges that do not overlap, each with the people on call in that range. Only the start and end times matter, so sort those, walk them once, and write a row every time the group changes."
mermaid: true
draft: false
---

## The question

You are given a list of on-call shifts. Shifts can overlap.

```
shifts = [(name, start, end), ...]      # end is exclusive
```

Return the timeline as a list of segments sorted by start. Each segment is the longest time range during which the set of people on call does not change, with the sorted names of that set. Leave out ranges when nobody is on call.

```
shifts = [("A", 10, 50), ("B", 20, 60), ("C", 30, 40), ("D", 30, 40)]

answer = [
    (10, 20, ["A"]),
    (20, 30, ["A", "B"]),
    (30, 40, ["A", "B", "C", "D"]),
    (40, 50, ["A", "B"]),
    (50, 60, ["B"]),
]
```

## Explain it to a ten-year-old

Lifeguards at a pool. Each one writes on a slip when they sit down and when they leave. Lay a long strip of paper along the floor for the day and draw a line across it at every time written on any slip. Between two lines next to each other nobody arrives and nobody leaves, so the group on the chairs stays the same. Walk the strip from morning to evening. At each line, first write down the stretch you just walked and who was sitting, then let people sit down or stand up.

```mermaid
flowchart LR
  s1["10 to 20<br/>A"] --> s2["20 to 30<br/>A B"]
  s2 --> s3["30 to 40<br/>A B C D"]
  s3 --> s4["40 to 50<br/>A B"]
  s4 --> s5["50 to 60<br/>B"]
  style s3 fill:#fed7aa,stroke:#ea580c
```

Four shifts, six different times: 10, 20, 30, 40, 50, 60. Six lines make five stretches, one row each.

## The trick

A sweep line. The only moments that matter are the starts and the ends, so collect them, sort them, and walk them in order. Two details carry the solution.

First, at each time, **write the segment before you apply the changes**. The segment that ends at 20 is described by who was on call before 20. B, who starts at 20, belongs to the next one.

Second, keep **a count per person**, not a set. If the same person has two shifts that overlap, the first end must not take them off call. The count goes from two to one, and they leave only at zero.

Ask three things before typing. Is the end time exclusive? Can one person appear in more than one shift? Should gaps with nobody on call appear in the output?

## The steps

1. Group the changes by time: `+1` for a name at its start, `-1` at its end.
2. Walk the times in sorted order. `active` maps each person on call to their number of open shifts. `prev` is the previous time.
3. At each time, if `active` is not empty, output the segment from `prev` to this time. If it touches the last segment and has the same names, stretch the last segment.
4. Apply the changes at this time. Remove a person whose count reaches zero.

```python
def on_call_segments(shifts):
    changes = {}                       # time -> list of (name, +1 or -1)
    for name, start, end in shifts:
        changes.setdefault(start, []).append((name, 1))
        changes.setdefault(end, []).append((name, -1))
    result = []
    active = {}                        # name -> number of open shifts
    prev = None
    for time in sorted(changes):
        if active:                     # someone was on call from prev to time
            names = sorted(active)
            if result and result[-1][1] == prev and result[-1][2] == names:
                result[-1] = (result[-1][0], time, names)   # same people: extend
            else:
                result.append((prev, time, names))
        for name, delta in changes[time]:
            active[name] = active.get(name, 0) + delta
            if active[name] == 0:
                del active[name]
        prev = time
    return result
```

**The cost, said carefully.** Let n be the number of shifts. Sorting the times is O(n log n). The output can hold up to 2n segments, and each can list up to n names, so in the worst case the output dominates at O(n²). The sort, the updates to `active`, the stored names and the size of the output are four different things, and "n log n" alone is the wrong answer.

**Trace and edge cases.** Walk the example by hand. Then these:

- `("A", 1, 2)` and `("B", 4, 5)`: two segments, and nothing for 2 to 4, because `active` was empty.
- `("A", 1, 3)` and `("B", 3, 5)`: `(1, 3, ["A"])` then `(3, 5, ["B"])`. The end is exclusive, so there is no moment with both.
- `("A", 1, 3)` and `("A", 3, 5)`: one segment, `(1, 5, ["A"])`. The group did not change at 3, so the stretch rule joins them.
- `("A", 1, 4)`, `("A", 2, 6)` and `("B", 5, 7)`: `(1, 5, ["A"])`, `(5, 6, ["A", "B"])`, `(6, 7, ["B"])`. A stays on call at 4 because the count is still one.

**The follow-ups.**

- **Each record has an employee id and a name. Return the head count and the people.** Count by id, because two people can share a name. Keep a map from id to name for the output. The head count is the size of `active`.
- **Who is on call at time t, for many queries?** Build the segments once. They are sorted and do not overlap, so binary search the start times.

```python
from bisect import bisect_right

def who_is_on_call(segments, t):
    starts = [start for start, _, _ in segments]    # build once, reuse per query
    i = bisect_right(starts, t) - 1
    if i >= 0 and t < segments[i][1]:               # end is exclusive
        return segments[i][2]
    return []
```

- **I only want the peak, and the ranges where exactly x people are on call.** The same sweep with one integer in place of the dictionary. Add up `+1` and `-1` per time first, so a shift that ends at t and one that starts at t cancel out. Track the largest count, collect the ranges where the count equals x, and join ranges that touch.
- **I only want to know when anyone is on call.** That is [Merge Intervals](/teach/coding/merge-intervals/): sort by start and stretch the last range while the next one starts at or before its end.

## The template

```python
changes = {}                             # time -> what changes at that time
for ITEM in ITEMS:
    changes[START] += ADD(ITEM)
    changes[END]   += REMOVE(ITEM)

state, prev = EMPTY, None
for time in sorted(changes):
    if state:
        EMIT(prev, time, state)          # first describe the stretch just walked
    APPLY(changes[time], state)          # then change the state
    prev = time
```

Emit, then apply. With one counter as the state this is [Meeting Rooms](/teach/coding/meeting-rooms/), where the answer is the largest value the counter reaches. With a set of names it is this lesson.

## In GPU infrastructure

Swap people for hosts and shifts for maintenance windows. Overlapping windows on one rack become a table of time ranges, each with the hosts that are out of service in that range. The row with the longest list is the worst moment for capacity. The count per host matters here as well: a host can sit in a firmware window and a cabling window at once, and it is back only when both have closed.

## What I am listening for

- The exclusive end, asked about first. It decides what happens when one shift ends as another starts.
- Emit before apply. Reverse the two and every segment has the wrong people.
- A count where a set looks tempting, and the test case that shows why.
- A complexity answer that includes the size of the output.

{{< remember >}}
- **Only starts and ends matter.** Sort them and walk once.
- **Emit, then apply.** The segment that ends here is described by the state before here.
- **Count per person.** Off call at zero, not at the first end.
- **Same people, touching ranges: stretch.** That is what makes a segment the longest it can be.
- **The output can be O(n²).** Say it apart from the sort.
{{< /remember >}}

## Go deeper

- [Merge Intervals](/teach/coding/merge-intervals/) and [Meeting Rooms](/teach/coding/meeting-rooms/), the two simpler members of the family. [Intervals](/teach/coding/intervals/) has the overview.
- [Sweep line algorithm](https://en.wikipedia.org/wiki/Sweep_line_algorithm) on Wikipedia.
- [bisect in the Python docs](https://docs.python.org/3/library/bisect.html) for the query follow-up.

**With AI on the table.** The assistant usually gets the example right. So I give it `("A", 1, 4)` and `("A", 2, 6)` and ask you, before it runs, whether A is on call at 5. A version that keeps a set says no. Then I ask you to point at the line that keeps apart a shift that ends at 3 and one that starts at 3.
