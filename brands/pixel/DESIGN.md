# Pixel — Visual Identity

A reusable, generic brand for projects that want a playful pixel-art aesthetic. Slug: `pixel`. Bind via `meta.json.brand: "pixel"`.

## Style Prompt

**Pixel-arcade frame, emoji content.** Dark CRT canvas with PICO-8 accents, scanline overlay, chunky Pixelify Sans headlines, square UI with hard offset shadows. Concrete nouns are carried by **large system emojis** (🦞 🦐 💼 🌉 📉) — playful, universal, no sprite-shopping required. The pixel "feel" comes from the surrounding frame and typography, not from custom pixel-art assets. Custom sprites are an opt-in escape hatch; emojis are the default. Motion is **smooth** (standard MOTION_PHILOSOPHY easing) — emojis pop with `back.out(1.4)`, kinetic type slides with `power3.out`.

Mental model: imagine a 90s arcade cabinet rendering a 2026 documentary, where every concrete noun on screen is a 280-pixel emoji.

---

## Colors

PICO-8 palette (Lexaloffle, public domain). Sixteen colors, hand-tuned for legibility. Canonical brand tokens map to a curated subset; the full palette is exposed as `--pico-*` for any composition that needs more range.

| Token | Hex | PICO name | Role |
|---|---|---|---|
| `--brand-bg` | `#1D2B53` | dark-blue | Primary canvas (dark CRT vibe) |
| `--brand-fg` | `#FFF1E8` | white | Primary text on `--brand-bg` |
| `--brand-primary` | `#29ADFF` | blue | Main brand color, dominant accents |
| `--brand-accent` | `#FFEC27` | yellow | Highlights, CTAs, numbers, "punch" moments |
| `--brand-hot` | `#FF77A8` | pink | Warm contrast accent — used sparingly for emphasis |
| `--brand-success` | `#00E436` | green | Status: positive / confirmed |
| `--brand-error` | `#FF004D` | red | Status: negative / wrong / destructive |
| `--brand-muted` | `#C2C3C7` | light-grey | Secondary text, dim labels |
| `--brand-surface` | `rgba(29,43,83,0.75)` | dark-blue@75 | Translucent panel backgrounds |
| `--brand-border` | `rgba(255,241,232,0.18)` | white@18 | Subtle borders, hairlines |

**Full PICO-8 palette** also exposed as `--pico-black`, `--pico-dark-purple`, `--pico-brown`, `--pico-orange`, `--pico-lavender`, `--pico-peach`, etc. — see `tokens.css`.

**Palette discipline (per `MOTION_PHILOSOPHY.md` rule of ≤5 symbolic colors per piece):** even though 16 colors are available, any single composition should pick **one canvas + one primary + one accent + one hot** and stick to it. Use the rest of the palette only for sprites and incidental detail.

---

## Typography

| Slot | Family | Weights | Use for |
|---|---|---|---|
| Display | `Pixelify Sans` | `400, 500, 600, 700` | Headlines, badges, hero text, kinetic-type beats |
| Body | `Inter` | `400, 500, 600, 700` | Captions, longer copy, anything readable at small sizes |
| Mono | `Silkscreen` | `400, 700` | Labels, stats, terminal lines, timestamps, UI chrome |

**Pairing rule:** Silkscreen mono labels above Pixelify Sans display headlines, with Inter body copy below if the scene has paragraph-length text. Pixelify Sans is a *variable-weight* pixel font — it scales beautifully without going chunky-unreadable. Reserve Silkscreen for very short strings (≤30 chars) since it gets dense fast.

**Font source:** Google Fonts — auto-loaded by `tokens.css` via `@import`. No extra `<link>` needed in compositions.

**Don't:** body text in `Pixelify Sans` at <24px (legibility falls off). Don't mix Pixelify and Silkscreen on the same line — they fight.

---

## Logo

