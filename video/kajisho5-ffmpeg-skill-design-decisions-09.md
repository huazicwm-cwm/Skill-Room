# ffmpeg-skill design decisions 09 of 24

Verbatim sections moved 2026-12-16 from `kajisho5__ffmpeg-skill/docs/design-decisions.md` when that file was curated into a short index; wording, code pointers and test names are unchanged. Sections, in order: 2.18 — results carry the VDC paper's co-reported items; 2.19.0 — filler words in Korean, Chinese, Russian, Dutch, Polish and Turkish; 2.20 — a length or a silence is checked against a yardstick the tool did not make; 2.21.1 — a stream that ends early or decodes nothing fails the check; 2.22 — silence.py says where it cut, and where to listen; 2.23 — check.py --content's flashes and first-frame rows; 2.24 — join.py --copy and cut.py --remove; 2.24 — output identity and check.py --compare; 2.24 — export.py --max-mb; Incomplete indexed input stops a media write (#470); 2.24 — export.py --repair; 3.1.5 — both streams on one clock (#409).

## 2.18 — results carry the VDC paper's co-reported items

- **A missing stream is a failed check, not a note.** The paper's seeded-defect run found that
  `cut.py` measured duration and start skew but not the output's stream composition, so an MPEG-TS
  cut that lost its whole video said `verified: true` (#367). The expected composition comes from
  the input's own probe and the tool's arguments (provenance `input_premeasurement`): a stream the
  input had and the operation was not told to drop must be there. `cut.py`, `join.py` and
  `export.py` check it through `emit(expect_streams=...)`. A missing stream fails the step rather
  than adding a warning, because the paper's three escapes all happened under a `verified: true`
  that the consumer believed. Code: `emit.stream_inventory_step()`. Test:
  `test_a_cut_that_loses_its_video_is_not_verified`, which seeds the defect and runs an unseeded
  control.
- **A failed step says its cause is unresolved.** A failed check asserts that one of the
  artifact, the reference, the measuring instrument or the expected value's provenance is wrong.
  No tool knows which yet, so every `ok: false` step carries `attribution: unresolved` unless the
  tool sets one. Re-running on an unresolved failure can destroy the evidence, so a caller should
  not.
- **`unverified` is a fixed list per tool, beside `emit()`.** The properties a tool does not
  measure are a property of the tool, not of the run, so they are a table (`UNVERIFIED`) that
  `emit()` attaches and the contract republishes as `unverified_properties`. A table outside
  `emit()` could drift from what the results say. The list names what a caller might assume was
  checked (caption placement, lip sync, the look of a grade), not everything in the world.
- **One true-peak tolerance, 0.1 dB.** The three tools used 0.1, 0.05 and 0.0 dB, so "verified"
  meant a different scale in each, and export could fail a file check passed. 0.1 dB is
  `loudness.py`'s existing margin: two loudnorm passes on the same encode differ by about that
  much. A tighter rule would fail files on measurement noise and send `loudness.py` round its
  re-encode loop for nothing. Code: `_platforms.TP_TOLERANCE_DB`. Test:
  `test_one_true_peak_tolerance_is_applied_and_reported`.

## 2.19.0 — filler words in Korean, Chinese, Russian, Dutch, Polish and Turkish

- **The new lists hold disfluencies only.** `ko` is 음/어/에/흠 and their doubled forms; `zh` is
  嗯/呃/唔 and their doubled forms; `ru`, `nl`, `pl` and `tr` are the hesitation sounds of each
  language. Words that are fillers as often as they are content stay out of the defaults and are
  named as discourse markers for `--filler-extra`, the same line `like` and `tipo` already sit
  behind: 그/저/뭐/이제 (저 is also "I"), 那个/这个/就是, ну/типа, şey/yani. `额` is a common
  filler spelling in Chinese chat, but it is also an ordinary character (金额, 额外), so it is in
  neither list. The lists are seeds with no measured accuracy, like the 1.17 ones (P2-11). Code:
  `FILLER_WORDS`, `FILLER_DISCOURSE_MARKERS`. Test:
  `test_every_new_language_list_holds_disfluencies_only`.
- **A filler may span several engine tokens, and in an unspaced script it needs a word boundary
  on each side.** Whisper splits Chinese, Japanese and Thai into tokens, not words: its own
  vocabulary turns えーと into えー + と and 金额 into 金 + 额. Before 2.19 only a single token
  could match, so the `ja` list's えーと and えっと never matched and えー was cut with と left
  behind. Now a run of up to `FILLER_MAX_TOKENS` tokens that joins to a listed word is that word,
  and the longest run wins. Matching runs of tokens can also join the middle of a real word
  (あの + 人 is "that person"), so in those scripts a run is cut only when punctuation, a pause of
  `FILLER_BOUNDARY_GAP` (0.1 s), the transcript's edge or a spaced-script word sits on each side.
  A filler spoken straight into the next word with no pause is kept: a missed "um" costs less than
  a cut word. Spaced languages keep the old whole-word rule, and a two-word marker such as
  `you know` now matches too; `--help` offered it, but it could never match one engine word. Code:
  `filler_spans()`, `_unspaced_script()`. Tests:
  `test_a_filler_split_across_whisper_tokens_is_one_word`,
  `test_an_unspaced_filler_needs_a_word_boundary_on_each_side`,
  `test_a_two_word_discourse_marker_added_with_filler_extra_matches`.
- **whisper.cpp tokens in an unspaced script are not glued.** whisper.cpp marks a word start with a
  leading space, so in Japanese or Chinese every token "continued" the one before and a whole
  segment became one word, which no filler could match. Between two whole characters of such a
  script the tokens now stay apart, as openai-whisper and faster-whisper split them. A token that
  is part of a character (U+FFFD) is still glued. Code: `_words_from_whisper_cpp_json()`. Test:
  `test_whisper_cpp_json_becomes_word_timings`.
- **Traditional Chinese is a font choice, not a script.** Simplified and Traditional Chinese share
  most code points but draw some differently, so the characters cannot tell them apart; only the
  caller's `--lang` can. `zh-TW`, `zh-HK`, `zh-MO`, `zh-Hant` and `yue` look the font up under
  `zh-hant` while the script stays `zh`, so line breaking and `doctor`'s `fonts.scripts` are
  unchanged. A machine with no Traditional face draws with the Simplified one and records
  `font_variant_missing` rather than refusing: the characters are there, in the other form, and a
  caption in a slightly different glyph form is a delivery where a refusal is not. Code:
  `fonts.font_key()`, `HANT_TAGS`. Test: `TraditionalChineseFontTests`.

## 2.20 — a length or a silence is checked against a yardstick the tool did not make

- **export.py holds the written length to the preset's maximum, as check.py does.** The paper's
  baseline experiment shipped a 90.10 s Reels file under `verified: true` while `check.py` failed it.
  The step measures the container's duration with no tolerance, because that is the number and the
  rule `check.py` applies. Any other margin would bring back two verdicts on one file. The source of
  the extra 0.1 s, `loudness.py` lengthening the sound, is fixed too, but the step does not depend on
  that fix. Code: `export.py`. Test: `test_export_measures_the_length_its_preset_promises`. Since #485
  `check.py` reports the table's length limit as guidance (WARN), so the two no longer give the same
  severity: the export step verifies the trim `export.py` itself made, with the same number and no
  tolerance, and stays a failing step.
- **loudness.py trims the sound to the input's length.** loudnorm's last block and the AAC encoder
  made the output run 0.015 s long on 6 s and 0.1 s on 90 s. A levels pass should change no timing,
  so `atrim=duration=` keeps the input's audio length, counted from the first sample. `end=` is a
  timestamp, and it cut the tail off sound that starts late. atrim follows loudnorm directly: an
  `aresample` between the two fails channel-layout negotiation on FFmpeg 5.1. A `duration` step
  allows one AAC frame of difference, at least 0.03 s. Test:
  `test_a_levels_pass_keeps_the_input_length_and_says_so`.
- **join.py reports the clips' total beside the joined length, and does not fail on the
  difference.** The expected length comes from the transition the join applied (provenance
  `input_premeasurement`), so on its own it cannot show that a fade took time out of the material:
  15 s of clips played as 14 s. The shortening is what a fade does, so it is not a failure. It is
  reported (`inputs_duration`, `transition_shortening`, a note) so the caller can hold it against
  the user's own expectation. Test: `test_join_reports_the_clips_total_next_to_the_joined_length`.
- **silence.py labels each removed span `digital` or `below_threshold`, and removes both as
  before.** Quiet sound under `--threshold` is what the user asked to remove, so the cut is
  unchanged. Reporting room tone and digital silence as the same "silence" hid that the cut took
  audible material, so each span is labelled. A span is digital when at least 99% of it sits at or
  below -90 dBFS, measured by one more silencedetect pass. That is near the 16-bit dither floor and
  far below any speech. Test: `test_silence_says_which_removed_spans_were_digital_silence`.

## 2.21.1 — a stream that ends early or decodes nothing fails the check

- **The streams check counts streams, compares where they end, and decodes both ends.** 2.18's
  `streams` step only asked whether a video and an audio stream were there. A report on X described
  a filename with a space that lost 40 s of sound with no error, and the container's length could
  not show that, because it is the longest stream's. `stream_lengths` compares where the picture and
  the sound end. It allows the gap the inputs already had (summed over join's clips) plus 0.25 s, so
  a source whose sound is shorter by design is not a failure. It compares ends, not lengths: a
  stream that only starts late is the start skew that cut.py reports in a note and does not fail
  (2.8.0, above). `decode` decodes the first and last second of every kept stream. A header can list a
  stream whose payload no decoder accepts, and only reading the payload shows that. The tail read
  starts 10 s earlier, because an MPEG-TS seek can land past the last keyframe. A length that cannot
  be read fails the step, as in 2.20. Code: `emit.stream_lengths_step()`, `emit.decode_step()`.
  Test: `test_a_damaged_ts_cut_names_the_stream_that_broke`, which writes three damaged files over
  a real cut's output (video removed, sound cut to 0.8 s, payload zeroed) and runs an undamaged
  control.
- **A TS stream copy that wrote no video is redone as a re-encode, not only reported.** The
  defect behind #367 is not random: the TS demuxer does not seek back to a keyframe as the MP4 one
  does, so a copy whose window holds no video keyframe writes no video packets, and ffmpeg exits
  0. The tool can tell which streams are missing and has a correct route, so it re-encodes that
  segment (`reencode_reason: stream_lost`), as it already does when a copy fails or lands past
  `--tolerance`. Test: the control in `test_a_damaged_ts_cut_names_the_stream_that_broke`, whose
  TS source has one keyframe at 0.
- **A printed command is quoted for a shell by an allow-list.** ffmpeg always receives an argv
  list (no shell, pinned by `test_every_tool_help_and_no_shell_paths`). The printed `commands`,
  though, are meant to be pasted and run again, and a deny-list of characters missed the backtick,
  a leading `#` and `~`, and `!`. Any argument outside `[A-Za-z0-9_@%+=:,./-]` is single-quoted now.
  Test: `test_printed_commands_run_unchanged_in_a_posix_shell`, which runs the quoted line in `sh`.

## 2.22 — silence.py says where it cut, and where to listen

- **A cut near sound is a warning, not a failed check.** `cut_points` measures the RMS 50 ms
  either side of every cut on the source, and `cut_warnings` lists those within 10 dB of
  `--threshold` (`CUT_SOUND_MARGIN_DB`). Room tone sits well below the threshold; a breath or a
  word's weak tail sits just under it. A level is not a judgement of speech: a quiet word and a
  loud breath can read the same, and a cut the user asked for at -25 dB is still what they asked
  for. So `verified` is unchanged, the warning says where to listen, and `removed_span_content`
  stays in `unverified`. Filler-word cuts sit in sound by design and are measured but not
  flagged. Code: `silence.cut_levels()`. Test:
  `test_silence_reports_the_level_at_every_cut_and_warns_near_speech`, where the default
  threshold cuts in digital silence (no warning) and -25 dB cuts into a -29 dB tail (a warning).
  The level is the loudest channel, not a mono mix (antiphase stereo would read as silence);
  `filler` is set per edge, so a filler merged into a silence leaves the silence's other edge
  checked; a decode that fails gives `cut_points: null` and `cut_levels_unmeasured`, never a
  silent reading. The `--timemap` file is checked up front (path, existing file) and written
  only after the cut: a map beside a refused or failed encode would describe media never made.
  Test: `test_silence_time_map_and_cut_levels_hold_at_the_edges`.
- **No second padding flag; `--margin` goes from 0.15 s to 0.2 s.** A request asked for
  100-300 ms of padding around cuts, with a safe default. `--margin` is that setting already, and
  `--speech-aware` keeps breaths inside a sentence. A `--padding` alias would be a second name for
  one setting in the contract and every surface that lists flags, so the docs point at `--margin`.
  The default moves to 0.2 s, still inside the asked range: weak word endings were the complaint,
  and 50 ms more air per side costs a little tightness, which `--margin 0.15` gives back. A
  template that sets its own margin (`templates/podcast.json`, 0.15) keeps it. Test: the default
  check in `test_silence_reports_the_level_at_every_cut_and_warns_near_speech`.
- **`--timemap` is an artifact, like `--edl`.** It is written beside the cut and not under
  `--dry-run`. Its output times are the sums of the ranges the render holds: with a picture, each
  kept range with its bounds moved to the nearest frame time (the bounds the re-cut is given,
  #409), with sound alone the kept range as asked. Tests:
  `test_silence_writes_a_map_from_source_to_output_times`,
  `test_silence_keeps_sync_and_its_time_map_over_many_ranges`.

## 2.23 — check.py --content's flashes and first-frame rows

- **A flash is one frame unlike both neighbours that match each other, and it only WARNs.** The
  rule is a step of at least 12/255 mean luma into the frame and out of it (on 64x36 grey
  frames, where moving footage stays at a few units and a cut moves tens), with the frames on
  either side within a quarter of the smaller step of each other. The return test is what
  separates a flash from fast motion: a whip pan steps as far on every frame, but its frames
  never come back, and with the test switched off it reported 58 flashes in 6 s. A hard cut steps once,
  and a cut away and back holds more than one frame; neither is a flash. A camera flash in the
  footage or a deliberate strobe is real, which is why the row never FAILs and its fix says
  so. Code: `_common.probe.detect_flashes()`. Test:
  `test_check_content_flashes_and_first_frame_rows`.
- **The flash pass reduces each frame to three numbers inside ffmpeg.** `tblend` gives
  |f[n] - f[n-1]|; two `tmix` branches with weights -1 0 1 and 1 0 -1 give the two clipped
  halves of f[n] - f[n-2], whose sum is its absolute value; each is averaged to one 16-bit
  pixel. Piping the frames themselves through Python would cost memory in proportion to the
  running time; this costs 6 bytes a frame. It is a separate video-only pass, because its
  output is raw data on stdout while the main pass is parsed from stderr. Raw frames carry no
  timestamps, so a flash is found by frame index; its time is that frame's own presentation
  time, read from the stream's packet timestamps (sorted, the hidden pre-roll before the
  stream's start dropped; no decode), measured from the container start as `look.py --at`
  seeks, so a timestamp gap before the flash is counted. Without timestamps it is index /
  average rate plus the video's lead, marked `~`, and `frame N` without a rate either. A video
  that decodes no frame, or a flash pass that fails, is "could not measure", not 0 flashes.
  Attached pictures (cover art) are skipped (`V`, not `v`), as probe skips them.
- **`first frame` and `flashes` are `kind: judgement`.** Neither has a mechanical fix: a fade
  from black or a strobe can be the edit. A first frame that does not decode is a WARN
  ("could not measure"), not a missing row.
- **A flat first frame WARNs; a dark one does not by itself.** Flat means a luma spread under
  4/255 at 64x36: a black lead-in, a solid colour. Darkness alone is not the test, because a
  dark shot is still a picture. A fade from black is often the edit, so the row is a WARN whose
  fix starts with "a fade from black is a choice", for the destinations where autoplay or the
  preview shows frame 0. Code: `_common.probe.first_frame_stats()`. Same test.
## 2.24 — join.py --copy and cut.py --remove

- **`--copy` is opt-in, and a mismatch is refused rather than re-encoded.** A join that
  re-encoded by default and copied when it could would change what an existing call does, which
  the stability promise allows only for a defect; and a caller who asked for a copy and got a
  re-encode would learn it only from `mode`. So `--copy` either copies or refuses, naming each
  clip that differs and how. The comparison is cut.py's `--segments` one
  (`_common.probe.stream_signature()` / `signatures_match()`, moved there so both use it), on
  the first video and the first audio stream, which are the streams the join maps. Test:
  `test_join_copy_joins_matching_clips_and_refuses_a_mismatch`.
- **What a matching signature does not catch is checked too.** An MP4 edit list that
  hides pre-roll frames (packets flagged discard in the first 300): the concat demuxer ignores
  edit lists, so a copy join would show them. Picture and sound that end more than 50 ms apart
  at either end of a clip (each stream's start, and its start plus its length): the demuxer starts the next clip where this one's container ends, so the shorter
  stream leaves a held frame or a hole in the sound there. And the result itself: its video
  packet count against the clips' total, and its video length against their summed length
  (within 50 ms per clip plus a frame), measured on a file beside the output that is renamed
  into place only when both hold. Same test.
- **Clips must lay out their streams alike.** The concat demuxer maps each clip's packets by
  stream index into the first clip's layout, so a cover picture stored between the video and the
  sound in one clip would put that clip's sound on another stream. A different stream count or
  order is refused before the signatures are compared. Same test.
- **`cut.py --remove` is `--segments` written the other way.** It builds the keep list and
  hands it to the same code, so a removal is cut, joined, declicked and verified exactly as the
  equivalent `--segments` would be. Overlaps merge and the ranges are clamped to the file; a
  leftover shorter than one frame (10 ms without a frame rate) is not a piece anyone asked to
  keep, and to a video output neither is one that holds less than one frame of the picture (#462
  A51, below). A range may start before 0 (it is clamped like the end). `--snap beats` is refused with
  it: a snapped edge of what is kept could move into a range the caller asked to drop, and the
  flag's promise is that those ranges are gone. Test: `test_cut_remove_keeps_the_rest`.

## 2.24 — output identity and check.py --compare

- **An output is identified by size and modification time, not a hash.** The point is to tell
  the file a run wrote from whatever sits at the path later (an older file a failed `--overwrite`
  run left, a file another run replaced). Size plus `mtime_ns` changes on any rewrite and costs
  one `stat`; a sha256 of an hour-long master costs seconds and proves nothing more for that
  purpose. Code: `_common.emit.file_identity()`. Test:
  `test_check_expect_identity_ties_the_check_to_one_write`.
- **`--expect-identity` is a FAIL, not a WARN.** The row exists for the case where the file is
  not the one the caller believes it is checking; passing the other rows on that file would be
  the false success the flag is there to stop. Without the flag check.py grades the path as
  before and only reports `input_identity`. Same test.
- **`--compare` pairs frames in decode order and reports, it does not align.** SSIM and PSNR are
  ffmpeg's own filters in one pass. Those filters pair by timestamp, so both pictures are re-timed
  to their frame index first (`setpts=N`): a shifted or irregular timestamp cannot meet the wrong
  reference frame. A dropped or added frame shifts every later pair, so a different frame count
  (from `nb_frames`, or counted from the packets when a container does not state it) is named in
  `notes` rather than hidden. Frames of another size are not compared at all (WARN, "not compared"): scaling one of
  them first would measure the scaler. The WARN line is a mean SSIM of 0.98, where differences
  start to be visible on ordinary footage; the worst frame and its time say where to look
  (`look.py --compare`), the time read as the flashes row reads it (that frame's presentation
  time, `~` index / rate without one). Cover art is not the picture compared (`V`, not `v`). Code: `_common.probe.compare_pictures()`. Test:
  `test_check_compare_measures_against_a_reference`.

## 2.24 — export.py --max-mb

- **A size limit is a two-pass x264 encode at a computed bitrate, then measured.** The budget is
  97% of MB MiB (the rest is the container's overhead), less the preset's own audio bitrate, over
  the running time the export keeps (the preset's maximum when it trims). One pass at that bitrate
  misses on content whose complexity changes; two passes are what x264 offers for a size. The
  size is still measured, because x264's rate control is a target, not a bound: an overshoot is a
  `file_size` verification failure and a `size_over_limit` warning, not a silent pass. Test:
  `test_export_max_mb_fits_the_size`.
- **What it cannot do honestly is refused.** Another encoder (the HEVC, AV1, ProRes, GIF and copy
  presets; VideoToolbox under `--hw`, which has no two-pass mode), `--crf` (a quality, not a
  size), a source with no duration, and a budget that leaves under 100 kb/s for the picture. A
  size that small makes an unwatchable file the user did not ask for, so the refusal says the
  bitrate it would have been. Same test.

## Incomplete indexed input stops a media write (#470)

- A media command through `runner.run()` fails with `kind: ffmpeg`, reason `input_incomplete`,
  when the demuxer says `File ended prematurely` (including 6.1's positional suffix) or MOV/MP4's
  offset-specific `partial file`, even if the child exits 0. The failure names the command's
  inputs and the matched diagnostic, keeps the raw return code, removes the attempt's output,
  and happens before output promotion or stream fallback. Captured and progress runs share the
  completion step. `TruncatedInputTests` generates indexed MKV and faststart MP4 files, cuts
  their payloads, and checks both paths, an existing output, clean inputs, short trims and VFR.
  Classification uses the matched diagnostic, not the displayed input names; other failures
  redact known input/output names containing error markers in filename contexts before classification, without
  changing the displayed stderr. `TruncatedInputTests` covers a misleading filename on both
  paths, genuine diagnostics equal to a basename, and an explicit request context, which every
  attempt forwards to the failure report.
- This is not a duration comparison or a general corruption refusal. Short/sparse streams,
  stills, VFR and requested trims do not become invalid because of their lengths. A TS prefix
  ending at a clean packet/PES boundary can look exactly like a legitimate shorter recording:
  no diagnostic and no longer advertised duration, so truncation is undetectable without an
  external expectation. Generic decoder corruption stays outside this matcher.
- Explicit copy repair (`-err_detect ignore_err`) keeps its salvage behavior, and
  `run_analysis(check=False)` still measures damage without this refusal. Repair accepts these
  indexed truncated fixtures and writes their available media as an editable copy, but cannot
  restore missing media. The hint offers this salvage path when the recording's index survives.
  A missing `moov` is still unreadable even with repair.

## 2.24 — export.py --repair

- **Repair is a flag on the copy preset, not a tool.** It is a remux with three input flags
  (`-fflags +genpts+discardcorrupt -err_detect ignore_err`) and `-avoid_negative_ts make_zero`:
  the copy preset with different demuxing, so a new tool would add a name without adding a job.
  A re-encoding preset already decodes past damage, so `--repair` with one is refused as
  meaningless. Test: `test_export_repair_counts_damage_before_and_after`.
- **It is measured by what a decoder says, before and after.** One full decode of each file at
  `-v warning`, lines about timestamps counted apart from the rest. The verification step is
  judged on timestamp warnings only, the part a remux rewrites, and fails when the output has more
  than the input. Decode errors are reported before and after but not compared: they are log
  lines, and the same damaged frame logs a different number of them demuxed from TS than from MP4
  (one run of this test logged 51 before and 53 after on a remux that dropped nothing it should
  have kept). Errors that remain are named (`repair_incomplete`) with the way out (a re-encoding
  preset). On a TS file with 40 bytes of video payload overwritten (never a TS header or table, so
  every ffmpeg version still opens it): 99 decode-error lines before, 100 after, no timestamp
  warnings either side. Same test.

## 3.1.5 — both streams on one clock (#409)

ffmpeg shifts every stream of an input by one constant, so a filter graph sees a sound that starts
0.3 s after its picture at 0.3. Every item below had rebased a stream to its own first sample
(`PTS-STARTPTS`), or cut each stream on its own grid, and lost that offset while reporting
`verified: true`. Each now does what `cut.py --segments --accurate` does ("Both streams of a segment
shift by one constant", above): both streams cut on the same bounds, shifted by the same constant,
and a late sound padded with silence (`aresample=async=1:first_pts=0`), through the helpers in
`_common/decision.py` (`stream_starts`, `frame_rate`, `grid_at_or_after`, `av_trim`,
`av_clip_length`). Each was measured with a one-frame flash and a 40 ms beep at the same instant.

- **`silence.py` renders through `cut.py`'s re-cut, without its declick fade.** The one-pass
  select/ametadata graph rounded every kept range twice, the picture to whole frames and the sound
  to whole AAC frames, so the errors added up: 150 ms over 21 ranges of a 61 s source, and the
  `--timemap` with them; its `asetpts=N/SR` moved a late sound 280 ms early. `cut.join_from_source`
  is exact on both and handles the late sound, the 32-input limit and the chunking, so the tool
  calls it rather than a second copy. Each kept bound first moves to the nearest frame time (a
  measured bound sits microseconds off a frame, and the re-cut's "first frame at or after" would
  then drop that frame), so a range holds whole frames between its bounds; the old `between()` kept
  both boundary frames, one frame more per range (7.1 s where 7.0 s was kept). The joins sit in the `--margin` the tool keeps, so `DECLICK_S` is 0 for it, as 2.17.2
  decided. `keep`, `kept_duration`, `removed_seconds` and `--edl` report those rendered ranges too,
  an EDL frame time written down to the millisecond so `cut.py --segments` re-cuts the same frame
  (#416 review). Code: `silence.main()`, `silence.rendered_ranges()`. Tests:
  `test_silence_keeps_sync_and_its_time_map_over_many_ranges`,
  `test_silence_keeps_a_late_sound_where_it_was`, `test_silence_reports_and_exports_the_ranges_it_renders`.
- **`decode_pcm_mono` pads a sound that starts late, so its samples are on the file's clock.**
  `sync.py` measured a track 0.3 s late at +2.279 s for +2.000 s, `--replace-audio` placed it 270 ms
  late, and `multicam.py --audio` rebased the chosen camera's sound to its first sample. The decode
  now ends in `aresample=async=1:first_pts=0` for every caller (scenes.py's envelopes and cut.py's
  beat grid included, which were off the same way); `sync.py`'s writes and `multicam.py`'s audio
  chain place the sound on its own file's clock before they delay it. Code:
  `_common/probe.py` `decode_pcm_mono`, `sync.main()`, `multicam.main()`. Test:
  `test_a_late_sound_is_measured_and_placed_on_its_files_clock`.
- **`freeze.py` and `speedramp.py` cut on frame times and shift both streams together.** The head
  starts at the first frame and every boundary is the first frame at or after the asked time; sound
  before the first frame is dropped, as in a join. `freeze` was off by +279 ms (late sound) and
  -100 ms (late picture); `speedramp` by +570 ms at 0.5x, the factor scaling the offset. Code:
  `freeze.main()`, `speedramp.main()`. Tests: `test_freeze_keeps_a_late_sound_and_a_late_picture_in_sync`,
  `test_speedramp_keeps_a_late_sound_in_sync`.
- **`join.py` and `broll.py --audio b|mix` shift the sound by the picture's start.** #338 started
  each clip's picture at 0, and the sound was rebased on its own, so a sound 0.3 s late joined
  279 ms early; `broll` did the same with B's sound. A clip's length (`clip_length`, now
  `av_clip_length`) counts where its sound ends from the first frame, so a late sound that runs past
  the picture is not cut. Code: `join.clip_length()`, `join.main()`, `broll.main()`. Tests:
  `test_join_keeps_a_late_sound_where_it_was`, `test_broll_b_audio_keeps_a_late_sound_in_sync`.
- **`reverse.py` reverses both streams about one end, a frame time.** Each stream was reversed about
  its own end: a sound 0.6 s longer than its picture came out 396 ms off. Both now start at the
  first frame and end at the first frame time at or after the clip's length, the last frame held
  and the sound padded. The end is a frame time because a stream copy's stated video length can
  run past its last frame (7.517 s for frames that end at 7.5), which would leave the picture's end
  a fraction of a frame from the sound's; such a clip gains one held frame. The reversed sound is
  retimed by its samples (`asetpts=N/SR/TB`). Code: `reverse.main()`. Test:
  `test_reverse_turns_both_streams_about_one_end`.
- **`loop.py` repeats through the concat demuxer, not `-stream_loop`.** `-stream_loop` takes a
  repeat's length from its streams' spans, leaving out the last video frame when there is sound, so
  with a late sound each repeat lost a frame and the sound slid (795 of 810 frames, 43-51 ms). A
  concat list naming the file once per repeat places each repeat at the file's duration. The concat
  demuxer counts an MP4's hidden AAC priming into its start (-21 ms) where the MP4 demuxer does not,
  and a frame-rate time base rounded the picture's 21 ms move to 33 ms, so the first frame's place
  on the list's clock is measured (`concat_first_frame`, one ffprobe) and both streams shift by it;
  `min_hard_comp=0.001` fills a late sound's gap at every repeat, however short. Code:
  `loop.main()`. Test: `test_loop_keeps_a_late_sound_in_sync_on_every_repeat`.

