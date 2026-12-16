# Linear.app 30s Promo Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking. The full step-by-step code for every task lives in the detail files at the end of this plan; open the matching one before starting a task.

**Goal:** Build a 30s × 1920×1080 × 30fps Linear.app promo in HyperFrames — an Infinite-Global-Payments twin across 18 beats — and render the final MP4.

**Architecture:** New project at `video-projects/linear-promo-30s/`. Root `index.html` wires 8 sub-compositions via `<template>` + `data-composition-src`. Each sub-composition is hand-built (zero registry blocks per MOTION_PHILOSOPHY.md §6). All fonts loaded from Google CDN per-composition. Real Linear screenshots captured via Playwright. Law #11 padding (`tl.to({}, { duration: SLOT }, 0)`) on every sub-timeline.

**Tech stack:** HyperFrames CLI, GSAP 3.14.2, Google Fonts CDN (Space Grotesk, Instrument Serif, Azeret Mono, Cormorant Garamond, Geist, JetBrains Mono, Inter), Playwright for asset capture, ffmpeg for poster frames and audio synthesis.

**Spec:** `docs/superpowers/specs/2026-04-17-linear-promo-design.md`. Re-read `MOTION_PHILOSOPHY.md` before authoring any beat.

**Known gaps in this plan, decide before executing:**

- The spec calls for captions as body-level siblings per §3.13, but no task authors caption elements; only an unused `.cap` style sits in the index stub. Add a caption task or drop the claim.
- Task 2 acquires `linear-logo.svg` / `linear-symbol.svg`, but beats 02, 03, 07, 08 inline a hand-drawn L-bracket path and set the wordmark as text. Use the traced assets or skip Task 2's extraction.
- Beat 07's code uses `repeat: -1` drift and sparkle tweens, which conflicts with the kit's finite-timeline house rule. Make them finite (bounded repeats inside the 3s slot) before rendering.
- Fonts load from Google CDN, against the kit's local-assets preference. Keep as planned or self-host; either way, verify the render machine can reach the CDN.

## Working conventions (every task)

- Run all CLI commands from inside `video-projects/linear-promo-30s/`; the HyperFrames CLI resolves `assets/`, `compositions/`, `renders/` relative to the current directory.
- After each composition, run `npx hyperframes lint` from the project folder and fix errors before moving on.
- Frame rate is 30fps: all `data-start`, `data-duration`, and tween timings snap to multiples of `1/30 = 0.0333s`.
- Every sub-composition timeline ends with `tl.to({}, { duration: SLOT_DURATION }, 0);` — Law #11, no exceptions.
- No hard cuts. Every transition uses a whip-streak, morph, recolor, or slide.
- Every sub-composition is self-contained: its own GSAP script, its own Google Fonts link, styles scoped via `[data-composition-id="..."]`, exactly one timeline registered on `window.__timelines[<id>]` with the key matching `data-composition-id` exactly.
- Commit after every task, using the commit message in that task's final step (in the detail files).
- After each beat, preview in Studio at `http://localhost:3002/?comp=<composition-id>` and wait for Nate's explicit sign-off before the next beat.

## File structure and locked slots

```
video-projects/linear-promo-30s/
├── index.html            root composition + audio mix
├── meta.json             {id, name, 1920×1080, 30fps}
├── hyperframes.json      registry pointer
├── compositions/         01-problem-type, 02-card-to-logo, 03-brand-reveal,
│                         04-benefits-flowchart, 05-product-surfaces,
│                         06-wheel-pillars, 07-foundation, 08-cta-outro (.html)
├── assets/               linear-logo.svg, linear-symbol.svg,
│                         screenshot-plan/build/monitor.png,
│                         warm-pad.mp3, sfx-whoosh-1/2.mp3, sfx-twinkle.mp3
├── scripts/              extract-logo.js, capture-screens.js
└── renders/              gitignored: draft + final MP4s, frames/ PNGs
```

