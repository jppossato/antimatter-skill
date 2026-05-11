# Design Reference Library (DESIGN.md)

How antimatter uses the local `awesome-design-md` collection to ground visual direction in a real, opinionated reference instead of a generic "clean minimal" default.

This file is the **single source of truth** for any antimatter mode that wants to anchor design in a brand reference. The mode references (`refina.md`, `vendas.md`, `site.md`) all delegate here.

---

## What it is

`DESIGN.md` is the format introduced by Google Stitch: a plain-text design system spec (YAML-flavored markdown) that AI agents read to generate UI matching a specific aesthetic. Each file captures:

- Visual theme & atmosphere
- Color palette with semantic roles (hex tokens)
- Typography rules (full hierarchy table)
- Component stylings (buttons, cards, inputs, nav, with states)
- Layout principles (spacing, grid, whitespace philosophy)
- Depth & elevation (shadow system, surfaces)
- Do's and don'ts (anti-patterns)
- Responsive behavior
- Agent prompt guide

The `awesome-design-md` repo curates 59+ of these, extracted from real sites.

## Where the catalog lives

- **Local index:** `~/.claude/awesome-design-md/design-md/<slug>/` — folder presence confirms a slug is supported. The local files are stubs that point to the online content.
- **Fetcher:** the official CLI — `npx -y getdesign@latest add <slug>` — downloads the full DESIGN.md for that slug into the current working directory as `DESIGN.md`.

## When to offer a reference

Surface this as an **optional** intake question for any mode that has a design phase. Frame it as inspiration, not constraint:

> *"Há alguma marca cujo visual te inspira? (opcional — ex: Stripe, Linear, Vercel, Apple, Notion, Spotify, Tesla, Figma, Webflow, Stripe...). Posso ancorar a direção visual nela. Se não, eu proponho do zero."*

Default to **no reference** if the user doesn't volunteer one. Don't push.

## Slug normalization

The slug the user types may not match the canonical slug (e.g. they say "linear" but the slug is `linear.app`). Resolve before fetching:

| User says | Canonical slug |
|---|---|
| linear | `linear.app` |
| cal, cal.com | `cal` |
| together, together ai | `together.ai` |
| mistral, mistral ai | `mistral.ai` |
| opencode | `opencode.ai` |
| x, xai, x.ai, twitter | `x.ai` |
| the verge, verge | `theverge` |
| meta, facebook | `meta` |

If unsure, list the matching folder names from `~/.claude/awesome-design-md/design-md/` and ask the user to pick.

## Fetch protocol

Once a slug is chosen, run from inside the deliverable folder:

```bash
cd <deliverable-folder> && npx -y getdesign@latest add <slug>
```

This produces `DESIGN.md` at the deliverable folder root. Move it to a stable location:

```bash
mkdir -p <deliverable-folder>/00-reference && mv <deliverable-folder>/DESIGN.md <deliverable-folder>/00-reference/DESIGN.md
```

Confirm the file is non-empty (≥ ~5KB; real DESIGN.md files are 15–30KB). If the fetch failed (network error, slug typo, removed brand), don't block — record the gap in `00-intake.md` and proceed with no reference.

## Sub-agent consumption protocol

When `00-reference/DESIGN.md` exists, every design-touching sub-agent MUST be told to:

1. **Read `00-reference/DESIGN.md` first.** It is the ground truth for visual tokens.
2. **Honor the tokens verbatim where listed:** color palette (with semantic roles), typography hierarchy, spacing scale, radius, shadows, motion durations.
3. **Apply their own craft to:** layout composition, section rhythm, hierarchy decisions, copy treatment, imagery direction, motion choreography. The reference defines *how things look at the atom level*; the sub-agent designs *what gets built*.
4. **Respect the do's and don'ts.** If the reference says "never use decorative gradient on text," do not use decorative gradient on text.
5. **Acknowledge in their output** that the reference was consulted — list which tokens were adopted, which were extended (with rationale), and which were intentionally diverged from (with rationale).

The reference is not a costume — it is a foundation. Sub-agents shouldn't produce a Stripe clone when given Stripe's DESIGN.md; they should produce *this client's product* built with Stripe-grade discipline.

