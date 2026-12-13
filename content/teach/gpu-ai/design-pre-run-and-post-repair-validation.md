---
title: "Design Pre-Run and Post-Repair Validation"
date: 2026-12-09T09:00:00-08:00
difficulty: "Hard. The budget is three minutes and every test you want takes four"
tags: ["GPU", "Validation", "Fleet Health", "Repair", "Goodput", "Systems"]
summary: "Two checks on a fleet that is already in service. A pre-run check of about three minutes on every host a job is about to use, and a post-repair check of 30 to 40 minutes before a fixed machine goes back in the pool. Choose tests by what they catch per second, compare with a baseline, and keep the verdict separate from the test."
mermaid: true
draft: false
---

## The question

Design the validation system for a large training fleet: hundreds of thousands of GPUs, several hardware generations. It has two stages. Post-repair certification gets tens of minutes, is software only, and has the whole repair unit to itself. Pre-run validation gets three minutes or less on up to hundreds of hosts that are about to start a job. Only the GPU, its memory and the scale-up network between GPUs are in scope.

Then I push: scale it ten times, adapt it for inference, and defend the three minutes to a researcher who wants zero.

This is a different question from [Design a Burn-In Pipeline](/teach/gpu-ai/design-a-burn-in-pipeline/) and [Validate a Rack Before Production](/teach/linux-os/validate-a-rack-before-production/). Those cover the one-time acceptance test, hours or days long, before new hardware is handed over. This lesson is the check before every job and after every repair, for the rest of the machine's life.

## Explain it to a ten-year-old

A new aeroplane is tested for weeks at the factory. That happens once. After that, the pilot walks round it before every flight: tyres, lights, fuel, a few minutes, the same list each time. When a mechanic has changed a part, the plane gets a longer test on the ground before it carries anyone. The walk-round is short because it happens thousands of times. The test after a repair is longer because something was just taken apart.

```mermaid
flowchart TB
  healthy[HEALTHY<br/>in the pool] -->|job reserves hosts| pre[TESTING: pre-run<br/>3 min, every host in the job]
  pre -->|pass| run[Job starts]
  pre -. fail or timeout .-> quar[QUARANTINED<br/>spare swapped in]
  run -. fault during job .-> quar
  quar --> repair[Repair]
  repair --> post[TESTING: post-repair<br/>30 to 40 min, whole repair unit]
  post -->|pass| healthy
  post -. fail .-> repair
  verdict[(Verdict engine<br/>results vs golden baseline)] -.-> pre
  verdict -.-> post
  style verdict fill:#fed7aa,stroke:#ea580c
```

## The trick

A test earns its seconds. Rank every test by the faults it catches per second of run time, and by whether anything else already catches them. Then keep three things apart: the agent that runs a test, the engine that decides pass or fail against a baseline, and the policy that says how much capacity validation may hold at once.

## The steps

1. **Ask, then set requirements.** Fleet size and hardware mix. The repair unit: one host, one rack, or a two-rack GPU domain. What a missed fault costs and what a false failure costs. The system runs a versioned suite on a set of hosts, returns a verdict per host inside the budget, keeps each host away from other jobs while it is tested, and records everything. The target is a percentile: P99 pre-run time under three minutes for the whole job.

2. **Name what is hard.** The job waits for its slowest host: if one host in a hundred overruns, a 300-host job hits at least one overrun 95% of the time. A false failure takes a healthy host from a paying job. A bad test version can fail the whole fleet at once.

3. **Numbers.** These are made up. 50,000 hosts, each starting four jobs a day, is 200,000 pre-run checks a day, about 2.3 a second. At 50 KB a result that is 10 GB a day. That is small. The cost is on the hosts: a 200-host job spends 10 host-hours, or 80 GPU-hours at eight GPUs a host, on every start.

4. **Components and state.** Control plane: policy, a capacity budget, and a kill switch. A validation orchestrator that takes requests from the scheduler. A host agent that runs the tests. A result store. A verdict engine, separate from the agent, that compares results with golden baselines. An event bus for telemetry. A host-state database with one writer and the states HEALTHY, DRAINING, TESTING, QUARANTINED, REPAIRED. The scheduler places only on HEALTHY and holds a job's hosts in its reservation while they are in TESTING.

5. **The three-minute suite.** All hosts in parallel. First, seconds of state checks: every GPU present, link width and speed, no pending memory repairs, no new Xid in the kernel log, no throttle reason set, GPU links active, the same firmware and driver on every host in the job. Then a short load on every GPU, and a short collective across the scale-up network, each read against baseline. Leave time to swap a failed host for a spare. With five minutes, lengthen the load. Running the load and the network test together saves time, but the numbers then compare only with a baseline taken the same way, and a failure is harder to pin on one part.

