# Linear promo — audio wiring, verification, and render (Tasks 13–17)

Step-by-step detail for Tasks 13–17 of the Linear promo plan. Open when wiring audio, running the Law #11 diagnostic, verifying the draft frame by frame, or rendering the final MP4.

## Task 13: Wire audio — warm pad + 3 SFX as sibling `<audio>` elements

**Files:**
- Modify: `video-projects/linear-promo-30s/index.html`

- [ ] **Step 1: Add audio mix to index.html**

In `video-projects/linear-promo-30s/index.html`, replace the `<!-- Audio mix (filled in during Task 13) -->` comment with:

```html
      <!-- Audio: warm ambient pad (full piece) -->
      <audio
        data-start="0" data-duration="30" data-track-index="1" data-volume="0.15"
        src="assets/warm-pad.mp3"></audio>

      <!-- SFX: whoosh at 3.8s (whip transition in beat 01) -->
      <audio
        data-start="3.8" data-duration="0.4" data-track-index="2" data-volume="0.20"
        src="assets/sfx-whoosh-1.mp3"></audio>

      <!-- SFX: whoosh at 6.0s (morph transition in beat 02) -->
      <audio
        data-start="6.0" data-duration="0.5" data-track-index="3" data-volume="0.20"
        src="assets/sfx-whoosh-2.mp3"></audio>

      <!-- SFX: twinkle at 8.3s (brand reveal in beat 03) -->
      <audio
        data-start="8.3" data-duration="0.5" data-track-index="4" data-volume="0.20"
        src="assets/sfx-twinkle.mp3"></audio>
```

The `<audio>` elements sit INSIDE the root `<div id="root">...</div>` but OUTSIDE any beat-layer — they are siblings at the root level, following the pattern from `hyperframes-sizzle/index.html`.

- [ ] **Step 2: Lint**

```bash
npx hyperframes lint
```

Expected: clean. Warnings about `data-duration` on SFX tails bleeding past adjacent beats are acceptable — that's the design.

- [ ] **Step 3: Commit**

```bash
git add video-projects/linear-promo-30s/index.html
git commit -m "feat(linear): wire warm pad + whip/twinkle SFX audio mix"
```

---

## Task 14: Law #11 timeline-duration diagnostic across all 8 compositions

**Files:**
- None — diagnostic check only

- [ ] **Step 1: Start the preview server**

```bash
cd "video-projects/linear-promo-30s"
npx hyperframes preview
```

Expected: Studio runs on http://localhost:3002. Leave it running.

- [ ] **Step 2: Open the master comp preview in a real browser**

Open `http://localhost:3002/` (root preview — the whole 30s piece) in a browser window where devtools can be opened.

- [ ] **Step 3: Run the diagnostic in devtools console**

Paste into the devtools console of that browser window:

```js
const p = document.querySelector('hyperframes-player');
const iw = p.shadowRoot.querySelector('iframe').contentWindow;
console.table(Object.fromEntries(Object.entries(iw.__timelines).map(([k, v]) =>
  [k, +v.duration().toFixed(4)])));
```

Expected output: a table showing each `data-composition-id` and its timeline `duration()`. Every value must be `>=` the corresponding `data-duration`:

| composition-id | expected duration | must be ≥ |
|---|---|---|
| 01-problem-type | 4 | 4 |
| 02-card-to-logo | 4 | 4 |
| 03-brand-reveal | 2 | 2 |
| 04-benefits-flowchart | 4.8 | 4.8 |
| 05-product-surfaces | 4.7 | 4.7 |
| 06-wheel-pillars | 2.5 | 2.5 |
| 07-foundation | 3 | 3 |
| 08-cta-outro | 5 | 5 |

- [ ] **Step 4: Fix any shortfalls**

If any composition's timeline is shorter than its slot, edit that composition's script section and increase the Law #11 anchor duration. For example, if `03-brand-reveal` reads `1.95` instead of `2`, the issue is that a tween chains to `2.0` but the anchor at `0` is being overridden; adjust to:

```js
tl.to({}, { duration: SLOT + 0.05 }, 0);  // small buffer
```

Keep the buffer ≤ 0.1s — anything more is a symptom of a different design issue.

- [ ] **Step 5: Re-run diagnostic — confirm all clean, commit any fixes**

Re-paste the console snippet. When every timeline reads ≥ its slot:

