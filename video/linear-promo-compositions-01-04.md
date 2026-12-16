# Linear promo — compositions 01–04 (Tasks 5–8)

Step-by-step detail for Tasks 5–8 of the Linear promo plan. Open when authoring beats 01–04.

## Task 5: Author `01-problem-type.html` — kinetic type opener (0–4s)

**Files:**
- Create: `video-projects/linear-promo-30s/compositions/01-problem-type.html`
- Modify: `video-projects/linear-promo-30s/index.html` (splice the `<div class="beat-layer">`)

This is Act 1 beat #1: black canvas → "Product management" word reveal → "broken" scales 5× → whip streak 3.6–4.0s, peaking at 3.8s. Slot duration: 4s.

- [ ] **Step 1: Author the composition**

Path: `video-projects/linear-promo-30s/compositions/01-problem-type.html`

```html
<template id="01-problem-type-template">
  <script src="https://cdn.jsdelivr.net/npm/gsap@3.14.2/dist/gsap.min.js"></script>
  <link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@500;700&family=Instrument+Serif:ital@0;1&display=block" rel="stylesheet" />

  <div
    data-composition-id="01-problem-type"
    data-start="0"
    data-duration="4"
    data-width="1920"
    data-height="1080"
  >
    <div class="stage-01">
      <!-- Perspective grid floor (Law #10 unifying texture) -->
      <div class="grid-floor"></div>

      <!-- Crosshair registration marks -->
      <div class="crosshair" style="top: 20%; left: 20%;">+</div>
      <div class="crosshair" style="top: 20%; left: 80%;">+</div>
      <div class="crosshair" style="top: 80%; left: 20%;">+</div>
      <div class="crosshair" style="top: 80%; left: 80%;">+</div>

      <!-- Kinetic type -->
      <div class="type-stage">
        <div class="line-1">
          <span class="word w1">Product</span>
          <span class="word w2">management</span>
        </div>
        <div class="line-2">
          <span class="word w3">is</span>
          <span class="hero w4">broken</span>
        </div>
      </div>

      <!-- Whip streak (fires at t=3.8s, masks cut to comp 02) -->
      <div class="whip-streak"></div>

      <!-- Vignette (always on top of content, under captions) -->
      <div class="vignette"></div>
      <!-- Grain (top layer) -->
      <div class="grain"></div>
    </div>

    <style>
      [data-composition-id="01-problem-type"] {
        position: absolute; inset: 0; overflow: hidden;
        background: #000;
      }
      [data-composition-id="01-problem-type"] .stage-01 {
        position: absolute; inset: 0;
      }
      [data-composition-id="01-problem-type"] .grid-floor {
        position: absolute; inset: 0;
        transform: perspective(900px) rotateX(60deg) translateY(25%);
        transform-origin: 50% 50%;
        background:
          repeating-linear-gradient(0deg,  rgba(255,255,255,0.045) 0 1px, transparent 1px 80px),
          repeating-linear-gradient(90deg, rgba(255,255,255,0.045) 0 1px, transparent 1px 80px);
        background-color: #000;
        will-change: background-position, transform;
      }
      [data-composition-id="01-problem-type"] .crosshair {
        position: absolute;
        transform: translate(-50%, -50%);
        font: 400 28px/1 monospace;
        color: rgba(255,255,255,0.25);
        pointer-events: none;
      }
      [data-composition-id="01-problem-type"] .type-stage {
        position: absolute;
        top: 50%; left: 50%;
        transform: translate(-50%, -50%);
        text-align: center;
        width: 100%;
      }
      [data-composition-id="01-problem-type"] .line-1,
      [data-composition-id="01-problem-type"] .line-2 {
        display: flex;
        justify-content: center;
        gap: 28px;
        align-items: baseline;
        white-space: nowrap;
      }
      [data-composition-id="01-problem-type"] .line-1 { margin-bottom: 24px; }
      [data-composition-id="01-problem-type"] .word {
        display: inline-block;
        font-family: "Space Grotesk", sans-serif;
        font-weight: 500;
        font-size: 120px;
        letter-spacing: -0.02em;
        background: linear-gradient(180deg, #ffffff 0%, #cccccc 60%, #999999 100%);
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
        background-clip: text;
        color: transparent;
        text-shadow: 0 0 40px rgba(255,255,255,0.15);
        opacity: 0;
        transform: translateX(0px);
        will-change: opacity, transform;
      }
      [data-composition-id="01-problem-type"] .hero {
        display: inline-block;
        font-family: "Space Grotesk", sans-serif;
        font-weight: 700;
        font-size: 200px;
        letter-spacing: -0.04em;
        background: linear-gradient(180deg, #ffffff 0%, #dddddd 60%, #888888 100%);
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
        background-clip: text;
        color: transparent;
        text-shadow: 0 0 60px rgba(255,255,255,0.35), 0 0 100px rgba(255,255,255,0.2);
        opacity: 0;
        transform: scale(1);
        will-change: opacity, transform;
      }
      [data-composition-id="01-problem-type"] .vignette {
        position: absolute; inset: 0; pointer-events: none;
        background: radial-gradient(ellipse at center, transparent 30%, rgba(0,0,0,0.95) 95%);
        opacity: 0.7;
      }
      [data-composition-id="01-problem-type"] .grain {
        position: absolute; inset: 0; pointer-events: none;
        opacity: 0.08;
        background-image:
          radial-gradient(rgba(255,255,255,0.03) 1px, transparent 1px),
          radial-gradient(rgba(255,255,255,0.02) 1px, transparent 1px),
          radial-gradient(rgba(255,255,255,0.015) 1px, transparent 1px);
        background-size: 3px 3px, 5px 5px, 7px 7px;
        background-position: 0 0, 1px 2px, 2px 1px;
      }
      [data-composition-id="01-problem-type"] .whip-streak {
        position: absolute;
        top: 50%; left: 0;
        width: 60%; height: 10px;
        background: linear-gradient(90deg, transparent 0%, rgba(255,255,255,0.95) 50%, transparent 100%);
        filter: blur(8px);
        transform: translate(-150%, -50%);
        opacity: 0;
        pointer-events: none;
        z-index: 30;
      }
    </style>

    <script>
      (() => {
        const SLOT = 4;
        const tl = gsap.timeline({ paused: true });

        // Grid parallax — subtle recede
        tl.to('[data-composition-id="01-problem-type"] .grid-floor',
          { backgroundPositionY: '-120px', duration: SLOT, ease: 'none' }, 0);

        // Vignette breath
        tl.to('[data-composition-id="01-problem-type"] .vignette',
          { opacity: 0.9, duration: 2, yoyo: true, repeat: 1, ease: 'sine.inOut' }, 0);

        // "Product" — carrier slide 360px
        tl.fromTo('[data-composition-id="01-problem-type"] .w1',
          { x: 360, opacity: 0 },
          { x: 0, opacity: 1, duration: 0.33, ease: 'expo.out' }, 0.8);

        // "management" — decay to 120px
        tl.fromTo('[data-composition-id="01-problem-type"] .w2',
          { x: 120, opacity: 0 },
          { x: 0, opacity: 1, duration: 0.30, ease: 'expo.out' }, 1.2);

        // "is" — decay to 25px
        tl.fromTo('[data-composition-id="01-problem-type"] .w3',
          { x: 25, opacity: 0 },
          { x: 0, opacity: 1, duration: 0.25, ease: 'expo.out' }, 1.7);

        // "broken" — hero arrive
        tl.fromTo('[data-composition-id="01-problem-type"] .w4',
          { scale: 0.85, opacity: 0 },
          { scale: 1, opacity: 1, duration: 0.4, ease: 'back.out(1.4)' }, 1.95);

        // Hero kinetic dolly — scale 1→5 on "broken"
        tl.to('[data-composition-id="01-problem-type"] .w4',
          { scale: 5, opacity: 0, duration: 1.2, ease: 'power2.in' }, 2.4);

        // Fade other words as we dolly
        tl.to('[data-composition-id="01-problem-type"] .w1, [data-composition-id="01-problem-type"] .w2, [data-composition-id="01-problem-type"] .w3',
          { opacity: 0, duration: 0.5, ease: 'power2.in' }, 2.5);

        // Grid tilt during dolly
        tl.to('[data-composition-id="01-problem-type"] .grid-floor',
          { rotate: 5, duration: 1.0, ease: 'power2.in' }, 2.6);

        // Whip streak at 3.6s, peaks at 3.8, exits by 4.0 (masks the cut)
        tl.set('[data-composition-id="01-problem-type"] .whip-streak', { opacity: 1 }, 3.6);
        tl.fromTo('[data-composition-id="01-problem-type"] .whip-streak',
          { xPercent: -150, scaleX: 0.5 },
          { xPercent: 250, scaleX: 1.5, duration: 0.4, ease: 'power3.in' }, 3.6);

        // Law #11 anchor
        tl.to({}, { duration: SLOT }, 0);
        window.__timelines = window.__timelines || {};
        window.__timelines['01-problem-type'] = tl;
      })();
    </script>
  </div>
</template>
```

