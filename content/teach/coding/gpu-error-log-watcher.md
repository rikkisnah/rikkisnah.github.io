---
title: "Watch a GPU Error Log"
date: 2026-09-15T09:00:00-07:00
difficulty: "Easy to medium. A regular expression, a counter and a sliding window"
tags: ["Coding", "Practical", "Log Parsing", "Sliding Window", "GPU"]
summary: "Read the kernel log, pick out the GPU error lines, and count them per GPU and error code. Then the interviewer asks for a rate over the last five minutes, and then for a version that follows the log live. Three small stages, each one a tool you already own."
mermaid: true
draft: false
---

## The question

The NVIDIA driver reports GPU faults to the Linux kernel log as Xid lines. One looks like this:

```
kernel: NVRM: Xid (PCI:0000:3b:00): 79, pid=0, GPU has fallen off the bus.
```

Write a Python script that reads the kernel log and prints, for each GPU and each error code, how many times it happened. Expect two extensions: raise an alert when the same GPU reports the same code several times in a short window, and make the script follow the log as new lines arrive.

## Explain it to a ten-year-old

A teacher keeps a notebook of every time someone in class is told off. Most of the notebook is other things: lunch orders, the weather. You are asked who got told off, for what, and how often. So you read every line, ignore the lunch orders, and for each telling-off you make a tally mark in a table with one row per child and reason.

Then the teacher says: "I only worry when the same child does the same thing three times in five minutes." Now each row keeps the times of its recent marks, and you rub out the ones older than five minutes before you count.

```mermaid
flowchart LR
  log["kernel log<br/>one line at a time"] --> match{"Xid line?"}
  match -- no --> skip["ignore"]
  match -- yes --> key["key = GPU address + code"]
  key --> count["Counter<br/>total per key"]
  key --> win["deque per key<br/>recent times only"]
  win --> alert["alert when the<br/>window is full"]
  style alert fill:#fed7aa,stroke:#ea580c
```

Four lines in: two `79` on GPU `3b`, one `94` on GPU `5e`, one unrelated line. The table has two rows: `(3b, 79)` with 2 and `(5e, 94)` with 1. The unrelated line left no mark.

## The trick

One regular expression with two capture groups does all the parsing: the PCI address and the code. The pair is the key. Everything after that is a dictionary keyed on the pair. A `Counter` gives totals. A `deque` of timestamps per key gives a rate, because old events leave from the left and new ones arrive on the right.

Keep the parsing in a function that takes any iterable of lines. Then a list in a test, a file, and a live pipe are all the same input.

## The steps

**Stage 1. Parse and count.**

1. Compile the pattern once. Capture the address and the number before the first comma.
2. For each line, `search` (not `match`, the prefix varies). Skip lines that do not match.
3. Add one to the counter for `(address, code)`.

```python
import re
from collections import Counter, defaultdict, deque

XID = re.compile(r"NVRM: Xid \(PCI:([0-9a-fA-F:.]+)\): (\d+),")

def parse(lines):
    """Count Xids per (pci address, code) from kernel log lines."""
    seen = Counter()
    for line in lines:
        m = XID.search(line)
        if m:
            seen[(m.group(1), int(m.group(2)))] += 1
    return seen
```

Test it before going on. Two lines the same, one different, one unrelated, one empty.

```python
sample = ["kernel: NVRM: Xid (PCI:0000:3b:00): 79, pid=0, GPU has fallen off the bus.",
          "kernel: NVRM: Xid (PCI:0000:3b:00): 79, pid=0, GPU has fallen off the bus.",
          "kernel: NVRM: Xid (PCI:0000:5e:00): 94, pid=123, Contained: SM",
          "kernel: unrelated line", ""]
c = parse(sample)
assert c[("0000:3b:00", 79)] == 2 and c[("0000:5e:00", 94)] == 1 and len(c) == 2
```

**Stage 2. Report with meaning.** The interviewer asks for output a human can act on. A small table of the codes you know, and an honest fallback for the ones you do not.

```python
MEANING = {48: "double-bit ECC error", 74: "NVLink error",
           79: "GPU fell off the bus", 94: "contained ECC error",
           95: "uncontained ECC error"}

def report(seen):
    for (pci, code), n in sorted(seen.items()):
        print(f"{pci} xid={code} x{n} {MEANING.get(code, 'look it up in the Xid catalogue')}")
```

