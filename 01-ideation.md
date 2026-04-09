---
phase: 01
language: en
time_budget: ~30 min per idea (continuous)
prerequisites: [00-foundation]
exit_criteria:
  - At least 1 idea with score ≥ 20/30
  - Idea added to templates/idea-backlog.md
---

## Goal

Produce a steady stream of scored, pre-filtered micro-SaaS ideas so that `02-validation.md` always has something to test. Quality bar: score ≥ 20/30 on the matrix below. Below that, don't even validate.

## Inputs

- Access to sources (Reddit, TikTok, Twitter, Indie Hackers, etc.)
- `templates/idea-backlog.md` to record candidates

## Steps

### 1. Source mining (20 min)

Rotate through these weekly. Pull one idea candidate from each.

| Source | What to look for | Where |
|---|---|---|
| **Reddit FR** | Frustrations, "someone should build X", "comment faire pour" | r/france, r/AskFrance, r/VieUniversitaire, r/conseiljuridique, niche subs |
| **TikTok comments** | "il existe une app pour ça ?", rage-comments on product pages | Niche creators' videos in your target audience |
| **Twitter/X FR** | Indie Hackers FR, #buildinpublic, rant threads | Lists curated around your audience |
| **Indie Hackers** | Public MRR stories — which products compound? | ih.com/products trending |
| **eproves, Product Hunt FR** | Recently launched things that are clearly broken or underserving a segment | |
| **Google Trends FR** | Rising queries in your niche area | trends.google.com/trends/explore?geo=FR |
| **App Store reviews (FR)** | 1-2 star reviews complaining about missing features | Competitor apps |
| **Your own life** | What did you spend 30+ minutes doing this week that AI could automate? | Friction log |
| **Kill postmortems** | Previous killed products have data about why they died — re-angle it | `templates/kill-postmortem.md` |

### 2. 30-second filter (5 min per candidate)

Before scoring, run this fast pre-check. Any NO = drop it.

- [ ] Can I explain the value in one sentence a 19-year-old understands?
- [ ] Does it have a clear "hook moment" that fits in a 15-second video?
- [ ] Is there an obvious "first value" a user can reach in < 90 seconds?
- [ ] Is there a willing buyer, not just an interested user?

### 3. Score the idea (5 min)

Use this 6-criteria matrix. Each criterion scored 1-5. **Total must be ≥ 20/30 to proceed to validation.**

| # | Criterion | 1 (bad) | 5 (great) |
|---|---|---|---|
| 1 | **AI-augmented value** | Same as a spreadsheet | Only possible with LLM, and obviously 10x over manual |
| 2 | **1-weekend buildable** | > 3 weekends | MVP = auth + 1 feature + payment in 16-20h |
| 3 | **Showable in 15s video** | Abstract SaaS dashboard | Visual before/after, chat demo, score reveal |
| 4 | **Pain level** | "Nice to have" | "I hate this every day / it costs me money" |
| 5 | **Willingness to pay** | Free alternative exists everywhere | Target pays €9-19/mo because no good FR alternative |
| 6 | **CAC via pipeline** | Niche requires paid ads | Audience lives on TikTok/Reels, content engine can reach them |

Record the score in `templates/idea-backlog.md` with a 1-line rationale per criterion.

### 4. Write the one-liner (2 min)

A killable idea needs a sentence this shape:

> **For** [tight ICP], **who** [frustrating situation], **ProductName** is **[category]** **that** [one-sentence value], **unlike** [alternative], **which** [gap].

Example (Rizzia):

> For French Gen Z guys on Tinder, who get ghosted after sending "salut ça va", **Rizzia** is an **AI dating coach** that **generates clever Tinder replies in their voice**, unlike **generic pickup line apps**, which **sound like bots**.

If you can't fill the template, the idea isn't sharp enough. Go back to source mining.

## Anti-patterns (auto-reject)

These are shapes that have repeatedly killed solo founders running this playbook. Do not negotiate on them.

- ❌ **Marketplaces** — need two sides, chicken-and-egg, years of work
- ❌ **Social networks** — network effects, impossible solo
- ❌ **B2B enterprise** — long sales cycles, relationships, can't be sold via a 15s video
- ❌ **Crypto / web3** — regulatory risk, payment rails incompatible with Stripe, audience mismatch
- ❌ **Anything > 1 weekend MVP** — if you can't ship the core flow in 16-20 hours, it's not a micro-SaaS
- ❌ **Human-loop ops** — any product where you personally have to do work per customer (manual moderation, support-heavy, services-masquerading-as-software)
- ❌ **Content farms** — duplicating another tool with AI wrapped around it and no distinct angle
- ❌ **"We need a community"** — Discord-first products require full-time management
- ❌ **Hardware or physical goods** — no
- ❌ **Anything requiring a founding team** — if your instinct says "I'd need a cofounder for this", it's out of scope

## French-specific angles (bonus multiplier)

Ideas that explicitly exploit the FR market gap vs US dominance are worth extra investment. Flag these in the backlog.

- Language: French nuance, register, formalité (vous/tu), regional slang
- Administration: CAF, Pôle Emploi, Ameli, impots.gouv, CPAM — tooling gaps around French bureaucracy
- Education: Parcoursup, mentions, BUT/BTS vocabulary, French curriculum
- Dating/social: cultural codes, FR-specific apps (Fruitz, happn)
- Work: auto-entrepreneur admin, SASU admin, TVA, URSSAF
- Consumer rights: FR consumer protection is unique and underexploited by software

US SaaS tools mostly ignore these. That's the moat.

## Decision rules

- **Score < 20/30 → drop.** Don't validate weak ideas. Time is scarcer than ideas.
- **Score 20-24 → validate at L1 only.** Desktop research, kill if no signal in 30 min.
- **Score 25-29 → validate at L2.** Landing page test.
- **Score 30 → validate at L3.** Pre-sale rule, charge before you build.
- **Idea-to-validation ratio target:** ≥ 5 ideas scored per 1 idea validated. If you're validating everything, your filter is broken.

## Tools & alternatives

| Task | Default | Alt |
|---|---|---|
| Source monitoring | Manual weekly sweep | Feedly + RSS for trending subs |
| Idea storage | `templates/idea-backlog.md` in git | Notion database, Airtable |
| Trend data | Google Trends | exploding-topics.com, glimpse.com |
| Competitor research | Manual | similarweb.com free tier |

## Templates used

- [templates/idea-backlog.md](templates/idea-backlog.md)

## Exit criteria

- [ ] At least 1 idea scored ≥ 20/30
- [ ] One-liner written per the Moore template
- [ ] Idea added to `templates/idea-backlog.md` with score breakdown
- [ ] Promoted to `02-validation.md` (or returned to source mining)
