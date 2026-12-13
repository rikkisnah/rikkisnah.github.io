---
title: "Build a VM Manager"
date: 2026-12-02T09:00:00-08:00
difficulty: "Easy to medium. Forty lines, and a clock that punishes a long warm-up"
tags: ["Coding", "Practical", "Class Design", "Hash Map", "Thread Safety"]
summary: "An in-memory API to add, modify, delete and list virtual machines, with errors for duplicate and missing IDs. One dict and four methods. The grading is in the order you type it, what a failed call leaves behind, and what you say when I ask what happens with two threads."
mermaid: true
draft: false
---

## The question

Build an in-memory API to manage virtual machines. Support adding, modifying, deleting and listing machines, and handle duplicate or missing IDs with errors.

A machine has an `id`, a `name`, a `cpu` count, `memory_gb` and a `status`, which is `"running"` or `"stopped"` and defaults to `"stopped"`.

The follow-up, once it runs: two threads call this at the same time. What goes wrong, and what do you change?

## Explain it to a ten-year-old

A school office keeps one card per pupil in a drawer, filed by pupil number. A new pupil gets a new card, and if that number is already in the drawer the secretary says no. To change or remove a card she looks up the number, and if there is no such card she says so. When a teacher asks for the list she hands over photocopies, so nobody can scribble on the real cards. And there is one key to the drawer, so only one person has it open at a time.

```mermaid
flowchart LR
  c["caller"] --> v{"arguments<br/>valid?"}
  v -- no --> e1["InvalidVMError<br/>store untouched"]
  v -- yes --> l["take the lock"]
  l --> k{"ID in the dict?"}
  k -- "add: yes" --> e2["DuplicateIdError"]
  k -- "modify, delete: no" --> e3["MissingIdError"]
  k -- otherwise --> w["change the dict<br/>return a copy"]
  style w fill:#fed7aa,stroke:#ea580c
```

## The trick

A dict keyed by ID. Add, modify and delete are O(1). List is O(n). Say that in one line and start typing.

Three small rules make the class trustworthy. Check everything before you change anything, so a failed call leaves the store exactly as it was. Hand back copies, so a caller cannot edit your records from outside. Give every error its own class under one base class, so a caller can catch one kind or all of them.

Three questions are enough before code. What fields does a machine have? How should errors surface: exceptions or return codes? What does list return, and in what order? I take exceptions and insertion order.

## The steps

**Stage 1. The class.** Type it in this order, and run it after each step.

1. The exception classes and `__init__` with an empty dict.
2. The two checks the question names: `DuplicateIdError` in `add`, `MissingIdError` in `modify` and `delete`. These come before any helper. Run.
3. `list_machines` with the optional status filter.
4. Validation of each field, and copies on every return.

The code below is the finished class, with the lock from stage 2 already in it. Write it without the lock lines first.

```python
import threading

VALID_STATUS = {"running", "stopped"}
FIELDS = ("name", "cpu", "memory_gb", "status")


class VMError(Exception):
    pass


class DuplicateIdError(VMError):
    pass


class MissingIdError(VMError):
    pass


class InvalidVMError(VMError):
    pass


def _check_id(vm_id):
    if not isinstance(vm_id, str) or not vm_id:
        raise InvalidVMError("vm_id must be a non-empty string")


def _check_field(field, value):
    if field == "name":
        ok = isinstance(value, str) and value != ""
    elif field in ("cpu", "memory_gb"):
        # bool is a subclass of int, so reject it explicitly
        ok = isinstance(value, int) and not isinstance(value, bool) and value > 0
    elif field == "status":
        ok = value in VALID_STATUS
    else:
        raise InvalidVMError(f"unknown field: {field}")
    if not ok:
        raise InvalidVMError(f"bad value for {field}: {value!r}")


class VMManager:
    def __init__(self):
        self._machines = {}              # vm_id -> record; dict keeps insertion order
        self._lock = threading.Lock()

    def add(self, vm_id, name, cpu, memory_gb, status="stopped"):
        record = {"id": vm_id, "name": name, "cpu": cpu,
                  "memory_gb": memory_gb, "status": status}
        _check_id(vm_id)
        for field in FIELDS:
            _check_field(field, record[field])
        with self._lock:
            if vm_id in self._machines:
                raise DuplicateIdError(vm_id)
            self._machines[vm_id] = record
            return dict(record)

    def modify(self, vm_id, **changes):
        for field, value in changes.items():   # validate all before applying any
            _check_field(field, value)          # "id" is not in FIELDS, so it is rejected
        with self._lock:
            if vm_id not in self._machines:
                raise MissingIdError(vm_id)
            self._machines[vm_id].update(changes)
            return dict(self._machines[vm_id])

    def delete(self, vm_id):
        with self._lock:
            if vm_id not in self._machines:
                raise MissingIdError(vm_id)
            return self._machines.pop(vm_id)

    def list_machines(self, status=None):
        if status is not None and status not in VALID_STATUS:
            raise InvalidVMError(f"bad status filter: {status!r}")
        with self._lock:
            return [dict(r) for r in self._machines.values()
                    if status is None or r["status"] == status]
```

