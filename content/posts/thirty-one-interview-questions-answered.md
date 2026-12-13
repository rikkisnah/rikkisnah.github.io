---
title: "Thirty-One Interview Questions, Answered as Lessons"
date: 2026-12-12T11:00:00-08:00
draft: false
tags: ["Interviews", "Teach", "GPU Infrastructure", "Coding", "System Design", "Behavioral", "Coaching"]
summary: "Thirty-one questions from the mock interviews and practice rounds I did this year, each written up as a lesson: the question, a picture a ten-year-old would follow, the steps, and the follow-ups. Twelve on GPU fleets, eight coding, eight behavioral, two on Linux, one on design."
images:
  - /posts/thirty-one-interview-questions-answered/lead.png
---

<div class="diagram-wide">

[![Thirty-one new lessons in five tracks: twelve on GPU and AI infrastructure, eight coding, eight behavioral, two on Linux and OS, one on systems design](/posts/thirty-one-interview-questions-answered/lead.png)](/posts/thirty-one-interview-questions-answered/lead.png)

</div>

*830 words · 5 min read*

*Disclaimer: This post reflects my personal views and does not represent the views of my employer or my community.*

*Caveat: This was written with research assistance from AI tools, but I curated the content, edited the draft, and cross-checked the references.*

*Image: The map above was created with Claude Code (Claude Fable 5.2).*

## Where these came from

I spent a good part of this year on the candidate's side of the table. I did mock interviews, practice rounds and drills, and I kept notes on every question along with the answer I wish I had given the first time.

This post is the index to 31 of those questions. Each one is now a lesson on the [Teach](/teach/) pages, in the same shape as the rest: the question, a picture a ten-year-old would follow, the trick, the steps, how the facts change when the interviewer pushes, and a box of things to remember.

Two rules I kept. No company is named, and no question is tied to one. And a lesson exists only where I had both the question and a worked answer. The questions I could not answer well are still in the notebook.

## GPU and AI infrastructure

These are the questions I get asked most, because it is the work I do. They are about running a large GPU fleet, and most have no single right answer. The interviewer wants to hear the order in which you think.

Running the fleet day to day:

- [Keep a GPU fleet inventory true](/teach/gpu-ai/keep-a-gpu-fleet-inventory-true/). A record of every part is only useful while it matches the floor.
- [Repair a GPU fleet](/teach/gpu-ai/repair-a-gpu-fleet/). At a hundred thousand GPUs, something is broken every hour.
- [Upgrade firmware and drivers under running jobs](/teach/gpu-ai/upgrade-firmware-and-drivers-under-running-jobs/). The job runs for three months and the bug cannot wait.
- [Upgrade the switches under a training cluster](/teach/gpu-ai/upgrade-the-switches-under-a-training-cluster/). Some switches have a second path. A back-end leaf does not.
- [A switch is degraded, not dead](/teach/gpu-ai/a-switch-is-degraded-not-dead/). It passes its health check and drops one packet in a thousand.
- [Bring a new rack platform into a running fleet](/teach/gpu-ai/bring-a-new-rack-platform-into-a-running-fleet/). What carries over and what has to be qualified again.
- [When the customer and the fleet disagree](/teach/gpu-ai/when-the-customer-and-the-fleet-disagree/). They say the hardware is faulty. Your checks say it is fine.

The arithmetic and the design questions:

- [Reliability arithmetic for big training jobs](/teach/gpu-ai/reliability-arithmetic-for-big-training-jobs/). One GPU fails every five years. Four thousand in one job fail every eleven hours.
- [Design a reliability guarantee for a training job](/teach/gpu-ai/promise-a-training-job-its-hours/). The number of hours you promise is the output of a sum.
- [Design pre-run and post-repair validation](/teach/gpu-ai/design-pre-run-and-post-repair-validation/). Three minutes before every job, and a longer check after every repair.

Two debugging stories:

- [The loss curve is noisy only at full scale](/teach/gpu-ai/the-loss-curve-is-noisy-only-at-full-scale/). Every node passes every check.
- [Fast on four nodes, slow on fifteen](/teach/gpu-ai/fast-on-four-nodes-slow-on-fifteen/). The jump from four to fifteen is the clue.

## Linux and OS

Both of these start with a network card that drops packets while the cable is clean.

- [RDMA discards on the wrong traffic class](/teach/linux-os/rdma-discards-on-the-wrong-traffic-class/). The answer is in which priority is dropping.
- [The PCIe link is degraded: which NIC counters move?](/teach/linux-os/the-pcie-link-is-degraded-which-nic-counters-move/) A link at half its width looks like a network fault.

## Systems design

- [Design reliability around a black-box component](/teach/systems/design-reliability-around-a-black-box-component/). You cannot read it, patch it or log into it, so you make the platform reliable around it.

This one and the two design lessons above each have an answer board you can open and copy. For the patterns behind most design rounds, see [eight system design interview patterns](/posts/system-design-interview-patterns/).

## Coding

None of these needs a clever algorithm. The marks are in the questions you ask first and the tests you write after.

- [Project coloured segments onto a line](/teach/coding/visible-segments/). A sweep line with a heap.
- [Consolidate on-call shifts](/teach/coding/consolidate-on-call-shifts/). Only the starts and ends matter.
- [Expand a template](/teach/coding/expand-a-template/). Ten lines of scanning, then the rules: escapes, missing keys, cycles.
- [Reachability with failed servers](/teach/coding/reachability-with-failed-servers/). One graph, four parts, each harder than the last.
- [Are all reachable pages healthy](/teach/coding/are-all-reachable-pages-healthy/). A graph walk with a visited set.
- [Vacate racks within a budget](/teach/coding/vacate-racks/). Filter first, then take the cheapest.
- [Build a VM manager](/teach/coding/vm-manager/). One dict, four methods, and a lock.
- [Find the best series in a genre](/teach/coding/best-in-genre/). A paginated API and one pass.

If you cannot tell which shape a question has, start with [fourteen coding interview patterns](/posts/coding-interview-patterns/).

## Behavioral

These are the rounds people prepare least and lose most often. The stories in the worked examples are mine, with the names and the numbers taken out.

- [Tell me about a task outside your responsibilities](/teach/behavioral/tell-me-about-a-task-outside-your-responsibilities/)
- [Tell me about raising the quality bar](/teach/behavioral/tell-me-about-raising-the-quality-bar/)
- [Tell me about an obstacle you did not foresee](/teach/behavioral/tell-me-about-an-obstacle-you-did-not-foresee/)
- [Tell me about your most impactful project](/teach/behavioral/tell-me-about-your-most-impactful-project/)
- [Tell me about critical feedback you received](/teach/behavioral/tell-me-about-critical-feedback-you-received/)
- [Tell me about going above and beyond](/teach/behavioral/tell-me-about-going-above-and-beyond/)
- [Tell me about delivering on a tight deadline](/teach/behavioral/tell-me-about-delivering-on-a-tight-deadline/)
- [What did you build yourself?](/teach/behavioral/questions-about-your-own-role/) The questions about your own role: designed or validated, lead or builder.

## How to use them

Pick one. Read only the question, close the page, and answer it out loud with a timer running. Then read the lesson and mark what you missed. One question done this way is worth more than five read through.

If you want someone on the other side of the table, I coach on [IGotAnOffer](https://igotanoffer.com/en/coach/rik).
