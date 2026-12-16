# Demo gallery

Index of the 88 demos (81 with a preview GIF, 7 inspection tools without one).
Each entry below has a heading and a one-line gloss; the preview,
the exact command that produced it, and the full "look for" note are in the
detail file named under its group heading (see Detail Files at the end).
For a complete edit of spoken footage, follow the
[subtitled Reels walkthrough](../examples/reels-walkthrough.md).

The pictures come from `demos/footage/`: clips AI-generated with Google Veo (the
people and places in them do not exist) and a few shot on a phone. The sound is
synthetic, so every pause and level a demo measures is a fact of the build; a few
demos (HDR10, a panorama, a frame sequence) use a synthetic picture too.
`reframe_talk`, `filler_en` and `pauses_en` use AI-generated speech. Each "after"
is produced by running one of this repo's scripts on its source. Rebuild the
material with:

```bash
python3 demos/build.py            # or: npm run demo
python3 demos/build.py --list     # what gets built
python3 demos/build.py --only captions_ja
```

The full-resolution `<name>_before.mp4`, `<name>_after.mp4` and side-by-side
`<name>.mp4` land in `demos/out/` (gitignored). Only the small previews are
committed, and the build fails if any of them exceeds 500 KB. In every preview
the left half is the input and the right half is what the command produced —
except where the burnt-in labels say otherwise, for a demo comparing two
settings (a lossless cut against an accurate one) rather than a before against
an after. The inspection tools at the end have no picture: they answer a
question instead of changing one, so the command is the demo.

The unabridged gallery is generated from the demo table in `demos/build.py`
(`python3 demos/build.py --docs` rewrites this file in full, replacing this
index); a `feat` PR is expected to add its demo to that table and here — see
[CONTRIBUTING.md](../CONTRIBUTING.md).

## Captions & text

Full previews, commands and notes: `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-demos-captions-text.md`.

### Burned-in captions (English)

`caption.py`: plain-text cues become an SRT rendered by libass; outline and margin come from the flags.

### Phrase-aware line breaks

`caption.py --wrap phrase` (1.16 default) vs `measured` (1.15): never breaks inside a word or ends a line on an article/preposition; caption text is never rewritten to fit.

### Caption size fitted to the cue

`caption.py --fit-size on` (1.17 default) drops the size until the cue fits `--max-lines 2` instead of splitting it into two cues; stops above the 4.5%-of-frame-height floor.

### Three subtitle tracks in one file

`caption.py --mode mux`: en/ja/es SRTs ride as toggleable language-tagged streams; video and audio copied bit for bit, nothing burnt in.

### Japanese captions

`caption.py`: Japanese cues get a CJK font automatically, so no box-glyph tofu.

### Chinese captions

`caption.py`: Han text line-breaking and font switch handled without a `--font` flag.

### Korean captions

`caption.py`: Hangul wins script detection even with Latin words mixed into the cue.

### Arabic captions

`caption.py`: right-to-left text shaped by libass; Latin fragments inside stay left-to-right.

### Animated pop captions with karaoke

`caption.py --animate pop --karaoke`: each cue scales in and the highlight colour walks word by word.

### Emoji captions in colour

`caption.py --emoji mono` (libass, monochrome/missing) vs `--emoji-assets`: one PNG per emoji cluster composited over the caption, ASS reserving the exact gap so text does not move.

### Hindi lower third, shaped

`graphics.py --template lower-third --text-render ass`: Devanagari routed through libass; drawtext does not reorder the i-matra and drops the final matra (drawtext uses harfbuzz on no build).

### Lower third

`graphics.py --template lower-third`: name and role slide in from the left and out again; no image asset.

### Title card

`graphics.py --template title`: centred title and subtitle fade in over the first seconds, rest untouched.

## Picture

Full previews, commands and notes: `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-demos-picture-1.md` (logo overlay–seamless loop) and `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-demos-picture-2.md` (insert still–multicam energy).

### Logo overlay with fade

`overlay.py`: semi-transparent logo fades in at 0.5 s and out before the end; picture unchanged.

### HDR10 to SDR

`color.py --to-sdr --tonemap hable`: PQ/BT.2020 tone-mapped to BT.709; on an SDR screen the 'before' is the washed-out one.

### 16:9 to 9:16 by cropping

`fit.py --aspect 9:16 --fit crop`: vertical frame cut from the centre; full height, sides lost.

### Check a vertical crop for lost motion

`fit.py --fit crop --json` reports `crop_content_off_centre` and suggests a shift; `--crop-x 1` keeps the moving block and reports `crop_check.verdict: ok`.

