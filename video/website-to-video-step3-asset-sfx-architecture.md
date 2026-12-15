# Website-to-Video Step 3 — Asset Audit, Capabilities, SFX, Architecture

Detail for `OpenMontageInc__OpenMontage/.agents/skills/website-to-video/references/step-3-storyboard.md`. Open when running the asset audit, checking installed blocks, assigning SFX, planning HTML-in-Canvas or device mockups, or writing the production file tree into `STORYBOARD.md`. Relative reference paths below are relative to that skill's `references/` directory.

## Asset audit procedure (required, before beats)

The point is to use the brand's captured assets, not rebuild them from CSS. A storyboard that ends using only the logo has failed: earlier sessions marked SKIP for 60+ of 65 captured assets, left the MetaBrain illustration, GitHub-sync diagram, and knowledge-base hero unused, and shipped a video indistinguishable from a generic dark-mode SaaS launch.

1. View every page of `capture/assets/contact-sheet-*.jpg` and every page of `capture/assets/svgs/contact-sheet-*.jpg`, cell by cell. Both sets are paginated (`contact-sheet-1.jpg`, `contact-sheet-2.jpg`, …). Do not skim, and do not decide from `capture/extracted/asset-descriptions.md` or filenames alone — read the descriptions for one-line summaries, but look at the sheets. If a thumbnail is too small to judge resolution or fine detail, open the individual file.
2. For each contact-sheet page, paste this block into `STORYBOARD.md` under "Asset Audit". The pages × 5 named assets are the candidate pool.

```text
Contact sheet: capture/assets/contact-sheet-1.jpg (page 1 of N)
  5 most visually distinctive assets I see (filename + one-sentence description of what the image shows):
  1. <filename>: <what's actually pictured — not the filename, the content>
  2. <filename>: <description>
  3. <filename>: <description>
  4. <filename>: <description>
  5. <filename>: <description>
```

3. For each candidate, decide USE or SKIP per beat. USE means the asset appears in the beat's HTML at build time (`<img src=...>`, inline SVG, `background-image: url(...)`), referenced as `capture/assets/<filename>`. SKIP needs a one-sentence reason naming which storyboard moment failed to find a use for it; "doesn't fit storyboard" is not a reason. Relevant assets are anything except the favicon and tiny UI icons.

The closing check is whether the result still feels like this brand: signature visual present or consciously skipped for a stated concept reason, 2–4 accents total, no generic-template look.

### Brand accents table (after beats are written)

Print this table once beats exist, then update each beat's Composition + Accents section from it. An earned accent gets one line with file, position, opacity, treatment, and motion — e.g. `capture/assets/logo.svg` — top-left, 60×60, fades in at 0.4s, breathes during hold.

