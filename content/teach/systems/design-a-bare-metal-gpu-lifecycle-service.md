---
title: "Design a Bare-Metal GPU Lifecycle Service"
date: 2026-10-15T09:00:00-07:00
difficulty: "Hard. Three questions in one: a state machine, a firmware pipeline and the handful of workflows everything else is built from"
tags: ["Systems", "GPU", "Bare Metal", "State Machine", "Firmware", "Workflows", "Fleet Operations"]
summary: "A rack of GPUs arrives on a truck and, some years later, leaves on one. In between it is validated, rented out whole, repaired, updated and wiped. Design the service that owns that life: one state per rack, every change a recorded and resumable workflow, and no way back to a customer except through a scrub and a passing test."
mermaid: true
draft: false
---

## The question

You run a cloud that rents whole GPU racks as bare metal. The customer gets the machines themselves, with no hypervisor in between. Design the service that manages a rack from delivery to retirement.

The round comes as a conversation, usually in three parts. First: "Walk me through the lifecycle in five minutes, as a state machine." Second: "The vendor ships new firmware, or a customer wants their own. How does that change things?" Third: "Name the services and the basic workflows. A host reports a GPU error under a running customer. What does the system do?"

## Explain it to a ten-year-old

Think of a holiday cottage. Before the first guests, an inspector checks every tap and switch, then runs everything hard for a day to see what breaks. Only then does the cottage go on the booking list. While guests stay, the owner cannot walk in, but can still read the electricity meter outside. When they leave, the cottage is cleaned from top to bottom and the locks are changed before anyone else gets a key. If the boiler fails, the cottage comes off the list, gets fixed, gets tested again, and only then goes back. There is one booking book, one person who writes in it, and every line says who did what and when.

```mermaid
flowchart LR
  rec[Received] --> val[Validated]
  val --> burn[Burn-in]
  burn --> av[AVAILABLE]
  av --> alloc[Allocated]
  alloc --> rel[Releasing]
  rel --> scrub[Scrubbing]
  scrub --> av
  av --> upd[Updating]
  upd --> av
  alloc --> sus[Suspect]
  sus --> rep[Repair and retest]
  rep --> scrub
  style av fill:#fed7aa,stroke:#ea580c
```

## The trick

The rack is the unit, not the server. In a modern rack-scale system, for example 72 GPUs in 18 trays of four, the GPUs share one NVLink domain. A rack with one bad link is not 71 good GPUs. So you track one state per rack, with tray-level detail inside it.

Then four rules do nearly all the work. One service owns the state and nobody else writes it. Every arrow is a workflow run with a record: who, when, inputs and test results. One workflow holds a rack at a time, through a lease. And the only way into AVAILABLE is a scrub plus a passing validation. Repair and update are not extra stages. They are loops that leave the main line and come back through that same gate.

## The steps

1. **Answer in the time asked.** "Five minutes" means five. Write the state list first, say the four rules, give one line per stage, then ask which stage the interviewer wants in depth. The common failure is an answer that runs for half the round with the state machine promised and never written. That costs the other two questions.

2. **One line per stage, each with its exit gate.**

   | Stage | What happens | Gate to leave |
   |---|---|---|
   | Received | Power, cooling, management network and both fabrics are cabled | Every serial number matches the purchase record |
   | Validated | Firmware set to the current bundle, links checked against the expected map | Every GPU sees every other, every link at full width and speed |
   | Burn-in | Sustained load on compute, memory, links, power and cooling | No uncorrected errors, performance near the reference rack, results kept as this rack's baseline |
   | Allocated | Rack attached to the tenant's network and fabric partition, their image booted | Isolation verified before the customer logs in |
   | Scrubbing | Everything the customer could write is erased or re-imaged | Proof of clean, or the rack goes to repair |
   | Retired | Scrub, remove from inventory | Record of erasure |

3. **Numbers.** Take a region with on the order of a thousand racks. That is tens of thousands of GPUs but only thousands of rows of state. A few hundred workflows start each day. So there is no scale problem here: one strongly consistent store per region is enough, and the design effort goes into correctness and audit. Telemetry is the opposite. Thousands of hosts with about a thousand series each, every ten seconds, is millions of points a second. It gets its own pipeline, away from the control plane. One more number: one tray out of 18 is 4 of 72 GPUs, about 5.6% of the rack. Repair speed is money.

4. **Telemetry when the customer owns the machine.** Three sources, ordered by how much trust they ask for. Out-of-band first: the baseboard management controller, switch trays, power shelves and cooling report temperatures, power, link errors and many memory faults, and need nothing from the customer. That is the floor and it is always on. Second, an optional host agent in the customer's operating system, which adds Xid codes with process context. Third, an exporter the customer runs and controls, for those who refuse foreign software. Without an agent, diagnosis is slower and coarser, and the service terms should say so. The expensive failure is the quiet one. A fatal error is easy to see. A GPU that is 8% slow is found only by comparing it with its own burn-in baseline and with its neighbours under the same job.

5. **Scrub.** It runs at every change of hands, including after burn-in and after repair. Cryptographic erase of every drive, and a check that every drive answered. Memory cleared by power cycle. Management controller reset with new credentials. The DPU re-imaged. Network attachments and fabric partition removed. Firmware measured and compared with the bundle, re-flashed on any difference. Scrub fails closed: a rack that cannot prove it is clean never reaches AVAILABLE.

6. **Where tenant isolation lives.** On the DPU, not on the top-of-rack switch. On bare metal the customer owns the host, so the DPU is the only place on the machine they cannot reach. The GPU fabric is isolated by a partition per tenant.

