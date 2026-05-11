<div align="center">
  <img src="docs/assets/logo-horizontal.svg" alt="Antimatter" width="420" />

  <h1>Antimatter Skill</h1>

  <p>
    <strong>End-to-end orchestrator for high-quality web pages in Claude Code.</strong><br/>
    Refine an existing page, build a sales page, or ship a multi-page website — strategy → copy → design → build → validate → instrument.
  </p>

  <p>
    <a href="#install"><img src="https://img.shields.io/badge/install-Claude%20Code-7c3aed?style=for-the-badge" alt="Install" /></a>
    <a href="docs/INSTALL.md"><img src="https://img.shields.io/badge/docs-install%20guide-111?style=for-the-badge" alt="Install Guide" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue?style=for-the-badge" alt="MIT License" /></a>
  </p>
</div>

---

## O que é

`antimatter` é uma **skill orquestradora** para o [Claude Code](https://docs.claude.com/en/docs/claude-code/overview). Ela não executa o trabalho ela mesma — ela coordena outras skills e sub-agents paralelos para entregar uma página web completa, validada e pronta para produção.

A skill tem **3 modos**:

| Modo | Quando usar |
|---|---|
| `antimatter refina` | Refinar/auditar uma página que já existe (URL viva ou código local) |
| `antimatter vendas` | Criar uma sales page completa (com ou sem VSL — VSL é opcional) |
| `antimatter site` | Criar um site multi-página do zero (mono ou multi-idioma) |

## Como funciona

Cada modo segue um pipeline de fases com 2 gates de aprovação do usuário:

```
Intake → Strategy → 🛑 GATE 1 → Copy + Design → 🛑 GATE 2 → Implementation → Capture → Validation → (opcional) Instrumentation
```

- **Sub-agents paralelos** em cada fase (estratégia, copy, design, validação) — cada um invoca uma skill especialista
- **Playwright como evidence engine** — todas as auditorias consultam screenshots + Lighthouse reais, não inferem do código
- **5 lenses de validação mutuamente exclusivas** — CRO / regressão / a11y / performance / craft. Sem redundância.
- **Modo autônomo** — se quiser pular os gates: `"rode tudo de uma vez"`

Workflow detalhado em [`SKILL.md`](SKILL.md) e nos arquivos de [`references/`](references/).

## Stack default

- **Framework:** Next.js (App Router)
- **Styling:** Tailwind CSS v4 com tokens via CSS custom properties
- **Deployment:** Vercel
- **Motion:** `motion` (Framer Motion v12+) — só se a página tem animação não-trivial
- **i18n:** `next-intl` (modo `site` multi-locale)
- **Type safety:** TypeScript

Se você especificar um stack diferente, a skill respeita sem argumentar.

## Skills que antimatter orquestra

A skill é um maestro. Ela invoca dezenas de skills especialistas dependendo da fase. As principais:

| Categoria | Skills consultadas |
|---|---|
| Estratégia | `content-strategy`, `marketing:competitive-brief`, `marketing:seo-audit` |
| Copy | `copywriting`, `vsl-scriptwriter` (condicional), `marketing:brand-review`, `humanizer` |
| Design | `ui-ux-pro-max`, `design-taste-frontend`, `emil-design-eng` |
| Implementação | `vercel-react-best-practices`, `emil-design-eng`, shadcn/ui MCP, 21st.dev Magic MCP |
| Assets | Adobe Firefly MCP, `ai-image-generation`, `og-image-design` |
| Validação | `webapp-testing`, `playwright-best-practices`, `landing-page-auditor`, `accessibility`, `performance`, `technical-seo-checker`, `impeccable` |
| Instrumentation | `analytics-tracking`, `ab-test-analysis` |

Lista completa de pré-requisitos e como instalar em [`docs/INSTALL.md`](docs/INSTALL.md).

## Install rápido

```bash
git clone https://github.com/jppossato/antimatter-skill.git ~/.claude/skills/antimatter
```

Reinicie o Claude Code. Pronto — invoke com `antimatter` em qualquer projeto.

Guia completo (com pré-requisitos, configuração de MCPs, e troubleshooting): **[`docs/INSTALL.md`](docs/INSTALL.md)**.

## Estrutura do repo

```
antimatter-skill/
├── SKILL.md                       ← entrypoint do orquestrador (sempre carregado)
├── references/                    ← carregados sob demanda
│   ├── refina.md                  ← modo refina
│   ├── vendas.md                  ← modo vendas
│   ├── site.md                    ← modo site
│   ├── motion.md                  ← cross-cutting: Framer Motion playbook
│   ├── components.md              ← cross-cutting: shadcn/ui + Magic MCP sourcing
│   ├── assets.md                  ← cross-cutting: Firefly + AI image gen + OG + favicon
│   └── design-md-library.md       ← cross-cutting: catálogo de DESIGN.md (Stripe, Linear, etc.)
├── docs/
│   ├── INSTALL.md                 ← guia de instalação detalhado
│   └── assets/                    ← logos para o README
├── LICENSE                        ← MIT
└── CONTRIBUTING.md                ← como contribuir
```

## Quality bar

Toda página produzida pelo antimatter atravessa um piso de qualidade não-negociável antes de ser declarada pronta:

- ✅ **Anti-template** — não pode parecer shadcn/Tailwind starter cru
- ✅ **Específica, não genérica** — toda claim com número/nome/detalhe concreto
- ✅ **Mobile-validated** — testada a 375px
- ✅ **Acessibilidade** — WCAG 2.2 AA mínimo, auditada por skill dedicada
- ✅ **Performance** — LCP < 2.5s, CLS < 0.1, INP < 200ms (Lighthouse em production build)
- ✅ **SEO** — schema, robots, sitemap, canonical, hreflang (se i18n)
- ✅ **Assets auditáveis** — todo asset gerado documentado em `ASSETS.md`

## Filosofia

Antimatter foi feita para ser **opinionada onde importa, flexível onde não importa**:

- **Opinionada:** quality bar, gates de aprovação, validação evidence-based, no-template look, humanizer obrigatório em toda copy
- **Flexível:** stack, brand reference, idioma, VSL opcional, i18n opcional, instrumentation opt-in

Você não precisa lutar com a skill — ela pergunta o crítico, assume o resto, e mostra o que assumiu pra você corrigir.

## Contribuir

PRs bem-vindos. Antes de submeter, leia [`CONTRIBUTING.md`](CONTRIBUTING.md).

Ideias de contribuição:
- Novos modos (ex: `antimatter ecommerce`, `antimatter docs`)
- Novas references cross-cutting (ex: payment flows, auth flows)
- DESIGN.md references para marcas que ainda não estão no catálogo upstream
- Patterns adicionais em `motion.md`
- Fix de bugs ou redundâncias

## Licença

MIT — use, fork, adapte. Veja [`LICENSE`](LICENSE).

---

<div align="center">
  <sub>Built for the <a href="https://docs.claude.com/en/docs/claude-code/overview">Claude Code</a> ecosystem.</sub>
</div>