- [ ] **Step 2: Splice the beat-layer into `index.html`**

In `video-projects/linear-promo-30s/index.html`, replace the comment line `<!-- Sub-compositions will be inserted here as we author each beat -->` with:

```html
      <!-- Beat 01 — Problem kinetic type (0–4s) -->
      <div class="beat-layer"
        data-composition-id="01-problem-type"
        data-composition-src="compositions/01-problem-type.html"
        data-start="0" data-duration="4" data-track-index="0"
        data-width="1920" data-height="1080"></div>

      <!-- Sub-compositions will be inserted here as we author each beat -->
```

Keep the trailing comment — subsequent tasks will splice above it.

- [ ] **Step 3: Lint**

From inside `video-projects/linear-promo-30s/`:
```bash
npx hyperframes lint
```

Expected: no errors. Warnings about missing sub-comps for 02–08 are fine.

- [ ] **Step 4: Preview in Studio — gate 1**

Start Studio in the background, then hand the URL to Nate:
```bash
npx hyperframes preview
```

Studio runs on http://localhost:3002. Tell Nate: "Beat 01 is live — scrub `http://localhost:3002/?comp=01-problem-type`. Wait for sign-off before moving on."

WAIT for Nate's explicit "looks good" / "go" before Step 5.

- [ ] **Step 5: Commit**

