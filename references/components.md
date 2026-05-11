# antimatter components — sourcing de componentes UI

Define **de onde vêm os componentes** que antimatter implementa. Em vez de escrever toda UI do zero, antimatter usa três fontes em ordem de prioridade — escolhe a que melhor resolve o caso e nunca mistura sem critério.

> Esta referência é consumida pelos sub-agents de implementação (`vercel-react-best-practices` + `emil-design-eng`) durante Phase 4 de `vendas.md`, `site.md`, e quando `refina.md` Phase 3 toca componentes.

---

## As três fontes

### Fonte 1 — `shadcn/ui` MCP (default, primeiro recurso)

Quando usar:
- Primitivos canônicos: Button, Input, Select, Dialog, Sheet, Tabs, Form, Toast, Card, Accordion, Avatar, Badge, Tooltip, Dropdown
- Componentes onde acessibilidade Radix-grade é crítica
- Quando o projeto já adotou shadcn/ui (presença de `components.json` na raiz)

Tools disponíveis no MCP:
- `mcp__Shadcn_UI__list_components` — lista o catálogo completo
- `mcp__Shadcn_UI__get_component` — código-fonte do componente
- `mcp__Shadcn_UI__get_component_demo` — exemplo de uso
- `mcp__Shadcn_UI__get_component_metadata` — deps, peer deps, registry deps
- `mcp__Shadcn_UI__list_blocks` / `mcp__Shadcn_UI__get_block` — blocos compostos prontos (auth forms, dashboards, sidebars)
- `mcp__Shadcn_UI__list_themes` / `mcp__Shadcn_UI__get_theme` / `mcp__Shadcn_UI__apply_theme` — sistemas de cor

Vantagem: deterministic, type-safe, mantido, copy-paste local (não vira dependency).

### Fonte 2 — `21st.dev Magic` MCP (componentes ricos / não-padrão)

Quando usar:
- Componentes que shadcn não cobre: animated hero, AI chat inputs, complex pricing tables, scrollytelling sections, magnetic CTAs, custom navs, message docks
- Quando o briefing pede uma estética específica que não sai de Radix primitivos
- Quando há tempo apertado e a alternativa seria escrever 200 linhas de Motion + Tailwind do zero
- Quando você precisa **explorar variações** (Magic gera múltiplas opções de uma só descrição)

Tools (após instalado — ver seção **Instalação** abaixo):
- `/ui <descrição>` em chat — gera componente novo
- Acesso à biblioteca curada de 21st.dev (1.400+ componentes da comunidade)
- Integração SVGL — assets de marca e logos
- Component enhancement (animação, estados)

Vantagem: salto de produtividade em UI rica; design opinionado por padrão.

Cuidado: cada `/ui` consome créditos (free tier 100/mês, Pro $20/mês = 400). Use com critério — não pra cada Button.

### Fonte 3 — Implementação manual (último recurso)

Quando usar:
- Componente é **identidade da marca** (não pode parecer com nada da web)
- Briefing tem requisitos muito específicos que nenhum MCP atende
- Componente extremamente simples (custa mais descrever do que escrever)
- Performance/bundle crítico — lib externa não cabe

Sub-agents `vercel-react-best-practices` + `emil-design-eng` cuidam disso, com `references/motion.md` como guia de animação.

---

## Heurística de decisão (use antes de spawnar Phase 4)

```
1. Componente é primitivo padrão (Button/Input/Dialog/...)?
   → Fonte 1 (shadcn/ui MCP)

2. Componente é rico/temático (hero animado, chat input, pricing complex, nav exótica)?
   → Tem créditos Magic? Sim → Fonte 2 (21st.dev Magic)
                       Não → Fonte 3 (manual)

3. Componente é assinatura visual da marca (parte do diferencial)?
   → Fonte 3 (manual)

4. Componente já existe em arquivo do projeto?
   → Reutilize (não duplique)
```

**Regra de mistura:** Mantenha consistência — se 80% dos componentes vieram do shadcn, não jogue 1 componente do Magic com tipografia e radius diferentes no meio. Aplique tokens do `02-design-system/tokens.md` em qualquer componente importado, independente da fonte.

---

## Fluxo padrão na Phase 4 (implementação)

Sub-agent de implementação recebe no prompt:

