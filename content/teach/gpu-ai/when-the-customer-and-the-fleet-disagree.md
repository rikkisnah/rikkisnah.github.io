---
title: "When the Customer and the Fleet Disagree"
date: 2026-12-11T09:00:00-08:00
difficulty: "Medium. No new technology, and most candidates still lose it"
tags: ["GPU", "Customer", "Fleet Health", "Repair", "Burn-In", "Operations"]
summary: "The customer says the hardware is faulty. Your checks say it is fine. Settle it with evidence both sides can read and a reproduction on neutral ground, then apply the same habit to spares, slipped dates, burn-in exceptions and maintenance: rules set in advance, and one event stream that both sides see."
mermaid: true
draft: false
---

## The question

A large training customer on bare-metal GPU racks says one of their racks is faulty. Your health checks say it is fine, and you suspect their software. How do you settle it? Then tell me how you handle the other arguments a provider has with a customer: agents on hosts, spares, dates, burn-in and maintenance.

## Explain it to a ten-year-old

You hire a car and tell the garage it pulls to the left. The garage's checklist says the car is fine. Shouting gets nobody anywhere. So the garage shows you the car's logbook, then drives the same car round its own test track with its own driver while you watch the dials. If it pulls, the car is faulty and they fix it. If it drives straight, you get the car back with the test sheet, and your complaint still goes in the logbook. If you come back a third time with the same complaint, the garage stops arguing and treats it as the car.

```mermaid
flowchart TB
  d[Customer: hardware.<br/>Provider: software.] --> e[Share the evidence<br/>rack baseline, event history,<br/>out-of-band counters]
  e --> r[Reproduce on the provider's<br/>diagnostic image, same hardware]
  r -- fails --> hw[Hardware: repair it]
  r -- passes --> back[Return it with the result attached.<br/>Count the symptom on the serial's history.]
  back --> again{Recurs for the customer<br/>three times?}
  again -- yes --> hw
  again -- no --> watch[Keep watching]
  style r fill:#fed7aa,stroke:#ea580c
  style hw fill:#fecaca,stroke:#dc2626
```

## The trick

Decide the rule before the argument. Each dispute here has the same cure: evidence both sides can read, a rule that was written before anyone was upset, and one stream of events that feeds the provider's view and the customer's view alike.

## The steps

Each step is a question I ask, with the answer I hope for.

1. **What does the customer want?** Capacity on the date, a cluster that stays usable, and no surprises. The last is the one engineering can lose without noticing. A customer who learns of a degraded rack from their own dashboard has a provider they cannot plan around. So every state change that touches them is an event with evidence, sent before or as it happens.
2. **Whose fault is it?** Start with what both sides can read: the baseline for that rack, the event history, and the out-of-band counters. Then reproduce on neutral ground: the provider's diagnostic image on the same hardware. If it fails there, it is hardware. If it passes, the tray goes back with the result attached, and the customer's symptom is still counted on that serial's history. "It is your code" without evidence ends trust.
3. **What if you are wrong?** The provider is sometimes wrong. A fault that passes the diagnostic and recurs for the customer three times is treated as hardware.
4. **The customer refuses to run any provider software on their hosts.** That is a legitimate choice on bare metal, and health must still work. Requiring an agent gives rich signal, and some customers will not accept foreign software. Out-of-band telemetry needs no consent and is coarser, with no process context for a fault. A customer-run exporter built from a published reference lets them control what leaves the host, and they have to run it. My pick: out-of-band always on as the floor, the agent as the default, the exporter for those who refuse. The service terms say that diagnosis is slower without an agent.
5. **Two customers need the same spare trays today.** A rule set in advance, never a decision by whoever is on call. Spares are pooled per site, with a reserved share per large contract and a shared remainder. Inside the shared part the order is safety first, then the customer with the larger share of capacity out, then arrival order. The parts record shows the shortage before the repair is dispatched, so each customer is told a real time.

## How the facts change

- **"The delivery date will slip by three weeks."** Tell them as soon as the forecast moves, with the cause, the new range, and what they can have on the original date. The pipeline view gives the cause by stage. Offer the tranche that is ready. Bad news that arrives early with a plan costs some trust. Bad news found on the day costs the next contract.
- **"They ask you to skip burn-in to get capacity sooner."** No to skipping, yes to showing them the trade. Skipping gains days, the early-life failures land in their job, and they will not remember agreeing. Shortening burn-in for racks from an integrator and lot with a clean record gains some days with evidence, at the price of more escapes than a full burn-in. I shorten by data. The gate itself does not move for one customer, because the next customer inherits the rack.
- **"How do you tell them about planned maintenance?"** One event per affected domain, with the reason, the window, the expected impact and their choices. Something like `maintenance.scheduled {domains[], component, reason, window, impact, can_defer_until, alternatives[]}`. They can accept, propose another window before the deadline, or ask for a spare domain to move to. Notice periods are in the contract, by severity.
- **"What does their dashboard show?"** The state the provider sees: contracted, healthy, degraded and out, per cluster and per rack, with the reason and the time to restore for anything that is not healthy. All of it comes from the same event stream as the API, so the dashboard and their own automation never disagree.

## In GPU infrastructure

The fleet health score ends on this exact case: the score says healthy and the customer says slow. See [Design a Fleet Health Score and Repair Loop](/teach/gpu-ai/design-a-fleet-health-score/). This lesson is that answer. The gate that does not move for one customer is in [Design a Burn-In Pipeline](/teach/gpu-ai/design-a-burn-in-pipeline/).

## What I am listening for

- Shared evidence before any opinion about whose fault it is.
- The sentence "the provider is sometimes wrong", and a rule for when to stop arguing.
- Rules for spares that exist before the shortage.
- Bad news told early, with a cause, a range and an offer.

{{< remember >}}
- **Capacity on the date, a usable cluster, no surprises.** The third is the easy one to lose.
- **Shared evidence, then a reproduction on neutral ground.** Same hardware, the provider's diagnostic image.
- **Three recurrences is hardware,** whatever the diagnostic says.
- **Out-of-band is the floor.** Agent by default, exporter for those who refuse.
- **Rules before the argument.** Spares order, notice periods and the burn-in gate are written down first.
{{< /remember >}}

## Go deeper

- [Reliability Arithmetic for Big Training Jobs](/teach/gpu-ai/reliability-arithmetic-for-big-training-jobs/), for what goes in the SLA and how credits are computed.
- [A Switch Is Degraded, Not Dead](/teach/gpu-ai/a-switch-is-degraded-not-dead/), for an event that carries a choice for the customer.
- [Redfish](https://www.dmtf.org/standards/redfish), the standard interface behind most out-of-band telemetry.

**With AI on the table.** The assistant will draft a polite maintenance notice in seconds. I ask what the customer can do with it: which field lets them say no, and by when. A notice with no choice in it is an announcement.
