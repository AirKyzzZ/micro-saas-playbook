---
phase: 06
language: en
time_budget: 4-6 hours (Day 0) + 1-2h/day (Week 1)
prerequisites: [04-mvp, 05-pricing]
exit_criteria:
  - Product publicly accessible
  - First content batch live
  - Initial launch channels posted
  - ≥ 1 paying customer in first 7 days
---

## Goal

Convert the MVP + validated demand into the first wave of customers. Day 0 is a ritual, not a surprise. Week 1 is manual, hand-delivered, unscalable. Week 2 switches to automation.

## Inputs

- MVP live in production (from `04-mvp`)
- Price + trial locked (from `05-pricing`)
- Content engine product config ready (from `07-content-distribution` prep)
- Brand brief (from `03-branding`)

## Timeline

### T-7 days — Pre-launch window

- **Seed content batch (10 videos)** via content engine pointing at landing page. These test the pipeline + build audience before launch.
- **Open DM 20 people** in your niche with a "I'm launching X next week, would you try it?" — soft ask. 5-10 will bite; these are your day 0 early users.
- **Warm up social accounts** — 1 post per day organically, like/comment on niche creators, so the accounts don't look dead on launch day.
- **Ship-in-public tweet** — announce the launch date publicly. Commits you to the calendar and seeds audience interest.
- **Run a dress rehearsal** — use the product yourself end-to-end on a fresh browser, fresh email, fresh card. Catch every bug before it matters.

### T-1 day — Last mile

Final checks (all must be green):

- [ ] Landing page live on production domain with HTTPS
- [ ] Stripe webhook firing (test with a real €0.50 purchase + refund)
- [ ] PostHog events firing (signup, activation, subscription_started)
- [ ] Sentry catching errors
- [ ] Legal pages linked in footer: mentions légales, CGV, privacy, cookies
- [ ] Email sender domain green (SPF/DKIM/DMARC)
- [ ] First 5 of 10 content-engine videos scheduled/posted
- [ ] DNS propagated globally (check via dnschecker.org)

If anything is red, delay Day 0 by 24h. Never launch broken.

### Day 0 — Launch ritual (4-6 hours)

Run in this order. Each block builds on the previous.

#### Block 1 — Product Hunt (90 min prep, timed post)

- Prepare assets the night before: 5 gallery images, tagline, description, first comment copy, maker profile
- Launch at **00:01 PT** on the day you pick (Tuesday-Thursday is best)
- Reply to every comment within 1 hour for the first 6 hours
- Upvote doesn't work (PH bans it); real engagement does
- Target: top 10 of the day = ~200-500 signups for FR Gen Z niches

#### Block 2 — Indie Hackers (20 min)

- Create a "Product" entry with MRR tracking enabled (public-by-default)
- Post in the Milestones section: "Launched [Name] today — first FR Gen Z [category] with [specific angle]"
- Link to Product Hunt + landing page
- Engage with comments same-day

#### Block 3 — Reddit (30 min)

- **r/SideProject** — "I built [thing] for [ICP] — feedback welcome". Honest self-promo is tolerated here.
- **r/indieBiz** — same vibe
- **r/france or r/AskFrance** — only if the product is broadly useful. Do not spam. Mods will ban.
- **Niche subs** — the 1-2 subs where your ICP lives. Post as "I made a thing for us" if you're a member.

Rule: one honest post per sub. Do not cross-post aggressively.

#### Block 4 — Twitter/X (30 min)

- Launch thread: 1 hook tweet + 5 follow-ups with screenshots + demo clip + pricing + link
- Tag 3 people who gave you feedback during validation
- Pin the thread
- Engage with every reply for 4 hours

#### Block 5 — TikTok / Reels / Shorts (content engine) (20 min)

- Post the first 5 videos from the seed batch (staggered over the day)
- Caption must include the landing page link (in bio, mentioned in video)
- Respond to every comment for the first 24 hours

#### Block 6 — DM outreach (60 min)

- Send personal messages to the 20 warmed-up people from T-7
- "Hey, launched today. Would you try it and tell me what breaks?"
- 5-10 should click. Some will pay.

#### Block 7 — IndieHackers / Starter Story / LogSnag / founders' forums (20 min)

