---
title: "Tell Me About Influencing Without Authority"
date: 2026-11-27T09:00:00-08:00
difficulty: "Hard: the core question at senior and staff level"
tags: ["Behavioral", "Influence", "Cross-Team Leadership"]
summary: "Several teams, none of them yours, and a problem that sits in the gaps between them. Show how you found each team's own reason to say yes, and the one shared measure that kept them aligned after you left the room."
mermaid: true
draft: false
---

## The question

"Tell me about a time you had to get something done through people who did not report to you." The interviewer wants a problem bigger than your team and a result that needed other people's work.

Other wordings:

- "Tell me about a complex cross-team project you led."
- "Describe a time you went beyond the scope you were given."
- "How did you get another team to change its priorities?"
- "Tell me about a problem nobody owned."

## What it is really asking

At senior and staff level, almost everything worth doing crosses a team boundary. You cannot order anyone to do anything. So the interviewer wants to know how you get a yes from people with their own goals, their own managers and no obligation to you. Effort is not the answer. "I worked very hard and chased everyone" describes a hero, and heroes do not scale. The signal is a mechanism: something that keeps working when you stop pushing.

## Explain it to a ten-year-old

Five children are making one big sandwich. One brings the bread, one the cheese, one the tomato. Each child finishes their own part and says "done". But the sandwich is still not made, because nobody is in charge of the sandwich. You cannot boss them around. They are your friends, not your helpers. So you ask one question everyone can answer: "Is the sandwich ready to eat?" Now each child can see when their part is the one holding lunch up, and nobody needed to be told off.

```mermaid
flowchart TB
  g[The gap<br/>every team is green, the customer still waits] --> n[One shared number<br/>what the customer actually gets]
  n --> a[Team A<br/>their concern, their reason to say yes]
  n --> b[Team B<br/>their concern, their reason to say yes]
  n --> c[Team C<br/>their concern, their reason to say yes]
  a --> m[Mechanism<br/>one owner per kind of delay]
  b --> m
  c --> m
  m --> r[Result<br/>it runs without me]
```

## The trick

Find the number the customer experiences and make it everybody's number. Each team already has a metric, and each metric is probably fine. The problem lives between them. A shared measure does not replace anyone's goal. It shows where their piece holds up the whole. Then do the persuading one person at a time, before any group meeting, in their terms.

## The steps

1. **Scope line, 15 seconds.** The teams involved, by function, and the words "none reporting to me".
2. **The gap, 20 seconds.** Every team's metric said fine. The customer was still waiting. Give the two numbers that prove it.
3. **Escalate or own it, 15 seconds.** The choice you had and what you gave up by owning it.
4. **How each group came round, 35 seconds.** This is the heart. Each team's different concern, and what you said to each.
5. **The mechanism, 20 seconds.** What routes the work now without you chasing it.
6. **Result and what lasts, 15 seconds.** The number, and who works differently.

If the question says "influence" or "across teams", step 4 needs its own clear lines. Do not blur it into "I aligned the stakeholders". Say who, what they worried about, and what changed their mind.

## A worked example

Let me tell you about a time I turned fragmented ownership into one shared measure, across several organisations, none of which reported to me.

Getting a GPU rack to a customer took work from several groups: compute, hardware, networking, product and supply chain. Each owned a piece and each had its own measure of success. Our server dashboard was green. A server went from arrival to the customer pool in a few hours. But customers do not buy servers. They buy racks, and a whole rack took about twice as long, because it waits for its slowest server and for shared tests. Every team's metric said fine while the customer waited. Nobody owned the rack.

I had two options. I could escalate and ask leadership to name an owner, which meant a reorganisation conversation and months. Or I could take the release gate myself. I took it, and I gave up time on my own roadmap to do it.

I had no authority, so I did three things. First, I wrote a one-page note showing how separate metrics hid the customer's wait. Second, I went to each leader alone, with the data on where their own hours went. My pitch was the same each time: this number does not replace your goal, it shows where your piece holds up a customer, and each kind of delay gets exactly one owner. Third, I built the mechanism. I defined when a rack starts and when it finishes, and every blocker now gets a record: which test, which part, upstream or downstream, and the owning team.

All the groups agreed. Rack readiness is now the pass or fail measure for GPU launches. The record routes each delay to its owner, so I am not chasing racks by hand.

The hard part was not the data. It was asking leaders whose own goals were already met to take on work that only shows up in a shared number.

## Follow-ups to expect

- **"Why not escalate?"** It would have taken months, and the customer was waiting now. I escalated the data, not the decision.
- **"Who pushed back, and what changed their mind?"** Give one leader by role, their worry, and the specific data you showed.
- **"What did you give up?"** Time on my own roadmap, and each team gave up its private definition of "done".
- **"What does 'none reporting to me' mean day to day?"** Design reviews, a shared number, and one-to-one conversations.
- **"How do you know it holds without you?"** The weekly review runs without me, from the blocker record.
- **"What is still unfinished?"** Say it honestly. For example: the metric is agreed, the target is still being set.

## What I am listening for

- The scope line in the first sentence, with an honest account of who reported to whom.
- Different words for different teams. One pitch to everyone means you did not listen.
- A mechanism, not heroics. Something that outlives your attention.
- What you gave up. Ownership you took for free is not a trade-off.
- Credit. The teams did the work, and you say so.

{{< remember >}}
- **Find the gap between green dashboards.** That is where the customer waits.
- **One shared number.** It adds to each team's goal. It does not replace it.
- **One person at a time.** Trust is built outside the meeting.
- **One owner per kind of delay.** Written down in a record.
- **Mechanism over heroics.** It must run without you.
{{< /remember >}}

**With AI on the table.** An assistant can turn five teams' dashboards into one chart of where the hours go, in an afternoon. That chart is your opening argument. It cannot sit in the one-to-one and hear what a leader is really worried about. That conversation is the influence, and it is still done by a person.
