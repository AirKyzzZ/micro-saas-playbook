---
phase: 08
language: en
time_budget: 30 min per week (after initial setup)
prerequisites: [00-foundation, 06-launch, 07-content-distribution]
exit_criteria:
  - PostHog dashboards created for every product
  - Weekly review ritual running on Fridays
  - Attribution per video working (UTM → signup → paid)
---

## Goal

Measure what matters (revenue), ignore what doesn't (vanity). Push measurement signals back into ideation, content, and iteration. The measurement loop is the compounding mechanism — without it, every product is starting from zero.

## Inputs

- PostHog project (from `00-foundation`)
- Stripe events (from `04-mvp`, `05-pricing`)
- Content engine posting with UTM tags (from `07-content-distribution`)

## North star and leading indicators

### North star: MRR

Monthly Recurring Revenue. This is the only number that matters long-term. Dashboard it prominently.

### Leading indicators (in order of proximity to revenue)

These move *before* MRR moves. Watch them daily during first 30 days.

1. **Paid customers** — absolute count of active paying subscriptions
2. **Trial-to-paid conversion rate** — trials that convert
3. **Activation rate** — signups who reach first value (per-product definition)
4. **Signup conversion rate** — landing page visitors who sign up
5. **Organic traffic from content** — content-engine-attributed visits
6. **Content score (MICROSAAS_SCORE_V1)** — avg and top video

### Lagging indicators (measure, don't obsess)

- Churn rate (needs ≥ 30 days of data to be meaningful)
- LTV (derived from churn + ARPU)
- CAC payback (derived)

## Event model (PostHog)

From `00-foundation`, every product emits the same baseline events. Here's the full list with definitions:

| Event | When | Properties |
|---|---|---|
| `$pageview` | Auto | `product`, path, referrer, utm_* |
| `signup_started` | User clicks "Sign up" | `product`, source (utm_campaign → video_id) |
| `signup_completed` | User created + session | `product`, email_domain |
| `trial_started` | Subscription with trial created in Stripe | `product`, plan, trial_end |
| `trial_activated` | User reached first value (per-product) | `product`, time_to_activation_sec |
| `subscription_started` | First successful payment | `product`, plan, amount |
| `subscription_cancelled` | Cancellation in portal | `product`, reason, days_since_start |
| `link_click_from_content` | Any click from a content-engine UTM | `product`, video_id, platform, hook_variant |

**Product scoping:** every event must include `product` as a property so one PostHog project serves the whole portfolio.

## Attribution (per-video)

Every content-engine video gets a unique UTM tag scheme:

```
utm_source   = tiktok | reels | shorts
utm_medium   = organic_video
utm_campaign = <product_id>
utm_content  = <video_id>
```

Landing page captures the UTMs in the URL and stores them in PostHog via `$pageview` properties. When the same session later triggers `signup_completed` or `subscription_started`, PostHog can attribute the conversion back to the video.

Per-video ROI dashboard:
- Videos sorted by attributed subscriptions
- Videos sorted by MICROSAAS_SCORE_V1
- Cross-reference: does high score = high conversion? (Usually yes; outliers teach you the formula is wrong)

## Dashboards to create in PostHog

### 1. Portfolio overview (one per portfolio)

Widgets:
- MRR per product (bar chart, current snapshot)
- Total MRR (big number)
- Total paid customers across portfolio (big number)
- Trial → paid conversion per product (bar)
- Trial → paid conversion weekly trend (line)

### 2. Per-product funnel (one per product)

Funnel:
1. `$pageview` on landing page
2. `signup_started`
3. `signup_completed`
4. `trial_activated`
5. `subscription_started`

Breakdowns: by `utm_source` (platform), by `utm_content` (video), by day.

### 3. Per-product retention (one per product)

Retention cohort by week: how many trial-starters are still active 7, 14, 30 days later.

### 4. Content leaderboard (one per product)

Table of videos sorted by MICROSAAS_SCORE_V1, with:
- video_id
- link_clicks
- profile_visits
- completion_rate
- saves
- shares
- comments
- views (thousands)
- computed score
- attributed signups
- attributed subscriptions

