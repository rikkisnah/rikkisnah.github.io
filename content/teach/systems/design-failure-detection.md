---
title: "Design Failure Detection"
date: 2026-10-23T09:00:00-07:00
difficulty: "Hard. The protocol is short, the proof that it meets the deadline is the interview"
tags: ["Systems", "Distributed Protocols", "Gossip", "Failure Detection"]
summary: "Ten thousand machines, no central monitor, and everyone must know within 15 seconds when one dies. Ping one random machine per round, ask friends before you accuse anyone, and let the news ride on the pings you already send. Then show the sum that fits the deadline."
mermaid: true
draft: false
---

## The question

A cluster has 10,000 machines and will grow to 100,000. When any machine dies, every other machine must know within 15 seconds. There is no central monitor. Design the protocol. Then say what changes if a central service is allowed.

## Explain it to a ten-year-old

A huge school with no teacher taking the register. If every child shouted "I am here" to every other child, nobody could hear anything. So instead, every half minute each child taps one random classmate on the shoulder: "are you there?" If there is no answer, the child does not panic. They ask three friends: "can you try tapping them too?" Only if nobody gets an answer do they say "I think Sam has gone home". And they do not shout it. They mention it the next time they tap someone, who mentions it the next time they tap someone. If Sam was only tying a shoelace, Sam hears the rumour and says "I am right here", and that beats the rumour.

```mermaid
sequenceDiagram
  participant B as Machine B
  participant A as Helper A
  participant E as Machine E, crashed
  participant C as Machine C
  B->>E: PING
  Note over B: no ACK in 200 ms
  B->>A: PING-REQ for E
  A->>E: PING
  Note over B: still nothing at round end
  B->>C: PING carrying E is SUSPECT
  C-->>B: ACK
  Note over C: C passes it on with its own pings
  Note over B,C: 3 s with no rebuttal, E is DEAD
```

## The trick

Three ideas, each fixing one problem. Random probing makes the load per machine constant, however big the fleet. Indirect probes and a suspicion period stop one slow link from becoming a false death. And piggybacking the news on ordinary pings spreads it to everyone in O(log n) rounds with no broadcast at all. This is the SWIM family of protocols.

## The steps

1. **Ask what you may assume.** Can any machine reach any other? What kind of failure: crashes and network cuts, or machines that lie? How bad is a false alarm? If told to decide: any machine reaches any other over IP, crash and cut-off only, false alarms are expensive because work gets moved for nothing.
2. **Requirements, with the numbers to say out loud.**
   - Completeness: every live machine learns of a death. Accuracy: a live machine is rarely called dead, and can clear its name.
   - Everyone knows within 15 seconds.
   - Load per machine stays constant as the fleet grows. No single point of failure.
   - Each message fits in one UDP packet.
3. **Show with numbers why the simple ideas fail.**
   - All-to-all heartbeats once a second: 10,000 × 9,999 is about 100 million messages per second.
   - Gossip the whole membership table: 10,000 entries × 16 bytes is 160 KB per message, per machine, per second. That is 1.6 GB per second across the fleet.
   - One central monitor: 10,000 heartbeats per period, cheap. But it is a single point of failure, and it only knows whether the monitor itself can reach a machine.
4. **Entities: state and messages.**

```text
Each machine: member list of {id, state, incarnation}
  state is ALIVE, SUSPECT or DEAD; plus a short queue of recent updates
PING(updates) / ACK(updates)
PING-REQ(target, updates)      please ping this one for me
updates = a handful of (machine, state, incarnation), piggybacked
```

5. **The protocol: one round every 500 ms, on every machine.**
   - Pick one member at random. Send PING. Wait 200 ms for the ACK.
   - No ACK: ask 3 other members to ping it for you. One bad link between two machines is not a death.
   - Still nothing at the end of the round: mark it SUSPECT and put that in your update queue.
   - Updates ride on every PING and ACK. Nobody broadcasts.
   - A machine that hears it is suspected replies ALIVE with its incarnation number raised by one. Only a machine may raise its own incarnation.
   - Not cleared after 3 seconds: DEAD. Gossip that too.
   - One ordering rule on every machine: the higher incarnation wins. At the same incarnation, DEAD beats SUSPECT beats ALIVE.
