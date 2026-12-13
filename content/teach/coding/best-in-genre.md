---
title: "Find the Best Series in a Genre"
date: 2026-12-03T09:00:00-08:00
difficulty: "Easy. Twenty lines, and five edge cases that people very often miss"
tags: ["Coding", "Practical", "REST API", "Pagination", "Error Handling"]
summary: "Call a paginated REST API and return the highest-rated series in one genre. There is no algorithm to find: one pass, keep the best so far. The marks are in reading every page, splitting the genre string properly, breaking ties by name, and refusing to treat a failed page as an empty one."
mermaid: true
draft: false
---

## The question

A catalogue service has one endpoint. `GET /api/tvseries?page=<n>` returns one page of TV series as JSON:

```
{"page": 1, "per_page": 10, "total": 200, "total_pages": 20,
 "data": [{"name": "Northern Lights", "genre": "Action, Adventure, Drama",
           "imdb_rating": 9.3}, ...]}
```

Complete `best_in_genre(genre)`. Return the name of the highest-rated series in that genre. On a tie, return the name that comes first alphabetically.

## Explain it to a ten-year-old

A library keeps its film list in a row of numbered drawers. A note on the first drawer says how many drawers there are. You want the best adventure film. So you open every drawer, one at a time, and keep one slip of paper in your hand: the best adventure film so far. A better one replaces it. If a drawer is jammed, you do not pretend it was empty. You go and tell the librarian.

```mermaid
flowchart TB
  s["page = 1"] --> g["GET page<br/>with a timeout"]
  g --> ok{"status OK?"}
  ok -- no --> err["raise the error"]
  ok -- yes --> rows["for each row:<br/>split genre, compare<br/>(-rating, name) with best"]
  rows --> more{"page < total_pages?"}
  more -- yes --> inc["page += 1"]
  inc --> g
  more -- no --> out["return best name<br/>or empty string"]
  style rows fill:#fed7aa,stroke:#ea580c
```

Seven rows, two per page, so four pages:

```
Zeta    "Action, Drama"    9.0
Alpha   "Action, Sci-Fi"   9.0
Beta    "Drama"            8
Gamma   "Sci-Fi,Comedy"    7.5
Delta   "Comedy"           9.9
Omega   "Reality-TV"       9.5
Lookalike  "Science"       9.8
```

`Action` has Zeta and Alpha tied on 9.0, so Alpha. `Drama` is Zeta: 9.0 beats the integer 8. `Sci-Fi` is Alpha, and Gamma still counts as Sci-Fi with no space after its comma. `Sci` matches nothing, because "Science" is a different genre. `Reality-TV` is Omega, on the last page.

## The trick

One pass, one variable. The comparison is the only place to be clever: keep the best as the tuple `(-rating, name)` and the smaller tuple wins. A higher rating gives a more negative first element. On equal ratings the second element decides, and the earlier name is the smaller string. One `<` does both rules.

Say the slow version in a sentence first: fetch every page into a list, filter, sort, take the first. O(n log n) time and O(n) space. The one-pass version is O(n) time and O(1) extra space.

Two questions are enough. What do I return when nothing matches? An empty string. Is the match the exact genre word, or any substring? The exact word.

## The steps

1. Write the page loop, and write `page += 1` in the same breath as `while page <= total_pages`. Print the row count and run it.
2. Call with `params={"page": page}` and a timeout. Call `raise_for_status()` before `.json()`.
3. Read `total_pages` from the response. Do not hard-code it.
4. For each row, split the genre on commas and strip each part. Test membership in that list.
5. Compare `(-rating, name)` with the best so far.
6. Return the name, or `""` if there was no match.

```python
import requests

URL = "https://catalogue.example.com/api/tvseries"


def all_series(session):
    """Yield every series, one page at a time."""
    page, total_pages = 1, 1
    while page <= total_pages:
        response = session.get(URL, params={"page": page}, timeout=10)
        response.raise_for_status()              # a failed page is an error, not an empty page
        body = response.json()
        total_pages = body["total_pages"]
        yield from body["data"]
        page += 1


def best_in_genre(genre):
    best = None  # (-rating, name): smallest wins
    with requests.Session() as session:
        for series in all_series(session):
            name = series.get("name")
            rating = series.get("imdb_rating")
            genres = [g.strip() for g in (series.get("genre") or "").split(",")]
            if genre not in genres:
                continue
            if not name or isinstance(rating, bool) or not isinstance(rating, (int, float)):
                continue                         # a row with no name or no rating cannot win
            key = (-rating, name)
            if best is None or key < best:
                best = key
    return best[1] if best else ""
```

