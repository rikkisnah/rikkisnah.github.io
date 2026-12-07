---
title: "Query a CSV Table"
date: 2026-09-17T09:00:00-07:00
difficulty: "Easy to medium. The code is short, the decisions are the interview"
tags: ["Coding", "Practical", "Class Design", "CSV", "Immutability"]
summary: "Build a tiny in-memory table from CSV lines, with a filter that returns a new table so calls can be chained. Thirty lines of Python. What gets graded is the four questions you ask first, the five decisions you say out loud, and what you change when the file stops fitting in memory."
mermaid: true
draft: false
---

## The question

Implement a minimal in-memory `Table` class backed by CSV input. It needs two methods:

- `Table.read(lines)` is a class method. It takes an iterable of text lines and returns a `Table`.
- `table.filter(col, op, value)` takes a column name, one of `==`, `!=`, `<`, `<=`, `>`, `>=`, and a value. It returns a new `Table` and does not change the one it was called on.

So this must work: `Table.read(lines).filter("country", "==", "US").filter("age", ">=", 30)`.

## Explain it to a ten-year-old

A box of index cards, one per person. The first card is special: it only lists the headings, name, country, age. To answer "who is from the US", you do not throw cards away. You make a second, smaller pile by pointing at the cards that match. The first pile is still whole. Then "who is thirty or older" is asked of the smaller pile, and makes a third.

```mermaid
flowchart LR
  l["CSV lines"] --> r["read<br/>header + row tuples"]
  r --> t1["Table<br/>4 rows"]
  t1 -- "filter country == US" --> t2["new Table<br/>3 rows"]
  t2 -- "filter age >= 30" --> t3["new Table<br/>2 rows"]
  t1 -.-> same["original still<br/>has 4 rows"]
  style t3 fill:#fed7aa,stroke:#ea580c
```

Five lines in:

```
name,country,age
Ana,US,34
"Smith, Jo",US,29
Bo,CA,41
Di,US,30
```

`read` gives three columns and four rows. `"Smith, Jo"` is one cell, because of the quotes. `country == "US"` keeps Ana, Smith and Di. `age >= 30` keeps 34 and 30 and drops 29. Result: Ana and Di. The first table still has four rows.

## The trick

Two small ideas carry it. First, rows that never change. Store each row as a tuple and `filter` can build a new list that points at the same tuples. Nothing is copied and nothing can be damaged, so chaining is safe for free. Second, a lookup table from the operator text to a function, using the `operator` module, in place of six `if` branches.

Before either, ask. Is the first line always a header? Can cells be quoted, so a comma can sit inside one? May I use the `csv` module? Cells are text and the value may be a number: do I compare as numbers when the value is a number? Four questions, thirty seconds, and each one changes the code.

## The steps

**Stage 1. Read and filter.**

1. `OPS` maps the six operator strings to functions.
2. `read` hands the lines straight to `csv.reader`, takes the first row as the header, and keeps the rest as tuples.
3. `filter` checks the operator and the column, finds the column index once, scans, and returns a new `Table`.

```python
import csv
import operator

OPS = {"==": operator.eq, "!=": operator.ne,
       "<": operator.lt, "<=": operator.le,
       ">": operator.gt, ">=": operator.ge}

class Table:
    def __init__(self, columns, rows):
        # Every row is a tuple of strings, in input order. Nothing changes after this.
        self.columns = tuple(columns)
        self.rows = list(rows)

    @classmethod
    def read(cls, lines):
        reader = csv.reader(lines)               # any iterable of strings, handles quotes
        header = next(reader, None)
        if header is None:                       # empty input, empty table
            return cls([], [])
        rows = [tuple(r) for r in reader if r]   # csv gives [] for a blank line
        return cls(header, rows)

    def filter(self, col, op, value):
        if op not in OPS:
            raise ValueError(f"unknown op: {op!r}")
        if col not in self.columns:
            raise KeyError(col)
        compare = OPS[op]
        i = self.columns.index(col)
        numeric = isinstance(value, (int, float)) and not isinstance(value, bool)

        kept = []
        for row in self.rows:
            cell = row[i]
            if numeric:
                try:
                    cell = float(cell)           # cells are text, compare as numbers
                except ValueError:
                    continue                     # "N/A" in a number column: no match
            if compare(cell, value):
                kept.append(row)
        return Table(self.columns, kept)         # rows are tuples, safe to share
```

