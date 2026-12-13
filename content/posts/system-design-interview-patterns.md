---
title: "Eight System Design Interview Patterns, Explained Simply"
date: 2026-12-12T10:00:00-08:00
draft: false
tags: ["Interviews", "System Design", "Distributed Systems", "Architecture", "Coaching", "Teach"]
summary: "Eight patterns cover most of the deep-dive half of a system design round. Each one here has the sentence that gives it away, a plain explanation, the usual tools in the order I would reach for them, and links to my lessons."
images:
  - /posts/system-design-interview-patterns/lead.png
---

<div class="diagram-wide">

[![A map of eight system design interview patterns, each with the sentence that gives it away and its usual tools](/posts/system-design-interview-patterns/lead.png)](/posts/system-design-interview-patterns/lead.png)

</div>

*1,161 words · 6 min read*

*Disclaimer: This post reflects my personal views and does not represent the views of my employer or my community.*

*Caveat: This was written with research assistance from AI tools, but I curated the content, edited the draft, and cross-checked the references.*

*Image: The map above and the three diagrams in this post were created with Claude Code (Claude Fable 5.2).*

## Why this page exists

My [systems lessons](/teach/systems/) are one design question per page, and [how to approach a system design question](/teach/system-design-in-a-hurry/) gives the 45-minute plan. The page in between was missing: the handful of problems that keep coming back inside those questions, whatever the product is called.

