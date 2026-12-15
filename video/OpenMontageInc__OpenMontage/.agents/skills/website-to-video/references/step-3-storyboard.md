# Step 3: Storyboard + Script

Concept-first: **message → narrative arc → beats serving the arc → assets and techniques per beat.** Never start from the asset inventory ("we have screenshots, let's build a slideshow"). Captured assets — real logo, illustrations, hero art, gradients — make it feel like _this_ brand, not a generic template: the signature visual can carry a beat, other assets accent composed beats, product UI is composed with real data. Narrow no-go: a product-UI screenshot as load-bearing content.

The storyboard is the creative north star — mood, camera, animation, transitions, assets, appearance, sound per beat, briefing a motion designer who has never seen the website. Incorporate specific user requests ("a 3D MacBook reveal" goes in); "surprise me" means ambitious within the style direction. Save as `STORYBOARD.md` in the project directory, production file tree at the bottom (Detail Files).

## Before writing beats

- **DESIGN.md** — palette, fonts, components, Do's/Don'ts; "white with purple accent" means light scenes, not dark moody ones. Plus [video-composition.md](../../hyperframes/references/video-composition.md) guardrails (density, color, scale, frame); DESIGN.md is brand truth, not layout spec.
- **The capture** — read `capture/extracted/asset-descriptions.md`, then run the required asset audit (below) over every contact-sheet page.
- **[capabilities.md](capabilities.md)** and **[techniques.md](../../hyperframes/references/techniques.md)** — technique inventory and implementation patterns. These are starting points to adapt, not templates to copy.
- **[text-effects.md](../../hyperframes/references/text-effects.md)** — named text effects; every headline, label, and copy element gets a specific effect ID, never a generic "fades in."
- **Installed blocks** — run the capabilities discovery commands and paste output into `STORYBOARD.md` below Global Direction (commands and shader naming in Detail Files).

**Would research improve this video?** Research for a competitive market (competitor presentation, industry visual language, trends), a little-known company (reviews, press, users, history), a field-specific ask (a fintech launch benefits from how Stripe, Ramp, and Mercury position visually), or real-world data not on the site. Skip for a straightforward reel/social ad, very specific user direction, or a site holding all context. Two minutes of search is often the generic-vs-market-literate edge.

## First decision: CONCEPT

Before pacing or beats, write the concept block at the top of `STORYBOARD.md`, carrying forward Step 2's brief:

```markdown
**Message:** [the ONE thing this video must communicate — one sentence]
**Arc:** [Problem→Solution / Reveal / Demonstration / Vibe / Comparison — and a one-sentence shape of how it unfolds]
**Audience:** [who's watching, where — TikTok scrollers, LinkedIn viewers, embedded on landing page]
**Brand voice:** [confident / playful / clinical / urgent / premium — pulled from DESIGN.md]
**Why this matters now:** [GTM context if relevant — launch, feature ship, brand reposition, ongoing demo]
```

A blank row means go back to the brief; "show the kanban" is not a message. Single-sentence test: _"What makes this different from a generic [video type] for any [industry] brand?"_ Unanswerable from the rows = sharpen before pacing or beats.

## Second decision: PACING

Pacing serves the concept and determines beat count, beat duration, and architecture. Map the message, arc, and Step 2 style direction to one row, and write the choice at the top of `STORYBOARD.md` (e.g. `**Pacing: Fast** — 12 beats, stacked divs, hard cuts.`):

| User says                                                   | Pacing       | Beats | Beat duration | Architecture                                               |
| ----------------------------------------------------------- | ------------ | ----- | ------------- | ---------------------------------------------------------- |
| "fast", "punchy", "rapid cuts", "energetic", "social ad"    | **Fast**     | 8–15  | 0.7–1.8s      | Single-file stacked beats, hard cuts                       |
| "demo", "walkthrough", "product tour", "show features"      | **Moderate** | 4–6   | 3–5s          | Sub-compositions, CSS crossfades                           |
| "cinematic", "premium", "slow", "let it breathe", "elegant" | **Slow**     | 3–4   | 5–8s          | Sub-compositions, long crossfades                          |
| "launch", "announcement", "story", "narrative"              | **Arc**      | 5–7   | varies        | Slow opener → building middle → fast peak → resolved close |

