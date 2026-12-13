---
title: "Project Coloured Segments onto a Line"
date: 2026-12-01T09:00:00-08:00
difficulty: "Medium to hard. A sweep with a heap, and one line that decides whether the loop ever ends"
tags: ["Coding", "Practical", "Sweep Line", "Heap", "Intervals"]
summary: "Coloured horizontal segments hang at different heights. Looking up from the x-axis, which colour do you see at each point? Sort the cut points, keep the live segments in a min-heap on height, and read the top of the heap for every strip. Then the follow-up: what changes at 50 to 100 million segments."
mermaid: true
draft: false
---

## The question

We are building a 2D rendering utility in Python. You are given coloured horizontal line segments, each one `(x1, x2, y, color)`. Design and implement a clean API that computes their visible projection onto the x-axis (y = 0).

```
Input:  [(0, 4, 4, "Blue"), (1, 3, 2, "Yellow"), (2, 7, 3, "Green")]
Output: [(0, 1, 0, "Blue"), (1, 3, 0, "Yellow"), (3, 7, 0, "Green")]
```

The follow-up comes with ten minutes left: there are now 50 to 100 million segments. What limit does your code hit, and what do you change?

## Explain it to a ten-year-old

Lie on the floor and look straight up. Coloured ribbons are strung across the room at different heights. Where two ribbons hang over the same bit of floor, you only see the lower one. Walk along the floor from left to right and call out the colour above you every time it changes.

```mermaid
flowchart TB
  s["sort segments by x1<br/>sort every x1 and x2 into cut points"] --> n{"next strip<br/>left to right?"}
  n -- no --> out["return the pieces"]
  n -- yes --> push["push every segment<br/>that has started"]
  push --> pop["pop the top while<br/>it has already ended"]
  pop --> top{"heap empty?"}
  top -- yes --> n
  top -- no --> vis["top of heap is visible:<br/>extend the last piece<br/>or start a new one"]
  vis --> n
  style vis fill:#fed7aa,stroke:#ea580c
```

On the example the cut points are 0, 1, 2, 3, 4, 7. That makes five strips.

- Strip 0 to 1. Blue has started. Blue is the only one, so Blue.
- Strip 1 to 2. Yellow starts at height 2, below Blue at 4. Yellow.
- Strip 2 to 3. Green starts at height 3. Yellow is still the lowest. Extend Yellow.
- Strip 3 to 4. Yellow ended at 3, so it leaves. Green at 3 is below Blue at 4. Green.
- Strip 4 to 7. Blue ended at 4, but it is buried under Green and nobody looks at it. Extend Green.

## The trick

The visible colour can only change where some segment starts or ends. So cut the x-axis at every `x1` and `x2`. Between two neighbouring cuts nothing changes, and the strip has one question: of the segments covering it, which has the smallest `y`? A min-heap answers that in O(log n).

A heap has no cheap way to remove from the middle, so do not try. Leave an ended segment in the heap until it reaches the top, and pop it then. That is lazy deletion, and it is safe because only the top is ever read.

Ask before typing. Which side wins, the smaller `y` or the larger? Here the smaller. What happens on equal `y`? I take the earlier input. Are the ends half-open, so `[0, 4)` and `[4, 7)` touch without overlapping? Yes. Are coordinates integers? No, treat them as numbers. With small integers you could paint an array cell by cell, and that last answer rules it out.

## The steps

**Stage 1. The slow version you can trust.** For each strip, scan every segment and keep the lowest one that covers it. O(n²). Keep it: it becomes the judge for the fast version.

```python
def brute_force(segments):
    xs = sorted({x for x1, x2, _, _ in segments if x1 < x2 for x in (x1, x2)})
    out = []
    for left, right in zip(xs, xs[1:]):
        best = None
        for i, (x1, x2, y, color) in enumerate(segments):
            if x1 <= left and right <= x2 and (best is None or (y, i) < best[:2]):
                best = (y, i, color)
        if best:
            if out and out[-1][1] == left and out[-1][3] == best[2]:
                out[-1][1] = right
            else:
                out.append([left, right, 0, best[2]])
    return [tuple(p) for p in out]
```

**Stage 2. The sweep.**

1. Drop empty segments (`x1 >= x2`). Sort the rest by `x1`. Collect every cut point, sorted, without repeats.
2. For each strip `[left, right)`, push every segment whose `x1` is at or before `left`. Advance `pos` as you push.
3. Pop the top of the heap while its `x2` is at or before `left`.
4. If the heap is not empty, its top is what you see on this strip. If the last piece touches this strip and has the same colour, extend it. Otherwise start a new piece.

