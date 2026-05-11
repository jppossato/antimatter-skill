# antimatter refina

Refines an existing page (live URL or local code) until it's perfect. Diagnoses → fixes → validates → (optional) instruments.

## Intake (4 critical questions + 2 optional)

Ask only what isn't already in the user's first message:

1. **URL ou path do projeto?** — onde está a página a ser refinada
2. **Goal da página?** — vender, capturar lead, informar, demonstrar, onboarding
3. **O que te incomoda?** — sintomas específicos ("CTA está fraco", "ninguém lê até o fim") ou hunch geral ("parece amador")
4. **Tem dados?** — analytics, heatmaps, gravações de sessão, ou só avaliação subjetiva
5. *(opcional)* **Referência visual?** — *"Quer ancorar o refinamento em alguma marca? (ex: Stripe, Linear, Vercel, Apple, Notion). Se sim, eu puxo o DESIGN.md dela e os refinamentos visuais herdam aqueles tokens. Se não, refino dentro da identidade atual da página."* — Catalog and protocol live in `references/design-md-library.md`.
6. *(opcional)* **Assets gerados?** — *"Se o refinamento precisar de hero image / ilustrações / OG image novas, quer que eu gere? (sim — via Firefly/AI / não / já tenho)"* — per `references/assets.md`.

