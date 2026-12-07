---
title: "A Service Owner Says It Is Intermittently Slow"
date: 2026-11-23T09:00:00-08:00
difficulty: "Medium. No commands needed, and that is what makes it hard"
tags: ["Linux and OS", "Service Ownership", "Troubleshooting", "Tail Latency", "SLO"]
summary: "The owner of a service tells you it is sometimes slow. That is all you get. The round tests whether you ask before you diagnose, whether you agree on a number that means fixed, and whether you can find where the slowness lives by slicing, not guessing."
mermaid: true
draft: false
---

## The question

The owner of a messaging service comes to you and says: "Performance is poor, on and off." There are no dashboards in front of you and no shell. Talk me through what you do.

The interviewer will feed you one fact at a time, and only when you ask for it.

## Explain it to a ten-year-old

Your friend says the school bus is "sometimes late". You could start guessing: traffic, a lazy driver, a flat tyre. Or you could ask. Late by how much? Every day or only Mondays? Every bus or just route 7? Since when? Then you agree on what "on time" means, say within five minutes of the timetable, so you both know when the problem is gone. Only then do you look. If only route 7 is late, look at route 7. If every bus is late at half past eight, look at the school gate.

```mermaid
flowchart LR
  a[Ask and agree<br/>the measure] --> s[Stabilise<br/>stop the pain]
  s --> l[Locate<br/>slice by cohort]
  l --> d[Diagnose<br/>signals per layer]
  d --> f[Fix<br/>small, canaried]
  f --> p[Prevent<br/>alert and guardrail]
  style a fill:#fed7aa,stroke:#ea580c
```

## The trick

Do not diagnose in the first five minutes. "Intermittent" and "poor" are not measurements, and you cannot fix a feeling. Turn the complaint into one agreed number first. Then say your spine out loud and follow it: stabilise, locate, diagnose, fix, prevent. The interviewer is scoring the method. A correct guess made by luck scores less than a wrong hypothesis tested cleanly.

## The steps

1. **Open by asking.** "Before I dig in, I want to agree what we are solving. May I ask a few questions?" Then ask these seven, in order.
   1. What is the symptom, and who sees it? Which users, which requests, how bad?
   2. When did it start, and what changed around then? A deploy, a config, traffic, a dependency, hardware?
   3. How is it measured today, and what is normal?
   4. How much of the traffic is affected, and what does it cost?
   5. Is there a service level objective, and how much error budget is left?
   6. Who owns which part, and who is on call?
   7. What can be changed right now, and what is the rollback path?
2. **Agree the measure.** Pick a tail percentile, not the average. "Intermittent" nearly always means the median is fine and the 99th percentile is not. If the average send takes 40 milliseconds and one request in a hundred takes two seconds, the average hides the whole complaint. Agree something like: 99th percentile send latency, per region, over five-minute windows. Now both of you know what fixed looks like.
3. **Stabilise.** If the start lines up with a deploy or a config change, roll it back and watch the number. If one region or one set of hosts is bad, shift traffic away. Name who is running the incident and how often you will update the owner.
4. **Locate by slicing.** Cut the agreed number by cohort and see what it follows.

| It follows | Suspect |
|---|---|
| One build or client version | A regression |
| One host, rack or zone | Hardware, or a noisy neighbour |
| Time of day | Load, or a scheduled batch job |
| One dependency | Their latency, and your retries on top of it |
| One kind of request or one large customer | A hot key, or an unbounded payload |
| Nothing at all | A shared resource: a lock, a connection pool, garbage collection |

5. **Diagnose with four signals per layer.** Latency, traffic, errors and saturation, at the client, the service, and each dependency. Look hardest at saturation: queue depth, connection pools, threads. Look for retry storms, where a slow dependency makes callers retry, which makes it slower. And do the tail arithmetic: if one request fans out to twenty backends and each is slow one time in a hundred, about one request in five hits a slow backend. That is how a rare event becomes "intermittently slow".
6. **Fix small.** The smallest safe change. Roll it out to a canary with an abort metric agreed in advance, which is the same number you agreed in step 2. Roll back if rolling back is safe. Roll forward if it is not, for example after a data migration.
7. **Prevent.** A review with owned actions and dates. An alert on the symptom the user feels, not only on causes. A gate in the release path so this class of problem cannot ship quietly again. And the question most people forget: does it stay fixed without me?

Keep the three parts apart when you summarise. Mitigation: what stopped the pain. Root cause: what the slicing and the canary proved. Durable fix: the guardrail, with an owner.

## How the facts change

- **"It started right after last Tuesday's release."** Do not celebrate. Roll back on a canary first and watch the agreed number. If it recovers, you have a regression and a mitigation in one move. If it does not, the timing was a coincidence and you have ruled one thing out cheaply.
- **"There is no latency data by percentile."** Then the first fix is instrumentation. Add the measurement, and use a canary to learn. Say plainly that you will not guess.
- **"The dependency's owner says their service is fine."** Agree the measurement at the boundary before arguing ownership. Measure their latency from your side and from theirs. A healthy server-side number with a bad client-side number puts the fault in between: the network, a pool, or your own retries.
- **"A senior leader wants an update in ten minutes."** Four lines. What we know. What we do not know. What we are doing now. When the next update is.
- **"It went away on its own."** It is not fixed, it is hiding. Keep the measurement, find what it lined up with, and decide the alert that will catch its return. Fixed means the number holds through a full cycle, including a peak, not one good hour.

## In GPU infrastructure

My version of this conversation starts with "training jobs on some racks are slow, on and off". The symptom is job throughput, and no host alarm is firing. The method is the same. Agree the number, which is step time or collective bandwidth against a baseline. Slice by rack, firmware version, switch and job type. Compare a slow rack with a healthy one. The usual answers are firmware drift, one marginal link, or a thermal or power throttle. Mitigation is to drain the rack and let jobs carry on elsewhere. The guardrails are firmware consistency checks and the validation gates before a rack returns to service. The technical side is in [Investigate a Fleet-Wide Problem](/teach/linux-os/investigate-a-fleet-wide-problem/). This lesson is the conversation that goes round it.

## What I am listening for

- Questions before answers. The first hypothesis should arrive after the first five questions.
- One agreed number, and it is a tail percentile.
- The spine said out loud, so I can follow where you are.
- Each new fact folded in, with one line on what changed and what still holds.
- The people side: who runs the incident, who is told, how often, and who owns the follow-up.
- A definition of fixed that lasts longer than the meeting.

{{< remember >}}
- **Ask first.** Seven questions before one hypothesis.
- **Agree one number.** A tail percentile, with a normal value.
- **Stabilise, locate, diagnose, fix, prevent.** Say the headings out loud.
- **Slice, do not guess.** See what the slowness follows.
- **Fixed means a full cycle.** A week with a peak in it, not one good hour.
{{< /remember >}}

**With AI on the table.** The assistant will produce the checklist above in seconds. It cannot hold the conversation. I play the service owner, I am irritated, and I answer "I do not know" to three of your seven questions. Show me how you still get to an agreed number.

## Go deeper

- [The USE Method](https://www.brendangregg.com/usemethod.html). Utilisation, saturation and errors, for the diagnose step.
- [Service-level objective](https://en.wikipedia.org/wiki/Service-level_objective). The vocabulary for the number you agree.
- [Design an On-Call Paging System](/teach/systems/design-an-on-call-paging-system/). What should page a human, and what should not.
- [Take Over a Struggling Service](/teach/linux-os/take-over-a-struggling-service/). The longer version of the same job.