The generator keeps the two jobs apart: `all_series` knows about pages and HTTP, `best_in_genre` knows about genres and ratings.

**The edge cases people miss.**

- **Pagination.** Reading only page 1. Or forgetting to move to the next page, which is an endless loop. When a run hangs, suspect your own loop before the network.
- **Genre is a list inside a string.** `"Action, Adventure, Drama"`. Split on the comma and strip. A substring test, `genre in text`, matches part of a word.
- **Ties.** Two series with the same top rating. The earlier name wins.
- **Ratings are sometimes an int.** `9` and `9.0` compare correctly as numbers in Python. They do not as strings.
- **Missing fields.** A row with no rating, or a rating of `null`, is skipped here. Say that policy out loud. Raising is the other honest choice.
- **Errors.** `raise_for_status()`, so a 500 on page 7 stops the function. Without it you return a confident answer built from nineteen pages out of twenty. And always a timeout.
- **No match.** An empty string, including when the catalogue itself is empty.

**Follow-ups, one sentence each.**

- A `requests.Session()` reuses one connection for every page, so it is faster than a new connection per call.
- Retry on 5xx and timeouts with backoff, and never on 4xx. See [Retry With Backoff and Jitter](/teach/coding/retry-with-backoff/).
- Once page 1 gives `total_pages`, pages 2 to N can be fetched in parallel.
- For tests, fake the HTTP call so nothing depends on a live service.
- Top K in the genre: `heapq.nsmallest(k, ...)` on the same `(-rating, name)` key. See [Top K Frequent Elements](/teach/coding/top-k-frequent-elements/).

**The clock, for a 15 minute target.** Two minutes: restate in one sentence, the two questions, one line of plan. Six: the page loop, run and print the row count. Four: the match and the compare, run on a genre you know the answer for. Three: say the edge cases before I ask.

## The template

```python
def ALL_ITEMS(session):
    page, total_pages = 1, 1
    while page <= total_pages:
        response = session.get(URL, params={"page": page}, timeout=T)
        response.raise_for_status()
        body = response.json()
        total_pages = body[TOTAL_PAGES]
        yield from body[ITEMS]
        page += 1

best = None
for item in ALL_ITEMS(session):
    if not MATCHES(item):
        continue
    key = RANK(item)                             # a tuple: main order, then tie-break
    if best is None or key < best:
        best = key
```

Know the first four lines of the loop body cold: `get` with `params` and `timeout`, then `raise_for_status()`, then `.json()`. Any "call this API and answer a question about the data" problem is this generator plus a different `MATCHES` and `RANK`.

## In GPU infrastructure

Fleet tooling is mostly this loop. A Redfish collection, a Kubernetes list call and a cloud inventory API all return results a page at a time, and the caller has to follow the pages to the end. "Which GPU in this cluster ran hottest last night" is the same one pass with a different key. A health report that quietly skipped one failed page says the fleet is clean when a twentieth of it was never looked at.

## What I am listening for

- Whether you know how to make an HTTP call in your language without looking it up.
- Whether the loop's exit is written with the loop.
- Whether you run early. An empty function that runs is worth more than forty lines that have not.
- Whether the genre match is a split and a membership test.
- Whether an error on one page stops you or slips by as an empty page.

{{< remember >}}
- **Every page.** Read `total_pages` from the response and write `page += 1` first.
- **Split, strip, then `in`.** A genre is a list hiding in a string.
- **One tuple does both rules.** `(-rating, name)`, smallest wins.
- **A failed page is an error.** `raise_for_status()` and a timeout, always.
- **No match is an empty string.** Decide it before you type.
{{< /remember >}}

## Go deeper

- [Requests quickstart](https://requests.readthedocs.io/en/latest/user/quickstart/), for `params`, `timeout`, `raise_for_status()` and `.json()`.
- [Session objects](https://requests.readthedocs.io/en/latest/user/advanced/#session-objects) in the Requests docs, for connection reuse.
- For a file of JSON records with broken rows in it: [Analyse a JSON Log](/teach/coding/json-log-analyser/).

**With AI on the table.** The assistant gives you a version that works on the sample: it loops the pages and returns the right name. I ask what it returns for the genre `Sci` when the data has `Sci-Fi` and `Science`. Then I ask what happens when page 7 returns a 500. Generated code often has `if response.status_code == 200:` with no `else`, which is the silent empty page. Both answers are visible in the code before you run anything.
