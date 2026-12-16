# Linear promo — scaffold and assets (Tasks 1–4)

Step-by-step detail for Tasks 1–4 of the Linear promo plan. Open when scaffolding or acquiring logo, screenshots, or audio.

## Task 1: Scaffold the project folder

**Files:**
- Create: `video-projects/linear-promo-30s/meta.json`
- Create: `video-projects/linear-promo-30s/hyperframes.json`
- Create: `video-projects/linear-promo-30s/compositions/` (empty dir)
- Create: `video-projects/linear-promo-30s/assets/` (empty dir)
- Create: `video-projects/linear-promo-30s/renders/` (empty dir)
- Create: `video-projects/linear-promo-30s/index.html` (stub — wires no comps yet)

- [ ] **Step 1: Make the folder tree**

Run from workspace root:
```bash
mkdir -p "video-projects/linear-promo-30s/compositions"
mkdir -p "video-projects/linear-promo-30s/assets"
mkdir -p "video-projects/linear-promo-30s/renders"
```

- [ ] **Step 2: Write `meta.json`**

Path: `video-projects/linear-promo-30s/meta.json`

```json
{
  "id": "linear-promo-30s",
  "name": "Linear — 30s Promo (Infinite-style)",
  "createdAt": "2026-04-17T00:00:00.000Z",
  "width": 1920,
  "height": 1080,
  "fps": 30
}
```

- [ ] **Step 3: Write `hyperframes.json`**

Path: `video-projects/linear-promo-30s/hyperframes.json`

```json
{
  "$schema": "https://hyperframes.heygen.com/schema/hyperframes.json",
  "registry": "https://raw.githubusercontent.com/heygen-com/hyperframes/main/registry",
  "paths": {
    "blocks": "compositions",
    "components": "compositions/components",
    "assets": "assets"
  }
}
```

- [ ] **Step 4: Write the initial `index.html` stub**

Path: `video-projects/linear-promo-30s/index.html`

This stub declares the root 30s composition with no sub-comps yet. Each comp-authoring task will splice a `<div class="beat-layer" ...>` into the root.

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=1920, height=1080" />
    <title>Linear — 30s Promo</title>
    <script src="https://cdn.jsdelivr.net/npm/gsap@3.14.2/dist/gsap.min.js"></script>
    <style>
      * { margin: 0; padding: 0; box-sizing: border-box; }
      html, body {
        margin: 0;
        width: 1920px;
        height: 1080px;
        overflow: hidden;
        background: #000;
        color: #fff;
      }
      .beat-layer {
        position: absolute;
        top: 0; left: 0;
        width: 1920px;
        height: 1080px;
      }
      .cap {
        position: absolute;
        bottom: 72px;
        left: 50%;
        transform: translateX(-50%);
        padding: 12px 22px;
        border-radius: 14px;
        background: rgba(10, 8, 5, 0.55);
        backdrop-filter: blur(8px);
        font: 500 24px/1.3 "Geist", "Inter", sans-serif;
        color: #fff;
        z-index: 50;
      }
    </style>
  </head>
  <body>
    <div
      id="root"
      data-composition-id="linear-promo-30s"
      data-start="0"
      data-duration="30"
      data-width="1920"
      data-height="1080"
    >
      <!-- Sub-compositions will be inserted here as we author each beat -->

      <!-- Audio mix (filled in during Task 13) -->
    </div>
  </body>
