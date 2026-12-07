---
title: "Tell Me About a Hard Problem You Debugged"
date: 2026-11-23T09:00:00-08:00
difficulty: "Medium: the story is easy, the method is the test"
tags: ["Behavioral", "Debugging", "Technical Depth"]
summary: "A debugging story is a detective story. Symptom, the first clue, the wrong suspect, the real cause, the fix, and what you changed so it cannot happen again. The method matters more than the bug."
mermaid: true
draft: false
---

## The question

"Tell me about the hardest technical problem you have debugged." The interviewer wants one specific bug, told from symptom to prevention.

You will also hear:

- "Describe a production issue you investigated in depth."
- "Tell me about a bug that was not what it first appeared to be."
- "Walk me through a time you had to dig several layers down."
- "Tell me about a setback in the middle of a project."

## What it is really asking

Three things. First, do you have a method, or do you poke at things until they work? Second, how deep do you personally go? I want to hear that you read the logs yourself. Third, do you stop at the fix, or do you change the system so the whole class of bug goes away? Seniority shows in the third part.

## Explain it to a ten-year-old

Your torch stops working. Everyone says the bulb is broken. But you try the bulb in another torch and it lights up. So it is not the bulb. You look closer and find a battery in backwards. You turn it round, and then you draw a little plus sign inside the torch so nobody puts it in wrong again. That is a debugging story: what everybody thought, the test that proved them wrong, the real cause, the fix, and the plus sign.

```mermaid
flowchart TB
  s[Symptom<br/>what people saw] --> w[Obvious suspect<br/>what everyone assumed]
  w --> c[The clue<br/>evidence that did not fit]
  c --> m[Mitigate<br/>stop the harm first]
  m --> r[Root cause<br/>the real reason]
  r --> f[Fix]
  f --> p[Prevention<br/>the class of bug is gone]
```

## The trick

Tell it around the one clue that changed your mind. Every good debugging story has a moment where the evidence stopped fitting the obvious explanation. Name that moment. "The failures all landed at the same minute" is worth more than five minutes of chronology. And keep three things separate when you speak: the mitigation, the root cause, and the durable fix.

## The steps

Two minutes, built like this.

1. **Symptom and stakes, 20 seconds.** What people saw, and what it cost while it was happening.
2. **The obvious suspect, 10 seconds.** What everyone believed. This sets up the turn.
3. **The clue, 30 seconds.** The comparison you made and what did not fit. Bad against good, before against after, one host against its neighbour.
4. **Mitigation, 10 seconds.** What you did to stop the harm before you understood the cause.
5. **Root cause and fix, 30 seconds.** One sentence of mechanism a non-expert could follow. Then the change.
6. **Prevention and lesson, 20 seconds.** What is different in the system now, and the one-line rule you took away.

Pick a bug where the cause was surprising and the fix was yours. A bug you only watched someone else solve is the wrong story.

## A worked example

Let me tell you about a time healthy GPUs were failing our tests, and the bug turned out to be in our own test wrapper, not the hardware.

I lead a burn-in pipeline that tests GPU servers before customers get them. A run of hosts started failing one long diagnostic. A failure sends a server to repair, so every false one cost technician time and kept good capacity away from customers.

The obvious suspect was hardware. Failed diagnostic, bad GPU. But the quick hardware checks on those hosts were clean, and that bothered me.

So I compared failing runs with passing runs on the same hosts and read the logs for when each failure happened. They all died at almost the same point, about half an hour in. A healthy run of that diagnostic takes about two hours. Hardware does not fail on a schedule. A timer does.

First I stopped the harm: I re-ran the affected hosts and held them back from the repair queue. Then I found the timer. Two tools shared one diagnostic interface, so we had added a coordination lease to stop them colliding. The lease came with a short inner timeout, far shorter than a normal run. It was killing healthy runs and reporting them as failures.

I kept the lease and removed the inner timer. I set one outer time budget comfortably above a normal run, made the lease last slightly longer than the budget, and made the cleanup step release the lease only if it still owned it.

The lasting change was bigger than the fix. The pipeline now treats "slow", "failed" and "missing" as three different results with different handling. My rule from it: a wrapper can lie about the thing it checks.

## Follow-ups to expect

- **"How did you know it was not the hardware?"** The same hosts passed on a re-run, and the failures clustered at one time. Hardware faults do not do that.
- **"Why did the lease need to outlast the budget?"** So the test always finishes or times out before the lock expires, and two tools never overlap.
- **"Why check ownership on cleanup?"** So a late cleanup from an old run cannot release a lease that a new run now holds.
- **"Who introduced the bug?"** We did, with a reasonable change. I talk about the missing test, not the person.
- **"How long did it go unnoticed?"** Be honest, then say what telemetry now catches it early.
- **"What would you do differently?"** I would have separated timeouts from failures in the reporting on day one.

## What I am listening for

- A comparison. Good debuggers find a working case and a broken case and ask what differs.
- The clue. One piece of evidence that turned the investigation, said plainly.
- Mitigation before root cause. You stopped the bleeding first.
- Blameless language. "Our wrapper" and "our change", not a name.
- A change to the system, not just to the line of code.

{{< remember >}}
- **Symptom, suspect, clue, cause, fix, prevention.** In that order.
- **Name the clue.** The moment the evidence stopped fitting.
- **Mitigate first.** Then find the cause, then make the durable fix.
- **Slow, failed and missing are different.** Treat them differently.
- **End on the class of bug.** What can no longer happen.
{{< /remember >}}

**With AI on the table.** An assistant can read ten thousand log lines faster than you and will happily point at the timestamp cluster. It will also confidently blame the hardware if the log says "FAILED". The skill I am still testing is yours: deciding which comparison to run, and not believing a label just because a tool printed it.
