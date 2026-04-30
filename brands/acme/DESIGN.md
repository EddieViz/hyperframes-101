# ACME — Visual Identity

Editorial / minimal / premium brand for ACME's video work. Slug: `acme`. Bind via `meta.json.brand: "acme"`.

## Style Prompt

**Editorial dark mode — restrained, premium, serif-led.** Deep near-black canvas, generous whitespace, a single warm ochre accent, Instrument Serif display type carrying the voice. Quiet confidence over kinetic chaos. Holds matter more than entrances. Built for documentary-style explainers, market commentary, and long-form thinking — content that needs to feel considered, not reactive. Mental model: *Financial Times Weekend* in dark mode.

---

## Colors

A constrained warm-leaning palette. Three active hues per scene maximum: canvas, foreground, and one accent (usually ochre). Reach for blue or terracotta only when a scene's meaning calls for it.

| Token | Hex | Role |
|---|---|---|
| `--brand-bg` | `#0A0A0A` | Near-black canvas |
| `--brand-fg` | `#F4F1EA` | Warm paper-white text |
| `--brand-primary` | `#C9A66B` | Ochre — main warm accent (numbers, hero word emphasis) |
| `--brand-accent` | `#5B89E0` | Desaturated blue — cool counterpoint, used sparingly |
| `--brand-hot` | `#D6553B` | Terracotta — emphasis only, for one beat per piece |
| `--brand-success` | `#4FAE7A` | Muted green — positive / confirmed |
| `--brand-error` | `#C7424B` | Restrained red — negative / wrong |
| `--brand-muted` | `#807973` | Warm grey for dim text, meta info |
| `--brand-surface` | `rgba(20,18,15,0.65)` | Warm dark translucent panel |
| `--brand-border` | `rgba(244,241,234,0.12)` | Warm white at 12% — hairline rules |

**Discipline:** if you're using more than three of these in one scene, you're decorating, not communicating. Pick the canvas + foreground + one accent. The blue and terracotta are reserved for meaning shifts ("here's the cool data" / "here's the warning").

---

## Typography

| Slot | Family | Weights | Use for |
|---|---|---|---|
| Display | `Instrument Serif` | `400` (incl. italic) | Headlines, hero kinetic-type, callouts, the wordmark |
| Body | `Inter` | `400, 500, 600, 700` | Captions, paragraphs, longer copy |
| Mono | `JetBrains Mono` | `400, 500, 700` | Labels, stats, terminal lines, timestamps, data |

**Pairing rule:** Inter mono labels above Instrument Serif headlines, with Inter body copy below if the scene has paragraphs. Italic Instrument Serif is the brand's signature voice — use for the wordmark and for one or two emphasis words per piece. Don't italicize entire sentences.

**Font source:** Google Fonts, auto-loaded by `tokens.css` via `@import`. No extra `<link>` needed in compositions.

**Scale guidance (1080p):** body 28–36px, captions 36–44px, sub-headings 64–96px, hero display 160–280px. Editorial restraint: don't go above 280px unless the scene is the single hero moment of the piece.

---

## Logo

**Wordmark only — no image file.** The brand mark is the text "ACME" rendered in `Instrument Serif` italic with subtle ochre glow.

```html
<div class="brand-wordmark"></div>
```

`tokens.css` defines the `.brand-wordmark` class with `::before` content set to "ACME". To override per-scene (e.g. an abbreviated mark for a tight corner), set the CSS variable on the element:

```html
<div class="brand-wordmark" style="--wordmark-text: 'ACME';"></div>
```

**Clearspace:** minimum 1× cap-height of margin around the wordmark. **Don'ts:** never recolor (use `--brand-fg` only), never bold, never use non-italic for the wordmark itself.

---

## Motion Rules

Editorial pacing — slower, more deliberate than the universal default. Holds carry weight; cuts are infrequent.

- **Easing palette:** `power3.out` (default entrances), `power2.inOut` (camera moves, hand-offs), `expo.out` (snap reveals, sparingly), `sine.inOut` (breathing, drift). Avoid `back.out`, `elastic.out`, `bounce` — too playful for this brand.
- **Duration bands:** word entrances 0.5–0.8s · headline entrances 0.8–1.2s · scene transitions 1.0–1.5s · ambient drifts 4–8s · breathing on holds 3–5s yoyo cycles.
- **Stagger:** kinetic type per-word at **0.10–0.15s** (slower than the default 0.04 — gives words space to breathe). Per-character only for very short hero words.
- **Number animations:** count-up with `tabular-nums` (Inter has them, JetBrains Mono enforces them). Numbers in `--brand-primary` ochre.
- **Hold discipline:** every kinetic stack ends with 1.5–2.5s of stillness before the next cut. The breathing comes from `vignette` and `grain-overlay` opacity oscillations, not from layout movement.