### A talking head made vertical (AI-generated footage)

`fit.py --crop-x 0.27` places the 9:16 frame on the speaker instead of centre-cutting her face; source is AI-generated footage.

### 16:9 to 9:16 by padding

`fit.py --fit pad --pad-fill blur`: wide frame kept whole, gap above/below filled with a blurred copy.

### Speed change to hit a duration

`fit.py --duration 4 --method speed`: 8 s retimed to 4 s, pitch-corrected; JSON reports `large_speed_change` factor 2.

### Reverse

`reverse.py`: picture and audio both run backwards.

### Join with a cross fade

`join.py --transition fade --duration 0.8`: two clips become one with a dissolve in the middle.

### Join through black

`join.py --transition fadeblack`: the cut dips to black instead of blending the pictures.

### 16:9 to 9:16 on a blurred background

`fit.py --fit blur`: nothing cropped, no black bars; wide frame centred on a blurred, dimmed copy of itself.

### Lossless cut vs. accurate cut

`cut.py` stream copy snaps to the nearest keyframe before the asked 2.05 s; `--accurate` re-encodes and starts on the asked frame.

### Cut out a range, keep the rest

`cut.py --remove 2-4 --accurate`: drops the middle two seconds and joins the rest; output finishes two seconds early.

### Frame-exact cut, re-encoding only the ends

`cut.py --smart` 1.3–6.6 s: frame-exact but re-encodes only 1.3–2 s and 6–6.6 s matched to source H.264; middle GOPs are the source's own packets, verified before writing (build fails otherwise).

### Lossless cut that starts where asked

`cut.py --edit-list`: stream copy keeps the MP4 edit list hiding keyframe pre-roll, so picture starts at the asked 2.05 s (`start_snapped: false`); players ignoring edit lists show the pre-roll.

### Cuts that land on the beat

`cut.py --snap beats`: start moved 30 ms to the nearest measured onset; tempo/beats/confidence in JSON, and below `--min-confidence` it refuses rather than inventing a grid.

### Crop to an exact rectangle

`crop.py --x 320 --y 120 --width 640 --height 480`: literal rectangle, no aspect maths; refused rather than rounded if it does not fit.

### Detect letterbox bars, then remove them

`cropdetect.py` measures letterbox bars and prints the rectangle; `crop.py` cuts them off — measuring and deciding stay two commands.

### Pad the timeline with black

`pad.py --start 1 --end 1`: a second of black and silence each end; the timeline grows, the frame does not (that is `fit.py --fit pad`).

### Freeze frame under a title

`freeze.py --at 2 --hold 1.5` under a `graphics.py` title: clip stops for the hold, everything after is pushed later, nothing lost.

### Loop a short clip

`loop.py --times 4`: 1.5 s clip repeated back to back; seam unsmoothed, a non-looping clip shows its cut.

### A seamless loop

`loop.py --times 4 --crossfade 0.4`: last 0.4 s fades into the first, so each repeat runs into the next.

### A still card dropped into the timeline

`insert.py` turns one PNG into a 2 s zoom/pan clip; `join.py` cross-fades it between two shots.

### Numbered stills into a clip

`sequence.py`: 24 `frame_%04d.png` stills become one 8 fps clip; frame list resolved and checked on disk before ffmpeg reads it.

### Speed ramp

`speedramp.py`: 2x, then 0.35x, then 1.5x in one pass; audio pitch-corrected throughout.

### Denoise

`denoise.py --strength high` (hqdn3d): grain out, fine detail softens with it — that is the trade.

### Deinterlace

`deinterlace.py --mode frame --parity tff` (yadif): combing on moving edges woven back into progressive frames.

### Stabilize shaky footage

`stabilize.py` (vidstab two passes): handheld jitter cancelled, 5% crop hides the exposed edges.

### Straighten a tilted horizon

`straighten.py --degrees -5 --fit crop`: tilt removed, scaled just enough to leave no corner gaps, costing a thin border.

### Redact a rectangle

`redact.py --mode blur`: one given rectangle blurred, rest untouched; finds no faces and no plates.

### Remove a fixed logo

`redact.py --mode delogo`: fixed logo rectangle filled from surrounding picture; moving logos/inpainting out of scope, box must sit 1 px inside the frame.

### 360 panorama to a flat view

`sphere.py` (v360): 2:1 equirectangular mapped to a rectilinear view, yaw 40°, pitch −10° — a headset viewport baked into a file.

### Green screen onto a generated background

