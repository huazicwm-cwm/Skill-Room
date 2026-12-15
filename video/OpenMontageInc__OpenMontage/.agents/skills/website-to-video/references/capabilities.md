# HyperFrames — Capabilities Inventory

What HyperFrames can do, synthesized from direct source reads of all 7 packages, 16 skills, and the full registry. This file is the WHAT; `techniques.md` is the HOW (working code). Full tables and name lists live in the detail files at the end — open one only when a storyboard beat needs that capability.

You are NOT limited to what was captured from the website. You can create shaders from scratch, search for and download registry blocks, build Three.js scenes, write custom WebGL effects, use any web API — anything a browser can render.

## Essential rules

- **Deterministic:** no `Math.random()`, no `Date.now()` / `new Date()`, no `setTimeout` / `setInterval` in timeline construction, no `requestAnimationFrame`, no `repeat: -1` (calculate exact repeats: `Math.ceil(duration / cycleDuration) - 1`; seeded PRNGs, mulberry32 is the pattern in skills). The render engine seeks to exact timestamps.
- **Callbacks:** `onComplete` / `onStart` / `onRepeat` are not fired by the engine, so never rely on them (the linter does not ban them; it only catches the determinism violations above). Exception: `onUpdate` and `tl.call()` ARE supported and required for canvas/WebGL rendering, character-by-character typing, and counters.
- **Timeline contract:** `gsap.timeline({ paused: true })` registered synchronously on `window.__timelines["<composition-id>"]` (no async/await/setTimeout). Duration comes from `data-duration` on the root, not GSAP length. Looping is handled by `<hyperframes-player>`, not GSAP. No `gsap.set` on clips from later scenes — use `tl.set(selector, vars, position)`.
- **Sub-compositions:** external `.html` files via `data-composition-src`, or inline `<template id="<id>-template">`. Auto-nested timelines, scoped CSS, scoped scripts, variable inheritance.
- **Linter:** 60+ rules. Run `npx hyperframes lint` before render. Catches missing timelines, overlapping clips, broken paths, GSAP errors, non-deterministic code.

## Composition fundamentals

- **Root:** `data-composition-id`, `data-start`, `data-duration`, `data-width`, `data-height`, `data-composition-src`, `data-composition-duration`, `data-composition-variables` (JSON), `data-variable-values` (override).
- **Every clip:** `id`, `data-start`, `data-duration`, `data-track-index`, `class="clip"`, optional `data-media-start`, `data-volume`, `data-playback-start`.
- The parser also reads `data-type`, `data-end`, `data-keyframes`, position/style attributes, `data-layer` (deprecated for timeline, used for audio mixer layers), and resolution attributes — full list in the runtime detail file.
- Master clock (TransportClock + WebAudioTransport) drives the timeline via `tl.totalTime(t, false)` or `tl.seek(t, false)`; the framework auto-nests sub-comp timelines; the clock can clamp at composition end.
- **Resolutions:** 1920×1080 default, 1080×1920 portrait, 1080×1080 square, 4K, 1440×2560, plus `--resolution` CLI flag (`normalizeResolutionFlag`).

## Animation engines — 6 deterministic frame adapters

Each adapter implements `discover()` / `seek({time})` / `pause` / `play?` / `revert`. Full load URLs and mechanics are in the runtime detail file.

- **GSAP** — primary timeline, tweens on `window.__timelines[<id>]`. Plugins work if loaded and tweens sit on the registered paused timeline: TextPlugin, MotionPathPlugin, CustomEase, ScrollTrigger (producer injects its CDN automatically when needed), Flip, SplitText, Draggable, Inertia, Observer, ScrambleText, CustomWiggle, CustomBounce, ScrollSmoother, GSDevTools. HyperFrames does NOT patch THREE.Clock (uses `__hfThreeTime`).
- **Anime.js v4** — instances pushed to `window.__hfAnime`; adapter converts composition seconds to ms.
- **CSS animations** — any element with computed `animation-name` from declarative `@keyframes`; falls back to negative `animation-delay` when WAAPI is unavailable.
- **WAAPI** — all Animation objects via `element.animate()` / `document.getAnimations()`.
- **Lottie** — `window.__hfLottie`; lottie-web and dotlottie-web.
- **Three.js** — `window.__hfThreeTime` plus `CustomEvent("hf-seek", {detail:{time}})`; the composition's render loop listens and derives every frame from `time` (e.g. `mixer.setTime(time)`), never RAF or `Date.now()`. Full 3D: AnimationMixer, custom GLSL, post-processing, GLTF models, lights, cameras, materials. Load: `import * as THREE from "https://cdn.jsdelivr.net/npm/three@0.181.2/+esm"`.

## Transitions

