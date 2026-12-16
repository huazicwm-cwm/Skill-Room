# ffmpeg-skill design decisions 05 of 24

Verbatim sections moved 2026-12-16 from `kajisho5__ffmpeg-skill/docs/design-decisions.md` when that file was curated into a short index; wording, code pointers and test names are unchanged. Sections, in order: 2.6.0 — the GPU; 2.7.0 — a second speech engine.

## 2.6.0 — the GPU

- **`--hw` is opt-in, and a delivery preset needs it explicitly.** Measured first on an M4 Max
  (FFmpeg 9.0, three 1080p SDR clips) and re-measured with `tests/bench_vt.py` on an M3 (FFmpeg
  9.0.2, SSIM against x264/x265 `medium` at CRF 18/23/28, iPhone footage included): VideoToolbox
  is 2–7× faster but needs 1.1–2.9× the bytes for the same SSIM on SDR and 1.9–3.5× on HDR. A draft or an
  intermediate is the place for speed; a file that is uploaded is the place for bytes. So
  `FFMPEG_SKILL_HW=1` changes every re-encoding tool's default but not `export.py`'s delivery
  presets, and `render.py --hw` is the one switch that puts a whole project, export included, on
  the GPU. It is never switched on by anything else (not `--fast`, not a detected GPU), with one
  exception: a build that has no libx264/libx265 to choose instead (next entry). An
  `export.py` run under the variable says in `hw` (`requested: false`, `source: env`, a note) that
  the preset stayed on the CPU and that `--hw` moves it. Code: `_common.runner.apply_common`,
  `add_hw_orchestrator_args`. Tests: `HwResolutionTests`, `test_export_preset_needs_an_explicit_hw`
  (a dry run with VideoToolbox stood in, so it runs on every CI runner),
  `test_the_env_default_reaches_the_other_re_encoding_tools`.
- **A build without libx264 or libx265 encodes on VideoToolbox without `--hw`, delivery presets
  included (#314).** The reasons above are about a choice: speed against bytes. An LGPL ffmpeg (a
  desktop app ships one) has `h264_videotoolbox`/`hevc_videotoolbox` and neither x264 nor x265, so
  the CPU line is not a slower option, it fails ("Unknown encoder 'libx264'"), and "a file that is
  uploaded is the place for bytes" and "never switched on by anything else" have nothing to protect.
  So when the encoder list (`ffmpeg -encoders`) was read and lacks the CPU encoder the line would
  name (libx264 for H.264, libx265 for HEVC, each on its own), the matching VideoToolbox encoder is
  in it, and this machine passes `hw_platform_reason()` (Apple Silicon, the check `--hw` uses), every
  re-encoding tool and every fixed `export.py` preset (`reels`, `youtube`, `h265`, ...) takes the
  VideoToolbox line, built exactly as under `--hw`. The result says `hw: {requested: false, source:
  "auto", used, ...}` with a note naming the encoder that was missing and the one that ran, and the
  usual `notes` line that the quality is not CRF-equivalent (without the `--no-hw` advice: it has no
  CPU encoder to go back to). What does not change: a build that has the CPU encoder takes exactly
  the line it did (the platform is asked before the encoder list, so Linux and Windows read no list
  for this, and the Mac reads it once per process); `FFMPEG_SKILL_HW=1` still does not move the
  presets (the request to make it cover them was declined: with libx264 in the build the preset
  stays where the first entry puts it, and without it the build decides, so the variable has nothing
  left to add); an explicit `--no-hw` (or `render.py`/`batch.py --no-hw`) is the caller's choice of
  the CPU and is not overridden, ffmpeg then refuses it as before; `FFMPEG_SKILL_HW=0` is no flag
  and does not stop it; AV1 and ProRes are out of scope (their own missing-encoder refusals stand).
  An unreadable encoder list (empty) proves nothing is missing, so here it moves no encode onto
  VideoToolbox. (Through 2.10.11 this sentence said it "changes nothing", which held only for this
  function: the same empty set made `--codec av1`/`prores` refuse with "this build has neither" and
  `--hw`'s note say "this ffmpeg build has no h264_videotoolbox". The read failure is now kept and
  named -- see "nothing happens silently", the encoder list.) No CPU line is
  recorded for it, so a job VideoToolbox refuses is a plain `kind: ffmpeg` failure naming
  `h264_videotoolbox`, not a retry that could not run. `doctor` agrees: a missing
  `encoder:libx264`/`libx265` whose VideoToolbox encoder is in the build, on a machine that passes the
  same check, is listed under the additive `covered_by` and in neither `available` nor `missing`, so
  `ok` and each tool's `usable` stand for what will run; the contract's `required`/`optional`
  capability lists are unchanged. Code: `_common.decision._vt_in_place_of`, `_maybe_hw`,
  `hw_preset_video`; `_contract._covered_by_videotoolbox`. Tests: `NoCpuEncoderTests`,
  `test_a_build_without_libx264_is_usable_where_videotoolbox_takes_its_place`,
  `test_libx264_stays_required_without_videotoolbox_or_off_apple_silicon`.
