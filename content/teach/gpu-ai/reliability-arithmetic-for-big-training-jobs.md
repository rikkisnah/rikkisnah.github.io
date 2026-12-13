---
title: "Reliability Arithmetic for Big Training Jobs"
date: 2026-12-10T09:00:00-08:00
difficulty: "Medium. Four divisions and one square root, then the hard part"
tags: ["GPU", "Reliability", "Failure Domains", "SLA", "Distributed Training", "Fleet Health"]
summary: "One GPU fails every five years. Four thousand of them in one job fail every eleven hours. Do the division out loud, work out what each failure costs the job, and only then decide what you can promise a customer in writing."
mermaid: true
draft: false
---

## The question

A large training customer wants to run one job on 4,096 GPUs for weeks. How often will that job see a failure, what does each failure cost, and what would you promise in an SLA?

## Explain it to a ten-year-old

Think of old fairy lights, the kind where one dead bulb puts out the whole string. One bulb lasts about five years, which sounds fine. Now make a string of four thousand bulbs. Some bulb, somewhere, dies about twice a day, and the whole string goes dark each time. So you keep spare bulbs in your pocket, you get quick at finding the dead one, and you count how many hours the lights were on.

```mermaid
flowchart TB
  r[One job-stopping fault<br/>per GPU every 5 years<br/>= 43,800 hours] --> n["Divide by the GPUs in the job"]
  n --> a["4,096 GPUs:<br/>one failure every 10.7 hours"]
  n --> b["16,384 GPUs:<br/>one failure every 2.7 hours"]
  a --> c[Cost per failure:<br/>work since the last checkpoint<br/>plus restart time]
  b --> c
  c --> u[Useful share of the job's time]
  style c fill:#fed7aa,stroke:#ea580c
  style u fill:#bbf7d0,stroke:#16a34a
```

## The trick

Rate per GPU times GPU count. A fault that is rare for one GPU is routine for a job that needs thousands of them at once. At that size failure handling is the normal path of the job, and the cost of a checkpoint and a restart matters more than the failure rate. Promise what the provider controls, which is healthy capacity, and report what the customer feels, which is useful job time.

## The steps

Every figure below is an assumption chosen to make the arithmetic easy. The numbers are made up; the method is the lesson.

1. **What does reliability mean here?** Three levels. Component: failures per part per year. Capacity: the share of contracted GPUs that are healthy, per hour. Job: useful work divided by total time, which is what the customer feels. The three can disagree, and step 4 shows how.
2. **How often does one GPU stop a job?** Assume one job-stopping fault per GPU every five years. 5 × 8,760 hours = 43,800 hours.
3. **How often does the job see a failure?** Divide by the GPU count.
   - 4,096 GPUs: 43,800 / 4,096 ≈ 10.7 hours. Say "about every eleven hours".
   - 16,384 GPUs: 43,800 / 16,384 ≈ 2.7 hours. Say "under three hours".
4. **What does each failure cost?** The work since the last checkpoint, plus the restart. Assume a checkpoint every hour, so half an hour of work lost on average, and half an hour to restart. That is one hour per failure.
   - 4,096 GPUs: 1 hour lost in every 10.7 is about 9% of the job's time.
   - 16,384 GPUs: 1 hour lost in every 2.7 is about 37%.

   Now the capacity view of the same job. A cluster at 99.5% capacity has 0.5% × 4,096 ≈ 20 GPUs out. The capacity number looks excellent while the job loses 9% of its time.
5. **How often should it checkpoint, then?** The rule from [Checkpointing at Scale](/teach/gpu-ai/checkpointing-at-scale/): interval ≈ √(2 × checkpoint cost × time between failures). Assume a checkpoint stalls the job for 2 minutes.
   - 4,096 GPUs: 10.7 hours is 642 minutes. √(2 × 2 × 642) = √2,568 ≈ 51 minutes.
   - 16,384 GPUs: 2.7 hours is 160 minutes. √(2 × 2 × 160) = √640 ≈ 25 minutes.

   Four times the GPUs, half the interval.
