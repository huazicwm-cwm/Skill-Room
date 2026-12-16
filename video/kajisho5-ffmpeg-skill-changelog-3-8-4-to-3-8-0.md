# ffmpeg-skill changelog archive — 3.8.4 to 3.8.0

Verbatim release entries from the 3.15.1–3.8.0 archive (`kajisho5-ffmpeg-skill-changelog-3-15-to-3-8.md` is the index), newest first. Open this file only for a question about these versions; current behaviour is in `kajisho5__ffmpeg-skill/SKILL.md` and its `CHANGELOG.md`.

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
