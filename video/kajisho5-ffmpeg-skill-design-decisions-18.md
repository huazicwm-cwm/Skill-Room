# ffmpeg-skill design decisions 18 of 24

Verbatim sections moved 2026-12-16 from `kajisho5__ffmpeg-skill/docs/design-decisions.md` when that file was curated into a short index; wording, code pointers and test names are unchanged. Sections, in order: After 3.8.20 — the decided items of #510; After 3.8.21 — variable-frame-rate sources in reverse, speedramp and freeze, and the timeline of several clips (#523, #526).

## After 3.8.20 — the decided items of #510

- **A real `render.py` run checks every stage's filters and encoders before the first stage, by
  running its own dry run.** A stage finds a filter or an encoder the build lacks when it runs
  (`_check_build_components()` reads the command that stage builds), so a real render cut and fit
  the footage and then failed at the graphics stage of a build without drawtext, while its
  `--dry-run`, which runs every stage's own dry run, was refused before anything encoded. The
  project is known before the first stage, but what each stage needs is decided inside the stage
  (graphics' text route, an HDR source's tone map, a preset's encoder), so the check is not a
  second list of filters per stage kept in render.py: the real run runs the same command line with
  `--dry-run`, and when that is refused with `filter_missing` or `encoder_missing`, the real run is
  refused with the same kind, message, `reason`, `details`, hint and `stage`, its `commands`
  empty. Any other outcome of the dry run (a refusal for another reason, a timeout) is left to the
  real run, which decides on the files as they then are: a dry run plans on stubs for pending
  intermediates and is refused in cases a real run completes (the `.ogg` batch join under "Dry run"
  above). The cost is one dry run, measured at about 1 s for a template render of a 60 s clip on
  FFmpeg 6.1.1, against 59-78 s for the render; a project whose dry run measures (a silence stage,
  a `--snap beats` clip) measures twice. A filter a stage chooses on a measurement of an
  intermediate the dry run does not have yet (it is pending) is still found at that stage. A pack
  (`--template all`) is a render per destination, and each checks itself; the pack renders the
  other destinations as before. `waveform.py` with `--title`, `--srt` or `--text` is the same
  shape (it encoded the visualisation, then its title stage was refused) and does the same. Code:
  `runner.refuse_missing_components_first()`, `render.main()`, `waveform.main()`. Test:
  `MissingComponentFirstTests`. Siblings seen and not changed: a `batch.py` recipe of steps runs
  every item's earlier steps before the step that needs the filter, item after item (a `project`
  recipe is a render and checks itself); a batch dry run per item, or of the whole folder, before
  the first real step is a cost per item, and whether one item's missing filter refuses the batch
  or only that item is a decision of its own. `export.py --normalize` runs `loudness.py` after the
  encode, but loudnorm is part of every build. `report.py` records a contact sheet that could not
  be drawn and goes on ("`report.py` accounts for every section" above).
- **`look.py` on an HDR source without zscale is refused, dry and real (`filter_missing`).** Its
  tone map is `hdr_to_sdr_chain()`, the one `color.py --to-sdr` uses, and on a build without
  zscale the only other filters that read PQ or HLG are GPU ones (libplacebo, `tonemap_opencl`,
  `tonemap_vaapi`), which need a device this skill does not set up and cannot count on;
  `colorspace` has no PQ or HLG transfer. A sheet drawn from the HDR frames as they are would show
  colours the source does not have, so the refusal stands, and `report.py` records it for its
  contact sheet. Code: `look.py` (the tone-map chain), `_common/color.py`. Test:
  `test_an_hdr_contact_sheet_without_zscale_is_refused`.
