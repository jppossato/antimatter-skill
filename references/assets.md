# antimatter assets — asset sourcing & generation

Define **de onde vêm os assets visuais** (hero images, ilustrações, OG images, favicons, logos) que antimatter usa em qualquer modo. Em vez de deixar placeholders pendurados, antimatter gera ou referencia assets reais com fonte documentada.

> Esta referência é consumida por:
> - Sub-agent de **assets** em Phase 4 (`vendas.md`) ou Phase 4 (`site.md`), quando o usuário pediu geração no intake
> - Sub-agent de **refinement** em `refina.md` Phase 2, quando o diagnóstico flagra hero/visual fraco
> - Phase 4.5 (Playwright) para validar que nenhum asset está quebrado

---

## Quando entrar em ação

Durante intake todo modo pergunta uma vez:

> *"Precisa que eu gere hero image / ilustrações / OG image? (sim — gero / não — uso placeholders / já tenho — passe paths)"*

Se a resposta for **sim** ou **parcial**, registra em `00-intake.md` quais assets gerar:
- Hero image (above-fold visual)
- Section illustrations
- OG / social card
- Favicon set
- Logo (raro — só se o cliente não tem identidade visual)

Se a resposta for **não / já tenho**, pula este pipeline e usa o que o user passou. Asset sub-agent não é spawnado.

---

## As quatro fontes em ordem de prioridade

### Fonte 1 — Adobe Firefly MCP (default para visuais brand-aligned)

Quando usar:
- Hero images de produto, lifestyle, cenas
- Ilustrações estilizadas que precisam respeitar paleta da marca
- Composições que se beneficiam de iteração visual (variar pose, ângulo, mood)
- Quando o projeto já tem tokens de cor em `03-design/visual-direction.md` e o asset precisa herdar

Tools relevantes do MCP `adb-mcp-photoshop` (Firefly via Photoshop):
- `mcp__adb-mcp-photoshop__generate_image` — Firefly direto no Photoshop
- `mcp__adb-mcp-photoshop__generative_fill` — preencher/expandir áreas (outpainting)
- `mcp__adb-mcp-photoshop__remove_background` — limpar fundo
- `mcp__adb-mcp-photoshop__place_image` + `scale_layer`/`translate_layer` — composição
- `mcp__adb-mcp-photoshop__add_drop_shadow_layer_style`, `add_stroke_layer_style`, etc — pós-processamento
- `mcp__adb-mcp-photoshop__export_layers_as_png` / `save_document_image_as_png` — exportar

Adobe Firefly Services MCP (separado, com ID dinâmico) também expõe `animate_design`, `image_generative_expand`, `image_apply_*` para edição não-destrutiva quando não há Photoshop aberto. Cheque `ToolSearch` por `firefly` se precisar.

Vantagem: integração com Photoshop, controle pixel-level, licenciamento comercial Firefly.

Saída esperada: PNG/JPEG salvo em `<deliverable>/04-implementation/public/<asset-name>.{png,jpg}` + entrada em `ASSETS.md` com prompt usado.

### Fonte 2 — `ai-image-generation` skill (FLUX / Gemini / GPT-Image-2 via inference.sh)

Quando usar:
- Hero images conceituais, abstratas, fora do mood Firefly
- Quando o user pede explicitamente "estilo midjourney" / "fotorrealista cinematográfico"
- Iterações rápidas via CLI sem abrir Photoshop
- Renders 3D, ilustrações ricas, cenas complexas com texto renderizado

A skill cobre: GPT-Image-2, FLUX Dev/Klein LoRA, Gemini 3 Pro Image, Grok Imagine, Seedream 4.5, Reve, ImagineArt. Suporta text-to-image, image-to-image, inpainting, LoRA, upscaling, text rendering.

Saída esperada: PNG salvo em `<deliverable>/04-implementation/public/<asset-name>.png` + entrada em `ASSETS.md`.

### Fonte 3 — `og-image-design` skill (OG / social cards específicos)

Quando usar (sempre):
- OG image (1200x630)
- Twitter card (1200x675)
- LinkedIn preview
- Blog thumbnails se for `site` mode com blog

A skill conhece specs por plataforma, posicionamento de texto, branding consistente. Output pode ser:
- **Estático** — PNG gerado e salvo em `public/og.png` + meta tag em `<head>`
- **Dinâmico (preferido para `site`)** — Next.js `opengraph-image.tsx` route handler em `app/opengraph-image.tsx` (App Router auto-detecta)

Para `site` multi-página, gerar **uma OG dinâmica por route** usando `app/<route>/opengraph-image.tsx` que lê o title da página.

Saída esperada:
- Estático: `04-implementation/public/og.png` + `04-implementation/app/layout.tsx` com `<meta property="og:image">`
- Dinâmico: `04-implementation/app/opengraph-image.tsx` (+ per-route copies se site)

### Fonte 4 — Favicon set (script padrão, sem skill)

Sempre gera, mesmo se o user não pediu (é parte de uma página polida).

Procedimento:
1. Se o user tem logo → usa como base
2. Se não tem logo mas é `vendas` → gera um glyph simples via Firefly/AI image gen (Fonte 1 ou 2) — monograma da marca/produto, fundo sólido, ~512x512
3. Roda o pipeline `next/icon` (App Router auto-detecta `app/icon.tsx` ou `app/favicon.ico`):
   - `app/icon.tsx` — gera dinâmica via ImageResponse (preferido se sem PNG)
   - `app/favicon.ico` — fallback estático
   - `app/apple-icon.tsx` — 180x180 para iOS

