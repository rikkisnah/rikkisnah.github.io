---
title: "The Design Document Review Round"
date: 2026-10-18T09:00:00-07:00
difficulty: "Medium-hard. You do not design anything. You read someone else's design and say what will break, in order"
tags: ["Systems", "Design Review", "Capacity", "Retries", "Overload", "Communication"]
summary: "Some design rounds hand you a one-page document written by a pretend teammate and ask what you would change. This is how to spend the 45 minutes: read and scope, walk the request path once without judging, find one flaw per hop, rank them by how far the damage spreads, redo the capacity sum, and close with what blocks launch."
mermaid: true
draft: false
---

## The question

"Here is a design document a teammate wrote. Review it. What are its weaknesses, what would you change, and what would you ask the author?"

You get a page or two. Sometimes it is on a shared screen and you type comments. Sometimes there is a blank whiteboard beside it. Sometimes it is read to you and the whole round is talk. In every format the interviewer then adds a follow-up or two: "what does it really achieve at peak?", or "one customer sends most of the traffic, now what?".

This format is common at senior and staff level because it is the real job. You will review far more designs than you write.

## Explain it to a ten-year-old

A friend shows you the plan for a tree house. You could say "nice" or you could say "the ladder is ugly". Neither helps. A good friend first reads what the tree house is for. Then they pretend to be a child climbing in: up the ladder, through the door, across the floor, out by the rope. At each step they ask "what holds this up, and what if it snaps?". Then they do not read out thirty complaints. They say: "Three things will hurt someone, fix those before anyone climbs. Four things can wait. And how many children did you plan for?"

```mermaid
flowchart LR
  read[Read and scope<br/>goals, non-goals, what is missing] --> walk[Walk the path once<br/>no judging yet]
  walk --> flaws[One flaw per hop<br/>name the mechanism]
  flaws --> rank[Rank by blast radius<br/>what blocks launch]
  rank --> nums[Redo the numbers<br/>theory against reality]
  nums --> close[Close in 90 seconds<br/>top three and two questions]
  style rank fill:#fed7aa,stroke:#ea580c
```

## The trick

Two things separate a strong review from a list of complaints.

First, name the flaw at the level of the mechanism. "The queue could be a problem" is nothing. "The queue has no bound, so above peak it grows until every request times out, and then the retries arrive" is a finding. Say what the part stores, what its limit is, and what happens when it dies.

Second, rank. Order the findings by blast radius: how many users are hurt, and for how long, when this goes wrong. Then say which ones block launch and which one you would fix first. An unranked list of twelve true things reads as someone who cannot tell a crack in the paint from a crack in the beam.

## The steps

1. **Minutes 0 to 5: read and scope.** Read the goals and non-goals aloud. Say what the document optimises and what it is silent about. If the format hides constraints in the text, restate them, or you will be marked as not having read it. A goal with no number ("fast", "low latency", "highly available") is finding number one, because nothing else can be judged without it. Propose a working figure and move on.

2. **Minutes 5 to 13: walk the path once.** Follow one request from the client to the last component and back. At each hop say three things: what it stores, what it sends on, and what happens if it dies right now. Do not criticise yet. This step is where you find the flaws, and it shows the interviewer you understood the design before attacking it.

3. **Minutes 13 to 30: one flaw per hop, then rank.** Go back along the path. Use the ten areas below as a checklist so you do not spend twenty minutes on your favourite topic. For each finding give the flaw, why it hurts, the fix, and whether it blocks launch.

4. **Minutes 30 to 38: the numbers.** Every design document has a capacity section, and it nearly always computes the theoretical maximum: every worker busy all the time, no failures, no retries, peak equal to average. Redo it with honest factors and say the gap as a number.

5. **Minutes 38 to 43: the follow-up.** The interviewer changes one fact. Answer from the path you already walked.

6. **Minutes 43 to 45: close.** Ninety seconds. The three things that block launch, the one you would fix first, what you would add to the document, and two questions for the author.

**The ten areas.** A strong review has a mechanism-level finding in most of them.

| Area | The thing to look for |
|---|---|
| Goals | A target with no number, and "open questions: none" |
| API contract | No request id, no deadline, unclear errors |
| Load balancing | What the balancer counts: connections, or work waiting |
| Queues | No bound, no rule for when to stop waiting, no owner for work in flight |
| Caches | What the key is, the real hit rate, data crossing between customers |
| Retries | Duplicate work, retry storms, no backoff, no retry budget |
| Overload | Nothing sheds load, or no order for who is shed first |
| Failure | What happens to in-flight work, and health checks that only prove a port is open |
| Capacity | Sized at the theoretical maximum with no spare |
| Rollout and visibility | Everything replaced at once, no rollback, dashboards of averages |

## A worked example

Here is a short document I made up for practice. Read it for two minutes before reading on.

> **Webhook Delivery v1.** Status: ready for review.
>
> **Goal.** Deliver event notifications to customer URLs quickly. Peak 5,000 events a second.
>
> **Design.** API servers accept an event and place it on an in-memory queue on that server. Fifty delivery workers take events from the queues and POST each one to the customer's URL, waiting up to 30 seconds for a reply.
>
> **Retries.** If a delivery fails, the worker retries at once, up to ten times.
>
> **Capacity.** A delivery takes 10 ms, so a worker delivers 100 a second. 5,000 ÷ 100 = 50 workers.
>
> **Health.** The load balancer checks that each server accepts a TCP connection.
>
> **Deployment.** All servers are replaced in one step.
>
> **Monitoring.** Average delivery time. **Open questions.** None.

