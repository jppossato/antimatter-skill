# antimatter motion — Framer Motion playbook

Camada de animação para páginas produzidas por antimatter. Define **quando animar, com quê e como validar**. É consumida pelos sub-agents de implementação (`vercel-react-best-practices`, `emil-design-eng`) e pelos sub-agents de validação.

> Esta referência **complementa** a skill `emil-design-eng` (filosofia/decisão) com a implementação concreta em Motion. Sempre que `emil-design-eng` definir o "quando/por quê", esta referência define o "como em código".

---

## Stack default

- **Pacote npm:** `motion` (não mais `framer-motion` — o pacote foi renomeado em 2024; `framer-motion` ainda funciona como alias mas o novo é menor e tem React 19 + RSC compat)
- **Imports:** `import { motion, AnimatePresence } from "motion/react"` para componentes; `import { animate } from "motion"` para imperativo
- **Versão alvo:** v12+ (LayoutGroup, scroll API renovada, hardware-accelerated layout)
- **Variantes** quando o stack pede: `motion-dom` (sem React), `motion-three` (R3F)

Adicione ao scaffold de qualquer projeto antimatter que tenha animação não-trivial:
```bash
npm install motion
```

Se o projeto for puramente CSS (landing simples sem gestures, layout animations ou stagger encadeado), **não instale**. CSS transitions + `@keyframes` cobrem o caso e poupam ~25kb gzipped.

---

## Decision Framework — quando usar Motion vs CSS

Aplique antes de instalar a lib:

| Sinal | Use |
|---|---|
| Hover, focus, active, simples reveal de seção | **CSS** (`transition`, `@keyframes`) |
| Modal/drawer/popover com mount/unmount animado | **Motion** (`AnimatePresence`) |
| Layout animation (FLIP, lista reordenando) | **Motion** (`layout` prop) |
| Drag, gesture, swipe | **Motion** (`drag`, `useDragControls`) |
| Scroll-linked complexo (pin, parallax encadeado) | **Motion** (`useScroll` + `useTransform`) ou GSAP+ScrollTrigger se for cinema |
| Stagger encadeado dependente de estado anterior | **Motion** (`variants` + `staggerChildren`) |
| `prefers-reduced-motion` precisa cortar tudo | Funciona nos dois — mas Motion respeita automaticamente quando você configura `MotionConfig reducedMotion="user"` |

**Não use Motion para:**
- Página inteira animando entrada simples → CSS é mais leve
- Loader/spinner → CSS
- Hover de botão → CSS

---

## Princípios herdados (do `emil-design-eng`)

A skill `emil-design-eng` é a fonte canônica. Os pontos abaixo existem só pra lembrar o sub-agent de implementação **antes** de escrever Motion:

1. **Frequência decide existência da animação.** Ação 100×/dia → sem animação. Ação rara → pode encantar.
2. **Nada surge do nada.** `scale: 0` é errado. Use `scale: 0.95, opacity: 0`.
3. **Easing certo.** Entrada → `ease-out`. Saída → `ease-in`. Movimento contínuo → `ease-in-out`. Nunca `ease-in` em dropdown.
4. **`transform-origin` certo.** Popover/menu → origin do trigger (Radix expõe `--radix-*-content-transform-origin`). Modal → centro.
5. **Compositor only.** Anime `transform`, `opacity`, `clip-path`, `filter`. Nunca `width`, `height`, `top`, `left`, `margin`.
6. **Spring sem cara de brinquedo.** `stiffness` 300-500, `damping` 30-40 pra UI séria. Springs bouncy ficam pra celebração.
7. **`prefers-reduced-motion` obrigatório.** Wrap `<MotionConfig reducedMotion="user">` no root layout.

Se for revisar código existente de animação, **invoque a skill `emil-design-eng`** — ela retorna tabela Before/After/Why pronta.

---

## Padrões prontos (copiar e adaptar)

### Padrão 1 — MotionConfig no root

Um lugar só, no `app/layout.tsx`:

```tsx
import { MotionConfig } from "motion/react";

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="pt-BR">
      <body>
        <MotionConfig reducedMotion="user" transition={{ type: "spring", stiffness: 400, damping: 35 }}>
          {children}
        </MotionConfig>
      </body>
    </html>
  );
}
```

