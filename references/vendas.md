# antimatter vendas

Builds a complete, validated sales page from scratch. Strategy → copy → design → build → validate → (optional) instrument. A sales page has **one job: vender**. VSL is an *optional* asset, not a requirement.

## Intake (6 critical questions + 1 optional)

1. **Produto** — nome + o que faz em 1 frase + categoria (curso, SaaS, coaching, info, físico)
2. **Avatar** — quem é (cargo, idade, contexto), maior dor, maior desejo
3. **Promessa** — transformação concreta de X para Y (com timeframe se possível)
4. **Oferta** — quatro sub-itens, peça todos:
   - Preço (valor, à vista/parcelado)
   - Garantia (dias, condições)
   - Bônus (lista)
   - Provas (depoimentos com números, casos, antes/depois — ou "nenhuma ainda" se for novo)
5. **VSL?** — três caminhos:
   - **(a)** *já tem VSL* (passar URL/MP4 do player a embedar)
   - **(b)** *quer VSL mas precisa de roteiro* — spawno `vsl-scriptwriter` em Phase 2a
   - **(c)** *página puramente textual sem vídeo* — hero ganha demo loop, imagem hero gerada ou ilustração; sem player
6. **Stack tech** — Next.js+Vercel é default; confirmar ou trocar
7. *(opcional)* **Referência visual?** — *"Há alguma marca cujo visual te inspira para essa página? (ex: Stripe, Linear, Vercel, Apple, Notion, Tesla, Figma). Posso ancorar a direção visual nela. Se não, eu proponho do zero baseado no avatar e na promessa."* — Catalog and protocol live in `references/design-md-library.md`. Suggest 2–3 fitting brands based on category (e.g. premium B2B → `linear.app` / `stripe`; creator/info → `notion` / `webflow`; luxury → `apple` / `tesla`).

Always surface the autonomous-mode option in the same message: *"Se quiser que eu rode tudo de uma vez sem pausar nos gates, me fala 'modo autônomo'."*

Also ask once during intake if the user wants generated hero/section visuals: *"Precisa que eu gere hero image / ilustrações? (sim — gero via Adobe Firefly MCP ou AI image gen / não — uso placeholders / já tenho)"*. If yes, the assets sub-agent in Phase 4 is enabled per `references/assets.md`.

If the user provides a thorough briefing, skip the questions you already have answers for. Always capture answers + assumptions in `00-intake.md`, including the **VSL path** (a/b/c) — every downstream phase branches on it.

**If the user picked a brand reference** in #7, fetch it before Phase 3:

```bash
mkdir -p <deliverable-folder>/00-reference
cd <deliverable-folder>/00-reference && npx -y getdesign@latest add <slug>
```

Verify the file is non-trivial (>5KB). If the fetch failed, record the gap in `00-intake.md` and proceed without a reference.

**No proof yet?** This is common for new products. Don't block — flag "proof TBD" as a known gap, scaffold the social-proof section with clearly-marked placeholders, and pass through validation without looping. Surface this in intake explicitly.

---

## Phase 1 — Strategy (parallel)

Spawn **2 sub-agents in parallel**:

```
Sub-agent A: content-strategy skill
  → Output: positioning, big idea, ângulo, key messages hierarchy
  → File: 01-strategy/positioning.md

Sub-agent B: marketing:competitive-brief skill
  → Output: 3-5 main competitors, their angles, gaps to exploit
  → File: 01-strategy/competitive.md
```

### Consolidation
You synthesize both into `01-strategy/foundation.md`:
- Avatar one-pager (refined from intake)
- Big Idea (the angle the entire page hinges on)
- Promise + proof structure
- Key messages hierarchy (primary, supporting, tertiary)
- Differentiation vs each main competitor

### 🛑 GATE 1 — Strategy approval

Show `foundation.md` and ask:
> "Essa é a fundação estratégica. Aprovar antes de partir pra copy/design?"

A weak foundation makes everything downstream worse. Don't skip this gate.

---

## Phase 2 — Copy (+ Script, condicional)

### 2a — Parallel generation

The sub-agent fan-out depends on the VSL path captured in `00-intake.md`:

