---
title: "Count the Machines in a Network"
date: 2026-10-21T09:00:00-07:00
difficulty: "Medium. A small protocol with one sharp idea, and the interviewer wants the message count"
tags: ["Systems", "Distributed Protocols", "Graphs", "Message Complexity"]
summary: "No machine has the map. Each one knows only its neighbours. One machine asks how many there are. Send a question outwards, let the answers add up on the way back, and know exactly when you are done. Two messages per link."
mermaid: true
draft: false
---

## The question

A network of machines. Each machine knows only its direct neighbours and can send messages only to them. One machine is asked: how many machines are in the network? Design the protocol. Then say how many messages it sends and how long it takes. Expect a change half way through: "now give me the total free GPU memory instead of the count".

## Explain it to a ten-year-old

You want to know how many children are in the school, but you may only whisper to the children next to you. So you whisper: "count the people behind you, then tell me." Each child does the same to the children next to them. A child who has already been asked says "someone already asked me, count zero for me". A child with nobody new to ask says "one, just me". Every child waits for all their answers, adds one for themselves, and passes the total back to whoever asked them first. When all your own neighbours have answered, you add one for yourself and you have the number.

```mermaid
flowchart TB
  A[A starts<br/>total 9] -->|EXPLORE| B[B<br/>subtree 4]
  A -->|EXPLORE| C[C<br/>subtree 4]
  B --> D[D<br/>says 1]
  B --> E[E<br/>says 2]
  E --> H[H<br/>says 1]
  C --> F[F<br/>says 2]
  C --> G[G<br/>says 1]
  F --> I[I<br/>says 1]
  B -.->|already asked, 0| C
```

Solid arrows are the questions going out. The numbers are the answers coming back. The dotted link is a link between two machines that both already had a parent, so it carries a zero.

## The trick

The first question a machine receives decides its parent. That one rule turns any tangled network into a tree: every machine has exactly one parent, so every machine is counted exactly once, cycles or not. And because a machine answers only after everything below it has answered, the starter knows the count is complete the moment its last neighbour replies. No timeout, no guessing. The name for this is flood and echo.

## The steps

1. **Ask what you may assume.** Is the network connected? Are links reliable and two-way? Do machines have unique IDs? Can a machine crash during the count? Is there one asker or several? If the interviewer says "you decide": connected, reliable but slow links, asynchronous, no crashes at first, 100,000 machines with about 10 links each.
2. **Requirements, with the numbers to say out loud.**
   - The starter learns the exact count, and knows when the answer is complete.
   - It works on any connected graph, including one full of cycles.
   - Messages are O(E), where E is the number of links. Time is about the diameter D when links are equally fast.
   - Each machine remembers O(degree) state. A dead machine must not hang the count for ever.
3. **Say why the obvious ideas fail.**
   - Everyone floods their own ID to everyone: n floods of about 2E messages each, O(n × E), and nobody knows when the last ID has arrived.
   - Pass one token around the graph, depth first: 2E messages and correct, but it moves one hop at a time, so the time is O(E), not O(D).
4. **Entities: state and messages.** Per query each machine keeps a query ID, its parent, the set of neighbours it is still waiting for, and a running sum. Two messages:
   - `EXPLORE(query_id)`: join my tree and count what is below you.
   - `ECHO(query_id, count)`: my subtree has this many machines.
   - The query ID is the starter's ID plus a sequence number, so two counts can run at once without mixing.
5. **The protocol.**

```text
on EXPLORE(q) from s:
  if q is new:
    parent[q] = s; total[q] = 1
    waiting[q] = neighbours - {s}
    send EXPLORE(q) to everyone in waiting[q]
    if waiting[q] is empty: send ECHO(q, 1) to s
  else:
    send ECHO(q, 0) to s          # closes the link, adds nothing

on ECHO(q, c) from s:
  total[q] += c; waiting[q].remove(s)
  if waiting[q] is empty:
    if I started q: answer = total[q]
    else: send ECHO(q, total[q]) to parent[q]
```

   The starter behaves the same way with no parent: it sends EXPLORE to every neighbour and starts its total at 1.
6. **Walk one example.** Nine machines, twelve links, A starts.
   - A asks B and C. B takes A as parent and asks C, D and E. C takes A as parent and asks B, F and G.
   - B and C ask each other. Both already have a parent, so each replies 0. That link is closed.
   - D, H, G and I have nobody new below them. Each sends 1.
   - E hears 1 from H and 0 from F, and sends 2 to B. F sends 2 to C the same way.
   - B has 1 from D, 2 from E, 0 from C: it sends 4. C sends 4.
   - A has 1 + 4 + 4 = 9.
