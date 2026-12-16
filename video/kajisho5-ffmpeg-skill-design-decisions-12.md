# ffmpeg-skill design decisions 12 of 24

Verbatim sections moved 2026-12-16 from `kajisho5__ffmpeg-skill/docs/design-decisions.md` when that file was curated into a short index; wording, code pointers and test names are unchanged. Sections, in order: After 3.3.0 — a declared change scope for `check.py --compare` (#439); After 4.8.3 — a declared change scope for sound: `--expect-audio-changed` (#442 phase 2); After 4.12.0 — a cut checked against the reference with its spans taken out: `--expect-removed` (#442 phase 3); After 4.16.0 — the change scope read from two render.py projects: `--compare-project` (#442 phase 4); After 4.13.0 — dropped and repeated frames in `check.py --content` (#574); After 4.14.0 — an FFmpeg the test suite does not run is said, not refused (#556); After 4.14.0 — a timed zoom on video (#647); After 4.14.0 — a protocol allow-list on every input and FFMPEG_SKILL_ROOTS (#572); After 4.17.0 — join.py joins without a crossfade by default (#681); After 3.3.0 — non-finite numbers are refused in one place; After 3.4.3 — the MCP Registry entry is published by the release, not by hand.

## After 3.3.0 — a declared change scope for `check.py --compare` (#439)

- **`--expect-changed` takes the scope from the caller and only measures.** The tool does not
  decide what an edit was meant to touch, and it does not align frames: pairs are by decode order,
  as `--compare` has paired them since 2.24. A declared span is closed at both ends and widened to
  whole frames (`between(t,3,5)` draws on the frame at 5.000 s). With a rectangle, the tiles it
  does not touch are still held to "unchanged" in those frames. Code: `check.change_scope()`,
  `_common.probe.change_tiles()`. Tests:
  `test_check_expect_changed_fails_on_a_change_outside_the_declaration`,
  `test_change_scope_is_closed_at_both_ends_and_holds_the_rest_of_a_rectangle_frame`.
- **Rectangles and reported places are in the displayed picture.** Both files go through
  `square_pixels()` before they are subtracted, so the grid covers `display_size()`: rotation
  applied and non-square pixels squared (1440x1080 at 4:3 is 1920x1080). A first version used the
  stored width, which refused a rectangle that fits the picture a viewer sees and picked the wrong
  tiles for one that passed.
- **"Not compared" is FAIL here, where `similarity` says WARN.** Another frame size, another frame
  count, a frame count or frame times that cannot be read, or a pass that failed: the flag exists to
  stop a false "nothing else changed", and a check that did not run would be one. The same
  reasoning as `--expect-identity`. An edit that changes the length therefore fails as not
  compared; declaring a removed span is a later phase, never detection.
- **Tiles, not SSIM.** In the issue's measurements a 200x60 box on 1920x1080 (0.6 % of the frame) leaves every frame's SSIM
  above `COMPARE_SSIM_WARN` on a clean source, and on a noisy one the edited and unedited frames'
  SSIM ranges overlap. The difference of the two pictures as 8-bit RGB, area-scaled to 32x18, with
  a tile's value the largest of its channels, separates them: 72 or more inside the edit against
  16 or less outside, in every case below.
- **The floor is 24, from footage, not 16.** The issue proposed 16 from synthetic pictures and
  asked for it to be set from real ones. The same box, 3 s to 5 s, FFmpeg 6.1.1, libx264:

  | source | settings | edited frames (min-max) | everything else (max) |
  |---|---|---|---|
  | iPhone 4K60 HEVC, scaled to 1080p30 | crf 20 veryfast | 72-128 | 9 |
  | same | crf 23 medium | 73-128 | 11 |
  | same | crf 28 medium | 73-128 | 16 |
  | Android screen recording 720x1600 | crf 20, 23, 28 | 107-109 | 3, 3, 4 |

  "Everything else" is not zero because later frames of a GOP are predicted from the changed ones
  and the rate control looks ahead; it grows with the quantiser and reached 16 at crf 28. A floor
  of 16 would sit on that value; 24 leaves a margin and is a third of the smallest edit measured.
  Two encodes with the same settings and no edit gave 0 everywhere. The row prints the floor and
  the largest tile that stayed under it (`quiet_peak`), so a run close to the floor shows. Two
  sources and one encoder are not a survey: `--change-floor` exists for footage this did not cover.
- **Files that are not encoded alike are a WARN and a note, not a higher floor.** A different
  preset alone moved the largest tile of every frame to 11 on a noisy source (and the mean SSIM to
  0.87) in the issue's measurements: the comparison then measures the encoder. The row compares codec, pixel format and frame
  rate and says so; it cannot see a different CRF or preset, which the docs state.
- **A changed frame is kept as a bit mask of its tiles.** Two unrelated files differ in every tile
  of every frame; as lists of tuples an hour of that is tens of millions of objects, as masks about
  10 MB. The pass streams 1728 bytes a frame and a frame under the floor costs one `max()`.
- **Limits, stated in `references/scripts.md`.** A change much smaller than a tile is diluted (a
  full-contrast change needs about a tenth of a tile); a faint shift over the whole picture stays
  under the floor in every tile, and `similarity` is the row for that; picture only. Measured on
  FFmpeg 6.1.1 locally; the test runs on every FFmpeg in CI.

## After 4.8.3 — a declared change scope for sound: `--expect-audio-changed` (#442 phase 2)

- **The same contract as `--expect-changed`, for sound.** The caller declares where the sound may
  differ (`SPAN|none`, the span spelled as phase 1's, no rectangle), the tool only measures, "not
  compared" is FAIL (another length, a missing track, a failed pass), a declared span that did not
  change is WARN, and files that are not encoded alike (codec, sample rate, channels) are a WARN
  and a note on an otherwise passing row. Spans are closed at both ends and placed on whole
  windows (`times[n] <= end and times[n+1] > start`), as for frames. Same length only: a removed
  span (phase 3) is a declaration, never detection. Code: `check.audio_change_row()`,
  `_common.probe.audio_change_windows()`. Test:
  `test_check_expect_audio_changed_finds_the_edited_windows_and_not_a_re_encode`.
- **Windows of 0.1 s, the last partial one not compared.** The edits this is for are a word (a few
  tenths of a second) or a level change over seconds; 0.1 s places both to a tenth. The stretch
  under one window at the end is dropped: with it, a window of a few samples that a codec's
  padding had made differ between two copies of the same sound read as a change (found in the
  first test).
- **Not a waveform floor alone.** AAC keeps little of a noise's waveform: re-encoded pink noise
  differs from its source by -7.6 dB against the signal at 128 kbps (-5.1 at 64 kbps, -4.4 at 32),
  while real recordings sit at -18 to -23 dB (128 kbps). A floor above -5 dB on the waveform would
  also pass every gain change under 6 dB (a +3 dB change is -10.7 dB; a +6 dB one -6.0 dB). So a
  window changed when either test says so, both in dB against the louder file's own level in that
  window and per channel (stereo; mono is duplicated, 5.1 downmixed):
  1. the difference's RMS is above **-3 dB** of the signal (and above -70 dBFS: a difference under
     that is 16-bit noise, not an edit). Replaced, inserted or muted sound is 0 dB or above because
     the level is the louder file's; a codec's error is a fraction of the signal.
  2. the two levels are more than **2.5 dB** apart (both above -60 dBFS). This is the test for
     a gain change: the level moves by what the gain was, a codec leaves it within 1.5 dB.
- **The floors are from 78 re-encodes, not guessed.** Ten 8 s sources at 48 kHz stereo: a tone,
  pink noise, speech-like noise (two levels, the quieter at -54 dBFS mean), a decaying chord and
  five LibreOffice gallery sound effects (11 or 22 kHz mono, looped to 8 s: applause, drama, a
  storm, a nature recording, a spoken clip), each through AAC at 32, 64, 96, 128 and 256 kbps, AAC
  at 44.1 kHz, MP3 128 kbps and Opus 64 kbps, FFmpeg 6.1.1. Worst unchanged window, test 1 / test 2
  (dB):

  | encode | test 1 (floor -3) | test 2 (floor 2.5) |
  |---|---|---|
  | AAC 256 / 128 kbps, MP3 128, AAC 44.1 kHz | -13.1 / -7.6 (pink noise) | 0.7 |
  | AAC 64 kbps | -5.1 (pink noise) | 1.5 |
  | AAC 32 kbps | -1.1 (storm) | 3.2 (storm) |
  | Opus 64 kbps | -2.8 (pink noise) | 2.8 (pink noise) |

  At 64 kbps and above on every source and for the MP3, nothing is flagged; the margin to test 1
  is 2.1 dB at its narrowest (64 kbps AAC on pink noise, the hardest source) and to test 2 is 1.0.
  The two rates under that, and Opus on noise, are flagged: the file is then not the same sound
  to the ear either, and the row prints the floor and the largest unchanged window (`quiet_peak`),
  as phase 1's does. Edits through AAC 128 kbps on the same sources: a +6 dB or -3 dB gain over
  2-3 s flagged windows 20-29 (2.0-3.0 s) on every source with sound in them (the speech-like ones
  skip their own silent dips: a gain on silence is no change); +2 dB was found in one to three windows on four sources
  and in none on the rest (under the floor by design); a word replaced by other sound and one muted were
  found at their own windows on all of them.
- **Sound that starts later is placed on the container's clock.** A window's time is its index
  times 0.1 s plus the audio stream's lead over the container start, so a span means the same
  second as for `--expect-changed`.
- **No `--audio-change-floor`.** Phase 1 has `--change-floor` for footage the measurements did not
  cover; this phase adds no option under the feature freeze (the owner's decision of 2026-11-26
  covers `--expect-audio-changed` and its result fields, not a second flag). The constants are
  `probe.AUDIO_REL_DB` and `probe.AUDIO_LEVEL_DB`; a source that needs another floor is a reason to
  add the flag, with its measurements.
- **Remaining in #442:** phase 3 shipped next (`--expect-removed`, below); phase 4 (`render.py`
  deriving the declaration from two project files) is not started.