- **`cut.py --dry-run` does not read packets for a single segment, and says what a real run may
  still change.** Where a single stream copy lands is measured from the written file
  (`cut_one()` judges its length against `--tolerance`); reading the packets in the dry run would
  make every plan as slow as a cut's own measurement, and the plan would still not know a copy that
  fails or loses a stream. So a plan of `mode: copy` names in `possible_reencode_reason` the
  `reencode_reason` values a real run may add, which turn it into `hybrid`: `tolerance` when a
  copied part, video or audio-only, is judged by its written length (an audio-only copy was left
  out until the review of #537; not under `--tolerance -1`, and not for a
  `--segments` part whose end is snapped to a keyframe: the `--segments` dry run reads the packets
  and judges those parts as a real run does), `copy_failed` and `stream_lost` on every copy, and
  `concat_fallback` on a `--segments` copy join; a plan of `mode: smart` names `smart_fallback`,
  since its checks run on the written cut (`smart.checks` is null). A `notes` line says the same in
  words. It is `[]` in a real run and for a plan that already re-encodes. `batch.py --dry-run`
  counts the plans in `cut_stream_copy` and its summary line says they are planned stream copies a
  real run may still re-encode, not that they stayed lossless. Code: `cut.possible_reencode_reason()`,
  `cut.possible_reencode_note()`, `batch.main()`. Tests:
  `test_a_planned_copy_says_a_real_run_may_re_encode_it`,
  `test_smart_cut_copies_the_whole_gops_and_reencodes_only_the_ends`,
  `test_batch_reports_cuts_stream_copy_vs_hybrid_rate_across_the_folder`. Sibling seen and not
  changed: `color.py --retag --dry-run` reports `reencoded: false`, and a real run re-encodes when
  the copy fails or ffprobe still reads the old tags on the written file; its plan names no such
  possibility.
- **A batch step that writes without naming `{out}` stops the batch (#429 item 1).** Every step
  runs with `--json`, and its document's `output` is the file it wrote (or, under `--dry-run`,
  would write): null for a step that only reads (`check.py`, `probe.py`, `cropdetect.py`,
  `scenes.py`, `verify.py`), a path for every writing tool with no `-o` (its default output beside
  its input). A step that names neither `{out}` nor an `-o` of its own and reports one is refused
  (`kind: input`, `reason: step_writes_without_out`, `details.file`) and no later item starts
  (`skipped: "recipe_refused"`): its file is not what the next step reads (that is still this step's
  input) nor what is delivered, and the next pass took `<stem>_meta.mp4` beside the source for a new
  item. The tool's own document is the rule, not a list of which tools write under which flags
  (`loudness.py --measure-only` writes nothing; `loudness.py` does). A dry run finds it with nothing
  written; a real run has written that one file (items in flight under `--jobs` one each) and the
  refusal names it; it is left where the tool put it. A step that names `-o` itself
  (`look.py {in} -o {in}.png`, a contact sheet beside each source) placed its file on purpose and is
  not refused. Code: `batch.wrote_without_out()`, `names_output()`, `process()`, `main()`. Test:
  `test_a_batch_step_that_writes_without_out_stops_the_batch`.
- **`render.py` delivers its captions stage's SRT; `batch.py` names a side file it loses (#429
  item 2).** A `captions.text` cue file is turned into an SRT by `caption.py`, beside the stage's
  intermediate in the work directory, and was removed with it. It is now `<output>.srt`
  (`caption_srt`), guarded as a side file of the output before the first stage (an existing one
  refused without `--overwrite`, never an input or the output) and placed under the output's lock
  (`place_output()`). Nothing after the captions stage re-times the picture except the export's
  trim to a platform's maximum, so the SRT is not delivered (`caption_srt_not_delivered`, reason
  `timeline_changed`) when the export reports `trimmed` or the delivery is more than 0.25 s shorter
  than the captioned stage; nor when the stage came from `--cache`, which keeps the video only
  (reason `cached`). Captions from `srt` or `ass` are the caller's own files and are not copied. In a
  batch a later step may re-time anything, so a side file a step before the last writes beside its
  intermediate is not delivered: a `batch_side_file_not_delivered` skip names it, and only the last
  step's side files land beside the output, as before. Code: `render.deliver_caption_srt()`,
  `batch.work_files()`. Tests: `test_a_render_delivers_its_captions_srt_beside_the_output`,
  `test_a_batch_records_a_side_file_lost_with_an_intermediate`.
