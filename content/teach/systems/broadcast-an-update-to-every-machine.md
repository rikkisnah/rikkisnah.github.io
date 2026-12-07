---
title: "Broadcast an Update to Every Machine"
date: 2026-10-22T09:00:00-07:00
difficulty: "Medium to hard. Easy for a tiny file, then the file becomes 50 GB"
tags: ["Systems", "Distributed Protocols", "Gossip", "Message Complexity"]
summary: "A new version must reach every machine, and machines only talk to their neighbours. Flood it for speed, add a slow background compare for the ones that missed it, and for a huge file send only the table of contents and let machines pull the pieces from each other."
mermaid: true
draft: false
---

## The question

A new version of a file must reach every machine in a network of 100,000 machines. Each machine can talk only to its neighbours. Design the protocol. Start with a small configuration file. Then make it a 50 GB model file. How do you know when everyone has it?

## Explain it to a ten-year-old

A rumour in a playground. You tell the children next to you. Each of them tells the children next to them, except the one who just told them. If someone hears the same rumour a second time, they say "I know" and do not pass it on again. That is why the rumour stops instead of going round for ever. But one child was at the dentist. So every few minutes each child also asks one friend "what is the latest you have heard?", and whoever is behind catches up. Fast spreading for most, slow checking for the rest.

```mermaid
flowchart LR
  P[Publisher<br/>version 7] --> A[Machine A]
  A --> B[Machine B]
  A --> C[Machine C]
  B --> D[Machine D]
  C --> D
  D -.->|already have 7, drop| C
  Z[Machine Z<br/>was switched off] -.->|every 10 s, compare and pull| D
```

## The trick

Split the problem in two. Speed comes from flooding: forward a new version once, drop any copy you already have. The guarantee comes from anti-entropy: every machine regularly compares versions with a neighbour and pulls if it is behind. Neither is enough alone. And when the file is big, stop pushing bytes. Flood only a small manifest, and let every machine pull hashed chunks from neighbours while serving the chunks it already holds.

## The steps

1. **Ask what you may assume.** How big is the update? Who publishes, one source or many? How fast must it land? Must we know that everyone has it? Can machines be down during the update? Defaults if you are told to decide: one publisher, versions only go up, a 1 KB config that must land in 10 seconds, a 50 GB file in 15 minutes, 100,000 machines with about 10 links each at 10 Gbps.
2. **Requirements, with the numbers to say out loud.**
   - Every live machine ends on the newest version. A machine that was down catches up when it returns.
   - A machine never goes back to an older version and never uses a half-received or corrupt file.
   - The publisher can see who has which version.
   - No single machine or link is essential. The publisher's load does not grow with the fleet.
   - Use at most 20 percent of a link, so serving traffic is not hurt.
3. **Three ways to spread a small update.**

| Way | Messages | Time | Survives a dead machine | Set-up |
|---|---|---|---|---|
| Flooding | 2E - (n - 1) | D hops | Yes, if the network is still connected | None |
| Spanning tree | n - 1 | Tree depth | No, the subtree below it is cut off | Build and repair |
| Gossip push | O(n log n) | O(log n) rounds | Yes | None |
| Anti-entropy | n per period | Catches the rest | Yes | None |

   Why 2E - (n - 1) for flooding: the publisher's machine sends on all its links, every other machine sends on all its links except the one the update arrived on. Add the link ends, 2E, and take away one for each of the other n - 1 machines. On a drawing with 9 machines and 12 links that is 24 - 8 = 16 messages. Eight deliver the update for the first time. Eight are duplicates that get dropped. A tree would send only the eight, and one dead machine would silence everything below it.
4. **The choice for the small file.** Flood the version, and run anti-entropy for stragglers: every 10 seconds each machine compares versions with one random neighbour. Behind means pull, ahead means push, equal means nothing. A machine that was off for an hour is current about 10 seconds after it comes back.
5. **Entities: state and messages.**

```text
Each machine: current_version, manifest, set of chunks held
ANNOUNCE(version, manifest_hash)       flooded, tiny
HAVE(version, chunk_bitmap)            to neighbours, when it changes
GET(version, chunk_no) -> bytes        pulled, checked against the hash
STATUS(machine, version, percent)      to the publisher, batched
```