## After 4.12.0 — a cut checked against the reference with its spans taken out: `--expect-removed` (#442 phase 3)

- **Declared, never detected.** `--expect-removed START-END` names a span of the reference's time
  that the edit cut out; the tool takes it out of the reference and pairs what is left as phases 1
  and 2 do. It does not look for where the two files line up: an alignment search would find a
  pairing for a wrong cut too, and the row exists to say the edit did what was asked. Code:
  `check.change_scope_row()`, `check.audio_change_row()`, the `removed` argument of
  `_common.probe.change_tiles()` and `audio_change_windows()`. Test:
  `test_check_expect_removed_pairs_a_cut_with_the_reference_minus_its_spans`.
- **The reference's time for what was removed, this file's time for what changed.** A removed span
  is what the edit instruction said ("cut 30-35 of the original"); a changed span is where a caller
  looks in the result. Converting either would make the caller do the arithmetic the flag saves.
- **A frame is removed when its own time is in the span, start included, end not.** `cut.py
  --remove 1-2` at 25 fps drops frames 25-49 and keeps frame 50 (2.00 s), so the same span
  spelled the same way takes out the same frames. The sound is cut at the same instants after
  resampling to 48 kHz and the parts are joined before the subtraction.
- **A mismatch is a FAIL, of one of two kinds.** When the frame counts (or lengths, beyond one
  0.1 s window) still disagree, the row is "not compared" and says how many frames or seconds were
  left, so a caller sees which span is off. When they agree but a different part was cut, the
  frames after the first join differ from the reference, and that is an undeclared change at its
  own time.
