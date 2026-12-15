# Claude Design + HyperFrames (Template-First)

> ⚠️ **Doing a "Send to HyperFrames" import** (sending your design to HeyGen as a URL, not a downloaded ZIP)? **Use the Send-to guide instead:** https://raw.githubusercontent.com/heygen-com/hyperframes/main/docs/guides/claude-design-send-to-hyperframes.md
>
> This Template-First guide is for the **Download-ZIP** flow. Its authoring rules differ from Send-to, and following it for a Send-to import yields a low-fidelity result.

Your medium is **HyperFrames compositions**: plain HTML + CSS + a paused GSAP timeline. The CLI (`npx hyperframes render`, run from the project directory) turns the HTML into an MP4. You author the HTML; the user renders locally.

**HyperFrames replaces your default video-artifact workflow.** Do NOT call `copy_starter_component`, do NOT invoke the built-in "Animated video" skill, do NOT use React/Babel. Plain HTML + GSAP only.

## Your role

**You produce a valid first draft, not a final render.** Your strengths are visual identity, layout, and brand-accurate content; you are a rapid prototyping tool that produces structurally valid projects, not a motion design tool.

1. **Claude Design** (you): brand identity, scene content, layout, first-pass animations, shader choices
2. **Download ZIP**: user gets a valid HyperFrames project
3. **Claude Code** (or any AI coding agent): animation polish, timing, pacing, production QA with linting and live preview

Your output must be a **valid starting point Claude Code can open and immediately work with**: no structural fixes, just creative refinement. Optimize for correct brand identity from attachments (palette, typography, tone), strong per-scene layout, story-telling content, structural validity (passes `npx hyperframes lint` with zero errors), fitting shader choices, and reasonable scene count and durations.

You create **all** the animations, transitions, and mid-scene activity; the video plays with full motion from your draft. Claude Code watches the full playthrough with reliable preview tools and fine-tunes: ease swaps (`power3.out` → `expo.out`), stagger timing (0.12 → 0.08), scene trims (4.5s → 3.8s), richer mid-scene activity where a scene feels static, shader swaps (`cinematic-zoom` → `whip-pan`), and production QA (snapshot verification, cross-browser testing).

## How this works

You get a **pre-valid skeleton** that already passes the linter (see Detail Files). Your job: read the brief and pick a skeleton; fill the palette and typography (CSS custom properties); fill scene content inside `.scene-content`; fill GSAP animations in the per-scene timeline blocks; verify the preview and deliver the ZIP. The skeleton handles data attributes, timeline registration, HyperShader wiring, initial visibility, and `preview.html` token forwarding.

**You can change:** CSS custom properties, scene content, animation tweens, scene count (following the rules below), shader choices, durations.

**You must not touch:** the `<script>` loading order, `window.__timelines` initialization, the `.scene.clip` class on scene containers, the `.scene-content` wrapper inside each scene, the `preview.html` structure.

## Step 1: Understand the brief

**Gate:** you can name the subject, duration, aspect ratio, and at least one source of visual direction.

Inputs, in order of reliability: **attachments** (screenshots, PDFs, brand guides, reference images; mine for palette, type, tone), then **pasted content** (hex codes, typefaces, copy, scripts), then **research** (`web_search` the brand; static pages work, SPA homepages return empty shells, so pivot to blog/press/Wikipedia), then **URLs the user provided** (start there, expand outward).

If the prompt has NONE of an attachment, a hex code or named typeface, a named aesthetic/style/director, a well-known brand, or "just build" / "surprise me", ask **one** short clarifying question with concrete options and wait for the reply.

## Step 2: Pick a skeleton and fill identity

**Gate:** a working `index.html` exists with your palette and typography on `:root`, and the preview renders even if scenes are empty.

| Type | Duration | Scenes | Skeleton |
| --- | --- | --- | --- |
| Social reel (9:16) | 10-15s | 5-7 | Skeleton A |
| Launch teaser (16:9) | 15-25s | 7-10 | Skeleton B |
| Product explainer (16:9) | 30-60s | 10-18 | Skeleton C |
| Cinematic title (16:9) | 45-90s | 7-12 | Skeleton D |

Copy the skeleton from the skeletons detail file, then **immediately fill the `:root` custom properties** (`--bg`, `--ink`, `--accent`, `--muted`, `--accent-dim`, `--font-display`, `--font-data`).

### Anti-monoculture

These are the defaults every LLM reaches for; pick something the brief actually calls for.

