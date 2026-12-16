# ffmpeg-skill design decisions 22 of 24

Verbatim sections moved 2026-12-16 from `kajisho5__ffmpeg-skill/docs/design-decisions.md` when that file was curated into a short index; wording, code pointers and test names are unchanged. Sections, in order: After 4.3.0 — the AAC coder is named from FFmpeg 9.1 on (#659); After 4.3.3 — a picture that is mostly bars is said, not changed (#665); After 4.3.4 — a frame to look at is the source's pixels; After 4.3.4 — no child is given the caller's stdin (#664); After 4.3.4 — a small frame is said, and an enlargement is Lanczos (owner's request); After 4.4.1 — an unmeasured substitution is null (#663); After 4.4.1 — the first line of a result is for a reader; After 4.5.1 — a class that keeps coming back gets a guard; After 4.5.2 — J-cut and L-cut in join.py; After 4.6.1 — an HDR RGB source gets the matrix its line tags (#559); After 4.6.5 — several audio tracks in one file (#420); After 4.8.0 — where caption, overlay and graphics drew (#547).

## After 4.3.0 — the AAC coder is named from FFmpeg 9.1 on (#659)

- **Every AAC track is written with `-aac_coder fast` on FFmpeg 9.1 and later.** 9.1 changed
  the encoder's default to a new coder (`nmr`). Measured on `9.1-essentials_build-www.gyan.dev`:
  mono at 192k behind 0.1 s or 2.5 s of silence never returned (a 48-byte file after the time
  limit), while 64k to 160k, 256k, the same sound as stereo, a 1.0 s delay, and `-aac_coder
  twoloop` or `fast` at 192k all ended in 0.2 s. 4.3.0 named `twoloop`, the default up to 9.0.
- **`twoloop` does not end either; `fast` does (2026-11-28).** Two retimed mono tracks (`fit.py
  --method speed` to 0.91x and `speedramp.py` 2x over the first second, both led by `adelay`)
  ran past 900 s on 9.1 with `twoloop`. Taken apart on the same build
  (`.github/scripts/ffmpeg_next_tempo_probe.py`, which the "ffmpeg next" probe now runs too): the filter chain alone
  wrote its WAV in 0.0 s, and that WAV encoded to AAC never ended with `twoloop` at 160k or 192k
  nor (for the 0.91x track) with the default coder; `fast` ended in 0.1 s on every case, mono and
  stereo, as did `twoloop` on the same sound as stereo. So the pin names `fast`. Its quality is the
  encoder's own fast search, a little below `twoloop` at the same bitrate; a caller who wants
  another coder names it, and a command that names one keeps it. It is not a bitrate or channel
  rule: the cases that end and the ones that do not were found by trying, and a rule drawn
  around them would be a guess about an encoder that is not ours.
- **It is one step on the path every command takes** (`runner.pin_aac_coder` in `run`), not an
  argument added in the 25 tools that write AAC: a new tool cannot forget it, and the plan under
  `--dry-run` shows it. Older builds get the command they always got, so no golden command
  changes there; on 9.1 a test that pins a whole argv applies `pin_aac_coder` to the expected one,
  as it applies `bt709_tag_args()` (#659: `test_waveform_without_image_is_byte_identical_to_1_15`
  failed with the pin forced on, the one such test found). A command that names a coder keeps it.
- **To be removed, not kept:** when a 9.x release returns from the probe's 192k mono case and
  the two retimed tracks with its default coder
  (`.github/scripts/ffmpeg_next_probe.py`, run from the "ffmpeg next" workflow), the pin gets an
  upper version. CI installs a pinned FFmpeg on Windows (9.1.0 since this was closed); the feed's
  newest is read by that workflow on demand before the pin moves.
- Pinned by `test_an_aac_track_names_the_coder_that_ends_from_ffmpeg_9_1`
  (tests/test_orchestration.py).
- **The rest of the 9.1 run was the tests, not the tools.** Read from the one full Windows run on
  9.1.0 (job log of run 44835283620) and reproduced here on 6.1.1 where the cause is not the
  build:
  - `sync.py --replace-audio` and `verify.py --quick` running to their limit were the coder
    above; with the pin both end on 9.1 (the probe's run after #660: 1.8 s, 1.2 s, verify exit 0).
  - The three tests that added up AAC packet durations were changed in #660 (9.1 writes a full
    last packet and states the discard; a decoder returns the samples asked for).
  - `test_multicam_switch_energy_picks_the_loudest_camera`: its two cameras shared no sound (a
    440 Hz tone each, loud and quiet swapped), so the alignment put camera 1 6.017 s late on
    6.1.1 too, lining up the loud halves, and every late window was a tie between two tones at
    0.01 that the encoder's noise decided (9.1 gave 10.25-12 s to camera 0). The cameras now hear
    one scene, 6 dB apart; the test asserts the 0 s alignment, which the old pair fails on any build.
  - `test_loudness_keeps_each_sound_where_its_picture_is`: four equal beeps measure a range of
    0.10 LU, and loudnorm runs dynamic for a range of 0 at any target (`loudnorm_mode`, the same
    rule as af_loudnorm.c). The -30 run came out dynamic on 9.1; with the target, true peak and
    threshold all far from their limits, a range read as 0 is the one input that does that, so it
    is the likely cause, not a measured one. The first two beeps are now 6 dB down (1.7 LU) and
    the test asserts a range of at least 1 LU; a failure prints each run's mode, range and ceiling.
  - Swept with the pin forced on for every version (a scratch copy, `>= (9, 1)` replaced by
    `True`, on 6.1.1, which has the `twoloop` coder): test_contract and test_audio's
    waveform/audiogram tests. One test failed, the waveform argv above, and now follows the pin.
- **What only Windows CI on 9.1 confirms:** that these two tests pass there, and that nothing else
  in the suite fails on 9.1 now that the coder is pinned. The suite has not run whole on 9.1 since
  #660; the pull request that moved the pin to 9.1.0 is that run.

## After 4.3.3 — a picture that is mostly bars is said, not changed (#665)

- **`picture_small_in_frame` is a warning, and the default stays `pad`.** A clip of one shape in a
  frame of the other (9:16 in 16:9, or the reverse) fills 32% of it. The file is what the preset's
  frame asks for, so `verified` stays true and nothing is refused: a preset is a delivery
  specification, and cropping, or choosing another preset for the caller, would be a guess about
  what they mean to deliver. What was missing is the sentence: how much of the frame the picture
  fills, and the two other outcomes (`--fit crop`; a preset of the source's shape).
- **The line is half of the frame.** Below it the bars are most of what a viewer sees. A 16:9 clip
  in a square frame fills 56% and says nothing; 4:3 in 16:9 fills 75%.
- **A blurred background says nothing.** `--pad-fill blur` and `fit --fit blur` are asked for by
  name and are the look a caller chose for exactly this case.
- **One place:** `decision.pad_filters`, where `export.py` and `fit.py` build a solid-colour pad, so
  `render.py`'s fit stage says it too. Pinned by
  `test_a_picture_that_is_mostly_bars_in_the_frame_is_said` (tests/test_delivery.py).

## After 4.3.4 — a frame to look at is the source's pixels

- **`look.py --at` treats `--width` as an upper bound.** A sheet's width is a layout choice; a
  single frame is evidence, and enlarging it invents pixels (and tripled the file: 2.1 to 2.4 MB
  for a 720x1280 frame). `--width 400` on a 1920-wide source still gives 400; `--width 4000`, or
  the default 1280 on a 720-wide source, gives the source's width. Sheets and `--compare` images
  are unchanged. Pinned by `test_a_frame_taken_to_look_at_is_not_enlarged` (tests/test_delivery.py).
## After 4.3.4 — no child is given the caller's stdin (#664)

- **Every process this skill starts has `stdin=DEVNULL`**: sibling scripts (`run_tool`,
  `verify.py`'s steps) and every ffmpeg/ffprobe child started through `child_kwargs`. None of them
  reads stdin (ffmpeg runs with `-nostdin`), and under the MCP server the caller's stdin is the
  client's JSON-RPC pipe. On Windows a Python child that inherited it did not finish exiting while
  the client held it open, so from 3.10.0 (worker-thread dispatch) no `tools/call` was answered
  until the client hung up.
- **The stdio tests read an answer before closing stdin.** The earlier ones closed it first, which
  is the one sequence the defect did not show in. Pinned by
  `test_mcp_answers_a_tool_call_while_the_client_keeps_its_pipe_open` (tests/test_contract.py).
## After 4.3.4 — a small frame is said, and an enlargement is Lanczos (owner's request)

- **`fit.py --aspect` alone still keeps the source's size.** That is the earlier decision (a 9:16
  from 1920x1080 once came out 1920x3414, enlarged 3x unasked) and it stands: a 1280x720 clip made
  9:16 is 406x720. What was missing is the next sentence. When `--aspect` alone made the frame
  smaller than the source and narrower than the usual delivery frame of its shape (1080 wide for
  portrait and square, 1920 for landscape), a note names the frame written and the `--width` that
  gives the usual one, with the factor it enlarges by. The default is not changed: it would change
  the size of every such result in 4.x.
- **A frame larger than the picture is enlarged with Lanczos** (`-sws_flags lanczos`) in `fit.py`
  and `export.py`, in place of swscale's default bicubic. Added only where the frame is larger than
  the displayed picture on either side, so every other command is the one it was. It does not
  restore detail a 406x720 crop does not have (2.7x to 1080x1920); it keeps edges from softening
  further. A learned upscaler needs a model file and is outside what this skill ships.
- **`audio.py --mute` removes the sound in one call** (same request): the picture and its
  subtitles are copied and no sound track is written. The one way before was `proxy.py --no-audio`,
  which re-encodes the picture; on the 24-request benchmark the three small models spent their 20
  turns looking for a direct option. Nothing else is done in that run, and a sound-only input or
  output is refused. Pinned by `test_the_sound_is_removed_in_one_call`.
- **`fit.py --fade-in S --fade-out S` fades picture and sound together, from and to black.** The
  names are the ones four of five models wrote when asked blind with only the tool names (they put
  them on `render.py`, which takes a project; `fit.py` is where one clip's picture and sound are
  already re-encoded over a known length). `audio.py --fade-in/--fade-out` stays the sound-only fade.
  The fade is the last filter, on the delivered frame, and the fade-out ends at the output's length.
- **`export.py --duration S` keeps the first S seconds** (three of five wrote that for "a Reel of
  the first 15 seconds"). A preset's own maximum still applies, and `--max-mb` sizes for the
  shorter length. Pinned by `test_a_fade_and_a_delivery_length_are_options`.
- **SKILL.md's "make it vertical" row asks for `--width 1080`**, so the first call writes 1080x1920.
- Pinned by `test_a_small_frame_is_said_and_an_enlarged_one_is_enlarged_with_lanczos`
  (tests/test_delivery.py).

## After 4.4.1 — an unmeasured substitution is null (#663)

- **`font_used.substituted` is `null` wherever `file` is `null`.** The field was documented as a
  boolean, and the decision is that `false` beside an unknown file was a defect from the start (a
  failed measurement reported as a measured "no"), not a shape to deprecate: a reader that keys on
  the field was told the asked font was drawn when nothing had established that. `true` and
  `false` keep their meaning for an established file. Pinned by the `--fonts-dir` tests in
  tests/test_picture.py.
## After 4.4.1 — the first line of a result is for a reader

- **`wrote` restates measured fields in one sentence, first in the document.** The document was
  written for a program: the length is in `probe.duration`, what was asked in `expected_duration`,
  the difference in `duration_error_ms`, and `verified` says the file is sound, not that it is the
  length asked. A model reads the first lines and reports from them. `wrote` adds no measurement
  and changes no other field; the miss is shown above 40 ms (more than one frame at 25 fps) and
  written in capitals because that is the part a reader skims past. `verified` is unchanged: a
  stream copy that ends on a packet is a valid file (#620, which asked whether a miss should
  fail a delivery, is decided in "After 4.8.0 — a copy is verified against what its keyframes allow"). Pinned by
  `test_the_first_line_of_a_result_says_what_was_written_and_where_it_misses`.

## After 4.5.1 — a class that keeps coming back gets a guard

- **Three fixes of one class make a guard due.** The ledger recorded seven `time` defects, each
  fixed in the tool it was reported in, and the next tool had the same defect (#470, #653, #696).
  `docs/defect-guards.json` lists every class with three or more entries and the test in
  `tests/test_guards.py` that runs every tool for it; `revert_proof.py` refuses a fix of a due
  class whose guard is pending. All five classes due on 2026-11-22 have one (#698).
- **A guard that skips what failed guards nothing.** The first claim guard passed with broll
  folding 5.1 to stereo: its fixture was cut short by its subtitle track, broll refused, and the
  refusal was skipped. Each guard now also fails when a tool it runs did not complete, and each
  was checked by putting the old defect back (broll's stereo mix, audio.py's stream order, the
  bars and crop warnings, font_used.substituted) and seeing it fail.
- **The time guard detects, the tool declares.** `emit.source_carry` cannot know a tool's time
  map, so it does not judge the chapters; it says `chapters_not_retimed` when the length changed
  and the tool declared nothing. A tool maps them (`with_mapped_chapters`) or declares why
  FFmpeg's own handling is right (`declare_time_map("input seek" | "clipped")`). A warning, not a
  failure: the file is not damaged, and the guard test is what makes a missing declaration fail.
  The threshold of 0.1 s keeps encoder padding (a few tens of milliseconds) out of it.

## After 4.5.2 — J-cut and L-cut in join.py

- **`join.py --audio-lead S` / `--audio-lag S` keep sync and shorten the join; they do not slide
  one stream against the other.** An editor's J-cut and L-cut cost the material the sound borrows:
  with lead the next clip's picture starts S into the clip and the previous sound loses its last S,
  with lag the previous picture loses its last S and the next sound starts S into the clip. Output
  length is the sum of the clips less S per boundary, at every boundary (a per-boundary list is out
  of scope), and `expected_duration` is that length. The alternative, a longer file with the
  picture of one clip over the sound of the other and nothing cut, is what one model built by hand
  in the benchmark behind #675; it changes where every later clip lands against its own sound.
- **Only `--transition none`, never `--copy`, never both flags, never S as long as a clip.** A
  transition already overlaps the two pictures, so a second overlap has no meaning; a stream copy
  cuts both streams at the same packet; the two flags are two different cuts; and S that is not
  shorter than the clip it takes from would leave that clip nothing. Each is a refusal with its own
  `error.reason` (`audio_cut_transition`, `audio_cut_copy`, `audio_cut_both_flags`,
  `audio_cut_too_long`), also under `--dry-run`. S under one frame is refused as `audio_cut_too_long`
  rather than rounded to a cut of nothing.
- **S is whole frames of the output rate, and the sound is cut at the same frame time.** The
  picture is trimmed at frame `round(S * fps)` and the sound at the sample that frame is
  (`at(frames)`, as every other boundary in the join), so `audio_lead_seconds` is the frames over the
  rate, not the number typed. The picture and the sound are concatenated by two concat filters
  (one `v=1:a=0`, one `v=0:a=1`): one filter for both would start the next clip after the longer of
  its two streams, which here differ by S. `inputs_duration` / `transition_shortening` are not
  reported, since the cut and not a transition took the time. Code: `join.main()`. Test:
  `test_join_j_cut_starts_the_next_sound_before_its_picture`,
  `test_join_l_cut_keeps_the_last_sound_past_the_picture`,
  `test_join_j_cut_and_l_cut_refusals` (tests/test_editing.py).

## After 4.6.1 — an HDR RGB source gets the matrix its line tags (#559)

- **The class: an RGB source reaches an encoder whose output tag claims a matrix the conversion did
  not use, or whose tags were dropped.** #544 fixed it on the 10-bit line that keeps an HDR / BT.2020
  RGB source's colour (`video_args`, `--codec`, `youtube-hdr`/`youtube-av1`) and left two lines
  out; both were measured on FFmpeg 6.1.1 with a 320x240 gbrp10le FFV1 source of C03028, BT.2020
  primaries, PQ, and the same picture as `yuv444p10le` made with `scale=out_color_matrix=bt2020nc`:
  - the 8-bit lines tagged bt709 (`export.py`'s fixed presets, `grid.py`) made the RGB source's YUV
    with FFmpeg's BT.601 default: `--preset youtube` read the red CC3C25 by its tag, where the source's
    own code values are C03028; and
  - the editing masters (`export.py --preset prores`, `dnxhr-*`, the alpha presets `prores4444`,
    `prores4444xq`, `vp9-alpha`, and `graphics.py` / `overlay.py` `--keep-alpha` on a YUV alpha line)
    wrote no colour tag (ffprobe: unknown/unknown/unknown) or, from the 8-bit DNxHR line, bt709 over the
    same BT.601 pixels; the YUV copy of the picture came out bt2020nc/smpte2084/bt2020 from its frames.
- **Decided (the maintainer): an RGB source on a line tagged BT.709 is converted with the BT.709
  matrix, HDR or not, so the matrix tag is true.** The sentence of #544's "Seen and not changed" that
  no longer holds is "an 8-bit BT.709 line given an HDR or BT.2020 RGB source ... converts nothing":
  the tag was a claim the pixels did not meet, and converting costs one filter in the graph.
  `bt709_matrix_filter()` returns `rgb_to_bt709_filter()` for an HDR RGB source and still nothing
  for an HDR YUV one; `test_an_rgb_source_or_a_still_is_converted_to_the_bt709_it_is_tagged_with`
  pinned None for `rgb48be` + HDR and now pins the filter. Primaries and transfer stay as they were:
  the preset's `colour_not_converted` warning ("source is HDR ... run color.py --to-sdr first")
  still says so, and a YUV HDR source on the same line still reads BT.2020 samples as BT.709 (the
  decided part, "After 3.8.23"). The red patch therefore reads C02E27 for the RGB source and C73628
  for the YUV copy: the RGB one is the source's own colour, the YUV one is the decided shift; they are
  not equal, and the fix makes the RGB source right, not equal to the YUV copy. The HDR line keeps its
  own conversion: `video_args()` and `line_matrix_filter()` take `hdr_rgb_matrix_filter()` for an HDR
  source and add nothing when it has none, never the BT.709 one, and `export.py` skips the BT.709
  conversion for the `hevc`/`av1` presets of an HDR source.
- **Decided: a master of an HDR source carries the source's primaries and transfer and the matrix it
  converted with.** `decision.hdr_tag_args()` is the tag triple `_cpu_encoder_args()` already wrote
  for `--codec prores`/`hevc`/`av1` (`hdr_line_matrix()`, the source's primaries, `source_transfer()`),
  now a function; `export.py` appends it to every editing master (`intermediate`) of an HDR source,
  with `hdr_rgb_matrix_args()` so the YUV is made with the matrix it says (bt2020nc for a BT.2020 source).
  That includes the 8-bit `dnxhr-lb/sq/hq`: a YUV source's frames already gave them these tags, so the
  RGB source now matches its YUV copy. An alpha master on a YUV line (`prores4444`, `prores4444xq`,
  `vp9-alpha`) takes the same conversion with the alpha plane kept (`hdr_rgb_matrix_filter(alpha=True)`,
  `yuva444p10le`), and the alpha helpers `source_format()` and `_source_tags()` use it for
  `graphics.py` and `overlay.py` `--keep-alpha`; `qtrle` and `hap-alpha` store RGB and are unchanged.
- **Seen and not changed.** `color.py --keep-alpha` refuses an HDR source without `--force` (the grade
  works on SDR pixels), so its grade legs were not touched; an RGB layer (a logo, a box) over an HDR
  line is still "not converted" ("After 3.6.0"); `join.py SDR.mp4 HDR_RGB.mkv` fails in both
  versions (not this class). FFmpeg 7, 8 and 9 were not run locally (see #544's note on the
  conversion's behaviour there).
- Code: `_common/color.py` (`bt709_matrix_filter`, `hdr_rgb_matrix_filter(alpha=)`,
  `hdr_rgb_matrix_args(alpha=)`), `_common/decision.py` (`hdr_tag_args`, `video_args`,
  `line_matrix_filter`), `_common/alpha.py` (`hdr_rgb_line`), `export.py`. Tests:
  `test_an_rgb_source_or_a_still_is_converted_to_the_bt709_it_is_tagged_with`,
  `test_an_hdr_line_names_the_matrix_it_tags_for_an_rgb_source` (tests/test_contract.py),
  `test_an_hdr_rgb_source_on_a_bt709_line_is_converted_with_the_bt709_matrix` and
  `test_an_editing_master_of_an_hdr_rgb_source_keeps_its_tags_and_names_its_matrix`
  (tests/test_picture.py).

## After 4.6.5 — several audio tracks in one file (#420)

- **`audio.py --track FILE` writes each source as its own audio stream and changes none of them.**
  The owner's request during the freeze (#420, named in `.github/code-budget.json`): dialogue, music
  and effects stems in one MOV, MKV or MP4 for a stems step or an NLE package. The input's own sound
  (`--audio-stream`) is track 0, then the first audio stream of each `--track` in order; no filter
  graph runs, so every track keeps its channel layout, rate and length, and nothing is mixed,
  resampled, padded or trimmed to the picture or to another track. Codecs: 24-bit PCM in `.mov` and
  `.mkv`, `audio_codec_for()`'s AAC (`--bitrate`, 192k) in `.mp4`. `--bitrate` beside PCM is refused as
  a flag that does nothing. The picture is stream-copied and subtitle and data tracks go through
  `run_keeping_subtitles()` as in the rest of audio.py; an audio input writes no picture, and a
  picture with no sound takes only the `--track` files (track 0 is then the first of them).
- **The names are the issue's and the decided ones.** "one name per meaning" fixes a language as
  `--lang`, so the option is `--track-lang`; the issue's `--track-language` is a second spelling (it
  adds no code). The name of a track is `--track-name`, as the issue asks, with caption.py's
  `--track-title` as its second spelling: the two tools' `track_title` could not share one contract
  property, since caption.py's takes a string through `AppendPath` (an MCP caller sends one) and a
  track list here is an array (`test_option_names_do_not_grow_apart`), so the property is
  `track_name`. `--track-name` and `--track-lang` are repeated in track order and matched by
  position; an empty value leaves that track as its source has it, which is the only way to name the third track
  alone. A language is an ISO 639-2 code, three lowercase letters (caption.py's `--language` also
  takes two-letter and regional tags for a subtitle track; an audio track in an MP4 or MOV stores
  nothing for `en`, so it is refused here instead of converted); two tracks may share a language
  (stems usually do).
- **Refusals, not interactions.** `track_container` (an output that is not `.mov`, `.mkv` or `.mp4`),
  `track_rebuilds_sound` (`--voice`, `--denoise`, `--gain`, `--music`, `--effects`, `--replace`, a
  fade, a channel layout, `--tempo`, `--length-samples`, `--sample-rate`, the dynamics, `--mute`, and the
  silence flags, which would be ignored: the hint is to run audio.py on each stem first and add the
  results), `track_labels` (more titles or languages than tracks, counting the input's own sound),
  `track_language`. All run under `--dry-run` too, before anything is probed except `track_labels`,
  which needs to know whether the input has sound. `--track-name` or `--track-lang` without `--track`
  is refused as a switch that is off.
- **MXF is refused, measured on FFmpeg 6.1.1.** The request named it, and its muxer does not hold what
  the other containers do: it takes 48 kHz only (a 44.1 kHz stem fails with "only 48khz is
  implemented"); it takes the picture codecs of its own (a copied H.264 fails with "h264 profile not
  supported", and a file with no picture with "there must be exactly one video stream"); a title and a
  language given to it are not written (ffprobe reads neither back); and a 3 s picture with a 2 s and a
  4 s track came out 2.0 s in every stream, which is the opposite of "kept as they are". The refusal
  names that; it is revisited when a build is shown to write MXF names and unequal lengths. A resample
  to 48 kHz was not added for it: nothing else in the mode resamples.
- **A name is the title tag in Matroska and the handler name in MOV and MP4.** FFmpeg's MOV/MP4 muxer
  writes no title atom (ffprobe 6.1.1 reads no `title` from either), and a track's name in QuickTime
  and in NLEs is its handler name, so a name is written to both tags there and read back from
  whichever the container holds, only where a name was asked (an unnamed track's `SoundHandler` is
  the muxer's default, not a name). **A language is checked against the file, not against a list.**
  MP4 and MKV keep any three-letter code; MOV keeps only the codes of QuickTime's table, which spells
  German `ger` and Chinese `chi`: of `eng`, `jpn`, `fra`, `ger`, `chi` kept, `deu`, `zho`, `fre`, `zxx`,
  `mul`, `qaa` and `und` read back as no language. The `track_tags` step compares what was asked with
  what the file holds, so a MOV that dropped a language is `verified: false` with both lists in the
  step; a table of the codes would be a claim about every FFmpeg build.
- **The result reports the file.** `tracks` is `{index, file, title, language, channels, duration}` per
  audio stream of the written file, from ffprobe's tags and channels and from the decoder's count of
  samples (`decoded_samples()`, now per stream) over the rate, in seconds; a length that could not be
  counted is `null` with a `track_duration` step, `reason: not_measured`. A dry run lists the names
  and languages asked, with channels and duration null. The stream count is the `streams` step
  (`expect_streams`). A track longer than the picture, by more than a frame of it, is kept whole and
  raises `track_longer_than_picture`: the caller may have meant it to be cut, and audio.py has no
  trim for a track (the warning is not a refusal: a stem longer than the picture is also ordinary).
- **Not done.** A BWF or multitrack WAV with a start timecode (out of scope for #420). A track file
  that starts after its own origin: FFmpeg rebases each input to 0 (measured: a stem whose start time
  is 1.0 s is written from 0), as everywhere a file's own start is not carried. A mix of several
  `--audio-stream`s of the input (one is taken; `audio_tracks_dropped` says so when the output ends with fewer audio streams than the input had).
  A demo in `docs/demos.md` (the recent options of the freeze, `--mute` and `--audio-lead`, have none).
- **The MCP listing grew by about 505 bytes**, which the two budgets of
  `test_mcp_advertisement_payload_stays_within_documented_budgets` could not take (the full profile had
  50 bytes of room, the default 250): both were raised by 500 (73,500 and 195,500), the descriptions of
  the three options kept to a line each, the detail being here and in `references/scripts.md`.
- Code: `audio.check_track_flags()`, `write_tracks()`, `read_tracks()`; `_contract.py` (the four reasons,
  `track_longer_than_picture`, the `tracks` field). Tests: `AudioTracksTests` (tests/test_audio.py):
  `test_three_tracks_keep_their_channels_lengths_names_and_languages_in_mov_and_mkv`,
  `test_an_mp4_holds_the_tracks_as_aac_and_a_track_may_stay_unnamed`,
  `test_a_track_that_a_container_did_not_keep_fails_the_tags_step`,
  `test_an_audio_input_and_a_picture_with_no_sound_take_tracks_too`,
  `test_track_refusals_name_their_reason_and_run_under_a_dry_run`,
  `test_a_track_file_is_checked_and_the_output_may_not_be_one`,
  `test_a_dry_run_lists_the_tracks_and_writes_nothing`.

## After 4.8.0 — where caption, overlay and graphics drew (#547)

- **`caption.py` (burn), `overlay.py` and `graphics.py` report `placement`, the box of what they drew,
  measured.** `{measured, x, y, width, height, frame_width, frame_height, touches_edge, samples}`.
  The run's own filter graph (every input but the main one as the run has it, the main one replaced
  by a colour source of the written size) is rendered over a black and a white frame at the instants
  the layer is on screen, with one filter thread (#543). A pixel the layer did not touch has the
  background value in both renders; the box is the rectangle of the pixels where either differs by more than 8
  levels (about 3 % opacity), so the outline, a `--box` and a layer of any colour on any colour count,
  and a layer that is black on black is still seen through the white render. The helper is
  `_common/placement.py`; `fit.py`'s `picture` shares its `bbox()`. One filter graph, two small renders
  of at most 12 frames each, whatever the length of the clip. A removed `rendered_placement` is the
  consequence: it leaves `unverified` only where `placement.measured` is true (`emit()`), so a
  `{measured: false, reason}` keeps it, as does `--mode mux` (nothing is drawn) and a dry run.
  `legibility` stays: that the box is where it should be says nothing of whether it reads.
- **The open questions of the issue.** *One box per run, the union of what the run drew*: the
  union of the cues for a caption (a per-cue list can be a thousand rows), of a template's text, bars
  and boxes for graphics; a tool draws one layer per run, so "per layer" is per run. *Time-varying
  layers*: the instants are chosen where the layer is on screen -- each sampled cue's middle
  (up to 12 cues, spread through the list, and always the one with the longest text, which is the one
  that runs off the frame); the end of an overlay's fade-in (halfway through a shorter window), or its
  first `--place` piece; four instants of a graphics template's own span (0.2, 0.5, 0.8, 0.97; the
  hook's span is `--duration`) so a bar that fills or slides is measured at its widest. A moving or
  keyed `--video` layer, and a karaoke or animated cue, are measured at those instants only; `samples`
  says how many. *`clipped`*: the field is `touches_edge`, the list of frame edges the box reaches.
  A layer cut by the frame and one that sits flush with it by design (`--margin 0`, a lower-third bar
  that starts at the left edge, the full-width progress bar) are the same pixels, and `clipped`
  would have said "cut" of a progress bar. Naming what the pixels show is the claim the code can
  keep; a caption that reaches both side edges (its margins are never 0) is the signal the issue wanted.
- **`render.py` does not pass the box on and keeps `rendered_placement` in `unverified`.** A stage's box
  is on that stage's frame, and the stages after it (`export`'s presets, a later `fit`) can scale or
  reframe it, so the box would describe a frame that is not delivered; a cache hit would have to replay
  it too. A caller that needs the box of a rendered project runs the stage tool on the delivered file.
- **Not done.** Text or a layer cut by the frame is not told apart from one placed on its edge (above);
  a layer on an `--alpha-codec` canvas is measured over opaque black and white frames, which the
  result's alpha step does not cover; a variable-frame-rate source's conform filter (`fps`) is taken out of the
  measuring graph, whose main picture is a few frames at chosen instants (it would fill the gaps between
  them with copies).
- Code: `placement.measure_placement()`, `bbox()`, `sample_cues()`; `overlay.main()`, `graphics.main()`,
  `caption.main()` call it after the write; `emit()` drops `rendered_placement`; `_contract.EMITTED_KEYS`.
  Tests: `PlacementTests` (tests/test_picture.py): `test_an_image_overlay_reports_the_rectangle_it_wrote`,
  `test_a_timed_text_overlay_is_measured_while_it_is_on_screen`, `test_a_caption_reports_the_union_of_its_cues`,
  `test_a_caption_that_runs_off_the_frame_touches_its_edges`, `test_a_graphics_text_layer_reports_where_it_drew`,
  `test_where_nothing_was_measured_the_property_stays_unverified`.

