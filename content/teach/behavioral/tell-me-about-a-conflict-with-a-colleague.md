---
title: "Tell Me About a Conflict With a Colleague"
date: 2026-11-25T09:00:00-08:00
difficulty: "Medium: the trap is making yourself the hero"
tags: ["Behavioral", "Conflict", "Collaboration"]
summary: "State the other person's view so fairly that they would sign it. Then show how the two of you decided, what of theirs ended up in the result, and what you changed in your own approach."
mermaid: true
draft: false
---

## The question

"Tell me about a conflict with a colleague and how you resolved it." The interviewer wants a real disagreement with a real person, and an ending both of you could live with.

Other wordings:

- "Tell me about a time you and a peer saw a problem very differently."
- "Describe working with someone difficult."
- "Tell me about a time you had to adapt your style to a teammate."
- "Have you ever changed your mind because of a colleague?"

## What it is really asking

Whether people want to work with you again after you disagree with them. The interviewer is checking three things. Can you describe the other side without contempt? Do you settle things with evidence or with rank? And are you able to be moved? A story where you were simply right and the other person came round is a weak answer, even when it is true.

## Explain it to a ten-year-old

You and your friend are building a den. You want it up in the tree. Your friend says no, someone will fall. You could argue all afternoon. Or you could agree a test first: "If the branch holds both of us sitting still, we build up there. If it bends, we build on the ground." You test it. The branch holds, but it wobbles. So you build in the tree, and your friend adds a rope rail. The den is better than either plan, and you are still friends.

```mermaid
flowchart TB
  t[Their view<br/>stated fairly, first] --> m[My view<br/>with its weak point]
  t --> a[Agree the test<br/>and the pass bar]
  m --> a
  a --> d[Run it<br/>both accept the result]
  d --> r[Result<br/>what of theirs is in it]
  r --> l[What I changed<br/>in my own approach]
```

## The trick

Tell their side first, and tell it well. Give their reasons at full strength, as they would give them. Then find the place where they were right and say it before anyone asks. The resolution that scores highest is not a compromise where each side loses half. It is a third design that is better because of the disagreement.

## The steps

1. **Scope, 15 seconds.** Who they were by role, what each of you owned. No names, no adjectives about their character.
2. **Their view, 20 seconds.** Their position and its merit. "That is a legitimate constraint, not resistance."
3. **My view, 15 seconds.** Your position, including its weakness.
4. **How we decided, 30 seconds.** The people decision. What you did to turn two opinions into something you could both check.
5. **Result, 20 seconds.** What shipped, the number, and which part of it is theirs.
6. **What I changed, 20 seconds.** In the design and in how you work with people. End on the people lesson.

Choose a disagreement about something that mattered: a design, a priority, an ownership line. Personality clashes make poor stories. And choose one where the relationship survived. "He owns that part to this day" is the best closing evidence there is.

## A worked example

A senior engineer and I held opposite views on whether a language model belonged in a system that triggers actions on real hardware. We settled it by agreeing the test before we argued the answer.

I owned the design of a triage service: it turns a failed GPU test into a repair action. He led the build.

His view first, because it was a good one. A model can hallucinate. Here a wrong answer sends a technician to a healthy server or pulls good capacity out of service. He had shipped rule-based systems for years, and they were predictable.

My view was that rules only catch what they have seen before. At our scale the long tail of new failure signatures was where the manual hours went. The weakness in my view was exactly his point: a probabilistic answer in front of a physical action.

I could have decided as the designer. I did not, because I needed his judgement on safety. I asked him to write down the failure he feared in one sentence. That turned a position into a requirement: nothing touches hardware without passing a check. Then we agreed a replay on historical failures and the pass bar, before either of us saw a result.

The replay showed we were both partly right. So we built a hybrid, his way first and mine second: rules, then approved recipes, then model suggestions, with a person when confidence is low.

He was right about the failure mode, too. In production the model once proposed a wrong repair on a very long log. His guardrail stopped it before hardware. The mistake behind it was mine, in how I had routed requests to models, and I changed it.

Manual triage fell from thousands of tickets a week to a few hundred. The safety layer is his and he still owns it. "Agree the test before you argue" is how the team settles design disputes now.

## Follow-ups to expect

- **"Did he fully come round?"** On the data, yes. On the principle, we met in the middle, and that middle is what runs.
- **"Were any of his concerns valid?"** Yes, the main one. Then give the production example.
- **"Why not just decide? It was your design."** Winning by role would have cost me the judgement I needed most.
- **"What if the test had gone against you?"** Then we would have shipped rules only. I had agreed to that in advance.
- **"How is the relationship now?"** Say what you still work on together.
- **"What did you change about yourself?"** With a careful colleague I slow down at the start, and the project goes faster.

## What I am listening for

- Their view stated so fairly that I cannot tell from the first minute which side you were on.
- A method for deciding that is not seniority and not volume.
- Something of theirs in the final result, and credit given by role.
- A change in you. Not just in them.
- Tone. Any hint of "he was difficult" and the answer is over.

{{< remember >}}
- **Their side first, at full strength.** As they would say it.
- **Agree the test before you argue.** Turn opinions into something you can check.
- **Say where they were right.** Before you are asked.
- **Name what of theirs shipped.** And who owns it now.
- **End on what you changed.** In yourself, not in them.
{{< /remember >}}

**With AI on the table.** Give an assistant your conflict story and ask it to argue the other person's side as strongly as it can. If its version is stronger than the one in your story, your story is not yet fair. That is the best rehearsal for the follow-up "were they right about anything?".