```python
import heapq


def visible_projection(segments):
    """Sweep left to right. O(n log n) time, O(n) space."""
    # 1. Drop empty segments; sort by x1; collect every cut point.
    items = sorted(
        (x1, x2, y, i, color)
        for i, (x1, x2, y, color) in enumerate(segments)
        if x1 < x2
    )
    xs = sorted({x for x1, x2, *_ in items for x in (x1, x2)})

    heap = []      # (y, index, x2, color): lowest y on top, index breaks ties
    pos = 0        # next item not yet pushed
    pieces = []    # [x_start, x_end, 0, color]

    for left, right in zip(xs, xs[1:]):
        # 2. Push every segment that has started.
        while pos < len(items) and items[pos][0] <= left:
            x1, x2, y, i, color = items[pos]
            heapq.heappush(heap, (y, i, x2, color))
            pos += 1                      # forget this and the loop never ends
        # 3. Lazy delete: ended segments leave only when they reach the top.
        while heap and heap[0][2] <= left:
            heapq.heappop(heap)
        # 4. Top of the heap is visible on [left, right); empty heap is a gap.
        if heap:
            color = heap[0][3]
            if pieces and pieces[-1][1] == left and pieces[-1][3] == color:
                pieces[-1][1] = right     # same colour, touching: extend
            else:
                pieces.append([left, right, 0, color])
    return [tuple(p) for p in pieces]
```

The invariant: after step 3, the top of the heap is the lowest segment that covers the current strip. Every segment is pushed once and popped at most once, so the cost is O(n log n) time and O(n) space. The index in the heap tuple breaks ties on `y` in favour of the earlier input.

**Stage 3. Test it.** The prompt's example first, traced by hand as above. Then one line each: no segments, an empty segment, two segments at the same height, a gap, two touching pieces of one colour that must merge, float coordinates, and a segment that ends while buried under another. Last, 2,000 small random inputs with a fixed seed, asserting the sweep and the brute force agree.

**Stage 4. The follow-up: 50 to 100 million segments.** Start with what breaks. It is memory: the sorted list and the list of cut points hold every segment at once. Then three changes, in this order.

- **Stream the sweep.** The heap only needs the segments that are live at the current x. Read sorted input from disk, write pieces to disk as they close, and memory drops from "all segments" to "the most that overlap at one x".
- **Sort outside memory.** The sweep needs input ordered by `x1`. Sort chunks that fit in memory, write each to disk, and merge the chunks. That is an external merge sort.
- **Split the x-axis.** Cut the axis into ranges and give each range to a worker. A segment that crosses a border goes to both sides, clipped. Each worker runs the same sweep. At each border, join the two neighbouring pieces if they have the same colour.

## The template

```python
events = SORTED(STARTS)
heap, pos = [], 0
for left, right in NEIGHBOURING(CUT_POINTS):
    while pos < len(events) and STARTED(events[pos], left):
        heappush(heap, (PRIORITY, TIE_BREAK, END, PAYLOAD)); pos += 1
    while heap and ENDED(heap[0], left):
        heappop(heap)                            # lazy delete, top only
    if heap:
        EMIT(left, right, heap[0])               # merge with the last piece if same
```

The capitals change and the loop stays. Priority by smallest `y` gives this problem. Priority by largest height gives the skyline. Counting the heap size in place of reading its top gives [Meeting Rooms](/teach/coding/meeting-rooms/). The merge test at the end is the one from [Merge Intervals](/teach/coding/merge-intervals/).

## In GPU infrastructure

A node's calendar has the same shape. Several things claim the same node over overlapping time ranges: a customer reservation, a firmware window, a repair hold. Each has a priority, and a status page shows one state per moment. Time is the x-axis, priority is the height, and "what state is this node in between 02:00 and 03:00" is the top of the heap for that strip.

## What I am listening for

- Whether you ask about data types. "Floats too" is the answer that kills the paint-an-array solution.
- Whether the output matches the example. The example has four fields, with a 0 in the third place.
- Whether `pos += 1` is on the page. A trace of step 2 with `pos` written down finds a missing one in under a minute.
- Whether you trace the example you were given, all the way to the last strip.
- Whether your answer on scale starts with what breaks, then gives the changes in order.

{{< remember >}}
- **Cut at every start and end.** Nothing changes inside a strip.
- **Min-heap on (y, index).** The top is what you see. The index breaks ties.
- **Lazy delete.** Pop ended segments only when they reach the top.
- **Merge touching pieces of one colour.** Same test again at shard borders.
- **At scale: stream, external sort, split the axis.** The heap holds only live segments.
{{< /remember >}}

## Go deeper

- [heapq in the Python docs](https://docs.python.org/3/library/heapq.html), including the note on tuples and tie-breaking entries.
- [Sweep line algorithm](https://en.wikipedia.org/wiki/Sweep_line_algorithm) on Wikipedia, for the general idea.
- [External sorting](https://en.wikipedia.org/wiki/External_sorting) on Wikipedia, for the sort that does not fit in memory. The merge step is [Merge K Sorted Lists](/teach/coding/merge-k-sorted-lists/).

**With AI on the table.** The assistant writes this sweep quickly and usually gets the heap right. I ask you two things about what it wrote. Where does a segment that has ended leave the heap, and is it safe that some never leave? And what does it return for two touching segments of the same colour? Then I ask for the brute force and the random test. That part is worth delegating, as long as you read the checker before you trust it.
