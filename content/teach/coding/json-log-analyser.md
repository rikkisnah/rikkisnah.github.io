---
title: "Analyse a JSON Log"
date: 2026-09-16T09:00:00-07:00
difficulty: "Medium. Four small parts, and the bad lines are the real test"
tags: ["Coding", "Practical", "Log Parsing", "Sliding Window", "Percentiles"]
summary: "A file with one JSON object per line, some of them broken. Parse it, count by level, rank the noisiest hosts, find hosts with a burst of errors inside a time window, and report latency percentiles. Each part is ten lines. The marks are in what you do with a bad line and an unsorted file."
mermaid: true
draft: false
---

## The question

You are given a log file. Each line should be one JSON object:

```
{"ts": "2026-09-16T14:00:01Z", "host": "gpu-r12-n03", "level": "ERROR", "event": "xid", "code": 79, "duration_ms": 12}
```

Some lines are blank, some are not JSON, some are JSON but not an object, some miss `ts`, `host` or `level`. Build four things in order:

1. Parse the lines. Return the good records and the number of bad lines. Count records by level.
2. The top `k` hosts by number of `ERROR` or `CRITICAL` records.
3. The hosts with at least `threshold` Xid events of given codes inside any window of `window_s` seconds.
4. Latency percentiles (50, 95, 99) per event type, from `duration_ms`.

## Explain it to a ten-year-old

A sack of postcards arrives from summer camp. Some are blank, some are torn, some have no name on them. First you sort the sack into two piles: readable and not. You count the unreadable pile, because "forty cards were torn" is news too. Then every question is asked of the readable pile only: who wrote most, who wrote three times in one afternoon, how long did the post usually take.

```mermaid
flowchart TB
  f["lines from the file"] --> p{"valid JSON object<br/>with ts, host, level?"}
  p -- no --> bad["malformed count + 1"]
  p -- yes --> rec["records<br/>timestamp parsed once"]
  rec --> a["count by level"]
  rec --> b["top k error hosts"]
  rec --> c["burst inside a window"]
  rec --> d["latency percentiles"]
  style bad fill:#fed7aa,stroke:#ea580c
```

Two lines in: a good one with level `"error"` and the text `oops`. Out: one record with level `ERROR`, and a malformed count of 1.

## The trick

Do all the distrust in one place. `parse_lines` is the only function that worries about bad input. It checks the shape, parses the timestamp once into seconds, and normalises the level. After it, every record is known good and the other three parts are short. Say your bad-line policy before typing: skip and count. Never crash on one line, never drop it silently.

## The steps

**Stage 1. Parse and count.** Four ways a line can be bad, each checked in order. `json.JSONDecodeError` is a subclass of `ValueError`, so one `except` covers bad JSON, a wrong shape and a bad date. `AttributeError` and `TypeError` cover a `ts` that is a number or `null`.

```python
import json, math
from collections import Counter, defaultdict, deque
from datetime import datetime
REQUIRED = ("ts", "host", "level")
def _ts(s):
    return datetime.fromisoformat(s.replace("Z", "+00:00")).timestamp()
def parse_lines(lines):
    records, bad = [], 0
    for line in lines:
        line = line.strip()
        try:
            obj = json.loads(line)                  # blank or not JSON raises
            if not isinstance(obj, dict) or any(k not in obj for k in REQUIRED):
                raise ValueError("wrong shape")
            obj["_t"] = _ts(obj["ts"])              # epoch seconds, parsed once
        except (ValueError, AttributeError, TypeError):
            bad += 1
            continue
        obj["level"] = str(obj["level"]).upper()
        records.append(obj)
    return records, bad
def count_by_level(records):
    return dict(Counter(r["level"] for r in records))
```

**Stage 2. Top hosts.** Count, then sort by count descending and host ascending, so ties come out the same every run.

```python
def top_error_hosts(records, k):
    c = Counter(r["host"] for r in records if r["level"] in ("ERROR", "CRITICAL"))
    return sorted(c.items(), key=lambda kv: (-kv[1], kv[0]))[:k]
```

**Stage 3. Burst in a window.** The catch: logs from several collectors are not in time order. Sort each host's timestamps first, then slide a deque.

