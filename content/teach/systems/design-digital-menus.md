---
title: "Design Digital Menus for a Restaurant Chain"
date: 2026-10-16T09:00:00-07:00
difficulty: "Medium-hard. Tiny data, huge fleet. The insight is that every change is known days ahead"
tags: ["Systems", "Configuration", "Rollouts", "CDN", "Offline", "Scheduling"]
summary: "A fast food chain wants the screens above every counter managed from head office. Menus and prices differ by store, and promotions start and stop on the minute. Resolve each store's menu centrally, ship it early as an immutable release with its own timeline, and let the screen switch on its local clock so the network is never on the critical path."
mermaid: true
draft: false
---

## The question

A fast food chain with restaurants all over the world wants screens above its counters instead of printed boards. Head office controls what they show, and the result has to look attractive. Stores do not all sell the same things, and a burger can cost more in one town than in the next. Marketing also wants to book promotions in advance that run only for a set period, only in some regions, or both.

Every sentence of that prompt is a requirement. Candidates lose marks by quietly striking one out, usually the scheduled promotions, because it looks like extra work. It is in fact the sentence that makes the design easy.

## Explain it to a ten-year-old

A school has a notice board in every classroom. The head teacher does not run round the building at nine o'clock changing them all. On Friday she prints next week's notices for each classroom, with a small timetable on top: "Monday morning show this one, Monday lunch show that one". Each envelope is delivered days early. Every classroom has a clock, and the class monitor swaps the notices when the clock says so. If the corridor is flooded and nobody can deliver anything, the monitor still has the envelope and still swaps on time. And if a new envelope turns out to have a mistake, the monitor still has last week's in the drawer.

```mermaid
flowchart TB
  ed[Editors] --> db[(Config database<br/>items, price rules, promotions)]
  db --> res[Resolver and validator<br/>one manifest per store]
  res --> rel[(Release store<br/>immutable, named by hash)]
  rel --> roll[Rollout controller<br/>waves and rollback]
  rel --> cdn[CDN]
  cdn -- pull --> player[Store player<br/>last 3 releases on disk]
  player --> screen[Screen<br/>switches on local clock]
  player -- heartbeat --> roll
  style player fill:#fed7aa,stroke:#ea580c
```

## The trick

Ask one question: how far ahead are price and promotion changes known? The answer is days. Nobody changes the price of a burger without warning in the middle of lunch.

So the design is not about speed. It is about never being wrong. Work out each store's complete menu on the server. Ship it at least a day early as an immutable release that contains a timeline: breakfast ends at 10:30, the promotion starts on Monday at midnight and ends on Sunday. The screen makes the switch on its own clock. At the moment of the change, no request is made. Head office can be down for hours and no screen notices.

## The steps

1. **Ask five questions.** How many stores and screens, in how many countries? How far ahead are changes known? Display only, or ordering too? Is the till the source of truth for price? What do we control in the store: the player, the network? Working answers: 40,000 stores with 4 screens each, in more than a hundred countries. A week of notice. Display only. The till owns the price, and a screen must never show a price lower than the till charges. We own a small player box behind each screen, on a store network that only allows outbound calls and is sometimes down.

2. **Write the hard parts as a checklist.** Per-store truth: rules stack from brand to country to region to store. Time: breakfast, lunch and dinner menus and promotions switch at exact local times, in every time zone, even offline. Never blank, never wrong: a stale menu is tolerable for hours, a wrong price is not. Safe change across 160,000 screens: one bad publish must not reach every store. Large media on thin links. Tell the interviewer you will come back to this list twice, then do.

3. **Requirements with numbers.** Central editing with draft, preview, approve and publish. Layered price and availability overrides. Promotions scoped by time and by region or store set. A screen shows a valid menu 99.99% of opening hours and survives days offline. A scheduled switch happens within five seconds of its local time, with or without the network. A planned change reaches every store at least 24 hours before it takes effect. Rollback for a region in under five minutes.

4. **Numbers, each ending in a decision.**

   | Number | Arithmetic | Decision |
   |---|---|---|
   | Screens | 40,000 stores × 4 = 160,000 | Fleet management is the scale problem, not requests per second |
   | Version checks | 160,000 ÷ 300 s ≈ 530 a second | Trivial for a CDN. Poll every five minutes with jitter |
   | Price data | Stored as overrides, well under a million rows | One relational database, no sharding |
   | One store's menu | 300 items × 200 bytes ≈ 60 KB | Ship the whole menu every time, no deltas |
   | Publish | 40,000 manifests × 50 ms = 2,000 CPU-seconds | A hundred workers finish in about 20 seconds, so re-resolve everything |
   | Media | A couple of hundred megabytes per store, mostly shared | Files named by content hash, downloaded once, days ahead |

5. **Entities.** Item. Price rule (scope, item, price, valid from and to). Promotion (items, price or badge, scope, start and end in local time). Meal-period schedule per store. Layout template per screen role. Asset, named by its hash. Store (region, time zone, locale). Screen. **Release**: immutable, with one manifest per store. Rollout: a release, its waves and its state.