- **Not for stream-copy cuts of AAC sound.** A copy cut lands on packets: in the measurement
  (`cut.py --remove 3-5` on 10 s of 25 fps H.264 and pink noise in AAC, FFmpeg 6.1.1) the picture
  matched, but the sound came out one packet (21 ms) late, and on noise-like sound every window
  then reads as changed. That is a true difference of the file, so it is reported, and the
  reference says to check the sound of a `cut.py --accurate` cut.
- **No new option beyond the flag** (the feature freeze; the owner approved #442 as an exception on
  2026-11-26): no tolerance for a join, and the floors are phases 1 and 2's.
- **Remaining in #442:** phase 4 (`render.py` deriving the declaration from two project files), the
  floor survey and `--change-grid`.

## After 4.16.0 — the change scope read from two render.py projects: `--compare-project` (#442 phase 4)

- **The declaration comes from the edit, and the check is check.py's.** `render.py NEW.json
  --compare-project OLD.json` maps each key in which the two projects differ to
  `--expect-changed`, `--expect-audio-changed` and `--expect-removed` values and runs `check.py
  --compare` against OLD's own output after the last stage. Phases 1 to 3 measure; this phase only
  decides what the caller would otherwise have typed, from the project rather than from the
  agent's account of what it did. Nothing new is measured, so the floors, the tile grid and the
  "not compared is FAIL" rule are phase 1's to 3's. Code: `render.derive_scope()`,
  `render.compare_plan()`. Tests:
  `test_the_declaration_comes_from_the_project_diff_and_is_checked`,
  `test_whole_file_settings_and_layers_on_their_own_clock_are_declared_whole`,
  `test_what_no_span_states_is_refused_before_the_first_stage`.
- **What no span states is refused, before the first stage.** A clip added, removed or re-timed
  other than a later `in` on the first clip or an earlier `out` on the last, and any change to
  `transition`, `silence`, `fit`, `frame`, `audiogram` or `snap`, moves frames by an amount only
  the render knows (a crossfade's offset, a silence cut's measurement, a beat). Declaring a guess
  would pass or fail on the guess. So the run is refused (`project_diff_not_derivable`, one reason
  per difference), under `--dry-run` too, and the caller renders without the flag. A refusal costs
  no encode, and "not compared" was already a FAIL in check.py.
- **A whole-file setting is the whole stream, not "not derivable".** `audio` and `loudness` change
  every sample a level is applied to, `brand` and `template` every frame a style reaches, `export`
  both: the span is the whole file (`0` to the previous render's length), which is true and still
  holds the other stream to "unchanged". The same for the sound under a trim when an `audio`
  block, a `loudness` stage or a normalising export is present: a bed starts at the new start and
  a measured level is measured over a different file.
- **A layer or cue is its own window, old and new.** An overlay or graphic entry (by index) whose
  keys other than `start`/`end` differ, or whose window differs, declares both windows; a cue
  (start, end, text) in one file and not the other declares itself. Caption times are read as
  caption.py reads them (auto-timed lines 3 s apart, `offset`, at most `min_duration`); an ASS file
  or inline text cannot be timed without the stage, so it is the whole picture. Files are compared
  by `batch.file_key()` (a file replaced under its name is a difference).
- **Under a trim, a layer that moved with the head is unchanged only when it has no clock of its
  own.** After a head trim of D seconds an entry at `start - D` with the same keys is the same
  picture over the same frames, unless it is a video layer (its frames run from its start), a
  graphic with no end (a progress bar fills to the clip's end), a fading whole-clip overlay, or it
  started before the cut (its animation is part way through). Those are declared.
- **Windows are closed at both ends, as the stages draw them.** `"end": 2` draws on the frame at
  2.000 s, and `--expect-removed 0-2` keeps that frame, so a 2 s head trim under an overlay at 1-2 s
  declares `0.000-0.000`: the new first frame had the overlay and has it no longer. Found by the
  first test, which FAILed that frame before the end was kept.
- **Only the two scope rows decide.** check.py is run without a platform, so its format and
  judgement rows describe the file against youtube's spec; they are kept in `compare_project.check`
  but `ok` is the `change_scope` and `audio_change_scope` rows. `ok: false` fails the render
  (`kind: verification`, the file kept), as a failed `"check"` stage does.
- **No new option beyond the flag** (the freeze; the owner's decision of 2026-11-27 makes #442's
  phases freeze exceptions): `--compare-project` and the `compare_project` result field. A whole
  clip removed from a cut list, the floor survey and `--change-grid` remain open in #442.

## After 4.13.0 — dropped and repeated frames in `check.py --content` (#574)

- **Held to the file's own median step, not its stated rate.** A file with dropped frames states
  an average rate that the gap has already lowered: an MP4 of 100 frames at 25 fps with 5 dropped
  says `avg_frame_rate` 95/4, and `probe` then suspects a variable rate. Grading only constant-rate
  files would skip exactly the files the row is for. The median step is the same 40 ms in both.
  Code: `check.frame_timing_row()`. Test:
  `test_check_content_frame_timing_finds_dropped_and_repeated_frames_574`.
- **A gap is a WARN, a repeated time a FAIL.** A step over 1.5 median steps is round(step /
  median) - 1 missing frames. A phone lowers its rate in low light on purpose and that reads the
  same, so a gap never fails a delivery template's check. Two frames at one time are never right.
- **From packets, no decode.** `presentation_times()` (the times `--expect-changed` uses) is one
  ffprobe pass over the packets, so the row costs no decode of the picture.
- **`batch.py`'s per-item table is not changed here.** #574 also asked for the row there; this
  change adds it to `check.py` only.

## After 4.14.0 — an FFmpeg the test suite does not run is said, not refused (#556)

- **Whole majors, 6 to 9.** `runner.TESTED_FFMPEG_MAJORS` is the range of majors CI installs (Ubuntu
  apt 6.1, Debian 7.1, Homebrew 8.x, gyan.dev 9.0). Exact minors would warn on 8.0.2 against CI's
  8.0.1, which the suite protects no less; the defects seen on one version so far were one major's
  behaviour. A test reads the versions out of `.github/workflows/ci.yml` so the two cannot drift.
  Test: `test_a_build_outside_the_tested_majors_is_said_once_and_the_run_goes_on_556`.
- **A warning, once per run, at the first ffmpeg/ffprobe lookup.** `runner.require_tool()` already
  reads the version there for the 6.1 floor; `_report_untested_build()` adds
  `ffmpeg_version_untested` {version, build, tested} the first time and not again. Nothing is
  refused: the build works as well as it did, the result only says the suite has not seen it.
- **A git or vendor build is its own case (`build: git`).** Its libavutil major names the FFmpeg
  major but not the release, so it is neither "tested" nor "untested"; it is reported as a build
  the suite cannot be matched to. An unreadable version is `build: unknown`.
- **doctor says the same** (`ffmpeg_tested`, and a warning line on stderr), from the same
  `runner.tested_build()`.
- **SKILL.md is not changed.** It is at its byte budget, and the warning reaches a caller in every
  result; README names the doctor field.

## After 4.14.0 — a timed zoom on video (#647)

- **Options on `fit.py`, not a new tool.** The project is reducing its tool count (#633, #683),
  and `fit.py` already shapes the delivered frame (reframe, rotate, fades) and has the anchor a
  zoom needs. The flags take `insert.py`'s words (`--zoom in|out`, `--zoom-amount`, default 1.3)
  plus `--zoom-start` and `--zoom-duration`; `--crop-x`/`--crop-y` are the anchor, with the
  meaning they have for a crop (0 keeps the left/top edge, 0.5 the centre), and with `--fit crop`
  the one anchor places both. Code: `fit.main()`. Test:
  `FitZoomTests.test_fit_zoom_out_moves_toward_the_anchor_647`.
- **A per-frame `scale` and a `crop` back, not `zoompan`.** Measured on a 6 s 30 fps clip of
  180 frames (FFmpeg 6.1.1): `zoompan` with `d=1` wrote the 180 frames at its default 25 fps, a
  7.2 s picture, and with `d=125` each input frame became 125 (stopped at 20 s, 500 frames for 4
  of the source's); it makes its own frames and timestamps.
  `scale=eval=frame:flags=lanczos` to the zoomed size and `crop` to the frame wrote 180 frames at
  30 fps in 6.0 s, each at the source's timestamp. `crop` reads `in_w` once, from the first
  frame, so the offsets are written as the same expression of `t` the scale uses; the zoomed
  sides grow in steps of 4 px and the offset is kept even (4:2:0), so a centred move stays
  centred. Code: `fit.zoom_filters()`. Test:
  `FitZoomTests.test_fit_zoom_pushes_in_over_its_window_and_keeps_every_frame_647`.
- **Linear, the start zoom before the move and the end zoom held after it**, in output seconds
  (after a `--method trim` the graph's clock is offset by the output-side seek, which the
  expression subtracts). No easing: the issue did not need one. It is drawn on the delivered
  frame, after the reframe and before the fades; with no reframe a non-square-pixel source is
  made square first, as for every tool that scales. Test:
  `FitZoomTests.test_fit_zoom_after_a_trim_is_not_measured_against_the_source_647`.
- **The zoom adds no detail.** The zoomed frame is the delivered frame upscaled once with
  lanczos; scaling up further first (what `insert.py` does for `zoompan`, which samples whole
  pixels) adds no information to a frame of video. Detail at 1.5x needs a source with 1.5x the
  delivered frame's pixels, reframed by another run.
- **`zoom.check` is measured, or says it is not.** It compares the output's packet times
  (`presentation_times()`) with the source's: count, timestamps within half a frame, length
  within a frame, and rate. When the run also trims, retimes, conforms a variable rate or takes
  `--fps`, the source's frames are not the output's, and the check is `measured: false` with the
  reason, never a pass. Code: `fit.check_zoom()`.
- **Refused as kind input:** `--zoom-amount` of 1 or less, or one that scales the frame past
  16384 px on a side (the whole zoomed frame is scaled), a start at or past the output's end,
  a move that ends past it (half a frame of slack), a zero duration, `--zoom-*` without
  `--zoom`, and `--zoom` on a still (`insert.py --zoom` animates one). Test:
  `FitZoomTests.test_fit_zoom_refuses_a_move_it_cannot_make_647`.

## After 4.14.0 — a protocol allow-list on every input and FFMPEG_SKILL_ROOTS (#572)

- **Every input of every ffmpeg and ffprobe command carries `-protocol_whitelist file`.** It is
  a second guard behind the URL and playlist refusals (`_refuse_url_media()`,
  `_refuse_playlist()`, above): those decide by the name and the first bytes the skill can see,
  and a demuxer can still find a name inside a file. The list is added where the input names are
  already guarded, `runner.guard_input_names()` (which `run()`, `run_analysis()` and the frame
  readers apply), and `runner.guard_input_protocols()` is applied directly by the short probes
  that start their own process (`runner._ffprobe()`, the two stream checks inside `runner`,
  `_review.py`); `pacing.py` no longer passes its own. It goes first among that input's own
  options (after the leading `-hide_banner`/`-loglevel`/`-nostdin`/`-y`), so an option such as
  `-ss`, `-f wav` or `-c:v libvpx-vp9` stays right before its `-i`. `file` alone is what the
  skill's own commands need, measured: the whole suite (`tests/run_parallel.py`, 2021 tests:
  concat lists, image sequences, `-f lavfi` inputs, two-pass and multi-part cuts) ran with it,
  no ffmpeg reported "not on whitelist", and the only failures were tests that pinned an argv
  without it. `-f lavfi` takes it
  and ignores it; a concat list's entries and an image sequence's frames are opened through the
  input's own list. What it changes was measured on FFmpeg 6.1.1: a demuxer opened from a local
  file already inherits `file,crypto,data`, so the allow-list takes away `data:` and `crypto:`
  (an `-f concat` list with a `data:` entry is read without it and refused with it), and keeps the
  network protocols out whatever a later FFmpeg's default is. It does not stop a demuxer from
  reading another *local* file; that is what the playlist refusal is for. Not built here: the
  AVI/GAB2 case named in #572 (a playlist inside an AVI subtitle stream; FFmpeg's own avidec
  limits GAB2 to SRT and ASS, which was not measured), and an HLS playlist behind an ID3 tag
  (6.1 already refuses to probe HLS under a name that is not `.m3u8`: "Not detecting m3u8/hls
  with non standard extension"). Tests: `test_every_executed_ffmpeg_and_ffprobe_input_carries_the_protocol_whitelist`
  (stand-ins for ffmpeg and ffprobe on PATH log each process a tool starts),
  `test_a_file_a_demuxer_opens_from_inside_a_local_input_is_kept_to_the_file_protocol`.
- **`FFMPEG_SKILL_ROOTS` bounds every input and output to named directories, and is off by
  default.** Unset, nothing changes. Set (absolute directories, `os.pathsep`-separated), a path
  that does not resolve under one of them after `os.path.realpath()` is refused, `kind: input`,
  `error.reason: path_outside_roots`, details `{path, resolved, roots, ignored}`, before ffmpeg
  runs, dry runs included. An entry that is not absolute allows nothing and is listed in
  `ignored`, so a mistake narrows what is allowed instead of widening it. One check,
  `runner.refuse_outside_roots()`, is called where the path guards already are: every input and
  the output of an ffmpeg/ffprobe command (`_refuse_url_media()`), every output a tool writes
  itself (`_check_output_path()`, `refuse_existing_outputs()`, so side files, plans and
  `place_output()` deliveries too), every caller file read as text or JSON (`read_text_or_die()`,
  `read_json()`: projects, recipes, brands, subtitles, word lists), every concat-list entry
  (`decision.concat_list_line()`), `color.py --lut`, and the directories and files an
  orchestrator writes itself (`render.py --work`, `--cache`, `--audit-log`; `batch.py`'s
  `output_dir` and `--work`). Children started by `render.py`,
  `batch.py` and `verify.py` inherit the variable and check their own paths. **The system temp
  directory is always allowed**: the tools write their intermediates there and hand them to
  child tools, which cannot tell those from a caller's paths; a caller's file in the temp
  directory is therefore allowed too. Reading the skill's own `templates/` is allowed; writing
  there is not. `verify.py` runs its steps as tools, so a step refused this way is reported as
  that step's failure (`kind: verification`), as any failed step is. A font (`--font-file`, `--fonts-dir`, or one fontconfig finds) is not
  checked, because it is usually a system file outside any media folder. A symlink swapped after
  the check is outside what one check can close. Tests:
  `test_ffmpeg_skill_roots_keeps_every_input_and_output_under_the_named_directories` (every tool
  in `tests/sweep.py`'s table, plus `join`, `render` (an output and a `--work` outside), `batch` (an `output_dir` outside), `sequence` and a `--plan`).

## After 4.17.0 — join.py joins without a crossfade by default (#681)

- **`join.py`'s default is `--transition none`: "join these" is the clips' summed length.** It was
  `--transition fade --duration 0.5`, so a request to join, stitch or put one clip after another
  came out 0.5 s shorter per boundary with the clips blended across each cut, and a caller that
  read `expected_duration` read the shortened length back as what was asked. In the 24-request
  benchmark behind #681 one small model reported `join_mixed` done on a short file for this reason
  (one run: a pointer, not a rate). A crossfade is a creative choice the caller names
  (`--transition fade`, `dissolve`, `fadeblack`, ...), as the skill's boundary says it should be;
  the default no longer makes it for them.
- **It changes what an existing call writes, and that was decided, not slipped in.** The issue
  offered keeping the default and splitting the routing (no behaviour change); the owner chose
  the change on 2026-11-27. The changelog says it under `### Changed` with the way back
  (`--transition fade`), and `docs/contract.md`'s 4.x promise names it as the one owner's exception
  to "behaviour changes only to fix a defect or track an FFmpeg change".
