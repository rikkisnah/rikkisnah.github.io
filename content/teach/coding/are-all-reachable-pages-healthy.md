---
title: "Are All Reachable Pages Healthy"
date: 2026-12-09T09:00:00-08:00
difficulty: "Easy to medium. Fifteen lines of breadth-first search, then four questions about the real world"
tags: ["Coding", "Graphs", "BFS", "Crawling", "Exceptions"]
summary: "Given a start URL and a function that returns a page's links or raises on a bad one, say whether every page you can reach is fine. It is a graph walk with a visited set. The code is short, so the round is decided by the questions you ask, the invariant you state and the follow-ups you raise yourself."
mermaid: true
draft: false
---

## The question

You are given a start URL and one function:

```
get_links(url) -> list of URLs      # raises BrokenLinkError on a bad link
```

Return True if every page reachable from the start URL is fine, and False if any of them is broken. The set of pages is finite. There is no HTML to parse and no network call to write. Any language.

## Explain it to a ten-year-old

A museum, and you have to check that every room can be opened. You carry a list. Write the first room on it. Go to the next room on the list, open the door, and look at the doors leading out of it. Add each one to your list, unless it is already there. If a door will not open, you are finished and the answer is no. When you reach the bottom of the list, the answer is yes. Rooms lead back to rooms you have seen, and "unless it is already there" is what stops you walking in circles all day.

```mermaid
flowchart LR
  A["A<br/>links: B, C"] --> B["B<br/>links: C, A"]
  A --> C["C<br/>no links"]
  B --> C
  B -.->|already seen| A
  style A fill:#bfdbfe,stroke:#2563eb
```

Queue `[A]`, visited `{A}`. Take A: its links are B and C, both new, so the queue is `[B, C]` and visited is `{A, B, C}`. Take B: its links are C and A, both seen, so nothing is added. Take C: no links. The queue is empty. True.

## The trick

Pages are nodes and links are edges, so this is a graph traversal with a visited set. Add a URL to the visited set **at the moment you queue it**. Then one invariant holds throughout: every URL in `visited` has been checked or is waiting in the queue. So each URL is checked exactly once, and a cycle cannot keep the loop alive.

The first idea most people reach for is a recursive walk with no visited set. On A to B to A it never returns. That version is wrong, not slow. Say so in one sentence and move on.

Five questions, each with the answer I would assume if told to decide:

- Follow every link, or only links on the same site? Every link `get_links` returns.
- Can pages link in cycles? Yes.
- Does "fine" mean `get_links` did not raise, and does that include the start URL? Yes to both.
- May I stop at the first broken page? Yes.
- One thread first, concurrency as a follow-up? Yes.

## The steps

1. Put the start URL in the queue and in `visited`.
2. Take the next URL from the front of the queue.
3. Call `get_links`. If it raises, return False.
4. For each link not in `visited`, add it to `visited` and to the queue.
5. When the queue is empty, return True.

Say these five lines and ask "does this work for you?" before typing.

```python
from collections import deque

class BrokenLinkError(Exception):
    pass

def all_pages_healthy(start_url, get_links):
    queue = deque([start_url])
    visited = {start_url}              # mark when queued, so no URL is queued twice
    while queue:
        url = queue.popleft()
        try:
            links = get_links(url)
        except BrokenLinkError:
            return False               # one bad page settles the answer
        for link in links:
            if link not in visited:    # this check is what ends a cycle
                visited.add(link)
                queue.append(link)
    return True                        # every reachable page answered
```

`get_links` is passed in so a test can hand over a fake one built from a dictionary.

**Why it is correct.** Every reachable page is checked once, and True is returned only after all of them gave back their links without raising.

**The cost.** O(V + E) time and O(V) space, for V pages and E links. No answer can do better: any correct one must call `get_links` on every reachable page and read every link it returns.

**Edge cases.**

- **C is broken.** `get_links` raises when C is taken from the queue. False.
- **The start URL is broken.** It raises on the first call. False, and no other call is made.
- **A and B link to each other.** When B's links are read, A is already in `visited` and is skipped. The loop ends.
- **A broken page that nothing links to.** It is never reached, so it does not count.

**The follow-ups.** These four turn a correct answer into a strong one. Raise them before I do.

- **Two spellings of one page.** Normalise a URL before the visited check: lower-case the host, drop the `#fragment`, settle the trailing slash.
- **Concurrency.** `get_links` waits on the network, so a fixed-size thread pool helps. The visited set must then be safe to share between threads, and the first broken page should cancel the work that is left.
- **Limits.** Cap the number of pages or the depth, and limit the rate per host. A calendar with an endless "next month" link is an infinite site, and without a cap the function never returns.
- **Flaky against broken.** Retry a timeout or a 5xx response a couple of times with [backoff](/teach/coding/retry-with-backoff/) before calling a link broken. Without that, a bad minute on the network gives a false False.

## The template

```python
queue = deque([START])
visited = {START}
while queue:
    node = queue.popleft()
    try:
        neighbours = EXPAND(node)        # the call that can fail
    except FAILURE:
        return False
    for nxt in neighbours:
        if nxt not in visited:
            visited.add(nxt)             # mark on the way in
            queue.append(nxt)
return True
```

Swap `popleft` for `pop` and it is a depth-first walk with the same answer.

## In GPU infrastructure

A topology inventory is this walk. Start from one switch, ask it for its neighbours, ask each of those, and carry on until nothing new appears. The visited set is what keeps the walk from asking the same spine switch a hundred times. A device that does not answer is the broken link, and flaky against broken is the daily question: one timeout is a retry, an hour of silence is a ticket. The limits are real too. A mis-cabled loop grows the queue for ever unless something caps it. The large version of this is in [Design a Web Crawler](/teach/systems/design-a-web-crawler/).

## What I am listening for

- Cycles and the start URL, asked about before any code.
- A set for `visited`, and the reason: no duplicates, and a fast membership check.
- Marking on enqueue. Mark when a URL is taken off the queue and a page that many others link to is queued once for each of them.
- The invariant said out loud, and the lower-bound argument for O(V + E).
- A hand trace and two edge cases, without being asked.

{{< remember >}}
- **Pages are nodes, links are edges.** Queue plus visited set.
- **Mark when you queue.** Everything in `visited` is checked or waiting.
- **First failure returns False.** True only when the queue runs dry.
- **O(V + E), and nothing can beat it.** Every page and every link must be read.
- **Then the real world.** Normalise, pool, cap, retry.
{{< /remember >}}

## Go deeper

- [Design a Web Crawler](/teach/systems/design-a-web-crawler/), the same walk at the scale of the whole web, where the queue lives on disk and politeness is a requirement.
- [`collections.deque` in the Python docs](https://docs.python.org/3/library/collections.html#collections.deque). `append` and `popleft` are the two calls to know by heart.

**With AI on the table.** The assistant writes this correctly most of the time, so I do not grade the typing. I ask where a URL is marked as seen and what changes if that line moves below `popleft`. Then I ask what the function returns when the network drops for ten seconds in the middle of the walk. The code has no opinion on that. You should.
