# ffmpeg-skill design decisions 07 of 24

Verbatim sections moved 2026-12-16 from `kajisho5__ffmpeg-skill/docs/design-decisions.md` when that file was curated into a short index; wording, code pointers and test names are unchanged. Sections, in order: 2.10.7 — geometry uses the displayed frame; 2.10.5 — an accurate cut starts its picture at 0; 2.10.5 — a fixed logo comes off with redact.py --mode delogo; 2.10.0 — a video layer in a project; 2.10.9 — FFmpeg 8.0.1 (Ubuntu 26.04); 2.10.9 — doctor's FFmpeg advisory and the Python 3.9 deprecation.

## 2.10.7 — geometry uses the displayed frame

- **A 90° or 270° rotation is applied before a tool measures or places a rectangle.** ffmpeg
  autorotates on decode, so the filter graph sees the picture the player shows, not the stored
  width and height. `probe.py` still reports the stored size plus `rotation` (that pair is what
  a stream copy keeps). `cropdetect.py`'s `source_width`/`source_height`, its crop rectangle and
  its motion points are the displayed frame, which is the frame `crop.py` checks. `broll.py`
  scales the cutaway to that frame. `overlay.py --scale-percent` and `--platform` margins, and
  `look.py --safe`'s aspect note, use it too. Tools that already swapped (`fit`, `crop`,
  `redact`, `caption`, `graphics`, `join`, `multicam`, `proxy`) are unchanged. Code:
  `cropdetect.main()`, `broll.main()`, `overlay.main()`, `look.main()`. Tests:
  `test_cropdetect_reports_the_displayed_frame_of_a_rotated_source`,
  `test_broll_sizes_the_cutaway_to_the_displayed_frame`,
  `test_overlay_scale_percent_uses_the_displayed_width`,
  `test_overlay_platform_margins_use_the_displayed_frame`,
  `test_look_safe_compares_the_displayed_aspect_of_a_rotated_source`.

## 2.10.5 — an accurate cut starts its picture at 0

