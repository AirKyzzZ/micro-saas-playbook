---
phase: 00
language: en
time_budget: 4-8 hours (one-time)
prerequisites: []
exit_criteria:
  - All accounts created and verified
  - Stripe tax + EU OSS configured
  - Legal template pack ready to fork per product
  - Single PostHog project with portfolio-view tags
  - Content engine can reach new products
---

## Goal

Set up every shared account, tool, and legal template **once**, so every future product starts at line 1 of `01-ideation.md` instead of line -500.

## Inputs

- A French fiscal identity (auto-entrepreneur, SASU, or EI). If none yet, start the auto-entrepreneur registration today — it takes 1-4 weeks for SIRET to arrive.
- A business bank account (N26 Business, Qonto, Shine all work for solo founders).
- A credit card.

## Steps

### 1. Accounts (90 min)

Create these accounts under the same business email. Enable 2FA everywhere.

| Account | Purpose | Plan |
|---|---|---|
| **Stripe** | Payments, EU tax, subscription management | Standard, enable Stripe Tax |
| **Cloudflare** | DNS, CDN, domain parking | Free tier |
| **Gandi or Namecheap** | Domain registrar | Per-domain |
| **Vercel** | Frontend hosting | Free → Pro when needed |
| **Supabase** | Auth + Postgres + Storage (default stack) | Free → Pro when needed |
| **PostHog** | Analytics + feature flags | Self-hosted or cloud free tier |
| **Resend** | Transactional email | Free → $20/mo |
| **Sentry** | Error tracking | Free tier |
| **GitHub** | Code hosting | Already have |
| **Postiz** (self-hosted) | Multi-platform posting | Already on home-server-remote |

### 2. Stripe configuration (30 min)

- Activate account (submit KBIS + ID + bank RIB)
- Enable **Stripe Tax**: automatic VAT calculation for EU + OSS scheme for cross-border B2C
- Enable **Customer Portal**: self-serve cancellation (legally required in FR)
- Create **restricted API keys** per product (not one global key)
- Configure webhook endpoint shape: `https://<product>.fr/api/stripe/webhook`
- Test-mode dry-run: create a product, a price, a payment link, buy, refund. Observe webhooks.

### 3. Domain strategy (15 min)

- **Rule:** `.fr` for French-only products, `.com` or `.io` for global.
- **Secondary:** grab the alternate TLD as a defensive buy (redirect to primary).
- **DNS:** all domains proxied through Cloudflare for free CDN + DDoS protection.
- **Email sending:** configure SPF, DKIM, DMARC before sending first email. Resend provides the records.

### 4. Analytics spine (45 min)

**Single PostHog project for the entire portfolio.** Each product identifies itself via a `product` event property. This gives you a portfolio view for free.

Baseline events every product must emit:

- `$pageview` (auto)
- `signup_started`
- `signup_completed`
- `trial_started`
- `trial_activated` (user reached first value — defined per product)
- `subscription_started` (trial → paid conversion)
- `subscription_cancelled`
- `link_click_from_content` (with `utm_source`, `utm_medium`, `utm_campaign`, `utm_content` = video_id)

Create a dashboard: `Portfolio Overview` with MRR per product, trial→paid funnel, and top content scores.

### 5. French legal pack (90 min)

**These are not optional. Missing them risks €75k fines and customer trust issues.**

Fork these templates per product (change brand name + contact email only):

#### Mentions légales (legally required in FR)

Must include:
- Éditeur: legal name, SIRET, capital social, contact
- Directeur de la publication: your name
- Hébergeur: Vercel Inc., address, phone
- Contact: email + postal address

