---
language: en
template_for: 09-iterate.md + 11-killswitch.md
deadline: within 72 hours of the KILL decision
---

# Kill Postmortem — [Product Name]

**Filed:** YYYY-MM-DD (within 72h of kill decision)
**Lifecycle:** launched YYYY-MM-DD → killed YYYY-MM-DD
**Total duration:** ___ days
**Total cash spend:** €___ (cap was €150)
**Total revenue:** €___

---

## 1. Original hypothesis

What did you believe at launch? Be honest about what you thought would happen.

- **ICP at launch:**
- **Promised value:**
- **Distribution thesis:** (why you thought content engine would reach this audience)
- **Expected day-30 MRR:**
- **Expected base rate:** (SCALE | HIT | MILD | KILL)

---

## 2. What actually happened (the numbers)

| Metric | Day 7 | Day 14 | Day 30 | Target | Missed? |
|---|---|---|---|---|---|
| MRR | | | | ≥ €300 | |
| Paying customers | | | | ≥ 20 | |
| Signup → paid | | | | ≥ 3% | |
| D7 retention | | | | ≥ 60% | |
| Organic signups | | | | ≥ 200 | |
| Top video score | | | | ≥ 25 | |
| Refund rate | | | | < 5% | |
| Cash burn | | | | ≤ €150 | |

**Missed thresholds:** ___ (list them)

---

## 3. Root cause — where did the funnel break?

Walk the funnel. Identify the single stage where the drop was worst vs expectations.

- **Landing → signup:** ___% (expected ___%)
- **Signup → activation:** ___% (expected ___%)
- **Activation → trial:** ___% (expected ___%)
- **Trial → paid:** ___% (expected ___%)
- **Day 7 retention:** ___% (expected ___%)

**Biggest gap:** [stage name] at [delta]% below expected.

**Why that stage failed:** (be specific — "copy didn't resonate", "activation took too long", "price was too high", "audience didn't exist on TikTok", etc.)

---

## 4. Content engine performance

- **Videos posted total:** ___
- **Avg MICROSAAS_SCORE_V1:** ___
- **Best score video:** ___
- **Worst score video:** ___
- **Did the content engine reach the audience?** yes / no / unclear
- **If no: why? (wrong platform, wrong format, wrong voice, wrong hook?)**

This tells you whether the distribution was broken, the product was broken, or both.

---

## 5. Top user insight

From interviews, comments, support tickets, cancellation reasons.

- **Most common positive feedback:**
- **Most common negative feedback:**
- **Most surprising quote (good or bad):**
- **Pattern in cancellation reasons:**
- **What users thought the product was vs what it actually was:**

---

## 6. Top mistake (self-review)

Be blunt. This is the compounding part.

- **The single biggest mistake I made on this product:**
- **When I should have caught it:**
- **Why I didn't:**

---

## 7. Reusable learning (what feeds the playbook)

Categorize the learning so it flows back into the right place.

### For `01-ideation.md`
- Pattern to add to anti-patterns:
- Niche insight to remember:
- Signal to weight higher in scoring:

### For `02-validation.md`
- Validation signal that was misleading:
- Validation signal that was accurate:

### For `04-mvp.md`
- Stack choice that cost me time:
- Activation flow lesson:

### For `05-pricing.md`
- Pricing lesson:

### For `07-content-distribution.md`
- Format that worked:
- Format that didn't:
- Hook pattern insight:

### For `09-iterate.md` thresholds
- Any threshold that felt wrong in hindsight?

---

## 8. The next idea (if any)

Sometimes a kill reveals an adjacent opportunity. Capture it before the memory fades.

- **Adjacent idea that emerged:**
- **Why it inherits this learning:**
- **Added to `01-ideation` backlog?** yes / no

---

## 9. What I'd do differently

If I were starting this exact product today with today's knowledge:

1.
2.
3.

---

## 10. Archive references

- Code repo: [link] (archived)
- Stripe Product: [ID] (deactivated)
- Domain: parked at [URL]
- Cold archive: [Backblaze bucket path]
- Final customer count: ___
- Final data export count (users who downloaded): ___

---

**This postmortem is the only durable asset this product produced. Treat it accordingly.**
