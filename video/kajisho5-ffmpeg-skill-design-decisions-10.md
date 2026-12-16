# ffmpeg-skill design decisions 10 of 24

Verbatim sections moved 2026-12-16 from `kajisho5__ffmpeg-skill/docs/design-decisions.md` when that file was curated into a short index; wording, code pointers and test names are unchanged. Sections, in order: 3.1.5 — square pixels, and the geometry audit (#411); 3.1.7 — the same mechanisms, where the earlier fixes did not reach (#414); 3.1.8 — earlier fixes, where they had not reached (#415); After 3.1.8 — delivery masters (#417–#423, review of #430).

## 3.1.5 — square pixels, and the geometry audit (#411)

- **A tool that sizes, crops, places or draws on the picture works on square pixels at the
  display aspect; a tool that only re-encodes keeps the stored size and its SAR.** DV, HDV and
  XDCAM 1440x1080, and DVD store non-square pixels (`sample_aspect_ratio`, which `probe.py` now
  reports). Every scaling tool used to fit the stored size as if its pixels were square and then
  `setsar=1`, so the picture came out squashed, and caption / overlay / graphics drew glyphs the
  player then stretched 1.78x. Of the two consistent answers (normalise, or carry the SAR through
  every graph), normalising is the one a filter graph can keep: `overlay`, `xstack`, `hstack`,
  `concat`, `drawtext` and libass all place in stored pixels, so carrying the SAR would mean
  correcting every coordinate and every font size in every tool. So the picture is scaled to
  square pixels first, keeping its height (1440x1080 at 4:3 is 1920x1080; 720x480 at 8:9 is
  640x480; the width rounds to even), and every size, rectangle and margin is in that frame --
  the frame `look.py` shows and `cropdetect.py` measures, so `crop.py --x/--y/--width/--height`
  and `redact.py` rectangles mean what a reader of the sheet sees. A tool that does not touch
  geometry (`cut`, `color`, `denoise`, `pad`, `freeze`, `export --no-scale`, a stream copy) keeps
  the stored size: the encoder writes the SAR through and the player shows it right. The scale is
  said once in `notes` ("stores non-square pixels (SAR 16:9): its 360x360 picture was scaled to
  640x360 square pixels"). Code: `_common.probe.display_size()`, `square_pixels()`,
  `square_pixels_note()`, used by fit, export, crop, join, broll, multicam, insert, sequence,
  grid, look, scenes --sheet, caption, overlay, graphics, redact, proxy, cropdetect, straighten,
  waveform --image and render's timeline frame. Tests: `GeometryAuditTests` (test_editing.py),
  `GeometryAuditPictureTests.test_text_tools_draw_on_square_pixels`,
  `test_grid_squares_a_non_square_pixel_cell`, `GeometryAuditAnalysisTests.test_look_shows_a_non_square_pixel_source_at_its_display_aspect`,
  `GeometryAuditDeliveryTests`.
- **An EXIF-rotated still is sized as ffmpeg shows it, upright.** FFmpeg 6.1 already reads the
  JPEG Orientation tag into the decoded frame's display matrix and autorotates on decode, but
  `-show_streams` has no rotation for it, so `insert.py` cropped a landscape window out of a
  portrait photo. `probe()` reads the first decoded frame's rotation for a still (an image2 or
  `*_pipe` demuxer: one extra ffprobe of one frame) and reports it as `rotation`, so every tool's
  existing rotation handling applies; the picture itself is left to ffmpeg's autorotate, exactly
  as for a phone video (2.10.7). Code: `_common.probe._still_rotation()`. Test:
  `test_insert_turns_an_exif_rotated_still_upright`.
- **`overlay.py --text` wraps a line wider than the frame, and says so.** drawtext never wraps;
  graphics.py and caption.py break text with the shared phrase wrapper, and overlay now does too,
  between the side margins (an explicit `x,y` position counts from x) at `--font-size`, with
  `slice_overlong`. Text that fits is unchanged; a wrapped run says "wrapped to N lines" in
  `notes`, since the width is the averaged advance table's estimate. graphics.py's `title`,
  `lower-third`, `chapter` and `bug` now go through its `wrapped()` as `sticker`, `hook` and `meme`
  already did, and the lower-third bar widens (up to the margins) to the widest wrapped line.
  Tests: `test_overlay_text_wraps_to_the_frame`, `test_graphics_title_wraps_a_long_title_and_subtitle`,
  `test_graphics_lower_third_wraps_inside_the_margins_and_widens_its_bar`,
  `test_graphics_chapter_chip_wraps_between_the_margins`.
- **A grid label is drawn with a font that covers its own script, and a label wider than its
  cell is shortened from the end with an ellipsis.** The label is right-aligned, so a long one
  used to lose its start off the cell's left edge; the start is the part that tells takes apart.
  `font_used` is the first label's choice; labels that needed different fonts are named in a
  note. Thai is drawn by drawtext here (a filename label on a comparison artefact, not a
  delivery), so its marks are not shaped. Tests: `test_grid_keeps_the_start_of_a_long_label`,
  `test_grid_label_font_covers_its_script`.
- **`freeze.py --at T` holds the frame shown at T** (the first frame whose time is at or after
  T), not the frame before it, so a freeze on a cut holds the new shot. The held frame is a segment
  of its own, cloned (`tpad`) before its `setpts`, as `reverse.py`'s held last frame is: from FFmpeg
  7.0 `setpts` leaves the frame rate unknown and frame durations 0, so a clone after it lands on
  one timestamp and is dropped. The held frame is taken as the first frame after the cut's
  half-frame tolerance (`trim=end_frame=1`), not a one-frame window, so a variable-frame-rate gap
  at the cut still yields one; with no frame at or after T (no `--at`: the clip's end) `--mode
  insert` holds the last frame as `--mode extend` does. Tests:
  `test_freeze_at_holds_the_frame_shown_at_that_time`, `test_freeze_without_at_holds_the_last_frame`,
  `test_freeze_holds_a_frame_on_a_variable_frame_rate_gap`.
- **hh:mm:ss:ff still counts from the file's first frame, not from a start timecode** (the time
  grammar above is unchanged). When a four-part time reads past the end of a source that carries
  a start timecode, the refusal's `hint` says so and names the frame from the file's start that
  the source timecode is. A time in another input than the first (a B-roll's `--from`, an
  overlay layer's `--place` range) is judged against that input's own timecode and length
  (`time_arg(..., source=meta)`). Code: `_common.decision._remember_smpte_hint()`, `emit.die()`.
  Tests: `test_a_smpte_time_past_the_end_of_a_timecoded_source_names_its_start_timecode`,
  `test_the_smpte_hint_names_the_timecode_of_the_input_the_time_is_in`.
- **look.py's contact sheet reads its stamps off the file's own timestamps** (`-copyts
  -start_at_zero`), not pts plus the seek: an input `-ss` resets an MPEG-TS's timestamps
  differently from an MP4's, and the sheet of a TS was stamped one seek late. `scenes.py --sheet`
  picks each scene's first frame by its time, not by start x average fps as a frame number,
  which named another frame on a variable-frame-rate source. `look.py --compare` letterboxes both
  pictures into boxes as tall as the taller one instead of stretching the first to the second's
  size. Tests: `test_contact_sheet_stamps_count_from_the_file_start_on_mpeg_ts`,
  `test_scenes_sheet_picks_each_scene_start_by_time_on_vfr`, `test_compare_keeps_each_pictures_aspect`.
- **broll.py scales an odd-sized A-roll to even up front** (`odd_dimensions_scaled_even`, the
  runner's code): the runner's even-scale retry reaches a `-vf` only, and broll's
  `filter_complex` failed unclassified. Test:
  `test_broll_scales_an_odd_sized_a_roll_to_even_and_records_it`.
- **Wrapping measures width; height is said, not fitted** (#416 review). `overlay.py --text` and
  `graphics.py --template title` wrap to the width and do not shrink the font to the height: a
  block that comes out taller than the frame, or text placed too near an edge to wrap at all, is
  drawn as asked and named in `notes` (the size is the caller's choice; the estimate is the
  averaged advance table's). Tests: `test_overlay_text_says_when_it_still_does_not_fit`,
  `test_graphics_title_says_when_the_wrapped_block_is_taller_than_the_frame`.
- **`straighten.py --fit crop` scales by |cos| + max(W/H, H/W) |sin|** of the displayed frame: the
  window turned back by the angle must fit the scaled frame on both axes; |cos| + |sin| is a
  square's factor and left two corners black on 16:9 (#416 review). The output is the displayed
  frame's own size (to even), with square pixels: the scale is rounded up to even so it still
  covers the window, where `trunc(iw/s/2)*2` after `scale=iw*s` lost 2 px on each axis (audit
  A235). Tests: `test_straighten_crop_fit_covers_all_four_corners_of_a_wide_frame`,
  `test_straighten_crop_writes_the_source_size_with_square_pixels`.
- **`loop.py` has no repeat cap** (#416 review): the concat list costs one ~100-byte line per
  repeat against an output that costs a whole clip per repeat, so any count whose list strains
  memory asks for an encode that fills the disk first; `-stream_loop` had no cap either.

## 3.1.7 — the same mechanisms, where the earlier fixes did not reach (#414)

- **`silence.py --margin` is kept around silences only, not around filler spans.** A filler cut is
  the word plus `--filler-pad`; taking 0.2 s off each side as well turned every word narrower than
  2 x `--margin` inside out (overlapping keep ranges, kept longer than the input, the word still
  there and reported as removed). The margin is applied to each silence before the merge
  (`inside_margin`), and a silence too narrow to hold two margins removes nothing. Code:
  `silence.inside_margin()`, `silence.keep_ranges()`. Tests:
  `test_filler_margin_does_not_swallow_a_short_filler`,
  `test_a_silence_narrower_than_two_margins_removes_nothing`.
- **A transcript is on the file's clock.** The speech engine's 16 kHz WAV (and `--karaoke`'s
  word-energy decode) pads a sound that starts late (`aresample=async=1:first_pts=0`), as
  `decode_pcm_mono` does since #409, so cue and word times count from the file's start. A Whisper
  transcript with no text is `no_speech` for `--filler` as for `caption.py`; one with text and no
  word timings is still a build without them. Code: `asr.engine_wav()`,
  `asr._whisper_heard_nothing()`. Tests: `FakeWhisperCppTests`,
  `test_word_timings_from_silence_are_no_speech_not_a_build_without_them`.
- **An exported timeline counts source positions from each source's start timecode, at its own
  rate.** Project times still count from the file's first frame (the time grammar is unchanged);
  the export adds the source's start timecode, so a conform finds the frames: EDL source
  timecodes are the clip's own frames from its timecode (drop-frame labels, `;`, where the source's
  timecode is drop-frame; the record side stays `FCM: NON-DROP FRAME`), the FCPXML asset `start`
  is that timecode and OTIO's `available_range` starts there. An `out` past a source's end ends
  at it, with a note, because the render's `cut.py` clamps it; an `in` at or past the end is
  refused as `cut.py` refuses it. A chapter `metadata.py` would refuse (at or past the end, or not
  after the one before) is refused, which is what "Neither path accepts a time the other refuses"
  already said. A music bed's own timecode is not read (an audio file rarely carries one). A
  start timecode the source's rate cannot have (frame 29 at 25 fps, a frame drop-frame counting
  skips) is read as none, as `probe()` skips a malformed tag, and the EDL `M2` speed is in the
  clip's own frames per second, the rate its source labels count in. Code: `timeline.build()`,
  `timeline.start_tc_frames()`, `timeline._tc_label()`. Tests:
  `test_the_source_start_timecode_is_carried_into_every_format`,
  `test_a_start_timecode_that_does_not_exist_at_the_source_rate_is_not_read`,
  `test_edl_source_timecodes_are_at_each_clips_own_rate`,
  `test_a_clip_out_past_the_media_end_ends_at_the_media_end`,
  `test_a_chapter_metadata_py_refuses_is_refused_not_dropped`.
- **caption.py rewrites a caller's SRT only when ffmpeg would read it differently.** ffmpeg's SRT
  demuxer requires hours and reads the milliseconds field as an integer (`,5` is 5 ms), where
  `parse_srt()` accepts `mm:ss,ms` and reads `,5` as 500 ms. A file whose every timing line is
  `hh:mm:ss[,.]mmm` reads the same to both and is still given to ffmpeg as it is (no side file for
  a BOM, CRLF or a period separator); any other goes as the `_adjusted.srt` copy the tool writes
  (an extra `--mode mux` track as `_trackN.srt`). Always writing the copy would add a side file to
  every run for files both readers agree on. A timing line written in digits other than 0-9 is
  not rewritten but refused (#765, the section "After 4.20.1" below). Code:
  `caption.srt_timings_shared_grammar()`. Test: `test_caption_hands_ffmpeg_the_cues_it_read`.
- **`--mode mux` keeps every existing subtitle track, converted where the container needs it.**
  The rule is export.py's (#380), now `_common.runner.subtitle_codec_for()`, plus WebVTT for
  `.webm`; an EIA-608 track converts as text does (kept as it is in `.mov`, which holds c608). A track no conversion fits (a bitmap track in MPEG-4 or WebM) and a WebM mux of a
  picture or sound WebM cannot hold are refused up front as `kind: input`; a mux never drops a
  track the caller did not ask to drop. Test:
  `test_caption_mux_converts_an_existing_track_for_the_container`.
- **An explicit `--font` on Windows is looked up in the family table first**
  (`WINDOWS_FONTS` and `WINDOWS_LATIN_FONTS`), then by file-name prefix: Windows installs most
  families under file names that do not start with the family's name. Code:
  `fonts.windows_family_files()`. Test: `WindowsFamilyResolutionTests`.

## 3.1.8 — earlier fixes, where they had not reached (#415)

- **A file a child tool of this run wrote is this run's own.** render.py's export stage is a child
  process, so the delivery it wrote was not in render's `STATE.written`, and the chapters stage's
  `place_output()` over it was refused as `output_exists`, after a dry run that said completed (the
  test helper adds `--overwrite` to every render.py call, which hid it). render.py now records each
  stage's output (`remember_written()`), as run() records its own ffmpeg outputs. Code:
  `render.sh()`, `_common.runner.remember_written()`. Test:
  `Issue415Tests.test_render_export_then_chapters_delivers_on_a_fresh_path_without_overwrite`.
- **metadata.py writes an MPEG-4 file faststart.** #279 left the stream copy without `+faststart`
  on the reasoning that adding it would move the moov atom. That does not hold: a stream copy into
  the MPEG-4 family writes the index after the media unless told otherwise, so the copy moved the
  index of a faststart input (render's export, then its chapters stage) to the end. Now every MP4
  write is faststart. Code: `metadata.main()`. Test: `Issue415Tests.test_metadata_writes_a_faststart_mp4`.
- **A `.webm` source's default output name is `.mp4`.** The re-encoding tools write x264/x265/AV1
  video and AAC sound, which WebM does not take, so `clip_loudnorm.webm` failed in the muxer after a
  dry run that said completed. Of the two consistent answers (an `.mp4` default, or VP9/Opus encodes
  for a WebM target), the default name is one line in `default_output()` and changes no encoder. A
  caller who names `-o x.webm` got the muxer's refusal, which came only after the encode had
  started, as `kind: ffmpeg` with "Nothing was written into output file", and a dry run said
  completed (#488: every re-encoding tool, swept). Since #488 such a command is refused before
  anything runs, dry runs included (`kind: input`, reason `output_container_codecs`, the encoders
  named in `details`), by the one check every ffmpeg command passes (`runner._check_container_codecs`);
  the encoders are still not switched to VP9/Opus for a WebM name. A stream copy is still left to
  the muxer, since what it copies is not in the command. The same check refuses an `.mxf` output of
  the tools' libx264/AAC encode (#736): MXF takes PCM sound only ("not supported by the bitstream
  filter 'pcm_rechunk'"), and with PCM the write succeeds but stores the default line's B-frame
  H.264 without its reorder (ffprobe reads the frame pts as `0,3,2,4,1,...`, a decode of a 38-frame
  file warns of non monotonic dts and gives 37 frames; #754 corrected the wording, which said the
  muxer rejected the dts), so the encoders are not switched to PCM for an `.mxf` name (nothing
  here writes MPEG-2 or DNxHD); the hint names `.mov` (`--codec prores`) and `.mkv`. A stream copy
  (`cut.py` without `--accurate`, `metadata.py`) still writes MXF. Not done, and the way to do it
  if MXF from a re-encode is wanted: one entry in the container table that encodes PCM at 48 kHz,
  passes `-bf 0` to libx264 and refuses HEVC/AV1 and the frame rates MXF does not list, with a test
  that reads the file back and checks the frame count and monotonic pts, not only the codec.
  The same check refuses an `.avi`, `.wmv` or `.asf` output of the H.264/HEVC encoders (#754):
  those containers store no presentation time, so the B-frame line reads back with none (ffprobe's
  pts is N/A for every frame). The write succeeds and a straight decode gives every frame in order,
  but a reader that seeks gets nothing: `ffmpeg -ss 0` of a 320x240 clip decodes no picture from
  the AVI and the ASF alike (from a 160x90 ASF it decodes all of them; an AVI's HEVC decodes none
  even without a seek, ProRes in ASF none either). That is what the decode step of `cut --accurate`
  and `export` reported as undecodable: not a false negative, a file a seeking reader cannot play;
  the other tools' AVIs had the same video and said verified: true (`cut`, `loop` and `loudness`
  false for other steps), because their checks do not decode after a seek. A stream copy
  of B-frame video from another container is refused there too (`loudness.py` copied an MP4's
  H.264 into `.avi`, whose header then gave the sound 3.093 s for 3.0), by its `has_b_frames`;
  a copy from the same container keeps what it had. `-bf 0` for an AVI name would make the
  encode right, as for MXF above, and is not done for the same reason: the encoder line is not
  switched by the output's name. FLV keeps its pts, but a seek to the start of the same B-frame
  line fails there too; it is refused by the same table since #762 (After 4.18.0, below).
  An `.avi`/`.wmv` source keeps its extension in a default output name (`NO_DEFAULT_ENCODE_EXT`
  holds `.webm` only), so a re-encode of one with no `-o` is refused with the hint rather than
  renamed: a stream copy of WMV video into an `.mp4` default would fail in the muxer instead.
  An `.mpg`/`.mpeg` output of the tools' AAC line is refused by the same table (#754's sweep): the
  MPEG-PS muxer takes MP1/MP2/MP3, AC-3, DTS and DVD PCM sound only ("Unsupported audio codec"),
  so every re-encoding tool failed `kind: ffmpeg` after the encode started and a dry run said
  completed. A stream copy of AAC into it is left to the muxer, as for the others. metadata.py and `export.py --preset
  copy`, stream copies, keep the source's extension. Code: `_common.decision.default_output()`, `NO_DEFAULT_ENCODE_EXT`,
  `_common.runner._CONTAINER_ENCODERS`, `_copies_reordered_video()`. Tests:
  `Issue415Tests.test_a_webm_source_gets_an_mp4_default_output_that_the_run_writes`,
  `test_a_webm_output_of_an_h264_encode_is_refused_before_ffmpeg_runs`,
  `test_an_avi_or_asf_output_of_b_frame_video_is_refused_before_ffmpeg_runs`.
- **`waveform.py --title/--srt/--text --dry-run` says its text sizes are placeholders.** The title
  and captions are drawn by graphics.py and caption.py on the visualisation render, which a dry run
  does not write, so their planned font size and motion offset are 0 (the real run's are measured
  from the WxH render). A note says so; a plan does not invent the numbers. Code: `waveform.main()`.
  Test: `Issue415Tests.test_waveform_title_dry_run_says_its_planned_sizes_are_placeholders`.
- **batch.py: an item's intermediates live in a directory of its own and go with it.** The step
  files were `<work>/<stem>_step<i>.<ext>` and never removed, so `clip.mp4` and `clip.mov` in one
  serial batch refused each other's, and any later run that processed an item again was refused on
  the file an earlier run left. Each item now gets a new directory under the work directory
  (`<index>-<random>`, holding `step<i>.<ext>`; serial and `--jobs` alike; 1.17's flat serial layout is gone),
  removed with its contents when the item ends however it ends. Code: `batch.main()`
  `item_work()`/`run_item()`. Tests: `Issue415Tests.test_batch_items_own_their_intermediates`,
  `Issue415Tests.test_batch_a_stem_near_the_name_limit_still_runs` (no stem in either name, so a
  stem whose input and output names fit in 255 bytes fits here too).
- **batch.py: a step without `{out}` passes its input on, and the last file written is
  delivered.** A recipe ending in `check.py` marked the item `ok` with an output nothing wrote; its
  cache entry then missed (`output_missing`) on every run. A step that names no `{out}` writes
  nothing, so the next step reads what it read, and when the last step writes nothing the last
  written file is moved to the item's output (under the same `--overwrite` rule). A recipe in which
  no step names `{out}` (a QC pass: `check.py` or `probe.py` over a folder) is a legitimate batch
  that writes nothing: its rows carry `written: false` (`output` stays the final-path string: a
  `--json` key never changes type within a major), a note says so, `ok` follows the steps' exit
  codes, its cache entries claim no file (so a rerun is served, not missed as `output_missing`),
  and the final-name collision check does not apply. The delivered intermediate keeps its own
  extension (`.mp4` for a video source) unless the recipe sets `ext`: a `.webm` source's `fit.py`
  step writes MP4, which named `clip_out.webm` would be mislabelled. The move into place holds the
  output lock every tool's write holds, and a move across filesystems copies beside the final path
  and renames, so a failed copy never truncates the file it replaces. A `--dry-run` refuses an
  existing final path there as the real run would, and `check.py --dry-run` on a file an earlier
  dry-run step would write grades nothing (`checks: []`, a note) instead of dividing by its 0 height. Code: `batch.step_writes()`,
  `batch.writes_nothing()`, `batch.deliver()`, `batch.cached_output_changed()`. Tests:
  `Issue415Tests.test_batch_delivers_the_last_written_file_when_the_last_step_writes_none`,
  `Issue415Tests.test_batch_a_recipe_that_writes_nothing_reports_no_output`,
  `Issue415Tests.test_batch_a_delivered_intermediate_keeps_its_container_extension`,
  `Issue415Tests.test_batch_delivery_holds_the_output_lock`,
  `Issue415Tests.test_batch_delivery_across_filesystems_never_truncates_the_output`,
  `Issue415Tests.test_batch_dry_run_refuses_an_existing_output_a_read_only_last_step_would_deliver_to`.
- **batch.py's final-name collision check ignores case.** `Clip_out.mp4` and `clip_out.mp4` are
  one file on macOS's and Windows' default filesystems; the check refuses them on every platform,
  so a recipe that works on Linux does not overwrite an item on a Mac. Test:
  `Issue415Tests.test_batch_final_names_that_differ_only_in_case_collide`.
- **No fallback retries after a classified ffmpeg failure.** #389 stopped
  `run_keeping_subtitles()` from encoding again after a full disk, a missing encoder or filter or an
  unreadable input; export's own subtitle/data ladder, `color.py --retag`'s copy-then-re-encode
  (and its keep-then-drop re-encode), `cut.py`'s copy-then-re-encode and copy-concat-then-re-cut and
  `sync.py`'s copy paths still did, blaming the subtitles or the copy. They now stop with the first
  attempt's error (`fail_if_classified()`). Code: `_common.runner.fail_if_classified()`. Test:
  `Issue415Tests.test_a_classified_failure_is_not_retried_by_a_copy_or_stream_fallback`.
- **A stop after the deliverable is written says the file is kept, and keeps the child's exit
  code.** export.py `--normalize` and render.py's chapters and check stages run on a delivery
  already on disk; a timeout or Ctrl-C there said "nothing was written" while the file stayed (and
  a retry was refused as `output_exists`). The message now names the file, says it is kept without
  the step that was stopped, and the document carries it as `output`; the file is kept rather than
  removed because with `--overwrite` it has already replaced the caller's. export.py's
  `--normalize` failure exits with the loudness child's code (124, 130/143), as render.py and
  waveform.py already did. export.py counts its file delivered as soon as it is written, so a stop
  in the reads after the write (the output probe, the loudness measurement) says the same. render.py
  passes a stopped child's code on from an executed plan and from a pack destination too (the pack
  is then `kind: timeout`, not `verification`), and an export stage stopped in `--normalize` hands
  the delivery it kept to render's `output`. A child killed by a signal (returncode -9) is passed
  on as 128 + the signal (137), not as a wrapped 247 (`child_exit_code()`). Code: `_common.runner.mark_delivered()`, `kept_clause()`,
  `export.main()`, `render.sh()`/`main()`/`execute_plan()`/`render_pack()`. Tests:
  `Issue415Tests.test_export_normalize_timeout_keeps_its_exit_code_and_says_the_export_is_kept`,
  `Issue415Tests.test_export_a_stopped_read_after_the_write_says_the_export_is_kept`,
  `Issue415Tests.test_render_passes_a_stopped_childs_exit_code_and_kept_output_on`,
  `Issue415Tests.test_a_child_killed_by_a_signal_passes_on_128_plus_the_signal`,
  `Issue415Tests.test_a_stopped_run_names_the_deliverable_it_keeps`.
- **An ffprobe call is limited to `min(120 s, --timeout)`.** `_limit_for()` gave every probe through
  `run()` a fixed 120 s whatever `--timeout` said (the encoder-list read already took the lower
  one), and the version reads 120 s too; with `--timeout 2` a hung ffprobe held the tool for two
  minutes. `--timeout 0` leaves the probes through `run()` unlimited, as before; the version,
  stream-list and encoder/filter-list reads outside it keep 120 s (`_probe_limit()`). A probe that reaches
  its own 120 s ceiling no longer advises raising `--timeout`, which cannot raise it. Code:
  `_common.runner._limit_for()`, `_probe_limit()`, `_timed_out()`. Test:
  `Issue415Tests.test_ffprobe_through_run_is_bounded_by_a_lower_timeout`.

## After 3.1.8 — delivery masters (#417–#423, review of #430)

- **The alpha presets stay on the CPU under `--hw`.** VideoToolbox's ProRes line is 422 HQ: moved
  there, `prores4444`/`prores4444xq` wrote an opaque file and the `codec` step was skipped as "a
  VideoToolbox line". They keep `prores_ks` and a note says `--hw` did not move them; `key-fill`
  (one ffmpeg run writing both files) does the same. Code: `export.main()`, `export._key_fill()`.
  Test: `HwEverywhereTests.test_export_alpha_presets_stay_on_prores_ks_under_hw_and_a_dry_run_decodes_nothing`.
- **Alpha is compared over every frame, not the first.** A graphic that opens fully opaque read 255
  in the source and in a file that lost its alpha, so the check passed either way. The source and
  the written file are each decoded once to a 64x36 copy and compared frame by frame, each within
  2 of 255 (an aggregate let a loss in a few frames through: one of 200 frames turned opaque moves
  the mean by ~1). Where the frame counts differ (a variable-rate source conformed to a constant
  rate), indices do not pair, so the mean and the most transparent frame are compared and
  `comparison.paired` is false. A dry run decodes nothing: it decides from the pixel format and a VP9
  stream's `alpha_mode` tag. A VP9 source is decoded with libvpx-vp9 (the native decoder drops the
  alpha layer). Code: `export.alpha_stats()`, `vp9_decoder_args()`, `vp9_alpha_tagged()`. Tests:
  `test_export_alpha_review_430`, the test above.
- **`key-fill` writes the picture and the sound only, and reports the rest.** A fill and a key go to
  a switcher's keyer as a pair; a subtitle or data track has no place there, so the source's are
  listed in `non_av_streams.dropped` with `reason: key_fill` (as a GIF's are) rather than mapped.
  Both files are guarded as outputs (the fill is not ffmpeg's last argument, which `run()` guards)
  and the fill is written through a temp file, moved into place only after the encode succeeds
  (a failed encode leaves no partial fill, new or replaced). Code: `export._key_fill()`. Tests:
  `test_export_key_fill_review_430`, `test_export_key_fill_failure_removes_only_a_fill_it_created`.
- **A `--plan` path may not be any file a planned command writes**, not only `output`: `loudness.py
  --versions` has no single output, and a plan over a version file was refused as an existing output
  when it was executed. Code: `_common.emit.write_plan()`, `_planned_outputs()`. Test:
  `test_loudness_versions_writes_one_measured_file_per_target`.

