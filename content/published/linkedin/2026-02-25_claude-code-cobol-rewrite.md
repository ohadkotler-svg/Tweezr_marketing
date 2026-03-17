# Claude Code & the COBOL Rewrite Assumption

**Posted by:** Ohad Kotler
**Date:** ~2026-02-25 (1 day ago as of capture)
**Visibility:** Public

## Engagement

| Metric | Value |
|---|---|
| Impressions | 1,982 |
| Reactions | 28 (like, love, insightful) |
| Comments | 6 |
| Reposts | 3 |

## Post Content

Anthropic's Claude Code demo on modernizing a full COBOL codebase is genuinely impressive - and the market reaction shows how much appetite there is for a "rewrite is finally cheap" story.

Where my perspective differs is the problem definition.

Yes, migrating a core COBOL system is hard. And yes, AI can rewrite code far cheaper than consultants. But if the best programming language is becoming English, why are we still spending millions rewriting yellow spaghetti into blue spaghetti?

Because the default assumption is: legacy core → rewrite. And that assumption is usually the actual blocker.

In the banks and insurers we work with, the hardest part isn't COBOL-to-Java (or RPG to C#). It's that teams don't have a clear, deterministic view of what their system actually does: how journeys flow, where rules live, and what breaks when you change one. Furthermore automated re-write means the organization increasingly loses all knowledge (and control): a huge risk on its own.

That's why at Tweezr we start with evolution before code translation:

1. Create clarity and stability - a business-aligned, traceable view of the current system.
2. Make safe changes inside the existing core and deliver outcomes now.
3. Only then modernize the small fraction that truly deserves a rewrite, and do it using the know-how collected.

Claude Code is a huge accelerator for implementation - just not step one. If you're exploring how to move fast without committing to a multi-year rewrite, happy to compare notes in European Digital Finance Conference.

#Anthropic #ClaudeCode #COBOL #Mainframe #LegacySystems #Modernization #EDFC #EDFC26

---

## Comment Threads

### Thread 1: Paul Van den Berg (Ops engineer @ ING)

**Paul Van den Berg:**
> I think you are wrong. Cobol code is not spaghetti. They know pretty well what [it] does to other systems. Legacy is not the problem… people are.

*1 like*

**Ohad Kotler (reply):**
> I actually agree with you. The 'Spaghetti' refers to how tightly coupled and intertwined these systems are, not to the lack of knowledge itself. The other part of the challenge is that this knowledge is in people's heads, and hard to maintain when they retire.

*30 impressions on reply*

### Thread 2: Raam Roche (Senior Partner / Founder — Cyber Strategy & Data Transformation)

**Raam Roche:**
> Best specification language is English, English is far off from being the "best" programming language. Since there's no one best language. You always need the right tool for the job.

*1 like*

**Raam Roche (follow-up):**
> Sure thing Ohad totally get it. I may have over reacted since it could be interpreted as skip coding and use LLM to executable and it got me going

### Thread 3: Otto Walter (Retired DB2 DBA @ Tata Steel UK)

**Otto Walter:**
> That are a lot of wrong assumptions to sell a product. Generated rewrite always have too much overhead to be sure it does not fail. And you lost control of the flow. Mainframe is here a long time, but calling a z16 old is the same as calling a Ford old, as that is around also for a long time. But mainframe is not sexy, people do not want to learn the skill. Leaving all to AI is typically an argument for managers as they do not know anything about system design, and coding. They only know excel and cost per hour of a code writer and assume it is simple. A bank hired Indian people with 2 weeks Java who were sold as experienced high end coders, because they were cheaper per hour than native experienced programmers. That is like putting a person who has their driving license for a week and put it behind the wheel of a big truck. Java is a step back seen the readability of COBOL is much better.

---

## Takeaways

### What resonated
- **"Yellow spaghetti into blue spaghetti"** — sticky framing of the rewrite problem
- **"Evolution before translation"** — the 3-step framework landed clearly
- **Timely hook** — riding the Anthropic/Claude Code news cycle drove impressions

### Recurring objections surfaced
1. **"COBOL isn't the problem, people are"** — mainframe community is protective; our messaging should respect COBOL as a capable language, not position it as outdated
2. **"Don't dismiss coding for LLMs"** — technical audience pushes back on any hint that AI replaces developers
3. **"Too many wrong assumptions"** — some legacy insiders feel the framing oversimplifies; we need to be careful about generalizing legacy pain

### Messaging insights
- The audience **agrees with the problem definition** (lack of understanding, not COBOL itself) — this is our strongest angle
- Calling COBOL "spaghetti" triggered defensiveness — use "tightly coupled" or "intertwined" instead
- The **3-step evolution framework** (clarity → safe change → selective modernization) got no pushback — keep using it
- Framing AI as "accelerator for implementation, not step one" resonated

### Pillar alignment
- Primary: **Surgical Precision** (safe changes, impact visibility)
- Secondary: **Banking-Native Intelligence** (understanding what the system actually does)
