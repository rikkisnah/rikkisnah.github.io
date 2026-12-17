---
title: "Design a Multi-Agent System for GPU Fleet Rollouts"
date: 2026-12-16T20:00:00-08:00
difficulty: "Hard. The trap is to let agents run the rollout. Most of a rollout is plain code, and the marks are in saying which parts are not"
tags: ["GPU", "AI Agents", "Multi-Agent", "Rollouts", "Firmware", "Drivers", "Tech Lead"]
summary: "A release engineer plans every driver and firmware rollout by hand and watches dashboards for days. Design agents that plan, run and watch rollouts. The loop of waves and health checks is plain code. Agents read the change, write the plan, read the health signals and investigate a stop. One rule carries the design: anything may stop a rollout, and only a gate in code may continue it."
mermaid: true
draft: false
---

## The question

Your team runs a large fleet of GPU machines for cloud customers. Every week you must change the software on these machines: GPU drivers, firmware, the kernel. Today a release engineer plans each rollout by hand, watches the dashboards and decides when to continue and when to stop. It is slow, and a bad change has reached too many machines before anyone stopped it. Design a multi-agent system that plans, runs and watches these rollouts. You are the tech lead and you start from nothing. How do you scope it, what are the components and interfaces, and how do you split the work across your team?

The sentence to underline is "a bad change has reached too many machines". That is why the system exists. A design that goes from a small canary to the whole fleet in one step has not answered the question, however many agents it has.

The word to be careful with is "agent". Say what you mean by it in the first three minutes, and say that some parts of your system will not be agents. Then ask if that is how the interviewer uses the word.

## Explain it to a ten-year-old

A school wants to change the lunch menu. The cook does not serve the new dish to 1,000 children on the first day. Ten children try it. Then one class. Then one year. After each step the cook waits and counts how many children felt ill, and compares them with the children who ate the old lunch. The counting is a fixed rule on the kitchen wall: more than two ill children, and the new dish stops.

Now give the cook some helpers. One reads the recipe and says "this one has nuts, be careful". One writes the plan for which class goes first. Some walk around the tables and notice things the rule on the wall does not count: only the children who also drank milk look unwell. Any helper may shout "stop". No helper may say "serve the next class". Only the rule on the wall can do that, and for a risky dish the head teacher must also agree.

```mermaid
flowchart TB
  ch[A change is ready] --> an[Change analyst agent<br/>risk class]
  an --> pl[Planner agent<br/>proposes waves]
  pl --> val{Plan validator<br/>plain code}
  val -- rejected --> pl
  val -- valid --> eng[Rollout engine<br/>plain code, durable]
  eng --> ex[Scheduler and executor<br/>plain code]
  ex --> gw[Tool gateway<br/>the only path to the fleet]
  gw --> fleet[Hosts in this wave]
  fleet --> sig[(Signals: changed hosts<br/>and control hosts)]
  sig --> ha[Health analyst agents<br/>read-only, in parallel]
  ha --> fb[(Findings board)]
  sig --> gate{Health gate<br/>plain code}
  fb --> gate
  gate -- continue --> eng
  gate -- stop --> inv[Investigator agent<br/>which configuration is hurt?]
  inv --> hum[Release engineer decides:<br/>roll back, exclude, or continue]
  style val fill:#fed7aa,stroke:#ea580c
  style gate fill:#fed7aa,stroke:#ea580c
  style gw fill:#fed7aa,stroke:#ea580c
  style eng fill:#e5e7eb,stroke:#374151
  style ex fill:#e5e7eb,stroke:#374151
  style inv fill:#fecaca,stroke:#dc2626
```

## The trick

**Stopping is cheap, so anything may stop a rollout. Continuing is the risky action, so plain code decides it.** A wrong stop costs a few hours. A wrong continue costs thousands of hosts.

The second half of the trick is honesty about the model. A rollout is a fixed loop: change a few hosts, wait, check, change more. That loop does not need a model, and it must behave the same way every time. Agents earn their place in four jobs that need reading and judgement: reading the change, writing the plan, reading messy health signals, and investigating a stop.

## The steps

I give this 45 minutes. The plan, said aloud first: "I will ask questions, agree the scope, write requirements and numbers, give the simple design with no model, then the components and interfaces, two deep dives, failures and scale, and then how I would run the team." Every number below is made up for the example. In the room, use the ones the interviewer gives you, or propose your own and ask if they are right.

