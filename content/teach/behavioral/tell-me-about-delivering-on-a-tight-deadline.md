---
title: "Tell Me About Delivering on a Tight Deadline"
date: 2026-12-11T09:00:00-08:00
difficulty: "Medium: needs honest numbers for what was asked and what was delivered"
tags: ["Behavioral", "Deadlines", "Delivery", "Telling the Truth"]
summary: "Say why the date was tight, what the date changed in how you worked, and what was delivered against what was asked. Then the harder cousin: telling senior leaders that the news about your own work is bad."
mermaid: true
draft: false
---

## The question

"Tell me about a project you led on a tight deadline." The interviewer wants a date that was hard to meet, and the way that date changed what you did.

It also comes as:

- "Tell me about a time the deadline shaped how you executed."
- "Describe a time you had to deliver under pressure."
- "Tell me about a date you could not meet."
- "Tell me about delivering bad technical news to senior leaders."

## What it is really asking

Two things. First, whether you can deliver when time is the fixed side of the triangle: what you cut, what you kept, and how you chose. Second, whether you tell the truth about dates. Anyone can say yes to a deadline in a review. The interviewer wants to know what you say when your honest plan is twice as long as the ask, and what you say later if the work goes wrong. A candidate who has never moved a date has either been lucky or has been hiding slips.

## Explain it to a ten-year-old

Your science fair volcano is due on Friday. A proper one, painted, with a village around it, needs two weeks. On Monday you do not say "fine" and hope. You make a tiny test eruption in a cup to prove the fizzy part works. Then you tell your teacher: "On Friday it will erupt, but it will be grey. I will bring it painted the Wednesday after." She only needed the eruption for the fair, so she says yes. You told the truth early, and you brought proof.

```mermaid
flowchart LR
  w[Why the date<br/>what a slip would cost] --> g[The gap<br/>asked against my plan]
  g --> p[Proof<br/>a small working slice]
  p --> s[Each stakeholder<br/>the number they care about]
  s --> o[One proposal<br/>staged, with the cost]
  o --> r[Asked, delivered<br/>both numbers]
```

## The trick

Trade the date for evidence. When the ask is shorter than your honest plan, an opinion will not move it, and a list of pros and cons is an opinion. Build the smallest working slice you can, measure it, and take the result to each stakeholder before the review. Then offer a staged delivery: part of the value on a date close to theirs, the rest on a date you can keep. In the result, give three figures: the baseline, the target and the actual. Say them even when the actual is short of the target.

## The steps

1. **Scope and my role, 15 seconds.** What the project was, who worked on it, and what was yours.
2. **Why the date was tight, 15 seconds.** What a slip would cost and to whom. A date with no reason behind it is not a deadline story.
3. **The gap, 15 seconds.** What was asked and what your honest plan said.
4. **Proof, 25 seconds.** The small slice you built to get data.
5. **One proposal, 25 seconds.** Staged delivery, and what you gave up.
6. **Baseline, target, actual, 20 seconds.** All three, then what outlived the project.

## A worked example

The triage service turns a failed GPU test into a repair action without a person reading the log. Many engineers across several organisations touched it. My core group was a handful of senior leads, none of whom reported to me. I owned the design, the direction, the telemetry and the roadmap, and one small module so that I stayed in the code.

The ask came as a date, about a month out. The reason was sound. Customers were waiting for GPU capacity, and every week a cluster sat in manual triage was capacity we had promised and could not hand over.

Any plan I could draw took about twice that. My first attempt was to walk into the review with a later date and a list of pros and cons. It did not land. Each stakeholder had a different reason the date mattered, and I had no evidence.

So I stopped arguing and ran an experiment: a small simulator fed with real failure logs, with specifications, guardrails and evaluations in front of the model, and one canary region.

With that data I went to each stakeholder before the review, with the number that mattered to them: capacity handed over for one, outage signals for another, repair volume for a third. Then I brought one proposal. Roughly half coverage in one region at a date between theirs and mine, and near-full coverage at my original date, rolled out as a canary. I gave up the headline date. They kept capacity flowing in steps, which was what they needed.

Baseline: every failed test went to a person. Target: the one-month date. Actual: about half coverage at the middle date and near-full at the later one, and it is now the global path.

Two things outlived the project. Specifications, guardrails and evaluations before code became how the wider group builds with AI. And I now agree the measure with each stakeholder before any review of a date.

## When the news is bad

A related question tests the same muscle from the other side: "Tell me about delivering bad technical news to senior leaders." The date story is about telling the truth before the work. This one is about telling it after. The shape is short: name the miss yourself, bring the data, bring a fix you have already tested, and say what it costs.

> I told our leadership review that a decision of mine was the reason a company measure was moving the wrong way.
>
> I had picked the cheapest model for the last tier of the triage service. Within days it was sending technicians to repair healthy machines, and my own weekly ticket trend showed it. I did not wait to be asked. I brought three things to the next review: the trend, a replay of the same tickets through a stronger model that showed the difference, and what the change would cost.
>
> It was not a comfortable meeting. The questions were fair: why had I not tested this first? I said I had optimised cost before I had a quality baseline. They approved the change on one condition, that I report the false-repair rate every week. I wrote the incident review myself.
>
> I think trust came from the order. I named the miss before anyone else found it, and I came with the fix already tested.

## Follow-ups to expect

- **"Why was the deadline so tight?"** Give the consequence of a slip, in shape and without names: customers waiting, capacity promised.
- **"Was there pushback?"** Yes, and my first attempt earned it: a date and a list, no data, nobody spoken to beforehand. The second attempt had a measured result and a number per stakeholder, agreed one by one.
- **"Was it just you, or a team?"** Repeat the scope line in one breath: what you owned and what the leads owned.
- **"How did you decide what the leads owned?"** By who was accountable for the outcome. I kept what no single team could own: design, direction, telemetry, roadmap. And one small module, so that when something broke I was reading code and not slides.
- **"What did you cut?"** Name it, and say who agreed.
- **"What would you have done if they had said no?"** Say what you would have shipped on their date and what risk you would have put in writing.

## What I am listening for

- A reason for the date. It tells me you understood the business behind the schedule.
- The asked date and your honest date, both said out loud.
- Evidence in place of argument: a slice, a simulator, a canary.
- What was delivered against what was asked, including the shortfall.
- For bad news: that leaders heard it from you first, with a tested fix beside it.

{{< remember >}}
- **Know why the date is the date.** What a slip costs, and to whom.
- **Trade the date for evidence.** A working slice beats a list of pros and cons.
- **See each stakeholder before the review.** Bring the number they care about.
- **Baseline, target, actual.** Say all three, shortfall included.
- **Bad news: you first, fix tested.** Name the miss before anyone finds it.
{{< /remember >}}

**With AI on the table.** A coding agent can make the first week of a project look like the first month, and leaders have noticed. Dates are being set on the speed of the demo. The slice you build as proof now has to show the slow parts too: the evaluations, the canary, the review of what the agent wrote. Put those in the plan by name, or the date will assume they take no time.