```bash
git add video-projects/linear-promo-30s/compositions/01-problem-type.html \
        video-projects/linear-promo-30s/index.html
git commit -m "feat(linear): beat 01 — problem kinetic type (Product management is broken)"
```

---

## Task 6: Author `02-card-to-logo.html` — red card → L-bracket morph + symbol rise (4–8s)

**Files:**
- Create: `video-projects/linear-promo-30s/compositions/02-card-to-logo.html`
- Modify: `video-projects/linear-promo-30s/index.html`

Beats inside this 4s slot: red card lands 4.0–6.0 (local 0.0–2.0) → morph 6.0–7.0 (local 2.0–3.0) → symbol rises 7.0–8.0 (local 3.0–4.0).

- [ ] **Step 1: Author the composition**

Path: `video-projects/linear-promo-30s/compositions/02-card-to-logo.html`

```html
<template id="02-card-to-logo-template">
  <script src="https://cdn.jsdelivr.net/npm/gsap@3.14.2/dist/gsap.min.js"></script>

  <div
    data-composition-id="02-card-to-logo"
    data-start="0"
    data-duration="4"
    data-width="1920"
    data-height="1080"
  >
    <div class="stage-02">
      <div class="grid-floor"></div>

      <!-- Red card (the "problem" metaphor) -->
      <div class="red-card">
        <div class="card-gloss"></div>
        <div class="card-label">JIRA-2847</div>
      </div>

      <!-- Linear L-bracket symbol (the "solution") -->
      <div class="linear-symbol">
        <svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
          <defs>
            <linearGradient id="grad-02" x1="0" y1="0" x2="1" y2="1">
              <stop offset="0%" stop-color="#5E6AD2"/>
              <stop offset="100%" stop-color="#A9B0F0"/>
            </linearGradient>
          </defs>
          <path d="M 25 18 L 75 18 L 75 34 L 41 34 L 41 82 L 25 82 Z" fill="url(#grad-02)" />
        </svg>
      </div>

      <!-- Light pillar behind symbol (for "rise" beat) -->
      <div class="light-pillar"></div>

      <!-- Morph streak (fires at local 2.0s) -->
      <div class="morph-streak"></div>

      <div class="vignette"></div>
      <div class="grain"></div>
    </div>

    <style>
      [data-composition-id="02-card-to-logo"] {
        position: absolute; inset: 0; overflow: hidden; background: #000;
      }
      [data-composition-id="02-card-to-logo"] .stage-02 { position: absolute; inset: 0; }
      [data-composition-id="02-card-to-logo"] .grid-floor {
        position: absolute; inset: 0;
        transform: perspective(900px) rotateX(60deg) translateY(25%);
        background:
          repeating-linear-gradient(0deg,  rgba(255,255,255,0.045) 0 1px, transparent 1px 80px),
          repeating-linear-gradient(90deg, rgba(255,255,255,0.045) 0 1px, transparent 1px 80px);
        background-color: #000;
      }
      [data-composition-id="02-card-to-logo"] .red-card {
        position: absolute;
        top: 50%; left: 50%;
        width: 420px; height: 260px;
        border-radius: 24px;
        background:
          linear-gradient(135deg, #e10b1f 0%, #a8081a 60%, #6a050f 100%);
        box-shadow:
          inset 0 1px 0 rgba(255,255,255,0.35),
          0 30px 80px rgba(225,11,31,0.35);
        transform: translate(-50%, -50%) perspective(900px) rotateX(10deg) rotateY(-6deg);
        transform-origin: center center;
        filter: blur(0px);
        will-change: transform, opacity, filter;
      }
      [data-composition-id="02-card-to-logo"] .card-gloss {
        position: absolute; inset: 0;
        background: linear-gradient(120deg, rgba(255,255,255,0.25) 0%, transparent 45%);
        border-radius: 24px;
        pointer-events: none;
      }
      [data-composition-id="02-card-to-logo"] .card-label {
        position: absolute;
        top: 28px; left: 32px;
        font: 700 22px/1 "SF Mono", ui-monospace, monospace;
        letter-spacing: 0.15em;
        color: rgba(255,255,255,0.85);
      }
      [data-composition-id="02-card-to-logo"] .linear-symbol {
        position: absolute;
        top: 50%; left: 50%;
        width: 300px; height: 300px;
        transform: translate(-50%, -50%) scale(0.6);
        opacity: 0;
        filter: drop-shadow(0 0 40px rgba(94,106,210,0.6));
        will-change: transform, opacity;
      }
      [data-composition-id="02-card-to-logo"] .linear-symbol svg { width: 100%; height: 100%; }
      [data-composition-id="02-card-to-logo"] .light-pillar {
        position: absolute;
        top: 10%; left: 50%;
        width: 6px; height: 80%;
        transform: translateX(-50%) scaleY(0);
        transform-origin: center bottom;
        background: linear-gradient(180deg, transparent 0%, rgba(169,176,240,0.5) 50%, transparent 100%);
        filter: blur(4px);
        opacity: 0;
      }
      [data-composition-id="02-card-to-logo"] .morph-streak {
        position: absolute;
        top: 50%; left: 0;
        width: 80%; height: 14px;
        background: linear-gradient(90deg, transparent, rgba(255,255,255,0.95), rgba(169,176,240,0.7), transparent);
        filter: blur(10px);
        transform: translate(-150%, -50%);
        opacity: 0;
        z-index: 20;
      }
      [data-composition-id="02-card-to-logo"] .vignette {
        position: absolute; inset: 0; pointer-events: none;
        background: radial-gradient(ellipse at center, transparent 30%, rgba(0,0,0,0.95) 95%);
        opacity: 0.75;
      }
      [data-composition-id="02-card-to-logo"] .grain {
        position: absolute; inset: 0; pointer-events: none;
        opacity: 0.08;
        background-image:
          radial-gradient(rgba(255,255,255,0.03) 1px, transparent 1px),
          radial-gradient(rgba(255,255,255,0.02) 1px, transparent 1px);
        background-size: 3px 3px, 5px 5px;
      }
    </style>

    <script>
      (() => {
        const SLOT = 4;
        const tl = gsap.timeline({ paused: true });

        // Card lands with motion blur
        tl.fromTo('[data-composition-id="02-card-to-logo"] .red-card',
          { x: '-50%', y: '-150%', opacity: 0, filter: 'blur(20px)' },
          { y: '-50%', opacity: 1, filter: 'blur(0px)', duration: 0.8, ease: 'power3.out' }, 0.1);

        // Card orbit drift
        tl.to('[data-composition-id="02-card-to-logo"] .red-card',
          { rotate: 3, duration: 1.5, ease: 'sine.inOut' }, 0.9);

        // Morph streak fires at local 2.0s (absolute 6.0s)
        tl.set('[data-composition-id="02-card-to-logo"] .morph-streak', { opacity: 1 }, 1.9);
        tl.fromTo('[data-composition-id="02-card-to-logo"] .morph-streak',
          { xPercent: -150, scaleX: 0.5 },
          { xPercent: 250, scaleX: 1.8, duration: 0.5, ease: 'power3.in' }, 1.9);

        // Card exits with drift + blur
        tl.to('[data-composition-id="02-card-to-logo"] .red-card',
          { x: '30%', scale: 0.4, opacity: 0, filter: 'blur(30px)', duration: 0.5, ease: 'power3.in' }, 2.0);

        // Symbol enters from opposite vector, at peak of streak
        tl.fromTo('[data-composition-id="02-card-to-logo"] .linear-symbol',
          { x: '-80%', scale: 0.4, opacity: 0, filter: 'blur(30px)' },
          { x: '-50%', scale: 1, opacity: 1, filter: 'blur(0px)', duration: 0.6, ease: 'power3.out' }, 2.15);

        // Symbol spin/rise on vertical pillar at local 3.0s
        tl.to('[data-composition-id="02-card-to-logo"] .light-pillar',
          { opacity: 1, scaleY: 1, duration: 0.4, ease: 'power2.out' }, 2.9);

        tl.fromTo('[data-composition-id="02-card-to-logo"] .linear-symbol',
          { rotateY: 0 },
          { rotateY: 360, duration: 1.0, ease: 'power2.inOut' }, 3.0);

        // Subtle shimmer on symbol (text-shadow pulse via filter)
        tl.to('[data-composition-id="02-card-to-logo"] .linear-symbol',
          { filter: 'drop-shadow(0 0 70px rgba(169,176,240,0.85))', duration: 0.5, yoyo: true, repeat: 1, ease: 'sine.inOut' }, 3.0);

        // Law #11 anchor
        tl.to({}, { duration: SLOT }, 0);
        window.__timelines = window.__timelines || {};
        window.__timelines['02-card-to-logo'] = tl;
      })();
    </script>
  </div>
</template>
```

