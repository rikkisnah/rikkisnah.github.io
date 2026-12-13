---
title: "Tell Me About Your Most Impactful Project"
date: 2026-12-08T09:00:00-08:00
difficulty: "Medium: everyone has the project, few can state their own part"
tags: ["Behavioral", "Impact", "Contribution"]
summary: "Two questions in one: what the project changed for its user, and what you personally did. Answer them separately. Give one contribution line in the first person, then say what others did, and the split makes both halves believable."
mermaid: true
draft: false
---

## The question

"Tell me about your most impactful project, and your specific contribution to it." The interviewer wants one project, what it changed, and the part of it that would not exist without you.

It also comes as:

- "What are you most proud of in your career?"
- "Walk me through the biggest thing you have built."
- "What was your role on that project, exactly?"
- "If I asked your team what you did on it, what would they say?"

## What it is really asking

There are two questions here and most people answer one. The first is about judgement: out of everything you have done, what do you think mattered, and to whom? The second is about scope: inside a project that many people built, which decisions and which work were yours? Big projects are easy to stand next to. The interviewer is trying to separate the person who shaped the project from the person who was present for it.

## Explain it to a ten-year-old

Your class put on a play and the whole school came. When your aunt asks about it, there are two things to tell her. First, the play: it was about a dragon, and the little ones laughed so much the head teacher asked for it again. Second, your part: "I wrote the second scene and painted the castle. My friend made the costumes and our teacher did the lights." Now your aunt knows the play was good, and she knows exactly what you did.

```mermaid
flowchart LR
  u[The user<br/>who it was for] --> b[Before<br/>what they had]
  b --> m[My contribution<br/>design, decisions, code]
  m --> o[What others did<br/>named by role]
  o --> r[Result<br/>before and after]
  r --> d[Differently<br/>what I would change]
```

## The trick

Say the sentence "My specific contribution was" out loud, and follow it with things only you did: the design, two or three decisions, the part you wrote. Then say "What I did not do alone" and give the rest to the people who did it. The second sentence is what makes the first one believable. A candidate who claims the whole project sounds like they are standing next to it. A candidate who draws the line sounds like they were inside it.

## The steps

1. **The project and its user, 15 seconds.** One sentence on what it is and who is better off because of it.
2. **Before, 15 seconds.** What that user had before, with a number.
3. **My contribution, 45 seconds.** What you designed, the decisions that defined it, what you built with your own hands.
4. **What others did, 15 seconds.** By role. How many, what they built, whether they reported to you.
5. **Result, 15 seconds.** The same number as in "before", after.
6. **What I would do differently, 15 seconds.** One thing, owned.

Measure impact by the user. A project that was large, hard and expensive is not impactful for those reasons. Choose the one where you can say who was better off and by how much.

## A worked example

The most impactful thing I have built is burn-in at scale: the pipeline that tests every GPU rack on the fleet I work on before a customer gets it.

The user is a customer about to run a training job on a rack. A few years ago that rack was tested by hand after it arrived, and it took weeks. Demand for GPUs was climbing fast and the manual process could not follow it.

My specific contribution. I designed the scheduler. It listens to the compute control plane, provisions machines as they land, forms them into a cluster and runs the burn-in tests on a single server or a whole rack. It repairs software faults by itself and files hardware faults for repair. I made two architectural calls that defined it. The first was to build and run it in a lab before production, because the tests were new and had to be safe. The second was to split the test suite from the core, so tests could change for each GPU vendor without a redeploy. I also wrote the first version of the core.

What I did not do alone. A group of developers built the test modules and the integration with the control plane. Operations engineers and reliability engineers ran it. None of them reported to me. My job was the design, the date, and keeping several organisations pointed at one number: rack readiness.

The result: rack test time went from weeks to under a day, for both vendors. The customer gets a rack that has been proven under load. Before, they got one that had been powered on.

What I would do differently: I borrowed against the design to hit the date. I wrote my own message queue, kept state in an object store and wrote the core in shell. We are paying that back now.

## Follow-ups to expect

- **"What exactly did you write?"** Name the component. If it was the first version and others have since rewritten it, say that.
- **"Which decision was yours alone?"** Pick one and give the alternative you turned down.
- **"What would have happened without you?"** Answer honestly. Often the project would have happened later or with a different shape. Say which.
- **"Why is this the most impactful one?"** Go back to the user and the number. Size of team and budget are not reasons.
- **"Who else deserves credit?"** Have a real answer ready, by role, with what they did.
- **"What is the state of it today?"** Say who owns it and what is being fixed.

I go through the harder versions of these, the ones that test whether your account stays the same under pressure, in [what did you build yourself?](/teach/behavioral/questions-about-your-own-role/).

## What I am listening for

- A user in the first two sentences. Impact has to land on someone.
- A clear line between "I" and "we". I should be able to repeat your contribution back in one sentence.
- Decisions as well as tasks. "I chose to split the tests from the core" tells me more than "I worked on the scheduler".
- Credit given without being asked.
- The same number before and after, in the same unit.
- One thing you would change. A project with no regrets was not looked at closely.

{{< remember >}}
- **Two questions.** What the project changed, and what you did.
- **Start with the user.** Who was better off, and by how much.
- **"My specific contribution was..."** Design, decisions, what you wrote.
- **"What I did not do alone..."** Others, by role. It makes your part believable.
- **One regret, owned.** And what is being done about it.
{{< /remember >}}

**With AI on the table.** When an assistant wrote much of the code, the contribution question gets sharper, and I do ask it. The honest answer is still a good one: "I wrote the specification and the tests, the agent wrote the first draft, and I reviewed and changed these parts." What you decided is your contribution. Typing never was.
