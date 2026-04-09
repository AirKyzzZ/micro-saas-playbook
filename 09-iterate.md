---
phase: 09
language: en
time_budget: 1 hour at day 30 (the decision session)
prerequisites: [06-launch, 08-measurement]
exit_criteria:
  - Day 30 decision made: KILL | PIVOT | SCALE | HOLD
  - Decision documented with data snapshot
  - Next actions scheduled
---

## Goal

At **day 30 post-launch**, make an unambiguous decision about the product's fate using the thresholds below. No debate, no sentimentality. The decision matrix produces one of four outcomes. Execute it.

## Inputs

- 30 days of data from PostHog dashboards (`08-measurement`)
- Stripe MRR + customer count
- Content score leaderboard
- This doc

## Day 30 thresholds table

All measurements taken at Day 30 after public launch. "Day 0" = the day the landing page + payment + Stripe go live (not the day you wrote the first line of code).

| Metric | Day 7 | Day 14 | Day 30 |
|---|---|---|---|
| **MRR** | — | ≥ €50 | ≥ **€300** |
| **Paying customers** | ≥ 1 | ≥ 5 | ≥ **20** |
| **Signup → paid conversion** | — | ≥ 2% | ≥ **3%** |
| **D7 retention (paid)** | — | — | ≥ **60%** |
| **Organic signups from content** | ≥ 10 | ≥ 50 | ≥ **200** |
| **Top video score (V1)** | — | ≥ 15 | ≥ **25** |
| **CAC payback (months)** | — | — | ≤ **3** |
| **Refund rate** | — | — | < **5%** |
| **Cash burn (cumulative)** | ≤ €50 | ≤ €100 | ≤ **€150** (hard cap) |

### How to read the table

- **Any ONE missed threshold:** review trigger. Look at the cluster of misses, think about pivot potential.
- **Any TWO missed thresholds:** kill trigger. Go directly to the decision matrix.
- **Cash burn breached:** auto-kill regardless of other numbers. Portfolio rule, not debatable.

## Decision matrix at day 30

Apply these in order. First match wins.

### KILL

**Condition:** MRR < €300 **AND** top video score < 20
**Interpretation:** neither the product nor the distribution are working. Nothing is pulling. Clean shutdown.
**Action:**
1. Go to `11-killswitch.md` immediately
2. Write postmortem within 72h using `templates/kill-postmortem.md`
3. Feed learnings back to `01-ideation`
4. Do not mourn

### PIVOT

**Condition:** MRR < €300 **BUT** top video score ≥ 25
**Interpretation:** distribution works (people watch and engage). Product doesn't convert. Either wrong ICP, wrong value prop, wrong price, or wrong activation.
**Action:**
1. Identify which funnel stage is broken (see `08-measurement` funnel dashboard):
   - `landing_pageview → signup_started` below 3%? → landing copy issue
   - `signup_completed → trial_activated` below 40%? → activation / UX issue
   - `trial_activated → subscription_started` below 20%? → price or value issue
2. Make ONE change (not five). Common pivots:
   - Narrower ICP (e.g., "AI dating coach" → "AI dating coach for shy guys 18-22")
   - Cheaper entry point (test €9/mo for 14 days if justified)
   - Different activation flow (shorter time to first value)
   - Different landing copy (same product, new angle)
3. **+14 days maximum** to re-run the 30-day measurement
4. **One pivot allowed.** If the second 14-day measurement still fails, KILL.

### SCALE

**Condition:** MRR ≥ €300 **AND** growth rate ≥ 20% week-over-week for the last 2 weeks
**Interpretation:** product + distribution are both working. Compound harder.
**Action:**
1. **2-3x content volume** for this product (more videos, more accounts, more platforms)
2. **Start a pricing experiment** — is there headroom to raise from €19 → €29?
3. **Double down on winning content formats** (top 3 by score become templates)
4. **Start first real retention experiment** — improve D7 retention (onboarding emails, activation prompts)
5. **Time allocation:** move to 70% of your time on this product for next 30 days (see `10-portfolio.md`)

### HOLD