- [ ] **Step 2: Splice into `index.html`**

Replace the trailing `<!-- Sub-compositions will be inserted here -->` comment with:

```html
      <!-- Beat 02 — Red card → L-bracket morph (4–8s) -->
      <div class="beat-layer"
        data-composition-id="02-card-to-logo"
        data-composition-src="compositions/02-card-to-logo.html"
        data-start="4" data-duration="4" data-track-index="0"
        data-width="1920" data-height="1080"></div>

      <!-- Sub-compositions will be inserted here as we author each beat -->
```

- [ ] **Step 3: Lint**

```bash
npx hyperframes lint
```

- [ ] **Step 4: Preview gate 1 — Studio**

Start preview (if not still running from last task, it hot-reloads). Hand Nate `http://localhost:3002/?comp=02-card-to-logo`. Wait for sign-off.

- [ ] **Step 5: Commit**

```bash
git add video-projects/linear-promo-30s/compositions/02-card-to-logo.html \
        video-projects/linear-promo-30s/index.html
git commit -m "feat(linear): beat 02 — red card → Linear L-bracket morph"
```

---

## Task 7: Author `03-brand-reveal.html` — wordmark crystallization (8–10s)

**Files:**
- Create: `video-projects/linear-promo-30s/compositions/03-brand-reveal.html`
- Modify: `video-projects/linear-promo-30s/index.html`