6. **API.** Editors: `PUT /price-rules`, `PUT /promotions`, `POST /releases` to build and validate, `POST /releases/{id}/approve`, `POST /rollouts`, `POST /rollouts/{id}/rollback`. Players: `GET /stores/{id}/current` returns a release id and manifest hash, cached for a minute and usually answered with 304 through an ETag. `GET /manifests/{hash}` and `GET /assets/{hash}` are immutable and cached for a year. `POST /heartbeat` reports the release applied, the releases on disk, whether rendering is healthy, the clock offset and free disk.

7. **Walk one price change.** An editor sets a regional price for next Monday as a draft. On publish, the resolver builds a manifest for every affected store: items sold, final prices, layout per screen role, and a timeline for the next 14 days. The validator checks the schema, compares prices with last week's bounds, checks every item has an image, and renders the manifest in a headless player so the approver sees a screenshot of the real screen. Once approved, the rollout controller moves the `current` pointer for the canary stores. Players poll, see a new hash, download what they lack, verify hashes, write to disk and report ready. On Monday at midnight, local time, each player applies the price from its timeline.

8. **Decision one: resolve on the server.** If the player computed prices from layers, the pricing logic would live on 160,000 devices running several software versions, a rule change would be a fleet software update, and no preview could be exact. Resolving centrally costs a fan-out of 40,000 small files per publish, which is twenty seconds of work. One exception: time is resolved on the player. The server cannot be present at 10:30 in 40,000 stores. The timeline can.

9. **Decision two: pull, not push.** Pull works through outbound-only store firewalls, needs no open connection per screen, and a CDN absorbs it. Push is faster, but holds 160,000 connections open for something that happens a few times a week. Because releases arrive a day early, speed buys nothing. Add a push channel only for the rare emergency, such as an item recall.

10. **Deep dive: exact switches while offline.** The risk is the player's clock. Sync it by NTP, compare it with the `Date` header on every poll, report the offset in the heartbeat and alarm above 30 seconds. A promotion has a hard end: once past it, the player shows the regular price even if it has heard nothing for days. If the timeline runs out after two weeks offline, fall back to the base menu with no promotions.

11. **Deep dive: a bad release.** Before: validation and the rendered preview. During: 1% of stores in a region for ten minutes, then 10%, 50%, 100%, advancing only while "render ok" stays high and no price is out of bounds. After: rollback is a pointer flip to the previous release, which every player still has on disk, so it takes one poll interval and no download. The player protects itself as well: if a new release fails to render, it reverts locally and reports.

12. **Deep dive: never blank, and never different from the till.** The player keeps the last three good releases, a watchdog restarts the renderer, and on a corrupt disk it shows a built-in static menu without prices. For the till, both systems read the same price rules and the same release id. Each reports the id it is running. A mismatch in a store raises an alert and the screen hides the affected prices. Showing no price is better than showing a wrong one.

## In GPU infrastructure

Swap "store" for "host" and "menu" for "firmware and configuration" and this is how I want fleet configuration delivered. Resolve what each host should run centrally, so one service holds the logic and you can inspect the exact result before it ships. Publish it as an immutable artefact named by its hash. Let the host agent pull it, stage it, and apply it at a set moment, such as the next reboot or the next time the host is idle. Keep the previous version on disk so rollback is a pointer flip. And read the heartbeat, which says what each machine actually applied, because the control plane's opinion and the fleet's reality always differ a little. The lesson for a control plane is the same in both places: if it is down for an hour, nothing that is already running should notice.

## What I am listening for

- Whether you ask how far ahead changes are known. Everything good in this design follows from the answer.
- Whether every line of the prompt survives into your requirements.
- Whether time is resolved on the device and everything else on the server, with a reason for each.
- Whether rollback needs a download. If it does, it is not a rollback, it is another deployment.
- Whether "never wrong" beats "always fresh". A one-minute freshness target solves a problem nobody has.
- Whether the picture is small. Nine boxes and two plane labels beat twelve boxes drawn freehand.

{{< remember >}}
- **Changes are known days ahead.** Ship early, switch on the local clock.
- **Resolve on the server, schedule on the player.** Logic in one place, time in 40,000.
- **Releases are immutable and named by hash.** Only the small pointer moves.
- **Pull through a CDN.** Push only for emergencies.
- **Keep three releases on disk.** Rollback is a pointer flip, and the screen is never blank.
{{< /remember >}}

**With AI on the table.** A model can draft artwork and translations, catch the price typed as 0.39 that should be 3.90, and check screenshots for clipped text. It blocks and asks. It does not set prices or approve a rollout. So I ask which of those checks you would let stop a publish on its own, and how you would prove it was right before you gave it that power.

## Go deeper

- [ETag](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/ETag), how a cheap "has it changed?" poll works.
- [Content-addressable storage](https://en.wikipedia.org/wiki/Content-addressable_storage), why a file named by its hash can never be stale.
- [tz database](https://en.wikipedia.org/wiki/Tz_database), the time zone rules a local timeline depends on.
- [Design a Safe Deployment System](/teach/systems/design-a-safe-deployment-system/), the wave and rollback logic in general form.
