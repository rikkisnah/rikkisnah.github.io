---
title: "Leadership and Googleyness: How to Prepare"
date: 2026-12-13T10:00:00-08:00
difficulty: "Not hard, but it is six hours of homework and most people skip it"
tags: ["Behavioral", "Leadership", "Googleyness", "Technical Leadership", "Preparation"]
summary: "Strong engineers lose this part of the loop because they prepare the design and leave the rest to the day. Leadership is scored on how you split work, delegate and decide. Googleyness is scored on how you behave when things are unclear. Both can be prepared in a week: six stories, twelve questions, eight sentences to say inside the design answer, and a plan by day."
mermaid: true
draft: false
---

## The question

There are two, and you will not know which one you get.

The first is the direct kind, in the last ten minutes of a round: "Tell me about a time you had to split work across a team." "Tell me about a conflict." "How do you convince someone when you have no authority over them?"

The second is never asked aloud. The interviewer gives you a design question that ends with "you are the tech lead and you start from nothing", stays in the design for the whole hour, and listens for the same signals in how you scope, plan and talk about the people who will build it.

## What it is really asking

Google publishes the four things it scores in an interview: thinking ability, knowledge for the role, leadership, and Googleyness. Other companies use other words, such as values, principles or culture, and listen for much the same things. The design and coding rounds cover the first two. This lesson is about the last two.

**Leadership** here does not mean a title. It means you step in when the team needs direction, and you step back when someone else is better placed. From a senior engineer or a tech lead I want to hear that you can:

- make a vague problem concrete
- split work so that people do not block each other
- give people outcomes, and leave the method to them
- decide with incomplete data, and say what would change your mind
- handle a disagreement without using rank

**Googleyness** is how you behave when things are unclear or not easy.

| The trait | What it sounds like in an answer |
|---|---|
| Comfortable with ambiguity | "Nobody had defined the goal, so I wrote three options on one page and asked the customer to choose." |
| The user first | "The on-call engineers were the users, so I sat with them before I designed anything." |
| Decides with data | "We disagreed, so we ran both for a week and compared the numbers." |
| Takes feedback and changes | "My reviewer said the design was too complex. He was right. I removed two components." |
| Helps the team, gives credit | "The benchmark idea came from a colleague. I made sure the customer knew that." |
| Does the right thing when it is slower | "We could have shipped without the accuracy check. I held the release for two days." |
| Challenges the usual way, politely | "The team had always done it by hand. I showed a script that did it in ten minutes." |

Notice that every line in the right-hand column is a small story with "I" in it. That is the whole method. The interviewer cannot score a trait. They can only score a sentence you said.

## Explain it to a ten-year-old

Your class has to build a model bridge in one week. The teacher is not watching who is cleverest. She is watching who asks "what is the bridge for?" before anyone starts cutting. Who says "you do the towers, I will do the road, and we join them on Wednesday". Who notices that one friend is stuck and helps without taking over. And who says "your idea was better than mine, let us use it". That child may not be the best builder in the class. That child is the one every group wants.

```mermaid
flowchart TB
  r[The round] --> a[Direct questions<br/>last ten minutes]
  r --> b[Inside the design<br/>the whole hour]
  a --> s[Story bank<br/>six stories, two minutes each]
  b --> e[Eight sentences<br/>said without being asked]
  s --> sig[What gets scored:<br/>I decided, here is why,<br/>here is the number]
  e --> sig
  style sig fill:#fed7aa,stroke:#ea580c
```

## The trick

Prepare for both forms, with two small things you know by heart: a **story bank** for the direct questions, and **eight sentences** for the design answer. And in every answer, say the reason for your choice. "I split the work in three" is a list. "I split it at the interface between the two modules, so that two people could work without blocking each other" is leadership.

## The steps

1. **Learn the shape.** Situation, task, action, result. Two minutes in total, and the action gets half of it. The full method is in [how to answer a behavioral question](/teach/behavioral/how-to-answer-a-behavioral-question/). Four rules matter most here:

   - Say "I". "We" hides you, and I am hiring you.
   - A number in the result: throughput, cost, days, accuracy, people.
   - One thing that went wrong. A story where everything went well is not believed.
   - Stop at two minutes. Then ask, "would you like more detail on any part?"

2. **Write the story bank.** One page for each project of the last three years. Six projects is enough. Fill in this template with short sentences.

   ```text
   Project:
   Situation (2 sentences):
   Task, what I owned (1 sentence):
   Action 1, "I ...":
   Action 2, "I ...":
   Action 3, "I ...":
   What went wrong, and what I did:
   Who disagreed with me, and how it ended:
   Result, with numbers:
   What I would do differently:
   ```