Pixel doesn't ship a brand mark of its own — it's a generic/reusable brand, not a company. When a composition needs a "logo" moment for the *content* (e.g. Red Lobster, a client wordmark), the convention is:

- **Always pixelize.** No vector logos at native fidelity. Either:
  1. Source a 32×32 or 64×64 pixel-art version of the mark, or
  2. Take the real logo as a high-res raster, downscale to 64–96px wide via nearest-neighbor (`-vf scale=64:-1:flags=neighbor` in ffmpeg, or any pixel-art editor), then upscale in CSS with `image-rendering: pixelated`.
- **Apply `.pixel` class** (defined in `tokens.css`) to any `<img>` so browsers don't smooth on upscale.
- **Drop the variant in the project's `assets/`**, not in this brand pack — content logos belong to the project, not the brand.

If you need a *Pixel-brand-itself* mark (e.g. for a sting, a watermark on a tutorial), draft a simple 16×16 sprite — a single PICO-8-blue pixel diamond surrounded by a pink halo — and drop it in `logos/`. Not required for the brand to function.

---

## Content Vocabulary — Emojis First

**Default content vocabulary: emojis + pixel typography.** Emojis carry every concrete noun (🦞 lobster, 💼 briefcase, 🌉 bridge, 📉 stock chart). The pixel "feel" comes from the surrounding frame — dark CRT canvas, PICO-8 palette accents, Pixelify Sans / Silkscreen kinetic type, scanline overlay, square UI, hard offset shadows. The emojis themselves are smooth color glyphs, but inside a pixel-styled frame they read as charming color spots, not as a style mismatch.

This is the brand's biggest pragmatic decision: **no custom sprite shopping or pixel-art authoring required for a project to ship.** Emojis are universal, license-free, instantly recognizable, and the entire Unicode emoji set is available on every browser/render target.

### Emoji rendering rules