`background.py` draws a gradient plate from nothing; `overlay.py --chromakey` keys the green subject onto it.

### A graphic rendered as its own alpha layer

`background.py --transparent` canvas + `graphics.py --keep-alpha` lower third written with alpha (qtrle here, ProRes 4444 by default), checked frame by frame, then `overlay.py` lays it over footage; the layer alone can go to an editor.

### Pieces of one layer at their own times

`overlay.py --place 0-1.5@0.5 --place 4-5.5@3.5`: two ranges of one layer at their own times in one pass, hidden between, no full-length transparent layer rendered first.

### Apply a .cube LUT

`color.py --lut look.cube`: 3D LUT at full strength; same flag takes a vendor Log-to-709 transform or a creative look — the file decides.

### Primary colour correction

`color.py --correct`: typed values only — exposure +0.25, contrast 1.25, saturation 1.3, 7000 K, gamma 1.1.

### Broadcast legal levels

`color.py --legalize bt709`: clamp before encoding on the 4:2:0 picture (16–235 luma, 16–240 chroma), then the encoded file is measured and passes with up to 1% of a frame's samples out of range; build fails unless that check passes (`--quality 8` keeps this pattern inside).

### 2x2 comparison grid

`grid.py`: four clips letterboxed into 2x2 cells (not stretched), source name burnt in, only input 0's audio carried.

### B-roll cutaway

`broll.py --at 2 --duration 3 --audio a`: picture cuts to the insert while A-roll audio runs; output exactly as long as the A-roll.

### Two cameras, one cut list

`multicam.py --switch 0-2:0,2-4:1,4-6:0`: camera B's 0.6 s offset measured by cross-correlation, both aligned, then cut on the given ranges.

### Crop centred on the measured motion

`cropdetect.py --motion-centre` reports where motion sits per second and never picks a reframe; `crop.py` aimed at the measured centroid beats the naive centre crop.

### Auto-switch to whichever camera is loudest

`multicam.py --switch energy --min-shot 1`: auto-cuts to whichever camera is loudest at each moment.

## Audio

Full previews, commands and notes: `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-demos-audio.md`.

### Filler words cut from real speech (AI-generated footage)

`silence.py --filler --words …words.json --margin 0`: 'er' and 'um' cut from AI-generated speech, sentence plays straight through.

### Pauses tightened, more room left after a sentence (AI-generated footage)

`silence.py --sentence-min-silence 0.3 --sentence-margin-tail 0.3`: 1.5 s sentence pauses shrink to 0.4 s; a within-sentence pause keeps 0.15 s. AI-generated speech.

### Silence removal

`silence.py` with `--timemap` CSV: 'after' freezes where material was cut; the CSV maps kept ranges source↔cut for re-timing subtitles.

### Loudness normalisation to -14 LUFS

`loudness.py -I -14 --tp -1`: quiet programme brought to −14 LUFS without clipping (showwavespic before/after).

### 5.1 to stereo downmix

`audio.py --downmix`: 5.1 folded to stereo with ITU-R BS.775 weights; centre/surrounds audible, LFE dropped, nothing clips.

### Music bed with ducking

`audio.py --music … --duck --duck-amount 12`: bed drops 12 dB under speech, returns in pauses.

### Music bed placed at an exact time

`audio.py --music … --music-start 2`: music absent for the first 2 s of the 8 s mix.

### Faster at the same pitch, to an exact length

`audio.py --tempo 1.25 --sample-rate 44100 --length-samples 176400`: faster at same pitch, cut at exactly 4 s of samples; result's `length_samples` counts written samples.

### External mic aligned to the camera

`sync.py --replace-audio --json`: external mic aligned to camera by envelope; measured offset and confidence printed.

### Audio rendered as a waveform video

`waveform.py --style waveform` (showwaves): audio-only file rendered as a waveform clip carrying the same audio it draws.

### Inspect a cut on the source and edited waveforms

`cut.py` + `waveform.py --at/--window`: cut marked at 2 s on the source waveform PNG and at 0 s on the trimmed one.

### Audio episode as a shareable audiogram

`background.py` plate + `waveform.py --image --position strip --title … --text cues` (or `render.py --template audiogram`): audiogram with title and burnt-in captions; picture generated, no cover art invented.

### An accurate cut to Matroska audio

`cut.py --accurate` to `.mka`: selected three seconds verified as FLAC audio in Matroska.

### Speech-aware silence removal keeps the breaths