1. Path para `02-design-system/tokens.md` (DESIGN.md hereditário se houver)
2. Path para `references/motion.md`
3. Path para esta referência (`references/components.md`)
4. Inventário de componentes da Phase 2 (Components inventory)

E executa em ordem:

```
Para cada componente do inventário:
  a. Determinar fonte (Heurística acima)
  b. Se Fonte 1: invocar mcp__Shadcn_UI__get_component → adaptar tokens → instalar
  c. Se Fonte 2: invocar /ui no chat com descrição + tokens → revisar output → adaptar
  d. Se Fonte 3: implementar do zero usando emil-design-eng + vercel-react-best-practices
  e. Aplicar tokens do design system
  f. Aplicar padrões de motion (references/motion.md) onde fizer sentido
  g. Documentar fonte + qualquer adaptação em 04-implementation/components/<name>/SOURCE.md
```

O `SOURCE.md` por componente é importante para auditoria e refactor futuro:
```markdown
# <ComponentName>
- Source: shadcn/ui | 21st.dev Magic | manual
- Original spec: <link or prompt>
- Tokens overridden: [list]
- Motion patterns applied: [list from motion.md]
- Reason for choice: <1 line>
```

---

## Validação Phase 5 — checks específicos de sourcing

Sub-agent `impeccable` durante validação confere:

- [ ] Cada componente tem `SOURCE.md` documentando origem
- [ ] Tokens aplicados consistentemente independente da fonte (nada de Magic component com radius próprio)
- [ ] Componentes Magic usados estão dentro do estilo declarado em `02-design-system/visual-direction.md`
- [ ] Nenhum primitivo padrão foi reimplementado quando shadcn já existia
- [ ] Bundle não inflou desproporcionalmente (Magic às vezes traz dep transitiva pesada)

Issue **High** se algum item falhar.

---

## Instalação do 21st.dev Magic MCP

Caso o MCP não esteja instalado ainda, antes do primeiro uso:

### Pré-requisito
Gerar API key em https://21st.dev/magic/console (login com GitHub).

### Comando recomendado (CLI install)
```bash
npx @21st-dev/cli@latest install claude --api-key <SUA_KEY>
```

Esse comando registra o MCP no Claude. Reinicie o Claude Code depois.

### Alternativa manual — `~/.claude/mcp.json`
```json
{
  "mcpServers": {
    "@21st-dev/magic": {
      "command": "npx",
      "args": ["-y", "@21st-dev/magic@latest", "API_KEY=\"<SUA_KEY>\""]
    }
  }
}
```

### Verificar instalação
Após reiniciar, em qualquer sessão Claude Code o tool `mcp__@21st-dev/magic__*` deve estar disponível e o slash `/ui` ativo.

### Política de uso (custos)
- **Free tier (100 créditos/mês):** suficiente pra ~1 página completa por mês usando Magic só nos componentes ricos (hero, pricing, FAQ accordion custom)
- **Pro ($20/mês — 400 créditos):** padrão recomendado pra uso ativo com 2-3 entregas/mês
- Cada `/ui` consome 1-3 créditos dependendo da complexidade. Magic conta a sessão de variações como 1 chamada (você gera 4 variações no mesmo crédito)

---

## Anti-patterns (block direto)

Sub-agent que cair em qualquer um destes leva **High** no relatório de validação:

- Reimplementar `Button`, `Dialog`, `Input` quando shadcn cobre — reuso > codigo novo
- Importar Magic component sem adaptar tokens do design system
- Usar `/ui` pra gerar primitivo (Button, Input) — desperdiça crédito e gera duplicata do shadcn
- Misturar 5 fontes diferentes na mesma página (consistência > flexibilidade)
- Esquecer de criar `SOURCE.md` por componente
- Importar Magic component em lib gigante sem code-split (bundle bloat)
- Aceitar Magic output sem revisão — output AI sempre revisa antes de aprovar

---

## Quando esta referência é carregada

- `vendas.md` Phase 4 (implementação) — sub-agent recebe path absoluta
- `site.md` Phase 4 (implementação) — idem
- `refina.md` Phase 3 (implementação) — quando há refactor de componentes em escopo

Path absoluto: `~/.claude/skills/antimatter/references/components.md`.
