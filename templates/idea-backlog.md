---
language: en
template_for: 01-ideation.md
---

# Idea Backlog

Scoring matrix (1-5 each, total must be ≥ 20/30 to proceed):

1. **AI-augmented value** — is this meaningfully better than a spreadsheet because of LLMs?
2. **1-weekend buildable** — auth + 1 feature + payment in 16-20h?
3. **Showable in 15s video** — clear visual demo possible?
4. **Pain level** — is the target audience actively hurting?
5. **Willingness to pay** — would they pay ≥ €9/mo?
6. **CAC via pipeline** — can the content engine reach them organically?

Anti-patterns (auto-reject): marketplaces, social networks, B2B enterprise, crypto, > 1 weekend MVP, human-loop ops, community-first.

---

## Status legend

- 🟢 **READY** — scored ≥ 20/30, ready to validate
- 🟡 **DRAFT** — being scored
- 🔴 **DROPPED** — failed scoring or anti-pattern
- 🔵 **VALIDATING** — in 02-validation L1/L2/L3
- ⚫ **LAUNCHED** — promoted to live product (see `10-portfolio`)
- 💀 **KILLED** — postmortem filed, learnings captured

---

## Template per idea

```markdown
### [Name or working title]

- **Status:** 🟢 READY | 🟡 DRAFT | 🔴 DROPPED | 🔵 VALIDATING | ⚫ LAUNCHED | 💀 KILLED
- **Added:** YYYY-MM-DD
- **Source:** (where did the idea come from?)
- **ICP:** (tight audience definition)
- **One-liner:** For [ICP], who [frustrating situation], [product] is [category] that [value], unlike [alt], which [gap].

**Scoring:**
| Criterion | Score | Rationale |
|---|---|---|
| AI-augmented value | ?/5 | |
| 1-weekend buildable | ?/5 | |
| Showable in 15s video | ?/5 | |
| Pain level | ?/5 | |
| Willingness to pay | ?/5 | |
| CAC via pipeline | ?/5 | |
| **Total** | **?/30** | |

**Decision:** proceed to L1 | drop
**Notes:** (anything else worth remembering)
```

---

## Active backlog

### [Example] Rizzia

- **Status:** 🔵 VALIDATING (in-flight — first product)
- **Added:** 2026-04-01
- **Source:** Reddit r/france dating threads + Rizz app success in US ($500k/mo)
- **ICP:** French Gen Z guys (18-26) actively on Tinder/Bumble, frustrated by low match rates and ghosting
- **One-liner:** For French Gen Z guys on Tinder, who get ghosted after sending "salut ça va", Rizzia is an AI dating coach that generates clever Tinder replies in their voice, unlike generic pickup line apps, which sound like bots.

**Scoring:**
| Criterion | Score | Rationale |
|---|---|---|
| AI-augmented value | 5/5 | Only works because of contextual LLM |
| 1-weekend buildable | 4/5 | Chat-based UI + LLM + Stripe |
| Showable in 15s video | 5/5 | Chat screenshots are native to TikTok |
| Pain level | 4/5 | Consistent complaints about ghosting |
| Willingness to pay | 4/5 | Rizz app proves the price point |
| CAC via pipeline | 5/5 | Audience lives on TikTok exactly |
| **Total** | **27/30** | |

**Decision:** proceeded to L1 and beyond; currently launched
**Notes:** see `content-engine/src/products/rizzia/config.ts` for the live config

---

<!-- Add new ideas below this line -->
