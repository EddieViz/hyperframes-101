# Hyperframes Editor — Workflow Playbook

The upstream playbook for turning raw footage into a Hyperframes-ready asset. Sibling to `CLAUDE.md` (framework rules) and `MOTION_PHILOSOPHY.md` (aesthetic). Read this **before** every new video.

This is v1, written after shipping `hey-andres` (2026-04-28). It captures rules and lessons we don't want to re-discover on video #2.

---

## TL;DR — The 4-File Pipeline

Every video moves through exactly **four named artifacts**. Anything else is intermediate scratch and gets deleted.

```
0. Raw          raw-media/<slug>-raw.MOV                          (native, 4K)
1. Trimmed      video-projects/<slug>/assets/<slug>-trimmed.mp4   (native 4K, SDR BT.709)
2. Composition  references the same <slug>-trimmed.mp4            (in index.html)
3. Render       video-projects/<slug>/renders/<slug>-final.mp4    (1920×1080, Hyperframes-rendered)
```

Plus one sidecar:

```
   Transcript   video-projects/<slug>/assets/<slug>-transcript.json   (saved during step 1, reused for caption authoring)
```

**Three iron rules:**
1. **Never downsize the trim file.** It stays at native 4K. Hyperframes renders at 1080p, but composing at 4K preserves headroom for crop/zoom moves later.
2. **Never keep encode intermediates.** `*-sdr.mp4`, `*-web.mp4`, `*-1080p.mp4`, `*-temp.h264` exist briefly during step 1, then die. Only `<slug>-trimmed.mp4` survives.
3. **Never re-fetch the transcript.** ElevenLabs runs once, in step 1. Captions are authored from the saved JSON.

---

## New video? Three-step bootstrap.

```bash
# 1. Scaffold the project folder
mkdir -p video-projects/<slug>/{assets,compositions,renders,scripts}
# (or copy hyperframes.json + meta.json from a sibling project and edit the slug/dimensions)

# 2. Drop the raw file
mv ~/Downloads/whatever.MOV raw-media/<slug>-raw.MOV

# 3. Run the trim-and-prep step (see §1 below)
python3 scripts/trim-and-prep.py <slug>     # ← target script; today this is still per-project (see §6)
```

After step 3, you have `<slug>-trimmed.mp4` (4K, SDR) + `<slug>-transcript.json` and you can start authoring `index.html`.

---

## §1 — Step 1 in detail: Raw → Trimmed

> **Source preference: disable iPhone HDR before recording.**
> iPhone Settings → Camera → Record Video → **HDR Video: OFF**. Records BT.709 SDR directly and skips the entire HDR→SDR encode below. **Do this once, save yourself the dance forever.**

If the source is HDR (HLG / BT.2020 / `arib-std-b67`), the trim step **must** also tone-map to SDR BT.709 in the same pass. Skipping this triggers Hyperframes' "HDR layered composite" mode, which renders the video as a native hardware layer **on top of** all DOM elements — captions, badges, overlays all vanish, with z-index having no effect.

### What the trim-and-prep step does (in order)

1. **Probe** source for HDR. Branch on `color_transfer == arib-std-b67 || color_space == bt2020nc`.
2. **Extract audio** → upload to ElevenLabs Scribe → get word-level timestamps.
3. **Cut keep-segments** by removing long pauses (gap > 0.45s compressed to 0.10s) and stutter repeats.
4. **Stitch segments at native resolution.** If HDR was detected, two-stage encode each segment:
   - Stage A: encode to raw H.264 (no container = no `colr` box) with HLG→BT.709 tone-map curves filter (see memory `feedback_iphone_hdr_asset_prep.md` for the exact curves).
   - Stage B: remux to clean MP4 with explicit `-color_primaries bt709 -color_trc bt709 -colorspace bt709`.
   - If SDR: skip the two-stage dance, single libx264 encode is fine.
5. **Concatenate** segments into `<slug>-trimmed.mp4` at native resolution (do **not** add `-vf scale=1920:1080` anywhere).
6. **Save transcript** as `<slug>-transcript.json` next to the trimmed file.
7. **Verify** with `ffprobe`:
   - Must report `yuv420p(tv, bt709)` — confirms SDR.
   - Must report native source dimensions (e.g. 3840×2160), **not** 1920×1080.
   - Print the duration; copy this into `data-duration` on the root `<div>` in `index.html`.
