# ffmpeg-skill changelog archive — 3.9.3 to 3.8.22

Verbatim release entries from the 3.15.1–3.8.0 archive (`kajisho5-ffmpeg-skill-changelog-3-15-to-3-8.md` is the index), newest first. Open this file only for a question about these versions; current behaviour is in `kajisho5__ffmpeg-skill/SKILL.md` and its `CHANGELOG.md`.

## 3.9.3
_Automated release: version and notes generated from pull requests merged since 3.9.2._
### Fixed

- **`.aif`, `.aiff` and `.caf` outputs are written; a `.wma` output the run would encode into is refused (#517).** The audio
  extensions the skill reads were wider than the ones it had a codec for, and the rest were taken
  for a video container: `cut.py` (except a stream copy of PCM), `audio.py`, `silence.py` and
  `loudness.py` given `-o x.aiff`
  (or `.aif`, `.caf`) failed inside ffmpeg (`kind: ffmpeg`) after a dry run had planned it, an
  audio `join.py` refused it as a video container and `render.py`'s podcast delivery as a copied
  `.mp4`. They are written as 16-bit PCM (`pcm_s16be`, the AIFF and CAF muxers' own codec; a
  stream copy keeps a PCM source's), lossless like `.wav`, so a bitrate is refused for them. (`cut.py --accurate` reports `precision: sample` for them, as for `.wav`.) `-o
  x.wma` completed, verified, with H.264 and AAC in an ASF file; a run that would encode into `.wma`
  is now refused as `kind: input` (reason `output_extension_unsupported`, a hint naming the
  extensions the tools write), dry runs included, whether the name came from `-o` or a `.wma`
  input's default, and before `loudness.py`'s and `silence.py`'s measuring pass. A stream copy of
  WMA sound into `.wma` (`cut.py` without `--accurate`, `--segments` too, and `metadata.py`) is
  kept, as it was; a copy that `cut.py`'s length check would re-encode is refused instead, the
  copy removed (`--tolerance -1` keeps it). A copy that fails leaves the file `--overwrite` named untouched. A `render.py` project is
  refused where it would write a `.wma`: a single uncut WMA clip no stage touches is delivered as it
  was, and a `--stop-after` preview is not refused for a delivery it does not write. Checked on FFmpeg 6.1.1 by probing the written files
  (wmav1 and wmav2 sources).
- **A still picture given to `export.py` or `join.py` is refused as an input, naming `insert.py`
  (#531).** `export.py STILL` wrote one frame (0.04 s) with `verified: true` in each preset tried
  (`youtube`, `reels`, `h265`, `prores`, `copy`, and `prores4444` from an RGBA still; `gif` failed
  in its muxer), and every preset is now refused; `join.py` joined one frame
  under `--transition none`, refused a transition as "too short" (and planned it in a dry run), and
  refused `--copy` as a stream mismatch. Each is now the refusal `cut.py` and the others give a still
  since 3.9.0, a dry run included; `insert.py STILL --duration T` makes the clip. A `render.py`
  project with a still clip meets it through its join or export stage.
- fix: aif, aiff and caf outputs are written, a .wma encode is refused; a still given to export or join is refused (#550)

## 3.9.2
_Automated release: version and notes generated from pull requests merged since 3.9.1._

### Fixed

- **A variable-frame-rate cut lays its frame grid from its start (#538).** `cut.py --start`
  (plain and `--accurate`) and `fit.py --method trim --from-center` conform a VFR picture and
  then drop their seek margin on the output side; the grid was laid from the first decoded frame,
  so the cut landed between two slots and the encoder's rate rounded the picture again. On a
  27 fps average clip `cut.py --start 0.45` showed every flash 24 ms after its beep, `--start 0.2`
  33 ms, and `fit.py --duration 3.1 --method trim --from-center` 24 ms; the grid is now laid
  from the cut (a frame takes the slot its time rounds to and stays until the next frame's
  slot, so a slot inside a gap keeps the frame before it), and the same runs measure -13, -4 and -13 ms
  (the 27 fps grid's own rounding). A constant-rate source and `fit.py --fps` are unchanged.
- **A variable-frame-rate hold or pad at the start keeps its last frame (#538).**
  `freeze.py --at 0` and `pad.py --start` without `--end` conformed after `tpad`'s start pad,
  which passes the clip's end on without the pad, so the conform ended at the last frame's start:
  134 frames of 135 for `--hold 1` / `--start 1` on a 27 fps average clip. A VFR picture is now
  conformed before `freeze.py --at 0` holds it and before `pad.py` pads it (with or without
  `--end`), and the hold or the padding ahead of the clip is whole frames of the delivered rate,
  with the sound delayed by the same frames (`--start 0.5` pads 14 frames, 0.519 s, as a
  constant-rate source pads whole frames of its own rate). Constant-rate sources are unchanged.
  Measured on FFmpeg 6.1.1; CI runs 7.1, 8 and 9.
- fix: a variable-frame-rate cut lays its grid from its start; a hold or pad at the start keeps its last frame (#549)

## 3.9.1
_Automated release: version and notes generated from pull requests merged since 3.9.0._

### Fixed

- **Caches read in a dry run and stored after the inputs changed (#540).**
  - `batch.py --dry-run` serves an item a real run would serve from the cache, as before
    (`cached: true`), but its summary line no longer counts that row's `cut.py` calls as planned:
    they are what the run that stored them measured, and the row has no
    `cut_possible_reencode_reason`. The line now says the planned calls and the cached ones apart.
    `cut_stream_copy` counts both, as a real run's does. A cached row's `verified` under
    `--dry-run` is the stored run's, which the contract now says.
  - `render.py --cache` makes a stage's key again when the stage ends and stores the artifact only
    when it is unchanged. A `--brand` logo or font (or any input) changed while the stage ran was
    drawn, stored under the old file's key, and served once the old file was put back. A stage
    whose key, made again when it ends, is not the key it started with now stores nothing and
    records a `cache_inputs_changed` skip; `batch.py` has done the same since #537. A change that
    is undone before the stage ends, the file's fingerprint restored, is not seen.
- fix: a batch dry run says a cached row's cuts apart from its plans, and render stores a stage only under the key its inputs still have (#546)

## 3.9.0
_Automated release: version and notes generated from pull requests merged since 3.8.23._

### Added

- **`fit.py` says where the picture sits in the frame it wrote (#519).** After a reframe
  (`--aspect`, `--width` or `--height`) the result carries `picture`: the picture's rectangle
  `{x, y, width, height}` in the written frame, `frame_share` (its share of the frame's area),
  `scale` (its width over the source's) and the source pixels `--fit crop` cut on each side
  (`cropped`). It is measured, not judged: ffmpeg runs the frame's own filters on a white and a
  black frame of the source's size and pixel format, and the picture is where the two differ, so
  `--aspect 9:16 --width 360` on a 640x360 clip reports 360x202 at y 218 in a 360x640 frame, as
  the written file has it (no frame of the source is decoded). A picture scaled down with no `--width`/`--height`
  asked gets a note. `subject_framing` stays in `unverified`.

### Fixed

- **A still picture given where a clip with a length is needed is refused as an input (#531).**
  `cut.py` wrote 0.04 s with `verified: true` from `--start 0` and failed as `kind: output` past
  the one frame; `fit.py --duration` refused a speed of 0.00x or wrote one frame as verified
  (`--method trim`); `freeze.py`, `speedramp.py` and `loop.py` quoted a length of 0.000;
  `metadata.py --chapters` failed inside ffmpeg. Each is now `kind: input`, naming the still and
  `insert.py`, which makes a clip of one. `freeze.py --at 0` still holds a still's one frame.
- **`look.py --at` past a still's one frame, and `--compare` past either clip's end, is refused
  (#531).** Both were `kind: output` ("not written"), where a plain clip with a time past its end
  got a `kind: input` refusal; `--compare` checked neither picture's length. `--at 0` on a TGA
  still (which image2 gives a length of one frame) wrote nothing and now shows it.
- **`stabilize.py` takes an RGB source (#531).** vid.stab aborts on RGB (a PNG still, a qtrle
  or RGB `.mov`: `kind: ffmpeg`); both passes now stabilize a YUV 4:4:4 copy, converted to BT.709
  as every SDR RGB re-encode is (an HDR or BT.2020 one by FFmpeg's own conversion, as on every
  other line), and a note says so. The output's pixel format is the encoder line's,
  as before (`probe.video.pix_fmt`).
- **`caption.py --fonts-dir DIR --font NAME` reports the font libass drew with (#531).** With no
  face named NAME in DIR, libass asks fontconfig, and the result said
  `font_used.substituted: false` whatever it got. DIR is now read for the face (`fc-scan`); without
  one, the font is reported as a run without `--fonts-dir` reports it: `substituted: true`, with a
  `font_substituted` fallback, only when fontconfig gives another family. A face counts as found
  only as libass 0.17 matches one: the folder's own files (not subfolders), by family name, or by
  full name for TrueType and PostScript name for CFF. A file is named only for a face in exactly
  the asked style (upright, regular or `--bold`) or one asked by its full or PostScript name; a
  folder holding the family in other styles only gets `file: null` and a note, since libass then
  chooses among those and the installed faces. `font_used` names one face: libass draws a glyph
  it lacks from another face, not recorded.
- feat: fit reports where the picture sits; a still where a clip is expected is refused, stabilize takes RGB input (#543)

## 3.8.23
_Automated release: version and notes generated from pull requests merged since 3.8.22._

### Fixed

- **`cut.py` says when a copied audio extraction leaves out a late sound's lead (#515).** A
  stream copy to an audio file (`-o x.m4a` without `--accurate`) starts at the sound's first
  packet, so for a source whose sound starts after `--start` the silence before it was left out
  and the extraction was early against its picture; the result only said the file was short. An
  `audio_lead_dropped` warning (`{seconds, segments}`) and a note now say how much went and that
  `--accurate` keeps it, in a dry run too (which says, for a lead of `--tolerance` or more, that a
  run re-encodes and pads instead when the copy comes out `--tolerance` or more short). The
  copy itself is unchanged.
- **`crop.py` and `stabilize.py` keep the source's subtitle track (#520).** They left it to
  FFmpeg's default stream selection, which on FFmpeg 6.1 drops an MP4's mov_text track; they now
  keep it as `fit.py` and `color.py` do, and report `dropped_non_av_streams`. Every tool that keeps
  subtitles this way (`fit`, `color`, `crop`, `stabilize`, `graphics`, `overlay`, `audio`,
  `loudness`, `proxy`, `deinterlace`, `denoise`, `redact`, `sphere`, `straighten`, `pad --end`,
  `freeze` of the last frame) now converts a text track to the output container's own format
  (mov_text in MP4/MOV, SubRip in Matroska) instead of dropping it when the container changes. A
  data stream the container refuses beside it (a timecode track into Matroska) still makes the
  retry drop both, reported as before.
- **`overlay.py --fade` fades the layer out when `--end` comes before the fade would finish
  (#517).** With `--end` at or before `--fade` an image layer faded in and vanished at full
  strength; the fade-out is now cut to the layer's window, for image and text layers alike.
- fix: a late-starting sound in a copied extraction is reported, subtitle tracks kept by crop and stabilize, an overlay's fade-out cut to its window (#542)

## 3.8.22
_Automated release: version and notes generated from pull requests merged since 3.8.21._

### Fixed

- **`reverse.py` keeps a variable-rate picture with its sound (#523).** `reverse` gives the
  reversed frames the forward timestamps in order, so a VFR source's gaps stayed where they were
  in forward time and every flash of a 27 fps average clip came 0.19 s after its reversed beep
  (0.23 s late with `--no-audio`, whose picture also ran 74 ms long). The picture is now put on
  the delivered grid before the reversal, each slot taking the last frame that starts before the
  slot ends, so the reversed clip still opens on the source's last frame; the flashes land within
  half a frame of where they belong, with and without sound (FFmpeg 6.1.1). A constant-rate source
  is reversed as before.
- **`speedramp.py`, `fit.py --method speed` and `audio.py --tempo` keep each sound where the
  retiming puts it (#523).** `atempo` lays its first window down without retiming it and sets
  everything after it about half a window early (1024 samples at 44.1 and 48 kHz): 21 ms at 1x
  and 40 ms at 0.5x in `speedramp.py`, 17-25 ms in `fit.py --method speed`, 10-31 ms in `audio.py
  --tempo` and about 100 ms through a chain of two stages (0.3). Each chain is now led by a
  window and a half of silence and a window is cut off after it, so through one stage (0.5x to
  3x) the beeps of a test clip land within 5 ms of their place on average; through a chain below
  0.5x, where a short sound is laid down as several grains, each lands within one atempo window
  (43 ms at 48 kHz) of its place instead of 70-155 ms early. A short sound at the very start
  keeps its level (a first try with half a window faded a 10 ms tone there by 7 dB, or lost it). A 1x
  `speedramp.py` segment is no longer put through `atempo` at all. The `timing.atempo` stages
  `audio.py` reports are unchanged.
- **`freeze.py --at` inside a gap of a variable-rate source keeps what follows with its sound
  (#523).** The picture after the hold came 56 ms (`--at 0.15`) and 93 ms (`--at 2.2`) early
  against its sound on a clip with gaps from 0.1 s and 2.1 s, and the picture ran short. A hold
  inside the clip now conforms the picture as it is decoded and cuts, holds and counts on the
  delivered grid, so every frame of it is there and each flash stays within half a frame of its
  beep. A hold of one frame (`--hold 0.04` at 30 fps, any source) no longer loses that frame and
  runs the rest of the picture a frame before its sound.
- Not changed: in a `render.py` project of several clips, `--export-timeline` still sizes the
  sequence from `frame` while the render reframes the join with `fit` (#526); which of the two
  wins is a decision for a minor release, with the options in `docs/design-decisions.md`.
- fix: variable-frame-rate sources in reverse and freeze, and atempo's early sound in speedramp, fit and audio (#541)