Things to say while typing. The ID is fixed once a machine exists: `modify(id=...)` is rejected because `id` is not a field you may change. `modify("vm1", cpu=8, status="paused")` changes nothing, because the bad status is found before the good `cpu` is applied. `delete` returns the record itself, which is fine: the store no longer holds it.

**Stage 2. The thread-safety follow-up.** Start with what breaks. Two threads call `add("vm1", ...)`. Both run `if vm_id in self._machines`, both see no such ID, both insert. One machine silently overwrites the other and nobody gets a `DuplicateIdError`. The check and the write must happen as one step.

The first answer is one lock per manager: `self._lock = threading.Lock()` in `__init__`, and `with self._lock:` around the body of every public method. Readers take it too, so `list_machines` never walks a dict that another thread is changing. Validation stays outside the lock because it only looks at the arguments.

Then say when you would do more. Per-ID locks or sharding the dict are the next step, and only when the single lock is measured to be hot. Know the two lines of syntax cold.

**Stage 3. Other follow-ups.** One or two sentences each.

- **Atomic modify.** Already there: every change is validated before any is applied.
- **A very long list.** Page it with a cursor on a sorted ID, so a page is "the next N after this ID" and inserts do not shift it.
- **Tests.** One test per error, one that a failed `modify` leaves the record unchanged, one that returned records are copies, and one with eight threads adding the same 200 IDs that asserts exactly 200 wins.

**The clock, for a 25 minute target.** Three minutes: restate in two sentences, the three questions, the one line of plan. Five: exceptions, `__init__`, the two named checks, and a run. Ten: list, validation, copies, running after each. The rest: the follow-ups, said before I ask.

## The template

```python
class STORE:
    def __init__(self):
        self._items = {}                         # KEY -> record
        self._lock = threading.Lock()

    def WRITE(self, KEY, ARGS):
        VALIDATE(ARGS)                           # pure, so outside the lock
        with self._lock:
            if PRECONDITION_FAILS(KEY):          # duplicate, or missing
                raise SPECIFIC_ERROR(KEY)
            CHANGE(self._items)
            return COPY(self._items[KEY])
```

Any "build a small in-memory service" question has this skeleton: an inventory, a session table, a job registry. The [LRU Cache](/teach/coding/lru-cache/) and the [Time Based Key-Value Store](/teach/coding/time-based-key-value-store/) are the same dict with one more structure beside it. For the round as a whole, see [The Practical Coding Round](/teach/coding/the-practical-coding-round/).

## In GPU infrastructure

An inventory service for a GPU fleet is this class with a database behind it. A host is added when a rack is installed, modified when its state changes, and deleted when it is decommissioned. The duplicate check matters more than it looks: two records for one host means two automation jobs can each believe they own it. The thread-safety question is the same story at fleet size: a repair workflow and a provisioning workflow both read "free", and both write "mine".

## What I am listening for

- Whether the two errors in the question are the first logic you write. They are the requirement.
- Whether you run the code. A walkthrough of code that has never run does not count.
- Whether a failed call leaves the store unchanged. I call `modify` with one good change and one bad one, then list.
- Whether I can corrupt your store through a returned record.
- Whether your thread-safety answer names the race before it names the lock.

{{< remember >}}
- **One dict keyed by ID.** O(1) add, modify, delete. O(n) list.
- **The named errors first.** Duplicate on add, missing on modify and delete.
- **Validate everything, then change.** A failed call leaves nothing behind.
- **Return copies.** The store's records never leave the class.
- **One lock, every public method.** Check and write under the same hold.
{{< /remember >}}

## Go deeper

- [threading.Lock in the Python docs](https://docs.python.org/3/library/threading.html#lock-objects), including its use in a `with` statement.
- [User-defined exceptions](https://docs.python.org/3/tutorial/errors.html#user-defined-exceptions) in the Python tutorial, for the base class pattern.
- Another in-memory store with a thread-safety stage: [Build a Tally Service](/teach/coding/tally-service/).

**With AI on the table.** The assistant writes the four methods at once and they look finished. I ask you to read `modify` and tell me what the store holds after a call with one valid field and one invalid field. Generated versions often apply changes in a loop and raise halfway. Then I ask whether the lock covers the check or only the write. You can delegate the eight-thread test, and you should say what it would print if the lock were missing.