- **A side input built from `{in}` is keyed per item (#429 item 3).** `side_inputs_key()` keys the
  literal paths a recipe names; a path built from a placeholder was skipped, so an edited
  `{in}.png` served the old output. The first step's `{in}` is the item's source, so its derived
  path is resolved and keyed by content per item (`item_side_inputs_key()`; a recipe with none keeps
  its old key, so existing caches still hit). A later step's `{in}` is an intermediate that does not
  exist before the item runs and cannot be keyed: such an item is never served from the cache nor
  stored (`cache_miss: {reason: side_input_unresolved, step, argument}`). A rerun after the edit
  re-encodes and, as for an edited source, replaces the earlier output only with `--overwrite`
  ("left by an earlier run, is refused as before", above). The sweep found the same class in
  `render.py --cache`: a stage's key hashed the `--brand` file's bytes, not the logo and font file
  it names, so a font replaced under its name was served; those are keyed now
  (`render._brand_files_key()`, only for a stage with `--brand`). Test:
  `test_a_side_input_built_from_in_is_in_the_batch_cache_key`.
- **An interrupted render or batch says what it kept (#429 item 4).** A render stage that writes
  outside the work directory (the export writes the delivery itself) has its destination's
  identity (size, mtime_ns, inode) recorded before it starts (`runner.watch_destination()`); after a
  stop, a file there that is not that file is this run's and is reported kept, unverified, by the
  #415 rule ("kept, without the step that was stopped", `output`), while the caller's own file,
  untouched or restored by the stage's cleanup, is not claimed. Recording the destination as written
  up front would have claimed that file. Ctrl-C during export's `--normalize` loudness pass said
  "nothing was written" with the export's encode at the output. The work directory, removed at exit
  unless `--keep`/`--work`, is in `STATE.temp_dirs`, and its stage files are no longer listed as
  "still on disk". A batch row stopped in its last step carries `kept` for such a file at the
  final path. The output lock and its `.takeover` file left beside a stopped child came from a
  second signal: a Ctrl-C reaches every process of the group and the parent then sends SIGTERM, and
  the handler raised again from inside the lock's `__exit__`; a second signal during the stop is now
  ignored (`runner._on_signal()`), and the parent's SIGKILL after `STOP_GRACE` still ends a cleanup
  that hangs. A process killed outright (SIGKILL, a power cut) still leaves its lock; the next run
  takes it over as stale (its pid is dead). Code: `runner.watch_destination()`,
  `kept_deliverables()`, `written_on_disk()`, `_on_signal()`, `render.sh()`, `batch.process()`.
  Tests: `test_an_interrupted_stage_reports_the_file_it_wrote_and_not_the_work_directory`,
  `test_a_second_signal_during_the_stop_does_not_leave_the_lock`,
  `test_ctrl_c_during_the_export_s_loudness_pass_reports_the_kept_delivery`. Seen and not changed:
  `verify.py` runs its steps for real into its own `--out` directory (its stop was not tried here);
  `multicam.py` and `sequence.py` run one ffmpeg command, whose partial output run() removes.
- **The review of #537: four more places the same decisions reach.**
  - *The flags a parent adds go before a `--`.* The up-front check ran
    `render.py ARGV --dry-run --json`; with the input after `--` the two flags were positionals, the
    child was refused (exit 2, no document) and the check was skipped with only an info line, so
    the stages ran up to the one that lacks the filter. `runner.with_flags()` puts added flags
    before the first `--`; batch's steps (a recipe step with `--` was refused: `unrecognized
    arguments: --dry-run --timeout 1800 --json`), `render.py`'s executed plan and the MCP server's
    raw `argv` use it too. Tests: `test_a_real_run_is_refused_before_its_first_stage_as_its_dry_run_is`
    (the `--` case), `test_a_step_with_a_double_dash_still_gets_the_shared_flags`.
  - *A `FILE:SUFFIX` side input is keyed by FILE.* `caption.py --srt FILE:LANG` reads FILE
    (`split_srt_lang()`); batch's keys (literal and `{in}`-built) hashed the whole token, which is
    no file, so an edited subtitle file kept its key. `batch.side_input_file()` takes the token when
    it is a file, else the part before the last colon when that is one. No other tool takes a
    file with a suffix (multicam's `--cuts` and speedramp's spans are times). Test:
    `test_a_file_lang_side_input_is_keyed_by_its_file`.
  - *An entry stored before the `{out}` check is not served for a recipe that needs it.* A row of
    `["metadata.py", "{in}"]` cached as `written: false` was served, so the recipe never met
    `step_writes_without_out`. An entry now records `output_checked`; for a recipe with a step that
    names no `{out}` an entry without it is a `cache_miss` (`entry_predates_output_check`), runs once
    and is stored again. A QC recipe (`check.py` over a folder) measures again once after the
    upgrade; a recipe whose steps all name `{out}` keeps its entries. Test:
    `test_a_cache_entry_from_before_the_output_check_is_not_served`.
  - *Interrupted reports.* A `project` recipe item is a render that writes the final path, and is
    watched as a last step is (`kept`); batch's own handler ignores a second signal as
    `runner._on_signal()` does (the exit code was the SIGTERM's for a Ctrl-C, and the stop ran
    again); render watches the delivery even when `--work` is the folder that holds it (it was
    taken for an intermediate). verify.py and multicam.py use the runner's handler, and the MCP
    server sets none. Tests: `test_ctrl_c_during_the_export_s_loudness_pass_reports_the_kept_delivery`
    (the project subtest), `test_a_second_signal_to_batch_keeps_the_first_signal_s_report`,
    `test_an_interrupted_stage_reports_the_file_it_wrote_and_not_the_work_directory` (the `--work`
    case).
  - *An audio-only copy names `tolerance` in its plan.* It is judged by its written length like a
    video copy but returned before the dry run recorded that (`cut.cut_one()`); a `--segments`
    audio join's parts go the same way. Test: `test_a_planned_copy_says_a_real_run_may_re_encode_it`.
- **The second review of #537.**
  - *A batch step's brand assets are keyed.* A step's `--brand` file, literal or built from `{in}`,
    was keyed by its own bytes; its `logo` and `font_file` (resolved against the brand file's folder,
    as `load_brand()` does) are keyed now too, through `decision.brand_asset_files()`, which
    `render.py`'s stage key also uses. A project recipe's key already had them
    (`project_input_files()`), and a `--plan` fingerprints them. Test: `test_brand_assets_are_in_the_batch_key`.
  - *The key is made again before an item is stored.* It was made when the pass looked the item up;
    a side input edited while the item waited or ran was stored under that key, and putting the old
    file back (a copy that keeps its mtime) served an output made from the edited one. `store()`
    makes the key again from the files as they are and stores nothing when it differs
    (`batch_cache_inputs_changed`); the next run makes the item again. Test:
    `test_an_item_whose_side_input_changed_while_it_ran_is_not_cached`.
  - *A side delivery is never the stopped run's `output`.* `render.py` marks the SRT it delivers as
    a side delivery (`mark_delivered(side=True)`), so a stop in the chapters or check stage reports
    the video as `output`; the message still names both. Test:
    `test_a_stop_after_the_srt_is_delivered_names_the_video_as_the_output`.
  - *The rows carry what the summary names.* `batch.py --dry-run` rows carry
    `cut_possible_reencode_reason`, per `cut.py` call. The contract's `possible_reencode_reason`
    says the dry run does not write or measure the output cut; a `--segments` dry run does read the
    source's packets.


## After 3.8.21 — variable-frame-rate sources in reverse, speedramp and freeze, and the timeline of several clips (#523, #526)

Measured on `make_vfr_flash_beep()`'s clip (30 fps with two runs of six frames dropped, from 0.1 s
and from 2.1 s, so 27 fps on average; a two-frame flash and a 40 ms beep every second from
0.5 s) and on `make_flash_beep()`'s constant 30 fps one, FFmpeg 6.1.1 only. The 18-19 ms by which
every flash of the VFR clip follows its beep is the 27 fps grid's own (the flash at 0.5 s lands on
the slot at 0.519 s, "After 3.8.14").

- **A VFR picture is conformed before `reverse`, each slot taking the last frame that starts
  before the slot ends** (#523). `reverse` hands its frames the forward timestamps in order, so a
  reversed VFR picture kept its gaps where they were in forward time: every flash came 0.19 s
  after the reversed beep, and 0.23 s late with `--no-audio` (whose picture ran 4.074 s). With
  `fps=R:round=down` ahead of the reversal the reversed picture is the conformed forward one
  mirrored, and the flashes land on the 27 fps slot at or after where they belong (a flash that
  ends at s + 2/30 starts at 4 - s - 2/30 reversed: 0.444 s for 0.433), 14-16 ms before the
  reversed beep (which starts 0.04 s before the end of the source's, so the fixture itself puts
  them 27 ms apart), in a 4.000 s picture, with and without sound. The nearest frame to each slot,
  the forward conform's rule, is not used: the last slot's nearest frame can be the one before a
  real last frame that starts after the slot's middle (1.983 s on a 1/60 grid against a slot at
  1.951 s), and the reversal then opened on it, which
  `test_reverse_of_a_variable_rate_clip_opens_on_its_last_frame` pins (the reason this was left
  open in "After 3.8.14"). A `settb=AVTB` follows the conform: its output's time base is one frame,
  and the trim after it rescales its half-frame bound to that base (see freeze.py below). The
  constant-rate path is unchanged. Code: `reverse.main()`. Tests:
  `test_a_reversed_variable_rate_picture_keeps_its_sound`,
  `test_reverse_of_a_variable_rate_clip_opens_on_its_last_frame`.
- **Every `atempo` chain is led by a window and a half of silence and cut by a window after;
  a 1x `speedramp.py` segment is not retimed** (#523, #541 review). `atempo` lays its first
  window down without retiming it and sets everything after it about half a window early, the
  window being the power of two at or above sample_rate / 24 (1024 samples at 44.1 and 48 kHz,
  256 at 8 kHz, 2048 at 96 kHz; measured at each): `speedramp.py`'s beeps came 21.3 ms early at
  1x and 40 ms at 0.5x on a constant-rate clip, `fit.py --method speed`'s 17-25 ms (1.11x,
  0.91x), `audio.py --tempo`'s 10-31 ms (1.5, 0.8, 3) and 89-123 ms at 0.3 (two stages), and a
  1x track ended 21 ms short. That is the cause the 3.8.16 entry gave as "atempo" and left.
  `atempo_chain_with_lead()` puts half a window of silence per stage ahead of the first one
  (each stage's half window of its own input is the earlier stages' tempo product times that
  many of the chain's input) and a whole window more, then cuts that window off the output at
  the chain's tempo and moves its timestamps back by it, so a track that starts after 0 keeps its
  start. The extra window is the review's finding: with the half window alone the chain's first
  window, which atempo fades in, lay over the input's first 21 ms, and a 10 ms tone there came out
  7 dB down at 1x and was gone at 1.5x and 2x (`speedramp.py`, `fit.py --method speed` 2x and
  `audio.py --tempo 1.5`); it now keeps its -1.9 dBFS peak at every factor tried (1, 1.5, 2, 0.5,
  0.3), a slowed tone spread over the windows its new length takes. Through a single stage
  (0.5x to 3x) the beeps' mean onset is within 5 ms of where the retiming puts them in every case
  above and a single beep within half a 30 fps frame (12.6 ms at 0.91x; atempo places its
  windows by the content). Through a chain below 0.5x the claim is narrower: a 40 ms beep slowed
  to 0.3x is laid down as several grains, the first of which can sit anywhere in a window that
  holds the beep's start, so its onset is within one window (2048 samples, 43 ms at 48 kHz) of
  its place, no closer: -34 to +26 ms (0.3x on FFmpeg 6.1.1: 0, -24, -34, -14 ms; 0.25x: +26,
  -27, -8, -7; macOS's 9.0.2 at 0.3x: -1, -23, -34, +7, its third beep read as four onsets),
  where the systematic shift was 70-155 ms early. The test takes, for each beep, the first onset
  from 0.25 s before its place to a window after the stretched beep ends, and says "not
  measured" when there is none; a failure prints the onsets, the chain and `ffmpeg -version`.
  The other CI versions (7.1, 8.0.1, Windows' 9.0.2) passed the earlier nearest-onset form. Each
  beep is held to the bound of the segment it is in: the two 3x beeps after `speedramp.py`'s
  0.25x segment are held to half a frame (7 and 8 ms early on 6.1.1), not to the chain's window,
  and the 5 ms mean is read only where all four beeps go through one stage. A 1x `speedramp.py` segment is cut and not retimed, so its
  sound is the source's to the sample; `fit.py --method speed` within 1e-4 of 1x and `audio.py
  --tempo 1` already added no `atempo`. One lead for the chain, not one per stage: an `adelay`
  between two stages made FFmpeg 6.1.1 fail a graph that joins the result with `concat`
  ("Invalid data found when processing input", `speedramp.py --segment 0-2:0.25 --segment
  2-4:3`). `speedramp.py` measures its sound on the VFR clip within half a frame now (its row in
  `test_a_variable_rate_conform_keeps_each_picture_within_half_a_frame` checks the sound too),
  and `test_speedramp_segments_hold_the_frames_between_their_retimed_ends` holds the picture to
  its slot and the sound to its place (within 4 ms) separately: their difference adds the grid's
  18.5 ms to any sound offset. `fit.py --method speed` still ends a retimed track on the
  millisecond `-t` ("After 3.8.11"): 3 s to 1.23425 s still writes 59392 AAC samples. A rate that
  is not known (a dry run's pending input) leaves the chain as it was. The window rule is
  af_atempo's own; it was measured on 6.1.1 only, and the CI jobs on 7.1, 8 and 9 run the tests.
  Code: `decision.atempo_lead()`, `atempo_chain_with_lead()`, `fit.atempo_chain()`,
  `speedramp.main()`, `audio.main()`. Tests: `test_a_tempo_change_keeps_each_sound_where_it_belongs`,
  `test_a_tempo_change_keeps_an_attack_at_its_start`.
- **`freeze.py` conforms a VFR picture as it is decoded when it holds a frame inside the clip,
  and works on the delivered grid** (#523). On the source's own frames the head segment ended at
  its last frame's nominal duration, so with `--at` inside a gap the hold, and everything after
  it, started the rest of the gap early against the sound, which is cut at `--at`: 56 ms at
  `--at 0.15`, 93 ms at `--at 2.2`, with the picture 4.926 and 4.889 s long for 5. With
  `cfr_at_input()` every frame time (the cut, the hold's frame, the hold's count) is on the 27 fps
  grid, the flashes after the hold land within half a frame of their beeps, and the picture holds
  every slot (135 frames). The conformed picture's time base is one frame (1/27 s) and `trim`
  rescales its bound to it, so a half-frame bound written to the microsecond (3.907407 for --at
  3.9) became frame 105 itself: that frame was cut from the head and held in place of frame 106,
  two frames short. A `settb=AVTB` after the conform keeps the bounds between the frames. The
  grid is laid from the picture's start (`setpts` to 0 ahead of the `fps` filter, the picture's
  trims counted from there): the filter lays it from the clock's 0, and every time above is
  counted from the start, so a picture that starts 50 ms after its sound came out a frame early
  after the hold (flash minus beep 68 ms before it, 31 ms after; on 3.8.20 `--at 2.2` moved it
  73 ms). The joined picture's timestamps are then rebuilt from its frame count (`setpts=N*...`
  ahead of the closing `fps`, as `speedramp.py` does): FFmpeg 6.1.1's video `concat` gives a
  one-frame segment no length, so a hold of one frame (`--hold 0.04` at 30 fps, `--hold 0.05` on
  the 27 fps clip, on constant-rate sources too and on 3.8.20) lost its frame and the rest of the
  picture ran a frame before its sound (33 ms on the 30 fps clip; #541 review). The picture is not
  moved back after the conform: a `setpts` there left its frames no
  duration and no rate from FFmpeg 7.0, and the hold's `tpad` after it cloned nothing (109 frames
  for 135 on 7.1, in CI; 6.1.1, 8.0.1 and 9.0.2 wrote 135). A hold at the start or
  the end of the clip already ran through `with_cfr()` and is unchanged. (After 3.9.0 a hold at the start is conformed first,
  #538.) Code: `freeze.main()`,
  `decision.cfr_at_input()` (its `origin`). Tests: the `freeze-gap` rows of
  `test_a_variable_rate_conform_keeps_each_picture_within_half_a_frame`,
  `test_a_variable_rate_freeze_keeps_every_frame_of_its_grid`.
- **Swept for the class "a tool that moves time on a VFR source puts its picture more than half a
  frame from its sound"**, and for "a sound retimed by atempo is early". `python3 tests/sweep.py
  VFR --baseline CFR` (the two fixtures above) printed no row that differs, before and after the
  change: the defects are in the output, not in what a tool says, so each tool that moves time
  was also run and measured on both clips (flash against beep, and the picture's length). Within
  half a 27 fps frame and not changed: `join.py` (`--transition none` and `fade`), `broll.py`,
  `silence.py`, `loop.py --times` and `--crossfade`, `pad.py`, `fit.py --method trim`, `cut.py
  --segments` across a gap, and `freeze.py` at the start or the end. Left, each with its own
  cause: `cut.py --start` on a VFR source puts its picture up to a frame after its sound (24 ms at
  `--start 0.45`, 33 ms at 0.2, plain or `--accurate`): the conform's grid is the source clock's,
  and the output-side seek then lands between two of its slots, which the encoder line's rate
  rounds again. `freeze.py --at 0` on the VFR clip writes 134 frames for 135 (the picture ends 37 ms
  before its sound; the same on 3.8.20, cause not looked into). Both fixed after 3.9.0 (#538). `loop.py --boomerang` retimes
  its frames by index and has no sound (decided, its docstring). `insert.py` takes a still. The
  atempo class reaches `speedramp.py`, `fit.py --method speed` (and `render.py`'s speed stage,
  which runs it) and `audio.py --tempo`; all three are changed.
- **Which of `frame` and `fit` sizes a sequence of several clips was not decided here** (#526;
  decided after 3.9.1 for (a), the `fit` object, in that section: the numbers below are 3.9.1's).
  It reproduces as the issue says, and the render itself is not one rule either: over two 160x120
  clips joined without a transition, frame 16:9 with `fit` 1:1 renders 120x120 and exports a 160x90 sequence; frame
  `{aspect 16:9, width 320}` with `fit {aspect 4:5, fit crop}` renders 192x240 and exports
  320x180, where one clip renders and exports 320x400; frame 1:1 with `fit {width 200}` renders
  200x200 and exports 120x120; frame `{width 320, height 180}` with `fit` 1:1 renders 180x180
  and exports 320x180. The two defensible rules: (a) the `fit` object wins, as it
  does for one clip: the sequence is the `fit` object's frame with the frame's values where it
  has none, and the render sizes the join so (join.py would size it from that frame, or fit.py
  get the frame's sides by `setdefault` as the one-clip stage does), which changes the size of
  every such multi-clip render; (b) the frame wins: the sequence stays the frame's, and the
  render would have to stop fitting the `fit` object's aspect inside the joined picture, which
  makes a `fit` object over several clips mean nothing it can be seen to do. The project does not
  decide between them: both are a reading of the same two objects. Recommended: (a), one rule for
  any number of clips, in a minor release because it changes rendered sizes, with the test the
  issue names (the rendered file's size against the exported sequence's) over one and several
  clips and the three render gaps under "The sequence is the project's frame" closed with it. No
  code changes here.

