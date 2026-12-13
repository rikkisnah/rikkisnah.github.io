---
title: "Tell Me About Raising the Quality Bar"
date: 2026-12-06T09:00:00-08:00
difficulty: "Medium: you need evidence for both quality and delivery"
tags: ["Behavioral", "Quality", "Standards", "AI"]
summary: "Speed went up and quality went down, and you were asked to choose. Show the gate you put in the pipeline so you did not have to, what it cost, and the evidence that defects fell while delivery carried on."
mermaid: true
draft: false
---

## The question

"Tell me about a time you raised the quality bar without losing delivery." The interviewer wants a standard you lifted, on a team that still had a date to hit.

It also comes as:

- "Tell me about a time you were not satisfied with the standard of the work around you."
- "Describe a time you refused to ship something."
- "How do you keep quality up when the team is moving fast?"
- "Tell me about a time speed and quality pulled in different directions."

## What it is really asking

Anybody can ask for higher quality. It costs nothing to say and it usually changes nothing. The interviewer wants to know whether you can raise a standard in a way that holds when you are not in the room, and whether you did it without stopping the work. So there are two things to prove: the bar moved, and the work kept shipping. A story where quality went up because everything stopped for a quarter answers a different question.

## Explain it to a ten-year-old

You and three friends are baking biscuits for the school fair. With four of you, trays go into the oven twice as fast. But some come out burnt, because nobody is watching the clock. You could check every biscuit yourself, and then you would be the slow part. So you make one rule: no tray goes in without the timer set, and no tray goes on the stall until one biscuit from it has been tasted. Your friends keep their speed. The burnt ones stop reaching the stall.

```mermaid
flowchart LR
  b[The bar before<br/>what was slipping] --> p[The pressure<br/>why speed mattered]
  p --> c[The false choice<br/>slow down or accept defects]
  c --> g[The gate<br/>a rule in the pipeline]
  g --> k[The cost<br/>what it added]
  k --> e[Evidence<br/>defects and delivery]
```

## The trick

Put the bar in the pipeline. A quality bar that lives in a meeting, a slide or a reminder lasts about two weeks. A quality bar that lives in the path every change must travel lasts until somebody removes it on purpose. So tell me about the gate: the thing that blocks a change until a condition is met. Then give me two numbers, one for quality and one for delivery. If you only have the first, I will assume the second went the wrong way.

## The steps

1. **The bar before, 15 seconds.** What was slipping and how you knew. A count is better than a feeling.
2. **The pressure, 15 seconds.** The goal the team was chasing, and why slowing down was not free.
3. **The false choice, 15 seconds.** Say the two options everybody saw: inspect everything, or accept the defects.
4. **The gate, 40 seconds.** What must now be true before a change ships, who writes it, and what enforces it.
5. **The cost, 10 seconds.** What the gate added to each change. There is always something.
6. **The evidence, 20 seconds.** Defects down, delivery still moving, and whether anyone outside your team copied it.

## A worked example

Let me tell you about raising the bar on code quality after AI coding agents made my team fast and broken.

I was leading the design of a triage service for a GPU fleet. The team took up AI coding agents early. Velocity jumped. So did the number of bugs that nobody understood, because code was landing faster than anyone could read it. We had a goal to cut the weekly load of manual triage tickets, and we had the classic choice: slow down and inspect everything, or accept the defects and keep shipping.

I chose a mechanism over a speed limit. Every change now needs three things before it reaches production: a written specification, acceptance criteria and integration tests. The agent can write the code. The engineer writes the specification and the criteria first, and the tests gate the merge. The agents keep their speed and the bar stays with the people.

The second mechanism was staged release. We had pushed a change straight to the whole fleet once and it backfired. Now a change to a repair recipe runs on canary nodes and is replayed against historical logs before it goes wide.

The cost is at the front. Every change now starts with writing, before any code exists.

The evidence that it worked: the bug rate came down while delivery continued, and we still reached the ticket goal within a few months. The practice also spread. Other teams where I work picked up the same three requirements for their own work with coding agents.

The lesson I say out loud: a quality bar is a mechanism in the pipeline. A reminder in a meeting is not one.

## Follow-ups to expect

- **"How did you know quality was slipping?"** Say what you counted: bugs per week, rollbacks, the share of changes nobody could explain.
- **"Did the team push back?"** Usually yes, on the extra writing. Say what they said and what changed their minds. Often it is the first bug the gate catches.
- **"What did it cost in speed?"** Give the honest shape. Slower at the front of each change, fewer days lost to rework at the back.
- **"What happens when someone needs to skip the gate?"** Have an answer. Who can approve an exception, and how it is recorded.
- **"How do you know the bar is the right height?"** You look at what gets through. If defects still reach production, raise it. If good changes sit blocked for days, look at why.
- **"Did it last?"** Say whether it is still there, and whether it runs without you.

## What I am listening for

- A gate I could point to in the pipeline. Something that blocks a merge or a release.
- Two measures, one for quality and one for delivery, both moving the right way.
- That the standard applies to you too. If your own changes skip the gate, it is not a bar.
- An honest cost. A standard that cost nothing was probably not raised.
- That you raised the bar on the work, not on the people. No story about a careless colleague.

{{< remember >}}
- **A bar is a gate.** It lives in the pipeline, where every change meets it.
- **Refuse the false choice.** The answer to "fast or good" is a mechanism.
- **Two numbers.** One for quality, one for delivery.
- **Say what it cost.** Time at the front of each change.
- **Stage every release.** Canary first, then wide.
{{< /remember >}}

**With AI on the table.** This is the question AI changed most. A coding agent will produce more code in a day than a team can read in a week, and all of it will look tidy. The bar has to move from "someone read it" to "it met a specification a person wrote and passed tests a person agreed". I ask candidates who writes the specification on their team. If the answer is the agent, the bar has gone.
