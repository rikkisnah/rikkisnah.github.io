---
title: "Design a Multi-Agent System for GPU Capacity Requests"
date: 2026-12-18T07:00:00-08:00
difficulty: "Hard. The trap is to let an agent promise GPUs. A promise is a count, and a count belongs to one ledger in plain code"
tags: ["GPU", "AI Agents", "Multi-Agent", "Capacity", "Quota", "Reservations", "Tech Lead"]
summary: "Customers ask for more GPUs every day, a small team answers by hand, and the same GPUs have been promised twice. Design agents that handle the requests. Agents read the request, collect the evidence, find another offer and write the reply. One rule carries the design: the model recommends, policy code decides, and only the ledger promises a GPU."
mermaid: true
draft: false
---

## The question

Your team runs a large fleet of GPU machines for cloud customers. GPUs are scarce. Every day customers ask for more: a higher quota, or a reservation of GPUs for a future date. Today a small capacity team reads each request, looks at the customer's usage, the free capacity and the delivery plan for new machines, and answers yes, no or a smaller number. It takes days. Popular GPUs have been promised twice, and some customers hold GPUs that they do not use. Design a multi-agent system that handles these requests. You are the tech lead and you start from nothing. How do you scope it, what are the components and interfaces, and how do you split the work across your team?

The sentence to underline is "promised twice". Two people wrote two promises in two places. No agent fixes that. One ledger does.

The second thing to notice is that the answer is often not yes or no. It is "no, but 300 in the next zone from 1 February". That second half is where a model earns its place.

## Explain it to a ten-year-old

A school office lends 30 tablets. Children ask for them every day. There is one book on the desk. Every loan is written in the book, and the book never lends more than 30. If two children ask for the last tablet at the same moment, the one written first gets it.

Now give the office some helpers. One reads the child's note and works out what is really being asked. One checks whether the child gave back the last tablet. One checks how many tablets come back tomorrow. One writes a kind answer: "not today, but you can have one on Thursday". The helpers may advise. None of them may write in the book. A fixed rule on the wall decides, the book promises, and for a whole class asking for 25 tablets the head teacher decides.

```mermaid
flowchart TB
  req[A request arrives] --> intake[Intake agent<br/>form and text to a structured request]
  intake --> size{Small, medium<br/>or large?}
  size -- small --> pol
  size -- medium or large --> lead[Lead agent<br/>recommends]
  lead --> an[Analyst agents, read-only<br/>usage, supply, account]
  an --> gw[Tool gateway<br/>the only path to other systems]
  an --> fs[(Fact sheet<br/>facts with evidence)]
  fs --> pol{Policy engine<br/>plain code}
  pol -- approve --> led[Capacity ledger<br/>plain code: hold, then commit]
  pol -- needs a person --> hum[Capacity team decides<br/>and uses the same ledger]
  hum --> led
  pol -- not a plain yes --> off[Offer agent<br/>another zone, type or date]
  led -- no capacity --> off
  off --> led
  led --> ans[Answer with a reason]
  style pol fill:#fed7aa,stroke:#ea580c
  style led fill:#fed7aa,stroke:#ea580c
  style gw fill:#fed7aa,stroke:#ea580c
  style hum fill:#e5e7eb,stroke:#374151
```

## The trick

**The model may recommend. Policy code decides. Only the ledger may promise a GPU, and it never promises the same GPU twice.**

A recommendation can be wrong and be corrected. A decision must be the same for two customers with the same facts, so it is a written rule with a version. A promise is a count, and a count must be exact, so it is one conditional write in one database.

## The steps

I give this 45 minutes. Say the plan aloud in twenty seconds, and do not type it: "I will ask a few questions, agree the requirements, write the main interfaces and the numbers, draw the high-level design, go deep on two parts, and then say how I would run the team. Is that fine?" Every number below is made up for the example. In the room, use the ones the interviewer gives you, or propose your own and ask if they are right.

