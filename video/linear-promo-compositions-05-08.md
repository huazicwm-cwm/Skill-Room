# Linear promo — compositions 05–08 (Tasks 9–12)

Step-by-step detail for Tasks 9–12 of the Linear promo plan. Open when authoring beats 05–08. Note: beat 07's code uses `repeat: -1` drift/sparkle tweens, which conflicts with the kit's finite-timeline house rule; make them finite before rendering.

## Task 9: Author `05-product-surfaces.html` — Plan / Build / Monitor mockups (14.8–19.5s)

**Files:**
- Create: `video-projects/linear-promo-30s/compositions/05-product-surfaces.html`
- Modify: `video-projects/linear-promo-30s/index.html`

Slot: 4.7s. Three product surfaces with real Linear screenshots inside phone/laptop bezels. Plan slides up (local 0.0, exits 1.5–1.9), Build cross-warps in from the right (1.5, exits 3.0–3.4), Monitor slides up from the bottom (3.0–4.7). "Build and deploy AI agents that work alongside your team" micro-caption during Build.

- [ ] **Step 1: Author the composition**

Path: `video-projects/linear-promo-30s/compositions/05-product-surfaces.html`

```html
<template id="05-product-surfaces-template">
  <script src="https://cdn.jsdelivr.net/npm/gsap@3.14.2/dist/gsap.min.js"></script>
  <link href="https://fonts.googleapis.com/css2?family=Instrument+Serif:ital@0;1&family=Inter:wght@400;500&display=block" rel="stylesheet" />

  <div
    data-composition-id="05-product-surfaces"
    data-start="0"
    data-duration="4.7"
    data-width="1920"
    data-height="1080"
  >
    <div class="stage-05">
      <div class="grid-floor"></div>

      <!-- Surface 1: Plan (phone, slides up from bottom) -->
      <div class="surface s-plan">
        <div class="headline h-plan">Plan</div>
        <div class="device phone">
          <div class="screen" style="background-image: url('assets/screenshot-plan.png');"></div>
        </div>
      </div>

      <!-- Surface 2: Build (laptop, cross-warps in) -->
      <div class="surface s-build">
        <div class="headline h-build">Build</div>
        <div class="device laptop">
          <div class="screen" style="background-image: url('assets/screenshot-build.png');"></div>
          <div class="laptop-base"></div>
        </div>
        <div class="micro-cap">Build and deploy AI agents that work alongside your team</div>
      </div>

      <!-- Surface 3: Monitor (phone, slides up from opposite side) -->
      <div class="surface s-monitor">
        <div class="headline h-monitor">Monitor</div>
        <div class="device phone">
          <div class="screen" style="background-image: url('assets/screenshot-monitor.png');"></div>
        </div>
      </div>

      <div class="vignette"></div>
      <div class="grain"></div>
    </div>

    <style>
      [data-composition-id="05-product-surfaces"] {
        position: absolute; inset: 0; overflow: hidden; background: #000;
      }
      [data-composition-id="05-product-surfaces"] .stage-05 { position: absolute; inset: 0; }
      [data-composition-id="05-product-surfaces"] .grid-floor {
        position: absolute; inset: 0;
        transform: perspective(900px) rotateX(60deg) translateY(25%);
        background:
          repeating-linear-gradient(0deg,  rgba(255,255,255,0.04) 0 1px, transparent 1px 80px),
          repeating-linear-gradient(90deg, rgba(255,255,255,0.04) 0 1px, transparent 1px 80px);
        background-color: #000;
      }
      [data-composition-id="05-product-surfaces"] .surface {
        position: absolute;
        inset: 0;
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: center;
        gap: 40px;
        opacity: 0;
        will-change: opacity, transform;
      }
      [data-composition-id="05-product-surfaces"] .headline {
        font-family: "Instrument Serif", serif;
        font-style: italic;
        font-size: 140px;
        line-height: 1;
        background: linear-gradient(180deg, #ffffff 0%, #bbbbbb 100%);
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
        background-clip: text;
        color: transparent;
        text-shadow: 0 0 40px rgba(255,255,255,0.25);
      }
      [data-composition-id="05-product-surfaces"] .device {
        position: relative;
        box-shadow:
          0 40px 80px rgba(0,0,0,0.8),
          inset 0 1px 0 rgba(255,255,255,0.2),
          0 0 0 2px rgba(255,255,255,0.08);
        border-radius: 36px;
        overflow: hidden;
      }
      [data-composition-id="05-product-surfaces"] .phone {
        width: 380px; height: 780px;
        border-radius: 48px;
        border: 3px solid rgba(255,255,255,0.12);
      }
      [data-composition-id="05-product-surfaces"] .laptop {
        width: 1100px; height: 680px;
        border-radius: 12px;
        border: 2px solid rgba(255,255,255,0.12);
      }
      [data-composition-id="05-product-surfaces"] .laptop-base {
        position: absolute;
        bottom: -18px; left: -40px;
        width: calc(100% + 80px); height: 18px;
        background: linear-gradient(180deg, #2a2a2a, #0a0a0a);
        border-radius: 0 0 20px 20px;
      }
      [data-composition-id="05-product-surfaces"] .screen {
        width: 100%; height: 100%;
        background-size: cover;
        background-position: center top;
      }
      [data-composition-id="05-product-surfaces"] .micro-cap {
        position: absolute;
        bottom: 80px; left: 50%;
        transform: translateX(-50%);
        font-family: "Inter", sans-serif;
        font-size: 28px;
        font-weight: 500;
        color: rgba(255,255,255,0.85);
        letter-spacing: 0.01em;
        padding: 10px 20px;
        border-radius: 10px;
        background: rgba(10,8,5,0.55);
        backdrop-filter: blur(8px);
        opacity: 0;
      }
      [data-composition-id="05-product-surfaces"] .vignette {
        position: absolute; inset: 0; pointer-events: none;
        background: radial-gradient(ellipse at center, transparent 30%, rgba(0,0,0,0.95) 95%);
        opacity: 0.7;
      }
      [data-composition-id="05-product-surfaces"] .grain {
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
        const SLOT = 4.7;
        const tl = gsap.timeline({ paused: true });
        const sel = (q) => `[data-composition-id="05-product-surfaces"] ${q}`;

        // S-Plan: slide up from bottom, stay 0.0–1.7
        gsap.set(sel('.s-plan'), { y: '100%', opacity: 0 });
        tl.to(sel('.s-plan'), { y: '0%', opacity: 1, duration: 0.7, ease: 'power3.out' }, 0);
        tl.to(sel('.s-plan'), { x: '-40%', opacity: 0, filter: 'blur(20px)', duration: 0.4, ease: 'power2.in' }, 1.5);

        // S-Build: cross-warps in from right, 1.5–3.2 (overlap with plan exit)
        gsap.set(sel('.s-build'), { x: '40%', opacity: 0, filter: 'blur(25px)' });
        tl.to(sel('.s-build'),
          { x: '0%', opacity: 1, filter: 'blur(0px)', duration: 0.7, ease: 'power3.out' }, 1.5);

        // Micro-cap on Build surface, local 2.0–3.0
        tl.to(sel('.micro-cap'), { opacity: 1, duration: 0.4, ease: 'power2.out' }, 2.0);
        tl.to(sel('.micro-cap'), { opacity: 0, duration: 0.3, ease: 'power2.in' }, 3.0);

        // S-Build exit, 3.1
        tl.to(sel('.s-build'),
          { y: '-30%', opacity: 0, filter: 'blur(20px)', duration: 0.4, ease: 'power2.in' }, 3.0);

        // S-Monitor: slides up from bottom, 3.0–4.7
        gsap.set(sel('.s-monitor'), { y: '100%', opacity: 0 });
        tl.to(sel('.s-monitor'), { y: '0%', opacity: 1, duration: 0.7, ease: 'power3.out' }, 3.0);

        // Monitor exit (into wheel scene)
        tl.to(sel('.s-monitor'),
          { scale: 0.8, opacity: 0, filter: 'blur(20px)', duration: 0.35, ease: 'power2.in' }, 4.35);

        // Law #11 anchor
        tl.to({}, { duration: SLOT }, 0);
        window.__timelines = window.__timelines || {};
        window.__timelines['05-product-surfaces'] = tl;
      })();
    </script>
  </div>
</template>
```

