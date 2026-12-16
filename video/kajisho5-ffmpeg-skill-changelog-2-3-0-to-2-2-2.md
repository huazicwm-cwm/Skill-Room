# ffmpeg-skill changelog archive — 2.3.0 to 2.2.2

Verbatim release entries moved out of `kajisho5__ffmpeg-skill/CHANGELOG.md`, newest first. Index and summary: `kajisho5-ffmpeg-skill-changelog-2x.md` in this folder.

## 2.3.0

_Automated release: version and notes generated from pull requests merged since 2.2.5._

- feat(join): `--on-silent warn|fail|skip` (default `warn`) and `--silence-threshold DB` (default -50 dBFS). The preflight measures every input with audio (one volumedetect pass on a real run; `--dry-run` measures nothing and says so) and treats a peak at or below the threshold as silent -- the trace of a TTS step that wrote a valid but empty wav, which the 2.2.0 missing/empty/unreadable checks let through. `warn` joins it and names it under the new `silent: [{index, path, peak_db}]` key and in `notes`; `fail` refuses it in the same `kind: input` document as the other problems (`silent (peak -91.0 dBFS)`); `skip` drops it into `skipped`. Inputs without an audio stream are never silent. The join's own ffmpeg command is unchanged, and render.py forwards nothing new.
- fix: `audio.py` no longer passes a silent `--music` / `--replace` / `--effects` file, or a silent
  voice under `--duck`, as verified. Each is peak-measured in the 2.2.4 preflight (real runs; a dry run measures nothing);
  new `--on-silent warn|fail` (default warn: `silent: [{flag, path, peak_db}]` + note; fail:
  reason `silent (peak X dBFS)` in the one refusal) and `--silence-threshold` (default -50 dBFS).
- fix: no `--json` document contains `-Infinity` / `NaN` any more. `print_json` writes
  non-finite floats as `"-inf"` / `"inf"` / `null` (as `loudness.py` already did) with
  `allow_nan=False`; `export.py` on silent audio reports `loudness.lufs: "-inf"`,
  `silent: true`, and a note saying "output audio is silent" instead of recommending loudness.py.