1. **Ask, then scope (minutes 0 to 5).**

   | Ask | Example answer | Why it matters |
   |---|---|---|
   | How big is the fleet? | 500,000 GPUs, 25 regions, 75 zones, 8 GPU types | Capacity is counted per zone and GPU type |
   | How many requests, what sizes? | 2,000 a day. 90% are 8 GPUs or fewer, 1% are more than 1,000 | Most requests are easy. The few large ones need a person |
   | Who decides today, and how fast? | A team of 10. One day to two weeks | The success measure |
   | What went wrong before? | 2,000 GPUs promised to two customers, in two spreadsheets | It tells you what the system must make impossible |
   | Where does free capacity come from? | Inventory, and a delivery plan that is late one time in four | A promise for a future date is not certain |
   | Can a promise be taken back? | A quota yes, with notice. A paid reservation no | It sets how careful each kind of answer must be |
   | How much may it do alone? | You propose | The autonomy level sets the safety design |
   | Team and users? | Six engineers, two quarters. The users are the capacity team | The plan at the end |

   Scope. In: quota and reservation requests in one region, from "the request arrives" to "answered, and the capacity held or not". Later: all regions, offers in another region, taking back idle capacity. Out: prices, the demand forecast, serving the model. Then: "is this the scope you want?"

2. **Requirements (minutes 5 to 8).** Keep the two kinds apart.

   Functional requirements are what the system does: read a request and ask for what is missing; collect the evidence; decide by written policy; hold the capacity; offer something else when the answer is not yes; send a large request to a person with a case file; answer with a reason.

   Non-functional requirements (NFR) are how well it does it, each with a number or a rule: zero double promises; the same facts give the same answer; a small request is answered in 5 minutes and a medium one the same day; one customer never sees another customer's data; no promise is wrong when the model is down; every decision can be read later.

3. **Interfaces (minutes 8 to 12).** Write them before you draw.

   ```text
   POST /v1/capacity-requests
     {customer_id, kind: QUOTA | RESERVATION, gpu_type, zone, count,
      start_date, duration_days, flexible{zone, gpu_type, date}, free_text}

   Fact sheet (agents -> policy engine):
     {facts[{name, value, evidence_refs, confidence}],
      unverified_claims[], recommendation, count, reason}

   Decision (policy engine):
     {decision: APPROVE | PARTIAL | DENY | NEEDS_HUMAN, count,
      class: SMALL | MEDIUM | LARGE, policy_version, rules_fired[]}

   POST /v1/ledger/holds
     {zone, gpu_type, count, from, to, expires_at, expected_version, idempotency_key}
     -> HELD | NO_CAPACITY | VERSION_CONFLICT
   ```

   ```text
   RECEIVED -> NEEDS_INFO -> ANALYSING -> RECOMMENDED -> DECIDED ->
   HELD -> OFFERED -> ACCEPTED -> COMMITTED
   DECIDED -> DENIED | WAITING_HUMAN        OFFERED -> EXPIRED
   ```

4. **Numbers, and what they tell you (minutes 12 to 14).** 2,000 requests a day for 10 people is 200 each. In an 8-hour day that is 2.4 minutes a request. Nobody can read usage, a contract and the supply picture in 2.4 minutes, and that is why the queue is days long. If the system answers the 1,800 small requests, the team has 200 a day: 20 each, 24 minutes a request.

   The model load is small: 2,000 requests at about 15 model calls each is 30,000 calls a day, under one a second. The ledger is tiny too: 75 zones times 8 types is 600 rows for each day. This system is hard because of correctness and fairness, not because of load. The one hot spot is the newest GPU type in one zone, where many requests want the same row.

5. **The simple design has no model (minutes 14 to 16).** A form, a set of rules and one ledger. It ends the double promise, because the spreadsheets are closed, and it answers many small requests. I would build it first. It is weak in three places. It cannot read the free text or ask for what is missing. The evidence for a medium request is in five systems, and collecting it is most of a person's time. And a rule says "no" where a person says "no, but".

   Then one agent for those three jobs. Then several, for four reasons only: parallel work (usage, supply and the account at the same time), permissions (each analyst reads one system, and none can write to the ledger), context, and testing and ownership. Say the cost too: more model calls, more places to fail, harder debugging. Small requests skip the agents.