6. **Deep dive: prove the 15 seconds.**
   - First detection. Each round, every one of n machines picks a random target. The chance that nobody picks the dead one is about 1/e, so it is picked with probability about 63 percent per round. Expected 1.6 rounds, about 1 second.
   - Spread. The number of machines that know multiplies each round, so it takes O(log n) rounds. log2 of 10,000 is about 14 rounds, 7 seconds as a safe figure.
   - Suspicion period: 3 seconds.
   - Total: 1 + 7 + 3 = 11 seconds. Four to spare.
   - At 100,000 machines: 17 rounds to spread, 8.5 seconds. Still inside the budget, and the load per machine has not moved.
7. **Deep dive: message cost.**
   - Per machine per round: one PING and one ACK. Constant.
   - Fleet: 2n per round, two rounds a second, so 4n = 40,000 messages per second at 10,000 machines.
   - Extra on a failure only: 3 PING-REQs, 3 PINGs and their replies.
   - Against all-to-all at 100 million per second, that is 2,500 times less.

| Design | Messages per second, n = 10,000 | Message size | Single point of failure | Everyone knows in |
|---|---|---|---|---|
| All-to-all heartbeat | about 100 million | Tiny | No | 1 to 3 s |
| Central monitor | 10,000 per period | Tiny | Yes, unless replicated | The monitor's timeout |
| Gossip the whole table | 10,000 | 160 KB | No | O(log n) rounds |
| Random ping plus piggyback | 40,000 | Under 1 KB | No | About 11 s |

8. **Deep dive: false alarms and splits.**
   - A machine in a long pause: the indirect pings and the suspicion period give it time. It clears itself with a higher incarnation.
   - A machine that is itself overloaded sees everyone else as slow. It should lengthen its own timeouts when its ACKs keep arriving late, instead of accusing healthy machines.
   - Network split: each side marks the other DEAD. From where each side stands, that is correct. When the split heals, machines rejoin with a higher incarnation.
   - Packet loss: no retries. Next round's random choice is the retry.
   - New machine: contacts any member, gets the list, and is gossiped in.
9. **Deep dive: detection is not a decision.** Gossip says "probably dead". It can be wrong, and two sides of a split disagree. Anything that must happen exactly once, such as restarting a job elsewhere or taking over as leader, goes through a small replicated control plane with a lease and a fencing token. See [Design Leader Election](/teach/systems/design-leader-election/).
10. **If a central service is allowed.** Hosts heartbeat to a replicated collector: 10,000 hosts every 10 seconds is 1,000 messages per second. Simpler, and the right choice for a fleet inventory. Keep the gossip protocol for places that must have no centre, or between the control plane's own replicas.

## The board

{{< excalidraw png="/teach/systems/failure-detection-board.png" src="/teach/systems/failure-detection-board.excalidraw" title="Failure detection: random ping, indirect ping, then gossip" >}}

## In GPU infrastructure

In my day job the node agents heartbeat to a regional control plane. That is the simple answer and it is the right one, because the control plane needs an inventory anyway. The lesson from this protocol that I use every week is the last step. A missed heartbeat makes a host SUSPECT, nothing more. A GPU host that is checkpointing a large model to slow storage can go quiet for longer than you would like. If silence alone evicted the job, we would throw away hours of training because of a busy disk. So the suspicion gets a second opinion from another path, such as the out-of-band management controller, and only the control plane decides to move the work.

## What I am listening for

- The n squared number, computed, before you reach for anything clever.
- "Slow is not dead". Indirect probes or a suspicion state, in your own words.
- The deadline shown as a sum of three parts, not asserted.
- That both sides of a split are right from where they stand.
- That you would not restart a customer's job on gossip alone.

{{< remember >}}
- **One random ping per round.** Constant load per machine at any fleet size.
- **Ask three friends before you accuse.** Then SUSPECT, then DEAD.
- **News rides on the pings.** O(log n) rounds, no broadcast.
- **1 + 7 + 3 = 11 seconds.** Detect, spread, suspicion.
- **Detection is a hint.** Decisions go through a control plane with a fencing token.
{{< /remember >}}

**With AI on the table.** The assistant knows this protocol by name and will recite it. I change one number: the suspicion period drops from 3 seconds to 300 ms to hit a tighter deadline. Tell me what happens to the false alarm rate on a busy afternoon, and what you would measure to prove it.

## Go deeper

- [SWIM: Scalable Weakly-consistent Infection-style Process Group Membership Protocol](https://www.cs.cornell.edu/projects/Quicksilver/public_pdfs/SWIM.pdf). The original paper. Short and readable.
- [Wikipedia: Failure detector](https://en.wikipedia.org/wiki/Failure_detector). Completeness and accuracy, defined properly.
- [Wikipedia: Gossip protocol](https://en.wikipedia.org/wiki/Gossip_protocol). Why rumours spread in a logarithmic number of rounds.
