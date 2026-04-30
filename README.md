# Hyperframes 101

A starter kit for building motion-graphics videos in **plain HTML + GSAP**, powered by [Hyperframes](https://hyperframes.heygen.com). Clone, fill in a brand, drop in a raw recording, ship.

> Companion to the **Hyperframes 101** YouTube tutorial. Each video in the series walks through a stage of this kit: brand binding, the trim pipeline, composition authoring, render & verify. If you're following along, this is the working tree.

> Not a Remotion / React / Next.js video stack. If you've used those, the mental model here is closer to "static HTML + a render contract" than to "a React component tree." Every composition is a regular HTML file with a paused GSAP timeline attached to `window.__timelines`. The Hyperframes CLI handles lint, preview, and render.

## Prerequisites

- **Node 20+** — `node --version`
- **FFmpeg** on `PATH` — for audio extraction and re-encoding
- **Chrome (latest)** — Hyperframes renders through headless Chromium
- **~5 GB free disk** — `node_modules/` is chunky; renders are bigger
- **16 GB RAM recommended** for smooth Studio preview with multiple shader blocks

After `npm install`, run `npx hyperframes doctor` — it reports what's missing.

## Quickstart

```bash
npm install

# Optional — set your ElevenLabs key for `npx hyperframes transcribe`
cp .env.example .env
# ...edit .env

# Open Studio on a project
cd video-projects/<project-slug>
npx hyperframes preview          # http://localhost:3002
```

Studio hot-reloads on file save. Scrub the timeline, inspect scenes, change colors, watch it re-render live.

## Repo layout

```
Hyperscale Editor/
├── README.md                       ← you are here
├── LICENSE                         ← MIT
├── .env.example                    ← copy to .env, fill in your own keys
├── CLAUDE.md                       ← workspace guide for Claude Code users
├── AGENTS.md                       ← agent-delegation notes
├── WORKFLOW.md                     ← raw → trimmed → composition pipeline
├── BRANDS.md                       ← brand-pack contract
├── MOTION_PHILOSOPHY.md            ← motion aesthetic this repo aspires to
├── package.json
├── scripts/                        ← workspace-level preflight scripts
├── .claude/                        ← Claude Code skills (drop-in slash commands)
├── brands/                         ← brand packs (one folder per brand)
│   ├── _template/                  ← copy this when onboarding a new brand
│   ├── acme/                 ← ACME — editorial / minimal / dark
│   └── pixel/                      ← Pixel — playful / emoji-first / PICO-8
├── raw-media/                      ← source-of-truth raw recordings before assignment
└── video-projects/                 ← one folder per video
    └── <project-slug>/
        ├── index.html              ← root composition entry
        ├── compositions/           ← sub-comps loaded via data-composition-src
        ├── assets/                 ← video, audio, images, transcripts, brand copy
        ├── renders/                ← local render scratch (gitignored)
        ├── hyperframes.json        ← CLI config (paths relative to this folder)
        └── meta.json               ← id / name / dimensions / fps / brand
```

## The authoring loop

```
raw → trim → brand bind → compose → preview → draft render → verify → final render
```

See `WORKFLOW.md` for the full pipeline. Quick reference:

| Step | Command |
|---|---|
| Trim raw → trimmed asset | per-project script using ElevenLabs Scribe (see `WORKFLOW.md` §1) |
| Lint | `npx hyperframes lint` |
| Preview (Studio) | `npx hyperframes preview` (port 3002) |
| Draft render | `npx hyperframes render --quality draft --output renders/draft.mp4` |
| Verify frames | `ffmpeg -ss <t> -i renders/draft.mp4 -frames:v 1 out.png` — actually `Read` the PNGs |
| Final render | `npx hyperframes render --quality standard --output renders/final.mp4` |

## Reading order

1. **`CLAUDE.md`** — workspace conventions, render contract, skill index
2. **`MOTION_PHILOSOPHY.md`** — aesthetic rules; read before brainstorming any scene
3. **`WORKFLOW.md`** — raw-to-render pipeline and naming conventions
4. **`BRANDS.md`** — how brand packs plug into a project
5. Open one of the brands (`brands/acme/DESIGN.md` or `brands/pixel/DESIGN.md`) to see what a filled brand spec looks like
6. Scrub a project in Studio and modify a scene to feel the loop

## Using Claude Code with this repo

`.claude/skills/` ships slash commands that encode framework-specific patterns (`window.__timelines` registration, `data-*` attribute semantics, shader-compatible CSS). With [Claude Code](https://claude.com/claude-code) these unlock automatically:

- `/hyperframes` — authoring/editing compositions, captions, TTS, audio-reactive animation
- `/hyperframes-cli` — CLI reference (init, add, lint, preview, render, transcribe, tts)
- `/gsap` — GSAP timelines, easing, stagger, plugins
- `/hyperframes-registry` — install catalog blocks/components
- `/website-to-hyperframes` — turn a URL into a composition
- `/short-form-video` — 9:16 talking-head + motion graphics playbook

Not a Claude Code user? The skills are markdown — open them as documentation.

## Troubleshooting

| Symptom | First thing to try |
|---|---|
| `npx hyperframes` not found | `npm install` first |
| Render fails mid-way | `npx hyperframes doctor` |
| Studio stuck at 0s | Hard-refresh; or open a sub-comp directly: `http://localhost:3002/?comp=<sub-comp-id>` |
| Lint: overlapping clips | Two clips on the same `data-track-index` overlap; split tracks or adjust timing |
| Lint: `missing_gsap_script` | Every sub-comp needs its own `<script src=".../gsap.min.js">` before its IIFE |
| Video frozen in render, audio continues | `<video>` was animated directly. Wrap in a `<div>` and animate the wrapper |
| Speaker video has weird "HDR composite" mode hiding overlays | iPhone HDR source — use the two-stage HDR→SDR encode in `WORKFLOW.md` §1 |

More: `npx hyperframes docs <topic>` (`data-attributes`, `gsap`, `rendering`, `examples`, `troubleshooting`, `compositions`).

## License and credits

- **Code and compositions** — MIT, see `LICENSE`.
- **Hyperframes** — framework © HeyGen, docs at https://hyperframes.heygen.com.