- **CRF maps to VideoToolbox `-q:v` on the safe side, with a separate HDR curve.**
  `vt_quality` takes, at each CRF, the highest `-q:v` whose SSIM matched the CPU encode across
  `tests/bench_vt.py`'s clips (synthetic CG, fractal and grain, iPhone 17 Pro SDR and HLG at 30
  and 60 fps), so a GPU encode never measures below the CPU one; the other clips pay in bytes.
  HDR has its own curve (63 − 1.6 per CRF step against SDR H.264's 75 − 2.2 and HEVC's 78 − 2.0).
  Its CPU line is x265 Main10 at CRF+2, and the Main10 VideoToolbox line needs ~11–15 less
  `-q:v` for that SSIM. On the first fit's SDR curve, HLG phone footage came out at 6–8× x265's
  bytes at a higher SSIM (0.998 against 0.989). The split is on `bt2020_or_hdr`, a probe fact,
  and only the HEVC line takes it: an export preset's H.264 line on an HDR source replaces x264
  at the same CRF. The HDR clips' matches spread by 6.6 at CRF 18 and ~10 at 23/28, 60 fps
  lowest. One curve set by the 30 fps clip covers them, and the 60 fps clips pay 2.6–3.5× x265's
  bytes; a content class or a bitrate ceiling was not worth that. Three rows match within 0.3
  `-q:v`, inside VideoToolbox's run-to-run noise, so "never below" means within noise. SSIM is the
  metric the first fit used: x264/x265 psy tuning lowers their SSIM at equal visual quality, so a
  matched `-q:v` leans low. Frames are paired by index (`settb=1/1000,setpts=N`), because
  `setpts=N/FRAME_RATE/TB` rounds in a 1/1000 or 1/600 time base and pairs two frames in three
  with a neighbour. Tests: `test_quality_mapping_is_monotonic_and_bounded`,
  `test_the_curves_keep_the_measured_values`, `test_an_hdr_source_gets_the_hdr_quality_curve`,
  `test_an_h264_line_on_an_hdr_source_keeps_the_h264_curve`.
- **`--quality` on the GPU is an approximation of the CRF encode, said so, and `verified` does not
  change meaning.** `-q:v` is not a CRF: VideoToolbox has no rate-distortion model that x264/x265's
  CRF promises a quality from, and the curves above are a fit at three CRFs on a handful of clips,
  pinned to the measured values, not derived. A content type the bench did not hold can land above
  or below the CPU encode's quality, and the bytes differ by 1.1–3.5×. So every VideoToolbox
  encode adds a top-level `notes` line naming the encoder and its `-q:v`, saying it is not
  CRF-equivalent and that `--no-hw` gives the CRF encode. `verified` stays what it is for every
  tool, the output's measured properties (written, probed, the tool's own measured steps: loudness,
  duration, a platform check); none of them reads the encoder line or assumes x264/CRF, so a GPU
  file verifies exactly as the same file from the CPU would. Tests:
  `test_a_gpu_encode_notes_that_its_quality_is_not_crf_equivalent`,
  `test_verified_is_the_measured_output_whatever_the_encoder`,
  `test_the_curves_keep_the_measured_values`.
- **VideoToolbox BT.709 tags go through a bitstream filter.** The ≥7.1 reason `bt709_tag_args`
  uses encoder VUI parameters holds for VideoToolbox too, and it has no `-x264-params`; the
  `-colorspace` output options put a real matrix conversion on an untagged source (24 dB PSNR,
  tag-neutral). `h264_metadata`/`hevc_metadata` write the VUI after encoding (49.9 dB). Test:
  `test_hw_encode_reports_itself_and_keeps_an_untagged_source_unconverted`.
