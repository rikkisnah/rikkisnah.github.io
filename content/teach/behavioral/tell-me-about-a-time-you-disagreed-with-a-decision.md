---
title: "Tell Me About a Time You Disagreed With a Decision"
date: 2026-11-26T09:00:00-08:00
difficulty: "Medium: you must show spine and loyalty in the same story"
tags: ["Behavioral", "Disagreement", "Pushing Back"]
summary: "Someone above you made a call you thought was wrong. Show that you said so with evidence, offered options with their costs, and then fully backed the final decision, whichever way it went."
mermaid: true
draft: false
---

## The question

"Tell me about a time you disagreed with a decision made above you." The interviewer wants to see you push back properly, and then commit.

You will also hear:

- "Tell me about a time you pushed back on leadership."
- "Describe a time you were given a deadline you thought was wrong."
- "Have you ever had to carry out a decision you did not agree with?"
- "Tell me about a time you pushed back with data."

## What it is really asking

This is different from the conflict question. A conflict is between peers. Here the other side has the authority to decide, and you do not. The interviewer wants two things that pull against each other. First, backbone: will you say "I think this is wrong" to someone senior, with evidence, before it is too late? Second, commitment: once the decision is made, do you carry it out wholeheartedly, or do you drag your feet and say "I told you so"? One without the other fails.

## Explain it to a ten-year-old

Your football coach says the team will play with three defenders on Saturday. You think you need four, because the other team is fast. You do not sulk, and you do not just shout "that is wrong". You say: "Last time they scored twice down the wing. Could we try four in practice today and see?" The coach watches practice and says: "Three, but the midfielder drops back when they attack." That is the decision. On Saturday you play it as hard as you can, as if it had been your idea.

```mermaid
flowchart LR
  d[The decision<br/>and why they wanted it] --> c[My concern<br/>the risk I saw]
  c --> e[Evidence<br/>a working slice, not an argument]
  e --> o[Options<br/>each with its cost]
  o --> f[They decide]
  f --> k[I commit<br/>and deliver it fully]
```

## The trick

Do not bring an opinion. Bring options. A leader who hears "that date is wrong" hears a complaint. A leader who hears "here is the fast option and its risk, the safe option and its cost, and the one I recommend" has something to decide. And explain their reason for the decision fairly. Leaders usually push for a date because someone is waiting, not because they are unreasonable.

## The steps

1. **The decision and its reason, 20 seconds.** What was decided, and the legitimate pressure behind it.
2. **My concern, 15 seconds.** The specific risk, in one sentence. Not "it felt rushed".
3. **Evidence, 30 seconds.** What you did to turn the concern into data. An experiment, a prototype, a chart. If your first attempt was only an argument and it failed, say so. It is a good detail.
4. **Options, 20 seconds.** Two or three, each with what it costs and who pays.
5. **The decision, 10 seconds.** What was chosen. It may not be what you wanted.
6. **Commit and result, 25 seconds.** How you delivered it, the number, and what the team does differently now.

The best version of this story has pressure from both sides: leadership wanting faster and your own engineers wanting slower. Then your job is visible. You are not taking a side. You are finding the plan both can accept.

## A worked example

Let me tell you about a time leadership wanted a rollout done faster than I thought was safe, and my own technical leads wanted it far slower than the business could accept.

I was rolling a triage service with new models out to every region. It reads failed GPU test logs and proposes repairs. Leadership wanted it everywhere in well under a month, and their reason was sound. Customers were waiting for capacity, and every week of manual triage was capacity we had promised and could not hand over. My leads wanted roughly double what I thought it needed, because a bad rollout in a big region would be painful.

My first attempt did not work, and I will be honest about that. I walked into the review with a later date and a list of pros and cons. Each stakeholder had a different reason the date mattered, and I had no evidence. It did not land.

So I stopped arguing and built a working slice. A small simulator fed with real failure logs, with specs, guardrails and evaluations in front of the model, and one canary region. With that data I went to each stakeholder separately before the next review, and showed the number each of them cared about.

Then I brought one proposal with the costs written down. Deployment automation first. A canary in every region. The smaller, lower-risk regions first, so the contractual dates were still met. The largest regions last, where a rollback would hurt most. It was longer than leadership wanted and shorter than my leads wanted.

They agreed, and I committed to that date as my own. We shipped with no rollbacks. Every region runs the latest model, and only a small share of tickets now needs a person. Since then every new model goes through a canary region first, with automated deploys, and nobody needs me to approve it.

## Follow-ups to expect

- **"Why not just give leadership the date they asked for?"** A rollback in the largest regions would have cost more than the extra weeks. I showed that, I did not just say it.
- **"What did each side give up?"** Leadership gave up their headline date. My leads gave up some of the margin they wanted.
- **"What if they had said no?"** I would have shipped on their date, with the risks written down and a rollback plan ready. And without sulking.
- **"Tell me about a time you committed to something you still disagreed with."** Have one ready. Say how you made it succeed anyway.
- **"How did you know your estimate was right?"** From the canary data and the time each stage needed, not from instinct.
- **"Did you go over anyone's head?"** No. I spoke to each person first, then the group.

## What I am listening for

- That you disagreed early, out loud, to the right person. Not afterwards in the corridor.
- Evidence you created, not just opinions you held.
- Their reasoning described with respect.
- Real commitment after the call. The phrase "as my own" or its equivalent.
- No victory lap if you turned out to be right.

{{< remember >}}
- **Backbone, then commitment.** The story needs both halves.
- **Bring options with costs.** Not a complaint.
- **Show a working slice.** Data moves a date. Arguments do not.
- **Talk to each person first.** The real decision is made before the meeting.
- **Once decided, it is yours.** Deliver it as if it had been your idea.
{{< /remember >}}

**With AI on the table.** Before you push back on a date, an assistant can help you build the evidence quickly: a rough simulator, a script to replay old logs, a chart of where the time goes. Use it for that. The conversation with the person who decides is still yours, and no tool can commit to a date on your behalf.