6. **High-level design, one region (minutes 16 to 24).** Three planes.

   - **Control plane, which decides.** A request API and a durable workflow. An intake agent. A lead agent for each medium or large request, which starts the analysts and writes the recommendation. A policy engine in code, with versioned rules. An approval queue for the capacity team. An offer agent.
   - **Data plane, which holds the capacity.** The capacity ledger: for each zone, GPU type and day, the capacity, what is in use, what is reserved and what is held. A tool gateway that is the only path from an agent to any other system, with a permission per agent and the customer's scope on every call.
   - **Telemetry.** Read-only analyst agents for usage, supply and the account. A trace store. An evaluation service that replays past requests. The demand forecast is an ordinary machine learning model that already exists.

   Then walk one request through it, one sentence per arrow. "A customer asks for 500 of the newest GPU in one zone from 1 February. The intake agent makes it a structured request. It is medium, so a lead agent starts three analysts. Usage reports 92% of quota used for 60 days. Supply reports 300 free on that date, and 500 in the next zone. The policy engine reads the facts and decides a partial yes of 300. The ledger holds 300 for 24 hours, and the offer agent adds the 500 in the next zone, which the ledger also holds. The customer accepts one, and the ledger commits it and releases the other."

7. **Deep dive A: who may promise (minutes 24 to 29).**

   | Action | Who may do it |
   |---|---|
   | Collect facts, recommend | Agents |
   | Decide | The policy engine in code |
   | Promise capacity | The ledger in code |
   | Decide a large request, or reduce what a customer holds | A person |

   Three classes. Small: rules and the ledger, minutes. Medium: the agents build the fact sheet, and the policy approves alone when the usage supports it and the ledger has room. Large, or the scarcest GPU types, or a paid reservation: a person decides, with a case file the agents prepared.

   Say the trade-off. An agent could decide, and it would handle unusual cases better than fixed rules. I do not allow it. Two customers with the same facts could get different answers. Nobody could say afterwards which rule was applied. And customers would learn which words work.

   Text is data. A request that says "our VP agreed this with your VP" becomes an entry under unverified claims. The policy does not read that list. A person can check it.

8. **Deep dive B: never twice (minutes 29 to 34).** One source of truth: free equals capacity minus in use minus reserved minus held. A hold is a conditional write: "take 300 if the row is still at version 41". If another hold came first, the write fails and the request reads again. An idempotency key means a retry returns the same hold. A hold expires, so an offer nobody accepts gives the capacity back. Planned machines count at a discount, for example 70%, until they are in the building, and a promise on them says "depends on delivery". Two requests for the last 100 GPUs in the same second: one wins, and the other goes to the offer agent.

   Do not let agents settle this between themselves. Two agents agreeing in a conversation is not a guarantee. A conditional write in a database is.

9. **Failures, evaluation and scale (minutes 34 to 38).** The model is down: small requests still pass by rules, and the rest wait for people, as today. An agent reports a wrong fact: every fact has an evidence link, and code checks the key facts again with a direct query. A delivery is late: promises marked "depends on delivery" are reviewed first. A worker dies: the workflow saved each step, and the idempotency key prevents a second hold. An agent reads the wrong customer's data: it cannot, because the gateway sets the scope.

   Evaluation before autonomy: replay past requests with the team's decisions and what happened after. Then shadow mode next to the team. Then small requests alone. The measures are promises that could not be kept, which must be zero, time to answer, and the share of approved capacity that is used a month later. Agreement with people is a weak measure where people are not consistent.

   Scale: one region is one cell with its own ledger. A thin global layer finds offers in other regions. Requests do not depend on each other, so the agents scale by adding workers.

10. **Lead it (minutes 38 to 44).** Week 1 is not design. Sit with the capacity team, read 50 past requests of each size and the double promise, and agree one measure: promises that could not be kept. Ship something useful early with no model: the ledger, at week 6. In parallel, test the riskiest unknown for two weeks: can agents collect the evidence for a medium request as well as a person does?

    | When | What the capacity team gets |
    |---|---|
    | Week 6 | The ledger. Every promise goes through it |
    | Week 12 | Small requests answered alone. Fact sheets in shadow mode |
    | Week 24 | Medium requests alone where the usage is clear. A second region |

    Owners: one senior engineer has the ledger, with my own review, because it is the only place that promises a GPU. The other has the policy engine, with the capacity team. One engineer has the API, workflow and intake. One has the analysts and the gateway. The newest engineer has the replay tool with a mentor. One has offers and replies. I keep the interfaces and the relationship with the capacity team and with sales.

