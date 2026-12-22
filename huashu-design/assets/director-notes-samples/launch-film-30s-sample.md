# v5 · "Markdown is the new typewriter."

Director's Notes sample for the **huashu-md-html v2.0** launch film. 30 seconds, 1920×1080, 25 fps, no voiceover. Director: huashu-design, acting as an Apple-tier launch film director. Composer TBD, target register Max Richter / Ólafur Arnalds / Jóhann Jóhannsson minimal-cinematic. Color base ivory #FAFAF6, ink #1A1A1A, terracotta #C2410C. Type Newsreader (display and body), JetBrains Mono (interface), Noto Serif SC (中文).

This file is the readable core: thesis, audience, rhythm, system summary, the 13-shot arc, and the anti-slop checklist. Full system tables, per-shot specs, and the production manifest live in the detail files listed at the end.

## Thesis

This is not a feature-introduction film. Most SaaS upgrade videos use the camera as a slide deck: open, six features slide past, logo, slogan, end. Every second shows, no second tells. The viewer remembers "another AI-looking page", not the product.

This film tells one story in one line:

> **md 是源代码，万物是产物。**

That is a worldview, not a slogan. Markdown is the source of writing; html, docx, pdf, epub are downstream products derived from the same source. v2.0 extends the product chain from 4 to 6, which extends not a feature list but the radius of the source. If the viewer remembers one thing, it is "md is the source code". Features remembered are a bonus.

First principle, from which every decision below derives: **a typographic film about the source, whose hero is the `md.` character.** Any decision that cannot be traced back to that sentence is cut.

Positioning: "Markdown is the new typewriter." A 30-second film about source-of-truth thinking, made for designers who write and writers who design.

## References it converses with

- **Apple, "Designed by Apple in California" (2013, Mark Romanek).** White ground plus serif says "a design about design", not a demo; captions run half a beat slower than reading speed; the voiceover whispers rather than sells. This film has no voiceover, so typography and timing carry those first two principles at 200%.
- **Apple Silicon launch films (M1/M2/M3, 2020-2024).** Typography can dance. The hero here is not product UI, it is `md.` plus an orange period, protagonist of a 30-second dance.
- **Anthropic brand language (2024-2026).** Terracotta, serif, geometric abstraction as the anti-slop model: a tech company that looks like a Penguin Classics philosophy book. Inherited, but more restrained: terracotta is only ever an accent, under 8% of frame, the other 92% ivory and ink.
- **Penguin Classics (Marber grid, 1961).** Typographic courage: large serif, one black rule, no illustration, and the reader stops. ONE SOURCE. and SIX FORMS. at the end are not decorated text, they are the picture.
- **Pentagram (Paula Scher, Michael Bierut).** Information architecture is mathematics: distances between text, text and edge, size ratios between levels. The grid system comes from this tradition.
- **Kenya Hara, 《白》 (2008).** "白不是颜色，是一种感受性。" The true hero is the ivory around `md.`. Every shot keeps at least 60% negative space; negative space is content, not unfilled area.
- **Massimo Vignelli.** "If you can design one thing, you can design everything." No per-shot font, no per-shot radius. All 13 shots share 10 colors, 3 fonts, 4 easing curves.

## Audience

- **A, existing v1 users, about 60% of traffic.** They must learn in 30 seconds: capability 5 is md to print-grade PDF, capability 6 is md to standard EPUB, and both are better than expected. Shots 08 and 09 therefore carry a ★ NEW tag and visible professional detail, crop marks and an Apple Books frame, so they read as real work, not filler features.
- **B, AI-native creators who have heard of the skill, about 25%.** They must come away thinking md should be their source of truth and six downstream formats are one command. Shot 04 shows PDF, DOCX, PPTX, XLSX, HTML being absorbed into md: source thinking made visible.
- **C, designers, editors, publishers who do not know it, about 15%.** They see a beautiful tech short and must leave thinking this maker has publisher taste and is unlike other AI tools. The anti-slop checklist exists for them.

## Rhythm

Slow, accelerate, peak, settle. Not uniform speed.

