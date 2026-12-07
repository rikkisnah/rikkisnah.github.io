---
title: "LRU Cache"
date: 2026-08-21T09:00:00-07:00
difficulty: "Medium. A design question that tests whether you can combine two structures"
tags: ["Coding", "Design", "Hash Map", "Linked List"]
summary: "Build a cache with a fixed size that throws out the item nobody has touched for the longest time. A hash map finds things instantly. A doubly linked list remembers the order of use. Together they make every operation constant time."
mermaid: true
draft: false
---

## The question

Design a cache with a fixed capacity and two operations. `get(key)` returns the value, or -1 if the key is not there. `put(key, value)` stores the value, and if the cache is now over capacity, it removes the least recently used key. Reading a key counts as using it. Both operations must run in constant time.

## Explain it to a ten-year-old

Your desk has room for only two toys. Every time you play with a toy, you put it back on the right-hand side. So the toy on the far left is always the one you have ignored the longest. When a new toy arrives and the desk is full, the far-left toy goes back in the cupboard.

Finding a toy by looking along the desk is slow if the desk is long. So you also keep a little index card for each toy that says exactly where it is.

```mermaid
flowchart TB
  a["put 1, put 2<br/>order 1, 2"] --> b["get 1 returns 1<br/>order 2, 1"]
  b --> c["put 3, desk full<br/>2 is oldest, evict 2"]
  c --> d["order 1, 3"]
  d --> e["get 2 returns -1"]
  e --> f["put 4, evict 1<br/>order 3, 4"]
  style c fill:#fed7aa,stroke:#ea580c
```

The step people get wrong is the second one. Reading key 1 moved it to the fresh end. That is why key 2 is evicted next, even though key 1 was stored first.

## The trick

No single structure does both jobs. A hash map finds a key in constant time but has no idea of order. A linked list keeps order and can move an item in constant time, but only if you already hold the item.

So use both. The list holds the items in order of use. The map goes from key to the **list node**, not to the value. Look up the node in the map, then unlink it and relink it at the fresh end. It has to be a doubly linked list, because unlinking a node needs its previous neighbour.

Two dummy nodes, one at each end, remove every "is the list empty" special case.

## The steps

1. Map from key to node. List with a dummy `head` (oldest side) and dummy `tail` (newest side).
2. `get`: if the key is missing return -1. Otherwise unlink the node, add it at the newest end, return its value.
3. `put`: if the key exists, unlink its node. Create a new node, add it at the newest end, store it in the map.
4. If the map is now larger than capacity, unlink `head.next` and delete its key from the map.

```python
class Node:
    def __init__(self, key=0, val=0):
        self.key, self.val = key, val
        self.prev = self.next = None

class LRUCache:
    def __init__(self, capacity):
        self.cap = capacity
        self.map = {}
        self.head, self.tail = Node(), Node()     # dummies: oldest side, newest side
        self.head.next, self.tail.prev = self.tail, self.head

    def _remove(self, node):
        node.prev.next, node.next.prev = node.next, node.prev

    def _add_newest(self, node):
        last = self.tail.prev
        last.next, node.prev = node, last
        node.next, self.tail.prev = self.tail, node

    def get(self, key):
        if key not in self.map:
            return -1
        node = self.map[key]
        self._remove(node)
        self._add_newest(node)
        return node.val

    def put(self, key, value):
        if key in self.map:
            self._remove(self.map[key])
        node = Node(key, value)
        self.map[key] = node
        self._add_newest(node)
        if len(self.map) > self.cap:
            oldest = self.head.next
            self._remove(oldest)
            del self.map[oldest.key]
```

Every operation O(1). Space O(capacity).

The node stores its own key. That looks redundant until you evict: you hold the oldest node and need to delete it from the map, and the key is the only way to do that.

Python has this built in. `OrderedDict` is a hash map with a linked list inside:

```python
from collections import OrderedDict

class LRUCacheShort:
    def __init__(self, capacity):
        self.cap = capacity
        self.data = OrderedDict()

    def get(self, key):
        if key not in self.data:
            return -1
        self.data.move_to_end(key)
        return self.data[key]

    def put(self, key, value):
        self.data[key] = value
        self.data.move_to_end(key)
        if len(self.data) > self.cap:
            self.data.popitem(last=False)
```

Offer the short one, say what it hides, and be ready to write the long one. Most interviewers want to see the pointers.

## The template

The "map plus ordered structure" shape:

```python
index = {}                    # KEY -> handle into the ordered structure
order = ORDERED_STRUCTURE     # linked list, heap, or sorted buckets

def touch(key):
    handle = index[key]
    order.REPOSITION(handle)  # O(1) for a list, O(log n) for a heap

def evict():
    victim = order.POP_WORST()    # what "worst" means is the policy
    del index[victim.key]
```

The parts in capitals change with the policy. Least recently used: a linked list, worst is the oldest end. Least frequently used: buckets by count, each bucket a small LRU list. Time to live: a heap ordered by expiry time. All O(1) Data Structure and Insert Delete GetRandom O(1) use the same pairing of a map with something that keeps positions.

The idea to keep: when one structure cannot meet two requirements, give each requirement its own structure and keep them in step on every write.

## In GPU infrastructure

Caches with eviction are everywhere in the stack I work on. A triage service keeps the most recently requested host records in memory so it does not hit the inventory database on every page load. A node keeps recently used container image layers on local disk and removes the stalest when space runs short. Lower down, the Linux page cache keeps lists of pages ordered by how recently they were used and reclaims from the cold end under memory pressure. The policy is rarely pure LRU in production, because one big scan can flush everything useful. Knowing the plain version is how you understand what the refinements are fixing.

## What I am listening for

- Whether `get` updates recency. Forgetting this is the most common bug.
- `put` on a key that already exists. It must update the value and the recency, and must not evict.
- Whether you delete from the map on eviction. A cache that evicts from the list but not the map leaks memory quietly.
- Why doubly linked. If you say "singly", I ask how you unlink a node from the middle.
- Thread safety, as a follow-up. One lock around both structures is the honest first answer. Then we talk about why reads now contend, since every read is also a write.

{{< remember >}}
- **Map for finding. Doubly linked list for order.** The map points at list nodes.
- **`get` is a use.** Move the node to the fresh end.
- **Dummy head and tail.** No empty-list special cases.
- **The node stores its key.** You need it to clean the map on eviction.
- **Update both structures on every write.** They must never disagree.
{{< /remember >}}

## Go deeper

- The problem statement: [LRU Cache on LeetCode](https://leetcode.com/problems/lru-cache/).
- The Python [OrderedDict documentation](https://docs.python.org/3/library/collections.html#collections.OrderedDict), which includes `move_to_end` and `popitem`.
- [Cache replacement policies on Wikipedia](https://en.wikipedia.org/wiki/Cache_replacement_policies) for LFU, clock, ARC and the rest of the family.
- A sibling design question on this site: [Min Stack](/teach/coding/min-stack/), where a second structure also buys a constant-time answer.

**With AI on the table.** The assistant will reach for `OrderedDict` or `functools.lru_cache`, and both are fine in real code. I ask you to add a time to live per key, then ask what happens when two threads call `get` together. The tool can write either change. You have to decide what the eviction rule is when an expired key is also the most recently used, and that decision is the interview.