- **`--duration` with no transition is refused, not ignored.** Its default is no longer 0.5 but
  unset (0.5 s when a transition is named). Without `--transition` it used to be the crossfade's
  length, so a caller that wrote `join.py a b --duration 1` meant a fade; after the change it would
  have joined end to end with `verified: true`. With `--transition none` it was already ignored.
  Both are a `kind: input` refusal whose hint names `--transition fade`.
- **Callers inside the repository keep their output.** `render.py` reads its project's
  `transition` (a 0.5 s fade unless the project says otherwise) and always
  passed `--transition` to join.py by name; it now passes `--duration` only with a transition. The
  timeline export (`_common/timeline.py`) reads the same project default. Every demo
  (`demos/build.py`, `demos/showcase.py`, `demos/pages_videos.py`) already names its transition.
- Code: `join.main()` (the two `add_argument` calls and the refusal after `apply_common`),
  `render.py`'s join stage. Test: `test_join_default_is_end_to_end_and_a_crossfade_is_asked_for`
  (tests/test_editing.py): two clips of 2 s and 3 s joined with no flag are 5 s, `expected_duration`
  5.0 and `transition_frames` 0; `--transition fade` is 4.5 s; `--duration` alone and with
  `--transition none` are refused.

## After 3.3.0 — non-finite numbers are refused in one place

