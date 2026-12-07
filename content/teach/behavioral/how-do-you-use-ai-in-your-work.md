---
title: "How Do You Use AI in Your Work"
date: 2026-12-03T09:00:00-08:00
difficulty: "Medium: new question, old signal, which is judgement"
tags: ["Behavioral", "AI", "Delegation", "Team Enablement"]
summary: "The newer question. Three parts to a good answer: what you hand to AI and what you keep, how you check its output before it can do harm, and how you raised the skill of the people around you."
mermaid: true
draft: false
---

## The question

"How do you use AI in your work?" A few years ago nobody asked this. Now it appears in almost every senior round, sometimes as its own interview.

It also comes as:

- "Tell me about an AI or agent project you built. How did you know it was accurate?"
- "How do you decide what to delegate to an AI tool and what to do yourself?"
- "How have you helped other engineers use AI well?"
- "How has AI changed how you design for reliability?"

## What it is really asking

Not whether you use the tools. Everyone says yes. The interviewer wants to know whether you have judgement about them. Three signals. Delegation: do you know which work to hand over and which to keep? Verification: how do you catch it when the tool is confidently wrong? Multiplication: did you make your team better at it, or only yourself? Both extremes fail. "I do not trust it" sounds out of date. "It writes all my code" sounds like nobody is checking.

## Explain it to a ten-year-old

Imagine a very fast helper who has read every book in the library but has never been to your house. Ask them to sort your toys and they will do it in a minute. Most toys land in the right box. A few land somewhere silly, and the helper sounds just as sure about those. So you make rules. Easy toys you sort yourself with labels. The helper only gets the odd ones. Nothing goes in the bin until you have looked. And when you find a good trick for working with the helper, you show your brother and sister, so they can do it too.

```mermaid
flowchart TB
  w[The work arrives] --> r{Known case?}
  r -- yes --> d[Rules handle it<br/>exact and cheap]
  r -- no --> m[AI proposes<br/>an answer]
  m --> c{Passes checks<br/>and confident?}
  c -- yes --> a[Action runs]
  c -- no --> h[A person decides]
  h --> p[Confirmed answer<br/>becomes a new rule]
  a --> p
  p -.-> r
```

## The trick

Answer in three beats: where AI does real work, how you check it, who you taught. And give one number. For the middle beat, the phrase to remember is "the model proposes, checks decide". AI output is a suggestion until something deterministic, or a person, has confirmed it. That is true for a repair action on a server and for a pull request.

## The steps

1. **Position, 10 seconds.** One line on your stance. "I use it daily, and I check its output."
2. **Where it does real work, 30 seconds.** One concrete system or workflow. Say what the AI handles and what it does not.
3. **How I check it, 35 seconds.** The guardrails. Evaluation before production, checks before action, a human when confidence is low. Say how you measure it.
4. **A mistake, 15 seconds.** Where it went wrong and what you changed. This is what makes the answer credible.
5. **Who I taught, 20 seconds.** How the skill spread beyond you, and a before and after.
6. **One number, 10 seconds.** Then stop.

Have two examples ready: AI inside a system you built, and AI in your own daily engineering. Some interviewers want one, some the other.

## A worked example

I use AI every day and I check its output. Let me give you the three parts: where it does real work, how I check it, and who I taught.

Where it does real work. I designed a triage service for a GPU fleet. When a burn-in test fails, it turns the logs into a repair action. It is a cascade. Deterministic rules go first, and they are exact on failures we have seen before. If the rules miss, a language model reads the log and proposes a recipe: the software steps or the hardware repair. If confidence is low, a person gets the ticket. When a technician confirms that a recipe was right, it is promoted into the permanent rule set. So the model teaches the rules.

How I check it. The model proposes and checks decide. Nothing it suggests touches hardware without passing action checks. Any model change is replayed against historical failures, with the pass bar agreed in advance, before it goes to production. And I monitor the model itself, not just the API, because an empty answer can still look like a success. I learned the measuring part the hard way. I started with the cheapest model and it failed, so now I judge by final recovery and not by cost or hit rate.

The same idea applies to coding agents. My team adopted them early and got fast and broken: code landed quicker than anyone could read it. So every change now needs a written spec, acceptance criteria and tests before production. The agent can write the code. The engineer writes the spec first.

Who I taught. I did not run classroom training. I paired with senior engineers so they built their own tools, and that is what spread. Now there are regular short sessions, and small groups that build prototypes, and they run without me.

The numbers: manual triage went from thousands of tickets a week to a few hundred, and tool use on the team went from a small minority to nearly everyone.

## Follow-ups to expect

- **"How did you know it was accurate?"** A confirmed ticket is ground truth. I tracked coverage first, then precision, on a replay.
- **"Where does AI not do real work for you?"** Known failures, where rules are exact and cheaper, and anything with physical consequences without a check.
- **"What would make you trust the model with more?"** A longer record of confirmed recoveries for that class of failure, and a safe rollback.
- **"What went wrong?"** The cheapest model first, and code arriving faster than review. Then the fix for each.
- **"How do you stop skills fading on the team?"** The engineer writes the spec and reads the diff. The thinking stays with the human.
- **"Would you use AI in this interview?"** Only if you tell me it is allowed. If it is, I say what I am asking it and why.

## What I am listening for

- A specific system or workflow, not "I use it for everything".
- The check. If you cannot say how you would catch a wrong answer, you are not using the tool, it is using you.
- A real mistake with AI and what changed afterwards.
- Evidence that others got better because of you.
- Measured outcomes. Results, not tokens spent.

{{< remember >}}
- **Three beats.** Where it works, how I check it, who I taught.
- **The model proposes, checks decide.** Especially before anything irreversible.
- **Rules first, model second, human third.** And confirmed answers become rules.
- **Spec, criteria and tests before code.** The human writes the spec.
- **Judge by outcome.** Not by cost and not by hit rate.
{{< /remember >}}

**With AI on the table.** This whole lesson is that paragraph. So here is the one thing I add in the room: I ask you to show me a recent piece of work where the assistant was wrong, and how you found out. People who really use these tools always have one ready.
