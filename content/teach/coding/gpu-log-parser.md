---
title: "Parse a GPU Log"
date: 2026-09-28T09:00:00-07:00
difficulty: "Easy to medium. No algorithm, all care"
tags: ["Coding", "Practical", "Parsing", "Hash Map", "Logs"]
summary: "Read a health log line by line and report which GPUs are bad and why. The hard part is not the parsing. It is deciding what to do with the lines that do not parse, and saying so before you type."
mermaid: true
draft: false
---

## The question

A health agent writes one line per reading. Each line has a timestamp, a host, a GPU index and exactly one reading:

```
09:00 host=n1 gpu=3 xid=79
09:00 host=n1 gpu=3 temp_c=91.5
```

Write `find_bad_gpus(lines, max_temp_c=85.0)`. It returns two things. First, a dictionary from `(host, gpu)` to a sorted list of reasons: `"xid <n>"` for each distinct Xid seen on that GPU, and `"overheat"` if any temperature was strictly above the limit. Second, a count of the lines you had to skip because they were blank, garbled, or carried a reading you do not understand. Healthy GPUs do not appear at all.

## Explain it to a ten-year-old

You are the school nurse with a pile of notes from teachers. Each note names a child and one thing: "Sam, cough" or "Sam, temperature 39". Some notes are torn or blank. You keep one card per child and write each new complaint on it once, however many notes repeat it. Torn notes go in a tray, and you count the tray at the end so nobody thinks you lost them. Children with no complaints get no card.

```mermaid
flowchart LR
  line[One log line] --> ok{Matches the<br/>pattern?}
  ok -- no --> skip["skipped + 1"]
  ok -- yes --> key{Which reading?}
  key -- xid --> x[Add xid N to the<br/>set for this GPU]
  key -- temp_c --> t{Above the limit?}
  t -- yes --> hot[Add overheat]
  t -- no --> fine[Nothing to record]
  key -- other --> skip
  style skip fill:#fed7aa,stroke:#ea580c
```

A tiny run, with the limit at 85.0:

| Line | What happens |
|---|---|
| `09:00 host=n1 gpu=3 xid=79` | `(n1, 3)` gets `xid 79` |
| `09:00 host=n1 gpu=3 temp_c=91.5` | `(n1, 3)` gets `overheat` |
| `09:01 host=n1 gpu=3 xid=79` | already in the set, nothing changes |
| `09:01 host=n2 gpu=3 temp_c=85.0` | exactly at the limit, fine, and a different GPU from `(n1, 3)` |
| `garbage here` | skipped, count is 1 |

Result: `{("n1", 3): ["overheat", "xid 79"]}` and `1`.

## The trick

One pass, one dictionary of sets, one counter. The key is the pair `(host, gpu)`, because GPU 3 exists on every host. The value is a set, because the same error repeated a thousand times is still one reason. Every line ends in exactly one of three places: recorded, read and found healthy, or counted as skipped. If you can say which of the three each line goes to, the code writes itself.

## The steps

**Stage 1, the minimal correct version.** Match each line against one strict pattern. Collect Xid reasons into a set per GPU. Sort the sets at the end.

**Stage 2, the extension.** Add the temperature reading and the skipped count. This is where the decisions live: a temperature that is not a number is a skipped line, an unknown key is a skipped line, and the comparison is strict.

```python
import re
from collections import defaultdict

LINE = re.compile(r"^(\S+) host=(\S+) gpu=(\d+) (\w+)=(\S+)$")

def find_bad_gpus(lines, max_temp_c=85.0):
    reasons = defaultdict(set)
    skipped = 0
    for raw in lines:
        m = LINE.match(raw.strip())
        if not m:
            skipped += 1
            continue
        _ts, host, gpu, key, value = m.groups()
        who = (host, int(gpu))
        if key == "xid" and value.isdigit():
            reasons[who].add(f"xid {value}")
        elif key == "temp_c":
            try:
                hot = float(value) > max_temp_c
            except ValueError:
                skipped += 1
                continue
            if hot:
                reasons[who].add("overheat")
        else:
            skipped += 1
    return {who: sorted(r) for who, r in reasons.items()}, skipped
```

