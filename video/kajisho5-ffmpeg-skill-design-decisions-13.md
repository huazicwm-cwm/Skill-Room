# ffmpeg-skill design decisions 13 of 24

Verbatim sections moved 2026-12-16 from `kajisho5__ffmpeg-skill/docs/design-decisions.md` when that file was curated into a short index; wording, code pointers and test names are unchanged. Sections, in order: After 3.6.0 — a fold-down, a tone map and an overlay keep the source's levels and depth; After 3.6.0 — MCP annotations and argument values (audit A9, A10); After 3.6.3 — a tagged version npm never got is finished by dispatch, on its tag (#448); After 3.7.0 — a platform's upload limits are guidance (#485); After 3.8.0 — a length that is not stated, and sound trimmed to the sample (#491, #493); After 3.8.1 — a length or a silence between two milliseconds (the siblings of #493); After 3.8.3 — the millisecond in fit.py, broll.py and sync.py, and where it changes nothing (follow-ups of #470); After 3.8.5 — a flag value the tool cannot honour is refused (audit group: out of range, contradictory, ignored); After 3.8.6 — the contract says what a dry run decodes, and a pending input has no length (#466).

## After 3.6.0 — a fold-down, a tone map and an overlay keep the source's levels and depth

- **`audio.py --downmix` is quieter than its input, by design.** It folds 5.1/7.1 with the
  ITU-R BS.775 weights (centre and every surround at 0.707, LFE dropped) and pan's `<` scales
  each side so its gains sum to 1 over the channels the input has: a front channel alone comes out
  7.7 dB lower on 5.1, 9.9 dB on 7.1, and in-phase channels at full level cannot clip. Through
  3.6.0 pan's `=` summed 2.7× per side (3.2× on 7.1) with the LFE at 0.5, so a loud 5.1 clipped
  (flat factor 20+) while the run said verified. A limiter instead of the scale would change the
  programme's dynamics, and the loudness is `loudness.py`'s job. `--stereo`/`--mono` on more than
  two channels already went through swresample, which normalises the same way (measured on 6.1:
  s16, f32 and AAC sources fold in-phase -6 dBFS channels to -6 dBFS). Code:
  `audio.DOWNMIX_PAN`. Tests: `DownmixLevelTests`.
- **`--to-sdr` linearises at 100 nits per unit and gives `tonemap` the source peak; `--peak` is a
  PQ setting.** FFmpeg's `tonemap` reads linear 1.0 as 100 nits (SDR white) and takes `peak` in
  those units, so the zscale before it uses `npl=100` and the filter gets `peak=--peak/100`: a PQ
  pixel at `--peak` nits and HLG at 100 % land on Y 235. Through 3.6.0 the zscale used
  `npl=--peak`, so a 1000-nit pixel arrived as 1.0 (100 nits to the filter): nothing reached white
  (PQ 1000 nits and HLG 100 % at Y 151, HLG reference white at 91), and raising `--peak` to a
  brighter master's darkened everything. zimg decodes HLG for a 1000-nit display, so an HLG
  picture always peaks at 1000 nits there and `--peak` is not applied to it. `look.py` shows an HDR
  source through the same chain at `--to-sdr`'s defaults (hable, 1000 nits), and a BT.2020 SDR one
  through the gamut conversion only, so the sheet shows what the conversion would give; with
  `--compare`, each picture by its own tags (a BT.709 SDR one gets none). Code:
  `_common/color.py` (`hdr_to_sdr_chain`), `look.display_conversion`. Test:
  `test_to_sdr_takes_the_source_peak_to_sdr_white`,
  `test_look_shows_an_hdr_sheet_at_the_to_sdr_levels`,
  `test_look_compare_converts_each_input_by_its_own_tags`.
- **An overlay onto a picture deeper than 8 bits, on a line that keeps more than 8 bits, runs at
  10 bits.** overlay's default format is 8-bit `yuv420`, `format=auto` picks an 8-bit one as soon
  as a layer is 8-bit, and `drawbox` is 8-bit only on 6.1: through 3.6.0 a cutaway, a redaction,
  a graphics layer or box, an emoji and a PiP took a 10-bit HDR or ProRes picture to 8 bits before
  the 10-bit encoder, and `overlay --image`'s RGBA logo took it through 8-bit RGB (Y 402 / Cb 602
  / Cr 422 came out 400 / 603 / 423, through RGB 399 / 608 / 418). `overlay_format()` names
  `yuv420p10` (`yuv422p10`/`yuv444p10` for those sources) for such a picture, an 8-bit layer is
  widened to meet it (bit depth only, no matrix), and graphics.py draws its boxes as layers there.
  Not changed: an 8-bit main, an SDR H.264 line (its output is 8-bit; a 10-bit SDR source is
  reduced at the encoder as before), the alpha line (its tool picks the format), and the colour of
  an RGB layer on an HDR line, which is still FFmpeg's own conversion ("Not converted ... an HDR
  line" above). `overlay --video --opacity` scales the layer's alpha with `lut` in YUV: the RGB-only
  `colorchannelmixer` it used made FFmpeg composite the whole main picture in RGB, which came back
  BT.601 under the BT.709 tag (#333's defect, on the video path; C03028 read 188/42/35 at opacity 1
  and 199/55/32 at 0.999). Code: `_common/decision.py` (`overlay_format`), `broll`, `redact`,
  `graphics`, `overlay`, `caption`'s emoji. Tests: `test_an_overlay_onto_a_10_bit_main_keeps_its_low_bits`,
  `test_a_pip_with_opacity_leaves_the_main_picture_alone`.