**Condition:** MRR €300-€800 **BUT** flat growth (< 10% WoW)
**Interpretation:** the product has legs but isn't compounding. Hunt activation issues.
**Action:**
1. +14 days focused specifically on activation (trial → paid) and retention (D7 retention)
2. Run 1 activation experiment (shorter onboarding, forced first action, etc.)
3. Re-decide at day 44 using the same matrix
4. **Max 1 HOLD** — if a product is in HOLD twice consecutively, downgrade to KILL

## Edge cases (resolve before the decision session)

| Situation | Rule |
|---|---|
| MRR = exactly €300 at day 30 | counts as ≥ €300 (not kill) |
| D7 retention = 59% | counts as missed (< 60%) |
| Growth 19% WoW | not SCALE, re-evaluate at day 37 |
| Product has 20 paying customers but < €300 MRR | pricing is wrong; pivot trigger |
| Product has €500 MRR but only 10 customers | concentration risk; pivot the pricing to broaden base |
| Content score is 40 but conversions are 0 | attribution broken or UTMs stripped; fix tracking before deciding |
| You launched but didn't run content engine | not a valid day-30 measurement; reset day 0 to start of content |

## The €150 cash cap

Hard portfolio rule. Per product, in the first 30 days:

**Max cash spend: €150.** Includes domain, hosting, paid tools, paid traffic, content engine bills (if any), LLM API usage (if not covered by Claude Max subscription).

- Breach triggers **auto-kill**, regardless of other metrics
- This exists so a single product can never bleed the portfolio
- Track cumulative spend in a simple spreadsheet or in the product config

## Postmortem discipline (applies on KILL and sometimes on PIVOT)

Within 72 hours of the decision, fill in `templates/kill-postmortem.md`:

- What was the hypothesis at launch?
- What actually happened?
- Which of the thresholds failed?
- What was the top insight from user interviews?
- What was the top comment/criticism?
- Is there a next idea that inherits this learning?
- What would I do differently?

Feed the "next idea" back to `01-ideation.md`. The postmortem is the compounding mechanism; skipping it means every new product starts from scratch.

## Decision session template (use this)

Block 1 hour on day 30. Open the weekly review, the PostHog dashboards, Stripe, and this doc. Run through:

```markdown
## Product: [name] — Day 30 Decision

### Raw numbers
- MRR: €___
- Paying customers: ___
- Signup → paid: ___%
- D7 retention (paid): ___%
- Organic signups from content: ___
- Top video score: ___
- Cash burn: €___

### Threshold checks
- [ ] MRR ≥ €300
- [ ] Paying customers ≥ 20
- [ ] Signup → paid ≥ 3%
- [ ] D7 retention ≥ 60%
- [ ] Organic signups ≥ 200
- [ ] Top video score ≥ 25
- [ ] Refund rate < 5%
- [ ] Cash burn ≤ €150

### Missed thresholds: ___
### Decision: KILL | PIVOT | SCALE | HOLD
### Rationale (1-3 sentences):

### Next action:
[specific action by date]
```

File this in the product folder or the weekly review archive.

## Decision rules

- **The decision happens on day 30, not day 35.** Drift kills the discipline of the playbook.
- **Two threshold misses = kill.** Don't talk yourself out of it.
- **Cash cap breach = auto-kill.** Non-negotiable.
- **Only one PIVOT per product.** Not two.
- **SCALE triggers an immediate content volume increase,** not a week of deliberation.
- **KILL triggers the killswitch runbook same day.** Legal notices require timing.

## Tools & alternatives

| Task | Default | Alt |
|---|---|---|
| Dashboard viewing | PostHog | Stripe Dashboard, custom Notion |
| Decision log | Markdown in product folder | Notion database |
| Postmortem | `templates/kill-postmortem.md` | Blameless postmortem style |

## Templates used

- [templates/weekly-review.md](templates/weekly-review.md) (the Friday habit feeding this)
- [templates/kill-postmortem.md](templates/kill-postmortem.md) (on KILL)

## Exit criteria

- [ ] Day 30 decision session run
- [ ] Decision recorded: KILL | PIVOT | SCALE | HOLD
- [ ] Numbers snapshotted in product folder
- [ ] Next action scheduled (kill → `11-killswitch.md`, pivot → +14 days clock, scale → `10-portfolio.md` time reallocation)
