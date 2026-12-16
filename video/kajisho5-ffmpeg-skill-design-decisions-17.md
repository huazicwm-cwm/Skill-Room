# ffmpeg-skill design decisions 17 of 24

Verbatim sections moved 2026-12-16 from `kajisho5__ffmpeg-skill/docs/design-decisions.md` when that file was curated into a short index; wording, code pointers and test names are unchanged. Sections, in order: After 3.8.16 — shared code and the MCP server (#465); After 3.8.17 — leftovers of the old grouped issues (#510); After 3.8.18 — side inputs as outputs, the blurred pad's chroma and sequence's frames (#522, #527, #529); After 3.8.19 — a brand colour that starts with a digit (#535).

## After 3.8.16 — shared code and the MCP server (#465)

- **A file with an image name that ffmpeg cannot decode as one is refused by `probe()`** (A184).
  ffprobe lists a text file named `.png` as a png stream of 0x0 through the image demuxer; that was
  reported as a measured picture (`probe.py` exit 0) and divided by in `check.py` and `insert.py`.
  `probe()` now refuses a still (read by `image2` or an `*_pipe` demuxer) whose stream has no frame
  size, `kind: input`, `reason: still_unreadable`, for every tool that probes the file, which is
  every input of every tool except `sequence.py`'s frames after the first (it probes the first
  only; since 3.8.18's follow-up every frame is decoded once before the encode, and a later one
  that does not decode is refused there, with the same reason: "After 3.8.18" below). A stream with no size in a video container is not refused there: such a file can
  still carry a readable track, and the tool that reads it decides. Code: `_common.probe.probe()`.
  Test: `test_a_file_named_as_an_image_that_is_not_one_is_refused`.
- **A sibling script past its outer ceiling is sent SIGTERM and killed only if it has not exited
  15 s later** (A183, `STOP_GRACE`). Its own SIGTERM handler stops its ffmpeg (up to 5 s each),
  removes the partial output and releases the output lock; the SIGKILL that `run_tool()` sent left
  both. The document is still `kind: timeout`, exit 124, and says "stopped" or "killed".
  `verify.py`'s per-step `--timeout` stops its step the same way; `subprocess.run()`'s SIGKILL left
  each timed-out step's partial output and output lock in `--out`. A SIGTERM or Ctrl-C to
  `verify.py` itself stops the step it is running the same way (`stop_children()`); through the
  review of #530 the step was not tracked and ran on, writing, after `verify.py` had exited.
  A signal that arrives while the tool makes or removes an output lock, or between a child's start
  and the moment it is tracked, is handled when that step ends (`runner._signals_held()`), and the
  handler removes every lock the process holds itself: through 4.26.0 one inside the lock's
  creation came out of `__enter__`, so no `__exit__` ran and the lock stayed (a macOS CI run of the
  test below, whose 1 s limit reached `export.py` as it made its lock), and a child started but not
  yet tracked was not stopped and wrote on. **On Windows** no SIGTERM handler can run (`terminate()` is TerminateProcess on the tool's own
  Python), so the tool and every process it started, its ffmpeg included, are killed at once with
  `%SystemRoot%\System32\taskkill.exe /T /F` (`terminate_tree()`), and the call returns once
  taskkill has. Nothing of the tool's own cleanup runs: its output lock stays, naming a process
  that no longer runs, which the next run to that output takes over (`stale_lock_taken_over`), and
  its partial output stays under the final name, which the next run refuses as `output_exists`
  unless `--overwrite` is given. Without taskkill, or when it fails or takes more than 30 s, only
  the tool is killed and its ffmpeg can run on. This branch runs on the Windows CI job only; here
  the choice of branch is tested with the kill call replaced. Code: `_common.runner._stop_child()`,
  `terminate_tree()`, `_signals_held()`. Tests: `test_a_child_past_its_ceiling_is_stopped_and_cleans_up`,
  `test_a_stop_inside_a_lock_s_making_or_a_child_s_start_leaves_nothing`,
  `test_a_sigterm_to_verify_stops_its_running_step`,
  `test_stopping_a_tool_picks_the_tree_kill_on_windows_only`,
  `test_on_windows_a_stopped_tool_takes_its_ffmpeg_with_it`.