- **0-3s slow.** The viewer enters; typography breathes one character at a time.
- **3-8.5s first acceleration.** The `md.` hero is born, six file cards fly in and are absorbed.
- **8.5-22.5s second acceleration.** Capabilities 02-06 in one breath, roughly 3 seconds each, the last NEW shot shortened to 2 seconds because the pattern is known.
- **22.5-24s build.** Everything converges back to the source; chrome retires.
- **24-27.2s climax.** ONE SOURCE. then SIX FORMS., letter by letter, strings at peak, loudest at 27.2s.
- **27.2-30s resolution.** Capability pills and subtitle settle, hold, then everything fades except the `md.` stamp and a piano tail.

Emotional beats: 2.2s first keyboard click, viewer enters; 3.0s `md.` born, first awe; about 7.6s absorption completes, "md is the source" clicks; 17.7s first NEW tag, existing users react; 22.5s convergence tension; 26.5-27.2s SIX FORMS. lands; 30s stamp holds in silence.

## Visual system, summary

Full tables are in the visual-audio detail file. The binding rules:

**Palette, 10 colors, no eleventh.** Ivory paper #FAFAF6 main ground 60-70%; Mist #F2EDE4 secondary ground under 15%; Mica #E6E1D6 hairlines and card borders under 5%; Smoke #6B6B6B secondary text under 5%; Cinder #3D3530 secondary dark under 10%; Ink #1A1A1A main black 20-25%; Charred #2A2620 cover-card dark under 5%; Terracotta #C2410C main accent 5-8%; Terra Hot #E55D21 only the instant a NEW tag lights, under 1%; Terra Deep #8B2D08 terracotta shadow under 1%. Terracotta family combined stays under 10% of any frame. Text uses only Ink, Cinder, Smoke, or Terracotta, except on Charred ground, where Ivory and Mica carry the cover and source views (shots 06 and 09).

**Type.** Newsreader for display and body (slogan 168px weight 700 tracking -0.03em; hero `md.` 300-480px weight 600 tracking -0.04em; capability numbers, chapter titles, essay body below that), Noto Serif SC weight 500 for Chinese sub-lines, Newsreader italic for quotes, JetBrains Mono for labels and chips with wide tracking (+0.18 to +0.22em), 3px block caret. Load with preconnect and one combined Google Fonts request; recording starts only after `document.fonts.ready`.

**Grid.** 1920×1080 canvas, 80px safe margins, 1760×920 content, 12 columns of 132px with 16px gutters, 8px baseline (every vertical position a multiple of 8 unless there is a stated visual reason), hero anchor y=540, thirds at y=360 and y=720, golden anchors y=412 and y=668. Top and bottom 60px are chrome zones; hero anchors sit in the central 800×600, while destination cards and the slogan extend to the safe margins.

**Animation.** Four easings only: expoOut `1 - 2^(-10t)` default for 90% of entrances, overshoot `cubic-bezier(0.34, 1.56, 0.64, 1)` for NEW tags and buttons, linear for ground fades and paper texture, expoIn for exits. Exits are always faster than entrances (200-300ms out, 300-900ms in by element size). Stagger adjacent elements 30-80ms, never 0, never over 100ms. Scene transitions are always cross-dissolve plus soft scale over a 300ms overlap: outgoing opacity 1 to 0 and scale 1 to 0.96, incoming opacity 0 to 1 and scale 1.04 to 1. No hard cuts.

**Chrome, the small persistent furniture.** A, top-left capability counter with pulse dot and 6-dot progress, in at 5.3s, out at 22.5s when it reaches 6/6. B, top-right version chip `● HUASHU-MD-HTML · v2.0`, in at 4.5s, stays to the end, dot breathing weakly every 4 seconds. C, bottom-center timeline ticker naming the six capabilities with a progress dot, in at 9.8s, out at 22.5s. D, bottom-right watermark CREATED BY HUASHU-DESIGN, static, from shot 04. E, paper texture, SVG noise at opacity at most 0.04 with a 0.3% scale breath, present throughout. Chrome retires when its job is done; it does not sit on the slogan.

**Audio.** Seven layers controlled by envelope: room tone throughout; single piano notes from 1.5s; piano arpeggio from 5.0s; cello drone from 9.0s; weak cinematic sub-kick pulse from 18.0s, not a dance beat; string swell building from 22.5s to the 27.2s peak and sustaining; decay and reverb tail 29-30s. Style targets: Richter *On the Nature of Daylight*, Arnalds *Re:member*, Jóhannsson *Orphée*. SFX cues and levels are in the detail file; the load-bearing ones are keyboard clicks while typing, a chime per capability, a double chime for each NEW (the second a semitone higher, so the two NEW shots form a musical relationship), deep impacts under ONE SOURCE. (-8dB) and SIX FORMS. (-7dB), and an ink stamp as the final `md.` settles. Bands stay separated: BGM 40Hz-2kHz, whooshes and chimes 2-8kHz, impacts sub 40-120Hz with BGM ducked -3dB underneath.