### 5. Churn cohort (kicks in at day 30+)

Survival curve of paying customers by signup cohort.

## Weekly review ritual (Friday, 30 min)

Use `templates/weekly-review.md`. Shape:

```markdown
## Week of YYYY-MM-DD

### Portfolio snapshot
- Total MRR: €X (± €Y WoW)
- Paying customers: N (+ M new, - L churned)
- Top product: [name] at €X MRR

### Per-product
For each active product:
- MRR, signups, activation, trial→paid
- Top 3 videos by score
- Top 3 videos by attributed conversions
- Day X of lifecycle, next decision at day 30

### This week's experiment (from 07-content-distribution)
- Hypothesis:
- Variant:
- Result so far:
- Verdict (if done):

### Pricing experiment (if running)
- Hypothesis:
- Result:

### What I learned
3 bullets. Don't skip. These compound.

### Next week's single bet
One thing to change. Not five.
```

This file is committed each week (or kept in a `weekly-reviews/` folder). The history is the playbook's memory.

## Feedback loops (this is why 08 matters)

Measurement is not passive. It drives upstream decisions.

### 08 → 01 ideation

- Which niches score highest on content? → more ideas in that niche.
- Which comments show unmet demand? → add to idea backlog.
- Which features do trial users ask for repeatedly? → potential next product.

### 08 → 07 content distribution

- Which video formats score highest? → shift budget toward them.
- Which hook variants convert best? → new defaults.
- Which posting times get best completion rates? → schedule accordingly.

### 08 → 09 iterate (at day 30)

- Thresholds table in `09-iterate.md` is read directly from these dashboards.
- No manual calculation. If you can't read KILL/PIVOT/SCALE from the dashboard, the dashboard is broken.

### 08 → 05 pricing

- If trial→paid < 2%, the price is probably right and the activation is broken.
- If signup→trial < 10%, the price-on-page might be wrong.
- Experiment log drives `templates/pricing-experiment.md`.

## Tracking pitfalls to avoid

- **Vanity events.** Don't track "user hovered over button". Track things that map to revenue.
- **Sampling.** PostHog free tier samples above 1M events/mo. Watch the quota; upgrade before sampling kicks in on a hot product.
- **UTM stripping.** Some platforms strip UTMs in their in-app browser. TikTok in particular. Use a redirect layer (e.g., `/go?v=video_id`) that re-appends UTMs before bouncing to the landing page.
- **Over-segmenting.** Breaking MRR by 7 dimensions simultaneously produces noise. Pick 2-3 dimensions max (product, platform, day).
- **Not annotating charts.** Pricing change, new experiment, refactor? Annotate the dashboard. In 30 days you will forget what happened.

## Decision rules

- **Weekly review is non-negotiable.** Even if there's nothing new, show up for 30 min. The ritual is the point.
- **Report on lagging metrics only after 30 days.** Below that, the sample size is noise.
- **Always check attribution before drawing conclusions.** A spike in signups with no UTM attribution usually means a viral video that stripped UTMs — still good news, but not actionable.
- **Archive the dashboard on kill.** Don't delete. The portfolio learns from dead products.

## Tools & alternatives

| Task | Default | Alt |
|---|---|---|
| Analytics | PostHog | Plausible (simpler, no funnels), Mixpanel (more expensive) |
| Stripe data | Stripe Sigma | Stripe → BigQuery pipeline (overkill for MVP) |
| Public MRR dashboard | Indie Hackers Product page | openstartup.club, custom Notion page |
| Weekly review file | Markdown in git | Notion, Airtable |

## Templates used

- [templates/weekly-review.md](templates/weekly-review.md)

## Exit criteria

- [ ] All baseline events firing in PostHog
- [ ] Portfolio overview dashboard built
- [ ] Per-product funnel dashboard built
- [ ] Content leaderboard dashboard built
- [ ] First weekly review completed with real data
- [ ] Attribution verified end-to-end (pick a video, find its attributed signups)