- **A job VideoToolbox refuses is re-encoded on the CPU, and the result says so; no other failure
  is retried.** VideoToolbox has hard limits (H.264 stops at 4096 wide) that listing the encoder
  cannot reveal. `run()` swaps the recorded VideoToolbox arguments back to the CPU line they
  replaced and retries once; `hw.used: false`, `hw.fallback: true` and `hw.notes` (with the line
  ffmpeg printed) report it, and `encoder` names what really ran. It retries only when stderr shows
  VideoToolbox's own failure, read from the FFmpeg 5.1–8.0 and master sources: "Error while opening
  encoder" on a line naming a `*_videotoolbox` encoder (6.0+ log contexts `[vost#N:M/<encoder>]`,
  8.0+ `[enc:<encoder>]`; 5.1's line names no encoder, so there it counts beside an error the
  encoder logged in its own `[<encoder> @ …]` context), or the encoder's compression-session
  failures in that context ("create compression session", "prepare encoder", "encode frame",
  "encoding frame", matched without case because master drops the "Error: " prefix). A bad filter
  graph, a missing font (7.0+ then prints "Could not open encoder before EOF", which names the
  encoder but means it never got a frame) or a full disk is the same failure on the CPU: retrying
  ran the job twice and reported the GPU as its cause. Those fail once, and the failure document
  names the encoder of the command that ran, says it was not retried, and carries `encoder`/`hw`;
  when the CPU retry fails too, the message and stderr are the CPU command's, and the note says
  the retry failed too instead of claiming a re-encode. `hw.fallback` is true only when the CPU
  retry succeeded (it means "re-encoded on the CPU"); a retry that times out keeps the neutral
  "retrying on the CPU encoder" line. The note is one line per refusal, the latest outcome
  (`_set_refusal_note`), so a job of many encodes names it once. Code:
  `_common.runner.videotoolbox_failure`, `run`, `_fail`. Tests: `VideoToolboxFailureTests`,
  `test_a_videotoolbox_open_failure_is_re_encoded_on_the_cpu_and_reported`,
  `test_a_failure_that_is_not_videotoolbox_s_is_not_retried_and_names_the_command_that_ran`,
  `test_when_the_cpu_retry_fails_too_the_error_is_the_cpu_command_s`,
  `test_a_failed_cpu_retry_does_not_claim_a_re_encode_and_a_repeat_refusal_is_noted_once`,
  `test_a_cpu_retry_that_times_out_leaves_no_claim_that_it_re_encoded` (fake ffmpeg, every CI runner);
  `test_a_job_videotoolbox_refuses_falls_back_to_the_cpu_and_says_so` (real hardware, confirmed on an
  Apple M3 with FFmpeg 9.0.2: 54 tests OK, 0 skipped).
  The CPU retry gets the odd-dimension retry a CPU-only run gets
  (`test_an_odd_sized_job_videotoolbox_refused_gets_the_even_scale_on_the_cpu`), and on 5.1 the
  encoder's non-fatal property lines do not count as its refusal beside another stream's open
  failure (`NOT_VT`, the 5.1 audio-encoder case).
- **The encoder list is `ffmpeg -encoders`; `ffprobe -encoders` only under `--dry-run`.** The
  AV1/ProRes refusals and the VideoToolbox check must describe the binary that encodes, and on a
  mixed install (a Homebrew ffprobe next to a static ffmpeg) ffprobe's list is another build's. A
  dry run promises never to run ffmpeg, so it reads ffprobe's, as `ffmpeg_version()` always does;
  the real run re-decides against ffmpeg's. Code: `_common.runner.ffmpeg_encoders`. Tests:
  `EncoderListTests`, `test_hw_dry_run_runs_no_ffmpeg`.
- **HDR10 side data survives VideoToolbox** (mastering display, content light level), measured
  on FFmpeg 9.0 — no note is raised for it. Test: `test_hw_hdr10_side_data_survives`.
