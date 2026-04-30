# Brand Packs

How brand identity plugs into a Hyperframes project. Sibling to `WORKFLOW.md` (pipeline) and `MOTION_PHILOSOPHY.md` (universal aesthetic).

The goal: **swap the brand binding, the same composition reads completely different — without touching composition code.**

---

## TL;DR

```
brands/
├── _template/      ← copy this when onboarding a new brand
├── acme/     ← ACME (editorial / minimal / dark — worked example)
├── pixel/          ← Pixel (playful / emoji-first / PICO-8 — worked example)
└── <your-brand>/   ← copy from _template, fill in
```

A project binds to a brand via `meta.json`:

```json
{ "id": "my-promo", "brand": "acme", "width": 1920, "height": 1080, "fps": 30 }
```

Compositions read brand values through CSS custom properties — never hardcoded:

```html
<!-- ✓ portable across brands -->
<div class="badge" style="color: var(--brand-accent); border-color: var(--brand-accent);">

<!-- ✗ locks the comp to one brand -->
<div class="badge" style="color: #C9A66B; border-color: #C9A66B;">
```

---

## §1 — The contract (the rules that make swapping work)

Three rules. Each one is what enables one-line brand swaps.

1. **Compositions never hardcode brand values.** No `#37bdf8`, no `'Roboto Mono'`, no logo paths in `index.html`. Every brand-dependent value is a CSS custom property (`var(--brand-accent)`, `var(--brand-font-display)`) or comes from `assets/brand/`.
2. **Token names are canonical.** Every brand's `tokens.css` defines the same set of `--brand-*` variables (see `_template/tokens.css`). Brands change the *values*, not the *names*. A brand may add extra brand-specific tokens, but it must define every canonical one.
3. **`MOTION_PHILOSOPHY.md` is universal, brand pack is variable.** Pacing, transitions, "rule of threes," and motion discipline don't change per brand. The brand pack overrides palette, type, logo, and brand-specific motion *flavor* (easing palette, stagger amounts) — never the philosophy itself.

---

## §2 — What's in a brand pack

Every brand folder contains:

| File / folder | Required? | Role |
|---|---|---|
| `DESIGN.md` | Yes | The brand bible — palette, type, voice, do's & don'ts, motion flavor. Source of truth for any human or agent making on-brand decisions. |
| `tokens.css` | Yes | The CSS contract — defines all canonical `--brand-*` custom properties. |
| `logos/` | Yes | SVG + PNG logo variants (light / dark / mono if applicable). |
| `motifs/` | Optional | Brand-specific textures, patterns, background art. |
| `music/` | Optional | 2–3 curated tracks per energy level (calm / medium / hype). |

The canonical token vocabulary (defined in `_template/tokens.css`):

```
Colors:  --brand-bg, --brand-fg, --brand-primary, --brand-accent, --brand-hot,
         --brand-success, --brand-error, --brand-muted,
         --brand-surface, --brand-border
Type:    --brand-font-display, --brand-font-body, --brand-font-mono
Radius:  --brand-radius-sm, --brand-radius-md, --brand-radius-lg
```

A brand may add extras (e.g. `--brand-glow`, `--brand-gradient`) and document them in its `DESIGN.md`. Removing or renaming canonical tokens breaks the contract.

---

## §3 — Onboarding a new brand

```bash
# From workspace root
cp -R brands/_template brands/<brand-slug>
# Then fill in:
#   brands/<brand-slug>/DESIGN.md     (every section)
#   brands/<brand-slug>/tokens.css    (replace #______ placeholders)
#   brands/<brand-slug>/logos/        (drop SVG + PNG variants)
```

Slug rules: kebab-case, no spaces. Examples: `acme-corp`, `personal-creator`, `client-northwind`.

The brand isn't "ready" until:
- Every `#______` and `____________` placeholder in `tokens.css` is filled.
- Every section in `DESIGN.md` is written (no placeholder text, no empty bullets).
- At least one logo variant exists in `logos/`.

A half-filled pack is worse than none — it gives false confidence and leads to hardcoded fallbacks creeping into compositions.

---

## §4 — Binding a project to a brand

In the project's `meta.json`:

```json
{
  "id": "<project-slug>",
  "brand": "<brand-slug>",
  "width": 1920,
  "height": 1080,
  "fps": 30
}
```

Then in the composition `<head>`:

```html
<link rel="stylesheet" href="assets/brand/tokens.css">
```

How `assets/brand/` gets populated for the project (current Phase 1 — manual; Phase 4 will automate):

```bash
# From inside video-projects/<project-slug>/
cp -R ../../brands/<brand-slug> assets/brand
# OR (if you prefer one symlink per project — keeps the project portable but live-tracks brand changes):
ln -s ../../../brands/<brand-slug> assets/brand
```

**Recommended: copy, not symlink** — keeps each project portable and reproducible. A brand update doesn't silently change a finished video. (Symlinks are tempting for in-progress work; just `rm -rf assets/brand && cp -R ...` if the brand changes mid-project.)

---

## §5 — How the agent uses a brand pack

When authoring or modifying a composition:

1. Read `meta.json` → check for `"brand": "<slug>"`.
2. If set, **read `brands/<slug>/DESIGN.md` in full** before making any palette / type / motion-flavor decisions. The brand bible is authoritative.
3. Generate composition code that references `var(--brand-*)` — never literals.
4. If a needed value isn't in the canonical token set, propose adding it to the brand's `tokens.css` (and document it in `DESIGN.md`) rather than hardcoding it in the composition.

If `meta.json` has no `brand` field, the project is brand-agnostic; defer to `MOTION_PHILOSOPHY.md` defaults and ask the user.

---

## §6 — Future work

- **Project-bootstrap automation** — a script that scaffolds a project folder, links the chosen brand pack, and prompts at the brand-binding gate. Today this is manual (`mkdir`, `cp -R`, edit `meta.json`).
- **Skill/agent helpers** — auto-load the bound brand's `DESIGN.md` into context when authoring a composition under that brand.

---

## §7 — Cross-references

- `WORKFLOW.md` — upstream pipeline (raw → trimmed → composition handoff). The brand pack plugs in at the composition step.
- `MOTION_PHILOSOPHY.md` — universal aesthetic discipline. Applies to every brand.
- `CLAUDE.md` — render contract, framework rules.
- `brands/acme/DESIGN.md` — editorial / minimal / dark worked example.
- `brands/pixel/DESIGN.md` — playful / emoji-first / PICO-8 worked example.