`reducedMotion="user"` respeita o OS. `transition` define o spring default — overridável por componente.

### Padrão 2 — Modal/Drawer/Popover (mount-unmount com origem)

```tsx
"use client";
import { motion, AnimatePresence } from "motion/react";

export function Modal({ open, onClose, children }: { open: boolean; onClose: () => void; children: React.ReactNode }) {
  return (
    <AnimatePresence>
      {open && (
        <>
          <motion.div
            initial={{ opacity: 0 }}
            animate={{ opacity: 1 }}
            exit={{ opacity: 0 }}
            transition={{ duration: 0.15, ease: "easeOut" }}
            onClick={onClose}
            className="fixed inset-0 bg-black/60 backdrop-blur-sm z-50"
          />
          <motion.div
            initial={{ opacity: 0, scale: 0.95, y: 8 }}
            animate={{ opacity: 1, scale: 1, y: 0 }}
            exit={{ opacity: 0, scale: 0.95, y: 8 }}
            transition={{ duration: 0.2, ease: [0.16, 1, 0.3, 1] }}
            className="fixed left-1/2 top-1/2 -translate-x-1/2 -translate-y-1/2 z-50"
          >
            {children}
          </motion.div>
        </>
      )}
    </AnimatePresence>
  );
}
```

**Por quê:** scale 0.95 (não 0), opacity em conjunto, easing custom (curva ease-out-expo), 200ms. Backdrop separado pra não acoplar fade ao scale.

### Padrão 3 — Section reveal on scroll

```tsx
"use client";
import { motion } from "motion/react";

export function RevealSection({ children }: { children: React.ReactNode }) {
  return (
    <motion.section
      initial={{ opacity: 0, y: 24 }}
      whileInView={{ opacity: 1, y: 0 }}
      viewport={{ once: true, margin: "-10% 0px" }}
      transition={{ duration: 0.5, ease: "easeOut" }}
    >
      {children}
    </motion.section>
  );
}
```

`once: true` evita re-trigger ao voltar (cansa). `margin: "-10% 0px"` adianta o reveal antes do bottom — sente mais natural.

### Padrão 4 — Stagger de filhos

```tsx
const container = {
  hidden: { opacity: 0 },
  show: {
    opacity: 1,
    transition: { staggerChildren: 0.06, delayChildren: 0.1 },
  },
};

const item = {
  hidden: { opacity: 0, y: 12 },
  show: { opacity: 1, y: 0, transition: { duration: 0.3, ease: "easeOut" } },
};

<motion.ul variants={container} initial="hidden" whileInView="show" viewport={{ once: true }}>
  {items.map((it) => (
    <motion.li key={it.id} variants={item}>{it.label}</motion.li>
  ))}
</motion.ul>
```

`staggerChildren: 0.06` é o sweet-spot para listas curtas. > 0.1 começa a parecer lento. `delayChildren` segura todos antes de iniciar a cascata.

### Padrão 5 — Layout animation (FLIP automático)

```tsx
<motion.div layout transition={{ duration: 0.3, ease: [0.4, 0, 0.2, 1] }}>
  {open ? <ExpandedCard /> : <CollapsedCard />}
</motion.div>
```

Use quando o tamanho/posição muda dentro do mesmo nó. Para listas reordenando, adicione `layoutId` único por item. **Cuidado:** layout animations forçam recálculo — não use em listas com 200+ itens.

### Padrão 6 — Hover/Active de CTA primário

CSS resolve. Não use Motion:

```css
.btn-cta {
  transition: transform 150ms ease-out, background-color 150ms ease-out;
}
.btn-cta:hover { transform: translateY(-1px); }
.btn-cta:active { transform: translateY(0) scale(0.97); }
```

Motion só vale pra CTA quando há gesture específico (drag, swipe, magnetic effect).

### Padrão 7 — Page transition (App Router)

Animação entre rotas, only quando vale a pena (sites institucionais com identidade forte; em SaaS é distração):

```tsx
"use client";
import { AnimatePresence, motion } from "motion/react";
import { usePathname } from "next/navigation";

export function PageTransition({ children }: { children: React.ReactNode }) {
  const pathname = usePathname();
  return (
    <AnimatePresence mode="wait">
      <motion.div
        key={pathname}
        initial={{ opacity: 0, y: 8 }}
        animate={{ opacity: 1, y: 0 }}
        exit={{ opacity: 0, y: -8 }}
        transition={{ duration: 0.2, ease: "easeOut" }}
      >
        {children}
      </motion.div>
    </AnimatePresence>
  );
}
```