`read` is O(rows × columns) time and space. `filter` is O(rows) time and O(matches) extra space.

**Stage 2. Trace and edge cases.** Walk the five-line example by hand, out loud. Then the edge cases you noted at the start: empty input, a blank line in the middle, `"N/A"` in the age column, an unknown column, an unknown operator. Decide and say what each does. A cell that is not a number does not match here. Raising is the other honest choice, so offer it.

**Stage 3. The follow-ups.** The interviewer picks one or two.

- **The file does not fit in memory.** Make `filter` lazy: a table that wraps a generator over its parent. A chain of filters becomes one pass. The cost is that every read scans again, and a one-shot iterator can only be consumed once.
- **The same column is filtered many times.** Build an index on first use. For `==`, a dict from value to row positions. For ranges, a sorted list of (value, position) and `bisect`. Caching is safe because the table never changes.
- **`float(cell)` on every filter is wasteful.** Infer column types once in `read`.
- **Short or long rows.** Reject them in `read` with the line number. Padding hides bad data.
- **Threads.** Reads are safe because nothing changes after construction. A lazy or indexed version needs a lock around its cache.

**The clock, for a 35 to 45 minute round.** Three minutes: say the signature and the example call back. Three more: the four questions, the plan in four sentences, the edge cases as one comment line. Fifteen: type `__init__`, `read`, `filter`. Six: trace the example by hand. Six: the edge cases. The rest: cost, and what you would do next. Say the time once in the middle so the interviewer knows you are steering.

## The template

```python
class THING:
    def __init__(self, FIELDS):                  # set once, never changed after
        ...
    @classmethod
    def read(cls, SOURCE):                       # the only place that parses
        return cls(PARSED)
    def OPERATION(self, ARGS):                   # filter, select, sort, limit
        VALIDATE(ARGS)                           # fail loudly before the scan
        return THING(NEW_VIEW_OF_SAME_DATA)      # new object, old one untouched
```

Any "small query engine" question wears this shape: add `select(cols)`, `sort(col)`, `limit(n)` and each is another method that returns a new object. It is the same idea as a query builder, or a chain of iterators. For the parsing half, see [Analyse a JSON Log](/teach/coding/json-log-analyser/).

## In GPU infrastructure

Inventory lives in tables like this long before it lives in a database. A burn-in report is a CSV with one row per GPU: host, slot, serial, peak temperature, pass or fail. "Show me the failed rows in this rack with temperature above ninety" is two chained filters. The decision about numbers matters for real here. Compare temperatures as text and `"9"` sorts above `"85"`, and a hot card slips through.

## What I am listening for

- Whether you ask before you type. The quoting question alone decides between `split(",")` and `csv.reader`, and `split` is wrong.
- Whether `filter` leaves the original alone. I check by filtering twice from the same table.
- Whether `9 < 10` is true in your table. As text it is not.
- Whether errors are loud and early: unknown column and unknown operator raise before the scan, not halfway through.
- Whether you trace your own code on the example before I ask.

{{< remember >}}
- **Ask four questions first.** Header, quoting, `csv` module, number compare.
- **Rows are tuples.** Share them, never copy, never mutate.
- **Operator table, not six branches.** `OPS[op](cell, value)`.
- **The type of the value picks the comparison.** A number means compare as numbers.
- **Every operation returns a new table.** That is what makes chaining work.
{{< /remember >}}

## Go deeper

- [csv in the Python docs](https://docs.python.org/3/library/csv.html). `csv.reader` takes any iterable of strings, not only a file.
- [operator in the Python docs](https://docs.python.org/3/library/operator.html) for `eq`, `lt` and friends.
- [bisect in the Python docs](https://docs.python.org/3/library/bisect.html) for the range index in the follow-up.

**With AI on the table.** The assistant produces this class in seconds, often with `line.split(",")` and a dict per row. I ask you to run it on the line with the quoted comma. Then I ask what `filter("age", "<", 10)` returns for an age of `"9"`. If you read the generated code before running it, you saw both problems coming.