**Walk the path.** Producer, API server, in-memory queue, worker, customer URL. The queue stores events in memory only. The worker holds one event for up to 30 seconds. The customer's server is the one hop we do not control.

**The findings, ranked.**

| Rank | Flaw | Why it hurts | Fix | Blocks launch |
|---|---|---|---|---|
| 1 | One shared worker pool, 30 second wait, no isolation per customer | One customer's hung server ties up every worker and stops delivery for everyone | Short timeout, a limit on concurrent deliveries per customer, a circuit breaker per destination | Yes |
| 2 | Queue lives in memory | A restart or the one-step deployment loses every queued event with no trace | A durable log or queue, acknowledged only after delivery | Yes |
| 3 | Retry at once, ten times | Ten fast retries hit a struggling customer exactly when it is weakest | Exponential backoff with jitter over hours, then a dead-letter store the customer can replay | Yes |
| 4 | No event id | A delivery that timed out may have been processed, and the retry is a duplicate the customer cannot detect | A unique id on every event, stated at-least-once delivery | Yes |
| 5 | Capacity of exactly 50 | Assumes 10 ms always, every worker always busy, no retries | Size on measured tail latency with spare, see below | Yes |
| 6 | "Quickly", and no open questions | Nothing to judge against | A target such as 99% delivered within five seconds for healthy destinations | First finding |
| 7 | TCP health check, average latency | A server with a stuck worker pool still accepts connections, and an average hides the tail | Check real delivery, watch queue age and the 99th percentile per customer | No |
| 8 | Replace everything in one step | No rollback, and with finding 2 it drops data | Rolling deploy that drains queues first | Yes |

**The numbers.** The document's sum is right in theory: 5,000 ÷ 100 = 50. Now suppose 1% of events go to a customer whose server hangs. That is 50 events a second, each holding a worker for the full 30 seconds. In steady state that needs 50 × 30 = 1,500 workers just to wait. The fleet has 50. So the whole pool is stuck about one second after that customer goes down. With a two second timeout and a cap of, say, five workers per destination, the same failure costs five workers and nobody else notices. Sizing for the healthy case, I would also not run at 100% busy: at 70% the fleet needs about 72 workers, plus a few spare.

**The close.** "Three things block launch. One slow customer can stop delivery for all, so I would add a short timeout and a per-customer limit first. The queue is in memory, so a deploy loses events. And retries are immediate with no event id, which makes failures worse and duplicates invisible. The capacity figure of 50 is the zero-slack number: one hung customer needs 1,500. Two questions for the author: what delivery time are we promising, and what share of customer endpoints did you assume are slow or down at any moment?"

## In GPU infrastructure

Most of my week is this round. Somebody proposes a new health check, a firmware rollout plan or a change to the repair workflow, and the review decides whether it is safe to point at a few thousand machines. The same habits apply. I walk one host through the proposed flow before I comment. I ask what the unit of load is, which on a GPU fleet is rarely requests and usually GPU-seconds, racks in drain, or tokens. I redo the capacity sum with a failure in it, because a plan that works only when every rack is healthy does not work. And I look for the timeout that is shorter than a healthy run, because I have been bitten by it. Ranking matters most of all. An author who receives thirty comments fixes the easy ten.

## What I am listening for

- Whether you walk the path before you criticise. Jumping straight to flaws usually means you miss how two of them combine.
- Whether findings are mechanisms with consequences. "High level, not deep enough" is the most common reason this round is failed.
- Whether you rank, and commit to what blocks launch.
- Whether you redo the arithmetic and state the gap as a number.
- Whether you restate the constraints the document gave you.
- Whether you ask the author questions. A review with no questions assumes the author is a fool.
- Whether you are kind. "This will lose events on deploy, here is the fix" is direct and respectful. Sneering is neither.

{{< remember >}}
- **Read, walk, then judge.** One pass along the request path with no criticism.
- **One flaw per hop, named as a mechanism.** What it stores, its limit, what happens when it dies.
- **Rank by blast radius.** Say what blocks launch and what you fix first.
- **Redo the capacity sum.** The document's number is nearly always the zero-slack one.
- **Close in ninety seconds** with the top three and two questions for the author.
{{< /remember >}}

**With AI on the table.** An assistant will produce twenty review comments on any document in seconds, most of them true. That makes the list worthless and the ranking valuable. So I hand you the twenty and ask which three you would send to the author, and which one you would be willing to hold the launch for.

## Go deeper

- [Little's law](https://en.wikipedia.org/wiki/Little%27s_law), the one formula that turns "bound the queue" into a number: items waiting equals arrival rate times time in the system.
- [Exponential backoff](https://en.wikipedia.org/wiki/Exponential_backoff), the fix for the retry finding.
- [How to approach a system design question](/teach/system-design-in-a-hurry/), the plan the author of any document should have followed.
- [Design a Message Queue](/teach/systems/design-a-message-queue/) and [Design a Rate Limiter](/teach/systems/design-a-rate-limiter/), where the example's fixes are built properly.
