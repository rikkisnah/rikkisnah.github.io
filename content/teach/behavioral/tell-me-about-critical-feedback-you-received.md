---
title: "Tell Me About Critical Feedback You Received"
date: 2026-12-09T09:00:00-08:00
difficulty: "Medium: the feedback has to sting a little or it does not count"
tags: ["Behavioral", "Feedback", "Self-Awareness"]
summary: "Quote the feedback in the words it was given, say what was right about it, and show what you changed. The strongest move in the middle is one question: what evidence would change your mind?"
mermaid: true
draft: false
---

## The question

"Tell me about critical feedback you received and acted on." The interviewer wants something a person told you that was hard to hear, and what was different afterwards.

It also comes as:

- "What is the toughest feedback you have had?"
- "Tell me about a time someone told you that you were wrong."
- "Describe a time your stakeholders did not trust your work."
- "What would your manager say you need to work on?"

## What it is really asking

Whether you can be told. Senior people get less feedback every year, because fewer people are willing to give it, so what you do with the little you get matters a great deal. The interviewer is watching the gap between hearing it and acting on it. Did you defend yourself first? Did you look for the part that was true? Did anything change that another person could see? And would the person who gave the feedback say you listened?

## Explain it to a ten-year-old

Your swimming teacher watches you cross the pool and says, "Your kick is all splash and no push." It stings, because you thought you were fast. You could say the water was choppy. You ask a question instead: "What would a good kick look like?" She shows you: straight legs, small kicks, feet under the water. You practise all week. Next lesson you ask her to watch again, and this time she nods.

```mermaid
flowchart LR
  q[The feedback<br/>in their words] --> i[First instinct<br/>to defend]
  i --> t[What was true<br/>said plainly]
  t --> a[Ask<br/>what would change your mind]
  a --> c[Change<br/>what I did differently]
  c --> b[Back to them<br/>show it and check]
```

## The trick

Quote the feedback as it was said, sharp edges included. Then, where your instinct was to defend, tell me you asked a question: "What evidence would change your mind?" That question turns a complaint into a test you can pass. It also proves you listened, because you cannot ask it while you are arguing. The rest of the answer is you building what they asked for and bringing it back to them.

## The steps

1. **The feedback, 15 seconds.** Who gave it, by role, and the words they used.
2. **My first instinct, 10 seconds.** Be honest. Most people want to defend. Saying so is believable.
3. **What was true, 15 seconds.** The part they were right about, without a "but" after it.
4. **The question, 15 seconds.** What you asked them, and what they said they needed to see.
5. **The change, 40 seconds.** Two or three things you did differently. At least one should be about how you work, beyond the single case.
6. **Back to them, 20 seconds.** What the same person does or says now.

Choose feedback about something that mattered. "I was told my slides had too much text" is safe and tells me nothing. Feedback from the people who depend on your work is the strongest kind.

## A worked example

The hardest feedback I received on the triage service came from my own stakeholders: "We will not trust a model near our hardware, and your early numbers prove us right."

The service reads the logs of a failed GPU test and proposes a repair. The people saying this were the ones whose hardware it would act on.

They were right about the numbers. Early on the model invented repair steps, returned empty answers that looked like success, and lost the thread on long logs. I had chosen the cheapest model to save money. My first instinct was to defend the architecture. I did not do that. I asked them what evidence would change their mind.

Three things came out of that conversation.

First, the guardrail they asked for. No hardware action happens without a confirmed recipe, and anything below a confidence threshold goes to a person.

Second, I said plainly that the model choice was my mistake. I moved to a more capable model and proved it on a replay of the same tickets.

Third, I changed how I reported progress. Coverage came first, with telemetry every week, and a stated promise that precision would follow once coverage passed a level we had agreed. I stopped promising ticket reductions I could not yet show.

The result: the same stakeholders who said no became the people who confirm recipes. Their confirmation is what promotes a recipe into the permanent catalogue. Manual triage went from thousands of tickets a week to a few hundred.

What I took from it: when someone tells me they do not trust the system, I ask what test would earn their trust, and I build that test before the next conversation.

## Follow-ups to expect

- **"How did it feel to hear that?"** Say it honestly and briefly. "Defensive for about a day" is a fine answer.
- **"Was all of it fair?"** If part was not, say so calmly and say you acted on the fair part anyway.
- **"Did you go back to them?"** You should have. Say what you showed them and what they said.
- **"How do you ask for feedback now?"** Have a habit you can describe: a question you ask at the end of reviews, or a regular check with the people downstream of your work.
- **"Tell me about feedback on you, not on your system."** Have a second story about your own behaviour: how you run meetings, how you write, how you react to being challenged.
- **"What feedback did you decide not to act on?"** A real example, with your reason. Acting on everything is not judgement.

For the same story told as a failure, with the weight on the model choice, see [tell me about a time you failed](/teach/behavioral/tell-me-about-a-time-you-failed/).

## What I am listening for

- The feedback quoted, not softened. If it sounds like praise, I will ask for another.
- No "but" after "they were right".
- A question asked before a defence made.
- A change someone else could observe. "I became more open" is not observable.
- The loop closed with the person who gave it.

{{< remember >}}
- **Quote it.** Their words, with the sting left in.
- **Find what was true.** Say it without a "but".
- **Ask: what would change your mind?** It turns a complaint into a test.
- **Build the test before the next conversation.** Then bring it back to them.
- **Report what you can show.** Stop promising numbers you do not yet have.
{{< /remember >}}

**With AI on the table.** An assistant will give you critical feedback on a design or a document at any hour, and it never gets tired of you. Use it for that. But notice how easy that feedback is to take, because nobody is watching you take it. The question in the interview is about the other kind: a person who depends on you, saying it to your face. Practise that kind with people.