Slot: 2s. L-bracket shrinks to its resting position left of wordmark while the wordmark "Linear" chrome-gradient fades up. Then 1s hold with shimmer sweep. Twinkle SFX at t=0.3 in this slot (absolute 8.3).

- [ ] **Step 1: Author the composition**

Path: `video-projects/linear-promo-30s/compositions/03-brand-reveal.html`

```html
<template id="03-brand-reveal-template">
  <script src="https://cdn.jsdelivr.net/npm/gsap@3.14.2/dist/gsap.min.js"></script>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@500;600;700&display=block" rel="stylesheet" />

  <div
    data-composition-id="03-brand-reveal"
    data-start="0"
    data-duration="2"
    data-width="1920"
    data-height="1080"
  >
    <div class="stage-03">
      <div class="grid-floor"></div>

      <div class="lockup">
        <div class="symbol-slot">
          <svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
            <defs>
              <linearGradient id="grad-03" x1="0" y1="0" x2="1" y2="1">
                <stop offset="0%" stop-color="#5E6AD2"/>
                <stop offset="100%" stop-color="#A9B0F0"/>
              </linearGradient>
            </defs>
            <path d="M 25 18 L 75 18 L 75 34 L 41 34 L 41 82 L 25 82 Z" fill="url(#grad-03)" />
          </svg>
        </div>
        <div class="wordmark">Linear</div>
        <div class="shimmer"></div>
      </div>

      <div class="vignette"></div>
      <div class="grain"></div>
    </div>

    <style>
      [data-composition-id="03-brand-reveal"] {
        position: absolute; inset: 0; overflow: hidden; background: #000;
      }
      [data-composition-id="03-brand-reveal"] .stage-03 { position: absolute; inset: 0; }
      [data-composition-id="03-brand-reveal"] .grid-floor {
        position: absolute; inset: 0;
        transform: perspective(900px) rotateX(60deg) translateY(25%);
        background:
          repeating-linear-gradient(0deg,  rgba(255,255,255,0.04) 0 1px, transparent 1px 80px),
          repeating-linear-gradient(90deg, rgba(255,255,255,0.04) 0 1px, transparent 1px 80px);
        background-color: #000;
      }
      [data-composition-id="03-brand-reveal"] .lockup {
        position: absolute;
        top: 50%; left: 50%;
        transform: translate(-50%, -50%);
        display: flex;
        align-items: center;
        gap: 32px;
      }
      [data-composition-id="03-brand-reveal"] .symbol-slot {
        width: 120px; height: 120px;
        filter: drop-shadow(0 0 40px rgba(169,176,240,0.6));
      }
      [data-composition-id="03-brand-reveal"] .symbol-slot svg { width: 100%; height: 100%; }
      [data-composition-id="03-brand-reveal"] .wordmark {
        font-family: "Inter", sans-serif;
        font-weight: 600;
        font-size: 180px;
        letter-spacing: -0.04em;
        background: linear-gradient(180deg, #ffffff 0%, #cccccc 60%, #888888 100%);
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
        background-clip: text;
        color: transparent;
        text-shadow: 0 0 60px rgba(255,255,255,0.3);
        opacity: 0;
        transform: translateY(40px);
        will-change: opacity, transform;
      }
      [data-composition-id="03-brand-reveal"] .shimmer {
        position: absolute;
        top: 0; left: 0;
        width: 200px; height: 100%;
        background: linear-gradient(90deg, transparent 0%, rgba(255,255,255,0.45) 50%, transparent 100%);
        filter: blur(4px);
        transform: translateX(-200%);
        opacity: 0;
        mix-blend-mode: screen;
        pointer-events: none;
      }
      [data-composition-id="03-brand-reveal"] .vignette {
        position: absolute; inset: 0; pointer-events: none;
        background: radial-gradient(ellipse at center, transparent 30%, rgba(0,0,0,0.95) 95%);
        opacity: 0.75;
      }
      [data-composition-id="03-brand-reveal"] .grain {
        position: absolute; inset: 0; pointer-events: none;
        opacity: 0.08;
        background-image:
          radial-gradient(rgba(255,255,255,0.03) 1px, transparent 1px),
          radial-gradient(rgba(255,255,255,0.02) 1px, transparent 1px);
        background-size: 3px 3px, 5px 5px;
      }
    </style>

    <script>
      (() => {
        const SLOT = 2;
        const tl = gsap.timeline({ paused: true });

        // Wordmark fade-up with chrome gradient already applied in CSS
        tl.to('[data-composition-id="03-brand-reveal"] .wordmark',
          { y: 0, opacity: 1, duration: 0.6, ease: 'power3.out' }, 0.15);

        // Symbol settles in size (from large/rising to resting size)
        tl.fromTo('[data-composition-id="03-brand-reveal"] .symbol-slot',
          { scale: 2.2, opacity: 0 },
          { scale: 1, opacity: 1, duration: 0.6, ease: 'power3.out' }, 0.05);

        // Shimmer sweep at 1.2s
        tl.to('[data-composition-id="03-brand-reveal"] .shimmer',
          { opacity: 1, duration: 0.1 }, 1.2);
        tl.to('[data-composition-id="03-brand-reveal"] .shimmer',
          { xPercent: 500, duration: 0.7, ease: 'power2.inOut' }, 1.2);
        tl.to('[data-composition-id="03-brand-reveal"] .shimmer',
          { opacity: 0, duration: 0.1 }, 1.85);

        // Law #11 anchor
        tl.to({}, { duration: SLOT }, 0);
        window.__timelines = window.__timelines || {};
        window.__timelines['03-brand-reveal'] = tl;
      })();
    </script>
  </div>
</template>
```

