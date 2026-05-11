# Antimatter — Install & Quickstart

Guia completo para instalar e usar a skill `antimatter` no Claude Code.

---

## 1. Pré-requisitos

| Requisito | Versão | Como verificar |
|---|---|---|
| [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) | 1.0+ | `claude --version` |
| Node.js | 20+ | `node -v` |
| npm | 10+ | `npm -v` |
| Git | qualquer recente | `git --version` |
| (opcional) [`gh`](https://cli.github.com/) | — | `gh --version` |

A skill é multi-plataforma — funciona em macOS, Linux e Windows (com WSL).

---

## 2. Instalar a skill

A skill mora em `~/.claude/skills/antimatter/`. Tem duas formas de instalar:

### Opção A — Clone direto (recomendado)

```bash
git clone https://github.com/jppossato/antimatter-skill.git ~/.claude/skills/antimatter
```

### Opção B — Via Skills CLI

```bash
npx skills add jppossato/antimatter-skill@antimatter -g -y
```

Reinicie o Claude Code para que ele detecte a skill nova. Em qualquer sessão você pode confirmar:

```
/skills
```

Deve aparecer `antimatter` na lista.

---

## 3. Instalar as skills que antimatter orquestra

Antimatter é um maestro — ela invoca outras skills. Algumas são **obrigatórias** (a skill quebra sem elas), outras são **opcionais** (a skill degrada graciosamente).

### Obrigatórias

```bash
# Validation engine
npx skills add currents-dev/playwright-best-practices-skill@playwright-best-practices -g -y

# Validation lenses
npx skills add addyosmani/web-quality-skills@accessibility -g -y
npx skills add addyosmani/web-quality-skills@performance -g -y
npx skills add aaron-he-zhu/seo-geo-claude-skills@technical-seo-checker -g -y

# Optional instrumentation phase (recomendado mesmo se você não usar logo de cara)
npx skills add coreyhaines31/marketingskills@analytics-tracking -g -y
npx skills add phuryn/pm-skills@ab-test-analysis -g -y

# Asset generation
npx skills add inference-sh-skills/skills@ai-image-generation -g -y
npx skills add inference-sh/skills@og-image-design -g -y
```

### Skills da Anthropic / Claude oficiais (provavelmente você já tem)

Estas skills costumam vir com o Claude Code ou são populares o suficiente para já estarem instaladas:

- `webapp-testing` (Playwright wrapper)
- `humanizer`
- `content-strategy`, `copywriting`, `vsl-scriptwriter`
- `ui-ux-pro-max`, `design-taste-frontend`, `emil-design-eng`, `impeccable`
- `landing-page-auditor`
- `marketing:*` (competitive-brief, brand-review, seo-audit, draft-content)
- `vercel-react-best-practices`

Se alguma não estiver, busque com:

```bash
npx skills find <nome>
```

---

## 4. Configurar MCPs (recomendado)

A skill consome 3 MCPs para entregar UI de qualidade sem reinventar a roda. **Os 3 são opcionais — sem eles, a skill cai em fallback manual.**

### 4.1 — shadcn/ui MCP (primitivos)

```bash
claude mcp add shadcn-ui -- npx -y @jpisnice/shadcn-ui-mcp-server
```

### 4.2 — 21st.dev Magic MCP (componentes ricos)

1. Crie conta em [21st.dev](https://21st.dev) e pegue sua API key.
2. Instale:

```bash
claude mcp add @21st-dev/magic -- npx -y @21st-dev/magic@latest API_KEY="<SUA_KEY>"
```

> Custo: free tier (100 créditos/mês) cobre ~1 sales page completa por mês. Pro ($20/mês, 400 créditos) cobre uso ativo de 2-3 entregas/mês.

### 4.3 — Adobe Firefly MCP (geração de imagens brand-aligned)

Siga o guia oficial em [Adobe Firefly Services](https://firefly.adobe.com/) para habilitar o MCP. Requer conta Adobe.

---

## 5. Configuração opcional: brand reference library

A skill pode ancorar a direção visual em uma referência real (Stripe, Linear, Vercel, Apple, Notion, etc.) usando o catálogo `awesome-design-md`.

Para habilitar o catálogo local:

```bash
git clone https://github.com/google/stitch-design-md ~/.claude/awesome-design-md
```

> Se não clonar, a skill ainda funciona — ela só não vai sugerir referências de marca proativamente. Você pode passar uma manualmente em qualquer fase de design.

---

## 6. Primeira execução

Em qualquer sessão Claude Code:

### Refinar uma página existente

```
antimatter refina
```

Ela vai pedir:
1. URL ou path do projeto
2. Goal da página (vender, capturar lead, informar, etc.)
3. O que te incomoda hoje
4. Se você tem dados ou só avaliação subjetiva

### Criar uma sales page

```
antimatter vendas
```

Ela vai pedir produto, avatar, promessa, oferta, **se tem VSL** (opcional), stack, e opcionalmente uma referência visual.

### Criar um site multi-página

```
antimatter site
```

Ela vai pedir tipo de site, lista de páginas, conteúdo, brand, **se é multi-idioma**, stack.

### Pular os gates (modo autônomo)

Em qualquer modo, diga durante a intake: *"rode tudo de uma vez"* ou *"modo autônomo"*.

---

## 7. Onde o resultado vai parar

Cada execução cria uma pasta com TODO o material produzido:

1. Se você está dentro de um repo git → `<repo-root>/antimatter-{mode}-{YYYY-MM-DD-HHMM}/`
2. Senão → `~/antimatter-runs/{mode}-{YYYY-MM-DD-HHMM}/`
3. Senão → `/tmp/antimatter-{mode}-{YYYY-MM-DD-HHMM}/`

A skill te diz o path no começo da run. O `README.md` dentro dessa pasta é seu ponto de entrada — ele aponta pra todos os artefatos.

---

## 8. Quality bar (o que a skill garante)

Toda página produzida atravessa estes critérios não-negociáveis antes de ser declarada pronta:

- **Anti-template:** não pode parecer shadcn/Tailwind starter cru
- **Específica:** toda claim tem número, nome, ou detalhe concreto
- **Mobile-validated** a 375px
- **WCAG 2.2 AA** mínimo, auditada pela skill `accessibility`
- **Performance:** LCP < 2.5s, CLS < 0.1, INP < 200ms (Lighthouse em production build, não `next dev`)
- **SEO** (modo site): schema, robots, sitemap, canonical, hreflang
- **Assets auditáveis:** todo asset gerado tem entrada em `04-implementation/public/ASSETS.md`

Se a validação encontra Critical issue, a skill **faz loop** pra fase relevante até clean.

---

## 9. Troubleshooting

### "Sub-agent X falhou: skill `<nome>` não encontrada"

Você não instalou alguma skill da seção 3. Rode o `npx skills add ...` correspondente e reinicie o Claude Code.

### "Playwright capture failed: chromium not installed"

A skill `webapp-testing` precisa do Chromium. Instale via:

```bash
npx playwright install chromium
```

### "Lighthouse skipped: no local server"

A skill mede performance em build de produção. Se você está rodando em ambiente sem `next start` viável, ela vai documentar isso como gap no `validation/perf-report.md` e seguir. Para forçar Lighthouse contra preview Vercel:

```bash
# defina no intake: "use Vercel preview para Lighthouse"
```

### "Magic MCP gerou componente sem aplicar meus tokens"

Sub-agent de implementação não recebeu o path do `02-design-system/tokens.md`. Isso é bug — abra issue.

### Skill não aparece em `/skills`

1. Verifique que o path está correto: `ls ~/.claude/skills/antimatter/SKILL.md`
2. Reinicie o Claude Code totalmente (saia e abra de novo)
3. Cheque se a frontmatter do SKILL.md está intacta (3 traços `---` no topo)

---

## 10. Atualizações

```bash
cd ~/.claude/skills/antimatter
git pull origin main
```

Ou via Skills CLI:

```bash
npx skills update
```

---

## 11. Como contribuir

PRs bem-vindos. Veja [`CONTRIBUTING.md`](../CONTRIBUTING.md) na raiz do repo.

---

## 12. Links úteis

- 📚 [Documentação Claude Code](https://docs.claude.com/en/docs/claude-code/overview)
- 🧩 [Skills marketplace](https://skills.sh)
- 🐙 [Repo no GitHub](https://github.com/jppossato/antimatter-skill)
- 💬 Issues e discussões: [GitHub Issues](https://github.com/jppossato/antimatter-skill/issues)
