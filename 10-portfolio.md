---
phase: 10
language: en
time_budget: 30 min per week + reallocation reviews monthly
prerequisites: [09-iterate]
exit_criteria:
  - ≤ 3 active products at any time
  - Time allocation respecting 70/20/10
  - Weekly portfolio review running
---

## Goal

Run the portfolio as a system, not as a collection. The portfolio is what makes the "kill fast" rule sustainable — each individual loss is small, but the pipeline compounds across products. This doc is how you keep the system healthy.

## Inputs

- Active product list (anything post-launch, pre-kill)
- Weekly review history (from `templates/weekly-review.md`)
- Day 30 decisions (from `09-iterate.md`)

## The core constraints

### 3-product limit

**Maximum 3 "live" products at any time.**

Why:
- Context-switching tax is the solo founder's biggest killer
- 3 × (customer support + bug fixes + content experiments + weekly review) already fills a week
- Beyond 3, quality drops below the threshold that justifies running any of them

**What counts as "live":**
- Any product accepting new signups
- Any product with active customers (post-kill grace period excluded)
- Any product running a pricing or content experiment

**What doesn't count as "live":**
- Parked / killed products (redirect only)
- Products in validation (not yet launched)
- Archived products

### 70/20/10 time allocation

Your weekly hours are split:

| Bucket | % | What it covers |
|---|---|---|
| **Top MRR product** | 70% | Support, content, experiments, retention work, bug fixes |
| **Newest experiment** | 20% | Whatever product is in days 1-30 post-launch |
| **Content engine + playbook** | 10% | Pipeline improvements, playbook updates, new templates |

Why:
- 70% on the winner because that's where marginal time yields marginal MRR
- 20% on the newest because it's the highest-variance bet
- 10% on the system because the system compounds across all products

Revisit allocation every month. A month where you spent 50% on the newest product is a sign of shiny-object syndrome.

### Throughput target

**1 new product launched per calendar month = 12 per year.**

Expected base rate (solo, B2C, this playbook):

- ~2/12 hit (> €1k MRR)
- ~3/12 mild (€300-€1k MRR)
- ~7/12 killed (< €300 at day 30)

Plan for the kills. If you're not killing 5+ products per year, your filter (`01-ideation` anti-patterns) is too loose.

### Archive rule

**60 days of no activity on a parked product → permanently archive.**

"No activity" means:
- No new signups in 60 days, AND
- No support requests, AND
- No content engine posts for the product

Archiving = DNS redirect to the portfolio landing page, Stripe subscriptions cancelled, assets moved to cold storage.

## Weekly portfolio review (Friday, 30 min)

Uses `templates/weekly-review.md`. Covers:

### 1. Snapshot (5 min)

- Total portfolio MRR
- Per-product MRR
- Top mover (positive or negative)

### 2. Per-product check (5 min × 3 products = 15 min)

For each active product:
- MRR, trial→paid, D7 retention
- Day X of lifecycle (countdown to day 30)
- Any P0 issues
- Top video by score this week

### 3. Allocation check (5 min)

- Did I spend the planned 70/20/10 this week? If no, why?
- Any product I'm over-investing in beyond its tier? Pull back.
- Any product I'm under-investing in that's about to drop below thresholds?

### 4. Pipeline health (5 min)

- How many ideas in the backlog at score ≥ 20/30?
- Next validation slot: when and which idea?
- Any content engine issues (audio, posting, attribution)?

## Cross-promotion between products

When a product graduates to SCALE (≥ €300 MRR, growing), its audience becomes the pre-launch engine for the next product.

### The cross-promo flow

1. Winning product has N engaged users + M TikTok followers
2. Next product enters `02-validation` — instead of paid traffic or cold content, cross-promote from the winner
3. Day -7 of the new launch: "Hey, we made something new" email + in-app banner from winner to winner's users
4. Day 0: organic post from winning product's TikTok accounts featuring the new product
5. This is the cheapest distribution boost in the playbook

Constraint: cross-promo ≤ 1 per month, or you train your audience to tune out announcements.

## Portfolio-level experiments

Some experiments run across all products, not per-product:

