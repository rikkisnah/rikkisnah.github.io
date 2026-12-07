---
title: "Design Leader Election"
date: 2026-10-24T09:00:00-07:00
difficulty: "Hard. The first answer is easy, then the network splits"
tags: ["Systems", "Distributed Protocols", "Consensus", "Leader Election"]
summary: "Machines must agree on exactly one coordinator. Highest ID wins is fine until the network splits and each half crowns its own. The fix is a rule two halves cannot both satisfy: a majority, one vote per term, and a number the resource checks."
mermaid: true
draft: false
---

## The question

A group of machines in a network must agree on exactly one coordinator. Each machine has a unique ID and knows only its neighbours. Design the protocol. Then the coordinator dies. Then the network splits in two.

## Explain it to a ten-year-old

A class needs one captain. The easy rule: the tallest child is captain. Everyone compares heights with their neighbours and soon the whole class agrees. Now a wall comes down the middle of the room. Each half picks its own tallest child, and there are two captains giving different orders. So change the rule. To be captain you need the votes of more than half of the whole class, and each child may vote once per election. Two different halves cannot both have more than half. The smaller side simply has no captain for a while, and that is on purpose. Last, every election has a number. If an old captain wakes from a nap and gives an order with an old number on it, everyone ignores it.

```mermaid
flowchart TB
  f[Follower<br/>hears heartbeats] -->|silence for 1.5 to 3 s| c[Candidate<br/>term plus 1, votes for itself]
  c -->|votes from a majority| l[Leader<br/>heartbeat every 500 ms]
  c -->|split vote, random wait| c
  c -->|sees a higher or equal term leader| f
  l -->|sees a higher term| f
  l --> w[Every write carries the term]
  w --> s{Store: term lower<br/>than the highest seen?}
  s -- yes --> rej[Reject the write]
  s -- no --> ok[Accept]
```

## The trick

Safety comes from arithmetic, not from being careful. Any two majorities of the same group share at least one member, and a member votes once per term, so there can be at most one leader per term. Then make the term number do a second job: it is the fencing token. Every write carries it, and the store refuses anything lower than the highest it has seen. That protects you from the old leader that does not know it lost.

## The steps

1. **Ask what you may assume.** What does the coordinator do? Which matters more, never two coordinators, or always having one? Can machines crash, can the network split? Does everyone vote, or a small group? If told to decide: the coordinator hands out work, so two at once does harm. Never two, and a short gap with none is acceptable.
2. **Requirements, with the numbers to say out loud.**
   - Safety: at most one coordinator at any time.
   - Liveness: if a majority of voters can talk to each other, one gets elected.
   - Every machine can find out who leads. An old coordinator that wakes up can do no harm.
   - A new coordinator within 5 seconds of a crash.
   - The cost must not grow with the fleet. Say 100,000 machines, of which 5 vote.
3. **First answer: highest ID wins, with no failures.**
   - Every machine sends its neighbours the highest ID it has seen, and sends again only when it learns a higher one. After D hops, where D is the diameter, all agree.
   - Cost: O(D × E) messages when it runs in rounds, O(n × E) in the worst case.
   - Better: each candidate starts a flood and echo wave tagged with its ID (see [Count the Machines in a Network](/teach/systems/count-the-machines-in-a-network/)). A machine joins only the highest wave it has seen. Only the highest wave completes, so the winner knows it won.
   - On a ring, the classic is Chang and Roberts: O(n log n) messages on average, O(n squared) in the worst case.
4. **Say why that is not enough.** Split the network and each side finds its own highest ID. Two coordinators, both handing out the same GPU. A better flood does not fix this. A rule that two sides cannot both satisfy does.
5. **Entities: state and messages.**

```text
5 voters. Each keeps on disk: current_term, voted_for. In memory: role.
RequestVote(term, candidate) -> granted or refused
Heartbeat(term, leader)         every 500 ms
One vote per voter per term. Terms only go up.
The term is also the fencing token.
```

6. **The protocol.**
   - A follower that hears no heartbeat for a random 1.5 to 3 seconds raises its term by one, votes for itself, and sends RequestVote to the others.
   - A voter grants its vote if it has not voted in this term. If the voters also replicate a log, the candidate must not be behind on it.
   - Three votes of five makes a leader. It sends heartbeats at once.
   - Anyone who sees a higher term steps down to follower.
7. **Quorum arithmetic.**