`silence.py --speech-aware`: 0.25 s in-sentence breath measured (0.12 s floor) but kept as shorter than `--min-silence 0.6`; only the 1 s sentence-boundary pause is cut.

### Korean filler words cut by the built-in list

`silence.py --filler`: Korean hesitations 음/어 cut by the built-in list; 음악은 stays — a filler matches a whole word, never a prefix.

## Delivery & checks

Full previews, commands and notes: `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-demos-delivery-projects-inspection.md`.

### Reels export, then checked

`export.py --preset reels --fit crop` makes the 1080x1920 deliverable; `check.py --platform reels` reports spec row by row, exits non-zero on FAIL.

### TikTok delivery template

`render.py --template tiktok --cues …`: reframe, captions clear of TikTok UI, −14 LUFS, tiktok preset and platform check in one command.

### Proxy vs. master, shown at the same size

`proxy.py --width 320 --quality 34 --fps 12`: both halves shown at the same cell size — proxy is smaller on disk and cheaper to decode, not smaller on screen; softness is the point.

## Projects & inspection

Full previews, commands and notes: `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-demos-delivery-projects-inspection.md`.

### Whole edit from one project file

`render.py project.json --fast`: clips, transition, captions and title card from JSON in one pass; `--export-timeline` writes OTIO and XML.

### A keyed video layer in a project

`render.py project_pip.json`: 16:9 reframed to 9:16 on blurred background, green-screen clip keyed at the bottom; overlays run after fit, so `"scale": 540` is the delivered frame's full width.

### Contact sheet

`look.py --tiles 4x3`: twelve timecoded frames in one PNG — fastest way to confirm an edit landed.

### Scene detection into a highlight reel

`scenes.py --highlights 2 --edl …` (scdet) ranks scenes and writes ranges; `cut.py --segments` turns the proposal into a reel. Ranking is a proxy for interest, not a judgement.

### Chapter marks written into the container

`metadata.py --chapters … --title …`: streams copied bit for bit; chapter list read back with ffprobe as a player timeline strip.

### Chapters proposed from measured structure

`metadata.py --auto-chapters --from scenes`: timestamps from measured pauses/scene cuts, titles deliberately 'Chapter 1..N' — skill proposes where, caller says what.

### Shots labelled static / pan / motion

`scenes.py --shots --json`: optical-flow proxy per detected shot, labelled static/pan/motion — a measurement, not an edit.

## Inspection

Full commands and notes: `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-demos-delivery-projects-inspection.md`.

### probe.py

Duration, fps and VFR suspicion, frame size, codecs, pixel format/colour tags, audio channels/sample rate — one JSON document, or one line per file with `--compact`.

### verify.py

Runs the whole toolchain over your own files, PASS/FAIL table one row per tool per file; synthetic fixtures cannot show what a real phone container does.

### batch.py

Applies one recipe to a folder with a content-hash cache; `--dry-run` prints what it would run, skip as unchanged, and where outputs land.

### check.py --content

Adds content rows: black/frozen frames, silence share, 20 ms–1 s dropouts, single-frame flashes, flat-colour first frame; first five times listed, failing rows name a fix.

### check.py --levels

Counts out-of-legal-range luma/chroma samples every frame (bt709 16–235/16–240, or EBU R 103 −1..103% luma), worst frame time and min/max Y/U/V; `color.py --legalize` measures its output the same way.

### check.py --expect-changed

`--compare old.mp4 --expect-changed 12-18`: frame-by-frame subtraction on a 32x18 grid FAILs on undeclared changes (finds a 200x60 box SSIM >0.99 misses), WARNs if the declared span did not change; `--expect-audio-changed` does the same in 0.1 s windows, ignoring untouched AAC re-encodes ≥64 kbps.

### report.py

`report.py --before raw.mov --after final.mp4`: one self-contained HTML page — before/after contact sheets, loudness, platform check table, exact commands.

## Detail Files

- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-demos-captions-text.md` — the 13 captions & text demos in full (preview GIF, exact command, look-for). Open with `muse.read` when reproducing or checking a caption/text demo.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-demos-picture-1.md` — picture demos 1–22 in full, logo overlay through seamless loop. Open with `muse.read` for those commands and caveats.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-demos-picture-2.md` — picture demos 23–43 in full, insert still through multicam energy. Open with `muse.read` for those commands and caveats.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-demos-audio.md` — the 15 audio demos in full. Open with `muse.read` for those commands and caveats.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-demos-delivery-projects-inspection.md` — delivery & checks (3), projects & inspection (7) and inspection tools (7) in full. Open with `muse.read` for those commands and caveats.