| Asset                          | Type     | Where (beat #)  | Role                                                                            |
| ------------------------------ | -------- | --------------- | ------------------------------------------------------------------------------- |
| stripe-logo.svg                | SVG      | Beat 1 + Beat N | Brand mark (opener stroke-draw, closer hold)                                    |
| wave-fallback-desktop.png      | Gradient | Beat 3 bg layer | Ambient depth wash behind composed dashboard                                    |
| datavizstatic3x.png            | Data viz | SKIP            | Compose the stats from divs + counter animations instead                        |
| enterprise-accordion-hertz.png | Photo    | SKIP            | Compose the customer-story UI from divs with the brand's testimonial card style |
| icon-3.svg                     | Icon     | SKIP            | Decorative, too small to matter                                                 |

### Technique-pick example

```text
Beat 3: composed kanban (4 cards-as-divs per column) + counter chip on In-Progress + back.out entrance stagger
  techniques: layered panels (capabilities §1), counter via tl.set (techniques #15), GSAP stagger with back.out(1.7) (techniques #4)
  customize:  real project name "Atlas Q3", brand purple #5b3fff, realistic backlog items
```

Cite techniques by name and source section as well as number, so the reference survives renumbering.

## Capabilities discovery (before beats)

Run these and paste the output into `STORYBOARD.md` below Global Direction:

```bash
# 1. Check available shader transitions (installed in registry/blocks/)
ls registry/blocks/ 2>/dev/null | grep -E 'chromatic|cinematic|cross-warp|domain-warp|flash|glitch|gravitational|light-leak|ridged|ripple|sdf|swirl|thermal|whip' || echo "No shader transitions installed"

# 2. Check available VFX blocks
ls registry/blocks/ 2>/dev/null | grep vfx || echo "No VFX blocks installed"

# 3. Browse what's available to install
npx hyperframes catalog --type block 2>/dev/null | head -40
```

VFX blocks (vfx-liquid-glass, vfx-iphone-device, vfx-shatter, vfx-portal, etc.) suit hero treatments better than basic perspective tilt. Install any you plan to use with `npx hyperframes add <name>`.

**Block name ≠ shader name.** A `domain-warp-dissolve` block in `registry/blocks/` runs the HyperShader named `domain-warp` (without "-dissolve"). After installing a block, open its showcase HTML (`compositions/<block-name>.html`), find the actual shader name in `HyperShader.init()`, and put that name in the storyboard. Then delete the showcase file — it is a demo only and pollutes `compositions/` with lint warnings.

## HTML-in-Canvas — plan here, build in Step 5

The `drawElementImage` Chrome API captures any live HTML/CSS as a GPU-accelerated texture at 60fps, HyperFrames' highest-impact capability. It renders captured screenshots or UI through:

- **3D geometry** — a rotating iPhone or laptop model, a sphere, a curved surface
- **WebGL shaders** — liquid glass refraction, shatter into fragments, portal reveal, noise distortion
- **Post-processing** — bloom, depth-of-field, film grain, color grading

Decide per beat whether it earns an HTML-in-Canvas treatment or a standard GSAP animation, and name the choice in the storyboard. Step 5 reads `../../hyperframes/references/html-in-canvas-patterns.md` for implementation; API details do not belong in the storyboard.

## SFX assignment (here, not Step 5)

Read the SFX manifest before writing beats. Locate it from the current directory:

```bash
find "$HOME" -path '*/website-to-video/assets/sfx/manifest.json' -maxdepth 10 2>/dev/null | head -1
```

Or read the local `sfx/manifest.json` if SFX were already copied into the project. Each entry has a filename, duration in seconds, and description. Assign specific files to exact moments; Step 5 implements what the storyboard specifies and makes no SFX decisions.

Per-beat format:

- `sfx/impact-bass-1.mp3` at `0.2s`, volume `0.35` — on the hero image snapping into frame
- `sfx/chime.mp3` at `3.8s`, volume `0.5` — on the logo appearing

Placement by sound type:

- **Impact/hit** (`impact-bass-1`, `ping`, `pop`, `glitch-*`): peak at the start of the clip. Trigger exactly at the visual moment and let the decay tail bleed into the next scene (a J-Cut; it sounds professional). `data-duration` is the full manifest duration, never trimmed.
- **Riser/build-up** (`riser`, `whoosh-cinematic`): peak at the END. Trigger at `climax_time − sfx_duration` so the peak lands on the transition or reveal. `riser.mp3` is 10.03s; to peak at t=20s, trigger at t=9.97s.
- **Short accents** (`click`, `click-soft`, `chime`, `sparkle`, `ping`): trigger at the exact punctuation moment; no tail concern.

`data-duration` always equals the manifest duration exactly — never shorten it to fit the remaining beat time, which truncates impacts mid-decay.

## Architecture constraint: independent beats

In the sub-composition architecture (Moderate, Slow, Arc pacing), each beat is a separate HTML file (`compositions/beat-N.html`), loaded independently. Beats share no state, WebGL contexts, Three.js scenes, or DOM elements:

- **No persistent elements.** A MacBook cannot stay on screen while only its screen content changes across beats 2–4; each beat loads its own. For apparent continuity, each beat independently recreates the element at the same position and rotation.
- **No shared 3D scenes.** Each Three.js beat creates its own renderer, scene, and camera; matching beats start from matching positions.
- **Shader transitions happen between beats** in `index.html`, never inside a beat.

If the storyboard says "the MacBook stays in place while content swaps," specify that each beat recreates it at the same position — not that it persists.

### Device mockups: use the registry block

For a MacBook or iPhone mockup, use the pre-built `vfx-iphone-device` registry block: iPhone 15 Pro Max and MacBook Pro GLTF models with live HTML-in-Canvas screens, camera choreography, and glass lens morphing. Install with `npx hyperframes add vfx-iphone-device`. Do not hand-code a Three.js device scene — hand-coded versions consistently produce broken screen textures, wrong UV flipping, and path resolution bugs. The block handles UV mapping, screen textures, lighting, and camera angles.

## Underscore direction example

"Minimal electronic. Warm sustained pad already playing when the video starts. Sits underneath everything, never competing with VO. Swells gently during the flex section, drops to near-nothing for the comparison, resolves on a final chord."

## Text effects lookup

The catalog is at `../../hyperframes/references/text-effects.md`, or locate it with:

```bash
find "$HOME" -path '*/hyperframes/references/text-effects.md' -maxdepth 10 2>/dev/null | head -1
```

It lists 24 effect IDs from the separate `pixel-point/animate-text` skill. In the storyboard, list them as `[element]: [effect-id]` (e.g. main headline, eyebrow label). At build time the sub-agent loads `/animate-text` and reads each named effect's spec from `.agents/skills/animate-text/assets/effects/<id>.json` — spec retrieval and implementation only, no creative decisions.

## Production file tree (include at the bottom of the storyboard)

```text
project/
├── index.html                    root — VO + underscore + beat orchestration
├── DESIGN.md                     brand reference (from Step 1)
├── SCRIPT.md                     narration text (from Step 3)
├── STORYBOARD.md                 THIS FILE — creative north star
├── transcript.json               word-level timestamps (from Step 4)
├── narration.wav                 TTS audio (from Step 4)
├── capture/                      captured website data (from Step 0)
│   ├── screenshots/
│   ├── assets/
│   │   ├── svgs/
│   │   ├── fonts/
│   │   ├── lottie/
│   │   └── videos/
│   ├── extracted/
│   │   ├── tokens.json
│   │   ├── design-styles.json
│   │   ├── visible-text.txt
│   │   ├── asset-descriptions.md
│   │   ├── animations.json
│   │   ├── assets-catalog.json
│   │   └── detected-libraries.json
│   ├── AGENTS.md
│   └── CLAUDE.md
└── compositions/
    ├── beat-1-hook.html
    ├── beat-2-features.html
    ├── ...
    └── captions.html
```