3. **Map the stories to the questions.** Each question needs a first story and a second one, because the interviewer may say "give me another example". One story can serve several questions.

   | The question | Lesson |
   |---|---|
   | A vague problem with no clear goal | [Working with ambiguity](/teach/behavioral/tell-me-about-working-with-ambiguity/) |
   | A conflict with a colleague | [A conflict with a colleague](/teach/behavioral/tell-me-about-a-conflict-with-a-colleague/) |
   | Convinced someone without authority | [Influencing without authority](/teach/behavioral/tell-me-about-influencing-without-authority/) |
   | Disagreed with a decision | [A time you disagreed with a decision](/teach/behavioral/tell-me-about-a-time-you-disagreed-with-a-decision/) |
   | Helped someone else grow | [Developing someone on your team](/teach/behavioral/tell-me-about-developing-someone-on-your-team/) |
   | A tight deadline | [Delivering on a tight deadline](/teach/behavioral/tell-me-about-delivering-on-a-tight-deadline/) |
   | A failure or a mistake | [A time you failed](/teach/behavioral/tell-me-about-a-time-you-failed/) |
   | Critical feedback you received | [Critical feedback you received](/teach/behavioral/tell-me-about-critical-feedback-you-received/) |
   | Something outside your job | [A task outside your responsibilities](/teach/behavioral/tell-me-about-a-task-outside-your-responsibilities/) and [going above and beyond](/teach/behavioral/tell-me-about-going-above-and-beyond/) |
   | An incident you owned | [Owning a production incident](/teach/behavioral/tell-me-about-owning-a-production-incident/) |
   | Everything is urgent | [How do you prioritise when everything is urgent](/teach/behavioral/how-do-you-prioritise-when-everything-is-urgent/) |
   | Your most important project | [Your most impactful project](/teach/behavioral/tell-me-about-your-most-impactful-project/) |

   Two more that open or close almost every round: [tell me about yourself](/teach/behavioral/tell-me-about-yourself/) and [why this team, and why now](/teach/behavioral/why-this-team-and-why-now/).

4. **Prepare for "what would you do if".** Some questions are about a situation that has not happened. Do not invent a story. Use this order: what you would find out first, what you would do, how you would know it worked, and one sentence from your own experience if you have one.

   | The question | A good answer has |
   |---|---|
   | Your design goes live and breaks a customer | Stop the harm first, which usually means roll back. Tell the customer what you know and when the next update comes. Find the cause. Then fix why it was not caught before release |
   | A senior engineer says your design is over-engineered | Both options written down with their costs. Decide by the success measure and by safety. Record the decision. No hard feelings |
   | You need another team and have no authority | Find what they care about. Bring data. Offer to do part of the work. Start with a small trial |
   | The manager wants it in half the time | Cut scope and keep safety. Say what ships, what waits, and what risk remains |
   | One engineer is late and everything depends on their part | Find the cause. Reduce the scope or move help. Keep the interface stable so others are not blocked. Tell the manager early |
   | A new engineer joins the team | One part with a clear boundary and a clear test, and a mentor |
   | Two of your engineers disagree on the design | Each writes one page. Agree the measure first. Decide, and say why |
   | How do you know the team is on track | A weekly demo on real data, the numbers, a short list of risks |

5. **Learn the eight sentences for the design answer.** If the interviewer never leaves the design, these carry the leadership score. Say them without being asked. The wording below is for an incident-response system built with AI agents, worked in full in [Design a Multi-Agent System for GPU Fleet Incidents](/teach/gpu-ai/design-a-multi-agent-system-for-gpu-fleet-incidents/). Change the nouns for your question.

   | When | Say |
   |---|---|
   | The first minute | "This problem is vague. In a real project my first week would not be design. I would sit with the users, read 50 past cases, find the three patterns that cost the most time, and agree one success measure." |
   | After the scope | "The riskiest unknown is X. I would test it in week 1. If it fails, the plan changes." |
   | After the components | "I would freeze these three interfaces first. Then six people can work in parallel." |
   | At the riskiest part | "A senior engineer owns this, and I review every change here myself." |
   | Milestones | "Something read-only and useful in six weeks. The first risky step at twelve. Wider at twenty-four, when the numbers hold." |
   | Delegation | "I give each owner an outcome and a measure. The task list is theirs." |
   | What you refuse | "In the first two quarters we do not do X. Here is why." |
   | The user | "If the users do not trust it, they turn it off. So I ship something that helps them before I ship anything that acts for them." |

6. **Fix how you speak.** This is a skill, and it can be learned in a week. I had to learn it myself.

   - Answer first, then the reasons. "The first thing I ship is a read-only version. Three reasons."
   - Data, action, result, in that order.
   - Numbers. "Faster" is not a number. "From 45 minutes to under 10" is.
   - Exact names. "Some problem" tells me nothing. "A driver rollout" does.
   - Short sentences, one idea in each.
   - If you did not catch the question, say "let me check I understood: you are asking about X?" That beats answering a different question.

   Record yourself once. Listen for "some", "kind of", "things" and "we", and replace each one.