- [ ] **Step 2: Splice into index.html**

```html
      <!-- Beat 05 — Plan/Build/Monitor surfaces (14.8–19.5s) -->
      <div class="beat-layer"
        data-composition-id="05-product-surfaces"
        data-composition-src="compositions/05-product-surfaces.html"
        data-start="14.8" data-duration="4.7" data-track-index="0"
        data-width="1920" data-height="1080"></div>
```

- [ ] **Step 3: Lint**

```bash
npx hyperframes lint
```

- [ ] **Step 4: Preview gate — `http://localhost:3002/?comp=05-product-surfaces`, wait for sign-off. Check that screenshots render inside bezels and aren't cropped weirdly.**

- [ ] **Step 5: Commit**

```bash
git add video-projects/linear-promo-30s/compositions/05-product-surfaces.html \
        video-projects/linear-promo-30s/index.html
git commit -m "feat(linear): beat 05 — Plan/Build/Monitor product surfaces"
```

---

## Task 10: Author `06-wheel-pillars.html` — chrome wheel + side-panel pattern (19.5–22s)

**Files:**
- Create: `video-projects/linear-promo-30s/compositions/06-wheel-pillars.html`
- Modify: `video-projects/linear-promo-30s/index.html`

Slot: 2.5s. Signature move #2 — wheel + side-panel. Chrome iridescent wheel center, rotating −30° → 360° across the beat. Three panels (Plan / Build / Monitor) slide in from the left, right, and bottom-left with pillar name + one-line description.

