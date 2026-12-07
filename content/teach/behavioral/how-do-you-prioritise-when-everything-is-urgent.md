---
title: "How Do You Prioritise When Everything Is Urgent"
date: 2026-11-29T09:00:00-08:00
difficulty: "Medium: a method question that still needs a story"
tags: ["Behavioral", "Prioritisation", "Trade-offs"]
summary: "When two urgent things collide, find the dependency: one of them usually makes the other worse. Do that one first, say out loud what you are dropping, and tell the people affected what slips and by how much."
mermaid: true
draft: false
---

## The question

"How do you prioritise when everything is urgent?" It sounds like a question about method. It is, but a method with no example is just a slogan.

Other wordings:

- "Tell me about a time you had competing deadlines."
- "Priorities changed in the middle of a project. What did you drop?"
- "How do you balance short-term delivery against long-term health?"
- "A serious bug appears during a launch. What do you do?"

## What it is really asking

Whether you can say no. Anyone can make a list. The interviewer wants to see that you choose, that the choice follows a reason and not the loudest voice, and that you tell people what is not going to happen. The hidden test is the last part. People who "handle everything" by working late are not prioritising. They are hiding the trade-off, and it shows up later as a surprise.

## Explain it to a ten-year-old

It is Sunday evening. You have homework due tomorrow, a muddy football kit for tomorrow, and your room to tidy. All three are "urgent". But look closer. The kit needs an hour in the washing machine, and you can do homework while it washes. If you start with homework, the kit will not be dry by morning. So the kit goes in first. And the room? You tell your mum now: "I cannot do the room tonight. I will do it tomorrow after school." You did not do everything. You did the right order, and you told someone about the thing you dropped.

```mermaid
flowchart TB
  l[List the urgent things] --> c[Cost of delay<br/>who is hurt, how soon]
  c --> d{Does one make<br/>another worse?}
  d -- yes --> f[Do that one first]
  d -- no --> h[Highest cost of delay first]
  f --> x[Name what drops<br/>or slips]
  h --> x
  x --> t[Tell people<br/>what slips and by how much]
```

## The trick

Ask which problem poisons the other. When two urgent things compete, they are rarely independent. Shipping on top of a broken foundation makes both worse. Find that dependency and the order usually decides itself. Then make the trade-off visible. Leadership can accept almost any slip that arrives early with a reason and a number.

## The steps

Give the method in twenty seconds, then go straight to the example.

1. **Method, 20 seconds.** "I ask three things. What does each delay cost, and to whom? Does one problem make another worse? What can I stop, and who needs to know?"
2. **The collision, 20 seconds.** The two urgent things, and why both really were urgent.
3. **The question I asked, 15 seconds.** The dependency or cost-of-delay reasoning, in one line.
4. **The decision, 30 seconds.** What went first, what paused, what you kept running in the meantime, and who you put on it.
5. **What I told people, 20 seconds.** A one-line ask, the cost in time, the options, your recommendation.
6. **Result and rule, 15 seconds.** What happened, and the rule you carry now.

For the short term against long term version, the same idea applies. Do not defend reliability work as a percentage of time. Make it a release condition: "we do not ship the next feature until this is fixed, because without it the feature cannot be trusted". Then report that work as delivery, not as overhead.

## A worked example

I ask which problem makes the other worse, and I do that one first. Here is a time that mattered.

I was rolling a new burn-in pipeline for GPU racks out to every region, against a hard date. Every week of delay meant racks not reaching customers. In the middle of the rollout a serious reporting bug appeared. Tests that had only timed out were being counted as failures.

Both were urgent. The date was real. The bug was real too: a false failure sends a healthy rack to repair and buries the true failures in noise.

So I asked which one poisoned the other. If I kept rolling out with bad failure data, I would flood the repair team with phantom faults in every new region and destroy trust in the pipeline on its first day. The rollout made the bug worse. The bug did not make the rollout worse. That settled the order.

I made three decisions. I paused the rollout for regions that were not yet live. I kept the live regions running, with a manual check on anything reported as a timeout, so they were not stuck. And I put two engineers on the real fix: treating slow, failed and missing as three separate results, each with its own handling.

Then I told the stakeholders the same day, in one message. The date for the remaining regions moves by the time it takes to fix the classification. Here is why that costs less than the alternative. Here is when I will update you next.

We fixed it, resumed, and reached the result the pipeline was built for: rack test time went from weeks to under a day.

The rule I took away: when two deadlines compete, find the dependency. I also add telemetry for this kind of state early now, because that bug sat unseen in the logs until someone looked.

## Follow-ups to expect

- **"How did leadership react to the slip?"** Better than expected, because it arrived early, with a reason and a size.
- **"What did you drop entirely?"** Name a real piece of work that stopped, and when it restarted.
- **"What if both had been equally urgent and independent?"** Highest cost of delay first. If still tied, the one that is harder to reverse.
- **"How do you say no to a senior person?"** I show what a yes would displace and let them choose between the two.
- **"How do you protect long-term work?"** As release conditions reported weekly, not as a time percentage that gets raided.
- **"How do you stop yourself being the bottleneck?"** I write the priorities down where everyone can see them, with the reason.

## What I am listening for

- A reason for the order. "It was the most important" is not a reason.
- Something you stopped. If nothing dropped, you did not prioritise.
- Early, specific communication: what slips, by how much, and why.
- Protection for the people already depending on you while you fix the problem.
- No hero story. Working all weekend is not a method.

{{< remember >}}
- **Find the dependency.** One urgent thing usually poisons the other.
- **Otherwise, cost of delay.** Who is hurt, and how soon.
- **Name what drops.** If nothing dropped, it was not prioritising.
- **Tell people early.** What slips, by how much, and why.
- **Reliability as a release condition.** Not a percentage of time.
{{< /remember >}}

**With AI on the table.** When coding assistants make every task faster, the queue of things you could do grows faster still. Speed does not prioritise for you. I listen for people who use the saved time on the dependency that matters, not on clearing twenty small tickets that were never urgent.