- fix(caption): a burn whose cues are never visible is refused with `kind: input` instead of reporting `verified: true` -- every cue outside `[0, duration]`, every cue blank, or `--ass` with no `Dialogue` lines; applies to `waveform.py --srt` too. The `caption` block reports `cues_burned` and `cues_outside`, and cues partly outside get a warning note
- fix(graphics, overlay): whitespace-only `--title`, `--name`, `--text` (and the other text flags) count as missing and are refused instead of burning an empty graphic
- feat(check): `--content` (opt-in) adds `black` (blackdetect share: WARN > 10%, FAIL >= 95%), `frozen` (freezedetect longest span: WARN > max(3 s, 30%), FAIL when the whole video is frozen) and `silence` (silencedetect share at -50 dB: WARN > 50%, FAIL >= 95%) rows from one decode pass. Without it the row set is unchanged. render.py's `check` section takes `"content": true` to forward it.
- fix(check): the `audio` row no longer PASSes "present" for a silent track: FAIL under a platform/`--lufs` loudness target, WARN with none (a muted screen recording is legitimate), when the track is silent (peak <= -50 dBFS) -- read off the loudness pass, or from one volumedetect pass when `--no-loudness` or a spec without a loudness target skips it.
- fix(caption): the "re-run without --dry-run to produce X_adjusted.srt" note appears only on dry runs
- fix(join): a segment shorter than 2 frames (audio-only: 0.05 s) and a path listed twice no longer join unremarked: new `short_segments: [{index, path, duration}]` and `duplicates: [{path, indices}]` keys (always present, `[]` when none) plus notes. Warnings only; the join command is unchanged.
- fix(waveform): silent input audio no longer renders a flat-line audiogram without a word. A real run peak-measures the input; `--on-silent warn|fail` (default warn) and `--silence-threshold` (default -50 dBFS) as in `audio.py`; new `silent` key (`null` under `--dry-run`) and a note.
- fix(asr): a speech engine that ran and found no speech says `<engine> found no speech in <input>` (`kind: input`, `reason: "no_speech"`, `engine`) instead of faster-whisper's "no local speech-to-text engine found" or whisper.cpp / openai-whisper's "no cues found in /tmp/ffskill_asr_*/audio.srt".
- feat: catch valid-but-empty content (silent TTS, invisible captions, -Infinity JSON) (#294)

## 2.2.5

_Automated release: version and notes generated from pull requests merged since 2.2.4._

- SKILL.md and README: `multicam.py --edl` is a plain cut list, not an EDL an editor opens. The multicam
  row now routes "for Premiere/Resolve" through `--write-project p.json` then `render.py --export-timeline`, and
  the "open it in Premiere / Resolve / Final Cut" row says to write a project first when there is none (found
  reading the eval-25 tl2 prompt).
- fix: route "timeline for Premiere" from multicam through --write-project; add eval 25 kit (#293)

## 2.2.4

_Automated release: version and notes generated from pull requests merged since 2.2.3._

- **caption.py: an existing `.srt`/`.ass` side file is refused without `--overwrite`**, like the
  video. Through 2.2.3 only ffmpeg's output was checked: `--transcribe` warned and then replaced
  a hand-corrected transcript, and `--text`, `--write-srt` alone, the generated/`--write-ass`
  ASS, `_adjusted.srt` and `_offset.ass` were overwritten without a word -- even by a run that
  was then refused for the existing video. Every file the run will write is now checked up
  front (kind `input`, each existing one named), before speech recognition starts and before
  the first write; the dry run predicts the same refusal. New `_common.refuse_existing_outputs()`.
- **waveform.py: `--title` and `--srt`/`--text` stages get the shared flags.** graphics.py and
  caption.py are now launched with `--overwrite`, `--timeout`, `--fast` and `--dry-run`
  forwarded (as render.py's stages are), so a second run with `--overwrite` no longer fails in
  the caption or title stage. A failed stage keeps the child's own kind and hint instead of
  always `kind: ffmpeg`; the `_vis`/`_titled` intermediates are removed on failure too; a
  missing `--srt`/`--text` file is `kind: input` before anything is encoded; and
  `--title --dry-run` completes.
- **audio.py:** `--music`, `--effects` and `--replace` files that are missing, empty, unreadable
  or have no audio stream are refused together in one `kind: input` failure with
  `problems: [{flag, path, reason}]`, before ffmpeg runs (dry run included).
- **render.py:** a real run names every unreadable clip source in its preflight refusal, not
  only the first one.
- **sync.py / multicam.py:** "not enough audio to analyse" now names the file.
- fix: caption never overwrites sidecars silently; waveform, audio, sync and render name every bad input (#292)

## 2.2.3

_Automated release: version and notes generated from pull requests merged since 2.2.2._

- `color.py --to-sdr` no longer tone-maps BT.2020 SDR input. A file with BT.2020 primaries on
  an SDR transfer (bt709, bt2020-10) went through the PQ tone map, which took white from Y 235
  to 151 and mid-grey from 126 to 90 and still reported `verified: true` -- and export, check,
  verify and the gotchas all send wide-gamut SDR files there. It now gets a gamut conversion
  only (its own transfer to linear, BT.2020 to BT.709 primaries, back to the BT.709 transfer);
  PQ, HLG, Dolby Vision and `--force` on an untagged file are tone-mapped as before. The result
  says which path ran in the new `sdr_path` key (`tonemap` / `gamut`) and in `notes`.
- **join.py: a crossfaded join keeps each clip's sound with its picture.** Every clip now has one
  length for both streams -- its video stream's, or its audio's when the sound runs more than a
  frame past the picture -- and the shorter stream is padded to it (silence, or the last frame
  held) before `xfade`/`acrossfade`, whose offsets both come from it. Clips with 5 s of picture
  and 3 s of narration used to speak clip 2 at ~2.6 s instead of 4.5 s; audio longer than the
  picture could lose a clip's picture; parts gained a frame or two per join from the container's
  AAC tail. `verified` now includes a `duration` step comparing the output's video-stream length
  with `expected_duration`, and `probe` reports each stream's own `duration`. The audio-only
  join and `--transition none` build the same commands as before.
- fix: color --to-sdr keeps BT.2020 SDR bright; crossfaded joins keep sound with picture (#291)

## 2.2.2

_Automated release: version and notes generated from pull requests merged since 2.2.1._

- `join.py --dry-run` no longer fails a plan because one of its inputs is not written yet. The
  pending file's placeholder probe always claimed a video stream, so a TTS list with one line
  still to come was refused as an audio/video mix ("tts_01.wav has no video stream while
  tts_03.wav has one"), a list of nothing but pending `.wav` lines planned a libx264 join into
  `voice.wav`, and a `render.py --dry-run` of an audio project with one trimmed and one untrimmed
  clip failed at the join. A pending input's extension now stands in for its streams: any
  audio extension the skill reads (`.wav`, `.m4a`, `.aiff`, `.caf`, ...) means no picture. A
  join's audio rate and layout come from the inputs that exist, and each pending input is
  named -- a stderr note, the new `pending` key and `notes` -- instead of being passed over in
  silence. A pending `.mp4` next to a measured `.wav` is still refused as the mix a real run
  refuses, now naming the `.wav` and the file expected to hold a picture. With either
  `--on-missing` a dry run plans on a pending input and never lists it under `skipped`; a real
  run still refuses or skips a file that is missing when it runs, and under `skip` the note
  says when skipping would leave fewer than two inputs, which a real run refuses.
  `expected_duration` is `null` while an input is pending: the placeholder's 0 s made it negative,
  or shorter than the one clip that exists. In a video join, `notes` also says when the planned
  frame and rate (a pending first input) or xfade offsets (after a pending input) are the
  placeholder's unmeasured values. Real runs are unchanged.
- `render.py --export-timeline` writes FCPXML that validates against Apple's FCPXML 1.10 DTD:
  the music bed now comes before the chapter markers inside the first clip (the DTD's order is
  `timeMap`, connected clips, markers). 2.1.0-2.2.1 wrote them the other way round, which does
  not validate -- and Final Cut validates what it imports against that DTD.
- `--export-timeline` reads clip `in`/`out` and chapter times the way the render does (`"0:05"`,
  `hh:mm:ss:ff` at the source's fps, `@fps`). Before, any string time was a Python traceback
  with nothing on stdout under `--json` -- including the `"in": "0:00"` of `render.py --init`'s
  own starter project. A time that does not parse is now a `kind: input` failure naming the
  field (`clips[0].in`). A clip with no picture has no fps of its own, and `frame.fps` does not
  stand in for one in either path: its `hh:mm:ss:ff` needs `@fps`, as `cut.py` asks.
- `render.py` refuses, as `kind: input` naming the key, a value that is not an object where
  the run reads it. 2.2.1 died there with a traceback and nothing on stdout under `--json`. In
  the render and `--export-timeline` alike, that covers a string `frame`, a clip written as a
  bare path, a clip with no `src`, a string `audio` and a string `transition` between two or
  more clips. In the render it also covers every stage section (`"export": "reels"`,
  `"captions": "subs.srt"`) and the `snap` of a clip it cuts, up to the `--stop-after`
  stage (a `--stop-after fit` preview never reads `captions`). Nothing a full run never reads is
  refused. A single clip's `"transition": "none"` and an uncut clip's `snap` still render and
  export. `--export-timeline` still writes a timeline for a stage section that is not an
  object and lists it in `not_exported`, as 2.2.1 did.
- The exported sequence is the frame the project asks for, sized by fit.py's own rule:
  `frame: {aspect: "16:9", width: 1920}` is 1920x1080 over any source (it was 1920x2160 over a
  4K one, the height taken from the source). An aspect-only frame takes the export preset's
  size when the preset has that aspect, as the render's does. fit.py now sizes its output with
  the same shared function (`frame_size()`) and reads `--aspect` with the same parser
  (`aspect_ratio()`), which reads each side with `int()` as fit.py did, so fit.py accepts and
  sizes every `--aspect` exactly as 2.2.1 did. The export now refuses a `frame.aspect` of `16/9`
  or `2.39:1` when the render would hand it to fit.py, which refuses it too. The render's own preset match
  (`frame_from_preset()`) keeps 2.2.1's looser reading, so a `16/9` frame replaced by the
  project's `fit.aspect` renders exactly as before, and the export writes its frame.
- A render of several clips delivers that frame too. When the frame gives an aspect and one
  side, and the project's `fit` object gives no width, height or other aspect, `render.py`
  now gives fit.py that side. Before, join.py sized the join at the first clip's aspect and
  fit.py fitted the new aspect inside it: `{aspect: "9:16", width: 1080}` (`render.py`'s own
  docstring frame) over 16:9 clips came out 342x608 -- the delivered size without an export
  preset, and the size captions were burned at with one. Every other multi-clip project renders
  at the size 2.2.1 rendered.
- FCPXML describes each video asset as its own source (size and frame rate) and the sequence
  as the frame; one shared format made a 320x180 file under a 9:16 frame claim to be
  1080x1920. A clip of another aspect states its spatial conform, `adjust-conform` `fill` for
  `frame.fit: crop` and `fit` for pad; the DTD reads a missing one as fit, so a crop project
  was exported as a fit. EDL and OTIO cannot state a conform, so there the reframe is listed in
  `not_exported` with the project's `frame.fit`, as is `blur`'s blurred background in all three.

- Known, carried into a minor release (`docs/design-decisions.md` records each one):
  - A multi-clip render with `frame.fit: crop` keeps bars on every clip of another aspect than
    the joined frame, even when all the clips share one aspect: join.py pads the clips into
    the frame before fit.py crops. The exported timeline states `fill`, the project's choice.
  - A project `fit` object with its own width, height or aspect is still fitted inside a
    multi-clip join's picture, as in 2.2.1 (`fit {aspect 4:5}` under `{aspect 9:16, width 72}`
    renders 32x40 against a 72x128 sequence). Which of `frame` and `fit` wins waits for that
    release.
  - For a value that is not an object in a section a path never reads, the export and the
    render can still disagree, as in 2.2.1. Refusing it in both paths would refuse projects
    2.2.1 rendered or exported.
  - `batch.py` names every intermediate of a `.ogg`, `.opus`, `.aac`, `.aif`/`.aiff`, `.caf`
    or `.wma` source `.mp4`, so a `--dry-run` of a join step over those sources is refused as
    an audio/video mix that the real batch completes (as in 2.2.1).
- fix: join dry-run plans pending inputs; --export-timeline times, frame and FCPXML order (#290)
- ci: the auto-bump moves the roadmap's released-version sentence (#289)
- docs: roadmap names 2.2.1 as the released version (#288)
