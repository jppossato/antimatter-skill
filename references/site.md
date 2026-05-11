# antimatter site

Builds a complete multi-page website from scratch. IA → design system → copy per page → build → validate → (optional) instrument.

## Intake (6 critical questions + 1 optional)

1. **Tipo de site** — institucional, SaaS marketing, portfolio, ecommerce, blog, agency, docs
2. **Páginas necessárias** — quais? (lista: Home, About, Pricing, Contact, etc.)
3. **Conteúdo** — você tem (passar fontes) ou eu escrevo do zero (briefing por página)?
4. **Brand** — três caminhos:
   - **(a)** *guidelines existentes* (passar referências, logos, brandbook)
   - **(b)** *referência DESIGN.md* — ancorar em uma marca da biblioteca local (ex: Stripe, Linear, Vercel, Apple, Notion, Figma, Webflow). Catalog and protocol em `references/design-md-library.md`
   - **(c)** *direção do zero* — eu proponho baseado no tipo de site e no público
5. **i18n** — site é monolíngue ou precisa de múltiplos idiomas? Se múltiplos: lista (ex: pt-BR + en) e qual é default
6. **Stack tech + prioridades** — Next.js+Vercel default; SEO crítico? CMS? Performance budget?

7. *(opcional)* **Assets gerados?** — *"Precisa que eu gere hero images / ilustrações / OG images / favicons? (sim — gero via Firefly/AI / não — uso placeholders / parcial — só OG e favicon)"*. Favicon e OG são gerados por padrão mesmo se a resposta for "não", per `references/assets.md`.

Always surface the autonomous-mode option in the same message: *"Se quiser que eu rode tudo de uma vez sem pausar nos gates, me fala 'modo autônomo'."*

Capture answers + assumptions in `00-intake.md`, incluindo **i18n choice** e **assets choice** — ambos afetam Phase 4.

**If the user picked path (b)** — DESIGN.md reference — fetch it before Phase 2:

```bash
mkdir -p <deliverable-folder>/00-reference
cd <deliverable-folder>/00-reference && npx -y getdesign@latest add <slug>
```

Verify the file is non-trivial (>5KB). If the fetch failed, record the gap in `00-intake.md` and fall back to path (c).

---

## Phase 1 — Strategy & Information Architecture (parallel)

Spawn **3 sub-agents in parallel**:

```
Sub-agent A: content-strategy skill
  → Content plan per page: purpose, key messages, CTAs, success metric
  → File: 01-strategy/content-plan.md

Sub-agent B: ui-ux-pro-max skill
  → Sitemap, navigation architecture, page-to-page flow, primary user journeys
  → If i18n != monolingual: include locale-routing strategy (subpath /pt /en vs subdomain)
  → File: 01-strategy/sitemap.md

Sub-agent C: marketing:seo-audit skill
  → Keyword research per page, SEO target structure (titles, metas, schema)
  → If i18n != monolingual: keywords per locale
  → File: 01-strategy/seo-targets.md
```

### Consolidation
Synthesize into `01-strategy/foundation.md`:
- Site purpose (1 sentence)
- Audience map (who lands on which page)
- Sitemap diagram (text-based tree, with locale variants if i18n)
- Per-page brief: purpose + key message + primary CTA + SEO target
- Cross-page concerns: shared components (nav, footer, CTAs), conversion paths
- i18n strategy if applicable: routing pattern, default locale, content equivalence rules

### 🛑 GATE 1 — Foundation approval

Show `foundation.md` and ask:
> "Essa é a fundação do site (sitemap + propósito por página + SEO). Aprovar antes de começar design system + copy?"

---

## Phase 2 — Design System (parallel)

```
Sub-agent A: design-taste-frontend skill (token-focused pass)
  → Token spec: colors (OKLCH), typography scale, spacing rhythm, radius, shadows,
    motion durations/easings (sourced from references/motion.md). Component inventory:
    buttons, cards, nav, forms, sections.
  → File: 02-design-system/tokens.md + components-inventory.md

Sub-agent B: ui-ux-pro-max skill
  → Visual direction: style direction picked deliberately (editorial / Swiss / brutalism /
    luxury / bento / glassmorphism / etc. — pick from the 50+ catalog), reference moodboard,
    hero treatment, motion language (consult references/motion.md for concrete patterns)
  → File: 02-design-system/visual-direction.md
```