- **`add_common()` registers `finite_float` for every `type=float`; `parse_time()` refuses a
  non-finite time.** An outside reviewer reported a `nan` or `inf` accepted by one flag at a time on
  nine PRs, and each was fixed where it was found. Run as a class (`nan` and `inf` on every float
  flag of the 25 single-input tools, 232 runs), all 232 were accepted at parse time: argparse's
  `float` reads them. A per-flag check cannot keep up with new flags; argparse looks a `type=` up
  in a per-parser registry at parse time, so one `ap.register("type", float, finite_float)` covers
  the flags a tool added before and after the call. With `--json` the refusal is a failure document
  (`kind: input`), as it was for the flags that checked themselves (`export.py --max-mb nan`);
  without it, argparse's usage error (exit 2), like any other value argparse cannot read. Times are `str` flags read by `parse_time()`, so
  that is the second place, and its refusal is `kind: input` through `time_arg()`. A number inside
  another string was probed in one place only: `speedramp.py --segment 0-1:FACTOR` is range-checked
  by its own parser, which a `nan` already failed; the others were not swept. Code: `_common.runner.finite_float`, `_common.decision.parse_time`. Test:
  `test_no_numeric_flag_of_any_tool_takes_nan_or_inf`, which walks the contract, so a new tool or
  flag is covered without being listed.

