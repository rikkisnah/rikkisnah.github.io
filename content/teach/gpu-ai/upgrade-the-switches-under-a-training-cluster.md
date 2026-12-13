---
title: "Upgrade the Switches Under a Training Cluster"
date: 2026-12-09T09:00:00-08:00
difficulty: "Hard. The answer depends on which switch, and most people only picture one kind"
tags: ["GPU", "Networking", "Switches", "ISSU", "Rollouts", "RDMA"]
summary: "A switch with a second path can be drained, upgraded and returned. A back-end leaf has no second path for the GPU ports under it, so the choice is an in-service upgrade or an agreed window. In-service upgrade is a risk to qualify with a real job, never a promise. Then the same question a thousand times over: a new network operating system across the fleet."
mermaid: true
draft: false
---

## The question

A training cluster sits on about a thousand switches, and there is a new network operating system to put on all of them. Jobs are running. Which switches do you drain, which do you upgrade in service, and in what order do you roll it out?

## Explain it to a ten-year-old

A town has many bridges. Most streets can reach two bridges, so you close one, mend it, open it again, and the cars use the other meanwhile. A few streets have only one bridge. For those there are two choices. You can change the signs and the traffic lights while the cars keep driving, but for that minute no one is watching the road, and if a car breaks down nobody sends the others another way. Or you tell everyone in advance and close the bridge at a quiet hour. And you never mend two bridges that serve the same street on the same day.

```mermaid
flowchart TB
  s[A switch needs the new version] --> q1{Is there a second path<br/>for its traffic?}
  q1 -- yes --> drain[Drain, upgrade, return<br/>spines, paired front-end switches]
  q1 -- no --> q2{In-service upgrade qualified<br/>for this version pair,<br/>with a job running?}
  q2 -- yes --> issu[In-service upgrade<br/>with the failure outage planned for]
  q2 -- no --> win[Agreed window at a checkpoint<br/>leaf reboots, job resumes]
  issu -. canary shows loss above<br/>what the job tolerates .-> win
  style q1 fill:#fed7aa,stroke:#ea580c
  style win fill:#fecaca,stroke:#dc2626
```

## The trick

Sort the switches by how much redundancy each has, because redundancy decides the method. Drain where there is a second path. Use an in-service upgrade only where there is none. And treat an in-service upgrade as a risk to be tested per version pair with a real job running. The plan for each one includes the outage it would cause if it fails.

## The steps

1. **Which switches are there?** Five kinds.

   | Switch | Redundancy | Upgrade shape |
   |---|---|---|
   | NVLink switch trays, in the rack | Every GPU links to every tray; no spare path that hides a restart | Part of the host bundle; a rack-level event unless the platform supports in-service change |
   | Back-end leaf, on the GPU fabric | Usually none per port: each GPU NIC port goes to one leaf | The hard case |
   | Back-end spine | Several equal paths | Drain one, upgrade, return |
   | Front-end top-of-rack | Usually a pair per rack | One of the pair at a time |
   | Management network | Often single | No customer traffic, but out-of-band sight is lost while it restarts |

2. **What is an in-service software upgrade?** The switch's software is replaced while the forwarding hardware keeps passing packets with the tables it already has. The control plane, meaning routing protocols and management, stops and restarts on the new version. The switching chip keeps forwarding from its programmed state. Neighbours are asked to hold their routes, using graceful restart. When the new software is up, it rebuilds its state and reconciles it with the hardware. Vendor documents describe sub-second loss of data-plane traffic. They do not say zero.

3. **What can it not do?** It covers software that sits above the forwarding hardware. It does not cover changes that need the hardware itself to restart: in general, new chip firmware or a new SDK that needs re-initialisation, some kernel changes, a jump across several major versions, and certain features and switch models that vendor documents exclude. And while the control plane is down the switch is blind. A link that fails during the upgrade is not routed around, and protocol timers such as LACP can expire.

4. **Drain, in-service, or window?**

   | Option | Gains | Costs |
   |---|---|---|
   | Drain and reboot | Simple, tested by every failure, works across any version gap | Needs redundancy and spare bandwidth; capacity is lower during the drain |
   | In-service upgrade | No second path needed | Version and feature limits, a blind control plane for the duration, and a failure that is an unplanned outage |
   | Announced window | Honest, and always works | The customer's job stops |

   Spines and paired front-end switches: drain. Back-end leaves with single-homed GPU ports: in-service if the version pair is qualified, otherwise a window.

