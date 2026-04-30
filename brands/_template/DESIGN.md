# [Brand Name] — Visual Identity

> **Template instructions.** Copy this folder (`brands/_template/`) to `brands/<your-brand-slug>/` and fill in every section below. Delete this blockquote when done.
>
> Slug rules: kebab-case, no spaces (e.g. `acme-corp`, `personal-creator`, `client-northwind`). The slug is what `meta.json.brand` references.

## Style Prompt

One paragraph capturing the brand's mood, voice, and visual personality. Think of it as the "if you only read one section, this is it" pitch a designer would need to make on-brand choices in five seconds.

Examples (delete these once you write your own):
- "Bloomberg Terminal meets SaaS launch — precision, urgency, authority."
- "Editorial premium — quiet confidence, generous whitespace, deep blacks, single warm accent."
- "Playful and energetic — bright colors, rounded type, kinetic punch."

---

## Colors

Fill in the hex values. The token names on the left are **canonical** — do not rename them. Compositions reference these names (`var(--brand-accent)`), so swapping brands = swapping the values.

| Token | Hex | Role |
|---|---|---|
| `--brand-bg` | `#______` | Primary canvas / page background |
| `--brand-fg` | `#______` | Primary text / foreground on `--brand-bg` |
| `--brand-primary` | `#______` | Main brand color (logo, dominant accents) |
| `--brand-accent` | `#______` | Secondary accent — highlights, CTAs, numbers |
| `--brand-hot` | `#______` | Warm/contrast accent — used sparingly for emphasis |
| `--brand-success` | `#______` | Status: positive / confirmed / correct |
| `--brand-error` | `#______` | Status: negative / wrong / destructive |
| `--brand-muted` | `#______` | Secondary text, dim labels, meta info |
| `--brand-surface` | `rgba(_,_,_,_)` | Translucent card / panel background |
| `--brand-border` | `rgba(_,_,_,_)` | Subtle borders, hairlines, dividers |

If your brand needs additional tokens (extra accents, gradient stops, etc.), add them as `--brand-<role>` and document them in a row above. **Avoid color-by-number names** like `--brand-color-1` — use semantic names.

---

## Typography

| Slot | Family | Weights | Use for |
|---|---|---|---|
| Display | `____________` | `___` | Headlines, badges, hero text |
| Body | `____________` | `___` | Paragraphs, captions, supporting copy |
| Mono (optional) | `____________` | `___` | Labels, stats, terminal lines, timestamps |

Pairing rule: how Display and Body should combine in a typical scene (e.g. "Mono labels above Display headlines").

Font source: Google Fonts URL or self-hosted path. Compositions load fonts via `<link>` from the brand's `tokens.css` (or directly in `<head>`).

---

## Logo

- **File:** `logos/<filename>` — describe the variant (light / dark / mono / wordmark / icon-only).
- **Effects on dark/light backgrounds:** any required CSS filters (e.g. `drop-shadow`, glow), or "none — clean".
- **Clearspace:** minimum margin around the logo, expressed as a fraction of logo height.
- **Don'ts:** never recolor / never stretch / never add effects beyond spec / etc.

Drop SVG and PNG variants in `logos/` (light, dark, mono if applicable).

---

## Motion Rules

How motion should feel for this brand. The universal `MOTION_PHILOSOPHY.md` rules still apply (1.5s scenes, motion in transitions, rule of threes); this section narrows the *flavor*.

- **Easing palette:** which GSAP eases the brand favors (e.g. `power3.out`, `back.out(1.4)`, `expo.out`). Pick 4–6.
- **Duration bands:** snap entrances (e.g. 0.3–0.5s), headline entrances (e.g. 0.5–0.8s), ambient drifts (e.g. 2–4s).
- **Stagger:** per-character or per-word stagger amounts for kinetic type.
- **Number animations:** any house pattern (e.g. count-up with `tabular-nums`).

---

## Transitions

Default transition palette for scene changes. Pick 2–4 from the Hyperframes catalog (or CSS-only patterns). Document when each is used.

| Scene change context | Transition | Duration | Ease |
|---|---|---|---|
| Opener (1 → 2) | _____________ | ___s | _____________ |
| Mid-narrative (n → n+1) | _____________ | ___s | _____________ |
| Outro (final → CTA) | _____________ | ___s | _____________ |

---

## UI Elements

Conventions for common composition components. Fill what applies; delete what doesn't.

- **Buttons / CTAs:** shape (pill / rounded-rect / square), border treatment, padding, type style.
- **Cards / panels:** corner radius, surface color, border, shadow.
- **Pills / badges:** corner radius, padding, type case (UPPERCASE / Title Case / lowercase).
- **Iconography:** stroke vs filled, weight, color rule, icon library preference.

---

## What NOT to Do

A short, opinionated list of things that break the brand. The negatives matter as much as the positives.

1. _________________________________
2. _________________________________
3. _________________________________
4. _________________________________
5. **No `Math.random()` or `Date.now()`** — render determinism (universal rule, keep this one).

---

## File References

- `tokens.css` — CSS custom properties imported by every composition using this brand
- `logos/` — logo variants (drop SVG + PNG here)
- `motifs/` — brand-specific textures, patterns, background art
- `music/` — optional curated tracks per energy level (calm / medium / hype)
- (any source-of-truth references like `brand-guideline.pdf` if you have one)
