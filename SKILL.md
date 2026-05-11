---
name: antimatter
description: >
  End-to-end orchestrator for high-quality web pages. Use whenever the user says "antimatter"
  followed by a mode keyword (refina, vendas, site), or when they want to refine/audit an
  existing page, build a sales page (with or without VSL), or create a multi-page website.
  Coordinates strategy, copy, design, implementation, validation, and optional instrumentation
  across multiple specialist skills and parallel sub-agents. Trigger proactively when the user
  mentions: "antimatter", "refina essa página", "criar página de vendas", "criar site do zero",
  or asks for an end-to-end build/refinement of any conversion-focused web surface.
---

# Antimatter

Antimatter is an orchestrator skill. Its job is to coordinate other skills and parallel sub-agents to deliver a complete, validated web page. It does not do the work itself — it routes, intakes, and consolidates.

## Routing

Look at the first argument the user passed (or the first phrase of their message after "antimatter"):

- **`refina`** → load `references/refina.md` and follow that workflow
- **`vendas`** → load `references/vendas.md` and follow that workflow
- **`site`** → load `references/site.md` and follow that workflow
- **No mode given** → ask the user which of the three modes fits, with a 1-line description of each:
  - *refina* — refinar/auditar uma página que já existe
  - *vendas* — criar uma sales page (com ou sem VSL — VSL é opcional)
  - *site* — criar um site multi-página do zero

Read only the reference for the mode in play. Don't load all three.

## Universal Principles (apply to all modes)

These apply regardless of mode. The mode references inherit them.

### Intake Strategy
- Ask only the **critical questions** for the chosen mode (each reference lists them)
- For everything else, make confident assumptions and surface them as a list at the top of every deliverable so the user can correct
- Never ask more than 5 questions in one batch — if you need more info, ask in a second pass after the user answers the first
- During intake, every mode asks once about **brand reference** (optional) and **asset generation** (optional). `vendas` additionally asks about **VSL path** (a/b/c, see vendas.md). `site` additionally asks about **i18n** (monolingual vs multi-locale).

### Approval Gates (hybrid mode — Decision C)
Most of the workflow is autonomous. Pause for explicit user approval at exactly 2 points:

1. **After Strategy phase** — show the strategic foundation (positioning / diagnosis / sitemap depending on mode) and ask: "approve to proceed?"
2. **After Copy + Design phase** — show **copy + wireframe + visual direction together** as a single bundle and ask: "approve to proceed to implementation?"

The Gate 2 bundle matters: copy and design are coupled — if the user dislikes the copy angle, the wireframe built around it is also wrong. Always show both together at Gate 2, never design alone.

No gate after implementation — go straight into validation and present the final deliverable. The optional instrumentation phase (last phase of each mode) is offered, not pushed.

**Autonomous-mode escape:** If the user says "rode tudo de uma vez" / "modo autônomo" / "no gates" / "skip gates", skip both gates and run end-to-end. ALWAYS surface this option to the user during intake so they know it exists.

### Default Tech Stack
Unless the user specifies otherwise:
- **Framework:** Next.js (App Router)
- **Styling:** Tailwind CSS v4 with CSS custom properties for tokens
- **Deployment:** Vercel
- **Image optimization:** next/image + Next.js auto-detected metadata routes (`app/opengraph-image.tsx`, `app/icon.tsx`, `app/apple-icon.tsx`)
- **Type safety:** TypeScript
- **Motion:** `motion` (Framer Motion v12+) — instalado **somente** se a página tem animação não-trivial (modal, drawer, layout animation, gesture, scroll-linked complexo). Para hover/CSS reveals simples, não instalar. Playbook completo em `references/motion.md`.
- **i18n** (site mode only, if multi-locale): `next-intl` preferido para App Router.

If the user specifies a different stack, honor it without argument.

### Motion Layer (cross-cutting)
Animação é uma camada de qualidade que atravessa todas as fases de design e implementação. Dois recursos compartilhados:

- **Filosofia/decisão:** skill `emil-design-eng` — quando animar, easing certo, transform-origin, frequência, princípio "nada surge do nada"
- **Implementação concreta:** `references/motion.md` — Framer Motion v12+ com 7 padrões prontos (modal, scroll reveal, stagger, layout, page transition), guardrails de performance/a11y, anti-patterns

Sempre que um sub-agent de **design** ou **implementação** for spawnado, o orquestrador inclui no prompt as duas paths como inputs obrigatórios. Sub-agents de **validação** que avaliam motion (a11y, design-critique, impeccable) também recebem.

A Phase de captura Playwright (1a/4.5) **deve incluir** screenshot em modo `reducedMotion: "reduce"` para validação de fallback acessível.

### Component Sourcing (cross-cutting)
Antimatter não escreve toda UI do zero. Três fontes em ordem de prioridade:

1. **`shadcn/ui` MCP** (default para primitivos: Button, Dialog, Input, Form, etc.)
2. **`21st.dev Magic` MCP** (componentes ricos: animated hero, AI chat, pricing custom, navs exóticas — via `/ui <descrição>`)
3. **Implementação manual** (assinaturas visuais da marca, casos sem cobertura nos MCPs)