## Sub-agent prompt template (snippet)

When spawning any design sub-agent (design-taste-frontend, emil-design-eng, ui-ux-pro-max, impeccable), include this block in the prompt **only if** `00-reference/DESIGN.md` exists:

```
DESIGN REFERENCE — IMPORTANT

A DESIGN.md reference has been chosen for this project. Read it before doing anything else:

  <absolute-path>/00-reference/DESIGN.md

Treat its color palette, typography hierarchy, spacing scale, radius, shadows, and motion
durations as ground truth. Quote them verbatim into the project tokens.

Your craft applies to layout, composition, hierarchy, and copy treatment — not to inventing
new tokens that contradict the reference.

In your output, briefly note which tokens you adopted, which you extended, and which you
intentionally diverged from (with rationale).
```

If no reference was chosen, omit the block entirely — the sub-agent works from the visual direction agreed during intake.

---

## Catalog (slugs grouped by category)

> Use this table to suggest options to the user during intake. Keep suggestions to a relevant 6–8 per project rather than dumping the full list.

### AI & LLM Platforms
`claude` · `cohere` · `elevenlabs` · `minimax` · `mistral.ai` · `ollama` · `opencode.ai` · `replicate` · `runwayml` · `together.ai` · `voltagent` · `x.ai`

### Developer Tools & IDEs
`cursor` · `expo` · `lovable` · `raycast` · `superhuman` · `vercel` · `warp`

### Backend, Database & DevOps
`clickhouse` · `composio` · `hashicorp` · `mongodb` · `posthog` · `sanity` · `sentry` · `supabase`

### Productivity & SaaS
`cal` · `intercom` · `linear.app` · `mintlify` · `notion` · `resend` · `semrush` · `zapier`

### Design & Creative Tools
`airtable` · `clay` · `figma` · `framer` · `miro` · `webflow`

### Fintech & Crypto
`coinbase` · `kraken` · `revolut` · `stripe` · `wise`

### E-commerce & Retail
`airbnb`

### Media & Consumer Tech
`apple` · `ibm` · `nvidia` · `pinterest` · `spacex` · `spotify` · `uber`

> The upstream repo also includes `meta`, `theverge`, `wired`, `playstation`, `nike`, `shopify`, `starbucks`, `mastercard`, `binance`, `bugatti`, `vodafone` — not yet present in the local clone. To use them, run `cd ~/.claude/awesome-design-md && git pull` first, or just call `npx -y getdesign@latest add <slug>` directly (the CLI fetches from the live registry, not the local clone).

### Automotive
`bmw` · `ferrari` · `lamborghini` · `renault` · `tesla`

> Note: This list reflects what's confirmed locally in `~/.claude/awesome-design-md/design-md/`. The upstream repo may add new brands — check the README for the latest catalog. Any slug present locally is supported by `npx -y getdesign@latest add <slug>`.

## Picking a fitting reference

When the user names a category instead of a brand (e.g. "fintech but luxurious"), suggest 2–3 candidates from the catalog with a one-line vibe each. Examples:

- *Fintech, premium:* `stripe` (purple gradient elegance), `revolut` (gradient cards, sleek)
- *Editorial, restrained:* `linear.app` (dark, lavender accent, technical), `notion` (warm minimalism, serif headings)
- *Luxury, monochromatic:* `apple` (premium whitespace), `tesla` (radical subtraction), `ferrari` (chiaroscuro red)
- *Developer-first, dark:* `vercel` (Geist precision), `supabase` (emerald), `warp` (terminal-native)
- *Playful, creative:* `figma` (vibrant multi-color), `framer` (motion-first), `clay` (organic shapes)
- *Editorial publishing:* `theverge` (acid-mint), `wired` (broadsheet), `notion` (warm serif)

The user picks one, you fetch, design phases consume.

## Updating the catalog

The local clone at `~/.claude/awesome-design-md/` is a git checkout of `VoltAgent/awesome-design-md`. To refresh:

```bash
cd ~/.claude/awesome-design-md && git pull
```

After pulling, regenerate the catalog above by reading the updated `README.md` if new categories or many new slugs appeared. New slugs work immediately via `npx -y getdesign@latest add <slug>` — no other config needed.