- [ ] **Step 1: Author the composition**

Path: `video-projects/linear-promo-30s/compositions/06-wheel-pillars.html`

```html
<template id="06-wheel-pillars-template">
  <script src="https://cdn.jsdelivr.net/npm/gsap@3.14.2/dist/gsap.min.js"></script>
  <link href="https://fonts.googleapis.com/css2?family=Geist:wght@500;700&family=JetBrains+Mono:wght@400;500&display=block" rel="stylesheet" />

  <div
    data-composition-id="06-wheel-pillars"
    data-start="0"
    data-duration="2.5"
    data-width="1920"
    data-height="1080"
  >
    <div class="stage-06">
      <div class="grid-floor"></div>

      <!-- Iridescent chrome wheel -->
      <div class="wheel-wrap">
        <div class="wheel">
          <div class="wheel-inner"></div>
          <div class="wheel-tick t0"></div>
          <div class="wheel-tick t1"></div>
          <div class="wheel-tick t2"></div>
          <div class="wheel-tick t3"></div>
          <div class="wheel-tick t4"></div>
          <div class="wheel-tick t5"></div>
          <div class="wheel-tick t6"></div>
          <div class="wheel-tick t7"></div>
        </div>
      </div>

      <!-- Side panels -->
      <div class="panel p-left">
        <div class="pname">Plan</div>
        <div class="pdesc">Roadmaps, cycles, and projects</div>
      </div>
      <div class="panel p-right">
        <div class="pname">Build</div>
        <div class="pdesc">Issues, editor, and agents</div>
      </div>
      <div class="panel p-left p-third">
        <div class="pname">Monitor</div>
        <div class="pdesc">Insights and analytics</div>
      </div>

      <div class="vignette"></div>
      <div class="grain"></div>
    </div>

    <style>
      [data-composition-id="06-wheel-pillars"] {
        position: absolute; inset: 0; overflow: hidden; background: #000;
      }
      [data-composition-id="06-wheel-pillars"] .stage-06 { position: absolute; inset: 0; }
      [data-composition-id="06-wheel-pillars"] .grid-floor {
        position: absolute; inset: 0;
        transform: perspective(900px) rotateX(60deg) translateY(25%);
        background:
          repeating-linear-gradient(0deg,  rgba(255,255,255,0.04) 0 1px, transparent 1px 80px),
          repeating-linear-gradient(90deg, rgba(255,255,255,0.04) 0 1px, transparent 1px 80px);
        background-color: #000;
      }
      [data-composition-id="06-wheel-pillars"] .wheel-wrap {
        position: absolute;
        top: 50%; left: 50%;
        transform: translate(-50%, -50%);
        width: 520px; height: 520px;
        filter: drop-shadow(0 0 80px rgba(169,176,240,0.4));
      }
      [data-composition-id="06-wheel-pillars"] .wheel {
        position: relative;
        width: 100%; height: 100%;
        border-radius: 50%;
        background:
          conic-gradient(from 0deg,
            #5E6AD2 0deg,
            #A155FF 72deg,
            #5db4ff 144deg,
            #FFD84A 216deg,
            #A9B0F0 288deg,
            #5E6AD2 360deg);
        opacity: 0;
      }
      [data-composition-id="06-wheel-pillars"] .wheel-inner {
        position: absolute;
        top: 10%; left: 10%;
        width: 80%; height: 80%;
        border-radius: 50%;
        background:
          radial-gradient(circle at 35% 30%, rgba(255,255,255,0.15) 0%, transparent 40%),
          linear-gradient(145deg, #0d0d18 0%, #1a1a28 50%, #0a0a14 100%);
        border: 2px solid rgba(169,176,240,0.3);
        box-shadow: inset 0 0 60px rgba(94,106,210,0.3);
      }
      [data-composition-id="06-wheel-pillars"] .wheel-tick {
        position: absolute;
        top: 50%; left: 50%;
        width: 4px; height: 24px;
        background: rgba(255,255,255,0.4);
        transform-origin: 50% 240px;
      }
      [data-composition-id="06-wheel-pillars"] .t0 { transform: translate(-50%, -50%) rotate(0deg)   translateY(-240px); }
      [data-composition-id="06-wheel-pillars"] .t1 { transform: translate(-50%, -50%) rotate(45deg)  translateY(-240px); }
      [data-composition-id="06-wheel-pillars"] .t2 { transform: translate(-50%, -50%) rotate(90deg)  translateY(-240px); }
      [data-composition-id="06-wheel-pillars"] .t3 { transform: translate(-50%, -50%) rotate(135deg) translateY(-240px); }
      [data-composition-id="06-wheel-pillars"] .t4 { transform: translate(-50%, -50%) rotate(180deg) translateY(-240px); }
      [data-composition-id="06-wheel-pillars"] .t5 { transform: translate(-50%, -50%) rotate(225deg) translateY(-240px); }
      [data-composition-id="06-wheel-pillars"] .t6 { transform: translate(-50%, -50%) rotate(270deg) translateY(-240px); }
      [data-composition-id="06-wheel-pillars"] .t7 { transform: translate(-50%, -50%) rotate(315deg) translateY(-240px); }

      [data-composition-id="06-wheel-pillars"] .panel {
        position: absolute;
        top: 50%;
        width: 380px;
        padding: 24px 28px;
        transform: translateY(-50%);
        background: linear-gradient(135deg, rgba(255,255,255,0.08), rgba(255,255,255,0.02));
        border: 1px solid rgba(255,255,255,0.12);
        border-radius: 16px;
        backdrop-filter: blur(14px);
        opacity: 0;
      }
      [data-composition-id="06-wheel-pillars"] .p-left { left: 120px; }
      [data-composition-id="06-wheel-pillars"] .p-right { right: 120px; }
      [data-composition-id="06-wheel-pillars"] .p-third { top: auto; bottom: 120px; transform: none; }
      [data-composition-id="06-wheel-pillars"] .pname {
        font-family: "Geist", sans-serif;
        font-weight: 700;
        font-size: 56px;
        letter-spacing: -0.02em;
        color: #fff;
        text-shadow: 0 0 30px rgba(169,176,240,0.5);
      }
      [data-composition-id="06-wheel-pillars"] .pdesc {
        margin-top: 8px;
        font-family: "JetBrains Mono", monospace;
        font-size: 18px;
        color: rgba(255,255,255,0.7);
        letter-spacing: 0.02em;
      }
      [data-composition-id="06-wheel-pillars"] .vignette {
        position: absolute; inset: 0; pointer-events: none;
        background: radial-gradient(ellipse at center, transparent 30%, rgba(0,0,0,0.95) 95%);
        opacity: 0.7;
      }
      [data-composition-id="06-wheel-pillars"] .grain {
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
        const SLOT = 2.5;
        const tl = gsap.timeline({ paused: true });
        const sel = (q) => `[data-composition-id="06-wheel-pillars"] ${q}`;

        // Wheel fade-in + 360° rotation across whole slot
        tl.to(sel('.wheel'), { opacity: 1, duration: 0.35, ease: 'power2.out' }, 0);
        tl.fromTo(sel('.wheel'),
          { rotate: -30 },
          { rotate: 360, duration: SLOT, ease: 'none' }, 0);

        // Plan panel slides in from left at 0.4s
        gsap.set(sel('.p-left:not(.p-third)'), { x: -100, opacity: 0 });
        tl.to(sel('.p-left:not(.p-third)'),
          { x: 0, opacity: 1, duration: 0.5, ease: 'power3.out' }, 0.4);

        // Build panel slides in from right at 1.0s
        gsap.set(sel('.p-right'), { x: 100, opacity: 0 });
        tl.to(sel('.p-right'),
          { x: 0, opacity: 1, duration: 0.5, ease: 'power3.out' }, 1.0);

        // Monitor panel slides up from bottom at 1.6s
        gsap.set(sel('.p-third'), { y: 100, opacity: 0 });
        tl.to(sel('.p-third'),
          { y: 0, opacity: 1, duration: 0.5, ease: 'power3.out' }, 1.6);

        // All three exit together at 2.25s (into next comp)
        tl.to(sel('.panel'), { opacity: 0, scale: 0.9, duration: 0.25, ease: 'power2.in' }, 2.25);
        tl.to(sel('.wheel'), { opacity: 0, scale: 0.7, duration: 0.25, ease: 'power2.in' }, 2.25);

        // Law #11 anchor
        tl.to({}, { duration: SLOT }, 0);
        window.__timelines = window.__timelines || {};
        window.__timelines['06-wheel-pillars'] = tl;
      })();
    </script>
  </div>
</template>
```

