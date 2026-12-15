# Standalone HyperFrames Slideshow Harness

These patterns are a **temporary workaround** for standalone demos opened via the bare player bundle. The durable solution is engine-hosted: a future slideshow mode of `preview` / studio present mode will host the composition over the real HyperFrames engine, which drives seek-timelines frame-by-frame, owns the gesture frame, and reads the slideshow island directly from the composition. When that ships, most of this collapses and compositions authored the normal way will just work. Do not treat this as the blessed authoring model.

Until then, work around three facts:

1. The composition must expose a seekable `window.__timelines.root` timeline. Anything outside that seek path (Three.js loops, imperative entrances) must be self-driving.
2. `<hyperframes-slideshow>` reads the slideshow island from its **own innerHTML**, not from the composition the player loads. Duplicate the island into the wrapper.
3. The composition runs in the player's **iframe**; keypresses and pointer events land on the **parent page**. Wrapper-owned SFX/global audio lives in the parent, where the activation token is reliable. Normal slide media stays in the composition and is stopped by the slideshow player on slide exit.

## The parent wrapper

For public or user-facing projects, make the wrapper the root `index.html` so opening the project runs the slideshow, and put the raw composition at a separate path such as `composition/index.html`. Repo examples may call the wrapper `demo.html`; that is a reference pattern, not the preferred handoff name.

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My Deck — Slideshow Demo</title>
    <!-- Both global bundles register the custom elements; no import map needed. -->
    <script src="../../../packages/player/dist/hyperframes-player.global.js"></script>
    <script src="../../../packages/player/dist/slideshow/hyperframes-slideshow.global.js"></script>
    <style>
      *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
      html, body { width: 100%; height: 100%; overflow: hidden; background: #111; }
    </style>
  </head>
  <body>
    <!-- tabindex="0" is critical: the element binds keydown (ArrowLeft/Right,
         Space, Backspace) to itself and cannot receive focus without it. -->
    <hyperframes-slideshow tabindex="0" style="display:block; position:relative; width:100vw; height:100vh">
      <hyperframes-player interactive style="position:absolute; inset:0" src="composition/index.html"></hyperframes-player>

      <!-- DUPLICATED ISLAND — keep in sync with the island inside the composition.
           Update this copy whenever slides/fragments/hotspots/sequences change. -->
      <script type="application/hyperframes-slideshow+json">
        {
          "slides": [
            { "sceneId": "scene-one", "notes": "..." },
            { "sceneId": "scene-two", "notes": "...", "fragments": [8.3, 8.6] }
          ],
          "slideSequences": [
            { "id": "branch-one", "label": "Branch label",
              "slides": [{ "sceneId": "branch-scene", "notes": "..." }] }
          ]
        }
      </script>
    </hyperframes-slideshow>
    <!-- The built-in nav capsule renders Present; do not add a wrapper-level button.
         Wrapper-owned audio player lives here — see Audio/SFX below. -->
  </body>
</html>
```

`interactive` is required for decks with clickable page content or media controls. Without it, iframe pointer events are disabled by the player shell and a click on the composition can read as a play/pause toggle instead of a slide interaction.

### Per-slide `autoplay`

`"autoplay": true` on a slide plays that slide's first `<video>` from the start when the presenter lands on it. The slideshow still holds — it never auto-advances — so the presenter clicks Next when ready. Use it only when the video **is** the slide's primary content and its natural end is the cue to advance (a cold-open promo, a demo clip let run). Do not use it for background/ambient loops or footage talked over; those start on the presenter's own cue via `interactive`. One autoplay clip per slide (the first `<video>` in the scene).

### Presenter media, visualizers, notes

Presenter/audience mode syncs slide position over a deck-scoped `BroadcastChannel`. If the presenter drives media inside the composition (play, pause, seek, mute, rate), mirror the native media events over the same channel, with the media element as source of truth. A `BroadcastChannel` message carries no user activation into the audience window, so audience playback tries muted first; if `media.play()` still rejects, show an audience-side unlock control and retry from the stored play intent after a gesture instead of chasing `timeupdate`. Publish only from presenter mode — audience muted autoplay is a local workaround, not shared state.

Custom visualizers (waveform, beat-grid, canvas, timeline) wire visual state to the native media element and `media.currentTime`, never an independent timer. Do not use `requestAnimationFrame` inside compositions for media sync; composition lint rejects wall-clock loops. Prefer `requestVideoFrameCallback()` with native `timeupdate`/seek events as fallback, and use a dedicated marker such as `data-media-sync-wired` — reusing one `data-wired` flag for both "timeline rendered" and "listeners attached" makes pre-rendered HTML skip listener setup.

The shared presenter already renders speaker notes as an editable textarea stored in `localStorage`; do not add deck-specific note editors when it is available.

Full bridge, visualizer, and notes-storage code: see Detail Files.

## Playhead-driven scene visibility

Without the engine, a `root` GSAP timeline on the composition's own clock drives scenes: the visibility controller reads `root.time()` in the timeline's `onUpdate` and shows only the active scene. Scene backgrounds must be `transparent` if a Three.js canvas sits behind them; the body/html background and scene inline `background` supply the visual fill.

Converting an existing page: preserve its design, motion language, interaction, and media behavior, and translate scroll-driven camera movement into slideshow navigation rather than recreating literal page scroll. Details and the navigation-camera transition pattern are in Detail Files. Before validation, resolve source font variables — lint accepts concrete stacks (`system-ui, sans-serif`, `ui-monospace, monospace`) or local `@font-face`, not `font-family: var(--f-body)`.

```html
<!-- In the composition -->
<style>
  .scene-frame {
    position: absolute; top: 0; left: 0;
    width: 1920px; height: 1080px; overflow: hidden;
    opacity: 0; visibility: hidden; /* opacity:0 alone still blocks clicks */
    pointer-events: none;           /* inactive scenes must not swallow events */
  }
</style>

<!-- First scene's elements carry their final non-hidden state
     (content-visible-at-rest) so the deck is not blank before the
     controller fires; it calls updateVisibility(0) synchronously. -->
<div id="scene-cover" class="scene-frame clip" data-composition-id="cover"
     data-start="0" data-duration="9" style="background: transparent"><!-- content --></div>
<div id="scene-problem" class="scene-frame clip" data-composition-id="problem"
     data-start="9" data-duration="9" style="background: transparent"><!-- content --></div>

<script>
  (function () {
    window.__timelines = window.__timelines || {};
    var tl = gsap.timeline({ paused: true });
    tl.to({}, { duration: 108 }); // single to() = seekable range; use total seconds
    window.__timelines["root"] = tl;
  })();
</script>

<script>
  (function () {
    var scenes = [ // all scenes, including branch scenes
      { id: "scene-cover", start: 0, end: 9 },
      { id: "scene-problem", start: 9, end: 18 },
    ];
    var lastActiveId = null;
    function updateVisibility(t) {
      for (var i = 0; i < scenes.length; i++) {
        var s = scenes[i], el = document.getElementById(s.id);
        if (!el) continue;
        var active = t >= s.start && t < s.end;
        el.style.opacity = active ? "1" : "0";
        el.style.visibility = active ? "visible" : "hidden";
        el.style.pointerEvents = active ? "auto" : "none";
        if (active && lastActiveId !== s.id) {
          lastActiveId = s.id;
          fireEntrance(el); // see Entrances below
        }
      }
      // fragment reveals here — see Entrances below
    }
    window.__hfSetTime = updateVisibility;
    updateVisibility(0); // first slide immediately, no blank on load
    var root = window.__timelines && window.__timelines["root"];
    if (root) root.eventCallback("onUpdate", function () { updateVisibility(root.time()); });
  })();
</script>
```

## Imperative entrances and fragments

Seek-timeline tweens never fire without the engine. Fire imperative `gsap.from()` calls each time a scene becomes active; they run on GSAP's own ticker, independent of any playhead. Mark eyebrows, headlines, subheads, and card grids with `[data-anim]`.

Fragment reveals use playhead-crossing: the controller fires an animation the first time the playhead passes each fragment's hold-time. Bunch hold-times within the first 300–500 ms of the scene so successive ArrowRight presses feel like snappy sequential reveals. Fragment items start at `opacity: 0` in CSS; the entrance driver does not touch them until crossing. Reset fragment state on scene re-entry.

```js
function fireEntrance(sceneEl) {
  var animEls = sceneEl.querySelectorAll("[data-anim]");
  if (!animEls.length) return;
  gsap.from(animEls, { opacity: 0, y: 28, duration: 0.4, stagger: 0.07,
    ease: "power2.out", overwrite: true }); // overwrite cancels in-flight on rapid changes
}

// Absolute composition-timeline seconds, bunched near the scene start.
var fragments = [
  { time: 9.3, id: "prob-item1", revealed: false },
  { time: 9.6, id: "prob-item2", revealed: false },
];
function revealFragment(id) {
  var el = document.getElementById(id);
  if (el) gsap.fromTo(el, { opacity: 0, x: -24 },
    { opacity: 1, x: 0, duration: 0.35, ease: "power2.out", overwrite: true });
}
// Inside updateVisibility(t):
for (var f = 0; f < fragments.length; f++) {
  if (!fragments[f].revealed && t >= fragments[f].time) {
    fragments[f].revealed = true;
    revealFragment(fragments[f].id);
  }
}
// On scene re-entry, reset that scene's fragments:
if (active && lastActiveId !== s.id && s.id === "scene-problem") {
  for (var f = 0; f < fragments.length; f++) {
    fragments[f].revealed = false;
    var pEl = document.getElementById(fragments[f].id);
    if (pEl) gsap.set(pEl, { opacity: 0, clearProps: "transform" });
  }
}
```

## The scenes bootstrap postMessage

`<hyperframes-slideshow>` needs each scene's time range to map a `sceneId` to a playhead position; without the engine injecting it, the composition posts it manually after load. Post from the composition, not the wrapper. Include **every** scene — main line, branch, hotspot-only — or the component cannot seek to the omitted ones. `id` must match `data-composition-id`; `start`/`duration` in seconds. Branch scenes appear here but not in the island's main `slides` array.

```js
(function () {
  var FPS = 30, totalSeconds = 108; // match the composition's data-duration
  var scenes = [
    { id: "cover", start: 0, duration: 9 },
    { id: "problem", start: 9, duration: 9 },
    { id: "market-sizing", start: 99, duration: 9 }, // branch scene, listed last
  ];
  function postTimeline() {
    parent.postMessage({ source: "hf-preview", type: "timeline",
      durationInFrames: totalSeconds * FPS, scenes: scenes }, "*");
  }
  // ~300ms after load, to let the parent settle
  if (document.readyState === "complete") setTimeout(postTimeline, 300);
  else window.addEventListener("load", function () { setTimeout(postTimeline, 300); });
})();
```

## Audio/SFX

Wrapper-owned SFX lives in the parent: browsers require user activation for `AudioContext`/`play()`, an iframe the user never clicked in is often autoplay-blocked, and the keypress lands on the parent. Normal slide media stays in the composition; the player stops it automatically on slide/sequence changes via `hyperframes-player.stopMedia()` (iframe `<video>`/`<audio>`, runtime WebAudio, adopted parent proxies). Same-slide fragment reveals do not stop media, and global parent audio such as `audio-src` is left alone. Do not hand-roll per-slide cleanup.

Every copied `<video>`/`<audio>` with a `src` must be timed for HyperFrames ownership, with `data-has-audio="true"` only for audible media (muted loops omit it) and never `preload="none"`:

```html
<video src="assets/demo.mp4" controls playsinline preload="metadata"
       data-start="0" data-duration="96" data-has-audio="true"></video>
```

Iframe media belongs to the iframe's DOM realm: parent fallback code must not test `el instanceof HTMLMediaElement` (it fails and leaves videos audible). Use `el.ownerDocument.defaultView.HTMLMediaElement` or a tag/duck-type guard before setting `muted` or calling `pause()`.

### Mute: `<hyperframes-slideshow sound>`

Add the `sound` boolean attribute and the component renders a speaker button as the leftmost item in the nav capsule; without `sound` (decks without audio) the control is hidden. It tracks `muted` (default `false`, exposed via getter), reflects `data-hf-muted` on the host when muted, applies mute globally to child player media and top-level page `<audio>`/`<video>`, and dispatches `CustomEvent("hf-sound", { detail: { muted }, bubbles: true, composed: true })` on every toggle. After clicking it, every composition `<video>`/`<audio>` should report `muted: true` — browser-check that.

Detached `new Audio(...)` clips are not in the DOM, so the parent player mirrors `hf-sound` onto each clip and gates playback on it. The composition posts cues **unconditionally** and never tracks mute; do not add a mute button inside the composition (the old `#sfx-mute` pattern is removed).

```js
// Composition:
function playSfx(name) {
  try { parent.postMessage({ type: "hf-sfx", name: name }, "*"); } catch (e) {}
}
// playSfx("advance" | "back" | "branch-enter" | "fragment") at transition points.

// Parent: mirror mute onto detached clips, skip play while muted.
var muted = false;
slideshow.addEventListener("hf-sound", function (e) {
  muted = e.detail && e.detail.muted === true;
  Object.keys(clips).forEach(function (name) { clips[name].muted = muted; });
});
```

The full parent player (preloaded clips, first-gesture unlock priming, message handler) and SFX sourcing are in Detail Files. Source each clip with `npx hyperframes media-use resolve --type sfx --intent "<whoosh | click | transition>" --project .`, copy files to a local `sfx/` directory beside the wrapper, and reference them by relative path — never fetch SFX at render time.

## Three.js (optional)

Ambient 3D behind the slides: own `requestAnimationFrame` loop independent of the seek timeline; one persistent canvas updated in place per scene; renderer creation guarded in try/catch with `console.error` silenced during init and restored in `finally` (WebGL may be unavailable headless — on failure hide the canvas and expose no-op stubs, do not start the loop); canvas fixed at `z-index: 0`, `pointer-events: none`, behind scene frames at `z-index: 1`; scene frames `transparent` with a radial-gradient scrim on the text container, not the frame; expose `window.__threeApplyMood(sceneKey)` so the visibility controller switches colors/sub-objects/clear color per scene. Keep the bottom-right ~360×140px nav-capsule zone clear of bright 3D/content, or add a background-matching gradient overlay there. Full setup code and scrim CSS: see Detail Files.

## Foot-gun checklist

| Symptom | Cause / fix |
| --- | --- |
| No slide counter, no prev/next | Island not duplicated into the wrapper's `<hyperframes-slideshow>` |
| Click/transition sounds silent | Wrapper SFX in the iframe; move clips + unlock to the parent, post `{type:'hf-sfx',name}` |
| Scenes stacked / wrong slide at load | No root timeline + `onUpdate` visibility controller |
| Blank slides, `[data-anim]` invisible at rest | `updateVisibility(0)` not called synchronously on load |
| ArrowLeft/Right dead | No `tabindex="0"` on `<hyperframes-slideshow>` |
| 3D never visible | Opaque scene background occluding the canvas; use `transparent` + text scrim |
| Console noise headless, loop starts anyway | Unguarded `new THREE.WebGLRenderer(...)`; silence, guard on non-null |
| Hotspot navigates but slide blank | Branch scene missing from the bootstrap `scenes` manifest |
| Bright element behind the nav pill | Content in the bottom-right ~360×140px zone |
| Visualizer drifts from the video | Own timer instead of media events / `media.currentTime` |
| Pre-rendered timeline skips media listeners | One `data-wired` flag meaning two things; split into `data-timeline-rendered` and `data-media-sync-wired` |
| Audience follows slides, not play/pause/seek | Presenter media events not bridged over `BroadcastChannel` |
| Audience time jumps, video never plays | Remote play blocked; muted-first, then unlock button, stop chasing `timeupdate` |
| Presenter audio mutes itself | Audience muted autoplay publishing back; publish from presenter only |
| Lint errors on copied media | Missing `data-start`/`data-duration`/`data-has-audio`, or `preload="none"` |
| StaticGuard font-family errors | `var(--f-*)` kept as font-family; use concrete stacks or `@font-face` |
| Converted scroll source snaps between slides | No navigation-camera transition; disable it for measurement/load/resize/validation seeks |

## Detail Files

Open each with `muse.read` when its condition applies.

- `~/workspace/custom-skills/video/hyperframes-slideshow-standalone-media-bridge.md` — presenter/audience media bridge code, custom media visualizer wiring, editable-notes storage contract for custom wrappers. Open when the presenter drives composition media, a visualizer is custom, or the shared presenter chrome is unavailable.
- `~/workspace/custom-skills/video/hyperframes-slideshow-standalone-converted-pages.md` — preserving a converted source page, scroll-to-camera translation, navigation camera transition code. Open when converting an existing page into a deck.
- `~/workspace/custom-skills/video/hyperframes-slideshow-standalone-audio-threejs.md` — full parent SFX player (clips, unlock priming, cue handler, sourcing) and Three.js setup with scrim CSS. Open when wiring wrapper SFX or a 3D canvas.
