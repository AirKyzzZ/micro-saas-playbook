---
language: en
template_for: 05-pricing.md
---

# Pricing Experiment — [Product Name] — [YYYY-MM-DD]

Structured A/B pricing test. **Only one pricing experiment per product at a time** — overlapping tests produce unattributable signals.

---

## Hypothesis

State as an "if / then" with a measurable outcome.

**Example:** "If we raise price from €19 to €29, trial→paid conversion will drop < 20% AND MRR-per-visitor will rise ≥ 10%."

---

## Variants

| | Control (A) | Variant (B) |
|---|---|---|
| Price display | €19/mo | €29/mo |
| Anchor copy | "2 cafés/mois" | "moins cher qu'un coach IRL" |
| Trial | 7d card-required | 7d card-required |
| Traffic split | 50% | 50% |

---

## Metrics (primary and guardrails)

**Primary metric** (the thing you're optimizing for):
- e.g., `MRR per 100 landing visitors`

**Guardrails** (things that must not break):
- Signup rate must stay ≥ 70% of control
- Refund rate must stay < 5% (hard cap)
- Activation rate must not drop > 5 percentage points

---

## Sample size + duration

- **Minimum visitors per variant:** (e.g., 500)
- **Expected weekly traffic:** (e.g., 700)
- **Planned duration:** (e.g., 14 days)
- **Decision date:** YYYY-MM-DD (= today + duration)

Rough rule: you need enough conversions per variant to see a 20% difference with 80% confidence. For €19-29 products, that's usually 30+ conversions per variant.

---

## Implementation

- **Tool:** PostHog feature flag | Stripe coupon | Multiple price IDs + routing
- **Routing logic:** visitor hash → variant (stable across sessions)
- **Dashboard:** [PostHog link]
- **Rollback plan:** disable flag → all visitors revert to control

---

## Decision rule (written before the experiment runs)

**If:** variant's primary metric is ≥ 15% higher than control AND all guardrails hold
**Then:** adopt variant as new default
**Else if:** variant's primary metric is within ±10% of control
**Then:** keep control (simpler is better)
**Else:** document learning, keep control, queue next experiment

Writing the rule beforehand prevents confirmation bias when the results come in.

---

## Running results (update daily)

| Day | Visitors A | Conv A | MRR A | Visitors B | Conv B | MRR B |
|---|---|---|---|---|---|---|
| 1 | | | | | | |
| 2 | | | | | | |
| ... | | | | | | |

---

## Verdict

- **Date decided:** YYYY-MM-DD
- **Winner:** A (control) | B (variant) | inconclusive
- **Delta on primary metric:** ± ___%
- **Guardrails OK?** yes / no
- **Adopted?** yes / no
- **Rollout:** immediate | staged | not adopted

---

## Learning

1-3 bullets on what this experiment taught you. These feed the next pricing experiment and the portfolio-wide pricing floor.

- Learning 1:
- Learning 2:
- Learning 3:
