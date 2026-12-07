---
title: "Triage a Fleet From Its Health Reports"
date: 2026-10-06T09:00:00-07:00
difficulty: "Medium-hard. Parse, classify, deduplicate, then ration. An hour, in stages"
tags: ["Coding", "Practical", "Parsing", "Deduplication", "State Machine"]
summary: "Turn a noisy feed of hardware error events into a short list of tickets. Clean the input, map each code to a category and an action, fold repeats into one ticket per burst, and cap how many drains one rack may have. Four small stages, each with one decision that matters."
mermaid: true
draft: false
---

## The question

You are given a small multi-file project and a CSV of error events from GPU nodes. Each row has a timestamp, node, rack, source, error code and message. The file is messy on purpose: a blank line, rows with missing fields, a bad timestamp, lower-case codes, stray spaces, and rows out of time order. Build the triage in four stages.

1. **Parse.** Load the events, cleaned and sorted by time. Report the line numbers you rejected.
2. **Classify.** Map a code to a category and an action: `drain`, `review` or `watch`. Rules are an ordered table and the first match wins.
3. **Deduplicate.** One open ticket per `(node, category)`. A repeat within 30 minutes of the last event bumps the count. A longer gap opens a new ticket. A `watch` event opens nothing until there are three, and then it becomes a drain ticket.
4. **Budget.** At most N active drain tickets per rack. Extra ones are still created, but marked deferred.

## Explain it to a ten-year-old

A school office on a bad morning. Notes arrive from every classroom. First you throw the unreadable ones in a tray and count them. Then you sort each note: "broken window" needs the caretaker now, "squeaky door" just gets written down, "flickering light" is ignored until it has happened three times. If the same classroom sends the same note five times in ten minutes, that is one job with a five next to it, not five jobs. And the caretaker may only close one classroom per corridor at a time, so the second broken window on the same corridor goes on a waiting list.

```mermaid
flowchart LR
  csv[Raw events] --> parse[Parse and sort<br/>count the rejects]
  parse --> cls[Classify<br/>first rule wins]
  cls --> dup{Open ticket for<br/>node and category<br/>within the window?}
  dup -- yes --> bump["count + 1"]
  dup -- no --> w{Watch action?}
  w -- "yes, fewer than 3" --> hold[Remember, no ticket]
  w -- "no, or third one" --> open[Open a ticket]
  open --> bud{Drain, and rack<br/>at its cap?}
  bud -- yes --> dfr[Mark deferred]
```

A tiny run, times in minutes, window 30, one drain per rack:

| Time | Node, rack | Code | What happens |
|---|---|---|---|
| 0 | a01, rack1 | XID79 | ticket 1, drain, rack1 budget used |
| 2 | b01, rack2 | ECC_CE | watch, 1 of 3, no ticket |
| 5 | a01, rack1 | xid79 | upper-cased, same burst, ticket 1 count is 2 |
| 10 | a02, rack1 | XID79 | ticket 2, drain, deferred: rack1 is at its cap |
| 12 | b01, rack2 | ECC_CE | watch, 2 of 3 |
| 20 | b01, rack2 | ECC_CE | third: ticket 3, drain, count 3, first seen at 2 |
| 45 | e01, rack5 | XID13 | ticket 4, falls to the generic Xid rule, review |
| 80 | a01, rack1 | XID79 | 75 minutes after the last: new ticket 5, deferred |

Eight events, five tickets, two of them waiting.

## The trick

Give every stage one job and one piece of state, and do not let them leak into each other. The parser knows nothing about tickets. The classifier is a pure function of the code. The ticket book holds three dictionaries: the latest ticket per `(node, category)`, the recent watch times per `(node, category)`, and the drains granted per rack. Sort by time before stage 3, because "within 30 minutes of the last event" has no meaning on shuffled input.

## The steps

**Stage 1, parse.** Use the `csv` module, skip the header, strip every field, upper-case the code. A row with the wrong number of fields, an empty node or code, or a timestamp that does not parse is rejected by line number. A blank line is not an error. Sort at the end.

**Stage 2, classify.** A list, not a dictionary, because order is the point. The specific Xid rules must sit above the generic one.

```python
import re

RULES = [                                  # first match wins, so order matters
    (r"^XID79$", "gpu_off_bus", "drain"),
    (r"^XID48$", "ecc_double_bit", "drain"),
    (r"^ECC_CE$", "ecc_corrected", "watch"),
    (r"^XID\d+$", "xid_other", "review"),
]
WATCH_LIMIT = 3

def classify(code):
    for pattern, category, action in RULES:
        if re.match(pattern, code):
            return category, action
    return "unknown", "review"
```

**Stages 3 and 4, the ticket book.** Timestamps here are plain seconds to keep the code short.