## Anti-slop checklist, per shot

Every shot passes this before implementation:

- No purple at any saturation, no purple gradient. The 2026 cyber-slop formula.
- No emoji as icons, no SVG people, hands, or abstract figures.
- No Inter, Roboto, or Arial as display. No cyber neon, no #0D1117 dark-blue ground.
- No stacked effects. An effect appearing twice is decoration, three times is slop.
- No Lorem ipsum and no stock photos. Fake text is real readable content; the one exception is mica paragraph bars inside print previews, which honestly signal "layout preview, not content".
- No player chrome: no progress bar, timecode, or copyright strip colliding with the external player.
- No rounded card with left accent border, except the destination card's honest mica border and the EPUB reader's app frame.
- No color outside the 10-color palette; terracotta under 10% of frame.
- Sizes, tracking, and leading come from the type system, never by feel; vertical positions on the 8px grid.
- `md.` is never identical in two scenes: 13 states, one core glyph.
- At least one pause-worthy detail per shot, the 120% signature a viewer finds when they freeze the frame.
- Transition in is cross-dissolve plus scale; the shot yields visually to the next instead of filling the frame to its last frame.

## The 13 shots

Act I, set-up, 0-5s: what is the source of truth? Act II, escalation, 5-22.5s: md is the source and radiates six product chains. Act III, payoff, 22.5-30s: thesis, slogan, brand stamp. Full VISUAL / TYPE / ANIM / AUDIO / CHROME / ANTI-SLOP / WHY spec per shot is in the shot-specs detail file.

| Shot | Time | Name | What happens | Signature detail |
|---|---|---|---|---|
| 01 | 0.0-1.5 | BLANK PAGE | Empty ivory frame, paper texture only, held. No logo, no chrome. | Texture you feel but cannot see; the white is content. |
| 02 | 1.5-3.0 | THE CURSOR | 3×56px Ink caret blinks twice, types `# markdown.md` in JetBrains Mono 56px, 13 characters at 50ms stagger with clicks. | Real terminal blink rhythm; markdown as an action, not a noun. |
| 03 | 3.0-5.0 | THE TRANSFORMATION | `# markdown.md` morphs, ghost residue and scale, into Newsreader `md.` at 480px; terracotta period overshoots in; 320×2px accent rule grows beneath. Version chip enters 4.5s. | Mono to serif: typewriter to publishing. The period is the brand anchor for every later shot. |
| 04 | 5.0-8.5 | GATHERING, any to md, cap 01 | Hero rises to y=280 at 220px. Six readable file cards (pdf, docx, pptx, xlsx, epub, html), 130×180px with real internal layout, fly parabolic arcs and are absorbed into the period. Tagline 万物 → md. Counter enters. | Pause mid-flight and each card reads as its file type. Absorption, not stacking; no glow explains it. |
| 05 | 8.5-11.5 | FIRST FLOWER, md to html, cap 02 | Establishes the ScenePipeline pattern shots 05-09 share: `md.` left, destination right, terracotta arrow and label between, card interior staggering in. Tufte-style essay card 480×560px with readable text. Ticker enters 9.8s, cello and chime. | `article.html · TUFTE THEME` footer stamp; small-caps essay subtitle. |
| 06 | 11.5-14.5 | REVERSE FLOW, html to md, cap 03 | The film's only dark card: Charred ground, markdown source with publisher-palette syntax color, lines revealing typewriter-style. Arrow reverses. | Proves the pipe is bidirectional and md is the hub; placed third for maximum surprise. |
| 07 | 14.5-17.5 | PUBLISHER GRADE, md to docx, cap 04 | Book chapter page: right-aligned page header, CHAPTER · 01, Newsreader title, 3px terracotta rule, mica paragraph bars, page number with em-dashes. | The page header 99% miss and designers catch. Bridges web to print before the NEW shots. |
| 08 | 17.5-20.5 | ★ NEW PRINT, md to pdf, cap 05 | NEW tag pops with overshoot and double chime. Two fanned PDFs, A4 at +5 degrees behind 大32开 176×240mm at -3 degrees, crop marks cascading in. | Crop marks and the Chinese book format say print-ready, not a wkhtmltopdf wrapper. |
| 09 | 20.5-22.5 | ★ NEW EBOOK, md to epub, cap 06 | Shortened to 2s; pattern known, rhythm accelerates. Apple Books-like reader frame, no real logo, Charred cover, `Apple Books · 1 of 24`, EPUB 3. Counter reaches 6/6. | Title broken On / Markdown, a Penguin cover homage. |
| 10 | 22.5-24.0 | THE CONVERGENCE | Counter and ticker retire. `md.` returns center at 300px; six capability labels settle around it at r=380px, hold, fade; `md.` shrinks to 180px. | Labels settle, they do not orbit. The only full-capability frame; best marketing still. |
| 11 | 24.0-26.5 | ONE SOURCE. | `md.` retreats to top-left as a 56px brand stamp. Slogan line one, Newsreader 700 168px Ink, letters staggering 30ms sliding down; terracotta period and 320×3px rule; deep impact. | Terracotta period rhymes with the hero period. Slogan leads, stamp does not compete. |
| 12 | 26.5-29.0 | SIX FORMS. | Line two mirrored, 168px Terracotta, letters sliding up. Six capability pills cascade in, NEW pair in terracotta on Mist with mini badges; Chinese subtitle md 是源代码，万物是产物。 Hold 28.3-29s. | Ink source against terracotta forms. The 28.5s frame is the poster: slogan, six pills, subtitle, stamp, version in one frame. |
| 13 | 29.0-30.0 | SIGN-OFF | Slogan, pills, subtitle fade together without stagger. Stamp returns center at 88px, 120×2px rule grows, ink-stamp SFX, silence. | Blank page to `md.`: empty to full, and full is one small character. No thank-you text, no enlarged logo. |