```bash
# Commit only if you edited anything
git add video-projects/linear-promo-30s/compositions/
git commit -m "fix(linear): Law #11 timeline padding diagnostic clean"
```

If no changes were needed, skip the commit.

---

## Task 15: Render a draft + visual verification (MANDATORY before final render)

**Files:**
- Create: `video-projects/linear-promo-30s/renders/linear-promo-draft.mp4`
- Create: `video-projects/linear-promo-30s/renders/frames/*.png`

This is the mandatory visual-verification gate. Do NOT skip to final render.

- [ ] **Step 1: Render the draft**

From inside `video-projects/linear-promo-30s/`:
```bash
npx hyperframes render --quality draft --output renders/linear-promo-draft.mp4
```

Expected: MP4 appears at `renders/linear-promo-draft.mp4`, ~30s duration, ~5-20MB (draft is CRF 28).

- [ ] **Step 2: Extract verification frames — one per beat + transition mid-points**

Run from inside `video-projects/linear-promo-30s/`:
```bash
mkdir -p renders/frames

# Beat centers (visual confirmation of each scene's hero moment)
for t in 0.5 1.5 3.0 3.8 5.0 6.5 7.5 8.5 9.5 10.5 12.5 13.8 14.5 15.5 17.0 18.5 20.0 21.0 22.5 23.5 27.0 29.0; do
  ffmpeg -y -ss $t -i renders/linear-promo-draft.mp4 -frames:v 1 -q:v 2 "renders/frames/t${t}.png"
done

# Transition seams (catches black-frame flashes)
for t in 3.95 7.95 9.95 14.75 19.45 21.95 24.95; do
  ffmpeg -y -ss $t -i renders/linear-promo-draft.mp4 -frames:v 1 -q:v 2 "renders/frames/seam-${t}.png"
done
```

- [ ] **Step 3: Open each frame with the Read tool**

For EACH PNG in `renders/frames/`, call `Read` on its absolute path. This loads the image into the model context — filename alone is not enough. The visual-verification memory (`feedback_visual_verification.md`) mandates actually viewing every frame.

Read each frame and verify:

**Per-beat hero-frame checks:**
- `t0.5.png` (Beat 01 early) — grid visible, black canvas, no stray content
- `t1.5.png` (Beat 01 mid) — "Product" or "management" visible with chrome gradient
- `t3.0.png` (Beat 01 dolly) — "broken" scaling, visible grid tilt
- `t3.8.png` (Beat 01 whip) — white streak visible across frame
- `t5.0.png` (Beat 02 red card) — red card visible, no hard edges
- `t6.5.png` (Beat 02 morph) — symbol transition — should NOT be an empty black frame
- `t7.5.png` (Beat 02 symbol rise) — L-bracket visible on light pillar
- `t8.5.png` (Beat 03 wordmark) — "Linear" wordmark + symbol lockup
- `t9.5.png` (Beat 03 hold) — same lockup, shimmer may be mid-sweep
- `t10.5.png` (Beat 04 Fast) — "Fast" visible, magenta comet trail present
- `t12.5.png` (Beat 04 Focused) — flowchart in blue
- `t13.8.png` (Beat 04 AI-native) — flowchart in neon yellow/orange
- `t14.5.png` (Beat 04 exit) — AI-native halo visible
- `t15.5.png` (Beat 05 Plan) — phone mockup + screenshot-plan.png visible, "Plan" headline
- `t17.0.png` (Beat 05 Build) — laptop mockup + screenshot-build.png, micro-caption visible
- `t18.5.png` (Beat 05 Monitor) — second phone + screenshot-monitor.png
- `t20.0.png` (Beat 06 wheel start) — chrome wheel + Plan panel visible
- `t21.0.png` (Beat 06 wheel mid) — all three panels visible, wheel mid-rotation
- `t22.5.png` (Beat 07 callback) — single L-bracket spinning
- `t23.5.png` (Beat 07 cluster) — three L-brackets + "For teams and agents" headline
- `t27.0.png` (Beat 08 CTA) — wordmark + tagline + button all visible
- `t29.0.png` (Beat 08 late hold) — same lockup, no black frame