**Path (a) — VSL ready** OR **Path (c) — no VSL**:
Spawn **1 sub-agent**:

```
Sub-agent: copywriting skill (orchestrating marketing:draft-content patterns)
  → Page copy: headline + subhead, hero, problem section, solution, features→outcomes,
    social proof scaffolding, offer, FAQ, CTA repetitions
  → If path (c): also write a 2–3 line "demo caption" for the hero loop/static visual
  → File: 02-copy/page-copy.md
```

**Path (b) — needs VSL script**:
Spawn **2 sub-agents in parallel**:

```
Sub-agent A: vsl-scriptwriter skill
  → Full VSL script (all 12 phases), scene directions, on-screen text, timing
  → File: 02-copy/vsl-script.md

Sub-agent B: copywriting skill (orchestrating marketing:draft-content patterns)
  → Page copy: headline + subhead, hero (around VSL player), problem section, solution,
    features→outcomes, social proof scaffolding, offer, FAQ, CTA repetitions
  → File: 02-copy/page-copy.md
```

### 2b — Sequential consolidation (1 sub-agent, runs after 2a completes)

```
Sub-agent C: marketing:brand-review skill
  → Input: outputs from 2a (vsl-script.md if path b, plus page-copy.md)
  → Output: voice-consistent version with severity-graded fixes (deviations, claims, disclaimers)
  → Then invoke `humanizer` skill over the brand-reviewed copy (global rule)
  → Final file: 02-copy/final-copy.md
```

Do NOT spawn C in parallel with 2a — it must read its outputs to do its job.

The `humanizer` pass at the end of 2b is non-negotiable: it strips em dash overuse, rule-of-three patterns, AI vocabulary, and other tells per `~/.claude/CLAUDE.md` global rule. Excluded from humanization: real testimonial quotes, proper names, literal price/timeframe specs.

---

## Phase 3 — Structure & Design (parallel)

```
Sub-agent A: ui-ux-pro-max skill
  → Page architecture: section order, hierarchy, fluxo de atenção,
    above-the-fold composition, CTA placement strategy
  → If VSL path = (a) or (b): wireframe includes player position + size + sticky behavior
  → If VSL path = (c): wireframe replaces player slot with hero visual (image, loop, or
    interactive demo) and adjusts above-fold composition accordingly
  → File: 03-design/wireframe.md (text-based wireframe + section anatomy)

Sub-agent B: design-taste-frontend skill
  → Visual direction: style direction (editorial / brutalism / glassmorphism / luxury / etc.),
    palette (OKLCH tokens), typography pairing, motion language, reference inspiration
  → File: 03-design/visual-direction.md
```

**If `00-reference/DESIGN.md` exists** (brand reference was chosen during intake), prepend the standard "DESIGN REFERENCE" block (see `references/design-md-library.md` → "Sub-agent prompt template") to the prompt for sub-agent B. The visual direction it produces must adopt the reference's tokens (palette, typography, spacing, radius, shadows, motion durations) verbatim, while applying its own craft to layout composition and section rhythm. Sub-agent A (architecture) doesn't need the block — composition is its job, not tokens.

When the visual-direction.md is consolidated, it should explicitly note: "Tokens herdados de DESIGN.md (`<slug>`)" with a short list of which tokens were adopted, extended, or intentionally diverged from.

### 🛑 GATE 2 — Copy + Design approval (BUNDLED)

Show **all three together**: final copy (from Phase 2b), wireframe, visual direction. Ask:
> "Esse é o pacote completo: copy + estrutura + direção visual. Aprovar antes de implementar? Se algo precisa mudar — copy, layout, ou visual — me fala agora, antes de partir pro código."

This is the user's last cheap edit point. Copy and design are coupled — if the visual direction doesn't fit the copy tone, or vice versa, fix here. After this gate, edits cost code rewrites.

If the user wants changes, iterate Phase 2 (copy) and/or Phase 3 (design) before moving on. Don't push to Phase 4 until they say go.

---

## Phase 4 — Implementation

Spawn sub-agents in parallel based on what's needed:

**Sub-agent 1 (always): implementation builder**