**Stage 3. Rate over a window, live.** "Alert when one GPU reports the same code `threshold` times within `window_s` seconds." Keep a deque of times per key. Push the new time, pop the old ones, look at the length.

```python
def watch(lines, clock, window_s=300, threshold=3):
    """Yield ((pci, code), count) each time a key has `threshold` hits in the window."""
    recent = defaultdict(deque)            # key -> arrival times, oldest first
    for line in lines:
        m = XID.search(line)
        if not m:
            continue
        key = (m.group(1), int(m.group(2)))
        now = clock()
        q = recent[key]
        q.append(now)
        while now - q[0] > window_s:
            q.popleft()
        if len(q) >= threshold:
            yield key, len(q)
```

`clock` is passed in, so a test can use a fake one and never sleep. To follow the real log, hand it a pipe and the monotonic clock:

```python
import subprocess, time

if __name__ == "__main__":
    proc = subprocess.Popen(["journalctl", "-k", "-f", "--no-pager"],
                            stdout=subprocess.PIPE, text=True)
    for (pci, code), n in watch(proc.stdout, time.monotonic):
        print(f"ALERT {pci} xid={code} x{n} in 5 min")
```

Time is O(L) for L lines, since each timestamp is pushed once and popped once. Space is O(K) keys for the counter, plus at most the events inside one window for the deques.

**The 45 minutes.** Five to read the sample line and agree the output. Ten for stage 1 with its test. Five for the report. Fifteen for the window. Ten for follow mode and questions. While typing, say the key out loud ("address plus code"), say why `search`, and say what you do with a line that does not match.

## The template

```python
PATTERN = re.compile(r"...(GROUP_A)...(GROUP_B)...")   # PATTERN: what a line of interest looks like
state = Counter()                                      # STATE: Counter, or deque per key for a rate
for line in SOURCE:                                    # SOURCE: list, file, or a live pipe
    m = PATTERN.search(line)
    if not m:
        continue                                       # POLICY: skip, or skip and count
    key = KEY(m)                                       # KEY: what you group by
    state[key] += 1
```

Web server logs grouped by status code wear this shape. So does counting failed logins per user, and so does [Analyse a JSON Log](/teach/coding/json-log-analyser/), where `json.loads` replaces the regular expression. The window part is the same deque as the [Tally Service](/teach/coding/tally-service/).

## In GPU infrastructure

This is not a toy. A single Xid 79 means the GPU is gone from the bus and the host needs draining. A single contained ECC error may be nothing. Three of them on one GPU in five minutes is a part on its way out. On the fleet I work on, a watcher of exactly this shape sits between the kernel log and the health system, and the hard part is never the regular expression. It is deciding which code at which rate means drain, and joining the time of the Xid with what the baseboard controller logged in the same second.

## What I am listening for

- Whether you group by GPU and code together. Counting codes alone hides which GPU is sick.
- Whether you convert the code to an integer. As text, `"79"` and `79` are different keys and sort wrongly.
- Whether the parser takes lines, not a file name. That one choice makes it testable.
- Whether you test with an unrelated line and an empty line, not only happy lines.
- Whether you admit what you have not verified. Say which Xid meanings you know and which you would look up.

{{< remember >}}
- **One pattern, two groups.** Address and code are the key.
- **Counter for totals, deque for rates.** Push right, pop left.
- **Parse lines, not files.** A list, a file and a pipe are the same input.
- **Pass the clock in.** Tests never sleep.
{{< /remember >}}

## Go deeper

- The list of codes and what each means: [NVIDIA Xid errors](https://docs.nvidia.com/deploy/xid-errors/index.html).
- Reading the kernel ring buffer from systemd: [journalctl(1)](https://man7.org/linux/man-pages/man1/journalctl.1.html). `-k` is kernel messages only, `-f` follows.
- The standard library pieces: [re](https://docs.python.org/3/library/re.html) and [collections](https://docs.python.org/3/library/collections.html).

**With AI on the table.** The assistant writes the regular expression in one go, and it is usually right. I ask you to paste a real line and a near miss into a test and run it, because a pattern that looks right and a pattern that is right are different things. Then I ask what happens when the driver changes the wording after the comma, and whether your pattern cares.
