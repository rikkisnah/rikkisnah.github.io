---
title: "Bring a New Rack Platform into a Running Fleet"
date: 2026-12-09T09:00:00-08:00
difficulty: "Hard. Most of the answer is what you refuse to skip"
tags: ["GPU", "Vera Rubin", "NVL72", "Rack-Scale", "Qualification", "Fleet Operations"]
summary: "A new rack generation arrives while customers are running on the old one. If the rack is already your unit, the control plane carries over and the work is a new part type, a new firmware bundle and a new baseline. Bring it in through five gates that are written down before the first rack lands."
mermaid: true
draft: false
---

## The question

Your fleet is full of one generation of 72-GPU racks and customers are training on it. The next generation is coming: new GPUs, new NICs, young firmware, warmer liquid. How do you bring the new platform into the running fleet?

## Explain it to a ten-year-old

A bus company buys a new model of bus. Nobody puts it on the school run on day one. First the mechanics read the manual and list what is different. Then they drive it round the yard and break things on purpose to see how it fails. Then it carries the company's own staff for a few weeks. Then one friendly school tries it, with a mechanic's phone number. Only when it breaks down no more often than the old buses does it go on every route.

```mermaid
flowchart TB
  g1[1. Paper<br/>list every difference,<br/>name the services that change] --> g2[2. First racks in a lab<br/>bring-up, every workflow,<br/>fault injection, repair tests]
  g2 --> g3[3. Provider-owned production racks<br/>real workloads for weeks,<br/>early-life failure curve]
  g3 --> g4[4. First customer, by agreement<br/>small, a named engineer each side]
  g4 --> g5[5. General availability<br/>escape rate, repair time and yield<br/>match the current generation]
  g2 -. gate fails .-> g1
  g3 -. gate fails .-> g2
  style g2 fill:#fed7aa,stroke:#ea580c
  style g5 fill:#bbf7d0,stroke:#16a34a
```

## The trick

Make generation an attribute, never a fork of the code. If the rack is already the unit you track, sell and repair, a new generation is a new part type, a new bundle and a new baseline. The control plane stays. Then treat the introduction as a programme with gates, the way a firmware bundle is introduced, only longer, and write the gates down before the first rack arrives.

## The steps

Each step is a question I ask, with the answer I hope for. The worked example is the move from NVIDIA's GB200 to Vera Rubin, using only what the vendor has published.

1. **What is the new platform, in one minute?** The rack after Blackwell, published as Vera Rubin NVL72: 72 Rubin GPUs and 36 Vera CPUs in 18 compute trays, behind nine NVLink switch trays that form one 72-GPU domain. A new NIC and DPU generation, ConnectX-9 and BlueField-4. Liquid cooled. A modular tray with no cables, fans or hoses inside it, and vendor claims of hot-swappable trays and an NVLink switch that keeps running with a partly populated rack. I do not quote a rack power figure from memory.
2. **What stays the same?** The shape: one rack, 72 GPUs, 18 trays, nine switch trays, one NVLink domain. So the state machine, the workflow primitives and the inventory model carry over unchanged. That is the payoff of [designing the rack as one computer](/teach/gpu-ai/design-a-rack-as-one-computer/).
3. **What changes for provisioning?** Assembly gets faster and bring-up risk moves from cabling to firmware maturity. A tray with no internal cables or hoses has fewer hand-made connections, so fewer installation faults and faster swaps. Against that: young firmware, a new NIC and DPU, higher power and warmer liquid. Early racks get a longer burn-in and a tighter comparison with a reference rack, and the burn-in length comes down as the failure curve flattens.
4. **What changes for repair?** If the public claims hold, the two worst repairs of the current generation get smaller: a tray swap is faster, and replacing a switch tray may not stop the rack. Trusting the claim gives the benefit at once, and its first failure lands on a customer. I qualify first, which costs weeks, with three tests under a real job: pull and replace a switch tray, run with one tray absent and measure the slowdown, restart a switch tray's software. The result goes into the repair ladder as a rule.
5. **What changes for upgrades?** In-service change inside the rack becomes possible in principle, which could turn a rack-level window into a tray-at-a-time update. I ask the same things I ask of an in-service upgrade on a network switch: what is the loss during the change, what happens if it fails halfway, and which version pairs are supported. Until that is qualified, NVLink switch software stays in the host bundle and is flashed when the rack is handed back.
6. **So how do you introduce it?** Five gates.
   - **Paper.** Read the vendor's design, list every difference from the current generation, and decide which services change: usually inventory part types, hardware drivers, the bundle catalogue, burn-in tests and health baselines.
   - **First racks in a lab.** Bring-up, every workflow run end to end, fault injection, and the three repair tests.
   - **Provider-owned production racks.** Real workloads for weeks, to see the early-life failure curve.
   - **First customer, by agreement.** Small, with a named engineer on each side.
   - **General availability.** When escape rate, repair time and yield meet the numbers of the current generation.

## How the facts change

- **"You now have three generations in one fleet. What breaks?"** Nothing structural, if generation is an attribute. What grows is the test matrix. Each generation has its own bundle line, burn-in suite, baselines, spares pool and repair rules. The state machine, the workflow engine, the inventory and the customer API are shared. Three generations times two bundles times the driver range is the real cost, so "two bundles per generation" is a hard rule.
- **"The customer wants the new racks a month early."** The gates were agreed before the first rack arrived, because they cannot be negotiated honestly afterwards.
- **"What would you ask the vendor for?"** Four things that make the fleet operable. Failure data by part and lot, so spares can be sized before the first failure. A stated list of what restarts when each component is updated. Out-of-band access to every health signal, so nothing needs the customer's operating system. A reproducible bench test for every field failure code, to bring "no fault found" down.
- **"Have you run this platform in production?"** If the answer is no, say so: "I have not run it. From the public design, here is what changes and what I would test first." A bluffed hardware fact is the one mistake in this answer that cannot be recovered.

## In GPU infrastructure

One exit number for gate five is the escape rate: faults in a rack's first 30 days with a customer. The burn-in itself is in [Design a Burn-In Pipeline](/teach/gpu-ai/design-a-burn-in-pipeline/), and the firmware waves that carry a new bundle are in [Design a Safe Deployment System](/teach/systems/design-a-safe-deployment-system/).

## What I am listening for

- "What stays the same" answered before "what changes". It tells me the design had the right unit.
- Vendor claims treated as claims, with the three tests named.
- Gates with exit numbers: escape rate, repair time, yield.
- Plain honesty about what you have not run.

{{< remember >}}
- **Generation is an attribute.** New part type, new bundle, new baseline. Same control plane.
- **Five gates.** Paper, lab, provider-owned production, first customer, general availability.
- **Qualify the claim.** Pull a switch tray, run one tray short, restart switch software, all under a real job.
- **Write the gates before the first rack lands.**
- **Longer burn-in on a young platform,** shortened by the failure curve.
{{< /remember >}}

## Go deeper

- [Design a Bare-Metal GPU Lifecycle Service](/teach/systems/design-a-bare-metal-gpu-lifecycle-service/), the state machine that carries over.
- [Validate a Rack Before Production](/teach/linux-os/validate-a-rack-before-production/), the checks behind gate two.
- [NVIDIA Vera Rubin NVL72](https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/) and [NVIDIA GB200 NVL72](https://www.nvidia.com/en-us/data-center/gb200-nvl72/), the vendor pages. Re-read them before you quote a figure.

**With AI on the table.** The assistant will recite the specification sheet faster than you can. I ask which line on that sheet you would refuse to rely on until you had tested it yourself, and what the test is.