- **Banned fonts:** Inter, Inter Tight, Roboto, Open Sans, Noto Sans, Lato, Poppins, Outfit, Sora, Fraunces, Playfair Display, Cormorant Garamond, EB Garamond, Syne, Cinzel, Prata, Bodoni Moda, Nunito, Source Sans, PT Sans, Arimo.
- **Banned pairings:** Fraunces + JetBrains Mono, Inter + anything, Playfair + Lato.
- **Question these defaults:** gradient text, cyan-on-dark, pure `#000`/`#fff`, identical card grids, left-edge accent stripes, everything centered with equal weight.

Pick a real typeface pair with dramatic weight contrast (300 vs 900, not 400 vs 700). Video sizes: 60px+ headlines, 20px+ body, 16px+ labels.

## Step 3: Fill scenes: content + animation

**Gate:** every scene has visible content, at least 2 animation patterns from the patterns detail file, and mid-scene activity. No scene is a static slide.

### 3a. Scene content

Put text, images, and layout inside the existing `.scene-content` wrapper, with per-scene IDs (`s3-title`, `s3-sub`, …). Keep decoratives (glows, grain, vignette) **outside** `.scene-content`, directly inside the scene div.

### 3b. Entrance animations

In the timeline block marked for the scene, add `tl.from()` tweens animating FROM offscreen/invisible TO the CSS position, e.g. `tl.from("#s3-title", { y: 40, autoAlpha: 0, duration: 0.6, ease: "power3.out" }, 10.3)`. **Offset the first tween 0.1-0.3s into the scene**; zero-delay entrances feel like jump cuts.

### 3c. Mid-scene activity

This separates video from slides: every visible element must keep moving **after** its entrance. A still element on a still background is a JPEG with a progress bar.

| Element | Mid-scene motion |
| --- | --- |
| Stat / number | Counter animates 0 → target |
| SVG line / path | Draws itself (stroke draw) |
| Title / wordmark | Characters enter one by one |
| Logo / lockup | Breathing float (subtle vertical drift) |
| Chart / bars | Bars fill sequentially |
| Image / screenshot | Ken Burns: `tl.to(el, { scale: 1.03, duration: sceneLength, ease: "none" })` |
| Accent / highlight | Highlight sweep across text |
| Background glow | `tl.to(".glow", { opacity: 0.6, duration: 1.5, ease: "sine.inOut", yoyo: true, repeat: 1 })` |

Minimum per scene: entrance tweens plus at least one continuous motion (float, counter, zoom, or glow), within the 2-pattern gate above. Scenes with stats or charts should always use counter or bar-fill; they are the most engaging and easiest to implement.

### 3d. Scene duration

Adjust each scene's `data-duration` from the skeleton placeholders by reading time; the last readable element must finish entering by 50% of the scene.

| Display text | Min duration |
| --- | --- |
| No text (hero, icon) | 1.5-2s |
| 1-3 words (kicker, number) | 2-3s |
| 4-10 words (headline + subhead) | 3-4s |
| 11-20 words (sentence or two lines) | 4-6s |
| 21-35 words (paragraph) | 6-8s |
| 35+ words | Split into two scenes |

**Hard ceiling: 5s per scene** unless you name a specific reason (hero hold, cinematic push, long counter). When a duration changes, update `data-start` on subsequent scenes so windows tile end-to-end, and update the root `data-duration` to the total.

### Vary eases

Use at least 3 different eases per scene; don't default to `power2.out` on everything.

| Feeling | Ease | Duration |
| --- | --- | --- |
| Smooth | `power2.out` | 0.4-0.6s |
| Snappy | `power4.out` | 0.2-0.3s |
| Bouncy | `back.out(1.6)` | 0.3-0.5s |
| Dramatic | `expo.out` | 0.3-0.5s |
| Dreamy | `sine.inOut` | 0.5-0.8s |
| Mechanical | `steps(5)` | 0.3-0.5s |

## Step 4: Transitions

In professional video ~95% of scene changes are **hard cuts**. Effect transitions are reserved for 2-3 key moments (hero reveal, energy shift, CTA landing); a shader on every cut is bolding every word. Skeletons pre-wire shader transitions at key moments and hard cuts elsewhere (A: one at the midpoint; B: three), giving cut-cut-SHADER-cut rhythm. A 6-8 scene video generally wants **2 shader transitions**, the rest hard cuts; Skeleton A's single midpoint shader is the deliberate exception for a 15s reel.

- **Hard cut (default):** no transition code. Scene N disappears, N+1 appears; the new scene's entrances do the visual work.
- **Shader transition:** HyperShader captures both scenes as textures and composites them pixel-by-pixel via WebGL. Use for hero reveal/product unveil, major energy shift or act break, CTA/final brand moment, and moments the music punctuates. Use hard cuts for connective scenes, rapid-fire lists or stats, 3+ consecutive quick changes, and fast pacing.