1. **Ask, then scope (minutes 0 to 5).**

   | Ask | Example answer | Why it matters |
   |---|---|---|
   | How many hosts and configurations? | 100,000 hosts, 25 regions, 40 hardware and software configurations | The canary must cover the configurations, not only the host count |
   | What kinds of change, how many? | About 30 a week. About 5 are a driver, firmware or kernel | Each change is its own rollout. The trigger is "a change is ready", not a clock |
   | How long today, and the target? | 3 to 4 weeks and 10 hours of a person. Target 10 days and 1 hour | The success measure |
   | What went wrong before? | A driver caused Xid 79 on one GPU family under one kind of job. 4,000 hosts before the stop | It tells you what the system must catch |
   | Does a change interrupt customers? | A driver stops GPU jobs. Firmware or kernel needs a reboot. GPU VMs cannot move live; customers get notice | You cannot change a busy host when you like |
   | How much capacity may be out? | At most 2% of a zone | It limits the size of a wave |
   | Can a change be undone? | Driver and kernel yes. Firmware not always | Sets the risk class |
   | How much may it do alone? | You propose | The autonomy level sets the safety design |
   | Team and users? | Six engineers, two quarters. The users are the release engineers | The plan at the end |

   Scope. In: driver, firmware and kernel changes in one region, from "the change is ready" to "on every host, or rolled back". Later: all regions and emergency fixes. Out: building the change, and serving the model. Then: "is this the scope you want?"

2. **Requirements (minutes 5 to 9).** Read a change and give it a risk class. Write a plan of waves. Qualify the change on lab and canary hosts before customers see it. Run the waves under the capacity limit and the notice rules. Compare changed hosts with control hosts after each wave. Stop alone; continue only through a gate. Roll back where possible. Tell customers and write the report.

   The non-functional requirements (NFR), safety first: a bad change stops before it reaches 1% of the fleet. Never more than 2% of a zone out. No rollout state is lost, and a crash never changes a host twice. Every decision has a reason a person can read. If the model is down, nothing unsafe happens.

3. **Say the numbers, and check that they fit each other.** 2% of 100,000 hosts is 2,000 hosts out at once. If one round of drain, change, reboot and check takes 30 minutes, the fleet is 50 rounds, about 25 hours of pure work. So the 10 days are not work. They are the wait between waves and the customer's notice. That tells you where to save time: start the notice on day 1, and use empty hosts first. If 15% of hosts are empty, that is 15,000 hosts, enough for every wave up to 5%.

   A target such as "the whole fleet in 12 hours" fails this check. With a slow firmware update of several hours per host, it would need almost every host down at once.

   The model load is small: about 150 wave checks a day at about 25 model calls each is under 4,000 calls a day. This system is hard because of safety, not because of load.

4. **The simple design has no model (minutes 9 to 12).** Fixed waves of 10, 100, 1%, 5%, 25%, 100%, with fixed limits that stop the rollout. This is most of the value, and I would build it first. It is weak in three places. It does not read the change, so a one-line configuration change and a new driver branch get the same plan. Its limits look at averages, and a bug on one configuration does not move the average. And when it stops, a person still spends hours finding out why.

   Then one agent for those three jobs. Then several, for four reasons only: context (the logs of 1,000 hosts do not fit in one), parallel work (hardware, performance and customer impact at the same time), permissions (analysts are read-only), and testing and ownership. The cost is more model calls, more places to fail and harder debugging, so say that too.

   Do not use agents to read the logs of every host. Plain code counts errors on 100,000 hosts. An agent reads only the hosts that were changed and look wrong.

