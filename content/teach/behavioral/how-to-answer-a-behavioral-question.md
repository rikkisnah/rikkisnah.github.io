---
title: "How to Answer a Behavioral Question"
date: 2026-11-21T09:00:00-08:00
difficulty: "Easy to understand, hard to do under pressure"
tags: ["Behavioral", "Story Shape", "Preparation"]
summary: "Every behavioral answer has the same four parts: situation, task, action, result. Learn the shape once, build a bank of about eight stories, and practise each one at two minutes and at ten."
mermaid: true
draft: false
---

## The question

There is no single question here. This lesson is the shape that fits all of them. Any question that starts with "tell me about a time" is asking for a short true story with you in the middle of it.

The same request arrives in many forms:

- "Tell me about a time you had to deliver under pressure."
- "Give me an example of a hard decision you made."
- "Describe a situation where things did not go to plan."
- "Walk me through a project you are proud of."

## What it is really asking

The interviewer cannot watch you work for a year. So they ask for evidence from the past and assume you will behave the same way again. The story itself is not the signal. The decision you made is the signal, and the result is the proof. I am listening for what you chose, what you gave up to choose it, and whether anything was different afterwards.

## Explain it to a ten-year-old

Imagine telling a friend how you fixed your bike. You would not start with the history of bicycles. You would say: the chain came off on the way to school (situation), I had ten minutes before the bell (task), I flipped the bike over and hooked the chain back on with a stick (action), and I made it with two minutes to spare (result). Four parts, in that order, and your friend knows exactly what you did.

```mermaid
flowchart LR
  h[Hook<br/>one sentence] --> s[Situation<br/>where and why it mattered]
  s --> t[Task<br/>what was mine to do]
  t --> a[Action<br/>what I decided and did]
  a --> r[Result<br/>the number and what lasted]
  r --> o[Offer<br/>want me to go deeper]
```

## The trick

Spend most of your time on the action. Most people spend half the answer on background and ten seconds on what they did. Flip it. The situation and task together get about thirty seconds. The action gets a full minute. And say "I". "We migrated the service" tells me nothing about you. "I wrote the migration plan and ran the cutover" does.

## The steps

Here is how to build one answer, with the time budget for a two-minute version.

1. **Hook, 15 seconds.** One sentence that answers the question and names the decision. "Let me tell you about a time I did X, even though Y, by doing Z."
2. **Situation, 20 seconds.** Two lines. Where you were, and what would go wrong if nobody acted. No company history.
3. **Task, 10 seconds.** What was yours. Your role and your scope, in one line.
4. **Action, 60 seconds.** The options you had, the one you chose, why, and what you gave up. Two or three decisions, not ten steps.
5. **Result, 15 seconds.** One or two numbers, the same every time you tell it. Include what you missed.
6. **What lasted, then stop.** One line on what people still do differently. Then offer to go deeper and stop talking.

**Two versions of every story.** The two-minute version is the list above. The ten-minute version is the same skeleton with the follow-ups already answered: the evidence you had at the time, who pushed back, what went wrong on the way, what you would do differently. Practise both. Open with the short one and let the interviewer pull the long one out of you.

**Build a bank of about eight stories.** Eight real stories cover almost every question, because one story can answer several. Write each as a one-line hook and map it to the questions it fits.

| Story in my bank | Questions it answers |
|---|---|
| A test pipeline built against a hard date | tight deadline, ambiguity, proudest project |
| A wrapper that failed healthy hardware | hard debugging, short term versus long term |
| The cheapest option chosen too early | failure, changing my mind |
| A design argument settled by a test | conflict, feedback, using AI |
| A date negotiated up and down | disagreeing with a decision, communicating |
| One shared number across several teams | influence without authority, ownership |
| A peer coached back to full speed | developing others, hard feedback |
| A change that took a service down | incident, learning from a mistake |

**Numbers.** A result without a number sounds like an opinion. Give a baseline and an actual: "from weeks to under a day". Round honestly and never say a number you cannot defend. If you do not have the exact figure, say so once and give the direction.

**When you have no story.** Do not invent one. Say "I have not had exactly that, the closest is this", then tell the closest real story and name the difference. If nothing is close, say how you would handle it and why, and label it clearly as a hypothetical.

## A worked example

The question: "Tell me about a hard problem with a partner outside your team."

Let me tell you about a time I got a hardware vendor to act on a fault nobody had documented, even though I could not fix it myself, by sending them a reproduction and not a complaint.

I lead the platform that tests GPU racks before customers get them. On an early batch of a new generation, a few percent of racks overheated and throttled. It only showed after about two days of sustained load, so every quick acceptance test passed. Customers would have found it in production, as slow training jobs.

My task was to keep those racks away from customers and get a fix from a company I had no authority over.

I made three decisions. First, I stopped writing tickets that said "racks overheat". I built a recipe the vendor could run themselves: a long training workload, NCCL and `ib_write_bw` runs, on a known bad rack, with the kernel log and the BMC log attached. Second, I did not wait for them. I kept spare racks for each cluster, so I could pull a suspect rack and swap in a healthy one without the customer losing capacity. Third, I added the long soak to our own gate. That made testing slower, and I said so openly.

The vendor came back with a fix and a mitigation. The long soak is still part of the gate today, and the spare rack pattern is standard for every new cluster. The relationship changed too. They now get reproductions from us, not complaints.

Happy to go deeper on the recipe or on the spares.

## Follow-ups to expect

- **"What was your part, exactly?"** Repeat the task line, then name one thing others did.
- **"What would you do differently?"** One owned sentence, then what changed because of it.
- **"Why not the other option?"** Name the option, the evidence you had then, and the cost.
- **"How did you measure that?"** Say where the number came from and how often you looked at it.
- **"Was there pushback?"** Say who by role, why they had a point, and what of theirs ended up in the result.

## What I am listening for

- "I" in the action. If I cannot tell what you did, I cannot score it.
- A decision with a cost. "I gave up X to get Y" is the sentence that separates senior answers.
- A number in the result, including a miss if there was one.
- That you stop. A two-minute answer followed by silence is a gift to the interviewer.

{{< remember >}}
- **Four parts, in order.** Situation, task, action, result.
- **The action gets half the time.** Decisions and trade-offs, in the first person.
- **Two lengths.** Two minutes to open, ten minutes when they dig.
- **Eight stories, mapped.** One story answers several questions.
- **No story? Say so.** Offer the closest real one, never a made-up one.
{{< /remember >}}

**With AI on the table.** An assistant is a good drill partner: paste your hook and ask it to play a sceptical interviewer who asks five follow-ups. It is a bad author. A story it wrote for you falls apart at the second "why", because you were not there.