Saída esperada: `04-implementation/app/icon.tsx` + `apple-icon.tsx` + `favicon.ico` (Next.js gera os tamanhos automaticamente).

### Fonte 5 — Logo (raro — só se cliente não tem identidade)

Quando usar:
- Cliente sem logo confirmou no intake
- Produto novo sem identidade visual ainda

Procedimento:
1. Tenta `ai-image-generation` com prompt estruturado (monograma + estilo da `visual-direction.md`)
2. Se não convergir em 3 iterações, sugere ao user que contrate designer humano — não tenta gerar logo "final"; entrega 2–3 conceitos como ponto de partida

Saída esperada: SVG (preferido) ou PNG em `04-implementation/public/logo.{svg,png}` + entrada em `ASSETS.md` flagando "conceito — recomenda iteração humana".

---

## Heurística de decisão

```
Asset pedido?
├─ Hero image → Firefly (se brand tokens existem) | ai-image-generation (se conceitual/fotorrealista)
├─ Section illustration → ai-image-generation com LoRA consistente entre seções
├─ OG / social card → og-image-design (sempre)
├─ Favicon → script padrão next/icon (sempre — não pergunta)
└─ Logo → só se cliente confirmou ausência; ai-image-generation com aviso de "conceito"
```

---

## SOURCE.md / ASSETS.md por asset

Todo asset gerado **deve** ter entrada documentada em `04-implementation/public/ASSETS.md`:

```markdown
## hero.png
- **Source:** Adobe Firefly via adb-mcp-photoshop
- **Prompt:** "[exato prompt usado]"
- **Style:** [tokens herdados de 03-design/visual-direction.md — palette, mood]
- **Dimensions:** 1920x1080
- **License:** Firefly commercial (or: ai-image-generation model X with license Y)
- **Fallback:** [link to alternative if asset fails to load — usually a CSS gradient + brand color]
- **Regeneration command:** [exact tool call to regenerate if needed]

## og.png (or app/opengraph-image.tsx)
- **Source:** og-image-design skill
- **Type:** static | dynamic (Next.js route handler)
- **Template:** [reference image or design spec]
- **Title source:** [literal text | dynamic from page metadata]
```

Esse arquivo é auditável em Phase 5 (validação) — sub-agent de quality-pass checa se todo asset visível na página tem entrada em ASSETS.md.

---

## Sub-agent prompt template (Phase 4)

Quando spawnado em Phase 4 (`vendas` ou `site`) ou Phase 3 (`refina`), o sub-agent de assets recebe:

```
You are the assets generator for an antimatter run.

Inputs:
- Visual direction: <path>/03-design/visual-direction.md (or refina equivalent)
- Brand reference (optional): <path>/00-reference/DESIGN.md
- Assets requested (from 00-intake.md): [list]
- Implementation folder: <path>/04-implementation/

Skills available:
- ai-image-generation (FLUX / GPT-Image-2 / Gemini etc)
- og-image-design

MCPs available:
- adb-mcp-photoshop (Adobe Firefly)

For each asset in the requested list:
1. Pick the right source per references/assets.md heuristic
2. Generate the asset, iterating up to 3 times if first output doesn't match brand mood
3. Save to 04-implementation/public/ (or app/ for Next.js auto-detected routes)
4. Append entry to 04-implementation/public/ASSETS.md

Always generate:
- Favicon set (app/icon.tsx + app/apple-icon.tsx) regardless of intake — it's part of a polished page
- OG image (app/opengraph-image.tsx for site mode, public/og.png for vendas mode)

Never generate:
- Logo if the user already has one
- Hero image if the user said "uso placeholders" in intake

Output:
- All asset files in their proper paths
- 04-implementation/public/ASSETS.md fully populated
- Short report: which assets generated, total time, any failures with fallback used
```

---

## Validação (Phase 4.5 + Phase 5)

Em **Phase 4.5** (Playwright capture):
- Confirma que toda imagem referenciada na page renderiza sem 404
- Confirma OG image responde 200 (curl ou Playwright `page.goto('/opengraph-image')`)
- Mede impacto no LCP — se hero image é o LCP element, verifica que é `priority` + dimensões explícitas

Em **Phase 5** (validation):
- Sub-agent de performance checa se imagens têm dimensões, format moderno (AVIF/WebP), lazy loading correto
- Sub-agent de quality-pass checa que toda imagem visível tem entrada em `ASSETS.md`
- Sub-agent de SEO (site mode) checa que OG image renderiza corretamente em previews (LinkedIn/Twitter validator se disponível)

Se algum asset falhar (404, dimensão errada, LCP > 2.5s causado por imagem), loop pra Phase 4 com o asset específico flagado.

---

## Anti-patterns (não faça)

- ❌ Gerar hero image sem consultar `visual-direction.md` — vira asset desalinhado da paleta
- ❌ Inventar tokens novos para o asset quando `DESIGN.md` existe — herda os do ref
- ❌ Deixar OG image hardcoded em vez de `app/opengraph-image.tsx` dinâmica em `site` mode
- ❌ Skip do favicon — sempre gera, mesmo se o user não pediu
- ❌ Tentar gerar logo "final" via AI — sempre flag como conceito + recomenda designer humano
- ❌ Salvar asset sem entrada em `ASSETS.md` — quebra auditabilidade em Phase 5
- ❌ Usar `ai-image-generation` para OG card quando `og-image-design` existe — segunda é especializada
