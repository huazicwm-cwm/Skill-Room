# ffmpeg-skill changelog archive — 3.7.0 to 3.0.0

Verbatim release entries moved out of `kajisho5__ffmpeg-skill/CHANGELOG.md`. Newest first.

## 3.7.0

_Automated release: version and notes generated from pull requests merged since 3.6.7._

### Added

- **`audio.py --tempo FACTOR` and `--length-samples N`** (#486). `--tempo` changes the tempo of
  the main track and keeps its pitch, with `atempo` stages of 0.5–2.0 chained for a factor outside
  that range (0.1–10); `--length-samples` pads with silence or trims the track to N samples per
  channel before it is encoded, and a `length_samples` verification step decodes the written track
  and counts them: the count must be N for a lossless output (PCM, FLAC, ALAC) and within one
  codec frame of N for a lossy one, whose encoder pads to whole frames. With
  `--length-samples`, an Opus output counted at a rate other than 48 kHz is refused (an Opus stream
  decodes at 48 kHz, so the file would not hold N samples), with `--sample-rate 48000` as the way
  out; without `--length-samples` an Opus output of any rate is written as before. The result's `timing` reports `{tempo, atempo, length_samples, sample_rate}`. Both
  need an audio output (`--tempo` also takes a `--replace` track beside the picture): the input's
  own sound beside its stream-copied picture would drift from it, and is refused.
- **`audio.py --sample-rate HZ` and `--channel N`** (#487). `--sample-rate` resamples the output
  (`aresample`, after the mix); `--channel N` keeps one channel of the track by its 0-based index
  as a 1-channel output (two identical sides with `--stereo`). The output's rate and channel count
  are read back by probe, as the `sample_rate` and `channels` verification steps; the `audio`
  block reports what was asked (`sample_rate`, `channel`), not a measurement.
  An index past the track's channels, and `--channel` with `--downmix`, are refused before ffmpeg
  runs.

### Fixed

- **A source tagged colour space `gbr` can be graded with `--keep-alpha`** (#454). FFmpeg's PNG
  encoder tags a PNG-in-`.mov`/`.mkv` stream `gbr`, and the alpha line passed it back as
  `-colorspace gbr`, a name the option refuses, so every `color.py --lut/--correct --keep-alpha` of
  such a source failed (`graphics.py` and `overlay.py` share the line). `gbr` is no longer carried
  over (the PNG line tags itself; a YUV line would be mislabelled by it). The sweep of every probed
  tag passed back as an option found a second name: `-color_trc` refuses ffprobe's `bt470m` and
  `bt470bg` (PAL/NTSC-tagged sources), which failed the same alpha line and made `cut.py --smart`
  fall back to a full re-encode. `_common/color.carried_tag()` now spells every such tag the way
  its destination takes it.
- **A video-only VP9/AV1 `.webm` is not refused for an audio encoder it never uses** (review of
  #492). The new WebM check (#488, below) read `-c:a aac` in `cut.py`'s line for a silent source
  as a sound WebM cannot hold; an encoder option is only a reason to refuse when an input has a
  stream of that kind.
- **`audio.py --limit` no longer delays the sound** (#476). `alimiter` ran without latency
  compensation, so the output was the input delayed by the look-ahead (`--limit-attack`, 5 ms by
  default: 240 samples at 48 kHz) and drifted off a stream-copied picture. It now runs with
  `latency=1`; so does `--voice strong`'s limiter, the one other `alimiter` in the skill. The
  limited sound starts on the input's own sample (measured, within 3 samples) and keeps its length.
- **`audio.py` pads and trims to the sample** (#478). The sound was conformed to the source with
  `apad,atrim=0:{seconds:.3f}`, rounded to the millisecond, so a `--replace` or `--music` result,
  or a track beside a stream-copied picture, could be up to 24 samples (48 kHz) longer or shorter
  than the source. It is now `apad=whole_len=N,atrim=end_sample=N`, N counted at the track's own
  rate (pinned with `aformat`), as `join.py` has done since #455.
- **A `.webm` output of an H.264/AAC encode is refused before anything runs** (#488).
  `crop.py -o out.webm` failed in the muxer after the encode had started ("Nothing was written into
  output file", `kind: ffmpeg`) while its dry run said completed. The cause is shared: every
  re-encoding tool writes H.264 (or HEVC) and AAC, which WebM cannot hold, and the sweep of every
  tool in `tests/sweep.py` with a `.webm` output failed the same way (24 of 25; `look` writes a
  PNG). The one check every ffmpeg command passes now refuses it, real run and dry run alike, as
  `kind: input` with reason `output_container_codecs` and the encoders in `details`; name a
  `.mp4`/`.mov`/`.mkv` output instead. VP9/Opus lines (`--alpha-codec vp9`, `export.py --preset
  vp9-alpha`) and stream copies are unchanged.
- feat(audio): --tempo, --length-samples, --sample-rate, --channel; fixes for colour tags, limiter delay, sample-exact length and .webm outputs (#492)

Closes: #454, #476, #478, #486, #487, #488

## 3.6.7

_Automated release: version and notes generated from pull requests merged since 3.6.6._

### Changed

- **Tests no longer depend on the order they run in** (#467: A227, A228, A229, and the `gappy.mp4`
  item). `emoji_src.mp4` was built by three classes with different content, so `EmojiTests`
  usually ran without its sound; `export_reels.mp4` was a `--fit crop` fixture in `test_analysis`
  and a `--fit pad` output of `test_delivery`; `gappy.mp4` had two layouts; and
  `test_sequence_no_match_refused` used a directory another test creates, so it tested the
  missing-directory refusal instead. Each now has its own file, and the sequence test makes its
  directory and asserts the "no files match" refusal.
- **Three test defects** (#467: A230, A231, A232). `ContractTests` and `SilentPathTests` remove
  the temp folders they make; `_ass_advance` escapes the path it puts into `ass=` (a colon in it
  made the emoji-placeholder test skip); `test_json_determinism` compared a document with itself
  and now compares the emitted key order with the sorted one at every depth. The second A232
  item, a "cached" test that passes without the cache, could not be identified in the tree and is
  not changed.
- **`tests/sweep.py` runs every one-file tool** (#467: A225; #466: A216). Seven were left out
  (`probe`, `check`, `cropdetect`, `scenes`, `sphere`, `verify`, `waveform`): the table has 32 rows
  for 31 tools, a tool that takes no `-o` is run without one, and a `--baseline` run uses its own
  folder. `BY_HAND` names the eleven tools the table cannot run, and a test fails when a script is
  in neither list. CONTRIBUTING's "25 single-input tools" (24, `cut` counted twice) is corrected.
- **CI: a release no longer rebases its bump onto a merge it did not read** (#467: A25). A PR
  merged while the bump was being prepared was put under the release commit by `git pull
  --rebase`: it shipped in the tag without its label or changelog line, and its own run found
  nothing to release. The push is tried once; when `main` has moved, that run drops the bump and
  releases nothing, and the newer merge's queued run releases both.
- **CI: GitHub Pages is rebuilt after a release** (#467: A28). The bump commit carries
  `[skip ci]`, so the site kept the previous version and showed the shipped notes under
  "Unreleased". `release.yml` now dispatches `pages.yml` once the tag exists (the job gains
  `actions: write`); a failed dispatch does not stop the npm publish and turns the job red at its
  end.
- **Installer** (#467: A29, A30, A31, A37). `npx ffmpeg-skill` from a git checkout copies what
  the npm package ships (2.6 MB) instead of all of `docs/` and `references/` (17 MB), and copies
  `LICENSE`. An unknown argument, or `--dir` with no value, is refused with exit 2 before anything
  is installed or removed (`--uninstall --cursr` used to remove the Claude Code install). A failed
  install removes its `ffmpeg-skill.tmp-<pid>/` scratch folder, and `--uninstall` removes ones an
  interrupted install left.
- **Docs corrected against the code** (#466: A203, A204, A205, A206, A207, A208, A213, A214, A215;
  #467: A35, A248, A249). README: `contract_version` is 2.0, not 1.0; a PR does write
  `CHANGELOG.md` notes; three demos use AI-generated footage; the Gemini CLI install is the whole
  repository; the no-Node route copies `docs/contract.md`, not `docs/`. CONTRIBUTING: the MCP
  Registry entry is published by `release.yml`. Roadmap: `look.py --best-frame` never shipped, and
  the document ends at 2.0.0. CHANGELOG: the two `## 1.15.0` headings are one section, so the
  release-notes extraction reads all of it. The notes under `.claude/skills/` no longer say
  there is no release workflow, that an existing output is replaced without a word, that CI has
  no `concurrency`, that there are 22 tools, or that `probe` is an `analysis_only` tool.
- **Evals, demos and examples** (#467: A242, A245, A246, A250, A251, A252, A253, A272, A273).
  Gallery commands are shell-quoted (an unquoted `#` colour made the rest of a pasted line a
  comment). `examples/make_demo.sh` passes `--overwrite`, so a second run works, and says it runs
  13 of the 42 scripts. `evals/write_fixtures.py` builds `source.mp4`, so `kw1`, `ff1` and `--all`
  stage; `evals/grade_runs.py` reads `agent_prompts.json`; `evals/grade_runs_25.py` pairs each
  command with its own output by tool-use id, and grades a run that never started `NOT_RUN`;
  `evals/README.md` counts 99 + 11 prompts and says which paths in them are the maintainer's.

### Fixed

- **In the paths below, a measurement that did not happen is reported as not measured instead of as a value or a pass**
  (A60, A67, A76, A97, A111, A113, A114, A117, A131, A172, A182, A193, A236, A237, A239, A240,
  A241, A257). `check.py` PASSed the duration of a file that states no length (read as 0.00 s) and
  dropped its `--content` black/frozen/silence rows; those rows are now "could not measure"
  (duration FAILs under a length limit), as are an unread frame rate and file size. Its aspect row
  reads the displayed frame, so a 16:9 anamorphic file (1440x1080 at SAR 4:3) is 16:9, not 4:3,
  and `--platform custom --tp N` without `--lufs` now measures the true peak instead of reporting
  0 failed. `multicam.py --fix-drift` reports `drift_ppm: null` and a `drift_skipped_reason`
  (`too_short` / `low_confidence`, a `drift_correction_skipped` skip) for a camera whose drift it
  did not measure, as `sync.py` does, where it said 0.0. A clip shorter than one 400 ms loudness
  block is not silent: `loudness.py --measure-only` says `too_short` with its true peak and a
  normalisation is refused (`error.reason: audio_too_short`) without telling the caller to replace
  the audio; `export.py` records `loudness_not_measured` with the measured peak instead of
  `output_audio_silent`, and `check.py`'s loudness row WARNs. A loudness step on an output with no
  integrated loudness fails (`not_measured`) where a silent one passed. `loudness.py` reports
  `loudnorm_mode` and, when loudnorm fell back to dynamic mode, its shortfall note says so instead
  of blaming the encoder. `caption.py` reports `size_used: null` when no fit ran (a
  `--transcribe --dry-run`), `fit_scope: file` with a note when `--fit-size-scope cue` met the
  plain SRT burn (which draws one size), and a kept subtitle track's own default disposition in
  `--mode mux` (`probe.py`'s `subtitle_stream_details` carries `default`), clearing it when
  `--default-track` makes a new track the default. `render.py --dry-run` plans a clip's speed on
  its in..out (a stand-in 10 s only when nothing can be read, recorded as
  `speed_length_placeholder`), and a pack row whose check did not run says `not checked`, not
  `pass`. `overlay.py` and `graphics.py` refuse a `--start` at or after the end of the video,
  where they completed `verified: true` with nothing drawn. `pad.py` records the even scale it
  adds (`odd_dimensions_scaled_even`). A stopped run says "nothing was written" only when no file
  it wrote is on disk. `verify.py --dry-run` (accepted and ignored) says `dry_run: false` and a
  note. The contract lists `metadata` (`--auto-chapters`), `cut` (`--snap beats`), `render` and
  `batch` as `analysis_only` under `--dry-run`, which a test now derives from what each tool's dry
  run decodes; `report`'s note no longer claims contact sheets are measured, and `commands` no
  longer claims every ffmpeg command line.
- fix: a measurement that did not happen is reported as not measured (#490)
- chore: tests, CI, installer, evals and docs findings from the audit (#489)

## 3.6.6

_Automated release: version and notes generated from pull requests merged since 3.6.5._

### Fixed

- **A tool writes the picture and the sound it measured, on a file with two of either** (A110,
  A118, A128, A258). Where a command had no `-map`, FFmpeg's default selection chose the largest
  picture and the track with the default disposition or the most channels, while every
  measurement and check was taken from what `probe()` describes: the first picture that is not a
  cover (`V:0`) and the first audio track (`a:0`). `loudness.py` measured track 1 and applied that
  gain to track 0 (a -16 LUFS target came out more than 10 LU short); `export.py` exported a different track
  depending on whether the source had a subtitle stream; `cut.py` and `crop.py` wrote the larger
  picture they never probed (`crop.py`'s rectangle was checked against the other one);
  `stabilize.py` analysed and wrote it too. `audio.py --mono` read the channel count of track 0
  for the `--audio-stream` track, so a stereo track came out stereo and a mono one lost 6 dB.
  `_common.probe.probed_maps()` now maps those streams, and the shared measurements
  (`decode_pcm_mono`, `decode_gray_frames`, `measured_level_dbfs`, `detect_silences`,
  `detect_scenes`, `analyze_levels`) read them, as do `check.py`'s loudness row, `cropdetect.py`,
  `look.py`, `scenes.py --sheet`, `silence.py`'s cut levels and `sync.py`'s output. A file with
  one picture and one sound builds the same `cut.py` stream copy as before; with several, the copy
  maps the first subtitle stream where the container holds it as it is and reports it dropped
  (`dropped_non_av_streams`) where it does not.
- fix: map the picture and sound probe() describes on every tool (#484)

## 3.6.5

_Automated release: version and notes generated from pull requests merged since 3.6.4._

### Fixed

- **Caller text and JSON files are read one way, and odd input is read as ffmpeg reads it or
  refused as `kind: input`** (#457, #465: A262, A269, A73, A19, A268, A16, A15, A270, A66, A12,
  A20, A14, A13, A18, A17). Text files go through one reader that drops a UTF-8 BOM and ends every
  line at `\n` (`\r\r\n` is one line end): `metadata.py --chapters`, `silence.py
  --filler-words` and `--words` and `join.py --list` no longer keep the BOM in their first entry
  (join's `--list` is also refused as input, not a traceback, when it is not UTF-8). SRT cues are
  grouped by timing line: an SRT with no blank lines between cues, `\r\r\n` line ends, position
  fields (`X1:.. Y1:..`) or a second `-->` reads as ffmpeg's SRT demuxer reads it, and a cue line of
  only spaces no longer splits the SRT `write_srt()` writes. `caption.py --text` splits a line at
  `\n` only (not U+2028 or U+0085), and reads `3 to 5 apples` as text: with `to` both sides must be
  clock times (`0:03 to 0:05`); `0-1 Hello` still reads bare seconds. JSON files a caller names
  (render projects and plans, batch recipes and their project, brand files, `--words`, `cut.py
  --snap-source`) nested too
  deep, or of the wrong type where the run reads them (`clips[].speed`, `audio.stems`,
  `export.preset`; a plan's `inputs`, `unbound_inputs`, `verify`, `commands`, `cwd`; a recipe's `glob`, `project`,
  `output_dir`, `suffix`, `ext`, `clip_key`, an absolute glob or a step that is not a list; a brand
  that is not an object or whose `caption`/`styles.caption` is not one), are refused as
  `kind: input`; a plan gets the new `error.reason` `plan_field_invalid`. In a whisper word-timing
  JSON, a segment of the wrong shape (a string or a list) contributes no word timings, as the
  reader's docstring says, while valid words elsewhere in the file are still read;
  `silence.py --words` refuses a file only when no valid word is left. `caption.py --ass`
  with `--offset` refuses a file that is not UTF-8 on the real run as the dry run does.
- fix: one reader for caller text and JSON files; SRT cues keyed on timing lines (#483)
- test(join): cut, crop and join of three H.264 + AAC parts keeps every frame (#482)
- test(join): short H.264 + AAC MP4 clips keep their frames (#481)

## 3.6.4

_Automated release: version and notes generated from pull requests merged since 3.6.3._

### Fixed

- **A file put at the output path during a run is no longer replaced where the tool replaces it
  after a check** (#470). Whether an existing
  target may be replaced was decided at the output check, before the encode, and the replace
  after it did not look again: a file another process saved there meanwhile (over a file
  `batch.py --watch` had delivered, or at a path that was empty) was replaced. `run()`,
  `place_output()` and the files export.py and silence.py replace themselves (the fill beside a
  key, `--normalize`, `--timemap`) now compare the target's identity under the output lock right
  before the replace and refuse a changed or new file (`kind: input`, `reason: output_exists`),
  removing the new output's temp. A fill and its key are both checked before either is replaced,
  and the fill is put back if the key's replace then fails; a symlink created at an absent
  target, or a directory link switched on the way to it, counts as a different file.
  `--overwrite` still replaces whatever is at the path. Not covered: a process that ignores the
  lock file and writes the target in the instant between the last comparison and the replace; a
  target that did not exist, created between that comparison and ffmpeg opening it (ffmpeg
  writes it directly); and side files written with a plain open (subtitles, EDL, chapter lists),
  which are not compared again.

- **`sequence.py` keeps every frame on its frame grid in a long sequence** (#474). Each image was
  written to the concat list as `duration 0.033333` at 30 fps, 3.3e-7 s short of 1/30, and the
  demuxer adds the durations up: after about 50,000 frames (28 minutes) the running total was half a
  frame behind and a frame could be dropped or repeated; 29.97 and 23.976 drifted the same way.
  Each duration is now the difference of two frame positions at the exact rate, each rounded once
  to the microsecond, so the total stays within half a microsecond of the frame's time. `--fps 29.97`
  and `23.976` are read as 30000/1001 and 24000/1001, as the other tools read them, and the output
  is tagged at that rate. Each image is also read at that rate (`option framerate` per concat
  entry), not the image demuxer's default 25: two images could land on one input timestamp (at
  29.97 frames 3 and 4; at 120 fps a third of them) and the fps filter repeated one and dropped the
  other, with the frame count still right. Test:
  `test_sequence_keeps_every_picture_in_order_at_a_high_rate`.

### Changed

- **A version that was tagged but never reached npm can be finished from CI** (#448). A release
  whose npm publish failed kept its tag, and a re-run skipped the publish because the tag existed;
  the only way out was a hand publish with no provenance. `release.yml` now takes a
  `workflow_dispatch` with a `version`; dispatched on the tag
  (`gh workflow run release.yml --ref vX.Y.Z -f version=X.Y.Z`), its `recover` job checks out the
  tag, refuses a malformed version, a missing tag, a run on another commit and a version npm
  already has, and publishes with `--provenance` under `latest` when the version is above every
  stable version on npm and `backport` otherwise (`.github/scripts/recover_release.py`). It then
  publishes the `plugin` branch when it has no commit for that version and its tip is older (a
  backport leaves a newer branch alone), and the MCP Registry entry when it is missing (never for a
  backport). A tag cut before this job existed (every tag up to v3.6.3) has no `recover` job at its
  commit, so dispatching on it cannot recover that version. Test:
  `test_release_recovery_publishes_only_a_tagged_version_npm_lacks`.
- fix: recheck outputs under the lock, sequence frame grid, release recovery dispatch (#480)

## 3.6.3

_Automated release: version and notes generated from pull requests merged since 3.6.2._

### Fixed

- **`join.py` cuts every clip to whole frames and its sound to whole samples** (#455). Each clip
  was trimmed to its length in milliseconds (`trim=duration=0.167` for 5 frames at 30 fps), and the
  next clip started after it: 60 five-frame clips had one-frame holes from about 8 s. The picture
  is now cut with `trim=end_frame`, the sound with `atrim=end_sample` at the samples those frames
  last (counted from the running total, so the sound stays within a sample of the picture), at the
  first clip's exact rate (30000/1001, where the fps filter used to run at 29.97). The result
  reports `frame_rate`, `clip_frames` and `transition_frames`.
- **A `join.py` transition starts on its frame** (#468). The xfade offset was written to the
  millisecond, and xfade starts on the first frame at or after it: 2.566667 s written 2.567
  started the fade a frame late (138 frames where 137 were due). Offsets are now frames of the
  output rate, written rounded down to the microsecond, the transition is a whole number of frames
  (at least one: `--duration 0` with a transition built `acrossfade=ns=0`, which FFmpeg refuses)
  and each acrossfade overlaps the samples of those frames, taken from the output's rounded frame
  positions so the sound never runs a sample longer per transition.
- **`join.py` reads a short clip without a last-frame duration at its own rate** (#475). FFmpeg 7.1
  read a 5-frame MOV that stores no duration for its last frame as 0.1333 s at 37.5 fps; join.py
  ran the whole join at that rate and held every clip to its 0.1667 s sound, 7 frames each (60
  clips: 418 frames for 300). The clip's declared `r_frame_rate` is used when the average is short
  by exactly the last frame, and its picture counts every frame it holds.
- **A slow `latest` on npm no longer stops the MCP Registry publish.** The release job waited five
  minutes for npm's `latest` to read the new version and then failed, which skipped every later
  step: 3.6.2 was on npm but not on the MCP Registry until the job was re-run. It now waits for
  npm to have the version (that is what the registry steps need), runs the registry steps, and
  only then fails the job if `latest` is still behind after ten minutes.
- fix(join): whole-frame clip lengths and frame-exact xfade offsets; release waits for the npm version, not for latest (#473)

## 3.6.2

_Automated release: version and notes generated from pull requests merged since 3.6.1._

### Security

- **Every GitHub Action is pinned to a commit.** A tag can be moved; the release job's
  third-party step ran on one after the release token was in the checkout. Each `uses:` now names
  the commit of the tag it replaced (Dependabot keeps them current), and a contract test refuses
  a tag reference.
- **Write scopes are granted per job.** No workflow grants a write scope at the top level any
  more; CodeQL, Pages, Dependabot auto-merge and the release each grant theirs to the one job
  that needs it, and checkouts that never push no longer keep the token.
- **The landing page loads its icon stylesheet with Subresource Integrity.** The unpkg script that
  added six stylesheets at run time is replaced by the one stylesheet the page uses, pinned by
  hash.
- **The input parsers are fuzzed.** `fuzz/` holds atheris targets for the time grammar, the SRT
  reader and the hardened timeline XML reader; ClusterFuzzLite fuzzes them on each pull request
  that changes `scripts/**.py`, `fuzz/` or the fuzzing setup, and for half an hour each week, and the contract suite runs every target on
  its seed inputs so a target that stops importing fails CI.
- `SECURITY.md` links the private advisory form by its full address, which also resolves outside
  GitHub's file view.
- **MCP annotations now match what a call can write.** `probe`, `check` and `cropdetect` were
  annotated `readOnlyHint: true`, yet `plan` + `overwrite` let them replace any existing file, and
  every tool said `destructiveHint: false`. Over MCP the server now runs the three read-only tools
  with `FFMPEG_SKILL_READ_ONLY=1`, which refuses `--plan` structured or in any raw `argv`
  spelling, and their schemas say so (`kind: input`, `error.reason: read_only_plan_refused`). Every tool
  that writes is now `destructiveHint: true`. The CLI is unchanged.
- **A structured value is never read as an option.** MCP arguments and render.py's stage commands
  pass a value that starts with `-` as one `--flag=value` token, so overlay text `-50%` or a title
  `--help` works instead of failing with "expected one argument". Positionals that start with `-`
  follow `--`, so an input named `--plan=x` can no longer set `--plan`.

### Fixed

- **`batch.py` project recipes read the project's side files beside the project.** Each item's
  copy of the project was written into its work directory with its relative paths unchanged, and
  `render.py` reads those against the project file's directory, so a project naming
  `"music": "bed.wav"`, a brand, captions or a chapters file failed every item after its earlier
  stages had encoded (the dry run said it would complete). The copy now carries them absolute.
  The same list of path keys is what `render.py` applies to its own project, so
  `audiogram.image` and `overlays[].font_file` are read against the project file too, not the
  working directory, and `multicam.py --write-project` writes its clip paths absolute, so the
  project renders from wherever it is written.
- **`batch.py --watch` no longer processes a source that is still being written.** A file copied
  into the watched folder was processed as the fraction already there and reported `ok` (and
  `verified` for MKV and TS); once the copy finished, every later pass refused that output with
  `output_exists`, so the truncated file stayed. A source is processed once its size and mtime
  are unchanged across one poll (first seen: last modified at least one interval ago); until then
  its row is `skipped: "settling"`. A file an earlier pass of the same watch delivered (the
  output and any side file a step wrote, such as an `.srt`), and nobody changed since, is
  replaced when its source changes. Each file is checked on its own, by the output check of the
  step that writes it (batch passes no `--overwrite`) or under the output lock when batch moves
  the output into place, so an edited sidecar (also one edited while the same item was still
  encoding: each file is recorded as it was when written), or an output another process put there
  meanwhile, is still refused without `--overwrite`.
- **Text symbols are no longer taken for emoji.** `♪ ✓ ★` (not emoji in Unicode's emoji-data)
  and `♥ ✔ ☺` (emoji only when VS16 follows) were counted as emoji because the whole Misc
  Symbols, Dingbats and Misc Symbols and Arrows blocks were. A `mode: none` run (auto on macOS, or
  on Linux with no colour emoji face) then cut SDH music notes and check marks out of the burned
  captions and said no face could draw them. In those blocks only Emoji_Presentation characters
  start an emoji on their own now, and a text-default one does with VS16 or a skin tone; the
  playing cards and mahjong tiles other than 🀄 🃏 are text too. The same rule reaches
  `graphics.py` and `overlay.py`, where such a title no longer switched to libass or reported
  `emoji: mono`.
- **A wrap pass that moves a break keeps the space that stood there.** The orphan, weak-line and
  rebalance passes guessed whether a space stood at a break from the script on each side, so a
  moved break in Korean, in Japanese or Chinese written with spaces, next to an emoji, or between
  Latin and CJK ran two words together (`늦지마세요`, `したよろしく`) while the result said
  `text_unchanged: true`. The greedy fill now records each break's space and every pass carries
  it. Korean is wrapped as the spaced script it is: at the spaces between words, never inside one
  unless the word alone is wider than the line (`broken_inside_word`). Shared by `caption.py`,
  `graphics.py` and `overlay.py --text`.
- **`caption.py` styles SRT markup on the routes where it writes its own ASS.** `--animate`,
  `--karaoke`, an emoji-forced ASS and the tiktok/reels/shorts templates drew `<i>`, `<b>`,
  `<font color>` and `{\an8}` as text, and counted them as width in the wrap and the size fit.
  They become the overrides ffmpeg's own SRT route gives them (`<u>` and `<s>` too); the wrap,
  the fit, the emoji placement and the blank-cue count measure the words only, and a cue split
  across `--max-lines` keeps its italics and position on every part. Any other tag or `{...}`
  block stays escaped text, as before; under `--karaoke` a `<font color>` is dropped for the
  highlight's colours, and `--karaoke-style word` no longer resets the cue's style (`{\r}`) after
  the active word. A tag pair around whitespace alone (`A<font color=red> </font>B`)
  stays around it through the wrap, rather than styling the next word, and a `{\an8}` that a
  `--max-lines` split puts in a later part places the earlier parts too.
- **`speedramp.py`: a sped-up segment no longer leaves the rest of the picture late.** `setpts`
  kept each sped-up frame's unscaled duration, and the concat started the next segment after it:
  a 2x segment followed by a 1x one showed every later frame two frames (67 ms) after its sound
  and wrote 92 frames for 90. Each segment's frames now get the source rate's durations back
  (`fps` after `setpts`, as `reverse` and `freeze` do); `0-4:2` writes 60 frames, `0-4:0.5` 240.
- **`sync.py --trim-second` no longer stream-copies a video source file.** The copy started at
  the keyframe before the trim point and showed the frames from it, so the "synced" file started
  early by up to a GOP (with a 5 s GOP nothing was trimmed at all) and still reported `verified:
  true`; even a keyframe on the trim point moved the picture by its B-frame delay. A video source
  is now re-encoded from the frame at the trim point and re-measures at 0; a sound-only source is
  still copied.
- **`cut.py`: an upper-case `.MOV`/`.MP4` output is an MPEG-4 output.** The join's container
  checks compared the suffix case-sensitively, so a `--segments` re-cut of more than 32 ranges
  (and every `silence.py` render keeping that many) into `IMG_0001_tight.MOV` wrote HEVC tagged
  `hev1`, which Apple players refuse, with the index at the end, and a copy join into `.MP4` lost
  `+faststart`. A `.TS` part list is also recognised as MPEG-TS for the copy join's check.
- **The start timecode moves with the start of the picture.** `cut.py` (copy and re-encode, one
  range), `fit.py --method trim` and `sync.py --trim-second` wrote the source's start timecode
  unchanged on a file that starts later (a cut from 1 s stamped 01:00:00:00 on frame 30), and so
  did a `render.py` clip with an `in`, disagreeing with the render's own `--export-timeline`. They
  now write the label of the frame the output starts on (drop-frame where the source is; a padded
  head counts back). A join of several ranges writes no start timecode, and a stream copy out of
  MXF writes none, both listed under `source_carry.dropped`. `source_carry` compares the
  timecode's value, not only its presence. The label is counted at the rate the output is
  delivered at (`fit.py --fps 50` on a 25 fps source starting 01:00:00:12 writes 01:00:00:24, and
  a `render.py` clip reaching `frame.fps` the same), a cut that starts before a picture which
  starts after the file's origin is stamped with that picture's first frame, and `sync.py
  --trim-second` and `fit.py --method trim` seek a second early and drop the margin on the output
  side, as `cut.py` does, so a B-frame HEVC camera does not lose the frames before a keyframe.
  The source label and the offset to the first frame are rounded once, at the delivered rate,
  and a delivered rate below 1 fps (where no frame count names a frame) writes no label instead
  of failing.
- **`audio.py --downmix` no longer clips, and uses the weights the docs name.** pan's `=` summed
  2.7× per side (3.2× on 7.1) and mixed the LFE in at 0.5, so a 5.1 with every channel at
  -6 dBFS came out hard-clipped (flat factor 20+) while the run said verified, and the weights
  were not the ITU ones `references/scripts.md` claimed. The fold-down is now ITU-R BS.775
  (centre and surrounds at -3 dB, LFE dropped), scaled with pan's `<` so each side's gains sum to
  1: in-phase channels cannot clip, and a front channel alone is 7.7 dB lower (9.9 dB on 7.1).
- **`color.py --to-sdr` takes the source peak to SDR white; `look.py`'s HDR frames match it.**
  The linearising zscale used `npl=--peak`, while `tonemap` reads linear 1.0 as 100 nits, so no
  HDR pixel reached white: PQ at 1000 nits and HLG at 100 % came out at Y 151 of 235, HLG reference
  white at 91, and raising `--peak` to a brighter master's darkened the picture further. It now
  linearises at `npl=100` and passes `peak=--peak/100` (HLG: always 1000 nits, the peak zimg
  decodes it to), so a PQ pixel at `--peak` nits and HLG at 100 % land on Y 235. `look.py` used
  the same `npl=1000` chain for HDR sheets and tone-mapped a BT.2020 SDR source too; it now uses
  `--to-sdr`'s chains at their defaults. `look.py --compare` converts each picture by its own
  tags: the first input's tone map ran on both, so an SDR clip beside a PQ one was read as PQ
  (and an HDR clip given second was shown untone-mapped).
- **`overlay.py --video --opacity` below 1 no longer shifts the colours of the whole frame.** The
  alpha was scaled with `colorchannelmixer`, which takes RGB only, so FFmpeg composited the main
  picture in RGB and it came back BT.601 under its BT.709 tag (the defect 2.10.2 removed from
  `--image`). The alpha is now scaled in YUV (`lut`). This covers `render.py` video layers with an
  `opacity` too. An untagged PiP over a BT.709-tagged main (or the other way round) is labelled BT.709 too:
  FFmpeg 8.0's overlay converted the tagged picture to the untagged one's "unknown" (BT.601)
  matrix, so the main picture shifted away from the PiP at any opacity.
- **Overlays onto a 10-bit HDR or ProRes source keep its 10 bits.** overlay's default format is
  8-bit, `format=auto` picks 8-bit beside an 8-bit layer and `drawbox` is 8-bit only on 6.1, so
  `broll.py`, `redact.py` (blur, pixelate), `graphics.py` (bars, boxes, emoji), `caption.py`'s
  emoji and `overlay.py --video` took the whole picture to 8 bits before the Main10 encoder, and
  `overlay.py --image` took it through 8-bit RGB, shifting its colours (Y/Cb/Cr 402/602/422 came
  out 399/608/418). These overlays now run at 10 bits in the source's chroma subsampling
  (`overlay_format()`), graphics.py draws its boxes as layers there, and a 10-bit PiP stays
  10-bit.
- **The sentence flags from 3.6.0 are named wherever transcription is.** `silence.py
  --transcribe` with `--sentence-min-silence` or `--sentence-margin-tail` runs the speech engine
  (under `--dry-run` too, and it may download a model on first use), but the contract's
  capabilities, refusal reasons and model-download statement, `PRIVACY.md`, the plugin README and
  `README.md` named only `--filler --transcribe`. README's `silence.py` row and SKILL.md's routing
  table now carry the 3.5.0 and 3.6.0 flags.
- **`silence.py`'s sentence lookup is a binary search.** Placing the word before each silence
  scanned the whole transcript once per silence: about 1.2 s for an hour of speech and 11 s for
  three hours. It is now proportional to the number of silences times the log of the words.
- fix: the audit's high findings (captions, timing, audio, colour, batch), MCP argument safety, and Scorecard hardening (#469)

## 3.6.1

_Automated release: version and notes generated from pull requests merged since 3.6.0._

### Security

- **A DASH manifest or an IMF composition playlist given as media is refused, whatever it is
  called.** The playlist guard knew HLS and ffconcat by name and first bytes only, so a DASH
  manifest saved as `clip.mp4` (with a `dash:profile` or the 3GPP `PSS:profile:DASH1`) made every
  tool follow its `BaseURL`: to another local file, which
  the output then contained (reported completed and verified), or over HTTP, which FFmpeg 6.1's
  `-protocol_whitelist file` did not stop. Both are now told the way ffmpeg's own probes tell
  them, by content, and refused as `media_path_is_playlist`.
- **`subfile,<options>:<url>` is refused as a URL.** ffmpeg opens it through the subfile protocol;
  the URL guard stopped reading the scheme at the comma and let it through, so the guards
  described the named file while ffmpeg read another.
- **A path with a line break is refused where it would go into a concat list** (`loop.py`,
  `join.py --copy`, `sequence.py`, multi-part cuts): `media_path_has_line_break`. Each line of a
  concat list is a directive, so such a name added entries and pulled a file named nowhere on the
  command line into the output.
- **The hidden temp files in the output directory are created exclusively.** The staging temp of
  an `--overwrite` run, `place_output()`'s temp, `export.py`'s key/fill temp and `batch.py`'s
  cross-filesystem delivery temp had fixed names and were opened through
  whatever was already there, a planted symlink included: the encode was written into the link's
  target and the output left as a symlink to it. A copy the tool makes itself is written
  through the descriptor that created the temp, never by reopening its name, and a directory that
  refuses the exclusive create fails the run (`output_dir_not_writable`) instead of handing ffmpeg
  a name nobody reserved. A lock's default audit log is opened without following a symlink.
- **`render.py` refuses an output that is any file the project names.** The guard compared the
  output with the clips and overlay videos only, so with `--overwrite` a project whose output was
  its own music bed, brand file (or the brand's logo or font), overlay image or font, caption
  file, beat source, or the project file itself replaced it. A `--stop-after` preview, which
  never writes the output, is not refused. `audiogram.image` and an overlay's `font_file` are now passed
  to their stages resolved against the project file, as every other project path is, instead of
  against the caller's working directory.

### Fixed

- **A colour given to `caption.py`, `graphics.py` or a brand must be six hex digits.** The check
  was on the length only: a six-letter name such as `yellow` or `orange` drew black text and was
  reported verified, and a quote or comma reached the filter graph and failed as `kind: ffmpeg`.
  It is now a `kind: input` refusal.
- fix(security): refuse DASH/IMF manifests and subfile URLs, refuse line breaks in concat paths, never write temps through a planted link (#456)

## 3.6.0

_Automated release: version and notes generated from pull requests merged since 3.5.0._

### Added

- **`silence.py --sentence-min-silence` and `--sentence-margin-tail`.** With word timings
  (`--words` or `--transcribe`), a silence that follows a sentence end gets its own floor and its
  own tail, and every other silence keeps `--min-silence` and `--margin-tail`: pauses inside a
  sentence can be tightened from 0.2 s while a sentence end is cut only from 0.3 s and keeps more
  room. A sentence end is the transcript's own punctuation on the word before the silence, never
  a guess from the sound; the result lists `silence_positions` and `sentence`, and with a
  transcript that has no such punctuation every silence uses `--min-silence` and `--margin-tail`
  and the run warns `sentence_ends_not_found`. With `--filler` the flags turn silence removal on
  as well. Refused with
  `--speech-aware` and without a transcript. Second part of #449.
- feat(silence): --sentence-min-silence and --sentence-margin-tail for the pause after a sentence end (#452)

## 3.5.0

_Automated release: version and notes generated from pull requests merged since 3.4.3._

### Added

- **`silence.py --margin-lead` and `--margin-tail`.** `--margin` kept the same amount of each
  silence on both sides. The two flags name the sides: `--margin-tail` is kept after speech ends,
  `--margin-lead` before it starts again, and each defaults to `--margin`. A last syllable that
  trails off into breath can keep 0.4 s while the next word keeps 0.1 s. The result's `margins`
  gives the two values the run used, and a `render.py` project takes `silence.margin_lead` and
  `silence.margin_tail`. First part of #449.

### Docs

- README: the MCP Registry is in the table of install routes. The entry
  (`io.github.kajisho5/ffmpeg-skill`) went live at 3.4.3, published by the release workflow.

### Changed

- **The release workflow publishes the MCP Registry entry.** `server.json`
  (`io.github.kajisho5/ffmpeg-skill`) was kept on the package version by every release but never
  sent: publishing meant running `mcp-publisher` by hand after a GitHub login. `release.yml` now
  does it after the npm publish, authenticated by GitHub's OIDC token for this repository (no
  stored secret), with `mcp-publisher` pinned to a release and its Sigstore bundle verified
  before it runs. The steps ask npm and the registry first and publish when npm has the version
  and the registry does not, so a re-run finishes a failed publish (for the version on `main` when
  it runs) and the next run can list the current version, released before
  this change, if its checks and the publish succeed. A failure never blocks or undoes a release, and a
  tagged version that npm does not have now turns the job red instead of passing unnoticed.
- feat(silence): --margin-lead and --margin-tail keep different amounts on each side of a silence (#451)
- test: read the icon word list from the publish script and bound the PNG chunk walk (#447)
- docs: the MCP Registry entry is live (#446)
- ci: the release workflow publishes the MCP Registry entry (#445)

## 3.4.3

_Automated release: version and notes generated from pull requests merged since 3.4.2._

### Fixed

- **The plugin's listing has a name, links and a privacy page.** The Claude plugin directory
  showed the plugin as "Ffmpeg Skill" (auto-filled from the name) with four of six links unset.
  `.claude-plugin/plugin.json` now sets `displayName` ("FFmpeg Skill"), `documentationUrl`,
  `supportUrl` and `privacyPolicyUrl`; the last points at a new `PRIVACY.md` that says what the
  tools do with data (nothing is collected or uploaded; transcription engines may download a
  model). No terms-of-service link: the project has none beyond its MIT licence. The plugin
  branch's `package.json` also drops `scripts`.
- fix: plugin listing name, links and a privacy page (#444)

## 3.4.2

_Automated release: version and notes generated from pull requests merged since 3.4.1._

### Fixed

- **The plugin's icon is picture data only.** The Claude plugin directory read the 3.4.1 icon as
  "contains a download-and-run command": `assets/icon.png` carries a 23 KB C2PA provenance chunk
  whose text, beside the compressed pixels, matched the check. The copy on the `plugin` branch now
  keeps only the PNG's picture chunks (the file in `assets/` is unchanged), and the branch's
  `package.json` drops `mcpName`, a field the directory lists as outside its allowed set.
- fix: the plugin's icon is picture data only (#443)

## 3.4.1

_Automated release: version and notes generated from pull requests merged since 3.4.0._

### Fixed

- **The plugin tree carries its listing icon and no longer carries the `npx` installer.** The
  Claude plugin directory's validation of the 3.4.0 `plugin` branch reported no icon (it reads
  `.claude-plugin/icon.png`, once, at the first submission) and flagged `bin/install.js` three
  times: a download-and-run pattern, a `bin/` folder, and a file type outside the allowed set.
  The installer is what `npx ffmpeg-skill` runs; a plugin host does the installing and nothing in
  the skill calls it. The branch now ships `assets/icon.png` as `.claude-plugin/icon.png`, leaves
  `bin/` out, and its `package.json` no longer names a `bin`. The npm package is unchanged.
  The same validation held six findings as "uses a credential from the user's machine". None
  reads a credential: each is a file that names a URL and also holds a word the check reads as a
  credential source (`pass --overwrite`, a `$FFMPEG_SKILL_HW` reference, an environment lookup).
  Two came from the repository README, so the plugin tree now carries a short README of its own,
  and `references/workflow.md` says "add `--overwrite`". The three that remain
  (`docs/contract.md`, `scripts/_contract.py`, `scripts/_common/runner.py`: an ffmpeg.org link
  beside a configuration variable) are left for the directory's reviewer.

### Changed

- **A plugin install copies 2.7 MB, not the repository.** The marketplace entry now names the
  `ffmpeg-skill/` directory of the `plugin` branch (a `git-subdir` source) instead of the
  repository root. Installed from the real branch at 3.4.0 by Claude Code 2.1.322 and Codex 0.167:
  2.7 MB each, no `.git`. The README's `marketplace add` commands gain `--sparse .claude-plugin`,
  which takes the marketplace checkout from 50 MB to 1.1 MB (Claude Code) and from 66 MB to 2.2 MB
  (Codex). Gemini CLI still clones the repository.
  The plugin route now needs Claude Code 2.1.69 or later (2.1.288 with git older than 2.39);
  `npx ffmpeg-skill` is unchanged.
- fix: plugin tree ships its icon and no installer; marketplace entry names the plugin branch (#441)

## 3.4.0

_Automated release: version and notes generated from pull requests merged since 3.3.0._

### Added

- **`check.py --compare REF --expect-changed SPAN[@X,Y,W,H]|none`: say where the picture may
  differ, and fail on a change anywhere else** (#439). After a small re-render ("fix the caption at
  0:12 to 0:18") nothing could tell, short of watching the file again, that the rest did not move:
  the `similarity` row grades one mean over the whole picture, and a 200x60 box on a 1080p frame
  leaves it above 0.99. A `change_scope` row now measures both files tile by tile (32x18, 8-bit RGB
  difference) and grades it against the declaration: a change outside the declared spans is a
  FAIL with its time, frame count and place; a declared span that did not change is a WARN; and
  two files that cannot be compared (another size, another frame count, a failed pass) are a FAIL,
  not a pass. `--change-floor` sets the per-tile floor (default 24 of 255, chosen from phone and
  screen-recording footage). Picture only, same-length edits only; `references/scripts.md` lists
  the limits.

### Fixed

- **No numeric flag of any tool takes `nan` or `inf` any more.** argparse's `float` reads both
  (and `1e999`), and every `type=float` flag of every tool passed them on: 232 of 232 runs across
  25 tools. Some ended as a traceback (`--fps nan`, `--timeout inf`, `graphics.py --scale`), some
  as ffmpeg's "Invalid argument" under `kind: ffmpeg` (`loudness.py -I nan`, `silence.py
  --threshold`), most were carried silently. One registration in the shared flag set now refuses
  them at parse time for all 42 tools (a failure document with `--json`, a usage error without),
  and the shared time parser refuses a non-finite time
  (`cut.py --start nan`, `--duration inf`, `pad.py --end nan`, an `@nan` rate) as `kind: input`.

### Changed

- **The `plugin` branch holds the plugin under `ffmpeg-skill/`**, not at its root. Installed from
  the 3.3.0 branch by `ref`, Claude Code cached 2.6 MB but Codex kept the whole clone (39 MB). As a
  `git-subdir` source both copy the directory alone (2.6 MB). The marketplace entry still points at
  the repository root until a release has published the new layout.
- check.py --expect-changed; refuse nan/inf for every numeric flag; plugin branch as a subdirectory (#440)

## 3.3.0

_Automated release: version and notes generated from pull requests merged since 3.2.3._

### Added

- **`source_carry`: every result says what the output lost from its source.** A tool that writes a
  media file compares what its first input carried besides the picture and the sound (subtitle
  tracks, chapters, a cover picture, surround channels, `creation_time`, the audio language tag, the
  start timecode) with the written file and reports `source_carry: {kept, dropped}`. A lost subtitle
  track, chapter list, cover picture or surround layout is also a `source_items_dropped` warning,
  unless the tool already says it through `dropped_non_av_streams`. Until now such a run was
  `verified: true` with no note (#401). The key appears only when the source had one of the items,
  never changes `verified`, and no tool writes a different file.

- **`npx ffmpeg-skill mcp`** starts the stdio MCP server (`python3 mcp/server.py`), the command
  the MCP Registry manifest (`server.json`, kept on the package version by the release bump)
  publishes. An OpenSSF Scorecard workflow runs weekly and on pushes to `main` (#369).

- **`tests/sweep.py`** runs one input through the 25 single-input tools and prints what each said
  (`--baseline PLAIN` keeps only the rows that differ from a plain clip's). With the
  `sibling-sweep` skill, the AGENTS.md rule and the PR template's "Siblings" section, a reported
  defect is now checked across the tools before it is fixed. Its first run, on the class behind
  #437, found #438.

- **Codex and Gemini CLI plugin installs find the skill.** `codex plugin marketplace add
  kajisho5/ffmpeg-skill` already installed the plugin, but Codex listed no skill for it: Codex
  0.167 and Gemini CLI 0.68 discover a plugin's skill only at `skills/<name>/SKILL.md`. The
  repository now carries `skills/ffmpeg-skill/SKILL.md`, generated from the root `SKILL.md`, a
  `gemini-extension.json` and a `.cursor-plugin/plugin.json`; the release bump moves their
  versions. Claude Code still counts one skill (#406).

- **A `plugin` branch with only what a plugin install needs.** Each release commits the npm
  tarball's contents plus the plugin manifest and the `skills/` copy (2.6 MB, 88 files) to the
  `plugin` branch. Pointed at the repository root, a Claude Code or Codex plugin install copies all
  28 MB of it, tests and evals included. The marketplace entry moves to the branch once the first
  release has published it.

### Fixed

- **`caption.py --srt --position` put the text in the wrong place** for every value but the bottom
  row (#436): `top` landed mid-left, `center` top-left, `top-left` top-right. The SRT burn hands its
  style to libass's `force_style`, which reads `Alignment` in the legacy SSA numbering, and it was
  given the v4+ numpad value. It now gets the legacy one (`top` 6, `center` 10, `top-left` 5,
  `top-right` 7); `--text` and `--transcribe`, which burn a generated ASS file, were right already.
- **An odd-sized 4:2:0 JPEG (a phone screenshot) failed with "Invalid odd size"** in `insert.py`
  and in every tool that converts a BT.601 source to BT.709 (#437): the `colorspace` filter, first
  in the graph, refuses an odd width or height. The frame is now padded to even for the conversion and cropped
  back to its own size after it, so no pixel is lost or resampled; an even-sized source runs the
  command it ran before.
- **An odd-sized clip failed in `caption.py` and aborted `stabilize.py`** (#438, found by sweeping
  the class behind #437). The runner's even-size retry put its scale at the head of the `-vf`
  chain, where a later filter could make the frame odd again; it now goes at the end, where the
  encoder reads it. `stabilize.py` scales an odd frame to even before both vid.stab passes
  (vid.stab asserts on one) and records `odd_dimensions_scaled_even`.
- **Release versions: a squash commit whose subject does not end with "(#N)" is resolved to its PR
  by the merge commit's SHA** (a failed lookup stops the release job instead of guessing)**.** 3.2.3 shipped three features as a patch because the subject ended
  "(#433, carries #432 and #434)" and the `feature` label was never read.
- Say what the output lost from its source; fix --srt --position and odd-sized video; plugin branch (#435)

## 3.2.3

_Automated release: version and notes generated from pull requests merged since 3.2.2._

### Added

- **An alpha-preserving path for grading and compositing.** `color.py --correct/--lut --keep-alpha` grades an alpha clip and keeps its alpha (split off before the grade, merged back unchanged, compared with the source's frame by frame); `graphics.py --keep-alpha` and `overlay.py --keep-alpha` draw on the input's alpha and write the element with it; `background.py --transparent` writes a fully transparent canvas to draw one element on. The line is ProRes 4444 by default (`--alpha-codec qtrle|png|vp9`), `--alpha-mode straight|premultiplied` says how the colour is stored, and the source's colour tags are kept as `--codec prores` keeps them. Every such run reads the alpha back as an `alpha` verification step (`alpha_codec`, `alpha_mode` in the result). Without the new flags the tools write what they wrote before.
- **`check.py --levels bt709|ebu-r103`** measures the broadcast signal range: a `legal levels` row
  with the share of luma and of chroma samples outside the standard's legal range, counted exactly
  in every frame (lutyuv mask + signalstats), the worst frame and min/max Y/U/V; FAIL when one frame
  has more than `--levels-tolerance` (1 %) out. The JSON `levels` document repeats it per clip and per
  `--levels-window` seconds (10), with signalstats' BRNG beside it. Limits follow the bit depth
  (bt709: 16-235 / 16-240 at 8 bits; ebu-r103: luma -1 %..103 %, 14-241). Without the flag the rows
  and the document are unchanged.
- **`color.py --legalize bt709|ebu-r103`** (with `--to-sdr`, `--lut` or `--correct`; `--correct`
  alone clamps only) clamps luma and chroma into the same limits as the last filter, after the 8-bit
  4:2:0 conversion, and measures the written file (`legalize`, verification step `legal_levels`,
  `legalize_residual` warning when the encode left samples out of range). It writes the H.264 line, so
  `--keep-alpha` and a `--codec` other than h264 are refused with it; `--drop-alpha` combines.
- **`cut.py --smart`**: a keyframe-aware, frame-exact cut for H.264. Only the frames from each cut
  point to the next keyframe (and from the last keyframe to the end point) are re-encoded, with
  libx264 matched to the source's profile, level, pixel format, reorder depth, size, SAR and colour
  tags. The whole GOPs between are the source's packets, joined through MPEG-TS parts (in-band
  parameter sets) and kept on the source's time base.
  - The result is checked before it is moved into place: the frame count and frame grid, the copied
    packets against the source's, framemd5 of the re-encoded parts and of the first 300 frames
    of each copied part, and the stream parameters (`smart.checks`, `smart_*` steps, `mode: smart`).
  - A source it cannot match, or a failed check, falls back to the full re-encode. The result then
    says why (`smart.reason`, `reason_code`, `reencode_reason` `smart_fallback`).
  - Without `--smart`, every cut is unchanged.
- **`probe.py --keyframes-near T[,T...]`** (`--keyframe-window`, 5 s): the keyframes around each
  time, with the nearest before and after (`keyframes`).

### Changed

- **An output that loses a used alpha is no longer `verified`.** `color.py` (`--correct`, `--lut`, `--to-sdr`), `graphics.py` and `overlay.py` on a source whose alpha is used (ProRes 4444, QuickTime Animation, PNG, VP9 with alpha; a frame below opaque) wrote opaque H.264 and reported `verified: true`. The run still completes and writes the same file, but a failing `alpha` step (`reason: alpha_dropped`), `alpha_dropped: true` and an `alpha_dropped` warning now say the alpha was lost; `--drop-alpha` records that an opaque output is wanted. An opaque source runs and reports as before.
- **`doctor` reads `ffmpeg -decoders`.** The capability names gain `decoder:<name>`, and the alpha tools' optional capabilities (`decoder:libvpx-vp9`, `encoder:qtrle`, `encoder:png`, `encoder:libopus`, ...) are resolved like every other one: `available`, `missing_optional` or `unknown`, never affecting `ok`. `detection` gains a `decoders` entry.

### Fixed

- **`overlay.py --video` with a layer that has alpha covered the picture with an opaque rectangle.** A VP9 layer stored with alpha (`export.py --preset vp9-alpha`) lost it in FFmpeg's own VP9 decoder and is now decoded with libvpx-vp9; an RGB layer (QuickTime Animation, PNG in .mov) lost it in its conversion to BT.709 YUV, which now keeps the alpha plane. Their transparent parts show the picture under them.
- Alpha-preserving path, broadcast legal levels, smart cut (#433, carries #432 and #434)

## 3.2.2

_Automated release: version and notes generated from pull requests merged since 3.2.1._

### Fixed

- **`scenes.py --beats` on a music bed with no picture, and to the ms.** An audio-only input
  (WAV/FLAC/MP3 ...) was refused with "input has no video stream"; it is now measured as one
  scene (`audio_only: true`), and `--sheet` / `--shots`, which need a picture, refuse it. Wrapped
  in a video, a synthetic click track's grid was 40-90 ms off (sound-design-skill's 20 ms check of
  `generate-bgm --bpm` could not pass): the 10 ms envelope is 220 samples at 22050 Hz, 9.977 ms,
  and was timed as 10 ms (0.23 % stretch, 68 ms over 30 s), and the tempo was a whole number of
  envelope steps (90 BPM as 0.67 s, 3.3 ms a beat). `beat_grid.step_s` is now the real step, the
  tempo and phase are refitted to the onsets, and each onset is placed on the decoded samples
  (new `beat_grid.onset_refinement`). On 90/120 BPM click tracks every beat is within 1 ms
  (WAV/FLAC), 9 ms (MP3). `cut.py --snap beats` measures its own grid at the real step too.
  With `--beats` the decode is checked (a failed decode is an ffmpeg failure, not "no steady
  pulse"), and under `--dry-run` an input an earlier plan stage has not written is skipped
  (`measurement_input_pending`) instead of failing the plan in ffmpeg.
  Contract: `scenes` is `audio_only: true`, `video_required: false`; `audio_only`, `beats` and
  `beat_grid` are described in its output schema.
- fix(scenes): --beats on audio-only input, beat grid within 1 ms of a click track (#431)

## 3.2.1

_Automated release: version and notes generated from pull requests merged since 3.2.0._

### Fixed

- **`audio.py --denoise-strength` accepts 20..60, down from 10..60.** The value becomes afftdn's noise floor `nf=-N`, which ffmpeg accepts only in -80..-20, so 10..19.99 passed the check and then failed inside ffmpeg (exit 222). Those values are now refused as `kind: input` before ffmpeg runs; the help text says the value is a starting noise floor that `tn=1` tracks, not an amount removed. The default 25 and every value from 20 to 60 produce the same filter as before.
- Fix audio.py --denoise-strength range to match afftdn nf (20..60) (#379)

## 3.2.0

_Automated release: version and notes generated from pull requests merged since 3.1.8._

### Added

- **`look.py --guides title,action,4:3`** draws broadcast safe-area outlines (93 % action, 90 % title, and the 4:3 centre cut with its own) on the preview PNG, never into a video, alongside `--safe PLATFORM` (#423).
- **`export.py --preset key-fill`** writes a fill and a key (the alpha as a luma matte) from one alpha source in one run, ProRes 422 HQ with the source's start timecode; it checks both hold the same frames, size, rate and length, checks the key's level against the source's alpha, and reports both SHA-256 hashes; the source's subtitle/data streams are not written and are listed in `non_av_streams` (#418).
- **Alpha masters in `export.py`**: `--preset prores4444|prores4444xq|qtrle|vp9-alpha|hap-alpha` keep the source's alpha (a source without one is refused), take `--alpha-mode straight|premultiplied`, and read the alpha back over every written frame against the source's (`alpha` verification step); a VP9 source is decoded with libvpx-vp9, and `--hw` leaves them on the CPU (#417). Image sequences (PNG/EXR) are not included.
- **`loudness.py --versions streaming,ebu-r128,broadcast-jp`** (or `LUFS/TP` pairs) writes one normalised file per target from one master, each measured after; `verified` holds only when every version met its own target (#421).
- **`export.py --preset dnxhr-lb|dnxhr-sq|dnxhr-hq|dnxhr-hqx|dnxhr-444`**: DNxHR editing masters (.mov, PCM audio, source size and rate) beside `prores`. These presets and `prores` now read the written codec, profile and pixel format back as a `codec` verification step (#419). DNxHD at its fixed broadcast sizes and bitrates is not included.
- **`loop.py --crossfade S`** fades the clip's last S seconds into its first S, picture and sound, so every repeat meets the next without a jump; `--times 1` writes one seamless loop file (#422). Every loop now reports its first seam measured (`seam`: picture step against the typical frame-to-frame step, sound level step) and checks its length against the request (`expected_duration`) and its streams.
- Delivery features: alpha masters, key/fill, DNxHR, loudness versions, seamless loops, safe-area guides (#430)

## 3.1.8

_Automated release: version and notes generated from pull requests merged since 3.1.7._

### Fixed

- `render.py` with both an `export` and a `chapters` stage failed with `output_exists` on a fresh
  output path (its dry run said completed), leaving the delivery without chapters: the chapters
  stage replaced a file export.py had written as a child process, which the guard took for someone
  else's. A file a stage of this run wrote now counts as the run's own (#415).
- `metadata.py` (and so render's chapters stage) wrote an MP4 with its index at the end, undoing
  the export's faststart; MP4/MOV/M4A/M4V output is now `+faststart` (#415).
- The re-encoding tools named a `.webm` source's default output `.webm`, which their x264/AAC
  encodes cannot be written into: the dry run said completed and the run failed in the muxer. The
  default is now `<stem>_<suffix>.mp4`; `metadata.py`, a stream copy, keeps `.webm` (#415).
- `waveform.py --title/--srt/--text --dry-run` planned the text at font size 0 without saying the
  numbers were placeholders; a note now says so (#415).
- `batch.py` never removed its `.work` intermediates, so two sources with one stem (`clip.mp4`,
  `clip.mov`) refused each other's, and a later run was refused on the previous run's. Each item now
  works in a directory of its own, removed when it ends (#415).
- `batch.py` marked an item `ok` with an output that was never written when the last step names no
  `{out}` (a recipe ending in `check.py`), and its cache entry then missed on every run. Such a step
  passes its input on and the last written file is delivered. A recipe in which no step writes (a QC
  pass with `check.py` or `probe.py`) reports each row with `written: false` and a note, and its
  cache entries no longer miss as `output_missing` on every run (#415).
- `batch.py`'s final-name collision check missed names that differ only in case, which are one file
  on macOS and Windows (#415).
- After a full disk, a missing encoder or an unreadable input, `export.py`'s subtitle/data fallback,
  `color.py --retag`, `cut.py`'s copy paths and `sync.py`'s copy paths encoded again (up to three
  times) and blamed the subtitles or the copy; they now report the first failure, as
  `run_keeping_subtitles()` does since #389 (#415).
- A timeout or interrupt after the deliverable was written (`export.py --normalize`, `render.py`'s
  chapters and check stages) said "nothing was written" while the file stayed; the message now names
  the kept file and the document carries it as `output`. `export.py --normalize` exited 1 when its
  loudness pass timed out or was interrupted; it now exits 124 / 130 / 143 like render.py (#415).
- ffprobe calls ignored a `--timeout` below 120 s, and a probe that hit its own 120 s ceiling advised
  raising `--timeout`, which could not help. Probes now take `min(120 s, --timeout)` (#415).
- Follow-ups from the #428 review: `export.py --preset copy` keeps a `.webm` source's extension;
  `render.py` exits 124/130/143 when an executed plan's tool or a pack destination is stopped, and
  carries the delivery an export stage kept as `output`; `export.py` says the export is kept when a
  read after the write is stopped; `batch.py` names a delivered intermediate by its own container
  (`.mp4`), delivers under the output lock through a sibling temp across filesystems, refuses an
  existing output in `--dry-run` too, handles stems near the 255-byte name limit, and refuses an
  `output_dir` that is the input folder (which let `suffix: ""` with `--overwrite` replace the sources);
  its cache key covers the files a step names (`check.py --compare REF`, a LUT), so editing or
  removing one reruns the items; `check.py
  --dry-run` on a not-yet-written file no longer crashes; a child killed by a signal exits 128 + the
  signal (#415).
- Dry-run honesty, process handling, faststart and batch/render orchestration (#415) (#428)

## 3.1.7

_Automated release: version and notes generated from pull requests merged since 3.1.6._

### Fixed

- `silence.py --filler` never cut a filler word narrower than about 0.36 s but reported it as
  removed: `--margin` was taken off each side of the filler span too, which turned it inside out
  (`kept_duration` longer than the input). The margin is now kept around silences only; a filler
  cut is the word plus `--filler-pad`. A silence narrower than two margins removes nothing instead
  of overlapping its neighbours (#414).
- Transcripts were early by the sound's start offset in `caption.py --transcribe` and
  `silence.py --filler --transcribe`: the engine's 16 kHz WAV began at the sound's first sample, so
  with a sound 0.276 s after the picture every cue landed 0.276 s early and `--filler` cut the wrong
  276 ms. The WAV (and `--karaoke`'s word-energy decode) is now padded to the file's clock
  (`aresample=async=1:first_pts=0`, as #409 did for `decode_pcm_mono`) (#414).
- `silence.py --filler --transcribe` on silent audio blamed the Whisper build ("produced no
  word-level timings") instead of refusing with `reason: "no_speech"` as contract.md promises;
  a Whisper engine whose transcript holds no text is now `no_speech` (#414).
- `caption.py --transcribe` on a video with no audio stream failed unclassified (`kind: ffmpeg`,
  "Stream map '0:a:0' matches no streams"); it is refused as `kind: input` before any engine
  runs, dry run included, as `silence.py` refuses it (#414).
- `render.py --export-timeline` (#414):
  - ignored the source's start timecode: a camera file tagged `01:00:00;00` was exported with
    source in/out `00:00:01:00`, outside the media for a conform. EDL source timecodes now count
    from it (drop-frame labels where the source's timecode is drop-frame), the FCPXML asset
    `start` and OTIO `available_range` start at it;
  - counted EDL source timecodes at the sequence rate, so a 25 fps clip in a 29.97 sequence got
    frame `:29`; each clip's source timecode is now at its own rate;
  - kept a clip `out` past the end of its media (10 s of a 6 s clip, where the render clamps);
    the clip now ends at the media's end, with a note, and an `in` at or past the end is refused
    as `cut.py` refuses it;
  - dropped a chapter at or past the end silently, while the render's `metadata.py` refuses it;
    such a chapter, or one that does not come after the one before it, is now refused
    (`kind: input`).
- `caption.py --mode mux` copied an input's own subtitle tracks whatever the output container, so
  subrip from `.mkv` into `.mp4` ("Could not find tag for codec subrip") and mov_text into `.mkv`
  failed unclassified. Existing tracks are now converted per container as `export.py` converts
  them (#380's rule, now shared in `_common/runner.py`, with WebVTT for `.webm`), a track no
  container conversion fits (a bitmap one in `.mp4`/`.webm`) is refused as `kind: input`, and so
  is a `.webm` mux of a picture or sound WebM cannot hold (H.264/AAC) (#414).
- `caption.py` handed a caller's SRT that needed no layout change straight to ffmpeg's SRT reader,
  which reads another grammar than the tool: `00:01,000` (no hours) was refused as
  `input_unreadable`, and `00:00:01,5` was burned at 1.005 s where the tool counted 1.5 s. A file
  whose timing lines are not in the grammar both share is burned and muxed as the copy the tool
  writes (`<out>_adjusted.srt`; an extra `--mode mux` track as `<out>_trackN.srt`) (#414).
- On Windows an explicit `--font` was resolved by file-name prefix, so installed families were
  missed and reported as `font_substituted` "not installed here": `Malgun Gothic` resolved to
  `YuGothM.ttc` (no Hangul), `Microsoft YaHei`, `Nirmala UI`, `Leelawadee UI` and `Times New
  Roman` to `arial.ttf`. The family's own file is now looked up first in the table of what Windows
  installs under which name (`WINDOWS_FONTS`, plus the common Latin families) (#414).
- `contract --json` left out output keys the tools emit and contract.md documents
  (`dropped_non_av_streams` on 19 tools; cut's `mode`, `requested_*`, `output_duration`,
  `duration_delta_seconds`, `nearest_keyframes`, `snap`; silence's `cut_points`, `cut_warnings`,
  `removed_seconds_total`, `timemap`, `silence_kinds`, `silence_breakdown`, `hint`; probe's
  `timecode`, `chapters`, `subtitle_stream_details`) and three error reasons the ASR refusals
  emit (`no_speech`, `engine_failed`, `english_only`). They are published, those three refusals
  now also carry `error.reason`/`error.details` (the top-level `reason` stays), and the test that
  lists every refusal reason reads `die(..., reason=...)` calls too (#414).
- Review follow-ups: `caption.py --mode mux` reports each track's language/title as the written file carries them, checks the `--audio-stream` it copies for `.webm`, converts an EIA-608 track (kept as is in `.mov`), and no longer copies an SRT whose cue text holds `-->`; `silence.py` refuses a non-finite or negative `--margin`; a Whisper segment with no `text` is not `no_speech`; a start timecode the source rate cannot have is read as none, and the EDL `M2` speed is at the clip's own rate (#414).
- Subtitles, transcription, timeline export, Windows fonts and contract drift (#414) (#427)

## 3.1.6

_Automated release: version and notes generated from pull requests merged since 3.1.5._

### Fixed

- On FFmpeg 7.0+, `freeze.py --at` lost its hold (`--at 1 --hold 1` on a 2 s clip came out 1.97 s, and
  the sound ran a second past the picture) and `reverse.py` did not hold the last frame of a picture
  shorter than its sound (408 ms off): from 7.0 `setpts` leaves the frame rate unknown and the frame
  durations 0, so a `tpad` clone after it adds nothing. Both now clone before the shift; the graph
  is the same on every version, and both end on an `fps` at the source's rate, which gives back the
  frame durations `setpts` clears (the last frame was written with none: 3.967 s for 4 s) (#409, #411).
- `color.py --lut` shifted every colour even with an identity LUT (2FAE4E came out 249A4B): libavfilter's
  own conversion into `lut3d`'s RGB read the frame's BT.709 tag and the one back used BT.601. Both legs
  are now explicit BT.709 conversions through float RGB, and a `--lut-strength` blend is made in that
  RGB too; an identity LUT returns what `--lut-strength 0` does (#410).
- `join.py`, `multicam.py`, `grid.py`, `broll.py` and `overlay.py --video` mixed a full-range clip in a
  plain pixel format (VP9 and AV1 full range, any 10-bit full range, which decode as `yuv420p` tagged
  `pc`) with limited-range ones without converting the range, so one of them was shown in the other's
  range (C03028 came out C9251B). Every SDR picture these tools mix is now taken to limited range
  first. The limited-range layers `graphics.py` (boxes and bars with a colour), emoji PNGs and
  `overlay.py --image` composite were put on a full-range main the same way (30B050 came out 37A757);
  that main is now taken to limited range under them (#410).
- On FFmpeg before 7.1, a colour drawn on such a full-range picture landed in limited range: a pad's
  black read 101010 and white EBEBEB (`pad.py`, `fit.py`, `overlay.py --text` ...), and a colour with
  chroma on a 10-bit full-range picture came out oversaturated. The picture is now taken to limited
  range before the drawing on those versions; FFmpeg 7.1+ commands are unchanged (#410).
- `look.py` (frames, `--compare`, contact sheet), `scenes.py --sheet` and `export.py --preset gif`
  decoded an untagged source as BT.601 (C03028 came out B31F28), while every encode takes it as
  BT.709. Its frames are now labelled BT.709 (tags only) before the conversion to RGB (#410).
- `color.py --correct` with every option at its default tinted grey (808080 came out 7E7E7B):
  `colortemperature=temperature=6500` was always in the chain and is not an identity. The term is
  left out at 6500 K (#410).
- `grid.py --cols 1 --rows 1` reached ffmpeg and failed there with exit 222 (`xstack` takes two inputs
  or more). It is now refused up front as an input error (#410).
- `silence.py` drifted picture and sound apart at every cut, even on a clean source: each kept range
  was rounded twice, the picture to whole frames and the sound to whole AAC frames, and the errors
  added up (about 150 ms over 21 ranges of a 61 s talk; 5, 40 and 75 ms over three ranges), and
  `--timemap` was off by as much. A sound that starts after its picture was also moved early by its
  whole offset (+280 ms). The kept ranges are now re-cut the way `cut.py --segments --accurate`
  cuts them: both streams on the same frame-grid bounds, shifted by one constant, a late sound padded
  with silence. Each kept bound is moved to the nearest frame time first, and `--timemap` is built from
  those bounds, so its output times are the output's. The old render kept both boundary frames of
  every range, one frame more per range than was kept (#409).
- `sync.py` and `multicam.py` measured a sound track that starts after its file's start from its
  first sample: a track 0.3 s late measured +2.279 s for +2.000 s, `--replace-audio` placed it about
  270 ms late, and `multicam.py` cut the camera's picture that far off and rebased its sound too. The
  audio decode now pads a late sound so its samples are on the file's clock (this also corrects
  `scenes.py`'s audio envelopes and `cut.py`'s beat grid on such files), and both tools place the
  sound on its own file's clock before delaying it (#409).
- `freeze.py`, `speedramp.py`, `join.py` (since #338), `broll.py --audio b|mix` and `reverse.py` moved
  one stream against the other on a source whose sound or picture starts late, or whose sound runs
  past its picture: `freeze` +279 ms (late sound) and -100 ms (late picture), `speedramp` +570 ms at
  0.5x, `join` and `broll` +279 ms, `reverse` +396 ms for a sound 0.6 s past the picture (a
  stream-copied cut went from -17 to +61 ms). Each now cuts both streams on the same frame times and
  shifts them by one constant, as `cut.py`'s re-cut does; `reverse.py` turns both about one end (#409).
- `loop.py` lost a frame and slid the sound on every repeat of a clip whose sound starts late (795 of
  810 frames, 43-51 ms): `-stream_loop` took each repeat's length from the streams' spans without the
  last frame. The repeats now come from the concat demuxer, one entry per repeat, each the file's
  whole length, with the late sound's gap filled with silence (#409).
- Footage that stores non-square pixels (DV, HDV/XDCAM 1440x1080, DVD) came out squashed from
  every tool that scales (fit, export, grid, join, broll, multicam, look, ...), `crop.py` read its
  rectangle in the stored frame, and caption, `overlay.py --text` and graphics drew text the
  player stretched 1.78x. `probe.py` now reports `sample_aspect_ratio`, and every tool that sizes,
  crops, places or draws on the picture first scales it to square pixels at its display aspect
  (its height kept) and says so in `notes`; rectangles, margins and sizes are in that displayed
  frame. A tool that only re-encodes keeps the stored size and its SAR (#411).
- `graphics.py`'s `title`, `lower-third`, `chapter` and `bug` never wrapped, so a long title ran
  off the frame (also through `render.py --template`). They now wrap with the same `wrapped()`
  helper `sticker`, `hook` and `meme` use, and the lower-third bar widens to the widest line.
  `overlay.py --text` wraps a line wider than the frame between the margins and says so in `notes`
  (#411).
- `look.py`'s contact sheet stamped an MPEG-TS's tiles one seek late (about +0.5 s); it now reads
  the stamps off the file's own timestamps. `scenes.py --sheet` picked the wrong frames on a
  variable-frame-rate source (a frame number from start x average fps); it now picks each scene's
  first frame by time. `look.py --compare` stretched the first picture to the second's aspect; both
  are now letterboxed into boxes as tall as the taller one (#411).
- `grid.py` drew a Japanese, Chinese or Thai filename label as empty boxes while reporting
  `substituted: false`, and a label wider than its cell kept only its tail. Each label now gets a
  font that covers its script, and a long one is shortened from the end with an ellipsis (#411).
- `freeze.py --at T` held the frame before T (at a cut, the last frame of the previous shot); it
  now holds the frame shown at T (#411).
- An hh:mm:ss:ff time typed off a source's start timecode (01:00:01:00 on a camera file starting at
  01:00:00:00) was refused as past the end with no word on why. The refusal's `hint` now says the
  time counts from the file's first frame and names the frame meant; the time grammar is unchanged
  (#411).
- `broll.py` with an odd-sized A-roll failed unclassified (`kind: ffmpeg`); the A-roll is scaled to
  even up front and recorded as `odd_dimensions_scaled_even` (#411).
- A JPEG with an EXIF Orientation tag (a phone's portrait photo) was sized as landscape by
  `insert.py` and `sequence.py`, which cropped a sideways window out of the upright picture
  ffmpeg decodes. `probe()` now reads a still's rotation off its decoded frame (#411).
- Review of #416: `freeze.py` without `--at` (the clip's end) held nothing in `--mode insert` (the
  picture kept its length, the sound gained the hold); it now holds the last frame as `--mode extend`
  does. On a variable frame rate a hold whose one-frame window held no frame (frames at 0.033 and
  0.100, `--at 0.06`) was lost too; the hold is now the first frame at or after the cut (#409, #411).
- `silence.py` with more than 32 kept ranges replaced its input under `-o <input> --overwrite`: the
  chunked join's last command never names the source, so the same-file check did not see it. It is
  now refused up front. Its `keep`, `kept_duration`, `removed_seconds` and `--edl` described the
  unsnapped bounds while the render and `--timemap` held frame times (0.385-2.115 for 0.4-2.1), and
  an EDL bound rounded past its frame re-cut one frame late; all now describe the rendered ranges,
  frame times written down to the millisecond (#409).
- `insert.py` noted the square-pixel scale of a non-square-pixel still but never ran it, so the still
  lost a band top and bottom; `cropdetect.py`, `sequence.py` and `waveform.py --image` squared the
  picture without the `notes` line. The EXIF-rotation probe read a still named `photo%02d.jpg` as an
  image sequence and found no rotation (#411).
- `straighten.py --fit crop` pre-scaled by a square's factor (|cos|+|sin|) and left two corners black
  on a 16:9 frame; it now scales by |cos| + max(W/H, H/W)|sin| of the displayed frame (#411).
- `speedramp.py` accepted a segment whose two ends fall on one frame (1.01-1.02 at 30 fps) and
  applied its factor to no frame; it is now refused as an input error (#409).
- `graphics.py` placed a PNG emoji on a wrapped line as if the label were one line (first line's y,
  the earlier lines' width added to x); a title wrapped taller than the frame, and `overlay.py --text`
  wrapped taller than the frame or placed too near the edge to wrap, lost text without a word (now a
  `notes` line); the lower-third bar's 62 % floor ran past the right margin at a large `--scale`; a
  grid label in a cell with room for one em was not shortened; `broll.py` scaled a 1-pixel-wide
  A-roll to width 0 (kept as 1) and failed; and the SMPTE hint named the first timecoded input's
  start timecode for a time in another input (a B-roll's `--from`) (#411).
- Colour, A/V sync and geometry: the round-1 audit fixes (#410, #409, #411) (#416)


## 3.1.5

_Automated release: version and notes generated from pull requests merged since 3.1.4._

### Fixed

- Files a tool writes or removes itself had escaped the output guards (#408, the class of #111,
  #173, #292 and #382):
  - `waveform.py --title/--srt/--text` removed `<out>_vis` / `<out>_titled` after the run whoever
    had written them, so an input or a file of the caller's with that name was deleted. The
    intermediates are now hidden, pid-named siblings of the output.
  - `--plan FILE` (every tool) replaced any file, the input included, without `--overwrite`.
  - `graphics.py`'s ASS file, `caption.py --write-srt/--write-ass`, `verify.py --report` and
    `render.py`'s `<stem>_pack.md` could replace the input or an existing file; a missing directory
    was a traceback that the dry run did not predict.
  All of them are now refused as outputs are (`output_is_input`, `output_exists`, a missing directory)
  before the first file is written.
- Paths that ffmpeg read differently from the skill's guards (#408):
  - a `%` in a single image's name was expanded by image2 as a sequence (`look -o 'shot%d.png'`
    overwrote `shot1.png`, `overlay --image 'logo%d.png'` drew `logo1.png`); single-image outputs
    pass `-update 1` and still inputs `-pattern_type none`;
  - on Linux and macOS a backslash in a name was turned into `/` in filter paths and concat lists,
    so the file could not be opened (or a font silently fell back); it is escaped instead, and the
    conversion stays Windows-only;
  - a relative filter path starting or ending with a space lost it; the space is escaped;
  - a one-letter `x:name.mp4` off Windows passed as a drive letter and then failed in ffmpeg as
    "Protocol not found"; it is refused as a URL with the `./name` hint.
- Side files and paths get the output guards (#408) (#413)

## 3.1.4

_Automated release: version and notes generated from pull requests merged since 3.1.3._

### Fixed

- A PQ (HDR10) re-encode on FFmpeg before 7.0 wrote the picture without the source's mastering
  display and content light level metadata: that FFmpeg does not hand them from the decoded frames
  to libx265 or SVT-AV1, so players tone-mapped the result as if it had none (#401). `probe` now reads
  them (`video.hdr10_static`, from the stream or its first frame) and the HEVC and AV1 HDR lines
  pass them as `master-display`/`max-cll` and `mastering-display`/`content-light`. An encoder that has
  no such option (prores_ks, libaom) is measured on the written file instead: a PQ output that still
  lacks what the source had records an `hdr10_metadata_dropped` warning and a notes line.
- A plain `notes` line was written to stderr as given, so a file name with a line break in it
  (`batch.py`'s list of items that did not verify) could still open a new line there; notes are now
  escaped as error messages and warnings are (#400).
- HDR10 static metadata reaches libx265 and SVT-AV1, and its loss is measured (#412)
- docs: README and the Pages docs layout carry the v3 brand (#407)

## 3.1.3

_Automated release: version and notes generated from pull requests merged since 3.1.2._

### Fixed

- A command-line argument carrying a line break or a control character (a crafted file name) reached
  `error.message`, `error.hint` and the diagnostics verbatim, where a newline could open what reads
  as a new line of instructions for the calling agent. Such an argument is now written escaped
  (`\n`, `\x1b`, `\u202e`) wherever a message prints it, as given, resolved or as a file name, and
  any C0/C1 control, line separator or bidi mark left in a message is escaped too. Ordinary paths,
  Windows backslashes included, and the line breaks a tool writes itself (an ffmpeg stderr tail)
  read as before (#400).
- Every writing tool, not only `cut.py`, kept one audio track of a source with several without
  saying so (fit, color, loudness, audio, overlay, ...: the shape of #397). `emit()` now compares
  the first input's audio tracks with the written file's and records an `audio_tracks_dropped`
  warning and a notes line when the output kept sound but fewer tracks; a run told to drop the sound
  (`--no-audio`, a picture-only output) reports nothing.
- `grid.py` (labels, the default) and `scenes.py --sheet` (timecode stamps) failed on a build
  without `drawtext`, as `look.py` did in #394. Both draw the picture without the text and record
  the fallback (`grid_no_drawtext`, `scenes_sheet_no_drawtext`) and a notes line.
- Escape control characters from arguments in messages; report dropped audio tracks from every tool; grid/scenes without drawtext (#405)

## 3.1.2

_Automated release: version and notes generated from pull requests merged since 3.1.1._

### Fixed

- A build without libass (Homebrew's plain `ffmpeg`) failed `caption.py` with an unclassified
  parse error ("No option name near ...") after a `--dry-run` that passed, and `render.py`'s
  caption stage the same way. `caption.py` (and `graphics.py`'s libass route) asks the build for
  the filter first, dry run included, and refuses with `kind: ffmpeg`, `reason: filter_missing`
  and the fuller-build line; the subtitle path is passed as `subtitles=filename=` / `ass=filename=`,
  so a run that still reaches ffmpeg gets "No such filter" (#393).
- `look.py` on a build without `drawtext` failed its default sheet while `doctor` called `look`
  usable. The sheet is drawn without timecode stamps, recorded as fallback `look_no_drawtext` and
  a notes line (#394).
- Emoji that libass drew as empty `.notdef` boxes (Apple Color Emoji on macOS) were reported as
  `emoji_monochrome` with `verified: true`. `doctor`'s `fonts.emoji` gains `libass_glyph`, from a
  render compared with a code point no font has (a `--fonts-dir` is searched too); when it is
  false and no emoji assets resolve the mode is `none` (`png` with assets): `caption.py --emoji auto` leaves the emoji out of the drawn text with an
  `emoji_not_drawn` warning, as on a machine with no emoji face, and `--emoji mono` refuses (#395).
- An SRT given to `caption.py --text` (or `render.py --cues`) was burned in line by line, cue
  numbers and timing lines included, as `verified: true`. A bare `A --> B` timing line marks the
  file as an SRT and is refused with a pointer to `--srt` (`kind: input`) (#396).
- `cut.py` kept one audio track of a source with several, silently, on a stream copy too. The
  result says so: `dropped_audio_streams`, an `audio_tracks_dropped` warning and a notes line (#397).

### Changed

- docs: SKILL.md restructured, no behavior change. Quick start, Workflow 0-8, ask/assume, the
  does-not-decide line, the report template and the request table stay; the long forms moved
  unchanged to new `references/flags.md`, `workflow.md`, `report.md`, `requests.md` and
  `timestamps.md` (shipped in the npm package). The description is three sentences.
- Fix #393-#397: lean builds, tofu emoji, SRT as --text, dropped audio tracks (#399)
- docs: SKILL.md restructured, no behavior change (#392)

## 3.1.1

_Automated release: version and notes generated from pull requests merged since 3.1.0._

### Changed

- The GitHub Pages site opens on a landing page (`site/index.html`, one static HTML file in the
  Velisa design, English and Japanese) instead of a copy of the README. The README moved to
  `readme.html`; the other pages are unchanged. `build_pages.py` copies `site/` to the site root
  and fails on a relative link in it that points nowhere, as it already did for the Markdown.
- Two demos from AI-generated footage: `reframe_talk` (a speaker kept in a 9:16 crop with
  `--crop-x`) and `filler_en` (two hesitations cut from English speech). The README and the demo
  gallery show GIFs; the landing page plays both as MP4 with sound (`site/media/`), built by
  `demos/pages_videos.py` with the skill's own grid.py, graphics.py, join.py and look.py.

### Fixed

- `silence.py --filler --transcribe` found no filler words on clean speech with a Whisper engine:
  Whisper writes tidy text and leaves "uh"/"um" out unless its context shows them. The filler list
  of the language asked for (English under auto) is now passed as the initial prompt (whisper.cpp
  `--prompt`, faster-whisper `initial_prompt`, openai-whisper `--initial_prompt`). On the new demo
  clip, faster-whisper base found neither hesitation without it and both with it.
- Prime Whisper with the filler list; two demos from AI-generated footage (#391)
- Pages: open on a landing page instead of a copy of the README (#390)

## 3.1.0

_Automated release: version and notes generated from pull requests merged since 3.0.0._

### Changed

- An ffmpeg failure names its cause when ffmpeg's message does: `error.reason` `disk_full`,
  `encoder_missing`, `filter_missing` (`details.name`), `input_incomplete` (no moov atom) or
  `input_unreadable`, with a hint. Kind and exit code are unchanged.
- "No local speech-to-text engine found" is `kind: missing_tool`, `reason: asr_engine_missing`
  (was `kind: input`).
- CI spreads the suite over three machines per platform (`tests/run_parallel.py --part I/N`, which
  deals the shards out by their measured cost and includes `test_contract`), so a run takes about
  a third of the 26 minutes it took on one 4-core machine. The tests themselves are unchanged.

### Fixed

- A tool killed with SIGKILL (an agent's time limit) left ffmpeg running, writing the output under
  its final name after the caller had been told the run failed. On Linux the kernel now stops
  ffmpeg with its parent (`PR_SET_PDEATHSIG`).
- The in-place re-encoding tools (fit, denoise, color, audio, deinterlace, ...) ran the whole encode
  a second time after any failure and blamed subtitle streams the source did not have; they
  retry only when the source has subtitle or data streams and the failure is not one of the
  causes above.
- `render.py` templates with a loudness stage (reels, shorts, ...) failed on a video with no audio
  after the picture stages had run, while the dry run said they would work. The stage is skipped
  and recorded (`loudness_no_audio`).
- Failures say why: ffmpeg error reasons, no orphan ffmpeg, no blind re-encode, silent templates (#389)
- ci: spread the suite over three machines per platform (#388)

## 3.0.0

What 2.x announced for 3.0: the two deprecations in `contract --json`'s `deprecated` list
(Python 3.9 since 2.10.9, FFmpeg 5.x since 2.14.0), and the `cut.py` defaults and key meanings
recorded under "Decided for 3.0" in `docs/design-decisions.md`. No new tool; tool count still 42.
`docs/contract.md` "What 3.0 changed" is the migration table; `contract --json` lists the removals
under `removed` with the version that deprecated each, and `deprecated` is empty again.
`contract_version` is 2.0. 3.0.0 ships before the 90-day half of the deprecation window passed;
the waiver is written in `docs/contract.md`.

### Added

- `probe` reports the source's start timecode: `timecode: {value, drop_frame, source}`, from the
  video stream's `timecode` tag, then a `tmcd` data stream, then the container (`null`s when none
  carries one). Additive; requested by nle-bridge-skill for OTIO/EDL/FCP7 source timecodes.

### Removed

- Running on FFmpeg 5.x (deprecated in 2.14.0). `requirements.ffmpeg` and `ffprobe` are `>=6.1`.
  Every tool refuses an ffmpeg/ffprobe whose version it reads as older than 6.1 (`kind:
  missing_tool`, `error.reason: ffmpeg_unsupported`, with install steps), instead of failing later
  on an option the build lacks; a git or vendor build whose version cannot be read is not refused.
  `doctor` lists it in a new `unsupported` key and reports `ok: false`; the npx installer prints the
  same line. The 5.x-only spellings (`drawtext`'s single-value `boxborderw`, no `text_align`) and
  CI's FFmpeg 5.1.1 static job are gone.
- Running on Python 3.9 (deprecated in 2.10.9). `requirements.python` is `>=3.10`. The npx
  installer skips an older interpreter (and warns when it finds no 3.10+); `doctor` reports an older
  one as unsupported (`ok: false`). CI's floor job is 3.10.

### Changed

- `cut.py` keeps the MP4 edit list on a single `.mp4`/`.mov` stream copy by default, so the
  picture and the sound start at `--start` (2.x shifted the timestamps with `-avoid_negative_ts
  make_zero` and showed the keyframe's pre-roll). `--no-edit-list` restores 2.x; `--edit-list` is
  still accepted.
- `cut.py` re-encodes an SDR HEVC source as HEVC by default (2.x: x264). `--no-keep-hevc` restores
  2.x; `--keep-hevc` is still accepted; `--codec` still overrides both.
- `cut.py --vfr-guard` defaults to `sampled`: a stream copy is refused on measured packet timing,
  not on the whole-file average rate (2.x's `average`, still available).
- `cut.py`'s `precision` is the least exact segment's (it equals `least_exact_precision`, which
  stays); 2.x reported the whole run's formula, which differed only for an audio-only `--segments`
  join of copied and re-encoded parts. `keyframe_snapped` equals `start_snapped`: true only when a
  copied start really moved, `null` under `--dry-run` (2.x: true for every stream copy end to end).

### Fixed

- `cut.py --vfr-guard sampled` (now the default) measured a constant-frame-rate MPEG-TS as
  variable and re-encoded it: a seek into TS lands mid-GOP, and the frame stored before the
  landing point read as a dropped frame. A seeked window is judged from its first keyframe on.