| Comp | Start | Duration | What happens |
|---|---|---|---|
| `01-problem-type` | 0 | 4 | Kinetic type "Product management is broken"; "broken" dollies to 5×, whip streak 3.6–4.0s masks the cut |
| `02-card-to-logo` | 4 | 4 | Red "JIRA-2847" card 4–6s, morph streak at 6s, L-bracket symbol rises and spins 7–8s |
| `03-brand-reveal` | 8 | 2 | Symbol settles left of chrome "Linear" wordmark, 1s hold, shimmer sweep; twinkle SFX at 8.3s |
| `04-benefits-flowchart` | 10 | 4.8 | Fast (comet) → Focused → AI-native; one flowchart recolors purple → blue → neon orange-yellow, no internal cuts |
| `05-product-surfaces` | 14.8 | 4.7 | Plan phone 14.8–16.5, Build laptop 16.5–18.0 with micro-caption, Monitor phone 18.0–19.5, real screenshots in bezels |
| `06-wheel-pillars` | 19.5 | 2.5 | Iridescent chrome wheel rotates −30° → 360°; Plan / Build / Monitor panels slide in left, right, bottom-left |
| `07-foundation` | 22 | 3 | L-bracket callback spin 22–23s, three floating symbols in a light cone, "For teams and agents" 23–25s |
| `08-cta-outro` | 25 | 5 | Wordmark + "The product development system for teams and agents." + "Get started — linear.app"; shimmer every ~1.8s |

Durations sum to exactly 30.0s. Use these exact values as each composition's `SLOT_DURATION`.

## Tasks

**1. Scaffold.** Create the folder tree, `meta.json`, `hyperframes.json`, and an `index.html` stub declaring the root 30s composition with placeholder comments where beat-layers and audio will be spliced. Lint from the project folder; empty-sub-comp warnings are fine, shape errors are not. Exact file contents: scaffold detail file.

**2. Branding assets.** Playwright script traces the inline SVG wordmark and symbol from linear.app's DOM (wordmark heuristic: width > 70, height < 40; symbol: roughly square, width > 20). Verify both files contain real `<path>` data and aren't swapped. Fallback if extraction fails: hand-rolled L-bracket (gradient `#5E6AD2` → `#8A92E8`) and an Inter Display text wordmark. Prefer the real trace. See the known-gap note above about these assets going unused.

**3. UI screenshots.** Playwright at 1920×1080, deviceScaleFactor 2, captures `linear.app/plan`, `/build`, `/monitor` (the pillar pages as of 2026-04-17), scrolled 400px to the hero product visual. Visually verify each PNG shows actual product UI; adjust scroll (800 / 1200 / 2000) until it does. Fallbacks: homepage anchor positions, or hand-built HTML/CSS mock screens inside beat 05 instead of PNGs.

**4. Audio assets.** Synthesize, don't source: a 30s warm pad from three ffmpeg sine voices (110 / 165 / 220 Hz, lowpass 1200 Hz, 1.5s fades), two 0.4s filtered-noise whooshes, and a 0.5s two-tone twinkle (2200 + 3300 Hz). Deterministic, no licensing. Verify pad duration is 30s ± 0.05 via ffprobe. (The workspace's shared lofi/hip-hop tracks were considered and rejected; neither is a warm pad.)

**5–8. Beats 01–04.** Author each composition from the full HTML/CSS/JS in the compositions 01–04 detail file, splice its beat-layer div into `index.html` above the placeholder comment, lint, Studio-preview, get Nate's sign-off, commit. Signature move #1 is beat 04's color recolor (§3.5): CSS variables `--edge` / `--node-glow` / `--energy` tween `#A155FF` → `#5db4ff` at local 2.3s → `#FFD84A` at local 3.3s across one uncut flowchart.