If the user only gives a URL with no context, ask all 4 (treat #5 and #6 as truly optional — only mention them if relevant signals appear). If they describe the problem in detail, you may already have answers and only need to confirm gaps.

Always surface the autonomous-mode option in the same message: *"Se quiser que eu rode tudo de uma vez sem pausar nos gates, me fala 'modo autônomo'."*

Capture answers + your assumptions in `00-intake.md` before proceeding.

**If the user picked a brand reference** in #5, fetch it before Phase 1:

```bash
mkdir -p <deliverable-folder>/00-reference
cd <deliverable-folder>/00-reference && npx -y getdesign@latest add <slug>
```

Verify the file exists and is non-trivial (>5KB). If the fetch failed, record the gap in `00-intake.md` and proceed without a reference.

---

## Phase 1 — Diagnosis

### 1a — Evidence capture (Playwright, sequential — runs FIRST)

**If the input is a URL (live page) or a local code project that can be served**, capture visual + technical evidence before spawning the diagnosis sub-agents. This grounds every downstream critique in real artifacts instead of inferred behavior.

Spawn **1 sub-agent** invoking the `webapp-testing` skill (consults `playwright-best-practices` for patterns):

```
Sub-agent: webapp-testing skill
  Inputs: URL or local server (start via `npm run dev` / `next start` if local code)
  Tasks:
    1. Screenshots at 320, 375, 768, 1024, 1440 — full-page + above-fold
    2. Console logs (errors, warnings)
    3. Network waterfall summary (LCP element, blocking resources)
    4. Lighthouse run (performance + a11y + SEO + best-practices baseline scores)
    5. Hover/focus state captures on primary CTAs
    6. Reduced-motion screenshot (one viewport with prefers-reduced-motion: reduce)
  Output folder: 01-diagnosis/_evidence/
    ├── screenshots/<viewport>-{full,fold}.png
    ├── screenshots/reduced-motion.png
    ├── console.log
    ├── network.json
    ├── lighthouse.json
    └── states/<element>-{hover,focus}.png
```

Skip 1a only if the input is design-only (Figma link, mockup) with no rendered surface — record the gap in `00-intake.md`.

### 1b — Diagnosis sub-agents (parallel — runs AFTER 1a)

Spawn **5 sub-agents in parallel** in a single message. Each gets the same input (URL/code + intake context + **path to `01-diagnosis/_evidence/`**) but runs a different audit lens. No two lenses overlap.

```
Sub-agent A: impeccable skill (craft + UX critique lens)
  → Visual critique (typography, layout, hierarchy, designed states, motion quality),
    information architecture, fluxo de atenção, friction points
  → MUST consult evidence/screenshots/* (full-page) + states/* before writing critique
  → File: 01-diagnosis/craft-critique.md

Sub-agent B: landing-page-auditor skill (CRO lens)
  → CRO audit across the 10 dimensions, prioritized issue list
  → MUST consult evidence/lighthouse.json + above-fold screenshots
  → File: 01-diagnosis/cro-audit.md

Sub-agent C: accessibility skill (a11y lens, WCAG 2.2 AA)
  → Keyboard nav, color contrast, focus indicators, focus return on modals,
    aria-live on dynamic content, prefers-reduced-motion fallback, semantic HTML
  → MUST consult evidence/lighthouse.json + states/* + reduced-motion screenshot
  → File: 01-diagnosis/accessibility.md

Sub-agent D: performance skill (CWV lens)
  → Deep CWV audit beyond Lighthouse score: LCP element, INP profiling on CTAs,
    CLS root causes, bundle analysis, render-blocking resources, image optimization
  → MUST consult evidence/lighthouse.json + network.json
  → Compare against targets (LCP < 2.5s, CLS < 0.1, INP < 200ms)
  → File: 01-diagnosis/performance.md

Sub-agent E: technical-seo-checker skill (SEO lens)
  → Crawlability, indexing, meta tags, schema, canonical, robots, sitemap, hreflang,
    mobile-friendliness signals beyond Lighthouse SEO category
  → MUST consult evidence/lighthouse.json + page source
  → Output: severity-ranked issues (Critical = blocking indexation, High = ranking loss)
  → File: 01-diagnosis/seo.md
```

Each sub-agent saves its output to `01-diagnosis/<lens>.md` and references the specific evidence files it cited.

### Consolidation
After all 5 return, **you** (orchestrator) synthesize their findings into a single prioritized issue list at `01-diagnosis/issues.md`:

```markdown
# Consolidated Diagnosis

## Critical (must fix)
1. [Issue] — sources: [CRO + a11y agree]
2. ...

## High
...

## Medium
...

## Low / nice-to-have
...
```

Deduplicate where multiple lenses flagged the same issue (those are the highest-confidence wins). Note disagreements explicitly — sometimes craft-critique wants to remove what CRO wants to keep.

### 🛑 GATE 1 — User approval

Show the consolidated issue list and ask:
> "Esses são os issues priorizados. Aprovar para entrar em refinamento? Quer que eu pule algum, adicione algo, ou mude prioridades?"

Wait for explicit OK before Phase 2.

---

## Phase 2 — Refinement (parallel)

Based on the approved issue list, spawn sub-agents per lens — only the ones whose lens has Critical/High items. Don't spawn empty refinement passes.

```
Sub-agent A: copywriting skill (only if copy issues exist)
  → Rewrite copy where flagged. Before finalizing, invoke `humanizer` over the rewrite
    (global rule). Output: revised copy file with diff annotations + humanizer pass log
  → File: 02-refinement/copy-revisions.md

Sub-agent B: design-taste-frontend skill (only if visual issues exist)
  → Propose visual upgrades for flagged design issues. Output: design notes + token adjustments
    (consult references/motion.md if motion adjustments are in scope)
  → File: 02-refinement/design-upgrades.md

Sub-agent C: emil-design-eng skill (always — handles structural/component/motion)
  → Refactor structural/component/motion issues. Output: code changes (or change spec if no
    code access) using Before/After/Why table format. Consult references/motion.md for
    Framer Motion implementations and references/components.md for sourcing.
  → File: 02-refinement/code-refactor-plan.md

Sub-agent D: asset generator (CONDITIONAL — only if assets were requested + visual issues need
                              new imagery)
  → Reference: references/assets.md
  → Generate replacement hero / OG / favicon per intake decisions
  → File: 02-refinement/assets-plan.md + actual asset files staged for Phase 3
```

**If `00-reference/DESIGN.md` exists** (brand reference was chosen during intake), prepend the standard "DESIGN REFERENCE" block (see `references/design-md-library.md` → "Sub-agent prompt template") to the prompts of sub-agents B, C, and D. Sub-agent A (copy) doesn't need it.

### 🛑 GATE 2 — User approval (BUNDLED)

Show **all proposed changes together**: copy diff + visual upgrades + code refactor plan + assets plan (if any). Ask:
> "Esse é o pacote de refinamentos. Aprovar para implementar?"

If the user wants tweaks, iterate within Phase 2 before moving on. Don't push to Phase 3 until they say go.

---

## Phase 3 — Implementation

If the project is code (not just design):
- Apply the approved changes to the codebase
- Use the project's existing patterns and conventions (read neighboring files first)
- Honor the existing tech stack — don't introduce new libraries unless explicitly approved
- **Component swaps:** if the refinement plan introduces *new* components (not just edits), consult `references/components.md` — prefer shadcn/ui MCP for primitives, 21st.dev Magic MCP (`/ui`) for rich components, manual only when the new piece is a brand signature. Each new component gets a `SOURCE.md` per the protocol.
- **Motion adjustments:** apply `references/motion.md` patterns (consult before changing any timing/easing/transform).
- **Asset swaps:** apply assets from sub-agent D (Phase 2) — replace files in `public/`, update `app/opengraph-image.tsx` if changed, update `public/ASSETS.md`.

If the project is design-only or external (you can't edit):
- Produce a "change spec" document with exact copy, exact tokens, exact component changes
- Annotated screenshots if useful
- Reference `components.md` heuristic for any "use shadcn block X" or "Magic generates Y" suggestions in the spec

Save to `03-implementation/`.

---

## Phase 4 — Validation (parallel)

Spawn **4 sub-agents in parallel**, each with the path to `01-diagnosis/_evidence/` (baseline) and the live refined surface. Each lens is distinct from the others:

```
Sub-agent A: webapp-testing skill (regression + E2E lens)
  → Consults playwright-best-practices for patterns
  → Visual regression: re-capture screenshots at 320/375/768/1024/1440 and diff
    against 01-diagnosis/_evidence/screenshots/ to prove the fixes landed
  → Lighthouse re-run: compare perf + a11y + SEO scores against the baseline
  → E2E flows: primary CTA click + form submit if present
  → Console logs: assert no new errors introduced
  → File: 04-validation/regression.md + visual-diffs/

Sub-agent B: accessibility skill (a11y lens — re-check)
  → Re-run a11y audit. Confirm Critical/High items from Phase 1 are resolved.
  → File: 04-validation/accessibility.md

Sub-agent C: performance skill (CWV lens — re-check)
  → Re-run perf audit. Confirm Critical/High items from Phase 1 are resolved.
  → Diff against baseline lighthouse.json — show before/after numbers
  → File: 04-validation/performance.md

Sub-agent D: impeccable skill (final craft pass)
  → Does this clear the non-negotiables in SKILL.md?
  → Anti-template, specificity, designed states, brand consistency
  → DOES NOT redo a11y or perf — those are B and C. Focus on craft & opinion.
  → File: 04-validation/quality-pass.md
```

Each lens is mutually exclusive: regression ≠ a11y ≠ perf ≠ craft. No two sub-agents audit the same dimension.

If validation finds regressions or unresolved Critical issues, loop back to Phase 3 until clean.

---

## Phase 5 — Instrumentation (optional, post-validation)

Offered in the README as an opt-in. If the refined page lacks analytics OR the user wants better measurement, spawn **1 sub-agent**:

```
Sub-agent: instrumentation setup
  Skills consulted: analytics-tracking + ab-test-analysis
  → Audit existing analytics (if any) — what's tracked vs what should be
  → Generate analytics snippet for the user's chosen platform (GA4 / Plausible / PostHog)
  → Wire conversion events: CTA clicks, form submits, scroll-depth, key interactions
  → Produce A/B test hypotheses for the fixes that landed in Phase 3 (validate the
    refinement quantitatively, not just qualitatively)
  → File: 05-instrumentation/setup.md + ab-plan.md
```

Skip Phase 5 if the user declines or already has analytics dialed in.

---

## Final Deliverable Structure

```
antimatter-refina-{date}/
├── 00-intake.md
├── 01-diagnosis/
│   ├── _evidence/              ← Phase 1a Playwright capture
│   ├── craft-critique.md
│   ├── cro-audit.md
│   ├── accessibility.md
│   ├── performance.md
│   ├── seo.md
│   └── issues.md              ← consolidated, prioritized
├── 02-refinement/
│   ├── copy-revisions.md
│   ├── design-upgrades.md
│   ├── code-refactor-plan.md
│   └── assets-plan.md          ← OPTIONAL, only if asset sub-agent ran
├── 03-implementation/         ← actual code changes (or change spec)
├── 04-validation/
│   ├── visual-diffs/
│   ├── regression.md
│   ├── accessibility.md
│   ├── performance.md
│   └── quality-pass.md
├── 05-instrumentation/         ← OPTIONAL, only if user opted in
│   ├── setup.md
│   └── ab-plan.md
└── README.md                  ← summary + before/after + next steps
```

The README ends with a short "what changed and why" narrative the user can paste into a PR description or share with their team, plus baseline-vs-final Lighthouse numbers.
