# Micro-SaaS Playbook

A deterministic blueprint for shipping, measuring, and killing (or scaling) micro-SaaS products on a 30-day experiment cycle. The goal is to remove every re-decision between idea and launch so that each new product follows the same rails and data decides what survives.

## Philosophy — the 3 rules

1. **The pipeline is the business. Products are experiments.**
   The content engine, the data loop, and this playbook are the durable assets. Any individual product is a disposable vehicle to test whether the pipeline works for a given niche.

2. **30-day product lifecycle.**
   From idea to KILL/PIVOT/SCALE decision in 30 days. Ship the MVP in 1-2 weekends, run the content engine for 30 days, read the data, make one decision. No sentimental attachments.

3. **Kill fast, not slow.**
   A product that doesn't hit its day-30 thresholds gets shut down. The postmortem feeds the next idea. Most experiments fail; the portfolio makes that okay.

## The loop (this is not a linear checklist)

```
                        ┌──────────────────────────────┐
                        │                              │
                        ▼                              │
  01 ideation → 02 validation → 03 branding → 04 MVP    │
        ▲                                              │
        │                                              │
        │        05 pricing → 06 launch                │
        │                │                             │
        │                ▼                             │
        │         07 content-distribution              │
        │                │                             │
        │                ▼                             │
        │         08 measurement ─────────────────────┤
        │                │                             │
        │                ▼                             │
        └───── 09 iterate (KILL / PIVOT / SCALE)       │
                         │                             │
                         ▼                             │
               10 portfolio ◀──────────────────────────┘
                         │
                         ▼ (if kill)
                    11 killswitch
```

**Key feedback edges:**

- `08 measurement → 01 ideation` — what niches/formats are scoring well? What painpoints are the comments surfacing?
- `08 measurement → 07 content-distribution` — tune format mix, CTA, hook style
- `08 measurement → 09 iterate` — trigger KILL/PIVOT/SCALE at day 30
- `09 iterate → 11 killswitch` — when the decision is KILL
- `11 killswitch → 01 ideation` — postmortem learnings feed the next backlog

The playbook only looks linear when you're running your first product. From product 2 onward, 08 is the driver of everything else.

## How to use this repo

**First time:** run `00-foundation.md` once. Accounts, legal templates, analytics spine — set up once, reuse forever. Budget: 4-8 hours.

**Every new product:** walk it through `01 → 11` in order. Each doc has explicit time budgets, decision rules with numeric thresholds, and exit criteria. If a step is ambiguous, the doc is underspecified — raise it.

**Weekly (Friday, 30 min):** run `templates/weekly-review.md` across the portfolio. Use `10-portfolio.md` for time allocation decisions.

**At day 30 per product:** open `09-iterate.md`, check the thresholds table, apply the decision matrix. No debate.

**Language rule:** internal docs in English. Customer-facing copy templates in French. Each file declares its language in frontmatter (`language: en|fr`).

## Glossary

| Term | Definition |
|---|---|
| **MRR** | Monthly Recurring Revenue. North star metric. |
| **CAC** | Customer Acquisition Cost. For this model, dominated by time-to-content, not cash spend. |
| **LTV** | Lifetime Value. `ARPU × (1 / monthly_churn)`. |
| **Activation** | A user reaching the product's "first value" moment (varies per product; defined in `templates/product-config.md`). |
| **D7 retention** | % of signups still active on day 7. |
| **Trial-to-paid** | % of trial users who convert to paying. |
| **MICROSAAS_SCORE_V1** | Content scoring formula (see `07-content-distribution.md` and `08-measurement.md`). Versioned. |
| **30-day lifecycle** | From public launch to KILL/PIVOT/SCALE decision. |
| **Cash cap** | €150 max spend per product in first 30 days (domain + hosting + paid tools). Auto-kill on breach. |
| **Kill criteria** | Explicit thresholds in `09-iterate.md`. Any 2 misses = kill. |

## Expected base rate

Solo bootstrapped founder running this playbook at 1 product/month throughput. Calibrated for French Gen Z B2C at €9-19/mo:

- **~2/12 hits** (> €1k MRR)
- **~3/12 mild** (€300-€1k MRR, slow compounding)
- **~7/12 kills** (< €300 MRR at day 30)

Plan for the kills. Don't be surprised by them. The compounding comes from the 2 hits and the accumulated content-engine learnings.

## Stack philosophy

This playbook is stack-agnostic on purpose. `04-mvp.md` contains tradeoff tables (Next.js vs SvelteKit, Supabase vs Neon, Stripe vs LemonSqueezy, etc.) with decision criteria. Lock the stack per-product based on the product's constraints, not habit.

The content engine (`content-engine/`) is fixed. Everything downstream varies.

## References

- `content-engine/README.md` — the pipeline that feeds every product
- `content-engine/src/products/rizzia/config.ts` — canonical product example
- `content-engine/src/cli.ts` — CLI surface this playbook will eventually mirror (v2)

## V2 intent (not in this version)

Once this playbook has been battle-tested on 2-3 products:

- Promote `templates/launch-checklist.md` → `npm run launch-check`
- Promote `templates/weekly-review.md` → automated dashboard pulling PostHog
- Promote `01-ideation` scoring matrix → Claude-assisted CLI ranking backlog items
- Ship a Next.js SaaS starter template pre-wired to the default stack
- Bundle the FR legal pack as a reusable package

Until then, keep it as docs. Don't build what hasn't been proven.

## Index

| Phase | File | Time budget | Frequency |
|---|---|---|---|
| 00 | [foundation](00-foundation.md) | 4-8h | Once |
| 01 | [ideation](01-ideation.md) | ~30min/idea | Continuous |
| 02 | [validation](02-validation.md) | 2-8h/idea | Per idea |
| 03 | [branding](03-branding.md) | 2h | Per product |
| 04 | [mvp](04-mvp.md) | 1 weekend | Per product |
| 05 | [pricing](05-pricing.md) | 1-2h | Per product + A/B |
| 06 | [launch](06-launch.md) | 4-6h day 0 | Per product |
| 07 | [content-distribution](07-content-distribution.md) | Continuous | Per product |
| 08 | [measurement](08-measurement.md) | 30min/week | Weekly |
| 09 | [iterate](09-iterate.md) | 1h day 30 | Per product |
| 10 | [portfolio](10-portfolio.md) | 30min/week | Weekly |
| 11 | [killswitch](11-killswitch.md) | 2-4h | Per kill |