## After 3.6.0 — MCP annotations and argument values (audit A9, A10)

- **Over MCP, `probe`, `check` and `cropdetect` refuse `plan`; the property stays listed.** They
  are annotated `readOnlyHint`, and a client may run a read-only tool without asking; `--plan FILE`
  was the one file they could still write, and with `--overwrite` it replaced any existing file.
  The CLI keeps both flags (every tool gets `--plan`, above). The MCP schema keeps both names,
  because the 3.x promise removes no `inputSchema` property (`mcp_tools.json` pins it), and says in
  their descriptions that `plan` is refused and `overwrite` has no effect
  (`_contract.MCP_READ_ONLY_REFUSED`). The server runs these three with
  `FFMPEG_SKILL_READ_ONLY=1`, which refuses `--plan` after argparse (`read_only_plan_refused`),
  so a raw `argv` cannot write one under any spelling either. Every other tool is
  `destructiveHint: true`: its `overwrite` replaces an existing file, which MCP does not count as
  additive. Code: `_contract.mcp_annotations()`, `_common.apply_common()`. Tests:
  `test_mcp_annotations_match_what_the_schema_lets_a_call_write`,
  `test_mcp_read_only_tools_write_no_plan_in_any_spelling`.
- **A value that starts with `-` is passed as `--flag=value`; others keep `--flag value`.**
  argparse reads a separate token that starts with `-` as an option, so `{"text": "-50%"}` was
  refused and an overlay in a project could not start with a minus. Only those values change
  form, so a call without one records the same argv as before (a plan's `argv`, a `--cache` key);
  a render stage with a negative number (`loudness.lufs`, `audio.gain`) gets a new cache key once.
  Positionals that start with `-` follow `--`, after every option. The joined form needs a long
  flag, so `output` and `loudness.lufs` use `--output` / `--lufs` there. A raw `argv` is passed
  as given: its caller chose the tokens. Code: `_common.option_args()`, `mcp/server.build_argv()`,
  render.py's stage commands. Tests: `test_mcp_value_starting_with_a_dash_is_a_value_for_every_tool`,
  `test_dash_leading_text_over_mcp_and_in_a_render_project`.

## After 3.6.3 — a tagged version npm never got is finished by dispatch, on its tag (#448)

- **`release.yml`'s `recover` job refuses a run whose commit is not the tag's.** It is dispatched
  with `--ref vX.Y.Z` and checks out `refs/tags/vX.Y.Z`; dispatched on `main` it publishes only
  while `main`'s tip is still the tagged commit. npm's provenance attestation names the run's
  commit (`GITHUB_SHA`) as the package's source, so a package built from the tag in a run on
  another commit would carry an attestation for a commit it was not built from. The cost is that
  a tag cut before the job existed (every tag up to v3.6.3) has no dispatch trigger at its own
  commit and cannot be recovered by CI. The job lives in `release.yml`, not a workflow file of its
  own, so it shares the `release` concurrency group and the workflow filename an npm trusted
  publisher would name; the publish authenticates as the `release` job's does (npm trusted
  publishing, with `--provenance`).