```
Skills consulted: emil-design-eng + vercel-react-best-practices + nextjs-app-router-patterns (if installed)
References: motion.md + components.md (component-sourcing protocol) + assets.md (asset sourcing)
Available MCPs: shadcn/ui (mcp__Shadcn_UI__*) and 21st.dev Magic (mcp__@21st-dev/magic__*)
→ Build the actual Next.js page using the approved copy + wireframe + visual direction
→ Include: hero, all sections, [VSL player IF path a or b — otherwise hero visual slot],
  CTAs, social proof, FAQ accordion, offer stack, footer
→ Source components per heuristic in references/components.md:
     - Primitives (Button, Dialog, Input, Form, Accordion) → shadcn/ui MCP
     - Rich components (animated hero, custom pricing, magnetic CTA, scrollytelling) → /ui via Magic MCP
     - Brand-signature components → manual via emil-design-eng
→ Apply tokens from 03-design/visual-direction.md to ALL components regardless of source
→ Apply motion patterns from references/motion.md where animation is justified
→ Document each component in 04-implementation/components/<name>/SOURCE.md
→ Mobile-first responsive (test at 375px)
→ Accessibility: semantic HTML, ARIA where needed, keyboard nav, prefers-reduced-motion
→ File: 04-implementation/ (full code)
```

**Sub-agent 2 (conditional — only if assets were requested during intake): asset generator**

```
Reference: references/assets.md
→ Generate hero image / section visuals / OG image / favicon per assets.md heuristic
→ Source priority: Adobe Firefly MCP → AI image-gen skill → designer fallback spec
→ Output: 04-implementation/public/ (assets) + 04-implementation/app/opengraph-image.tsx
→ Document each generated asset in 04-implementation/public/ASSETS.md (prompt used,
  source, license, fallback)
```

If the user has an existing project, integrate into their structure. If greenfield, scaffold a minimal Next.js project.

---

## Phase 4.5 — Capture (Playwright, sequential — runs BEFORE validation)

After implementation lands, build the page locally and capture evidence so the Phase 5 sub-agents can audit real artifacts instead of inferring from code. Spawn **1 sub-agent** invoking the `webapp-testing` skill (consults `playwright-best-practices` for deterministic-wait patterns, test isolation, and trace strategy):

```
Sub-agent: webapp-testing skill (Playwright)
  Setup:
    - cd 04-implementation && npm run build && npm start (or `next start`)
    - Wait for server ready
  Capture:
    1. Screenshots at 320, 375, 768, 1024, 1440 — full-page + above-fold
    2. Lighthouse run (production build, mobile + desktop) — perf, a11y, SEO, best-practices
    3. Console logs (errors, warnings)
    4. Network: LCP element + blocking resources
    5. CTA hover/focus states + form-field focus rings
    6. Reduced-motion screenshot (one viewport with `prefers-reduced-motion: reduce`)
    7. IF VSL path = (a) or (b): confirm player area renders without layout shift (CLS check)
       IF VSL path = (c): confirm hero visual renders (image loaded, no broken asset)
  Output: 04-implementation/_evidence/
    ├── screenshots/<viewport>-{full,fold}.png
    ├── screenshots/reduced-motion.png
    ├── lighthouse-{mobile,desktop}.json
    ├── console.log
    ├── network.json
    └── states/<element>-{hover,focus}.png
```

If the build fails, do NOT advance to Phase 5 — return to Phase 4 with the error log.

---

## Phase 5 — Validation (parallel)

Spawn **5 sub-agents in parallel**, each with the path to `04-implementation/_evidence/` so they audit real screenshots + Lighthouse output instead of inferring from code. Each lens is distinct — no overlap with the others:

