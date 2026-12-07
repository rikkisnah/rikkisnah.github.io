---
title: "Tell Me About Owning a Production Incident"
date: 2026-11-30T09:00:00-08:00
difficulty: "Medium: strongest when the incident was your own change"
tags: ["Behavioral", "Incidents", "Ownership", "Reliability"]
summary: "Detection, impact, mitigation, root cause, durable fix. Keep the five apart, say plainly what your part was, and end on the guardrail that makes the whole class of failure fail loudly next time."
mermaid: true
draft: false
---

## The question

"Tell me about a production incident you owned." The interviewer wants one outage, told in order, with you making the decisions.

It also comes as:

- "Tell me about the worst outage you were involved in."
- "Describe a time your change broke something."
- "Tell me about a major incident and what you changed afterwards."
- "Tell me about an obstacle you did not see coming."

## What it is really asking

How you behave when something is on fire and it may be your fault. The interviewer is looking for calm, for order, and for honesty. Do you stop the harm before you chase the cause? Do you tell people what is happening while it is still unresolved? Do you own your part without drama? And afterwards, do you fix the one bug, or do you change the system so that kind of mistake is caught next time?

## Explain it to a ten-year-old

You are filling the paddling pool and you leave the tap on. Water runs under the door into the kitchen. First you turn the tap off. That is mitigation. You do not stop to work out why you forgot. Next you tell your dad straight away, before he steps in it. Then you mop up. Only then do you ask why it happened: you went inside for a drink and got distracted. The durable fix is not "I will remember next time". It is a kitchen timer that rings whenever the tap is on.

```mermaid
flowchart LR
  d[Detect<br/>how we found out] --> i[Impact<br/>who was affected]
  i --> m[Mitigate<br/>stop the harm]
  m --> c[Communicate<br/>while unresolved]
  c --> r[Root cause<br/>the real reason]
  r --> f[Durable fix<br/>guardrail for the class]
```

## The trick

Keep mitigation, root cause and durable fix as three separate sentences. Candidates blur them, and the answer turns into "we fixed it". Mitigation is what stopped the harm, often a rollback. Root cause is why it happened. The durable fix is what prevents the whole class. And if your own change caused the incident, choose that story. An incident you caused and then owned is far stronger than one you watched.

## The steps

1. **Scope and my role, 15 seconds.** What the system is, and whether you were the owner, the on-call engineer or the decision maker.
2. **Detection and impact, 20 seconds.** How you found out, what broke, who was affected and how widely.
3. **Mitigation, 20 seconds.** The first action that stopped the harm, and why you chose it over investigating.
4. **Communication, 15 seconds.** What you told stakeholders while it was still open.
5. **Root cause, 20 seconds.** The mechanism in one or two plain sentences, including your own part.
6. **Durable fix and rule, 30 seconds.** The guardrails added, what the team does differently, and your one-line rule.

Use blameless language for others and direct language for yourself. "A change I approved" is right. "Someone pushed a bad config" is wrong.

## A worked example

Let me tell you about an incident where my own fix took down a service I depended on.

I owned a small agent that runs on every GPU and high-performance host in the fleet. One of its jobs is to keep each node authenticated on the RDMA network, by refreshing the node's identity on a schedule. The agent existed for a good reason. It had replaced hand-edited scripts and removed most of the false failure reports we used to get.

After the rollout, I changed how often that refresh ran. On one host the change is nothing. On every host at once, it multiplied into a wall of requests against the regional service that issues those identities. That service fell over.

The first decision was mitigation, not diagnosis. I rolled the refresh interval back to the old value and froze all global releases of the agent. Load dropped and the service recovered.

While it was still open, I told stakeholders exactly what had happened: which change, which hosts, what we had rolled back, and that it was my change.

The root cause was not the number I picked. It was that I had treated a fleet-wide release like a single-host change. I had designed for the customer's problem and had not treated my own rollout as a scale event. There was no scale test, and we had no telemetry on the service the agent talks to, so nobody could see the load climbing before it tipped.

The durable fix had two parts. Every agent release is now tested against a region-sized population before it goes wide, and it goes out in stages. And we watch the load on the downstream service, not only the agent's own health. Then we shipped the interval change again, safely.

The rule I carry: code that runs on every host turns every change into a fleet event. Test it like one.

## Follow-ups to expect

- **"How was it detected, and how wide was it?"** Give the honest shape: which signal, which service, roughly how long. Do not shrink it.
- **"Why roll back and not fix forward?"** The old value was known to be safe. Diagnosis could wait. Recovery could not.
- **"Why was there no staged rollout already?"** The first release was staged. I did not apply the same care to a later "small" change. That is the real lesson.
- **"How did the team that owns that service react?"** Say what you told them and when. They were on the receiving end of your change, so they hear it from you first.
- **"What would have caught it earlier?"** Server-side load telemetry and a scale test. Both exist now.
- **"What did the review after the incident change?"** A release gate, not a reminder. The class of failure now fails loudly in testing.

## What I am listening for

- Order under pressure: stop the harm, tell people, then investigate.
- Your part, stated plainly, once, without excuses or theatre.
- A root cause that is about the process, not only the line of code.
- A durable fix that is a mechanism. "We will be more careful" is not a fix.
- That you thought about the team on the receiving end of your change.

{{< remember >}}
- **Five parts.** Detect, impact, mitigate, root cause, durable fix.
- **Mitigate first.** Roll back to the last known good state.
- **Communicate while it is open.** What happened, what is rolled back, what is next.
- **Own your part once, plainly.** Blameless for others.
- **Every host means every change is a fleet event.** Stage it and test it at scale.
{{< /remember >}}

**With AI on the table.** An assistant can draft the incident timeline from chat logs and suggest likely causes in seconds, which is useful at three in the morning. It will also write a change to a fleet-wide agent just as readily as a change to one script. Knowing that those are different risks, and insisting on the staged rollout anyway, is the judgement I am checking for.