Heurística de decisão, fluxo Phase 4 e instalação do Magic MCP em `references/components.md`. Sub-agents de implementação **devem** consultar essa referência antes de escrever uma linha de UI nova.

Cada componente final tem um `SOURCE.md` documentando origem + adaptações — auditável em validação Phase 5.

### Asset Sourcing (cross-cutting)
Antimatter não deixa placeholders pendurados. Para hero images, ilustrações, OG images, favicons e logos, segue a heurística de `references/assets.md`:

1. **Adobe Firefly MCP** (`adb-mcp-photoshop` + Firefly tools) — default para visuais brand-aligned
2. **`ai-image-generation` skill** — FLUX / GPT-Image-2 / Gemini / etc via inference.sh, para conceitos/fotorrealistas
3. **`og-image-design` skill** — específica para OG / Twitter cards (preferencialmente dinâmica via `app/opengraph-image.tsx`)
4. **Next.js metadata routes** — `app/icon.tsx`, `app/apple-icon.tsx`, `favicon.ico` para favicon set (gerados sempre, mesmo sem pedido explícito)

Cada asset gerado tem entrada em `04-implementation/public/ASSETS.md` (prompt usado, fonte, licença, fallback). Sub-agents de implementação **devem** consultar `references/assets.md` antes de gerar visual algum.

Asset sub-agent só é spawnado se o user pediu geração no intake — exceção: favicon e OG são gerados por padrão como parte de uma página polida.

### Copywriting Gate (cross-cutting)
**Toda copy gerada por antimatter passa pela skill `humanizer` antes de ser aprovada** — regra global registrada em `~/.claude/CLAUDE.md` e `<vault>/03 - Areas/Padrões - Humanizer Copywriting.md`.

Aplicação concreta:
- Sub-agent de copy (em `vendas.md` Phase 2, `site.md` Phase 3, `refina.md` Phase 2 quando refinamento toca copy) **encerra** sua execução invocando `humanizer` sobre o output e aplicando as correções
- Gate 2 (copy + design bundle) só apresenta copy já humanizada
- Excluído do gate: nomes próprios, citações de depoimentos reais, especificações técnicas literais

Não se aplica a: código, mensagens de commit, comentários técnicos, schemas.

### Parallel Sub-Agents — Pattern
When a phase has independent work streams, spawn them in parallel via the Agent tool in a single message with multiple tool calls. Each sub-agent gets:
- A self-contained prompt (it has zero memory of this conversation)
- The exact skill it should invoke + path
- Where to save its output
- What format the output should take

After the parallel batch returns, you (the orchestrator) consolidate the outputs into the next phase's input.

**Mutual exclusivity of validation lenses:** validation sub-agents in Phase 5 (and Phase 4 in `refina`) each get a **single distinct lens**. CRO ≠ a11y ≠ perf ≠ regression ≠ SEO ≠ craft. No two sub-agents audit the same dimension — every lens runs through one specialist skill (e.g. `accessibility` for a11y, `performance` for CWV, `technical-seo-checker` + `marketing:seo-audit` for SEO, `landing-page-auditor` for CRO, `webapp-testing` for regression, `impeccable` for craft).

### Deliverable Folder Convention
Every run produces a deliverable folder. Determine the location with this deterministic rule:

1. If the cwd is inside a git repo → use `<repo-root>/antimatter-{mode}-{YYYY-MM-DD-HHMM}/`
2. Else if `~/antimatter-runs/` exists or can be created → use `~/antimatter-runs/{mode}-{YYYY-MM-DD-HHMM}/`
3. Else → `/tmp/antimatter-{mode}-{YYYY-MM-DD-HHMM}/`

Tell the user the chosen path at the start of the run so they can override.

```
antimatter-{mode}-{YYYY-MM-DD-HHMM}/
├── 00-intake.md                ← captured answers + assumptions
├── (mode-specific files)
└── README.md                   ← index pointing to all deliverables
```

The README is the user's entry point. It summarizes what was produced and links to each artifact.

### Locale & Language
Match the user's language across all deliverables. If the user writes in Portuguese, the entire output is in Portuguese (gate questions, copy, audit reports, README). If they switch mid-conversation, switch with them. Never mix languages in a single deliverable file.

> **Note:** "Locale matching" here means the language of the *deliverables and orchestration*. Building a multi-locale site (rendering pages in multiple languages with hreflang and locale routing) is a separate intake question in `site` mode and triggers a different implementation path — see `site.md`.

### Brand Reference Library (DESIGN.md)
The local catalog at `~/.claude/awesome-design-md/design-md/` provides 59+ DESIGN.md references — opinionated, real-world design specs (Stripe, Linear, Vercel, Apple, Notion, Tesla, Figma, etc.) that ground visual direction in something specific instead of a generic default.

**During intake**, every mode asks one optional question: *"Há alguma marca cujo visual te inspira? (opcional — ex: Stripe, Linear, Vercel, Apple, Notion). Posso ancorar a direção visual nela. Se não, eu proponho do zero."*

