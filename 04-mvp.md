---
phase: 04
language: en
time_budget: 1 weekend (16-20 hours)
prerequisites: [03-branding]
exit_criteria:
  - Auth + 1 core feature + payment live on production
  - Time-to-first-value < 90 seconds from landing click
  - Analytics baseline events firing
  - Legal pages live (mentions légales, CGV, privacy)
---

## Goal

Ship a production MVP in **one weekend**. 16-20 hours of real work. No more. If the scope doesn't fit the weekend, the scope is wrong, not the deadline.

## Inputs

- Validated idea (L2 or L3 from `02-validation`)
- Brand brief from `03-branding`
- Foundation accounts from `00-foundation`

## Scope discipline — the 3-thing rule

An MVP has **exactly three things**. Not four. Not two.

1. **Auth** — sign up, log in, log out. That's it. No password reset in v1; use magic links.
2. **One core feature** — the thing the L3 pre-orders bought. The specific flow the 15s video demo shows.
3. **Payment** — Stripe Checkout → webhook → mark account as paid. Cancel in customer portal.

Everything else is banned from v1:

- ❌ Onboarding wizard
- ❌ Settings page (hardcode everything)
- ❌ Admin panel (you have SQL access)
- ❌ User avatars / profile pages
- ❌ Email notifications beyond "welcome" and "payment failed"
- ❌ Invite-a-friend / referrals
- ❌ Team accounts
- ❌ API
- ❌ Internationalization (ship in FR; translation is a post-launch experiment)
- ❌ Dark mode (pick one and ship it)
- ❌ Complex error boundaries (a single "something went wrong" page is enough)
- ❌ Any analytics beyond the baseline from `00-foundation`

If you want any of these, they go in a `POST_LAUNCH.md` file. Not now.

## Stack tradeoff tables

The playbook is stack-agnostic. Pick per product based on constraints. All defaults are chosen for **fastest ship time**, not trendiness.

### Framework

| Option | When to use | When not |
|---|---|---|
| **Next.js 14 App Router** (default) | Most cases. Vercel deploy in 1 click. | Not for tiny static pages (use a static generator instead) |
| SvelteKit | You're faster in Svelte than Next | You need the ecosystem (shadcn, Clerk, etc.) |
| Astro | Mostly static content + light interactivity | Any significant client state |

**Default: Next.js 14.**

### Database + Auth

| Option | When to use | When not |
|---|---|---|
| **Supabase** (default) | You want DB + auth + storage + RLS in one service. Free tier is plenty for MVP. | You need unusual SQL features or multi-region |
| Neon + BetterAuth | Full control over auth, complex schemas | Adds integration work on a weekend |
| Clerk + PlanetScale (or Neon) | Enterprise-grade auth out of the box | Clerk is expensive past free tier |
| Supabase + Clerk | Never. Pick one auth provider. | |

**Default: Supabase.**

### Payments

| Option | When to use | When not |
|---|---|---|
| **Stripe** (default) | EU resident, want direct control, Stripe Tax for VAT | Selling globally and can't stomach the VAT/tax compliance work |
| LemonSqueezy | Want merchant of record (they handle all global tax) | LS takes a higher cut and EU-specific features lag Stripe |
| Paddle | Merchant of record, alternative to LS | Stricter account approval |

**Default: Stripe.**

### Analytics

| Option | When to use | When not |
|---|---|---|
| **PostHog** (default from foundation) | Need funnels, cohorts, session replay, feature flags | Just need pageviews |
| Plausible | Simple pageviews, privacy-first | You need funnel analysis |
| Umami | Self-hosted simple analytics | Same — no funnels |

**Default: PostHog (one portfolio-wide project from `00-foundation`).**

### Email

| Option | When to use | When not |
|---|---|---|
| **Resend** (default) | Transactional email, great DX, React Email support | High-volume marketing blasts |
| Postmark | Max deliverability on transactional | DX is older |
| Loops | Marketing + transactional combined | You don't do marketing campaigns yet |

**Default: Resend.**

### UI primitives

- **Tailwind CSS** — default
- **shadcn/ui** — default for components
- **lucide-react** — default for icons
- **Framer Motion** — only if the product needs motion, otherwise skip

