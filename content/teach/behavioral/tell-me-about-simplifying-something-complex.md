---
title: "Tell Me About Simplifying Something Complex"
date: 2026-12-01T09:00:00-08:00
difficulty: "Medium: the best answers remove something"
tags: ["Behavioral", "Simplification", "Customer Focus"]
summary: "The strongest simplification stories are about taking something away: a step, a script, a decision the user had to make. Show the evidence that the complexity was the problem, what you removed, and what you now own because of it."
mermaid: true
draft: false
---

## The question

"Tell me about a time you made something complex simple." The interviewer wants a before and an after, and a reason the simpler thing is better.

You will also hear:

- "Tell me about a time you challenged how things had always been done."
- "Describe a pain you fixed for users on your own initiative."
- "Tell me about a process you removed or redesigned."
- "When did you last delete something?"

## What it is really asking

Whether you can see the real problem under a messy one. Adding a feature, a document or a checklist is easy, and it usually makes things more complex. Removing the cause takes judgement, because you must be sure which part is the cause. The interviewer also wants to know whether you understand the price. Simple for the user nearly always means more work and more responsibility for you. If your story has no cost, I will not believe it.

## Explain it to a ten-year-old

Your class has a rule sheet for feeding the hamster: how much food, which bottle, what time. Every week someone gets it wrong and the hamster gets too much or too little. The teacher could write a longer rule sheet. A cleverer answer is a feeder that drops the right amount by itself. Now nobody needs the sheet, and nobody can get it wrong. But somebody has to own the feeder and keep it filled. That is the trade: the class has less to do, and one person has a new job for ever.

```mermaid
flowchart TB
  p[The pain<br/>what users had to do] --> e[Evidence<br/>where the failures really came from]
  e --> o{Options}
  o --> a[Add rules or documents]
  o --> b[Police the users]
  o --> c[Remove the step]
  c --> t[Trade-off<br/>I own it from now on]
  t --> r[Result<br/>the failure cannot happen]
```

## The trick

Look for the thing you can delete. Ask: what does the user have to do today that they could get wrong? Then ask whether you can do it for them, every time, so that there is nothing left to get wrong. And when most users make the same mistake, stop calling it user error. If nearly everyone breaks it, the design is the flaw.

## The steps

1. **The pain, 20 seconds.** What users had to do, and what it cost them and you.
2. **The evidence, 25 seconds.** How you found the real cause. Be specific about where you looked.
3. **The options, 15 seconds.** Usually three: explain it better, enforce it harder, or remove it.
4. **What I removed, 25 seconds.** The design, in plain words, and how you rolled it out safely.
5. **The trade-off, 15 seconds.** What users lost and what you now own.
6. **Result and rule, 20 seconds.** The number, what is now the default, and your one-line lesson.

A simplification can also be a number. Replacing five teams' metrics with one shared measure, or one blurred target with two clear owners, is a valid story for this question. The test is the same: there is less to hold in your head afterwards.

## A worked example

Let me tell you about cutting node failure reports that were almost all false alarms down to nearly none, by removing the thing customers had to edit.

GPU and high-performance nodes need three things to perform: the right host settings, authentication onto the RDMA network, and telemetry from the host. At the time we gave customers shell scripts to do all three. Customers edited the scripts, which is a reasonable thing to do with a script. We could not tell what was actually running on their hosts.

Every week we received node failure reports that looked like hardware faults, and nodes came back to us on that basis. Every returned node left the customer's pool, so it cost them capacity and cost us trust.

I did not trust the count, so I went to the returned nodes themselves and read the host configuration on each one. The large majority were not hardware at all. The scripts had drifted, and the edits had broken the node.

The easy reading was "customer error". I did not accept it. If most customers break the script, the script is the design flaw. I had three options: write more documentation, police the scripts, or own the configuration ourselves. I chose to own it.

I moved all three jobs into plugins in the host agent that already ships in every image: one for network authentication, one for host settings, one for monitoring. We manage its lifecycle, so customers install nothing and edit nothing. I rolled it out to one small customer, then progressively, then everywhere.

What I gave up was customer flexibility. What I took on was owning that code on every host, permanently. That was a real cost: a later change of mine to that agent caused an incident, and that was mine to own too.

False failure reports dropped close to zero. Managed configuration became the default and scripts the exception. My lesson: challenge the norm with a measurement and a small first step, not with an argument.

## Follow-ups to expect

- **"How did you know it was not hardware?"** I read the configuration on the returned nodes. The count said hardware, the evidence said drift.
- **"Did customers object to losing control?"** Some want control of their hosts. The data showed the flexibility cost them more than it gave.
- **"Why not just document it better?"** Documentation asks the user to be careful every time. Removal asks nobody.
- **"What did it cost you?"** Permanent ownership of code on every host, and every bug in it.
- **"What would you do differently?"** I would build the telemetry first. A metric stream would have shown me in a day what the returned nodes took much longer to show.
- **"How did you roll it out?"** One customer, then a few, then all. The first result made the case for the next.

## What I am listening for

- Something removed. Not a wrapper around the complexity, the complexity gone.
- Evidence gathered by you, from the source, not from a summary.
- Refusal to blame the user when most users make the same mistake.
- The cost, said without being asked.
- A small first step. Big simplifications that ship all at once are just big risks.

{{< remember >}}
- **Simplify by removing.** A step, a script, a decision.
- **Most users failing means the design is wrong.** Not the users.
- **Go to the source for evidence.** Counts mislead. Causes do not.
- **Say the price.** Simple for them means ownership for you.
- **Small first step.** One customer, then some, then all.
{{< /remember >}}

**With AI on the table.** Assistants are excellent at adding: another script, another check, another page of documentation, produced in seconds. They rarely suggest deleting the thing you asked them to improve. So I ask candidates what they removed this year. The instinct to subtract is becoming rarer and more valuable as adding gets cheaper.