```
Sub-agent A: landing-page-auditor skill (CRO lens)
  → CRO audit of the BUILT page using above-fold screenshots + Lighthouse signals
  → Friction map, CTA-to-promise alignment, social proof placement
  → File: 05-validation/cro-audit.md

Sub-agent B: webapp-testing skill (regression + E2E lens)
  → Consults `playwright-best-practices` skill for deterministic-wait patterns,
    test isolation, trace strategy
  → Visual regression: re-run captures and diff against _evidence/screenshots/ for stability
  → E2E flows: primary CTA click → checkout/lead form, FAQ accordion expand,
    smooth scroll to anchor sections, VSL play button (if path a/b and real player wired)
  → Cross-browser smoke: chromium baseline + firefox + webkit on Home above-fold
  → Reduced-motion + prefers-color-scheme assertions
  → File: 05-validation/test-results.md

Sub-agent C: accessibility skill (a11y lens, rigorous WCAG 2.2 AA)
  → Keyboard nav full traversal, color contrast against tokens, focus indicators,
    focus return on modals, aria-live on dynamic content, prefers-reduced-motion
    fallback verification, screen-reader semantic audit
  → MUST consult _evidence/screenshots + reduced-motion.png + lighthouse a11y category
  → File: 05-validation/accessibility.md

Sub-agent D: performance skill (CWV lens)
  → Deep CWV audit beyond Lighthouse score: LCP element validation, INP profiling on CTAs,
    CLS root causes, bundle analysis, render-blocking resources, image optimization audit
  → MUST consult _evidence/lighthouse-{mobile,desktop}.json + network.json
  → Compare against SKILL.md targets (LCP < 2.5s, CLS < 0.1, INP < 200ms)
  → File: 05-validation/performance.md

Sub-agent E: impeccable skill (craft lens, final overall pass)
  → Anti-template check, specificity, designed states, brand consistency, copy clarity
  → DOES NOT redo a11y or perf — those are C and D. Focus on craft & opinion.
  → File: 05-validation/quality-pass.md
```

Each lens is mutually exclusive: CRO ≠ a11y ≠ perf ≠ regression ≠ craft. No two sub-agents audit the same dimension.

If any sub-agent flags Critical issues → loop back to the relevant phase (usually Phase 4) to fix, then re-run Phase 4.5 to refresh evidence before re-validating.

---

## Phase 6 — Instrumentation (optional, post-validation)

Offered in the README as an opt-in. If the user accepts during intake (*"Quer que eu já deixe analytics + plano de A/B test prontos?"*) or after Phase 5 ships, spawn **1 sub-agent**:

```
Sub-agent: instrumentation setup
  Skills consulted: analytics-tracking + ab-test-analysis
  → Generate analytics snippet for the user's chosen platform (one of: GA4 / Plausible / PostHog)
  → Wire conversion events: CTA clicks, form submits, scroll-depth, VSL play (if path a/b)
  → Produce 3 prioritized A/B test hypotheses (above-fold headline, CTA copy, offer framing
    are the usual top three) with sample-size estimates given expected traffic
  → File: 06-instrumentation/setup.md + ab-plan.md + code snippets ready to paste
```

Skip Phase 6 if the user declines. Don't push it.

---

## Final Deliverable Structure

```
antimatter-vendas-{date}/
├── 00-intake.md                  ← includes VSL path (a/b/c), assets choice, instrumentation opt-in
├── 01-strategy/
│   ├── positioning.md
│   ├── competitive.md
│   └── foundation.md             ← gate 1 approved
├── 02-copy/
│   ├── vsl-script.md             ← ONLY if VSL path = (b)
│   ├── page-copy.md
│   └── final-copy.md             ← brand-voice consolidated + humanized
├── 03-design/
│   ├── wireframe.md
│   └── visual-direction.md       ← gate 2 approved
├── 04-implementation/            ← Next.js + Tailwind code
│   ├── public/                   ← generated assets (if Phase 4 asset sub-agent ran)
│   │   └── ASSETS.md             ← prompts/sources/licenses per asset
│   └── _evidence/                ← Phase 4.5 Playwright capture
├── 05-validation/
│   ├── cro-audit.md
│   ├── test-results.md
│   ├── accessibility.md
│   ├── performance.md
│   └── quality-pass.md
├── 06-instrumentation/           ← OPTIONAL, only if user opted in
│   ├── setup.md
│   └── ab-plan.md
└── README.md                     ← exec summary + deploy + iteration roadmap
```

The README includes:
- One-line product description
- Big idea + angle
- VSL path used (a/b/c) — and rationale
- Conversion expectations (based on CRO audit signals)
- Deploy command
- Iteration suggestions (links to 06-instrumentation/ab-plan.md if Phase 6 ran, else 3 quick hypotheses inline)