</html>
```

- [ ] **Step 5: Verify scaffold with the HyperFrames CLI**

Run from inside `video-projects/linear-promo-30s/`:
```bash
cd "video-projects/linear-promo-30s"
npx hyperframes lint
```

Expected: lint runs without a crash. Warnings about empty sub-comps are fine — we have zero yet. If lint reports an error about `meta.json` or `hyperframes.json` shape, fix field typos before moving on.

- [ ] **Step 6: Commit**

```bash
git add video-projects/linear-promo-30s/
git commit -m "scaffold: linear-promo-30s project (meta, hf config, index stub)"
```

---

## Task 2: Acquire Linear branding assets (logo + symbol SVG)

**Files:**
- Create: `video-projects/linear-promo-30s/assets/linear-logo.svg`
- Create: `video-projects/linear-promo-30s/assets/linear-symbol.svg`

We're tracing from linear.app's inline SVG marks. Not downloading binary assets from their CDN — just the SVG path data, which is public DOM.

- [ ] **Step 1: Fetch the live Linear homepage and extract the wordmark SVG**

Using Playwright (already installed in the workspace `node_modules`), run this one-off Node script from the workspace root. Save it as `video-projects/linear-promo-30s/scripts/extract-logo.js`:

```bash
mkdir -p "video-projects/linear-promo-30s/scripts"
```

Path: `video-projects/linear-promo-30s/scripts/extract-logo.js`

```js
const { chromium } = require('playwright');
const fs = require('fs');
const path = require('path');

(async () => {
  const browser = await chromium.launch({ headless: true });
  const page = await browser.newPage({ viewport: { width: 1920, height: 1080 } });
  await page.goto('https://linear.app', { waitUntil: 'networkidle' });

  // Linear's header has an inline SVG logo. Find it — the first SVG in the <header> or nav with width >= 70.
  const svgs = await page.$$eval('svg', nodes =>
    nodes.map(n => ({ html: n.outerHTML, bbox: n.getBoundingClientRect() }))
  );

  // Print all SVGs' bboxes so we can identify the right one.
  console.log(JSON.stringify(svgs.map(s => s.bbox), null, 2));

  // Heuristic: wordmark has width > 70 and height < 40; symbol is roughly square (~24-32px).
  const wordmark = svgs.find(s => s.bbox.width > 70 && s.bbox.height < 40);
  const symbol   = svgs.find(s => Math.abs(s.bbox.width - s.bbox.height) < 4 && s.bbox.width > 20);

  const outDir = path.join(__dirname, '..', 'assets');
  if (wordmark) fs.writeFileSync(path.join(outDir, 'linear-logo.svg'), wordmark.html);
  if (symbol)   fs.writeFileSync(path.join(outDir, 'linear-symbol.svg'), symbol.html);

  await browser.close();
  console.log('Wordmark saved:', !!wordmark, '| Symbol saved:', !!symbol);
})();
```

Run from workspace root:
```bash
node "video-projects/linear-promo-30s/scripts/extract-logo.js"
```

Expected output: `Wordmark saved: true | Symbol saved: true`. If both are `false` or the bbox dump shows no matching SVG, inspect the dump and adjust the heuristic (their DOM may have changed).

- [ ] **Step 2: Verify the SVGs render correctly**

Open each file — confirm it starts with `<svg` and contains `<path` elements. If the symbol file got the wordmark instead (or vice versa), swap them manually. You can eyeball shape by pasting into https://codepen.io or saving as `.html` and opening in a browser, but don't get stuck — the goal is a clean SVG asset; if the trace is imperfect we'll replace by hand in a later task.

- [ ] **Step 3: Fallback if Playwright extraction failed**

If Step 1 failed and both SVGs are empty/wrong, hand-roll the Linear L-bracket symbol. The Linear symbol is a parallelogram "L" — two trapezoids forming a stylized bracket. Save as `linear-symbol.svg`:

```xml
<svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <linearGradient id="lg" x1="0" y1="0" x2="1" y2="1">
      <stop offset="0%" stop-color="#5E6AD2"/>
      <stop offset="100%" stop-color="#8A92E8"/>
    </linearGradient>
  </defs>
  <path d="M 20 15 L 80 15 L 80 35 L 40 35 L 40 85 L 20 85 Z" fill="url(#lg)"/>
</svg>
```

And `linear-logo.svg` (wordmark — text "Linear" in Inter Display 600):

```xml
<svg viewBox="0 0 360 80" xmlns="http://www.w3.org/2000/svg">
  <text x="0" y="60" font-family="'Inter Display', 'Inter', sans-serif" font-weight="600" font-size="72" fill="#fff">Linear</text>
</svg>
```

Only use the fallback if Step 1 genuinely failed. Prefer real trace.

- [ ] **Step 4: Commit**

```bash
git add video-projects/linear-promo-30s/assets/linear-logo.svg \
        video-projects/linear-promo-30s/assets/linear-symbol.svg \
        video-projects/linear-promo-30s/scripts/extract-logo.js