- **A recovered version below one npm has is published as `backport`; the plugin branch takes it
  only when the branch's tip is older, and the MCP Registry only when it goes out as `latest`.**
  `latest` is what `npx ffmpeg-skill` installs, so it never moves back; the plugin branch only
  moves forward and hosts read its tip; the registry's newest entry is the one clients read. A second dispatch stops at "npm already has
  it", so a plugin branch or registry step that failed during a recovery is finished by hand, as
  the job's last steps say. Code: `.github/scripts/recover_release.py`. Test:
  `test_release_recovery_publishes_only_a_tagged_version_npm_lacks`.

## After 3.7.0 — a platform's upload limits are guidance (#485)

- **`check.py --platform` WARNs, never FAILs, on a length or file size over the platform table's
  limit, and marks those rows `basis: guidance`.** How long and how large an upload may be changes
  often, differs by account, and is owned by whoever uploads (publish-skill reads each platform's
  current documentation); `scripts/_platforms.py`'s numbers are the table's as of
  `UPLOAD_LIMITS_AS_OF` and are known to differ from the platforms' (X 140 s / 512 MiB against
  1200 s / 8 GB, Reels 90 s against 900 s). A FAIL made `check.py` exit 1 on a file its platform
  takes. The row stays, with the measured value and the table's limit, and its `reason` says the
  limit is the table's as of that date and that the uploader checks the current one; it is not
  counted in `failed`. A length or size that could not be measured against a table limit is WARN
  `could not measure` (3.6.7 made the length a FAIL): still never a PASS. The encoding rows (codec,
  aspect, resolution, fps, pixel format, colour, loudness, true peak) are what this tool writes and
  measures, and stay requirements. `basis` is a second field rather than a third `kind`: `kind` says
  what a fix costs (`duration` stays `judgement`, cutting loses content), `basis` says whose limit
  it is, and one row is both. Code: `check.main()` (`guidance`), `_platforms.upload_limit_note()`.
  Test: `test_check_a_platforms_length_and_size_limits_are_guidance`.
- **A limit the caller states is the caller's requirement and still FAILs.** `--max-duration` and
  `--max-mb`, on any platform including `custom`, are `basis: requirement`: the caller asked for
  that number, as with `--levels`. Without a named platform the `duration` row is WARN as every
  judgement row is (1.8.0); that rule is unchanged. Same test.
- **`export.py` still trims to the table's maximum, and its `duration` step still fails when the
  written file is over it.** The trim is the preset's documented behaviour with `--allow-long` as
  the way out, and the step verifies that trim, not the platform's rule; changing what a preset
  cuts is a larger decision than the label on a check row. The `notes` line now says the limit is
  the table's as of its date. The numbers themselves are not edited here (#464 A116, Reels 90 s):
  the uploader's table is the current one, and a second copy kept current here would drift again.

## After 3.8.0 — a length that is not stated, and sound trimmed to the sample (#491, #493)

