---
language: en
template_for: 06-launch.md
---

# Launch Checklist — [Product Name] — Day 0 — YYYY-MM-DD

Run this checklist in order. Do not skip. Slip 24h rather than launch broken.

---

## T-7 days — Pre-launch window

- [ ] Seed content batch generated (10 videos via content-engine)
- [ ] 20 warm DMs sent to niche contacts: "launching next week, would you try it?"
- [ ] Social accounts warmed (1 organic post/day, liked/commented on niche creators)
- [ ] Ship-in-public tweet announcing the launch date
- [ ] Dress rehearsal: fresh browser + email + card → full end-to-end flow tested

---

## T-1 day — Last mile (all must be green)

- [ ] Landing page live on production domain with HTTPS
- [ ] DNS propagated globally (check dnschecker.org)
- [ ] Stripe webhook firing (real €0.50 purchase + refund test)
- [ ] PostHog events firing (signup_started, signup_completed, trial_activated, subscription_started)
- [ ] Sentry catching errors
- [ ] Mentions légales page live + linked in footer
- [ ] CGV page live + linked in footer
- [ ] Privacy policy live + linked in footer
- [ ] Cookie banner live (Axeptio or c15t)
- [ ] Email sender domain green (SPF/DKIM/DMARC)
- [ ] Favicon + OG image + meta tags present
- [ ] First 5 of 10 content-engine videos scheduled or posted

**Anything red → slip 24h. Never launch broken.**

---

## Day 0 — Launch ritual (4-6 hours, in order)

### Block 1 — Product Hunt (timed post at 00:01 PT)

- [ ] Assets ready the night before (5 gallery images, tagline, description, first maker comment)
- [ ] Posted at 00:01 PT on chosen day (Tue/Wed/Thu best)
- [ ] First maker comment posted within 5 min
- [ ] Reply to every comment within 1 hour for the first 6 hours

### Block 2 — Indie Hackers (20 min)

- [ ] Product entry created with public MRR tracking enabled
- [ ] Milestone post: "Launched [name] today — [specific angle]"
- [ ] Link to PH + landing page
- [ ] Engaged with first 5 comments

### Block 3 — Reddit (30 min)

- [ ] r/SideProject post
- [ ] r/indieBiz post
- [ ] Niche-specific sub post (only if you're a member)
- [ ] (Optional) r/france or r/AskFrance — only if broadly useful, no spam

### Block 4 — Twitter/X (30 min)

- [ ] Launch thread (1 hook + 5 follow-ups + demo clip + pricing + link)
- [ ] Tagged 3 people who gave validation feedback
- [ ] Thread pinned
- [ ] Replied to first 10 replies

### Block 5 — TikTok / Reels / Shorts (20 min)

- [ ] 5 videos from seed batch posted, staggered across the day
- [ ] Landing page link in bio on every account
- [ ] Replying to comments in real-time

### Block 6 — DM outreach (60 min)

- [ ] Sent personal DMs to the 20 warmed-up contacts
- [ ] "Launched today. Would you try it and tell me what breaks?"

### Block 7 — Founder communities (20 min)

- [ ] Posted in r/EntrepreneurFR
- [ ] Posted in any FR/EU founder Slack/Discord/Telegram you're in
- [ ] Shared in Indie Hackers newsletter submission if applicable

---

## Day 0 end-of-day review

- **Signups:** ___
- **Paying customers (first):** ___
- **MRR:** €___
- **Top channel by signups:** ___
- **P0 bugs discovered:** ___
- **First user feedback quote:** ___

---

## Day 1-7 — Manual week (every day)

- [ ] Post 1-3 videos from content engine
- [ ] Reply to every comment/email/DM within 2 hours
- [ ] Book 3-5 user interviews (30 min each)
- [ ] Fix P0 bugs same-day
- [ ] End-of-day PostHog check

**Do NOT:**
- Add new features
- Redesign the landing page
- Change pricing
- Say "yes" to feature requests

---

## Day 7 mid-check (informs `09-iterate`)

- **MRR day 7:** €___
- **Paying customers day 7:** ___
- **Signups from content day 7:** ___
- **Any early signals of KILL/PIVOT/SCALE?**
- **On track for day 30 thresholds?** yes / no / need intervention

---

## Day 14 mid-check

- **MRR day 14:** €___ (target ≥ €50)
- **Paying customers day 14:** ___ (target ≥ 5)
- **Signup → paid rate:** ___% (target ≥ 2%)
- **Organic signups from content:** ___ (target ≥ 50)

If any target missed: note it, adjust focus, continue. The day 30 decision is what matters.

---

**Launch complete. Continue to `07-content-distribution.md` for Week 2 automation and `09-iterate.md` for day 30 decision.**
