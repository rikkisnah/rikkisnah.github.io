---
title: "Muse Is the Future: Why I Am Watching Meta's Underdog"
date: 2026-11-29T08:00:00-08:00
draft: false
tags: ["AI", "AI Agents", "Meta", "Muse", "Muse Code", "Developer Tools", "Engineering"]
summary: "Meta's Muse is late to a race ChatGPT and Claude have led for years. I still think it is where personal AI is going: Meta has the infrastructure, the talent, the software and 3.64 billion daily users, and it is building the agent the right way."
images:
  - /posts/dont-sleep-on-muse-metas-underdog/room-of-its-own.png
---

![A person sends a request from a phone to a friendly agent working at a desk inside a small room floating in the clouds, while a guard at the door checks what goes out](/posts/dont-sleep-on-muse-metas-underdog/room-of-its-own.png)

*1,705 words · 9 min read*

*Disclaimer: This post reflects my personal views and does not represent the views of my employer or my community.*

*Caveat: This was written with research assistance from AI tools, but I curated the content, edited the draft, and cross-checked the references. Originality.ai rates this post as most likely human-written (less than 10% AI).*

*Image: The illustration above is AI-generated. The diagrams and the terminal image in this post were created with Claude Code (Claude Fable 5.2). The Secure VM diagram is my simplified reading of Meta's public description, not an official Meta diagram.*