Time O(n) in the number of lines, plus a small sort per bad GPU. Space O(bad GPUs times distinct reasons), not O(lines).

**Stage 3, the scale follow-up.** "The file is 50 GB." The code already copes, and you should say why: it iterates, it never calls `len` or indexes, so `lines` can be an open file or a generator, and memory grows with the number of bad GPUs only. Then the interviewer adds a time window: "only errors in the last ten minutes". Now you must parse the timestamp, and a set is no longer enough. Keep the latest timestamp per reason, `reasons[who][reason] = ts`, and drop entries older than the window when you report.

**The 45 minutes.** Five to restate the problem and name the edge cases out loud. Twenty to code. Ten to run it, fix it and add one test of your own. Ten for complexity and the follow-up. While typing, say the decision you are making on each branch: "a bad temperature value is a skipped line, not a crash, and not a silent pass".

## The template

```python
state = defaultdict(set)              # STATE: what you keep per KEY
skipped = 0
for raw in lines:
    record = PARSE(raw)               # strict: returns None if the line is not well formed
    if record is None:
        skipped += 1                  # count it, never crash, never hide it
        continue
    key = KEY(record)                 # the identity, usually a tuple
    if INTERESTING(record):
        state[key].add(REASON(record))
return REPORT(state), skipped
```

Count words per file, count errors per service, group failed logins per user: the same loop. What changes is the pattern, the key and what counts as interesting.

## In GPU infrastructure

This is the first twenty lines of every fleet health tool I have written. The kernel log on a GPU host carries Xid lines, the management controller carries temperatures, and both are noisy and repeated. The first thing a triage service does is collapse a flood of identical lines into one fact per GPU. The skipped counter is not decoration. When an agent changes its log format, the parser does not crash and does not go quiet. The skipped number jumps, and that jump is the alert.

## What I am listening for

- **Keying by GPU index alone.** GPU 3 on two hosts is two GPUs. The key is a pair.
- **Crashing or passing silently on a bad line.** `float("hot")` raises. Catch it and count it.
- **`>=` where the question said strictly above.** Exactly at the limit is fine. Say it, then test it.
- **`line.split("=")` and hope.** A loose parse accepts garbage. A strict pattern rejects it in one place.
- **Sorting strings and calling it numeric.** `"xid 109"` sorts before `"xid 79"`. Fine if you say so, a bug if you did not notice.

## Where it leads

- [Triage a Fleet From Its Health Reports](/teach/coding/fleet-triage/): the same parse, then classification, deduplication and a budget.
- [Fire Alerts From a Metrics Stream](/teach/coding/metrics-alerts/): what to do when the reading must stay bad for a while before it counts.

{{< remember >}}
- **Key by `(host, gpu)`.** The index alone is not an identity.
- **Set per key.** A repeated error is one reason.
- **Every line goes somewhere.** Recorded, healthy, or counted as skipped.
- **Strictly above means `>`.** Test the exact boundary.
- **Iterate, never index.** Then a 50 GB file is the same code.
{{< /remember >}}

## Go deeper

- [Python `re` module](https://docs.python.org/3/library/re.html), for anchors, groups and `match` against `search`.
- [NVIDIA Xid errors](https://docs.nvidia.com/deploy/xid-errors/), the list of what each number means.
- [GPU Fault Taxonomy](/teach/gpu-ai/gpu-fault-taxonomy/), for which Xids are a drain and which are noise.

**With AI on the table.** The assistant writes this parser in seconds, and usually with `split`. I ask you to feed it a line with two equals signs, a blank line and a temperature of `nan`, and tell me what comes out before you run it. Then I ask where the skipped count goes in production. The code is cheap. Knowing which lines it quietly mishandles is the job.
