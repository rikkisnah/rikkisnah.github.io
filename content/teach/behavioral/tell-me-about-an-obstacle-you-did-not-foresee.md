---
title: "Tell Me About an Obstacle You Did Not Foresee"
date: 2026-12-07T09:00:00-08:00
difficulty: "Medium: the hard part is saying why you did not see it"
tags: ["Behavioral", "Delivery", "Adaptability"]
summary: "The plan was sound and something outside it hit you. Say what the obstacle was, why your plan had no place for it, what you told people while it was open, and how you still reached the goal."
mermaid: true
draft: false
---

## The question

"Tell me about an obstacle you did not foresee." The interviewer wants a piece of work that was going to plan, the thing that hit it from the side, and how you still got to the end.

It also comes as:

- "Tell me about a time a project went off track."
- "Describe a time something surprised you late in a delivery."
- "Tell me about a setback and how you recovered."
- "When did a plan of yours turn out to be missing something?"

## What it is really asking

Plans miss things. The interviewer is not marking you down for the surprise. They want to see three things after it. How fast did you accept that the plan had changed? Did you still deliver what the work was for? And did you look back at your own planning and find the blind spot, so the same kind of surprise is now on your checklist? This question is close to the incident question, with one difference. The incident question follows the outage. This one follows the goal: you were trying to deliver something, and I want to know whether you did.

## Explain it to a ten-year-old

You plan a bike ride to your grandmother's house. You pump the tyres, check the weather and pack a sandwich. Halfway there, the bridge is closed. You did not check the route, because the bridge has always been open. So you ring your grandmother and say you will be half an hour late, you take the long road, and you still arrive for lunch. Next time, you look at the route as well as the tyres.

```mermaid
flowchart LR
  g[The goal<br/>what I was delivering] --> o[The obstacle<br/>what hit the plan]
  o --> b[The blind spot<br/>why I did not see it]
  b --> t[Tell people<br/>while it is open]
  t --> r[Re-plan<br/>and still deliver]
  r --> n[Now foreseen<br/>the check I added]
```

## The trick

Say why you did not foresee it, in one sentence about your own planning. "I planned for the customer's problem and did not plan for my own release." That sentence is the centre of the answer. Without it, the obstacle sounds like bad luck, and bad luck teaches nothing. With it, I can see that you know where the hole in your plan was. Then close the loop on the goal. Many candidates describe the recovery and forget to say whether the original work was delivered.

## The steps

1. **The goal, 15 seconds.** What you were delivering and for whom.
2. **The obstacle, 20 seconds.** What happened, in plain words. If you caused it, say so in this sentence.
3. **The blind spot, 15 seconds.** Why your plan had no place for it.
4. **What I told people, 20 seconds.** Who heard from you while it was unresolved, and what you said.
5. **Re-plan and deliver, 30 seconds.** What you changed in the plan, and that you reached the goal.
6. **Now foreseen, 15 seconds.** The check that exists today because of it.

Pick an obstacle that was a real surprise. "The vendor was late" is foreseeable on every project and I will say so.

## A worked example

The obstacle I did not foresee was that my own fix would take down a service I depended on.

I owned a small agent that runs on every GPU and high-performance host in the fleet I work on. I had built it to solve a customer problem: most of the node failure reports we received were false alarms, and the agent removed the cause. One of its jobs is to keep each node authenticated on the RDMA network by refreshing the node's identity on a schedule.

After the rollout, I changed how often that refresh ran. On one host that is nothing. On every host at once, it hammered the regional service that issues those identities, and the service went down.

Here is the blind spot. I had designed for the customer's problem and solved it. I had not treated my own release as a scale event.

While it was still unresolved, I told stakeholders exactly what had happened and which hosts were involved. I told them the plan: roll the frequency back, and stop all global releases of the agent until two things existed. The first was scale testing before any agent release, so a change meets a region-sized population before it meets everyone. The second was telemetry on the service the agent talks to, so we can see load climb before it tips.

We restored the service. Then we shipped the frequency change again at a safe rate. And we kept the result the agent was built for: false failure reports close to zero, with the agent in every host image.

The rule I carry from it: code that runs on every host turns every change into a fleet event. Test it like one.

If you want the same event told as an incident, with mitigation and root cause kept apart, it is the example in [owning a production incident](/teach/behavioral/tell-me-about-owning-a-production-incident/).

## Follow-ups to expect

- **"Could you have foreseen it?"** Usually yes, and say so. Then say what question you would have had to ask in planning to see it.
- **"How long before you changed the plan?"** Give the honest time. Fast is good. Pretending the old plan still held is what costs marks.
- **"What did you tell the people waiting on you?"** The facts, the new plan and the next time they would hear from you.
- **"Did you still deliver?"** Say yes or no first. Then what was late and by roughly how much.
- **"What do you check now that you did not check then?"** Name the step. Mine is a scale test before anything that runs on every host.
- **"Tell me about one that was not your doing."** Have a second story ready where the surprise came from outside: a dependency, a part, a requirement.

## What I am listening for

- One sentence on the blind spot, in the first person.
- Speed to a new plan. You did not spend a week defending the old one.
- That people heard from you while it was still open.
- The original goal, closed out. Delivered, late or dropped, said plainly.
- A check that now exists. "I learned to expect the unexpected" is not a check.

{{< remember >}}
- **Follow the goal.** Start with what you were delivering and end with whether you delivered it.
- **Name the blind spot.** One sentence on why the plan had no place for it.
- **Tell people while it is open.** Facts, new plan, next update.
- **Re-plan fast.** The old plan ended when the obstacle arrived.
- **Leave a check behind.** The surprise becomes a line on the list.
{{< /remember >}}

**With AI on the table.** Before a release, I now ask an assistant one question: "What could this change do when it runs everywhere at once?" It is good at listing failure modes I had not written down, and some of them are real. It cannot tell me which ones matter on my fleet. The list is cheap. Choosing which items to test is still my job.