**If `00-reference/DESIGN.md` exists** (path b — DESIGN.md reference was chosen during intake), prepend the standard "DESIGN REFERENCE" block (see `references/design-md-library.md` → "Sub-agent prompt template") to the prompts of **both** sub-agents A and B. Tokens go to A; aesthetic + motion + composition guidance goes to B. Both must respect the reference's do's-and-don'ts.

The token spec produced by sub-agent A should adopt the reference's palette, typography hierarchy, spacing scale, radius, shadows, and motion durations verbatim. If the reference is missing a token the project needs (e.g. semantic state colors), extend with a clearly-marked "extension" section.

### Consolidation
Produce `02-design-system/handoff.md` — what the implementation phase will use as the source of truth for tokens and components. If a DESIGN.md reference is in play, the handoff explicitly notes "Tokens herdados de DESIGN.md (`<slug>`)" and lists adoptions, extensions, and intentional divergences with rationale.

---

## Phase 3 — Copy per page (parallel batch)

Spawn **N sub-agents in parallel — one per page**. Each runs the `copywriting` skill scoped to one page using the approved foundation + visual direction as context:

```
For each page in sitemap:
  Sub-agent: copywriting skill
    → Page copy: headline, subhead, sections, CTAs, FAQ if relevant
    → If i18n != monolingual: write in default locale only; locale variants in Phase 4 via i18n pipeline
    → File: 03-copy/<page-slug>.md
```

Plus **1 additional sub-agent** for site-wide micro-copy:

```
Sub-agent: copywriting skill (microcopy mode)
  → Nav labels, button states, error messages, empty states, loading states,
    success confirmations, 404, form validation copy
  → After draft, invoke `humanizer` over the output before finalizing
  → File: 03-copy/microcopy.md
```

**Humanizer gate (cross-cutting, applies to all copy sub-agents in this batch):** every copy file produced in Phase 3 must pass through the `humanizer` skill before Gate 2. The N page sub-agents and the microcopy sub-agent each end their execution by invoking `humanizer` over their own output and applying corrections. This gate exists per the global rule in `~/.claude/CLAUDE.md`. Excluded: real testimonial quotes, proper names, literal technical specs.

### 🛑 GATE 2 — Design + copy approval (BUNDLED)

Show **all three together**: visual direction, design system tokens, and sample page copy (Home + 1 other key page). Ask:
> "Esse é o pacote: direção visual + tokens + amostra de copy de Home e [outra página]. Aprovar antes de implementar todas as páginas? Se algo precisa mudar — tom, layout, ou tokens — me fala agora, antes de partir pro código."

This is the user's last cheap edit point before code is written. Iterate Phase 2 (design system) or Phase 3 (copy) as needed — don't push to Phase 4 until they say go.

---

## Phase 4 — Implementation (parallel where possible)

Spawn sub-agents based on project structure:

Both implementation sub-agents below receive `references/motion.md` + `references/components.md` + `references/assets.md` as input paths and have access to `mcp__Shadcn_UI__*`, `mcp__@21st-dev/magic__*`, and `mcp__adb-mcp-photoshop__*` (Firefly) MCPs.

```
Sub-agent A: emil-design-eng skill
  → Shared components from inventory: Nav, Footer, Button, Card, Section primitives,
    Form components. Built once, reused across pages.
  → Source per heuristic in components.md:
       - Primitives (Button, Card, Form, Input) → shadcn/ui MCP
       - Rich shared components (animated nav, custom hero shell, scrollytelling section) → /ui via Magic MCP
       - Brand-signature → manual
  → Each component gets 04-implementation/components/<name>/SOURCE.md
  → File: 04-implementation/components/

Sub-agent B: vercel-react-best-practices skill (consults nextjs-app-router-patterns if applicable)
  → Next.js project scaffold + per-page implementation using shared components.
    App Router, metadata API for SEO, sitemap.xml, robots.txt, app/opengraph-image.tsx.
  → If i18n != monolingual: configure routing (next-intl preferred), locale-aware metadata,
    hreflang tags, locale switcher component
  → For page-specific rich components, also consult Magic MCP via /ui where it speeds delivery
    without breaking the design system from Phase 2
  → File: 04-implementation/app/
```