- [ ] **Step 2: Splice into index.html**

Add above the trailing placeholder comment:

```html
      <!-- Beat 03 — Brand reveal (8–10s) -->
      <div class="beat-layer"
        data-composition-id="03-brand-reveal"
        data-composition-src="compositions/03-brand-reveal.html"
        data-start="8" data-duration="2" data-track-index="0"
        data-width="1920" data-height="1080"></div>
```

- [ ] **Step 3: Lint**

```bash
npx hyperframes lint
```

- [ ] **Step 4: Preview gate — hand Nate `http://localhost:3002/?comp=03-brand-reveal`, wait for sign-off.**

- [ ] **Step 5: Commit**

```bash
git add video-projects/linear-promo-30s/compositions/03-brand-reveal.html \
        video-projects/linear-promo-30s/index.html
git commit -m "feat(linear): beat 03 — Linear wordmark crystallization"
```

---

## Task 8: Author `04-benefits-flowchart.html` — Fast / Focused / AI-native color recolor (10–14.8s)

**Files:**
- Create: `video-projects/linear-promo-30s/compositions/04-benefits-flowchart.html`
- Modify: `video-projects/linear-promo-30s/index.html`

Slot: 4.8s. Signature move #1 — color recolor trick §3.5. Three benefit words (Azeret Mono upper-right chrome) + a flowchart that recolors from purple (Fast) → blue (Focused) → neon orange-yellow (AI-native) via CSS variables. NO scene cuts inside.

- [ ] **Step 1: Author the composition**

Path: `video-projects/linear-promo-30s/compositions/04-benefits-flowchart.html`