- **HDR10 static metadata is passed to libx265 and SVT-AV1 explicitly, and measured on every
  output** (#401). FFmpeg before 7.0 does not hand the decoded frames' mastering-display and
  content-light side data to either encoder, so a 6.1 re-encode wrote PQ video without them.
  `probe()` reads them (stream, else the first frame) into `video.hdr10_static`, the HEVC/AV1 HDR
  lines restate them as `master-display`/`max-cll` and `mastering-display`/`content-light`, and
  `emit()` warns `hdr10_metadata_dropped` when a PQ output still lacks what a PQ source had
  (prores_ks and libaom have no such option). Code: `_common.decision.hdr10_x265_params`,
  `_common.emit._report_dropped_hdr10_metadata`. Tests: `Hdr10StaticMetadataTests`.
- **An `export.py` preset on the GPU writes the preset's format, and its CPU fallback is the
  preset's own line.** A fixed h264/h265 preset is 8-bit with BT.709 tags whatever the source (on
  an HDR source it says so in a note, as without `--hw`), so its VideoToolbox line is built as for
  an SDR source, on the SDR curve, rather than as the Main10 HDR line the re-encoding tools use;
  otherwise `--hw` changed the delivered format and a GPU→CPU fallback changed it back. The CPU
  line recorded for that fallback carries the BT.709 tags only where `export.py` adds them (not
  `prores`, a master that keeps the source's). Code: `_common.decision.hw_preset_video`. Tests:
  `test_an_h265_preset_on_an_hdr_source_stays_the_preset_s_8_bit_bt709_format`,
  `test_the_prores_preset_s_cpu_fallback_keeps_the_source_s_tags`.
- **`--hw` and `--no-hw` are two booleans, not one dest.** The contract's `input_schema` keeps one
  property per argparse dest, and the MCP transport turns `true` into the property's flag, so a
  store_true/store_false pair on one dest published only `--no-hw`, under the name `hw`. Each flag
  has its own dest (`hw`, `no_hw`, mutually exclusive), `hw_flag()` reads the pair back, and the
  generator refuses any parser whose actions share a dest. Tests:
  `test_every_flag_of_every_parser_is_published_once_under_its_own_name`.
- **Under `--dry-run`, `hw.used` is null; `encoder` is the planned encoder.** `used` says what ran,
  and a dry run ran nothing (the same rule as `waveform.py`'s `silent`). `encoder` keeps naming the
  encoder of the planned command, as `commands` lists planned commands, and the
  `FFMPEG_SKILL_HW` note still says what the GPU will cost. Test:
  `test_a_dry_run_reports_the_planned_encoder_and_no_used`.
- **A tool that runs other tools passes the GPU choice on and reports its stages.** `render.py`
  and `batch.py` export `--hw`/`--no-hw` to their stages; `waveform.py` passes its explicit flag to
  the caption/title stage, which writes its deliverable, and folds that stage's commands and `hw`
  into its own result. `render.py` (stages and an executed plan) and `batch.py` (items, into its
  top-level `hw`, `used` null) carry what their children reported, a failed stage's `encoder` and
  `hw` included. `batch.py`'s item cache, like `render.py --cache`, keys on the GPU setting (the
  suffix is empty when every step is on the CPU, so older caches still hit), and an entry whose
  output a later run rewrote is dropped. Tests: `test_batch_never_serves_a_cached_item_across_the_gpu_setting`,
  `test_batch_s_top_level_hw_carries_its_items`, `test_a_hw_plan_executed_by_render_reports_hw`,
  `test_render_s_failed_stage_keeps_its_encoder_and_the_earlier_stages_fallback`,
  `test_waveform_passes_its_gpu_choice_to_the_stage_that_writes_the_file`,
  `test_waveform_s_no_hw_overrides_the_variable_for_its_stage_too`.
- **Apple Silicon is the hardware, not the interpreter.** An x86_64 Python under Rosetta reports
  `platform.machine()` as `x86_64` on an M-series Mac; `sysctl -n hw.optional.arm64` still reads 1
  there. Whether `-q:v` works is the ffmpeg binary's build, and an x86_64 ffmpeg that refuses it is
  re-encoded on the CPU by the fallback above, with ffmpeg's line in the note. Code:
  `_common.runner.apple_silicon`; `doctor`'s `hw.platform_ok` uses the same check. Test:
  `test_hw_runs_on_apple_silicon_hardware_under_a_rosetta_python`.

## 2.7.0 — a second speech engine

- **`auto` picks Parakeet only for English.** The default Parakeet model (tdt-0.6b-v2) is
  English-only and transcribes other speech as English-shaped nonsense. A named `--language`
  decides; without one whisper.cpp's detector (the smallest multilingual ggml model, a second
  or less) decides. When neither can name the language, a Whisper engine that can run goes first
  (Parakeet only if every Whisper engine fails): a fast English transcript is not worth a
  confidently wrong one. When no Whisper engine is installed, or every one failed, the
  English-only model is not run at all (4.0.0): the call is refused before anything is transcribed
  or written (`reason: english_only`, or `engine_failed` when a Whisper engine ran and failed), and
  the refusal names the flag that names the language. Until 3.x it ran on English assumed and a
  top-level `notes` line said so; a note is read after Japanese has been burned in as English
  words, and a caller that reads `verified` never read it. The price: English speech on a machine
  with only Parakeet needs `--language en`. "Goes first" means a Whisper engine that detects the language: whisper.cpp
  is passed `-l auto` when nothing named the language (its own default is `-l en`, which decoded
  every unnamed language as English, in 2.5.1 too), else the named or detected one, and an
  English-only Whisper model (`base.en`, `ggml-*.en.bin`, quantised too: `ggml-base.en-q5_1.bin`) does
  not count as one for routing. Known gap: with whisper.cpp as the only engine and such a model, undetected
  speech is decoded as English.
  A named `--engine parakeet-*` runs as asked: naming the engine is naming what it does. A
  multilingual (v3) Parakeet model named with `--model` or `PARAKEET_MODEL` assumes nothing and
  runs under `auto`; an English-only one named with `--model` is not run on speech nobody named.
  Tests: `test_no_language_and_only_an_english_only_parakeet_is_refused_before_it_runs`,
  `test_an_english_only_parakeet_is_not_the_last_resort_when_every_whisper_engine_fails`. Measured on 8 min of LibriSpeech
  (contributor's figures, Apple Silicon): parakeet-mlx v2 2.8% WER at ~120× real time, whisper
  large-v3-turbo 2.4% at ~39×. Tests: `ParakeetRoutingTests`, `ParakeetEngineTests`,
  `UndetectedLanguageTests`, `WhisperLanguageTests`, `AutoRoutingFallbackTests`.
- **A Whisper engine that failed is a failure, not silence.** Undetected speech goes to Whisper
  first, so a Whisper failure has to read as one for Parakeet to be tried after it. A
  faster-whisper whose model would not load (an offline first run) raised inside its worker
  thread, the exception was swallowed and the run was refused as "found no speech"; it now logs
  "found but failed" and the next engine is tried, as a failed whisper.cpp always was. An engine
  that ran and returned no segment is still `no_speech` (`AsrNoSpeechTests`). For word timings,
  undetected speech gives every Whisper engine its turn before Parakeet, as captions do; with no
  Parakeet waiting, the first Whisper engine that ran and failed is still the one silence.py's
  "no word-level timings" refusal names, as in 2.5.1. Tests: `WhisperFailureTests`,
  `AutoRoutingFallbackTests`.
- **"No engine found" means none was found.** Its install lines are for a machine with no engine;
  2.5.1 also gave it when an installed whisper.cpp failed, and auto would have given it after
  passing over an installed Parakeet engine for French. When engines were found and none
  transcribed, the refusal names each and why (`kind: input`, `reason` `engine_failed` or
  `english_only`, `engines[].detail` with the engine's own error line). A named `--engine` is `kind: missing_tool`
  only when it is not installed; an installed one that failed is `kind: input`, `engine_failed`.
  The line comes from stderr, or for parakeet-mlx from its stdout, where it prints its errors.
  Test: `EngineRefusalTests`.
- **The transcribe call returns what it used; nothing is left in module state.**
  `transcribe_result()` / `transcribe_words_result()` return a `Transcription` (cues, words,
  engine, the `transcription` facts, notes), so two transcriptions in one process never read each
  other's engine or words. `transcribe()` and `transcribe_words()` keep their old return shapes
  for existing callers. Test: `TranscriptionStateTests`.
- **The skill's code downloads nothing; an engine may fetch its model once.** parakeet-mlx's
  default `mlx-community/parakeet-tdt-0.6b-v2` comes from Hugging Face on first use, as
  faster-whisper's does, and openai-whisper's from OpenAI. The audio never leaves the machine and
  inference is local, so "no cloud" stays true. `execution.network: false` is about the skill's
  own code: parakeet-mlx and openai-whisper fetch in their own child processes, but faster-whisper
  is a library the skill runs in its own process, so its first-run fetch is made from that process
  (`HF_HUB_OFFLINE=1` keeps it on the cached copy afterwards). Loading it with `local_files_only`
  by default would break the first run 2.5.1 users rely on. The install hint, docs/contract.md and
  references/scripts.md say so, and the contract's `execution.model_downloads` names
  each engine's source and process, so `network: false` cannot be read as "a first
  `--transcribe` is network-free". Tests: `InstallHintTests`,
  `test_the_network_claim_matches_where_each_engine_runs`.
- **whisper.cpp transcribes with `-mc 0`, by default.** Whisper conditions each window on the text
  before it, and once a hallucinated line is in that context it can repeat it for the rest of the
  file: in the contributor's benchmark (#318, six English sets of ~10 min, whisper.cpp 1.9.5)
  large-v3-turbo repeated one sentence ~300 times on two sets, and on common_voice lost about the
  last 7 minutes of speech. `-mc 0` (`--max-context 0`, previous-text tokens kept: none) removed both
  loops and lowered every model's word-weighted WER: base 19.87 -> 18.33, small 17.07 -> 15.42,
  large-v3-turbo 69.12 -> 12.52. It is a decoding change, not a free one: gigaspeech is worse for all
  three models (13.16 -> 14.11 for large-v3-turbo) and some single cells are (small on
  common_voice 16.44 -> 19.28, large-v3-turbo on ami 25.72 -> 27.55). It is the default rather than
  an opt-in because a loop that silently loses minutes of speech is a defect, which the 2.x promise
  ("behaviour may change to fix a defect, with a CHANGELOG line") allows, and because the net is
  better for every model measured; an opt-in would leave the loss with everyone who does not know to ask.
  It is given to the two whisper.cpp commands that write a transcript (the SRT of `caption.py
  --transcribe` and the `--output-json-full` word timings of `silence.py --filler --transcribe`) and
  not to language detection (`-dl`: it reads the first 30 s and writes no transcript), nor to any other
  engine: faster-whisper, openai-whisper and Parakeet are not whisper.cpp and were not measured. No
  repetition detector was added: the flag removes the cause, a detector would be a second decoder to
  maintain. Every whisper.cpp binary name the skill runs (`whisper-cli`, `whisper-cpp`, `main`) is
  documented to take `-mc` (the flag is years old); a build that rejected it would write no file, so
  the run reads as "whisper.cpp found but failed" with the build's last output line and the next
  engine is tried (`engine_failed` when whisper.cpp was named). Reverse this if a measurement on other material shows `-mc 0` costing more than the
  loops it prevents. Test: `WhisperContextTests`.
- **`FFMPEG_SKILL_ASR_MODEL` names a model for the engine that can load it; `--model` goes where it
  is told.** The variable is this machine's default `--model` for `caption.py --transcribe` and
  `silence.py --filler --transcribe` (#328). An explicit `--model` is one call's choice and goes to
  whichever engine runs, as it did in 2.8.6. The variable applies to every call, including the
  ones auto sends to Whisper for another language, so a Parakeet model there (an
  `mlx-community/parakeet-*` repo or a `.gguf`) is offered to the Parakeet engines only and the
  Whisper engines keep `base`; passed through as `--model` is, it would make every non-English
  transcription on that machine fail on a model no Whisper engine loads. A Whisper name reaches the
  Parakeet engines too, which pass over it for their own model, so it changes neither routing nor
  Parakeet's model. The variable is not refused for a Parakeet name (`PARAKEET_MODEL` /
  `PARAKEET_CPP_MODEL` remain the Parakeet engines' own setting, and `--model` beats them, so the
  variable does too). `doctor` reports it no more than `FFMPEG_SKILL_ASR_ENGINE`: it prints no
  environment values, and the result's `transcription.model` names the model that ran. Tests:
  `ModelDefaultTests`, `test_the_machine_model_reaches_caption_and_silence`.

