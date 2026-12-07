---
title: "Design a Video Sharing Platform"
date: 2026-10-12T09:00:00-07:00
difficulty: "Hard. The boxes are easy. The round is decided by what happens when a worker dies half way through a video"
tags: ["Systems", "Video", "Transcoding", "CDN", "Leases", "Outbox", "Retries"]
summary: "People upload huge files on bad networks and other people press play and expect a picture in two seconds. Upload straight to an object store, cut the video into chunks, encode every chunk as its own leased job, publish only when all of them are done, and let a CDN do the heavy lifting. Then show you know how each part fails."
mermaid: true
draft: false
---

## The question

Design a video sharing platform. A user can upload a video and publish it. Anyone can watch it, on any device, at a quality that adapts to their connection. Users can search by title, and they can like a video.

Half way through, the interviewer usually adds one more line: "a machine learning team needs every like". That late requirement is a test. Write it down the moment you hear it.

## Explain it to a ten-year-old

A film arrives at a cinema as one enormous reel. Nobody can carry it to every screen, so the cinema cuts it into short pieces and gives each piece to a different helper to copy in small, medium and large. Every helper writes their name and a time on a job sheet. If a helper wanders off, the sheet shows the time has run out and someone else takes the piece. The film goes on the listings only when every piece in every size is on the shelf. Then copies are sent to small cinemas near where people live, so nobody travels far to watch.

```mermaid
flowchart LR
  c[Creator] -- upload parts --> raw[(Raw object store)]
  raw --> plan[Coordinator<br/>split into chunks]
  plan --> jobs[(Job table<br/>state, lease, attempt)]
  jobs --> w[Transcode workers]
  w --> out[(Renditions store)]
  out --> cdn[CDN edge]
  cdn --> v[Viewer]
  plan -- all jobs done --> meta[(Video metadata<br/>READY)]
  style jobs fill:#fed7aa,stroke:#ea580c
```

## The trick

There are two systems here with opposite needs. Watching is read-heavy, latency-sensitive and almost entirely a CDN problem. Uploading is a slow, failure-prone batch pipeline. Keep them apart so that viewing never waits on processing.

Inside the pipeline, the trick is the job table. One row per chunk per rendition, with a state, a lease and an attempt number. The queue only carries keys. The bytes live in the object store. If you can say where the state lives, how a worker takes a lease, and what a late worker can and cannot do, you have answered the hardest question before it is asked.

## The steps

1. **Ask, then write "a user can" lines.** Upload and watch, or watch only? Is live streaming in scope? How many daily users and uploads? How fast must playback start? Is it global? Then write: a user can upload a large file on a bad network and publish it. A user can watch at an adaptive quality. A user can search by title and description. A user can like or unlike. Out of scope: live streams, recommendations, comments.

2. **Name the hard parts with numbers.** Playback starts in under two seconds and is available 99.99% of the time. A half-processed video is never published. An upload resumes after a dropped connection. A committed like always reaches its consumer, at least once. Under overload, playback wins over processing.

3. **Do the arithmetic, and end every line with "so we".** These are round interview numbers.
   - 100 million daily users at 10 plays each is a billion plays a day, about 12,000 a second. So metadata is cached and the video API is small and stateless.
   - A billion plays of five minutes each is about 3.5 million concurrent viewers. At 3 Mbps that is roughly 10 Tbps. So the CDN is the cost and the availability story. Even at a 95% hit ratio the origin still sees about half a terabit, so it needs an origin shield.
   - A million uploads a day at 500 MB is 500 TB a day. So clients upload straight to the object store with pre-signed multipart URLs, and API servers never touch the bytes.
   - The rendition ladder adds about 1.5 times the source, so storage grows by more than a petabyte a day. So raw files move to cold storage after processing.
   - A 10 minute video in 60 second chunks at 6 renditions is 60 jobs. A million videos is 60 million jobs a day, about 700 a second. So one job table handles it, and chunk length is a real decision: two-second chunks would be thirty times the load.

4. **Entities.**
   - **Video**: id, channel, title, description, visibility, status (UPLOADING, PROCESSING, READY, FAILED), manifest key.
   - **UploadSession**: upload id, video id, part size, parts received, expiry.
   - **TranscodeJob**: key is (video, chunk number, rendition). State is PENDING, LEASED, DONE or FAILED. Also attempt, lease owner, lease expiry, error class.
   - **Like**: key is (user, video), liked flag, version. A repeat like is a no-op.
   - **Outbox**: event id, key, payload. Written in the same transaction as the like.

5. **API, with real signatures.**

   ```text
   POST /v1/videos                        {title, description, visibility} -> {video_id, upload_id}
   POST /v1/uploads/{upload_id}/parts     {part_numbers} -> pre-signed PUT URLs
   POST /v1/uploads/{upload_id}/complete  {parts: [{n, etag}]} + Idempotency-Key -> 202 PROCESSING
   GET  /v1/videos/{video_id}             -> metadata, status, signed manifest URL
   GET  /v1/search?q=&cursor=             -> READY and public videos only
   PUT  /v1/videos/{video_id}/like        {liked: true|false}
   ```

   The like is a PUT so that a retry is harmless. The complete call carries an idempotency key so a second call returns the same answer.

