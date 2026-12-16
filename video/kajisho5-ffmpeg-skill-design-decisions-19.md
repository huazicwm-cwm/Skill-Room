# ffmpeg-skill design decisions 19 of 24

Verbatim sections moved 2026-12-16 from `kajisho5__ffmpeg-skill/docs/design-decisions.md` when that file was curated into a short index; wording, code pointers and test names are unchanged. Sections, in order: After 3.8.22 — streams kept: a late-starting sound, audio-only extensions and subtitle tracks (#515, #517, #520); After 3.8.23 — a still where a clip is expected, RGB input to stabilize, and where fit puts the picture (#531, #519); After 3.9.0 — caches read in a dry run and stored after the inputs changed (#540); After 3.9.1 — a variable-frame-rate cut lays its grid from its start; a hold or pad at the start keeps its last frame (#538).

## After 3.8.22 — streams kept: a late-starting sound, audio-only extensions and subtitle tracks (#515, #517, #520)

- **A copied audio extraction that leaves out a late sound's lead is kept as a copy and says so**
  (#515). `cut.py --start 0 --end 2 -o x.m4a` of a source whose sound starts 0.254 s after the
  file's origin wrote 1.765 s that start with the sound: a stream copy begins at the first packet
  and cannot add silence, so the extraction is that much early against the picture. The result
  said only that it was 0.235 s short (`duration_delta_seconds`), which reads as an end that
  landed on a packet. It is not re-encoded: a copy's start that is off by less than `--tolerance`
  is kept and reported (a keyframe snap is, `start_snapped`), and a copy that comes out
  `--tolerance` or more short is re-encoded by the length check, which pads the sound from the
  start (A46). The check judges the written length, not the lead: the copy is short by up to a
  packet less than the lead (0.351 s for a lead of 0.355 s, 0.235 s for 0.254 s), so a
  `--tolerance` between the two keeps the copy and its warning (#542 review). What changed is that the run says it: an `audio_lead_dropped` warning
  (`{seconds, segments: [{index, seconds}]}`, the total and each `--segments` part it happened
  in) and a `notes` line naming `--accurate`, which keeps the lead. A dry run reports it too, from
  the source's stream starts, whatever `--tolerance` is: it cannot know the written length, so
  for a lead of `--tolerance` or more its note says a run re-encodes and pads instead when the
  copy comes out `--tolerance` or more short (`length_unjudged`). It left the warning out
  there, where a run with `--tolerance 0.353` kept the copy and gave it. It is reported from one frame of the source's picture (an offset
  under a frame cannot be seen against it), and for the part a re-cut replaced not at all. Not
  changed, and not decided here: whether the copy should instead re-encode whenever it would drop
  a lead (a lossy re-encode of AAC that `--accurate` already offers). Code: `cut.copied_lead()`,
  `cut.cut_one()`, `cut.main()`. Test: `test_a_copied_audio_extraction_says_it_left_out_a_late_sounds_lead`.
- **A picture edit that keeps the timeline keeps the subtitle track, converted where the container
  needs it** (#520). `crop.py` and `stabilize.py` left subtitles to FFmpeg's default stream
  selection, which in FFmpeg 6.1 picks no subtitle stream for an MP4 output (it has no default MP4
  subtitle encoder), so an MP4's mov_text track was dropped where `fit.py` and `color.py` kept it.
  Both now map the picture and sound `probe()` describes and run through
  `run_keeping_subtitles()`, as the entry "Subtitle/data tracks are kept where the picture's
  timeline is untouched and dropped where it is retimed" says. That helper copied every track,
  so a container change (mov_text into `.mkv`, SubRip into `.mp4`) failed the copy and the retry
  dropped the track; it now converts a text track to the container's own format
  (`subtitle_codec_for()`, export.py's rule and the one a crop of several tracks already used), so
  a track that crosses a container keeps its cues in every tool that uses the helper, unless
  another stream fails the same attempt (below). Crop's
  default selection had written a Matroska output's track as ASS (from mov_text or SubRip); it is
  SubRip now, as in `fit` and `export`, and a SubRip track into MP4, which it dropped, is mov_text. A track no conversion fits (a bitmap track in MPEG-4) or a data
  stream the container refuses (a tmcd track into Matroska, and on FFmpeg 6.1.1 a copied tmcd track
  into MP4 as well: "Could not find tag for codec none") still fails the first attempt, and the
  retry drops every subtitle and data stream, with `non_av_streams_dropped` saying why; so an MP4
  with a start timecode and a mov_text track still loses the track in `crop` as in `color`;
  `export.py`'s own ladder keeps the subtitles past a refused data stream, the helper does not.
  The sweep (`tests/sweep.py` with an MP4 holding one mov_text track against a plain clip) left,
  after the fix, `caption` (a burn), `waveform`, the copy `cut`, `loop`, `reverse` and `silence`
  dropping the track with the `source_items_dropped` warning, and `cut --accurate`, `fit
  --duration`, `freeze` inside the clip and `speedramp` with `dropped_non_av_streams: true`. The
  last four and the copy cut, `loop`, `reverse` and `silence` move the timeline (decided). A burn
  and a waveform keep it, so they fall under the rule too; they are left for a decision of their
  own (#520): a burn may be of the very cues the track holds. Code: `crop.main()`,
  `stabilize.main()`, `runner.run_keeping_subtitles()`, `runner.subtitle_codec_args()`. Tests:
  `test_a_picture_edit_that_keeps_the_timeline_keeps_the_subtitle_track`,
  `test_run_keeping_subtitles_records_the_first_attempts_error`.
- **An overlay's fade-out is cut to the layer's window** (#517). `overlay.py --fade N` with
  `--end E` where `E <= N` left the image layer's fade-out out (it was written only when `E > N`),
  so the layer faded in and vanished at full strength; with a window shorter than `N` the fade-out
  started before the layer was shown. The fade-out is now `min(N, E - start)` and starts that long
  before `E`, for an image and a text layer alike, as `audio.py` caps its fade-outs and `cut.py`
  its declick fades. The fade-in keeps its asked length; where the two overlap, the layer peaks
  below full strength, as before for text. Code: `overlay.fade_out_length()`, `overlay.alpha_expr()`.
  Test: `test_overlay_fade_out_longer_than_its_window_is_cut_to_it`.

## After 3.8.23 — a still where a clip is expected, RGB input to stabilize, and where fit puts the picture (#531, #519)

- **A still picture given where a clip with a length is needed is refused, `kind: input`,
  naming the still and `insert.py`** (#531). `input_length()` lets a still through as 0 s on
  purpose (grid.py and broll.py show one for as long as the clip beside it, "After 3.8.17"), and
  a tool that then computed with that 0 failed in a way that blamed something else: `cut.py`
  wrote 0.04 s with `verified: true` from `--start 0` and wrote nothing past the one frame
  (`kind: output`, "no video or audio stream"); `fit.py --duration` refused "0.00x" with
  `--method speed` and wrote one frame as verified with `--method trim`; `freeze.py --at` past 0,
  `speedramp.py` and `loop.py` were refused with a length of 0.000 or "no measurable duration";
  `metadata.py --chapters` failed inside ffmpeg (a chapter ending before it starts). The cut is the
  decision #510 left open for `cut.py`; `fit.py --method trim` is the same keep-the-first-N-seconds
  and is refused with it, and `metadata.py` is the sibling the sweep found (the same 0 s reaching
  ffmpeg). What a still has is kept: `freeze.py --at 0` still holds its one frame and
  `look.py --at 0` still shows it. Still means `probe._is_still()`: one picture read by an image
  demuxer (PNG, JPEG and TGA tested; a GIF is a clip). A render clip with `in`/`out` on a still
  now meets cut.py's refusal instead of the join's transition refusal. `verify.py STILL` now fails
  its cut steps and the steps built on the cut, where every step passed on a 0.04 s cut before.
  Code: `_common.emit.refuse_still()`, its callers in `cut.py`, `fit.py`, `freeze.py`,
  `speedramp.py`, `loop.py`, `metadata.py`. Test: `test_a_still_where_a_length_is_needed_is_refused_as_an_input`.
- **`look.py --at` past the picture it is taken from is refused, on either side of `--compare`**
  (#531). A still has one picture at 0, and `--at 1.5` on one wrote nothing (`kind: output`), where a
  clip with a time past its end got "--at T is beyond the duration" (`kind: input`); that is the
  refusal a still now gets, saying `--at 0` shows it. `--compare` checked neither picture's length,
  and a clip past its own end there was `kind: output` too. A still is read without `-ss`: image2
  given `-ss 0.000` dropped a TGA's only frame (image2 gives a TGA a length of one frame), so
  `look.py white.tga --at 0` wrote nothing. Code: `look._refuse_past_end()`, `look._seek()`.
  Test: the same one.
- **Decided after 3.9.2 as (a), refused** ("After 3.9.2"); recorded here as it was left. Not
  changed then: `export.py STILL` writes a 0.04 s file with
  `verified: true`, and `join.py --transition none` with a still joins one frame (a transition is
  refused, `kind: input`, by the clip's length). The options: (a) refuse, `kind: input`, naming
  `insert.py STILL --duration T`, as cut.py now does; (b) hold the still for a stated time (a
  `--still-duration` flag, or the join's transition length, or a default such as 3 s, said in a
  note), which is what a caller who joins a title card means. Recommended: (a) for `export.py`
  (a delivery of one frame is never meant, and insert.py already sizes and times a still) and (a)
  for `join.py` too, until (b) has a flag: holding for a time nobody stated is the decision this
  skill leaves to its caller. The same class, also not changed and recorded for the same decision:
  `fit.py STILL --aspect` (no `--duration`), `stabilize.py STILL`, `reverse.py STILL` and
  `scenes.py STILL` write or read one frame and complete; `graphics.py STILL` with no `--end` is
  refused as "--end must be after --start", and `look.py STILL` (a contact sheet) as "without a
  known duration", both `kind: input` but not naming the still.
- **`stabilize.py` takes an RGB source** (#531). vid.stab aborts on an RGB picture: FFmpeg 6.1.1
  with libvidstab 1.1 fails the assertion `fi->planes==1` on rgb24, bgr24, rgba and gbrp alike,
  and runs on yuv444p of the same frames, so a PNG still, a qtrle or RGB `.mov` and a gbrp file
  failed in pass 1 (`kind: ffmpeg`), while a JPEG still (YUV) ran. Both passes now see YUV 4:4:4:
  the BT.709 conversion every other re-encode of an RGB source makes (`bt709_matrix_filter()`; pass
  2 already had it, folded in by run(), pass 1 had none), or FFmpeg's own conversion to yuv444p
  on a line that keeps the source's tags and converts no matrix (`--codec prores`), and for an
  RGB source that probes HDR or BT.2020, which no line converts (below). Converting is
  what the other tools do with RGB input, so it is not refused. A note says the source was RGB;
  the output's pixel format is the encoder line's (yuv420p for H.264, yuv422p10le for ProRes),
  read back in `probe.video.pix_fmt`. Not verified on another libvidstab: one that took RGB would
  still get the YUV copy. Code: `stabilize.main()`. Test: `test_stabilize_takes_an_rgb_source`.
- **`caption.py --fonts-dir DIR --font NAME` names a face of DIR only where libass's pick is
  certain** (#531, #545). DIR's own files are read with `fc-scan` and their name tables.
  A literal directory miss reports `file: null`, `how: fonts_dir`, the family as asked and
  `substituted: false`, with a note that the face is not established. The earlier assumption
  that a miss behaves like no directory was disproved by the #545 alias experiment: fontconfig
  mapped Review545 to the uninstalled Unique Sans in DIR. Global `fc-match` returned installed
  DejaVu Sans, while libass's `fontselect` log selected Unique Sans after alias expansion.
  This conservative reporting also applies to an empty directory; it does not change rendering.
  Only faces whose `%{outline}` is true are candidates: a regular upright bitmap-only BDF was
  reported as selected, but libass rejected it and drew DejaVu Sans. `%{scalable}` is insufficient
  for color bitmap fonts. A missing or unreadable outline field establishes no file either:
  it is unknown, not a confirmed miss, so Vietnamese coverage is not inferred from an installed
  substitute. Alias-selection tests inspect the provider from the same replay: only fontconfig
  expands the private fontconfig alias; unresolved-reporting assertions also run for native providers.
  "That name" is libass 0.17's match, each part checked by drawing on 0.17.1 with fontconfig given
  no fonts, so a face not matched drew nothing: the family is the Microsoft-platform name ID 1 only
  (`Inter` is not a family of `Inter-Black.otf`, whose ID 1 is `Inter Black`; fontconfig also lists
  ID 16), or FreeType's family name when there is no such record (DejaVu Sans with only its
  Macintosh records drew); the full name matches a TrueType outline and the PostScript name a CFF
  or Type 1 one, not the other way (`LiberationMono-Bold` and `Inter Display SemiBold Italic` drew
  nothing); only the folder's own files, not a subfolder and not a dot-file (fc-scan given the
  folder recurses, so it is given the files).
  Which face of the family libass then takes is not repeated here: libass scores the folder's faces
  and the installed ones together (a folder holding only DejaVuSans-Bold.ttf, with DejaVu Sans
  installed, drew the installed regular face for a regular burn; libass's debug log names it), and
  its weight and slant scoring differs between versions. So a `file` is named only for a face in
  exactly the asked style, upright at weight 400 or, with `--bold` (ASS Bold -1, which libass asks
  as 700), 700, or for a face asked by its full or PostScript name: libass scores either 0, the
  best there is, and an installed face that ties is the same family and style, so the face drawn
  may be that installed copy. A folder that holds the family only in other styles reports
  `how: fonts_dir`, `file: null`, `family` as asked and `substituted: false` (libass draws a face of
  that family either way), with a note that libass picks among those and the installed faces;
  `file: null` with a note is what an unreadable folder already reported. An earlier commit of this
  change ranked the faces by distance from the asked weight; a review reported that libass 0.17.4
  takes an italic 700 over an upright 600 for a bold request, where that ranking took the upright
  (not reproduced here: no such pair of one family is installed), and the ranking was dropped
  rather than chased. `font_used`
  names one face: libass draws a glyph that face lacks from another (its log: "Glyph 0x2605 not
  found, selecting one more font"), which is not recorded; drawtext draws its missing-glyph box
  from the same face.
  It is reported, not refused: an installed family found by fontconfig is drawn as asked, and
  `--font NAME` without `--fonts-dir` is not refused either. This differs from the font *file*
  check of 3.8.18 ("After 3.8.17"), which refuses a file the caller names that is not a font: here
  the caller named a family, and only the folder lacked it. When fc-scan
  cannot read the folder (no fontconfig), the family is reported as asked with a note that it was
  not checked. Code: `fonts.fonts_dir_face()`, `fonts._sfnt_names()`, `caption.main()`. Tests:
  `test_a_fonts_dir_miss_reports_no_established_face`, `FontsDir545Tests`,
  `test_a_fonts_dir_face_is_matched_as_libass_matches_it`.
- **`fit.py` reports where the picture sits in the frame it wrote, measured** (#519). After
  `--aspect`, `--width` or `--height` the result has `picture`: `{measured, x, y, width, height,
  frame_width, frame_height, frame_share, scale, cropped}`. The issue proposed computing it from
  the geometry the tool gave ffmpeg, but for a pad or a blur that geometry is ffmpeg's: the scale
  rounds the fitted size (`force_original_aspect_ratio`), pad rounds its offset and the picture's
  rows to the chroma grid of the format it runs in (a 203-row picture is 202 rows in a 4:2:0 pad,
  203 in a 4:2:2 or RGB one), and overlay rounds only the offset (the blur keeps 203). So ffmpeg
  measures it: the frame's own filters (the blur graph with its background drawn black,
  `pad_filters(blank=True)`) run on a white and a black frame of the source's displayed size and
  pixel format, after the conversion the encoder line adds and ending in the written file's pixel
  format, and the picture is the rectangle where the two differ. No frame of the source is
  decoded, and the frame size is the written file's. The narrowest reading of the issue: `scale`
  is the picture's width over the source's displayed width (for a crop, the width scaled to
  before the crop); `cropped` is in source pixels, rounded, each axis at its own scale (the
  scaled frame's margin is widened to a multiple of 4, so a 360x640 source cut to 360x202 is
  scaled to 360x642 and its 220 cut rows a side are 219 source rows); the note is given when
  `scale` is below 1 and no size was asked. A measurement that gives no frame of the written size
  is `{measured: false, reason}` and a note, never a rectangle. Only `fit.py` reports `picture`.
  The issue's sweep, not done here: `crop.py` (the caller gives the rectangle, so where the
  picture sits is known) and `pad.py` (it pads in time, before and after the clip; the picture
  fills its frame) have nothing to measure; `render.py`'s frame stage runs fit.py and does not
  pass its result on, and `export.py`'s presets that reframe (`--fit pad` with any `--pad-fill`,
  `--fit crop`) build the same `pad_filters()` frame but are not measured: both report no
  `picture` in that release. #548 extends the measurement to those export presets and carries each
  fit and export report in the render result. The original fit behavior was tested against
  the written file on a white source (black or red bars, the darkened blur, a 4:2:2 ProRes line, an
  RGB source, three crop anchors, a portrait source's rows cut) on 6.1.1 only. Code: `fit.measure_picture()`. Tests:
  `test_fit_reports_the_picture_rectangle_it_wrote`,
  `test_a_picture_measurement_that_fails_is_reported_as_not_measured`. The two frames are
  compared byte for byte, so they are rendered with `-filter_threads 1`: on FFmpeg 8.0.1 (CI, once
  in three runs of the red-pad case) the white frame's render differed from the black frame's in
  rows 128-217 of the 360x640 frame, one slice of rows above the picture, and `picture` said 293
  rows for the 203 the file held. The cause was not isolated (it did not recur locally on 6.1.1);
  one thread removes the slices. Test: `test_the_picture_measurement_runs_its_filters_on_one_thread`.
- **Seen and not changed** (the RGB sweep, `rgb24.mov` (qtrle, PCM) against the same clip in
  H.264): `audio.py`, `loudness.py` and `metadata.py` to `.mp4` stream-copy the qtrle picture,
  which MP4 cannot hold, and fail inside ffmpeg (`kind: ffmpeg`); to `.mov` they complete. That is
  a stream copy into a container that cannot hold the codec, not RGB (a gbrp H.264 `.mov` gave no
  differing row), and is a class of its own.
- **Seen and not changed: an RGB source that probes HDR or BT.2020 is written with BT.601 YUV
  under BT.2020 tags, or not at all** (found from a review of `stabilize.py`'s RGB path; the class
  is the HDR encoder line, not stabilize). `bt709_matrix_filter()` converts no HDR/BT.2020 source
  and the HDR line tags the source's own matrix, so FFmpeg's default RGB-to-YUV conversion
  (BT.601) makes the YUV. "One that probes HDR or BT.2020 is not converted to BT.709: FFmpeg's own
  conversion makes its YUV, as before" (#496, above) holds for not converting to BT.709, but says
  nothing of the matrix that conversion uses, which is not the one tagged. Measured on 6.1.1 with
  a gbrp10le FFV1 source of C03028 tagged bt2020/smpte2084 and no matrix: `stabilize.py`, `fit.py
  --fps 30`, `denoise.py` and `crop.py` alike write HEVC tagged bt2020nc that decodes, by its tag,
  as 196/52/35, and as 192/47/39 (the source) with BT.601. The same source tagged `gbr` (FFmpeg's
  own tag for RGB) fails every re-encoding tool of `tests/sweep.py` (`kind: ffmpeg`: the line
  passes `-colorspace gbr`, which no encoder option parses). The fix belongs to the HDR line of
  every tool (name the BT.2020 matrix in the conversion and tag `bt2020nc` for an RGB picture),
  with `fold_bt709_matrix()` and the alpha line's #496 rule to change with it; not done in a
  stabilize change, where a matrix of its own would be a second convention.
## After 3.9.0 — caches read in a dry run and stored after the inputs changed (#540)

- **A batch dry run serves a cache hit as the real run does, and its summary says those cuts apart.**
  A dry run without `--force` served an entry a real run had stored: its row (`cached: true`)
  carries that run's measured `cut_reencoded` and no `cut_possible_reencode_reason`, and the
  summary line counted those calls as planned re-encodes and pointed at the field the row lacks.
  Planning the item instead was tried and not kept: its last step meets the output the earlier run
  delivered and is refused `output_exists` without `--overwrite`. Which earlier deliveries a run may
  replace is known per process, so a real `--force` run is refused the same way. The real run serves
  the entry and never meets that refusal, so a planned row would show a failure the real run does
  not have. The dry run therefore reports what the real run does. The line counts the planned calls
  (`cut_possible_reencode_reason` on those rows) apart from the calls of rows a real run serves from
  the cache, as the run that stored them measured them. `cut_stream_copy` counts both, as a real
  run's does. Such a row's `verified` is the stored run's, not false: the contract's "false under
  --dry-run" now names that exception, and the contract's dry-run line for batch says that a served
  item runs no step. `render.py --dry-run` with `--cache` already did the same: a stage it would
  serve is listed in `cache.would_hit` and is not run, and `cache_lookup()` returns before it
  replays the stored result, so nothing a real run measured is shown as planned. Code:
  `batch.main()` (the summary). Test: `test_a_batch_dry_run_says_a_cached_row_s_cuts_apart_from_its_plans`.
- **A render stage is stored only under the key its inputs still have.** `sh()` made the stage's key
  before the child ran and stored the artifact under it after. A `--brand` logo or font, or any
  input file, changed in between was drawn and stored under the old file's key, and putting the old
  file back (a copy that keeps its mtime) served the new one. The key is now made again when the
  stage ends, from the same arguments, hashing the same files it hashed before the stage, so a file
  the stage itself writes beside its output does not count. When it differs, nothing is stored and a
  `cache_inputs_changed` skip names the stage; the next run makes it again. The check is the key
  at the stage's two ends: an input changed and put back before the stage ends, with the same
  fingerprint, is not seen (the child may have read the changed file). This is the rule
  `batch.py`'s `store()` follows since #537. Code: `render.sh()`, `cache_key(files=)`. Test:
  `test_a_render_stage_whose_brand_logo_changed_while_it_ran_is_not_cached` (a hook in
  `run_tool()` rewrites the logo before the real `overlay.py` child starts).
- **The sweep.** The caches that persist between runs are `batch.py`'s item cache and
  `render.py --cache`; both are now read in a dry run as the real run reads them, and both store
  under a key made after the work. Seen and not changed: `verify.py` and `proxy.py` keep no cache.
  The ASR model files under `~/.cache` are downloads, not stored results. The rest are memos that
  live for one process and store no artifact: `cut.py`'s keyframe landings and packet reads (keyed
  by path), the ffprobe banner, the owned-files snapshot, and the font and emoji lookups. A file
  replaced while one process runs is outside what they claim.


## After 3.9.1 — a variable-frame-rate cut lays its grid from its start; a hold or pad at the start keeps its last frame (#538)

Measured on `make_vfr_flash_beep()`'s clip (30 fps with two runs of six frames dropped, 27 fps on
average; flashes and beeps every second from 0.5 s) and `make_flash_beep()`'s constant 30 fps one,
FFmpeg 6.1.1 only; 7.1, 8.0.1 and 9.0.2 run the tests in CI. The two items "After 3.8.21" left
with their own cause.

- **A conform followed by an output-side seek lays its grid from the seek** (#538). `cut.py`'s
  re-encode (plain and `--accurate`, which a VFR source takes either way) seeks a margin of up to
  a second early and drops it with an output `-ss`, and `fit.py --method trim --from-center` does
  the same. The `fps` filter ahead of that seek laid its grid from the first decoded frame on a
  time base of one frame, so the seek landed between two slots and `-fps_mode cfr -r` rounded the
  picture again: every flash of the VFR clip came 24 ms after its beep at `cut.py --start 0.45`,
  33 ms at `--start 0.2`, and 24 ms (37 ms at `--duration 3`) through `fit.py --method trim
  --from-center`, against 18-19 ms for the uncut clip. `cfr_filter(meta, seek=m)` moves the
  picture so the seek is its 0, conforms it with `start_time=0` (a frame takes the slot its
  time rounds to and is shown until the next frame's slot; the last frame before the seek fills
  the slots up to the first one after it, the earlier ones are dropped), and moves it back on a
  microsecond time base, so the seek lands on a slot and slot k is the source's time start +
  k/27. That is the `fps` filter's rounding of timestamps, not a search for the nearest frame:
  cut at 2.2, inside a gap, slots 0-2 show the frame of 2.067 although 2.3 is nearer slot 2
  (measured with numbered frames, #549 review). From the cut: -13 ms at `--start 0.45` and `--from-center` 3.1, -4 ms at
  `--start 0.2`; `--start 1.45` and `2.2` (a whole second's margin, and a start inside a gap)
  measured -13 and -4 ms before and after. The frame counts are unchanged (96, 103, 69, 49, 84).
  The setpts after the conform leaves its frames no duration from FFmpeg 7.0; the encoder line's
  `-fps_mode cfr`, which cfr_args() always gives with this filter, sets each to one frame (by
  reading FFmpeg's sync code, not run here: CI runs it). A seek of 0 (a cut from the start, `fit.py
  --method trim` from the start) keeps the plain filter. Not changed: `fit.py --method trim
  --from-center --fps R` on a VFR source (24 ms at `--fps 27`, -8 at 24): its rate filter is the
  caller's and the encoder line carries no `-r`, so a setpts after it would leave FFmpeg 7+
  writing a rate it no longer knows; a constant-rate source's cut is not conformed and starts on
  the first frame at or after `--start` (17 ms on the 30 fps clip, decided in `cut_one()`).
  `cut.py --segments` conforms after its concat, from 0, and was already within half a frame.
  Code: `decision.cfr_filter()`, `cut.cut_one()`, `fit.main()`. Test:
  `test_a_variable_rate_cut_lays_its_grid_from_its_start`.
- **A VFR picture is conformed before a hold or a pad at its start, and the hold or padding is
  whole frames of the delivered rate** (#538). `tpad`'s start pad passes its input's end on
  without the pad, and an `fps` filter after it ended the picture at its last frame's start:
  `freeze.py --at 0 --hold 1` and `pad.py --start 1` wrote 134
  frames of the VFR clip's 135, the picture 37 ms short of its sound; a 30 fps clip through
  `tpad,fps=30` writes 149 of 150 the same way, but a constant-rate source is not conformed. A
  stop pad ends on its own clones and was not affected (`pad.py --end`, a hold at the end). The
  conform now comes first, `tpad` clones or pads `round(T * R)` frames of the delivered rate R
  (at least one for a hold), and the sound waits as long as they last (`n / R`, in samples), as a
  hold inside the clip does ("After 3.8.21"): 135 frames for `--hold 1` and `--start 1`, 122 for
  0.5 (14 frames, 0.519 s), 109 for `--hold 0.05`, every flash 18-19 ms after its beep. This
  changes one sentence "After 3.8.14": "`pad.py` conforms right after `tpad` ...: in front of it
  the padding was rounded to the 27 fps grid on top of the frames' own rounding (37 ms late)". The
  37 ms was against a sound delayed by `--start` itself; delayed by the padding's own frames the
  sound moves with the picture, and flash minus beep is the grid's 18-19 ms (it was 0 ms at
  `--start 0.5`, by the rounding, with the last frame lost). The conform is now ahead of the drawn
  chain, so a maskedmerge never meets it (#512's reason for keeping it inside). `--start 0.5` thus
  pads 0.519 s on the 27 fps output, as a constant-rate source pads whole frames of its own rate
  (`tpad_length`), with the same `notes` line. Code: `freeze.main()`, `pad.main()`. Tests:
  `test_a_variable_rate_hold_or_pad_at_the_start_keeps_every_frame`, the `pad` and `pad-colour`
  rows of `test_a_variable_rate_conform_keeps_each_picture_within_half_a_frame`.
- **Swept for the classes "a conform followed by an output-side seek" and "a conform after a
  filter that passes its input's end on early".** `python3 tests/sweep.py VFR --baseline CFR`
  printed no differing row, before and after (the defects are in the output, not in what a tool
  says). Every output-side `-ss` in `scripts/` was read: `cut.py` and `fit.py` are the two after
  a conform; `sync.py --trim-second` does not conform a VFR second file; `_smartcut.py` does not
  run on a VFR source (reason `vfr`). `tpad`'s start pad is used by `freeze.py`, `pad.py` and
  `sync.py`, which has no conform. Measured on both clips: `pad.py --end` and `--start --end`,
  `freeze.py` at the end, and `fit.py --method trim` from the start were already right.