**Per-seam checks** — confirm continuity at every beat boundary:
- `seam-3.95.png` — Beat 01 → 02 handoff (whip peak, should be bright not black)
- `seam-7.95.png` — Beat 02 → 03 handoff (should show symbol settling / wordmark entering)
- `seam-9.95.png` — Beat 03 → 04 handoff (shouldn't be fully black)
- `seam-14.75.png` — Beat 04 → 05 handoff
- `seam-19.45.png` — Beat 05 → 06 handoff
- `seam-21.95.png` — Beat 06 → 07 handoff
- `seam-24.95.png` — Beat 07 → 08 handoff

**Red flags that require a fix:**
- Any seam frame is pure black → Law #11 violation, re-run Task 14 diagnostic
- Text overflow past frame edges
- Screenshots missing / broken PNG icon inside device bezel
- Symbol cropped by bezel
- Grid/vignette/grain missing from any scene → scene isn't on-brand

- [ ] **Step 4: Fix any issues found, re-draft, re-verify**

For each failure, open the responsible composition, fix the issue (timing tweak, CSS adjustment, asset path fix), re-lint, and loop back to Step 1. Do NOT proceed to Task 16 until all frames pass.

- [ ] **Step 5: Commit the draft + frames as a verification snapshot**

```bash
# renders/ is typically gitignored; if so, skip the renders. Commit frame checks only if they're small enough.
# If the project's .gitignore excludes renders/, this step is a no-op.
git status
```

If anything staged:
```bash
git add video-projects/linear-promo-30s/
git commit -m "verify(linear): draft render + frame-by-frame visual pass"
```

---

## Task 16: Rendered-MP4 preview gate (gate 2)

**Files:**
- None — user review gate

- [ ] **Step 1: Serve the renders directory on port 8080**

From inside `video-projects/linear-promo-30s/renders/`:
```bash
cd renders
npx serve . -p 8080 -n
```

Leave it running in the background.

- [ ] **Step 2: Hand Nate the URL + wait for sign-off**

Give Nate: `http://localhost:8080/linear-promo-draft.mp4`

Tell him explicitly: "Scrub the full MP4. Confirm pacing, audio sync, all three signature moves (color recolor 13.8s, chrome wheel 20–21s, 5s outro hold 25–30s) read correctly. Reply 'ship it' when ready for the final render."

WAIT for his explicit sign-off. If he asks for changes, go back to the specific task's composition file, fix, re-lint, re-draft, loop through visual verification again, and re-present the new draft.

---

## Task 17: Final render + delivery

**Files:**
- Create: `video-projects/linear-promo-30s/renders/linear-promo-final.mp4`

- [ ] **Step 1: Clear any stale cache**

```bash
rm -rf node_modules/.cache
```

- [ ] **Step 2: Render at standard quality**

From inside `video-projects/linear-promo-30s/`:
```bash
npx hyperframes render --quality standard --output renders/linear-promo-final.mp4
```

Expected: MP4 at `renders/linear-promo-final.mp4`, ~30s, CRF 18, visually lossless at 1080p. Render time typically 2–5 minutes.

- [ ] **Step 3: Verify the final MP4**

```bash
ffprobe -v error -show_entries format=duration -of default=nw=1:nk=1 renders/linear-promo-final.mp4
ls -lh renders/linear-promo-final.mp4
```

Expected: duration within 30.00 ± 0.05s. File size 30–100MB.

- [ ] **Step 4: Spot-check the final render**

Extract 3 frames from the final to verify it's not corrupted:
```bash
ffmpeg -y -ss 0.5 -i renders/linear-promo-final.mp4 -frames:v 1 -q:v 2 renders/frames/final-t0.5.png
ffmpeg -y -ss 15.0 -i renders/linear-promo-final.mp4 -frames:v 1 -q:v 2 renders/frames/final-t15.png
ffmpeg -y -ss 27.0 -i renders/linear-promo-final.mp4 -frames:v 1 -q:v 2 renders/frames/final-t27.png
```

`Read` each of the three final-*.png frames. Confirm they match the draft at those timestamps (same visual content, just cleaner encoding).

- [ ] **Step 5: Report to Nate**

Send a message summarizing:
- Final path: `video-projects/linear-promo-30s/renders/linear-promo-final.mp4`
- Duration: `<exact duration>s`
- File size: `<size>`
- Any known caveats (if Linear screenshots were mocked vs. real, if any beat was trimmed)

- [ ] **Step 6: Commit (if renders/ is not gitignored)**

```bash
git status
```

If the final MP4 is in the gitignored list (check `.gitignore`), skip this commit — that's expected. Otherwise:
```bash
git add video-projects/linear-promo-30s/renders/linear-promo-final.mp4
git commit -m "render(linear): final 1080p standard-quality MP4"
```

---