git commit -m "assets(linear): logo + symbol SVG"
```

---

## Task 3: Capture Linear UI screenshots (Plan, Build, Monitor)

**Files:**
- Create: `video-projects/linear-promo-30s/assets/screenshot-plan.png`
- Create: `video-projects/linear-promo-30s/assets/screenshot-build.png`
- Create: `video-projects/linear-promo-30s/assets/screenshot-monitor.png`
- Create: `video-projects/linear-promo-30s/scripts/capture-screens.js`

- [ ] **Step 1: Write the Playwright capture script**

Path: `video-projects/linear-promo-30s/scripts/capture-screens.js`

```js
const { chromium } = require('playwright');
const path = require('path');

(async () => {
  const browser = await chromium.launch({ headless: true });
  const page = await browser.newPage({
    viewport: { width: 1920, height: 1080 },
    deviceScaleFactor: 2
  });

  // linear.app/plan, /build, /monitor are the three pillar landing pages as of 2026-04-17.
  const pages = [
    { url: 'https://linear.app/plan',    out: 'screenshot-plan.png' },
    { url: 'https://linear.app/build',   out: 'screenshot-build.png' },
    { url: 'https://linear.app/monitor', out: 'screenshot-monitor.png' },
  ];

  const outDir = path.join(__dirname, '..', 'assets');

  for (const { url, out } of pages) {
    console.log(`Capturing ${url} ...`);
    await page.goto(url, { waitUntil: 'networkidle', timeout: 45000 });
    // Let lazy assets + fonts settle.
    await page.waitForTimeout(1500);
    // Scroll a bit to land on the hero product visual rather than the top banner.
    await page.evaluate(() => window.scrollTo({ top: 400, behavior: 'instant' }));
    await page.waitForTimeout(500);
    await page.screenshot({
      path: path.join(outDir, out),
      fullPage: false,
      clip: { x: 0, y: 0, width: 1920, height: 1080 }
    });
    console.log(`Saved ${out}`);
  }

  await browser.close();
})();
```

- [ ] **Step 2: Run the capture**

From workspace root:
```bash
node "video-projects/linear-promo-30s/scripts/capture-screens.js"
```

Expected: three PNGs appear in `assets/`, each roughly 200KB–2MB depending on content.

- [ ] **Step 3: Visually verify each screenshot**

Use the Read tool on each PNG file path to confirm:
- `screenshot-plan.png` shows a Linear planning/roadmap UI (Gantt chart, project view, issue list — anything product-ish)
- `screenshot-build.png` shows issues, an editor, or a workflow view
- `screenshot-monitor.png` shows analytics, charts, or activity feed

If any screenshot is the generic marketing site hero with no product UI visible, adjust the `scrollTo` `top` value in the script (try 800, 1200, or 2000) and re-run. Keep iterating until each image shows Linear's actual app surface.

If Linear has removed dedicated `/plan` etc. URLs, fall back to `https://linear.app` and scroll to specific anchor positions — inspect the live site, note which scroll offsets show which pillars, and update the script.

- [ ] **Step 4: If real captures fail or look wrong, hand-craft mock screens in HTML/CSS**

Fallback: if after Step 3 iteration we still can't get three clean screenshots, spec allows us to hand-build stylized mock Linear screens as HTML/CSS panels inside the composition instead of using PNGs. We'd skip the image files and use styled divs inside `05-product-surfaces.html` instead.

- [ ] **Step 5: Commit**

```bash
git add video-projects/linear-promo-30s/assets/screenshot-*.png \
        video-projects/linear-promo-30s/scripts/capture-screens.js
git commit -m "assets(linear): UI screenshots for Plan/Build/Monitor surfaces"
```

---

## Task 4: Acquire audio — warm ambient pad + 3 SFX

**Files:**
- Create: `video-projects/linear-promo-30s/assets/warm-pad.mp3`
- Create: `video-projects/linear-promo-30s/assets/sfx-whoosh-1.mp3`
- Create: `video-projects/linear-promo-30s/assets/sfx-whoosh-2.mp3`
- Create: `video-projects/linear-promo-30s/assets/sfx-twinkle.mp3`

