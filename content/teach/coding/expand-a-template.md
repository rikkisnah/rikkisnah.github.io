---
title: "Expand a Template"
date: 2026-11-30T09:00:00-08:00
difficulty: "Medium. A string scan on top, a depth-first search underneath"
tags: ["Coding", "Graphs", "DFS", "Strings", "Cycle Detection"]
summary: "Replace every %KEY% in a string with its value, where a value can hold more placeholders. The scan is ten lines. The marks are in the rules you state for a stray percent sign, and in what happens when two values point at each other or a name is missing."
mermaid: true
draft: false
---

## The question

You are given a map of variables and a string. The string contains placeholders written as `%KEY%`. Replace every placeholder with its value from the map. A value in the map can contain placeholders of its own.

```
variables = {"USER": "admin", "HOME": "/%USER%/home"}
template  = "I am %USER% My home is %HOME%"
answer    = "I am admin My home is /admin/home"
```

Write `expand(template, variables)`. Then tell me what it does when two values refer to each other, and when a name is not in the map.

## Explain it to a ten-year-old

A recipe card says "pour on the sauce". The sauce has its own card, and that card says "start with the stock". The stock has a card too. You keep opening cards until one sends you nowhere else, then work your way back up. Keep a finger on every card you have open. If a card sends you to one your finger is already on, you are going round in a circle, so stop and say which cards make it.

```mermaid
flowchart LR
  t["template<br/>cd %LOGS%"] --> L["LOGS<br/>%HOME%/logs"]
  L --> H["HOME<br/>/%USER%/home"]
  H --> U["USER<br/>admin"]
  A["A<br/>%B%"] --> B["B<br/>%A%"]
  B --> A
  style U fill:#bbf7d0,stroke:#16a34a
  style A fill:#fecaca,stroke:#dc2626
  style B fill:#fecaca,stroke:#dc2626
```

With `LOGS = "%HOME%/logs"` added to the map, `"cd %LOGS%"` opens LOGS, which opens HOME, which opens USER. USER is plain text, so the answers come back up the chain and the result is `cd /admin/home/logs`. The pair on the right never bottoms out. Asking for `%A%` must fail and say `A -> B -> A`.

## The trick

On top is a scan of one string. Underneath, the variables are a graph: each name points at the names its value mentions. Resolving a name is a depth-first search with two memories. `done` holds every name that is fully expanded. `visiting` is the list of names open right now, in order. A name that turns up while it is still in `visiting` is a cycle, and the slice of the list from that name onward is the cycle itself.

Before any of that, write the grammar at the top of the function as a contract: `%NAME%` is a placeholder, `%%` is a literal percent sign, an unmatched `%` is an error. The prompt leaves these rules open on purpose, so ask. How is a literal percent sign written? What characters can a name contain? Does an unknown name raise, stay as written, or become empty? Does a cycle the template never uses matter?

## The steps

1. **The contract.** Two lines in the docstring.
2. **`substitute(text)`.** Copy ordinary characters. At a `%`, find the next `%`. None is an error. Right next door is `%%`. Otherwise the text between them is a name, so resolve it.
3. **`resolve(name)`.** Return the cached value if there is one. Raise if the name is already open, or unknown. Otherwise push it, expand its value with `substitute`, pop it, and cache the result.

```python
def expand(template, variables):
    """%NAME% is a placeholder. %% is a literal percent sign.
    An unmatched %, an unknown name or a cycle raises ValueError."""
    done = {}                          # name -> fully expanded value
    visiting = []                      # names being expanded, outermost first

    def resolve(name):
        if name in done:
            return done[name]
        if name in visiting:
            cycle = visiting[visiting.index(name):] + [name]
            raise ValueError("cycle: " + " -> ".join(cycle))
        if name not in variables:
            raise ValueError("unknown variable: " + name)
        visiting.append(name)
        value = substitute(variables[name])
        visiting.pop()
        done[name] = value             # expanded once, reused after
        return value

    def substitute(text):
        out = []
        i = 0
        while i < len(text):
            if text[i] != "%":
                out.append(text[i])
                i += 1
                continue
            j = text.find("%", i + 1)  # the closing percent sign
            if j == -1:
                raise ValueError("unmatched % at index " + str(i))
            if j == i + 1:
                out.append("%")        # %% is a literal %
            else:
                out.append(resolve(text[i + 1:j]))
            i = j + 1
        return "".join(out)

    return substitute(template)
```

