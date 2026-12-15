# Demo Screenshot Gallery

Every skill that ships a `demo/` folder is shown as a real browser rendering of its local `demo/index.html`: 160 captured demos, JPEG, browser viewport 1280 x 720 (a few source pages export a slightly scaled JPEG). Open the [visual browser gallery](SCREENSHOTS.html) to see them, or [DEMOS.md](DEMOS.md) for the complete demo, prompt, and source index.

For any skill below, its files follow one pattern:

```text
agent-skills/<category>/<skill-name>/
  SKILL.md            # full description and workflow
  demo/index.html     # the rendered demo
  demo/PROMPT.md      # recreation prompt
  demo/preview.jpg    # the gallery screenshot
```

Two demos have a second screenshot, `demo/preview-feature.jpg`: `interactive-topography` (3d, relief contours) and `reveal-hover-effect` (web-design, the hover interaction state alongside its default state).

A † marks the 38 Neuform-sourced demos (each ranked #1 in the 2026-12-15 Neuform snapshot); the other 122 are Local. Descriptions are not repeated here: each skill's `SKILL.md` carries its own.

## Index by category

**3d (18):** 3d-construction-sequence, 3d-feature-objects, 3d-harbour-water, 3d-kasumidera-ultra-realism, 3d-modular-buildings, 3d-survey-scan, 3d-ultra-realistic-water, 3d-underwater-god-rays, animate-procedural-birds, control-camera-lenses, forest-floor-specimen, hover-particle-dissolve, interactive-topography, light-a-threejs-workspace, model-threejs-control-icons, perching-butterfly, relight-painted-surfaces, woodland-chapter-cameras

**codex (12):** article-prompts-to-skills, audit-verify-explain-grade-5, browser-video-recording, daily-ui-inspiration-capture, elevenlabs-tts, html-to-interaction-prompts, optimize-web-animations, performance-profiling, stitched-full-page-capture, video-to-superprompt, web-technique-to-skill, x-bookmark-quote-posts

**game-combat (4):** fire-smoke-skill-vfx, ice-frost-skill-vfx, lightning-energy-skill-vfx, water-crystal-skill-vfx

**game-development (1):** game-dev-character-model

**illustration (14):** illustration-bold-pop, illustration-flat-with-black, illustration-flat, illustration-framed-panel, illustration-grainy-gouache, illustration-halftone-line, illustration-ink-sketch, illustration-isometric-mono, illustration-line-interior, illustration-one-line, illustration-outlined-cartoon, illustration-teal-spot, illustration-two-colour-brush, illustration-vintage-emblem

**media (6):** aura-asset-images†, create-ai-avatar, digital-twin, html-explainer-video, html-reel, unsplash-asset-images

**ui (5):** design-first-ui-prompting, moss-glass-controls, refract-liquid-glass, segmented-field-menu, shade-glass-button-press

**web-design (100):** add-mouse-driven-orbit, agency-grid-layout-minimal†, ambient-section-particles, animate-ink-landscapes, animation-on-scroll, animation-systems, atmosphere-background, background-grid-webgl†, beautiful-shadows†, blue-cloudy-clean-modern†, blue-laser-clean-glass-layout, book-serif-index†, bright-green-tech-system-webgl, build-interactive-particle-trail, build-threejs-scroll-worlds, build-wireframe-scan-reveal, cinematic-gsap-lenis-motion-system, cinematic-scroll-storytelling, clean-minimal-beige-light-mode†, cobejs, company-logos†, compose-a-woodland-landing-page, container-lines†, corner-diagonals†, corner-lasers†, create-photo-grid-ripples, css-alpha-masking, css-border-gradient†, dark-blue-contrasting-clean, dark-glass-clean-layout, design-neoclassical-pages, dither-ascii-ink-hover, dither-background†, dither-laser-dark-mode†, documentary-brutalist-agency, editorial-portfolio-chapters, editorial-service-booking, editorial-tech†, falling-leaves, framed-grid-layout†, framed-tech-dark-border-gradient, funky-purple-container-tech, generate-ledger-logo-register, glass-dark-mode-clock†, glass-dark-ui, globe-gl, globe-particles†, gooey-blob-system†, gradient-border-flashlight, gsap-scrolltrigger-storytelling†, gsap†, high-contrast-skeuomorphic-clean†, html-demo, image-first-grid-layout†, landing-page, light-mode-paper-technical†, light-threejs-backgrounds, marquee-loop†, masked-reveal†, matterjs, mesh-gradient-dark-blue-clean†, neoclassical-ledger-ui, nested-container-clean-agency†, nested-container-frames†, number-details†, operational-enterprise-ai, orange-clean-paper-saas†, paint-ink-on-scroll, painted-product-showcase, pointer-trail-emitter, pollen-pointer-trail, pricing-page, product-proof-saas, progressive-blur†, relight-windblown-portraits, reveal-hover-effect, reveal-ink-on-hover, scroll-mesh-survey, scroll-progress-timeline, scroll-scrubbed-object-handoff, scroll-scrubbed-visual-sequence, scroll-scrubbed-word-reveal, scroll-world-storytelling, skeuomorphic-ui†, solar-duotone-bold†, split-layout-technical†, staggered-word-reveal, sylva-field-guide-layout, tailwindcss, tech-green-dark-mode-modern, technical-wireframe-info-layout†, threejs-landscape, threejs-towers, threejs-weather, threejs, unicorn-studio, vantajs, webgl-3d-object†, webgl-landing-steering, webgl-laser†

## Detail Files

- `~/workspace/custom-skills/video/MengTo_Skills-SCREENSHOTS-gallery-blurbs.md`: one-line summaries of 14 demos (11 in 3d, 2 in ui, 1 in web-design). Open it with `muse.read` when a one-line summary of one of those demos is enough and its full `SKILL.md` description is more than the task needs.
- `~/workspace/custom-skills/video/MengTo_Skills-DEMOS-neuform-sources.md`: the 38 Neuform-sourced demos († above) with their #1 ranking, view-count snapshot, and links to each demo's `source.json`. Open it with `muse.read` when Neuform provenance, ranking, or view counts matter.
