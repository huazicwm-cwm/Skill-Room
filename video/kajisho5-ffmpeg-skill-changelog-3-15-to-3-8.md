# ffmpeg-skill changelog archive — 3.15.1 to 3.8.0

Verbatim release entries moved out of `kajisho5__ffmpeg-skill/CHANGELOG.md`. Newest first.

## 3.15.1

_Automated release: version and notes generated from pull requests merged since 3.15.0._

- ci: checks that stop fixes from fixing earlier fixes (#632) (#635)

## 3.15.0

_Automated release: version and notes generated from pull requests merged since 3.14.1._

- feat: add npx ffmpeg-skill setup, one command for a new machine (#634)

## 3.14.1

_Automated release: version and notes generated from pull requests merged since 3.14.0._

- fix: treat Matroska .mka output as audio (#595)

## 3.14.0

_Automated release: version and notes generated from pull requests merged since 3.13.2._

### Added

- Compare a requested source in-point with the cut's first frame using `look.py --compare-at` (#606).
- Keep common two-character words together in Chinese phrase wrapping (#569).
- Report measured picture placement after reframing in export and render results (#548).
- Treat `.mka` as audio-only. Audio encodes use FLAC, and compatible cuts can copy the original audio codec (#539).

### Changed

- Label platform-export loudness measurements with their correction status (#609).

### Changed

- Read drop-frame caption cues and warn when a cue rate disagrees with the video probe (#580).

### Fixed

- Preserve reading order and edge punctuation in generated right-to-left captions (#623).
- ci(release): the version no longer depends on a PR's title (#631)
- Preserve reading order in right-to-left captions (#625)
- Report measured picture geometry from export and render (#618)
- Keep common Chinese caption words together (#619)
- Compare a requested cut in-point with the output start (#614)

Closes: #548, #569, #606, #623
- Send live FFmpeg encode updates to MCP callers that request progress (#574).
- Check Vietnamese font coverage separately and use it for tone-marked captions (#608).
- Draw still waveforms around supplied cut points with `waveform.py --at` (#450).
- Crop checks report sampled review times for inspecting discarded motion or detail (#570).

## 3.13.2

_Automated release: version and notes generated from pull requests merged since 3.13.1._

- Document a full subtitled Reels edit from spoken footage (#616)
- Check Whisper engine startup in doctor (#592)
- Protect and bind resolved image sequence frames (#602)

Closes: #563, #577, #607

## 3.13.1

_Automated release: version and notes generated from pull requests merged since 3.13.0._

### Fixed

- **An HDR or BT.2020 RGB source is re-encoded with the matrix its output is tagged with (#544).**
  The 10-bit line that keeps such a source's colour (x265 Main10 by default, `--codec hevc`,
  `av1` and `prores`, `export.py --preset youtube-hdr` and `youtube-av1`) left the RGB-to-YUV
  conversion to FFmpeg. A source whose matrix tag is `gbr` (FFV1, PNG, qtrle and most RGB
  codecs) failed inside ffmpeg in every tool that re-encodes (`-colorspace gbr` is no encoder
  option); one with no matrix tag was written as BT.601 YUV tagged bt2020nc, so a player that
  follows the tag showed C03028 as C53525 (up to 15 of 255 off on FFmpeg 6.1.1). The conversion
  now names the matrix the line tags (bt2020nc), in the single-source tools, `join.py`,
  `multicam.py`, `broll.py` and `overlay.py --video`. YUV sources and SDR RGB sources are
  unchanged, and so are the 8-bit BT.709 lines given such a source (`export.py`'s fixed presets,
  `grid.py`) and the alpha lines. Measured on FFmpeg 6.1.1 only.
- fix: align HDR RGB conversion with its matrix tag (#560)

Closes: #544

## 3.13.0

_Automated release: version and notes generated from pull requests merged since 3.12.2._

- MCP can advertise a comma-separated selection via `FFMPEG_SKILL_MCP_TOOLS` (#573).
- fix(fit): report structured retime details (#597)
- docs: offer opt-in standalone edit review (#599)
- fix(join): accept tab-separated ffconcat directives (#598)
- feat(mcp): advertise a named selection of tools (#604)

Closes: #573

## 3.12.2

_Automated release: version and notes generated from pull requests merged since 3.12.1._

- fix: select WAV from the RIFF input header (#591)
- feat(doctor): report the FFmpeg build license (#603)
- fix: bind parsed side inputs in saved plans (#601)

Closes: #518, #564, #578

## 3.12.1

_Automated release: version and notes generated from pull requests merged since 3.12.0._

- test: retain diagnostics for open-GOP cut failures (#593)

## 3.12.0

_Automated release: version and notes generated from pull requests merged since 3.11.3._

### Added

- A completed `fit.py --fit crop` can report `crop_check`, an advisory measurement
  of discarded luma motion or detail with a suggested crop anchor (#570).
- feat(fit): report what a crop cuts away (#585)
- fix: refuse picture deliveries under audio-only filenames (#594)
- fix(render): apply crop to each clip before joining (#590)

Closes: #551, #552

## 3.11.3

_Automated release: version and notes generated from pull requests merged since 3.11.2._

- docs: explain execution guards up front (#586)
- fix(cut): verify the total duration of copied segments (#589)

Closes: #557, #571

## 3.11.2

_Automated release: version and notes generated from pull requests merged since 3.11.1._

- fix: require execution evidence for result claims (#588)

## 3.11.1

_Automated release: version and notes generated from pull requests merged since 3.11.0._

- test(export): seed the file size and loudness fixture (#587)

## 3.11.0

_Automated release: version and notes generated from pull requests merged since 3.10.2._

### Added

- `fit.py --duration` reports `large_speed_change` when the whole clip is retimed
  by a factor above 1.15 or below 1/1.15. Duration examples choose a trim or a
  speed change explicitly (#582).
- feat(fit): a large retime is never silent (large_speed_change warning) (#584)
- Build(deps): Bump sigstore/cosign-installer from 4.1.2 to 4.1.3 (#472)
- Build(deps): Bump github/codeql-action/upload-sarif (#471)

## 3.10.2

_Automated release: version and notes generated from pull requests merged since 3.10.1._

- fix(wrap): never break inside a reduplicated ideograph (看看, 试试) (#583)

## 3.10.1

_Automated release: version and notes generated from pull requests merged since 3.10.0._

### Fixed

- **A data stream the container refuses no longer costs the subtitle track beside it (#539).** The
  tools that keep a source's subtitle and data streams through one helper (`fit`, `color`, `crop`,
  `stabilize`, `graphics`, `overlay`, `audio`, `loudness`, `proxy`, `deinterlace`, `denoise`,
  `redact`, `sphere`, `straighten`, `pad --end`, `freeze` of the last frame) retried without all of
  them when one failed: an MP4 with a mov_text track and a start timecode lost the track when
  written to `.mkv`, and on FFmpeg 6.1.1 to `.mp4` too. The data stream is now retried away alone,
  as `export.py` does; the `non_av_streams_dropped` fallback carries `dropped`, the stream types
  left out, and for a source with a subtitle and a data stream `dropped_non_av_streams` is false
  when the MP4 muxer wrote the timecode track itself (a source with a data stream and no subtitle
  still reports true after its retry). `color.py --retag`'s re-encode fallback has its own copy step and is not changed.
- **`metadata.py` refuses a stream the output container cannot take as a copy, before ffmpeg runs
  (#539).** A SubRip MKV written to `.mp4` (a mov_text MP4 to `.mkv`, a timecode track to Matroska,
  an attachment outside Matroska) failed inside ffmpeg after a dry run that said completed; it is
  `kind: input` now, a dry run included, with a hint naming `export.py --preset copy`. An MP4 with
  a start timecode, which FFmpeg 6.1.1 would not copy even into `.mp4`, is written: the timecode
  track alone is left out of the copy and the muxer writes it again (`.m4v` too). `.m4a` is judged
  as the MPEG-4 family it is: sound with a SubRip track is refused there as well.
- **A tool that writes a picture refuses an audio-only output extension (#539).** `fit`, `pad`,
  `speedramp`, `reverse`, `loop` and the other picture tools completed with H.264 inside `-o x.m4a`
  and failed in the muxer for `-o x.wav`. Both are refused before ffmpeg runs (`kind: input`,
  reason `output_extension_audio_only`), dry runs included; `metadata.py` refuses it for a source
  with a picture, and `waveform.py`'s own refusal carries the same reason. A stream copy by
  `sync.py --replace-audio` is not covered.
- **An audio output of `audio.py` or `loudness.py` keeps a late sound in place (#539).** A source
  whose sound starts after its picture was written from the sound's first sample, so a `.wav`,
  `.flac` or `.m4a` extraction played that much early. The lead is written as silence, as
  `cut.py --accurate` writes it, for the track `--audio-stream` selects, and reaches the encoder in
  frames of 4096 samples (FFmpeg 9's FLAC encoder refused the one large frame the pad produced).
  Beside a copied picture nothing changes.
- **`graphics.py`'s 0.3 s fades and the lower third's slide fit a short window (#539).** In a
  `--start`/`--end` window under 0.3 s the text never faded out, and between 0.3 and 0.6 s its
  brightness jumped; the lower third's bar jumped back in a window under 0.7 s. Each fade is cut
  to half the window and the slide shares it 4:3, on drawtext and on the ASS route; the sticker's
  pop is cut with its fade on both routes, and a lower third whose slides fill the window draws no
  rest phase (its emoji showed for one frame).

Checked on FFmpeg 6.1.1 (Linux) only. Left open in #539 for a decision: `caption.py`'s burn and
`waveform.py` drop the source's subtitle track, and `cut.py -o x.mka` re-encodes a picture into the
`.mka`.
- fix: a refused stream costs only itself, and an output is what its name says (#554)

## 3.10.0

_Automated release: version and notes generated from pull requests merged since 3.9.3._

### Changed

- **A `render.py` project of several clips takes its picture size from the `fit` object, as a
  one-clip project does, in the render and in `--export-timeline` (#526).** fit.py gets the
  `fit` object's aspect, mode, width and height and the frame's only where the object has none,
  and the exported sequence (FCPXML, EDL, OTIO) is sized, and timed, from the same merge.
  Before, a multi-clip render fitted the object inside the joined picture and the export sized
  the sequence from `frame` alone, so the two disagreed. Over two 160x120 clips: frame 16:9 with
  `fit` 1:1 rendered 120x120 against a 160x90 sequence (now both 120x120); frame `{aspect 16:9,
  width 320}` with `fit {aspect 4:5, fit crop}` rendered 192x240 against 320x180 (now 320x400);
  frame 1:1 with `fit {width 200}` exported 120x120 (now 200x200, as rendered); frame
  `{width 320, height 180}` with `fit` 1:1 rendered 180x180 (now 320x180, as exported: two
  sides given are kept, as for one clip); frame 16:9 at 25 fps with `fit {fps 24}` exported a
  25 fps sequence (now 24, as rendered). A frame of one side now gives join.py the other side
  rounded as fit.py rounds it: `{width 100}` over 4:3 clips rendered 100x74 against a 100x76
  sequence (now 100x76). Where the `fit` object gives that side itself the join is sized from it
  (`{width 100}` with `fit {width 200}`: 200x150 both), and a key the `fit` object gives as `null` counts
  as not given, in the render as in the export. The clips are joined at the rate the render delivers, the
  `fit` object's where it gives one: joined at the frame's 25 fps and conformed to `fit {fps 24}`, two
  0.7 s clips rendered 35 frames against a 34-frame sequence. A multi-clip export now refuses a `fit.aspect` or `fit.fit` that fit.py
  refuses, as a one-clip export already did. One-clip projects render and export as before.
  Which multi-clip projects change is listed in `docs/design-decisions.md` ("After 3.9.3").
- feat: a render of several clips takes its size from fit, and its timeline says so (#553)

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

## 3.8.21

_Automated release: version and notes generated from pull requests merged since 3.8.20._

### Fixed

- **The decided items of #510.**
  - A real `render.py` run is refused before its first stage when its `--dry-run` finds that a
    stage needs a filter or an encoder this ffmpeg build lacks, with the document the dry run gives
    (kind, message, `reason: filter_missing` or `encoder_missing`, `details`, hint, `stage`). It cut and fit the
    footage first and failed at the stage that needed the filter (`--template reels --title T` on a
    build without drawtext ran `fit.py` before `graphics.py` was refused). A real run now runs its
    own dry run first, about a second for a template render. `waveform.py` with `--title`,
    `--srt` or `--text` does the same: it encoded the visualisation before its title stage was
    refused.
  - `cut.py --dry-run` says that a planned stream copy may still be re-encoded: the new
    `possible_reencode_reason` lists the `reencode_reason` values a real run may add to a plan of
    `mode: copy` (`tolerance` where the copy is judged by its written length, since the dry run
    does not know where a single copy lands; `copy_failed`, `stream_lost`, and `concat_fallback`
    for a `--segments` copy join) or `smart` (`smart_fallback`), and a `notes` line says the same.
    It is `[]` in a real run. The dry run still reads no packets for a single segment.
    `batch.py --dry-run`'s summary line says its stream copies are planned, not that they stayed
    lossless.
  - `look.py` on an HDR source in a build without zscale stays a refusal (`filter_missing`, dry and
    real); a test now pins it.
- **The four #429 items of #510, as decided.**
  - `batch.py`: a step that names no `{out}` (and no `-o` of its own) but writes its default output
    is refused (`kind: input`, `reason: step_writes_without_out`, naming the file) and the batch
    stops at that item; the later rows are `skipped: "recipe_refused"`. `metadata.py {in}` as a first
    step wrote `<stem>_meta.mp4` beside the source, the next step read the untagged source, the run
    completed verified, and the next run took the new file for an item. A dry run says so with
    nothing written; a real run has written that one file and says where. A step that only reads
    (its `output` is null: `check.py`, `probe.py`) is unchanged.
  - `render.py` delivers the SRT its captions stage generates from a `captions.text` cue file as
    `<output>.srt` (`caption_srt`), guarded with the output before the first stage; it was removed
    with the work directory. It is not delivered, with a `caption_srt_not_delivered` skip, when the
    stage came from `--cache` or the export trimmed the delivery (its cue times would be wrong).
    `batch.py` names a side file a step before the last wrote beside its intermediate (a
    `batch_side_file_not_delivered` skip) instead of losing it without a word.
  - `batch.py`'s cache keys a side input a step builds from the first step's `{in}`
    (`--image {in}.png`) by its content, per item: an edited file was served its old output. One
    built from a later step's `{in}` (an intermediate) cannot be keyed, so that item always runs
    (`cache_miss.reason: side_input_unresolved`). `render.py --cache` also keys the logo and font file
    a stage's `--brand` file names: a font replaced under the same name was served from the cache.
  - An interrupted render says what it kept: Ctrl-C during the export's `--normalize` loudness pass
    reported "nothing was written" with the export's file at the output path; the file is now named
    as kept, unverified (`output`), while a file that was there before and that the stage did not
    change is not claimed. The work directory's files are no longer listed as "still on disk" when
    the directory is removed at exit. A `batch.py` row stopped in its last step names such a file
    as `kept`.
  - A second signal during the stop (Ctrl-C reaches the whole process group, and the parent then
    sends SIGTERM) is ignored instead of raising from inside the cleanup the first one started; it
    left the output lock and its `.takeover` file beside the output.
  - From the review of #537: the up-front check of a render (and `waveform.py`) ran when the input
    came after `--` (its `--dry-run --json` were appended after it and refused, and the check was
    skipped); `batch.py` steps, an executed plan and the MCP server's raw `argv` put the flags they
    add before a `--` too, where a batch step with `--` was refused. `--srt FILE:LANG` in a batch step
    is keyed by FILE (the whole token was hashed as a path that does not exist). A batch cache entry
    stored before the `{out}` check, for a recipe with a step that names no `{out}`, is not served
    once (`cache_miss.reason: entry_predates_output_check`), so such a recipe meets the refusal. A
    stopped `project` recipe item names a delivery its render kept (`kept`). A second signal to
    `batch.py` keeps the first one's exit code and report. A render whose `--work` holds the output
    watches the export too. `cut.py --dry-run` names `tolerance` for an audio-only copy as well.
  - From the second review of #537: a batch step's `--brand` file (literal or built from `{in}`) is
    keyed with the logo and font file it names, as a render stage's and a project recipe's are. An
    item whose source or a side input changed while it ran is not cached
    (`batch_cache_inputs_changed`): it was stored under the key made before, and restoring the old
    file served an output made from the changed one. A stop after a render delivered its SRT reports
    the video as `output` (the SRT is still named as kept). `batch.py --dry-run` rows carry
    `cut_possible_reencode_reason`, which the summary line points at.
- fix: the decided items of #510 (render's up-front filter check, cut --dry-run's copy note, batch and render leftovers of #429) (#537)

## 3.8.20

_Automated release: version and notes generated from pull requests merged since 3.8.19._

### Fixed

- **`waveform.py --brand` reads a brand colour that starts with a digit, `examples/brand.json`'s
  included (#535).** It copied the brand's colours into `--color` and `--background` as
  written, and the colour check took bare hex only when it started with a letter, so the example
  brand's background `0B1D2A` and the default `101418` were refused (`kind: input`), and
  `render.py`'s audiogram stage with a brand failed with it. waveform.py now reads a brand colour as `caption.py` and
  `graphics.py` do (six hex digits, with or without `#` or `0x`); a brand colour that is a name
  or eight digits is refused there, as those tools refuse it.
- **A colour flag takes six or eight bare hex digits whatever the first one is (#535).** The
  flags `validate_color()` checks (`--pad-color`, `--background`, `--font-color`, ...) refused
  `0B1D2A`, `0B1D2AFF` or `0B1D2A@0.5` although FFmpeg reads them; `FF6A00` passed. Seven digits
  after `0x` or `#` passed the check and failed inside ffmpeg after a dry run that completed;
  they are now refused, `kind: input`, like any other value that is not a plain colour.
- fix: a brand colour that starts with a digit is read by waveform.py and by the colour check (#536)

## 3.8.19

_Automated release: version and notes generated from pull requests merged since 3.8.18._

### Fixed

- **An output named like a file the run reads but does not hand to ffmpeg as `-i` is refused
  (#522).** `sync.py REF SECOND --trim-second --overwrite` replaced REF when REF was named
  `SECOND_synced.mp4` (the default output name) or given as `-o`: the command reads SECOND alone,
  so the output-is-input guard never saw REF. The same held for `cut.py --snap-source`,
  `metadata.py --chapters`, `graphics.py` and `overlay.py --brand`/`--font-file`, `silence.py
  --words`/`--filler-words` and `join.py --list`. Each is now refused, `kind: input`,
  `reason: output_is_input`, before anything is written and in a dry run.
- **`verify.py` no longer replaces an existing `<stem>_cues.txt` in `--out` without
  `--overwrite` (#522).** The caption step fails on it (`reason: output_exists`) and the file is
  left as it was; a link or a folder at that name is never written through. A `--report` that
  names a file the steps write is refused before any step runs (`reason: output_path_taken`); it
  replaced that file with the Markdown.
- **A blurred pad on a small frame no longer fails inside ffmpeg (#527).** `fit.py --fit blur`,
  `--pad-fill blur` and `waveform.py --image-fit blur` gave the chroma planes the luma's blur
  radius, which a 4:2:0 frame's half-size planes cannot hold (a 160x120 source to 9:16: "radius 20
  ... must be <= 17"). `redact.py`'s blur assumed 4:2:0 and failed on a 4:1:1 or 4:1:0 source.
  The chroma radius is now measured on the planes' own size; on a frame large enough the output
  is unchanged.
- **`fit.py --smooth interpolate --fps N` makes its in-between frames at N (#527).** They were
  made at the source's rate and then repeated to reach N: a 2x slow motion to 60 fps from 30 had
  every other frame a copy. A VFR source whose speed change conforms the picture now says so on
  stderr, as one conformed by the fps filter does.
- **`sequence.py` refuses a frame that does not decode (#529).** Only the first frame was probed;
  a later file named as an image that is not one (a text file called `.png`, a truncated PNG) was
  left out while the frame before it was shown in its place, and the run reported success. Every
  frame is decoded once before the encode (ffprobe, so a dry run checks too) and the run is
  refused, `kind: input`, `reason: still_unreadable`, naming the frames. When ffprobe cannot read
  the frame list back, a note says the frames were not checked and the encode runs.
- **A side file named like a brand file's font or logo is refused (review of #534).**
  `graphics.py --write-ass`, `caption.py --write-srt`/`--write-ass` (and its `--plan`), and
  `render.py --template --write-project` with `--overwrite` replaced the brand's `font_file` or
  `logo` with the text they write; only the brand file itself was guarded.
- fix: sync --trim-second and other side inputs as outputs, the blurred pad on a small frame and sequence's bad frames (#534)

## 3.8.18

_Automated release: version and notes generated from pull requests merged since 3.8.17._

### Fixed

- **What was left of the old grouped issues #402, #403, #404 and #429 (#510).**
  - `broll.py --insert` with a still picture and a `--from` past 0 shows it for the whole
    cutaway; A showed instead, since the still is one frame at 0 and the trim kept nothing (with
    `--from 0` it was one frame through 3.8.11; 3.8.12 holds B's last frame), however short the
    window, and a still that image2 gives a one-frame duration (a TGA) is not refused as too
    short. `grid.py` with a
    still as one cell fills that cell for the grid's length; the still was counted as 0 s, so the
    grid was 0 s long and
    the run ended in a traceback; with a still as the first cell and no `-o`, the grid is named
    `.mp4`. A grid of stills only is refused, naming `insert.py`.
    `overlay.py STILL --image LOGO` (a still as the main picture) writes one picture; it ran until
    its timeout, since `-shortest` never ended the looped layer over a main without a duration.
  - A font file that is not there or is not a font is refused (`kind: input`) by `overlay.py
    --text` and `graphics.py`, from `--font-file` or a brand file's `font_file`, and by
    `caption.py --mode burn` from a brand file's `font_file` (not by `graphics.py --template
    progress`, which draws no text, nor by `caption.py` with no input video, which writes only the
    SRT). On FFmpeg 6.1.1 the text was drawn in a
    fontconfig default face and the result said `font_used.substituted: false`.
  - A brand file key that no tool reads is refused (`kind: input`, with the nearest known key),
    in every block, as render.py refuses an unknown project key. A misspelt key (`"safe_margn"`,
    `"colours"`) was dropped and the default drawn. `loudness`, which no tool reads and the shipped
    example carried until 3.8.8, is not refused: it gets a note. A brand file that relied on an
    ignored key being accepted now fails until the key is removed.
  - `report.py --pack` takes only the table `render.py --template all` writes (its five columns,
    its delimiter row under them, five cells in every later row, the first table in the file);
    any Markdown with a table was rendered as a
    pack and reported `verified: true`.
  - A test now pins that an output with no integrated loudness gets a `loudness` step that is not
    ok and says `not_measured` (the behaviour since 3.6.7).
- fix: leftovers of the audit, the open items of #510 (#532)

## 3.8.17

_Automated release: version and notes generated from pull requests merged since 3.8.16._

### Fixed

- **Shared code and the MCP server: the fourteen open items of audit #465.**
  - A file with an image name that ffmpeg cannot decode as one (a text file named `.png`) is
    refused as `kind: input`, `reason: still_unreadable` (A184) wherever a tool probes it (every
    input but `sequence.py`'s frames after the first). `probe.py` reported
    it as a 0x0 picture and exited 0, `check.py` and `insert.py` died with a traceback and no JSON,
    `overlay.py --image` with one had not finished after 120 s on a 2 s clip, and the other
    tools failed inside ffmpeg or with a misleading refusal.
  - `render.py` runs a plan recorded with `--json-brief` (A181); it crashed on the brief
    document's command count. A new plan no longer records the flag.
  - A sibling script past its outer ceiling (a `render.py` stage, a `batch.py` step, an MCP call)
    is sent SIGTERM and killed only if it has not exited 15 s later (A183). The SIGKILL left its
    partial output under the final name and its output lock behind. `verify.py`'s per-step
    `--timeout` stops a step the same way (found by the sweep: each timed-out step left its partial
    output and lock in `--out`), and so does a SIGTERM or Ctrl-C to `verify.py`, which used to exit
    and leave the step running. On Windows, where no handler runs, the tool and its ffmpeg are
    killed together with `taskkill /T /F`; its lock and partial output stay (the next run takes the
    lock over, and refuses the partial output unless `--overwrite`). Without taskkill only the tool
    is killed.
  - An unknown colour name (`grey`; ffmpeg's is `gray`) is refused before ffmpeg runs, dry runs
    included, for every colour flag `validate_color()` checks (A189); it failed inside ffmpeg as
    kind ffmpeg.
  - Every still with a `%` in its name is read as that one file (A7): the emoji overlay PNGs of
    `caption.py` and `graphics.py`, and the stills `grid.py`, `broll.py` and `join.py` take, went
    to image2 without `-pattern_type none`, which opened `st1.png` for `st%d.png`. `run()` now adds
    it to every such input.
  - A hard link to the input given as the output is refused as `output_is_input` (A5), as is the
    input's name in another case on a case-insensitive volume (not measured here); `--overwrite`
    replaced it. The side-file guards compare files the same way, and `caption.py` refuses such an
    `-o` before it writes its SRT or ASS.
  - Two runs that find the same stale output lock no longer both take it over (A186): the lock is
    judged, removed and replaced inside a section the OS holds (`flock`, `msvcrt.locking`), which
    a paused run keeps and a killed one releases, and a run removes its own lock at its end there
    too. Where the filesystem has no OS file lock, a stale lock is refused with a note to delete it
    by hand. A new lock holds its pid from the moment it exists (it was briefly empty, which reads
    as stale), and on Windows a finished process whose handle is still open no longer counts as a
    live holder.
  - `batch.py` leaves no `out/` or `out/.work` behind when it refuses a run before any item starts
    (`--jobs`, an output collision) or matches no file (A187), and `verify.py` no new `--out` folder
    when its `--report` is refused (found by the sweep).
  - `caption.py` wraps a cue with a very long hyphenated word in time linear in its length (A11);
    a 1 KB word took seconds and 4 KB minutes.
  - `metadata.py --auto-chapters` refuses a `--chapters-out` or `--description-out` at the default
    output name (A6); the chapter text replaced the video it had just written.
  - `render.py` keeps a stage command whose argument holds a line break (a two-line `--title`) as
    one command (A4); it became two records, the second passed on as prose.
  - MCP: a failed call carries its failure document in `content` as well as `structuredContent`
    (A22), which protocol 2024-11-05, the one the server negotiates, does not have. `ping` and the
    other requests are answered while a tool runs, and `notifications/cancelled` stops the call it
    names, with no response sent (A24): on POSIX its tool removes its partial output; on Windows
    its process tree is killed, as on a timeout above. Calls still run one at a time, in order, and
    the next starts only once a cancelled one is stopped. Only a `"jsonrpc": "2.0"` notification
    cancels. The tool specs are built once, before the first call: a `tools/call` and a
    `tools/list` on a fresh server could run a tool's `main()` for real. The `hdr` prompt's
    `strip_dovi: true` gives the `--strip-dovi` recipe (A23); it was taken and changed nothing.
- fix: shared code and the MCP server, the open items of audit #465 (#530)

## 3.8.16

_Automated release: version and notes generated from pull requests merged since 3.8.15._

### Fixed

- **A variable-rate source is conformed by the `fps` filter, and its picture stays with its sound
  (#512).** The re-encoding tools that conform a VFR source through `cfr_args` (`broll`,
  `caption`, `color`, `crop`, `cut`, `deinterlace`, `denoise`, `export`, `fit`, `freeze`,
  `graphics`, `loop`, `overlay`, `pad`, `proxy`, `redact`, `sphere`, `stabilize`, `straighten`) left the conform to the encoder line's `-fps_mode cfr -r`, which let a frame fall
  up to about two frames behind its slot before it dropped one: on a 30 fps clip with frames
  dropped to an average of 27 fps, flashes came out 18 and 56 ms after their beeps and the picture
  ran 74 ms longer than the source's. The `fps` filter now takes the nearest frame for each slot,
  and on that clip each of those tools wrote every flash 18-19 ms after its beep, within half a
  frame (FFmpeg 6.1.1). `speedramp.py` and `freeze.py` inside the clip closed their graph on the
  source's nominal rate and let `-r` resample it (`speedramp.py`'s flash after a slowed segment
  came 74 ms late, 114 ms against the sound); they close on the delivered rate. `freeze.py` counted a VFR hold in average-rate frames spaced at the nominal rate (0.9 s of
  picture against 1 s of sound for `--hold 1`). `fit.py --method speed` puts its retimed picture
  back on the grid the same way (a 1.11x speed-up of a constant-rate clip showed each flash 50 ms
  late); with `--fps` it goes straight to the rate asked (a 2x speed-up of a 30 fps clip to
  `--fps 60` went through `fps=30`, keeping 60 of its 120 pictures, then `fps=60`). The rate
  comes first in a `-vf` that is a split/overlay or maskedmerge graph (`fit.py --fit blur` and
  `--pad-fill blur`, `export.py`'s pad with `--pad-fill blur` or a `--pad-color` with chroma),
  after any retiming: FFmpeg 6.1's overlay ends at its last frame's start, and an `fps` filter
  after it lost that frame (`export.py --preset reels --pad-fill blur` wrote 119 frames of a 4 s
  30 fps picture, `fit.py --fit blur --fps 60` 238 of 240, `--fit blur` on the 27 fps clip 107
  of 108). `speedramp.py` gives each segment the frames between its retimed ends on the whole
  output's grid and joins the picture and the sound by separate concats: each segment's own
  length rounded to the grid drifted, eight 0.5 s segments at 1x of the 27 fps clip ran 4.148 s
  and put the last flash, and its beep, at 3.630 s for 3.5. The joined picture's timestamps are
  then rebuilt from its frame count: FFmpeg 6.1.1's video-only concat gave a one-frame segment
  no length, and three of them in a row (`0-0.1:3`, `0.1-0.2:3`, `0.2-0.3:3` on a 30 fps clip)
  put the rest of the picture a frame before its sound. Not changed: `speedramp.py` puts
  its sound 21-40 ms early (atempo, also on a constant rate), a `freeze.py --at` inside a VFR
  gap writes the picture after the hold early, and `reverse.py` still shows a reversed VFR
  picture late (0.19 s on that clip); the three are filed as #523.
- **`overlay.py` places an `--image` or `--video` layer at the pixel its position names (#512).**
  `overlay` puts a layer on a 4:2:0 picture on the chroma grid, so `--position 11,13` drew the
  logo at 10,12, and a right-aligned, bottom-aligned or centred layer whose position came out odd
  moved one pixel left or up. The layer gets a transparent column or row where its position is
  odd and is overlaid at the even one before it, so its luma lands where asked; the chroma sample
  on that edge is shared with the pixel outside it. A dry run whose input does not exist yet
  plans the old graph (no size to compute the position from). `--text` was already exact. An
  `--image` that stores non-square pixels (a PNG's pHYs) is made square at its display aspect
  first, as a `--video` layer is: its position was computed from its displayed size while it
  was drawn at its stored one (a 100x100 PNG at SAR 2:1 drew 100 px wide at x=120 of a 320 px
  main for `--position top-right --margin 0`).
- **`fit.py --fit crop` keeps the edge or the centre `--crop-x`/`--crop-y` names (#512).** `crop`
  floored the computed offset to the chroma grid, so over an odd margin `--crop-x 1` kept a column
  of the margin and lost the source's last one, and a centred crop sat a pixel off. The scaled
  frame's margin is now a multiple of 4 (at most 3 px wider on the cropped axis) and the offset
  is computed to even, as `straighten.py --fit crop` does. An anchor whose offset is not even
  (`--crop-x 0.25` over a 36 px margin asks for 9 px) gets the even one nearest it, and a
  `notes` line names the axis, the offset asked and the one applied.
- **`render.py --export-timeline` sizes a one-clip sequence by the project's `fit` object
  (#506).** The render's fit stage reframes with the `fit` object's aspect, mode, sides and rate
  and takes the frame's only where it has none; the export read the frame alone, so frame 16:9
  with `fit` 1:1 rendered a square and exported a 16:9 sequence. A `fit.aspect` or `fit.fit`
  that fit.py refuses is refused by the export under its own name. A project of several clips
  is unchanged (its join is sized from the frame first; which of `frame` and `fit` wins there is
  deferred, see `docs/design-decisions.md`).
- fix: a VFR conform keeps the picture with its sound; odd overlay and crop positions land where asked; the timeline takes the fit object's frame (#525)

## 3.8.15

_Automated release: version and notes generated from pull requests merged since 3.8.14._

- fix(export): convert extracted alpha to limited-range key luma (#524)

## 3.8.14

_Automated release: version and notes generated from pull requests merged since 3.8.13._

### Fixed

- **`verify.py` never writes over another of its inputs** (review of #521). The names it
  generates (`<stem>_cut.mp4`, `_acc`, `_fit`, `_cap` with its `.srt`/`.ass`, `_cues.txt`, ...)
  were checked by each step against its own input only, so `verify.py FOLDER --out FOLDER
  --overwrite` with `clip.mp4` and `clip_cut.mp4` in it replaced `clip_cut.mp4` with the cut of
  `clip.mp4` and then verified the replacement. Every name is checked against every input, a link
  or another case of the name included, before anything is written: `kind: input`,
  `error.reason: output_is_input`, naming both paths. `batch.py` already refused this (#428).
- **`--json-brief` alone prints the JSON document on every tool** (review of #521). It implies
  `--json`, but the tools that branch on `--json` themselves did not see it: `probe.py --field`
  printed a bare string or an empty line, `check.py` its text table, `report.py` the document and
  then a bare path, `verify.py` its Markdown report and no document, and `cropdetect.py` and
  `silence.py --list` a bare document with no `status`.
- **`redact.py --blur-strength 1` blurs colour too** (review of #521). The chroma radius was half
  the luma radius rounded down, 0 at strength 1, so detail carried by colour alone stayed
  readable; it is at least 1 wherever the chroma plane can hold it (a region 6 px or more on its
  short side).
- **The agent eval notices a second edit and refuses a run folder it would see** (review of
  #521). `evals/run_agents_25.sh` compared `git status` alone, so a run that edited a tracked file
  already modified, or an untracked file already there, went unreported; the checkout's state now
  adds the tracked files' diff against `HEAD` and the untracked files' hashes. A `RUN_DIR` inside
  the checkout that git does not ignore is refused (exit 2) before anything is staged: the run's
  own transcript read as a change to the checkout.
  The state also carries `HEAD` and the index, so a run that commits or only stages its edit is
  seen; an untracked link is its target's name (a dangling one no longer fails the snapshot); and
  a snapshot that cannot be taken stops the script (exit 3) instead of comparing equal to another
  failed one.
- **A BT.2020 source with no transfer tag is no longer written as HLG** (#463 A153). probe reads
  BT.2020 primaries with no transfer tag as "BT.2020 SDR", and every re-encode on the 10-bit line
  (x265, SVT-AV1, libaom, ProRes, VideoToolbox) tagged the output `arib-std-b67`. It is tagged
  `bt2020-10`, the SDR curve BT.2020 defines, and reads back as BT.2020 SDR. A Dolby Vision
  source with no transfer tag keeps the HLG tag it had.
- **`color.py --to-sdr --force` on a file that is not HDR** (#463 A161). The note said "tone-mapped
  untagged input as PQ" for every such file, a BT.709-tagged one included, which the chain reads
  as BT.709; it now names the transfer and primaries the chain read the file as. On a file with no
  colour tags at all the run failed as `kind: ffmpeg` (zscale on FFmpeg 6.1: "no path between
  colorspaces"); a frame missing a tag is labelled with what the chain assumes first.
- **`fit.py --method trim` from the start keeps subtitle and data tracks** (#463 A158): it added
  `-ss 0.000`, which the tool treats as moving the timeline. A trim with `--from-center` still
  seeks and drops them, as decided.
- **An `-o` without an image extension is a stem in every `look.py` mode** (#463 A159): `--compare`
  and the contact sheet used it verbatim and failed as `kind: ffmpeg`; they now write
  `<stem>_vs_<other>_<i>_<t>s.png` and `<stem>_sheet.png`, as `--at` already did.
- **A media output with no file extension is refused before ffmpeg runs** (the sweep of A159).
  Every tool that writes media handed it to ffmpeg, which failed as `kind: ffmpeg` ("Unable to
  choose an output format"), and the dry run said completed. It is `kind: input`,
  `error.reason: output_extension_missing`, dry runs included, unless the command names its format
  with `-f`. Side files (a report, an SRT) are not checked; `look.py` takes such an `-o` as a stem.
- **`proxy.py` never writes a proxy wider than its source** (#463 A162): the default `--width 640`
  upscaled a smaller source, and a `--scale` that rounded to 0 became `scale=0`, which FFmpeg reads
  as the source's width. The width is capped at the source's (even) width and floored at 2, with a
  `notes` line when either applies.
- **`sphere.py`'s default view has square pixels** (#463 A163): `--v-fov` defaulted to 60 whatever
  `--h-fov` and the frame were, and 90 x 60 at 16:9 squashed the view 2.6 % vertically. Without
  `--v-fov` the vertical field of view now follows from `--h-fov`, `--width` and `--height`
  (58.7 at the defaults); a pair given that is not square-pixel is drawn as given, with a `notes`
  line.
- **`stabilize.py --zoom` is the only zoom** (#463 A156): vidstab's own "optimal zoom" was always
  on, so `--zoom 0` did not keep the original framing and `--crop black` rarely had an edge to
  fill. The default output now keeps the framing and shows the edges stabilizing reveals.
- **The youtube presets stay within YouTube's frame-rate limit** (#464 A115): they keep the
  source's rate, so a 120 fps source was exported at 120 fps and `check.py --platform youtube`
  failed it. A source above the platform's `fps_max` is exported at its rate over the smallest
  whole divisor within the limit (120 to 60, 119.88 to 59.94, 100 to 50), with a `notes` line.
- **`export.py --max-mb` with `--normalize` stays within the size it was encoded to** (#464 A112):
  the loudness pass re-encoded the sound at 192k (raised to 256k or 320k on a true-peak overshoot)
  against a budget built on the preset's 128k. Under `--max-mb` it runs at the preset's bitrate.
- **`probe.py --field` prints JSON, not Python** (#464 A123): a boolean, a missing field or an
  object came out as `True`, `None` or `{'codec': ...}`. A string is printed as itself and any
  other value present as JSON; a missing field is still an empty line, as it always was. With
  `--json` or `--json-brief` every line is JSON (a string is quoted, a missing field is `null`).
- **`verify.py` keeps its outputs apart and where it says** (#464 A121, A119, A120). Two `clip.mp4`
  and a `clip_1.mp4` were given the output stem `clip_1` twice; an indexed stem now skips every
  stem already taken, compared case-folded. `--overwrite` and `--fast` reach every step, so a
  rerun into the same `--out` replaces the earlier outputs instead of failing every step.
  `--keep` without `--out` kept nothing (the temporary folder was deleted at exit) and named no
  folder; it keeps the outputs in a new folder, named in the new `out_dir` (also set for `--out`,
  `null` when the outputs were deleted) and on stderr.
- **One tool's contract without the other 41** (#467: A220). SKILL.md and `references/flags.md`
  sent an agent to `contract --json`, about 950 KB, for one tool's `dry_run`. `contract --json
  --tool NAME` keeps only the named tools under `tools` (repeatable; `cut` or `cut.py`), in the
  order given, and every other key as it is: about 55 to 85 KB for one tool. An unknown name is
  refused (exit 2) with the list of tools; the two pages now name the flag.
- **`verify.py` walks every media extension the skill reads** (#467: A218). A folder argument
  skipped `.ts`, `.3gp`, `.wmv`, `.gif`, `.ogg`, `.opus`, `.aif`/`.aiff`, `.caf` and `.wma`: verify
  kept a list of its own. It uses `_common`'s list less the stills, as `batch.py` does.
- **The npm package no longer ships Python bytecode** (#467: A222, A27, A36). With npm 10,
  `package.json`'s `files` wins over `.npmignore`, so a checkout that had run the tests packed
  59 `scripts/__pycache__/*.pyc` files carrying the machine's paths. `files` ends with negated
  entries for them, and `tests/release_check.sh` fails a tarball that has one.
- **Dead code and unused imports in the runtime** (#467: A224): 39 unused imports, the unused
  `loudness.py` loudnorm string and `graphics.py` list, and two functions nothing called
  (`_platforms.has_frame`, `_contract._ff_list`) are gone, and a test fails on an import a shipped
  module never uses.
- **The gallery prints the command its picture was made with** (#467: A243, A244).
  `cropdetect_crop` read the rectangle from the wrong level of cropdetect's document and cropped a
  hard-coded one labelled "detected"; `scenes_highlights` printed a cut list (`0.00-1.50,4.00-5.50`)
  the build never ran. Both run the measured value, `docs/demos.md` prints the one the build
  measures (`0.00-2.00,2.00-4.00`), and a build that measures anything else stops.
- **The agent eval runs the shipped skill and notices a changed checkout** (#467: A271, A274).
  `evals/run_agents_25.sh` linked the whole repository in as the skill, the eval's answer keys
  included, and with every permission check off a run could edit the tracked tree unnoticed. It
  installs the skill with `bin/install.js --dir`, and exits 1 naming the runs during which the
  checkout's `git status` changed.
- fix: audit #463, #464 and #467 open items across media tools, delivery and packaging (#521)

## 3.8.13

_Automated release: version and notes generated from pull requests merged since 3.8.12._

### Fixed

- **`audio.py --duck-amount` is the depth in dB** (audit A134). It was a sidechain compressor's
  ratio (`max(2, amount/3)`), so 0 and 3 ducked the same 9.7 dB on the test's speech and 60
  ducked 18. The bed is now lowered by the amount under speech and left at its level in the
  pauses (a sidechain gate keyed by the speech; measured 3.0, 12.0 and 30.1 dB for 3, 12 and 30),
  also when the voice track starts with digital silence. The result's `duck.ratio` is the gate's
  (9000); `--duck-threshold`, `--duck-attack` and `--duck-release` keep their meaning.
- **`audio.py --limit` and `--voice strong`'s limiter hold their ceiling with `--music` or
  `--effects`** (A129): they ran on the voice before the beds were mixed in, and
  `--limit-ceiling -6` wrote a 0 dBFS file. With a bed they run on the mix, before it is
  encoded; a lossy output can still peak over the ceiling (`loudness.py` measures the written file).
- **`audio.py --music-fade-out` fades a bed shorter than the output** (A142) at the bed's end; it
  was timed on the output's end, after the bed had stopped at full level. A `--music-loop`ed bed
  is faded at the output's end, as before.
- **`audio.py --bitrate` and `loudness.py --audio-bitrate` reach an audio output's codec** (A143):
  `.m4a`/`.aac` were 256k and `.mp3` `-q:a 0` whatever was asked. Given, the rate replaces the
  extension's setting (`.mp3` is then CBR); not given, nothing changes. `.wav` and `.flac` refuse
  it (`kind: input`). `loudness.py` reports an unpinned `.m4a` as the 256k it is written at (it
  said 192k), its overshoot retry for one is 320k (it re-encoded at 256k), and a pinned rate is
  reported as `audio_bitrate_used` for `.mp3`/`.ogg`/`.opus` too.
- **`audio.py --help` gives the dynamics filters' own defaults in dB, and a knee's whole range can
  be asked for** (A135): the compressor threshold default is -18.06 dB (not -12.4), the gate's
  range -24.26 dB (not -6.1), and `--comp-knee`/`--gate-knee` take 0..18.06 dB, the filters'
  linear 1..8 (default 9.03 dB); they took 1..8 dB, linear 1.12..2.51.
- **`sync.py`'s confidence no longer takes the peak's own neighbour as the runner-up** (A126): an
  exact match read 0.59 and a tie between two offsets 0.50. A file against itself or a shifted copy now reads
  above 0.95 on the test's bursts, and a tie at most 0.5. `multicam.py`'s confidence is the same measurement. The benchmark figures in
  `references/scripts.md` were measured before this and were not re-run.
- **`sync.py --help` states the correction the code applies** (A133): a positive offset delays the
  second file; the help said it is shifted earlier.
- **`multicam.py --switch` refuses ranges that overlap** (A132, `kind: input`, a dry run too):
  both were rendered, so the overlap's picture played twice and every later cut ran behind the
  sound.
- **`multicam.py --fix-drift` retimes a drifting camera's picture with its sound** (A130): the
  sound was resampled to the reference clock and the picture was not, so a 2000 ppm camera's
  59 s range ran 0.12 s long and the next cut came four frames late. `--write-project`'s clip of
  a retimed camera carries the ratio as `speed`, so render.py plays it as long as the direct render does.
- **`scenes.py --highlights` ranges start at or after their scene's cut** (A139): a window could
  start on the 0.5 s grid point before it, up to 0.5 s into the previous shot. The start and end
  are rounded inward to the hundredth they are written in.
- **`scenes.py --sheet` with thousands of scenes is written** (A138): its select expression passed
  Linux's 128 KiB argument limit at about 2,400-3,000 scenes and the run ended in an OSError
  traceback with no JSON. A filter graph over 100,000 characters (8,000 on Windows) in a command
  the shared runner's `run()` or `run_analysis()` starts is now handed to ffmpeg in a temp file;
  the recorded command keeps it inline. Run here on FFmpeg 6.1 only (`-filter_script:v`,
  `-filter_complex_script`); 7.0 and later get `-/filter:v`, `-/filter_complex`, not run here.
  The sheet no longer selects with one expression a scene long: FFmpeg 7.1 and later refused the
  3,000-term one (ENOMEM while parsing it). The scenes are dealt to branches of at most 64 terms,
  each a balanced sum, merged back in time order (`interleave`).
- **Decoded audio for analysis takes 4 bytes a sample, not ~32** (A140): `scenes.py` held a list
  of Python floats for the whole file (~2.3 GB an hour by default), as did `multicam.py --switch
  energy` per camera, `sync.py`, `cut.py --snap beats` and `loop.py`'s seam check. The values are
  the same; the decode is still held whole.
- **The beat grid keeps its refit when the tempo sits on a `--beat-range` bound** (A146): 90 BPM
  under `--beat-range 60-90` was measured 89.76 BPM and ended 80 ms off a 30 s click track
  (`scenes.py --beats`, and `cut.py --snap beats` through the same grid).
- **`waveform.py` of an audio input writes `<name>_waveform.mp4` by default** (A137): a `.wav`
  input failed in the WAV muxer and a `.m4a` one got an H.264 video named `.m4a`. `-o` with an
  audio extension is refused (`kind: input`).
- **`silence.py` keeps no margin where there is no speech** (#462 A40). A silence that starts where
  the sound starts, or runs to where it ends, is removed from the file's start or to its end. It
  used to keep `--margin` there as a piece of dead air of its own, with a jump cut after it; FFmpeg
  6.1 closes a trailing silence at the end of the file, so the last one kept its margin too.
- **`silence.py --edl` is written once the cut exists** (#462 A41), like `--timemap`: a run refused
  for an existing `-o`, `-o` the input or nothing kept left an EDL that then blocked the corrected
  retry. The same for `scenes.py --highlights --edl` beside a refused or failed `--sheet`, and
  `multicam.py --edl` / `--write-project` beside a failed render.
- **`silence.py`'s `cut_points` are measured on the file's clock** (#462 A42): with a sound that
  starts late, each level was read that far after the cut.
- **`silence.py` never keeps a range before 0** (#462 A43): with a picture that starts after the
  sound off its frame grid, the first bound of `keep`, `--edl` and `--timemap` could snap to a
  negative time, and `cut.py --segments` refused that EDL.
- **`silence.py --list` / `--filler-list` with an audio `-o`** report the ranges the audio run
  cuts, not frame-snapped ones (#462 A48).
- **`silence.py --max-cuts` counts removal ranges, as its help says, and no longer refuses
  `--list` or `--filler-list`** (#462 A49). Its refusal names the likely cause (a threshold that
  catches speech) instead of a filter-graph size the chunked re-cut no longer has.
- **`cut.py --smart` copies the last GOP of a cut that runs to the end of the video** (#462 A44)
  instead of re-encoding it, and **a smart cut to `.mkv` from an MP4/MOV source is checked against
  Matroska's 1/1000 time base** (#462 A45) instead of always falling back after the whole cut was
  built.
- **`cut.py`'s re-encoded single-range audio extraction keeps a late sound's offset** (#462 A46):
  `-o part.wav` / `.flac` (and other re-encoded audio outputs) from a source whose sound starts after
  its picture pads it from 0, as `--segments --accurate` does, instead of moving it earlier and
  writing a shorter file. A stream copy of the sound (`.m4a` without `--accurate`) is unchanged.
- **`cut.py --remove` to a video output leaves out a leftover with no frame of the picture**
  (sound after the last frame or before the first) with a note, instead of refusing it as a
  segment the caller never gave (#462 A51). A removal that leaves only such sound is refused.
- `docs/contract.md` and `references/scripts.md` no longer say the `--timemap` drifts over many cuts
  (#462 A47): since #409 its times are the exact sums of the rendered ranges.
- **A fade-out longer than what it fades still ends silent**: `audio.py --music-fade-out 5` on a
  2 s bed (not looped) started at 0 with its whole 5 s and left the bed at 60% gain where it
  stopped; `--fade-out` longer than the output did the same. The fade is cut to the bed (the output).
- **`audio.py --duck` ducks on speech just over `--duck-threshold`**: the gate kept agate's soft
  knee, which opened it about 2 dB over the threshold, so speech peaking 1.5 dB over it left the
  bed at its level. The knee is hard (`knee=1`).
- **A Matroska/WebM stream's length is read from its DURATION tag as the end it is**: the tag is
  where the stream ends on the file's clock, and it was taken as a length. `cut.py --remove` of a
  .mkv had no picture end (it read only a stated duration), so a sound-only leftover was kept
  without a note and `--remove 0-6` wrote the sound alone; `silence.py` put the end of a sound
  from 1 s to 6 s at 7 s and kept a margin of dead air after the last word. The shared reading
  (`own_length()`, `own_end()`) also serves the stream-length and decode checks, `check.py`,
  `export.py`, `loop.py`, `loudness.py` and `audio.py`'s bed.
- **`multicam.py --fix-drift --write-project` writes the drift ratio as a clip's `speed`**, which
  render.py plays it at, so the project's clips last what the direct render's do.
- **`multicam.py --write-project` states a cut between its clips** (`"transition": {"type":
  "none"}`). It named no transition, so render.py crossfaded 0.5 s at every switch: the project
  ran 0.5 s a switch short of the direct render and each later switch came early.
- **`multicam.py --switch` refuses a range shorter than a millisecond** (`kind: input`): the cut
  list is written to the millisecond, so it was a `0.000-0.000` line that `cut.py --segments`
  refuses (the sibling of the `scenes.py --highlights` range above). A gap or a clipped range that
  short (`--switch "0.0004-3:1"`) goes to its neighbour.
- **`scenes.py --sheet --dry-run` on an input an earlier step has yet to write plans its one tile**
  instead of a traceback (no scene was measured, and the sheet's select recursed on an empty list).
- **`scenes.py --highlights` never writes an empty range**: a pick shorter than the hundredth it is
  written in was `0.00-0.00`, which `cut.py --segments` refuses. Such a pick is left out with a
  note, and a run where none fits is refused (`kind: input`) before any `--edl` is written.
- **`waveform.py -o` refuses every audio-only extension** (`.aif`, `.aiff`, `.caf`, `.wma` too),
  a dry run as well; they failed in ffmpeg's muxer, or were planned.
- **`audio.py --music-fade-out` ends where the bed is cut**: at the main track's end when
  `--length-samples` makes the output longer (the fade sat past the trimmed bed), and on the bed's
  timestamps when its sound starts late in its file (a fade timed on the length ran over the
  bed's first second and silenced the rest).
- **A WAV this skill has just written is read as a WAV on FFmpeg 9.0.2.** Its MPEG-TS probe outscores
  the WAV one when the PCM holds `0x47` at a transport packet's spacing (a steady tone can), so
  ffprobe read the finished file as a broken transport stream and the run failed with "output
  verification failed ... End of file" (`audio.py --voice strong --music` on the test's sines). The
  probe is given `-f wav` for a file that opens with a RIFF/WAVE header. A WAV like that given as an
  input still meets the same misread inside ffmpeg on 9.0.2 (#518).
- fix: the open items of audit #462 (cut, smart cut, silence) and #459 (audio, sync, multicam, scenes, waveform) (#516)

## 3.8.12

_Automated release: version and notes generated from pull requests merged since 3.8.11._

### Fixed

- **A window or a length on the picture keeps the frame it names** (#470's open items).
  `overlay.py --start/--end`, `graphics.py`'s windows, `broll.py`'s cutaway and `fit.py --method
  trim` without sound wrote a frame's time to the millisecond, which at 30000/1001 is past the
  frame (frame 37 at 1.2345667 s is "1.235"). `broll.py --at 1.2345666 --from 1.2345666
  --duration 1.0343666` put B's frames 39-68 on frames 38-67 and puts 37-67 on 37-67; an
  `overlay.py` window of frames 37-67 is on 37-67, where a 25 fps `--image`/`--video` layer was
  on 36, 38-65 and 67 (overlay's `enable` is evaluated on the layer's frames too, so the window
  is in the layer's x position now) and `--text` on 38-67; `fit.py --method trim --duration
  1.2345666` writes the 37 frames asked, not 38. The bounds sit half a frame from the frames
  they select, so these commands change for windows in whole milliseconds too. An SMPTE time at
  23.976, 29.97, 47.952, 59.94 or 119.88 is counted at the exact N * 1000 / 1001 (`00:00:01:07` was
  1.2345679 s, past frame 37). Not changed: the emoji PNGs `caption.py` and `graphics.py`'s ASS
  route lay over a libass line, and `fit.py --method speed` without sound (38 frames for 37 on
  FFmpeg 6.1.1).
- **A cutaway's sound, `broll.py --audio b`'s mute and `sync.py --trim-second`'s delay are
  placed to the sample.** `--audio b` muted the A-roll
  per 1024-sample audio frame (48128-96255 for 48000-95999) and is evaluated per sample now. A
  cutaway's sound starts with its first frame, the A-roll's first at or after `--at` (`--at 1.001`
  at 25 fps: 1.040 s, where the sound started at 1.001 s and the picture at 1.04 s). `sync.py
  --trim-second --fine-ms 0.25` started the second file's sound at sample 11232 for an offset of
  0.2343 s and starts it at 11246; at the default `--fine-ms 1` without `--fix-drift` the command
  is unchanged. `fit.py --method speed`'s retimed sound keeps the length `atempo` gives it (some
  milliseconds off the target): padding it to the sample did not end on FFmpeg 8.0.1.
- **`pad.py --start` and `freeze.py --at 0 --mode insert` delay the sound by the frames put ahead
  of the picture.** The picture is padded by whole frames: `--start 0.23425` at 25 fps is 6
  frames (0.240 s), and the sound was delayed by 0.23425 s, 5.75 ms ahead of its picture; it is
  delayed by 0.240 s now (`--start 0.05` at 30 fps: 0.0667 s for 0.050 s). The silence after a
  clip is unchanged.
- **`loop.py` fills the gap a sound that outlasts the picture leaves before each repeat on the
  clip's own rate.** On FFmpeg 6.1.1 the next repeat's first frame was shown twice, from a frame
  before its sound; the graph now repeats the last frame and puts each repeat's frames on the
  grid once, so the frames written no longer depend on FFmpeg's default frame-rate handling
  (7.1 and 8 held the last frame instead; not measured locally). A clip without that gap writes
  the command it did.

All of it measured on FFmpeg 6.1.1 only (docs/design-decisions.md, "After 3.8.11").
- fix: a window, a start or a length lands on the frame or the sample it names (#514)

## 3.8.11

_Automated release: version and notes generated from pull requests merged since 3.8.10._

### Fixed

- **Compositing and time tools** (#460: A168, A169, A170, A173, A174, A177, A178, A179, A180).
  `loop.py --crossfade` put a picture that starts 0.2 s after its sound 200 ms behind it in every
  repeat; both streams are now shifted by the picture's start. `background.py --angle` outside
  0-90 failed as `kind: ffmpeg`, and inside it the far end of the gradient was a seeded random
  point; C1 now sits on the corner the direction starts from and C2 on the opposite one, at any
  angle (the picture at 0 and 90 changes too). `redact.py` blur/pixelate at an odd `--x`/`--y`
  left the rectangle's last column and row as they were and changed one outside it; `crop.py` cut
  one pixel left of / above an odd position. An MP4/MOV's chapter text track was copied as a stray
  data track holding the old titles by `metadata.py` (also `--clear-chapters`), `color.py
  --retag`/`--strip-dovi`, export's data ladder and the tools that keep subtitle/data streams
  through `run_keeping_subtitles`; the muxer's own chapter track is now the only one. `reverse.py`'s `memory_heavy` warning is
  keyed on the decoded frames (size, chroma, depth, count; the estimate `loop.py --boomerang`
  uses) instead of a length over 60 s. A `graphics.py --template sticker` at a bottom position
  dropped into place on the drawtext route; it rises, as on the ASS route. `grid.py` labels keep
  an apostrophe and a percent sign. `broll.py` judges cutaway overlap by time, so windows given
  out of order are no longer refused as overlapping. `freeze.py` holding the last frame (no
  `--at`) keeps the subtitle track, as `--mode extend` does.
- **Edge-case inputs** (#461: A234, A235, A238, A255, A256, A258). `reverse.py` on a variable
  frame rate wrote 51 frames for 49 that ran 81 ms past its sound; the graph now closes on the
  rate the output is written at. `straighten.py --fit crop` wrote 1920x1080 as 1918x1078 (and a
  SAR such as 6112:6111); it writes the displayed size, even, with square pixels. Matroska
  attachments (a subtitle track's fonts) are kept into `.mkv`/`.mka`/`.mks` by the tools that keep
  subtitles (`run_keeping_subtitles`, `export.py` including `--preset copy`, `caption.py --mode
  mux`, `color.py`'s re-encoding retag); `source_carry` gains `attachments` and `video_streams` (a
  second playable picture the tool left out), both with the `source_items_dropped` warning when
  dropped. `render.py`'s result carries `source_carry` for a project whose clips are one file with
  no other picture or sound source. README and the contract's `commands` description say that a
  line naming a file the tool removed at exit (a concat list, an ffmetadata file, ...) cannot be
  run again as printed.
- fix: compositing, time and edge-input findings of the audit (#460, #461) (#513)

## 3.8.10

_Automated release: version and notes generated from pull requests merged since 3.8.9._

### Fixed

- **Captions and text drawing: the thirteen open items of audit #457, and #505.**
  - Gurmukhi, Gujarati, Telugu, Kannada, Malayalam, Sinhala, Khmer and Myanmar text is detected
    (A65). It was read as Latin, so `caption.py`, `graphics.py` and `overlay.py --text` drew it in
    the Latin font and reported the run verified; now a font that covers the script is picked (or
    the job is refused when none is installed), `graphics.py` renders it through libass, and
    `overlay.py --text` refuses it as it refuses Devanagari. A `grid.py` label in one of them is
    drawn with a font that covers it (by drawtext, unshaped, as a Thai label is). `doctor --json`
    lists the eight under `fonts.scripts`.
  - `--wrap phrase` treats the fullwidth `，；：．` as the kinsoku table treats `、` and `。` (A54: a
    line opened with `，`). Its first fill no longer breaks before one of those characters (or after
    an opening bracket), and the orphan and weak-line passes no longer move one down to open a
    line: both happened in cues of three or more lines and in the pieces of a cue split past
    `--max-lines`. A break after `，；：` is preferred, as after `、`. Where no allowed break fits
    (a bracketed run wider than the line, a line of about 3 em, two such characters in a row) a
    forbidden one is still taken. `--wrap measured` is unchanged. `graphics.py`'s wrapped titles
    go through the same wrap and get the same fix.
  - `caption.py`: an emoji PNG in a left- or right-aligned caption is placed from the Style's side
    margins, not `--margin` (A62): on the left it covered the first words.
  - `--karaoke` with usable word timings that match the cue's word count waits for the first word (A59) instead of leading the
    speech by the cue's opening silence, and `--offset` moves the word timings with the cues
    (#505): `--offset 0.05` had cut the first word short and `0.2` dropped the timings for an even
    split.
  - `--animate slide` ends where the line is drawn without it, for every `--position`, a cue's
    `{\anN}` and a platform's side margins (A56); it always ended at the bottom centre.
  - `--karaoke-style word` with `--animate`: the caption fades out at the cue's end, not at the
    end of the first word, and a slide or a pop carries on across the word events instead of
    jumping (A57).
  - The size fit measures against the `--karaoke-style word` budget (A58), so a cue reported as
    fitting is not split.
  - `--mode mux` adds a soft subtitle track without wrapping or splitting it at the burn-in size
    (A55; one cue on a 360x640 video became three); a `--max-lines` other than the default 2, or `--wrap measured`,
    with `--mode mux` is refused (the default is accepted and has no effect there).
  - The emoji placeholder no longer resets the line's own overrides for the text after an emoji
    (A69): the pop animation, a per-cue size and a cue's italics, bold and colour now carry past
    it (`caption.py` and `graphics.py`'s ASS route).
  - `doctor --json` `fonts.emoji.mode` is `mono` when libass draws an emoji glyph and no colour
    emoji family is installed (A64); it said `none`, and a `caption.py --emoji auto` run left the
    emoji out of the text.
  - `font_used.file` under `caption.py --bold` names the face fontconfig matches for the family at
    bold weight (A70), on Linux and macOS, where the face is resolved through fontconfig; it named
    the regular face. With `--ass`, or `--fonts-dir` and no script font, it stays `null`.
  - In a burn, `--language` is the script and wrap hint only (A71): `--language ja_JP` was refused
    as `--srt: 'ja_JP' is not a language code`; the wrap now reads `ja_JP` as `ja`, as the font
    pick already did. With `--mode mux` the refusal names `--language`,
    and a `--text`/`--transcribe` track's tag is checked as an `--srt` one is.
  - An SRT burn draws text in braces (A68): ffmpeg's SRT reader hands `{curly}` to libass as an
    override block, which draws nothing, while the result said `text_unchanged: true`. Such cues
    are drawn through the generated ASS, braces included, and a note says so; `{\...}` blocks on
    their own are left to ffmpeg's reader as before.
- fix: captions and text drawing, the open items of audit #457, and #505 (#511)

## 3.8.9

_Automated release: version and notes generated from pull requests merged since 3.8.8._

### Fixed

- **An encoder or a filter this ffmpeg build lacks is refused before ffmpeg runs, dry runs
  included** (#402). On a build without libx265 an HDR source failed in every re-encoding tool, as
  did `--codec hevc`, `export.py --preset youtube-hdr` and `cut.py` on an SDR HEVC source, after
  the dry run had said completed; the same for `overlay.py --text` without drawtext and
  `color.py --to-sdr` or `look.py` on an HDR source without zscale. `run()` now reads the encoders
  (`-c:v`/`-c:a`/`-c:s` after the last input, each for a stream kind the output keeps: not one
  `-an`/`-vn`/`-sn` drops or no input file carries, so `cut.py --accurate` on a video-only source
  needs no AAC) and the filter names (`-vf`, `-af`, `-filter:v`, `-filter:a`, `-filter_complex`,
  `-lavfi`) of each command it is given and refuses one the build's own list lacks, with
  the `kind: ffmpeg`, `reason` (`encoder_missing`, `filter_missing`), `details.name` and hint the
  failed run carried (under `--dry-run` the list is ffprobe's, as for `--codec av1`). A missing
  zscale is refused, not worked around: `look.py` has no other tone map, so `report.py` still has
  no contact sheet for an HDR source on such a build (it says why). Not read: a VideoToolbox encoder (left to `--hw`), a lavfi input, an
  explicit `-map` selection, a measurement pass (`run_analysis()`: `loudness.py`'s loudnorm
  measurement, for one, fails in ffmpeg as before), and anything when the list could not be read.
  `stabilize.py` checks vidstabdetect and vidstabtransform itself, since its pass 1 is a
  measurement. `cut.py`'s re-encode failure, `stabilize.py`'s pass 1, `loudness.py`'s measurement
  and the shared silence, content, dropout and decode passes keep their own message and now carry
  the `reason`, `details` and `hint` of the cause ffmpeg named; `waveform.py` passes on the
  `reason` and `details` of the `graphics.py` or `caption.py` stage that failed. Arabic or Hebrew
  `overlay.py --text` (and `graphics.py --text-render drawtext`) on a build without fribidi is
  refused as "on this ffmpeg build", not "on any ffmpeg build". `contract --json` declares what
  was missing from it: libx265 for `loop.py` on an HDR source and for `export.py --preset
  youtube-hdr`, an AV1 encoder for `youtube-av1`, drawtext and subtitles for `waveform.py --title`
  / `--srt`, and the `ass` filter for `graphics.py`'s libass route.
- **A result no longer states what was not measured** (#403). `cropdetect.py` reported a crop of
  1920x1072 on a bar-free 1080p source, because the filter rounded to `--round 16` before the
  no-bars comparison: it measures unrounded and rounds a detected crop itself as the filter would
  (`--round 1` as 16, an odd value doubled), and a picture that reaches every edge is reported as
  the frame. `probe.py --analyze` on a PQ or HLG stream said
  "normal display-referred SDR" (or "tagged as SDR: probably a Log profile"): `looks_like_log` is
  `null` there with a `not_measured` reason. Under `--dry-run`, `probe(role="output")` read a file
  an earlier run had left at the output path, so `cut.py` reported that file's length as
  `output_duration` (0.0 with no file): it is `null`, as the contract says. `render.py` said "the
  check failed" when `check.py` could not run; it says the check could not run and why, and the
  plan path's `check` step carries `reason: not_measured`. `sync.py --fix-drift` without
  `--replace-audio` or `--trim-second` no longer says the second file "will be resampled". The
  `decode` verification step and `export.py`'s `key_fill_pair` step carried a `provenance`
  (`measurement`, `output_measurement`) the contract does not list; neither compares with an
  expected value, so neither carries one now. Not changed: `cut.py --dry-run` still plans
  `mode: copy` for a copy that the real run re-encodes when it lands past `--tolerance`.
- **An emoji diagnostic says what the route draws** (#403). `graphics.py --emoji auto` on a build
  whose libass draws colour reported `mode: color` from the drawtext route, which draws an empty
  box: the text goes through libass, and with `--text-render drawtext` the emoji are left out and
  an `emoji_not_drawn` warning says so (as it now does when auto finds nothing that draws them;
  `emoji.count` is counted before they are removed). `--emoji mono` on such a build is drawn in
  colour through libass and now reports `mode: color` with an `emoji_mono_drawn_in_colour` warning, where it
  warned of "no colour path" (`graphics.py --text-render drawtext` leaves them out, as above: `mode:
  none`, `emoji_not_drawn`). `caption.py`'s note no longer cites `--emoji none` when auto chose
  it, `emoji_assets_missing` says whether libass draws a glyph for the clusters without a PNG, and
  `overlay.py`'s warning says drawtext has one font and no fallback.
- **A file in another format is refused by name** (#404). `caption.py --text` (and `render.py
  --cues`) burned a WebVTT file with `mm:ss` times or cue settings, an ASS file or a JSON document
  in line by line; each is refused, naming the format and the flag that reads it (`--srt` for
  WebVTT, `--ass` for ASS/SSA). The JSON refused is an object, or a non-empty array whose first
  element is an object or an array; an array of plain values (`["hello"]`) is still read as cue
  text, and so is a first line in brackets that is not JSON (`[Music]`). A WebVTT file's inline word
  timestamps and `<c>`/`<v>`/`<lang>` spans were burned as text when caption.py builds the ASS
  itself (`--animate`, for one); they are dropped, in a file that starts `WEBVTT`.
  `metadata.py --chapters` kept the `- ` of `0:00 - Intro` in the title, and failed on an SRT or
  WebVTT file without naming it. `join.py --list` took a concat directive (`inpoint 1`, or the
  argument-free `stream`) for a path; it is refused unless the line names a file that is there,
  and the `ffconcat version` header is skipped. `color.py --lut` with a `.cube` that has
  no `LUT_3D_SIZE` line or fewer than size^3 rows failed inside ffmpeg with a hint about an
  unreadable video. `cut.py --snap-source` with a file that is neither a `scenes.py` document nor
  decodable audio said "no reliable beat grid". `overlay.py --image` and `waveform.py --image`
  given a video or a GIF failed as "Option loop not found" (and `waveform.py --dry-run` completed);
  each is refused by name, the GIF with the way to make a PNG of it. `silence.py --words` did
  not read the whisper.cpp `--output-json-full` document its own refusal asks for (it reads its
  words, and `result.language` for `--filler-lang auto`, as `--transcribe` does), and now warns
  (`words_outside_input`) when word timings start at or after the end of the input. Noto Emoji's file
  names (`emoji_u1f600.png`, a keycap's `emoji_u0031_20e3.png`) are found in `--emoji-assets`.
- fix: refuse a component the build lacks before FFmpeg runs; say what was not measured; name a file in the wrong format (#402, #403, #404) (#509)

## 3.8.8

_Automated release: version and notes generated from pull requests merged since 3.8.7._

### Fixed

- **Cache keys see every file an output depends on** (#458 A80, A81, A100, A277). `batch.py`'s
  and `render.py --cache`'s file key read the modification time in whole seconds, so a same-size
  rewrite of a file's middle within one second was served the old output; it is nanoseconds now. A
  rewrite whose mtime is set back to the old value, or a filesystem that keeps whole seconds, still
  keeps the key (no full hash: `--force` re-runs). A project recipe's key now covers every file the
  project names (cues, music, brand and its logo and font, overlays, chapters, the other clips), and
  is computed on every `--watch` pass instead of once. `render.py --cache` serves the chapters
  stage of an inline chapters list when the delivery under it came from the cache; a delivery copied
  without an export stage is a new file and still misses. Every cache key changes once with this
  release, so the first run after it runs everything again.
- **render.py's work directory belongs to one run** (A77, A98, A99). The default directory is new
  for every run (`<output>_work_<pid>_<random>`), so a later run with the same PID no longer deletes
  an earlier run's kept preview. A re-run with the same `--work` replaces the stage files an earlier
  render wrote there and nobody changed since (recorded in `.ffskill-render-stages.json`) instead of
  refusing them; any other existing file there is still refused, with `--cache` too (a cache hit
  no longer replaces it: the stage runs and refuses it, `cache.miss_reasons` says
  `destination_not_owned`). A `--dry-run` writes nothing into
  `--work` and removes a `--work` directory it had to create.
- **An output is named for what is written into it** (A83, A84, A108). `batch.py` names a `.webm`
  source's output `.mp4` (unless the recipe sets `ext`), where every WebM item was refused
  `output_container_codecs`. `render.py` with no export stage refuses an output named for another
  container than the file it would copy (`.webm`, `.mkv` for an MP4 intermediate), `kind: input`,
  before the first stage when it can tell, at the copy otherwise; it used to complete and verify an
  MP4 named `.webm`. `.mov`, `.m4v`, `.m4a` and `.3gp` are accepted for an MP4. `sequence.py --dir .`
  without `-o` writes `<folder>_sequence.mp4` beside the folder instead of a traceback.
- **Caller text no longer adds lines to a file render.py writes** (A260, A261, A263, A264). An
  inline chapter title holding a line feed, carriage return or NUL is refused (`"Intro\n0:01 Evil"`
  was two chapters, verified), and metadata.py refuses a NUL in a `--chapters` file; other control
  characters are kept. An EDL replaces line breaks and control characters in every name with a
  space, and FCPXML the characters XML cannot hold. The social pack's table escapes `|` in a file
  name and `report.py --pack` reads it back (a `|` shifted every column and marked passing
  destinations failed). A JSON file with a lone surrogate escape (`"\ud83d"`) is refused as invalid
  in a project, recipe, brand, plan, `--words` or transcript file, instead of a `UnicodeEncodeError` traceback with nothing on stdout;
  surrogates in command-line arguments are not covered.
- **An EDL refuses what CMX 3600 cannot number** (A265, A266): more than 999 events, or a record
  past 24:00:00:00, is refused naming `.fcpxml`/`.otio`; a source timecode wraps at midnight
  (`23:59:59:00` plus 2 s is `00:00:01:00`, not `24:00:01:00`).
- **render.py and batch.py do what their flags say** (A82, A87, A90, A96, A102, A267).
  `--stop-after export` stops after the delivery (the chapters and check stages ran, and a non-object
  `"check"` was a traceback). An executed plan reports its output as an absolute path, not relative
  to the plan's own directory. `batch.py`'s glob matches names without regard to case on every
  platform (`*.mp4` found nothing of `GOPR0001.MP4` on Linux), letters inside a `[...]` class
  excepted, and a glob that matches nothing is a note. `--export-timeline` probes each file once.
  `--list-templates` and `--init` print a JSON document under `--json`. The audiogram template takes
  `--brand` and draws `--title` as a lower third. `references/scripts.md` now says that a pack is
  written into the directory of `-o`, lists the ten presets that turn `normalize` on, and no longer
  names a `--codec` render.py does not have; `examples/brand.json` lost a `loudness` block no tool
  reads. Measured on FFmpeg 6.1.1 only.
- fix: the remaining findings of the render.py, batch.py and sequence.py audit (#458, 25 items) (#508)

## 3.8.7

_Automated release: version and notes generated from pull requests merged since 3.8.6._

### Fixed

- **What the tools and the contract say, made to match what they do** (#466: A193, A194, A195,
  A198, A202; #467 A226; #464 A122; #463 A155). `graphics.py --dry-run` on an input an earlier
  step would write refused "--end must be after --start" (the probe stub's 0 s read as the
  clip's end); with no `--end` it now plans to a placeholder 10 s after `--start` and says so in
  `notes` (`silence`, `crop`, `freeze`, `loop`, `redact`, `speedramp` and `multicam` still refuse
  a dry run on such an input). `contract --json`: `probe` is `analysis_only` under `--dry-run`,
  since `--analyze` decodes with ffmpeg; `output_schema` gains the top-level keys these tools emit
  and it left out: cropdetect (`crop`, `confidence`, `file`, `source_width`, `source_height`,
  `motion_centre`), probe (`levels`, `audio_streams`, `stream_counts` and others), graphics, join,
  loudness, multicam, broll, grid, scenes, batch, render and report, and join's `mode` enum gains
  `copy` (a test runs those tools and fails on an emitted key the schema lacks); every tool `description` is the docstring's first sentence,
  where 16 ended mid-phrase on the first physical line; `error_kinds` names the encoders, the
  VP9 decoder and the speech engines under `missing_tool`, and loudness.py, join.py `--copy`
  and render.py's social pack under `verification`; color.py's `alpha_codec` description says a
  10- or 12-bit ProRes 4444 alpha keeps 8 bits of precision through `--correct`/`--lut`. An
  FFmpeg older than 6.1 is refused with a hint that names a newer build, not `sudo apt install
  ffmpeg`, which reinstalls the same version. `export.py --normalize`'s help lists the platform
  presets it takes from the table (10), not four.
- **Docs that disagreed with the code** (#466: A191, A192, A197, A199, A200, A201, A209, A210,
  and `references/flags.md`'s dry-run list; #467 A32; #463 A155). SKILL.md's slow-motion row
  (`fit.py --duration 2x`) and blank-clip row (`background.py` without `--width`/`--height`)
  failed on every input. `docs/contract.md`'s role and verification-policy tables cover all 42
  tools, and `requires_visual_verification` is stated as the tools whose row names `look`; a test
  compares both tables with the contract. `references/workflow.md` and `gotchas.md` no longer say
  `scenes` refuses audio, or prescribe `--lang` for `overlay.py`, which has none.
  `ci-platform-pitfalls.md`'s drawtext remedy names the flag each tool has. `flags.md` states
  `verify.py`'s 600 s per-step `--timeout`, the tools without `-o`, and the whole dry-run list.
  README: the fake-ffmpeg dry-run test now has a case for every tool whose dry run runs no ffmpeg
  (it had 19 cases over 18 tools), the Windows skips are described without a count, and a push
  with nothing to release still asks the MCP Registry (release.yml's comment says the same).
  `docs/design-decisions.md`: color.py's merged alpha is 8-bit, not "kept as decoded".
- fix: the contract, SKILL.md, references and README say what the code does (#466, 17 audit items) (#507)

## 3.8.6

_Automated release: version and notes generated from pull requests merged since 3.8.5._

### Fixed

- **A number outside a flag's range is refused before ffmpeg runs** (`kind: input`, naming the
  flag and the value; audit A21, A52, A72, A109, A124, A165, A176, A185, A190). Each of these
  completed with something other than what was asked, failed inside ffmpeg as `kind: ffmpeg`, or
  was a traceback: `caption.py --gap` below 0 (overlapping cues); `sequence.py` and `fit.py
  --width/--height` of 0 or less (0 was read as "not given"); `fit.py --aspect` with a negative
  side (`0:9` stays "no aspect", as decided; the same rule reaches a `render.py` project's
  `frame.aspect`); `color.py --peak` of 0 or less and `--desat` below 0; `graphics.py --from`
  below 0 (`--from -1` divided by zero) and `--scale` of 0 or less; `look.py --tiles` with a side
  below 1 (`0x2` divided by zero) and `--width` below 2; `loudness.py -I/--tp/--lra` outside
  loudnorm's -70..-5 / -9..0 / 1..50 (the ranges `--versions` already checked) and
  `--sample-rate` of 0 or less; `silence.py --min-silence` and `metadata.py --silence-min` below
  0; `overlay.py --font-size` below 1 (`-10` drew nothing and reported `verified: true`),
  `--scale` below 1, `--scale-percent` of 0 or less, `--fade` and `--border` below 0; `sync.py
  --max-offset` and `--analyze-seconds` of 0 or less (`--max-offset -1` reported an offset it
  never searched for); `verify.py --seconds` of 0 or less (every step failed and the tools were
  blamed); `audio.py --fade-in/--fade-out/--music-fade-out` below 0; `scenes.py --highlights`
  below 0 and, with `--highlights`, `--target`/`--max-scene` of 0 or less. `join.py --duration`
  below 0 (A52, A185) was already refused. Other numeric flags were not swept here and keep
  their behaviour (docs/design-decisions.md lists the ones looked at and left).
- **`--timeout` below 0 or above 500000 s is refused** (A188, A8). A negative value was read as 0
  without a word, which removed every limit; a value whose outer ceiling (4x plus 60 s) did not
  fit the millisecond wait of `poll()` (`1e8`, `1e300`) raised OverflowError after the child had
  started, so an MCP call reported a failure while the tool ran on and wrote its output.
  `FFMPEG_SKILL_TIMEOUT` above 500000 is read as 0 (no limit) with the `timeout_env_invalid`
  warning, as a negative one already was. Measured on Linux only.
- **`cropdetect.py --limit 1` is the top of its range** (A164). FFmpeg reads a limit of 1 or more
  as a pixel code, so the documented top of 0..1 was read as code 1, the opposite end from 0.999;
  it is now written as the top code of the source's bit depth (255 for 8-bit; the 10-bit value
  is computed the same way and was not run).
- **A flag the chosen mode does not read is refused instead of ignored** (A50, A74, A85, A141,
  A144, A145, A171): `caption.py --ass` with `--animate` or `--karaoke`; `audio.py`
  `--music-volume`, `--music-fade-out` or `--music-loop` without `--music`, `--effects-volume`
  without `--effects`, `--denoise-strength` without `--denoise` (a `render.py` project's
  `audio` block with these and no `music` is refused by its audio stage, not before the first
  stage); `waveform.py --style spectrum` with `--color` or `--waveform-mode`; `scenes.py --edl`,
  `--target` or `--max-scene` without `--highlights`; `cut.py --segments` with `--start`, `--end`
  or `--duration`; `overlay.py --video` with `--fade` (and a `render.py` video layer's `fade`, in a run that
  reaches the overlays: not a timeline export, not one stopped before them);
  a `render.py` template pack with `--stop-after`, `--cache`, `--from`, `--work`, `--keep` or
  `--export-timeline` (`--audit-log` is now handed to each destination). A flag recognised by
  comparing it with its default (`--music-volume`, `--music-fade-out`, `--effects-volume`,
  `--denoise-strength`, `--max-scene`, `--color`, `--waveform-mode`) is not refused when the
  default value itself is passed.
- **`audio.py --voice` with `--denoise` denoises at `--denoise-strength`** (A136). `--voice light
  --denoise` dropped the denoise, and the strength was not read under any `--voice`; `--voice
  medium --denoise` at the default strength writes the chain it wrote before.
- **`caption.py --mode mux --offset` shifts every `--srt` track, not only the first** (A61); an
  offset that would leave any track with no cue is refused before a file is written (the first
  track's empty copy used to fail inside ffmpeg and stay behind). `--max-lines` and
  `--min-duration` still lay out the first track only; a note now says so when they changed it.
  `--text` cues that `--offset` moves before 0, all of them, are refused the same way (an empty
  SRT, or an IndexError when the video's frame rate was known), and a dry run plans a track an
  earlier step has yet to write under its shifted copy's name.
- **A project or recipe value no stage reads as written is refused before the first stage** (A89,
  A92, A93, A94, A104): a clip's own `snap.to` other than `beats`/`none` on a clip the render
  cuts (it rendered unsnapped); `chapters` that is neither a file path nor a list (`false` and `0` stay "no chapters"); an `audiogram`
  with more than one clip in a render (not in `--export-timeline`; only the first clip was
  rendered); `render.py --template audiogram` without `--image`, unless `--write-project` (the
  dry run completed and the real run failed at the export); an unknown key in a `batch.py`
  recipe (a misspelled `output_dir`, `suffix` or `glob` ran with the default; the refusal names
  the nearest valid key when one is close, else lists them).
- fix: a flag value the tool cannot honour is refused before FFmpeg runs (26 audit items) (#504)

## 3.8.5

_Automated release: version and notes generated from pull requests merged since 3.8.4._

### Fixed

- `caption.py --karaoke` finds the caller's word-timing sidecar after layout rewrites
  the SRT, including minimum-duration extensions and offsets (#502). Both karaoke
  styles use the original absolute word timings when they cover the adjusted cue,
  and retain the existing fallback when coverage is incomplete. `--text` and
  `--transcribe` keep their own timing source when also passed `--srt`.
- fix: preserve karaoke timing through SRT layout (#503)

Closes: #502

## 3.8.4

_Automated release: version and notes generated from pull requests merged since 3.8.3._

### Fixed

- **`fit.py --method trim` ends its sound to the sample, and `broll.py` and
  `sync.py --replace-audio` start a delayed sound on the sample** (follow-ups of #470, the class
  of #493 and #499). `fit.py --method trim --duration 1.23425` ended its output with `-t 1.234`:
  59232 samples for 59244 at 48 kHz, 59280 for 59261 when the millisecond rounds up
  (`--duration 1.2346`), 54419 for 54433 at 44.1 kHz (`--duration 1.2343`). The `-t` is
  `length_output_t()` now, as in `overlay.py` and `loop.py`; `--method speed` takes it only when
  the change is too small to retime the sound (3 s to 2.9999 s wrote 144000 for 143995), because
  a track retimed by `atempo` ends before the target and its `-t` cuts nothing (13 to 62 ms
  before it in the cases measured, which this change does not address). With sound, the same
  `-t` no longer lets in the frame that starts on the target: 37 frames of a 30000/1001 source
  were written as 38 under `-t 1.235`; without sound the command is unchanged and still writes 38.
  `broll.py` delayed a cutaway's sound by `int(at * 1000)` ms: `--at 1.001` started it at sample
  48000 for 48048, `--at 1.2346` at 59232 for 59261; it is counted in samples of the 48 kHz mix
  (`silence_filter()`), and a whole millisecond is rounded, not cut. The cutaway's picture window
  keeps its millisecond text: a `--at`/`--from` on a 30000/1001 frame whose millisecond rounds up
  still starts the picture a frame late (measured, not fixed here). `sync.py --replace-audio`
  rounded the measured offset to the millisecond: with `--fine-ms 0.25` an offset of 0.2343 s
  became `adelay=234` (the sound started at sample 11232, now 11246); at the default
  `--fine-ms 1` and without `--fix-drift` offsets are whole milliseconds and the command is
  unchanged (`--fix-drift` moves the offset by the drift it measured, to a tenth of a millisecond,
  and such an offset is now a delay in samples too), and `--trim-second` still rounds. A length, a delay or an offset in whole milliseconds, an input without sound and
  a dry run's pending input write the command they always did, except `broll.py --at` values
  that were cut by one millisecond. Measured and left alone, because the millisecond cannot
  change what they write: `join.py`'s silence for a part without sound, `insert.py`,
  `background.py`, `grid.py`'s picture and `export.py`'s platform maximum
  (docs/design-decisions.md, "After 3.8.3"). Measured on FFmpeg 6.1.1 only.
- fix: fit --method trim, broll's cutaway sound and sync --replace-audio's delay are written to the sample (#500)

## 3.8.3

_Automated release: version and notes generated from pull requests merged since 3.8.2._

### Fixed

- **`overlay.py`, `waveform.py`, `loop.py` and `sync.py --replace-audio` end their sound to the
  sample; `pad.py` and `freeze.py` add silence to the sample** (the siblings of #493). The first
  four ended their output with `-t {:.3f}`, a length to the millisecond: an input whose sound is
  59244 samples long (48 kHz, 1.23425 s) came out of `overlay.py --image`/`--video` and
  `waveform.py` with 59232 (54433 at 44.1 kHz with 54419), the reference's 59244 came out of
  `sync.py --replace-audio` as 59232, and `loop.py --duration 2.23425` wrote 107232 for 107244. Where
  the sound runs on past the length (`sync.py`'s pad, `loop.py`'s next repeat) a millisecond that
  rounds up wrote too much: 59280 for a reference of 59261. `pad.py --start/--end` and
  `freeze.py --hold` (a hold at the clip's end or at its first frame) wrote the silence as
  `adelay=<whole ms>` / `apad=pad_dur={:.3f}`: `--end 0.23425` added 11232 samples for 11244, and
  the millisecond was cut, not rounded, so `--start 1.001` delayed the sound by 1.000 s
  (`int(1.001 * 1000)` is 1000; 741 of the whole-millisecond values up to 100 s). The `-t` is the
  length to the microsecond when the millisecond text names another sample count
  (`length_output_t()` in `_common`), and a silence that is not a whole millisecond is counted in
  samples (`silence_filter()`: `adelay=NS`, `apad=pad_len=N` behind an `aformat` that pins the
  rate). A length or a silence in whole milliseconds, an input without sound and a dry run's
  pending input write the command they always did, except the whole milliseconds that were cut by
  one. The picture is bounded by the same `-t`, so the limit carries no half sample of slack
  (with it a layer's frame that starts exactly at the main input's end came through on a 1/60000
  time base); a frame that starts in the last half millisecond before the end, which `-t {:.3f}`
  left out when it rounded down, is now written. `pad.py`'s and `freeze.py`'s picture
  (`tpad`, whole frames) is unchanged. Measured on FFmpeg 6.1.1.
- fix: overlay, waveform, loop and sync --replace-audio end their sound to the sample; pad and freeze add silence to the sample (#499)

## 3.8.2

_Automated release: version and notes generated from pull requests merged since 3.8.1._

### Fixed

- **`--keep-alpha` on an RGB source wrote BT.601 YUV with no colour tag** (#496). A qtrle or
  PNG-in-`.mov` clip written to ProRes 4444 or VP9 by `color.py --correct --keep-alpha`,
  `graphics.py --keep-alpha` or `overlay.py --keep-alpha` held BT.601 samples and, on FFmpeg 6.1, no
  tag, so a player read a 1280x720 master as BT.709 and showed 30C050 as 26AB4D. `--correct`'s RGB
  stage pinned bt601 on both legs, which cancel for a YUV source; an RGB source meets no matrix on
  the way in, so the way out was the one real conversion, and the alpha line converts nothing in
  front of it as the H.264 line does. Such a line is now BT.709 YUV and tagged BT.709 (`--lut`, whose
  samples already were BT.709, gets the tag; `--lut-strength 0` gets the conversion), and RGB layers
  drawn on it are converted to match. Found by the sweep, the same conversion left to FFmpeg's
  BT.601 default: `color.py --lut --keep-alpha --alpha-codec qtrle|png` of an RGB source did not
  return the source's RGB under an identity LUT (30C050 written as 3CD753); `color.py --keep-alpha
  --alpha-codec qtrle|png` of a BT.709-tagged source read its graded YUV as BT.601 (the same
  3CD753); `--alpha-mode premultiplied` on a ProRes 4444/VP9 line of a BT.709 picture shifted
  opaque colour the same way; an RGB `overlay.py --video` layer on a BT.709 alpha line was BT.601
  (pure red read FF1800; with `--chromakey` it is keyed first, in the BT.601 the key is computed in). Commands for a YUV source are unchanged except in those three cases, each
  on a BT.709-tagged source. An untagged YUV source is unchanged everywhere, and
  an RGB source that probes HDR or BT.2020 is not converted to BT.709: FFmpeg's own conversion makes
  its YUV line, as before.
  The grade of an RGB source names no matrix on its way in to RGB (with one, FFmpeg 7.1 wrote
  BT.601 samples on the ProRes 4444/VP9 line).
- fix(color): an RGB source's YUV alpha line is BT.709 and tagged so (#498)

## 3.8.1

_Automated release: version and notes generated from pull requests merged since 3.8.0._

### Fixed

- **An input that states no length is refused, not read as 0 s long** (#491). A Matroska written
  to a pipe has no duration in its container or its streams (`probe.py` reports `duration: null`).
  `reverse.py`, `grid.py` and `broll.py` ended in a traceback with no JSON document; `fit.py`
  refused a "speed factor 0.00x", `freeze.py` and `speedramp.py` a clip of `0..0.000`,
  `silence.py` "nothing would be kept"; `join.py` joined the clip as 0.04 s and `fit.py --method
  trim`, `scenes.py` and `metadata.py --auto-chapters` completed on a length of 0. The tools that
  compute with the length (`fit --duration`, `freeze`, `speedramp`, `reverse`, `loop`, `silence`,
  `scenes`, `look`'s sheet, `graphics` without `--end`, `metadata` chapters, `export --max-mb`,
  `join`, `grid`, `broll`, `multicam`'s reference, `--fix-drift`) read it through one helper,
  `input_length()`, which refuses as `kind: input` ("the length of FILE could not be read") with
  the hint to remux (`export.py INPUT --preset copy`). A tool that does not need the length runs
  on the file as before.
- **`grid.py`, `broll.py` and `multicam.py` end their sound to the sample** (#493). They trimmed
  it with `atrim=duration={:.3f}` / `atrim=0:{:.3f}` and the output's `-t {:.3f}`, to the
  millisecond, so a length of 59244 samples (48 kHz) was written as 59232. They share
  `audio.py`'s conform now (`conform_to_length()` in `_common`: `apad=whole_len=N,
  atrim=end_sample=N` at a pinned rate, then a trim on the timestamp so sound that starts late
  still ends with the picture); `audio.py`'s own filter strings are unchanged. The sound is
  padded with silence when it ends before the picture, and `grid.py` conforms every
  `--audio-from` track, not only a padded one. A dry run's pending input keeps the old filter.
  An MP4's stated stream duration is still a whole millisecond (its edit list is in 1/1000 s);
  the track holds the samples.
- fix: an input that states no length is refused, not read as 0 s; grid, broll and multicam end their sound to the sample (#497)

## 3.8.0

_Automated release: version and notes generated from pull requests merged since 3.7.0._

### Changed

- **`check.py --platform`: the duration and file-size rows are guidance, not requirements** (#485).
  **This changes exit codes:** a file longer or larger than the platform table's limit was FAIL and
  made `check.py` exit 1; it is now WARN and, when nothing else fails, `check.py` exits 0 with
  `ok: true`. A length that could not be measured under a table limit (FAIL since 3.6.7) and a
  size that could not be read are WARN `could not measure` too. Upload limits change often and
  are owned by whoever uploads; the table's numbers (`scripts/_platforms.py`, dated
  `UPLOAD_LIMITS_AS_OF`) are known to differ from the platforms' current ones. Every row gains
  `basis`: `guidance` for these two rows under a table limit, `requirement` for the rest, and the
  WARN's `reason` says the limit is the table's as of its date and that the uploader checks the
  current one. A limit the caller states with `--max-duration` or `--max-mb` is still FAIL, and the
  encoding rows (codec, aspect, resolution, fps, pixel format, colour, loudness, true peak) are
  unchanged. `render.py`'s check stage and plan check step follow: an over-length delivery no
  longer fails the run on that row alone. `export.py` still trims to the table's maximum unless
  `--allow-long`, and its `notes` line now says the limit is the table's.
- feat(check): a platform's length and file-size limits are guidance (WARN), not a requirement (#495)

Closes: #485

