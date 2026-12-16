# ffmpeg-skill design decisions 01 of 24

Verbatim sections moved 2026-12-16 from `kajisho5__ffmpeg-skill/docs/design-decisions.md` when that file was curated into a short index; wording, code pointers and test names are unchanged. Sections, in order: Time limits; Dry run; Colour.

## Time limits

- **`FFMPEG_SKILL_TIMEOUT=0` (or `--timeout 0`) means no limit on any encode or tool run**, including
  the outer ceiling on sibling-script runs and the MCP dispatch, and ffprobe calls through `run()`;
  the short read-only queries outside `run()` (the version, stream-list and encoder/filter-list
  reads) keep their 120 s ceiling, since a hang there is a stall, not a long job. 0 is the documented "off" value, chosen so
  a genuinely multi-hour job can opt out; the default (1800 s) is what protects an unattended
  agent. Code: `_common.child_limit()`, `_common._limit_for()`, `mcp/server.py` `timeout_from_call()`
  (a raw `argv` list's `--timeout` sets the same ceiling as the structured `timeout` key). Test:
  `test_timeout_kills_a_hung_ffmpeg_and_reports_kind_timeout` (the `--timeout 0` case) and
  `test_mcp_argv_timeout_zero_clears_the_outer_ceiling`.
- **The outer ceiling is 4x the per-call limit plus 60 s, not the per-call limit itself.** A tool
  runs several ffmpeg/ffprobe calls (two-pass loudness, copy-then-re-encode fallbacks), each under
  its own limit; the outer ceiling only exists to end a child hung for a non-ffmpeg reason. Code:
  `_common.child_limit()`. Test: `test_sibling_scripts_run_under_an_outer_ceiling`.

## Dry run

- **Measurement passes run under `--dry-run`; only writes are skipped.** `probe`, `check`, `sync`,
  `multicam`, `scenes`, `cropdetect`, `report`, `silence`, `loudness` and `stabilize` run
  ffmpeg/ffprobe to measure, because a plan built on a fake measurement is not a plan. So does
  `overlay` for a multi-line `--text` on FFmpeg 8.0, 8.0.1 and 8.1.0 (one drawtext on a generated
  frame; see "a multi-line `overlay.py --text`" below), `metadata --auto-chapters`, `cut --snap
  beats`, and `render`/`batch`, whose stages run as their own dry runs (audit A236/A193: the
  contract said `none` for these four; a test now derives the list from what each dry run
  decodes, `test_every_tool_that_decodes_under_dry_run_is_in_dry_run_analysis`). The contract lists them as
  `analysis_only`, `probe` included since "After 3.8.11" below (it was `none` with the note that
  ffprobe still runs, while `--analyze` decodes with ffmpeg); every other tool runs nothing. Code:
  `_contract.DRY_RUN_ANALYSIS`. Tests: `test_dry_run_never_runs_ffmpeg_and_writes_nothing`,
  `test_dry_run_plans_rest_on_real_measurements`.
- **When a measured input is an intermediate an earlier dry-run stage would have written**
  (render/batch plans), the measurement is skipped rather than failing the plan, and the skip is
  recorded: a `diagnostics.skipped` entry (`measurement_input_pending`, once per path) beside the
  stderr line, which until the "nothing happens silently" work was the only "note" there was.
  Code: `_common.dry_run_input_pending()`. Test:
  `test_a_measurement_skipped_for_a_pending_input_reaches_the_document`.
- **`join.py --dry-run` plans on an input that does not exist yet, whatever `--on-missing`
  says.** The file is taken for an earlier step's output (render's cut clips, a TTS line): it
  stays in the planned command and is named under `pending` and in `notes`, never under
  `skipped`, which in a dry run as in a real run holds only what the join left out. A real run
  decides on the file as it then is: refused under `fail`, skipped under `skip` -- and refused
  under `skip` too when skipping leaves fewer than two inputs, which the note then says. Its
  probe is the dry-run stub, whose video stream means nothing, so its extension stands in: an
  audio extension -- any this skill reads (`_common.AUDIO_MEDIA_EXT`: `.wav`, `.m4a`, `.aiff`,
  `.caf`, ...), not only the ones it writes -- is taken for a file with no picture, any other
  for one with a picture, and the measured and pending inputs meet the rules a real run applies
  (all without a picture: an audio join; a mix: refused, naming a measured picture before a
  pending one). The guess can be wrong -- an `.mp4` holding only audio is refused as a mix a
  real run would have joined as audio, and batch.py names every intermediate of a `.ogg`,
  `.opus`, `.aac`, `.aif`/`.aiff`, `.caf` or `.wma` source `.mp4`, so a dry run of a batch join
  step over those sources is refused where the real batch completes (batch.py keeps the
  source's extension only for `.wav`, `.mp3`, `.m4a` and `.flac`; widening that changes the
  container a real run writes, and waits for a minor release) -- but a plan that completes and
  a real run that then refuses the mix, after the earlier steps ran, is the worse error. A
  join's audio rate and layout come from the inputs that exist, and `expected_duration` is null
  while any input is pending: the stub's 0 s would count the clip as nothing. The video join's
  planned frame and rate still come from the first input and its xfade offsets from every
  input's length: a pending first input's frame and rate, and the offsets after a pending
  input, are the stub's unmeasured 0x0 / 0 s, and the plan's `notes` say they are placeholders
  rather than borrowing another clip's (#77 made the stub honest instead of plausible). Code:
  `join.preflight()`, `join.main()`, `join.unpending_length()`.
  Tests: `test_join_dry_run_plans_on_pending_segments`,
  `test_render_dry_run_joins_a_trimmed_and_an_untrimmed_audio_clip`.