- **A colour name is checked against ffmpeg's own table** (A189). `validate_color()` took any word,
  and an unknown one (`grey`; ffmpeg has `gray` and `lightgrey`) failed inside ffmpeg as kind
  ffmpeg after a dry run that completed. The table is the `ffmpeg -colors` list (the same in 6.1
  through 8), plus `random` and `bikeshed`; a word that is not a name passes only as six or eight
  bare hex digits, which is how ffmpeg reads it (whatever the first digit is: "After 3.8.19"). The test compares the table with the installed
  ffmpeg's list, so a later FFmpeg that adds a name fails it rather than refusing the name. Code:
  `_common.color.FFMPEG_COLOR_NAMES`. Test: `test_an_unknown_colour_name_is_refused_before_ffmpeg`.
- **`run()` and `run_analysis()` add `-pattern_type none` to every still input with a `%` in its
  name** (A7), the #408 guard, which only the tools that called `still_input_args()` had: the emoji
  overlay PNGs, `grid.py`'s and `broll.py`'s stills and `join.py`'s reached image2, which read
  `st%d.png` as a sequence and opened `st1.png`. An input that sets its own `-pattern_type` or `-f`
  is left alone (no tool here reads an image sequence through a pattern; `sequence.py` writes a
  concat list). The ffprobe stream checks inside `run()` and the frame readers of `_common.alpha` and
  `_common.probe`, which start their own process, add it too. Code: `_common.runner.guard_input_formats()`. Test:
  `test_a_percent_in_a_still_path_never_opens_another_file`.
