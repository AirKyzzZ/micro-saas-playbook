---
phase: 07
language: en
time_budget: Continuous (automated via content-engine)
prerequisites: [06-launch]
exit_criteria:
  - Product config added to content-engine/src/products/<id>/
  - 10-video seed batch generated and posted
  - 3-5 accounts warmed and posting
  - First weekly experiment hypothesis logged
---

## Goal

Operate the content engine as the distribution layer for the product. Hit the audience with the 35/35/20/10 mix, mid-roll CTAs, and versioned scoring. The content engine is the durable asset; the product is the experiment it feeds.

## Inputs

- Live product (from `06-launch`)
- Brand voice references (from `03-branding`)
- Content engine repo at `content-engine/` with CLI working
- 3-5 warmed social accounts per platform

## The content-engine integration

### 1. Create product config

```bash
cd content-engine
npm run new-product -- <product-id>
```

Edit `content-engine/src/products/<product-id>/config.ts`:

- `id`, `brandName`, `handle`, `description`, `audience` — from brand brief
- `promptInstructions` — fill in using voice references from `03-branding`, step 6
- `topics` — seed 10 default topics for batch generation
- `gameplayClips` — YouTube URLs for gameplay b-roll (reuse existing or add niche-specific)
- `voices` — male/female/narrator Edge TTS voice codes (`fr-FR-HenriNeural`, `fr-FR-DeniseNeural` defaults)
- `music` — `{ volumeDb: -10, fadeInSec: 1.5, fadeOutSec: 2.5 }` (from prior pipeline tuning)
- `ctaPlacement` — `"mid"` (mid-roll converts 3-5x better than end-roll)

See `content-engine/src/products/rizzia/config.ts` for a canonical example.

### 2. Download gameplay + generate seed batch

```bash
npm run download -- <product-id>
npm run batch -- <product-id>
```

This produces 10 videos in `out/<product-id>/`. Review each one for tone, CTA placement, and audio levels before posting.

### 3. Schedule posting via Postiz

Upload the seed batch into Postiz (self-hosted on `home-server-remote`). Schedule across TikTok, Instagram Reels, YouTube Shorts. Staggered over Day 0-Day 3.

## Content mix — 35/35/20/10

This is a funnel, not an entertainment page. Every demo is an ad that doesn't feel like one.

| Bucket | % | Purpose | Example |
|---|---|---|---|
| **Entertainment** | 35% | Reach. Native-feeling videos that extend audience. | A chat screenshot that's just funny, no product pitch |
| **Product demo** | 35% | Conversion. Every video is an ad disguised as a demo. | "J'ai testé l'IA sur un profil Tinder et..." |
| **Educational** | 20% | Trust + saves. Teach something concrete in the niche. | "3 erreurs que tu fais sur Tinder sans le savoir" |
| **Social proof** | 10% | Closing. Screenshot testimonials, before/after, MRR tweets. | "200 utilisateurs, voilà ce qu'ils disent" |

**Rule:** weekly content plan must respect the mix. `templates/content-calendar.md` has the pre-filled week.

## Mid-roll CTA

- **Placement:** second 8-12 of a 30-second video (roughly 27-40% through)
- **Why:** 3-5x better conversion than end-roll CTAs (mid-roll viewers are still engaged; end-roll viewers have often swiped)
- **Configured in:** `content-engine/src/products/<id>/config.ts → ctaPlacement: "mid"`
- **Visual:** a clean overlay, not a voice callout, so it doesn't break the narration

## MICROSAAS_SCORE_V1 (the scoring formula)

Every video gets a score. Videos below threshold get cut; videos above threshold get amplified.

```
score = (link_clicks       × 0.30)
      + (profile_visits    × 0.20)
      + (saves             × 0.15)
      + (completion_rate   × 0.15)   // 0-1 as a percentage of watches
      + (shares            × 0.10)
      + (comments          × 0.05)
      + (views_thousands   × 0.05)   // views / 1000, capped at 20
```

Why this formula:
- **Link clicks and profile visits dominate** (50% combined weight) because they're the closest proxy to revenue
- **Saves** beat shares as a long-tail signal (algorithmic amplification)
- **Completion rate** matters more than raw views (algorithm signal + attention proxy)
- **Views capped** at 20k equivalent to prevent viral outliers from masking bad conversion

Thresholds (tune after 30 days of data):
- `score ≥ 25`: keep, amplify (re-post angle variants)
- `score 15-24`: keep, don't amplify
- `score < 15`: cut from rotation after 7 days if still underperforming
- `score ≥ 40`: **outlier** — analyze, extract the pattern, apply to next batch