`mode="wait"` evita overlap. Mantenha curto (≤200ms) — usuários não querem esperar pra navegar.

---

## Performance guardrails

Aplicar em **toda** implementação Motion:

- **Bundle:** `motion` adiciona ~25kb gzipped. Se o projeto inteiro só usa 2 padrões CSS-equivalentes, remova a lib.
- **Code-splitting:** componentes pesados de animação (page transitions, scroll-linked) → `next/dynamic` com `{ ssr: false }` quando aplicável.
- **`will-change`:** Motion adiciona automaticamente em propriedades animadas. Não adicione manualmente em CSS — pode brigar.
- **Layout animations em listas grandes:** virtualizar (TanStack Virtual) antes.
- **Scroll-linked:** sempre `useScroll({ container, layoutEffect: false })` em runtime; `useMotionValueEvent` pra side effects (não `useEffect` com valor).
- **Spring com massa irreal:** `mass > 2` deixa pesado e atrasa o layout — mantenha `mass: 1` default exceto em efeitos físicos (drag, magnet).

---

## Acessibilidade — gates obrigatórios

Antes de aprovar qualquer fase de implementação que envolva Motion, valide:

1. **`prefers-reduced-motion`** — `MotionConfig reducedMotion="user"` está no root? Animações de movimento longo (>500ms) viram fade simples ou desaparecem?
2. **`tabIndex` e foco** — animação de modal não rouba foco do trigger ao fechar.
3. **Keyboard navegável** — toda interação clicável também via keyboard sem animação travando o tab order.
4. **`aria-live`** — toasts animados precisam `aria-live="polite"` pra screen reader anunciar.
5. **Animação infinita** — `animate={{ rotate: 360 }}` com `repeat: Infinity` precisa cortar em reduced-motion. Use `useReducedMotion()` hook.

Sub-agent de validação acessibilidade (consultando `emil-design-eng` + revisão manual via Playwright) deve checar todos os 5 itens com evidência (screenshot ou relato).

---

## Validação Playwright

Adicione ao protocolo de evidência da Phase 4.5/1a (capture):

```ts
// reduced-motion mode
await page.emulateMedia({ reducedMotion: "reduce" });
await page.goto(url);
await page.screenshot({ path: "_evidence/states/reduced-motion-fold.png", fullPage: false });

// hover capture já no protocolo padrão; adicionar trigger explícito de modais animados:
await page.click('[data-testid="open-modal"]');
await page.waitForTimeout(250); // após easing curve completar
await page.screenshot({ path: "_evidence/states/modal-open.png" });
```

Sub-agent de validação compara `reduced-motion-fold.png` com a versão normal e flagra **Critical** se houver movimento residual em reduce-mode.

---

## Anti-patterns (block instantâneo)

Sub-agent de implementação **deve recusar** estes padrões:

- `transition={{ duration: 1.2 }}` em qualquer microinteração — > 400ms só em hero/cinema
- `repeat: Infinity` sem corte por `prefers-reduced-motion`
- Animar `width`, `height`, `top`, `left`, `margin`, `padding`, `font-size` (não-compositor)
- `<motion.div>` em todo botão de página (overhead inútil — CSS resolve)
- Stagger > 0.15s entre itens de lista (cansa)
- Easing `ease-in` em modal/dropdown abrindo (sluggish)
- `whileHover` em mobile (usuário não tem hover; vira tap delay)
- `AnimatePresence` aninhado em mais de 2 níveis (props de exit ficam imprevisíveis)

Cada anti-pattern detectado vira issue **High** no relatório de validação.

---

## Quando esta referência é carregada

- **vendas.md** Phase 4 (implementação) — sub-agent que invoca `vercel-react-best-practices` + `emil-design-eng` recebe esta path como input adicional
- **site.md** Phase 4 (implementação) — idem
- **refina.md** Phase 2 (refinamento) — quando o diagnóstico identificou problemas de motion, esta path entra no prompt do sub-agent de refinamento de design

Sempre passe o path absoluto: `~/.claude/skills/antimatter/references/motion.md`.