```python
def drain_candidates(records, codes, threshold, window_s):
    codes = set(codes)
    per_host = defaultdict(list)
    for r in records:
        if r.get("event") == "xid" and r.get("code") in codes:
            per_host[r["host"]].append(r["_t"])
    out = []
    for host, ts in per_host.items():
        ts.sort()                                   # arrival order is not time order
        q = deque()
        for t in ts:
            q.append(t)
            while t - q[0] > window_s:              # both ends of the window count
                q.popleft()
            if len(q) >= threshold:
                out.append(host)
                break
    return sorted(out)
```

**Stage 4. Percentiles.** Nearest rank: sort the values, and the p-th percentile is the value at position `ceil(p / 100 * n)`, counting from one. It needs no special rule at the ends and always returns a value that was really measured.

```python
def latency_percentiles(records, pcts=(50, 95, 99)):
    by = defaultdict(list)
    for r in records:
        d = r.get("duration_ms")
        if isinstance(d, (int, float)) and not isinstance(d, bool):
            by[r.get("event", "unknown")].append(d)
    res = {}
    for ev, xs in by.items():
        xs.sort()
        res[ev] = {p: xs[max(1, math.ceil(p / 100 * len(xs))) - 1] for p in pcts}
    return res
```

Ten values 1 to 10: p50 is position 5, value 5. p95 is `ceil(9.5)`, position 10, value 10. Parsing is O(n). The window and the percentiles are O(n log n) for the sorts and O(n) after. Space is O(n), everything is held in memory.

**Stage 5, spoken. The file does not fit in memory.** Read line by line and keep only summaries: a `Counter` per level and per host, a deque per host for the window, and a sample or a sketch for the percentiles, since an exact percentile needs every value. The window then needs input that is at least roughly in time order, so say that too.

**The 45 minutes.** Five minutes to read and say the test list out loud: blank line, not JSON, a JSON list, a missing key, a bad date, lower-case level. Ten per part. Five to finish with complexity and the streaming answer. While typing each part, say the tie-break rule and whether the window ends are inclusive. Those are the two places a hidden test bites.

## The template

```python
good, bad = [], 0
for line in SOURCE:
    try:
        rec = DECODE(line)             # DECODE: json.loads, csv row, regular expression
        CHECK(rec)                     # CHECK: shape and required fields, raise if wrong
        NORMALISE(rec)                 # NORMALISE: parse time once, upper-case, cast
    except EXPECTED_ERRORS:
        bad += 1                       # POLICY: skip and count
        continue
    good.append(rec)
```

The same shape parses a kernel log in [Watch a GPU Error Log](/teach/coding/gpu-error-log-watcher/) and a CSV in [Query a CSV Table](/teach/coding/csv-table-query/). The window is the deque from [Sliding Window Maximum](/teach/coding/sliding-window-maximum/) without the maximum.

## In GPU infrastructure

Every fleet health pipeline starts like this. Agents on thousands of hosts emit one JSON line per event, the collectors interleave them, and something downstream must decide which hosts to drain. Part 3 is that decision in miniature: two fatal Xids on one host in five minutes means stop scheduling jobs there. The malformed count matters as much as the answer. When it jumps, an agent version has changed its format, and I want to know that before I trust any other number.

## What I am listening for

- Whether one bad line can crash your program. Feed it `[1, 2]`, which is valid JSON and not an object.
- Whether you sort before sliding the window. Without it the answer depends on arrival order.
- Whether `True` counts as a number. In Python `isinstance(True, int)` is true, so a boolean `duration_ms` slips in unless you exclude it.
- Whether ties are ordered. "Top 3" with a four-way tie must be the same three every run.

{{< remember >}}
- **Skip and count.** Bad lines are data about the system.
- **Distrust in one function.** Everything after it is short.
- **Sort before the window, and break ties on purpose.** Logs do not arrive in order.
{{< /remember >}}

## Go deeper

- The parser and its one exception: [json in the Python docs](https://docs.python.org/3/library/json.html). `Counter`, `defaultdict` and `deque` are in [collections](https://docs.python.org/3/library/collections.html).
- [Percentile on Wikipedia](https://en.wikipedia.org/wiki/Percentile) covers the nearest-rank method and the interpolating ones.

**With AI on the table.** The assistant will write all four functions faster than you can read them. So I watch what you check. Do you ask it for the test with the JSON list and the boolean latency, or do you only run the happy file? Do you notice if it used an interpolating percentile when the question said nearest rank? Reading the diff against the spec is the skill.