I did not invent this list. [Hello Interview](https://www.hellointerview.com/learn/system-design/in-a-hurry/patterns) teaches seven of these as its core patterns. The eighth, protecting the system, comes from the [Azure cloud design patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/) catalog and from the rate limiter question that every prep course carries. The [System Design Primer](https://github.com/donnemartin/system-design-primer) covers the same ground topic by topic.

**Explain it to a ten-year-old.** A plumber does not study every house in town. A plumber knows eight kinds of leak. In a new house the job is to work out which leak this is, and the fix follows from that.

## Where the patterns fit in the round

They belong in the deep dive, the last ten to fifteen minutes. Requirements, entities, API and a simple set of boxes come first. Then you look at the requirements again and one of them will point at a pattern: "a hundred million readers", "two buyers, one ticket", "a 4 GB video". Say the pattern's name, start with the simplest tool, and move to a heavier one only when you can say what the simple one cannot handle.

## The eight patterns

### 1. Scale the reads

Most products are read far more often than they are written. Hello Interview puts the ratio at 10 to 1 as a starting point and 100 to 1 or more for a feed. Think of a library with one copy of a popular book and a queue at the desk. You make copies and keep a few at the front. In order: add an index, add read replicas, add a cache, put a CDN in front. The price is that a copy can be a little out of date, so say which reads can live with that. Lessons: [Scale From Zero to Millions of Users](/teach/systems/scale-from-zero-to-millions-of-users/), [Design a Distributed Cache](/teach/systems/design-a-distributed-cache/) and [Design a URL Shortener](/teach/systems/design-a-url-shortener/).

### 2. Scale the writes

One database can only take so many writes. A supermarket with one till has the same problem, and the answer is more tills with a rule for who goes where. That rule is the partition key. Before you shard, try a bigger machine, batching, and a queue in front to soak up bursts. Once you shard, a question that spans shards becomes slow, and one very busy key can overload its shard. Lessons: [Consistent Hashing](/teach/systems/consistent-hashing/), [Design a Key-Value Store](/teach/systems/design-a-key-value-store/) and [Design a Metrics Pipeline](/teach/systems/design-a-metrics-pipeline/).

<div class="diagram-wide">

[![Two panels: reads scaled by a cache and replicas of the main database, writes scaled by a queue and three shards chosen by key](/posts/system-design-interview-patterns/reads-writes.png)](/posts/system-design-interview-patterns/reads-writes.png)

</div>

*Patterns 1 and 2. Reads scale by copying the data. Writes scale by splitting it.*

### 3. Real-time updates

The user has to see a change without pressing refresh. You are waiting for a pizza: you can phone the shop every two minutes, or the shop can phone you. Phoning every two minutes is polling, and it is often good enough. After that come long polling, server-sent events for one-way streams, and WebSockets when both sides talk. Open connections have a cost: each server now remembers who is connected to it, so you need a way to route a message to the right server. Lessons: [Design a One-to-One Chat](/teach/systems/design-a-one-to-one-chat/) and [Design a Notification System](/teach/systems/design-a-notification-system/).

<div class="diagram-wide">

[![Four panels showing polling, long polling, server-sent events and WebSocket as arrows between a client and a server](/posts/system-design-interview-patterns/realtime.png)](/posts/system-design-interview-patterns/realtime.png)

</div>

*Pattern 3. Start on the left. Each step to the right costs more to run.*

### 4. Contention

Two people want the same thing at the same moment: a concert seat, the last item in stock. It is two children and one swing, and somebody has to decide who got there first. Keep the contested data in one database if you can and use a transaction. Next, a version check: "change this row only if nobody changed it since I read it". A distributed lock with an expiry is the last resort, for when the data lives in more than one place. Lessons: [Design a Distributed Lock](/teach/systems/design-a-distributed-lock/), [Design a Shopping Cart](/teach/systems/design-a-shopping-cart/) and [Design a Quota and Capacity System](/teach/systems/design-a-quota-system/).

### 5. Multi-step processes

One request sets off several steps on several services, and any of them can fail halfway. Booking a holiday is the picture: flight, hotel, car. If the hotel falls through, somebody has to cancel the flight. Write the steps down as a checklist that survives a crash, and give every step an undo. That pairing is called a saga, and a workflow engine such as Temporal keeps the checklist for you. Lessons: [Design a Bare-Metal GPU Lifecycle Service](/teach/systems/design-a-bare-metal-gpu-lifecycle-service/) and [Design a Safe Deployment System](/teach/systems/design-a-safe-deployment-system/).

### 6. Long-running tasks

The work takes longer than a person will wait on a spinning wheel - encoding a video, building a report. The dry cleaner solved this long ago: take the shirt, hand over a ticket, do the work in the back. The API replies at once with a job id, a queue holds the job, workers pull from it, and the client asks for the status later. Workers die mid-job, so every job has to be safe to run twice. Lessons: [Design a Distributed Job Scheduler](/teach/systems/design-a-distributed-job-scheduler/), [Design a Message Queue](/teach/systems/design-a-message-queue/) and [Design a Web Crawler](/teach/systems/design-a-web-crawler/).

<div class="diagram-wide">

[![A client starts a job through an API, gets a job id back at once, the job waits in a queue, two workers process it and save the result, and the client asks for the status later](/posts/system-design-interview-patterns/long-task.png)](/posts/system-design-interview-patterns/long-task.png)

</div>

*Pattern 6. The dry cleaner's ticket, drawn as boxes.*

### 7. Large files

Videos and photos are too big to pass through your API servers. If a piano is being delivered, it does not come through reception. Reception hands the driver a pass for the loading dock. The pass is a presigned URL: the client uploads straight to the object store, in chunks so a dropped connection does not restart the whole file, and downloads come from a CDN. Lessons: [Design a Video Sharing Platform](/teach/systems/design-a-video-sharing-platform/) and [Design an Object Store](/teach/systems/design-an-object-store/).

### 8. Protect the system

One noisy client, or one slow dependency, can take everyone down. A house has a fuse box for this reason. A rate limiter caps what each caller may send. Backpressure tells callers to slow down when a queue is filling. A circuit breaker stops calling a service that keeps failing, and a retry waits a little longer each time. Lessons: [Design a Rate Limiter](/teach/systems/design-a-rate-limiter/), [Design a Token Usage and Limits Service](/teach/systems/design-a-token-usage-and-limits-service/) and [Retry With Backoff and Jitter](/teach/coding/retry-with-backoff/).

## Also worth knowing

Hello Interview's free overview adds proximity search (the "find drivers near me" problem) as its eighth pattern. Under all of these sit a few building blocks that I have written up separately: [load balancing](/teach/systems/design-a-load-balancer/), [failure detection](/teach/systems/design-failure-detection/), [leader election](/teach/systems/design-leader-election/) and [unique IDs](/teach/systems/design-a-unique-id-generator/).

## How to practise

Take any classic question and name its patterns before you draw. Ticketmaster is contention plus read scaling. YouTube is large files plus long-running tasks. WhatsApp is real-time updates. Hello Interview's worked answers for [Ticketmaster](https://www.hellointerview.com/learn/system-design/problem-breakdowns/ticketmaster), [YouTube](https://www.hellointerview.com/learn/system-design/problem-breakdowns/youtube) and [WhatsApp](https://www.hellointerview.com/learn/system-design/problem-breakdowns/whatsapp) are good for checking yourself afterwards.

Then ask my favourite question of each design: what breaks first? The answer is nearly always one of the eight.

**With AI on the table.** An assistant will draw all eight patterns into one diagram if you let it. I ask the candidate which ones this question needs, and to delete the rest.

If you want to practise a design round out loud, I run system design mock interviews through [IGotAnOffer](https://igotanoffer.com/en/coach/rik). The books I recommend are on the [book list](/teach/books/), and the coding version of this page is [here](/posts/coding-interview-patterns/).

## References

- Hello Interview, System Design Interview Patterns (overview): https://www.hellointerview.com/learn/system-design/in-a-hurry/patterns
- Hello Interview, Scaling Reads: https://www.hellointerview.com/learn/system-design/patterns/scaling-reads
- Hello Interview, Scaling Writes: https://www.hellointerview.com/learn/system-design/patterns/scaling-writes
- Hello Interview, Real-time Updates: https://www.hellointerview.com/learn/system-design/patterns/realtime-updates
- Hello Interview, Dealing with Contention: https://www.hellointerview.com/learn/system-design/patterns/dealing-with-contention
- Hello Interview, Multi-step Processes: https://www.hellointerview.com/learn/system-design/patterns/multi-step-processes
- Hello Interview, Managing Long Running Tasks: https://www.hellointerview.com/learn/system-design/patterns/long-running-tasks
- Hello Interview, Handling Large Blobs: https://www.hellointerview.com/learn/system-design/patterns/large-blobs
- Hello Interview, Delivery Framework: https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery
- Microsoft, Azure Architecture Center, Cloud Design Patterns: https://learn.microsoft.com/en-us/azure/architecture/patterns/
- Donne Martin, The System Design Primer: https://github.com/donnemartin/system-design-primer
- ByteByteGo, A Framework For System Design Interviews: https://bytebytego.com/courses/system-design-interview/a-framework-for-system-design-interviews
- Design Gurus, Grokking the System Design Interview: https://www.designgurus.io/course/grokking-the-system-design-interview
- My systems lessons on this site: [https://www.rik-kisnah.ai/teach/systems/](/teach/systems/)
- How to approach a system design question: [https://www.rik-kisnah.ai/teach/system-design-in-a-hurry/](/teach/system-design-in-a-hurry/)
