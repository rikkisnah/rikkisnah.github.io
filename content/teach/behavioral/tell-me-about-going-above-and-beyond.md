---
title: "Tell Me About Going Above and Beyond"
date: 2026-12-10T09:00:00-08:00
difficulty: "Medium: the cost has to be real, and it has to be yours"
tags: ["Behavioral", "Customer Focus", "Doing the Right Thing"]
summary: "There was an answer you could have defended and a harder one that was right for the user. Name both, say what the harder one cost you, and show that the user's outcome was the measure."
mermaid: true
draft: false
---

## The question

"Tell me about a time you went above and beyond for a user or a teammate." The interviewer wants a moment where doing the minimum was allowed, and you did more because it was right.

It also comes as:

- "Tell me about a time you did the right thing at a cost to yourself."
- "Describe a time you put the customer ahead of your own plan."
- "Tell me about a time you fixed something that was not your fault."
- "When did you last do more than was asked?"

## What it is really asking

What you do when nobody would blame you for stopping. Every job has a line where you can say "that is the customer's mistake" or "that is not my ticket" and be correct. The interviewer wants to know where your line is and what moves you past it. They are also checking your judgement. Extra effort spent in the wrong place is waste, so the story needs a reason: what the user was losing, and why the minimum would not have fixed it.

## Explain it to a ten-year-old

You run a lemonade stall. People keep spilling their drink as they walk away, because the cups are thin and full to the top. That is their spill, not yours, and they have already paid. But they walk off with sticky hands and half a drink, and they do not come back. So you spend some of your own pocket money on lids. You earn a bit less on each cup. Nobody spills any more, and the same people come back tomorrow.

```mermaid
flowchart LR
  p[The problem<br/>what the user was losing] --> d[The defensible answer<br/>true but not enough]
  d --> w[Why it was wrong<br/>for the user]
  w --> a[What I did<br/>the harder fix]
  a --> c[The cost<br/>what I took on]
  c --> r[Result<br/>the user's outcome]
```

## The trick

Name the defensible answer before you tell me what you did. "The defensible answer was: customer error, close the ticket." Without that sentence, I cannot see that there was a choice. With it, everything after reads as a decision. Then say the cost plainly, and make it a cost to you: your roadmap, your team's load, a risk you now carry. An "above and beyond" story with no cost is a story about doing your job.

## The steps

1. **The problem, 20 seconds.** What the user or teammate was losing, and how you found out.
2. **The defensible answer, 15 seconds.** The minimum you could have done and been correct.
3. **Why it was wrong, 15 seconds.** What the user would still be losing if you had stopped there.
4. **What I did, 35 seconds.** The harder fix. Aim at the cause, so the user cannot hit the problem again.
5. **The cost, 15 seconds.** What you gave up or took on. Include what went wrong because of it, if anything did.
6. **The result, 15 seconds.** Measured on the user's side.

A caution on choosing the story. Working a weekend is effort, and effort alone is a thin answer. The stronger story is one where you changed what your team owns so the user's problem went away.

## A worked example

Let me tell you about fixing a problem that was, strictly speaking, the customer's fault.

Customers running GPU and high-performance nodes on the fleet I work on were reporting node failures every week. I went into the returned nodes and read the host configuration on each one. The large majority were not hardware faults. We had given customers shell scripts for RDMA authentication and host tuning. They had edited the scripts, and the edits had broken the node.

The defensible answer was "customer error, close the ticket". It would have been true and it would have been wrong. Every returned node left their pool and ours. They lost capacity they were paying for, we lost revenue, and each round trip cost trust.

So I took the problem onto my team. I built three plugins into the host agent that already ships in every image: one for RDMA configuration, one for host settings and one for monitoring. The customer never touches a script again. We manage the lifecycle on every host.

The personal cost was real. It was not on my roadmap. It meant my team owning configuration code on every host, for good. And when we later changed a refresh frequency in that agent, it took down a regional service, and I owned that too.

The result: false failure reports dropped close to zero.

The customer's outcome was the thing that mattered. Telling them they had made a mistake would have changed nothing. Removing the chance to make it fixed the problem.

## Follow-ups to expect

- **"Why not write better documentation?"** Say what the evidence showed. If most users trip on the same step, more words about the step will not help.
- **"Who paid for it?"** Name what slipped on your own plan and who agreed to that.
- **"Was it worth the cost?"** Answer with the user's number and your own cost, side by side. Then give your view.
- **"How do you decide when extra effort is not worth it?"** Have a rule. One user with one odd case gets help. Many users with the same failure get a design change.
- **"Did anyone tell you not to?"** If so, say who by role, what their concern was, and how you answered it.
- **"Tell me about doing this for a teammate."** Have a second story where the person on the other side was a colleague: taking an on-call shift, unblocking their release ahead of your own work.

The longer version of this story, with the measurement and the staged rollout, is the example in [simplifying something complex](/teach/behavioral/tell-me-about-simplifying-something-complex/).

## What I am listening for

- The defensible answer, said out loud. It shows you saw the choice.
- A reason that sits with the user: what they were losing.
- A cost that landed on you, stated without complaint.
- A fix aimed at the cause. Heroic effort repeated every week is not a fix.
- No contempt for the user. "They kept breaking it" in the wrong tone ends the answer for me.

{{< remember >}}
- **Name the defensible answer.** True, allowed, and not enough.
- **Say why it was wrong.** What the user would still be losing.
- **Fix the cause.** Remove the chance to fail.
- **State the cost, and that it was yours.** Roadmap, load, risk.
- **Measure on the user's side.** Their outcome is the result.
{{< /remember >}}

**With AI on the table.** An assistant makes the defensible answer faster than ever: it will draft a polite "this is a configuration error on your side" reply in seconds, and the reply will be correct. Ask it a different question. Give it fifty of those tickets and ask what they have in common. If the answer is one script, you have found the thing to remove.
