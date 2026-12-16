# ffmpeg-skill changelog archive — 4.22.5 to 4.16.0

Verbatim release entries moved out of `kajisho5__ffmpeg-skill/CHANGELOG.md`, newest first. Index and summary: `kajisho5-ffmpeg-skill-changelog-4x.md` in this folder.

## 4.22.5

_Automated release: version and notes generated from pull requests merged since 4.22.4._

### Fixed

- `caption.py` ends a cue with the picture: the default `--min-duration` no longer lengthens a short last cue past the input's picture, and a cue whose own end is past it is held there too, so `--mode mux` no longer writes a container longer than its picture (a 3.13 s picture was muxed into 3.8 s) and a burn's adjusted SRT names no time past the last frame. Each held cue is named in a note (#776).
- fix: a cue the minimum duration would carry past the picture ends with the picture (#776) (#798)

## 4.22.4

_Automated release: version and notes generated from pull requests merged since 4.22.3._

### Fixed

- `caption.py` keeps a cue whose text is only full-width or other non-ASCII digits before a timing
  line with no blank line above it; it was taken for the next cue's index and lost from every copy
  the tool wrote (#765). A timing line written in such digits, which FFmpeg's SRT reader cannot
  read, is refused as `kind: input` before any command, dry runs included, with a hint to write
  the times in ASCII digits. A `--color` alpha and a `.cube` LUT written in such digits are
  refused the same way instead of failing inside FFmpeg.
- fix: subtitle and timing readers take ASCII digits only, as FFmpeg does (#765) (#796)

## 4.22.3

_Automated release: version and notes generated from pull requests merged since 4.22.2._

### Changed

- `overlay.py` no longer takes `--emoji-assets`, `--emoji-scale` or `--emoji-max`: they never had an effect there (it draws text with drawtext), were deprecated in 4.20.2, and are removed after one whole minor as the beta rule says. `caption.py` and `graphics.py` keep them (#749). The warning code `deprecated_option`, which only they recorded, leaves `contract --json`'s `diagnostic_codes`.
- fix: overlay.py's three emoji options are removed, as the beta rule set for 4.22 (#749) (#797)

## 4.22.2

_Automated release: version and notes generated from pull requests merged since 4.22.1._

### Fixed

- The installer removes the `ffmpeg-skill.bak-<pid>` an interrupted upgrade left next to the skill, which agents loaded as a second copy (#717, thanks @thejesh23).
- fix: the installer removes an interrupted upgrade's ffmpeg-skill.bak-<pid> (carries #717) (#794)

## 4.22.1

_Automated release: version and notes generated from pull requests merged since 4.22.0._

### Fixed

- A sound-only decode of an MPEG-TS or MPEG-PS counts from the file's start, as the picture does since #766: `decode_pcm_mono` (so `sync.py`, `scenes.py`, `multicam.py`), silencedetect times (`silence.py`'s cut levels, `metadata.py --auto-chapters`), `waveform.py`'s stills, `caption.py`'s karaoke energy split and the WAV an ASR engine transcribes all read the file's clock now (#787).
- `sync.py --replace-audio` counts the second file's sound from the file's start too, and `-copyts` no longer drags the reference's own start into the written picture: a `.ts` reference at 1.467 s kept its picture there beside a sound at 0, and a trimmed head was padded back (#787).
- A sound-only render of an MPEG-TS or MPEG-PS counts from the file's start too: on a `.ts`, `.m2ts` or `.mpg` whose sound starts after its picture, `cut.py`, `loudness.py`, `audio.py` and `silence.py` wrote a `.wav` without the sound's lead (a burst at 1.0 s came out at 0.72 s), and `check.py --content` put each dropout that much early (#787).
- `loop.py` on an MPEG-PS whose sound starts late keeps its first repeat whole: the concat demuxer gives such a file's video no start time, so the sound's lead was cut off the first repeat (15.72 s for 16 s, `verified: false`) (#787).
- fix: a sound-only render of MPEG-TS or MPEG-PS counts from the file's start too (#787) (#793)
- docs: troubleshoot the installed skill copy (carries #719) (#795)

## 4.22.0

_Automated release: version and notes generated from pull requests merged since 4.21.1._

### Added

- `check.py --change-grid 32|64|96` (with `--expect-changed`): the frame in finer tiles, 30 or 20 px
  at 1080p, each grid with its own floor (24, 32, 48), so a change smaller than a 60x60 tile is
  found; the row names the grid (`floor 32 on 64x36 tiles`) and `change_scope.tile` holds it. A
  grid whose tiles would be under 20 px is refused (#442).
- The change floor surveyed across libx264, libx265, libsvtav1, libaom-av1, libvpx-vp9 and ProRes
  at 1080p, 720p and 480p (`tests/change_floor_survey.py`, `docs/design-decisions.md`): the
  default of 24 stays. Hardware encoders were not measured.

### Changed

- `check.py --change-floor` without `--expect-changed` is refused, as `--change-grid` is: neither is
  used without it (before, the floor was taken and ignored) (#442).
- feat: check.py --change-grid and the change floor surveyed across encoders (#442) (#768)

## 4.21.1

_Automated release: version and notes generated from pull requests merged since 4.21.0._

### Fixed

- A sound-only decode of an MPEG-TS or MPEG-PS counts from the file's start, as the picture does since #766: `decode_pcm_mono` (so `sync.py`, `scenes.py`, `multicam.py`), silencedetect times (`silence.py`'s cut levels, `metadata.py --auto-chapters`), `waveform.py`'s stills, `caption.py`'s karaoke energy split and the WAV an ASR engine transcribes all read the file's clock now (#787).
- `sync.py --replace-audio` counts the second file's sound from the file's start too, and `-copyts` no longer drags the reference's own start into the written picture: a `.ts` reference at 1.467 s kept its picture there beside a sound at 0, and a trimmed head was padded back (#787).
- fix: a sound-only decode of an MPEG-TS or MPEG-PS counts from the file's start (#787) (#792)

## 4.21.0

_Automated release: version and notes generated from pull requests merged since 4.20.3._

### Changed

- `crop.py` is folded into `fit.py` (#683): `fit.py --rect W:H:X:Y` cuts an exact pixel box with no scaling (`--rect W:H` is centred) and writes the file `crop.py` writes. `crop.py` stays as an alias (`alias_of: fit` in the contract): every command, its MCP name and its arguments keep working, and it leaves the tool count (now 41), SKILL.md's table and `tools/list`. `crop.py` also takes `--rect W:H:X:Y`, and `--width W --height H` without `--x/--y` (or with `--center`) is a centred box (#676). `cropdetect.py` now hands its rectangle on as `fit.py --rect`.
- feat: fold crop.py into fit.py as fit.py --rect, crop an alias (#683) (#769)

## 4.20.3

_Automated release: version and notes generated from pull requests merged since 4.20.2._

### Fixed

- `render.py --export-timeline` no longer names FCPXML formats like `FFVideoFormat1080p` (a name with no frame rate, which Final Cut Pro 13 warned about on import). Each format states its source's colour space instead: Rec. 2020 PQ or HLG from the transfer, Rec. 709 otherwise (#731).
- fix: FCPXML formats carry no name without a frame rate (#731) (#732)

## 4.20.2

_Automated release: version and notes generated from pull requests merged since 4.20.1._

### Fixed

- `overlay.py` no longer takes `--emoji-assets`, `--emoji-scale` or `--emoji-max` silently: it draws text with drawtext and never read them, so a value given there did nothing and nothing said so. Each now prints one warning and adds `deprecated_option` to the result's `diagnostics.warnings`. A guard test (tests/test_guards.py) reads every tool's parser and fails on an option nothing reads that `deprecated` does not list (#749).
- A usage error's `try:` line is a command the tool accepts. `speedramp.py IN --ramp 3:6:0.5` suggested `--segment 3:6:0.5`, which speedramp refuses (`START-END:FACTOR`): an option whose help only mentions the word, one that only shares a word with the flag, and one spelt like a flag another tool takes (`export.py --alpha-codec png` became `--alpha-mode png`, `pad.py --smart` became `--start` with no value) are named in the hint and no longer printed as the answer. A common other word for a choice is used only when it is a choice (`check.py --platform strong` suggested `ig`, the platform nearest to "high").

### Changed

- deprecated: `overlay.py --emoji-assets`, `--emoji-scale` and `--emoji-max`, which have no effect (`caption.py` and `graphics.py` keep theirs). They are listed in `contract --json` `deprecated` and go in 4.22.0 under the beta rule; remove them from overlay command lines (#749).
- fix: overlay.py's emoji options say they do nothing, and a try: line is a command the tool accepts (#749) (#764)

## 4.20.1

_Automated release: version and notes generated from pull requests merged since 4.20.0._

### Fixed

- A 0 that `export.py --duration`, `--pad-blur`, `caption.py --font-size` and `--emoji-scale` (also in `graphics.py`) cannot take is refused as outside the option's range, instead of being read as the whole clip, radius 1, the default size or scale 1.0 (#749).
- fix: a zero an option cannot take is refused (#749) (#767)

## 4.20.0

_Automated release: version and notes generated from pull requests merged since 4.19.0._

### Added

- `render.py NEW.json --compare-project OLD.json` (#442, phase 4): the expected change comes from
  the difference between the two projects, not from what the agent says it did. A changed caption
  cue, overlay or graphic is its own span, `audio`/`loudness` the whole sound, `brand`/`template`
  the whole picture, `export` both, and a later `in` on the first clip or an earlier `out` on the
  last a removed span; after the render, `check.py --compare` runs against OLD's output with those
  `--expect-changed`/`--expect-audio-changed`/`--expect-removed` values, and a FAIL fails the render.
  The result's `compare_project` holds the derived values, the differences they came from and
  check.py's document. A difference no span states (a clip added or removed, a transition, silence,
  fit, frame, audiogram or snap change) is refused before the first stage
  (`project_diff_not_derivable`).
- feat: render.py --compare-project, the change scope read from two projects (#442) (#763)

## 4.19.0

_Automated release: version and notes generated from pull requests merged since 4.18.0._

### Added

- `FFMPEG_SKILL_ENCODE` holds a project's house encoder settings (`codec=h264,quality=18,preset=medium,hw=0`): a call that leaves out `--codec`, `--quality`, an x264 `--preset` or `--hw`/`--no-hw` takes them (`export.py`'s delivery presets keep their own codec and CRF), and with `locked` a call that gives one with another value, or `--fast` where a preset is pinned, is refused before ffmpeg runs (`kind: input`, `error.reason: encode_policy`), dry runs included. Unset, nothing changes (#576).
- A result whose run encoded video records the settings its last video encode ran with, `encode: {codec, crf, preset, hw, policy}`, beside `encoder` (on `batch.py`'s rows too), and a `--fast` result says `preview: true` (#576).
- feat: house encoder settings in FFMPEG_SKILL_ENCODE, encode and preview in the result (#576) (#761)

## 4.18.0

_Automated release: version and notes generated from pull requests merged since 4.17.0._

### Added

- `silence.py --audition DIR [--audition-seconds 2]` writes a small clip of each join as the cut sounds there
  and `DIR/index.json` (`cut_index`, `source_out`, `source_in`, `output_t`, `clip`, `join_at`, the measured
  `duration`), under `--list` too, so the joins are heard before anything is cut; the result's `audition` (#581).
- `fit.py --fit crop` reports the window it keeps as `crop` (in source pixels and in the scaled frame) in
  dry-run JSON, plans and results (#581).
- feat: silence.py --audition clips of each join, and fit.py's crop window as data (#581) (#760)
- ci: drop the runner's packages.microsoft.com apt source before installing ffmpeg (#758)

## 4.17.0

_Automated release: version and notes generated from pull requests merged since 4.16.1._

### Added

- Every input of every `ffmpeg` and `ffprobe` command a tool runs carries `-protocol_whitelist file`, a second guard behind the URL and playlist refusals: a file a demuxer finds named inside another file is opened as a local file or not at all (#572).
- `FFMPEG_SKILL_ROOTS`: optional directories (`os.pathsep`-separated, absolute) that every input and output must resolve under, symlinks followed, else `kind: input`, `error.reason: path_outside_roots`, dry runs included; the system temp directory stays allowed. Unset, nothing changes. README's MCP example sets it (#572).
- SECURITY.md says what the package installs, what a tool reads, writes and refuses, what uses the network (only third-party speech engines fetching their models, and `npx`/`setup`), and how to run it scoped (#572).

### Changed

- The ffmpeg command lines in a result's `commands` (and in a plan) now carry `-protocol_whitelist file` before each input's own options, because that is what runs (#572).
- feat: a protocol allow-list on every input and FFMPEG_SKILL_ROOTS (#572) (#757)

## 4.16.1

_Automated release: version and notes generated from pull requests merged since 4.16.0._

### Fixed

- `color.py --keep-alpha --source-alpha-mode premultiplied` on a BT.709-tagged ProRes 4444 master reads the graded colour with BT.709, where it used BT.601 and shifted every opaque pixel (#740). Contributed by @pinewhite in #741.
- fix(color): the wide ProRes 4444 merge reads the graded YUV with its matrix (#740) (#756)
- ci: a fix's PR says what was swept in its Siblings section (#755)

## 4.16.0

_Automated release: version and notes generated from pull requests merged since 4.15.0._

### Added

- `fit.py --zoom in|out` makes a timed push-in or pull-out on a video clip: `--zoom-amount` (default 1.3), `--zoom-start` and `--zoom-duration` in output seconds, toward `--crop-x`/`--crop-y` (centre by default), the start zoom before the move and the end zoom held after it. Each frame is scaled and cropped back, so the zoom keeps every frame and its timestamp; the result's `zoom` reports the move and `zoom.check` compares the output's frame count, timestamps, duration and rate with the source's, or says it did not measure them (#647).
- feat: a timed zoom on video (#647) (#753)