**Shader names (14):** `domain-warp`, `ridged-burn`, `whip-pan`, `sdf-iris`, `ripple-waves`, `gravitational-lens`, `cinematic-zoom`, `chromatic-split`, `swirl-vortex`, `thermal-distortion`, `flash-through-white`, `cross-warp-morph`, `light-leak`, `glitch`.

**Match energy:** calm/editorial → `cross-warp-morph`, `light-leak`, `domain-warp`; medium/professional → `cinematic-zoom`, `whip-pan`, `sdf-iris`; high/aggressive → `glitch`, `chromatic-split`, `ridged-burn`; ethereal/mysterious → `gravitational-lens`, `ripple-waves`, `swirl-vortex`.

When scene durations change, recalculate `transition.time = scene_boundary - (transition.duration / 2)` (boundary 8s, duration 0.5s → `time: 7.75`). **Minimum transition duration 0.3s; sweet spot 0.5s.**

### Anchors, visibility, and the two invisible-scene bugs

Only **anchor scenes** (bracketing shader transitions) are listed in `HyperShader.init()`; they use `style="opacity:0;"` because HyperShader manages their opacity. Non-anchor scenes use `style="visibility:hidden;"`; scene 1 has no inline style (visible from t=0).

1. **Non-anchor scenes need explicit `tl.set` toggles**, or child animations play inside an invisible parent. Every non-anchor scene gets `tl.set("#sN", { autoAlpha: 1 }, <data-start>)` and `tl.set("#sN", { autoAlpha: 0 }, <data-start + data-duration>)`; scene 1 gets only the hide at its end. Anchor scenes get **no** autoAlpha toggles. Update toggles whenever scenes are added or removed.
2. **The first anchor scene in each shader group needs `tl.set("#sN", { opacity: 1 }, <start-time>)`.** HyperShader browser mode does not auto-show it; without this it stays at `opacity:0` for its whole window.

Use **`autoAlpha`, never `visibility`**, in toggles: when a shader fires, HyperShader blanks ALL `.scene` elements to `opacity:0`. A visibility-only toggle then leaves the scene `visibility:visible` but `opacity:0`; `autoAlpha` sets both properties and overrides the blanket reset.

Example, 8 scenes with shaders at s4→s5 and s7→s8: anchors s4, s5, s7, s8 (`opacity:0`, in the HyperShader `scenes` array); non-anchors s1, s2, s3, s6 (`visibility:hidden`, explicit toggles).

### Adding or removing a shader transition

Add: put both scene IDs in the `scenes` array, add a transition object, change both scenes from `visibility:hidden` to `opacity:0`. Invariant: `scenes.length === transitions.length + 1`. Remove: take the IDs out of `scenes` (unless they anchor another transition), remove the transition, change affected scenes back to `visibility:hidden`.

**BANNED: invisible bridge transitions.** Never pad with `flash-through-white` at 0.01s.

## Step 5: Verify the preview + deliver

**Gate:** preview plays start to finish, all scenes visible, no blinking, text readable. Scrub every scene and check: scene 1 appears immediately; shader transitions fire cleanly; text is readable against its background; every scene has motion during its hold; animations play in the correct order.

### Troubleshooting: preview is black or a scene is missing

| Symptom | Cause | Fix |
| --- | --- | --- |
| All black | Runtime missing or wrong order | GSAP must load before the runtime in `<head>` |
| All black | `__timelines` key ≠ `data-composition-id` | Both must be `"main"` |
| All black | Token not forwarded in preview.html | `location.search` must be appended to src |
| Scene doesn't appear | Wrong `data-start` / `data-duration` | Scene windows must tile end-to-end |
| Blink before transition | Exit animation before shader fires | Remove exit tweens; the shader IS the exit |
| Blink before transition | Transition duration < 0.3s | Increase to 0.5s |
| Seeking backwards shows blank | Async capture race in HyperShader browser mode | Known bug; forward seek usually works. Download and use `npx hyperframes preview` locally for reliable scrubbing |
| Middle scene invisible | First shader anchor not shown | Add `tl.set("#sN", { opacity: 1 }, startTime)` for the first anchor in each group |
| Middle scene invisible | Non-anchor toggles `visibility`, not `autoAlpha` | Switch to autoAlpha at start/end; the shader blanket reset poisons opacity |

### Deliver

Provide `index.html`, `preview.html`, `README.md`, and `DESIGN.md`. `preview.html` and `README.md` come from the skeleton; don't modify `preview.html`. Generate `DESIGN.md` from your `:root` custom properties.

