---
title: "A Switch Is Degraded, Not Dead"
date: 2026-12-08T09:00:00-08:00
difficulty: "Hard. The fault that passes its own health check"
tags: ["GPU", "Networking", "Switches", "Fabric", "Fleet Health", "Troubleshooting"]
summary: "A dead switch is easy: routing goes around it. A switch that is up, passes its health check and drops one packet in a thousand slows every job behind it. Find it by rates, by comparison with its peers and by traffic you send yourself, then decide whether the fabric is better with it or without it."
mermaid: true
draft: false
---

## The question

A switch in the training fabric is up and answers its health check. The jobs behind it are slow. How do you find a switch like that, and how do you decide whether to pull it, route around it, or leave it in?

## Explain it to a ten-year-old

A supermarket has twenty tills. When a till is closed, nobody queues there, so a closed till hurts nobody. Now picture a till that is open, with a smiling cashier who drops one item in every thousand on the floor. People keep queueing, and every trolley behind the dropped item waits. The manager finds that till in two ways: by comparing it with the other nineteen, and by sending a test shopper through every till. Then one question: is the shop faster with that till open or shut?

```mermaid
flowchart TB
  sig["Signals as rates<br/>errors / speed and width / flaps /<br/>drops and pauses / probes / job step time"] --> peer[Compare with peers<br/>at the same tier]
  peer --> narrow{Fault is<br/>one port?}
  narrow -- yes --> port[Isolate that port]
  narrow -- no --> margin{Remaining paths carry<br/>the load with margin?}
  margin -- yes --> drain[Drain the switch<br/>inside the pod's budget]
  margin -- no --> choice[Customer chooses:<br/>slow now, or a short outage for a swap]
  drain --> swap[Replace, verify, return]
  choice --> swap
  style peer fill:#fed7aa,stroke:#ea580c
  style choice fill:#fecaca,stroke:#dc2626
```

## The trick

A degraded switch is worse than a dead one, because routing does not avoid it. Detect it by rates and by comparison with its peers, plus traffic you send yourself. Then ask one question: is the fabric better with this switch or without it? Narrow the fault to the smallest thing first, and take things out only within a budget.

## The steps

Each step is a question I ask, with the answer I hope for.

1. **What is a degraded switch?** A switch that is up, passes its health check, and hurts traffic. It takes several forms: a port with a rising corrected-error rate, a link that trained at lower speed or on fewer lanes, a link that flaps, one line card or ASIC dropping a share of packets, a stuck queue or a pause-frame storm on a lossless fabric, a control plane that is slow to program routes, or a fan or power supply down so the switch runs on no margin.
2. **How do you detect it?** Six signals, each read as a rate.
   - Corrected and uncorrected error counters per port show a link going bad before it fails.
   - Link speed and width against the expected values show a link that came up degraded.
   - Flap count per link per hour shows an unstable cable or optic.
   - Drops, pause frames and queue depth per port show congestion or a stuck queue.
   - Probe traffic across every path shows loss the counters do not admit to.
   - The job's step time against its baseline shows what the customer feels.

   Then compare each switch with the others at its tier. A leaf with ten times the median error rate is a suspect even if every counter is "within spec".
3. **A leaf is dropping 0.1% of packets. What do you do?** Three options. Leave it in: the full path count stays, but on a lossless fabric a small loss rate causes large stalls, and every job touching the leaf is slow. Drain it: traffic is clean, bandwidth is lower, and hosts single-homed to that leaf lose the port. Isolate one port: the smallest change, and it works only if the fault is one port. My pick is to narrow first, one port and then one switch, and to drain if the remaining paths carry the load with margin. If the leaf has single-homed GPU ports, the choice is the customer's: slow now, or a short outage for a swap.
4. **When do you pull it, and when do you leave it?** Pull when the spare capacity is there and the trend is worsening. Leave it, with a watch, when removal costs more than the degradation. A starting rule, with thresholds that are assumptions to tune: uncorrected errors above zero, or corrected errors doubling week over week, or two flaps a day, moves a link to "replace at the next window". Any loss the customer can see moves it to "now". Record the decision and its evidence, so the rule can be judged later.
5. **What does the customer see?** The same state the provider sees: which of their racks are affected, what is being done, and by when. One event per affected domain, something like `fabric.degraded {domains[], scope, impact_estimate, action, eta}`. If the choice is theirs, the event carries the choice and a deadline for it.