- Post the launch to wherever the FR/EU indie founder community lives
- Reddit r/EntrepreneurFR, Slack/Discord founder communities, Telegram groups

### Day 1-7 — Manual week

**Every day:**

1. Post 1-3 videos from content engine (1-3/day per account per `07-content-distribution`)
2. Reply to every single comment, email, DM within 2 hours
3. Book 3-5 user interviews (30 min each) with anyone who signed up — ask "why did you sign up?" and "what almost stopped you?"
4. Fix P0 bugs same-day. P1/P2 bugs go in a list for day 14 review.
5. Check PostHog at end of day: signups, activations, paid

**Do not:**
- Add new features
- Redesign the landing page
- Change pricing
- Respond to feature requests with "yes" (say "noted, not in v1")

### Week 2 — Semi-automated

- **Postiz automation** — switch from manual TikTok/Reels/Shorts posting to automated via Postiz
- **First structured experiment** (from `07-content-distribution`) — one hypothesis, clearly logged
- **First pricing experiment** (from `05-pricing`) — if baseline data is clear
- **Announce a feature or polish update** — gives returning audience a reason to re-engage
- **Day 14 mid-check** — see `09-iterate.md` thresholds (≥ €50 MRR, ≥ 5 customers, ≥ 50 organic signups from content)

## Launch channels ranked (FR Gen Z)

| Channel | Reach potential | Effort | Priority |
|---|---|---|---|
| TikTok | Highest for Gen Z FR | Low (content engine) | **1** |
| Instagram Reels | High, more conversion | Low (same videos) | **2** |
| YouTube Shorts | Medium, better retention | Low (same videos) | **3** |
| Product Hunt | Spike on launch day | High prep | **4** — once |
| Indie Hackers | Slow burn, good for MRR tracking | Medium | **5** |
| Twitter/X FR | Medium, developer audience | Medium | **6** — for dev-adjacent products |
| Reddit (targeted) | High if niche matches | Medium | **7** |
| r/france | Big but dangerous (spam rules) | High | **8** — only if product is broadly useful |
| LinkedIn | Low for Gen Z products | Medium | **9** — skip unless B2B |
| Email newsletters (Indie Hackers newsletter, FR tech newsletters) | Spike | High | **10** — if you can get in |

## Decision rules

- **Never launch broken.** Slip 24h if anything is red in the T-1 checklist.
- **Reply to every comment/DM in first 48h.** Response rate is the single best predictor of early conversion.
- **Don't add features in Week 1.** You're in observation mode, not build mode.
- **If Day 7 MRR = €0 with ≥ 50 signups:** the problem is trial→paid, not reach. Go to `09-iterate.md`, section "pivot criteria".
- **If Day 7 MRR = €0 with < 10 signups:** the problem is reach. Go to `07-content-distribution.md` and check whether the pipeline is actually driving traffic.

## Launch day rituals

- **Ship tee timer** — set a visible countdown on your desk. Day 0 is a ritual; treat it like one.
- **Public MRR** — commit to daily MRR tweets for the first 7 days. Builds audience, forces discipline.
- **Journal** — write a 1-paragraph note at end of each of the first 7 days. "What worked. What didn't. What I'm changing tomorrow." This becomes the postmortem input either way.

## Tools & alternatives

| Task | Default | Alt |
|---|---|---|
| Product Hunt scheduling | manual, log in at 00:01 PT | prodhunt.com aggregators |
| DM outreach tracking | a simple text file with names | Notion, Airtable |
| Social posting | Postiz (self-hosted, from `00-foundation`) | Buffer, Later.com |
| User interviews | Cal.com + Google Meet | Zoom |
| Bug tracking | GitHub Issues | Linear |

## Templates used

- [templates/launch-checklist.md](templates/launch-checklist.md) — Day 0 step-by-step

## Exit criteria

- [ ] Product publicly accessible
- [ ] All 7 launch day blocks executed
- [ ] First content batch posted across accounts
- [ ] At least 1 paying customer by end of Day 7
- [ ] All P0 bugs closed
- [ ] First 3-5 user interviews booked or completed
- [ ] Day 14 check scheduled against `09-iterate` thresholds