8. **Delete intermediates** — `*-temp.h264`, any per-segment `seg*.mp4`, the work directory.

### Verification one-liner

```bash
ffprobe -v error -select_streams v:0 \
  -show_entries stream=width,height,pix_fmt,color_space,color_transfer \
  -of default=nokey=0 \
  video-projects/<slug>/assets/<slug>-trimmed.mp4
```

Must show: `width=3840 height=2160 pix_fmt=yuv420p color_space=bt709 color_transfer=bt709` (or whatever the native source dimensions are — the point is **not 1920×1080**).

---

## §2 — Brand-Binding Gate (post-trim, pre-composition)

**This is a hard stop. Do not write any composition code until this gate clears.**

The moment `<slug>-trimmed.mp4` exists, the agent **asks the user which brand to bind** before doing anything else. Brand choices change palette, type, motion flavor, and logo — making them after the composition is half-built means a costly retrofit.

### How the gate works

1. Agent lists available brands from `brands/` (excluding `_template`):
   ```
   ls brands/ | grep -v _template
   ```
2. Agent asks: *"Which brand should this video use?"* with the available brands as options + a "Generic / no brand" option.
3. User picks. If "Generic," skip to §3. If a brand is named:
   - Verify the brand pack is complete (`DESIGN.md` filled in, `tokens.css` has no `#______` placeholders, at least one logo in `logos/`). If incomplete → stop and tell the user; brand isn't ready.
   - Add `"brand": "<slug>"` to `meta.json`.
   - Copy the brand pack into the project: `cp -R ../../brands/<slug> assets/brand` (run from inside `video-projects/<project-slug>/`).
   - Read `brands/<slug>/DESIGN.md` in full before generating any composition code.
4. The composition's `<head>` includes:
   ```html
   <link rel="stylesheet" href="assets/brand/tokens.css">
   ```
5. All palette / type / logo references in the composition use `var(--brand-*)` and paths into `assets/brand/` — never literals.

### Why post-trim, not pre-trim

The trim step is brand-agnostic — it just cuts pauses and tone-maps HDR. Asking for the brand earlier (e.g. at project bootstrap) front-loads a decision the user might want to defer until they've seen the trimmed footage and know the energy of the take. Asking right before composition is the latest moment that's still safe.

### What "Generic / no brand" means

- `meta.json.brand` is omitted.
- The composition uses `MOTION_PHILOSOPHY.md` defaults (chrome type, perspective grid, vignette + grain, motion-blur transitions) and a neutral palette.
- Useful for tutorials, internal demos, and one-off content that doesn't represent any specific brand.

See [`BRANDS.md`](./BRANDS.md) for the full contract and how to onboard a new brand.

---

## §3 — Studio Boot Checklist (every preview)

When `npx hyperframes preview` opens (port 3002), confirm **three things** before claiming Studio is up:

### 1. Video plays
- First frame visible in the preview.
- Scrubbing the timeline shows footage moving.
- **If the video is invisible:** HDR check failed (re-run §1) **or** z-index inversion (video accidentally above overlays). Probe the asset with the verification one-liner first.
- **If the video is frozen on first frame:** the `<video>` element accidentally got `class="clip"` (forbidden by the render contract — adding `class="clip"` to `<video>` breaks playback).

### 2. Timeline is organized
- Each clip on a distinct `data-track-index` lane per the table in §4.
- No two clips share the same `data-track-index` with overlapping `data-start`/`data-duration` — Hyperframes won't render the second one.
- Caption track always `20`. Single track for all captions, sequential, no overlap.

### 3. All overlays appear at their hero moments
- Scrub to one timestamp per overlay; verify visibility.
- Cross-check: every element with `class="clip"` should appear at least once during its `data-start`–`data-start + data-duration` window.

### Master comp stalls?
Software WebGL + multiple shader blocks can stall the master timeline. Open individual sub-composition URLs instead: `http://localhost:3002/?comp=<composition-id>`. They load instantly and isolate the change you're previewing. (See `CLAUDE.md` § "Localhost Preview Before Any Render".)

---

## §4 — Track-Index & Z-Index Conventions

Two layers must be set explicitly on every overlay. Skipping either causes overlays to vanish (z-index) or get clobbered by other clips (track-index).