- **`cut.py --accurate` on a video does not pass `-avoid_negative_ts make_zero`.** The
  flag shifts every stream so the earliest timestamp is 0. On a re-encode that timestamp
  is the AAC encoder's priming (1024 samples, 21.3 ms at 48 kHz) or, with B-frames, a
  negative video decode time further back, so the picture started after 0 and the sound
  at 0 (#336). `fit.py --fps` then snapped the gap and changed the frame count. Dropping
  the flag leaves the first frame at 0 when `--start` lands on a frame. A start between
  frames begins on the next source frame. On FFmpeg 6.1 that frame's timestamp is 0; on
  7.1, the Homebrew build and the Windows build it keeps about one frame (0.033 s), the
  grid the decoder already had. Moving the picture alone to erase that frame would leave
  the sound a frame ahead. An MP4/MOV edit list still hides the priming, so the sound
  presents with the picture; a Matroska file keeps the priming packet at a negative time
  and the picture at 0. A source whose audio starts late keeps that offset. Audio-only
  `--accurate` still uses `make_zero`: the sound is padded from 0 (`aresample=async=1:first_pts=0`,
  since #462 A46; `asetpts=PTS-STARTPTS` before it dropped a late sound's offset), and the
  flag is what folds the priming into the length `precision: codec_frame` reports. A stream
  copy is unchanged
  (`make_zero` by default, `--edit-list` to hide the keyframe's pre-roll). Code:
  `cut.cut_one()`. Test: `test_an_accurate_reencode_starts_the_picture_at_zero`.

## 2.10.5 — a fixed logo comes off with redact.py --mode delogo

- **`--mode delogo` is a mode of `redact.py`, not a 43rd script.** The operation is the one
  redact already has: a caller-supplied rectangle, applied to the whole clip, with no search
  for the region. A new tool would restate that and move the count the 1.16 and 1.17 entries
  above keep at 42. Blur and pixelate obscure the box; delogo fills it from the surrounding
  pixels (ffmpeg's `delogo`). It is a border blend. Inpainting, a logo that moves, and
  burned-in text whose position changes are out of scope, same as a face the caller did not
  box. Code: `redact.main()`. Tests: `test_delogo_interpolates_a_fixed_rectangle_and_refuses_the_frame_edge`,
  `test_delogo_refuses_a_10_bit_source`.
- **The box must leave a 1 px ring, because `delogo` expands it by a band that is no longer a
  flag.** On 5.1 through current the filter sets `band = 1`, grows the rectangle by that ring
  and refuses the frame when the ring leaves it (`x < 1`, `y < 1`, or `x + width` / `y + height`
  flush with the far edge). Passing `band` is an error on 6.1 ("Option not found"), so the tool
  does not expose it. An HDR or 10-bit source is refused up front: the filter's pixel formats
  are 8-bit YUV, and letting ffmpeg insert a scale would flatten the picture without saying so.
  Code: `redact.main()`. Tests: the two named above.

## 2.10.0 — a video layer in a project

- **`overlays[]` refuses `video` beside another layer kind, and only that combination.** A video
  layer is a fourth kind next to `logo`/`image`/`text`, as `overlay.py`'s `--logo`/`--image`/
  `--text`/`--video` are one mutually exclusive choice. An entry with a logo, an image and text
  together still draws the first of them (logo, then image, then text), as every release before
  #326 did: refusing those too would refuse projects 2.8.6 rendered. Making every combination a
  refusal is a separate change. Code: `render.check_overlay()`. Test:
  `test_render_video_overlay_refusals_and_dry_run_plan`.
- **`chromakey_similarity`/`chromakey_blend` without `chromakey` are refused in a project, though
  `overlay.py` accepts the flags alone.** The tool ignores them silently there; a project key that
  does nothing is what review 9 made a refusal (`OBJECT_KEYS`). A `chromakey*` key without
  `video` is refused as `overlay.py --chromakey` without `--video` is. Code:
  `render.check_overlay()`. Test: `test_render_video_overlay_refusals_and_dry_run_plan`.
- **A missing layer file is refused before the first stage, under `--dry-run` too.** No earlier
  stage writes an overlay video (it is the caller's file, like a clip source), so it is not a
  pending intermediate and a plan for it is no plan. A missing `image` is unchanged: a dry run
  still plans it and a real run fails in the overlays stage. Code: `render.main()`. Test:
  `test_render_video_overlay_refusals_and_dry_run_plan`.

## 2.10.9 — FFmpeg 8.0.1 (Ubuntu 26.04)

- **`pad.py` builds one `-filter_complex` for a clip with sound, not a `-vf` and an `-af`.** On
  8.0.1 and conda-forge's 7.1.1 (not Debian's 7.1.5 or 8.1.3), one demuxer feeding two simple
  graphs deadlocks when the audio one both delays and pads (`adelay` + `apad`); one graph reading
  both streams runs on 5.1.1, 6.1.1, 7.0.2, 8.0.1 and 8.1.3. A command
  compared with 2.10.8's differs by design. Code: `pad.main()`. Test:
  `test_pad_with_sound_is_one_filter_graph`.
- **`silence.py` never selects the sound with `aselect`.** 8.0 and 8.0.1's `aselect` passes every
  frame. Through 3.1.3 the tool tagged the kept frames with one `ametadata` and kept them with a
  second, in one graph; `asplit` + an `atrim` per range + `concat` was rejected because at
  `--max-cuts 400` its command passed Windows' 32767-character line. That one-graph render was
  replaced for #409 (below): the kept ranges now go through `cut.py`'s `--segments --accurate`
  re-cut, which trims each range from its own seeked input and runs at most 32 ranges per ffmpeg
  call, so neither `aselect` nor the long command comes back. `asegment`'s timestamp mode compares
  pts with a sample count and is right only for a stream that starts at 0. Code:
  `silence.main()`. Test: `test_silence_removal_cuts_the_sound_with_the_picture`.
- **On 8.0, 8.0.1 and 8.1.0, a multi-line `graphics.py` label goes through libass under
  `--text-render auto`**, decided after the template has wrapped its labels (so `main()` runs
  once more with the route forced). The releases are named, not probed: `--dry-run` may not start
  ffmpeg, and a git build without a release number is taken to be fixed. Code:
  `drawtext_draws_newline_glyph()`. Test:
  `test_multi_line_text_avoids_drawtext_on_releases_that_draw_the_line_break`.
- **On those releases a multi-line `overlay.py --text` is drawn one line per drawtext, at positions
  measured by a drawtext run, including under `--dry-run`.** overlay has no libass route, and
  libass would set the block differently (its lines are justified by the alignment, drawtext's are
  left-aligned in the block; its line spacing is its own). Through PR #346 overlay only warned in
  `notes`. Splitting the lines needs the block's numbers, and no multi-line drawtext on those
  releases has clean ones: every line but the last carries the box in its width. No filter can
  hand one drawtext's metrics to another either. So `drawtext_line_metrics()` measures each line
  alone: drawtext's own `print()` expression logs `text_w`, `top_a`, `bottom_d` and `lh` on a
  generated one-frame picture. The block is then rebuilt the way drawtext lays one out:
  `text_w` = the widest line, `text_h` = lh*(n-1) + the first line's top_a + the last line's
  bottom_d, lines left-aligned at x, baseline i at y + top_a + i*lh. Each line is drawn at its
  baseline (`y_align=baseline`) with the caller's x/y expressions, `text_w`/`text_h` replaced by
  those numbers. The outlines of all lines go first and the text second, as one drawtext draws
  them; otherwise a descender's outline covers the next line. `--box` is drawn once, by the first
  line, at the block's size (`boxw`/`boxh`). The result is bit-identical to one multi-line drawtext
  on 8.1.3 and 6.1.1 at every position tested, with and without `--box`. The 8.0.1 output is
  bit-identical to 8.1.3's single drawtext with DejaVu Sans. The cost of measuring is one small
  ffmpeg run, also under `--dry-run`, because a plan with guessed positions would not be the
  run's plan. Not exact: a font whose glyph boxes are not whole pixels (unhinted, e.g. FreeSerif
  Bold Italic) sits one row lower, because drawtext reports `top_a` rounded up. A fixed release
  plans the single drawtext it always did, byte for byte. Code: `overlay.per_line_drawtext()`,
  `_common.drawtext_line_metrics()`. Tests: `test_overlay_per_line_route_draws_what_one_multi_line_drawtext_draws`,
  `test_overlay_multi_line_text_draws_no_box_at_the_line_break`,
  `test_multi_line_text_avoids_drawtext_on_releases_that_draw_the_line_break`.

## 2.10.9 — doctor's FFmpeg advisory and the Python 3.9 deprecation

- **The FFmpeg CVE advisory is a warning, never a failure, and never says "vulnerable".** `doctor`
  sees only the upstream number in `ffmpeg -version`, and distributions backport fixes under it
  (Ubuntu `8.0.1-3ubuntu2`, Debian `+deb13u1`), so the line says the build is older than the first
  upstream release with the fix and that a distro may have backported it. It names an update command.
  `ok`, each tool's `usable` and the exit code stay what the capabilities say: an advisory that
  failed doctor would fail every patched distro build. Code: `_contract.ffmpeg_security()`.
  Tests: `test_ffmpeg_security_compares_with_the_fix_on_the_version_s_branch`,
  `test_doctor_advisory_is_a_warning_never_a_failure`.
- **A version on a branch with no fixed release is compared with the oldest release that has the
  fix.** security.html lists CVE-2026-8461's fix under 9.0, 8.1.2 and 8.0.3 and under no 7.x or 6.x
  release. Read literally, "older than the fix on its branch" would leave 6.1 and 7.1 (Ubuntu 24.04,
  Debian 13) silent. The line for them says no release on their branch is listed with the fix,
  which is what the page shows; it does not claim the old branch has the bug. A version that is not
  a release number (`N-12345-g…`, a dated git build) is `unknown` and gets no line.
- **The table is hand-maintained and offline.** It is the list on ffmpeg.org/security.html on the
  date in `FFMPEG_ADVISORIES_CHECKED`, and only CVEs that page lists go in. Fetching it at run
  time would break `execution.network: false`, and a stale table only means a missed warning, not
  a false one. Test: `test_ffmpeg_advisory_table_is_dated_sourced_and_documented`.
- **The Python 3.9 deprecation is on stderr only; the FFmpeg advisory is in the document too.**
  Every deprecation warning has been a stderr line (`--crf` in 1.10), and the machine-readable
  form is `contract --json`'s `deprecated`. The FFmpeg advisory is about the machine, which is what
  `doctor --json` describes, so it has a key (`ffmpeg_security.warnings`). The 3.9 floor and CI's
  3.9 job stay until 3.0. 3.0.0 removed the support and these tests; the refusal is pinned by
  `test_3_0_removed_python_3_9_and_ffmpeg_5_on_every_surface` and
  `test_doctor_reports_an_unsupported_python_or_ffmpeg_and_fails`.