- [ ] **Step 1 (optional fallback only): Inventory shared music at workspace root**

Run from workspace root:
```bash
ls *.mp3 assets/*.mp3 2>/dev/null
```

We know the workspace root has:
- `♨️ Free Lofi Music (For Videos) - _Faithful Mission_ by Artificial.Music 🇨🇦 [ ezmp3.cc ].mp3`
- `Epic Inspirational Hip-Hop by Infraction [No Copyright Music]  Motivation.mp3`

Neither is a warm ambient pad, so the plan synthesizes one in Step 2 and does not use these. Only if synthesis is rejected: either could be a bed if filtered aggressively; prefer the lofi track, it's closer to "ambient."

- [ ] **Step 2: Generate a 30s warm pad from ffmpeg sine synthesis (deterministic, no licensing)**

This is the cleanest option — generates a three-voice sine drone mixed together, fades in/out. No external source needed.

Run from inside `video-projects/linear-promo-30s/`:
```bash
ffmpeg -y \
  -f lavfi -i "sine=frequency=110:duration=30,volume=0.4" \
  -f lavfi -i "sine=frequency=165:duration=30,volume=0.3" \
  -f lavfi -i "sine=frequency=220:duration=30,volume=0.25" \
  -filter_complex "[0:a][1:a][2:a]amix=inputs=3:duration=longest:normalize=0,afade=t=in:st=0:d=1.5,afade=t=out:st=28.5:d=1.5,lowpass=f=1200,volume=0.8[out]" \
  -map "[out]" -c:a libmp3lame -b:a 128k assets/warm-pad.mp3
```

Expected: creates a 30s MP3 at `assets/warm-pad.mp3`. Duration should be ~30s (ffprobe to verify).

- [ ] **Step 3: Verify duration**

```bash
ffprobe -v error -show_entries format=duration -of default=nw=1:nk=1 assets/warm-pad.mp3
```

Expected: `30.000000` (or within 0.05s).

- [ ] **Step 4: Generate SFX — two whooshes and a twinkle**

For whooshes, use a filtered noise burst. For the twinkle, use a short high-frequency sine decay.

```bash
# Whoosh 1 — 0.4s, filtered white noise with sweep
ffmpeg -y \
  -f lavfi -i "anoisesrc=color=white:duration=0.4:amplitude=0.6" \
  -filter_complex "highpass=f=200,lowpass=f=6000,afade=t=in:st=0:d=0.05,afade=t=out:st=0.2:d=0.2,volume=0.7" \
  -c:a libmp3lame -b:a 128k assets/sfx-whoosh-1.mp3

# Whoosh 2 — 0.4s, slightly different freq profile
ffmpeg -y \
  -f lavfi -i "anoisesrc=color=pink:duration=0.4:amplitude=0.6" \
  -filter_complex "highpass=f=150,lowpass=f=4500,afade=t=in:st=0:d=0.08,afade=t=out:st=0.15:d=0.25,volume=0.7" \
  -c:a libmp3lame -b:a 128k assets/sfx-whoosh-2.mp3

# Twinkle — 0.5s, two sine tones decaying
ffmpeg -y \
  -f lavfi -i "sine=frequency=2200:duration=0.5" \
  -f lavfi -i "sine=frequency=3300:duration=0.5" \
  -filter_complex "[0:a][1:a]amix=inputs=2:duration=longest,afade=t=out:st=0.05:d=0.45,volume=0.5" \
  -c:a libmp3lame -b:a 128k assets/sfx-twinkle.mp3
```

Expected: three MP3s under `assets/`, each < 20KB.

- [ ] **Step 5: Verify SFX files**

```bash
ls -la assets/sfx-*.mp3 assets/warm-pad.mp3
```

All four files present, reasonable sizes.

- [ ] **Step 6: Commit**

```bash
git add video-projects/linear-promo-30s/assets/*.mp3
git commit -m "assets(linear): warm pad + whoosh/twinkle SFX generated via ffmpeg"
```

---