**Sub-agent C (conditional — only if assets were requested during intake): asset generator**

```
Reference: references/assets.md
→ Generate hero images / section visuals / OG images / favicons per assets.md heuristic
→ Source priority: Adobe Firefly MCP → ai-image-generation → og-image-design (for OG specifically)
→ ALWAYS generate (regardless of intake): favicon set (app/icon.tsx + app/apple-icon.tsx)
  and OG images (app/opengraph-image.tsx — one per route, dynamic via App Router)
→ Output: 04-implementation/public/ + 04-implementation/app/{icon,opengraph-image,apple-icon}.tsx
→ Document each generated asset in 04-implementation/public/ASSETS.md
```

If many pages, spawn additional page-specific sub-agents in a second batch (don't try to build 10+ pages in one sub-agent — split for context safety).

---

## Phase 4.5 — Capture (Playwright, sequential — runs BEFORE validation)

After implementation lands across all pages, build the site locally and capture evidence per page so the Phase 5 sub-agents audit real artifacts. Spawn **1 sub-agent** invoking the `webapp-testing` skill (consults `playwright-best-practices` for deterministic-wait patterns, test isolation, trace strategy):

```
Sub-agent: webapp-testing skill (Playwright)
  Setup:
    - cd 04-implementation && npm run build && npm start
    - Read sitemap.md (Phase 1) to enumerate all routes (per locale if i18n)
  Capture (PER PAGE, PER LOCALE if i18n):
    1. Screenshots at 320, 375, 768, 1024, 1440 — full-page + above-fold
    2. Lighthouse run (production build, mobile + desktop) — perf, a11y, SEO, best-practices
    3. Console logs (errors, warnings)
    4. Network: LCP element + blocking resources
    5. Hover/focus states on primary CTAs of each page
    6. Reduced-motion screenshot (one viewport with `prefers-reduced-motion: reduce`)
  Capture (CROSS-PAGE):
    7. Nav transitions: click each top-nav item and verify route change + no layout shift
    8. Footer rendering consistency across pages
    9. 404 page render
    10. OG images: GET /opengraph-image (and per-route variants) → assert 200 + dimensions
    11. Favicon: GET /icon and /apple-icon → assert 200
    12. Locale switcher (if i18n): assert switching locales preserves route
  Output: 04-implementation/_evidence/
    ├── <page-slug>/
    │   ├── screenshots/<viewport>-{full,fold}.png
    │   ├── screenshots/reduced-motion.png
    │   ├── lighthouse-{mobile,desktop}.json
    │   ├── console.log
    │   └── network.json
    ├── og-images/<route>.png
    ├── nav-transitions.json
    └── 404.png
```

If the build fails or any page returns 5xx, do NOT advance to Phase 5 — return to Phase 4 with the error log + which page broke.

---

## Phase 5 — Validation (parallel)

Spawn **5 sub-agents in parallel**, each with the path to `04-implementation/_evidence/` so they audit real screenshots + Lighthouse output per page instead of inferring from code. Each lens is distinct — no redundancy:

```
Sub-agent A: accessibility skill (a11y lens, WCAG 2.2 AA, rigorous)
  → Keyboard nav full traversal across all pages, color contrast, focus indicators,
    focus return on modals, aria-live on dynamic content, prefers-reduced-motion fallback
    (compare _evidence reduced-motion screenshots vs normal), semantic HTML audit
  → MUST consult evidence/<page>/lighthouse-*.json + screenshots for focus-indicator audit
  → File: 05-validation/accessibility.md

Sub-agent B: webapp-testing skill (regression + E2E lens)
  → Consults playwright-best-practices for patterns
  → Visual regression: re-capture and diff against _evidence/<page>/screenshots/ for stability
  → E2E flows: nav-between-pages, primary CTA submission per page, form validation,
    smooth scroll anchors, mobile menu toggle, locale switcher (if i18n)
  → Cross-browser smoke: chromium baseline + firefox + webkit on Home above-fold
  → Reduced-motion + prefers-color-scheme assertions
  → File: 05-validation/test-results.md

Sub-agent C: SEO lens (combined keyword + technical)
  → Invokes BOTH marketing:seo-audit (keyword/content validation) AND technical-seo-checker
    (Core Web Vitals, crawl, indexing, mobile, schema, sitemap, robots, canonical, hreflang)
  → MUST consult evidence/<page>/lighthouse-*.json SEO category per page
  → If i18n: validate hreflang tags + locale-correct canonicals per page
  → File: 05-validation/seo-final.md

Sub-agent D: performance skill (CWV lens)
  → Deep CWV audit beyond Lighthouse score per page: LCP element, INP profiling,
    CLS root causes, bundle analysis, render-blocking resources, image optimization
  → MUST consult _evidence/<page>/lighthouse-*.json + network.json
  → Compare against SKILL.md targets (LCP < 2.5s, CLS < 0.1, INP < 200ms) per page
  → File: 05-validation/performance.md

Sub-agent E: impeccable skill (craft lens, final overall pass)
  → Anti-template, specificity, designed states, copy clarity, brand consistency
  → DOES NOT redo a11y, perf, or SEO — those are A, D, C respectively. Focus on craft.
  → Also checks that every visible asset has an entry in 04-implementation/public/ASSETS.md
  → File: 05-validation/quality-pass.md
```

Each lens is mutually exclusive: a11y ≠ perf ≠ SEO ≠ regression ≠ craft. No two sub-agents audit the same dimension.

If Critical issues → loop back to relevant phase, then re-run Phase 4.5 to refresh evidence before re-validating. Don't ship a site that fails the non-negotiables.

---

## Phase 6 — Instrumentation (optional, post-validation)

Offered in the README as an opt-in. If the user accepts during intake or after Phase 5 ships, spawn **1 sub-agent**:

```
Sub-agent: instrumentation setup
  Skills consulted: analytics-tracking + ab-test-analysis
  → Generate analytics snippet for the user's chosen platform (one of: GA4 / Plausible / PostHog)
  → Wire conversion events per page: primary CTA clicks, form submits, scroll-depth,
    outbound link clicks, search queries (if site has search)
  → If i18n: ensure events fire per-locale with locale dimension
  → Produce 3 prioritized A/B test hypotheses for the highest-traffic conversion page
    (usually Home or Pricing) with sample-size estimates given expected traffic
  → File: 06-instrumentation/setup.md + ab-plan.md + code snippets ready to paste
```

Skip Phase 6 if the user declines. Don't push it.

---

## Final Deliverable Structure

```
antimatter-site-{date}/
├── 00-intake.md                  ← includes i18n choice + assets choice + instrumentation opt-in
├── 01-strategy/
│   ├── content-plan.md
│   ├── sitemap.md
│   ├── seo-targets.md
│   └── foundation.md             ← gate 1 approved
├── 02-design-system/
│   ├── tokens.md
│   ├── components-inventory.md
│   ├── visual-direction.md
│   └── handoff.md
├── 03-copy/
│   ├── home.md
│   ├── about.md
│   ├── ... (one per page)
│   └── microcopy.md
├── 04-implementation/            ← Next.js project
│   ├── app/                      ← includes opengraph-image.tsx, icon.tsx, apple-icon.tsx
│   ├── components/
│   ├── lib/
│   ├── styles/
│   ├── public/
│   │   └── ASSETS.md             ← prompts/sources/licenses per generated asset
│   └── _evidence/                ← Phase 4.5 Playwright capture (per-page, per-locale)
├── 05-validation/
│   ├── accessibility.md
│   ├── test-results.md
│   ├── seo-final.md
│   ├── performance.md
│   └── quality-pass.md
├── 06-instrumentation/           ← OPTIONAL, only if user opted in
│   ├── setup.md
│   └── ab-plan.md
└── README.md                     ← exec summary + deploy + future iterations
```

The README includes:
- Site purpose + audience map
- Page-by-page summary
- i18n configuration (if applicable)
- Tech stack + how to run locally
- Deploy command (Vercel)
- SEO posture (target keywords per page, per locale if i18n)
- Suggested first iterations (link to 06-instrumentation/ab-plan.md if Phase 6 ran)