- **A tool that computes with the input's length refuses an input that states none.** A Matroska
  written to a pipe has no duration in its container or its streams, and `probe()` reports
  `duration: null`. `meta.get("duration") or 0.0` read that as a clip 0 s long: `reverse.py`,
  `grid.py` and `broll.py` ended in a traceback, `fit.py` refused a "speed factor 0.00x",
  `freeze.py` and `speedramp.py` quoted a clip of `0..0.000`, `join.py` joined the clip as 0.04 s
  with `verified: true`, and `fit.py --method trim`, `scenes.py` and `metadata.py --auto-chapters`
  completed on a length of 0. `input_length()` is where these tools read the length now: `null`
  is refused as `kind: input`, the message says the length could not be read and the hint names
  the remux (`export.py --preset copy`), which writes a container that states it. The tool does
  not measure the length itself: that is a full read of the file per tool, and the remux does it
  once for every later step. A dry run's pending input (the probe stub), a stated 0 and a still
  picture (an image demuxer states no length) pass as before; `fit.py --dry-run` does not refuse
  either, because `render.py` plans a clip's speed stage on the source in place of a cut that
  does not exist yet (A97). A tool that only uses the length when a flag needs it refuses only then: `fit.py`
  without `--duration`, `graphics.py` with `--end`, `look.py --at`, `metadata.py` without
  chapters, `export.py` without `--max-mb` and `reverse.py --no-audio` run on the file as it is;
  `cut.py` treats an unknown total as no upper bound, and `loudness.py` and `check.py` report the
  length as not measured (2.20, A113). Code: `emit.input_length()`, `decision.av_clip_length()`.
  Test: `test_an_unread_length_is_refused_by_every_tool_that_computes_with_it`.