- [ ] **Step 2: Splice into index.html**

```html
      <!-- Beat 06 — Chrome wheel + side-panels (19.5–22s) -->
      <div class="beat-layer"
        data-composition-id="06-wheel-pillars"
        data-composition-src="compositions/06-wheel-pillars.html"
        data-start="19.5" data-duration="2.5" data-track-index="0"
        data-width="1920" data-height="1080"></div>
```

- [ ] **Step 3: Lint + preview + sign-off**

```bash
npx hyperframes lint
```

Preview URL: `http://localhost:3002/?comp=06-wheel-pillars`. Wait for Nate.

- [ ] **Step 4: Commit**

```bash
git add video-projects/linear-promo-30s/compositions/06-wheel-pillars.html \
        video-projects/linear-promo-30s/index.html
git commit -m "feat(linear): beat 06 — chrome wheel + pillar panels"
```

---

## Task 11: Author `07-foundation.html` — callback + floating cluster (22–25s)

**Files:**
- Create: `video-projects/linear-promo-30s/compositions/07-foundation.html`
- Modify: `video-projects/linear-promo-30s/index.html`

Slot: 3s. Act 3 opener. L-bracket callback spins 22–23 (local 0–1), then three floating symbols drift in conical light beam with "For teams and agents" chrome headline 23–25 (local 1–3).