Anyone using AI in the industry has dabbled with or used ChatGPT (Codex) and Claude. Almost nobody uses Muse. I was in the same camp until a few weeks ago (most of my days at work and at home are focused on using multi-agents via Claude and ChatGPT). But after going to Muse, I got “mused” - it just blew my mind, especially when I went deep into it during Thanksgiving (I am not very social by nature - I'd rather eat and let my wife handle the hosting - while I lock myself in my home office tinkering around with code and hardware).

After setting up Muse and Muse Code on my phone and my home Linux server, I got in the Muse zone and followed the usual nerdy impetus - I purchased a $50 gadget to have a physical agent on Muse. I realized Meta got it right: to win the AI race, you need four precepts: infrastructure, talent, software, and scale. Today, the other labs have two or three. Meta has all four and is building the agent the right way.

## The new kid in town

OpenAI (one of the earlier labs that wowed the world and socialized AI) introduced [ChatGPT](https://openai.com/index/chatgpt/) in November 2022. Anthropic - founded by ex-OpenAI members, and fresh from a [historic IPO](https://www.staradvertiser.com/2026/11/19/breaking-news/anthropic-raises-record-81-3b-in-ipo-at-1-5t-valuation/) - introduced [Claude](https://www.anthropic.com/news/introducing-claude) in March 2023. Meta Superintelligence Labs (MSL), led by Alexandr Wang - [handpicked and hired by Mark Zuckerberg](https://fortune.com/2025/06/30/mark-zuckerberg-overhauled-meta-ai-org-superintelligence-alexandr-wang/) to lead the lab - shipped its first model, [Muse Spark](https://about.fb.com/news/2026/04/introducing-muse-spark-meta-superintelligence-labs/), on April 8, 2026.

A bit on the names - they take some getting used to, as with OpenAI and Anthropic models.

Muse Spark is the model, and Muse Code is a coding agent for the terminal - [released in beta on August 5](https://research.meta.ai/blog/introducing-muse-code-and-muse-spark-1-2). Muse, the personal agent that does tasks for you, was [launched in the US on September 8](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/) (that agent is the one that made me fall in love with the platform - to be honest, I live within Meta platforms - Facebook, Threads, Instagram, WhatsApp - so it fit nicely for me). Three weeks ago, Muse Ember - the small and cheap model - [was released](https://techcrunch.com/2026/11/09/meta-releases-muse-ember-a-new-lightweight-model-for-agent-execution/). Look at the timeline - Meta did what other labs took years to do - within eight months. All this speaks highly of the execution and velocity of Mark Zuckerberg at Meta. It also speaks highly of the engineering geniuses in this competitive landscape.

## Doing it the right way - the Meta way

An agent that reads your email and spends your money needs security in its development and construction. Meta provides a [Muse Secure VM](https://muse.ai/) - “a persistent, isolated Linux computer with a full browser”. The VM (virtual machine) is a computer that runs as software in Meta’s data center, and the agent works there, not on your phone or laptop. The cost of the infrastructure is on Meta and not on the customer.

**Explain it to a ten-year-old.** Muse gets its own locked workshop. It can make a mess in there, but the mess cannot walk into your bedroom. A guard at the door checks everything that leaves.

The guard’s name is Sentinel, a second agent kept apart from Muse. The security paradigm is that nothing Muse does reaches the internet unless it has been blessed by Sentinel. Muse uses your password without seeing it. It asks before sending an email or making a purchase and, more importantly, keeps an audit trail. I used it recently to get my DMV work done at WA DOL and sold off my old Camry via CarFax seamlessly. It calls for you to find docs - it is damn impressive.

![A room of its own: you ask Muse from WhatsApp or the Muse app, the agent works inside a private Muse Secure VM with its own browser, and a guard called Sentinel checks everything that goes out to the internet](/posts/dont-sleep-on-muse-metas-underdog/lead.png)

*The same idea as a diagram: you, the Secure VM, Sentinel at the door, and the internet.*

What I liked about Meta’s approach to Muse is the design transparency (in the past, like many engineers, I used Meta whitepapers and blogs as foundations for my work in distributed systems and GPUs / RDMA at scale - the engineering community at Meta has a very strong adherence to open source, unlike other labs - which resonates clearly with me). They did the same with [Muse development](https://muse.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse).

Back to the design of the VM: Meta states the limitation of the VM openly. The VM does not stop Meta from accessing data when necessary to support, secure or operate the service. Their next step is a Confidential VM, encrypted with a key that only the user holds. This is on their public roadmap. I love that they are very transparent about this publicly.

## Scale: Meta has the biggest user base in the world

A good model with zero users is a research paper gathering dust in the library. Meta’s ecosystem of apps - Facebook, Instagram, WhatsApp, and Messenger - averaged about [3.6 billion daily active people](https://investor.atmeta.com/investor-news/press-release-details/2026/Meta-Reports-Third-Quarter-2026-Results/default.aspx) in September 2026 - about 44% of the world population!

WhatsApp - you can talk to Muse in WhatsApp, and it connects to Instagram and Facebook - my wife and I used it to order a turkey at Costco and invite our friends over - it worked! The turkey was great, friends were invited, we had a good time, and it was seamless! In October, only six weeks after it launched, Muse had passed [10 million accounts](https://www.ksat.com/business/2026/10/21/meta-q3-revenue-tops-estimates-and-zuckerberg-says-muse-accounts-have-topped-10-million/) - that was one of the reasons I wanted to get on that wagon, and I now understand why - it made my turkey experience worth it via Muse!

I have not dabbled with it yet, but my buds told me that Meta AI works on Ray-Ban Meta glasses, and it runs on the Muse Spark model. At Connect, the Meta tech gathering, they announced the Muse agent is [coming to AI glasses](https://www.meta.com/blog/meta-connect-2026-everything-we-announced/). Meta is doing what I call physical AI. They have the hardware, scale, and the lab in their ecosystem. And they are moving fast.

## Infrastructure and talent - the duo that goes hand in hand

I have worked on HPC and GPU clusters for nearly a decade now (even before AI became a thing). I know what feeds into a model from a first-principles breakdown. Meta, with its huge capital, has guided to $135-$145 billion in capital spending for 2026, with AI infra at the center of it. Not many companies in the US can write that check and not cause Wall Street to start growling. And even fewer can convert that into data centers.

Also, it built MSL from scratch, and within eight months of its first model, it reached a level comparable to longer-tenured labs such as OpenAI and Anthropic.

The recipe for this: Talent, Strategy, Compute, Resiliency, Vision, and Velocity. Meta has shown this holds true for AI infra building and AI products. This is how you win the AI race and not become a blip in history.

## Software: the developer door is open

The fourth precept is software, and this is where I spent most of my Thanksgiving hours. The Meta Model API takes a few lines. Set your key as `MODEL_API_KEY` and call the Responses endpoint:

```bash
# not run
curl -sS -X POST "https://api.meta.ai/v1/responses" \
  -H "Authorization: Bearer $MODEL_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"muse-ember-1.0","input":"Explain RDMA to a ten-year-old."}'
```

[Muse Ember](https://dev.meta.ai/models/muse-ember) costs $0.10 per million input tokens and $0.50 per million output tokens.

[Muse Code](https://dev.meta.ai/docs/muse-code) installs with one line (`curl -fsSL https://dev.meta.ai/install.sh | bash`), and this part I have run on my home Linux server. I wrote a small GPU health function with two bugs and two failing tests, then gave Muse Code one command:

```bash
# run on my machine, Muse Code 1.4.25
muse exec --workspace ~/muse-demo --reasoning-effort low \
  "fix the failing tests in this folder and run them again with python3 -m unittest"
```

![Muse Code fixing two failing tests in 19 seconds](/posts/dont-sleep-on-muse-metas-underdog/muse-code-run.png)

*Output from my run, rendered as an image (path shortened, two startup lines trimmed).*

Nineteen seconds later both tests passed. The fix is the one I would have written:

```diff
 def healthy_fraction(nodes):
     """Return the fraction of GPU nodes that passed burn-in."""
+    if not nodes:
+        return 0.0
     passed = [n for n in nodes if n["status"] == "pass"]
-    return len(passed) / len(nodes) * 100
+    return len(passed) / len(nodes)
```

Muse Code also refused to load project plug-ins because I had not marked the folder as trusted. Careful by default, and smooth when it runs.

## My Thanksgiving gadget - Muse on a $50 device

The day after Thanksgiving I ordered an [AIPI Lite EVO](https://aipi.com/pages/aipi-lite-evo) to have a physical agent on Muse. It is a pocket-sized AI character device: an ESP32-S3 chip, a 128x128 color screen, a microphone and a speaker, about 31 grams without its battery. It cost me $52.99 with shipping, and it lands this week.

![AIPI Lite EVO in black and white, side by side](/posts/dont-sleep-on-muse-metas-underdog/aipi-lite-evo.webp)

*Photo: AIPI product image of the Lite EVO, from [muse.aipi.com](https://muse.aipi.com/). Copyright AIPI. It shows the stock AIPI screen, not Muse. I ordered the black one.*

AIPI packages Meta's open-source Muse Gadgets firmware for the device (AIPI is not affiliated with Meta) and backs up the stock system first. The [setup](https://muse.aipi.com/) is four steps:

![Putting Muse on the AIPI Lite EVO in four steps: generate a token on a computer, connect over USB-C, add the device in the Muse phone app, then join Wi-Fi and talk](/posts/dont-sleep-on-muse-metas-underdog/aipi-muse-setup.png)

1. Open gadgets.muse.ai in Chrome or Edge and generate a token.
2. Plug in the AIPI with a USB-C data cable, paste the token, click Connect.
3. In the Muse phone app, turn on Developer mode and add the device.
4. Join a 2.4 GHz Wi-Fi network, hold the right button, talk, let go.

A $50 hobby board can run Meta's agent because the firmware is open. I will write a follow-up with the conversations once it is on my desk.

## Why I think Muse is the future

Muse still has some runway to cover compared to its competition. The models are young, and it was launched in a short span of time, in the US only. Trust has to be earned. It is very obvious that Meta is doing it the right way, without the fanfare of public stunts that other labs are doing - sure and steady, with strong engineering fundamentals.

While other labs are struggling to get the infra or capex, Meta has the scale, the lab, the capital, the users and a developer platform that has reach across all corners of the world. Billions of users are within the ecosystem, and an agent that links them all is a multiplier for many businesses. I am a living example - I spent a few days, while travelling between hunting and eating the turkeys, getting addicted, “musefied” and blown away by the Muse ecosystem.

The underdog (funny when I think of Meta as an underdog when they lead the social business world) won't remain so in AI models. I am quite sure that come next Thanksgiving, or even the incoming Christmas and New Year, you and I will be using Muse to do more things - for example, create a Santa tracker or modify the presents in real time.

Till the next muse…

## References

- OpenAI, ChatGPT announcement: https://openai.com/index/chatgpt/
- Anthropic, Claude announcement: https://www.anthropic.com/news/introducing-claude
- Reuters via Honolulu Star-Advertiser, Anthropic IPO (November 2026): https://www.staradvertiser.com/2026/11/19/breaking-news/anthropic-raises-record-81-3b-in-ipo-at-1-5t-valuation/
- Fortune, Meta Superintelligence Labs and Alexandr Wang (June 30, 2025): https://fortune.com/2025/06/30/mark-zuckerberg-overhauled-meta-ai-org-superintelligence-alexandr-wang/
- Meta Newsroom, "Introducing Muse Spark: MSL's First Model" (April 8, 2026): https://about.fb.com/news/2026/04/introducing-muse-spark-meta-superintelligence-labs/
- Meta, "Introducing Muse Code and Muse Spark 1.2" (August 5, 2026): https://research.meta.ai/blog/introducing-muse-code-and-muse-spark-1-2
- Meta Newsroom, "Introducing Muse" (September 8, 2026): https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/
- TechCrunch, Muse Ember release (November 9, 2026): https://techcrunch.com/2026/11/09/meta-releases-muse-ember-a-new-lightweight-model-for-agent-execution/
- Muse product page (Secure VM): https://muse.ai/
- Muse blog, security and safety approach (Sentinel, Meta access, Confidential VM): https://muse.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse
- Meta Q3 2026 results (daily active people, capex guidance): https://investor.atmeta.com/investor-news/press-release-details/2026/Meta-Reports-Third-Quarter-2026-Results/default.aspx
- AP via KSAT, Muse accounts top 10 million: https://www.ksat.com/business/2026/10/21/meta-q3-revenue-tops-estimates-and-zuckerberg-says-muse-accounts-have-topped-10-million/
- Meta, Connect 2026 recap (Muse on AI glasses): https://www.meta.com/blog/meta-connect-2026-everything-we-announced/
- Meta Model API overview and quickstart: https://dev.meta.ai/docs/overview and https://dev.meta.ai/docs/quickstart
- Muse Ember model page: https://dev.meta.ai/models/muse-ember
- Muse Code docs: https://dev.meta.ai/docs/muse-code
- AIPI Lite EVO: https://aipi.com/pages/aipi-lite-evo
- Muse on AIPI Lite and Lite EVO: https://muse.aipi.com/