Time is linear in the template, the values and the output, because each name is expanded once.

**Trace and edge cases.** Walk `"cd %LOGS%"` by hand. Then say what each of these does:

- `"100%% of %USER%"` gives `100% of admin`.
- `"50% off"` raises `unmatched % at index 2`.
- `"%NOPE%"` raises `unknown variable: NOPE`.
- `A = "%B%"`, `B = "%C%"`, `C = "%A%"` raises `cycle: A -> B -> C -> A`.
- `D = "%L%%R%"`, `L = "%B%"`, `R = "%B%"`, `B = "x"` gives `xx`. B is reached twice and is not a cycle.
- The template `"ok"` with `A = "%A%"` in the map returns `ok`. The cycle is never used, so this code never sees it. Say that this is a decision.

**The follow-ups.**

- **One name is used by thousands of others.** `done` already covers it.
- **The chain of references is 100,000 deep.** `resolve` and `substitute` call each other, so the call stack grows with the chain and Python's default limit of 1,000 frames ends the run with a `RecursionError`. Use an explicit stack, or put the names in dependency order first, as in [Course Schedule](/teach/coding/course-schedule/), and expand them with a plain loop.
- **Thousands of templates against the same map.** Keep `done` between calls. That makes a small class: `define(name, value)` stores the raw text, and `substitute(text)` expands and caches. `define` must clear the cache, because any cached value may depend on the name that changed. A map from each name to the names that use it lets you drop only the affected entries.
- **Features depend on each other. Report the cycle.** The same search with no string in it: three states per node (not seen, in progress, done) and the current path in a list.

## The template

```python
done = {}                                # finished nodes and their results
visiting = []                            # the path being explored

def resolve(NODE):
    if NODE in done:
        return done[NODE]
    if NODE in visiting:                 # back on the open path
        raise CYCLE(visiting[visiting.index(NODE):] + [NODE])
    visiting.append(NODE)
    result = COMBINE(resolve(dep) for dep in DEPS(NODE))
    visiting.pop()
    done[NODE] = result
    return result
```

Spreadsheet cells that refer to other cells and config files that include other config files wear this shape. When the nodes are steps to run, the same graph is walked in dependency order, as in [Run a DAG of Tasks](/teach/coding/dag-runner/).

## In GPU infrastructure

The commands that provision and test a GPU host are rendered from templates. A rack file defines a firmware bundle, an image name refers to the bundle, and a test command line refers to the image. One careless definition and there is a loop, or a name nobody defined. I want that to fail at render time, on one desk, with the names in the message, before a command with a literal `%IMAGE%` in it goes out to every host in the rack.

## What I am listening for

- The percent-sign rules, written down before any code. `"50% off"` is the first input I try.
- Two memories. With a single "seen" set, the diamond case above is reported as a cycle.
- An error that names the names. `cycle: B -> C -> B` can be fixed. `recursion error` cannot.
- Whether you notice that an unused cycle passes silently.
- The recursion depth, raised before I raise it.

{{< remember >}}
- **Write the grammar first.** `%NAME%`, `%%`, and what a stray `%` does.
- **Two memories.** `done` for finished names, `visiting` for the open path.
- **A name met while open is a cycle.** The slice of the path from that name is the cycle.
- **Expand each name once.** The cache makes the cost linear.
- **Deep chains break recursion.** Explicit stack, or dependency order first.
{{< /remember >}}

## Go deeper

- [Course Schedule](/teach/coding/course-schedule/) and [Run a DAG of Tasks](/teach/coding/dag-runner/), the same dependency graph walked with a queue.
- [Template strings in the Python docs](https://docs.python.org/3/library/string.html#template-strings). The standard library made the same choice for its escape: `$$` is a literal `$`.
- [`sys.setrecursionlimit` in the Python docs](https://docs.python.org/3/library/sys.html#sys.setrecursionlimit), and its warning about raising the limit.

**With AI on the table.** A common generated answer is a loop that calls `replace` for every variable until the string stops changing. I ask you to run it with `A = "%B%"` and `B = "%A%"`, and then on `"100%% of %USER%"`. If you can say what the loop does in each case before you press enter, you understand the problem.