| Voters | Quorum | Failures survived |
|---|---|---|
| 3 | 2 | 1 |
| 4 | 3 | 1 |
| 5 | 3 | 2 |
| 9 | 5 | 4 |

   An even number adds cost, not safety. Put 5 voters across 3 zones, not 100,000 machines in a vote. The rest of the fleet are clients that ask "who leads, and in which term?". Often you do not build this at all. You take a lease from a coordination service such as etcd or ZooKeeper, which gives you a number that only goes up.
8. **Deep dive: the split.** Take nine voters with a quorum of five, and cut off two of them. The two hear no heartbeat. One raises its term and asks for votes. It collects 2 of 9. No leader on that side, so it refuses to hand out work. The seven on the other side still have a quorum and carry on. When the links heal, the returning machine arrives with a higher term, the leader steps down, and one fresh election runs among all nine. A short gap, never two leaders. A pre-vote step, "would you vote for me?" before raising the term, avoids even that gap.
9. **Deep dive: the old leader that wakes up.** Leader L of term 4 pauses for 10 seconds. The others elect M in term 5. L wakes and still believes it leads. Every write L makes carries term 4. The store and the agents remember 5 and reject it. The protection lives at the resource, not in L's head. A lease on its own is not enough, because it depends on clocks and on nobody pausing at the wrong moment. The lock version of this argument is in [Design a Distributed Lock](/teach/systems/design-a-distributed-lock/).
10. **Complexity.**
    - Election among 5 voters: 4 RequestVotes and 4 replies, 8 messages. O(voters), independent of the fleet.
    - Steady state: 4 heartbeats every 500 ms.
    - Time to a new leader: the 1.5 to 3 second timeout plus one round trip.
    - Telling the fleet: machines learn the leader on their next heartbeat reply. O(n) messages, spread over a few seconds.
11. **Failures and edge cases.**
    - Two candidates in one term: the votes split, nobody reaches three, both time out. Random timeouts make a repeat unlikely.
    - A voter restarts: its term and vote are on disk, so it cannot vote twice in a term.
    - Two of five voters dead: still works. Three dead: it stops, safely.
    - No protocol can promise both safety and progress on a network with no timing bounds and even one crash. Keep safety always, and use timeouts to get progress in practice.

| Design | Messages per election | Safe when the network splits | Winner knows it won |
|---|---|---|---|
| Flood the highest ID | O(D × E), worst O(n × E) | No, one leader per side | Only if D is known |
| Echo waves, highest survives | O(n × E) worst | No | Yes |
| Ring, Chang and Roberts | O(n log n) average | No | Yes |
| Majority vote with terms | O(voters), 8 for 5 | Yes | Yes |

## The board

{{< excalidraw png="/teach/systems/leader-election-board.png" src="/teach/systems/leader-election-board.excalidraw" title="Leader election by majority vote: nine voters, a split, and the side that cannot elect" >}}

## In GPU infrastructure

A GPU scheduler is the textbook case. One leader places jobs, a standby waits. If both believe they lead for even a few seconds, the same eight GPUs go to two training jobs, and both jobs die in confusing ways half an hour later. So the scheduler leader holds a lease from a small quorum, every reservation it writes carries the term, and the allocation store rejects a lower one. The node agents check it too: a "start this job" command with an old term is dropped. When I am asked "what if the scheduler dies" in a GPU design round, this lesson is the deep dive.

## What I am listening for

- The simple flood first, with its cost, before the heavy machinery.
- "Each side elects its own" as soon as I say the word split.
- Why a majority, in one sentence: two majorities always overlap.
- The paused leader. If your only defence is a timeout, you have not finished.
- That five voters decide, not the whole fleet.

{{< remember >}}
- **Highest ID wins is fine until the network splits.** Then it elects two.
- **Majority plus one vote per term.** Two majorities overlap, so one leader per term.
- **The term is the fencing token.** The store rejects a lower one.
- **Five voters, quorum three, survives two.** Cost does not grow with the fleet.
- **Never two leaders beats always one leader.** A leaderless minority is by design.
{{< /remember >}}

**With AI on the table.** The assistant will hand you a correct Raft summary. I ask where, in your design, the term number is checked outside the voters. Name the component and the line of the write path. If the answer is "nowhere", the paused leader wins.

## Go deeper

- [Raft](https://raft.github.io/). The paper and the visualisation. Ten minutes with the animation is worth an hour of reading.
- [Wikipedia: Chang and Roberts algorithm](https://en.wikipedia.org/wiki/Chang_and_Roberts_algorithm). The ring election and its message count.
- [Wikipedia: Leader election](https://en.wikipedia.org/wiki/Leader_election). The family of algorithms by network shape.