- **Read RIFF/WAVE inputs as WAV (#518).** FFmpeg 9.0.2 can misidentify ordinary
  PCM audio as MPEG-TS. The same input-format helper now uses the file header
  for probes, edits and measurements. Explicit input formats take precedence.
  Since #558 the guard is `-f image2 -pattern_type none` ("After 3.13.2 — file names"): the option alone failed
  for a name that is not a pattern.
- **Two paths are one file when they resolve alike or when the file is the same (device and
  inode)** (A5). `run()`'s output-is-input guard compared resolved strings, so a hard link to the
  input and, on a case-insensitive volume, the input's name in another case were written over.
  With a hard link the staged `--overwrite` would have left the source's data in place, but the
  name the caller gave is still the input, as `refuse_output_is_input()` already treated it. The
  same comparison now serves the side-file guards, `silence.py --timemap` and `--plan`.
  `caption.py` refuses an `-o` that is its input (by name or as another name for it) before it
  writes the SRT or the ASS; it used to write the sidecar beside the source first (review of
  #530). Not measured here: a case-insensitive volume (the CI runners on macOS and Windows have one). Code:
  `_common.runner.same_file()`. Tests: `test_a_second_name_for_the_input_is_refused`,
  `test_caption_refuses_the_input_as_output_before_writing_a_sidecar`.
- **A stale output lock is taken over inside a section the operating system holds** (A186). Two
  runs that both found the same stale lock used to both remove "it": the second removal took the
  first run's new lock, and both wrote the output. A run that judges the lock stale now takes the
  section first: `<lock>.takeover`, locked through the OS (`flock` on POSIX, `msvcrt.locking` on
  Windows). Inside it the run judges the lock again, removes it only if it is still stale, and
  creates its own lock before it leaves; a lock found gone there is not removed, and its own
  create decides. A run that cannot get the section within 2 s (`SECTION_WAIT`) is refused as
  `output_locked`, `why: takeover_in_progress`. A run also removes its own lock at its end inside
  the section, and on POSIX only while the file at that name is still its own; when a takeover of
  its lock is under way it leaves the lock to that run. The section belongs to the run while it
  lives and is released by the kernel when the run closes it or ends, killed included, so a run
  paused inside it for any length of time still keeps every other run out, and nothing is left
  for another run to judge or recover. Through the review of #530 the section was a file whose
  existence was the lock, recovered by others once it was older than 60 s: a run paused past that
  lost it without knowing, a contender took the lock over, and the paused run then removed the
  contender's fresh lock, so both held one; three rounds each closed one window of that and left
  another. The section's file means nothing by itself: its name is removed when the section is
  left. On POSIX that happens while the lock is still held, and a run that had opened the old file
  finds, once it has the lock, that the name is another file or none, and starts again. On
  Windows a file another run has open cannot be removed, so the holder closes it first and a
  failed removal leaves the empty file for the next run to use. Where the filesystem gives no OS
  file lock (some network filesystems), no weaker scheme stands in: a stale lock is not taken over
  (`why: takeover_unavailable`, and the refusal says to delete the lock by hand), while a run that
  finds no lock is unaffected. The lock itself appears with its holder's pid and deadline already
  in it: they are written to a file of the run's own, which is hard-linked to the lock's name
  (atomic, and refused when the name exists, as O_EXCL is). A lock created empty and written after
  read as `unreadable`, which is stale, to a run that looked in between; where no hard link can be
  made (FAT, some network shares) it still is. On Windows a process that has exited is dead even
  while a handle to it is open (its exit code is read): the Windows CI judged such a child alive
  and refused its stale lock as held. Not measured here: the Windows branch (`msvcrt.locking`,
  the removal of an open file) runs on the Windows CI job only, and a filesystem without `flock`.
  Code: `_common.runner._TakeoverSection`, `_OutputLock._take_over()`, `__exit__()`, `_create()`,
  `_pid_dead()`. Tests: `test_two_runs_taking_over_one_stale_lock_do_not_both_hold_it`,
  `test_a_run_paused_in_a_takeover_keeps_every_other_run_out`,
  `test_a_run_that_opened_the_section_before_its_name_went_starts_again`,
  `test_a_killed_holder_releases_the_takeover_section`,
  `test_without_an_os_file_lock_a_stale_lock_is_left_for_a_person`,
  `test_an_output_lock_is_never_seen_without_its_pid`,
  `test_a_finished_process_is_dead_while_its_handle_is_open`.
- **`batch.py` removes the directories it created when no item started** (A187): a refusal before
  the first item (`--jobs`, an output collision, a final path that is an input) and a glob that
  matches nothing leave no empty `out/` and `out/.work`, as a dry run already did. Once an item has
  started they stay, as before. `verify.py` makes a new `--out` folder before its `--report` guard
  (so a report inside it passes) and removes it again, with the parents it made, when that guard
  refuses the run; once a step has run the folder stays. Code: `batch.main()` (`item_started`),
  `verify.main()` (`started`). Test:
  `test_a_refused_batch_leaves_no_directories`.
- **A plan does not record `--json-brief`, and executing a plan drops it** (A181): `render.py`
  runs the planned tool with `--json` and reads the full document, whose `commands` the brief one
  replaces with a count. A plan written by 3.8.11 or earlier with the flag runs. Code:
  `_common.emit.is_output_shape_flag()`. Test: `test_a_plan_made_with_json_brief_executes`.
- **`render.py` still reads a stage's commands from its stderr, and joins a command whose quoted
  argument holds a line break** (A4). render's `commands` have always been read from there, the
  `[dry-run]` lines included, so the stderr stays the source and a `$` line whose quote is still
  open at its end takes the next line. Code: `_common.emit.stderr_records()`. Test:
  `test_a_command_with_a_line_break_in_an_argument_stays_one_command`.
- **A failed MCP call carries its failure document in `content` too** (A22): as the last text
  block, after the `<tool> failed (exit N)` lines. The server negotiates protocol 2024-11-05, which
  has no `structuredContent`; a client of that revision read only stderr lines. `structuredContent`
  stays. Code: `mcp/server.call_tool()`. Test: `test_mcp_failure_document_reaches_a_2024_11_05_client`.
- **The MCP server runs `tools/call` on one worker thread, in order** (A24). The loop that reads
  requests answers `ping`, `tools/list` and the prompts while a tool runs, and
  `notifications/cancelled` stops the call it names: its tool gets SIGTERM (stops its ffmpeg,
  removes the partial output) and no response is sent for it, as the protocol asks; a queued call
  that is cancelled never starts. Only a JSON-RPC 2.0 notification (`"jsonrpc": "2.0"`, no `id`)
  cancels; any other is ignored. Calls still run one at a time and answer in the order they came,
  and the next call starts only once a cancelled one's stop is done: on POSIX that is when its
  tool has exited, its handler having stopped its ffmpeg; on Windows its whole process tree is
  killed (see A183 above) and the worker waits for taskkill, up to 35 s. So a client sees no new
  interleaving between tool results and no two encodes at once, except on Windows when taskkill is
  missing or fails, where the cancelled tool's ffmpeg can run on beside the next call. The tool
  specs are built once, before the worker starts and under a lock: building them swaps argparse's
  `parse_args` and `sys.argv` process-wide, and a `tools/call` and a `tools/list` on a fresh server
  built them at once and ran a tool's `main()` for real (SystemExit). Every response, the -32700
  parse error included, is written under one lock. Code: `mcp/server.py` (`_call_worker`,
  `cancel`, `specs`, `_write`). Tests: `test_mcp_answers_a_ping_and_cancels_a_call_while_a_tool_runs`,
  `test_mcp_starts_the_next_call_only_once_a_cancelled_one_is_stopped`,
  `test_mcp_cancels_only_on_a_json_rpc_2_notification`,
  `test_mcp_tool_specs_are_built_once_when_first_used_from_two_threads`,
  `test_mcp_parse_error_goes_through_the_one_writer`.
- **The `hdr` prompt's `strip_dovi` picks the recipe** (A23): `true`, `1` or `yes` gives the
  `color.py --strip-dovi` message, `false`, `0`, `no` or nothing the `--to-sdr` one, and any other
  value is a JSON-RPC error naming it. Code: `_contract.mcp_prompt_get()` (`flags`). Test:
  `test_mcp_hdr_prompt_strip_dovi_changes_the_recipe`.
- **Cutting a word wider than the line takes time linear in its length** (A11). `_slice_atom()`
  measured every prefix of the remaining word for each piece, so a 4 KB hyphenated cue ran for
  minutes inside `caption.py`, where `--timeout` (a limit on each ffmpeg call) does not reach. It
  cuts the same pieces (compared on 20000 random strings of Latin, kana, Thai, combining marks,
  ZWJ emoji and flags) and measures only up to the first prefix that is too wide. Code:
  `_common.wrap._slice_atom()`. Test: `test_slicing_a_long_hyphenated_word_measures_linearly`.

## After 3.8.17 — leftovers of the old grouped issues (#510)

- **A still picture given where a clip is taken is shown for as long as the clip would be.** Read
  with a plain `-i`, an image demuxer gives one frame: `broll.py --insert logo.png --from 0.5` showed
  none of it (the trim starts past its one frame; with `--from 0` it was one frame through 3.8.11,
  and 3.8.12's `eof_action=repeat` holds it), and `grid.py CLIP logo.png` counted the cell as
  0 s long, so the grid was 0 s and the run ended in a traceback on the empty file. The still is opened with
  `-loop 1` and a `-t` that bounds it (the grid's length; for a cutaway, two of the loop's frames
  past the end of the trim, which starts at B's first frame at or after `--from` on the loop's own
  25 fps: `--from` plus the length cut off the one frame of `--from 0.041 --duration 0.033`), and
  a grid cell that is a still takes no part in choosing the grid's length; a grid of stills
  only is refused (`kind: input`), naming `insert.py`, which makes a clip of a still. A still has
  no material to run out of, so broll.py's check of B's length past `--from` skips it (image2
  gives a TGA a duration of one frame, and that was refused), and a grid whose first cell is a
  still is named `.mp4`, not after the still's extension. Still means
  what `probe._is_still()` means: one picture read by an image demuxer, so a GIF is a clip here
  as it is to `--image` (a one-frame GIF is still one frame). Code: `probe.is_still_input()`,
  `probe.still_loop_args()`, `overlay.main()`. The other way round, a still as `overlay.py`'s main picture under a
  looped `--image` is one picture out: with no duration to bound by `-t`, the overlay filter
  takes `shortest=1` (`-shortest` alone never ended it, and the run went on to its timeout).
  Test: `StillAsClipTests`. Seen and not changed here: `cut.py`, `join.py` and a render clip read a still as one frame
  (`cut.py STILL --start 0 --end 2` writes 0.04 s with `verified: true`, as it clamps any `--end`
  past an input; `join.py --transition none` joins one frame; a render clip with `in`/`out` on a
  still is cut to one frame and then refused by the join's transition). What a still means
  there (refused, naming `insert.py`, or held for the window asked) is a decision of its own:
  for `cut.py` it is refused since #531 ("After 3.8.23"), and for `join.py` since the decision
  recorded in "After 3.9.2".
- **A font file the caller names is refused when it is not there or not a font**, from
  `--font-file` (`overlay.py`, `graphics.py`) and from a brand file's `font_file` (those two and
  `caption.py` when it burns, which hands libass its folder; `--mode mux` draws nothing). On FFmpeg 6.1.1 drawtext that cannot load its
  `fontfile=` asks fontconfig for a default face and exits 0 (a missing file did the same), and
  libass finds no face in the folder and does the same: the run completed with
  `font_used.substituted: false`. The file is read by its first bytes (TrueType, OpenType/CFF,
  collection, WOFF/WOFF2, Type 1, BDF, PCF), not its extension; a `.dfont` and a gzipped PCF pass
  by name, unread. A brand `font_file` is checked only where text is drawn with it, so
  `overlay.py --image --brand`, `graphics.py --template progress` (a bar, no text) and
  `caption.py` with no input video (it writes the SRT only) do not read it. Code: `fonts.require_font_file()`. Test:
  `test_a_font_file_that_is_not_a_font_is_refused`.
- **A brand file key no tool reads is refused** (`kind: input`, with the nearest known key), in
  every block: the top level, `colors`, `caption`, `styles` and `styles.caption` (the last two take
  the same keys, since `brand_caption_style()` merges them). render.py has refused an unknown
  project key since review 9 for the same reason: a misspelt `"safe_margn"` drew the default.
  `colors.accent` is accepted: `BRAND_DEFAULTS` and `examples/brand.json` carry it as a palette
  entry, though no tool draws with it. `loudness` is read by no tool (A107) but the example
  carried it until 3.8.8, so it is not refused: it gets a note. Code: `decision.BRAND_KEYS`,
  `check_brand_keys()`. Test: `test_a_brand_key_no_tool_reads_is_refused`.
- **`report.py --pack` takes the table `render.py --template all` writes, and nothing else.** The
  first table's header must be that table's five columns in its order, the line under it its
  five-column delimiter row, and every later line of the table is a row that must have five
  cells (a row of empty cells, `| | |`, is a row, not a second delimiter); a later table in the
  file ends the pack instead of joining it. Any Markdown with a
  table was rendered and reported `verified: true` (the step only says the HTML was written).
  Code: `report.PACK_HEADER`, `pack_report()`. Test: `test_report_pack_takes_only_the_pack_table`.
- **A silent output's loudness step is pinned by a test.** `loudness.py` has reported it not ok
  with `reason: not_measured: ...` and no `lufs` since 3.6.7. No real input reaches it (a silent
  or too-short input is refused before the encode), so the test replaces only the output's
  measurement, in a child process. Test: `SilentOutputLoudnessTests`.
- **Left for a product decision then:** the render filter check, look.py's HDR path, the cut
  dry run and the four #429 items. All seven were decided after 3.8.20 (below).

## After 3.8.18 — side inputs as outputs, the blurred pad's chroma and sequence's frames (#522, #527, #529)

- **An output named like a file the run reads but does not hand to ffmpeg as `-i` is refused**
  (#522), `kind: input`, `reason: output_is_input`, before anything is written and in a dry run
  too. `run()`'s guard compares the output with the command's `-i` inputs only, and
  `sync.py REF SECOND --trim-second` writes from SECOND alone: REF named `SECOND_synced.mp4` (the
  default output name) or given as `-o` was replaced with `--overwrite`. The sweep of that class
  (each side-file flag given again as `-o`, with `--overwrite`) found the same in
  `cut.py --snap-source`, `metadata.py --chapters`, `graphics.py` and `overlay.py` `--brand` and
  `--font-file` (a brand file's `font_file` too), `silence.py --words` and `--filler-words`, and
  `join.py --list`; each tool now compares its output with those files once it is known
  (`refuse_output_is_input()`, the tool-level twin of the guard). Already refused, and not changed:
  `caption.py`'s cue, SRT, ASS and brand files, `audio.py --music`, `--effects` and `--replace`,
  `waveform.py --srt`/`--text`, `render.py --template`'s side files, `sync.py --replace-audio`.
  A LUT (`color.py --lut`) is not replaced: ffmpeg picks no muxer for a LUT's extension (`.cube`,
  `.3dl`, `.dat`, `.m3d`, `.csp`) and `lut3d` does not read a LUT named like media, so both fail
  as `kind: ffmpeg` with the LUT unchanged. Not measured here: another case of the name on a
  case-insensitive volume when the output does not exist yet (`same_file()` compares resolved
  names until both files exist). Test: `test_an_output_named_like_a_file_the_run_reads_is_refused`.
- **A side file is never written over a file a brand file names** (review of #534). The side-file
  guards compared a side output with the brand file but not with its `font_file` and `logo`:
  `graphics.py --write-ass`, `caption.py --write-srt` and `--write-ass`, and
  `render.py --template --write-project` with `--overwrite` replaced the brand's font (or logo)
  with the text they write. graphics.py now guards with the font it draws with, caption.py with
  the brand's font_file and logo, and render.py's `--write-project` with every file the project
  reads (`project_input_files()`, which already followed the brand to them). `load_brand()`
  adds the font_file and logo to the files a `--plan` binds, so a plan is not written over them
  either; caption.py hands libass the font's folder, so its plan named no font. The sweep (each
  side output named like each side input, brand-named files included, with `--overwrite`) found
  every other guard holding: graphics and overlay `--plan`, cut, metadata, join, silence and sync
  `--plan`, silence `--edl` and `--timemap`. Seen and not changed here (fixed by #535, "After
  3.8.19"): `waveform.py --brand` failed on every brand file, the default one included, because
  the brand background `101418` is a bare hex colour starting with a digit, which
  `validate_color()` refused although "After 3.8.16" says six bare hex digits pass. Test: `test_a_side_file_never_replaces_a_brand_files_font_or_logo`.
- **`verify.py` never replaces a cue file without `--overwrite`, and the caption step fails on it
  instead of the run being refused** (#522). Through 3.8.18 the `<stem>_cues.txt` it writes in
  `--out` was replaced unasked. Without `--overwrite` an existing one is left as it is and the
  caption step is a failure `kind: input`, `reason: output_exists`, with the other steps run: a
  rerun into the same `--out` already fails each step on its own existing output ("After 3.8.13"),
  and the cue file belongs to the caption step. A link or a folder at the name is never written
  through, `--overwrite` or not (a folder was a traceback). A `--report` that names a file the
  steps write (`OUT/clip_cut.mp4`, the cue file, a caption sidecar) is refused before any step
  runs, `reason: output_path_taken`; it replaced that step's output once the steps had read it.
  Test: `test_verify_leaves_an_existing_cue_file_and_keeps_its_report_off_its_own_names`.
- **A blur's chroma radius is evaluated by boxblur on the chroma planes' own size** (#527).
  `pad_filters()` (`fit.py --fit blur`, `--pad-fill blur`, `waveform.py --image-fit blur`;
  `export.py --pad-fill blur` too, though its presets' frames are 720 px or more and never meet
  it) clamped the radius to the luma plane and gave chroma the same one: a 160x120 source to 9:16
  (a 68x120 frame, 34x60 chroma) failed inside ffmpeg. `redact.py` had its own chroma bound,
  written for 4:2:0, and a 4:1:1 or 4:1:0 source (DV) failed a 30x30 region. Both now hand
  boxblur an expression on `cw`/`ch`: the radius asked for (the luma one for a pad, half of it, at
  least 1, for redact), or the largest the plane holds, `floor((min(cw, ch) - 1) / 2)`, or 0. On
  a frame large enough nothing changes: the pad's chroma radius is still the luma one, and
  redact's output on 4:2:0 and 4:4:4 is the same pictures (compared frame by frame on odd and even
  regions). Not verified here: FFmpeg 7.1, which refuses a radius 6.1 took; the bound is the one
  redact.py's 4:2:0 numbers already passed there. Code: `_common.decision.boxblur_chroma_radius()`.
  Test: `test_a_blur_holds_every_plane_on_a_small_or_subsampled_frame`.
- **`fit.py --smooth interpolate` makes its frames at `--fps` when given** (#527): made at the
  source's rate and then put on `--fps 60` by the fps filter, every other frame of a 2x slow
  motion was a repeat (117 distinct pictures of 240; 232 now). `--smooth blend` is not changed:
  blending two neighbours makes one new picture per gap whatever the rate (119 distinct pictures
  of 240 with the blend at 30 or at 60). A VFR source whose speed change puts the picture on the
  grid now says "source looks variable-frame-rate" as one conformed by the fps filter does.
  Test: `test_fit_interpolates_slow_motion_at_the_rate_it_delivers`.
- **`sequence.py` decodes every frame once before the encode and refuses one that does not
  decode** (#529), `kind: input`, `reason: still_unreadable`, naming the frames (`frames`,
  `frames_unreadable`, `frames_total`). Only the first frame was probed, and a later text file
  named `.png` or a truncated PNG was dropped by the decoder while the fps filter showed the frame
  before it: the run completed with a picture missing. The check is one ffprobe over the concat
  list the encode reads, so it costs one more decode of every frame, and it runs under `--dry-run`
  too (ffprobe, not ffmpeg: the contract's dry-run note says so). When ffprobe fails or reads
  nothing back, the frames are not called bad: a note says they could not be checked and the
  encode runs as before; the contract's dry-run note and the reason's text say so too. Code:
  `sequence.undecodable_frames()`. Tests: `test_sequence_refuses_a_frame_that_does_not_decode`,
  `test_sequence_frame_check_that_cannot_be_made_calls_no_frame_bad`.
- **Checked and not changed:** `speedramp.py` with a sound whose sample rate reads 0 skips the
  per-segment sample count, but no run reaches a written file: a Matroska file patched to rate 0
  probes as 0 and its sound does not decode (FFmpeg 6.1.1: "Value inf for parameter
  'time_base'"), so the run fails in ffmpeg. `verify.py`'s caption step stopped at its
  `--timeout` leaves the `.srt` and `.ass` it had written: they are deliverables, not partial
  files ("Outputs and files": caption.py leaves its sidecar by design); removing them on a failed
  burn would be a decision of its own. The colour-name table is compared with the installed
  ffmpeg's `-colors` by `test_an_unknown_colour_name_is_refused_before_ffmpeg` on every CI job, so
  on 6.1, 7.1, 8.x and 9.x (all fifteen test jobs of #530 passed).

## After 3.8.19 — a brand colour that starts with a digit (#535)

- **Six or eight hex digits are a colour whatever the first digit is, bare or after `0x` or `#`,
  and seven are refused** (#535). `validate_color()` took a bare word only when it started with a
  letter, so `0B1D2A` (the example brand's background) and `101418` (the default one) were
  refused by every flag it checks, while `FF6A00` passed. FFmpeg 6.1.1 reads them all:
  `color=c=0B1D2A`, drawtext `fontcolor=0B1D2A` and `drawbox=c=0B1D2A` draw that colour (to
  within the YUV round trip's one step), as they do `0B1D2AFF` and `0B1D2A@0.5`, and the same
  commands with `0B1D2` or with seven digits fail ("Invalid 0xRRGGBB[AA] color string"), with or
  without `0x` or `#`. The prefixed forms took six
  to eight digits, so seven passed the check and failed inside ffmpeg as kind `ffmpeg` after a dry
  run that had completed; they now take six or eight, as the bare form does. The check is still
  the filter-graph guard: what passes is a name (a word that starts with a letter and is in
  ffmpeg's table), six or eight hex digits, optionally `@` and an alpha from 0 to 1, and nothing
  else (`0B1D2A,drawtext=...`, `0B1D2A:x=1`, `0B1D2AZ` are refused, `kind: input`). The refusal
  says the digits may be bare. The test asks the installed ffmpeg first, so a version that reads
  these otherwise fails it on that CI job; only 6.1.1 was run here. Code:
  `_common.color._COLOR_TOKEN_RE`, `validate_color()`. Test:
  `test_six_or_eight_hex_digits_pass_whatever_the_first_digit`, which also runs a dry run of every
  flag `validate_color()` checks (the table is compared with the calls in `scripts/`).
- **`waveform.py` reads a brand colour as the other brand tools do** (#535): through
  `color_hex()`, as `caption.py` and `graphics.py` read theirs (`overlay.py` reads no brand
  colour), so `#0B1D2A`, `0x0B1D2A` and `0B1D2A` in a brand file give the same `--color` or
  `--background`. Before, the brand's value was copied as written, and `waveform.py --brand`
  failed on `examples/brand.json`, on a brand that leaves its colours to the defaults, and in
  `render.py`'s audiogram stage with a brand. A brand colour that is a name or eight digits is now
  refused there, `kind: input`, as `graphics.py` and `caption.py` already refused it; `--color`
  and `--background` given on the command line still take any colour `validate_color()` takes.
  The sweep ran every tool that takes `--brand` (waveform, caption, graphics, overlay,
  `render.py --template` and a `render.py` project with an audiogram) with `examples/brand.json`
  and with a brand whose every colour starts with a digit, dry run and real run: only waveform
  and the audiogram project failed before, all complete now, and waveform's picture is the brand
  background. Test: `test_every_brand_tool_runs_with_the_example_brand`.
