# ffmpeg-skill design decisions 11 of 24

Verbatim sections moved 2026-12-16 from `kajisho5__ffmpeg-skill/docs/design-decisions.md` when that file was curated into a short index; wording, code pointers and test names are unchanged. Sections, in order: After 3.2.1 — broadcast legal levels, measured; After 3.2.2 — the alpha path beyond export (#433); After 3.2.1 — a smart cut that re-encodes only the partial GOPs; After 3.2.3 — what the output lost from its source is said (#401); After 3.2.3 — two reports from outside (#436, #437); After 3.2.3 — what a plugin install copies, and what it leaves out.

## After 3.2.1 — broadcast legal levels, measured

- **The out-of-range share is counted, not estimated from a histogram.** `check.py --levels` sends
  each plane through `lutyuv` as a mask (an out-of-range code becomes the depth's top code, every
  other code 0) and reads the mask's mean with `signalstats`: that mean over the top code is the
  plane's out-of-range share in that frame, exact to the sample. signalstats' own BRNG is reported
  beside it (`brng_pct`) but does not decide the row: its limits are fixed at the nominal range, it
  counts pixels with any component out (luma and chroma cannot be told apart), and it cannot take
  EBU R 103's wider tolerance. The mask's value is a literal, not lutyuv's `maxval` (235 for limited-
  range luma, 240 for chroma), which would scale every share down. Code: `_common.probe.measure_signal_range()`.
  Test: `test_check_levels_counts_out_of_range_samples_exactly`.
- **Each standard is stated in percent of the nominal swing; the codes follow from the bit depth.**
  `bt709` is 0..100 % luma and the nominal chroma swing (16-235 / 16-240 at 8 bits, 64-940 / 64-960
  at 10). `ebu-r103` is the R 103 tolerance, luma -1 %..103 % (14-241 at 8 bits, 56-966 at 10), and
  chroma as far as an RGB triple inside R 103's -5 %..105 % can reach (|C| <= 0.55 of the span, 5-251).
  A limit between two codes rounds inward. This counts Y'CbCr codes: an RGB gamut error made of
  legal Y'CbCr codes is not counted, and the reference says so. Code: `_common.probe.LEGAL_RANGES`,
  `legal_limits()`. Test: `test_check_levels_scales_the_limits_with_the_bit_depth`.
- **The row judges the worst frame, not the clip average.** One frame with a clipped sky is a QC
  failure even in an hour that is otherwise legal, so the row FAILs when any frame has more than
  `--levels-tolerance` (1 %) of its luma or of its chroma samples out; the allowance is room for a
  filter's overshoot at a sharp edge. The clip share, the per-window shares and the worst frame's
  time are all in `levels`. It is a `format` row (the fix is mechanical: `color.py --legalize`), so
  it FAILs without a named platform too: the caller asked for it. Code: `check.levels_row()`.
- **An RGB or grey picture is not measured, and a full-range file is measured with a note.** Neither
  has the limited-range Y'CbCr codes a broadcast file carries; converting one here would measure the
  conversion. Test: `test_check_levels_is_opt_in_and_skips_a_picture_with_no_luma`.
