---
phase: 03
language: en
time_budget: 2 hours (hard cap)
prerequisites: [02-validation passed]
exit_criteria:
  - Name chosen with domain secured
  - Wordmark logo generated
  - Color palette + font locked
  - Tone reference written
---

## Goal

Ship a credible brand in **2 hours maximum**. The brand is not a moat for a 30-day experiment. It just needs to pass the smell test: memorable name, clean wordmark, 2 colors, 1 font, a voice you can write consistently in. Nothing more.

## Inputs

- Validated idea (L2 or L3 passed)
- A browser, Claude, and a domain registrar account

## Steps

### 1. Name generation (30 min)

#### Hard criteria (all must pass)

- **1-2 syllables** preferred, 3 max
- **Spellable in voice input** — a user should be able to say it to a friend and have them find it in the App Store
- **Memorable after one hearing** — test by saying it out loud 3 times
- **No existing EU trademark in your class** — check [INPI data.inpi.fr](https://data.inpi.fr) (free)
- **Primary TLD available** (`.fr` for French products, `.com` or `.io` for global)
- **Handle available** on TikTok + Instagram + X (consistent across platforms)
- **No unfortunate meanings in FR or EN**

#### Generation workflow

Ask Claude:

```
Generate 30 brand name candidates for a micro-SaaS with:
- Audience: [ICP from 01-ideation]
- Category: [category]
- Vibe: [3 adjectives]

Criteria: 1-2 syllables, memorable, spellable by voice, no existing
major brands in the space, French or international.

For each name, give: (1) the name, (2) why it fits, (3) any risk.
```

From the 30 candidates:
1. Cross out anything that fails the hard criteria
2. Batch-check domain availability via a registrar bulk search (Gandi, Namecheap both support this)
3. Batch-check handle availability via [namechk.com](https://namechk.com)
4. Batch-check INPI for any trademark risk
5. You should have 3-5 survivors. Pick the one you'd be least embarrassed to say out loud.

**Time cap: 30 minutes.** If you can't decide in 30 min, roll a die. Brand is not your moat.

### 2. Domain + handles (15 min)

- Register the primary domain at Gandi or Namecheap (~€10-15/yr)
- Grab secondary TLDs if cheap (`.fr` + `.com`, one redirects to the other)
- Reserve handles on TikTok, Instagram, X, YouTube (even if unused at first)
- Point DNS at Cloudflare (from `00-foundation`)

### 3. Logo (30 min)

**Rule: wordmark only for v1.** No custom illustration, no mark, no icon set. A wordmark in your chosen font with your primary color is enough. You can add a mark at month 3 if the product scales.

#### Fast path

1. Pick a font from the [Google Fonts "display" category](https://fonts.google.com/?category=Display) or use **Inter** (default).
2. Type the brand name in Figma / Canva / Tailwind Play at 128px.
3. Tighten letter-spacing (-2% to -5%).
4. Color the wordmark in your primary.
5. Export 1x PNG (SVG if you remember).

#### AI path (if you want a mark anyway)

1. Generate 10 concepts with an image model (Claude Code → Nano Banana / Midjourney / Ideogram). Prompt: "minimalist wordmark for [brand], sans-serif, [primary color], flat, no gradient, no drop shadow, for a French micro-SaaS targeting [ICP]".
2. Pick 1. Clean up in Figma if needed. Never use a logo with visible AI artifacts.

#### Anti-patterns

- ❌ Gradients everywhere
- ❌ 3D shiny renders
- ❌ Anything that looks like a crypto project
- ❌ Mascots (character design is a 30-day project by itself)
- ❌ Custom lettering commissioned for a 30-day experiment

### 4. Color palette (15 min)

1 primary + 1 accent + neutrals. That's it.

- **Primary:** pick from [Radix Colors](https://www.radix-ui.com/colors) or a Tailwind scale. Lock the full scale (50→950).
- **Accent:** complementary to primary, used for CTAs and highlights only.
- **Neutrals:** Tailwind `slate` or `zinc` for text/backgrounds.

Record the tokens (hex values or Tailwind name) in the product's brand brief.

### 5. Typography (15 min)

- **Heading:** Inter (default), or Space Grotesk if brand is techy, or Playfair if brand is editorial
- **Body:** Inter (default) — do not overthink

Never use more than 2 font families. Usually 1 is enough.

### 6. Voice & tone (15 min)

Write **3-5 reference examples** of how the brand talks. This is what the content engine's prompts will echo.

Format per example:

```
Context: [scenario]
Voice: [the way the brand would say it]
```

Example (Rizzia):

```
Context: A user just signed up
Voice: "ok bg. pose-moi ta situation. je t'écris la réponse qui va faire cringe ton pote."

Context: A user's subscription failed
Voice: "ta cb a fait n'importe quoi. on réessaie ?"
```

Document 3-5 of these in the brand brief. The content-engine picks them up via `src/products/<id>/config.ts → promptInstructions`.

## Decision rules

- **2-hour hard cap.** If you're still picking colors at hour 2, ship what you have. Iteration happens post-launch from real signal.
- **If the domain is taken, try the next name from the list.** Do not buy a .xyz or .co as a workaround — users will typo into the wrong TLD.
- **If nothing feels right, roll a die.** Brand disagreement is a sign the idea is under-differentiated; the fix is in positioning, not in the logo.
- **Defer the mark (icon) to post-launch.** Wordmark only for v1.

## Tools & alternatives

| Asset | Default | Alt |
|---|---|---|
| Name candidates | Claude prompt | Namelix, Namecheap domain ideas |
| Domain check | Namecheap bulk search | Gandi, Porkbun |
| Handle check | namechk.com | Manual per-platform |
| Trademark check | data.inpi.fr (free) | marques.expert (paid) |
| Logo wordmark | Figma + Inter | Brandmark.io, Looka |
| Colors | Radix Colors, Tailwind scale | Coolors.co |
| Fonts | Google Fonts | Fontsource, fontshare |

## Output: brand brief

Save the result as a one-page markdown file in the product folder. Minimum fields:

```markdown
# [Brand Name] — Brand Brief

- **Domain:** brand.fr
- **Handles:** @brand everywhere
- **Primary color:** #RRGGBB (Tailwind: indigo-600)
- **Accent color:** #RRGGBB
- **Font:** Inter
- **Logo:** /assets/logo.svg
- **Voice examples:** (5 lines)
```

## Templates used

None — this doc is its own template.

## Exit criteria

- [ ] Name chosen, domain registered, handles reserved
- [ ] INPI check clean
- [ ] Wordmark logo exported at 1x PNG + SVG
- [ ] Color tokens written down
- [ ] Font chosen
- [ ] 3-5 voice references written
- [ ] Total time ≤ 2 hours