7. **Why it is correct, in three sentences.** The first EXPLORE fixes one parent per machine, so the parent links form a spanning tree. Each machine reports itself plus its children exactly once, to that one parent, so nobody is counted twice or missed. The starter finishes only when every neighbour has answered, and each of them answered only when its own subtree was done.
8. **Complexity.**
   - Messages: a tree link carries one EXPLORE down and one ECHO up. A non-tree link carries two EXPLOREs and two zero ECHOs, or just two messages if a crossing EXPLORE is treated as the answer. With that shortcut the total is exactly 2E. On the example: 12 links, 24 messages.
   - Time: D hops out and D hops back when links are equally fast. In the worst asynchronous case the tree can be deep and it is O(n) hops.
   - At scale: 100,000 machines × 10 links / 2 = 500,000 links, so about a million small messages. Cheap.
9. **Deep dive: failures.**
   - Lost message: the link layer retries, and receivers drop duplicates by query ID and sender.
   - A child dies while its parent waits: the parent would wait for ever. Parent and child exchange keep-alives while a query is open. On silence the parent drops the child and marks the answer PARTIAL. The starter re-runs with a new query ID.
   - Two starters at once: different query IDs, separate state, both finish.
   - No unique IDs: it still works. A machine only needs to tell its own links apart.
   - Machines join or leave mid-count: the answer is a snapshot of what was reachable during the run. Say that plainly.
10. **Deep dive: the follow-ups.**
    - "Sum the free GPU memory": each machine reports its own value instead of 1. This works for anything that can be combined in any order: sum, count, minimum, maximum. It does not give a median. For that, send small histograms up the tree.
    - "I need the number every ten seconds": keep the tree. Each machine sends its subtree sum to its parent every period, n - 1 messages each time.
    - "An estimate is fine and I want no tree to repair": gossip averaging, around O(n log n) messages, approximate, no single point of failure.

| Design | Messages | Time | Knows when done | Exact |
|---|---|---|---|---|
| Everyone floods | O(n × E) | O(D) | No | Yes |
| Token walk | 2E | O(E) | Yes | Yes |
| Flood and echo | 2E | O(D) to O(n) | Yes | Yes |
| Gossip averaging | O(n log n) | O(log n) rounds | No, it converges | Estimate |

## The board

{{< excalidraw png="/teach/systems/count-machines-board.png" src="/teach/systems/count-machines-board.excalidraw" title="Counting machines with flood and echo over a spanning tree" >}}

## In GPU infrastructure

On the fleet I work on, a control plane holds the inventory, so nobody counts hosts by whispering. But the same shape is there. Rack agents add up free GPUs and report one number to the zone, and the zone reports one number up again. That is the echo half of this protocol on a fixed tree. And when the inventory and reality disagree, an independent count that does not trust the inventory is exactly the tool you want. I say both in an interview: a real fleet has an inventory, and this protocol is for when there is none, or for checking it.

## What I am listening for

- Whether you ask if the network is connected and whether machines can crash, before you design anything.
- The parent rule, said clearly, as the thing that breaks cycles.
- How the starter knows it is done. "It waits a while" is the wrong answer.
- A message count with a reason: two per link, 2E, and the number for the example on the board.
- The dead child. One silent machine blocks the whole count unless you planned for it.

{{< remember >}}
- **First EXPLORE fixes the parent.** That builds a spanning tree and kills every cycle.
- **Answer only when everything below you has answered.** That is how the starter knows it is done.
- **Two messages per link, 2E in total.** About twice the diameter in time.
- **Any combinable value works.** Sum, count, min, max. Not the median.
- **The weak point is a silent child.** Keep-alives, a PARTIAL flag, and a re-run.
{{< /remember >}}

**With AI on the table.** The assistant will write flood and echo from memory. I ask it nothing. I ask you: machine E received the question and died before it answered. Show me, message by message, what B does and what number A reports.

## Go deeper

- [Wikipedia: Spanning tree](https://en.wikipedia.org/wiki/Spanning_tree). The structure the parent rule builds.
- [Wikipedia: Gossip protocol](https://en.wikipedia.org/wiki/Gossip_protocol). The approximate alternative when you do not want a tree.
- [Broadcast an Update to Every Machine](/teach/systems/broadcast-an-update-to-every-machine/). The same flood, without the echo.