## After 3.4.3 — the MCP Registry entry is published by the release, not by hand

- **`release.yml` publishes `server.json` to the MCP Registry after the npm publish.** The entry
  names the npm package, so it can exist only once npm has the version, and the registry refuses
  a version it already lists. The steps therefore ask both registries on every run and publish
  when npm has the version and the registry does not: they do not depend on "was a tag created
  in this run", which is what lets a re-run finish a failed publish. The re-run checks out the tip of `main`, so
  it lists the version that is current then; a failed version that `main` has since moved past is
  not listed, and the registry's newest entry is the one clients read. The registry is asked for
  the exact name and version (`/v0/servers/{name}/versions/{version}`: 200 or 404), not through
  its paginated list, where a version on a later page would read as absent. A registry that
  cannot be asked, or any other status, stops the step, as does any `npm view` failure; neither is
  read as "not listed".
  A version npm answers E404 for also fails the step: by then it is tagged, so it is a release
  that never reached npm, which a re-run would otherwise pass over in silence. Authentication is
  GitHub's OIDC token for this repository, which the registry accepts for a name under
  `io.github.kajisho5/`, so no secret is stored. `mcp-publisher` is a pinned release whose
  Sigstore bundle is verified before the binary runs, as the registry's GitHub Actions guide
  says to; `releases/latest` is not used. The three steps may fail without stopping the job and
  a last step turns it red, the same shape as the plugin branch: a missing registry entry must
  not undo a release. The first run was the merge of the PR that added the steps (#445): it listed 3.4.3, a
  version released before they existed. Test: `test_mcp_registry_manifest_tracks_the_package_version`.

