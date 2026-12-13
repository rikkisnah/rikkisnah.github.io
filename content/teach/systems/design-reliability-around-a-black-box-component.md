---
title: "Design Reliability Around a Black-Box Component"
date: 2026-12-05T09:00:00-08:00
difficulty: "Hard. There is no box to draw until you say what you refuse to trust"
tags: ["Systems", "Reliability", "Third-Party Dependencies", "Firmware", "Telemetry", "Rollout"]
summary: "Your service depends on a closed component you cannot read, patch or log into. You cannot make it reliable, so you make the platform reliable around it: watch it from outside, put a deadline on every call, control how new versions arrive, and make each failure cheap."
mermaid: true
draft: false
---

## The question

You own a server platform. On its critical path sits a closed third-party stack: firmware, a driver, a management controller. You cannot read its source or change it. You see it only through out-of-band telemetry, and you get nothing from inside the customer's instance. Design the reliability strategy.

I follow with two changes: a vendor reset call documented at 2 seconds that sometimes takes 30, and a vendor bug whose fix is a quarter away.

## Explain it to a ten-year-old

A bakery has an oven that is welded shut, with no window. The baker cannot fix it or look inside. So she hangs her own thermometer on the outside and bakes one test loaf every morning, because she knows what a good loaf looks like. She sets her own kitchen timer and ignores the oven's bell. When the maker sends a new model, she tries it in one shop for a week before the other shops get it. And she keeps a spare oven, so a broken one costs her a tray of bread and not the whole day.

```mermaid
flowchart TB
  bb[Closed component<br/>firmware, driver, controller]
  see[1. See it from outside<br/>out-of-band telemetry, own probes, peer compare] --> bb
  bound[2. Bound every call<br/>measured deadline, per-host state, verify effect] --> bb
  change[3. Control how it changes<br/>qualify, pin, staged rollout, auto halt] --> bb
  bb --> cheap[4. Make failure cheap<br/>drain, replace from spares, rate limit]
  bb -. evidence bundle .-> vendor[Vendor loop<br/>track fix times]
  style bb fill:#e5e7eb,stroke:#374151
  style cheap fill:#fed7aa,stroke:#ea580c
```

## The trick

Say your position in one breath before you draw anything: "I treat a closed component as an unreliable dependency whose contract I do not trust. I cannot make it reliable, so I make the platform reliable around it." Then give four parts: see it from outside, bound every interaction, control how it changes, make failures cheap.

## The steps

1. **See it from outside.** The component's own health report is one input, and a weak one. Collect out-of-band telemetry from the management controller. Run probes that the platform owns: a known workload with a known answer on idle hosts. Compare each host with peers on the same version.

2. **Say what you cannot see.** With out-of-band data only, anything inside the driver or the customer's workload is dark. Name the gap and how you cover it: health signals the customer can opt in to share, and probes during maintenance windows.

3. **Bound every interaction.** Every call into the component can be slow, can hang, and can report success when nothing happened. Set deadlines from the tail latency you measure. Keep a state machine per host, so a hung call is a state the host sits in and a worker thread stays free. After each call, verify the effect yourself.

4. **Control how it changes.** New versions are the main source of new failures. Qualify each version in the lab. Ship one pinned, tested bundle. Roll out in stages with a soak at each stage, and halt automatically when health regresses. Know which updates cannot be rolled back and treat those as one-way doors.

5. **Make failures cheap.** It will fail. Detect, drain, and replace from a spare pool. Rate-limit every automatic action so a false alarm cannot drain the fleet. Place customers so one failure costs one host or one rack.

6. **Run a vendor loop with evidence.** Capture every failure as a bundle: versions, out-of-band logs, a timeline. The vendor should be able to accept it without a call. Track how long their fixes take: that number is a design input. Where a second source or a degraded mode exists, keep it for the paths that matter most.

## The board

{{< excalidraw id="STJvttnaWWl4PPZUKG4X" png="/teach/systems/design-reliability-around-a-black-box-component-board.png" src="/teach/systems/design-reliability-around-a-black-box-component-board.excalidraw" title="Reliability around a black-box component: answer board" >}}

