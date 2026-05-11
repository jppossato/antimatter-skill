# Contributing to Antimatter

Thanks for considering a contribution. The skill stays small and opinionated on purpose — please read this guide before opening a PR.

## How to contribute

### 1. Discuss first for non-trivial changes

Open an issue describing what you want to change and **why** before writing code. Especially for:

- New modes (e.g. `antimatter ecommerce`, `antimatter docs`)
- New cross-cutting references
- Changes to the gates or approval flow
- Removing or replacing a default skill

For typo fixes, small clarifications, or skill-name updates — PR directly.

### 2. Keep the orchestrator thin

Antimatter is an orchestrator. It does not do the work itself. If your change adds domain logic (CRO heuristics, copy templates, motion patterns), it probably belongs in a downstream skill — not in `antimatter`.

The right shape is:

- ✅ Adding a new sub-agent invocation that delegates to a specialist skill
- ✅ Reordering phases or refining a gate's wording
- ✅ Adding a new cross-cutting reference (like `assets.md` or `motion.md`)
- ❌ Embedding a 200-line CRO playbook directly in `vendas.md`
- ❌ Hardcoding tokens or copy templates

### 3. Honor the universal principles

- **Anti-template policy** — no generic Tailwind starter look
- **Mutual exclusivity of validation lenses** — no two sub-agents audit the same dimension
- **Evidence-based audit** — every audit consults real Playwright artifacts, not inferred behavior
- **Humanizer obrigatório** — every copy sub-agent passes through `humanizer` before approval
- **Locale matching** — output in the user's language

### 4. Avoid bloat

- File-level discipline: SKILL.md ≤ 250 lines, each reference ≤ 350 lines
- Load only what's needed — references stay lazy-loaded
- Don't duplicate content across mode references; extract to a cross-cutting reference instead

### 5. PR checklist

Before submitting:

- [ ] Tested at least one mode end-to-end after the change
- [ ] No leaked personal paths (`/Users/...`), API keys, or organization-specific context
- [ ] Skill names referenced match installable skill names
- [ ] Markdown renders cleanly on GitHub
- [ ] If you added a new skill dependency, update `docs/INSTALL.md`
- [ ] If you changed phase numbering, update `SKILL.md` Modes Index

## Local development

```bash
git clone https://github.com/jppossato/antimatter-skill.git
cd antimatter-skill

# Link as your active skill so Claude Code picks up your changes
ln -s "$(pwd)" ~/.claude/skills/antimatter
```

Restart Claude Code to pick up the linked directory. Edit files, save, and re-invoke `antimatter` to test.

## Filing issues

Good issues include:

- What you tried (the exact `antimatter <mode>` invocation + intake answers)
- What you expected
- What actually happened (paste the relevant output)
- Which sub-agent or phase the issue is in (if you can tell)

## Code of conduct

Be kind, be specific, be useful. We're all here to build better web pages.
