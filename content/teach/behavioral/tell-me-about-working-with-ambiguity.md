---
title: "Tell Me About Working With Ambiguity"
date: 2026-12-02T09:00:00-08:00
difficulty: "Hard: you must show structure where there was none"
tags: ["Behavioral", "Ambiguity", "Technical Leadership"]
summary: "No spec, moving requirements, a fixed date. Show how you split what was stable from what would change, took a small safe first step, let data become the spec, and wrote down the shortcuts as debt."
mermaid: true
draft: false
---

## The question

"Tell me about a time you had to work with a lot of ambiguity." The interviewer wants a project where nobody could tell you what "done" looked like, and you moved anyway.

Other wordings:

- "Tell me about a time the requirements were unclear or kept changing."
- "Describe a project where you had to define the problem yourself."
- "Tell me about a hard decision where you could not meet every constraint."
- "How do you start when nobody can tell you what to build?"

## What it is really asking

At junior levels someone hands you a clear task. At senior levels they hand you a sentence, such as "make this faster" or "automate this", and walk away. The interviewer wants to see that you do not freeze and do not demand a full specification first. They also want to see you do not charge off and build the wrong thing. The signal is structure: how you turn a fog into a few fixed points, and how you make decisions you can reverse.

## Explain it to a ten-year-old

You are asked to pack for a trip, but nobody will say whether you are going to the beach or the mountains. You could wait, and miss the bus. Or you could pack the things you will need either way: toothbrush, socks, a jumper. Leave the top of the bag open for the things that depend on the answer. And keep your swimsuit and your boots by the door. When you finally hear "mountains", you add the boots in ten seconds. You were ready because you sorted the sure things from the unsure things.

```mermaid
flowchart TB
  g[One clear goal<br/>everything else unknown] --> s[Stable part<br/>build it as the core]
  g --> m[Moving part<br/>keep it separate and easy to change]
  s --> l[Small safe first step<br/>a lab, not production]
  m --> l
  l --> d[Data becomes the spec]
  d --> x[Shortcuts written down<br/>as debt with an owner]
```

## The trick

Separate what is stable from what will move. In almost every vague project a small part is certain: the trigger, the outcome, the shape of the flow. Build that as the core. Put everything uncertain behind a boundary where it can change without touching the core. That one decision absorbs most of the churn that follows. Then take a first step small enough that being wrong is cheap.

## The steps

1. **The one clear thing, 15 seconds.** The goal and the deadline. Then list what was not known.
2. **Stable against moving, 30 seconds.** How you split them, and the design decision that came from it.
3. **The safe first step, 20 seconds.** Where you tried it first, and why there.
4. **Data as the spec, 20 seconds.** How results replaced arguments about requirements.
5. **What I gave up, 20 seconds.** The shortcuts you took on purpose, and how you made them visible.
6. **Result and the bill, 15 seconds.** The number, and what the shortcuts cost later.

Be honest about the last step. A story about ambiguity where every guess was right is not believable. The mature version says: these were loans, I wrote them down, and here is how we are paying them back.

## A worked example

Let me tell you about building a GPU rack test pipeline against a fixed date, with no spec, new tests and two hardware vendors.

Demand for GPUs was growing faster than we could test hardware. Every rack was tested by hand after it arrived, and a rack took weeks. I was given one clear requirement: end manual testing within about a quarter, in every region. Almost nothing else was fixed. The tests themselves were new. The two vendors had different tooling. Nobody could tell me what a passing rack looked like for the next generation, because nobody had tested one yet.

First, I separated what was stable from what would move. Stable: a machine lands, it gets tested, it passes or it goes to repair. Moving: which tests, which thresholds, which vendor quirks. So I built the stable part as a scheduler core, and the moving part as a separate test suite that could change without a redeploy.

Second, I built and ran it in a lab before production, so that a changing test could not hurt a real rack while we were learning.

Third, I let data pick the thresholds. We stopped arguing in meetings. We ran the suite, looked at what failed and why, and tuned. When the spec was unclear, the lab results became the spec.

I could not hold the date, the scope and the design quality together. I kept the date and the scope and borrowed against the design. I wrote my own simple message queue, kept state in an object store, and wrote the core in shell. Each was wrong for the long run and right for that quarter. I wrote them down as debt with an owner, so they were decisions and not accidents.

We hit the date. Rack test time went from weeks to under a day, for both vendors. Then the loans came due as scaling problems, and we are now replacing those pieces with standard ones while the pipeline keeps running.

## Follow-ups to expect

- **"How did you decide what was stable?"** I asked what would still be true for the next hardware generation. Only that went in the core.
- **"What did you get wrong?"** Give a real one. For example: a first wide rollout with no canary, and timeouts reported as failures.
- **"Why not ask for more time to design it properly?"** Every week of delay was racks not reaching customers. Waiting cost more than the debt.
- **"How did you keep several teams aligned without a spec?"** One number everyone could see: how long a rack takes to be ready.
- **"How did you make the shortcuts visible?"** A written list, each item with an owner, shown to stakeholders as loans.
- **"When do you stop and ask for clarity?"** When a decision is expensive to reverse. Cheap ones I make and report.

## What I am listening for

- That you moved. A first step in days, not a requirements document in months.
- A clear split between the fixed and the uncertain, and a design that reflects it.
- Decisions sized to be reversible, and a safe place to be wrong.
- Honesty about shortcuts, and that they were written down at the time.
- That the structure outlived the project and absorbed later change.

{{< remember >}}
- **Find the one clear thing.** Then list what is unknown.
- **Stable in the core, moving behind a boundary.** Change one without the other.
- **First step small and safe.** A lab before production.
- **Let data be the spec.** Run it, look, tune.
- **Shortcuts are loans.** Write them down with an owner.
{{< /remember >}}

**With AI on the table.** A vague goal is exactly what an assistant handles worst and a person handles best. It will build something plausible for whatever you type. Splitting the stable from the moving, and deciding what is cheap to get wrong, has to happen before the first prompt. I ask candidates what they wrote down before they asked the tool to write anything.