**Shader transitions (14 WebGL, `@hyperframes/shader-transitions`):** domain-warp, ridged-burn, whip-pan, sdf-iris, ripple-waves, gravitational-lens, cinematic-zoom, chromatic-split, swirl-vortex, thermal-distortion, flash-through-white, cross-warp-morph, light-leak, glitch. All share uniforms `u_from`, `u_to`, `u_progress`, `u_resolution`, `u_accent`, `u_accent_dark`, `u_accent_bright`, and custom GLSL shaders from scratch work with the same uniforms. Per-shader visuals are in the transitions detail file. Two cautions: flash-through-white is a visible white flash, NOT a neutral default — use only when the brand calls for it; light-leak has a hard-coded leak anchor.

```js
HyperShader.init({
  bgColor: "#0b0f14", accentColor: "#f59e42",
  scenes: ["scene1", "scene2"],
  transitions: [{ time: 3, shader: "sdf-iris", duration: 0.65, ease: "power2.inOut" }],
  timeline: gsap.timeline({ paused: true }), compositionId: "main", previewCaptureFps: 30,
});
```

Probe with `isHtmlInCanvasCaptureSupported()`; tune via `?__hf_shader_capture_scale=` (0.25–1) and `?__hf_shader_loading=` (internal|player|none). PNG snapshots cache in IndexedDB, max 2 textured transitions live at once; on capture failure it falls back to a smoothstep opacity tween; engine mode skips GL/capture when `window.__HF_VIRTUAL_TIME__` is set.