```python
from collections import defaultdict

class TicketBook:
    def __init__(self, window=1800, max_drains_per_rack=1):
        self.window, self.cap = window, max_drains_per_rack
        self.tickets = []
        self.open = {}                     # (node, category) -> latest ticket
        self.watch = defaultdict(list)     # (node, category) -> recent timestamps
        self.drains = defaultdict(int)     # rack -> drains granted

    def ingest(self, ts, node, rack, code):   # events must arrive in time order
        category, action = classify(code)
        key = (node, category)
        ticket = self.open.get(key)
        if ticket and ts - ticket["last"] <= self.window:
            ticket["count"] += 1           # same burst: count it, stay quiet
            ticket["last"] = ts
            return None
        first, count = ts, 1
        if action == "watch":
            seen = self.watch[key]
            if seen and ts - seen[-1] > self.window:
                seen.clear()               # the old run went cold
            seen.append(ts)
            if len(seen) < WATCH_LIMIT:
                return None
            first, count, action = seen[0], len(seen), "drain"
            seen.clear()
        ticket = {"node": node, "rack": rack, "category": category, "action": action,
                  "first": first, "last": ts, "count": count, "deferred": False}
        if action == "drain":
            if self.drains[rack] >= self.cap:
                ticket["deferred"] = True  # over the rack budget: park it
            else:
                self.drains[rack] += 1
        self.tickets.append(ticket)
        self.open[key] = ticket
        return ticket
```

Parsing is O(n log n) for the sort. Each `ingest` is O(rules), a constant. Space is O(tickets + distinct node and category pairs).

**The follow-ups.** A deferred ticket must be promoted when a drain on that rack finishes: keep a queue of deferred tickets per rack and lower the rack count on completion. At millions of events a day, as a stream, `open` and `watch` grow without limit: evict keys whose last event is older than the window. The collector delivers the same event twice: you need an idempotency key, such as a hash of timestamp, node and code. A cap across the whole cluster: one more counter, checked beside the rack one.

**The 60 minutes.** Five to read the data file and run the tests. Ten to plan and ask the question that changes the code: is the window measured from the first event of a burst or the last? Thirty to code, one checkpoint at a time. Ten to test and fix. Five for follow-ups. While typing, say the invariant: one ticket per burst, and `count` is every event in that burst.

## The template

```python
for event in sorted(CLEAN(raw), key=TIME):
    category, action = CLASSIFY(event)           # pure, ordered rules
    key = DEDUP_KEY(event, category)
    if key in open and event.time - open[key].last <= WINDOW:
        open[key].count += 1                     # fold into the burst
        continue
    item = OPEN_NEW(event, category, action)
    item.deferred = OVER_BUDGET(item)            # ration the expensive action
    open[key] = item
```

Alert deduplication in an on-call system, grouping crash reports by signature, collapsing repeated log lines: the same pipeline with different keys.

## In GPU infrastructure

This is my day job in miniature. A GPU that falls off the bus logs the same line every few seconds until someone acts, and a naive pipeline turns that into hundreds of tickets for one fault. Corrected memory errors are normal one at a time and a warning in a cluster, which is what the watch rule is for. The rack budget exists because a shared fault, such as a cooling problem or a bad power shelf, makes every node in the rack report at once, and draining all of them together is rarely the right first move. The rule table order is not a detail either. Put the generic Xid rule first and the most serious fault in the fleet is filed as "review".

## What I am listening for

- **Dedup before sorting.** Out-of-order rows open two tickets for one burst.
- **Rule order.** If the generic pattern is above the specific ones, show me the test that catches it.
- **Window from first or last.** Both are defensible. Not asking is the mistake.
- **Deferred tickets that use budget.** Then one rack fills its own cap with tickets that are not draining anything.

{{< remember >}}
- **Clean, sort, classify, dedup, ration.** One job per stage.
- **First matching rule wins.** Specific above generic.
- **Key by `(node, category)`.** Measure the gap from the last event.
- **Watch means count first.** Three becomes a ticket.
- **Over budget is deferred, not dropped.**
{{< /remember >}}

## Go deeper

- [Parse a GPU Log](/teach/coding/gpu-log-parser/) and [Drain Nodes Within a Budget](/teach/coding/drain-budget/), stages 1 and 4 as their own exercises.
- [GPU Fault Taxonomy](/teach/gpu-ai/gpu-fault-taxonomy/), for which faults deserve which action.
- [NVIDIA Xid errors](https://docs.nvidia.com/deploy/xid-errors/), the reference for the codes.

**With AI on the table.** Let the assistant write the CSV loader, then read every line of it: does it strip, does it count the header as line 1, does it reject or crash? Write the ticket book yourself. When I add "the window is from the first event, not the last", I want you to know which single line changes, and you only know that if the state is yours.
