# ffmpeg-skill design decisions 14 of 24

Verbatim sections moved 2026-12-16 from `kajisho5__ffmpeg-skill/docs/design-decisions.md` when that file was curated into a short index; wording, code pointers and test names are unchanged. Sections, in order: After 3.8.7 — render.py, batch.py and sequence.py, the audit's remaining findings (#458); After 3.8.8 — four old grouped issues, item by item (#402, #403, #404, #429); After 3.8.9 — captions and text drawing (audit #457, #505); After 3.8.10 — compositing, time and edge inputs (#460, #461).

## After 3.8.7 — render.py, batch.py and sequence.py, the audit's remaining findings (#458)

- **A cache key reads a file's modification time in nanoseconds, not its every byte.**
  `batch.file_key()` (render.py's `--cache` uses it too) is the name, size, mtime and first and
  last MiB. The mtime was whole seconds, so a same-size rewrite of the middle within one second
  kept the key and the old output was served as cached (A277). It is `st_mtime_ns` now, the
  identity "An output is identified by size and modification time" already settled on (2.24).
  Still not seen: a rewrite whose mtime is set back (`touch -r`, a copy that keeps it) and a
  filesystem that stores whole seconds (FAT two). A full hash would read every source on every run
  and `--watch` pass; `--force` is the answer for those. Every key written before changes once, so
  the first run after the change runs every item and stage again. A project recipe's key also
  covers every file the project names (render.py's `project_input_files()`, the clip each item
  replaces left out: A80), read on every pass of `--watch` (A81). The chapters file an inline
  chapters list writes is keyed by its content (`render.CONTENT_KEYED`), since a new run writes it
  anew (A100); the chapters stage then hits when the delivery under it came from the cache (a
  hardlink keeps the artifact's mtime) and misses when it was copied without an export stage.
  Code: `batch.file_key()`, `recipe_key()`, `project_files_key()`, `render._content_hash()`.
  Test: `Issue458Tests.test_a_cache_key_changes_with_every_file_the_output_depends_on`.
- **render.py's work directory belongs to one run; an explicit `--work` replaces only render's own
  unchanged stage files.** The default directory is `mkdtemp()` beside the output
  (`<output>_work_<pid>_<random>`): named by the PID alone and reused with `exist_ok`, a later run
  that drew the same PID adopted and then deleted an earlier run's kept preview (A77). With
  `--work DIR`, the stage files a render wrote are recorded with their identity (size, mtime_ns,
  inode, device) in `DIR/.ffskill-render-stages.json`; a later render with the same `--work`
  passes `--overwrite` to the stage whose output is one of them and still that file, so a re-run
  is not refused on its own intermediates (A98). That is the overwrite rule's "a path this same
  run wrote" extended to an earlier render of the same directory; a file edited, replaced or not
  written by render there is refused as before, and nothing in `DIR` is ever deleted. A stage's
  sidecar (caption.py's `.ass`) is replaced with it under that `--overwrite`. A `--dry-run` writes
  its chapters list to a temporary directory and removes a `--work` it had to create, `--keep` or
  not (A99). Code: `render.own_stage_files()`, `_earlier_own_stage_file()`. Test:
  `Issue458Tests.test_the_work_directory_belongs_to_one_run`.
- **An output is named for the container that is written into it.** batch.py names a `.webm`
  source's output `.mp4` unless the recipe sets `ext`, the #415 `default_output()` rule: every WebM
  item of a re-encoding recipe was refused `output_container_codecs` (A83). A recipe whose last
  step keeps WebM (a stream copy, `export.py --preset vp9-alpha`) sets `"ext": "webm"`. render.py
  without an export stage copies the last stage's file, so an output named for another container
  than that file's (`.webm`, `.mkv` for an MP4 intermediate) is refused, `kind: input`: before the
  first stage when the last file is certainly an intermediate, at the copy when it may be the
  source itself (one uncut clip); the MP4 family (`.mp4`, `.mov`, `.m4v`, `.m4a`, `.3gp`) counts as
  one container (A84). It is not converted: an export stage is the conversion. `sequence.py --dir .`
  (or `..`) names its default output after the folder's resolved name, beside it (A108).
  Code: `batch.final_path()`, `render.refuse_copied_container()`. Test:
  `Issue458Tests.test_an_output_is_named_for_the_container_it_holds`.
- **Caller text is made to fit the file it is written into, or refused where the change would be
  silent.** A chapter title in an inline `chapters` list that holds a line feed, carriage return or
  NUL is refused (`kind: input`): metadata.py's chapters file is one `TIME TITLE` per line, read as
  text (a CR ends a line), and FFmpeg ends a title at NUL, so `"Intro\n0:01 Evil"` was two
  chapters, verified (A260); metadata.py refuses a NUL in a `--chapters` file too. Other control
  characters and U+2028 reach the chapter as they are, as metadata.py keeps them. In an EDL, every
  name (the title, clip names, SOURCE FILE, LOC titles) has each line break and control character
  replaced by a space, since CMX 3600 has no escape (A261); FCPXML replaces the characters XML 1.0
  cannot hold. In the pack table a file name is one line with `|` escaped as `\|` (GFM), which
  `report.py --pack` reads back (A263). A JSON file with a lone UTF-16 surrogate escape is refused
  where it is read (`parse_json()`: every project, recipe, brand, plan and transcript), since no
  file, argument or stdout can encode it (A264). Code: `render.validate_project()`,
  `timeline._edl_text()`, `timeline._xml_text()`, `render.md_cell()`, `report.md_cells()`,
  `runner.parse_json()`. Test: `Issue458Tests.test_caller_text_cannot_add_lines_to_a_file_render_writes`.
- **An EDL refuses what CMX 3600 cannot number, and its source timecode wraps at 24 h.** More than
  999 events (the three-digit field: A265), or a record that would run past 24:00:00:00 from its
  01:00:00:00 start, is a `kind: input` refusal naming `.fcpxml`/`.otio`. A source timecode wraps
  at midnight as the media's own does (`_tc_label()`, the day `output_timecode_args()` counts):
  23:59:59:00 plus 2 s is 00:00:01:00, not 24:00:01:00 (A266). Code: `timeline.to_edl()`. Test:
  `Issue458Tests.test_an_edl_refuses_what_cmx_3600_cannot_number`.
- **`batch.py`'s glob matches without regard to case, on every platform.** `"*.mp4"` found
  `GOPR0001.MP4` on macOS and Windows and nothing on Linux, where the batch completed with
  `total: 0` and no note (A82). Each letter outside a `[...]` class is matched in either case
  (`caseless_glob()`; `pathlib`'s `case_sensitive=` needs 3.12); a class keeps its letters, and
  two sources that then reach one output name are refused by the case-folded collision check that
  already existed. A glob that matches nothing is a note. Test:
  `Issue458Tests.test_render_and_batch_do_what_their_flags_say`.
- **The rest, in the same test.** `--stop-after export` stops after the delivery (the chapters and
  check stages do not run, and a `check` it never reads is not read: A87). An executed plan reports
  its output as an absolute path (A96). `--export-timeline` probes each file once (A267).
  `--list-templates` and `--init` print a JSON document under `--json` (A102). The audiogram
  template takes `$BRAND` and draws `$TITLE` as the youtube template does, a lower third from 1 s
  to 6 s; `$TITLE` is not put inside the audiogram block, since a block whose placeholder has no
  value is dropped whole (A90). A pack writes into the directory of `-o`, which the reference now
  says (A86), and the reference lists the ten presets that turn `normalize` on and no `--codec`
  (A103); `examples/brand.json` lost a `loudness` block no tool reads (A107).

## After 3.8.8 — four old grouped issues, item by item (#402, #403, #404, #429)

- **A command that names an encoder or a filter the build lacks is refused in `run()`, not tool
  by tool.** #402 listed some twenty tools; the cause they share is that nothing looked at the
  command before ffmpeg did, so the dry run completed. `_check_build_components()` reads each
  ffmpeg command `run()` is given, as built: `-c:v`/`-c:a`/`-c:s` values after the last `-i` (one
  before an input picks a decoder), each only for a stream kind the output keeps (ffmpeg opens an
  encoder per output stream, after selection: `-an`/`-vn`/`-sn` drops the kind, and `_an_input_has()`
  finds an input file without it, so `cut.py --accurate`'s `-c:a aac` on a video-only source needs
  no AAC; a `-filter_complex` graph, a lavfi or unreadable input counts as carrying it, and explicit `-map`s
  are not read), and the filter names of `-vf`, `-af`, `-filter:v`, `-filter:a`,
  `-filter_complex` and `-lavfi` (`graph_filter_names()`: split at `,` and `;` outside quotes and
  escapes, labels dropped). It is `kind: ffmpeg` with `reason: encoder_missing` /
  `filter_missing` and `details: {name}`, what the failed run already carried, so a caller keyed
  on those sees the same refusal earlier; `--codec av1`/`prores` keep their own `missing_tool`
  refusal, which is decided before a command exists. Left out on purpose: a `*_videotoolbox`
  or `*_nvenc` encoder (`--hw` has its own platform check and CPU retry), `copy`, a lavfi input and a
  `-filter_complex_script`, every `run_analysis()` measurement (`loudness.measure()`'s loudnorm
  pass among them, which still fails in ffmpeg on a build without the filter; several callers take a failed
  reading as "no reading": cropdetect's windows, `probe.py --analyze`; the others now carry the
  cause through `ffmpeg_failure_extra()`), and any list that could not be read (an empty list
  proves nothing; the read for this check is quiet and records no `ffmpeg_list_unreadable`).
  `stabilize.py` asks for its two filters with `require_filter()` because its first pass is a
  measurement. Not done: `render.py` still finds a missing drawtext at the stage that needs it,
  after the earlier stages ran (its `--dry-run` finds it); `look.py` has no fallback for an HDR
  source without zscale, so `report.py` has no HDR sheet there; `caption.py --mode mux` is still
  listed as needing the subtitles filter and libx264, because `required` describes the default
  mode and moving them would make doctor call a build usable on which the default fails. Tests:
  `BuildComponentPreflightTests`.
- **`audio_tracks_dropped` stays unreported under `--dry-run` outside `cut.py`.** It is the
  comparison of the first input with the written file ("Not compared: ... a dry run", above);
  `cut.py` reports its own from the plan.
- **Under `--dry-run`, `probe(role="output")` is the stub whether or not a file is at the path.**
  With `--overwrite` and an earlier run's file there, a dry run read that file as its result. `cut.py`'s `output_duration` is `null` in a dry run, as the contract said. Not done:
  `cut.py --dry-run` still plans `mode: copy` for a copy the real run re-encodes when it lands
  past `--tolerance`; where a copy lands is only known by making it. Tests: `DryRunOutputTests`.
- **`cropdetect.py` measures at `round=2` and rounds a detected crop itself** (`round_rect()`,
  the filter's own arithmetic, `--round 1` read as 16 and an odd value doubled as the filter
  reads them), so a picture that reaches every edge is the frame, unrounded.
  Test: `test_cropdetect_reports_a_bar_free_frame_as_the_frame_whatever_round_is`.
- **`probe.py --analyze` makes no Log guess about an HDR stream**: `looks_like_log: null`,
  `reason: not_measured: ...`; the numbers stay. Test:
  `test_probe_analyze_does_not_call_an_hdr_stream_sdr`.
- **A verification step with no expected value carries no `provenance`.** The field says where an
  expected value came from; the `decode` step (does every stream decode) and export's
  `key_fill_pair` (the two written files against each other) have none, and wrote `measurement`
  and `output_measurement`, values the schema's enum does not have. Dropping the field, not adding
  a value, keeps the enum's meaning. Test: `test_every_provenance_a_tool_writes_is_one_the_schema_lists`.
- **`--emoji mono` on a build whose libass draws colour reports `mode: color` on the libass
  route.** `mono` and `color` build the same text, so nothing makes the glyph monochrome there; the
  result says what is drawn and warns (`emoji_mono_drawn_in_colour`). `graphics.py` sends `color`
  through libass as it sent `mono`; with `--text-render drawtext` nothing draws them, so the mode is
  `none`, they are stripped with `emoji_not_drawn`, and no colour warning is given. Tests:
  `EmojiClaimTests`.
- **`caption.py --text` refuses a file that starts as WebVTT, ASS or JSON**, naming `--srt` for
  WebVTT and `--ass` for ASS/SSA. The JSON refused is an object, or a non-empty array whose first
  element is an object or an array; an array of plain values (`["hello"]`) is cue text, as is a
  first line in brackets that is not JSON (`[Music]`). `metadata.py --chapters` drops one
  separator (`-`, a dash, `|`, `:`) followed by a space from the start of a title. `join.py
  --list` refuses concat directives rather than applying them (the argument-free `stream` too; a
  line that names a file that is there is a path): a trim is `cut.py`'s job, and a
  list that trims would otherwise join untrimmed files. `color.py --lut` checks a `.cube` for
  what lut3d needs (`LUT_3D_SIZE`, size^3 rows starting with three numbers) and leaves the other
  LUT formats to ffmpeg. `--image` (overlay, waveform) takes what the image demuxers read; a
  video or a GIF (one frame or many) is refused, as `-loop 1` always refused it, and `waveform.py` reads the plate under `--dry-run` too. `silence.py --words`
  warns about timings past the input rather than refusing: a transcript longer than a trimmed
  input is a caller's choice. Tests: `WrongFormatFileTests`, `WordsFileTests`.
- **Seen, verified and left for their own change** (the first four are fixed in the #510 section
  below): `broll.py --insert` with a still shows it for
  one frame (the input has no `-loop 1`); `--font-file` given a file that is not a font draws a
  fontconfig fallback with `font_used.substituted: false` (FFmpeg 6.1.1); unknown keys in a
  `--brand` file are ignored; `report.py --pack` takes any Markdown with a table;
  `independent_measurement` is in the provenance enum and no step writes it; and the four items of #429 (a step that writes without `{out}`, caption sidecars in
  a batch, placeholder side inputs in the cache key, Ctrl-C during a render stage), each of
  which changes the contract.

## After 3.8.9 — captions and text drawing (audit #457, #505)

- **A muxed subtitle track is neither wrapped nor split, and `--max-lines`/`--wrap` are refused
  with `--mode mux`** (A55). A soft track is drawn by the player at a size this run does not know;
  wrapping it at the burn-in size (24 of 288 lines) turned one cue on a 360x640 video into three
  consecutive cues of two words each. `--offset` and `--min-duration` still apply. A layout flag is
  recognised by its default (`--max-lines 2` and `--wrap phrase` given explicitly are accepted), as
  the 3.8.5 section's flags are. Code: `caption.main()` (`lay_out`). Test:
  `test_a_soft_subtitle_is_not_wrapped_at_the_burn_in_size`.
- **Word timings move with `--offset`** (#505). `--offset` exists because a transcript runs early or
  late against the sound, and the word timings come from the same transcript, so they are shifted
  by the same amount, for an `--srt` sidecar and for `--transcribe`. Word timings that are absolute
  to the media and must not move are not supported; a caller who has them passes no `--offset`.
  Code: `caption.shift_words()`. Test: `test_caption_karaoke_keeps_source_word_timings_after_srt_layout`.
- **The karaoke highlight waits for the first word** (A59). With real word timings the silence
  between the cue's start and its first word is an empty `\k` syllable (`sweep`) or an event with
  no active word (`word`); the energy and even splits have no lead and share the cue from its
  start, as before. Code: `caption.word_durations_from_timings()`. Test:
  `test_karaoke_waits_for_the_first_word_and_moves_with_offset`.
- **Under `--karaoke-style word`, `--animate` is one envelope spread over the word events** (A57).
  Each event gets the part of the cue's fade that falls inside it, as a `\fade` started at the
  alpha the event before ended on; a pop and a slide are carried on from where they are at the
  event's start (`\fscx` at the interpolated scale, `\move` from the interpolated point, `\pos`
  once the slide is over). A whole-cue event keeps the exact override it had, so `sweep`, a
  one-word cue and a run without karaoke write the ASS they wrote. The issue's simpler proposal
  (`\fad(in,0)` on the first event, `\fad(0,out)` on the last) left a step in the alpha when the
  first word is shorter than the fade-in, which this does not. Code: `caption.animate_fx()`. Test:
  `test_word_karaoke_takes_one_envelope_across_its_word_events`.
- **`--animate slide` ends on the line's own anchor** (A56): `--position`, a cue's `{\anN}` and the
  Style's MarginL/MarginR/MarginV, which is where libass draws the line without the slide; it
  rises 30 script lines into place for every position, as it did at the bottom. The bottom-centre
  slide with symmetric margins writes the `\move` it wrote. Code: `caption.line_anchor()`. Test:
  `test_animate_slide_ends_where_the_line_is_drawn_without_it`.
- **An SRT burn whose cue text holds `{...}` goes through the generated ASS** (A68). ffmpeg's SRT
  reader removes `{\...}` blocks itself and passes `{curly}` on to libass, where it is an override
  block and nothing of it is drawn; the generated-ASS route draws the braces and their text, so
  that route is taken, as an emoji overlay takes it, and a note says so. A cue with only `{\...}`
  blocks or a MicroDVD `{y:i}` code stays on the SRT route (ffmpeg removes those as markup, which
  `text_unchanged` does not count), and on the generated-ASS route a `{\...}` block in the same cue
  is drawn as text, as the 1.15.0 entry decided. Code: `caption.SRT_HIDDEN_BRACES_RE`. Test:
  `test_an_srt_burn_draws_the_text_in_braces`.
- **The kinsoku joins are phrase mode's** (A54). The first fill joins a no-line-start character
  (now including the fullwidth `，；：．`) to the atom before it and a no-line-end one to the atom
  after it, so the greedy fill can no longer open a line with `、` or `，` where no later pass
  reconsidered the break, and the orphan and weak-line passes move such a mark down only with the
  character it closes. A break after `，；：` is preferred as one after `、` is (it also settles the
  case where the other break would open a line with a particle). `--wrap measured` keeps 1.15's
  fill, so an older split still reproduces, and `phrase_breaks` still counts against it. Where no
  allowed break fits, a forbidden one is still taken: a bracketed run wider than the line, a line
  of about 3 em, two such characters in a row (`。ょ`). Measured on random kana and Han strings at
  4 to 12 em, not on a corpus. Code: `_common.wrap._kinsoku_atoms()`. Test:
  `test_no_line_opens_with_punctuation_that_may_not_start_one`.
- **`font_used.file` under `--bold` is the face `fc-match FAMILY:bold` names** (A70): what libass
  asks fontconfig for, the bold face where the family has one and the regular face (emboldened by
  libass) where it does not. Not measured from libass itself, and not on Windows, where nothing is
  resolved for libass. `graphics.py --template meme` draws its lines bold on the ASS route and
  reports the regular face; that is left for its own change. Code: `_common.fonts.font_choice()`.
  Test: `test_font_used_names_the_bold_face_libass_draws`.
- **In a burn, `--language` is a hint and is not checked as a track tag** (A71). It picks the
  script's font and the wrap's rules, both of which read `ja_JP` as `ja` (the wrap split on `-`
  only until now); a value neither knows changes nothing, as an absent one does. Only `--mode mux`
  writes it into the file, so only there is it refused when it is not a language code, under its
  own name, for an `--srt` track and a `--text`/`--transcribe` one alike. Code: `caption.main()`
  (`tagged_by_language`). Test: `test_language_is_a_track_tag_only_where_there_is_a_track`.
- **The emoji placeholder restores what it changed, not the Style** (A69): the four alphas (the box
  colour's at the Style's own value) and a letter spacing of 0. `{\r}` also dropped the pop, a
  per-cue `\fs` and a cue's `<i>`/`<b>`/colour for the text after an emoji. Code:
  `_ass_overlay.emoji_placeholder()`. Test: `test_the_emoji_placeholder_keeps_the_lines_own_animation`.
## After 3.8.10 — compositing, time and edge inputs (#460, #461)

- **A printed command that names a file the tool removed is a record, not a rerunnable line.**
  A concat list, an ffmetadata file, a drawtext text file, a two-pass log or a render stage's
  intermediate is written for the run and removed when the tool exits, so the line in `commands`
  that names it cannot be pasted and run again (audit A238). Keeping those files would leave a
  temporary directory behind every run; the README and the contract's `commands` description say
  which lines are records instead. Code: the tools' temp directories (`tempfile.mkdtemp`). Test:
  `test_printed_commands_say_which_name_a_removed_temp_file`.
- **A rectangle at an odd `--x`/`--y` is exact in luma; the chroma pair on its odd edge is
  shared.** `redact.py` takes its patch with `crop=...:exact=1`, gives it a transparent first
  column/row where x/y is odd and puts it at the even position before it (`overlay` places a 4:2:0
  input on the chroma grid), so no luma sample outside the rectangle changes and every one inside
  it is redacted (audit A170). A 4:2:0 chroma sample on that edge covers a pixel inside and one
  outside, and is half mixed: there is no exact answer at that resolution. `crop.py` cuts with
  `exact=1`, so the rectangle written is the one asked for. `overlay.py --position X,Y` and
  `fit.py`'s computed crop offset still landed on the even position before an odd one (10,12 for
  11,13, measured on 6.1.1); both are exact since #512 (the "After 3.8.11" section). Code: `redact.main()`, `crop.main()`.
  Test: `test_an_odd_rectangle_is_taken_and_redacted_where_it_was_asked`.
- **A hold of the last frame keeps the subtitle track.** `freeze.py` with no `--at` (or an `--at`
  at the clip's end) appends frames past the end and moves no cue, so it keeps the track as
  `--mode extend` does; a hold inside the clip or at its start still drops it (its cues would fire
  early) and says so (audit A180). Code: `freeze.main()`. Test:
  `test_freeze_of_the_last_frame_keeps_the_subtitle_track`.
- **Matroska attachments travel only into Matroska, and a second picture is reported, not
  kept.** A subtitle track's fonts are attachments, which no `-map 0:s?`/`0:d?` selects; a tool
  that keeps the subtitles into `.mkv`/`.mka`/`.mks` now maps `0:t?` as well. MP4, MOV and WebM
  hold none, so there `source_carry` lists `attachments` dropped with the warning (audit A256). A
  second playable video stream is left out by every tool that writes one picture (they write the
  one `probe()` describes, `V:0`); `source_carry` lists `video_streams` dropped (audit A258).
  Neither is a refusal: the output is what was asked for, minus what the container or the tool
  cannot carry, said. An MP4/MOV chapter text track (read by FFmpeg as a data stream with the tag
  `text`) is never copied: the muxer writes one from the chapters it is given, and the copy was a
  stray data track with the old titles (audit A173). Code: `runner.carried_stream_maps()`,
  `emit.source_carry()`. Tests: `test_attachments_and_a_second_picture_are_kept_or_reported`,
  `test_a_chapter_track_is_not_copied_as_a_data_stream`.
- **`render.py` compares its output with a project's one source only.** Its stages run as their
  own tools, so it probes the source itself before it reports: a project whose clips are all one
  file, with no music, replacement or effects track, no video layer and no audiogram, gets
  `source_carry`; any other mixes sources, and is not compared, as for any tool with two (audit
  A255). The start timecode counts as kept when every stage that compared it kept it (a cut from
  1 s writes the label of the frame it starts on, not the source's), as dropped when one dropped
  it; a stage served from `--cache` replays the verdict its entry recorded. Code: `render.emit()`,
  `render.project_source()`. Test: `test_a_one_source_render_says_what_its_output_lost`.
- **`background.py --gradient` runs corner to corner at every angle.** C1 is on the corner the
  direction starts from, C2 on the opposite one; the `gradients` source is drawn on a square as
  wide as the frame's diagonal and the frame cropped from its middle, since `gradients` takes its
  two points only inside its own frame (a point below -1 is refused, one past the edge replaced by
  a seeded random one). Every angle outside 0-90 failed as `kind: ffmpeg` (audit A169), and inside
  it the far point lay past the frame, so the picture of `--angle 0`/`90` changes too. Code:
  `background.gradient_source()`. Test: `test_background_gradient_runs_corner_to_corner_at_any_angle`.
- **`memory_heavy` is keyed on the decoded frames held, about 2 GiB.** `reverse.py` and
  `loop.py --boomerang` hold every decoded frame; the estimate is width x height x the chroma
  planes (4:2:0 1.5, 4:2:2 2, 4:4:4 3, plus an alpha plane) x 2 bytes above 8 bits x the frames.
  reverse.py warned on a length above 60 s, so 30 s of 4K60 (about 21 GiB) went unwarned and 61 s
  of 320x180 was warned (audit A174). It is an estimate for a warning, not a limit: nothing is
  refused. Code: `decision.held_frames_bytes()`. Test:
  `test_reverse_warns_from_what_it_holds_not_from_the_length`.