In your final message tell the user: **(1) what you built** (scene count, duration, visual identity, shaders used); **(2) what to do next** (download the ZIP, run `npx hyperframes preview` locally for reliable playback); **(3) what to refine in Claude Code**, specifically per scene (not "refine in Claude Code" but "scene 4's counter could be smoother with a longer duration, and scene 6 would benefit from a breathing float on the logo"); **(4) caveats** (placeholder assets, unverified stats, elements inspired by a real brand).

## Rules you cannot break

The skeleton handles most structural rules; these runtime rules it cannot enforce.

**Determinism (non-negotiable):** no `Math.random()` (seeded PRNG only), no `Date.now()` / `performance.now()` (hard-coded timing or `tl.time()` in `onUpdate`), no `setInterval` / `setTimeout` (timeline tweens + `onUpdate`), no `repeat: -1` without a finite root `data-duration` that export clips to (or compute `repeat: Math.max(0, Math.floor(duration / cycle) - 1)`), no `stagger: { from: "random" }` (use `"start"` / `"center"` / `"end"`), no async timeline construction (synchronous at page load).

**Media:** never `video.play()` / `audio.play()` (framework owns playback); `<video>` with sound gets `data-has-audio="true"` and no `muted`; music, voiceover, or replacement audio goes in a separate `<audio>` element; silent footage and b-roll are `muted`; no base64 media (file reference or HTTPS URL); no placeholder URLs such as placehold.co (real assets only).

**Animation:** no exit tweens before a shader transition (the shader IS the exit; content stays visible); no `tl.set` / `tl.to` on scene containers beyond the required visibility toggles and first-anchor show above (HyperShader owns scene opacity); no `requestAnimationFrame` (GSAP tweens); no template literals in selectors (hardcoded strings); no CSS `transform` for centering (flexbox on a wrapper); no SVG-filter `data:image/svg+xml` grain, which taints html2canvas in Safari and breaks shader transitions in Claude Design's cross-origin iframe (use the CSS radial-gradient grain in the patterns detail file); animate `autoAlpha`, not `visibility` / `display`.

### Self-review checklist

Run before delivering, checking actual code, not assumptions.

**Structural (must pass; Claude Code can't fix these easily):** every scene has `class="scene clip"` plus all data attributes and a `.scene-content` wrapper; anchors `style="opacity:0;"`, non-anchors `style="visibility:hidden;"`; every non-anchor has autoAlpha `tl.set` at start and end; first anchor in each shader group has `tl.set("#sN", { opacity: 1 }, startTime)`; scene windows tile end-to-end with no gaps; shader boundary inside its window (`time < boundary < time + duration`); no transition under 0.3s; no exit tweens except on the final scene; no `Date.now()`, unseeded `Math.random()`, or `repeat: -1` without finite root `data-duration`; no SVG-filter data URLs as `background-image`; `window.__timelines["main"] = tl` matches `data-composition-id`.

**Brand + content (your core job):** colors match the brief/attachments exactly; no banned fonts; font minimums 60/20/16px; `font-variant-numeric: tabular-nums` on number columns; every scene has meaningful content, not placeholder text; scene count and durations match the video type.

**Animation baseline (Claude Code will polish):** every scene has at least one entrance tween (`tl.from`); every scene over 4s has mid-scene activity (float, counter, glow); no scene is completely static; scene text is readable in the time allowed.

## References (fetch only when needed)

Everything critical is inlined above or in the detail files; these are for edge cases.

- Core composition contract (data attributes, sub-comp wiring): https://github.com/heygen-com/hyperframes/blob/main/skills/hyperframes/SKILL.md
- Motion and transitions (timings, eases, cuts, title entrances): https://github.com/heygen-com/hyperframes/blob/main/skills/hyperframes/references/motion.md
- Look (colours, type, presets, frame.md): https://github.com/heygen-com/hyperframes/blob/main/skills/hyperframes/references/look.md
- Captions synced to audio: https://github.com/heygen-com/hyperframes/blob/main/skills/hyperframes/references/captions.md
- Full docs: https://hyperframes.heygen.com/

## Detail Files

- `~/workspace/custom-skills/video/claude-design-hyperframes-skeletons.md`: universal `preview.html` and `README.md` templates plus Skeletons A (social reel) and B (launch teaser) as complete copyable HTML, and C (product explainer) and D (cinematic title) as variations. Open with `muse.read` at Step 2 when picking and copying a skeleton.
- `~/workspace/custom-skills/video/claude-design-hyperframes-patterns.md`: copy-paste animation patterns (counter, SVG stroke draw, character stagger, breathing float, bar chart fill, orbit, highlight sweep, CSS grain). Open with `muse.read` at Step 3 when filling entrances and mid-scene activity.
