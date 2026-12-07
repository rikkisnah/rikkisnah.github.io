---
title: "Take Over a Struggling Service"
date: 2026-11-24T09:00:00-08:00
difficulty: "Medium. A judgement question dressed as a planning question"
tags: ["Linux and OS", "Service Ownership", "SLO", "On-Call", "Leadership"]
summary: "You inherit a service that pages too often, misses its targets and has a tired team. The temptation is to arrive with a rewrite. The better answer is a plan in three stretches: listen and measure, fix the top cause of pain, then invest in the structure. And a list of things to stop doing."
mermaid: true
draft: false
---

## The question

You are handed a service that is struggling. It has frequent incidents, a noisy pager and unhappy users. Its previous owner has moved on. What do you do in your first 30, 60 and 90 days?

## Explain it to a ten-year-old

You are the new captain of a football team that keeps losing. You could change every player and every tactic on day one. You do not know yet why they lose, so you would just be guessing loudly. A good captain watches three matches first and writes down how each goal was let in. Maybe two thirds of them come from corners. So you fix corners, the team stops losing so badly, and now the players believe you. Then you can start the slow work: fitness, new tactics, a better training ground.

```mermaid
flowchart LR
  d30[Days 1 to 30<br/>listen, read, measure] --> d60[Days 31 to 60<br/>fix the top cause of pain]
  d60 --> d90[Days 61 to 90<br/>structural fix, sustainable on-call]
  d30 -.-> base[(Baseline numbers<br/>published)]
  base -.-> d60
  d60 -.-> win[Before and after<br/>published]
  win -.-> d90
  style d30 fill:#fed7aa,stroke:#ea580c
```

## The trick

Listen before you change anything, then earn trust with one visible win before you ask for a big investment. The whole plan hangs on a baseline. Without numbers from day one you cannot show that anything improved, and without a win in the middle nobody will back the structural work at the end.

## The steps

1. **Ask what struggling means.** Before the plan, clarify. Struggling for users, for the team, or both? Is there a service level objective, and is it being met? How big is the team and the on-call rotation? Is there a deadline or a freeze? State assumptions for anything unanswered.
2. **Days 1 to 30: listen and measure.** Change nothing that is not on fire.
   - Read the last quarter of incidents. Group them by cause, not by date.
   - Count pages per week, and how many were actionable. Count how many came at night.
   - Check the objective. If there is none, write a draft one from what users actually feel.
   - List the toil: manual, repeated work that grows with the service.
   - Ask the previous owner and the team two questions. What would you fix first? What scares you?
   - Go on call yourself. You learn more in one week of carrying the pager than in a month of reading.
   - Publish the baseline: availability or latency against the objective, pages per week, time to mitigate, hours of toil.
3. **Find the top incidents.** Incidents are rarely spread evenly. A small number of causes usually produces most of the pages. Make the tally and show it.

| Cause, last quarter | Pages | Share |
|---|---|---|
| Disk fills on the queue hosts | 46 | 38 percent |
| Dependency timeouts, no backoff | 31 | 26 percent |
| Alert that never needs action | 22 | 18 percent |
| Everything else, 14 causes | 21 | 18 percent |

The numbers are made up. The shape is typical: three causes, about four fifths of the pain.
4. **Days 31 to 60: fix the top cause, and prove it.** Pick one number that matters, for example pages per week. Fix the top cause properly. Delete or re-tune alerts that never lead to action. Publish the before and after. This is the visible win, and it buys the team sleep and buys you credibility.
5. **Days 61 to 90: the structural work.** Now you have earned it.
   - Safer change: staged rollouts with a canary, an abort metric and a tested rollback. See [Design a Safe Deployment System](/teach/systems/design-a-safe-deployment-system/).
   - Alerts on symptoms users feel, tied to the objective, with a fast window and a slow window so a brief blip does not page and a slow burn does.
   - Clear ownership boundaries with each dependency, written down and agreed.
   - A sustainable rotation: enough people, a handover note, and time after a bad night.
   - An error budget rule the team and its stakeholders accept. When the budget is spent, reliability work comes before features.
6. **Decide what to stop doing.** This is the part most plans leave out. Stop paging on causes nobody acts on. Stop hand-running the weekly task that a script could run. Stop shipping on Friday afternoon without a rollback. Stop accepting new features while the budget is blown. Stop being the only person who knows how something works. Every "stop" frees the time the plan needs.
7. **Say how you will know.** The objective is met for several weeks in a row. Pages per week are down and nearly all are actionable. Someone other than you handled the last incident well.

## In GPU infrastructure

The version of this I know best is a repair and triage flow for GPU hardware faults. The struggling shape is always the same: every fault becomes a ticket, a person reads each one by hand, the team is busy all day and the queue still grows. The plan above fits it exactly. Count first: which fault types, how many, how long each takes. A handful of fault classes make up most of the tickets, and each has a fixed, known response. Automating those few responses is the visible win. The structural work comes after: a table mapping fault class to action, as in [GPU Faults: XID, ECC, and What They Mean](/teach/gpu-ai/gpu-fault-taxonomy/), and a rule that a human only sees what the table has never seen. On a hardware fleet I also watch repair queue depth. It is a leading indicator: when it rises, a capacity problem is on its way.

## What I am listening for

- Whether you listen first. A rewrite proposed in week one is the wrong answer however good the design.
- A baseline with real measures in it: objective, pages, time to mitigate, toil.
- The tally of top causes, and the instinct that a few causes carry most of the pain.
- One early win, chosen for the team as much as for the users.
- The people side: the previous owner, the rotation, the dependencies, the stakeholders.
- A list of things to stop. Adding work to a struggling team is easy. Removing it is the skill.

{{< remember >}}
- **Listen for 30 days.** Read the incidents, carry the pager, publish the baseline.
- **Tally the causes.** A few of them produce most of the pages.
- **One visible win by day 60.** Before and after, in public.
- **Then the structure.** Safe change, symptom alerts, clear ownership, a sustainable rotation.
- **Write the stop list.** It is where the time comes from.
{{< /remember >}}

**With AI on the table.** The assistant will write a tidy 30/60/90 plan for any service you name. I give you the incident tally above and tell you the team has two people, one of whom is leaving. Now choose: which single item do you fix, which do you stop, and what do you tell the stakeholders this month?

## Go deeper

- [Service-level objective](https://en.wikipedia.org/wiki/Service-level_objective). The target the whole plan is measured against.
- [Site reliability engineering](https://en.wikipedia.org/wiki/Site_reliability_engineering). Error budgets, toil and the ideas behind this plan.
- [A Service Owner Says It Is Intermittently Slow](/teach/linux-os/a-service-is-intermittently-slow/). The single-incident version of the same conversation.
- [Design an On-Call Paging System](/teach/systems/design-an-on-call-paging-system/). What a healthy pager looks like.