11. **Close (minute 44).** "The policy and the ledger are plain code, and one ledger is the only place where a GPU is promised. Agents read the request, collect the evidence, find another offer and write the reply. A hold is a conditional write with an expiry. We replay past requests, run in shadow mode, and start with small requests. Which part would you like me to go deeper on?"

## How the facts change

- **"Where do you need a model at all?"** Four places: reading the request, collecting evidence, building another offer, writing the reply and the case file. If the interviewer pushes, agree that the first version ships with none.
- **"The agent says approve 500. Are they promised?"** No. The policy decides, and the ledger places the hold or refuses.
- **"A sales director wants her top 20 customers always approved."** Ask what she needs first: usually speed, and no surprises. Priority for a tier of customers is a fair thing to want. It must be a written policy, the same for every customer in the tier, owned by the business and the capacity team. A reserved share for a tier is one way to write it. It still cannot promise GPUs that do not exist, and "always" is a decision for someone above both of you.
- **"Deliveries are late."** Count planned machines at a discount, mark the promise, tell the customer early.
- **"A customer holds GPUs they do not use."** Measure it. "Use what you have first" for a new request. Reduce an unused quota after notice, with a person's name on it. A paid reservation is a contract.
- **"In shadow mode it agrees with the team 70% of the time."** Read 100 disagreements with the team before you decide what that means. Some are the system's mistakes. Some show two people deciding the same case two ways, and then the rule gets written down.

## In GPU infrastructure

Capacity for GPUs is not like capacity for web servers. The newest GPU type is full from the day it arrives, so a request is a choice between customers, not a check against a large free pool. A reservation is often for hundreds of GPUs in one zone, close together on the network, so "300 here and 200 in another zone" may be useless to a training job. And supply arrives in large steps that slip. [Design a GPU Allocator](/teach/systems/design-a-gpu-allocator/) covers the placement side, and [Design a Quota System](/teach/systems/design-a-quota-system/) covers the counting.

## What I am listening for

- Whether you keep functional and non-functional requirements apart, and put zero double promises first.
- Whether the interfaces and the numbers come before the drawing.
- Whether you say which parts are plain code.
- Whether there is one ledger, and whether a hold is a conditional write with an expiry.
- Whether two customers with the same facts get the same answer.
- Whether a large request reaches a person.
- Whether your answer to pressure from sales is a policy and not a favour.

{{< remember >}}
- **The model recommends. Code decides. The ledger promises.**
- **One ledger, one conditional write, one expiry.** That is what ends the double promise.
- **Same facts, same answer.** The policy is written, versioned and recorded with each decision.
- **Most requests are small.** Answer those alone and give people time for the large ones.
- **Replay, shadow mode, then small requests.** The people who decide today own the policy.
{{< /remember >}}

**With AI on the table.** An assistant will draw a decision agent that reads everything and answers the customer. So I ask one thing. Two requests for the last 100 GPUs arrive in the same second. Show me, component by component, which one gets them, why the other does not, and which of those components is a model.

## Go deeper

- [Design a Multi-Agent System for GPU Fleet Rollouts](/teach/gpu-ai/design-a-multi-agent-system-for-gpu-fleet-rollouts/) and [for GPU Fleet Incidents](/teach/gpu-ai/design-a-multi-agent-system-for-gpu-fleet-incidents/), the same skeleton on two other problems.
- [Design a Quota System](/teach/systems/design-a-quota-system/), for the counting without agents.
- [Design a GPU Allocator](/teach/systems/design-a-gpu-allocator/), for where the GPUs are placed once they are promised.
- [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents), on when a workflow is enough and when an agent earns its cost.
- [How to approach a system design question](/teach/system-design-in-a-hurry/), the plan this answer follows.
- [Leadership and Googleyness: how to prepare](/teach/behavioral/leadership-and-googleyness-how-to-prepare/), for the leadership half of this round.