6. **Walk one video through the design.** Create the video and get part URLs. PUT the parts to the raw store; a dropped part is re-sent alone. Call complete. The coordinator probes the file, splits it at keyframes into chunks of about a minute, and writes one PENDING row per chunk per rendition. Workers lease rows, encode, and write each segment to a deterministic key such as `renditions/{video}/{rendition}/{chunk}`. When the last required row is DONE, the coordinator writes the manifest and only then flips the video from PROCESSING to READY with a conditional update. The player fetches the manifest (HLS or DASH), starts on a low rung so the first frame lands fast, then adapts.

7. **Steer.** As soon as the picture is drawn, say: "Three areas concern me. A worker dying half way through a video. Retries, because a blanket retry policy turns one bad file into a fleet problem. And the like that must reach its consumer. Is there anything you would add?" Then lead. This one move is the difference between a senior answer and a staff answer.

8. **Deep dive: the lease.** Taking a job is one conditional write: set LEASED, owner to me, attempt plus one, expiry to now plus T, but only if the row is PENDING or its lease has expired. One worker wins. The worker heartbeats to extend the lease. Size T from the real p99 runtime of that job class plus a margin, never from a guess. The attempt number is a fencing token: every later write from the worker is conditional on the attempt still being its own. So a worker that was only paused, and wakes up after its job was given away, finds its DONE write refused. If it already wrote a segment, the key is deterministic and the content equivalent, so the new owner simply overwrites it.

9. **Deep dive: retries by failure class.** Lead with the class, not with "five retries and backoff".

   | Class | Example | Policy |
   |---|---|---|
   | Transient | crash, preempted machine, storage timeout | Retry anywhere, backoff with jitter, cap at 5, then dead-letter |
   | Resource | out of memory on a 4K chunk | Never the same shape twice. Bigger worker class, then split the chunk smaller |
   | Permanent | corrupt file, unsupported codec | Zero retries. Tell the creator why |
   | Poison | crashes every worker it touches | Quarantine after two different hosts |
   | Bad host | one host fails unrelated jobs | Drain the host. Do not charge the jobs an attempt |
   | Dependency down | storage throttling | Circuit breaker, pause leasing, fleet-wide retry budget |

   Count attempts per job and per video, so one two-hour file cannot eat the fleet. If only the 4K rendition fails, publish the rest and add 4K later.

10. **Deep dive: the like that must not be lost.** This is the dual-write problem. The like goes in a database and the event goes on a stream, and no database transaction covers both. Commit then publish loses the event if you crash in between. Retrying in the service does not help, because the process that would retry is the one that died. The fix is a transactional outbox: the like row and an outbox row commit together, and a relay publishes the outbox rows afterwards. Reading the database's change log (change data capture) gives the same guarantee without the extra write. Either way delivery is at least once, so the consumer removes duplicates by event id, and a version number keeps "like, unlike, like" in order. Never keep a like count as one hot row; aggregate it from the stream.

## The board

{{< excalidraw png="/teach/systems/video-platform-board.png" src="/teach/systems/video-platform-board.excalidraw" title="Video sharing platform: upload, transcode and playback" >}}

## In GPU infrastructure

A burn-in pipeline is this transcode pipeline with servers instead of video chunks. Each test on each host is a leased job with an attempt count, and the same failure classes apply. The one I learned the hard way is the lease that is shorter than a healthy job. I have seen a wrapper with an inner timeout far shorter than a normal diagnostic run stop healthy tests early and report good hardware as failed. The repair was to keep the lease, tie its length to the real test budget plus a few minutes for cleanup, and release it only if the ownership token still matched. The bad-host row is daily life too: when one machine fails many unrelated jobs, the machine is the problem, and it belongs in the repair queue from [the burn-in lesson](/teach/gpu-ai/design-a-burn-in-pipeline/), not in the retry loop.

## What I am listening for

- Whether you say where job state lives without being asked twice. "In the job table, the queue only carries keys" is the sentence.
- Whether the lease has a fencing token. A lease alone does not stop a paused worker from finishing late.
- Whether retries are split by failure class. Retrying an out-of-memory job on the same size of machine is the classic miss.
- Whether a requirement added mid-round goes on the board at once. I have watched the likes requirement vanish for half an hour.
- Whether you think out loud. Silence reads as stuck. Say the options you are weighing.
- Whether every number ends in a decision. A number with no "so we" is decoration.

{{< remember >}}
- **Two systems.** Playback is a CDN problem, upload is a batch pipeline. Never let one wait on the other.
- **One job row per chunk per rendition.** State, lease, attempt. The queue carries keys only.
- **Lease plus fencing token.** Size the lease from real runtimes and heartbeat it.
- **Retry by class.** Transient, resource, permanent, poison, bad host, dependency down.
- **Outbox for the like.** At least once, and the consumer removes duplicates.
{{< /remember >}}

**With AI on the table.** An assistant draws the upload path, the workers and the CDN in a minute. So I pause a worker for longer than its lease and ask what it is allowed to write when it wakes. Then I ask what the creator sees when one chunk of three thousand keeps failing. The picture is free now. The failure walk is what I am paying for.

## Go deeper

- [HTTP Live Streaming](https://en.wikipedia.org/wiki/HTTP_Live_Streaming), how a manifest and short segments make adaptive playback work.
- [Transactional outbox pattern](https://microservices.io/patterns/data/transactional-outbox.html), the fix for the dual write.
- [How to do distributed locking](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html), the clearest explanation of why a lease needs a fencing token.
- [Design a Distributed Job Scheduler](/teach/systems/design-a-distributed-job-scheduler/) and [Design an Object Store](/teach/systems/design-an-object-store/), the two lessons this one stands on.
