---
language: en
template_for: per-product card
lives_in: content-engine/src/products/<id>/ (as a sibling to config.ts)
---

# [Product Name] — Product Config Card

This is the per-product "card" that every member of the portfolio fills in. It's the single page you open when someone asks "what's the status of X?" — and the first thing you read before running `09-iterate` at day 30.

It lives next to `config.ts` in the content-engine so the pipeline and the playbook share the same truth.

---

## Identity

- **Product ID:** (kebab-case, matches `src/products/<id>/`)
- **Brand name:**
- **Handle:** @
- **Domain:**
- **Tagline (FR):**
- **Tagline (EN):**
- **Launched on:** YYYY-MM-DD
- **Current state:** BACKLOG | VALIDATING | BUILDING | LAUNCHED | SCALE | HOLD | PIVOT | PARKED | ARCHIVED

---

## Audience (ICP)

- **Who exactly:** (age, location, gender if relevant, platform habits)
- **What they currently do:** (manual workaround, competing product, nothing)
- **What frustrates them:** (specific pain, not "general annoyance")
- **Where they hang out:** (subreddits, TikTok creators, Discords, influencer handles)

---

## Value proposition

- **One-liner:** For [ICP], who [situation], [product] is [category] that [value], unlike [alt], which [gap].
- **"First value" (activation):** the specific moment a user has received value. Must be reachable in < 90s from landing click.
- **Differentiation from competitors:** 1-2 sentences, honest

---

## Pricing

- **Floor price:** €___/mo (must be ≥ €19)
- **Annual discount:** ___% off (default 20)
- **Trial:** 7-day card-required (default)
- **Stripe Product ID:**
- **Stripe Monthly Price ID:**
- **Stripe Annual Price ID:**

---

## Stack choices (lock at build time)

- **Framework:** Next.js 14 | SvelteKit | Astro
- **DB + Auth:** Supabase | Neon + BetterAuth | Clerk + Neon
- **Payments:** Stripe | LemonSqueezy
- **Analytics:** PostHog (shared portfolio project)
- **Email:** Resend | Postmark
- **Error tracking:** Sentry

---

## Content engine integration

- **Formats used:** chat-over-broll | text-over-broll | profile-score | before-after | carousel
- **CTA placement:** mid (default, 8-12s) | end
- **Music config:** `{ volumeDb: -10, fadeInSec: 1.5, fadeOutSec: 2.5 }`
- **Voice config:** `{ male: "fr-FR-HenriNeural", female: "fr-FR-DeniseNeural", rate: "+15%" }`
- **Gameplay clips:** (list YouTube URLs)
- **Accounts:**
  - TikTok: @handle, @handle-variant
  - Reels: @handle
  - Shorts: @handle

---

## Kill thresholds (snapshot for this product)

Inherits from `09-iterate.md`, but record any product-specific overrides.

| Metric | Day 30 target |
|---|---|
| MRR | ≥ €300 |
| Paying customers | ≥ 20 |
| Signup → paid | ≥ 3% |
| D7 retention (paid) | ≥ 60% |
| Organic signups | ≥ 200 |
| Top video score | ≥ 25 |
| Refund rate | < 5% |
| Cash burn | ≤ €150 |

**Custom activation metric:** (define per product, e.g., "generated first reply" for Rizzia)

---

## Day 0 → Day 30 log

Fill in briefly as the lifecycle progresses.

- **T-7 pre-launch:** (what was done)
- **Day 0 launch:** (channels hit, first signups)
- **Day 7 check:** MRR €___, customers ___, signups ___
- **Day 14 check:** MRR €___, customers ___, signups ___
- **Day 30 decision:** KILL | PIVOT | SCALE | HOLD
- **Decision rationale:**
- **Next step:**

---

## Experiments run (running list)

| Date | Type | Hypothesis | Result |
|---|---|---|---|
| | content | | |
| | pricing | | |

---

## Postmortem (only if killed)

Fill `templates/kill-postmortem.md` and link here: `./postmortem.md`

---

## References

- Live config: `content-engine/src/products/<id>/config.ts`
- Stripe product: https://dashboard.stripe.com/products/...
- Landing: https://...
- PostHog dashboard: https://...
- Weekly reviews referencing this product: `../../weekly-reviews/`