| Rule | Why |
|---|---|
| **Render large.** 200–500px in display, 60–120px in lower-thirds. | Emojis at small sizes lose their character; at large sizes their form reads instantly even in 0.3s flashes. |
| **Single emoji per beat.** One concrete noun, one emoji. | Reinforces "one idea per beat" (`MOTION_PHILOSOPHY.md` Law #1). |
| **Prefer system emoji** (Apple Color Emoji on macOS/iOS, Segoe UI Emoji on Windows, Noto on Android/Linux). | No font loading, instant render, deterministic across the same OS. |
| **Pop with `back.out(1.4)` or `power3.out`** at 0.25–0.4s entrances. | Sprite-pop motion brings the kinetic energy emojis lack on their own. |
| **Wrap in a `<div>`, animate the wrapper** — never the emoji's `font-size` mid-tween. | Smoother transforms, no layout reflow. |
| **Pair with a kinetic-type label.** | Emoji = the *what*, type = the *what about it*. Together they punch; alone they don't. |
| **Optional drop-shadow:** `filter: drop-shadow(--brand-shadow-block);` | Adds chunky pixel-feel "weight" to the emoji on the dark canvas. |
| **Don't recolor system emoji** with CSS filters. | They look corrupted. If you need a recolored variant, see "Emoji alternatives" below. |

### Standard sizes

```css
.emoji-hero    { font-size: 480px; line-height: 1; }   /* full-frame takeover beats */
.emoji-large   { font-size: 280px; line-height: 1; }   /* primary noun in a beat */
.emoji-medium  { font-size: 160px; line-height: 1; }   /* lower-third callout */
.emoji-small   { font-size: 80px;  line-height: 1; }   /* inline with type, callbacks */
.emoji-stamp   { font-size: 48px;  line-height: 1; }   /* corner annotations */
```

Emojis are vector glyphs in modern browsers — they scale crisp at any size.

### Emoji alternatives (when system emoji isn't right)

- **[Twemoji](https://github.com/twitter/twemoji)** — Twitter's open-source flat SVG emoji. Looks more "designed," less iOS-3D, lighter color palette. Use when system emoji feels too glossy. Drop the SVGs into the project's `assets/emoji/` and reference as `<img class="pixel">`.
- **[Noto Emoji B&W](https://fonts.google.com/noto/specimen/Noto+Emoji)** — single-color outline emojis (Google Font). You CAN recolor these with CSS `color`. Useful when an emoji needs to land in `--brand-accent` yellow or `--brand-hot` pink.
- **[OpenMoji](https://openmoji.org/)** — clean, flat, free CC-BY-SA. Designed for editorial use.

For 95% of beats, system emoji is the right call. Only reach for alternatives when a specific emoji's default rendering fights the composition.

---

## Optional: Pixel-Art Sprites (deferred, not default)

The brand still supports custom pixel-art sprites if a project genuinely needs them — e.g. a recurring character, a brand-specific mascot, or content that has no emoji equivalent. The default path is emojis; sprites are an opt-in escape hatch.

If a project does need sprites:

- **Source:** free CC0 packs from [Kenney.nl](https://kenney.nl/assets), [OpenGameArt.org](https://opengameart.org/), or [itch.io free pixel packs](https://itch.io/game-assets/free/tag-pixel-art). Or hand-make in [Piskel](https://www.piskelapp.com/) (free web) or [Aseprite](https://www.aseprite.org/) ($20).
- **Constrain to the PICO-8 palette** — every editor loads palette files; download the .pal at [lospec.com/palette-list/pico-8](https://lospec.com/palette-list/pico-8).
- **Native size** 32×32 or 64×64. Upscale in CSS via `image-rendering: pixelated` (the `.pixel` helper class in `tokens.css`).
- **Hard outline** (1px black or `--pico-dark-blue`) makes sprites pop on the dark canvas.
- **No anti-aliasing.** No blurred drop-shadows — use `--brand-shadow-block` instead.
- **Project-specific sprites** go in `video-projects/<slug>/assets/sprites/`. Reusable cross-project sprites can promote to `brands/pixel/sprites/` after their second project.

Promote a sprite from "project-specific" to "brand pack" only after a second project reuses it. Don't pre-build a sprite library.

---

## Motion Rules

Per the user's call: **smooth motion**, pixel only as a visual style. Standard `MOTION_PHILOSOPHY.md` defaults apply (1–2s scenes, motion in transitions, rule of threes, 4–6s outro hold). Brand-specific flavor below.

- **Easing palette:** `power3.out` (default entrances), `power4.out` (snappier punch), `back.out(1.4)` (sprite pops), `expo.out` (camera pushes), `power2.inOut` (reversibles). No `bounce` — feels juvenile against the dark canvas.
- **Duration bands:** sprite pops 0.25–0.4s · headline entrances 0.5–0.8s · panel/scene shifts 0.8–1.2s · ambient drifts 3–6s.
- **Stagger:** kinetic type per-character at **0.04–0.06s**. Sprite group reveals (e.g. row of 3 items) per-element at **0.10–0.15s**.
- **Number animations:** count-up with `tabular-nums` (Inter has them) or, for arcade vibe, swap digit sprites with `steps(1)`. The `--brand-accent` yellow is the canonical "number color."

**Sprite-specific exception:** even though motion is smooth, the *sprite frames themselves* never use motion blur. Wrap any animated `<img class="pixel">` in a `<div>` and animate the wrapper's transform — never the image.

---

## Transitions

| Scene change context | Transition | Duration | Ease |
|---|---|---|---|
| Opener (intro → scene 1) | **Scanline sweep** (CSS gradient wipe top→bottom + brief CRT flicker) | 0.6s | `power2.out` |
| Mid-narrative (n → n+1) | [`grid-pixelate-wipe`](https://hyperframes.heygen.com/catalog/components/grid-pixelate-wipe) | 0.8s | `power3.inOut` |
| Emphasis / punch beat | [`glitch`](https://hyperframes.heygen.com/catalog/blocks/glitch) (catalog block, ~0.25s) | 0.25s | linear |
| Outro (final → CTA) | Slow `grid-pixelate-wipe` reversed + 4–6s hold | 1.2s | `power2.out` |

Install the catalog blocks per project: `npx hyperframes add grid-pixelate-wipe glitch`.

**Don't:** smooth-blur transitions (cross-fade, gaussian blur) — they fight the pixel aesthetic. If something needs to "fade," dither it.

---

## UI Elements

- **Buttons / CTAs:** square corners (`--brand-radius-md: 0`), 4px hard offset shadow (`--brand-shadow-block`), 2px solid border in `--brand-accent`, padding `12px 20px`, type in `Pixelify Sans` 600 uppercase. On hover/scene-emphasis, swap shadow color to `--brand-hot`.
- **Cards / panels:** square. Background `--brand-surface` (translucent dark-blue). Border `2px solid var(--brand-border)`. No blur, no glassmorphism — those read as "modern web" not "pixel."
- **Pills / badges:** square, padding `4px 10px`, type in `Silkscreen` UPPERCASE at 14–16px, background usually `--brand-accent` with `--brand-bg` text for "punch" badges, or `--brand-surface` with `--brand-fg` for chrome.
- **Iconography:** sprite-based (PNGs) for content; `Silkscreen` glyphs (e.g. `→`, `★`, `▶`) for inline UI markers. Avoid stroked SVG icons — they fight the pixel grid.
- **Captions:** `Pixelify Sans` 500 at the brand's caption size, `--brand-fg` color with `--brand-glow-accent` shadow on emphasis words. Z-index 20 (per WORKFLOW.md §4).

**Layout grid:** snap layout positions to multiples of `--brand-pixel-step` (8px). Not strictly required, but reinforces the "everything aligns to a grid" feel.

**CRT overlay (optional but on-brand):** add a fixed-position `<div>` with `background: var(--brand-scanline)` at `pointer-events: none, z-index: 100, opacity: 0.4` for a subtle scanline texture across the whole composition. Pairs well with the `grain-overlay` component from the registry.

---

## What NOT to Do

1. **No anti-aliased sprites.** Always apply `.pixel` to `<img>` and `<svg>`. Smoothed pixel art is the single fastest way to break the brand.
2. **No off-palette colors.** Use the 16 PICO-8 hues only. Eyedropping a "close enough" hex from a stock image breaks the cohesion instantly.
3. **No rounded corners on cards/buttons** (other than the optional `--brand-radius-lg: 4px` for very large surfaces). Pixel = square.
4. **No glassmorphism, no gaussian blur, no soft drop-shadows.** Use `--brand-shadow-block` (hard offset). Soft shadows read as "iOS-era flat design," not pixel.
5. **No `Pixelify Sans` body copy at <24px.** Drops to Inter for readability.
6. **No mixing pixel sprites with photographic imagery in the same frame** unless the photo is a `<video>` background and the sprites are decisively layered above. Pixel-on-photo only works when the contrast is intentional and clear.
7. **No `Math.random()` or `Date.now()`** — render determinism (universal rule).

---

## File References

- `tokens.css` — CSS custom properties (PICO-8 palette + fonts + helpers); imports Google Fonts automatically
- `logos/` — optional Pixel-brand watermark sprite (currently empty)
- `motifs/` — reusable pixel patterns, dither textures, scanline overlays (currently empty; populate as needed)
- `music/` — chiptune / synthwave tracks per energy level (currently empty)
- `sprites/` — reusable cross-project pixel sprites (UI chrome, arrows, generic items). Project-specific sprites belong in `video-projects/<slug>/assets/sprites/`.

External palette reference: [lospec.com/palette-list/pico-8](https://lospec.com/palette-list/pico-8) — downloadable PAL file for Aseprite/Piskel.
