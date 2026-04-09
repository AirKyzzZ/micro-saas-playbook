---
phase: 11
language: en
time_budget: 2-4 hours (on KILL decision)
prerequisites: [09-iterate with KILL decision]
exit_criteria:
  - All customers notified within 24h
  - All Stripe subscriptions cancelled at end of current period
  - Data exported and archived
  - Domain parked
  - Postmortem filed within 72h
---

## Goal

Shut down a product cleanly: legally compliant, customer-respectful, data-preserved, learning-captured. The killswitch exists because bad shutdowns leak money (refunds, fines) and reputation (angry customers telling the next product "this guy quits on you").

## When this doc fires

Triggered by a KILL decision from `09-iterate.md` (day 30 or day 44). Run this doc same-day as the decision. Do not procrastinate — legal notices have clocks.

## Inputs

- KILL decision from `09-iterate`
- Product state: Stripe Product ID, customer list, domain, accounts
- Blank `templates/kill-postmortem.md`

## Steps

### 1. Stop the bleeding (15 min)

Immediately, before customer communication:

- **Stripe:** set Product to "inactive" (new customers can't subscribe)
- **Landing page:** add a banner: "Nous fermons ce service. Plus d'infos par email."
- **Content engine:** pause posting for this product's accounts (stop the inflow)
- **Remove signup CTAs** from the landing page, or redirect to the "shutdown" page (built next step)

This blocks new signups while you work through the rest.

### 2. Write the shutdown communication (30 min)

French consumer law on recurring contracts: you must give **at least 30 days notice** before terminating a subscription service. Structure the communication as:

**Subject line:** `[Important] Fermeture de <Nom du Produit>`

**Body (French, for customer-facing):**

```
Salut,

Je t'écris pour te prévenir d'une décision importante : je ferme
<Nom du Produit> le <date = today + 30 jours>.

Pourquoi : <1-2 sentences, honest, not corporate>

Ce que ça change pour toi :
- Tu peux continuer à utiliser le service jusqu'au <date>
- Aucun nouveau prélèvement ne sera effectué après aujourd'hui
- Tu recevras un prorata sur ton dernier paiement si applicable
- Tes données restent disponibles jusqu'au <date> — tu peux les
  exporter depuis <lien>

Si tu veux tes données dans un format spécifique, réponds à cet
email et je m'en occupe personnellement.

Si tu cherches une alternative, je te recommande <lien> (je n'ai
aucun partenariat avec eux, c'est juste honnête).

Merci d'avoir été utilisateur. Le feedback que tu m'as donné
n'est pas perdu — il va alimenter mon prochain projet.

<Ton prénom>
```

Tone rules:
- Honest, not corporate
- No "we" if you're solo
- Acknowledge the shutdown is yours, not "market conditions"
- Offer a genuine alternative if you know one
- Make data export frictionless

### 3. Stripe subscriptions — cancel at period end (30 min)

**Do not cancel immediately.** That creates proration refunds and angry customers. Instead:

1. Via Stripe Dashboard or API, for every active subscription:
   - Set `cancel_at_period_end: true`
   - Schedule cancellation for end of current billing period
2. This ensures customers keep access for the period they already paid
3. No new invoices will be generated after their current period ends

**Exception — if < 3 days left on a period:** cancel immediately and manually refund the unused portion via Stripe. Not required by law but builds reputation.

**Failed-payment subscriptions** (past_due, unpaid): cancel immediately, no refund.

### 4. Send the email to all customers (15 min)

- Export the customer list from Stripe
- Send via Resend (or manually if < 20 customers — manual feels better)
- Include the opt-in to data export
- Expect 1-5 replies: some grateful, some angry, some asking for features. Reply to all within 24h. Final impressions matter.

### 5. Build the shutdown landing page (30 min)

Replace the regular landing page with a simple shutdown page:

```
<Nom du Produit> fermera le <date>.

Merci aux <N> utilisateurs qui l'ont essayé.

Si tu cherches <the category>, on te recommande <alternative>.

Pour récupérer tes données : <bouton>

Le prochain projet : <next product teaser link, if any>

Mentions légales — CGV — Privacy
```

This page stays live for ~90 days at the product's domain, then the domain is parked.

### 6. Data export + archive (30 min)

**RGPD: users have the right to export their data.** Even if only a few ask, make it easy for all.

- Build or use a "Download my data" button that exports:
  - User profile (email, created_at)
  - All their generated content / product outputs
  - Their subscription history
- Format: JSON + CSV zip
- Self-serve export should work for at least 60 days after shutdown date

**Your archive (separate from customer exports):**
- `pg_dump` the database
- Export Stripe customer + subscription data
- Export PostHog event history
- Export all content-engine videos (compressed)
- Store in a cold bucket (e.g., Backblaze B2) in a folder `archive/<product-id>/YYYY-MM-DD/`
- Note the archive location in the postmortem

### 7. Cancel infrastructure (30 min)

Run down in this order to avoid breaking customer access prematurely:

| Resource | When to cancel |
|---|---|
| Content engine posting | Immediately (stopped in step 1) |
| Paid tools (if any) | Immediately |
| Sentry project for this product | After 30 days |
| PostHog events | Keep project, tag archive |
| Supabase project | **30 days after shutdown date** (customer portal access) |
| Vercel deployment | **30 days after shutdown date** |
| Domain | Park at Cloudflare for 90 days, then release or keep based on portfolio |
| Stripe Product | Deactivate immediately, but keep account for tax records |

Set calendar reminders for the 30-day and 90-day cleanup tasks. This is how things get forgotten.

### 8. Archive social accounts (15 min)

Options:

- **Leave up:** rename bios to point at the portfolio or next product. Organic tail can keep sending traffic for months.
- **Archive/delete:** only if the product was under a controversial niche that would damage future brands.

Default: leave up with updated bio. The content keeps working for you.

### 9. Fiscal / accounting cleanup (30 min)

- Final invoice export from Stripe
- Log the product's total revenue + total costs in your bookkeeping
- Note the closure date for auto-entrepreneur / SASU filings
- If you took pre-orders at L3 and refunded them, make sure the refunds reconcile in Stripe and your books

### 10. Write the postmortem (60 min, within 72h)

Use `templates/kill-postmortem.md`. The single most valuable artifact of a kill.

Cover:

- **Original hypothesis:** what did you think would happen at launch?
- **Actual outcome:** numbers vs. thresholds
- **Root cause:** which funnel stage failed, and why
- **Top user insight:** from interviews, comments, support tickets
- **Top mistake:** what you'd do differently
- **Reusable learning:** what feeds `01-ideation.md` or `07-content-distribution.md`
- **Next idea:** is there an adjacent product that inherits this learning? Add to backlog

Commit the postmortem to the playbook repo or a private learnings repo. It becomes part of the compounding knowledge.

## Customer migration offer (optional)

If you're launching an adjacent product soon and the killed product's users might fit, offer migration:

- Free 30-day access to the new product
- One-click import of their data from the old product
- Opt-in only — never auto-enroll

This can salvage ~10-20% of the customer base and gives the next product a warm start.

**Do not do this if:** the new product is unrelated. Forcing a migration wastes both your audience's trust and the next product's attribution signals.

## Legal & compliance checklist

- [ ] Notice sent ≥ 30 days before final shutdown date
- [ ] Stripe subscriptions set to `cancel_at_period_end`
- [ ] Data export available for ≥ 60 days after shutdown
- [ ] Mentions légales updated (or archived with the landing page)
- [ ] Privacy policy still accessible for ≥ 90 days post-shutdown (RGPD)
- [ ] Final tax records filed for the product's revenue
- [ ] No outstanding refunds or disputes in Stripe

## Decision rules

- **Kill same-day as the decision.** Waiting only costs more.
- **Never "quiet kill"** — always notify customers. Silent shutdowns = chargebacks + reputation damage.
- **Never cancel subscriptions immediately without refunding.** Honor the already-paid period.
- **Never skip the postmortem.** It's the only thing the kill gave you.
- **Never re-launch a killed product unchanged.** If you re-launch, it's a new product with a new config and new day 0.

## Tools & alternatives

| Task | Default | Alt |
|---|---|---|
| Customer notification | Resend bulk send | Manual for < 20 customers |
| Data export endpoint | Custom API route | Dump script + email link |
| Archive storage | Backblaze B2 | S3 Glacier, local encrypted disk |
| Stripe bulk cancel | Stripe Dashboard | Stripe API script |

## Templates used

- [templates/kill-postmortem.md](templates/kill-postmortem.md)

## Exit criteria

- [ ] Customer communication sent within 24h of decision
- [ ] All Stripe subscriptions set to cancel at period end
- [ ] Shutdown landing page live
- [ ] Data export flow live and tested
- [ ] Archive created in cold storage
- [ ] Calendar reminders set for 30-day and 90-day cleanup
- [ ] Postmortem filed within 72h
- [ ] Learning fed back to `01-ideation.md` backlog
