---
title: "Tell Me About a Task Outside Your Responsibilities"
date: 2026-12-05T09:00:00-08:00
difficulty: "Medium: the story is easy, the ending is where people lose marks"
tags: ["Behavioral", "Ownership", "Initiative"]
summary: "A problem sat in the gap between teams and you picked it up. Show whose job it was on paper, what it cost while nobody had it, what you gave up to take it, and who owns it today."
mermaid: true
draft: false
---

## The question

"Tell me about a time you took on a task outside your responsibilities." The interviewer wants one problem that was nobody's job, or somebody else's, and that you chose to carry.

It also comes as:

- "Tell me about something you did that was not in your job description."
- "Describe a problem you fixed that nobody asked you to fix."
- "Tell me about a time you saw a gap between teams and closed it."
- "When did you last say: that is not my job?"

## What it is really asking

Every organisation has gaps between the boxes on the chart. Work falls into them and stays there, because each team can truthfully say its own part is done. The interviewer wants to know what you do when you find one. Do you notice it at all? Do you check who should own it before you grab it? Do you finish it, or do you start it and leave a mess? And did you take it because the customer needed it, or because you wanted a bigger territory?

## Explain it to a ten-year-old

The gate at the playground does not close by itself. Every child walks through, and every child thinks the next one will shut it. One day a little dog runs out. You shut the gate. Then you tie a spring on it so it swings closed on its own, and you tell the park keeper, who now checks the spring every week. You did a job that was not yours, you made it stay done, and you handed it to the person who should have it.

```mermaid
flowchart LR
  g[The gap<br/>whose job on paper] --> c[The cost<br/>while nobody had it]
  c --> w[Why me<br/>and what I gave up]
  w --> t[How I took it<br/>who I told first]
  t --> b[What I built<br/>so it stays done]
  b --> o[Owner today<br/>who carries it now]
```

## The trick

End on the owner. Most candidates tell this story as heroics: I saw it, I stayed late, I fixed it. That tells me you work hard. It does not tell me the problem is solved. A senior answer ends with one sentence that starts "Today it is owned by". Either you kept it and it is on your team's books, or you built something and handed it to the right team. A task you did once, by hand, that went back into the gap the week after is not an ownership story.

## The steps

1. **The gap, 20 seconds.** What the problem was and whose job it was on paper. Usually the honest answer is that every piece had an owner and the whole thing had none.
2. **The cost, 15 seconds.** What the gap did to a customer or to the business while nobody had it.
3. **Why me, 15 seconds.** Why you were placed to take it, and what on your own list you pushed back to make room.
4. **How I took it, 20 seconds.** Who you told before you started. Taking over part of another team's ground without a word is a different story, and a worse one.
5. **What I built, 30 seconds.** The thing that makes the fix last: a system, a measure, a written process.
6. **Owner today, 15 seconds.** Who carries it now, and the result.

Pick a story where the scope was large enough to matter. Tidying a shared wiki page is outside your responsibilities too, but it will not carry a senior interview.

## A worked example

Let me tell you about taking the gate between the data centre and the customer, even though nobody had asked me to own it and it was not on my roadmap.

New GPU hardware came out of the data centre, was brought into our systems, and then sat in a queue to be tested by hand. One group owned provisioning, one owned the parts, one owned the testing and one owned the network. Every group met its own target. A rack still took weeks to reach a customer. Nobody owned the time from start to finish.

I decided the gate needed one owner, and that the owner should be a system. I went to the leader of each group first, and I gave up time on my own roadmap to pay for it.

I designed a scheduler that listens to the compute control plane. When machines land, it provisions them, forms them into a cluster and runs the burn-in tests. It repairs what it can by itself and files the rest for hardware repair.

The code was the smaller half of the work. The larger half was getting each group to accept that a rack is ready when the pipeline says so, even on days when their own target already shows green. The people I worked with across those groups did not report to me. What moved them was one number that everybody could see: rack readiness.

The result: a rack now reaches a customer in under a day, where it used to take weeks, for both GPU vendors. The pipeline is the standing gate today and my team owns it.

Happy to go deeper on the scheduler or on how the groups came round.

## Follow-ups to expect

- **"Why was it not already someone's job?"** Explain the gap without blaming anyone. Each team was measured on its piece, and each piece was fine.
- **"Did you ask before you took it?"** Say who you told and what they said. If someone objected, say what you did with the objection.
- **"What did you drop to do it?"** Name the item and who you told that it would slip.
- **"Why did you not escalate and ask for an owner?"** Give the honest comparison: how long that path would have taken and what the customer would have paid in the meantime.
- **"Who owns it now?"** One sentence. If it is you, say how it is staffed. If it is another team, say how the handover went.
- **"How do you decide when not to pick something up?"** Have a rule. Mine: I take it when a customer is paying for the gap and I can name the owner at the end.

## What I am listening for

- A reason that points at the customer. "It bothered me" is weaker than "racks were waiting".
- That you told the neighbouring owners first. Initiative without a heads-up reads as a land grab.
- A stated cost to your own plan. Taking on extra work is a trade, and I want to hear the other side of it.
- A fix that is a mechanism. If it depends on you remembering, it will fall back into the gap.
- The owner today, named without my asking.

{{< remember >}}
- **Name the gap.** Every piece had an owner. The whole did not.
- **Tell the neighbours first.** One message before you start.
- **Say what you gave up.** Extra work is paid for by something on your own list.
- **Build it so it stays done.** A system or a shared number, not a favour.
- **End on the owner.** "Today it is owned by..."
{{< /remember >}}

**With AI on the table.** A coding assistant makes it cheap to build a tool for a problem that is not yours, in an afternoon. That raises the number of orphaned scripts in every company. Before you build, write down who will run it in a year. If you cannot name them, the assistant has helped you make a second gap.
