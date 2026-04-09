---
phase: 05
language: en
time_budget: 1-2 hours per product, plus ongoing A/B tests
prerequisites: [04-mvp]
exit_criteria:
  - Single price locked, configured in Stripe, displayed TTC
  - 7-day trial enabled (card required)
  - First pricing experiment logged in templates/pricing-experiment.md
---

## Goal

Lock a price that maximizes **long-term MRR**, not raw conversion. Cheap prices look good in dashboards for 2 weeks and strangle unit economics forever. Ship at €19/mo floor and iterate from data.

## Inputs

- Validated MVP (from `04-mvp`)
- Stripe account with Stripe Tax enabled (from `00-foundation`)

## Steps

### 1. Lock the floor (5 min)

**Floor price: €19/mo.** No exceptions for FR Gen Z B2C AI products.

Why:
- Below €19: attracts price-sensitive customers who churn hard, refund more, complain louder, and kill your time budget
- Below €19: your unit economics break — at €9/mo with €2 Stripe fees, €3 tooling, content engine time cost, and 20% VAT, you're making ~€3.50 net per customer-month
- Patrick McKenzie's "charge more" rule applies here: price is a signal, and low prices signal a low-quality product
- B2C FR Gen Z will pay €19/mo for AI products if the value is obvious (reference: Rizz app $30/mo, Umax $10/mo, ChatGPT Plus €23/mo)

Exceptions:
- **Only** if your audience is explicitly broke students and the product is 100% AI-loop with zero human-touch, you may test €9/mo for 1 experiment. Log it as an experiment, not a default.

### 2. Choose tier structure (15 min)

Default: **single tier** + annual discount.

| Structure | When to use | Why |
|---|---|---|
| **Single tier** (default) | First 60 days of every product | Simpler to explain, simpler to operate, no decision fatigue on the landing page |
| Single tier + annual (-20%) | After day 7, once you see which customers want to commit | Pulls LTV forward, reduces churn math |
| 3-tier (free/pro/team) | Only if there's a genuine "pro" use case with clear willingness-to-pay gradient | Most micro-SaaS don't qualify. Default no. |
| Freemium | Only if the free tier is cheaper to operate than acquisition CAC saved | Rarely true for AI products (inference is not free) |

**Default:** single tier at €19/mo, annual at €15/mo equivalent (€180/yr, -20%).

### 3. Configure Stripe (15 min)

- Create a single Product
- Create 2 Prices under it: Monthly €19, Annual €180 (both in EUR, TVA-inclusive)
- Enable Stripe Tax on both
- Set billing cycle anchor to immediate
- Enable Customer Portal with: update payment method, update plan (monthly ↔ annual), cancel
- Set default cancellation behavior: end of billing period (not immediate — FR law requires honoring the already-paid period)
- Enable proration on upgrades
- Configure webhook events: `checkout.session.completed`, `customer.subscription.updated`, `customer.subscription.deleted`, `invoice.payment_failed`

### 4. Display rules for France (10 min)

Non-negotiable:

- **Prices shown TTC** (toutes taxes comprises = VAT included). B2C French law.
- Mention "TTC" next to the price, OR omit if all context implies it
- Show "Annulez à tout moment" near the CTA
- Show total first-month charge (including VAT) before the Stripe checkout button

Example copy:

```
19€ / mois
TVA incluse, annulez à tout moment
```

### 5. Trial strategy (10 min)

Default: **7-day trial, card required at signup.**

Why card-required:
- Trial-to-paid conversion is 3-5x higher with card-required vs free-trial-no-card
- Filters out time-wasters (people who sign up for free trials will never pay €19/mo)
- The card-required trial is the single strongest intent signal you can get pre-payment

Trial mechanics:
- Day 0: signup, card captured, subscription created with trial
- Day 7: trial ends, first payment attempted automatically
- Day 7 email: "Your trial ends tomorrow" (Resend)
- Day 6: "Activation reminder" email if not yet activated

Alternatives (avoid by default):
- **Freemium:** only if you can prove free users drive viral loops AND your compute cost per free user is < your CAC saved
- **Paywall (no trial):** only if L3 pre-sale was hot (≥ €200 collected) and the value is immediately visible in the 15s video
- **14-day trial:** rarely beats 7-day in conversion. People procrastinate to whatever the deadline is; shorten it.

### 6. Anchor pricing on the landing page (10 min)

A price shown in isolation feels expensive. A price shown next to a reference feels cheap.

Copy pattern:

```
Équivalent à:
  - 2 cafés par mois
  - 1 ticket de cinéma
  - 30 fois moins qu'un coach IRL

19€/mois
```

Alternative anchor:

```
Les solutions US: 30$/mois
Toi: 19€/mois
```

The anchor's job is to make €19 feel like a rational choice, not to be technically honest.

### 7. Run your first pricing experiment (30 min planning, 14 days to measure)

Don't A/B test on day 0. Ship the default, collect 14 days of baseline data, then run the first experiment.

Log experiments in `templates/pricing-experiment.md`. Template shape:

```markdown
- Hypothesis:
- Variant A (control):
- Variant B:
- Metric(s):
- Sample size needed:
- Decision rule:
- Result:
- Kept variant: A | B
```

First experiment ideas (pick one):

1. **€19 vs €29** — does higher price reduce conversion enough to hurt MRR? (Usually no.)
2. **Annual default vs monthly default** — which is pre-selected on the landing page
3. **7-day trial vs 3-day trial** — does a shorter trial accelerate the buy decision
4. **Card-required vs card-optional** — if you ever doubt the card-required rule

One experiment per 2 weeks. Never overlap experiments — you won't be able to attribute the signal.

## Decision rules

- **Never price below €19/mo on first launch.** Patio11 rule.
- **Never show prices HT (excluding VAT) to B2C.** French consumer law.
- **Never run > 1 pricing experiment at once.** You can't untangle signals.
- **Kill annual tier if annual uptake < 10% after 4 weeks.** It's adding decision fatigue without revenue benefit.
- **Raise prices between products, never within a product** (within-product raises anger existing customers; between-product raises are invisible).

## Tools & alternatives

| Task | Default | Alt |
|---|---|---|
| Checkout | Stripe Checkout | Stripe Payment Link (simpler, fewer features) |
| Tax | Stripe Tax | Manual TVA reporting (don't) |
| Customer portal | Stripe Customer Portal | Build your own (don't, for MVP) |
| A/B testing | PostHog feature flags | Vercel A/B experiments, GrowthBook |

## Pricing psychology cheat sheet

- **End in 9.** €19 reads lower than €20 even though it's €1 off.
- **Use "€" prefix** not "EUR" (looks less corporate)
- **No decimals** on round numbers. "€19" not "€19.00".
- **Monthly vs annual comparison** should show annual as "€15/mois (facturé annuellement)" — the monthly equivalent is more persuasive than the yearly total.
- **Social proof near price** — "Rejoint par 200+ membres" beside the CTA boosts conversion if true. Don't lie.
- **Scarcity / urgency** — use sparingly and truthfully. "Lancement: 50 premiers membres à €15/mois" is fine if you honor it.

## Templates used

- [templates/pricing-experiment.md](templates/pricing-experiment.md)

## Exit criteria

- [ ] Price locked at ≥ €19/mo
- [ ] Stripe Product + 2 Prices created (monthly + annual)
- [ ] Stripe Tax verified active on both
- [ ] Customer Portal enabled with cancellation flow
- [ ] Landing page displays TTC with "Annulez à tout moment"
- [ ] 7-day card-required trial configured
- [ ] First pricing experiment drafted (not yet running)