- **The limits follow the depth of the planes, and a partial measurement is no measurement.** The
  depth comes from ffmpeg's pixel-format table (`component_depth()`), not from the format's name:
  `nv12` is 8-bit (its 12 is bits per pixel), and read as 12-bit every legal sample counted out. A
  run that exits non-zero, or whose two passes counted different frames, returns nothing and the
  row says `could not measure`: the frames read before a failure are not the file. Tests:
  `test_check_levels_reads_the_depth_of_the_planes_not_of_the_name`,
  `test_check_levels_is_not_measured_when_the_decode_fails_part_way` (#432 review).
- **`color.py --legalize` clamps after the 4:2:0 conversion, and measures instead of promising.** The
  clamp is the last filter before the encoder, on the 8-bit 4:2:0 picture it encodes: a clamp
  ahead of the subsampling lets the chroma filter's overshoot put samples back out. A lossy encoder
  can still move a decoded sample a code or more past a hard-clamped edge (the test pattern at CRF
  18 kept 4 % of one frame's luma out), so the written file is measured with the same counter: the
  `legal_levels` step holds it to the same 1 % per frame and `legalize_residual` reports any
  residue. Encoded losslessly (`--quality 0`) the residue is zero. `--codec` other than h264 is
  refused because the encoder line would convert the clamped picture again (10-bit, 4:2:2), and
  `--retag` / `--strip-dovi` because they copy the stream. A full-range source (tagged `pc`, or
  yuvj420p) is scaled to limited range (`scale=out_range=tv`) ahead of the 4:2:0 conversion, so its
  blacks and whites move into the limits instead of being cut at them; a limited-range source's
  chain is unchanged (#432 review; test
  `test_color_legalize_converts_a_full_range_picture_before_the_clamp`). Code: `color.legal_clamp()`,
  `color.legalize_report()`. Test:
  `test_color_legalize_clamps_after_the_420_conversion_and_measures_the_file`.
- **`--legalize` with `--keep-alpha` is refused; with `--drop-alpha` it runs.** The clamp and its
  measurement are defined on the 8-bit 4:2:0 picture the H.264 line encodes. An alpha line grades
  at 4:4:4 and every `--alpha-codec` converts the clamped picture again (ProRes 4444 to 10-bit,
  qtrle/PNG to RGB, VP9 to yuva420p), which is the reason `--codec` other than h264 is refused, so
  the combination is refused the same way (`kind: input`, before ffmpeg runs). An alpha master is an
  editing master, not the broadcast delivery: legalize the opaque delivery (`--drop-alpha`), or
  measure the master with `check.py --levels`. Code: `color.main()`. Test:
  `test_color_legalize_with_an_alpha_line_is_refused_and_runs_on_the_opaque_line` (#432 with #433).

## After 3.2.2 — the alpha path beyond export (#433)

Context: `export.py`'s alpha presets kept and checked an alpha channel, but every tool that grades
or composites wrote opaque H.264 and still said `verified: true` on a ProRes 4444 source whose alpha
it had dropped, and nothing could make a transparent canvas to draw one graphic on. Decisions:

- **An alpha line is asked for, never inferred.** `--keep-alpha` (`color.py --correct/--lut`,
  `graphics.py`, `overlay.py`) and `background.py --transparent` write ProRes 4444 by default
  (`--alpha-codec qtrle|png|vp9`); without the flag the tools write the same H.264 line as before.
  Switching an alpha source to ProRes on its own would change the codec, container and size of an
  existing call's output, which is not an additive change. A container that cannot hold the line
  (`.mp4` for ProRes, `.mov` for VP9) is refused before anything runs. Code: `_common/alpha.py`
  `check_alpha_args()`. Test: `test_color_on_an_alpha_source_without_keep_alpha_is_not_verified`.
- **A lost alpha fails verification instead of passing.** The one change to a call without the new
  flags: on a source that stores an alpha plane and uses it (a frame below opaque), a re-encode that
  writes no alpha adds an `alpha` step with `ok: false` (`reason: alpha_dropped`, `attribution:
  artifact`) and an `alpha_dropped` warning, so `verified` is false. The run still completes and
  writes its file; `--drop-alpha` records that an opaque output was wanted and adds no failing step.
  An opaque source is not decoded for this and reports exactly as before (the check needs the pixel
  format, or a VP9 stream's `alpha_mode` tag, to show an alpha plane first). Code: `alpha.report()`,
  `alpha.lost_step()`. Test: as above.
- **The alpha line keeps the source's colour tags, as `--codec prores` does.** An alpha master is an
  editing master: it converts no matrix and draws no BT.709 label, so `decision.keeps_source_tags()`
  is true for both. A grade's RGB legs (and an RGB layer's conversion) leave the frames untagged
  (6.1) or relabelled (7.1+), so the source's tags are put back on the frames with `setparams` at
  the end of the chain and named on the stream; with the frames already carrying them, 7.1+'s
  output-option negotiation has nothing to convert. Code: `decision.keeps_source_tags()`,
  `alpha.finish_chain()`, `alpha.tag_args()`. Test:
  `test_color_keep_alpha_grades_a_prores_4444_clip_and_keeps_its_alpha`.
- **An RGB source that is neither HDR nor BT.2020 is converted to BT.709 on a YUV alpha line and tagged so (#496).** "It converts
  no matrix" above holds for a YUV source, which has one to keep. An SDR RGB source (qtrle, PNG in
  `.mov`/`.mkv`; one that probes HDR or BT.2020 is not converted to BT.709: FFmpeg's own conversion makes its YUV, as before) has none, and ProRes 4444 and VP9 store YUV, so one conversion is made whatever
  the tool does. Left to FFmpeg it was BT.601, with no tag on 6.1: a 1280x720 master read as
  BT.709 showed 30C050 as 26AB4D, from `color.py --correct`, `graphics.py` and `overlay.py` alike
  (`--lut` wrote BT.709 samples with no tag). The conversion is now BT.709, RGB layers are
  converted to match, and the line is tagged BT.709 (matrix always; primaries and transfer the
  source's own when it has them), as the H.264 line treats an RGB source. `color.py` makes it in
  the grade's own way out of RGB, not in a conversion in front of it, so the grade of an RGB source
  is the same on every `--alpha-codec`. A qtrle/PNG line keeps the RGB (through the 4:4:4 YUV the
  tools work in, both ways with one matrix). An untagged YUV source is unchanged on every line: its
  samples are kept, and an RGB line reads them as FFmpeg's default, BT.601. Code:
  `alpha.rgb_to_bt709_line()`, `alpha.source_format()`, `color.py working_matrix()`. Test:
  `test_an_alpha_line_shows_the_colour_of_its_source`.
- **A conversion the alpha line makes names its matrix where FFmpeg 6.1 would not read the tag
  (#496's siblings).** Three more places took BT.601 on a BT.709-tagged source. `color.py` to a
  qtrle/PNG line: FFmpeg puts the conversion to RGB in front of `alphamerge`, ahead of
  `finish_chain()`'s label, so the graded YUV is labelled at the end of the colour branch too
  (`alpha.matrix_label()`; 30C050 came out 3CD753). `--alpha-mode premultiplied` on a ProRes
  4444/VP9 line: the way to RGB and back around `premultiply` name the line's matrix (opaque
  30C050 came out 3CD753 from `color.py`, 25AC4E from `overlay.py`). An RGB `overlay.py --video`
  layer with `--keep-alpha`: `matrix_chain()` converts nothing on an alpha line, so the layer
  became YUV by the default (pure red read FF1800); on a BT.709 line it is converted to BT.709,
  as an `--image` layer already was. With `--chromakey` the layer is keyed as BT.601 YUV first
  (the filter computes its key in BT.601 whatever the frames say) and converted after the key. Test: as above.
- **An RGB source's `gbr` colour space is not carried over (#454).** It says the stored samples are
  RGB, which is the pixel format's to say: the PNG line tags itself `gbr`, and on a YUV line
  (ProRes 4444, VP9) the label would call YUV samples RGB. So the output of a PNG-in-`.mov` source is
  tagged like that of an untagged qtrle source of the same pixels, and graded the same. Every probed
  tag passed back to FFmpeg goes through `_common/color.carried_tag()`, because the output options
  parse an older table than the one ffprobe prints: `-colorspace` refuses `gbr`, `-color_trc`
  refuses `bt470m`/`bt470bg` (it says `gamma22`/`gamma28`); setparams takes ffprobe's names. Tests:
  `test_color_keep_alpha_grades_an_rgb_source_tagged_gbr`,
  `test_every_probed_colour_tag_is_spelled_the_way_its_destination_takes_it`.
- **`color.py` never grades the alpha.** The alpha is split off the source and merged back
  (`alphamerge`) after the grade, which runs at 4:4:4 (8-bit: the grade filters' own depth). The
  merge is onto that 8-bit picture, so the alpha is written with 8 bits of precision whatever the
  output line stores: an 8-bit alpha (qtrle, PNG) comes back unchanged, while a 10- or 12-bit one
  (ProRes 4444) loses its low bits (#463 A155, measured on FFmpeg 6.1.1: a ProRes 4444 source of
  alpha 513 of 1023, decoded `yuva444p12le`, was written as 514 to 519 of 1023, two 8-bit steps
  dithered). The written alpha is compared with the source's frame by frame (tolerance 2 of 255),
  exactly as export's alpha presets are. Code: `color.main()`. Test: as above.
- **`color.py --source-alpha-mode premultiplied` grades the straight colour of a premultiplied
  source (#453, the owner's request, added during the feature freeze).** `--keep-alpha` grades the
  colour planes as stored, so on a source whose colour is already multiplied by its alpha a lift or
  a gamma moved a partly transparent edge differently from the opaque pixel next to it (a LUT or
  `--correct --gamma` came out up to 146 codes apart under alpha 128 and 64; a pure gain, which
  scales both, hid it). Alpha is not guessed from the file: the caller says it, and the default,
  `straight`, is the command it always was. `premultiplied` puts `format=gbrapf32le,
  unpremultiply=inplace=1` (in float RGB, with the source's matrix named on both legs as
  `finish_chain()` does for its premultiply; alpha 0 stays 0) in front of the grade, and writes the
  colour premultiplied again through `finish_chain()`'s existing RGB premultiply, so `alpha_mode`
  is `premultiplied` unless `--alpha-mode straight` asks for a straight master. That premultiply
  now runs in 16-bit instead of 8-bit RGB for every tool that has `--alpha-mode premultiplied`: at
  8 bits a 10-bit ProRes colour under alpha 128 was off by 1.5 codes once divided by its alpha
  again. The result and the `alpha` step carry `source_alpha_mode`, so a caller can see which
  reading the grade took; the alpha plane is not touched in either mode. The flag without
  `--keep-alpha` is refused (`source_alpha_mode_needs_keep_alpha`): without the flag the alpha is
  dropped or lost, and there is no colour to divide. Not done: dropping the alpha ahead of
  `--to-sdr`'s zscale chain. FFmpeg 6.1's zscale passes a `yuva444p12le` HDR source through
  unchanged and the written H.264 is opaque anyway (`alpha_dropped`); a plane-dropping `format=`
  needs a map from every alpha pixel format to its opaque one, and no build that treats the plane
  differently was at hand to show it is needed. Bounds measured on 6.1.1 (a 30C050 fill under alpha
  255/128/64/0, premultiplied, graded with `--correct --gamma 1.6` and a LUT): ProRes 4444's
  re-straightened colour is within 0.9 codes of the opaque band's at alpha 128 and 1.7 at 64; qtrle,
  whose grade goes through an 8-bit 4:4:4 working picture, within 1.7 and 2.9, so the test holds
  it to 3.5. The ProRes 4444 leg that keeps the mask at 16 bits converted the graded YUV to RGB
  with `format=gbrp16le`'s swscale default, BT.601, so on a BT.709-tagged master the whole
  premultiplied run was written by that matrix while the stream stayed tagged BT.709: an opaque
  pixel was 181,129,75 where the straight run wrote 177,126,77 (the reporter's LUT, #740). The
  leg now names the matrix its samples are in (`alpha.wide_merge_leg`, the source's, or the
  BT.709 an RGB source's YUV line is, #496); an untagged source keeps swscale's default. Code:
  `alpha.unpremultiply_leg()`, `alpha.wide_merge_leg()`, `color.main()`. Test:
  `test_color_source_alpha_mode_premultiplied_grades_the_straight_colour_453`,
  `test_color_source_alpha_mode_premultiplied_on_a_tagged_master_matches_straight_740`.
- **Compositing is checked against a floor, not an equality.** A layer drawn on the picture adds
  coverage, so the written alpha cannot equal the source's: `graphics.py`/`overlay.py` pass when the
  stream stores an alpha plane, no frame's alpha is below the source's, and the output did not turn
  opaque in every frame the source was transparent in (what a dropped alpha reads as). A layer that
  covers the whole frame for the whole clip fails `opaque_everywhere`: there is no alpha left to
  keep, and the step says so rather than guessing that was intended. Boxes are composited as layers
  (`overlay` blends the alpha; `drawbox` leaves it as it was), libass gets `alpha=1`. Code:
  `alpha.kept_step()`. Test: `test_graphics_and_overlay_render_on_a_transparent_canvas`.
- **An `overlay.py --video` layer with alpha keeps it**, with or without `--keep-alpha`: a VP9 layer
  is decoded with libvpx-vp9 (FFmpeg's own VP9 decoder drops the alpha layer), and an RGB layer
  (qtrle, PNG in .mov) is converted to BT.709 YUV in `yuva444p`, not `yuv444p`. Both covered the
  picture as an opaque rectangle. This changes the picture of an existing call, and only where the
  old one was wrong. Code: `overlay.main()`, `alpha.decoder_args_for()`. Test:
  `test_overlay_keeps_a_video_layers_alpha`.
- **What cannot be read is not taken as opaque.** A source that stores an alpha plane (or a
  palette, which can hold transparency the pixel format does not show) and whose alpha cannot be
  measured counts as using it, so an output without alpha fails; a VP9 source or layer with alpha
  on a build with no libvpx-vp9 decoder is refused (`decoder_missing`, read from `ffmpeg -decoders`,
  not the encoder list) rather than composited opaque. A decoder list that cannot be read is
  unknown, not missing, as for filters: libvpx-vp9 is still asked for and ffmpeg says whether it
  exists. `export.py`'s alpha presets take the same guard before they measure the source: with
  only FFmpeg's own decoder a VP9 alpha source and its written line both read opaque, and the step
  passed with the transparency gone. `doctor` reports `decoder:libvpx-vp9` from the same list
  (`test_doctor_resolves_the_declared_decoder_capability`). The measurement is read frame by frame from
  the pipe (an hour at 30 fps was ~250 MB held at once). A planned input a dry run cannot probe yet
  is not refused as opaque (its window is given: a clip of unknown length has no end to default
  `--end` to). `color.py --retag`'s fallback re-encode gets the same `alpha` step. Code:
  `alpha.source_alpha()`, `alpha.frame_means()`. Test:
  `test_alpha_checks_do_not_pass_what_they_could_not_read`.
- **On a BT.709-tagged alpha line, RGB layers are converted to BT.709.** The line keeps the source's
  tags, and FFmpeg 6.1 turns an RGB logo or box into YUV with BT.601, so saturated colours shifted
  under the kept tag. The YUV line of an RGB source that is neither HDR nor BT.2020 is BT.709 as well (#496) and converts its layers the
  same way. Drawn text colours (drawtext, libass) are not converted on an alpha line.
  Code: `decision.rgb_chain_to_bt709()`. Test: `test_graphics_and_overlay_render_on_a_transparent_canvas`.
- **`--alpha-mode` describes the written colour, as in `export.py`.** Sources are taken as straight;
  `premultiplied` multiplies the written colour by the alpha at the end of the graph.

## After 3.2.1 — a smart cut that re-encodes only the partial GOPs

- **Only H.264 that libx264 here can reproduce is cut smart; everything else falls back, saying why.**
  A re-encoded part and the copied GOPs are decoded as one stream, so the part has to have the
  source's parameters: profile (Baseline/Main/High), level, 8-bit 4:2:0, frame size, SAR, colour tags.
  It also has to have the source's reorder depth (`has_b_frames`). Each part's decode times run
  ahead of its presentation times by that depth, so parts of different depth would collide in
  decode order at a join. The x264 line sets `bframes`/`b-pyramid` to give the same depth, and
  every part is probed against the source. HEVC, 10-bit, 4:2:2/4:4:4, interlaced, variable-rate
  and HDR sources are not matched. Neither is an open GOP at a copy boundary, whose leading frames
  decode after the keyframe. These are re-encoded in full, as `--accurate` would, with `smart.reason`
  and a `reason_code`; they are not refused, because the caller asked for a cut. Code:
  `_smartcut.ineligible()`, `x264_line()`, `plan_segment()`.
- **The parts travel as MPEG-TS, so the parameter sets switch in-band.** An MP4 or Matroska part
  carries one SPS/PPS out of band, and a concat of the encoder's part and the source's packets would
  decode one of them with the other's. In MPEG-TS every keyframe carries its own, and the output
  keeps them in-band. The delimiter NAL units the TS muxer adds are removed again (`filter_units`). The
  output's MP4 time scale is set to the source's time base (`-video_track_timescale`); a Matroska
  output has Matroska's own 1/1000 and is checked against that (#462 A45, below).
- **Verified against the source, not trusted.** Each check below would catch a different way the
  join can go wrong:
  - a frame dropped or repeated at a join (the count and the frame grid);
  - a copy that started or stopped on the wrong packet (packet MD5s against the source's, with
    SPS/PPS/AUD removed on both sides);
  - a decoder that used the wrong parameter set after a join (framemd5 of each re-encoded part as
    written, and of the first 300 frames of each copied part from the source, against the output).
    The cap (`DECODE_CHECK_MAX_FRAMES`) is there because a wrong parameter set shows from the first
    frame after the join, and a long copied part (several GOPs, or one 10-second GOP) would
    otherwise cost a decode of its own.
    Both sides must hold all the frames asked for; two equally short lists are not a match.

  A failed check is a fallback, never a warning on a written file: the smart result is written
  beside the output and moved into place only once it passes.
- **The sound is cut from the source and encoded once.** A packet copy of AAC lands on 21 ms
  packet boundaries and carries encoder priming into every join. The sound is trimmed on the
  picture's frame grid, as the `--accurate` re-cut does, and encoded in the same command that joins
  the picture. The saving is in the video, which is where the time and the quality go. Each
  segment's sound is padded to its picture's length, so a track that ends early cannot pull the
  next segment's sound forward. A segment whose picture starts more than a frame after it (video
  that starts after its sound) falls back (`av_offset`): trimming the sound on the picture's grid
  would drop the sound before the picture, which the full re-encode keeps.
- **`--fps` stays a number in this change.** `join.py --fps 30000/1001` needs `--fps` to take a
  rational, but the MCP schema publishes `--fps` as `number`, and a rational needs it to become a
  string or a union, which the contract's type set does not allow. That is a contract decision for
  its own change; a float `--fps` is unchanged.

Tests: `SmartCutTests` in `tests/test_cut_copy.py`.

## After 3.2.3 — what the output lost from its source is said (#401)

- **`source_carry` is a report in `emit()`, not a per-tool fix and not a check.** #401 listed a
  dozen tools that drop a subtitle track, chapters, a cover picture, `creation_time`, a language
  tag or surround channels and still say `verified: true` with no note. Fixing each drop is
  per-tool work with its own decisions (a retimed cut cannot copy cues as they are). The shared
  part is that the loss must be *said*, so `emit()` compares the first input's items with the
  written file's, whichever tool, encoder or FFmpeg version dropped them. It does not touch
  `verified`: several drops are deliberate and documented (the entry "Subtitle/data tracks are
  kept where the picture's timeline is untouched and dropped where it is retimed"), and a check
  that fails on a decision would train callers to ignore it.
- **Content raises a warning; tags are only listed.** A lost subtitle track, chapter list, cover
  picture or surround layout records `source_items_dropped`. `creation_time`, the audio language
  and the start timecode are listed under `dropped` without a warning: every camera file carries a
  `creation_time` and FFmpeg drops it on any write that does not ask for `-map_metadata`, so the
  warning would fire on every real run and stop being read.
- **Not said twice.** Where the tool already reports the subtitle loss (`dropped_non_av_streams:
  true`, the `non_av_streams_dropped` fallback), `subtitles` is under `dropped` but adds no warning.
- **Absent for a source with none of the items**, so every result document for a plain source is
  what it was. Stereo and mono are not an item: `audio_channels` is compared for a surround
  source only.
- **Not compared:** two or more inputs with a picture or sound (which one's items the output
  should carry is the tool's choice; a tool's own output read back as an input, as `cut.py` does,
  is not a second source), a still or GIF output, a dry run, and an item bound to a stream the
  output does not have (a sound-only extract has no subtitle track or timecode to lose).
- **A chapter list kept but not retimed counts as kept.** The comparison is a count; whether the
  chapters still point at the right moments is a later, per-tool measurement.
- **A start timecode is compared by its value, and moves with the start of the picture.** FFmpeg
  copies the video stream's `timecode` tag and the MOV/MP4 muxer rebuilds a tmcd track from it, so
  a cut from 1 s was stamped with the source's 01:00:00:00 on frame 30 and listed as kept. A tool
  that starts the output on a later frame writes that frame's label (drop-frame where the source
  is): a single-range `cut` (its first frame at or after `--start` for a re-encode or an
  edit-listed copy, the keyframe for a copy that shows its pre-roll), `fit --method trim`,
  `sync --trim-second` (a padded head counts back before the source's start) and so a
  `render.py` clip with an `in`. A join of several ranges writes none: a timecode counts on from
  its first frame, so after the first join every label would name the wrong source frame, and a
  conform by timecode would land there. A stream copy out of MXF writes the label of the keyframe
  it lands on like any other (#696: its demuxer seeks by pts, as MOV's, so `cut.seek_shift` asks
  for no earlier time; `-ss 1.5` lands on the 1.44 s keyframe, 01:00:01:11 from 01:00:00:00); where
  no label is written `source_carry` lists the timecode as dropped (an MXF, which always writes
  one, reads 00:00:00:00). The label is read at
  the source's rate and written at the rate the output is delivered at (`fit --fps`, a VFR source
  conformed): 01:00:00:12 at 25 fps is 01:00:00:24 at 50, and a fit that changes the rate writes
  it even without a trim, leaving the source's tmcd track behind. A start before a picture that
  starts after the file's origin is that picture's first frame; only a padded head counts back.
  Code: `_common.timeline.output_timecode_args()`, `cut.first_frame_from()`. Tests:
  `test_a_tool_that_moves_the_start_moves_the_start_timecode`,
  `test_the_start_timecode_is_counted_at_the_rate_fit_delivers`,
  `test_a_cut_before_a_late_picture_keeps_the_start_timecode_of_its_first_frame`,
  `test_a_stream_copy_cut_of_an_mxf_keeps_the_start_timecode_of_the_keyframe_it_lands_on`.
  Code: `_common.emit.source_carry()`, `_common.probe.carry_inventory()`. Test:
  `test_source_carry_says_what_the_output_lost_from_its_source`.

## After 3.2.3 — two reports from outside (#436, #437)

- **A `force_style` Alignment is the legacy SSA number, a Style line's is the numpad one.**
  `caption.py` keeps two tables: `ALIGN` for the ASS file it writes (`--text`, `--transcribe`,
  karaoke) and `FORCE_STYLE_ALIGN` for the SRT burn. They agree on the bottom row only, which is
  why the default placement hid the bug. Measured on libass 0.17.1 (FFmpeg 6.1.1) and reported on
  FFmpeg 9.0.2. Code: `caption.FORCE_STYLE_ALIGN`. Test:
  `UserReportTests.test_caption_srt_position_lands_where_it_says` (the text's bounding box on the
  burned frame, for all seven positions).
- **An odd-sized BT.601 source is padded to even for its matrix conversion and cropped back to
  its own size, not cropped or scaled.** The `colorspace` filter refuses an odd frame, and it has
  to come first in the graph (it converts the source's own pixels). Padding by one row or column
  and cropping it off again after the conversion loses and resamples nothing (a 4:2:0 frame's
  chroma planes are the same size either way), so a caller's own rectangle (`crop.py --x 1
  --width 628` on a 629-wide source) still addresses the pixels it measured; a first version
  cropped the edge off and shifted such a rectangle. The odd axis is read after the rotation swap
  FFmpeg applies before the graph. `_MATRIX_FILTER_RE` accepts the wrapped form, so the code that
  folds the conversion into a tool's own `-vf` still finds it (without that the command carried
  two `-vf` and the second replaced the tool's graph). Code:
  `_common.color.bt709_matrix_filter()`. Test: `UserReportTests.test_insert_takes_an_odd_sized_jpeg`.

## After 3.2.3 — what a plugin install copies, and what it leaves out

- **The plugin tree is a branch built from the npm tarball, not the repository root.** A plugin
  host copies whatever the marketplace entry points at; at `./` that is every tracked file (28 MB:
  tests, evals, the site, brand files, docs images) for a skill that reads 2.6 MB. Each release
  commits the npm tarball's contents, plus `.claude-plugin/plugin.json` and
  `skills/ffmpeg-skill/SKILL.md`, to the `plugin` branch (`.github/scripts/publish_plugin_branch.sh`,
  run by release.yml before the npm publish). An npm plugin source was measured and rejected:
  Claude Code 2.1.322 and Codex 0.167 both shell out to `npm` for it ("npm exited with an error",
  "npm pack failed" without one), and the plugin route has never needed Node. A git source with
  `ref` installed with git alone in both, but not alike: from the 3.3.0 branch (tree at the root,
  a `url` source) Claude Code cached 2.6 MB and Codex kept the whole clone with every branch's
  history (39 MB, more than the repository's files). So since 3.4.0 the branch holds the tree
  under `ffmpeg-skill/`, for a `git-subdir` source: both hosts then copy that directory alone and
  keep no `.git` (2.6 MB each, measured). The two plugin files stay out of the npm package itself
  because `npx ffmpeg-skill` copies the package into an agent's skills folder, where a second
  `SKILL.md` under `skills/` would be the same skill twice. The marketplace entry moved from `./`
  to that directory after 3.4.0 had published the layout, and after both hosts installed from the
  real branch through it (3.4.0, 2.7 MB each, no `.git`). The marketplace itself is still this
  repository, so `marketplace add` checks it out: 50 MB in Claude Code and 66 MB in Codex, or
  1.1 MB and 2.2 MB with `--sparse .claude-plugin`, which the README's commands use. The one-line
  `/plugin install ... --marketplace` form was not measured. The cost of the move is a floor: by
  Claude Code's changelog a `git-subdir` source exists from 2.1.69, and installs correctly on git
  older than 2.39 only from 2.1.288. Neither older combination was run here; the README names
  both and points older installs at `npx ffmpeg-skill`.
  Test: `test_plugin_branch_tree_is_the_runtime_set`.
- **The plugin tree is the npm tarball minus `bin/`, plus the manifest, the `skills/` copy and
  the icon.** `bin/install.js` is the `npx ffmpeg-skill` installer: it copies the package into a
  skills folder and shells out to `python3` and `ffmpeg -version`. A plugin host does the
  installing, and the Claude plugin directory's checks read the file as an install-time risk
  (three findings on the 3.4.0 branch, plus a notice that `bin/` will later be accepted only from
  verified organisations). So the tree leaves it out and removes `bin` from its `package.json`,
  which the contract still reads for the version. `.claude-plugin/icon.png` is `assets/icon.png`;
  the directory takes the icon once, at the first submission, so it has to be on the branch before
  that. Same test.
- **The plugin does not register the MCP server.** `mcp/server.py` rides along in the plugin tree,
  but no `.mcp.json` or `mcpServers` entry starts it. In a host that runs a plugin (Claude Code,
  Codex, Gemini CLI) the agent has a shell, and the skill reaches all 42 tools through it; the MCP
  server exposes 12 tools whose definitions are 68 KB (about 17,000 tokens) and would be loaded
  into every session of a host that does not defer tool definitions, for a second route to the
  same scripts. The server is for clients without a shell, which do not install plugins: they get
  it from the MCP Registry entry (`server.json`) or the one-line config in the README
  (`npx -y ffmpeg-skill mcp`). Report this as a defect only with a host that runs plugins, has no
  shell, and cannot add an MCP server by its own config.