- [ ] **Step 1: Author the composition**

Path: `video-projects/linear-promo-30s/compositions/07-foundation.html`

```html
<template id="07-foundation-template">
  <script src="https://cdn.jsdelivr.net/npm/gsap@3.14.2/dist/gsap.min.js"></script>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@1,400;1,500&display=block" rel="stylesheet" />

  <div
    data-composition-id="07-foundation"
    data-start="0"
    data-duration="3"
    data-width="1920"
    data-height="1080"
  >
    <div class="stage-07">
      <div class="grid-floor"></div>

      <!-- Conical light beam -->
      <div class="light-cone"></div>

      <!-- Callback spinning symbol (0.0-1.0) -->
      <div class="callback-symbol">
        <svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
          <defs>
            <linearGradient id="grad-07-0" x1="0" y1="0" x2="1" y2="1">
              <stop offset="0%" stop-color="#5E6AD2"/>
              <stop offset="100%" stop-color="#A9B0F0"/>
            </linearGradient>
          </defs>
          <path d="M 25 18 L 75 18 L 75 34 L 41 34 L 41 82 L 25 82 Z" fill="url(#grad-07-0)" />
        </svg>
      </div>

      <!-- Three floating cluster symbols (1.0-3.0) -->
      <div class="cluster">
        <div class="c-sym cs1">
          <svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
            <defs><linearGradient id="grad-07-1" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="#5E6AD2"/><stop offset="100%" stop-color="#A9B0F0"/></linearGradient></defs>
            <path d="M 25 18 L 75 18 L 75 34 L 41 34 L 41 82 L 25 82 Z" fill="url(#grad-07-1)" />
          </svg>
        </div>
        <div class="c-sym cs2">
          <svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
            <defs><linearGradient id="grad-07-2" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="#5E6AD2"/><stop offset="100%" stop-color="#A9B0F0"/></linearGradient></defs>
            <path d="M 25 18 L 75 18 L 75 34 L 41 34 L 41 82 L 25 82 Z" fill="url(#grad-07-2)" />
          </svg>
        </div>
        <div class="c-sym cs3">
          <svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
            <defs><linearGradient id="grad-07-3" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="#5E6AD2"/><stop offset="100%" stop-color="#A9B0F0"/></linearGradient></defs>
            <path d="M 25 18 L 75 18 L 75 34 L 41 34 L 41 82 L 25 82 Z" fill="url(#grad-07-3)" />
          </svg>
        </div>
      </div>

      <!-- Headline -->
      <div class="foundation-head">For teams and agents</div>

      <!-- Sparkle particles -->
      <div class="sparkles">
        <span class="sp sp1">+</span>
        <span class="sp sp2">+</span>
        <span class="sp sp3">+</span>
        <span class="sp sp4">+</span>
        <span class="sp sp5">+</span>
        <span class="sp sp6">+</span>
      </div>

      <div class="vignette"></div>
      <div class="grain"></div>
    </div>

    <style>
      [data-composition-id="07-foundation"] {
        position: absolute; inset: 0; overflow: hidden; background: #000;
      }
      [data-composition-id="07-foundation"] .stage-07 { position: absolute; inset: 0; }
      [data-composition-id="07-foundation"] .grid-floor {
        position: absolute; inset: 0;
        transform: perspective(900px) rotateX(60deg) translateY(25%);
        background:
          repeating-linear-gradient(0deg,  rgba(255,255,255,0.04) 0 1px, transparent 1px 80px),
          repeating-linear-gradient(90deg, rgba(255,255,255,0.04) 0 1px, transparent 1px 80px);
        background-color: #000;
      }
      [data-composition-id="07-foundation"] .light-cone {
        position: absolute;
        top: -5%; left: 50%;
        width: 900px; height: 900px;
        transform: translateX(-50%);
        background: conic-gradient(from 180deg at 50% 0%, transparent 0deg, rgba(169,176,240,0.2) 10deg, rgba(94,106,210,0.1) 25deg, transparent 40deg, transparent 320deg, rgba(94,106,210,0.1) 335deg, rgba(169,176,240,0.2) 350deg, transparent 360deg);
        filter: blur(40px);
        opacity: 0;
      }
      [data-composition-id="07-foundation"] .callback-symbol {
        position: absolute;
        top: 40%; left: 50%;
        width: 260px; height: 260px;
        transform: translate(-50%, -50%);
        filter: drop-shadow(0 0 60px rgba(169,176,240,0.7));
        opacity: 0;
      }
      [data-composition-id="07-foundation"] .callback-symbol svg { width: 100%; height: 100%; }
      [data-composition-id="07-foundation"] .cluster {
        position: absolute;
        top: 38%; left: 50%;
        width: 700px; height: 260px;
        transform: translate(-50%, -50%);
        opacity: 0;
      }
      [data-composition-id="07-foundation"] .c-sym {
        position: absolute;
        width: 160px; height: 160px;
        filter: drop-shadow(0 0 40px rgba(169,176,240,0.6));
      }
      [data-composition-id="07-foundation"] .c-sym svg { width: 100%; height: 100%; }
      [data-composition-id="07-foundation"] .cs1 { top: 30px; left: 60px; transform: rotate(-6deg); }
      [data-composition-id="07-foundation"] .cs2 { top: 0; left: 270px; transform: rotate(2deg); }
      [data-composition-id="07-foundation"] .cs3 { top: 50px; left: 480px; transform: rotate(-3deg); }

      [data-composition-id="07-foundation"] .foundation-head {
        position: absolute;
        top: 75%; left: 50%;
        transform: translate(-50%, -50%);
        font-family: "Cormorant Garamond", serif;
        font-style: italic;
        font-weight: 500;
        font-size: 96px;
        letter-spacing: -0.01em;
        background: linear-gradient(180deg, #ffffff 0%, #cccccc 60%, #888888 100%);
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
        background-clip: text;
        color: transparent;
        text-shadow: 0 0 60px rgba(255,255,255,0.3);
        opacity: 0;
        white-space: nowrap;
      }
      [data-composition-id="07-foundation"] .sparkles {
        position: absolute; inset: 0;
        pointer-events: none;
      }
      [data-composition-id="07-foundation"] .sp {
        position: absolute;
        font: 400 18px/1 monospace;
        color: rgba(169,176,240,0.7);
        text-shadow: 0 0 12px rgba(169,176,240,0.8);
        opacity: 0;
      }
      [data-composition-id="07-foundation"] .sp1 { top: 25%; left: 30%; }
      [data-composition-id="07-foundation"] .sp2 { top: 32%; left: 70%; }
      [data-composition-id="07-foundation"] .sp3 { top: 55%; left: 25%; }
      [data-composition-id="07-foundation"] .sp4 { top: 48%; left: 75%; }
      [data-composition-id="07-foundation"] .sp5 { top: 60%; left: 50%; }
      [data-composition-id="07-foundation"] .sp6 { top: 38%; left: 52%; }

      [data-composition-id="07-foundation"] .vignette {
        position: absolute; inset: 0; pointer-events: none;
        background: radial-gradient(ellipse at center, transparent 30%, rgba(0,0,0,0.95) 95%);
        opacity: 0.7;
      }
      [data-composition-id="07-foundation"] .grain {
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
        const SLOT = 3;
        const tl = gsap.timeline({ paused: true });
        const sel = (q) => `[data-composition-id="07-foundation"] ${q}`;

        // Callback spin 0.0-1.0
        tl.fromTo(sel('.callback-symbol'),
          { opacity: 0, scale: 0.4, rotateY: 0 },
          { opacity: 1, scale: 1, rotateY: 540, duration: 1.0, ease: 'power2.out' }, 0);
        tl.to(sel('.callback-symbol'),
          { opacity: 0, scale: 0.6, duration: 0.3, ease: 'power2.in' }, 0.9);

        // Light cone expands 0.7-1.5
        tl.to(sel('.light-cone'),
          { opacity: 1, duration: 0.5, ease: 'power2.out' }, 0.7);
        tl.to(sel('.light-cone'),
          { scale: 1.05, duration: 2, yoyo: true, repeat: 1, ease: 'sine.inOut' }, 1.0);

        // Cluster fades in 1.0-1.5, three symbols drift continuously
        tl.to(sel('.cluster'),
          { opacity: 1, duration: 0.5, ease: 'power2.out' }, 1.0);

        // Continuous drift per symbol (different phase)
        tl.to(sel('.cs1'), { y: -12, duration: 1.5, yoyo: true, repeat: -1, ease: 'sine.inOut' }, 1.0);
        tl.to(sel('.cs2'), { y: 10,  duration: 1.8, yoyo: true, repeat: -1, ease: 'sine.inOut' }, 1.1);
        tl.to(sel('.cs3'), { y: -8,  duration: 1.6, yoyo: true, repeat: -1, ease: 'sine.inOut' }, 1.2);

        // Headline fades up 1.3
        tl.fromTo(sel('.foundation-head'),
          { opacity: 0, y: 30 },
          { opacity: 1, y: 0, duration: 0.7, ease: 'power3.out' }, 1.3);

        // Sparkles twinkle in stagger
        tl.to(sel('.sp'),
          { opacity: 0.9, duration: 0.4, stagger: { each: 0.1, from: 'random' }, ease: 'sine.out' }, 1.1);
        tl.to(sel('.sp'),
          { opacity: 0.3, duration: 1.5, yoyo: true, repeat: -1, ease: 'sine.inOut' }, 1.5);

        // Exit: everything fades slightly into CTA
        tl.to(sel('.cluster, .foundation-head, .light-cone'),
          { opacity: 0, duration: 0.4, ease: 'power2.in' }, 2.7);

        // Law #11 anchor
        tl.to({}, { duration: SLOT }, 0);
        window.__timelines = window.__timelines || {};
        window.__timelines['07-foundation'] = tl;
      })();
    </script>
  </div>
</template>
```