- **`join.py --on-silent` defaults to `warn`, not `fail`, at a -50 dBFS peak.** Deliberate
  silence exists: a beat of room tone between lines, a music bed's silent intro, a clip whose
  camera audio is to be replaced later. Refusing those by default would break joins that worked
  in 2.2.5, so the default only names the input (`silent`, `notes`, stderr) and a pipeline that
  knows every segment must speak -- TTS lines -- opts into `fail` or `skip`. The measure is the
  whole-file peak, not the mean or loudness: a failed TTS file is digital silence (volumedetect
  reports -91 dBFS) and any real speech peaks far above -50 dBFS even when quiet, while a noisy
  room-tone take can still peak above it and is then (correctly) not called silent; a mean or
  LUFS gate would flag quiet but real narration. An input with no audio stream is never silent
  (the join adds silence for it on purpose), and an unmeasurable level is left to the join.
  Code: `join.find_silent()`, `join.main()`. Test: `test_join_on_silent_names_a_silent_segment`.
- **`verify` accepts `--dry-run` and ignores it.** Its job is to run the tools for real.
  Contract: `_contract.DRY_RUN_NOTES["verify"]`. Since the flag is ignored, the document says
  `dry_run: false` and a `notes` line says the flag was ignored (audit A240: it said `dry_run: true`
  over outputs it had written). Test: `test_verify_ignores_dry_run_and_says_so`.

## Colour

- **A BT.2020-primaries stream is routed through the HDR (10-bit HEVC, tags preserved) path even
  when its transfer is SDR.** `probe` reports it as `hdr: false`, `bt2020_or_hdr: true`,
  `hdr_format: "BT.2020 SDR"` (see "`hdr` is a real HDR signal" below); the editing tools route
  on `bt2020_or_hdr`. The alternative -- 8-bit BT.709 x264 -- would clip the wide gamut without a
  conversion. Code: `_common.probe()`, `_common.video_args()` docstring.
