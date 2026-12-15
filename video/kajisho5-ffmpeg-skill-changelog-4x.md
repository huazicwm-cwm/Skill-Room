# ffmpeg-skill changelog archive — 4.40.16 to 4.0.0

Verbatim release entries moved out of `kajisho5__ffmpeg-skill/CHANGELOG.md` so the main file stays readable. Newest first.

## 4.40.16

_Automated release: version and notes generated from pull requests merged since 4.40.15._

### Fixed

- `color.py --lut-strength` without `--lut` is refused instead of ignored. The check that finds an option one mode reads and another drops now tries a value inside each option's stated range, so it sees options like this one.
- Refuse color --lut-strength without --lut, and try ranged options inside their range (#886)

## 4.40.15

_Automated release: version and notes generated from pull requests merged since 4.40.14._

### Fixed

- A refusal names an option the way the caller typed it. `freeze.py --duration 0` used to say `--hold must be > 0`. `cropdetect.py`/`verify.py --duration` said `--seconds`, `straighten.py --angle` said `--degrees`, and `loop.py --count` said `--times`. The same holds for every option with two spellings, in every error message and hint.
- Name an option in a refusal the way the caller typed it (#884)

## 4.40.14

_Automated release: version and notes generated from pull requests merged since 4.40.13._

### Fixed

- A language code that is not one is refused wherever it is read. Before, it was checked only as a mux track's tag. `caption.py --language X` outside `--mode mux` and `graphics.py --lang 'XYZ!'` were taken, and silently meant "no hint" to the font pick and the line breaker. The locale form `ja_JP` stays accepted as a hint.
- Refuse a language code that is not one wherever it is read (#885)

## 4.40.13

_Automated release: version and notes generated from pull requests merged since 4.40.12._

### Fixed

- `--fps 0` (or below) is refused by every tool that takes it, through the one shared range step (`kind: input`). `caption.py` used to read 0 as "not given". `caption.py --auto-seconds 0` and `fit.py --max-speed 0` are refused up front instead of failing later at a cue or a speed factor.
- Refuse --fps 0 and a 0 that means nothing, in the shared range step (#883)

## 4.40.12

_Automated release: version and notes generated from pull requests merged since 4.40.11._

### Fixed

- `caption.py` draws Thai, Lao, Khmer, Myanmar and Indic cues through the generated ASS with
  `shaping=complex`: the `subtitles=` filter shapes simply and silently dropped Thai tone marks
  above upper vowels (`ที่` came out `ที`) (#877).
- fix(caption): burn Thai and other complex scripts with shaping=complex (#882)

## 4.40.11

_Automated release: version and notes generated from pull requests merged since 4.40.10._

### Fixed

- `_common/timeline.py` now refuses negative `transition.duration` values (which previously emitted inverted transition/source ranges across XMEML, FCPXML, EDL, and OTIO) and rejects non-positive `frame.fps`, `frame.width`, and `frame.height` (`0`, `0.5`, etc.) instead of falling back via truthiness checks.
- Both `_common/timeline.py` and `render.py` now validate `clips[i].speed` with `is not None` so empty-string `speed: ""` is refused while preserving `speed: 0` / `0.0` as "no speed change" per `docs/design-decisions.md`.
- ci: publish to npm with trusted publishing instead of NPM_TOKEN (#878)

## 4.40.10

_Automated release: version and notes generated from pull requests merged since 4.40.9._

### Fixed

- `sync.py` and `multicam.py` now compute the full overlap range in `refine()` when correlating unequal-length clips, instead of truncating both envelopes to `min(len(ref_e), len(oth_e))`.
- fix(sync): use full overlap range in refine() for unequal-length clips (#875)

## 4.40.9

_Automated release: version and notes generated from pull requests merged since 4.40.8._

### Added

- Pin the cached Android screen recording and check its decoded frame intervals in an optional offline release check. (#851)
- test: check a cached Android recording with variable frame intervals (#874)

## 4.40.8

_Automated release: version and notes generated from pull requests merged since 4.40.7._

### Fixed

- An option the call does not read is refused instead of dropped (#873): `fit.py --crop-x` without `--fit crop` or `--zoom`, `graphics.py --subtitle` on a template with no subtitle, `caption.py --karaoke-style` without `--karaoke`, `cut.py --snap-tolerance` without `--snap beats`, `metadata.py --scene-threshold` without `--auto-chapters`, and the other options of 16 tools that only one mode reads, each named with what makes a call read it. `silence.py --transcribe` beside `--words` and `redact.py --rect` beside `--x/--y/--width/--height` (or not four numbers) are refused for the same reason: one of the two was dropped.
- Refuse an option the call does not read, in one shared step (16 tools) (#873)

## 4.40.7

_Automated release: version and notes generated from pull requests merged since 4.40.6._

### Fixed

- A side file a tool writes itself (`scenes.py`/`multicam.py`/`silence.py --edl`, `multicam.py`/`render.py --write-project`, `metadata.py --chapters-out`/`--description-out`, `caption.py --write-srt`/`--write-ass` and its shifted ASS, `render.py --export-timeline`/`--pack`/`--init`, `verify.py --report`, `report.py`'s output) is checked again under its output lock before it is written, as an output is: a file another process created or edited at that path during the run is refused (`kind: input`, `reason: output_exists`) unless `--overwrite`, and left as it was. An existing side file is written in place, keeping its inode, permissions and links (a write that fails part way can leave it cut short); a new one is written beside it and put in place whole (#696; first done by pinewhite in #743).
- fix: a side file a tool writes itself is rechecked and written like an output (#872)
- chore(deps): bump sigstore/cosign-installer from 4.1.3 to 4.1.4 (#871)
- chore(deps): bump softprops/action-gh-release from 3.0.4 to 3.0.5 (#870)

## 4.40.6

_Automated release: version and notes generated from pull requests merged since 4.40.5._

### Added

- `render.py project.json --export-timeline edit.xml` writes Final Cut Pro 7 XML (XMEML) for Premiere Pro and DaVinci Resolve (#849).
- feat(render): --export-timeline edit.xml writes Final Cut Pro 7 XML (XMEML) for Premiere Pro (#849) (#865)

## 4.40.5

_Automated release: version and notes generated from pull requests merged since 4.40.4._

### Fixed

- A time written as `mm:ss`, `hh:mm:ss` or `hh:mm:ss:ff` is refused, `kind: input`, when a field is not a plain number or its minutes or seconds are 60 or more. Before, `--start 1:-30` cut from 30 s, `1:90` was read as 150 s and `0:1e1` as 10 s. In a `caption.py --text` cue file such a time stops the run instead of the line being auto-timed. A time in seconds and the hours (or the minutes of `mm:ss`) are read as before, and an `.srt` file's own times are read as FFmpeg reads them (#846, by divya0795).
- fix: a composite time's fields are plain numbers, and minutes and seconds stay under 60 (#866)

## 4.40.4

_Automated release: version and notes generated from pull requests merged since 4.40.3._

- ci: run CodeQL on a PR only when shipped code changes (#869)

## 4.40.3

_Automated release: version and notes generated from pull requests merged since 4.40.2._

### Fixed

- `--fps` takes a rational such as `30000/1001` as well as a number, in every tool that has the option, and the rate is written exactly. Before, `--fps 29.97002997` was written as `29.97`, which reads back as `2997/100`: a `background.py` canvas, or a clip conformed by `fit`, `grid`, `insert` or any tool's constant-rate output, was off an NTSC programme's time grid (#840; first reported and fixed for `background.py` by dgtlchika in #843).
- fix: --fps takes a rational and every tool writes the rate exactly (#867)

## 4.40.2

_Automated release: version and notes generated from pull requests merged since 4.40.1._

### Fixed

- `audio.py`: `--track-name` / `--track-lang` without `--track` now label the input's own sound (track 0) through the track write path, instead of being refused as a switch that is off; a one-track delivery can carry its name and language without a dummy `--track`. Refusals that remain beside the labels alone (a flag that rebuilds the sound, a container that holds one stream) name the label flags rather than `--track` (#807).

### Changed

- Track provider upload-guidance sources and review dates per destination and field in repository metadata. The maintainer report flags stale or unknown evidence without changing media checks or delivery presets.
- Report documentation bytes separately for maintained guides, translations, generated copies, and history. The English and Japanese READMEs keep their quick starts and link to the full execution and MCP diagrams.
- audio.py: --track-name / --track-lang without --track label the input's own sound (#829)
- docs: pilot documentation size reporting (#859)
- docs: track source and review date for upload guidance (#864)

## 4.40.1

_Automated release: version and notes generated from pull requests merged since 4.40.0._

### Added

- `setup --preview` lists detected skill destinations and the FFmpeg install action without installing anything or running doctor (#854).
- feat(installer): preview setup without installing (#863)

## 4.40.0

_Automated release: version and notes generated from pull requests merged since 4.39.3._

### Added

- `audio.py --music-start` and `--effects-start` take 0..100000 seconds and place a bed on the output timeline; a non-zero start is sample-aligned when the mix rate is known (#816).
- feat: audio.py --music-start / --effects-start place a bed at a sample-accurate time (#816) (#823)

## 4.39.3

_Automated release: version and notes generated from pull requests merged since 4.39.2._

### Fixed

- Soft-subtitle muxing ignores the brand karaoke default, while explicit `--karaoke` still requires burn mode. (#848)
- fix(caption): ignore brand karaoke defaults when muxing (#858)

## 4.39.2

_Automated release: version and notes generated from pull requests merged since 4.39.1._

### Fixed

- `join.py` accepts `--duration` with `--transition none` again: `0` agrees with no transition, and a non-zero value is ignored with a note in the result naming it (negative and non-finite values are still refused), instead of the refusal 4.26.0 added. Callers that always pass both flags (an explicit "no transition" form) work again; a `--duration` with no `--transition` at all is still refused, as #681 decided (#812).
- fix: join.py accepts --duration with --transition none again, ignored with a note (#812) (#826)

## 4.39.1

_Automated release: version and notes generated from pull requests merged since 4.39.0._

### Fixed

- Correct stale tool counts in the Codex plugin description and current roadmap guidance (#850).
- The real-device corpus harness reports which selected samples are missing and fails when an expectation run measures no files or cannot probe a cached file (#851).
- The placement check that `caption.py`, `overlay.py` and `graphics.py` run after a burn read each sampled render 256 times instead of once; a 4-cue 1080x1920 caption burn took ~41 s, ~37 s of it here (#861, reported by tj537). The measured box is unchanged.
- fix(placement): read each render once for its background, not 256 times (#862)
- test: fail empty or unreadable real-device corpus expectation runs (#857)
- docs: keep host and roadmap tool counts aligned with the contract (#856)

## 4.39.0

_Automated release: version and notes generated from pull requests merged since 4.38.2._

### Added

- `export.py --preset png-sequence` (#841): every frame of an alpha source as numbered RGBA PNGs (16 bits a channel for a source deeper than 8) in a new folder, with `manifest.json` (frame count, rate, start timecode, sha256 per file). The frame count and each frame's alpha are checked against the source's; `--alpha-mode straight|premultiplied` as for the other alpha presets. A folder path with a `%` is refused (ffmpeg would read it as part of the frame-number pattern).
- feat(export): --preset png-sequence writes an alpha source as numbered RGBA PNGs and a manifest (#847)

## 4.38.2

_Automated release: version and notes generated from pull requests merged since 4.38.1._

### Fixed

- The true-peak limiter (`audio.py --limit-mode true-peak`) and `loudness.py` keep the 20 kHz third octave (#842): their 4x round trips, `audio.py --sample-rate` and the drift correction of `sync.py` and `multicam.py` resample with a longer filter (`filter_size=128:cutoff=0.995`) instead of swresample's default, which took 0.4 to 0.6 dB off it.
- A true-peak limiter driven hard holds its ceiling (#842): when the written true peak is over `--limit-ceiling`, the run is repeated with the 4x limit lowered by the excess (up to three runs), and a file still over then fails with `kind: verification` instead of reporting `completed`.
- fix(audio): rate changes keep the 20 kHz band, and a hard-driven true-peak limiter holds its ceiling (#844)

## 4.38.1

_Automated release: version and notes generated from pull requests merged since 4.38.0._

### Fixed

- `check.py --content`'s `black`, `frozen` and `silence` rows say where: up to five spans on the file's clock (`38% black: 0.00-1.50s, 3.00-3.80s`), as the `dropouts` and `flashes` rows already did, so the fix's `look.py --at` has a time to go to.
- fix(check): --content's black, frozen and silence rows say where (#845)

## 4.38.0

_Automated release: version and notes generated from pull requests merged since 4.37.3._

### Changed

- Python 3.10 is deprecated (#838): it keeps working through 4.x, `contract --json`'s `deprecated` lists it with `removed_in: 5.0.0`, and `doctor` and the `npx` installer print one warning line naming Python 3.11+.
- feat(doctor): Python 3.10 is deprecated for 5.0 (#839)

## 4.37.3

_Automated release: version and notes generated from pull requests merged since 4.37.2._

### Fixed

- Selecting channel 0 with a gain envelope no longer reports a false level mismatch against the full input mix.
- fix(audio): skip the whole-track gain check when channel zero is selected (#832)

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

## 4.28.0

_Automated release: version and notes generated from pull requests merged since 4.27.0._

### Added

- A local, opt-in record of how the tools are used (#689). Off by default: `FFMPEG_SKILL_USAGE_LOG=1`
  (or an absolute file path) makes every tool run append one JSON line to
  `~/.local/state/ffmpeg-skill/usage.jsonl` (`$XDG_STATE_HOME`; `%LOCALAPPDATA%` on Windows) holding
  exactly the tool, the skill version, `completed` or `failed`, the failure's `error.kind` and
  `error.reason`, the names of the options given, the seconds the run took and the FFmpeg major
  version. Never an option's value, a path, a file name or text; nothing leaves the machine.
  `_contract.py doctor --usage` prints the counts as JSON. A log path that is not absolute, is outside
  `FFMPEG_SKILL_ROOTS`, is one of the run's files or cannot be written is a warning on stderr, never a
  failed run. PRIVACY.md says what is written, where, and how to delete it.

### Changed

- **A new design decision is a file in `docs/design-decisions.d/`**, one per decision, so two open
  PRs no longer conflict at the end of `docs/design-decisions.md` and in its contents list. The
  file keeps its sections and points to the directory; the site builds the directory's page from
  the files. `.github/scripts/move_decisions.py` converts a branch that appended a section.
- feat: a local, opt-in record of how the tools are used (#689) (#781)
- docs: one file per design decision in docs/design-decisions.d/ (#814)

Closes: #689

## 4.27.0

_Automated release: version and notes generated from pull requests merged since 4.26.5._

### Added

- `scenes.py --find "TEXT" --words words.json [--nth N]` says when a word or phrase is said, from the words file `cut.py --words` reads: `find.matches` holds each time's `text`, `start`, `end` (the words' own times), `confidence` and `words` (the indices `cut.py --word-segments` takes). Case, punctuation and full/half width are set aside; not said is `completed` with no match and a note; a word without timing refuses the file (#692).
- feat: scenes.py --find says when a word or phrase is said (#692) (#782)

Closes: #692

## 4.26.5

_Automated release: version and notes generated from pull requests merged since 4.26.4._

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
- fix: a seek into MPEG-TS or MPEG-PS decodes from a keyframe, and a still on the ProRes line leaves the main picture alone (#696) (#778)

## 4.26.4

_Automated release: version and notes generated from pull requests merged since 4.26.3._

### Fixed

- An `.avi`, `.wmv` or `.asf` output of an H.264/HEVC encode, or of a stream copy of B-frame video
  from another container, is refused before ffmpeg runs (`kind: input`, reason
  `output_container_codecs`), dry runs included (#754). These containers store no presentation time
  for B-frames, so a reader that seeks, `ffmpeg -ss 0` included, could decode no picture from the
  file: `cut`, `cut --accurate`, `export`, `loop` and `loudness` completed with `verified: false`,
  and the other tools said `verified: true` for the same video. Name a `.mp4`, `.mov` or `.mkv` output.
  An `.mpg`/`.mpeg` output of an AAC encode is refused the same way: MPEG-PS takes no AAC, and every
  re-encoding tool failed in the muxer after the encode started.
  The `.mxf` refusal's reason now says what a read-back shows: MXF stores B-frame H.264 without its
  reorder, so a read-back loses a frame (it said the muxer rejected the dts).
- An `.flv` output of an H.264/HEVC encode, or of a stream copy of B-frame video from another
  container, is refused before ffmpeg runs (`kind: input`, reason `output_container_codecs`), dry
  runs included (#762). With B-frames a seek to the file's start fails, so `ffmpeg -ss 0` decoded no
  picture from it, while 23 of the 26 single-input tools said `verified: true`. Name a `.mp4`,
  `.mov` or `.mkv` output; a copy of an FLV into FLV is still written.
- A NUT, FLV or MPEG-TS (`.ts`, `.m2ts`, `.mts`) stream's length is read from where its last
  packets end (#762). NUT and FLV state none, so `loudness.py` said "the output reports no
  duration" for a good NUT and `loop.py` read 6.061 s for 6.0. MPEG-TS states the sound's from a
  timestamp several AAC frames before its end, so a stream copy `cut.py` into `.ts` read 1.259 s of
  sound for 1.536 s and said `verified: false`.
- fix: refuse FLV outputs of B-frame video and read NUT, FLV and MPEG-TS lengths from packets (#762) (#774)

## 4.26.3

_Automated release: version and notes generated from pull requests merged since 4.26.2._

### Fixed

- An `.avi`, `.wmv` or `.asf` output of an H.264/HEVC encode, or of a stream copy of B-frame video
  from another container, is refused before ffmpeg runs (`kind: input`, reason
  `output_container_codecs`), dry runs included (#754). These containers store no presentation time
  for B-frames, so a reader that seeks, `ffmpeg -ss 0` included, could decode no picture from the
  file: `cut`, `cut --accurate`, `export`, `loop` and `loudness` completed with `verified: false`,
  and the other tools said `verified: true` for the same video. Name a `.mp4`, `.mov` or `.mkv` output.
  An `.mpg`/`.mpeg` output of an AAC encode is refused the same way: MPEG-PS takes no AAC, and every
  re-encoding tool failed in the muxer after the encode started.
  The `.mxf` refusal's reason now says what a read-back shows: MXF stores B-frame H.264 without its
  reorder, so a read-back loses a frame (it said the muxer rejected the dts).
- fix: refuse AVI/ASF outputs of B-frame video and correct the MXF reason (#754) (#771)

## 4.26.2

_Automated release: version and notes generated from pull requests merged since 4.26.1._

### Fixed

- **Windows CI installs FFmpeg 9.1.0 in place of 9.0.2, and three tests no longer rest on what a build does not promise (#659).** The time-outs on 9.1 were the AAC coder fixed in #660. `multicam --switch energy`'s test used two cameras that shared no sound, so the alignment put one 6 s late and the late picks were a tie that the encoder decided; its cameras now hear one scene. The loudness sync test's beeps measured a range of 0.1 LU, beside loudnorm's rule that a range of 0 is always dynamic; two of its beeps are now 6 dB down. `waveform.py`'s whole-argv test now expects the AAC coder the runner names from 9.1 on. The loop test allows half a frame when 9.1's AAC leaves the fixture 12 ms longer than a whole number of frames, as an MPEG-PS's repeats already do.
- **On FFmpeg 9.1 and later every AAC track is written with `-aac_coder fast` (#659).** 9.1's encoder never returned on some mono sound with `twoloop`, the coder 4.3.0 named, as well as with its new default: `fit.py --method speed` to 0.91x and `speedramp.py` at 2x ran past 900 s. `fast` ended on every case measured. Older builds are unchanged, and a command that names a coder keeps it.
- fix: on FFmpeg 9.1 the AAC coder named is fast; Windows CI on 9.1.0, and tests no longer rest on what a build does not promise (#659) (#779)

## 4.26.1

_Automated release: version and notes generated from pull requests merged since 4.26.0._

### Changed

- SKILL.md keeps only the request rows whose command is not the obvious one (80 rows to 35; 220
  lines to 175, 19.6 KB to 14.8 KB). Every request, with its variants, is in
  `references/requests.md`, which SKILL.md points to and which names every tool; the contract's
  per-tool `examples` take a tool's rows from there when SKILL.md's table does not name it. The
  SKILL.md ceiling is now 180 lines and 16,000 bytes, so the table cannot grow back (#687).
- refactor: SKILL.md keeps only the rows a model needs (#687) (#777)

Closes: #687

## 4.26.0

_Automated release: version and notes generated from pull requests merged since 4.25.0._

### Changed

- **`join.py` joins end to end by default (#681).** The default transition was a 0.5 s `fade`, so
  "join these" wrote a file 0.5 s shorter per boundary than the clips together, with the two clips
  blended across each cut. The default is now `--transition none`: the join is the clips' summed
  length, and `expected_duration` says so. This changes what an existing call without
  `--transition` writes. **To keep the old output, pass `--transition fade`** (with `--duration`
  for another length; 0.5 s is still its default). `--duration` with no transition is now refused
  (`kind: input`, the hint names `--transition fade`): with no `--transition` it was the length of
  the default crossfade, and with `--transition none` it was ignored. `render.py` projects are unchanged: a project's
  `transition` is still a 0.5 s fade unless it says otherwise, and render.py passes it to join.py
  by name.
- feat!: join.py joins without a crossfade by default (#681) (#780)

Closes: #681

## 4.25.0

_Automated release: version and notes generated from pull requests merged since 4.24.0._

### Added

- Six use-case pages on the site, linked from the top of README (#690): a vertical short with
  captions, a podcast episode as an audiogram, cleaning up a phone clip, a cut-down of a long
  recording, one master to several platforms, and a talk from two cameras. Each is one request end
  to end: what you say, the commands the skill runs on the clips in `demos/footage/`, what came back,
  the result (clips and GIFs already in the repository) and what to check.
  `test_use_case_pages_commands_are_accepted_by_the_tools` runs every command on them under
  `--dry-run`, so a renamed flag fails CI.
- `README.ja.md`, a Japanese translation of README, linked both ways and published on the site
  (#690). `test_readme_ja_keeps_the_english_headings_and_commands` keeps its headings, command
  blocks, inline code and tool count in step with README.md; the Development section and the
  agent-eval history rows stay English only.

### Changed

- SKILL.md asks for `--json-brief` on an ordinary edit (`--json` for the probe or the command lines): over eight
  ordinary edits the brief document is 0.29 of `--json`'s bytes. The brief document keeps a verification step
  that did not pass, so `verified: false` carries its reason (#682).
- feat: ordinary edits ask for --json-brief, which keeps a failed verification step (#682) (#784)
- docs: the roadmap lists what #633 leaves open after 4.x (#800)
- docs: use-case pages and a Japanese README (#690) (#773)

Closes: #682

## 4.24.0

_Automated release: version and notes generated from pull requests merged since 4.23.0._

### Changed

- `render.py` encodes a project of one uncut clip whose stages are fit, captions and loudness before a
  platform export (a `--template` render with `--cues`) once instead of once per stage: fit, caption and
  loudness plan their own filters, the captions against the frame fit plans and the loudness on the
  source, and the export reads the source through them. One lossy generation instead of three, and on a
  30 s 1080p reels render 56 % of the time with the machine loaded (31 % in two runs on a quieter machine). The result's `render_path` says `fused` or `staged`
  and `render_path_reason` why a project was staged; `--staged` keeps one file per stage (#357).
- feat: render.py encodes a template render in one pass (#357) (#785)

## 4.23.0

_Automated release: version and notes generated from pull requests merged since 4.22.5._

### Added

- `render.py --preview`: the whole project laid out at its own frame (every stage at the `--fast` preset), then
  made small by `proxy.py` (the short side 540, never enlarged) as `<output>_preview.mp4`; the output itself is
  not written, the check stage is not run, and the result says `preview: true` (#581). It refuses
  `--compare-project`, which checks a full-size delivered render.
- `cut.py --audition DIR [--audition-seconds 2]`: a small clip of each join and `DIR/index.json`, cut from the
  written cut, so a stream copy is heard at the keyframes it joined on; `audition.path` names the cut's mode (#581).
- `render.py` results and dry runs list `clips`: each clip's `speed_factor` and, for a one-clip project, the fit
  stage's `crop` or `placed`; the fit stage's `timing` too (#581).
- `fit.py --fit pad` and `--fit blur` report where the picture lands in the frame as `placed` in dry-run JSON,
  plans and results (#581).
- feat: render.py --preview, cut.py --audition, each clip's decisions and fit's placed (#581) (#783)
- chore(deps): codeql-action 4.39.5 (init, analyze, upload-sarif) and scorecard-action 2.6.0 together (#799)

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

## 4.15.0

_Automated release: version and notes generated from pull requests merged since 4.14.0._

### Added

- An FFmpeg outside the majors the test suite runs (6.x-9.x), a git or vendor build, or one whose
  version cannot be read now adds one `ffmpeg_version_untested` warning to every tool's result, and
  `doctor` reports it as `ffmpeg_tested` (#556). Nothing is refused; the run goes on as before.
- feat: say when the FFmpeg on PATH is not one the test suite runs (#556) (#752)

## 4.14.0

_Automated release: version and notes generated from pull requests merged since 4.13.0._

### Added

- `check.py --content` adds a `frame timing` row (#574): every frame's time, read from the packets,
  against the file's median step. A gap WARNs with how many frames are missing and where; a repeated
  time FAILs.
- feat: check.py --content finds dropped and repeated frames (#574) (#751)

## 4.13.0

_Automated release: version and notes generated from pull requests merged since 4.12.0._

### Added

- `check.py --expect-removed START-END` (with `--expect-changed` or `--expect-audio-changed`): a cut
  is checked against the reference with the declared spans taken out (#442, phase 3). Both
  `change_scope` and `audio_change_scope` gain `removed`; spans that do not match the cut FAIL.
- `check.py --expect-audio-changed` compares Matroska files too: they store no length per track,
  and the container's now stands for it (before, the row FAILed as not compared).
- feat: check.py --expect-removed, a cut checked against the reference minus its spans (#442) (#750)

## 4.12.0

_Automated release: version and notes generated from pull requests merged since 4.11.0._

### Added

- `cut.py --words FILE --word-segments 0-4,7-12`: cut on the words of a transcript, by index, joined with `--declick-ms`; `--margin`, `--margin-lead` and `--margin-tail` (no default), the cut on the source's frame grid, and `--onset-search SECONDS`, which moves a start to where the sound measurably rises (`measured: null` and the transcript time when it does not). The result's `word_segments` lists each range's words, transcript times, onset and the times cut (#449). `silence.py` already took `--margin-lead`, `--margin-tail` and the sentence flags.
- feat: word-timed cuts in cut.py (#449) (#748)

## 4.11.0

_Automated release: version and notes generated from pull requests merged since 4.10.0._

### Added

- `check.py --expect-audio-changed SPAN|none` (with `--compare`): the sound's side of `--expect-changed` (#442, phase 2).
  An `audio_change_scope` row and document say which 0.1 s windows of the two decoded tracks differ, graded against the
  declared spans; an untouched AAC re-encode of the same sound at 64 kbps or more is not a change.
- feat: check.py --expect-audio-changed, the sound's side of --expect-changed (#442) (#747)

## 4.10.0

_Automated release: version and notes generated from pull requests merged since 4.9.0._

### Added

- **A stream copy is verified against the span its keyframes allow, and says where it landed** (#620, the owner's decision of 2026-11-26 as a freeze exception).
  `cut.py` reports `snapped_segments` (`[[in, out], ...]`, read against `requested_start`/`requested_end`/`requested_segments`),
  holds the written length to the sum of those spans (the step `copy_span`: one frame plus the source's reorder depth per part,
  instead of `--tolerance`; a miss is `verified: false`), and adds the warning `copy_drift_large` when a copy's in or out
  sits more than 0.25 s from the request, naming `--accurate`. `docs/contract.md` states what a post-export mismatch does, tool by tool.
- feat: a copy cut is verified against its keyframe-snapped span (#620) (#746)

## 4.9.0

_Automated release: version and notes generated from pull requests merged since 4.8.4._

### Added

- **`caption.py`, `overlay.py` and `graphics.py` report where what they drew landed: `placement`** (#547).
  `{measured, x, y, width, height, frame_width, frame_height, touches_edge, samples}`, measured by rendering the run's own
  filter graph over a black and a white frame of the written size; a caption is the union of its cues (sampled at each
  cue's middle), a graphics template the union of four instants of its span. `touches_edge` names the frame edges the
  box reaches, so a caption that runs off the frame says so. A measured box removes `rendered_placement` from
  `unverified` (`legibility` stays); `render.py` keeps it.
- feat: caption, overlay and graphics report the measured box of what they drew (#547) (#745)

## 4.8.4

_Automated release: version and notes generated from pull requests merged since 4.8.3._

### Fixed

- An `.mxf` output of a re-encode (`cut.py --accurate`/`--smart`, fit, color, audio, export and the rest) is refused
  before ffmpeg runs, as `.webm` is, with `kind: input`, `reason: output_container_codecs` and a hint to `.mov` or `.mkv`. It
  failed after the encode started with "Codec 'aac' is not supported by the bitstream filter 'pcm_rechunk'" (#736).

### Changed

- A change to the changelog is a file under `changelog.d/` instead of lines under `## Unreleased`, so two open PRs no longer conflict in `CHANGELOG.md`; the release folds the fragments into the new version's section (#678).
- fix: an .mxf output of a re-encode is refused before ffmpeg runs (#736) (#744)
- chore: changelog fragments instead of editing ## Unreleased (#678), and the README says the crop window is fixed (#570) (#742)

## 4.8.3

_Automated release: version and notes generated from pull requests merged since 4.8.2._

### Fixed

- A stream-copy `cut` of an MXF keeps its start timecode: the copy's keyframe was read 3/23 s early (0.96 s for
  `--start 1.5`, where FFmpeg lands on 1.44 s), so the label was withheld and `source_carry` listed it as dropped (#696).
- fix: a stream-copy cut of an MXF keeps its start timecode (#696) (#739)

## 4.8.2

_Automated release: version and notes generated from pull requests merged since 4.8.1._

### Fixed

- A 10-bit (or deeper) source written as 8-bit now says so in the result's `notes`, for every tool,
  measured on the written file (#696). A stream copy that keeps the depth, and an 8-bit source, say nothing.
- fix: a deeper picture written as 8-bit says so in the result (#696) (#737)

## 4.8.1

_Automated release: version and notes generated from pull requests merged since 4.8.0._

- fix(fit): advise on flagged interlaced input (#730)
- chore: one file per defect-ledger entry, so two open fixes never conflict (#678) (#735)

## 4.8.0

_Automated release: version and notes generated from pull requests merged since 4.7.1._

### Fixed

- Captions and titles keep text-default pictographs such as 🌡 and 🍽 in the drawn text.
  Adding the emoji presentation selector (U+FE0F) still sends them through emoji handling (#696).

- Keep the colours of BT.709 and untagged SDR clips when mixing them in either order with
  grid, join, broll or multicam (#696).

### Added

- **`color.py --source-alpha-mode straight|premultiplied`, for a premultiplied source graded with `--keep-alpha`** (#453).
  `premultiplied` divides the colour by the alpha in RGB before the grade and multiplies it again after, so an
  offset or a non-linear grade no longer lifts or darkens partly transparent edges; the alpha is untouched.
  `straight` (default) is today's command. The result and its `alpha` step name the mode (`source_alpha_mode`);
  without `--keep-alpha` the flag is refused (`source_alpha_mode_needs_keep_alpha`). The premultiplied write
  (`--alpha-mode premultiplied`, every tool that has it) now multiplies in 16-bit RGB instead of 8-bit.
- ci: the release reads main's own commits (--first-parent), not a merged branch's (#734)
- fix: preserve colors when mixing tagged BT.709 and untagged clips (#709)
- feat: add agents plugin marketplace and Codex plugin (#673)
- fix: evals/run.py fills a slot with a whole name, not a word that contains it ("execute" ran cut) (#718)
- feat: measure, apply and verify reference pacing (#733)
- Test decoding of MP4 sweep outputs (#720)
- docs: document plugin and extension lifecycle (#726)
- test: pin selected-channel stereo PCM level and document the upmix (#727)
- test: check Japanese broadcast audio levels after delivery (#728)
- fix: preserve text-default pictographs in captions and titles (#725)
- Merge pull request #715 from kajisho5/claude/ffmpeg-skill-repo-setup-cn8xm4

## 4.7.1

_Automated release: version and notes generated from pull requests merged since 4.7.0._

- fix: isolate per-test output directories under tests/out (#685) (#707)

## 4.7.0

_Automated release: version and notes generated from pull requests merged since 4.6.5._

### Added

- **`audio.py --track FILE`: several audio tracks in one file, each with a name and a language (#420).**
  The input's own sound (`--audio-stream`) and the first audio stream of each `--track` become one audio
  stream apiece after the picture (stream-copied; an audio input writes none), in `.mov`, `.mkv` or `.mp4`.
  Each is written as it is: its own channel layout, rate and length (nothing mixed, resampled, padded or
  trimmed), as 24-bit PCM in `.mov` and `.mkv` and AAC in `.mp4`. `--track-name NAME` (also `--track-title`)
  and `--track-lang CODE` (also `--track-language`) are repeated in track order, the input's sound first;
  a language is an ISO 639-2 code of three lowercase letters. The result's `tracks` lists
  `{index, file, title, language, channels, duration}` read back from the file, a `track_tags` step
  checks the names and languages against it (`.mov` keeps only the languages QuickTime has a code for,
  and says so by failing the step), and a track longer than the picture is kept whole with a
  `track_longer_than_picture` warning. Refused, with `error.reason`: an output that is not
  `.mov`, `.mkv` or `.mp4` (`track_container`; a WAV holds one stream, and FFmpeg's MXF muxer stores no
  names or languages and cuts every track to the shortest), a flag that changes the sound
  (`track_rebuilds_sound`), more titles or languages than tracks (`track_labels`) and a language that is
  not three letters (`track_language`). A BWF or multitrack WAV with a start timecode is not written.
- feat: audio.py --track adds named, language-tagged audio tracks (#420) (#714)

## 4.6.5

_Automated release: version and notes generated from pull requests merged since 4.6.4._

### Fixed

- **The mixing tools get #711's relabel too.** `grid.py`, `join.py`, `multicam.py`, `broll.py` and
  `overlay.py` build each source's BT.709 conversion through their own helper, which 4.6.4's fix did not
  reach. On FFmpeg 9 an HDR source in them could still be written with a bt709 stream under bt2020/PQ
  container tags. One helper is now the BT.709 line's filter for every tool.

### Added

- **A guard for the colour class** (`test_guards.ColorGuard`, three ledger entries). Every tool that writes
  video runs on an HDR RGB source, and any output whose tags mix SDR and HDR fails it.
- fix: the mixing tools' BT.709 chains get the FFmpeg 9 relabel, and the colour class has a guard (#711) (#713)

## 4.6.4

_Automated release: version and notes generated from pull requests merged since 4.6.3._

### Fixed

- **On FFmpeg 9 a BT.709 preset over an HDR source wrote conflicting tags (#711).** The encoder's VUI
  said bt709 and the mp4/mov `colr` box said bt2020/smpte2084, because FFmpeg 9 takes the container's
  colour from the frames. The line now relabels the frames' primaries and transfer (`setparams`, no
  pixel changes), so both say bt709. FFmpeg 6.1 to 8 wrote bt709 already and are unchanged.
- fix: a BT.709 line's container tags agree with its stream on FFmpeg 9 (#711) (#712)

## 4.6.3

_Automated release: version and notes generated from pull requests merged since 4.6.2._

### Fixed

- **An HDR or BT.2020 RGB source is converted with the matrix its line is tagged with, and a 10-bit master keeps
  its HDR tags (#559).** `export.py --preset youtube` (and the other 8-bit presets, and `grid.py`) tag BT.709 and
  made such a source's YUV with FFmpeg's BT.601 default: the red C03028 read CE3E26 by its bt709 tag; it is now
  converted with the BT.709 matrix and reads C02E27 (the primaries and transfer are still not converted, and the
  `colour_not_converted` warning still says so). `--preset prores`, `dnxhr-*`, `prores4444`, `prores4444xq`,
  `vp9-alpha` and `graphics.py` / `overlay.py` `--keep-alpha` wrote no colour tag for it (ffprobe:
  unknown/unknown/unknown; the 8-bit DNxHR lines said bt709 over BT.601 pixels): they now carry the source's
  primaries and transfer and bt2020nc, the matrix the picture was converted with, as a YUV source does.
- fix: an HDR RGB source is converted with the matrix its line is tagged with, and a 10-bit line keeps its HDR tags (#559) (#708)

## 4.6.2

_Automated release: version and notes generated from pull requests merged since 4.6.1._
### Changed

- **Tools start faster (#679).** The FCPXML writer imports `xml.sax.saxutils`, which pulls in
  `urllib.request`, `http.client` and `ssl`, only when it writes, instead of every tool importing it at
  start-up. No tool's output changes. `cut.py --help`, median of 31 interleaved runs: 119 ms -> 83 ms.
  Importing the transcription and text-layout modules on first use saved 3 to 4 ms more and made
  `mock.patch` of a re-exported name leave the patch in place on exit, so it was left out. No probe
  cache: a run probes each input once.
- fix: audio.py --duck lifted at a random point and differed per run (#671) (#705)
- test: a killed command reports what its processes were doing (#533) (#704)

## 4.6.1

_Automated release: version and notes generated from pull requests merged since 4.6.0._

### Changed

- **Tools start faster (#679).** The FCPXML writer imports `xml.sax.saxutils`, which pulls in
  `urllib.request`, `http.client` and `ssl`, only when it writes, instead of every tool importing it at
  start-up. No tool's output changes. `cut.py --help`, median of 31 interleaved runs: 119 ms -> 83 ms.
  Importing the transcription and text-layout modules on first use saved 3 to 4 ms more and made
  `mock.patch` of a re-exported name leave the patch in place on exit, so it was left out. No probe
  cache: a run probes each input once.
- refactor: only the FCPXML writer imports the xml chain (#679) (#703)

## 4.6.0

_Automated release: version and notes generated from pull requests merged since 4.5.3._

### Added

- **`join.py --audio-lead S` (J-cut) and `--audio-lag S` (L-cut) (#675).** With `--transition none`,
  the next clip's sound starts S seconds before its picture (lead), or the previous clip's sound runs
  S seconds past the picture change (lag), at every boundary. Sync is kept, so each boundary costs S
  seconds of a clip: two clips of 8 s and 6 s with S = 0.5 join to 13.5 s. S is whole frames of the
  output rate; the result carries `audio_lead_seconds` / `audio_lag_seconds` and `expected_duration`
  is the shortened length. Refused, with `error.reason`: with a transition, with `--copy`, both
  flags together, and S under a frame or not shorter than a clip. SKILL.md routes "J-cut", "L-cut",
  "cutaway", "cut-in", "reaction cut", "insert" and "smash cut" to their tools;
  `references/requests.md` has the full table of editors' names.
- feat: J-cut and L-cut in join.py (#675) (#701)

## 4.5.3

_Automated release: version and notes generated from pull requests merged since 4.5.2._

### Fixed

- **`cut.py --segments`, `cut.py --remove` and `silence.py` move the chapters with the ranges they
  keep (#696).** A join of several ranges kept the source's chapters at the source's times, past
  the output's end. Found by the new time guard, not by a report.
- **Any tool that changes the length and leaves chapters behind now says so (#696).** The common
  result writer warns `chapters_not_retimed` when an output of another length carries chapters and
  its tool declared no time map.

### Added

- **Every class of defect fixed three times has a guard that runs every tool (#698).**
  `tests/test_guards.py` runs all the tools (the multi-input ones included) on a 16:9, 5.1,
  chaptered, subtitled clip with stdin left open, and fails on: chapters left at the source's
  times (time), a lost channel or a picture mostly bars or cropped away with nothing said
  (claim), a dry run that reports a measurement, or a record that judges a file it does not name
  (not_measured), the sound before the picture or a result whose first line is not `wrote`
  (surface), a tool that waits on an open stdin (automation). Each was checked by putting the old
  defect back. `docs/defect-guards.json` lists them, and `revert_proof.py` refuses a fix of a
  class with three ledger entries and no guard, so the next class that keeps coming back gets
  one before its fourth fix.
- fix: every class of defect fixed three times has a guard that runs every tool (#700)

## 4.5.2

_Automated release: version and notes generated from pull requests merged since 4.5.1._

### Fixed

- **A crop that keeps less than half of the picture is said (#688).** `fit.py`, `export.py` and
  `join.py` with `--fit crop` into a frame of the other shape (a 16:9 clip into 9:16 keeps 32%)
  now warn `picture_mostly_cropped` with the fraction kept, as a pad that leaves the picture small
  has since 4.3.4. The file is unchanged.
- **Chapters follow a change of time (#696).** `pad.py --start`, `reverse.py`, `speedramp.py`,
  `freeze.py` and `fit.py --method speed|trim` left a source's chapters at the source's times;
  they are now moved, mirrored or scaled with the picture, clipped to the output, and a chapter
  left with no length is dropped. MP4 and MOV still start their first chapter at 0 (the
  container's chapter track has no gap); Matroska keeps the exact times.
- fix: a crop that keeps less than half of the picture is said, and chapters follow a change of time (#697)

## 4.5.1

_Automated release: version and notes generated from pull requests merged since 4.5.0._

### Fixed

- **A forced frame rate relabels the start timecode in every tool that takes `--fps` (#470).**
  `proxy.py`, `denoise.py`, `crop.py`, `redact.py`, `straighten.py` and `sphere.py --fps 50` on a
  25 fps source starting 01:00:00:12 kept 01:00:00:12; it is 01:00:00:24 at 50 now, as `fit.py`
  already wrote.
- **`audio.py` keeps the picture as the first stream (#470).** With the picture kept (`--voice`,
  `--music`, `--replace`, ...) the sound was stream 0.
- **`broll.py --audio b|mix` keeps a 5.1 A-roll in 5.1 (#470).** It was folded to stereo with
  `verified: true`. Mono and stereo A-rolls are mixed in stereo as before.
- fix: a forced frame rate relabels the timecode, audio.py keeps the picture first, broll keeps 5.1 (#695)

## 4.5.0

_Automated release: version and notes generated from pull requests merged since 4.4.2._

### Added

- **`wrote`: the first line of a result says what was written and where it misses.** Every tool
  that writes a media file now puts one line first in its `--json` document:
  `"wrote": "7.620 s (ASKED 7.500 s: 0.120 s longer), 1920x1080, 24.0 fps, picture and sound"`.
  A stream-copied cut that lands on a keyframe said `verified: true` with the miss in
  `duration_error_ms` further down, and a caller that read the top reported the cut as exact.
- feat: the first line of a result says what was written and where it misses (#693)

## 4.4.2

_Automated release: version and notes generated from pull requests merged since 4.4.1._

### Fixed

- **`font_used.substituted` is `null` where no face was established (#663).** `caption.py
  --fonts-dir` with no face of the asked name, `--ass`, and a family looked up by name reported
  `file: null` beside `substituted: false`, which reads as "not substituted". It is `null` there
  now: `false` means the file is the asked family, `true` that it is another.
- fix: font_used.substituted is null where no face was established (#674)

## 4.4.1

_Automated release: version and notes generated from pull requests merged since 4.4.0._

### Fixed

- **A position given in milliseconds is its frame in `freeze.py`, `broll.py` and `speedramp.py` too
  (#653).** At 30000/1001, `freeze.py --at 1.902` held the frame after the one at 1.9019 s,
  `broll.py --at 1.902` began the cutaway a frame late, and a `speedramp.py` segment ending at
  1.902 changed speed a frame late. The three now read the time as `cut.py` does since 4.3.6: the
  nearest frame when it is within half a millisecond.

### Changed

- **SKILL.md: one ordinary edit is one call.** The workflow's eight steps (probe, dry-run, run,
  check, verify, look) read as the path for every request, and a model took a plain cut or resize
  through all of them. A paragraph now says which requests need one call with `--json` and which
  need the steps (a delivery, a long or overwriting job, an edit that changes what the picture
  shows). Nine routing rows are merged into their neighbours to stay inside the 220-line budget;
  no request loses its row.
- fix: a position given in milliseconds is its frame in freeze, broll and speedramp too (#672)
- docs(skill): one ordinary edit is one call (#670)

## 4.4.0

_Automated release: version and notes generated from pull requests merged since 4.3.6._

### Added

- **`audio.py --mute`: the sound is removed in one call.** The picture and subtitles are copied;
  nothing is re-encoded.
- **`fit.py --fade-in S --fade-out S`: a fade from and to black, picture and sound together.** The
  fade-out ends at the output's length, with `--duration` too. `audio.py --fade-in/--fade-out`
  stays the sound-only fade.
- **`export.py --duration S`: a delivery of the first S seconds**, for "a Reel of the first 15
  seconds" (`--preset reels --fit crop --duration 15`). `--max-mb` sizes for the shorter length.

### Changed

- **A 9:16 frame smaller than a delivery frame is said.** `fit.py --aspect 9:16` on a 1280x720
  clip keeps the source's size and writes 406x720, as before; the result now says so and names
  `--width 1080` for the usual 1080x1920. SKILL.md's "make it vertical" row asks for it.
- **An enlargement is Lanczos.** When `fit.py` or an `export.py` preset writes a frame larger than
  the picture, the scale uses `-sws_flags lanczos`; a frame of the source's size or smaller is the
  command it was.
- feat: a small 9:16 frame is said, an enlargement is Lanczos, and mute, fade and a delivery length are one call (#669)

## 4.3.6

_Automated release: version and notes generated from pull requests merged since 4.3.5._

### Fixed

- **MCP on Windows: a `tools/call` is answered while the client keeps its pipe open (#664).** From
  3.10.0 the response was written only when the client closed stdin: the tool ran and wrote its
  file, but its process had inherited the server's stdin (the client's JSON-RPC pipe) and did not
  finish exiting while that stayed open. A client that waits for the answer waited for ever. Every
  child this skill starts now gets its own stdin. Reported, traced and fixed in one word by
  @haikal2715.
- **A time given in milliseconds is cut on its frame (#653).** At 30000/1001, `cut.py --start 1.902`
  kept one frame fewer than `--start 1.9019` and `--end 1.902` one more: a boundary rounded to the
  millisecond fell just after its frame. `cut.py` now cuts a start or end on the nearest frame when
  that frame is within half a millisecond; `requested_start` and `requested_end` stay what was
  asked. By @zfareed.
- **Twenty options have their help text (#558).** `--help` showed twenty options of `graphics.py`,
  `join.py`, `look.py`, `multicam.py`, `overlay.py`, `silence.py` and others with nothing after the
  name; each now says what it takes, and a test refuses an option without help. By @zfareed.
- fix: MCP on Windows answers a tool call, a millisecond time is cut on its frame, twenty options have help (#668)

## 4.3.5

_Automated release: version and notes generated from pull requests merged since 4.3.4._

### Fixed

- **`look.py --at` no longer enlarges the frame.** Every frame was written at `--width` (default
  1280): a 720x1280 clip's frame came out 1280x2276, interpolated and over 2 MB. A frame taken to
  inspect is now at most `--width` wide and never wider than the source; contact sheets and
  `--compare` images keep the width asked. Found by a reader's test of 4.2.2.
- fix: look.py --at no longer enlarges the frame (#667)

## 4.3.4

_Automated release: version and notes generated from pull requests merged since 4.3.3._

### Fixed

- **A picture that ends up mostly bars is said (#665).** A 720x1280 clip through
  `export.py --preset youtube` was written as 1920x1080 with the picture a third of the frame,
  `verified: true`, and no word about it; the same for a landscape clip into `reels` and for
  `fit.py --aspect 9:16` with its default `pad`. `diagnostics.warnings` now carries
  `picture_small_in_frame` (the fraction, the source size, the frame) when a solid-colour pad leaves
  the picture less than half of the frame, and the message names `--fit crop` and the presets of
  the other shape. The file written is unchanged. Found by a reader's test of 4.2.2.
- fix: a picture that ends up mostly bars is said (#666)

## 4.3.3

_Automated release: version and notes generated from pull requests merged since 4.3.2._

- fix: leave unestablished fonts-dir selections unresolved (#662)

## 4.3.2

_Automated release: version and notes generated from pull requests merged since 4.3.1._

- fix: an incomplete indexed input fails before its partial output is accepted (#661)

## 4.3.1

_Automated release: version and notes generated from pull requests merged since 4.3.0._

### Fixed

- **FFmpeg 9.1: a tool that writes AAC no longer runs until its time limit (#659).** 9.1 made a new
  coder the AAC encoder's default, and on some sound it never returns: `sync.py --replace-audio`
  with a second file starting 0.1 s or 2.5 s late (mono, 192k) left a 48-byte file on Windows with
  FFmpeg 9.1.0. From 9.1 on, every AAC track is written with the coder that was the default until
  then (`-aac_coder twoloop`, visible in the plan); on older builds the commands are unchanged. A
  command that names a coder keeps it.
- fix: from FFmpeg 9.1 on, AAC is written with the coder that was the default until then (#660)

## 4.3.0

_Automated release: version and notes generated from pull requests merged since 4.2.2._

- **A wrong call is answered with the corrected command.** Where every mistake on the line has one answer, the usage error ends with `try:` and the whole command, ready to copy: `denoise.py --strength strong` gets `--strength high`, `silence.py --threshold -30dB --min-silence 0.8s` gets `--threshold=-30 --min-silence 0.8`, `cut.py --strat 1` gets `--start 1`. Nothing is suggested when a mistake has no single answer.
- **Three things most models asked for.** `proxy.py --height 360` (the width follows), `redact.py --rect 100:40:180:60` (the rectangle in one value) and `metadata.py --chapter 0:00=Intro --chapter 1:30=Main` (chapters without a file). Each came from most of nine models given the same tasks blind.
- `tests/first_try.py` gives a blind call a two-minute clip and real files for the names it invents (`b.mp4`, `music.mp3`, `a.srt`, `logo.png`), so a refusal is about the call. The strongest model's calls that run on the first try read 48 of 126 with it (39 before).
- feat: the corrected command after a wrong call, and three options most models asked for (#656)

## 4.2.2

_Automated release: version and notes generated from pull requests merged since 4.2.1._

- **An output that ffmpeg would split into files of its own naming is refused.** `-o out.m3u8` wrote `out0.ts`, `-o out.mpd` wrote `init-stream0.m4s` and `-o frame%03d.png` wrote `frame001.png` onward; files of those names that already existed were replaced without `--overwrite`, and the tool failed only afterwards (#562). Every tool now refuses such a name before anything runs, dry runs included, as `output_extension_unsupported`. A literal percent in a name (`100%.mp4`) and `look.py`'s single image are written as before. Thanks to @zfareed, whose #568 worked out which names ffmpeg expands.
- Seven range checks that the shared step of 4.1.3 had made unreachable are removed (`straighten --degrees`, `cropdetect --limit`, `overlay --opacity` and `--chromakey-blend`, `stabilize --zoom`, `audio --stereo-widen` and `--denoise-strength`); the answer for a value outside the range is the shared one.
- fix: an output ffmpeg would split into files it names is refused, and seven unreachable range checks go (#655)
- Build(deps): Bump release-drafter/release-drafter/autolabeler (#649)
- Build(deps): Bump release-drafter/release-drafter from 7.10.0 to 7.11.0 (#650)

## 4.2.1

_Automated release: version and notes generated from pull requests merged since 4.2.0._

- **A half frame rounds up in the timeline.** 0.5 s at 25 fps is frame 13 in a timeline, in its EDL and in the output's start timecode, as `decision.py` and FFmpeg count it; Python's `round()` had made it 12 (#638, contributed by @dchaudhari7177 in #644).
- **`render.py --cache DIR --dry-run` leaves the disk alone.** It created the directory and wrote and removed a file named `.writable` there, which deleted a caller's file of that name (contributed by @xunguangzlj-cloud in #561).
- **`join.py --copy` reads the whole stream when the tail was not read.** Some ffprobe builds answer the head interval and stop; the measured span then ended early (#566, contributed by @Ethereal49 in #567).
- fix: three fixes from outside contributors (half-frame rounding, dry-run cache, join span), with their ledger lines (#654)

## 4.2.0

_Automated release: version and notes generated from pull requests merged since 4.1.3._

- **Ten options take the name people reach for.** An angle is `--angle`, a length of time `--duration`, a text size `--font-size`, a strength `--strength`, the fill of a frame `--pad-color`: decided in 4.1.1, and until now a tool that held an older name answered the decided one with a hint. Now it runs: `straighten.py --angle 2` (and `--pad-color`), `freeze.py --duration 2`, `cropdetect.py --duration 5`, `verify.py --duration 6`, `caption.py --font-size 40`, `metadata.py --min-silence 1`, `stabilize.py --strength 6`, `grid.py --audio 0` (and `--pad-color`). The older spellings (`--degrees`, `--hold`, `--seconds`, `--size`, `--silence-min`, `--shakiness`, `--fill-color`, `--audio-from`, `--background`) keep working, and MCP argument names are unchanged. Eight recorded first-try stumbles are now calls that run.
- **Eight more spellings, chosen by measuring.** The same 126 tasks were given blind to nine models, from an 8B open model up; where most of them used the same word for an option a tool already has, that word now runs: `silence.py --padding` and `--min-duration`, `loudness.py --target` and `--true-peak`, `loop.py --count`, `sphere.py --fov`, `broll.py --broll` and `--start`. Calls that ran on the first try went from 33 to 39 of 126 for the strongest model, 22 to 29 for a 26B model and 2 to 6 for an 8B one. A refused number is now named by the spelling that was typed.
- feat: options take the name people reach for, as a second spelling (#652)
- docs: a new basketball take in the showcase and the gallery, and README buttons and badges (#651)

## 4.1.3

_Automated release: version and notes generated from pull requests merged since 4.1.2._

- **Edge values are probed, and the probe is a skill.** `tests/edge_values.py` gives every numeric option of the single-input tools a zero, a negative and a huge value in a dry run and lists the calls that ran or hung; `.claude/skills/edge-probe/SKILL.md` has the loop, with the few properties a tool should keep. The first round is #645: 558 calls, 344 refused, two options that hang on a huge value. Nothing in the tools changes here.
- **A number outside what an option takes is refused, on every tool.** `cropdetect.py --samples 1000000000` and `graphics.py --template countdown --from 1000000000` gave no answer; `caption.py --size -1` and `overlay.py --font-size 1000000000` wrote a file; `fit.py --width 1000000000` failed inside ffmpeg with a message that named no option (#645). One shared step now reads every numeric option: a range the help states as `a..b` is the range taken, a negative is refused unless the help names one (a level in dB, an angle, `-1 = never`), and no value is past a million (a sample count aside). The answer names the option and prints its help. Ranges that were missing are in the help: `cropdetect --samples` 1..100, `graphics --from` 0..600, `overlay --font-size` 1..2000, `audio --gain` -96..96, the widths of `fit`, `look`, `proxy` and `waveform` up to 16384; `scenes --threshold` is 0..100 as its help said. The same probe that found 213 accepted edge values now finds 104, each one a value its help describes.
- fix: a number outside what its option takes is refused on every tool (#648)
- docs: edge values are probed by tests/edge_values.py, and the probe is a skill (#646)

## 4.1.2

_Automated release: version and notes generated from pull requests merged since 4.1.1._

- **A shortened name of a shared option is refused.** `freeze.py --time 3 --hold 1` ran: argparse read `--time` as `--timeout`, the run had a three second limit, the last frame was frozen and nothing said so. `--timeout`, `--overwrite`, `--dry-run`, `--plan`, `--progress`, `--fast`, `--json-brief` and `--output` are now spelled in full (`--over`, `--dry` and `--out` are refused, with the full name). A tool's own options keep the shortening (`caption.py --lang`).
- **More guessed names are answered.** 126 calls were written by an agent shown only each tool's name and one line about it; 27 ran. Of the 64 that used an option the tool does not have, the answer named the tool's own option for 33 before and 49 after: a hint now matches words with a hyphen or a space, leaves the shared options out, and fifteen help strings use the word people reach for (`--size`, `--resolution`, `--max-size`, `--padding`, `--framerate`, `--mode`). Forty of those calls join `docs/stumbles.jsonl` (78 lines).
- **The probe is a skill.** `.claude/skills/first-try-probe/SKILL.md` and `tests/first_try.py` hold the loop: a fresh agent writes calls blind, they are run with `--dry-run`, and each miss is taught and recorded.
- **A guessed option name is answered with the right one.** Every tool now adds to its usage error, for each `--flag` it does not have: its nearest option (`--treshold`: did you mean `--threshold`?), the options whose help uses the word (`straighten.py --angle`: `--degrees` mentions 'angle'; `fit.py --ratio`: `--aspect`), and the tools that do take a flag of that name (`export.py --width`: `fit.py` and others). It is said even when a required option is also missing, where argparse named only that one. `overlay.py --position` lists its names when one is wrong.
- **First-try stumbles are recorded and replayed.** `docs/stumbles.jsonl` holds each call an agent got wrong (what it typed, what came back, what was right, the class); a line marked `taught` is run by the tests and the tool's answer must name the way out. Five stumbles where the result is wrong and says nothing are listed as `open`.
- **Option names stop growing apart.** The names for an angle, a strength, a text size, a duration and the rest are decided (docs/design-decisions.md, "one name per meaning"). Nothing is renamed while the freeze holds; a test keeps a new option from taking an older name and a shared name from meaning two things. Twenty-four more wrong calls, each another tool's name for the same thing, are in the ledger and answered.
- fix: a shortened name of a shared option is refused, and more guessed names are answered (#643)

## 4.1.1

_Automated release: version and notes generated from pull requests merged since 4.1.0._

- **A guessed option name is answered with the right one.** Every tool now adds to its usage error, for each `--flag` it does not have: its nearest option (`--treshold`: did you mean `--threshold`?), the options whose help uses the word (`straighten.py --angle`: `--degrees` mentions 'angle'; `fit.py --ratio`: `--aspect`), and the tools that do take a flag of that name (`export.py --width`: `fit.py` and others). It is said even when a required option is also missing, where argparse named only that one. `overlay.py --position` lists its names when one is wrong.
- **First-try stumbles are recorded and replayed.** `docs/stumbles.jsonl` holds each call an agent got wrong (what it typed, what came back, what was right, the class); a line marked `taught` is run by the tests and the tool's answer must name the way out. Five stumbles where the result is wrong and says nothing are listed as `open`.
- **Option names stop growing apart.** The names for an angle, a strength, a text size, a duration and the rest are decided (docs/design-decisions.md, "one name per meaning"). Nothing is renamed while the freeze holds; a test keeps a new option from taking an older name and a shared name from meaning two things. Twenty-four more wrong calls, each another tool's name for the same thing, are in the ledger and answered.
- fix: a guessed option name is answered with the right one, and first-try stumbles are recorded and replayed (#642)

## 4.1.0

_Automated release: version and notes generated from pull requests merged since 4.0.1._

- **The review page has the site's ground.** Three soft glows sit behind the panels and the panels' corners are rounder (20px). The panels stay opaque, so the small type and the check results keep their contrast; the layout is unchanged.
- **The showcase is rebuilt from 1080p footage and plays in the page's language.** Nine clips AI-generated with Google Veo and three shot on a phone (stabilised, a night shot lifted and denoised, 60 fps slowed down) replace the four earlier ones: a talk laid out with its slides (side by side, picture in picture, a cutaway, a captioned vertical short), a pause removed, a green-screen composite in a new room, a levelled horizon, colour, and speed and reframing. The talk, the composite and the reel exist in English and Japanese, and the site plays the one for the language shown. `demos/showcase.py` builds all of it; `docs/showcase.md` has the commands and what the build showed.
- **The before/after gallery (`docs/demos.md`, the README's and the site's previews) is rebuilt on real pictures.** `demos/build.py` takes its pictures from `demos/footage/` in place of colour bars and fractals; the sound stays synthetic so the measured pauses and levels hold. The waveform previews are drawn as thin bars, the source in grey and the result in the brand green running to blue, and the loudness demo measures a real voice.
- **The site and the README show the review page**, with a screenshot made from real footage in each language and the three steps to call it and send a change back.
- chore(review): the review page has the site's ground (#641)
- docs: the showcase is rebuilt from twelve clips, and the site and README show the review page (#640)

## 4.0.1

_Automated release: version and notes generated from pull requests merged since 4.0.0._

- **The Pages site has the 4.0 look and a showcase.** The landing page is dark in every theme with glass surfaces, leads with `npx ffmpeg-skill setup`, and plays five videos made from four AI-generated clips (Grok Imagine) with the skill's tools only; `demos/showcase.py` builds them and `docs/showcase.md` lists the request and the exact commands.
- **Every logo and icon file is the current mark**, the plugin listing's icon and the Cursor plugin's logo included; the link preview image is the v4 card.
- **The review page's spacing is on a 4px grid.**
- **A release after a hand-bumped major is published again.** 4.0.0's section sat on top of this file with no `## Unreleased` above it, and the release job's bump step stopped on the missing heading, so the changes merged after 4.0.0 were not released. The step now writes the new section above the first version heading when there is no `## Unreleased`.
- fix(release): a release after a hand-bumped major is published again (#639)
- docs: the 4.0 look on the Pages site, a showcase of four edited clips, and current logo files (#637)

## 4.0.0

The third deliberate break (4.0.0). What changed and how to migrate: docs/contract.md, "What 4.0 changed".

### Added

- **A review page for a render project, for standalone use (#633).** `npx ffmpeg-skill review project.json --result run.json` (or `python3 scripts/_review.py`) writes a folder with an `index.html`: one editor-style screen for a computer (16:10, three columns) with the sources and their probe facts, the work steps in order, a viewer that plays the output (in a phone frame with the platform's safe area for a tall frame, as a plain monitor otherwise), a timeline with the clips, the caption cues and the sound's waveform, and every measured row against what was expected. Each element has a number (`S1` source, `C1` clip, `T1` caption, `A1` sound, `M1` marker, `R1` range, `P1` measurement, `#1` work step); pressing one adds a row to an instruction for the agent, and "Copy the instruction" gives the text to paste, with the project, the `render.py` command and one line per row. A work step lists every flag of its tool, read from the contract, and any of the 42 tools can be added as a new step. A caption's text and its line breaks are edited in a text box and go into the instruction (`\n` for a break). A clip's in, out and speed are edited in place and "Save project" saves the edited project; rendering it again is `render.py` as before. English, Japanese, Korean and Chinese. The page needs no network and runs nothing. It is not a contract tool and the MCP server does not list it, so a caller that owns the review (Velisa) never reaches it.

### Changed

- **The stability promise is split by tool.** `contract --json` gives each tool `stability`: the 12 core tools are `stable` (the 3.x promise, for the whole of 4.x), the other 30 `beta` (an argument or output key may change in a minor release after one minor in `deprecated`).
- Delivery templates include the applicable `check.py --content` rows by default (#575).
- **`export.py`'s platform presets meet the platform's loudness by default (#579).** A quiet source exported with `--preset reels` was delivered at about -56 LUFS with a warning; it is now corrected in the same call (-14.06 LUFS on that source, `loudness.normalized: true`). `--no-normalize` keeps 3.x's measure-and-report behaviour; `--normalize` is still accepted.
- Return a verification failure when a video delivery misses a required export property (#620).
- Ask for a duration method before making a large implicit retime in `fit.py` (#582).

- **Speech nobody named is no longer transcribed as English by an English-only model.** `caption.py --transcribe` and `silence.py --transcribe` under `--engine auto`, with no `--language` (`--filler-lang`), no detectable language and only an English-only Parakeet model able to run, used to transcribe anyway and add a note saying English was assumed: Japanese speech came out as English words, and the note was read after the captions were burned. The call is now refused before anything is transcribed or written (`kind: input`, `reason: english_only`, or `engine_failed` when a Whisper engine ran and failed), and the refusal names the flag. Name the language (`--language en` for English), install a Whisper engine for other languages, or give Parakeet a multilingual (v3) model. The warning `asr_language_assumed` and `silence.py`'s top-level `notes` are gone with it.

### Fixed

- **A normalised sound stays where its picture is.** `loudness.py`, and `export.py --normalize` (now the default for platform presets), played every sound after a stretch of digital silence about 89 ms late against the copied picture on FFmpeg 6.1, and cut as much off the end: loudnorm's output frames jumped in time while its samples ran on. The samples are restamped in order from the first one's time. A gap in the source's sound (from 10 ms) is filled with silence first, so the sound after it stays in place: the restamp closed such a gap, and each later sound played early by the gap's length.
- **`waveform.py --at` refuses a flag it would ignore.** `--fps`, `--silence-threshold`, `--quality`, `--fast`, `--preset`, `--codec`, `--hw` and the audiogram layout flags shape only the video output; with `--at`, which draws PNGs, they were accepted and did nothing. Each is now refused by name.
- **`fit.py --fit crop` no longer warns about motion spread over the whole frame (#630).** A 16:9 to 9:16 crop cuts 68% of the width, so evenly spread motion (a pan, handheld footage) always had more than half of it outside and raised `crop_content_off_centre`, suggesting the `--crop-x` already in use. The motion rule now asks for an excess of 0.15 over the discarded share, as the detail rule does, and the warning no longer names the anchor the run used.
- **A stream-copy join of AAC clips no longer lets the sound fall behind (#610).** `join.py --copy`
  played each later clip's AAC priming at its seam and carried each clip's sound past its picture
  into the next: on eight 4 s clips the beep came 32 ms later at every join (224 ms by clip 8) in
  `.mp4`, `.mov` and `.mkv` alike, and the result said `verified: true`. The delay is now predicted
  from each clip's priming and decoded sound length (it matched the measured delay at all eight
  clips), and a copy join whose sound would be more than 50 ms behind, or ahead (clips whose sound
  is shorter than their picture pull it 10.7 ms earlier per join), at any clip is refused
  (`join_copy_mismatch`, `details.aac_drift_ms`); two such clips still join, three do not.
- **A still image with a `%` in its name that is not a pattern can be used (#558).**
  `overlay.py --image 'a%20b.png'` (also `50%.png`, `insert.py`, `broll.py --insert`, `probe.py`)
  failed inside ffmpeg with "Option pattern_type not found". A still with a `%` in its name is now
  opened with `-f image2 -pattern_type none`, which reads a literal `%` and a `%d` name alike as
  the one file (measured on FFmpeg 6.1.1 for `.png` and `.jpg`).
- **A relative subtitle path with a colon works (#558).** `caption.py --srt ./a:b.srt` (and
  `d:e/c.srt`) burned in failed with "Protocol not found": the `./` was dropped before the path reached the
  subtitles filter. A relative path whose first segment has a colon is written `./...` in every
  filter option (subtitles, ass, LUT, font and text files).
- **An output extension FFmpeg has no muxer for is refused before ffmpeg runs (#558).**
  `-o weird.xyz` failed as `kind: ffmpeg` after a dry run that completed. It is `kind: input`,
  reason `output_extension_unknown`, dry runs included, judged by the installed build's own muxer
  list; an extension the build knows is never refused, and one outside the common ones costs a
  one-time lookup of about two seconds.
- **An input that is empty, a directory or not media says so (#558).** Reasons `input_empty`,
  `input_is_directory` and `input_not_media`, each with a hint, in place of ffprobe's raw lines
  with a memory address in them.
- **A file the user may not read is "permission denied", not "input not found" (#558).** Reason
  `input_permission_denied`, for a file behind a directory that cannot be searched and for an
  unreadable file, in a dry run too; `join.py`, `audio.py`, `render.py` and `verify.py` name it the
  same way, and `verify.py` no longer ends in a traceback on such a path.
- **`contract --json | head` no longer prints a traceback (#558).** `scripts/_contract.py` exits 0
  quietly when the reader of its output closes the pipe (README's quick start does this).
- **An input name starting with a dash is read as a file (#558).** `probe.py -- -report` and
  `-- -dash.mp4` failed in ffprobe, and `-report` left an `ffprobe-*.log` in the working
  directory. Such a name reaches ffmpeg and ffprobe as `./name`; the default output named after it
  is written too, and `verify.py` and `report.py` pass it on as a file.

