---
phase: 02
language: en
time_budget: 2-8 hours per idea (L1 → L3)
prerequisites: [00-foundation, 01-ideation]
exit_criteria:
  - GO or NO-GO decision made within 48h of starting L2
  - Validation brief filed in templates/validation-brief.md
---

## Goal

Prove (or disprove) that people want the thing **before** writing production code. Three escalating levels of investment. Kill early and often. Pre-sell when the signal is strong enough.

## Inputs

- A scored idea (≥ 20/30 from `01-ideation.md`)
- Blank `templates/validation-brief.md`

## Steps

### Level 1 — Desktop research (30 minutes)

Budget: 30 min. Goal: confirm there is demonstrable demand **and** evidence that existing solutions are insufficient.

Check all 4 signals. **If any 2 are missing, drop the idea.**

| Signal | Source | What "pass" looks like |
|---|---|---|
| **Search intent** | Google Trends FR, Ubersuggest (FR) | Rising or stable trend over 12 months; ≥ 1k monthly searches on core keyword cluster |
| **Competitor gap** | Direct search + App Store + Product Hunt | ≥ 1 competitor exists (proof of demand) AND ≥ 1 competitor has ≤ 3-star avg reviews OR obviously bad UX (proof of gap) |
| **Complaint corpus** | Reddit/Twitter/TikTok comment search with pain keywords | ≥ 5 independent people complaining about the exact pain in the last 90 days |
| **Audience reach** | TikTok/IG search for niche creators | ≥ 1 creator with > 10k followers actively posting about this pain |

**Exit L1:**
- 4/4 signals pass → proceed to L2 the same day
- 3/4 signals pass → proceed to L2 within 48h
- ≤ 2/4 signals pass → **kill, return to 01-ideation**

### Level 2 — Landing page + waitlist (2 hours)

Budget: 2 hours build + 48 hours of measurement.

**The test:** Build a 1-page landing page, drive 100 targeted visitors, measure waitlist conversion. If < 20% convert, the idea doesn't pull.

#### Build the page (90 min)

Use a simple static builder. The landing page should have:

- Hero: one-liner from `01-ideation` step 4
- Pain statement: 3 bullet points the visitor recognizes themselves in
- Solution screenshot or mockup (can be a Figma export or static image)
- Email capture (Resend audiences or Plausible form or Tally.so)
- "Launch early 2026 — join waitlist" CTA
- **No pricing shown yet** (pricing comes in L3)
- Mentions légales link (from `00-foundation`)

**Stack:** Next.js static page on Vercel, or simpler: Carrd.co, Framer, Tally.

**Don't build:** auth, payment, product. You're testing the pitch, not the product.

#### Drive 100 visitors (passive + active)

- **Content engine seed batch** — generate 10 videos pointing at the landing page (see `07-content-distribution.md`). This also tests whether the pipeline can reach the audience at all.
- **Manual outreach** — 20 targeted DMs or comment replies in niche communities, linking the page (non-spammy).
- **Optional paid boost** — €20 on TikTok or Reddit ads to hit 100 visitors faster.

#### Measure over 48h

- Visitors: from Plausible/PostHog
- Waitlist signups: from Resend/Tally
- Conversion rate: `signups / visitors`

**Exit L2:**
- Conversion ≥ 20% → proceed to L3 (or skip to launch if confident)
- Conversion 10-19% → **pivot the pitch** (different ICP or different angle), re-test once
- Conversion < 10% → **kill, return to 01-ideation**

### Level 3 — Pre-sale (4 hours)

Budget: 4 hours. Goal: collect **real money before writing real code**. Justin Jackson's rule. The single strongest validation signal there is.

#### Build the pre-sale page

Extend the L2 landing page:

- Add pricing (use `05-pricing.md` — floor €19/mo)
- Add a Stripe **payment link** or Stripe Checkout in "pre-order" mode
- Clear messaging: "Pre-order now, full access at launch on DATE. If we don't launch by DATE, full refund."
- Set a realistic launch date: 2-3 weekends out
- Legal compliance: the refund promise must be explicit (French consumer law — lock it in writing)

#### Drive 100 more visitors

Same methods as L2 — content engine + manual outreach.

#### Measure

- Pre-orders: count and sum
- Conversion rate: `pre_orders / visitors`

**Exit L3:**
- ≥ €100 collected in 48h → **GO**. Build the MVP. Refund promises bind you.
- €30-€99 → **weak signal, one more push**. Rerun content engine batch for 72h, then decide.
- < €30 → **kill**. Refund the few who pre-ordered, thank them, postmortem.

## The 48-hour rule

Each level has a hard clock. Starting L2? You have 48 hours from the first visitor to call GO or NO-GO. Do not drift past 48h hoping for a late signal. This rule exists to protect your attention; violate it and the backlog rots.

## Decision rules

- **L1 fails → next idea.** No debate.
- **L2 fails → one pivot allowed**, same landing page, new angle or new ICP. Second failure = kill.
- **L3 fails → refund and kill.** Write the postmortem immediately while the data is fresh.
- **If L2 passes strongly (≥ 30% conversion), you can skip L3** and go straight to `03-branding`. Pre-sale is the safety net, not mandatory.
- **Never build before validation.** The temptation to "just ship it" wastes weeks per kill. Honor the rule.

## Common failure modes

- **"I'm my own target customer so I'll skip validation."** — You're a biased sample of 1. Validate anyway.
- **"The waitlist has 500 signups but 0 pre-orders."** — Signups are a vanity metric. Pre-orders are the real test. If waitlist is hot but pre-sale is cold, the idea is popular but not painful enough to pay for.
- **"The content engine isn't driving traffic because it's a new account."** — That's a valid confound for L2. Solution: pay the €20 for paid traffic on L2 to isolate the signal.

## Tools & alternatives

| Task | Default | Alt |
|---|---|---|
| Landing page | Tally.so (fastest) | Framer, Carrd, Next.js static |
| Email capture | Resend audiences | ConvertKit, MailerLite |
| Payment link | Stripe Payment Link | LemonSqueezy one-off |
| Traffic | Content engine | TikTok paid (€20 test budget), Reddit ads |
| Analytics | Plausible or PostHog | Simple Google Analytics 4 |

## Templates used

- [templates/validation-brief.md](templates/validation-brief.md)

## Exit criteria

- [ ] L1 completed with pass/fail recorded
- [ ] L2 run if L1 passed, with real visitor + conversion numbers
- [ ] L3 run if L2 passed, with pre-order count and amount
- [ ] Validation brief filed with all numbers and the GO/NO-GO decision
- [ ] Decision made within 48h of starting L2