6. **Data flow for the 50 GB file.**
   - Split it into 4 MB chunks: 50 GB / 4 MB = 12,800 chunks.
   - The manifest is the version plus a SHA-256 hash for every chunk: 12,800 × 32 bytes, about 400 KB.
   - Flood only the ANNOUNCE. Machines pull the manifest, then pull chunks from any neighbour that has them, rarest chunk first, several neighbours in parallel.
   - Every machine serves what it has while it downloads the rest, so capacity grows with the number of machines that have started.
   - Verify each chunk, then the whole file. Write to a new path and rename, so the switch is atomic.
7. **Deep dive: the arithmetic that decides the design.**
   - Total bytes: 100,000 × 50 GB = 5 PB, whatever the method.
   - 20 percent of 10 Gbps is 2 Gbps, which is 0.25 GB per second. So 50 GB takes 200 seconds per machine.
   - Whole file, store and forward, each machine feeding two others: log2 of 100,000 is about 17 generations. 17 × 200 seconds is 57 minutes. Too slow.
   - Chunked, upload while downloading: a 4 MB chunk moves on after about 16 ms, not after 200 seconds. The whole rollout is a few file-times, well inside 15 minutes.
   - The publisher uploads the file a few times, not 100,000 times.
8. **Deep dive: knowing that everyone has it.** Each machine puts its version on the heartbeat it already sends, batched by rack. The publisher's view is "wanted 7, almost all have 7, here are the fifty that do not". With no control plane at all, run an echo back up a spanning tree, as in [Count the Machines in a Network](/teach/systems/count-the-machines-in-a-network/).
9. **Deep dive: failures.**
   - Machine down during the flood: anti-entropy when it returns.
   - Network split: each side keeps what it has and heals by anti-entropy.
   - Corrupt chunk: the hash fails, discard it, fetch from another neighbour.
   - Two versions in flight: the highest wins. One publisher means versions have a total order.
   - Bad version: roll out to 1 percent, then 10, then all, with a health check between steps. Roll back by publishing the old content under a new, higher version number. Never ask machines to go backwards.
   - Slow machine: nobody waits for it. It shows up in the progress view.

## The board

{{< excalidraw png="/teach/systems/broadcast-update-board.png" src="/teach/systems/broadcast-update-board.excalidraw" title="Flooding an update across nine machines, with anti-entropy as the safety net" >}}

## In GPU infrastructure

This is how a new GPU driver, a host image or a set of model weights reaches a fleet. Two things change in real life. The rollout goes zone by zone, so a bad version stops in one zone. And a host that is running a training job is updated when the job ends, not in the middle of it, so "everyone has it" is never one moment. It is a list that shrinks over hours. The version on the heartbeat is what I look at, and the fifty hosts that are still behind are usually the interesting ones: drained, broken or unreachable. The weights case has its own lesson: [Design Model Weight Distribution](/teach/gpu-ai/design-model-weight-distribution/).

## What I am listening for

- "Drop it if I already have it" as the answer to cycles, without a prompt.
- The message count for flooding, and the minimum a tree would need, with the reason a tree is fragile.
- A plan for the machine that was switched off. Flooding alone forgets it.
- That bytes, not messages, are the problem for the big file, shown with arithmetic.
- A staged rollout and a rollback that moves the version forward.

{{< remember >}}
- **Flood for speed, anti-entropy for the guarantee.** Always add the second.
- **Flooding costs 2E - (n - 1).** A tree costs n - 1 and breaks when one machine dies.
- **Big file: flood the manifest, pull the chunks.** Upload while you download.
- **57 minutes whole, minutes chunked.** Do the sum out loud.
- **Roll back by rolling forward.** Old content, new higher version.
{{< /remember >}}

**With AI on the table.** The assistant will offer you a peer-to-peer design in one breath. I ask for the number: how long does the 50 GB file take to reach the last machine, and which one line of that sum changes if I halve the bandwidth cap?

## Go deeper

- [Wikipedia: Flooding in computer networking](https://en.wikipedia.org/wiki/Flooding_(computer_networking)). The basic rule and its variants.
- [Wikipedia: Gossip protocol](https://en.wikipedia.org/wiki/Gossip_protocol). Rumour spreading and anti-entropy.
- [Wikipedia: BitTorrent](https://en.wikipedia.org/wiki/BitTorrent). Chunks, hashes and rarest first, in production for two decades.
- [Design a Safe Deployment System](/teach/systems/design-a-safe-deployment-system/). The staged rollout in depth.