## Production, summary

Detail in the production file. Fonts via one Google Fonts link (Newsreader, JetBrains Mono, Noto Serif SC with the weights listed there), gated on `document.fonts.ready`. Palette as CSS variables `--paper` through `--terra-deep`. BGM generated or sourced to the prompt there: minimal cinematic piano, 60bpm, sparse arpeggio, low cello drone, subtle sub-kick, swelling strings, decay to silence, no vocals, 30s, -16 LUFS, 44.1kHz. SFX from the skill's 37 preset files under `assets/sfx/`, mapped cue by cue to real filenames there. Verify 16 keyframes from t=0.5 to t=29.9 (list there): nothing overflows the canvas, tracking and leading read correctly, anti-slop passes, signature details are legible. Render silent first at 1920×1080 25fps, libx264, yuv420p, about 12 Mbps, high profile, slow preset; then add BGM and SFX cues; verify the audio stream with ffprobe (AAC, 44.1 or 48kHz, stereo, 30.0s). Deliverables: main MP4 with audio, 60fps version, palette-optimized GIF under 8MB for 公众号 embedding, silent backup, poster PNG from t=28.5s, these notes, the HTML source, and a shot-list CSV. After the notes, the whole chain runs about 8-11 hours, most of it HTML implementation and SFX cueing.

## Detail Files

- `~/workspace/custom-skills/huashu-design/assets/director-notes-samples/launch-film-30s-visual-audio-system.md` — full palette, type scale, grid, easing and duration tables, chrome specs, BGM layers, SFX cue dictionary. Open with `muse.read` when implementing or checking a frame against the system.
- `~/workspace/custom-skills/huashu-design/assets/director-notes-samples/launch-film-30s-shot-specs.md` — all 13 shots in TIMECODE / FUNCTION / VISUAL / TYPE / ANIM / AUDIO / CHROME / ANTI-SLOP / WHY form, with exact positions, sizes, delays, and per-shot signature details. Open with `muse.read` when implementing a shot or verifying a keyframe.
- `~/workspace/custom-skills/huashu-design/assets/director-notes-samples/launch-film-30s-production.md` — font link, CSS variables, BGM prompt and loudness spec, SFX cue-to-file mapping against the real `assets/sfx/` inventory, 16-keyframe verification list, render and mix parameters, deliverables. Open with `muse.read` at production time.