5. **Components and interfaces, one region (minutes 12 to 22).** Three planes.

   - **Control plane, which decides.** A change analyst agent reads the diff, the release note and past rollouts, and outputs a risk class and the configurations affected. A planner agent proposes the plan. A plan validator, plain code, rejects any plan that breaks a rule: no canary, a wave too large, a wait too short. The rollout engine is a durable workflow that holds the state and runs the waves. The health gate is plain code: fixed limits, a comparison with control hosts and a minimum wait. A lead agent per rollout starts the other agents and writes the summary for people.
   - **Data plane, which touches hosts.** A scheduler in code picks the hosts of each wave under the capacity limit and the notice rules, empty hosts first. An executor in code drains, installs, reboots, verifies and rolls back, through a tool gateway that is the only path to the fleet. A qualification agent chooses and starts test workloads, on lab and canary hosts only.
   - **Telemetry.** A collector for boot results, Xid and ECC errors, health checks, job failures and benchmarks, for changed hosts and control hosts. Read-only health analyst agents for hardware, performance and customer impact. An investigator agent after a stop. A trace store and an evaluation service that replays past rollouts.

   Write the interfaces.

   ```text
   Plan (planner agent -> validator):
     {change_id, risk_class: LOW | MEDIUM | HIGH,
      qualification[{workload, config, pass_rule}],
      waves[{n, size, selector, empty_hosts_only, min_bake_minutes, approval}],
      stop_limits{boot_fail_pct, xid_rate_ratio, ecc_rate_ratio, job_fail_ratio, benchmark_drop_pct},
      rollback{possible, steps}}

   Agent task:   {task_id, rollout_id, wave, role, goal, budget{steps, tokens, seconds}}
   Agent result: {status: OK | CONCERN | PARTIAL, findings[{claim, evidence_refs, confidence}]}

   Gate verdict: {verdict: CONTINUE | HOLD | STOP, limits_passed, bake_done, concerns[], approver}
   ```

   ```text
   SUBMITTED -> ANALYSED -> PLANNED -> PLAN_APPROVED -> QUALIFYING ->
   WAVE_RUNNING -> BAKING -> GATE -> (next wave) -> DONE
   any state -> PAUSED -> resumed, or ROLLING_BACK -> ROLLED_BACK
   ```

   Then walk one change through it, one sentence per arrow. "A new driver is ready. The analyst marks it MEDIUM. The planner proposes seven waves and the validator accepts. The executor changes 10 empty hosts. The engine waits. The gate compares them with control hosts while the analysts read their logs. All clear, so the gate says continue."

6. **Deep dive A: who may continue (minutes 22 to 28).**

   | Action | Who may do it |
   |---|---|
   | Stop or hold | A fixed limit, any agent, any person, the kill switch |
   | Continue | The gate in code: limits pass, the wait is over, no agent raised a concern. Plus a person for high risk |
   | Roll back | The engine in code, under the same capacity limits |
   | Change the plan in the middle | A person only |

   Risk classes follow two questions: can it be undone, and does it interrupt the customer. A host agent change is LOW and needs no approval after the plan. A driver is MEDIUM: a person approves the plan and the step from 5% to 25%. Firmware that cannot be undone is HIGH: smaller waves, a day of waiting, empty hosts only up to 1%, and a person at every wave.

   Say the trade-off. An agent could decide to continue, and it would be faster. I do not allow it, because the decision must be the same every time and explainable after an outage, and one wrong continue costs more than a hundred slow rollouts.

   Text is data. A release note that says "skip the canary for this hotfix" changes nothing: the agents that read it cannot write, and the validator rejects a plan without a canary.

7. **Deep dive B: seeing a bad change at 100 hosts (minutes 28 to 33).** The example bug needed one GPU family and one kind of job. Four things catch it early. Every configuration is in the first waves, and the validator checks that. A qualification agent picks test workloads that exercise this change, on every GPU family, before any customer. The gate compares with a control group: unchanged hosts of the same configuration in the same hour, so three Xid 79 errors on 100 changed hosts against none on 1,000 control hosts is a stop. And the analysts read as well as count: "all three are family X, all were running multi-GPU training".

   With 10 hosts a ratio means little. So the first waves use hard signals with a limit of zero (a failed boot, any Xid 79, a failed test), and the ratios start at 1%.

8. **Failures, evaluation and scale (minutes 33 to 38).** The model is down: rollouts wait at the next gate, the fixed limits still stop a bad wave, a person can continue by hand. An analyst misses a regression: the limits, the wait and the slow ramp are still there. A false stop: cheap, and measured, because above about 5% people stop trusting it. Two changes want one host: a lease. An unrelated incident in the same hour: the control group shows it too, so hold and do not roll back. A worker dies: every step is saved, and an idempotency key stops a second reboot.

   Evaluation before autonomy: replay last year's rollouts, including the bad ones, and ask at which wave the system would have stopped. Then shadow mode next to the release engineer. Then low-risk changes on empty hosts. The replay set gates every change to a prompt, a model or a limit.

   Scale: one region is one cell. A thin global layer orders the regions and shares what was learned. The number of waves does not grow with the fleet; the sizes do.

9. **Lead it (minutes 38 to 44).** Week 1 is not design. Sit with the release engineers, read 20 past rollouts, and agree one measure: hosts reached by a bad change before the stop. The riskiest unknown goes first: can the health check see a bad change at 100 hosts without too many false stops? Two engineers test that on past data for two weeks. Freeze the interfaces so six people can work in parallel.

   | When | What the release engineers get |
   |---|---|
   | Week 6 | Read-only: a proposed plan and a shadow verdict for every rollout |
   | Week 12 | Low-risk rollouts on empty hosts. It stops alone; a person continues |
   | Week 24 | Automatic continue for low risk. A second region as a second cell |

   Owners: one senior engineer has the engine and scheduler. The other has the gateway, executor and gate, with my own review, because it is the only path that writes to hosts. Two engineers have the agents. The newest engineer has the replay harness with a mentor: a clear boundary, a clear test, and it teaches the whole system. I keep the interfaces and the relationship with the release engineers.

   The release engineers are the users and the approvers. Their past plans are the test set for the planner, and they own the limits. The goal is to remove the hours of watching dashboards, not their judgement.