If the user picks one, fetch it into the deliverable folder before the design phase starts:

```bash
mkdir -p <deliverable-folder>/00-reference
cd <deliverable-folder>/00-reference && npx -y getdesign@latest add <slug>
```

This produces `<deliverable-folder>/00-reference/DESIGN.md`. Every design-touching sub-agent receives that absolute path in its prompt and treats the file as ground truth for tokens (palette, typography, spacing, radius, shadows, motion). Sub-agent craft applies to layout, composition, and hierarchy — not to inventing new tokens that contradict the reference.

If the user declines or the fetch fails, proceed with no reference and record the gap in `00-intake.md`.

**Full catalog, slug normalization, and sub-agent prompt template live in `references/design-md-library.md`.** Load that reference before asking the intake question if you need to suggest matching brands for a category, or before spawning design sub-agents to copy the standard "DESIGN REFERENCE" block into their prompts.

### Quality Bar — Non-Negotiables
Every deliverable must clear these before being marked complete:
- **Anti-template:** does not look like an unmodified shadcn/Tailwind starter
- **Specific, not generic:** every claim has numbers, names, or concrete detail
- **Mobile-validated:** rendered and tested at 375px
- **Accessibility:** WCAG 2.2 AA at minimum, audited by the `accessibility` skill in Phase 5 (validation)
- **Performance:** LCP < 2.5s, CLS < 0.1, INP < 200ms — measured locally via `next build && next start` + Lighthouse on the production build (not `next dev`). Deep CWV audit by the `performance` skill in Phase 5. If no local server is possible, run Lighthouse against a Vercel preview deploy. If neither is possible, document this gap explicitly in the validation report rather than silently skipping.
- **SEO** (site mode + vendas with indexable pages): audited by `technical-seo-checker` + `marketing:seo-audit` in Phase 5.
- **Assets accounted for:** every visible image has an entry in `04-implementation/public/ASSETS.md` documenting source + prompt + license.

### Playwright as the validation engine
Every mode uses the `webapp-testing` skill (Playwright-based) at two moments, consulting `playwright-best-practices` for deterministic-wait patterns, test isolation, and trace strategy:

1. **Evidence capture** (Phase 1a in `refina`, Phase 4.5 in `vendas` and `site`) — runs **once, sequential**, *before* the parallel audit/validation sub-agents. Produces screenshots at 320/375/768/1024/1440, Lighthouse JSON (perf + a11y + SEO + best-practices), console logs, network info, hover/focus state captures, and a `reduced-motion` screenshot. Saved to `_evidence/` inside the relevant phase folder.
2. **Regression validation** (Phase 4 in `refina`, Phase 5 in `vendas` and `site`) — runs **second pass** to diff against the baseline, plus E2E flows and cross-browser smoke tests.

All audit-style sub-agents (CRO, a11y, perf, SEO, brand-review, craft, etc.) receive the absolute path to `_evidence/` and **must consult real artifacts** rather than inferring from code or copy. This is what separates a real audit from a plausible-sounding one.

If a validation step finds a Critical issue, loop back to the relevant phase before declaring done. **Exception:** if the issue is "no testimonials/proof" and the user flagged this as a known gap during intake, treat it as a non-blocking TODO rather than a loop trigger — the page should still ship with placeholder scaffolding clearly marked.

### Optional Instrumentation Phase (cross-cutting, last phase of each mode)
The last phase of each mode is **optional and opt-in only**:
- `vendas` Phase 6, `site` Phase 6, `refina` Phase 5

Skills consulted: `analytics-tracking` + `ab-test-analysis`. Output: GA4/Plausible/PostHog snippet wired to conversion events + 3 prioritized A/B test hypotheses with sample-size estimates. Closes the loop so the user ships with measurement, not just craft.

Never push this phase. Offer it during intake or after Phase 5 ships; respect a "não".

---

## Modes Index

The detailed workflow for each mode lives in its own reference:

- `references/refina.md` — refinement of existing pages
- `references/vendas.md` — full sales page build (VSL optional — path a/b/c chosen during intake)
- `references/site.md` — multi-page website build (i18n optional)

Cross-cutting references (load only when relevant):

- `references/design-md-library.md` — shared brand-reference protocol. Load when a DESIGN.md reference is in play.
- `references/motion.md` — shared Motion (Framer Motion v12+) playbook. Load during implementation phases when the page has non-trivial animation (modals, drawers, scroll-linked, gestures, layout animations).
- `references/components.md` — shared component-sourcing protocol (shadcn/ui MCP → 21st.dev Magic MCP → manual). **Always load before Phase 4 starts.**
- `references/assets.md` — shared asset-sourcing protocol (Firefly → ai-image-generation → og-image-design → Next.js metadata routes). Load before Phase 4 if asset generation is requested OR always for OG image + favicon (which are generated by default).

Load the mode reference you need. Each is self-contained — it lists the phases, the sub-agents to spawn, the skills to invoke, and the deliverable structure.