- **`color.py --to-sdr` converts such a stream's gamut without a tone map.** It is already SDR:
  linearised with its own transfer, mapped to BT.709 primaries and re-encoded with the BT.709
  transfer, white and grey stay where they were. The tone map is kept for PQ, HLG, Dolby Vision
  and `--force` on an untagged file; through 2.2.2 it ran on BT.2020 SDR too and darkened white
  from Y 235 to 151. The result says which path ran (`sdr_path`, `notes`). Code:
  `color.is_bt2020_sdr()`. Test: `test_to_sdr_bt2020_sdr_converts_gamut_without_tonemap`.
- **`cut.py --segments --accurate` reads every segment with `-reinit_filter 0`, so a colour-tag change
  inside the source is a label, not a conversion.** The re-cut feeds one `-ss -t -i src` input per
  segment into one concat graph. By default FFmpeg rebuilds the graph at an input's buffer source when
  its frames change colour tags; on 8.1.2 that rebuild at a *later* input deadlocked at 0% CPU (an
  in-band SPS going from untagged to bt470bg/tv, #316), so a 36-segment job sat until `--timeout`.
  With the option the graph keeps the format it was configured with and the retagged frames pass as
  decoded. That is acceptable because no colour conversion in a cut follows the frames' own tags: an
  SDR output is tagged BT.709 explicitly and tag-only (`bt709_tag_args`), and the one conversion a cut
  can carry (a source whose *probed* matrix is BT.601, `bt709_matrix_filter`) takes the source's
  matrix as an explicit input property, so every segment of one source goes through the same one. An
  untagged source (#316's starts untagged) is relabelled, as before, so the BT.601-tagged later
  segment is no different from an untagged one. The rebuild would have converted the retagged side toward the graph's first (unknown)
  tag (the issue's debug log: `csp:bt470bg -> csp:unknown`), not toward BT.709, so it was no closer to
  the output's label. A BT.2020/HDR source
  still takes the HDR path chosen from the first video stream's probe. The cost: a source whose
  frame *size* or pixel format changes mid-stream is no longer refused by concat's own "parameters do
  not match" error; on 6.1 the first-format graph then crashes or stalls the encoder (the stall is
  bounded by `--timeout`). `silence.py` renders through the same `_join_chunk` (#409), so it has
  the flag too. No other tool builds this structure: `join.py`, `multicam.py` and `broll.py` open
  different files without `-ss`; `speedramp.py` and `freeze.py` split one input, and `loop.py`
  reads one concat list. Code: `cut._join_chunk()`. Test:
  `test_every_segment_input_of_an_accurate_join_keeps_the_graph_format` (the planned command, any
  FFmpeg) and `test_an_accurate_join_across_a_colour_tag_change_completes` (the run; it only fails
  where the deadlock reproduces).
- **`escape_drawtext()` drops `'` and `%` from burnt-in text** instead of escaping them. Both
  characters have no reliable escape across the FFmpeg versions in CI; a missing apostrophe is a
  known limitation, a broken filter graph is not. Test: `test_drawtext_semicolon_and_quote_render_as_inert_literal_text`.
- **`grid.py` composites an HDR input into an 8-bit SDR picture without a tone map.** It produces
  a comparison/inspection artefact, not a deliverable; it prints a note when an input is HDR and
  points to `color.py --to-sdr` for a graded conversion. (`look.py` shows an HDR frame through
  `--to-sdr`'s own tone map: "After 3.6.0" below.) `join.py` and `broll.py`, whose output
  is a deliverable, keep the HDR (10-bit HEVC) path. Test: `test_grid_composites_cols_rows_with_labels`.
- **`look.py -o` is used verbatim only for a single `--at` with an image extension**; several frames,
  or `-o` given as a stem, produce `<stem>_<t>s.png` names. Test: `test_hdr_source_stays_hdr_through_reencodes`.
- **`check.py`'s colour row WARNs on a BT.601 matrix and names `export.py`, not `--retag`.** The
  matrix is a tag (#325): a file tagged only `smpte170m`/`bt470bg` is BT.601, not "untagged". Every
  re-encode here converts it to the BT.709 it tags (the entry below; through 2.10.0 nothing did, and
  this fix said to re-export from the master); `color.py --retag bt709` is a stream copy that only
  relabels it, which shifts the colours of BT.601 pixels, so the fix says that too. Untagged 8-bit
  video, or a BT.709 matrix alone, still passes: players assume BT.709. Code: `check.py`, the colour
  row. Test: `test_check_colour_row_reads_the_matrix_tag`.
- **A source with a BT.601 matrix is converted to BT.709 when it is re-encoded; an untagged one is
  not.** Every SDR line but prores is tagged BT.709, and the tags are labels (`bt709_tag_args`), so
  a `smpte170m`/`bt470bg` (or `fcc`/`smpte240m`) source used to come out labelled BT.709 over
  BT.601 pixels: 48.5 dB YUV PSNR against its source on 6.1, every tag-honouring player showing
  shifted colours. `bt709_matrix_filter()` now converts it with the `colorspace` filter (in every
  FFmpeg build, explicit input properties, so no build's tag negotiation decides it). Untagged
  stays a relabel on purpose: players take untagged SDR as BT.709, and converting it is exactly the
  7.1 auto-conversion `bt709_tag_args` avoids. Only the **matrix** is converted; primaries and
  transfer pass through: the matrix is what every decoder applies, SMPTE-C/EBU primaries are
  shown as BT.709 by every player that does not colour-manage, a full conversion moved testsrc2 to
  22.5 dB RGB PSNR from what such a player shows, and a `bt470bg` (gamma 2.8) transfer tag on SD
  material is usually a label, not the camera's curve. The range is left as it is. The filter
  rides on the encoder line as a `-vf` (`video_args()`, `x264_args(source=...)`, export's preset
  line) and `run()` folds it into the
  tool's own graph as its first step (`fold_bt709_matrix()`), so the tools that re-encode one
  source needed no edit of their own; `join`, `multicam`, `broll` and `overlay --video` convert each
  input by its own tags in its own chain (`matrix_chain()`), since one source's tags say nothing
  about another's. Not converted: a stream copy, a prores master, an HDR/BT.2020 source.
  Measured on 5.1.1, 6.1 and a 7.1 development snapshot that predates 7.1's colour
  negotiation (CI runs 8.x): 42.2 dB RGB PSNR between the source decoded
  as BT.601 and the output decoded as BT.709 (24.8 dB for the old relabel), untagged and BT.709
  sources unchanged. Code: `_common/color.py`. Tests:
  `test_a_bt601_source_is_converted_to_the_bt709_it_is_tagged_with`,
  `test_an_untagged_or_bt709_source_is_not_converted`,
  `test_every_reencoding_tool_plans_the_bt601_conversion`,
  `test_fold_bt709_matrix_into_the_tools_graph`.
- **An RGB picture is converted to BT.709 YUV by an explicit `scale`, where it enters; an untagged
  picture that meets a converted one is labelled, not converted.** An RGB picture (PNG/JPEG still,
  logo, emoji PNG, PNG sequence, qtrle clip) has no matrix of its own: FFmpeg gives it one wherever
  the graph first needs YUV, and its default there is BT.601 (5.1.1, 6.1; 7.1+ follows the link's
  tag, "unknown" = BT.601), so through 2.10.1 every such output was BT.601 under a BT.709 tag: pure
  red decoded (255,24,0), green (0,216,0), mean ΔRGB 8.8 / max 38.9, on 5.1.1, 6.1, 7.1.1 and 8.1.3.
  `scale=out_color_matrix=bt709:out_range=tv,format=…` pins the conversion, so no build's default or
  negotiation decides it: a source gets it as the encoder line's `-vf` (`bt709_matrix_filter()`,
  folded like the BT.601 one, `format=yuv444p` so the tool's own scaling still sees full chroma), a
  still a tool made RGBA (`overlay --image`, emoji, `waveform --image`'s composite) at the end of its
  own chain (`rgb_chain_to_bt709()`, `yuva420p` for overlay). Converting the logo there, not letting
  the overlay filter do it, matters for the video too: with an RGBA input `overlay=format=auto`
  composites in RGB, so the whole main picture went to RGB and came back BT.601 (9.04 mean / 40.6
  max on a BT.709 main with 5.1.1/6.1, 7.93 / 37.4 untagged on every build); with a `yuva420p` logo
  it composites in YUV and the main's pixels are not touched. A palette PNG is expanded to RGB first:
  swscale converts a palette with fixed BT.601 whatever `out_color_matrix` says (9.1 → 0.9 mean on
  5.1.1/6.1). A JPEG probes as `yuvj420p`/`bt470bg` and is a BT.601 source like any other.
  `grid.py` converts each cell by its own tags (`matrix_chain()`): it is an inspection sheet, but one
  whose cells are compared with each other, and on 7.1+ `xstack` converted the cells to one
  another's matrix, so a BT.601 cell first took the BT.709 cell with it. FFmpeg 7.1+ negotiates one
  colourspace for all inputs of a mixing filter and converts the rest to it, taking "unknown" as
  BT.601: with a converted logo the *untagged main* shifted (7.08 mean / 25 max on 7.1.1 and 8.1.3,
  already 7.93 / 37.4 before this fix on 8.1), or the converted picture was converted back. So where
  a converted picture meets an untagged one, the untagged one is labelled BT.709 (`setparams`, tags
  only; `label_chain()`), which is what the output's tag says it is: no conversion is left to
  negotiate, and on 5.1/6.1 the label changes nothing. It is applied only there (a still over the
  video, a grid with a converted cell, and since 2.10.3 a `join`/`multicam`/`broll`/`overlay --video`
  with a converted clip, where an untagged clip beside a BT.601 one was shifted on 7.1+: 7.08 mean /
  25.0 max with the BT.601 clip first, 9.12 / 40.1 with it second, on 7.1.1 and 8.1.3), so a
  one-input re-encode and a mix of all-untagged sources keep their commands. An already tagged
  BT.709 clip beside an untagged one needs the same label (#696): in both input orders the second
  picture shifted even when the two inputs held identical samples. Grid, join, broll and multicam
  now share this decision in `mix_color_chains`. Known on FFmpeg 7.0.x only (not in CI): its
  `colorspace` filter does not declare the
  converted link, so a BT.601 clip *first* in `grid`/`join` still takes the others with it; the fix
  would change #332's conversion filter for every tool, so it is left. Code: `_common/color.py`,
  `_common/decision.py`. Tests:
  `test_an_rgb_or_jpeg_source_is_converted_to_the_bt709_it_is_tagged_with`,
  `test_a_still_composited_over_the_video_is_converted_to_bt709`,
  `test_grid_converts_each_cell_by_its_own_tags`,
  `test_mixing_tools_label_an_untagged_clip_beside_a_converted_one`,
  `test_an_rgb_source_or_a_still_is_converted_to_the_bt709_it_is_tagged_with`,
  `test_still_and_rgb_tools_plan_the_bt709_conversion`. These tests' "untagged" clips were tagged
  bt709 when the fixtures were made by FFmpeg 7.1+ (the scale that drew them labels its output, and
  x264 wrote that label): they are relabelled unknown before the encode since 2.10.3, so 7.1+ CI runs
  the untagged case too.
- **A colour the skill draws is drawn in the BT.709 its output is tagged with: on FFmpeg 7.1+ by
  labelling an untagged picture, before 7.1 by drawing on an RGB copy and keeping every pixel the
  drawing did not touch.** A pad, `tpad`, `rotate` fill, `drawtext` font/box/border colour or libass
  colour is turned into YUV by the drawing filter itself (`ff_draw`): with BT.601 on 5.1-7.0 whatever
  the picture is tagged, with the link's colourspace from 7.1 on, "unknown" read as BT.601; `drawbox`
  uses BT.601 on every version, the `color`/`gradients` sources and an RGBA layer went through the
  encoder line's BT.601 default. Through 2.10.2 every drawn colour was BT.601 under the BT.709 tag
  (pure red (255,24,0), pure green (0,216,0): 8.80 mean / 38.9 max ΔRGB on 5.1.1, 6.1, 7.1.1 and
  8.1.3; on 7.1+ only a BT.709-tagged or converted source's pads were right). `drawn_chain()` picks
  the cheapest way that is exact on each build. 7.1+: the untagged picture is labelled BT.709
  (`label_chain()`, tags only) and the filters follow the label; generated ASS says `YCbCr Matrix:
  None`, because 8.x's `ass`/`subtitles` read an absent header as BT.601 whatever the link says
  (FFmpeg's own SRT header already says None). Before 7.1 nothing makes `ff_draw` use another matrix,
  so the drawing runs on an RGB copy (`rgb_island()`: in RGB a colour is written as it is, converted
  back with BT.709), and maskedmerge takes the drawn copy only where it differs from the same round
  trip without the colour: the RGB round trip is not lossless, so the untouched pixels come from the
  YUV picture itself (bit-identical, `--quality 0`). The alternatives: a numeric pre-compensation of
  the colour (the RGB that BT.601 maths turns into the BT.709 YUV) is out of gamut for saturated
  colours -- pure red needs G = -27, and clamped it is as wrong as before (22.6 max), 15% of the RGB
  cube cannot be reached; drawing everything in an RGB copy without the mask changes the whole
  picture; the island on every build costs four scales per frame where 7.1+ needs none, and on 8.x
  an RGB link with a non-None ASS header is drawn in limited range. Boxes, bars and backgrounds are
  colour sources made in RGB and converted (`rgb_chain_to_bt709()`, as #333's logos): a `graphics.py`
  template with a box of chroma draws all its boxes as overlaid colour layers, in their order and
  under its text, which also ends drawbox's 4:2:0 quirk of blending chroma four times over (a 0.55
  box was ~0.96 opaque in colour; the layer blends at the stated alpha; a box starting on an odd row
  or column, which overlay cannot place in 4:2:0, gets a transparent first row/column, so it covers
  the drawbox's pixels); `background.py`'s `color`/`gradients` and `waveform.py`'s plate and RGBA waves are
  converted where they are made. Only a colour whose 8-bit YUV differs between the two matrices
  (`is_neutral_color()`: not a grey, not graphics.py's near-black 101418) changes a command, so the
  default black pads, white text and black/grey boxes plan what they did -- except, before 7.1, on a
  full-range picture in a plain format (next entry), where greys were drawn in the wrong range too.
  Not converted: a GIF export (its pad, if a GIF preset ever had one, would be drawn and read back
  with the same BT.601), a prores or HDR line,
  a caller's own `--ass` file (its colours and YCbCr header are the file's, as libass/FFmpeg read
  them), and the drawn marks on the PNG contact sheets of `look.py`/`scenes.py` (RGB outputs, not
  tagged video; since #410 their picture is read as BT.709, so `look.py --safe`'s red shading, drawn
  by drawbox in BT.601, is a few codes off on an untagged source). Code:
  `_common/color.py` (`is_neutral_color`, `rgb_island`), `_common/decision.py` (`drawn_chain`,
  `pad_filters`), and each drawing tool. Tests: `test_a_pad_fill_or_background_lands_in_the_bt709_its_output_is_tagged_with`,
  `test_drawn_text_and_boxes_land_in_the_bt709_their_output_is_tagged_with`,
  `test_a_picture_that_only_passes_through_keeps_its_pixels`, `test_drawn_colours_are_drawn_in_bt709`.
- **Where pictures are mixed, or drawn on before FFmpeg 7.1, a full-range picture is taken to limited
  range first (#410).** Full range comes as a `yuvj` format (H.264/HEVC/JPEG), which every `scale`
  and `format=yuv420p` here converts by name, or as a plain format tagged `pc` (VP9 and AV1 full
  range, any 10-bit full range), which passes through untouched. concat, xfade, xstack and overlay
  mix samples, not colours, so such a clip beside a limited one in `join`, `multicam`, `grid`, `broll`
  or `overlay --video` was shown in the other's range (C03028 came out C9251B on 6.1), and so were the
  limited-range RGB layers #333 converts (graphics.py's boxes and bars, emoji, `overlay --image`)
  over a full-range main (30B050 came out 37A757). Each such picture's chain now ends with
  `scale=out_range=tv` (`range_chain()`, `layer_base_chain()`; a `yuvj` one also gets its plain format
  name), so every picture the filter mixes is limited and the output is limited, tagged so. The input
  range is left to `scale`, which reads it from each frame: 6.1's scale already turns a full-range
  plain-format frame limited at any resize, so a stated `in_range=pc` would convert some frames twice.
  Before 7.1 `ff_draw` also takes the range from the pixel format alone, so black was drawn 101010 and
  white EBEBEB on such a picture, and `rgb_island()` read a picture 6.1 had already made limited (or a
  10-bit one, drawn on as 8-bit) as full range, oversaturating a colour; `drawn_chain()` takes it to
  limited range there and draws in limited range, greys included. 7.1+ draws in the link's range and
  its drawing commands are unchanged. A one-input re-encode with no drawing keeps the range it had
  ("The range is left as it is" above still holds for the matrix conversion). Not done for an HDR or
  prores line, as `matrix_chain()`. Code: `_common/color.py` (`is_full_range`,
  `limited_range_filter`, `as_limited`), `_common/decision.py` (`range_chain`, `layer_base_chain`,
  `drawn_chain`). Tests: `test_mixing_tools_take_a_full_range_clip_to_limited_range`,
  `test_a_colour_drawn_on_a_full_range_picture_lands_in_its_range`,
  `test_converted_layers_on_a_full_range_main_land_in_its_range`, `test_audit_g_colour_plans`,
  `test_drawn_colours_are_drawn_in_bt709`.
- **An untagged SDR source is labelled BT.709 where a tool turns it into RGB for a picture file
  (#410).** `look.py`'s frames, compare images and contact sheet, `scenes.py --sheet` and
  `export.py --preset gif` let FFmpeg convert to RGB, and that conversion reads "unknown" as BT.601
  (C03028 came out B31F28) while every encoder line here takes untagged SDR as BT.709. The frames are
  labelled first (`bt709_label_filter()`, tags only), as #333's mixing filters do; a tagged source is
  read by its own tag, an HDR one is tone-mapped as before. Test:
  `test_rgb_views_of_an_untagged_source_read_it_as_bt709`.
- **`color.py --retag` rewrites the colour description the stream itself carries, and checks it.**
  H.264, HEVC, MPEG-2, AV1 and VP9 keep it in the bitstream (VUI, sequence header, frame header).
  Decoders, ffprobe included, read that before the container's `colr`/Colour. Through 2.10.10 the
  stream copy set only the container's tags (`-colorspace`/`-color_primaries`/`-color_trc`), so a
  source that carried tags in the stream kept them and the run said `completed` (6.1 and 8.0.1
  alike). The copy now also runs the codec's `*_metadata` bitstream filter (`-bsf:v:0`, in every
  FFmpeg from 5.0 and in each captured `tests/fixtures/ffmpeg_bsfs_*`). That filter rewrites
  headers only, so the copy stays lossless. The range flag is written as the probed range, because
  `h264_metadata` sets limited when the VUI had no signal type. A missing filter is a re-encode,
  not a refusal. Every run probes its output twice: ffprobe's stream tags and the first decoded
  frame's. From 8.1, ffprobe's stream tags follow the container's `colr` while the H.264 decoder
  still outputs the VUI's, so the stream tags alone passed a container-only copy there. A frame
  tag may be unspecified (8.1's ProRes decoder leaves frames untagged), but not different. Other
  tags after the copy mean a re-encode, said in
  `reencoded` and `notes`; other tags after the re-encode mean `kind: verification`. ProRes has no
  filter that writes every target (its transfer field has no BT.601), and ffprobe reads its
  container tag, so ProRes is a container retag. Code: `color.retag()`, `color.retag_bsf()`.
  Tests: `test_color_retag_rewrites_the_tags_the_stream_itself_carries`,
  `test_color_retag_fallback_keeps_extra_audio_and_subtitles_when_it_can`.
- **`--retag`'s re-encode puts the tags on the frames (`setparams`), not in output options.** From
  FFmpeg 7.1 `-colorspace` feeds the graph's colourspace negotiation and the encoder takes the
  frames' tags. A bt709 source retagged bt601 came out with a converted matrix and bt709
  primaries/transfer on 8.0.1 and 8.1.3, its pixels changed. setparams labels the frames, which
  every version's encoder writes: identical pixels and the requested tags on 6.1.1, 7.0.2, 8.0.1
  and 8.1.3. The same rule as `bt709_tag_args()`: on 7.1+ a tag is never an output option on a
  frame that does not already carry it. The other users of those options (`_cpu_encoder_args`,
  `_x265_hdr_default`, `_vt_args`) pass an HDR source's own probed tags, which its frames carry,
  so they convert nothing; one whose probe lacks a tag gets a default there, and that path is
  unchanged here. Code: `color.retag()`. Test:
  `test_color_retag_reencode_fallback_labels_the_frames`.
- **`--correct` converts through bt601 on both legs** (not bt709), because on every tested
  FFmpeg the 709 round trip through 8-bit 4:2:0 loses ~5 dB more than 601. Code:
  `color.py _rgb_stage()`. Test: `test_color_correct_identity_holds_on_a_bt709_tagged_source`.
  This is a YUV picture's working space: the pair cancels because the picture comes in as YUV (an
  RGB source too on the H.264 line, which converts it to BT.709 first). An RGB source (neither HDR nor BT.2020) on an alpha
  line (`--keep-alpha`) meets no matrix on the way in (and the way in names none: with
  `scale=in_color_matrix` on RGB frames, FFmpeg 7.1 wrote BT.601 samples whatever the way out
  asked for), so the way out decides what the file holds:
  bt709 on a line that stores YUV, which is then tagged BT.709 (#496, see "the alpha path beyond
  export"), bt601 on one that stores RGB, where FFmpeg converts back with that default. Code:
  `color.py working_matrix()`. Test: `test_an_alpha_line_shows_the_colour_of_its_source`.
  `--temperature` at its default 6500 adds no term: `colortemperature=temperature=6500` is not an
  identity (it tinted grey 808080 to 7E7E7B, #410). Test: `test_color_correct_defaults_leave_grey_grey`.
- **`--lut` converts through BT.709 on both legs, in float RGB** (#410). A LUT maps the RGB the picture
  really shows, so its legs are the picture's own matrix (BT.709, or BT.601/RGB already converted to
  it on the encoder line), not --correct's working space. Left to libavfilter they disagreed (in by
  the frame's tag, out by swscale's BT.601 default) and an identity LUT shifted every colour (2FAE4E
  to 249A4B); with `gbrpf32le` an identity LUT returns what `--lut-strength 0` does on 6.1, 8- and
  10-bit, limited and full range. A blend (`--lut-strength` below 1) is made in that RGB too. Code:
  `color.py lut_legs()`. Test: `test_color_lut_identity_returns_the_picture`. An RGB source on an
  alpha line takes `working_matrix()`'s legs, as `--correct` does: its qtrle/PNG line got BT.709
  legs and FFmpeg's BT.601 conversion back, and an identity LUT wrote 30C050 as 3CD753 (#496).