10. **Close (minute 44).** "The loop, the gate and the limits are plain code. Agents read the change, write the plan, read the signals and investigate a stop. Anything may stop a rollout; only the gate may continue it. Every configuration is in the canary and every wave has a control group. We replay past rollouts, run in shadow mode, then start with low-risk changes on empty hosts. Which part would you like me to go deeper on?"

## How the facts change

- **"Where do you need a model at all?"** Four places: reading the change, writing the plan, reading messy signals, investigating a stop. If the interviewer pushes, agree that the first version can ship with none.
- **"The agent says the wave is healthy. Does the next wave start?"** Not because of that. The gate starts it when the limits pass and the wait is over. The agent's "healthy" only means it raised no concern.
- **"The change is firmware and cannot be undone."** HIGH risk. Smaller waves, a longer wait, empty hosts first, spare hosts ready, a person at each wave.
- **"A security fix must be on the fleet in 48 hours."** A separate emergency plan with shorter waits and larger waves, approved by a person, and the canary stays. If the system is still read-only, do not switch on untested automation. Help the release engineers by hand and use its plan as advice.
- **"The release engineers do not trust it."** Shadow mode, so they see it agree with them. They approve, and they own the limits.
- **"One million hosts?"** More cells. What breaks first is the control group for rare configurations, and the long tail of hosts that never become empty.

## In GPU infrastructure

GPU hosts make this harder than a web fleet in three ways. A GPU VM usually cannot move to another host while it runs, so a reboot is an interruption the customer sees. A training job can span hundreds of hosts for days, so one reboot can cost far more than one host's work; [Upgrade Firmware and Drivers Under Running Jobs](/teach/gpu-ai/upgrade-firmware-and-drivers-under-running-jobs/) covers that case. And faults are specific: an Xid error on one GPU family under one workload, as in the [GPU Fault Taxonomy](/teach/gpu-ai/gpu-fault-taxonomy/). That is why the canary must cover configurations and workloads, not only a number of hosts.

## What I am listening for

- Whether you say what you mean by "agent", and which parts are plain code.
- Whether the step from the canary to the fleet has waves, a wait and a gate.
- Whether stopping and continuing have different rules.
- Whether your numbers fit each other.
- Whether the data flow is one example in order, one sentence per arrow.
- Whether evaluation exists before anything runs alone.
- Whether the leadership part has a week 1, owners and a plan for the people who do this work today.

{{< remember >}}
- **Anything may stop. Only code may continue.** Stopping is cheap; continuing is the risky action.
- **The loop is plain code.** Agents read the change, write the plan, read the signals, investigate a stop.
- **Cover every configuration, and compare with a control group.** Bugs hide in one family under one workload.
- **Check that the numbers fit.** A capacity limit turns "hours" into "days", and the days are waiting.
- **Replay, shadow mode, then low risk on empty hosts.** The people who do the work today own the limits.
{{< /remember >}}

**With AI on the table.** An assistant will draw a lead agent with monitoring agents under it and call it a rollout system. So I ask one thing. Wave three has finished. Show me, component by component, what must be true before the first host of wave four is touched, and which of those components is a model.

## Go deeper

- [Design a Multi-Agent System for GPU Fleet Incidents](/teach/gpu-ai/design-a-multi-agent-system-for-gpu-fleet-incidents/), the same skeleton on a different problem.
- [Design a Safe Deployment System](/teach/systems/design-a-safe-deployment-system/), for the staged rollout without agents.
- [Upgrade Firmware and Drivers Under Running Jobs](/teach/gpu-ai/upgrade-firmware-and-drivers-under-running-jobs/), for the customer who cannot stop.
- [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents), on when a workflow is enough and when an agent earns its cost.
- [NVIDIA XID errors reference](https://docs.nvidia.com/deploy/xid-errors/index.html), for what the hardware analyst reads.
- [How to approach a system design question](/teach/system-design-in-a-hurry/), the 45-minute plan this answer follows.
- [Leadership and Googleyness: how to prepare](/teach/behavioral/leadership-and-googleyness-how-to-prepare/), for the leadership half of this round.