---

## Transitions

Editorial transitions favor *consideration* over *energy*. Default is the light-streak whip from `MOTION_PHILOSOPHY.md`, but slowed slightly.

| Scene change context | Transition | Duration | Ease |
|---|---|---|---|
| Opener (intro → scene 1) | Cross-fade with bright pulse (white overlay flash 0.0 → 0.25 → 0.0) | 0.8s | `power2.inOut` |
| Mid-narrative (n → n+1) | Light-streak whip (slowed) | 0.5s | `power3.in` (exit) → `power2.out` (entry) |
| Act break | [`flash-through-white`](https://hyperframes.heygen.com/catalog/blocks/flash-through-white) | 0.6s | linear |
| Outro (final → CTA) | Slow vertical whip + 5–6s hold | 1.2s | `power2.out` |

**Don'ts:** glitch (off-brand), pixelate / grid wipes (too playful), color recolor (too tech). Stick to motion-blurred whips and white pulses.

---

## UI Elements

- **Buttons / CTAs:** square or 4px-rounded, 1px hairline border in `--brand-primary` ochre, padding `12px 24px`, type in Inter 500 small caps. No drop shadows — editorial minimalism.
- **Cards / panels:** background `--brand-surface` (warm dark translucent), 1px hairline border, soft shadow `--brand-shadow-soft`. Generous internal padding (32px+).
- **Pills / badges:** square, padding `6px 14px`, type in JetBrains Mono UPPERCASE at 14–18px, background `--brand-surface` with `--brand-fg` text, or `--brand-primary` background with `--brand-bg` text for hero badges.
- **Iconography:** stroked SVG, 1.5–2px stroke weight, `--brand-fg` color. Avoid filled icons (too heavy for the editorial feel). Lucide / Phosphor are good libraries.
- **Captions:** Inter 500 at the brand's caption size (~36–44px at 1080p), `--brand-fg` color, `--brand-surface` background pill, `--brand-border` hairline. Italics for emphasis words via `<em>`. Z-index 20 (per WORKFLOW.md §4).
- **Hairline rules:** the `--brand-rule` token (1px hairline in `--brand-border`) is the canonical separator. Use between sections, around panels, never below sub-headings.

**Layout grid:** 12-column on the long edge with generous gutters (1.5–2× column width on the canvas margins). Vertical compositions: 4-column with 80px gutters. Snap headlines to a baseline grid where possible.

**Vignette + grain:** install [`grain-overlay`](https://hyperframes.heygen.com/catalog/components/grain-overlay) on every composition. Vignette opacity 0.55–0.75. These are not optional — they're the unifying texture per `MOTION_PHILOSOPHY.md` Law #10.

---

## What NOT to Do

1. **No more than three active hues per scene.** Canvas + foreground + one accent. Reach for blue/terracotta only when meaning demands it.
2. **No kinetic chaos.** No back.out / elastic.out / bounce easings. No rapid stagger. No multiple words flying in different directions.
3. **No sans-serif for hero display type.** Instrument Serif is the voice — don't substitute Inter for headlines.
4. **No bright accent colors.** Neon green, hot pink, electric blue — all off-brand. The ochre + terracotta + desaturated blue trio is the entire warm-cool spectrum.
5. **No glassmorphism or heavy shadows.** Editorial minimalism uses hairline rules and `--brand-shadow-soft` only.
6. **No center-aligned body copy.** Headlines may center; body and captions left-align (or fall-back to natural reading flow per locale).
7. **No emoji-as-content.** Emojis fight the editorial register. Use stroked SVG icons or photographic imagery.
8. **No `Math.random()` / `Date.now()`** — render determinism (universal rule).

---

## File References

- `tokens.css` — CSS custom properties (palette + fonts + helpers + `.brand-wordmark` class)
- `logos/` — empty (wordmark is text-based; no image file)
- `motifs/` — reusable patterns, hairline overlays, paper textures (currently empty)
- `music/` — optional curated tracks per energy level: ambient drone (calm), upright bass loops (medium), kit-driven editorial cues (hype). Currently empty.