**CSS scene transitions (30+ named patterns, GSAP-driven):** push/slide, scale/zoom, radial/clip, 3D flip, blur, dissolve, cover/blinds, light leak/burn, distortion/glitch, mechanical/shutter, grid dissolve, destruction/burn, VHS/gravity/morph — documented across 14 category files under `skills/hyperframes/references/transitions/`. **Never mix CSS and shader transitions in the same composition.** Rejected patterns (don't use): star iris, tilt-shift, lens flare. Timing presets: snappy 0.2s power4.inOut, smooth 0.4s power2.inOut, gentle 0.6s sine.inOut, dramatic 0.5s power3.in→out, instant 0.15s expo.inOut, luxe 0.7s power1.inOut. Full pattern list in the transitions detail file.

## Visual effects, captions, audio-reactive

- **Text markers:** highlight (bar wipes behind text), circle (hand-drawn ring), burst (12 radial spikes), scribble (wavy SVG underline), sketchout (cross-hatch x-out).
- **Grain:** `grain-overlay` registry component (SVG feTurbulence, default opacity 0.15), or the preferred layered radial-gradient grain (no SVG, no canvas-taint, fast everywhere).
- **Light/film:** light leak overlays, overexposure burn (`brightness()` ramp + flash), film burn (amber/orange/red radials), vignette, paper texture (in `registry/examples/warm-grain/`), shimmer sweep, radial glow backgrounds.
- **Captions:** per-word karaoke highlight is the baseline at every energy level; intensity tiers from accent + glow + 15% scale (high) to 3% scale (low); exits by energy (scatter, drop, collapse, fade+slide, fade); tone mappings (scale-pop, fade+slide, typewriter, bounce, elastic, word-by-word). Per-word styling triggers: brand/product names, ALL CAPS, numbers/stats, emotional keywords, CTAs, marker modes. Timing sources: word-level JSON from `hyperframes transcribe` (local whisper.cpp), OpenAI/Groq `verbose_json`, manually authored JSON, or the tts→transcribe chain; SRT/VTT are phrase-level only. Position landscape bottom 80–120px centered, portrait ~600–700px from bottom; size dynamically with `window.__hyperframes.fitTextFontSize(...)`. Caption glow goes on active words only, never parents.
- **Audio-reactive:** pre-extracted only, no Web Audio at render time. `window.AUDIO_DATA = { fps, totalFrames, frames: [{ bands: [...] }] }`, bands normalized 0–1 across the track, index 0 = bass. Mappings: bass→scale pulse, mid→borderRadius/width, treble→textShadow/boxShadow glow, overall amplitude→opacity/y/backgroundColor; any GSAP-tweenable property works (clipPath, filter, SVG attrs, CSS variables). Extract with `python3 .../extract-audio-data.py audio.mp3 --fps 30 --bands 8`. Banned: EQ bars, spectrum UI, generic waveforms, note clip-art, generic particles, rainbow cycling, white strobe on beats, abstract pulsing orbs.

Marker implementations, caption tables, and band ranges are in the transitions detail file.

## HTML-in-canvas, SVG, canvas, variable fonts

- **HTML-in-canvas:** Chrome's experimental `layoutSubtree` + `drawElementImage` rasterizes live DOM into canvas (feature-detect with `isHtmlInCanvasCaptureSupported()`). Shader transitions use it for scene textures; combined with Three.js as `CanvasTexture` + post-processing. Patterns: HTML on a Three.js plane (displacement, distortion, liquid sim), HTML in shaders, recursive HTML-in-canvas-in-shader-in-HTML. Experimental VFX blocks built on it: `vfx-iphone-device` (GLTF iPhone + MacBook with HTML screens), `vfx-liquid-background`, `vfx-liquid-glass`, `vfx-magnetic`, `vfx-portal`, `vfx-shatter`, `vfx-text-cursor`. Patterns doc: `skills/hyperframes/references/html-in-canvas-patterns.md`.
- **Authored techniques** (from `techniques.md`): SVG path drawing (`strokeDasharray` + `getTotalLength()` + GSAP stroke offset), Canvas 2D procedural art (seeded hash + `tl.to` proxy `{time}` onUpdate), CSS 3D card (`rotationY` + `perspective: 900`), per-word kinetic type (timings array, sliding decay), variable font axes (CSS vars → `font-variation-settings`), character typing (`tl.call` mutation + `steps(1)` cursor blink), velocity-matched cuts, MotionPathPlugin.

## Media: video, audio, TTS

- **Video:** `<video muted playsinline data-start data-duration data-track-index src>`. At render, frames are extracted with FFmpeg and injected (videoFrameInjector) instead of unreliable headless playback. The linter forbids `<video>` carrying audio — split into separate `<video muted>` + `<audio>`. HDR video: PQ/HLG detection + x265 with mastering metadata.
- **Audio mixer:** multiple `<audio>` tracks mixed with `amix normalize=0`, per-track delay and volume, master audioGain; output AAC 192kbps.
- **TTS (Kokoro-82M, local, no API key):** 54 voices across 9 languages (American/British English, Spanish, French, Hindi, Italian, Japanese, Brazilian Portuguese, Mandarin; non-English needs system espeak-ng). Default voice `af_heart`, speed 0.1–3.0, WAV output, no pitch/volume CLI flags.
- **Transcription:** whisper.cpp models tiny→large-v3 (default small), Groq whisper-large-v3, OpenAI whisper-1 `verbose_json`; imports SRT/VTT/JSON; quality gates for music tokens and garbage, retry with medium.en.
- **Background removal:** u2net ONNX, devices auto/cpu/coreml/cuda, quality fast/balanced/best, outputs transparent WebM / ProRes MOV / PNG sequence, optional dual foreground+background output.

Voice prefixes, model lists, and element examples are in the runtime detail file.

## Registry — 51 blocks + 4 components + 8 examples

Install blocks/components with `npx hyperframes add <name>`, examples with `hyperframes init <dir> --example <name>`. Categories: social overlays (8: instagram/tiktok follow, yt-lower-third, x/reddit post, spotify-card, macos-notification, blue-sweater-intro-video), showcases (5), data viz (2: data-chart, flowchart), logo-outro, 3D/VFX (8 incl. ui-3d-reveal and the vfx-* blocks above), single shader transitions (14, one block per shader), transition galleries (13). Components: grain-overlay, shimmer-sweep, grid-pixelate-wipe, texture-mask-text (66 mask PNGs). Examples: warm-grain, play-mode, swiss-grid, vignelli, decision-tree, kinetic-type, product-promo, nyt-graph. Every block name is in the registry detail file.

## CLI, linter, player, engine, studio

- **CLI (25 commands):** `init`, `add`, `catalog`, `play` (port 3003), `preview` (Studio, port 3002), `publish` (returns hyperframes.dev URL), `render`, `lint`, `validate` (headless Chrome + contrast), `inspect`/`layout`, `info`, `compositions`, `benchmark`, `browser`, `remove-background`, `transcribe`, `tts`, `docs`, `doctor`, `upgrade`, `skills`, `telemetry`, `snapshot`, `capture`. `hyperframes capture <url>` grabs site assets, screenshots, and design tokens (Puppeteer + optional Gemini vision) and detects libraries on the site (GSAP, Three.js, Lottie, Anime.js, PixiJS, Babylon.js, Rive, Matter.js, Lenis, Framer Motion, Tailwind, WebGL) — its outputs feed the website-to-video workflow. Flags for every command are in the registry detail file.
- **Render:** MP4 / WebM / MOV / PNG sequence; `--fps` 24/30/60, `--quality` draft/standard/high, `--crf` (mutually exclusive with `--video-bitrate`), `--gpu` (NVENC/VideoToolbox/VAAPI/QSV), `--browser-gpu`, `--workers`, `--max-concurrent-renders` 1–10, `--resolution`, `--docker`, `--hdr`/`--sdr`, `--variables` / `--variables-file` / `--strict-variables`. HDR is PQ/HLG with transparency via ProRes MOV / WebM / PNG. Engine internals (frame capture, video frame injector, chunk/streaming encoders, HDR compositing, layer compositor, parallel coordinator) are in the runtime detail file.
- **Linter:** 60+ rules across core, media, gsap, captions, composition, adapters, textures, fonts, plus async URL HEAD checks. Catches e.g. duplicate media ids, unmuted video, base64 media, overlapping tweens, exits without hard kill, Google Fonts imports (use `@font-face`). Rule-by-rule table in the registry detail file.
- **Player:** `<hyperframes-player>` web component with `seek(t)` / `play()` / `pause()`, 11 events, parent media mirror with drift correction, and runtime auto-inject when timelines exist but `__hf`/`__player` are missing. Attributes and events in the runtime detail file.
- **Studio:** in-browser NLE — timeline with drag/resize/track reassignment, asset browser, render queue, lint modal, caption editor with word-level sync, element picker. Built with Tailwind v3 (compositions use the Tailwind v4 browser runtime).

## Variables and sub-compositions

Typed runtime variables declared on the root: `data-composition-variables='[{"name":"brand","type":"string","default":"Stripe"},{"name":"primary","type":"color","default":"#635BFF"},{"name":"duration","type":"number","default":15},{"name":"darkMode","type":"boolean","default":false},{"name":"layout","type":"enum","options":["hero","split","stacked"]}]'`. Read with `window.__hyperframes.getVariables()`; override at render with `--variables` / `--variables-file`; `--strict-variables` errors on unused/mismatched; `validateVariables()` checks values against declarations.

Each sub-composition has its own `data-composition-id` and `window.__timelines[<id>]`, auto-nests into the root timeline, scopes CSS via `[data-composition-id="<id>"]` and wraps its scripts, and merges `data-variable-values` with its defaults into `window.__hfVariablesByComp[<id>]`. External scripts load with a timeout; failures emit `external_composition_load_failed` / `external_composition_script_load_issue` diagnostics.

## Global runtime APIs

Key `window.*` globals: `__hyperframes` (`fitTextFontSize`, `getVariables`), `__timelines`, `__player`, `__clipManifest`, `__playerReady`, `__renderReady`, `__HF_VIRTUAL_TIME__` (render mode; shader transitions switch paths), `__hfThreeTime`, `__hfAnime`, `__hfLottie`, `__hfVariables`, `__hfVariablesByComp`, `__hf.transitions` (shader metadata for HDR-aware compositing), `__tailwindReady`, before/after timeline and render hooks, and library globals `gsap`, `THREE`, `anime`, `lottie`. Control bridge actions: play, pause, seek, set-muted, set-playback-rate, enable/disable-pick-mode, set-volume, set-media-output-muted. Full table in the runtime detail file.

## Skills, references, docs

16 skills: hyperframes, hyperframes-cli, hyperframes-media, hyperframes-registry, hyperframes-contrast, hyperframes-animation-map, website-to-video, remotion-to-hyperframes, gsap, animejs, css-animations, waapi, lottie, three, tailwind, contribute-catalog.

References under `skills/hyperframes/references/` cover transitions, css-patterns, dynamic-techniques, motion-principles, typography (banned-font list), narration, captions, audio-reactive, transcript-guide, techniques, beat-direction, design-picker, prompt-expansion, video-composition, html-in-canvas-patterns, text-effects (24 named effects; specs live in the upstream `pixel-point/animate-text` skill), and visual-styles (8 named styles via the `visual-style` skill). Docs: 27 mdx pages under `docs/guides/` and `docs/packages/` (rendering, HDR, performance, prompting, troubleshooting, cli/core/engine/player/producer/studio, etc.). Full inventories in the runtime detail file.

## Detail Files

- `~/workspace/custom-skills/video/hyperframes-capabilities-transitions-effects.md` — the 14 shaders one by one, all CSS transition patterns by category, marker implementations, caption tables (sources, exits, tone mappings), audio-reactive data/mappings, HTML-in-canvas patterns, authored-technique mechanisms. Open when a beat needs a specific transition, effect, caption style, or audio mapping.
- `~/workspace/custom-skills/video/hyperframes-capabilities-registry-cli-linter.md` — every registry block/component/example name, every CLI command with its flags, website-capture library detection, and the linter rules by file. Open before installing a block, running an unfamiliar CLI command, or fixing a lint failure.
- `~/workspace/custom-skills/video/hyperframes-capabilities-runtime.md` — full data-attribute list, adapter load URLs and mechanics, media/TTS/transcription specifics, player attributes/events, engine and producer internals, Studio components, globals table, and the skills/references/docs inventories. Open when wiring a composition, adapter, player, or render pipeline detail.