7. **Firmware: the unit is a bundle.** GPU firmware, management controller, BIOS, switch tray software, DPU and NIC must match each other and the supported driver range. A bundle is a signed, immutable list of versions that were tested together, with a status: candidate, canary, current, previous, revoked. The pipeline: verify the vendor's signatures. One lab rack gets flashed and fully burned in against its baseline. Then provider-owned racks in production for several days. Then a few racks a customer agrees to. Then waves, each with an automatic halt on rising errors. This is [Design a Safe Deployment System](/teach/systems/design-a-safe-deployment-system/) with a reboot in the middle.

8. **The firmware decisions that get probed.** Who picks the version? The provider keeps two, current and previous, and a customer may pin either. Two is enough to go back and few enough to test every pair. When is the flash done? At scrub, while nobody is waiting. Launch then pays nothing unless the customer pins the other bundle, and the API says so with a time estimate. A customer's own fork? Anything inside their operating system is theirs. The management controller, switches and DPU are not, because those protect the next tenant. A special build for one customer goes through the same pipeline as a private bundle. Shorter, never skipped. Updating an allocated rack is refused; the request becomes a notice to the tenant with a deadline. Rollback is the same workflow pointed at the previous bundle, which is still in the second firmware slot.

9. **Launch in minutes, not hours.** Move the slow work to hand-back. Scrub and flash when the rack is returned and keep a clean pool. Use cryptographic erase on self-encrypting drives, which takes seconds. Attest instead of flashing: if the measured firmware already equals the bundle, skip the write. Do all trays in parallel. Then a launch is network attach plus boot.

10. **Services.** A resource manager owns rack state, tenancy and leases. Inventory owns what hardware should exist and how it is cabled. A bundle catalogue owns firmware. A workflow engine runs steps durably. A machine gateway is the only path to the management controllers, switches and DPUs, and it refuses any command without a valid lease. A health service turns telemetry into verdicts. Diagnostics runs the tests. The whole control plane can be down and customers keep running. Only changes stop.

11. **The primitives.** Onboard, burn-in, allocate, release, scrub, update, repair, power and console, retire. Each one is idempotent per step, checkpointed after each step, holds the rack lease with a fencing token so a stale worker cannot act, and has a timeout that ends in a known state. Bigger operations are compositions: a customer upgrade is release, scrub, update, allocate, started by one API call. Reconcile is not a primitive. It is a loop that compares desired state with what the machines report and opens the right primitive when they differ. It repairs drift. It does not decide health.

12. **The GPU error on a running customer.** The agent or the out-of-band path reports the Xid. The health service classifies it. An application fault such as Xid 13 or 31 changes no state: it is counted and shown to the customer. A hardware fault such as Xid 48, 79 or 95 marks the tray, not the rack, as suspect, and the tenant is told by an API event. The tenant drains, or the provider does at the agreed time. Then the repair primitive runs: cordon the tray, remove it from the partition in software, boot the provider's diagnostic image, fix or replace, short burn-in, rejoin. A third repeat on the same part means replace, not reset. The answer to "which primitive?" is repair. Not update, and not reconcile.

## In GPU infrastructure

This is close to what I do every day, and two things are harder than the diagram suggests. The first is that a health verdict removes capacity a customer is paying for, so a false "suspect" has a real price. I want two signals, for example the Xid and an out-of-band memory error count, unless the code is fatal by definition. The codes themselves are in [GPU Faults: XID, ECC, and What They Mean](/teach/gpu-ai/gpu-fault-taxonomy/). The second is that the rack is what the customer buys, so the rack is what you measure. A server can be ready quickly while its rack waits much longer for the last tray and the shared tests. Time from suspect to healthy, and time from delivery to available, are both rack numbers. [Design a Burn-In Pipeline](/teach/gpu-ai/design-a-burn-in-pipeline/) covers the gate, and [Design a Rack as One Computer](/teach/gpu-ai/design-a-rack-as-one-computer/) covers why the rack is one thing.

## What I am listening for

- Whether the state list is written in the first minute, and whether five minutes is five.
- Whether one service owns state. Two writers is how a rack gets flashed while a customer is on it.
- Whether scrub fails closed, and whether it runs after provider use too.
- Whether firmware is a tested bundle with a pipeline, flashed at hand-back.
- Whether you separate repair, update and reconcile. Reaching for reconcile to fix a hardware fault is the common slip.
- Whether you give the rule and the trade-off first, and your own experience in one sentence last.

{{< remember >}}
- **The rack is the unit.** One owner of state, one workflow at a time, every transition recorded.
- **One gate into AVAILABLE.** Scrub plus a passing validation, and scrub fails closed.
- **Firmware is a signed bundle.** Keep two, flash at hand-back, roll out in waves.
- **A few primitives, composed.** Idempotent, checkpointed, leased with a fencing token.
- **Hardware Xid means suspect the tray, then repair.** Reconcile fixes drift, not faults.
{{< /remember >}}

**With AI on the table.** A model is useful here for triage: read the logs for a suspect tray and propose a fault class with its evidence. It may raise "suspect". It may not change rack state, sign a bundle or decide what to scrub. So I ask where you would let it act alone, and how you would run it in shadow against human decisions before it gates anything.

## Go deeper

- [NVIDIA Xid errors](https://docs.nvidia.com/deploy/xid-errors/index.html), the reference for which codes point at hardware.
- [Redfish](https://www.dmtf.org/standards/redfish), the standard API for out-of-band management.
- [Finite-state machine](https://en.wikipedia.org/wiki/Finite-state_machine), the model behind the lifecycle.