5. **A back-end leaf with a training job on it.** A reboot of the leaf takes the only path away from every host port under it. Three ways through. An in-service upgrade, whose sub-second loss a lossless RDMA fabric may or may not survive without the job noticing. A per-rail upgrade: if each host reaches several leaves on separate rails and the job can run with one rail down, take one rail at a time. That has no blind time, but bandwidth is reduced and some software stacks do not tolerate a missing rail. Or a window at a checkpoint: agree a time, the customer checkpoints, the leaf reboots, the job resumes. I qualify the in-service upgrade per version pair with a job running, and use the checkpoint window until it is qualified.

6. **What do you measure in the qualification?** Packet loss duration, pause frames, retransmits or job stalls, and whether any queue pair is torn down.

7. **Roll it across a thousand switches.** Lab, canary, waves, halt, and the waves follow the topology. One switch in the lab with the production configuration. One spine in one pod. One leaf under a provider-owned rack. Then pod by pod. Never two switches that back each other up in the same wave, and never more than one failure domain of a customer at a time. Before each switch, check that its redundant partner is healthy and carrying traffic. After, compare routes, link counts, error counters and a traffic probe with the values from before. The halt condition is written before the rollout: any switch that does not return to its pre-check state stops the wave.

## How the facts change

- **"The in-service upgrade fails halfway."** Then it becomes a cold reboot at a time nobody chose. That is why the plan states the outage in advance, and why I never learn how an in-service upgrade behaves on a customer's job.
- **"The canary shows more loss than the job tolerates."** That version pair moves to a window, from the first time it happens.
- **"How do you roll back a switch?"** Two images on the switch. Rollback is a boot from the other one, with the configuration that matched it. Configuration is versioned with the image, since a new version may have migrated the format. Rollback is tested in the lab as part of qualification: upgrade, roll back, upgrade again.
- **"Now the NVLink switch trays."** They belong to the host bundle, because they must match the GPU firmware and driver range. An update restarts the tray's software and retrains links, and all 72 GPUs use all nine trays, so by default it is a rack-level change done at hand-back or in a window. Public material for the newest rack generation lists control-plane resilience and hot-swap of switch trays as features, which would open a tray-at-a-time upgrade under a running rack. I would qualify that with a running job before relying on it.
- **"The management network needs an upgrade. Does the customer care?"** Not directly. But for those minutes the provider has no power control, no console and no out-of-band telemetry on those racks. So no other change runs on them at the same time, the health service marks them "unknown" (neither "healthy" nor "failed"), and alerts for them are held and delivered afterwards.

## In GPU infrastructure

The back-end leaf is the hard case because of how a training network is built: one NIC per GPU, each plugged into one leaf on its rail, as in [Design the Training Network](/teach/gpu-ai/design-the-training-network/). A web fleet's habit of "reboot one of the pair" has no pair here. The fabric is also lossless, so a pause that an ordinary TCP service would shrug off can stall a collective across the whole job. Host firmware under the same job is its own lesson: [Upgrade Firmware and Drivers Under Running Jobs](/teach/gpu-ai/upgrade-firmware-and-drivers-under-running-jobs/). The software on the in-rack trays is in [What Runs on the Switch Trays of a 72-GPU Rack](/teach/linux-os/what-runs-on-the-switch-trays/).

## What I am listening for

- Whether you ask "which switch?" before answering. One method for all five kinds is wrong for at least two of them.
- Whether you know what keeps forwarding during an in-service upgrade and what goes blind.
- Whether the in-service plan includes its own failure.
- Whether qualification uses a real job and names what is measured.
- Whether the rollout order follows the topology and checks the partner first.
- Whether the halt condition exists before the first switch is touched.

{{< remember >}}
- **Redundancy decides the method.** Second path: drain. No second path: in-service upgrade or a window.
- **In-service means the chip forwards while the control plane restarts.** Sub-second loss, and blind for the duration.
- **Qualify per version pair with a job running.** Until then, a window at a checkpoint.
- **Waves follow the topology.** Never two switches that back each other up.
- **Two images, configuration versioned with each.** Test the rollback in the lab.
{{< /remember >}}

**With AI on the table.** The assistant can order a thousand switches into waves if you give it the topology. I ask what it was not given: which customer's failure domains sit under which pods, and which leaves have a job mid-run right now. Tell me where that information lives and what the rollout does when it is missing for one pod.

## Go deeper

- [RFC 4724, Graceful Restart Mechanism for BGP](https://www.rfc-editor.org/rfc/rfc4724), how a neighbour keeps forwarding to a router whose control plane is restarting.
- [A Link Is Flapping on an RDMA Network](/teach/linux-os/a-link-is-flapping-on-an-rdma-network/) and [RDMA Explained](/teach/gpu-ai/rdma-explained/), for what the fabric does when a path goes away.
- [Design a Safe Deployment System](/teach/systems/design-a-safe-deployment-system/), the waves and gates in their general form.