- **grid.py, broll.py and multicam.py end their sound to the sample, with audio.py's conform.**
  They ended it with `atrim=duration={:.3f}` / `atrim=0:{:.3f}` and the output's `-t {:.3f}`, as
  `audio.py` did before #478: a length of 59244 samples at 48 kHz was written as 59232.
  `decision.conform_to_length(length, rate)` is the one filter now (`aformat` pinning the rate,
  `apad=whole_len=N,atrim=end_sample=N`, then `atrim=end=length + half a sample` so sound that
  starts late still ends with the picture), and `audio.py` emits the same string it did. The
  sound is padded with silence as well as trimmed, so in `grid.py` every `--audio-from` track
  goes through it (the longer clip's sound was cut by `-t` alone), and a `broll.py` mix or a
  `multicam.py` track that ends early is as long as the picture. The output's `-t` sits half a
  sample past the last one (`conform_output_t`): at `{:.3f}` it would cut the sound back, and a
  frame is far longer than the difference. A dry run's pending input has no rate or length to
  count in and keeps the old filter. The count is of the track's samples: an MP4 edit list is in
  1/1000 s, so the stream's *stated* duration stays a whole millisecond, and the test reads the
  packets with the edit list ignored. Code: `decision.conform_filter()`,
  `decision.conform_to_length()`, `decision.conform_output_t()`. Test:
  `test_grid_broll_and_multicam_end_their_sound_to_the_sample`.

## After 3.8.1 — a length or a silence between two milliseconds (the siblings of #493)

- **A tool whose output ends on `-t` writes the millisecond unless it names another sample
  count.** `overlay.py --image/--video`, `waveform.py`, `loop.py --duration` and `sync.py
  --replace-audio` have no filter that ends the sound: the output's `-t` does, and it was
  `{:.3f}`. 59244 samples at 48 kHz (1.23425 s) were written as 59232. `length_output_t(length,
  rate)` keeps the millisecond text when it cuts nothing off the track at that rate and writes
  the length to the microsecond when it does; FFmpeg takes `-t` in microseconds and rounds it to
  the nearest sample. Where the sound runs on past the length (`sync.py`'s endless `apad`,
  `loop.py`'s next repeat) a millisecond that rounds up is too long as well (59280 for a
  reference of 59261), so there the microsecond is written whenever the two counts differ
  (`runs_on=True`); in `overlay.py` and `waveform.py` a `-t` past the end of the sound cuts
  nothing and stays. The rate is the kept track's (`--audio-stream`), in `sync.py` the second
  file's. No sound, or a dry run's pending input, has no rate: the millisecond stays.
- **That `-t` has no half sample of slack.** `conform_output_t()` adds one beside
  `conform_to_length()`, whose tools end their picture in the graph. Here the same `-t` ends the
  picture, and with the slack a layer's frame that starts exactly at the main input's end (31
  NTSC frames under a longer layer on the same grid) came through on a 1/60000 and a 1/90000
  time base: 32 frames for 31 (FFmpeg 6.1.1; on 1/30000 the slack rounds away). At the
  microsecond the frame stays out. What does change: a frame that starts in the last half
  millisecond before the stated end, which a `-t` rounded down left out and one rounded up always
  let in, is written. `overlay.py --video` over a main input whose sound outlasts its last frame
  by 8 microseconds writes the layer's next frame, as it already did when the sound outlasted it
  by a millisecond.
- **A silence that is not a whole millisecond is counted in samples.** `pad.py --start/--end`
  and `freeze.py --hold` (at the clip's end and at its first frame) wrote `adelay=<ms>` and
  `apad=pad_dur={:.3f}`: 0.23425 s of silence was 11232 samples for 11244. `silence_filter(rate,
  lead, tail)` writes `aformat=sample_rates=R,adelay=NS:all=1,apad=pad_len=N` when an amount is
  between two milliseconds (the `aformat` pins the rate the count is in, as in
  `conform_filter()`; a part of 0 is left out), and the old text when both are whole
  milliseconds, so those commands are the ones they were. One exception, a defect of its own: the
  millisecond was `int(seconds * 1000)`, which cuts 1.001 to 1000 (741 of the whole-millisecond
  values up to 100 s), and is `round()` now. `freeze.py --at T` in the middle of a clip already
  pads by the held frames' length to the microsecond and is unchanged. After 3.8.11 the silence
  *ahead* of a clip (`pad.py --start`, `freeze.py --at 0`) is the length of the frames `tpad` puts
  ahead of its picture, not the amount asked ("After 3.8.11").
- **The picture's `tpad` keeps its millisecond.** `tpad=start_duration/stop_duration={:.3f}`
  becomes a whole number of frames, so the text only matters when the amount is within half a
  millisecond of a half-frame boundary (`--end 0.0504` at 29.97 fps: 1 frame from "0.050", 2
  from the amount), where both counts are half a frame from what was asked. Not changed.
  Code: `decision.length_output_t()`, `decision.silence_filter()`. Test:
  `test_a_length_or_a_silence_between_two_milliseconds_is_written_to_the_sample`.

## After 3.8.3 — the millisecond in fit.py, broll.py and sync.py, and where it changes nothing (follow-ups of #470)

- **`fit.py --method trim` ends its sound on the output's `-t`, written to the sample.** It was
  `-t {:.3f}`: `--duration 1.23425` on a 48 kHz source that runs on wrote 59232 samples for 59244,
  `--duration 1.2346` wrote 59280 for 59261, and `--duration 1.2343` at 44.1 kHz 54419 for 54433.
  It is `length_output_t(target, rate, runs_on=True)` now, the rate the kept track's
  (`--audio-stream`). `--method speed` takes the same text only when the change is too small to
  retime (a factor within 1e-4 of 1, where no `atempo` is added and the source's sound runs on:
  3 s to `--duration 2.9999` wrote 144000 for 143995). Not covered: a retimed track keeps
  `-t {:.3f}`. Its sound ended 13 to 62 ms before the target in every case measured (58368
  samples for a target of 59244, 3 s to 1.23425 s; FFmpeg 6.1.1), so the millisecond cuts nothing
  there; that shortfall is `atempo`'s and is not addressed here, and `render.py` hands a speed
  stage's length to `fit.py` as `{:.3f}` on that path. A whole millisecond, a source without
  sound and a dry run's pending input write the command they did. After 3.8.11 a retimed track is
  conformed to the target's samples ("After 3.8.11").
- **The same `-t` bounds fit.py's picture.** With sound, a trim to 37 frames of a 30000/1001
  source (`--duration 1.2345666`) wrote 38 under `-t 1.235` and writes 37 under `-t 1.234567`.
  Without sound there is no rate, the millisecond stays, and that trim still writes 38 frames:
  seen, measured and not changed here (counted in frames after 3.8.11).
- **`broll.py` delays a cutaway's sound by `--at` to the sample.** It was
  `adelay={int(at * 1000)}|...`: `--at 1.001` started the sound at sample 48000 for 48048
  (`int(1.001 * 1000)` is 1000), `--at 1.2346` at 59232 for 59261 and `--at 1.23425` at 59232
  for 59244.
  An `--at` between two milliseconds is `silence_filter(MIX_RATE, lead=at)` now (`adelay=NS:all=1`
  at the mix's 48 kHz); a whole millisecond keeps `adelay=MS|MS`, rounded. The mix's rate is fixed
  and `--at` is the caller's, so a plan for a pending A-roll writes the delay the run will.
  Not covered: the cutaway's picture keeps its millisecond text (`trim=start={:.3f}:
  duration={:.3f}`, `setpts=PTS-STARTPTS+{:.3f}/TB`, the overlay's
  `enable='between(t,{:.3f},{:.3f})'`). At 30000/1001 with `--at 1.2345666 --from 1.2345666
  --duration 1.0343666` (frames 37, 37 and 31) the cutaway is on output frames 38-67 showing its
  frames 39-68, for 37-67 showing 37-67: a frame time whose millisecond rounds up is past the
  frame. That is a choice of frames, cured by bounds half a frame early as in `av_trim()`, and
  it changes the whole-millisecond commands too; it is left for its own change. The
  `--audio b` gate (`volume=0:enable='between(t,...)'`) is not limited by its text either way:
  FFmpeg evaluates it once per audio frame, and a window of samples 48000-95999 was muted over
  48128-96255. Both are changed after 3.8.11, and the sound's delay with them ("After 3.8.11").
- **`sync.py --replace-audio` delays the second file by the offset it measured, to the sample.**
  At the default `--fine-ms 1` and without `--fix-drift` the offset is a whole millisecond (8
  samples of the 8 kHz the measurement is made at) and the command is the one it was.
  `--fix-drift` adds the measured drift's share to the offset, which is then kept to a tenth of a
  millisecond (0.234 s can become 0.2339 s): that offset is written in samples as well, where it
  was `adelay=234`. With `--fine-ms 0.25` an offset of
  0.2343 s was written as `adelay=234` (the sound started at sample 11232, 11246 now, 11244 in
  the fixture), and one of 0.2345 s as 234 as well (`int(round(234.5))`; 11232, 11256 now, 11261
  in the fixture). Not covered: `--trim-second` still delays by the millisecond, because its
  `-af` reaches every audio track the second file has and the `aformat` that pins the rate of
  the count would resample a track at another rate; and `multicam.py`'s `adelay`, whose offsets
  are whole milliseconds (its step is fixed at 1 ms) except under `--fix-drift`, which was not
  measured and is not changed. After 3.8.11 `--trim-second` delays to the sample: the reason given
  here does not hold, its command writes one audio track ("After 3.8.11").
- **Where the millisecond changes nothing (measured, left as it was).** `join.py`'s
  `anullsrc -t {:.3f}` for a part without sound is padded and trimmed to that part's sample
  count like every other part (`apad=whole_len=N,atrim=end_sample=N`), and silence padded with
  silence is the same silence: two 37-frame parts at 30000/1001 came out as 94494 samples for 59
  frames (a 0.5 s fade, join.py's default until #681) under `-t 1.235`, and a 31-frame part ahead of a 37-frame one
  as 84885 samples for 53 frames under `-t 1.034`. `insert.py` and `background.py` have no
  sound, and their `-t` is applied in the 1/fps time base of the picture they generate, where
  FFmpeg rounds it to the nearest frame:
  at 30 fps 1.01 s is 30 frames and 1.02 s is 31, two frames (0.066667 s, written "0.067") are
  2, and 37 frames at 29.97 ("1.235") are 37. The text only decides within half a millisecond of
  a half-frame boundary (1.0166 s at 30 fps: 31 frames from "1.017", 30.498 asked), the case the
  3.8.1 section leaves to `tpad`. `grid.py`'s `trim=duration={:.3f}` and
  `tpad=stop_duration={:.3f}` sit behind its `fps` filter in the same time base (37 frames for
  1.234567 s at 29.97 and at 30 fps, 31 for 1.034367 s). `export.py`'s `-t` is a platform maximum
  from the table, whole seconds. `broll.py`'s own `-t {:.3f}` with `--audio a` ends a
  stream-copied track, whose packets are kept whole (59244 of 59244 samples of PCM).
  All of it on FFmpeg 6.1.1, the only one measured. Test:
  `test_a_length_or_a_silence_between_two_milliseconds_is_written_to_the_sample`.

## After 3.8.5 — a flag value the tool cannot honour is refused (audit group: out of range, contradictory, ignored)

- **`--timeout` is 0 (no limit) or a number of seconds a run can wait for; anything else is
  refused.** A negative `--timeout` used to be read as 0, which silently removed the limit, and a
  value whose wait did not fit `poll()`'s C int of milliseconds (2147483 s; `1e8` and `1e300`
  both did not) raised OverflowError once the child was running. The flag is a request, so it is
  refused (`kind: input`); `FFMPEG_SKILL_TIMEOUT` is ambient, so a negative or too-long value
  there keeps being read as 0 with the `timeout_env_invalid` warning. The bound is `MAX_TIMEOUT`,
  500000 s (about 5.8 days), so that the outer ceiling of 4x plus 60 s a sibling run or an MCP
  dispatch gets stays inside that wait; a job longer than that passes 0. Measured on Linux with
  Python 3.11 only. `child_limit()` gives no ceiling for a
  per-call value outside it (the MCP `timeout` key): the child refuses that `--timeout` itself.
  Code: `_common.runner.MAX_TIMEOUT`, `apply_common()`, `_read_env_timeout()`, `child_limit()`.
  Test: `test_a_timeout_no_run_can_wait_for_is_never_an_overflow`.
- **A numeric flag's range is checked in the tool that owns the flag, with `die()` in prose.**
  There is no shared range table: the bound is the filter's or the layout's, and the message
  names it (`-I/--lufs must be -70..-5 LUFS (loudnorm's range), got 5`). Values that still mean
  something are kept: `fit.py --aspect 0:9` is "no aspect" (decided under 2.1.0, above),
  `graphics.py --from 0` counts down from 0, `silence.py --min-silence 0` and `caption.py --gap 0`
  run. Not range-checked here, and left as found: `silence.py --threshold` and `scenes.py
  --threshold/--ratio/--min-scene` with any sign, `overlay.py --margin` below 0, `sync.py
  --step-ms/--fine-ms` of 0 or less, `metadata.py --scene-threshold` outside 0..100.
  Test: `test_a_number_outside_its_range_is_refused_before_ffmpeg_runs`.
- **A parameter of a switch that is off is refused by comparing it with its default.** This is
  the rule `audio.py --duck-*` already had, extended to `--music-*`, `--effects-volume`,
  `--denoise-strength`, `scenes.py --max-scene` and `waveform.py --color/--waveform-mode`. A
  caller who passes the default value explicitly is not refused; argparse cannot tell the two
  apart without a sentinel default, and the value asked for is then the value used.
- **`audio.py --voice` and `--denoise` combine.** The synopsis listed them as alternatives and
  the code let `--voice` win. `light` gets the denoise after its highpass; `medium` and `strong`
  run their own stage at `--denoise-strength`. `--voice medium --denoise` at the default strength
  writes the chain `--voice medium` writes. Code: `audio.voice_chain()`. Test:
  `test_voice_with_denoise_denoises_at_the_strength_asked`.
- **`overlay.py --video --fade` is refused, not implemented.** The image layer's fade is
  `fade=alpha=1` on an RGBA still; the video layer is composited in YUV with its own conversion
  rules (#333, #496), and a fade there is a feature with its own colour tests, not a fix. The same
  holds for a `render.py` overlay entry with `video` and `fade`.
- **A template pack refuses the flags of one render and forwards `--audit-log`.** `--stop-after`,
  `--cache`, `--from`, `--work`, `--keep` and `--export-timeline` name one render's stages, work
  folder or timeline; a pack is several full renders, and sharing them was never built.
- **In a multi-track `--mode mux`, `--offset` is every track's and `--min-duration` is the first
  track's.** An offset corrects the sync of the file, so it shifts each added `--srt`;
  `--min-duration` lengthens the first track's cues only, so the others keep their own lengths and
  the result says so in a note. (As written for 3.8.6 this said wrapping and `--max-lines` were
  computed for the first track at the burn-in size; after 3.8.7 no muxed track is wrapped or split,
  see the next section.) Test: `test_offset_shifts_every_track_of_a_multi_track_mux`.
- **`cropdetect.py --limit 1` is written as the top pixel code of the source's bit depth**, since
  FFmpeg reads a limit of 1 or more as a code. Test: `test_cropdetect_limit_1_is_the_top_of_its_range`.
- **A `batch.py` recipe's unknown key is refused**, as `render.py` refuses a project's
  (`check_keys()`): a recipe has no comment key. Test:
  `test_a_project_or_recipe_value_no_stage_reads_as_written_is_refused`.

## After 3.8.6 — the contract says what a dry run decodes, and a pending input has no length (#466)

- **`probe` is `analysis_only` under `--dry-run`.** It was `none`, with the note that ffprobe
  still runs, because it writes nothing either way; but `none` is the promise that no ffmpeg runs,
  and `--analyze` decodes the first 20 s of each video input with ffmpeg to sample picture levels,
  under `--dry-run` too (audit A193). The levels are measured, not skipped: a dry run of a
  read-only tool that measures is the measurement, as for `check`. Without `--analyze` only
  ffprobe runs, and the fake-ffmpeg test still checks that. Code: `_contract.DRY_RUN_ANALYSIS`.
  Tests: `test_every_tool_that_decodes_under_dry_run_is_in_dry_run_analysis` (a `probe
  --analyze` case, and no exemption for `probe`), `test_dry_run_never_runs_ffmpeg_and_writes_nothing`.
- **`graphics.py --dry-run` on an input an earlier step writes plans to a stated placeholder
  end.** With no `--end`, a graphic ends at the clip's end, and a pending input's probe stub says
  0 s, so the plan refused "--end must be after --start" where `overlay.py` (whose default end is
  open, `gte(t,start)`) plans the same input (audit A202). Its templates animate towards the end
  (fades, the lower third's slide-out, the progress bar, the countdown's steps), so the plan needs
  a number: `--start` plus `PENDING_PLACEHOLDER_SECONDS` (10 s), with a `notes` line saying the
  length is unknown and a real run ends the graphic at the clip's end. An `--end` the caller gives
  is used as given. Not changed here: the same 0 s stub still makes `silence`, `crop`, `freeze`,
  `loop`, `redact`, `speedramp` and `multicam` refuse a dry run on a pending input (swept on
  FFmpeg 6.1.1 and left for a fix of their own). Code: `graphics.main()`. Test:
  `test_graphics_dry_run_plans_on_an_input_an_earlier_step_writes`.