"Dark cinematic feel" is Slow; "rapid cuts, bold typography" is Fast. Don't default to Moderate against a clear signal.

## Global direction

After concept and pacing, `STORYBOARD.md` carries global settings:

```markdown
**Format:** 1920×1080
**Audio:** [TTS provider] voiceover + underscore + SFX
**VO direction:** [voice character — e.g. "mid-age male, calm confident delivery, Apple keynote register — economy of words, silence between sentences is a feature"]
**Narration start:** [e.g. 0.8s, after hero intro settles]
**Style basis:** DESIGN.md (brand colors, fonts, components from the captured site)
```

Decide VO start here, not Step 5: over the intro = urgency, after it settles = drama, music-only opening = third option; none is a default. Step 5 wires it as the audio `data-start`. Underscore, if used: mood, reference artists, swell/drop points (example in Detail Files).

Vary techniques per beat. Don't default to fade/scale/opacity — mix SVG path drawing, HTML-in-canvas, shaders, scrolling/movement effects, CSS 3D, typing, counters, canvas procedural art. Each beat is its own visual world, alive every frame, physical. Primitives combine freely: HTML/CSS, captured or hand-drawn SVG, WebGL/canvas, Three.js, captured illustration/photography, kinetic typography, captured Lottie; no rule maps intent to primitive.

## Asset audit (required, before beats)

Use captured assets, don't rebuild them from CSS; logo-only at the end is failure. Procedure, audit block, and table format are in Detail Files; governing rules:

