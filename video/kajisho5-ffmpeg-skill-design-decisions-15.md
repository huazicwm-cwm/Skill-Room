# ffmpeg-skill design decisions 15 of 24

Verbatim sections moved 2026-12-16 from `kajisho5__ffmpeg-skill/docs/design-decisions.md` when that file was curated into a short index; wording, code pointers and test names are unchanged. Sections, in order: After 3.8.11 — a window, a start or a length on the frame or the sample it names (#470's open items); After 3.8.12 — audit #462: where cut.py, the smart cut and silence.py cut; After 3.8.12 — issue #459: audio, sync, multicam, scenes and waveform.

## After 3.8.11 — a window, a start or a length on the frame or the sample it names (#470's open items)

- **A window on the picture is bounded half a frame from the frames it selects.** `overlay.py
  --start/--end`, `graphics.py`'s windows and `broll.py`'s cutaway wrote `between(t,{:.3f},{:.3f})`.
  At 30000/1001 frame 37 starts at 1.2345667 s, which `{:.3f}` writes as 1.235, past it, and `t`
  is a double that is not always the number the text reads as (the frame at 1.4 s of a 25 fps MP4
  is not `<= 1.400`). `window_expr(start, end, meta)` writes the bounds half a frame before the
  first frame at or after `start` and half a frame after the last frame at or before `end`, on the
  grid `grid_at_or_after()` counts on (`half_open` for an end that is the next window's start:
  the countdown's digits). A window of frames 37-67 (`--start 1.2345666 --end 2.2356666`) is on
  37-67; the text drawn by `drawtext` was on 38-67 and 31-59 for 31-60. With no grid (a dry run's
  pending input, a picture probe() suspects of a variable rate) the millisecond text stays. The
  bounds change for a window in whole milliseconds as well (`between(t,1.980000,8.020000)` for
  `--start 2 --end 8` at 25 fps): written at the frame's own time the text was the one that could
  go either way.
- **An overlay's window is in the layer's position, not in `enable`.** overlay's `enable` is
  evaluated on each frame either input hands over, the layer's next frame included, so a still
  looped at 25 fps or a 25 fps `--video` over a 30000/1001 picture was drawn on frames 36, 38-65
  and 67 for 37-67 (FFmpeg 6.1.1). `windowed_overlay_x(x, window)` writes `x='if(WINDOW,X,-w)'`,
  evaluated once per output frame with the main picture's `t`: the layer is off the picture
  outside the window. `overlay.py --image/--video` and every `graphics.py` layer (`overlay`
  boxes, the lower-third bar, the progress bar) are written this way; `drawtext` and `drawbox`
  see the main picture's frames only and keep `enable`. A fade's `alpha` keeps its millisecond:
  a fade-in is at 0 on its first frame either way. Not changed: `_common/emoji.py`'s PNG windows
  follow the cue of the line libass draws (`caption.py`, `graphics.py`'s ASS route), whose times
  are libass's own; bounding the PNG alone would split it from its line. Not measured.
- **`broll.py`'s cutaway is whole frames of the A-roll, and its sound starts with them.** The
  window is the A-roll's frames from its first at or after `--at` to the last before `--at` plus
  the length; B is cut from its first frame at or after `--from`, half a frame of its own early,
  for that many frames, and put on the A-roll's exact rate (`fps=30000/1001`, not `fps=29.97`).
  `--at 1.2345666 --from 1.2345666 --duration 1.0343666` at 30000/1001 was on frames 38-67
  showing B's 39-68 and is on 37-67 showing 37-67. B's last frame is held (`eof_action=repeat`)
  and the position takes it off: with `eof_action=pass` the last frame depended on where B's end
  fell against the window, and a window between two frames gained or lost one (`--at 0.5
  --duration 0.5` at 25 fps was 13 frames, 12 now, the frames that start in [0.5, 1.0)). This
  replaces the 3.8.3 entry's "delays a cutaway's sound by `--at`": the picture never started at
  an `--at` between two frames, the next frame did, and the sound ran ahead of it (`--at 1.001`
  at 25 fps: sound from 1.001 s, picture from 1.04 s). The sound is delayed by the window's first
  frame now (`adelay=1040|1040`), as both streams of a clip shift by one constant (#409); an
  `--at` on a frame writes the delay it did. A cutaway in which no frame of the A-roll starts
  (`--at 1.01 --duration 0.02` at 25 fps) is refused as `kind: input`: it would show nothing.
  Without a grid for the A-roll: the old text.
- **`broll.py --audio b` mutes the A-roll per sample.** `volume=0:enable='between(t,...)'` is
  evaluated once per audio frame: a window of samples 48000-95999 was muted over 48128-96255
  (1024-sample frames). `aeval='val(ch)*not(between(t,LO,HI))'` is evaluated per sample on the
  A-roll's clock, the bounds half a sample outside the window's first and last sample, and B's
  layer is padded or cut to the same count, so the A-roll is muted exactly where B sounds.
- **`fit.py --method trim` without sound counts frames.** It kept `-t {:.3f}`: 37 frames of a
  30000/1001 source were written as 38 under `-t 1.235`, and `--duration 1.0014` as 30 for 31
  under `-t 1.001`. `picture_output_t()` keeps the millisecond when it keeps the same frames as
  the target and writes half a frame before the first frame left out when it does not (`-t
  1.217883`). Not from the centre (the output's clock starts at the seek, between two frames) and
  not with `--fps`: the millisecond stays there. `--method speed` without sound is a sibling not
  changed: its retimed picture is regridded by the output's own frame-rate handling, which reads
  the graph's frame rate, and FFmpeg 7.0 changed what a `setpts` leaves of it
  (`frame_durations`); 6.1.1 writes 38 frames for a 37-frame target (3 s to 1.2345666 s at
  30000/1001), and 7.1 and 8 were not measured.
- **An SMPTE time at an NTSC rate is counted at the exact rate.** `parse_time()` divided the
  frame count by `fps` as probe() reports it, 29.97: `00:00:01:07` was 1.2345679 s, 1.2
  microseconds past frame 37, and a start read from it was the frame after. `ntsc_rate()` reads
  23.976, 29.97, 47.952, 59.94 and 119.88 (probe()'s three decimals, or an `@29.97` suffix) as
  N * 1000 / 1001, as `timeline.exact_rate()` does; every other rate is used as it is. Every tool
  that takes a time through `time_arg()` reads it so.
- **`fit.py --method speed` leaves a retimed track at the length `atempo` gives it.** Its output
  is laid down in windows placed by the content and comes out short or long (3 s of bursts to
  1.23425 s: 58368 samples for 59244; to 2.0 s: 95360 for 96000; a sine: 59232 for 59244;
  FFmpeg 6.1.1). Following the `atempo` chain with `conform_to_length(target, rate)` in `-af`,
  as `audio.py` does in its graph, ended the track on the sample on 6.1.1, 7.1 and 9.0.2 and
  never ended on FFmpeg 8.0.1 (`atempo=...,aformat,apad=whole_len=N,atrim=end_sample=N,atrim=end=T`
  with `-t`: every such run in CI was killed at the 1800 s limit, #514). It is not shipped; the
  3.8.3 behaviour stays and the item stays open on #470. `audio.py --tempo` is a different graph
  (the same chain inside `-filter_complex`, after `amix`) and ends on 8.0.1: see "After 4.19.0".
- **`sync.py --trim-second` delays to the sample.** The 3.8.3 entry kept `adelay=<ms>` because
  "its `-af` reaches every audio track the second file has". That sentence is wrong: the command
  maps the default selection, or with several streams the probed picture and sound
  (`default_selection_maps`), so one track is written, the one `sec_sr` is the rate of (a second
  file with a 48 kHz and a 44.1 kHz track: one 48 kHz track written, before and after). With
  `--fine-ms 0.25` an offset of 0.2343 s started the sound at sample 11232; it is
  `aformat=sample_rates=48000,adelay=11246S:all=1` now (`silence_filter`). At the default
  `--fine-ms 1` without `--fix-drift` the command is the one it was. Not changed: the picture's
  `tpad=start_duration={:.4f}` is whole frames; the sound is placed on the offset measured
  against the reference, and moving it to the frame would undo that alignment.
- **A silence ahead of a clip is as long as the frames put ahead of its picture.** `pad.py
  --start` and `freeze.py --at 0 --mode insert` delayed the sound by the amount asked, which the
  3.8.1 entry counted in samples, while `tpad` puts whole frames ahead of the picture: `--start
  0.23425` at 25 fps is 6 frames (0.240 s) of picture and was 0.23425 s of silence, the clip's
  sound 5.75 ms ahead of its picture; `--start 0.05` at 30 fps was 2 frames and 0.050 s.
  `tpad_length(seconds, meta)` is the length tpad makes of the `{:.3f}` text it is given (the
  nearest frame count, a half rounding up), and the sound is delayed by it: 11520 samples for
  the 0.23425 s, `adelay=240:all=1`, and `--start 1.001` is 25 frames and `adelay=1000:all=1`.
  `pad.py` says so in a note when the two differ. The silence after a clip (`--end`, `freeze.py`'s
  hold at the end) moves nothing and is the amount asked, counted as the 3.8.1 entry says. No
  rate (a dry run's pending input) or a variable one: the amount asked.
- **`loop.py` fills the gap a long sound leaves at each repeat on the clip's rate.** A repeat is
  as long as the file, so where the sound outlasts the picture the next repeat starts after a
  gap, and what stood in it was left to the output's frame-rate handling: FFmpeg 6.1.1 repeated
  the last frame and showed the next repeat's first frame twice, from 1.20 s where its sound
  starts at 1.23425 s (a 1 s 25 fps clip with 1.23425 s of sound); FFmpeg 7.1 and 8 held the
  last frame (50 packets for 6.1's 56; seen in CI). The graph now ends on `fps=<clip's rate>`
  when the file outlasts the picture by more than half a frame: the last frame is repeated in the
  graph and each later repeat's frames sit on the grid once (its first on 1.24 s). `fps` rounds
  to the nearest tick, so a repeat's first frame is within half a frame of its sound on either
  side (1.20 s for sound at 1.21 s); rounding up would never be early and could be a whole frame
  late, and half a frame is the bound the other time tools hold. The number of
  frames is then the graph's, not the FFmpeg version's default; that is measured on 6.1.1 only,
  and 7.1 and 8 are expected, not seen, to write the same 56. A clip whose repeats meet, a
  `--crossfade` repeat and a variable-rate source (conformed by `-fps_mode cfr -r`) write the
  command they did.
  All of it measured on FFmpeg 6.1.1 only. Code: `decision.window_expr()`,
  `decision.windowed_overlay_x()`, `decision.ntsc_rate()`, `decision.tpad_length()`,
  `fit.picture_output_t()`. Tests: `test_a_window_or_a_length_on_a_frame_time_keeps_that_frame`,
  `test_a_start_a_gate_or_a_retimed_length_is_written_to_the_sample`,
  `test_a_loop_whose_sound_outlasts_its_picture_repeats_the_last_frame_on_the_grid`.
## After 3.8.12 — audit #462: where cut.py, the smart cut and silence.py cut

Eleven items of the 2026-11 audit of `cut.py`, `_smartcut.py` and `silence.py` that were still real
on 3.8.5 (A50 and A52 are fixed in their own change). Each was reproduced on FFmpeg 6.1.1 first.

- **A silence with no speech on one side keeps no margin on that side (A40).** A silence that starts
  where the sound starts is removed from the file's start, and one that runs to where the sound ends
  is removed to the file's end. `--margin` is air kept beside speech. At the file's edges it kept a
  piece of dead air of its own (`keep [0, 0.2]` before the first word) with a jump cut after it.
  FFmpeg 6.1 closes a silence that runs to the end at the file's end (`silence_end: 7.50933` for a
  7.5 s file), so the `inf` end the code tested for never came. "Where the sound starts and ends" is
  the audio stream's start and its start plus its own length, within `SOUND_EDGE` (50 ms):
  silencedetect closes a silence at its last decoded block, and an AAC stream's stated start sits a
  priming frame off its samples; a sound shorter than that before a leading silence (or after a
  trailing one) is no word to keep air beside. Code: `silence.inside_margin()`, `silence.sound_span()`. Test:
  `test_silence_keeps_no_margin_where_there_is_no_speech`.
- **An EDL is written once the cut it describes exists (A41).** This is the `--timemap` rule
  ("written only after the cut", 2.22). It now holds for `silence.py --edl`, `scenes.py --highlights
  --edl` (after its `--sheet`) and `multicam.py --edl`/`--write-project` (after the render). Before,
  a refused run (an existing `-o`, `-o` the input, nothing kept, an existing `--sheet`) left an EDL
  of media never made, and the corrected retry was refused for that EDL. `--list` writes it as
  before. The path checks still run up front (`guard_sidecar`), so a dry run predicts them. Test:
  `test_silence_writes_its_cut_lists_only_once_the_media_exists`.
- **The level at each cut is read on the file's clock (A42).** `cut_levels()` decoded the sound to
  PCM from its first sample and read each window at `t x rate`. A sound 0.5 s late was read 0.5 s
  after every cut, giving -24 dB at a cut in digital silence. The decode ends in
  `aresample=async=1:first_pts=0`, as `decode_pcm_mono` does ("both streams on one clock", above).
  It was the one PCM decode indexed by time that did not; the others (`decode_pcm_mono`,
  `caption.py`'s level read) already pad. Test: `test_silence_measures_each_cut_on_the_files_clock`.
- **A kept bound never lies before the file's start (A43).** `rendered_ranges()` moves each bound
  to the nearest frame time, on the grid that runs from the picture's first frame. With a picture
  that starts 0.29 s after its sound, the nearest grid point to 0 was -0.011. A bound that rounds
  below 0 now takes the first grid point at or after 0 (0.022), which is where `cut.py`'s re-cut
  starts that range anyway (`grid_at_or_after`). So `keep`, `--edl` and `--timemap` agree with the
  render, and `cut.py --segments` takes the EDL. Test:
  `test_silence_never_keeps_a_range_before_the_files_start`.
- **`--list` and `--filler-list` take the picture from the `-o` they are given (A48).** A list
  writes no media, and the picture test read that media path as none, so with an audio `-o` it
  reported frame-snapped ranges (1.2, 1.833) that the audio run cuts at 1.213 and 1.817. Test:
  `test_silence_list_for_an_audio_output_reports_the_ranges_the_audio_run_cuts`.
- **`--max-cuts` counts removal ranges, refuses only a render, and gives a reason that holds
  (A49).** The help says removal ranges, and the check counted keep
  ranges. One pause (two kept pieces) was refused at `--max-cuts 1`. It also refused `--list`,
  which is how a caller sees what the limit is about. Its reason was the one-graph filter's size,
  which the chunked re-cut (#409) no longer has. The flag stays, with its default of 400, as a
  guard against an edit chopped by a `--threshold` that catches speech. The count is
  `time_map()["removed"]` (a lead-in and a tail count as cuts too), checked before the render and
  under `--dry-run`. Test: `test_silence_max_cuts_counts_the_removal_ranges_and_never_refuses_a_list`.
- **The time map's documentation says what #409 made it (A47).** `docs/contract.md` and
  `references/scripts.md` still said the map advanced by millisecond-rounded bounds and drifted over
  many cuts. Since #409 it is the sum of the rendered ranges' exact lengths (2.22's `--timemap`
  entry, above). Documentation only.
- **`--smart` copies the last GOP of a cut that runs to the end of the video (A44).** The copy
  stopped at the last keyframe and re-encoded the GOP after it as a tail (30 frames of a cut from
  1.5 s of a 4 s source). The module docstring says that part is left out, and a GOP that ends with
  the video is whole. Code: `_smartcut.plan_segment()`. Test:
  `test_smart_cut_to_the_end_copies_the_last_gop`.
- **A Matroska smart cut is checked against Matroska's time base (A45).** A `.mkv` output always
  reads 1/1000 (the muxer's millisecond timestamps), and the check compared it with an MP4 source's
  1/15360. Every such cut fell back, and only after it had been built and verified. The frame-grid,
  packet and decode checks are what show a join gone wrong. The time base check is there to see
  the MP4 time scale `execute()` sets. Code: `_smartcut.expected_time_base()`. Test:
  `test_smart_cut_into_matroska_from_an_mp4_source`.
- **A single-range audio extraction pads a late sound from 0 (A46).** `cut.py --start 0 --end 2 -o
  part.wav` of a source whose sound starts 0.355 s after its picture wrote 1.645 s with the sound
  moved earlier. `--segments ... --accurate` already kept the offset. The re-encode of one range to
  an audio output ends in `aresample=async=1:first_pts=0` instead of `asetpts=PTS-STARTPTS`.
  Not covered: a stream copy of the sound (`-o part.m4a` without `--accurate`) still starts at its
  first packet (`make_zero`). A copy cannot add silence, and leaving the timestamp in place
  (measured without `make_zero`) did not give a decoder a leading gap either. Since #515 the
  result says so (the "After 3.8.20" section). Test:
  `test_an_audio_extraction_keeps_a_late_sounds_offset`.
- **`--remove` does not keep a leftover with no picture (A51).** `--remove 1-6` of a 6 s picture
  with 6.3 s of sound left 6.0-6.3, which was then refused as "segment 6.000-6.300s is shorter than
  one frame", a segment the caller never gave. A cut keeps a picture in every segment, so a
  leftover that holds less than one frame of the picture (sound before its first frame or after its
  last) is left out to a video output, and a note names it. A removal that leaves only such
  sound is refused (`kind: input`) with the way out (an audio `-o`). To an audio output the sound is
  kept, as before. `silence.py` is not changed by this: its last range past the picture is a
  range of the render, which ends the picture there as the source does. Code:
  `cut.keep_ranges_after_removing()`. Test: `test_remove_drops_a_leftover_with_no_picture_and_says_so`.
## After 3.8.12 — issue #459: audio, sync, multicam, scenes and waveform

- **`audio.py --duck-amount` is the depth in dB, made with a gate, not a compressor.** A
  compressor's gain reduction is how far its key rises over the threshold times `1 - 1/ratio`, so
  no ratio gives a stated depth: the ratio `max(2, amount/3)` used through 3.8.8 ducked 0 and 3
  the same 9.7 dB on the test's speech and 60 by 18. The bed is now split: one copy goes through
  `sidechaingate` keyed by the speech (`ratio=9000:range=0:knee=1`: all of the bed above the threshold,
  none below; agate's default soft knee of 2.82843 opened it only about 2 dB over the threshold,
  so a key 1.5 dB over it left the bed unducked), that copy is scaled by `-(1 - 10^(-amount/20))` and added to the other, which
  leaves `10^(-amount/20)` of the bed under speech and all of it in the pauses (measured: 3, 12
  and 30 dB asked, 3.0, 12.0 and 30.1 written). The key gets `dcshift=shift=0.000001` (-120 dBFS):
  agate's detector starts at zero and leaves the gate open while the key is exact zeros, so a
  voice track that begins with digital silence ducked the bed until its first word. The
  threshold, attack and release keep their meaning (the gate opens at the threshold over
  `--duck-attack` and closes over `--duck-release`); the result's `duck.ratio` is the gate's 9000,
  and `amount_db` is the depth. The default command line moved: the "unchanged to the byte" the
  1.13 test pinned was a compressor string, and it now pins the gate's. Code: `audio.duck_graph()`.
  Test: `test_duck_amount_is_the_depth_in_db`, `test_audio_duck_parameters_reach_the_sidechain_filter`,
  `test_a_key_just_over_the_duck_threshold_ducks_the_bed`.
- **A limiter runs on what is delivered.** With `--music` or `--effects`, `--limit` and `--voice
  strong`'s `alimiter` move from the main track to the mix, ahead of the fades and the conform; a
  limiter on the voice let the beds added after it pass the ceiling (`--limit-ceiling -6` wrote 0
  dBFS). The ducking key is the voice before that limiter, which only lowers peaks above the
  ceiling. Without a bed the chain is the one it was. What is limited is the mix before it is
  encoded: a lossy encoder after the limiter can peak over the ceiling in the written file (the
  test writes PCM), and `loudness.py` is the tool that measures and holds a written file's peak. Code: `audio.py` (`post_limit`). Test:
  `test_a_limiter_is_the_ceiling_of_the_mix_it_delivers`.
- **A dynamics knee is 0..18.06 dB.** The filters take a linear knee of 1..8 (default 2.82843); the
  flag converts dB to linear and accepted 1..8 *dB* (linear 1.12..2.51), so nothing from 2.51 up to
  ffmpeg's own default could be asked for. The range is widened to the filter's, in dB, rounded
  down to 18.06 so the linear value stays inside 8; a value that ran before still writes the same
  knee. The help's defaults are ffmpeg's, converted (threshold -18.06, range -24.26, knee 9.03).
  Test: `test_dynamics_help_gives_the_filters_own_defaults_in_the_flags_unit`.
- **`--bitrate` (`loudness.py --audio-bitrate`) given for an audio output replaces that
  extension's own setting; `.wav`/`.flac` refuse it.** `.mp3`'s `-q:a 0` becomes `-b:a`, CBR at
  the rate asked; libopus and libvorbis keep their VBR around it. Not given, every extension keeps
  the setting it had. `loudness.py`'s unpinned `.m4a`/`.aac` starts at the 256k it was always
  written at and reports it (`audio_bitrate_used` said 192k), so its overshoot retry is 320k
  only; a pinned rate is reported for `.mp3`/`.ogg`/`.opus` too, which had no
  `audio_bitrate_used`. Code: `decision.audio_codec_for()`. Test: `test_bitrate_reaches_the_codec_of_an_audio_output`.
- **A filter graph over 100,000 characters (8,000 on Windows) reaches ffmpeg in a file.** Linux
  refuses one argument over 128 KiB and Windows a command line over 32,767 characters; a graph
  built per item (`scenes.py --sheet`'s select, ~50 characters a scene) crossed it between 2,400 and
  3,000 scenes and raised OSError with no JSON. `run()` and `run_analysis()` write the graph to a temp
  file and pass `-/filter_complex`, `-/filter:v` ... on FFmpeg 7.0 and later and
  `-filter_complex_script`, `-filter_script:v` ... before it, removing the file afterwards; the
  command a run records and prints keeps the graph inline. Only the 6.1 spelling was run here.
  Code: `runner.long_filters_in_files()`. Test: `test_scenes_sheet_of_thousands_of_scenes_is_written`.
- **`scenes.py --sheet` has no expression that grows with the scene count.** One `select` summing a
  term a scene reached FFmpeg in the file above and 7.1 and later refused it at 3,000 scenes
  (ENOMEM from the expression parser; 6.1 took 30,000, flat or nested). The scenes are dealt
  round-robin to `split` branches of at most 64 terms (`SHEET_SELECT_TERMS`), each summed as a
  balanced tree (6 nested levels), and `interleave` merges the branches' thumbnails in time order;
  dealt round-robin, the branches stay level and interleave holds about one thumbnail a branch.
  Only 6.1 was run here: that 7.1+ takes 64-term expressions is unverified until CI. Code:
  `scenes.sheet_graph()`. Test: `test_scenes_sheet_select_expressions_do_not_grow_with_the_scene_count`.
- **`decode_pcm_mono()` returns an `array('f')`.** Four bytes a sample instead of a Python
  float's ~32, and every value is the double the list held (an s16 sample over 32768 is exact in
  a float32). It is still the whole decode in memory, now about 0.3 GB an hour at scenes.py's
  22.05 kHz (twice that while the decode is converted); streaming the envelope instead is a
  larger change and was not made. Test: `test_decoded_pcm_takes_a_few_bytes_a_sample`.
- **`sync.py`'s confidence penalises the best other peak.** The runner-up is the highest local
  maximum more than five steps from the winner; the running "previous best" it was took the
  winner's own neighbour, so an exact match read 0.59 and a tie 0.50. A file against itself or a
  shifted copy now reads above 0.95 on the test's bursts; a tie stays at most 0.5 (the formula,
  `min(1, 0.5 + margin)`, is unchanged). The benchmark sentences in references/scripts.md and
  README ("misses flagged below 0.3", "4 of 5 misses flagged") were measured with the old
  runner-up and could not be re-run here (no corpus); both now say so. Test:
  `test_sync_confidence_tells_an_exact_match_from_a_tie`.
- **`multicam.py --switch` ranges that overlap are refused** (`kind: input`) rather than merged or
  resolved by order: which camera a caller meant for the overlap is theirs to say. Ranges that
  touch run. **`--fix-drift` retimes the picture** with `setpts=(PTS-STARTPTS)/ratio`, as
  `sync.py --trim-second` does; `--write-project`'s clip of a retimed camera carries the ratio as
  `speed`, the per-clip rate render.py plays a clip at (fit to its length / speed), so the
  project's clips last what the direct render's do; a camera that is not retimed (camera 0, a
  fallback to it, a ratio of 1) carries no `speed`, as render.py skips 1. Tests: `test_multicam_switch_ranges_that_overlap_are_refused`,
  `test_multicam_fix_drift_retimes_the_picture_with_the_sound`.
- **A `scenes.py --highlights` range lies inside its scene.** Its window starts at the scene's
  start or on the 0.5 s grid after it and ends by the scene's end, and is written to the
  hundredth rounded inward (3.333 is 3.34, not 3.33). A grid point before the cut was a candidate
  and opened up to 0.5 s early. Test: `test_scenes_highlight_never_opens_before_its_scene`.
- **The beat grid's refit is held on a `--beat-range` bound, not discarded.** A fit a hair past the
  bound (90 BPM under 60-90) kept the step-rounded interval (89.76 BPM, 80 ms off by 30 s); the
  tempo still cannot leave the range, and a fit more than an eighth of the interval away is
  still discarded. Shared by `cut.py --snap beats`. Code: `decision._refine_grid()`. Test:
  `test_scenes_beats_keep_their_refit_on_a_range_bound`.
- **`waveform.py` of an audio input writes `<name>_waveform.mp4` by default**, and `-o` with an
  audio extension is refused (`kind: input`): the output always has a picture. Other tools keep an
  audio input's extension, which is right for them (cut, silence, loudness, audio write sound),
  except where a `.wma` input's would be encoded into, refused since #517 ("After 3.9.2"): name `-o`;
  the tools that always write a picture refuse an audio-only input. Test:
  `test_waveform_of_an_audio_input_is_a_video_by_default`.