- [ ] **Step 2: Splice into index.html**

```html
      <!-- Beat 07 — Foundation callback + cluster (22–25s) -->
      <div class="beat-layer"
        data-composition-id="07-foundation"
        data-composition-src="compositions/07-foundation.html"
        data-start="22" data-duration="3" data-track-index="0"
        data-width="1920" data-height="1080"></div>
```

- [ ] **Step 3: Lint + preview + sign-off**

```bash
npx hyperframes lint
```

`http://localhost:3002/?comp=07-foundation`. Wait for Nate.

- [ ] **Step 4: Commit**

```bash
git add video-projects/linear-promo-30s/compositions/07-foundation.html \
        video-projects/linear-promo-30s/index.html
git commit -m "feat(linear): beat 07 — foundation callback + floating cluster"
```

---

## Task 12: Author `08-cta-outro.html` — 5s hero hold (25–30s)

**Files:**
- Create: `video-projects/linear-promo-30s/compositions/08-cta-outro.html`
- Modify: `video-projects/linear-promo-30s/index.html`

Slot: 5s. The longest single beat — Law #9. Wordmark + tagline + CTA button. Shimmer sweep every 1.8s across wordmark.

- [ ] **Step 1: Author the composition**

Path: `video-projects/linear-promo-30s/compositions/08-cta-outro.html`