7. **Follow a plan.** About six hours across a week.

   | Day | Do this | Time |
   |---|---|---|
   | 1 | Read the shape. Write two stories in the template | 1 hour |
   | 2 | Write four more. Fill in the table of questions, two stories each | 1.5 hours |
   | 3 | Say each story aloud with a timer, twice. Cut each to two minutes. Record one and listen | 1 hour |
   | 4 | A mock with another person, who interrupts the design with leadership questions | 1 hour |
   | 5 | The eight "what would you do if" questions aloud, one minute each | 1 hour |
   | 6 | The eight sentences aloud until you need no page. All stories once | 30 minutes |
   | 7 | "Tell me about yourself" and "why this team", then stop and rest | 30 minutes |

## A worked example

The question: "Tell me about a time you had to split work across a team."

This is the answer I hear most often. It is made up, and the pattern is real.

> "It was a complex project with a tight deadline, about two months. We worked out a plan with my manager. We divided the work by the parts of the system. One engineer took the first part, one took the second, and a third engineer from another team did the testing."

There is nothing wrong with the project. But I cannot tell who decided the split, why it was split that way, what went wrong, or how it ended. I would score it as "was present".

The same project in the right shape:

> **Situation.** "A customer needed their service moved to a new platform in eight weeks. Nobody on the team had used that platform."
>
> **Task.** "I led the move. I owned the plan and the result the customer would see."
>
> **Action.** "I split the service at its one stable interface, so that two engineers could work without blocking each other. I took the half with the most unknowns myself. I asked an engineer from another team to own the comparison test against the old platform, so that the person measuring was not the person building. I set three stages: working, then correct, then fast. In week three the results did not match the old platform. I stopped the speed work for four days until we found the cause."
>
> **Result.** "We delivered in week eight, at 1.4 times the old throughput. If I did it again I would build the comparison test in week one, before any porting."

The second sentence of the action is the one that matters. It gives the reason for the split.

And one of my own, for the conflict question. An engineer on my team did not agree with a design of mine, because it used AI and he trusted the earlier pattern. I did not argue. We looked at the data together and agreed on an experiment: his pattern in one beta, mine in another, judged on a measure we both chose beforehand. Mine did better, we took it to production, and he ran the rollout. Nobody lost.

## Follow-ups to expect

- **"What was your part, exactly?"** One sentence that starts with "I", then one thing someone else did.
- **"Why did you split it that way?"** The interface, the skills of the people, or the risk. Pick the true one.
- **"Who disagreed?"** Say who by role, why they had a point, and what of theirs ended up in the result.
- **"What would you do differently?"** One owned sentence. Not "nothing".
- **"Give me another example."** This is why each question has two stories.

## What I am listening for

- Whether leadership shows up before I ask for it.
- "I" in the action, with a reason for each choice.
- A plan for the first week of a vague problem that starts with the users.
- Work given out as outcomes with a measure.
- A disagreement settled by data, where the other person kept their dignity.
- A number in the result, and one thing you would change.
- That you stop at two minutes.

{{< remember >}}
- **Two forms.** Direct questions at the end, or signals inside the design. Prepare both.
- **Six stories, twelve questions, two stories each.** Two minutes, "I", a reason, a number.
- **Eight sentences inside the design.** Week 1, riskiest unknown, interfaces, owners, milestones, delegation, what you refuse, the user.
- **Say why.** The reason for the split is the leadership.
- **Answer first, with exact words and numbers.**
{{< /remember >}}

**With AI on the table.** An assistant will polish a story until it has no mistakes in it, and that is the version I do not believe. Use it as the interviewer: give it one story and ask for the five hardest follow-ups, then answer them aloud. The story has to be yours, because the second "why" always goes somewhere only you were.

## Go deeper

- [How to answer a behavioral question](/teach/behavioral/how-to-answer-a-behavioral-question/), the shape, at two minutes and at ten.
- [The story bank worksheet](/teach/behavioral/the-story-bank-worksheet/), the blank tables to copy and a seven-day practice log.
- [Questions about your own role](/teach/behavioral/questions-about-your-own-role/), for "what did you do, exactly".
- [Design a Multi-Agent System for GPU Fleet Incidents](/teach/gpu-ai/design-a-multi-agent-system-for-gpu-fleet-incidents/), a design answer where the last six minutes are the leadership plan.
- [How to approach a system design question](/teach/system-design-in-a-hurry/), the 45-minute plan the eight sentences fit into.
- [How do you use AI in your work](/teach/behavioral/how-do-you-use-ai-in-your-work/), which now comes up in most loops.
