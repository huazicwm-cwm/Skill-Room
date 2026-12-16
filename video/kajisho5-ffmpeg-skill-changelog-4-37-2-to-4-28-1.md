# ffmpeg-skill changelog archive — 4.37.2 to 4.28.1

Verbatim release entries moved out of `kajisho5__ffmpeg-skill/CHANGELOG.md`, newest first. Index and summary: `kajisho5-ffmpeg-skill-changelog-4x.md` in this folder.

## 4.37.2

_Automated release: version and notes generated from pull requests merged since 4.37.1._

### Fixed

- A first-try round on the options of 4.32.0 to 4.37.0 (12 requests an agent wrote blind from each tool's one line): `loudness.py`'s line now says it can only measure (loudness, the level per octave band, the stereo width) and `audio.py`'s says EQ, pan and level automation, so an agent asked for the level per band or the stereo width reaches for `loudness.py` and not `probe.py`. `loudness.py --duration 30` is answered with `--end` (a window end), `fit.py --track FILE` with `--crop-path` and `audio.py --level-automation` with `--gain-point`, where the answers named a tool that takes `--duration`, an audio track's `--audio-stream`, and nothing. Help strings only: no option was added, renamed or accepted under a new name.
- fix(help): the words a first-try round showed an agent reaches for (4.32.0 to 4.37.0 options) (#833)

## 4.37.1

_Automated release: version and notes generated from pull requests merged since 4.37.0._

### Fixed

- `loudness.py --measure-only --bands` with an `--end` past the end of the sound measured nothing (`--end 100000`: every band null) or failed in ffmpeg (`--end 1000000000`), because the measuring blocks were sized from the requested end. The window now ends with the sound, as `--end 1000` already did, and a `--start` at or after the end says so in `notes` instead of "the window is shorter than one block" (#805).
- fix(loudness): a --bands window that reaches past the sound ends with it (#831)

## 4.37.0

_Automated release: version and notes generated from pull requests merged since 4.36.0._

### Added

- `audio.py --gain-envelope FILE` / `--gain-point T=DB` ride the level over time, per sample: a list of (time, dB) points with `linear_db`, `linear_amplitude` or `step` between them (`--gain-interpolation`), applied to the main track or, with `--gain-envelope-target music|effects`, to a bed before it is mixed. Refusals before ffmpeg runs (`gain_envelope_invalid`, `_order`, `_range`, `_past_end`, `_conflict`); the result's `gain_envelope` and, where the envelope alone changes the level, a `gain_envelope` step measured in windows (#808).
- feat(audio): --gain-envelope and --gain-point apply a time-varying gain per sample (#825)

Closes: #808

## 4.36.0

_Automated release: version and notes generated from pull requests merged since 4.35.0._

### Added

- `audio.py --eq BAND`, `--eq-file FILE` and `--eq-max-gain DB`: a typed parametric EQ (peak, low and high shelf, high-pass and low-pass bands, each with a frequency, a gain of -24..+24 dB and a Q), or a curve on the octave or third-octave grid. Everything is range-checked before ffmpeg runs and a band over `--eq-max-gain` is refused, never clamped. The filters are IIR biquads, so the sound is not delayed and the length is kept. The result lists the bands applied (`eq`, `eq_curve`), and a boost that clips the written file fails the new `eq_peak` verification step (#804).
- feat(audio): --eq, --eq-file and --eq-max-gain apply a typed parametric EQ (#827)

Closes: #804

## 4.35.0

_Automated release: version and notes generated from pull requests merged since 4.34.0._

### Added

- `audio.py --pan P` places a mono track in the stereo field or balances a stereo one (-1 full left, 0 centre, +1 full right) under `--pan-law` (-3 constant power by default, -4.5, -6, 0), and `--music-pan` / `--effects-pan` do the same to a bed before it is mixed. A stereo source is balanced, not summed: no left-to-right bleed, and `--pan 0` is a null. The result gains `pan` (position, law, mode, gains_db per source); a position outside -1..1, a layout flag beside a pan, or more than two channels without `--downmix` is refused (`pan_range`, `pan_conflict`, `pan_channels`) (#809).
- feat(audio): --pan, --pan-law, --music-pan and --effects-pan place a mono source and balance a stereo one (#824)

Closes: #809

## 4.34.0

_Automated release: version and notes generated from pull requests merged since 4.33.0._

### Added

- `fit.py --crop-path FILE` moves the `--fit crop` window over time (#803): a `detection-skill/reframe@1` document or `{"width", "height", "points": [{"t", "x", "y"}]}`, with `--crop-path-interp step|linear` between points. Two points at one time, or a new shot, are a cut. The window is scaled to the output size; a path shorter than the clip holds its first and last points and says so. The result's `crop_path` reports it; a path that is not followed (odd or outside-the-frame window, a size that is not `--aspect`, times going back, an empty path) is refused before ffmpeg runs. `--crop-x/-y`, `--rect`, `--zoom`, `--duration`, `--rotate` and `--flip` are refused beside it.
- feat(fit): --crop-path moves the crop window over time (#821)

Closes: #803

## 4.33.0

_Automated release: version and notes generated from pull requests merged since 4.32.0._

### Added

- `loudness.py --measure-only --bands octave|third_octave [--per-channel] [--stereo-width] [--start T --end T]` measures the average level per fixed frequency band (unweighted dBFS, ISO 266 centres, the edges used are in the result) and the L/R correlation and side-to-mid ratio, as `bands` and `stereo_width` beside the unchanged `measured`. One decode, an 8th-order Butterworth band-pass per band, a gate (-70 dBFS, then 20 dB under the rest) so silence does not pull the average down; a level that could not be measured is `null` with a note (#805).
- feat(loudness): band levels, stereo width and per-channel levels in --measure-only (#822)

Closes: #805

## 4.32.0

_Automated release: version and notes generated from pull requests merged since 4.31.0._

### Added

- `audio.py --limit --limit-mode true-peak` holds `--limit-ceiling` as a true peak in dBTP: the limiter runs at 4x the sample rate and returns to the original rate, with no delay and the same length. The result gains `limiter` and a `true_peak` verification step that measures the written audio. `--limit-mode sample` (the default) is the limiter as it was, byte for byte (#806).

### Changed

- The defect ledger's `test` class no longer lists #786 as pending. #685's form and the evals matcher's form have their guards; #659's form (a test that asserts an outcome without the condition it rests on) is a judgement, so it is a sentence under question 12 of the code review's list instead.
- feat: audio.py --limit-mode true-peak holds the ceiling between the samples (#806) (#820)
- docs: the test class's last form is a review question, and #786 is closed (#819)

Closes: #786, #806

## 4.31.0

_Automated release: version and notes generated from pull requests merged since 4.30.0._

### Added

- `--hw` encodes SDR H.264/HEVC on NVIDIA NVENC off macOS when `ffmpeg -encoders` lists `h264_nvenc`/`hevc_nvenc`, as it uses VideoToolbox on Apple Silicon (#694, from Har150n's patch and measurement). No new flag: `--hw` means VideoToolbox on macOS and NVENC elsewhere. An encoder the build lacks, an HDR source, ProRes and AV1 stay on the CPU with a note in `hw.notes`; a job the driver or GPU refuses is re-encoded on the CPU and reported in `hw.fallback`; an NVENC encode adds a `notes` line that it is not the CRF encode. `doctor`'s `hw.platform_ok` is true off macOS when the build lists an NVENC encoder.
- feat: --hw uses NVIDIA NVENC off macOS (#694) (#810)

Closes: #694

## 4.30.0

_Automated release: version and notes generated from pull requests merged since 4.29.1._

### Fixed

- **`silence.py` suggests a `--threshold` that finds the pauses, not one that removes the speech
  (#684).** When nothing sat below the threshold, the hint named the track's mean level + 6 dB; on a
  talk whose room sits above -35 dBFS that is above the speech (`--threshold -9` removed 18.8 s of a
  20 s talk). It names the peak of the quietest `--min-silence` stretch and the threshold 3 dB above
  it now, which on the same talk removes the four pauses and keeps the talk, and the `hint` is the
  third key of the result, after `status` and `wrote`. SKILL.md's "cut out the pauses" row says to
  run again with that threshold.

### Added

- **A with/without-skill benchmark in the repository, and its page (#677).** `python3 benchmarks/run.py
  MODEL --arm skill|raw --runs 3` gives 24 ordinary requests to a model through any OpenAI-compatible
  endpoint named in `BENCH_API_URL` / `BENCH_API_KEY` (never committed), with one `bash` tool and a
  limit of 20 calls, grades every output by measuring the file, and writes one results file under
  `benchmarks/results/`. `--dry-run` lists the tasks and the requests with no endpoint. The page,
  [docs/benchmark.md](docs/benchmark.md) and the Pages site, is generated from those files and shows
  the latest result per model and arm with date, release, correct count, calls per request and cost.
  It carries the figures published on 2026-11-21 (#633, #670, #675, #677, #684), each with its
  source; a figure the source did not state reads "not measured". The `benchmark` workflow runs it
  by hand after a release and needs two secrets the maintainer adds; CI does not call a model.
  `benchmarks/calls.py` counts where each task's calls go from the transcripts (#684).
- feat: a with/without-skill benchmark with its page, and silence.py's hint names the threshold that finds the pauses (#677, #684) (#770)

## 4.29.1

_Automated release: version and notes generated from pull requests merged since 4.29.0._

### Fixed

- A SIGTERM or Ctrl-C that reached a tool while it was making or removing an output lock left the
  lock beside the output (`.NAME.ffskill-lock`): a `verify.py` step stopped by its `--timeout`
  could leave it in `--out`, which made a macOS CI run fail once. A signal that arrives then, or
  between a child's start and the moment the tool starts tracking it, is now handled once that
  step ends, so the lock is removed and the child (ffmpeg, a sibling script under `run_tool()`,
  a `verify.py` step, a `batch.py` step) is stopped with its partial output instead of running on
  (#465).

### Changed

- CI runs in two stages: the macOS and Windows test jobs start only after the Linux jobs pass on a pull request, so a change that breaks a test costs Linux minutes only; on `main` every job still runs (#680).
- `tests/run_parallel.py --first ITEM[,ITEM]` starts the test modules of the changed files first (a test module, a file, or `git:REV`); the map from each tool to its test modules is read from the tests. CI passes `git:HEAD^1` (#680).
- The "ffmpeg next" workflow runs the probe and the whole suite every week on the newest FFmpeg on the Windows feed, and opens or comments on one issue with the version and the failing tests' names when it fails (#680).
- A test command killed at the harness limit has its ffmpeg killed first, so the failure message carries the tool's own report with ffmpeg's stderr tail; on Windows the whole tree is ended before the pipes are read (#680).
- fix: a step stopped for its time limit removes its own output lock (#465) (#811)
- ci: macOS and Windows after a green Linux stage, the changed area first, a weekly run on the next FFmpeg (#680) (#772)

## 4.29.0

_Automated release: version and notes generated from pull requests merged since 4.28.1._

### Fixed

- A usage error's `try:` line is printed only when the tool's own parser takes the corrected command: 10 of the taught first-try mistakes were answered with a command that failed its own usage check (`caption.py --soft` given as `--mode`, `--size 1920x1080` as `--width`, `color.py --grade` as `--source-alpha-mode`), and `color.py --correct --brightness 0.1` with `--peak 0.1`, which ran (#676).

### Added

- `speedramp.py --speed FACTOR [--start TIME] [--end TIME]`: one span at that speed and the rest at 1x, the same command as the three `--segment` pieces it stands for (#676). A `--speed` that is not one factor is refused with the `--segment` form.
- `color.py` and `batch.py` answer more first-try names: `--grade` (`--correct`), `--brightness` (`--exposure`, `--gamma`), `batch.py --config` (`--recipe`), `--parallel`/`--workers` (`--jobs`), `--no-cache` (`--force`); recorded in `docs/stumbles.jsonl` (#676).
- `--platform reels`, `tiktok` and `shorts` keep text clear of the UI a phone draws today: Reels' safe zone is 13 % at the top, 22 % at the bottom and 17 % on the right (was 8/20/12 %), so a title or logo no longer sits under the status bar, the Reels header or the like/comment column. TikTok's top and right edges and Shorts' top, bottom and right edges were raised the same way.

### Added

- `tests/caption_delivery.py`: caption delivery checked on a phone capture you supply (an argument or `$FFMPEG_SKILL_PHONE_CAPTURE`, only read) and on a 30000/1001 CFR control it generates: accurate cut, caption mux and copy export, each cue's delivered start within one frame of the request, the sample rate at every step, the CFR grid and the delivery's lengths, as a JSON and a Markdown report. The control's report is in `docs/caption-delivery/`; no phone footage is committed or downloaded (#729).

### Changed

- The social card (`brand/og.png`, `site/brand/og.png`) is drawn by `brand/og.py` with the tool count read from the contract and records the line it shows; a test fails when that line, or README's alt text for the card, is not the contract's count, so a change of the count redraws the card.
- fix: the vertical apps' safe zones clear the status bar, header and icon column a phone draws (#802)
- feat: speedramp --speed/--start/--end, try: lines the tool's parser takes, a caption delivery harness (#676, #729) (#775)

## 4.28.1

_Automated release: version and notes generated from pull requests merged since 4.28.0._

### Fixed

- A frame grab or a seek into an MPEG-TS (`.ts`, `.m2ts`, `.mts`) or MPEG-PS (`.mpg`) file starts
  far enough before its time to decode from a keyframe: `look.py --at`, `--compare` and the contact
  sheet no longer fail with "not written" or show the next keyframe's picture, `cut.py --accurate`
  no longer loses the picture or starts on another frame, and the review page's stills and
  `cropdetect.py`'s readings are no longer missing (#696).
- `fit.py --duration --method trim --from-center` with `--fade-in` or `--fade-out` draws the fades
  on the frames it delivers: they ran inside the margin its seek drops, so the fade-in was lost and
  the fade-out darkened the middle and left the rest black (#696).
- `cropdetect.py` on an MPEG-TS file no longer reads the bars of the stretch before a window (#696).
- `overlay.py --image --codec prores` on an 8-bit source leaves the main picture as it was: the
  still is made YUV in the source's matrix instead of the whole picture going through RGB (#696).
- `look.py --at T` shows the frame `cut.py --start T` starts on, on an MPEG-TS or MPEG-PS file whose
  sound starts before its picture: a time read on the picture alone counted from the picture's
  first frame, not the file's start. The same held for `look.py --compare` and the contact sheet,
  the review page's stills, the times `scenes.py` gives its cuts (and `metadata.py --auto-chapters
  --from scenes`), and the windows of `cropdetect.py`, fit's crop check and `scenes.py --shots`.
  `check.py --levels` gives its worst frame's time from the file's start on every container; a
  picture that starts late was counted from its own first frame (#766).
- fix: a picture read alone counts its time from the file's start, so look --at and cut --start pick the same frame (#766) (#813)

Closes: #766