```html
<template id="08-cta-outro-template">
  <script src="https://cdn.jsdelivr.net/npm/gsap@3.14.2/dist/gsap.min.js"></script>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@500;600;700&family=Instrument+Serif:ital@0;1&family=Geist:wght@500;700&display=block" rel="stylesheet" />

  <div
    data-composition-id="08-cta-outro"
    data-start="0"
    data-duration="5"
    data-width="1920"
    data-height="1080"
  >
    <div class="stage-08">
      <div class="grid-floor"></div>

      <div class="outro-lockup">
        <div class="lockup-row">
          <div class="o-symbol">
            <svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
              <defs>
                <linearGradient id="grad-08" x1="0" y1="0" x2="1" y2="1">
                  <stop offset="0%" stop-color="#5E6AD2"/>
                  <stop offset="100%" stop-color="#A9B0F0"/>
                </linearGradient>
              </defs>
              <path d="M 25 18 L 75 18 L 75 34 L 41 34 L 41 82 L 25 82 Z" fill="url(#grad-08)" />
            </svg>
          </div>
          <div class="o-wordmark">Linear</div>
          <div class="shimmer"></div>
        </div>

        <div class="o-tagline">The product development system for teams and agents.</div>

        <div class="o-cta">Get started &nbsp;—&nbsp; linear.app</div>
      </div>

      <div class="vignette"></div>
      <div class="grain"></div>
    </div>

    <style>
      [data-composition-id="08-cta-outro"] {
        position: absolute; inset: 0; overflow: hidden; background: #000;
      }
      [data-composition-id="08-cta-outro"] .stage-08 { position: absolute; inset: 0; }
      [data-composition-id="08-cta-outro"] .grid-floor {
        position: absolute; inset: 0;
        transform: perspective(900px) rotateX(60deg) translateY(25%);
        background:
          repeating-linear-gradient(0deg,  rgba(255,255,255,0.04) 0 1px, transparent 1px 80px),
          repeating-linear-gradient(90deg, rgba(255,255,255,0.04) 0 1px, transparent 1px 80px);
        background-color: #000;
      }
      [data-composition-id="08-cta-outro"] .outro-lockup {
        position: absolute;
        top: 50%; left: 50%;
        transform: translate(-50%, -50%);
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: 32px;
        text-align: center;
      }
      [data-composition-id="08-cta-outro"] .lockup-row {
        position: relative;
        display: flex;
        align-items: center;
        gap: 24px;
      }
      [data-composition-id="08-cta-outro"] .o-symbol {
        width: 100px; height: 100px;
        filter: drop-shadow(0 0 40px rgba(169,176,240,0.6));
        opacity: 0;
      }
      [data-composition-id="08-cta-outro"] .o-symbol svg { width: 100%; height: 100%; }
      [data-composition-id="08-cta-outro"] .o-wordmark {
        font-family: "Inter", sans-serif;
        font-weight: 600;
        font-size: 144px;
        letter-spacing: -0.04em;
        background: linear-gradient(180deg, #ffffff 0%, #cccccc 60%, #888888 100%);
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
        background-clip: text;
        color: transparent;
        text-shadow: 0 0 60px rgba(255,255,255,0.3);
        opacity: 0;
      }
      [data-composition-id="08-cta-outro"] .shimmer {
        position: absolute;
        top: 0; left: 0;
        width: 200px; height: 100%;
        background: linear-gradient(90deg, transparent 0%, rgba(255,255,255,0.55) 50%, transparent 100%);
        filter: blur(4px);
        transform: translateX(-200%);
        opacity: 0;
        mix-blend-mode: screen;
        pointer-events: none;
      }
      [data-composition-id="08-cta-outro"] .o-tagline {
        font-family: "Instrument Serif", serif;
        font-style: italic;
        font-size: 44px;
        color: rgba(255,255,255,0.85);
        letter-spacing: 0.005em;
        max-width: 1200px;
        line-height: 1.25;
        opacity: 0;
      }
      [data-composition-id="08-cta-outro"] .o-cta {
        margin-top: 12px;
        padding: 18px 40px;
        border-radius: 999px;
        font-family: "Geist", sans-serif;
        font-weight: 500;
        font-size: 28px;
        letter-spacing: 0.02em;
        color: #fff;
        background: linear-gradient(135deg, rgba(94,106,210,0.3), rgba(169,176,240,0.2));
        border: 1px solid rgba(169,176,240,0.5);
        box-shadow: 0 0 40px rgba(94,106,210,0.3), inset 0 1px 0 rgba(255,255,255,0.25);
        backdrop-filter: blur(12px);
        opacity: 0;
      }
      [data-composition-id="08-cta-outro"] .vignette {
        position: absolute; inset: 0; pointer-events: none;
        background: radial-gradient(ellipse at center, transparent 30%, rgba(0,0,0,0.95) 95%);
        opacity: 0.75;
      }
      [data-composition-id="08-cta-outro"] .grain {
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
        const SLOT = 5;
        const tl = gsap.timeline({ paused: true });
        const sel = (q) => `[data-composition-id="08-cta-outro"] ${q}`;

        // Lockup row fades in
        tl.to(sel('.o-symbol'), { opacity: 1, duration: 0.5, ease: 'power2.out' }, 0);
        tl.to(sel('.o-wordmark'), { opacity: 1, duration: 0.5, ease: 'power2.out' }, 0.1);

        // Tagline fades up
        tl.fromTo(sel('.o-tagline'),
          { opacity: 0, y: 20 },
          { opacity: 1, y: 0, duration: 0.6, ease: 'power3.out' }, 0.5);

        // CTA button fades up with bounce
        tl.fromTo(sel('.o-cta'),
          { opacity: 0, scale: 0.9 },
          { opacity: 1, scale: 1, duration: 0.5, ease: 'back.out(1.3)' }, 0.9);

        // Shimmer sweep — fire at 1.2, 3.0, 4.5 (every ~1.5-1.8s)
        const shimmer = (t) => {
          tl.set(sel('.shimmer'), { opacity: 1, xPercent: -120 }, t);
          tl.to(sel('.shimmer'), { xPercent: 400, duration: 0.7, ease: 'power2.inOut' }, t);
          tl.to(sel('.shimmer'), { opacity: 0, duration: 0.1 }, t + 0.65);
        };
        shimmer(1.2);
        shimmer(3.0);
        shimmer(4.5);

        // Gentle vignette breath across the hold
        tl.to(sel('.vignette'), { opacity: 0.85, duration: 2.5, yoyo: true, repeat: 1, ease: 'sine.inOut' }, 0);

        // Law #11 anchor
        tl.to({}, { duration: SLOT }, 0);
        window.__timelines = window.__timelines || {};
        window.__timelines['08-cta-outro'] = tl;
      })();
    </script>
  </div>
</template>
```

- [ ] **Step 2: Splice into index.html**

```html
      <!-- Beat 08 — CTA outro (25–30s) -->
      <div class="beat-layer"
        data-composition-id="08-cta-outro"
        data-composition-src="compositions/08-cta-outro.html"
        data-start="25" data-duration="5" data-track-index="0"
        data-width="1920" data-height="1080"></div>
```

- [ ] **Step 3: Lint + preview + sign-off**

```bash
npx hyperframes lint
```

`http://localhost:3002/?comp=08-cta-outro`. Wait for Nate.

- [ ] **Step 4: Commit**

```bash
git add video-projects/linear-promo-30s/compositions/08-cta-outro.html \
        video-projects/linear-promo-30s/index.html
git commit -m "feat(linear): beat 08 — CTA outro with 5s hold + shimmer"
```

---