6. **What to drop.** Keep the state checks: they cost seconds. Then drop the test with the lowest yield for its time, from your own records, starting with what continuous monitoring already covers. Fit it to the job: a communication-bound job keeps the network test, a compute-bound job keeps the load.

7. **The post-repair suite.** Software only, on the whole repair unit. The state checks. The long diagnostic. Sustained load on all GPUs together. A collective across every GPU in the unit. All compared with baseline, with zero errors at the end. A unit that fails twice goes to a person.

8. **Baselines and verdicts.** One baseline per hardware type and firmware set, taken as a percentile over many known-good units and refreshed when firmware changes. When every component test passes and a real job still finds slow hosts, add a short end-to-end workload compared across peers, and turn each escape into a new check.

9. **False failures and escaped defects.** Measure both. A false failure is a host that failed and repair found nothing. An escape is a host that passed and then broke a job. Flaky tests get a policy: one retry, with a pass on retry recorded as a flake. A host that flakes repeatedly is quarantined. A test that flakes on many hosts goes to its owner.

10. **Audit.** Per run: host and GPU identity, firmware and driver versions, suite version, raw measurements, the baseline version used, the verdict, and any override with who made it. It traces an escape to the suite version that missed it.

11. **Protect the fleet from the tests.** Ship the suite separately from the machine image. Version it, canary it, roll it back. The capacity budget caps how many hosts validation may hold out, and the kill switch stops it. If the control plane is down, agents run the last cached suite and nothing gets looser.

## The board

{{< excalidraw id="KakDkPdgpsmX3Nkg94PY" png="/teach/gpu-ai/design-pre-run-and-post-repair-validation-board.png" src="/teach/gpu-ai/design-pre-run-and-post-repair-validation-board.excalidraw" title="Pre-run and post-repair validation: answer board" >}}

The agent measures, the verdict engine decides, and one store holds host state. Solid arrows are a pre-run check in order. Dashed red is a host that fails or runs out of time. The source file also has both suites and the follow-up answers in a column on the left.

## How the facts change

**Ten times the fleet.** At 23 checks a second and 100 GB a day, the stores still cope. What grows is the tail and the repair queue. Each host gets a hard deadline, and a late host is treated as a failed one. Ten times the repairs come back through post-repair. Resize the spare pool and the capacity budget first.

**Inference.** There is no "before every job". A replica is long-lived, so the pre-run check becomes a check at replica start plus short checks as replicas rotate out. A bad host costs one replica and traffic shifts, so an escape costs less lost work. The multi-host network matters less when the model fits in one host. A wrong answer goes straight to a user, so a known-answer test moves up the list.

**"Make it faster."** Lead with cost, then risk. The wait is idle GPU hours, and that rolls up to goodput and interruption rate. So do the sum. If an interruption costs 40 minutes and the check costs 3, the check pays for itself when it prevents an interruption on more than 3 in 40 starts, about one in 13. Then bring canary data: run the longer suite on a slice of job starts and compare early interruption rates.

## In GPU infrastructure

The acceptance test and these two checks share tools and a baseline. What differs is who is waiting: nobody during acceptance, a customer before a job. I keep the suite versioned apart from the image for the reason in [Validate a Rack Before Production](/teach/linux-os/validate-a-rack-before-production/): a bad test version can fail a healthy fleet as easily as bad firmware can.

## What I am listening for

- You accept the three minutes and design inside it.
- A reason for each test in the suite, and a reason for the first one you would drop.
- The verdict made against a baseline, by something other than the test itself.
- Both error rates named: false failures and escapes.
- A limit on the system's own blast radius: capacity budget, canary, kill switch.

{{< remember >}}
- **Two checks for a machine in service.** Three minutes before every job, 30 to 40 after every repair.
- **Rank tests by catches per second.** State checks first, then load, then the network.
- **The job waits for its slowest host.** Hard deadline per host, spare ready.
- **Verdict engine apart from the agent.** Baseline per hardware type and firmware.
- **Suite versioned apart from the image.** Canary, capacity budget, kill switch.
{{< /remember >}}

**With AI on the table.** An assistant will list fifteen tests. I give you 180 seconds, a 300-host job, and last month's records showing which test caught what. Cut the list to fit, and tell me which fault you have decided to let through.

## Go deeper

- [Design a Fleet Health Score and Repair Loop](/teach/gpu-ai/design-a-fleet-health-score/), for the monitoring between the checks.
- [Design a Reliability Guarantee for a Training Job](/teach/gpu-ai/promise-a-training-job-its-hours/), for where the 40 minutes per interruption comes from.
- [NVIDIA DCGM documentation](https://docs.nvidia.com/datacenter/dcgm/latest/), whose diagnostic levels run from seconds to tens of minutes.
