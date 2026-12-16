# ffmpeg-skill design decisions 02 of 24

Verbatim sections moved 2026-12-16 from `kajisho5__ffmpeg-skill/docs/design-decisions.md` when that file was curated into a short index; wording, code pointers and test names are unchanged. Sections, in order: Outputs and files; Arguments; Process and packaging; Decided for 2.0 (issue #189 B), recorded in 1.x so the code moved toward them; 3.0.0 — the floors rise, and the cut defaults decided for 3.0 apply; External review, 2026-09-14 (1.17.0); External review, 2026-09-13.

## Outputs and files

- **An existing output is refused without `--overwrite`, dry runs included** (2.0; 1.x warned,
  with `FFMPEG_SKILL_NO_OVERWRITE=1` as the opt-in). The refusal is `kind: input` before any
  ffmpeg runs, so a dry run predicts it. A path this same run wrote (two-pass tools,
  copy-then-re-encode fallbacks), or a child tool of this run wrote (render.py's stages, 3.1.6), is
  never someone else's file. Code:
  `_common._check_existing_output()`. Test:
  `test_existing_output_is_refused_without_overwrite_and_never_for_its_own_files`.
  Side files count as outputs (2.2.4): caption.py checks the video and every `.srt`/`.ass` it
  will write (`--text`/`--transcribe`/`--write-srt`, generated or `--write-ass` ASS,
  `_offset.ass`) together before speech recognition and the first write; an `_adjusted.srt` or
  emoji-forced ASS, known only once the cues are laid out, is checked where it is written, still
  before that write. Through 2.2.3 a hand-corrected transcript was replaced on a re-run. Code:
  `_common.refuse_existing_outputs()`. Test:
  `test_caption_sidecars_are_refused_like_the_video_without_overwrite`.
- **The output check is made again where the file is replaced** (#470). The check above runs
  before the encode and decides whether an existing target may be replaced (`--overwrite`, this
  run's own file, `batch.py`'s own delivery); the replace runs after it. The check records each
  target's identity (size, mtime, inode, device: `owned_identity()`, none when absent), a write of
  this run records the identity it left, and under the output lock the write already holds, just
  before the replace, `refuse_changed_output()` compares it again: a different file at the path, or
  one at a path that was absent, was put there by another process during the run and is refused
  (`kind: input`, `reason: output_exists`, `details.outputs[].changed_during_run`), the new
  output's temp removed and nothing replaced -- as `batch.py`'s `deliver()` already did. `run()`
  compares before staging and before its `os.replace`, `place_output()` before its rename and
  before the copy's rename, and a file a tool replaces itself goes through `replace_checked()`
  (export.py's fill and `--normalize`, silence.py's `--timemap`). The check is keyed by the path
  as named (its directory resolved, its last component not), so a symlink created at a target
  that was absent is a new file there, not a different path with no check. Files that belong
  together go through `replace_checked_together()`: export.py stages the key as well as the fill
  (its placeholder counted as this run's own, so run()'s check does not refuse it) and puts both
  in place only when both targets passed, moving an earlier file aside and putting it back if the
  second replace fails, so a refused or failed pair never leaves a new file beside an old one. The
  check also records the directory the path resolved to, and is found by the name as well as the
  resolved place (the name first, so a place another checked path also reaches does not stand in
  for it; a write through another spelling of the same path updates every record of that place):
  a directory link switched during the run is refused, not looked up as a place never checked. A process that ignores the lock file can still write the target between the last
  comparison and the replace. Every temp is removed on any way out short of the replace, a held lock included.
  `--overwrite` still replaces
  whatever is at the path, changed or not: it is consent to replace that path, not one file
  (`deliver()` reads it the same way); a path no check recorded is not compared. What remains:
  `run()` stages only an existing target, so a target absent at the check is opened by ffmpeg
  itself, and a file created at that name after the lock's comparison and before ffmpeg opens it
  is truncated by `-y` (staging every output would rename segment and pattern outputs ffmpeg names
  itself); files written with a plain `open()` after their check (EDLs, SRTs, chapter lists) are
  not compared. Code: `runner.refuse_changed_output()`, `replace_checked()`, `run()`,
  `place_output()`. Tests: `OutputChangedDuringRunTests` in `tests/test_contract.py`
  (`test_a_target_replaced_during_the_encode_is_refused_and_an_unchanged_one_replaced`,
  `test_a_target_created_after_the_check_is_refused_unless_overwrite`,
  `test_overwrite_still_replaces_a_target_swapped_during_the_encode`,
  `test_place_output_refuses_a_target_put_there_after_its_check`,
  `test_a_side_file_a_tool_replaces_itself_is_rechecked`, `test_a_link_created_at_an_absent_target_is_refused`,
  `test_files_committed_together_are_both_kept_back_when_one_is_refused`, `test_a_refused_lock_removes_the_staged_file`,
  `test_a_pair_whose_second_replace_fails_leaves_what_was_there`,
  `test_a_directory_link_switched_during_the_run_is_refused`; `test_export_key_fill_without_overwrite_writes_both`
  in `tests/test_delivery.py`).
- **An existing output is written through a hidden sibling temp file and replaced only on
  success**, so a failed run never costs the caller the file that was there (FFmpeg 5.x truncates
  the output before a filter error). The temp name `.<stem>.ffskill-<pid><ext>` is expected in the
  output directory during a run; it is created exclusively (`O_EXCL`), so an entry already at that
  name, a planted symlink included, is never written through, and the next free
  `.<stem>.ffskill-<pid>-<n><ext>` is used instead. A copy the tool makes itself (`place_output`,
  `batch.py`'s cross-filesystem delivery) writes the descriptor that created the temp
  (`copy_to_sibling()`); ffmpeg opens its temp by name, so a process that may delete entries in
  the output directory could still swap the file between the create and that open, which a
  sticky shared directory (`/tmp`) and a directory only the caller can write both rule out. A private
  subdirectory for those temps would not close it either (whoever can rename entries in the output
  directory can swap the subdirectory for a link, and ffmpeg cannot open relative to a directory
  descriptor), so this residual case is accepted (#456). A lock's default audit log beside the output
  is opened without following a symlink; a log named with `--audit-log` is opened as named. Code:
  `_common._stage_existing_output()`, `runner.reserve_sibling()`, `emit.audit()`. Test:
  `test_hidden_temp_names_are_never_written_through_a_planted_link`.
- **A file ffmpeg would read as a playlist is refused whatever it is called.** HLS and ffconcat
  are told by name or their first bytes; a DASH manifest and an IMF composition playlist by name
  or by the strings ffmpeg's own probes look for (`<MPD` with `dash:profile`, `<CompositionPlaylist`
  with `ContentTitle>`), anywhere before the first NUL byte, because ffmpeg probes the whole probe
  buffer: a manifest saved as `clip.mp4` made every tool follow its BaseURL to another local file
  or over HTTP, and FFmpeg 6.1's `-protocol_whitelist file` did not stop the HTTP request. A media
  file has a NUL byte within its first bytes, so the scan stops there. `subfile,<options>:<url>`
  is refused as a URL like any other protocol prefix. A path with a line break is refused where it
  would be written into a concat list (`media_path_has_line_break`): the format has no escape for
  one. Code: `runner._refuse_playlist()`, `runner.looks_like_url()`, `decision.concat_list_line()`.
  Tests: `test_a_playlist_input_and_an_option_shaped_output_are_refused`,
  `test_a_url_never_reaches_ffmpeg_as_an_input_or_an_output`,
  `test_a_path_with_a_line_break_never_reaches_a_concat_list`.
- **Subtitle/data tracks are kept where the picture's timeline is untouched and dropped where
  it is retimed; both cases report `dropped_non_av_streams`.** Tools that re-encode the picture
  or audio in place (`fit`, `color`, `crop`, `stabilize`, `graphics`, `overlay`, `audio`, `loudness`, `proxy`,
  `deinterlace`, `denoise`, `redact`, `sphere`, `straighten`, `freeze` holding the last frame) try
  `run_keeping_subtitles()` first, a text track converted to the container's own format as
  `export` converts it (since #520), and report `false` unless the container refused a stream (since #539 a refused data stream is retried away alone and does not cost the track beside it: "After 3.10.0"). `export` does the same with its own
  ladder (`_run_keeping_non_av()`): a text track is converted to the container's own (mov_text in
  .mp4/.mov, SubRip in .mkv) rather than refused, a data stream the container refuses (a camera's
  timecode in .mp4) is retried away alone so the subtitles survive it, a platform trim cuts the
  track with the picture, and `non_av_streams` lists every stream kept or dropped. Test:
  `test_export_keeps_the_subtitle_track_for_every_preset_whose_container_holds_one`. Tools that move the timeline
  (`cut` re-encode, `pad --start`, `freeze` inside the clip or at its start, `fit --method speed`, `speedramp`,
  `broll`, `join`) do not copy a track whose cues would fire at the wrong time and report
  `true` when the source had one. Code: `_common.run_keeping_subtitles()` and each tool's `emit`.
- **`caption.py` leaves its `.srt`/`.ass` sidecar next to the output by design**; it is a
  deliverable (the subtitle file), not an intermediate.
- **`examples/out/` and `tests/out/` are not tracked**; local demo output can be large. Nothing
  under them is in git (`.gitignore`).

## Arguments

- **A clip `speed` of 0 in a render project means "no speed change"**, the same as omitting the
  key; it is not a division by zero. A negative or non-finite speed is refused. Code:
  `render.py` (`if c.get("speed")`).
- **`--quality` (and `export.py`'s own `--crf`) is range-checked once in `apply_common()` for
  every tool**; a tool's own parser does not repeat the check. A re-encoding tool declares its
  default with `set_defaults(crf=N)`, which `add_common()` turns into `--quality`'s default; 2.0
  removed the `--crf` alias. Code: `_common.add_common()`, `_common.apply_common()`.
- **Colour flags are validated with `validate_color()` at the tool level**, including `overlay`,
  `grid`, `broll`, `join`, `fit`, `pad`, `waveform`, `straighten`, `background`, `export`. A
  review that reads one call site should grep for `validate_color(` before reporting a gap.

## Process and packaging

- **`references/process-pitfalls.md` is a maintainer diary and is not in the npm package**;
  `scripts.md`, `devices.md`, `ci-platform-pitfalls.md` and `docs/contract.md` are. Code:
  `package.json` `files`, `bin/install.js` `PAYLOAD`. Test: `tests/release_check.sh` (the packed
  tarball and the install made from it must not contain the file; that script needs npm) and
  `test_npm_package_omits_the_maintainer_diary` (pins the `files` allow-list, which is what CI
  runs — Windows cannot spawn `npm`, and the debian-trixie job has nodejs without npm).
- **`npm test` calls `python3`**; the Windows CI job gets it from `actions/setup-python`. A
  Windows machine with only `py` should run the test files directly.
- **The release bump commit carries the skip-CI marker in its message**; it is pushed by the
  release workflow with a PAT (the ruleset blocks the built-in token) and must not trigger a
  second run. Never quote that marker in a PR body: a squash merge copies it into the merge
  commit and skips every workflow (`references/process-pitfalls.md`).
- **An ffmpeg failure exits 1, whatever ffmpeg's own exit code was.** ffmpeg's code varies by
  build and by the failing stage (1, 69, 218, 234, a negative signal number), and 124/127/
  130/143 are reserved for timeout, missing tool and interrupts; passing the raw code through
  made the process exit code depend on the ffmpeg build. The raw code is in the JSON failure
  document as `ffmpeg_returncode`. Code: `_common._fail()`.
- **`verified` is what the tool measured itself, not a promise about the user's intent.**
  Every writing tool probes its artifact (that is `verify_output`); tools that measure more
  (`loudness.py` re-measures the file, `export.py` measures against the platform, `render.py`
  runs `check`) add those steps to `verification`, and `verified` is the conjunction. A spec
  miss the tool cannot fix (export's loudness) is `completed` + `verified: false`, not a
  failure: the file is usable, the next step is named in `notes`. Code: `_common.emit()`.
- **A plan is a dry run plus fingerprints, executed only by `render.py`.** `--plan FILE` is
  implemented once in `emit()` (every tool gets it, nothing per tool), inputs are found from the
  `-i` arguments of the planned commands, and the fingerprint is size + sha256 of the first and
  last 8 MiB rather than the whole file, so planning a multi-GB master stays instant while a
  re-export or re-trim is still caught. Execution re-runs the *tool* with the planned argv, not
  the recorded command lines: the tool's own guards, staging and verification stay in force.
  Code: `_common.write_plan()`, `render.execute_plan()`.
- **The flat success document is the 2.0 shape; `result_v2` was withdrawn, not promoted.**
  1.10.0 deprecated the top-level per-tool keys in favour of an opt-in `result_v2` block
  (issue #189). At 2.0 the block turned out to place a key by its value -- a number in `metrics`,
  the same key holding `null` in `details` -- so a caller had to know a value to know where to
  look it up, and promoting it would have rewritten every consumer of every tool's JSON for
  that. The flat keys, typed per tool in `output_schema`, stay; `--json-brief` answers the size
  concern. Test: `test_result_v2_preview_is_gone`.
- **`retryable` is always `false` in failure documents.** No failure kind is distinguishable
  today from a deterministic one that would fail identically on a blind retry, so the field never
  invites a retry loop. Code: `_common.ERROR_RETRYABLE`.

## Decided for 2.0 (issue #189 B), recorded in 1.x so the code moved toward them

- **Time grammar: seconds, `mm:ss(.fff)`, `hh:mm:ss(.fff)` everywhere; four-part `hh:mm:ss:ff`
  is SMPTE at the source's frame rate, and a `@fps` suffix (e.g. `00:01:02:15@29.97`) names the
  rate explicitly.** The ambiguity today is only the four-part form (it needs an fps, and each
  tool found it its own way). 1.x: `time_arg()` is the single parser, every tool uses it, an
  unknown fps for a four-part value is `kind: input` naming `--fps`. 2.0: the `@fps` suffix is
  accepted by `time_arg()` and documented once in `references/scripts.md`; nothing else changes,
  so no CLI is removed. Rejected: "seconds only in single tools, composite input only in
  `render.py`" -- editors quote timecode, and refusing it moves the conversion onto the agent.
  Code: `_common.time_arg()`. 1.9.0 shipped it: `broll`, `cut` and `freeze` (the last three
  callers of the raw parser) go through `time_arg()`, and `@fps` is accepted everywhere, so 2.0
  has nothing left to change here.
- **Encoder abstraction: `--codec h264|hevc|av1|prores` and `--quality N` on every
  re-encoding tool, resolved in one place.** `video_args()` already centralises x264 + the
  HDR/10-bit branch; 2.0 adds the two flags to `add_common()` for tools that re-encode, keeps
  `--crf`/`--preset` as aliases for one major, and maps `--quality` to CRF / `-b:v` / ProRes
  profile per codec. Until then every tool keeps its `x264 medium / crf 18` default; the
  `export.py` presets are the only place a non-x264 codec is chosen. Rejected: a per-tool
  `--codec` added piecemeal in 1.x (the audits found HDR fragility wherever encoder choice was
  duplicated; one more duplication is the wrong direction). Code: `_common.video_args()`.
  1.8.0 shipped the two flags (`add_common()` adds them to every tool that declares `--crf`;
  `encoder_args()` resolves them; `--crf`/`--preset` unchanged); 1.10.0 deprecated `--crf`, and
  2.0 removed it (`--preset` stays: it is x264's speed/size trade, not an alias). Test:
  `test_crf_is_gone_and_quality_keeps_its_default`.
- **`hdr` is a real HDR signal (PQ / HLG / Dolby Vision) since 2.0; the tools route on
  `bt2020_or_hdr`.** 1.x's `hdr` also counted BT.2020 primaries on an SDR transfer; 1.9 added
  `hdr_signal` as the narrow parallel key, and 2.0 gave `hdr` its meaning (`hdr_signal` stays,
  equal to it). The editing tools still route every BT.2020-or-HDR source through the HEVC Main10
  path with its own tags -- a BT.2020 SDR source re-encoded as x264 with BT.709 tags would shift
  its colours -- so that condition got its own key, `bt2020_or_hdr`, and tool behaviour did not
  change. `hdr_format` says "BT.2020 SDR" for the in-between case. Code: `_common.probe()`. Test:
  `test_probe_hdr_is_the_signal_and_bt2020_sdr_keeps_the_10bit_route`.
- **Per-request Context: `STATE` stays process-global; `run()`/`emit()`/`die()` take an
  optional `Context`.** 2.0 did not make it required: the server still spawns one subprocess per
  call, so nothing shares the global, and a required argument would have broken every tool's
  call sites for a risk that does not exist yet. The plan, kept for when a server runs tools
  in-process: thread `ctx` through the three choke points (a signature change, hence a major);
  tools that only call those keep working with a one-line change. Rejected: thread-locals (hides
  the dependency the reviews keep asking about). Code: `_common.Context`.

## 3.0.0 — the floors rise, and the cut defaults decided for 3.0 apply

- **Python 3.10 and FFmpeg 6.1 are the floors (`requirements.python` `>=3.10 (standard library
  only)`, `requirements.ffmpeg`/`ffprobe` `>=6.1`).** The two 2.x deprecations (Python 3.9 in
  2.10.9, FFmpeg 5.x in 2.14.0, both below) moved from `contract --json`'s `deprecated` to
  `removed`, so `deprecated` is empty again. CI's Python floor is 3.10 (plus 3.13), and the 5.1.1
  static job is gone: CI runs 6.1 (Ubuntu 24.04 apt), 7.1 (Debian trixie), 8.x (macOS Homebrew),
  9.x (Windows gyan.dev) and 8.0.1 (Ubuntu 26.04 apt). The 90-day half of the deprecation
  window was waived in writing (`docs/contract.md`, "Deprecation policy"). Code:
  `_contract.REMOVED`, `_contract.MIN_PYTHON`/`MIN_FFMPEG`, `bin/install.js`'s `PYTHON_PROBE`.
  Test: `test_3_0_removed_python_3_9_and_ffmpeg_5_on_every_surface`.
- **An FFmpeg older than 6.1 is refused, not warned about.** 2.x kept the 5.x and 6.0 code paths
  (drawtext's single-value `boxborderw`, among others) and printed a warning; 3.0.0 deleted those
  paths, so an old build would no longer fail cleanly here -- it would fail later in some other,
  worse way (a filter option it rejects halfway through a render). Every tool's first
  `ffmpeg`/`ffprobe` lookup therefore refuses a version it can read as older than 6.1, with
  `kind: missing_tool` (exit 127), `error.reason: ffmpeg_unsupported` and `details: {version,
  required}`; `doctor` lists the line in `unsupported` and reports `ok: false`, and the `npx`
  installer prints the same line. A git or vendor build whose version is not a release number
  (`N-12345-g…`) is **not** refused: its age cannot be read, the same rule as the security
  advisory, and refusing it would lock out exactly the newest builds. Code:
  `runner.require_tool()`, `_contract.ffmpeg_unsupported()`, `_contract.doctor()`. Tests:
  `test_every_tool_refuses_an_ffmpeg_older_than_6_1`,
  `test_doctor_reports_an_unsupported_python_or_ffmpeg_and_fails`.
- **A Python older than 3.10 is not refused by the tools themselves, only reported.** The
  installer skips such an interpreter (and warns when it finds none), and `doctor` lists it in
  `unsupported` with `ok: false`; the scripts do not check their own interpreter version.
  Code: `bin/install.js` `findPython()`/`warnMissingPython()`, `_contract.python_unsupported()`.
- **The "Decided for 3.0" defaults now apply (2.8.0 section below).** `cut.py` keeps the edit list
  on a single `.mp4`/`.mov` stream copy (`--no-edit-list` restores `-avoid_negative_ts make_zero`);
  an SDR HEVC source's re-encode stays HEVC, x265 8-bit BT.709 (`--no-keep-hevc` restores x264);
  `--vfr-guard` defaults to `sampled` (`--vfr-guard average` restores 2.x). `--edit-list` and
  `--keep-hevc` are still accepted, so a 2.x command line runs unchanged. `precision` is the least
  exact segment's (equal to `least_exact_precision`, which stays) and `keyframe_snapped` equals
  `start_snapped`; `contract_version` is `2.0`. Code: `cut.main()` (the `--no-` flags and
  `KEEP_HEVC`), `cut.report_precision()`. Tests: the cut-copy tests in `tests/test_cut_copy.py`
  that pin a default `.mp4` copy keeping its edit list, an SDR HEVC re-encode staying HEVC
  (`test_sdr_hevc_is_encoded_as_hevc_8bit_bt709`, `test_a_reencoded_cut_of_an_sdr_hevc_source_stays_hevc`)
  and the sampled VFR guard by default, and the precision tests in `tests/test_editing.py` that pin
  `precision` as the least exact segment's and `keyframe_snapped` as `start_snapped`.

## External review, 2026-09-14 (1.17.0)

An outside review of the repository at 1.17.0, alongside eval 18. What it raised, and what was
decided. Recorded here so none of it is re-proposed from scratch.

- **P0-1 — run eval 18 before any further feature work.** Accepted, and **done before this
  patch**: eval 18 ran on 1.17.0 (100 prompts, independent grading) and its findings are what
  1.17.1 fixes — the delivery templates never reached `--fit-size`, the project schema refused
  the fit keys, and SKILL.md routed none of the 1.17 features.
- **P0-2 — issue #234, `probe.py` reports `?s | no video | no audio` on a cp932 Windows box.**
  Accepted and **fixed in 1.17.1**: every child capture in `scripts/` passes
  `encoding="utf-8", errors="replace"` instead of decoding with the machine's code page, and a
  probe whose ffprobe printed nothing refuses (`kind: input`) rather than returning a document of
  nulls with exit 0. A source-level test keeps `text=True` without an encoding out of the tree.
- **P0-3 — the roadmap's "released version today" line lagged the bump.** Accepted; the checklist
  half landed in the eval-18 docs PR (`CONTRIBUTING.md`'s release checklist now says to move that
  line in the same PR as the version bump) but the line itself still read 1.16.0 against a
  `package.json` of 1.17.0 until review 17 caught it; **done in 1.17.1**.
- **P1-4 — `scripts/_common/text.py` is the next module too large to review in one pass.**
  Accepted, and deliberately **not mixed into 1.17.1**: it is a behaviour-free split, so it gets
  the same treatment `_common.py` got — its own no-change release after 1.17.1, with the contract
  snapshot, the MCP surface and every `--help` byte-identical.
  **Done in the refactor after 1.17.3.** `text.py` (1,655 lines, 111 top-level definitions) was
  cut along its own section comments into `fonts.py` (font tables, `char_script`/`detect_script`,
  the fontconfig lookups, `script_font_for_text`), `emoji.py` (clusters, assets, the support
  probe, `emoji_filter_chain`), `drawtext.py` (option building, escaping, the shaping probe) and
  `wrap.py` (the advance table, the caption wrapper, `fit_size`); the import graph is acyclic
  (emoji → emit; fonts → emoji; drawtext → runner, decision; wrap → fonts, emoji) and every body
  moved byte-identical, checked by AST source segment. `text.py` stays as a re-export shim that
  mirrors rebinding to the defining part, the way the `_common` facade does, and the facade's
  module list gained the four parts so a `mock.patch("_common.<name>")` still reaches the
  binding the code reads at call time. The release rule held: `contract --json` and every
  script's `--help` were dumped before and after and diffed empty, the contract and MCP
  snapshot tests pass, no behaviour change.
- **P1-5 — reports copy the English boilerplate lines into non-English answers.** Accepted:
  SKILL.md's failure example now shows the Japanese rendering of `Check:`/`Look:`'s filler lines,
  so the rule ("these are sentences, not labels") has an example next to it.
  Since the SKILL.md restructure after 3.1.1 the full Japanese five-line example lives in
  `references/report.md`; SKILL.md keeps the rule with its Japanese `Check:`/`Look:` lines.
- **P1-6 — eval prompt `ml2` tested a refusal, not the mux.** Accepted: `ml2` now ships a German
  SRT and a video and expects `caption|render`.
- **P1-7 — the 42-tool MCP `tools/list` is paid for by every session.** Accepted, and **shipped**:
  `tools/list` defaults to the core 12 (`render`, `look`, `caption`, `export`, `check`, `fit`,
  `cut`, `audio`, `loudness`, `graphics`, `silence`, `probe`), chosen from eval iterations 17-20's
  `expect` frequency, not taste. `FFMPEG_SKILL_MCP_FULL=1` lists all 42; the other 30 stay
  reachable by name through `tools/call` either way, and the contract still describes all 42.
- **P1-8 — at least one routing run on a non-Claude model.** Accepted as an `evals/run.py` task,
  and **shipped**: `run.py` grades any transcript file against `tasks.json` or the fuller
  `agent_prompts_24.json`/`agent_prompts_exec.json` sets with substring and regex checks only
  (`--json` output, an `a|b` alternation in `expect`, and the `grader_expect`/`grader_not`
  regexes), no `claude` CLI or LLM-judge dependency anywhere in the path. `evals/README.md`'s
  "Running this from Cursor, Codex, or another harness" section documents the walkthrough. What
  is still true, and stated rather than fixed: the maintainer has not run another vendor's model
  from this environment, so no cross-vendor number is published here yet -- the harness is ready
  for whoever does.
- **P2-9 — issue #143 (real-device corpus) has no acceptance criteria.** Accepted as written in
  the issue: the corpus run is the criterion, one row per device family.
- **P2-10 — `--cache` has no failure-path tests.** Accepted and **closed in this patch**: the
  existing tests cover hit, miss, invalidation (stage args, ffmpeg build, skill and contract
  version, `--fast`, container) and the atomic cache write; what was missing — a failed stage
  must cache nothing and leave no work directory — is now a test.
- **P2-11 — no accuracy numbers for the beat grid and filler removal.** Accepted: those wait for
  eval-19 data rather than being asserted from the implementation.
- **P2-12 — reorganise SKILL.md's table by intent.** Accepted, and it **stays 1.20.0**: 1.17.1
  spends its byte budget on the missing routing rows, which is the same finding at a smaller
  scale.

## External review, 2026-09-13

An outside review of the repository at 1.13.0 (eval 14). What it raised, and what was decided.
Each item is recorded here so it is not re-proposed from scratch.

- **`scripts/_common.py` is too large to review in one pass.** Accepted, and **done** in the
  behaviour-free refactor release after 1.15.0, not folded into a feature minor: the module is a
  package of six -- `runner` (process execution and timeouts), `probe` (ffprobe and the measured
  facts), `decision` (the pure copy-vs-re-encode and capability choices), `emit` (result
  documents, `die()`, `info()`), `color` (colour tags and the HDR paths) and `text` (fonts,
  scripts, emoji, drawtext) -- and `scripts/_common/__init__.py` is a facade re-exporting all 184
  of their names, so every `from _common import ...` and every `_common.<name>` in the tools and
  tests keeps working and the diff is checkable as "no caller changed": the contract snapshot,
  the MCP tool surface and every `--help` came out byte-identical. `tests/test_all.py` split by
  tool group in the same release. Two things
  the review suggested alongside it were **rejected**: a `MediaInfo` dataclass in place of the
  probe dicts (the dicts are the `--json` payload and the contract's `output_schema`; a
  dataclass would add a conversion layer on the hot path and a second shape to keep in sync),
  and a different overwrite policy (writing to a temp path and renaming into place stays — it is
  what makes a killed or timed-out run leave no partial output, and 2.0's refusal default is
  built on it).
- **The evaluation is Claude-only.** True, and it is stated rather than fixed: the agent runs use
  a Sonnet agent, the independent grader is Opus, and the trigger judge is Sonnet. The maintainer
  cannot run other vendors' models from this environment, so a cross-vendor number would be
  invented, not measured. What is done instead, **shipped**: `evals/run.py` is a regex/substring-
  only grader runnable from Cursor, Codex, or any harness that can produce a transcript file —
  `--prompts` selects `tasks.json` (the 29-prompt routing/refusal set) or the fuller
  `agent_prompts_24.json`/`agent_prompts_exec.json` sets, and `evals/README.md` documents the
  walkthrough. Anyone with access to another model can run it there and publish the result,
  reported as its own number (see that section's "Comparing results across vendors") rather than
  a delta against this repo's own Claude-based iterations. The harness reads transcripts and
  files; nothing in it is Claude-specific by design.
- **`references/` is rarely read during evals.** Measured and expected. The reference files are
  the long-form detail, and SKILL.md's request→script table is what carries a job: iteration 11
  showed that pointing agents at the reference files cost tokens without changing outcomes, and
  1.11.1 reworded step 0 accordingly. The answer is not to make `references/` more attractive but
  to make the table better: the **intent-clustered request table is planned for 1.20.0**.
- **The MCP catalogue costs a client context on every session.** A 42-tool `tools/list` is paid
  for by every session, including the ones that call two tools. Decided and shipped in **1.18.3**:
  the default listing becomes the core 12, the other 30 are reachable lazily through `tools/call`
  or `FFMPEG_SKILL_MCP_FULL=1`. The contract still describes all 42 — the surface does not shrink,
  only the default listing.
- **The roadmap read as though planned work had shipped.** Fixed: `docs/roadmap.md` now marks
  every version up to 2.0.0 shipped + evaluated (naming the iteration), shipped with eval pending, or
  planned, and the reconciliation is against `CHANGELOG.md` and `evals/results/`. It has no entry
  for a release after 2.0.0; `CHANGELOG.md` is the record of those.
- **The README over-claimed platform coverage.** Issue #143 (the full real-device corpus on
  Windows, and an install reproduced by someone other than the maintainer) is still open. The
  README now says what is actually covered: the contract and test suite on Linux, macOS and
  Windows; the real-device media corpus on Linux and macOS; the Windows corpus open.

