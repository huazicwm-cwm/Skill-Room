# ffmpeg-skill design decisions 16 of 24

Verbatim sections moved 2026-12-16 from `kajisho5__ffmpeg-skill/docs/design-decisions.md` when that file was curated into a short index; wording, code pointers and test names are unchanged. Sections, in order: After 3.8.13 — frame size, colour tags, delivery limits and verify's outputs (#463, #464); After 3.8.13 — tests, CI, distribution and the site (#467); After 3.8.14 — odd positions, the CFR conform and the timeline's aspect (#512, #506).

## After 3.8.13 — frame size, colour tags, delivery limits and verify's outputs (#463, #464)

- **A BT.2020 source with no transfer tag is re-encoded as `bt2020-10`, not HLG** (A153).
  `probe()` reads BT.2020 primaries without a transfer tag as `hdr: false`, "BT.2020 SDR"; the
  10-bit line filled the missing tag with `arib-std-b67`, so the output read back as HLG, an HDR
  signal the source never was. Leaving the tag out would also be honest, but the x265 VUI needs a
  value and every other tag on the line is written; `bt2020-10` is the SDR curve BT.2020 defines
  (the same function as BT.709's) and reads back as what probe called the source. An HDR signal
  with no transfer tag (Dolby Vision whose base layer is untagged) keeps the HLG default it had.
  Code: `_common.decision.source_transfer()`. Test:
  `PictureTests.test_an_untagged_transfer_is_not_written_as_another_signal`.
- **`color.py --to-sdr --force` labels a frame missing a colour tag with what the chain assumes**
  (A161's sibling): on FFmpeg 6.1 zscale's `pin` does not reach a frame whose own primaries are
  unspecified ("no path between colorspaces"), so a file with no tags failed as `kind: ffmpeg`.
  A `setparams` with the chain's assumptions (PQ, BT.2020) comes first when a tag is missing; a
  fully tagged source's chain is unchanged. The note names the transfer and primaries the chain
  read. Code: `_common.color.hdr_to_sdr_chain()`. Test:
  `PictureTests.test_to_sdr_force_on_a_non_hdr_file_says_what_it_read_it_as`.
- **A pixel offset the caller gives is not moved by a filter's chroma rounding** (A157): fixed
  for `crop.py` and `redact.py` in 3.8.11 ("After 3.8.10", A170: `crop=...:exact=1`, and the
  redaction patch padded by a transparent column/row so the luma of exactly the asked rectangle
  is replaced). A layer `overlay.py --position x,y` places at an odd x or y still lands one pixel
  up or left on 4:2:0 (FFmpeg 6.1.1's overlay at 1,1 draws at 0,0): #512.
- **A media output with no file extension is refused before ffmpeg** (the sweep of A159): every
  tool that writes media gave it to ffmpeg, which failed as `kind: ffmpeg` after the run had
  started, and the dry run completed. `run()` refuses it as `kind: input`,
  `output_extension_missing`, unless the command names a format with `-f` after its last input.
  An unknown extension (`out.xyz`) is still left to the muxer: telling which of FFmpeg's 200-odd
  muxers a build has would cost a process per run. (Changed by #558, "After 3.13.2 — file names": it is
  refused, and the build is asked only for an extension outside the common ones.) Side files are not checked, and `look.py` takes
  an `-o` without an image extension as a stem in every mode (`<stem>_sheet.png`,
  `<stem>_vs_<other>_<i>_<t>s.png`, `<stem>_<t>s.png`), as the decision above already said for
  `--at`. Code: `runner._check_output_extension()`. Tests:
  `ContractTests.test_a_media_output_with_no_extension_is_refused_before_ffmpeg`,
  `AnalysisTests.test_look_takes_an_o_without_an_image_extension_as_a_stem_in_every_mode`.
- **A proxy is never wider than its source, and never under 2 px** (A162). A proxy exists to be
  smaller; the default `--width 640` upscaled a smaller source, and an explicit `--width` above the
  source width is capped too, with a `notes` line, rather than refused: the caller's intent ("at
  most this wide") is met. Test: `DeliveryTests.test_proxy_is_never_wider_than_its_source`.
- **`sphere.py`'s vertical field of view follows from the others unless given** (A163):
  `2 atan(tan(h/2) H/W)`, which keeps the pixels square. A pair the caller gives is drawn as
  given (a squeezed view can be what is wanted) with a `notes` line saying how far from square it
  is, past 0.5 %. Test: `EditingTests.test_sphere_default_view_has_square_pixels`.
- **`stabilize.py --zoom` is the only zoom** (A156): vidstab's `optzoom` is 0. Its default (1)
  adds an "optimal" static zoom on top of `--zoom`, which made `--zoom 0` ("keep the original
  framing") and `--crop black` mean nothing. The default output changes: it keeps the framing and
  shows (stretched, or black with `--crop black`) the edges stabilizing reveals; `--zoom N` crops
  them away. Test: `PictureTests.test_stabilize_zoom_zero_keeps_the_framing_and_shows_the_edges`.
- **A platform preset that keeps the source's frame rate conforms one above the platform's
  `fps_max`** (A115) to the source rate over the smallest whole divisor within it (120 to 60,
  119.88 to 59.94, 100 to 50), so each output frame is a source frame and motion keeps its
  cadence. Today that is the youtube family; the other platform presets already write 30 fps.
  Test: `DeliveryTests.test_a_platform_preset_writes_what_its_platform_check_passes`.
- **`export.py --max-mb --normalize` re-encodes the sound at the preset's bitrate** (A112), the
  one the size budget subtracted. loudness.py's own true-peak bitrate raise is off there: a file
  over the size the caller set is the larger miss, and a true peak still over the ceiling is
  reported as before. Without `--max-mb` nothing changes. Test:
  `DeliveryTests.test_export_max_mb_with_normalize_stays_under_the_limit`.
- **`probe.py --field` prints a string as itself and any other value present as JSON** (A123); a
  missing field is an empty line, as it always was (kept for callers that test for one). With
  `--json` or `--json-brief` every line is JSON: a string is quoted and a missing field is `null`.
  A string stays bare without them so `$(probe.py f --field video.codec)` keeps working. Tests:
  `AnalysisTests.test_probe_field_prints_json_not_python`,
  `AnalysisTests.test_json_brief_alone_prints_the_json_document`.
- **`verify.py` forwards `--overwrite` and `--fast` to its steps, and `--keep` alone keeps the
  outputs in a folder it names** (A119, A120); stems never collide, compared case-folded (A121).
  `--hw` is not forwarded: verify.py has no such flag. Without `--overwrite` a rerun into the same
  `--out` still fails each step on its existing output (every tool refuses to replace one). A name
  it generates that is another input (`clip.mp4`'s `clip_cut.mp4` beside it in a folder verified
  into itself, a link or another case of the name included) refuses the whole run before anything
  is written, `--overwrite` or not: each step checks its output against its own input only. Tests:
  `AnalysisTests.test_verify_stems_never_collide_and_its_outputs_are_where_it_says`,
  `AnalysisTests.test_verify_never_writes_a_name_that_is_another_input`.
- **`straighten.py --fit crop` writes the displayed frame's own size** (A154): fixed in 3.8.11
  ("After 3.8.10", A235). `EditingTests.test_straighten_crop_fit_writes_the_source_frame_size`
  pins it at every angle tried.
- **`fit.py --method trim` from 0 does not seek** (A158), so its subtitle and data tracks are
  kept as for any tool that leaves the timeline alone ("Subtitle/data tracks are kept where the
  picture's timeline is untouched", above). A cue that runs past the trim is kept whole, as
  export's platform trim keeps it, so the container can be longer than the picture by the rest
  of that cue. Test: `EditingTests.test_fit_trim_from_the_start_keeps_the_subtitle_track`.

## After 3.8.13 — tests, CI, distribution and the site (#467)

- **Decoded audio is still the whole file, at 4 bytes a sample** (A217). `decode_pcm_mono()` returns
  an `array('f')` instead of a list of Python floats: about 8 bytes a sample at the peak (the
  decoder's s16 bytes, a 16-bit copy, the floats) against about 72 to 81, so an hour at 8 kHz
  peaks at about 230 MB, not 2.3 GB, and an hour of `scenes.py --beats` at 22.05 kHz at about
  640 MB; 4 bytes a sample are held after the decode. It is not
  streamed: `scenes.py`'s speech ratio and onset refinement, `loop.py`'s seam and `sync.py`'s
  correlation read the samples themselves, not only an envelope, and a streamed envelope for some
  callers would be a second decode path with its own clock. Every value is the float the list
  held (a 16-bit sample divided by 32768 is exact in a float32). Code: `_common/probe.py`
  `decode_pcm_mono()`. Test: `test_decoded_pcm_is_four_bytes_a_sample_and_the_same_values`.
- **`contract --json --tool NAME` narrows `tools` and nothing else** (A220). The other keys stay
  whole, `provides` and `capability_map` included (a few KB together; they map ids to tools across
  the skill), so a consumer reads the same document shape with or without the flag and the 3.x
  promise that no key of `contract --json` is removed holds for it. One tool is about 55 to 85 KB
  against about 950 KB. An unknown name is refused with the list; `doctor` refuses the flag, since
  `doctor --json .tools` is already one short entry per tool. Code: `_contract.main()`. Test:
  `test_contract_tool_selects_entries_and_refuses_an_unknown_name`.
- **The lint for unused imports is a test, not a CI step** (A224). `tests/test_contract.py` walks
  the shipped modules (`scripts/`, `scripts/_common/`, `mcp/server.py`) with `ast`, so it runs in
  every job that runs the contract tests, on every OS, and needs no linter: a pip-installed one in
  CI would be the first third-party tool the gate depends on, and its version would move the
  result. `_common/__init__.py` and `_common/text.py` are left out: they import names for their
  callers. A `noqa` comment on the import line exempts it. Unused variables and dead functions are
  not checked (A224's two of each were removed by hand). Test:
  `test_the_runtime_imports_nothing_it_does_not_use`.
- **Bytecode is kept out of the npm package by `files`, not by `.npmignore`** (A222). With `files`
  set, npm 10 packs everything under a listed directory whatever `.npmignore` says, so the negated
  entries `!**/__pycache__/**`, `!**/*.pyc` and `!**/*.pyo` end `files` and `release_check.sh`
  fails a tarball with a `.pyc` in it. `.npmignore` stays, saying why it is not enough. Test:
  `test_npm_package_leaves_out_python_bytecode`.
- **A demo whose second command uses a measured value runs that value and stops when the gallery
  prints another** (A243, A244). `docs/demos.md` is written by replaying the builders with nothing
  run, so it can print only a constant (`CROPDETECT_GALLERY_RECT`, `SCENES_GALLERY_SEGMENTS` in
  `demos/build.py`). A real build reads the measurement (cropdetect's `crop`, the `--edl` ranges),
  and nothing measured or a value other than the constant is a `BuildError`, so the command under
  a picture is the one that made it. A different FFmpeg that measures the synthetic fixtures
  differently fails the build until the constant and the page are updated; that is the intent.
  Test: `test_a_demo_runs_the_measured_value_and_the_gallery_prints_it`.
- **The agent eval installs the shipped skill and watches the checkout; it does not sandbox the
  agent** (A271, A274). `evals/run_agents_25.sh` installs each run's skill with `bin/install.js
  --dir` (the set `npx ffmpeg-skill` installs: no evals, answer keys or tests) instead of linking the
  checkout, and compares the checkout's state before and after every run (`git status
  --porcelain`, the tracked files' diff against `HEAD` and the untracked files' hashes): a run
  that changed it is named in `RUN_DIR/<id>/.tree_changed` and the script exits 1. A `RUN_DIR`
  inside the checkout that git does not ignore is refused before anything is staged, rather than
  left out of the comparison: leaving out a folder that holds tracked files would hide edits to
  them. The state carries `HEAD` and the index as well (a run that commits its edit leaves the
  status clean; one that only restages leaves the status line and the diff against `HEAD`), an
  untracked link is hashed as its target's name without being followed,
  and a snapshot git cannot take stops the script with exit 3 before the agent starts: two failed
  snapshots are not an unchanged checkout. The agent still
  runs as the caller, with the caller's HOME and environment and `bypassPermissions`: `claude -p`
  reads its sign-in from HOME, and a headless run cannot answer a permission prompt. Run it in a
  container or a throwaway account when that matters. Tests:
  `test_the_agent_eval_installs_the_shipped_skill_and_watches_the_checkout`,
  `test_the_agent_eval_sees_a_second_edit_and_refuses_a_run_dir_it_would_see`.

## After 3.8.14 — odd positions, the CFR conform and the timeline's aspect (#512, #506)

- **A VFR source is conformed by the `fps` filter, in the picture's graph; the encoder line keeps
  `-fps_mode cfr -r` as well, and then moves no frame.** The encoder line's conform alone let a
  frame fall up to about two frames behind its slot before it dropped one: on a 30 fps clip with
  two runs of six frames dropped (27 fps on average) every tool through `cfr_args` wrote flashes
  18 and 56 ms after their beeps and a picture 74 ms longer than the source's. The filter takes
  the nearest frame for every slot; on that clip each of those tools wrote every flash 18-19 ms
  after its beep (within half a 27 fps frame) and a 4.000 s picture (FFmpeg 6.1.1). It is the last
  filter of a plain `-vf` chain, and the first of a `-vf` that is a graph of its own
  (drawn_chain()'s split/maskedmerge for a colour with chroma, `pad_filters()`'s blur pad in
  `fit.py --fit blur`/`--pad-fill blur` and `export.py`; `chain_with_rate()` places a rate that is
  not cfr_args()'s the same way) and of a `-filter_complex` graph
  that composites onto the main picture without moving it in time (`overlay`, `redact`, `broll`,
  `graphics`, `caption`'s emoji route, `color --keep-alpha`): FFmpeg 6.1's overlay and maskedmerge
  end their output at the last frame's start, so an fps filter after them lost the last frame
  (3.963 s of 4; `export.py --preset reels --pad-fill blur`, whose `-r 30` was appended after the
  blur pad, wrote 119 frames of a 4 s 30 fps picture). `fit.py` conforms after any retiming and
  ahead of the frame's own filters. `pad.py` conforms right after `tpad`, inside its drawn chain: in front of it the
  padding was rounded to the 27 fps grid on top of the frames' own rounding (37 ms late). After 3.9.0 it conforms ahead of `tpad`, the padding counted in the delivered
  rate's frames and the sound delayed by them (#538, in that section).
  `cfr_at_input()` raises when such a graph does not read the main picture exactly once, so no
  graph goes unconformed without a word. A graph that moves frames in time closes on the delivered
  rate (`speedramp.py`, `freeze.py` inside the clip) or takes the filter after its concat (`cut.py
  --segments`). `speedramp.py` gives each segment the frames between its retimed ends on the
  whole output's grid (its picture shifted by under half a frame onto that grid, padded by two
  clones and cut to the count; its sound padded or cut to its own sample count) and joins the
  two streams by separate concats: each segment's own length rounded to the grid drifted (eight
  0.5 s segments at 1x of the 27 fps clip held 14 frames each and put the last flash at 3.630 s
  for 3.5), and one concat over both started each segment after the longer of its two streams.
  The joined picture's timestamps are rebuilt from its running frame count
  (`setpts=N*den/(num*TB)` and a closing `fps` on the delivered rate): FFmpeg 6.1.1's video-only
  concat ends a segment at its last frame's timestamp, so a one-frame segment had no length, and
  three in a row put the rest of the picture a frame early (0.267 s for 0.3). A segment that falls
  wholly inside a VFR source's gap holds no source frame and still comes out empty. The rate is cfr_args()'s own, so a 29.97 average is still written as `29.97`. A
  rate the caller names (`--fps`), an `export.py` social preset's `-r 30`, a youtube preset's
  divided rate for a source above the platform's limit (120 to 60: `_platform_rate_args`, after
  3.8.11) and `fit.py --method speed`'s retimed picture (the picture only: its `atempo` track keeps
  its own length, see "After 3.8.11"; with `--fps` the retimed picture goes to that rate at once,
  where `fps=30` then `fps=60` kept 60 of a 2x speed-up's 120 pictures) go through the same filter (a 1.11x speed-up of a constant 30 fps clip
  showed each flash 50 ms late; the 30 fps social presets measured no shift on that VFR clip
  before or after). `grid.py` already conformed each cell with `fps=`, and `join.py` measured
  18-19 ms before the change; both are unchanged. Not changed, each with its own cause:
  `speedramp.py` puts its sound 21 ms early (atempo; a segment at 1.0 on a constant-rate clip, 40
  ms after a 0.5x segment), so its test measures the picture alone; and a `freeze.py --at` inside
  a VFR gap writes the picture after the hold early (56 ms at `--at 0.15`, 93 ms at `--at 2.2` on
  that clip). `reverse.py` is not changed either: `reverse` hands its frames the forward
  timestamps in order, so a reversed VFR picture keeps its gaps where they were in forward time
  and showed each flash 0.19 s late on that clip (its closing rate is already the delivered one,
  A234). Conforming before the `reverse` filter puts it within half a frame but can drop the
  source's last frame before the reversal (one that falls past the delivered grid's last slot),
  which `test_reverse_of_a_variable_rate_clip_opens_on_its_last_frame` pins; that is left for a
  decision (#512). After 3.8.20 all three are changed (#523, in that section). Code: `decision.cfr_filter()`, `with_cfr()`, `cfr_at_input()`,
  `graph_with_cfr()`, `chain_with_rate()`, `speedramp.main()`. Tests:
  `test_a_variable_rate_conform_keeps_each_picture_within_half_a_frame`,
  `test_a_speed_change_puts_each_picture_within_half_a_frame`,
  `test_speedramp_segments_hold_the_frames_between_their_retimed_ends`,
  `test_a_one_frame_speedramp_segment_keeps_its_length`,
  `test_a_speed_change_to_a_named_rate_keeps_every_picture`,
  `test_a_rate_conform_ahead_of_a_composite_pad_keeps_the_last_frame`.
- **A VFR hold is counted at the rate its frames are cloned at.** `freeze.py` counted `--hold` in
  frames of the average rate and `tpad` cloned them at the nominal one, so 1 s held 27 frames
  spaced 1/30 s (0.9 s) while the sound was padded by 1 s. The count, and the sound's pad, are now
  in frames of the nominal rate. After 3.8.20 a hold inside the clip clones frames of the
  delivered rate, the picture being conformed as it is decoded, and is counted in those (#523).
  Code: `freeze.main()`. Test: the `freeze` case of
  `test_a_variable_rate_conform_keeps_each_picture_within_half_a_frame`.
- **An `overlay.py` layer lands at its position in luma; the chroma sample on an odd edge is
  shared.** `overlay` places a layer on a 4:2:0 picture on the chroma grid, so an odd x or y was
  taken down to the even one before it (`--position 11,13` drew at 10,12; a right-aligned,
  bottom-aligned or centred layer whose position came out odd moved the same way). The position is
  computed from the main picture's and the layer's sizes (its integer part, as overlay takes it);
  where it is odd the layer gets a transparent column or row on that side (in RGBA for an
  `--image`, at 4:4:4 for a `--video` layer) and is overlaid at the even position before it. A
  4:2:0 chroma sample on that edge covers a pixel inside the layer and one outside, so it is half
  mixed: there is no exact answer at that resolution, as for `redact.py` (A170). A dry run whose
  input or layer does not exist yet has no sizes and plans the expressions as before. `--text`
  (drawtext) was already exact. The layer's own size is computed for the position as `scale`
  computes it (`-1`/`-2`, rounded half away from zero); the pad is written in `iw`/`ih`, so the
  layer is never resized by it. An `--image` that stores non-square pixels is made square at its
  display aspect first, as a `--video` layer is (square_pixels(), #411): the position was computed
  from its displayed size while overlay received the stored one, so a 100x100 PNG at SAR 2:1 sat
  at x=120 of a 320 px main, 100 px wide, for `top-right --margin 0`. Code: `overlay.on_grid()`.
  Tests: `test_an_overlay_lands_where_its_position_says_in_luma`,
  `test_an_image_layer_with_non_square_pixels_is_placed_at_its_displayed_size`.
- **`fit.py --fit crop` keeps its crop offset even by widening the scaled frame, not with
  `crop=exact=1`.** `crop` floored the computed offset `(in_w-out_w)*crop_x` to the chroma grid,
  so over an odd margin `--crop-x 1` kept one column of the margin and lost the source's last
  column, and a centred crop sat a pixel left of / above the centre. The scaled frame is now the
  size `force_original_aspect_ratio=increase` gives, with the margin on each axis rounded up to a
  multiple of 4 (at most 3 px more on the cropped axis, a scale off the source's aspect by under a
  pixel), and the offset is computed in the tool, to even: `--crop-x/-y` 0, 0.5 and 1 land on the
  edge or the centre exactly, any other anchor on the even offset nearest it, with a `notes` line
  naming the axis, the offset asked and the one applied (`--crop-x 0.25` over a 36 px margin: 10
  px, not 9). This is
  `straighten.py --fit crop`'s rule (A235). `exact=1` keeps the scale but puts the chroma half a
  sample off the luma on an odd offset. A dry run whose input does not exist yet plans the old
  expressions. Code: `fit.main()`. Test:
  `test_fit_crop_anchor_lands_on_the_edge_or_the_centre_it_names`.
- **A one-clip `--export-timeline` sequence takes the `fit` object first, by the render's rule.**
  The render's fit stage gives fit.py the `fit` object's aspect, mode, width, height and fps and
  the frame's only where the object has none (`setdefault`), so the export does the same before it
  sizes the sequence: frame 16:9 with `fit` 1:1 rendered a square and exported 16:9, and a frame
  aspect `16/9` replaced by `fit.aspect` exported the source's size (#506). A `fit.aspect` or
  `fit.fit` fit.py would refuse is refused under its own name. Several clips are unchanged: their
  join is sized from the frame before fit.py reframes it, and the three render gaps listed under
  "The sequence is the project's frame" (one side and no aspect, padding before a crop, a `fit`
  object over the join) are still open there (after 3.9.1 the first and the third are closed,
  #526). Code: `render.export_timeline()`. Test:
  `test_a_one_clip_sequence_takes_the_fit_objects_frame`.