## How the facts change

- **"Three of the four spines in a pod are degraded."** Automatic drains have a budget per pod. Draining three spines out of four leaves the fabric worse than the degradation did.
- **"It is an NVLink link inside the rack, running at reduced width."** One slow link slows the whole rack's job, so the tray is the suspect and the link is the evidence. Find the end at fault: the GPU side, the switch-tray side, or the cable cartridge between them. If the fault moves when the tray is swapped, it was the tray. If it stays with the slot, it is the cartridge or the switch port, which is a rack-level repair. Verify with link training at full width and the rack test against baseline.
- **"Links are flapping across one whole row."** A pattern across a row is usually not the switches. Look at what the row shares, most likely first: one batch of cables or optics, a recent software or firmware rollout, temperature in that row, power to that row, recent hands-on work nearby. The inventory answers the first two in one query: common lot, common version. Stop any rollout in progress until the cause is known.
- **"How much spare fabric do you build in?"** Enough to lose one switch at the widest tier and still carry full load. No margin is cheapest, and every failure and upgrade becomes a customer event. One spare spine per pod makes drains and upgrades invisible for a fixed share of switch and optics cost. Dual-homed GPU ports make leaf failures invisible too, and double the most expensive ports in the fabric. My pick is a spare at the spine tier, single-homed leaves, a fast swap and spare leaves on site, because doubling leaf ports is rarely worth it for training.

## In GPU infrastructure

A collective such as all-reduce waits for its slowest member, so one lossy port slows every GPU in the job. See [All-Reduce Explained](/teach/gpu-ai/all-reduce-explained/). The host-side view of one bad link is in [A Link Is Flapping on an RDMA Network](/teach/linux-os/a-link-is-flapping-on-an-rdma-network/). This lesson is the same fault seen from the switch, where one decision touches many hosts.

## What I am listening for

- "Up" and "healthy" kept apart. A health check that passes is one signal out of six.
- Comparison with peers. "Within spec" is not the test; ten times the median is.
- Narrowing before draining: one port, then one switch.
- A budget on automatic drains, said before I ask about three spines.

{{< remember >}}
- **Degraded is worse than dead.** Routing avoids a dead switch and keeps using a sick one.
- **Rates, peers, probes.** Counters as a rate, each switch against its tier, plus traffic you send yourself.
- **Narrow first.** One port, then one switch, and drain only if the rest carries the load.
- **Drains have a budget.** Three spines out of four is worse than three sick spines.
- **A row-wide pattern is a shared cause.** Lot, version, heat, power, hands.
{{< /remember >}}

## Go deeper

- [Design the Training Network](/teach/gpu-ai/design-the-training-network/), the fabric this switch sits in, and why it must be lossless.
- [Investigate a Fleet-Wide Problem](/teach/linux-os/investigate-a-fleet-wide-problem/), for the row-wide case.
- [What Runs on the Switch Trays of a 72-GPU Rack](/teach/linux-os/what-runs-on-the-switch-trays/), for the NVLink case.
- [Data center bridging](https://en.wikipedia.org/wiki/Data_center_bridging), the priority flow control behind "pause-frame storm".

**With AI on the table.** The assistant will list the signals. I give you a table of twelve leaves with their error rates, all inside the vendor's limit, one of them ten times the median, and ask which you drain and what the fabric looks like afterwards. The second half is the answer I am grading.