Template: start from [legalplace.fr free template](https://legalplace.fr) and adapt.

#### Conditions Générales de Vente (CGV)

Required for any B2C subscription. Must cover:
- Description du service
- Prix (TTC affiché, mention TVA)
- Modalités de paiement
- **Droit de rétractation**: 14 days for B2C, but digital services waive this only with explicit checkbox consent at purchase
- Résiliation: 30-day notice for recurring contracts (French consumer law)
- Responsabilité et garanties
- Loi applicable: droit français
- Médiation: link to a CMAP or equivalent consumer mediation service

Template: contract-factory.com or captain-contrat.com. Budget €50-150 one-time for a lawyer review; reusable across products forever.

#### CGU (Conditions Générales d'Utilisation)

Terms of service: acceptable use, IP rights, account termination, DMCA-like process.

#### Privacy policy (RGPD-compliant)

- Controller identity and DPO contact (you, if no DPO)
- Data collected (categories + purposes)
- Legal basis per purpose (consent, contract, legitimate interest)
- Third-party processors (Stripe, Supabase, PostHog, Resend, Vercel, Sentry) — list each
- Retention periods
- User rights: access, rectification, erasure, portability, objection
- Transfer mechanisms for non-EU processors (SCCs for US-based)
- Complaint right to CNIL

#### Cookie banner

- Consent Mode v2-compatible
- Categorize cookies: strictly necessary (no consent), analytics (consent), marketing (consent)
- Prior consent for non-essential cookies (CNIL requirement)
- Options: [axeptio.eu](https://axeptio.eu) (free for small sites) or build with [@c15t/nextjs](https://c15t.com)

### 6. Fiscal setup (variable — background task)

#### Auto-entrepreneur (default for starting)

- Revenue ceiling: **€77,700/yr** for services (BNC). Above this → forced out of the regime.
- TVA: exempt below €36,800/yr, mandatory above. Enable Stripe Tax from day 1 regardless.
- Cotisations sociales: ~22% of revenue, declared monthly or quarterly via URSSAF.

#### SASU (when to upgrade)

- When MRR sustainably exceeds **€5k/month** (~€60k/yr revenue) and you want to pay yourself dividends + build wealth.
- When you want to deduct real expenses (content engine hosting, hardware, software).
- Cost: ~€300-500 to set up, ~€1-2k/yr accounting.

Decision rule: stay auto-entrepreneur until first product hits €5k MRR, then migrate the portfolio to SASU.

### 7. Content engine hookup (15 min)

- Ensure `content-engine/` is on a branch you can add products to
- Confirm `npm run new-product -- <id>` works end-to-end
- Verify your Postiz instance on `home-server-remote` is up
- Create a test product, generate 1 video, post to a test TikTok account. This is your portfolio-level smoke test.

## Decision rules

- **Don't skip legal.** A single CNIL complaint or missing mentions légales page can brick a product overnight. This is ship-blocking infrastructure.
- **Don't pay for tools you don't need yet.** PostHog cloud free tier covers up to 1M events/mo. Resend free tier covers 3k emails/mo. Upgrade only when a product has paying customers.
- **Don't create a separate PostHog project per product.** One project + tags = portfolio view. You will thank yourself later.
- **Don't use personal Stripe/bank accounts.** Separation is required legally (France) and operationally (tax, accounting).

## Tools & alternatives

| Layer | Default | Alt | When to use alt |
|---|---|---|---|
| Payments | Stripe | LemonSqueezy | Want merchant-of-record (they handle all global tax/compliance) |
| DB + Auth | Supabase | Neon + BetterAuth | Need complex schemas / full auth control |
| Email | Resend | Postmark | Higher deliverability guarantees for transactional-only |
| Analytics | PostHog | Plausible + Umami | Simple pageview tracking only, no funnels |
| Error tracking | Sentry | Highlight.io | Want session replay + errors in one tool |
| Cookie consent | Axeptio | c15t/Next.js | Want a library, not a hosted service |
| Legal templates | LegalPlace | Captain Contrat | Want a lawyer review bundled in |

## Templates used

None — this doc produces templates that subsequent docs consume.

## Exit criteria

- [ ] All 10 accounts created, 2FA on, logged into
- [ ] Stripe test-mode purchase → refund cycle works
- [ ] At least one domain registered and DNS via Cloudflare
- [ ] PostHog project exists with baseline events defined
- [ ] FR legal pack forked into a private gist or `_templates/legal/` folder, ready to swap brand name
- [ ] Auto-entrepreneur SIRET obtained (or SASU registered)
- [ ] Content engine can scaffold a new product and render 1 test video

Once all ticked, you never touch this doc again unless a tool breaks.