6. **"The 4,096-GPU job dies every six hours. Debug it."** First ask whether six hours is abnormal. The expected figure is 10.7, and 10.7 / 6 ≈ 1.8, so this is close to twice the expected rate. Then group the failures by serial, by rack, by switch, by firmware version and by time of day. One serial in most of them: a bad part that was reset when it needed replacing. One rack or switch: a shared component. Even across the cluster: software, driver or firmware, or the job itself. Time of day: power or cooling.
7. **What are the failure domains?** Seven physical ones: GPU, tray of 4, rack of 72, row or cooling loop, power feed, pod or fabric, site. Two that we create ourselves: a software or firmware rollout, and an automated health rule. The self-made two are the only ones that can reach every site in an hour, so they get the strictest limits: waves, soak time, a halt, and a capacity budget.
8. **What do you promise in an SLA?** Per-instance uptime means little for a job that needs the whole cluster. Job success depends on the customer's code. Capacity share per hour matches the product and needs agreement on what "healthy" means. My pick is capacity share plus time to restore a failed unit, with "healthy" defined as passing the published check against baseline. Credits are automatic, computed from the same events the customer already receives. Contract on capacity, report all three levels.

## How the facts change

- **"Why worry about correlated failure if the arithmetic works?"** The arithmetic assumes independent failures, which are a steady flow that spares and repair absorb. Correlated failures take many units at once and exceed every spare pool. The sources are a power feed or cooling loop, a bad lot, a firmware version, a fabric event, and our own automation. The defences: spares placed outside the shared domain, lot and version diversity inside a cluster where the customer allows it, waves for every change, and an exercise, at least in the lab, of losing a row.
- **"The control plane is down for an hour. What breaks?"** Nothing that is running. New allocations, repairs and updates wait. Telemetry is buffered at the edge and replayed, and workflows resume from their checkpoints. The return needs care: a queue of work must not start all at once, so the workflow engine comes back rate limited.
- **"Can you predict failures?"** Some. Rising corrected-error rates, growing retries on a link and thermal drift come before many hard failures. Replacing at once removes healthy capacity on every false positive. I replace at the next hand-back or window, unless the predicted failure is one that takes a rack with it.
- **"What is still unsolved?"** Two things. Quiet degradation, where a part is slow or wrong without reporting it. And repair of rack-level parts without stopping the domain. Say so plainly, then say what you would try next.

## In GPU infrastructure

A training job is a gang: one dead GPU stops all of them, which is why the count sits in the denominator. The system built around this number is in [Design LLM Training Infrastructure](/teach/systems/design-llm-training-infrastructure/), which starts from a different assumed failure rate and reaches the same conclusion. Why the rack of 72 is a failure domain is in [Design a Rack as One Computer](/teach/gpu-ai/design-a-rack-as-one-computer/).

## What I am listening for

- The division done out loud, with the assumption stated first.
- "Is six hours abnormal?" asked before any debugging starts.
- Capacity and job time kept apart, with a number for each.
- The two self-made failure domains named without a hint.

{{< remember >}}
- **Rate per GPU times GPU count.** 43,800 hours / 4,096 ≈ 11 hours. / 16,384 ≈ under 3.
- **Each failure costs half a checkpoint interval plus the restart.**
- **Three levels: component, capacity, job.** Contract on capacity, report all three.
- **Seven physical domains and two self-made.** Rollouts and health rules get the strictest limits.
- **Independent failures are a flow. Correlated ones empty the spare pool.**
{{< /remember >}}

## Go deeper

- [Design a Fleet Health Score and Repair Loop](/teach/gpu-ai/design-a-fleet-health-score/), where "healthy" gets its definition.
- [Young, "A first order approximation to the optimum checkpoint interval"](https://dl.acm.org/doi/10.1145/361147.361115), the source of the square-root rule.
- [Failure rate](https://en.wikipedia.org/wiki/Failure_rate) and the [bathtub curve](https://en.wikipedia.org/wiki/Bathtub_curve), the vocabulary behind steps 2 and 3.

**With AI on the table.** The assistant will do the division in a second. I change one assumption, the restart takes two hours because the dataset cache is cold, and ask what the 16,384-GPU job's useful share is now and which number you would spend money on first.