```html
<template id="04-benefits-flowchart-template">
  <script src="https://cdn.jsdelivr.net/npm/gsap@3.14.2/dist/gsap.min.js"></script>
  <link href="https://fonts.googleapis.com/css2?family=Azeret+Mono:wght@500;700&display=block" rel="stylesheet" />

  <div
    data-composition-id="04-benefits-flowchart"
    data-start="0"
    data-duration="4.8"
    data-width="1920"
    data-height="1080"
  >
    <div class="stage-04" style="--edge: #A155FF; --node-glow: rgba(161,85,255,0.7); --energy: #A155FF;">
      <div class="grid-floor"></div>

      <!-- Benefit words upper-right -->
      <div class="benefit-stack">
        <div class="benefit b-fast">Fast</div>
        <div class="benefit b-focused">Focused</div>
        <div class="benefit b-ai">AI-native</div>
      </div>

      <!-- Flowchart: SVG nodes + edges, all tinted via CSS var -->
      <svg class="flow" viewBox="0 0 1920 1080" xmlns="http://www.w3.org/2000/svg">
        <!-- Edges first so they sit under nodes -->
        <g class="edges" stroke="var(--edge)" stroke-width="2" fill="none" stroke-linecap="round">
          <line class="edge e1" x1="480" y1="540" x2="720" y2="380" />
          <line class="edge e2" x1="480" y1="540" x2="720" y2="540" />
          <line class="edge e3" x1="480" y1="540" x2="720" y2="700" />
          <line class="edge e4" x1="800" y1="380" x2="1040" y2="300" />
          <line class="edge e5" x1="800" y1="540" x2="1040" y2="540" />
          <line class="edge e6" x1="800" y1="700" x2="1040" y2="780" />
          <line class="edge e7" x1="1120" y1="300" x2="1360" y2="420" />
          <line class="edge e8" x1="1120" y1="540" x2="1360" y2="540" />
          <line class="edge e9" x1="1120" y1="780" x2="1360" y2="660" />
        </g>

        <g class="nodes">
          <circle class="node n1" cx="440" cy="540" r="32" fill="#0a0a0a" stroke="var(--edge)" stroke-width="2" />
          <circle class="node n2" cx="760" cy="380" r="32" fill="#0a0a0a" stroke="var(--edge)" stroke-width="2" />
          <circle class="node n3" cx="760" cy="540" r="32" fill="#0a0a0a" stroke="var(--edge)" stroke-width="2" />
          <circle class="node n4" cx="760" cy="700" r="32" fill="#0a0a0a" stroke="var(--edge)" stroke-width="2" />
          <circle class="node n5" cx="1080" cy="300" r="32" fill="#0a0a0a" stroke="var(--edge)" stroke-width="2" />
          <circle class="node n6" cx="1080" cy="540" r="32" fill="#0a0a0a" stroke="var(--edge)" stroke-width="2" />
          <circle class="node n7" cx="1080" cy="780" r="32" fill="#0a0a0a" stroke="var(--edge)" stroke-width="2" />
          <circle class="node n8" cx="1400" cy="420" r="32" fill="#0a0a0a" stroke="var(--edge)" stroke-width="2" />
          <circle class="node n9" cx="1400" cy="540" r="32" fill="#0a0a0a" stroke="var(--edge)" stroke-width="2" />
          <circle class="node n10" cx="1400" cy="660" r="32" fill="#0a0a0a" stroke="var(--edge)" stroke-width="2" />
        </g>
      </svg>

      <!-- Lightning comet for "Fast" beat -->
      <div class="comet"></div>

      <div class="vignette"></div>
      <div class="grain"></div>
    </div>

    <style>
      [data-composition-id="04-benefits-flowchart"] {
        position: absolute; inset: 0; overflow: hidden; background: #000;
      }
      [data-composition-id="04-benefits-flowchart"] .stage-04 { position: absolute; inset: 0; }
      [data-composition-id="04-benefits-flowchart"] .grid-floor {
        position: absolute; inset: 0;
        transform: perspective(900px) rotateX(60deg) translateY(25%);
        background:
          repeating-linear-gradient(0deg,  rgba(255,255,255,0.04) 0 1px, transparent 1px 80px),
          repeating-linear-gradient(90deg, rgba(255,255,255,0.04) 0 1px, transparent 1px 80px);
        background-color: #000;
      }
      [data-composition-id="04-benefits-flowchart"] .benefit-stack {
        position: absolute;
        top: 80px; right: 120px;
        text-align: right;
        font-family: "Azeret Mono", monospace;
        font-weight: 700;
      }
      [data-composition-id="04-benefits-flowchart"] .benefit {
        font-size: 96px;
        letter-spacing: -0.02em;
        line-height: 1.1;
        background: linear-gradient(180deg, #ffffff 0%, #bbbbbb 100%);
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
        background-clip: text;
        color: transparent;
        text-shadow: 0 0 40px var(--node-glow);
        opacity: 0;
        transform: translateX(60px);
        will-change: opacity, transform;
      }
      [data-composition-id="04-benefits-flowchart"] .flow {
        position: absolute; inset: 0;
        width: 100%; height: 100%;
        opacity: 0;
      }
      [data-composition-id="04-benefits-flowchart"] .edge {
        stroke-dasharray: 240;
        stroke-dashoffset: 240;
        filter: drop-shadow(0 0 6px var(--energy));
      }
      [data-composition-id="04-benefits-flowchart"] .node {
        filter: drop-shadow(0 0 12px var(--node-glow));
      }
      [data-composition-id="04-benefits-flowchart"] .comet {
        position: absolute;
        top: 42%; left: 0;
        width: 70%; height: 14px;
        background: linear-gradient(90deg, transparent 0%, rgba(161,85,255,0.95) 40%, #ffffff 55%, transparent 100%);
        filter: blur(10px);
        transform: translate(-150%, 0);
        opacity: 0;
      }
      [data-composition-id="04-benefits-flowchart"] .vignette {
        position: absolute; inset: 0; pointer-events: none;
        background: radial-gradient(ellipse at center, transparent 30%, rgba(0,0,0,0.95) 95%);
        opacity: 0.7;
      }
      [data-composition-id="04-benefits-flowchart"] .grain {
        position: absolute; inset: 0; pointer-events: none;
        opacity: 0.08;
        background-image:
          radial-gradient(rgba(255,255,255,0.03) 1px, transparent 1px),
          radial-gradient(rgba(255,255,255,0.02) 1px, transparent 1px);
        background-size: 3px 3px, 5px 5px;
      }
    </style>

    <script>
      (() => {
        const SLOT = 4.8;
        const tl = gsap.timeline({ paused: true });
        const sel = (q) => `[data-composition-id="04-benefits-flowchart"] ${q}`;

        // Lightning comet rips L→R (Fast beat, local 0.0–0.4)
        tl.set(sel('.comet'), { opacity: 1 }, 0);
        tl.fromTo(sel('.comet'),
          { xPercent: -150 }, { xPercent: 250, duration: 0.4, ease: 'power3.in' }, 0);
        tl.to(sel('.comet'), { opacity: 0, duration: 0.2 }, 0.4);

        // "Fast" word appears as comet passes
        tl.to(sel('.b-fast'),
          { opacity: 1, x: 0, duration: 0.35, ease: 'expo.out' }, 0.25);

        // Flowchart fades in (local 1.2s)
        tl.to(sel('.flow'), { opacity: 1, duration: 0.4, ease: 'power2.out' }, 1.2);

        // Edges dash-draw in cascade
        tl.to(sel('.edges .edge'),
          { strokeDashoffset: 0, duration: 0.6, stagger: 0.05, ease: 'power2.out' }, 1.2);

        // "Focused" — recolor to blue at local 2.3
        tl.to(sel('.b-focused'),
          { opacity: 1, x: 0, duration: 0.35, ease: 'expo.out' }, 2.3);
        tl.to(sel('.stage-04'),
          { '--edge': '#5db4ff', '--node-glow': 'rgba(91,180,255,0.7)', '--energy': '#5db4ff',
            duration: 0.5, ease: 'power2.inOut' }, 2.3);

        // "AI-native" — recolor to neon orange/yellow at local 3.3 (signature move)
        tl.to(sel('.b-ai'),
          { opacity: 1, x: 0, duration: 0.4, ease: 'expo.out' }, 3.3);
        tl.to(sel('.stage-04'),
          { '--edge': '#FFD84A', '--node-glow': 'rgba(255,148,48,0.7)', '--energy': '#FFD84A',
            duration: 0.6, ease: 'power2.inOut' }, 3.3);

        // Ai-native gets a halo emphasis
        tl.to(sel('.b-ai'),
          { textShadow: '0 0 80px rgba(255,216,74,0.8), 0 0 40px rgba(255,148,48,0.6)',
            duration: 0.4, ease: 'power2.out' }, 3.5);

        // Law #11 anchor
        tl.to({}, { duration: SLOT }, 0);
        window.__timelines = window.__timelines || {};
        window.__timelines['04-benefits-flowchart'] = tl;
      })();
    </script>
  </div>
</template>
```

- [ ] **Step 2: Splice into index.html**

```html
      <!-- Beat 04 — Benefits flowchart recolor (10–14.8s) -->
      <div class="beat-layer"
        data-composition-id="04-benefits-flowchart"
        data-composition-src="compositions/04-benefits-flowchart.html"
        data-start="10" data-duration="4.8" data-track-index="0"
        data-width="1920" data-height="1080"></div>
```

- [ ] **Step 3: Lint**

```bash
npx hyperframes lint
```

- [ ] **Step 4: Preview gate — `http://localhost:3002/?comp=04-benefits-flowchart`, wait for sign-off.**

- [ ] **Step 5: Commit**

```bash
git add video-projects/linear-promo-30s/compositions/04-benefits-flowchart.html \
        video-projects/linear-promo-30s/index.html
git commit -m "feat(linear): beat 04 — Fast/Focused/AI-native flowchart recolor"
```

---