Versioned so that future formula iterations are tracked: when you change the formula, bump to `MICROSAAS_SCORE_V2` and annotate dashboards.

## Posting cadence

- **Per account:** 1-3 videos per day (not 5-6 — diminishing reach + algo flags)
- **Accounts per product:** 3-5 per platform
- **Why multi-account:** spreads algorithmic risk, lets you test format variants, prevents a single account ban from nuking distribution
- **Account positioning variance:** each account has a slightly different angle (e.g., @rizzia.astuces = tips, @rizzia.stories = chat stories, @rizzia.pov = POV format)

## Platform priority (FR Gen Z)

| Platform | Priority | Why |
|---|---|---|
| **TikTok** | 1 | Highest FR Gen Z reach, best algorithmic amplification |
| **Instagram Reels** | 2 | Cross-post from TikTok with minor edits, buyers skew slightly older |
| **YouTube Shorts** | 3 | Better retention, slower compound, fewer bans |
| Snapchat Spotlight | 4 | Only if your ICP is < 21 |

**TikTok AI labeling is mandatory.** Not using the AI content toggle when applicable → 73% reach reduction if detected. Using it → 5-8% reach reduction. Always label.

## Structured experiments — 20% of budget

Per the memory note: 20% of content breaks current rules, one hypothesis per week, logged.

### Experiment format

```markdown
- Week of: YYYY-MM-DD
- Hypothesis: "Hook-style variant A will outperform current default on completion rate"
- Variable: hook copy
- Control: 80% of weekly videos use current default
- Variant: 20% use new hook style
- Metric: avg completion rate
- Decision rule: if variant completion rate is ≥ 15% higher over 20 videos, adopt as new default
- Result: [filled in at end of week]
```

Log these in a running `experiments.md` file per product (or in `templates/weekly-review.md`).

### Example hypotheses to test

- Hook first word: "comment" vs "si" vs direct question
- CTA timing: second 8 vs 10 vs 12
- Music volume: -10dB vs -8dB
- Music track rotation vs single track
- Voice pitch variant
- Text overlay font size
- Opening shot: phone UI vs text-only vs face-swap

## Account warm-up rules

New accounts get shadowbanned if they behave like bots on day 1. Warm-up protocol:

- **Days 1-3:** browsing only. Like, comment, follow 10 creators in the niche. No posts.
- **Days 4-7:** 1 post per day. Mix of original content + 1 from the product.
- **Days 8-14:** 2-3 posts per day, 80% product content.
- **Day 15+:** full cadence.

Skipping warm-up is a false economy.

## Daily operations

Runs itself once set up, but check:

- **Morning (5 min):** overnight metrics, comment replies
- **Afternoon (10 min):** post the next batch (if not automated), update content calendar
- **Friday (30 min):** weekly review via `templates/weekly-review.md`

## Decision rules

- **Rotate templates every 10-14 days.** Same template > 2 weeks = diminishing reach. Maintain 4-5 compositions in rotation.
- **Cut videos with score < 15 after 7 days.** Don't keep dead weight.
- **Amplify videos with score ≥ 40** — re-post angle variants, use them as templates.
- **Never post more than 3/day per account.** Algorithmic flag, not a reach boost.
- **Always label AI content on TikTok.** 5-8% reach cost vs 73% if caught.
- **One experiment at a time.** Concurrent experiments produce unattributable results.

## Tools & alternatives

| Task | Default | Alt |
|---|---|---|
| Video generation | content-engine (local) | Revid.ai, Pippit.ai, Opus Clip |
| Posting | Postiz (self-hosted) | Buffer, Later, Publer, manual |
| Analytics | TikTok Analytics + Instagram Insights + PostHog | Metricool, Iconosquare |
| Comment management | Manual | Social Inbox tools |

## Templates used

- [templates/content-calendar.md](templates/content-calendar.md)
- [templates/weekly-review.md](templates/weekly-review.md)

## Exit criteria

- [ ] Product config in `content-engine/src/products/<id>/config.ts`
- [ ] 10 seed videos generated and reviewed
- [ ] Seed videos scheduled in Postiz across ≥ 2 platforms
- [ ] 3-5 accounts set up and warmed (or warming in progress)
- [ ] Content calendar filled in for week 1 respecting 35/35/20/10
- [ ] First experiment hypothesis written for week 2