The closed component is the grey dashed box. Everything else is yours. Solid arrows are the normal path in the order I would draw them. Dashed red is what happens when a call runs past its deadline. The source file also has the spoken answer in a column on the left.

## How the facts change

**The reset is documented at 2 seconds and sometimes takes 30. What do you change?**

The documented figure describes a typical call. Design to what you measure.

- The reset becomes asynchronous: request, poll, verify, with the host in a "resetting" state. Nothing waits on it in line, so a 30-second reset costs one host 30 seconds and leaves the worker pool alone.
- Deadlines and an escalation ladder come from the measured distribution. If the 99.9th percentile is 30 seconds, the deadline is around 45. Past the deadline, do not fire the same reset again, because a second reset during a slow one can make it worse. Go up a level: device reset, then host power cycle, then drain and replace.
- Limit concurrency. If slow resets cluster in time, you are probably the cause: many resets at once through one management controller or one firmware lock. Rate-limit resets per rack and per controller.

Then recompute every recovery promise that assumed 2 seconds, and take the slow cases to the vendor with version, load and timing.

**A crash is traced to the vendor's driver. The fix is next quarter. The customer is escalating today.**

The customer does not care whose bug it is, so you own it.

- The customer, within the hour: what we know, what we are doing, when the next update comes. Say the cause is identified and what happens to their workload this week. Leave the vendor out of it.
- Mitigation this week, without the fix, in order of preference. Pin them to the last driver version that did not show the bug, if their workload allows. Find the trigger and avoid it: a feature flag, a setting, a workload pattern. If neither works, make the crash cheap: detect it in seconds, restart automatically from the checkpoint, and credit the lost time. Test each option on your own hardware first.
- The vendor, at the right level: a reproduction they can run and the fleet-wide count. "Next quarter" is a default. An interim build for one customer on a pinned version is often possible when the evidence is complete. Ask for it, with a date.

For your own leadership, one page: customer impact, the mitigation in place, the vendor's committed date, and the risk if it slips. Afterwards, fix why a customer found it first: that driver version passed your qualification, so the qualification is missing a case.

## In GPU infrastructure

This is the normal condition on a GPU fleet. The GPU firmware and the driver are closed. Where the customer owns the operating system, the operator sees what the management controller reports, usually over Redfish, and little else. So the outside view is that telemetry plus known-answer tests on idle machines, as in [Design a Fleet Health Score and Repair Loop](/teach/gpu-ai/design-a-fleet-health-score/). A firmware bundle is qualified on a few racks, soaked, then widened, and a regression halts it. [Design a Safe Deployment System](/teach/systems/design-a-safe-deployment-system/) covers that pipeline.

## What I am listening for

- The position, said first.
- On the slow reset: a change to the design. An investigation plan answers a different question.
- On the vendor bug: you accept the premise that it is traced, and you offer more than "move the customer".
- A limit on your own automation. The worst day is your health system draining healthy hosts on a false alarm.
- One-way doors named: which firmware updates cannot be undone.

{{< remember >}}
- **Unreliable dependency, untrusted contract.** Make the platform reliable around it.
- **Four parts:** see it from outside, bound every call, control how it changes, make failure cheap.
- **Design to the measured tail.** Async reset, deadline near 45 seconds for a 30-second tail, then escalate a level.
- **Pin, avoid the trigger, or make the crash cheap.** Three mitigations that need no vendor fix.
- **Evidence bundles and tracked fix times.** The vendor loop is part of the design.
{{< /remember >}}

**With AI on the table.** An assistant will give you retries, timeouts and a circuit breaker. I give you a reset that has been running for 50 seconds on a host with a customer on it, and a second host on the same controller that also needs a reset. Tell me what the state machine does next for each.

## Go deeper

- [Design Failure Detection](/teach/systems/design-failure-detection/), for telling slow from dead.
- [Redfish](https://www.dmtf.org/standards/redfish), the standard interface to a management controller.
- [Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/), on deadlines and on retries that make an outage worse.
