---
title: "How well do LLM based video summaries work?"
date: 2026-11-30T18:29:28+02:01
tags: [LLM, summary, video]
---

# How well do AI summaries work?

I wanted to figure out, how well the Gemini LLM does when summarizing content. As a test case I used the <a href="https://www.youtube.com/watch?v=67NBGbCGAE8">recording of my CIVI/CON keynote</a> on the three pillars of successful open source strategy, asked it to provide a blog post containing a summary of the talk in the tone of voice of my own blog. I also asked it to remove the final section about the relation of what I talked about to AI and instead write about the importance of building local capacity, capability and on investing long term.

The result is included below. Going from my leaky memory (did I mention that I'm not a fan of hearing my own voice on recordings?), it does cover the core narrative. It skips the interactive part with input from the audience. It only touches upon the related panel session after the talk. It added information that wasn't there initially - the link to AI being one, but the reference to licenses being the other one. Both fit the general discussion online but wasn't part of the particular talk.

I wonder what people who saw the keynote or watched the recording would have as feedback to the summary below. Looking back, me personally I clearly didn't take the time to do a writeup of the talk given. I guess I wouldn't take the summary at face value, though it is close enough to the real one for the decision on whether watching the talk is worth my time. Though doing a cross check with the title and speaker name only (omitting the specific video) was already enough information for the LLM to come up with a prediction close enough to the real talk.


## Notes on CIVI/CON 2026: The three pillars of a successful open source strategy

Back in September 2026, I had the pleasure of giving a keynote at CIVI/CON in Wuppertal—a conference bringing together municipalities, municipal utilities, and public sector actors to talk about resilient digital infrastructure, open source, and digital sovereignty.

Looking at the recording of my talk now (Die drei Säulen einer erfolgreichen Open-Source-Strategie), the core message is one that keeps coming up in almost every conversation I have outside the classic FOSS bubble.

When organisations—whether in the private sector or in public administration—start thinking about open source, their first instinct is almost always: "We need to publish our code on GitHub!"

To be fully honest: That is starting at the wrong end. Publishing code is the last step, not the first. If you want to build resilience and real digital sovereignty, you need to build your open source strategy on three pillars, and you need to build them in order.

### 1. Informed usage

Before you write a single line of code or think about publishing anything, look at what you are already using. Every modern software stack is built on open source components.

Informed usage means moving beyond just downloading packages or pulling container images blindly. It means understanding:

* Licenses and legal obligations (what are you actually allowed to do, and what does the license require of you?).
* Project health and governance (who maintains this project? Is there an active community behind it, or is it a single-vendor repository that could change its license tomorrow?).
* Security and supply chain (how are updates handled, and where do your dependencies come from?).

Without this foundation, you aren't doing open source—you are just consuming free-of-charge software without managing the operational risk.

### 2. Upstream first

Once you know what you rely on, the next logical step is participation. When you find a bug, need a feature, or adapt an existing tool to fit your requirements, resist the urge to maintain a private, internal fork forever.

Working upstream first means contributing your fixes, improvements, and documentation back to the original project. Why? Because maintaining your own patch set across updates is expensive and fragile. By collaborating upstream, you share the maintenance burden with the rest of the ecosystem. Even more importantly, you start building trust and technical influence inside the communities that build the infrastructure you depend on—whether that's an Apache project, a Linux distribution, or a shared municipal data platform.

### 3. Intentional publishing

Only after you have mastered informed usage and active upstream participation does it make sense to talk about publishing your own software under a free and open source license.

And when you do publish, do it intentionally. Simply dumping a repository over the fence and slapping a license file on it does not create an open source community—it just creates abandoned code. Intentional publishing requires thinking about governance, onboarding, documentation, and long-term stewardship from day one. In the public sector, initiatives like "Public Money, Public Code" set the right goal, but for that code to actually be reusable across municipalities, it needs the same community-building discipline that makes foundations like the ASF work.
Local capacity, capability building, and investing long-term

### Concluding remarks

During the talk—and in the panel discussion afterwards with Markus Beckedahl, Andreas Linneweber, and Sascha Götz—one point became especially clear: none of these three pillars work if you try to outsource your entire thinking.

Digital sovereignty cannot simply be bought off the shelf via a one-off procurement tender. If an organisation lacks internal technical literacy, it cannot evaluate upstream project health, it cannot steer external service providers effectively, and it cannot participate meaningfully in open communities. You have to build local capacity and in-house capabilities—giving your own people the time, training, and mandate to understand the stack, collaborate with peers, and make informed architectural decisions.

Just as importantly, this requires investing for the long term. Open source ecosystems are built on continuous maintenance, shared stewardship, and trust, not on short-lived project budgets that evaporate the moment a pilot phase ends. Whether through dedicated engineering time, funding upstream maintainers, or pooling resources across municipal IT providers, sustainable digital infrastructure means treating software as a living commons rather than a one-time purchase.

Digital sovereignty isn't about building everything yourself in isolation—that's autarky, not sovereignty. It's about having the internal capability to be an informed, active, and reliable participant in shared open ecosystems over the long haul.