**Default total: Next.js 14 + Tailwind + shadcn + Supabase + Stripe + Resend + PostHog + Sentry.**

## Time budget breakdown (16-hour weekend)

Rough allocation. Adjust per product.

| Hour | Task |
|---|---|
| 0-1 | `create-next-app` + Tailwind + shadcn init + push to GitHub + Vercel connect |
| 1-2 | Supabase project + auth flow (email magic link) + protected route |
| 2-3 | Database schema + seed data |
| 3-8 | **Core feature build** (5 hours — the biggest block) |
| 8-9 | Stripe Checkout + webhook + user.plan field |
| 9-10 | Landing page (hero + pricing + CTA) |
| 10-11 | Legal pages (mentions légales, CGV, privacy — fork from `00-foundation`) |
| 11-12 | PostHog events wiring (signup, activated, subscription_started) |
| 12-13 | Sentry + basic error handling |
| 13-14 | Polish: empty states, loading states, favicon, OG image |
| 14-15 | QA walkthrough: signup → trial → payment → cancel → login |
| 15-16 | Deploy to production, verify, smoke test |

Saturday = hours 0-10. Sunday = hours 10-16. One full day of slack for the inevitable.

## Ship rules (non-negotiable)

- **Pieter Levels rule:** boring stack you can ship fastest with, not the trendiest. If you don't know how to deploy Supabase RLS in your sleep, don't pick Supabase for this weekend.
- **Marc Lou rule:** launch ugly. Default Tailwind + shadcn + black and white + primary color on CTAs. Custom design is a post-launch experiment.
- **Patio11 rule:** charge more. Floor €19/mo. Never below. See `05-pricing.md`.
- **Activation rule:** time to first value < 90 seconds from landing click. If the flow is longer, cut steps until it fits.
- **Feature freeze at Day 1 end.** No feature additions until day 30. Only bug fixes and copy changes. This rule exists because shiny-feature syndrome kills more products than bad ideas.

## Programmatic SEO (optional but recommended)

Marc Lou's cheap moat: ship 20-50 programmatic SEO pages at launch. A simple pattern like `/comment-faire-X-avec-<brand>` with AI-generated (but reviewed) content targeting long-tail queries in your niche.

- Budget: 2 hours on Day 2 if scope allows
- Tool: simple Next.js dynamic route + MDX + one Claude pass to generate content
- Not mandatory; skip if it blows the 16-hour budget

## Decision rules

- **Cut scope before cutting sleep.** If you're at hour 12 and the core feature isn't done, drop landing-page polish, drop Sentry, drop PostHog events beyond the minimum. Core feature ships or nothing ships.
- **Don't add dependencies mid-build.** The stack is locked at hour 0. Adding a new library at hour 8 is a trap.
- **Don't start new components at hour 14.** From hour 14 onward, it's only polish, QA, and deploy. New code = new bugs = slipped weekend.
- **If you slip the weekend, extend by 1 day max.** If you're not live by Monday EOD, something is structurally wrong (scope too big, wrong stack, wrong idea). Stop, postmortem, reassess.

## Ship checklist (do not skip)

- [ ] Signup → magic link → dashboard works in production
- [ ] Stripe Checkout → webhook → user marked paid works with test card
- [ ] Landing page has: hero, 3 pain bullets, 3 value bullets, pricing, CTA, FAQ, footer with legal links
- [ ] Mentions légales page live
- [ ] CGV page live
- [ ] Privacy policy live
- [ ] Cookie banner live (Axeptio or c15t)
- [ ] PostHog events firing: signup_started, signup_completed, trial_activated, subscription_started
- [ ] Sentry capturing errors
- [ ] Favicon + OG image + meta tags
- [ ] Domain live with HTTPS
- [ ] Email sending verified (SPF/DKIM/DMARC green)
- [ ] Manual end-to-end test: sign up with a real email, pay with a real card, cancel in portal
- [ ] Refund the test payment

## Templates used

- None directly — this doc consumes the FR legal pack from `00-foundation`

## Exit criteria

- [ ] All ship checklist items ticked
- [ ] Time-to-first-value measured and < 90s
- [ ] Production URL shared to yourself on a different device (dogfood)
- [ ] Promoted to `05-pricing.md` for final price lock, then `06-launch.md`