**9–12. Beats 05–08.** Same loop, code in the compositions 05–08 detail file. Beat 05 micro-caption reads "Build and deploy AI agents that work alongside your team" (local 2.0–3.0s); check screenshots aren't cropped badly inside the bezels. Signature move #2 is beat 06's wheel + side panels; panel copy is Plan "Roadmaps, cycles, and projects", Build "Issues, editor, and agents", Monitor "Insights and analytics". Beat 08 is the 5s hero hold (Law #9), shimmer at local 1.2 / 3.0 / 4.5s.

**13. Wire audio.** Four sibling `<audio>` elements inside the root div, outside every beat-layer: warm pad 0s/30s track 1 volume 0.15; whoosh-1 at 3.8s, whoosh-2 at 6.0s, twinkle at 8.3s, each volume 0.20 on tracks 2–4. Lint; SFX tails bleeding past adjacent beats are by design.

**14. Law #11 diagnostic.** With Studio preview running, run the devtools snippet in the audio/verification detail file to print every `window.__timelines` duration; each must be ≥ its slot. Fix shortfalls by padding the anchor (`SLOT + 0.05`, buffer ≤ 0.1s). Commit only if something changed.

**15. Draft render + visual verification (mandatory before final).** Render `--quality draft`, extract 22 beat frames plus 7 seam frames at the timestamps in the detail file, and actually view every PNG. Each frame has an expected-content check; any pure-black seam frame means a Law #11 violation — go back to Task 14. Also fail on text overflow, missing screenshots, cropped symbol, or any scene missing the grid/vignette/grain texture. Fix, re-lint, re-draft, re-verify until all frames pass.

**16. Rendered-MP4 preview gate.** Serve `renders/` on port 8080, hand Nate the draft URL, and wait for an explicit "ship it". He confirms pacing, audio sync, and the three signature moves: color recolor at 13.8s, chrome wheel 20–21s, 5s outro hold 25–30s. Change requests loop back to the responsible beat, then Tasks 15–16 repeat.

**17. Final render + delivery.** Clear `node_modules/.cache`, render `--quality standard` (CRF 18, expect 2–5 minutes, 30–100MB), verify duration 30.00 ± 0.05s with ffprobe, spot-check frames at 0.5 / 15 / 27s against the draft, and report final path, exact duration, file size, and caveats (mocked vs. real screenshots, any trimmed beat). `renders/` is gitignored; commit the MP4 only if it isn't.

## Consistency and motion laws

All eight composition IDs — `01-problem-type`, `02-card-to-logo`, `03-brand-reveal`, `04-benefits-flowchart`, `05-product-surfaces`, `06-wheel-pillars`, `07-foundation`, `08-cta-outro` — match across filename, `data-composition-id`, `window.__timelines` key, and the index.html splice. Keep it that way when editing.

How the 11 laws from MOTION_PHILOSOPHY.md are applied: one idea per beat (18 beats, 1.67s average); black canvas in every comp; light not color (chrome gradients, halo glows); camera never sleeps (grid parallax, vignette breath, cluster drift); motion blur on whip/morph handoffs; object metaphors with callbacks (red card = broken, L-bracket = solution, appearing in beats 02, 03, 07, 08); symbolic palette (black / chrome / `#5E6AD2` / `#A155FF` / `#FFD84A`); type as a character ("broken" scales 5×); hold the hero (5s outro, 2s brand reveal); unifying texture (perspective grid, crosshairs, vignette, grain in all 8 comps); timelines fill their slots (Law #11 anchor plus Task 14 diagnostic).

## Execution options

Subagent-driven (recommended): a fresh subagent per task with review between tasks; asset tasks 2–4 can parallelize, and the Studio sign-offs plus Tasks 15–16 are natural human checkpoints. Or inline execution in one session with checkpoints. Either way, the per-beat sign-off, Task 15 frame verification, and Task 16 "ship it" gate are not skippable.

## Detail Files

- `~/workspace/custom-skills/video/linear-promo-scaffold-and-assets.md` — Tasks 1–4 in full: scaffold file contents, logo extraction script and fallback SVGs, screenshot capture script, ffmpeg audio synthesis commands. Open before Tasks 1–4.
- `~/workspace/custom-skills/video/linear-promo-compositions-01-04.md` — Tasks 5–8 in full: full HTML/CSS/JS for beats 01–04, index.html splices, lint/preview/commit steps. Open before authoring beats 01–04.
- `~/workspace/custom-skills/video/linear-promo-compositions-05-08.md` — Tasks 9–12 in full: full HTML/CSS/JS for beats 05–08, splices, lint/preview/commit steps. Open before authoring beats 05–08.
- `~/workspace/custom-skills/video/linear-promo-audio-verification-render.md` — Tasks 13–17 in full: audio wiring markup, Law #11 diagnostic snippet, draft frame timestamps and per-frame checks, preview gate, final render steps. Open before wiring audio, verifying, or rendering.
