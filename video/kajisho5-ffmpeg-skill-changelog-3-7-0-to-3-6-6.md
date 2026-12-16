# ffmpeg-skill changelog archive — 3.7.0 to 3.6.6

Verbatim release entries moved out of `kajisho5__ffmpeg-skill/CHANGELOG.md`. Newest first. Index: `kajisho5-ffmpeg-skill-changelog-3-7-to-3-0.md`.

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