- **Content engine improvements** — e.g., test Kokoro TTS vs Edge TTS across 2 products simultaneously
- **Attribution method changes** — e.g., add a click-redirect layer across all products
- **Legal pack updates** — push a CGV revision to all products at once
- **Pricing floor changes** — e.g., raise floor from €19 to €25 for new products only

These are tracked in the portfolio review, not per-product reviews.

## When to break the rules

### Running 4 products temporarily

Allowed only when:
- 2 products are in SCALE (≥ €1k MRR each, low maintenance)
- You're launching the 4th as a strictly controlled experiment
- You commit to archiving the weakest of the 4 within 30 days

Default no.

### Skipping a month's new launch

Allowed when:
- Top MRR product is in a growth sprint and needs all focus
- Content engine has a critical upgrade in progress
- Legal or tax filings take priority

Max 2 skipped months in a row. Beyond that, the playbook is on hold and you're not running the system anymore.

### Running 2 experiments on the same product

Rare. Only for:
- One pricing experiment + one content experiment simultaneously (different funnels)
- Never two pricing or two content experiments in parallel (attribution hell)

## Product lifecycle states

Every product is in exactly one state. Transitions are explicit.

| State | Definition | Next possible states |
|---|---|---|
| **BACKLOG** | Idea in `templates/idea-backlog.md`, not yet validated | VALIDATING, DROPPED |
| **VALIDATING** | In L1/L2/L3 (`02-validation`) | BUILDING, DROPPED |
| **BUILDING** | In `04-mvp`, weekend in progress | LAUNCHED, DROPPED |
| **LAUNCHED** | Public, collecting data, days 1-30 | SCALE, HOLD, PIVOT, KILLED |
| **SCALE** | Day 30+ with MRR ≥ €300 growing | LAUNCHED (if drops), HOLD, KILLED |
| **HOLD** | Day 30+ with MRR €300-€800 flat | LAUNCHED, SCALE, KILLED |
| **PIVOT** | Day 30 PIVOT decision, +14 day clock | LAUNCHED (re-enter), KILLED |
| **PARKED** | Kill decision made, running down notice period | ARCHIVED |
| **ARCHIVED** | Permanently closed | (terminal) |
| **DROPPED** | Abandoned before launch | (terminal) |

Keep the current state of each product visible on the weekly review.

## Decision rules

- **Max 3 live products.** Not 4. Not 2 + "one I'm testing".
- **Time allocation 70/20/10.** Deviation > 2 weeks = course correct.
- **1 launch per month target.** If you're not launching, you're not learning fast enough.
- **60-day archive rule.** Dead products don't clutter the dashboard.
- **Cross-promo ≤ 1 per month.** Otherwise the audience tunes out.
- **Backlog must stay ≥ 3 ready-to-validate ideas.** If it drops below, ideation is the bottleneck.

## Anti-patterns at the portfolio level

- ❌ **Keeping a dead product alive because "it has a few loyal users".** Refund them, migrate them, move on. 10 loyal users is not a business.
- ❌ **Launching a new product while a current one is in P0 fire.** Fix the fire first.
- ❌ **Confusing personal attachment with business signal.** Your favorite product is not necessarily the one with MRR.
- ❌ **Parallel rewrites.** If 2 products share code you'd want to refactor, do it in 10% time across 4 weeks, not in one massive rewrite.
- ❌ **Over-sharing infra between products.** A little sharing is good (content engine, legal templates). Shared codebase is a trap (one bug breaks everything).

## Tools & alternatives

| Task | Default | Alt |
|---|---|---|
| Portfolio dashboard | PostHog portfolio view | Notion database with custom views |
| State tracking | Weekly review file | Linear project, GitHub Project board |
| Cross-promo execution | Manual email + social post | Automated via Postiz + Resend |

## Templates used

- [templates/weekly-review.md](templates/weekly-review.md) — the ritual
- [templates/idea-backlog.md](templates/idea-backlog.md) — what feeds the 1-launch-per-month cadence

## Exit criteria

- [ ] Current portfolio count ≤ 3 live products
- [ ] Time allocation for this week matches 70/20/10 (or justified deviation logged)
- [ ] Backlog has ≥ 3 ideas scored ≥ 20/30
- [ ] Weekly review completed
- [ ] Next month's launch candidate identified