| Layer                                     | `data-track-index` | CSS `z-index` |
|-------------------------------------------|--------------------|---------------|
| Background `<video>`                      | 0                  | 1             |
| Vignette                                  | 1                  | 2             |
| Grain                                     | 2                  | 2             |
| Pipeline cards / heavy overlay panels     | 3–5                | 2–5           |
| Notification pills, step pills            | 6–11               | 3–7           |
| Badges (correct / wrong / status)         | 6–9                | 6–7           |
| Speech bubbles                            | 5                  | 8–10          |
| Captions (`.cap`)                         | 20                 | **20**        |

Captions **always** get `z-index: 20` directly on the `.cap` CSS class — never rely on default DOM stacking, which puts them under any sibling with an explicit z-index.

The `<video>` element itself gets `z-index: 1` set inline (`style="...z-index: 1"`); never set it higher than 2 or it covers the overlays.

---

## §5 — Render & Verify

Once the composition is authoring-ready and Studio Gate 1 has passed (the user eyeballed the live preview):

```bash
cd video-projects/<slug>
npx hyperframes lint                                                # static check, fix errors
npx hyperframes render --quality draft --output renders/<slug>-draft.mp4
```

Then **Visual Verification** (mandatory per `CLAUDE.md`):

```bash
mkdir -p renders/frames
for t in <t1> <t2> <t3> ...; do
  ffmpeg -y -ss $t -i renders/<slug>-draft.mp4 -frames:v 1 -q:v 2 \
    "renders/frames/t${t}.png"
done
# Then Read each PNG in the agent — actually open them, don't just list filenames.
```

After Gate 2 (the user signs off on the rendered draft):

```bash
npx hyperframes render --quality standard --output renders/<slug>-final.mp4
rm -rf renders/work-*    # delete render scratch dirs
rm renders/<slug>-draft.mp4   # optional: keep only final
```

---

## §6 — Big-Picture Lessons (the v1 backlog)

Things that bit us on `hey-andres` that aren't fully solved by this doc alone. Each is its own follow-up task:

- **Consolidate the trim + HDR encode into one workspace-level script.** Today: `video-projects/hey-andres/scripts/edit_hey_andres.py` does the trim, and the HDR→SDR encode is a manual 2-stage ffmpeg from memory. Target: `scripts/trim-and-prep.py <slug>` at the workspace root, parameterized by slug, doing both in one pass.
- **Move secrets to `.env`.** `edit_hey_andres.py:22` has the ElevenLabs API key inline. The trim script must read `os.environ["ELEVENLABS_API_KEY"]` (or `python-dotenv` against the existing workspace `.env`).
- **De-hardcode paths.** Same script has absolute paths to one specific file. Refactor to resolve paths from a slug arg.
- **Emit a trim-meta sidecar.** The trim script should write `<slug>-trim-meta.json` containing `{"duration": <seconds>, "segments": [...], "removed_pct": <n>}`. The composition's `data-duration` should match `duration` exactly — copy-paste, no eyeballing.
- **Frame-verification helper.** `scripts/verify-frames.sh <slug> <t1> <t2> ...` that does the ffmpeg loop + prints a checklist of `Read renders/frames/t<n>.png` lines for the agent.
- **Caption stub generator.** Use `<slug>-transcript.json` to emit caption HTML stubs (one `<div class="cap clip">` per natural phrase) instead of hand-typing every line.
- **Render scratch cleanup.** `renders/work-<uuid>/` dirs accumulate. Delete at end of every session — or have the scripts above do it.
- **Project bootstrap helper.** `scripts/new-project.sh <slug>` that scaffolds the folder, copies `hyperframes.json`/`meta.json` from a template, and prints the next-step instructions.

These are all real gaps. They're flagged here so the next session has explicit targets.

---

## §7 — Cross-References

- **`CLAUDE.md`** (workspace root) — Hyperframes render contract, data-attribute schema, render flags, two-gate preview rule, visual verification gate.
- **`MOTION_PHILOSOPHY.md`** (workspace root) — aesthetic playbook (pacing, palette, type, transitions). Read before brainstorming.
- **`brands/acme/DESIGN.md`** and **`brands/pixel/DESIGN.md`** — worked examples of brand specs. Copy `brands/_template/` and fill in for new brands.
- **Session memory** (`/Users/Eddie/.claude/projects/.../memory/`) — `feedback_iphone_hdr_asset_prep.md` (the exact curves filter and 2-stage encode), `feedback_hyperframes_zindex_baseline.md` (z-index table source). This doc supersedes them as the canonical reference but they remain as the originating notes.