- View every page of `capture/assets/contact-sheet-*.jpg` and `capture/assets/svgs/contact-sheet-*.jpg` cell by cell; name 5 assets per page (filename + what is pictured) in `STORYBOARD.md`. One-glance "viewing" has produced references to nonexistent assets and missed logos. Open the individual file when a thumbnail is too small; never decide from filenames/descriptions alone.
- Each candidate gets USE (it appears in the beat's HTML at build time) or SKIP with a one-sentence reason naming the storyboard moment that found no use for it. "Doesn't fit" is not a reason.
- Defaults, skippable only for a stated concept reason: brand mark in opener and closer (skip for a deliberate delayed reveal or redundancy against hero art), and the signature visual — gradient, hero illustration/photograph, UI mark, wordmark animation, color combination, whatever reads as "that's them" (found during Step 0) — somewhere, carrying a beat where the concept allows. Naming 5+ hero candidates and using none without such a reason is the failure this gate catches.
- Forbidden: SKIP for everything but the logo without per-asset justification; rebuilding a diagram in CSS when the brand's own SVG sits in `capture/assets/`; placing contact sheets or scroll screenshots in the video (grid labels and raw captures are for browsing, not compositions).
- Product UI — dashboards, kanban, chat, terminal, file tree, calendar, pricing cards — is usually SKIP: compose it from divs with the brand's real project names, metrics, and copy, never screenshot placeholder labels.

Assets serve concept-defined beats; they don't seed them. Wanting to add a beat _because_ an asset would look cool means the asset is storyboarding — rewrite that beat from the message.

## Technique-pick checklist (before beat copy)

Name **2–4 techniques** per beat from [capabilities.md](capabilities.md) / [techniques.md](../../hyperframes/references/techniques.md), by name and section. One technique = slideshow frame; can't name two, redesign. **Customize is the deliverable** — brand colors, real content, narration-sync. Generic UI with no techniques or brand data is lazy thinking (example in Detail Files).

Two planning decisions also happen here, not in Step 5:

- **HTML-in-Canvas.** Name which beats earn it vs standard GSAP; no API details here (uses in Detail Files).
- **SFX.** From the manifest, assign specific files to exact moments (file, time, volume, trigger); Step 5 makes no SFX decisions. Most beats: zero; typically ≤1, more only for distinct punctuation; never on shader transitions; under narration volume 0.2–0.3 max (no ducking). Placement by sound type is in Detail Files.

Architecture constrains promises: sub-composition beats are independent files (`compositions/beat-N.html`) sharing no state, WebGL, Three.js, or DOM; Fast's stacked file keeps the same per-beat self-containment. No persistent elements or shared 3D scenes — continuity means each beat recreates the element at the same position/rotation. Shader transitions sit between beats in `index.html`, never inside one. Device mockups use the `vfx-iphone-device` block; never hand-code a Three.js device scene (Detail Files).

## Per-beat direction

Each beat is a shot and a world, not a layout or page: camera and viewer experience before CSS, concept (its idea given previous/next beats) before technique or feature list.

### Shot grammar (required for every beat)

Declare the shot type in the beat's first line:

| Shot                  | Use for                                                                 | Frame contains                                                        |
| --------------------- | ----------------------------------------------------------------------- | --------------------------------------------------------------------- |
| **Extreme close-up**  | one card / number / character / cursor / button as the whole subject    | one element fills 60–90% of frame, rest blurred or absent             |
| **Close-up**          | a small UI region — one column, a card stack, a chart, a code block     | subject 40–60% of frame, depth-layered context behind                 |
| **Medium**            | a UI section — kanban with 3 columns, chat with 3 messages, 2–3 panels | subject 60–80% of frame, nearby UI bleeding in at the edges           |
| **Wide**              | full UI assembly, only when the whole thing is the point                | full UI at 70–90% scale with deliberate negative space                |
| **Over-the-shoulder** | viewer behind the user — cursor, hands, or device in foreground         | foreground bottom 1/3, UI upper 2/3 with parallax depth               |
| **Dutch angle**       | tension, urgency, "something's off"                                     | frame tilted 4–8°, composed to feel unstable                          |

All-wide framing looks like a screenshot in CSS. Most product-demo videos are mostly close-up and extreme close-up, about 20% medium, wide rare (~10%) as the establishing shot.

Every beat needs ≥1 camera move — camera through the scene, not elements entering then sitting: **dolly in** (1.0 → 1.08, slight drift), **dolly out** (1.15 → 1.0), **push** (1.0 → 1.05, ~0.5s power3.out, key moment), **parallax pan**, **orbit**, **rack focus** (blur shifts between elements). No camera move = webpage with entrance animations.

Every beat specifies shot type; camera move, start, duration; depth (foreground/midground/background parallax); magnitudes that read at video scale (30px+, scale ≥0.05, opacity ≥0.5); purpose — what the viewer feels/notices. Sizes as frame-fill %, not pixels.

Forbidden patterns, the video-as-webpage failures:

- macOS/browser window chrome (traffic-light dots, URL bars, tabs, breadcrumbs) unless the chrome itself is the subject
- Sidebars, navigation rails, page headers and footers, unless navigation is the beat's concept
- A centered card/panel with 60–120px margin on all sides — videos use the full frame and meaningful negative space
- "Hold with breathing" micro-animation (y ±1–2px, scale 1.01) — invisible at video resolution, motion pretended rather than present
- Settled holds longer than 1.5s with no camera or compositional change — add dolly, parallax, or new sub-elements entering mid-beat
- Hover-state demonstrations — show BEFORE and AFTER as discrete frames
- Tooltips and modal cards "for context" — communicate through visual language, not popup hint text

Motion verb per element, from the concept: **impact** SLAMS/CRASHES/PUNCHES/DROPS/SHATTERS; **directional** SLIDES/PUSHES/WIPES/CUTS; **reveals** DRAWS/FILLS/GROWS/ASSEMBLES/COUNTS UP; **organic** FLOATS/DRIFTS/BREATHES/PULSES/ORBITS; **mechanical** TYPES ON/CLICKS/LOCKS IN/SNAPS/STEPS. Feel precise enough to pick easing ("snappy overshoot" = back.out, "slow heavy drift" = power1.inOut).

### Rhythm, transitions, opener, closer

Declare rhythm first (fast-fast-SLOW-fast-SHADER-hold), from brand/content. Transitions: shader = hero/logo/wow; CSS crossfade = continuous/editorial; hard cut = rapid lists, percussive, comedy. 1–2 shaders per video (hero + CTA); mix by omitting `shader` on an entry.

Cut to narration: 22s audio = 24s video with 2s CTA hold, not 30s of dead silence. Opener hooks in 1.0–1.5s even when cinematic (flash, shader bloom, logo strike, kinetic type, particles) to beat the scroll threshold — the most ambitious beat. Slow intros suit prestige trailers, not social or feed placements. Closer is not "logo + tagline": logo entrance as event (SVG draw, overshoot), continuous background motion, hold 2–3s after the last word.

### Beat fields

- **Concept** — what this scene represents relative to the previous and next; a specific idea and logic, not "show features."
- **VO cue** — the narration line over this beat, written with the whole narration's flow in mind.
- **Visual description** — camera language (pan, zoom, drift, settle), foreground/midground/background simultaneously. Captured asset as primary (logo, hero illustration/photograph, gradient): name it, frame-fill %, text placement vs safe zones; never center text blindly over busy UI.
- **Composition** — the load-bearing build for this brand and its audited assets, not from memory: markup structure, techniques (citing capabilities and techniques sections), key animation events, DESIGN.md colors, real product data, narration-sync moments.
- **Accents** — optional decoration, 0–1 most beats, 2–4 per video. One line: `capture/assets/<filename>`, position, opacity, treatment, motion (logo stamp, hero illustration behind kinetic type, gradient wash). Primary assets go under Composition. Blank when none; past the defaults, each must answer "more this brand, or filler?"
- **Text animations** — a specific effect ID from text-effects.md for every text element, varied by beat and mood. At build time the sub-agent loads `/animate-text` and implements each named effect's spec; no creative decisions remain at build time.
- **SFX** — specific files at exact times and volumes, per the rules above.
- **Beat timing** — transition-in time (0 for beat 1) and GSAP timeline duration (when the last tween ends), e.g. `Transition in at: 4.2s · GSAP duration: 5.5s`, which Step 5 wires as `data-start="4.2" data-duration="5.5"`.
- **Animation sequence** — events across the whole beat (new elements, transformations, drift, sub-moments). First-2-seconds-only leaves dead air; nothing unchanged >~2s; continuous motion at readable magnitudes.

After the beats are written, do the brand-accents pass: print the asset table (asset, type, beat, role or SKIP reason — format in Detail Files) and update each beat's Composition and Accents from it.

Example beats at the expected specificity are in Detail Files.

## Write the narration script (same step)

Assemble the beats' VO cues into `SCRIPT.md` (project directory). The script serves the storyboard, not the reverse, using real features, stats, and components from `capture/extracted/visible-text.txt`, exact numbers.

Length follows direction, not formula: cinematic pauses may mean 40 words/30s, a rapid showcase 100. Pacing/style decide narration vs silence; some beats are pure visual. No dead silence — an unnarrated beat needs visual carry.

- ~2.5 words/sec at natural pace: 15s ≈ 37 words, 30s ≈ 75
- Contractions ("it's", "you'll"); read it aloud and rewrite anything robotic
- Numbers as spoken: `$1.9T` → "nearly two trillion dollars", `API` → "A P I", `10x` → "ten times"
- Hook first — bold claim, provocative question, contrast, shocking number; never "Welcome to…" or "Introducing…"
- Structure Hook → Story → Proof → CTA; 15s ads can skip Story

## User review gate

Present both together; the user judges one coupled plan. Summarize, don't dump `STORYBOARD.md`: one line per beat (time, visual, narration, hero flagged), style in one line, narration first/last lines, total duration/beats. Ask if it matches their vision, naming what can change (beats, pacing, effects, tone) or offering to proceed to voice generation.

Approval → Step 4. Specific feedback: update both, re-present. Major change: revisit Step 2, rewrite. Iterate here (beat change 30s, built composition 5min). Gate: both files + explicit approval. Autonomous mode from Step 2 ("surprise me" / "decide for me" / "just build it"): summary as heads-up, straight to Step 4.

## Detail Files

- `~/workspace/custom-skills/video/website-to-video-step3-asset-sfx-architecture.md` — audit procedure, accents table, discovery commands, SFX placement, architecture, file tree. Open with `muse.read` before the audit, block checks, SFX assignment, or file tree.
- `~/workspace/custom-skills/video/website-to-video-step3-beat-examples.md` — two production beats at full timing/GSAP specificity. Open with `muse.read` when calibrating beat-spec detail.
