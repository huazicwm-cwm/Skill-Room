# ffmpeg-skill design decisions 20 of 24

Verbatim sections moved 2026-12-16 from `kajisho5__ffmpeg-skill/docs/design-decisions.md` when that file was curated into a short index; wording, code pointers and test names are unchanged. Sections, in order: After 3.9.2 — audio-only output extensions, and a still given to export or join (#517, #531); After 3.9.3 — the timeline of several clips takes its size from fit (#526); After 3.10.0 — a refused stream costs only itself, and an output is what its name says (#539).

## After 3.9.2 — audio-only output extensions, and a still given to export or join (#517, #531)

- **`.aif`, `.aiff` and `.caf` outputs are written as that container, in 16-bit PCM; a `.wma`
  output is written only as a stream copy of WMA sound, and refused, `kind: input`, where the run
  would encode into it** (#517, item 1). The audio extensions the skill reads
  (`AUDIO_MEDIA_EXT`) were wider than the ones it had a codec for (`AUDIO_CODECS`), and an
  extension with no codec was taken for a video container: `cut.py` (from a video, and
  `--accurate` from any source), `audio.py`, `silence.py` and `loudness.py`, from a video or an
  audio source, given `-o x.aiff` (or `.aif`, `.caf`) mapped the picture or encoded AAC and
  failed in the muxer (`kind: ffmpeg`, "Nothing was written"), after a dry run had completed with that plan; an audio
  `join.py` refused it as "cannot fill a video container"; `render.py`'s audio-only delivery (the
  podcast template) refused it as a copied `.mp4`. A stream copy of PCM (`cut.py` of a `.wav`,
  `metadata.py`) already wrote it. `-o x.wma` completed, verified, in every tool of the sweep that
  writes media but `waveform.py` and an audio `join.py` (both refused it), with the tools' H.264
  and AAC (or the copied stream) in an ASF file. The three are now in
  `AUDIO_CODECS`, so `is_audio_output()`, `audio_codec_for()` and every tool that reads them agree,
  a dry run included: `-c:a pcm_s16be`, the AIFF and CAF muxers' own default and the same 16-bit
  PCM as `.wav` (big-endian, plain AIFF's byte order), lossless, so `--bitrate` / `--audio-bitrate` is
  refused for them as for `.wav` and `.flac` (`LOSSLESS_AUDIO_EXT`). A stream copy keeps the
  source's PCM (a `.wav`'s `pcm_s16le` is copied as it is: ffprobe reads `pcm_s16le` in the
  `aiff` or `caf` file); a
  copy of a source that is not PCM is re-encoded, as for `.wav` (`cut.cut_one()`). `render.py`'s
  audio list is `AUDIO_CODECS` now, not a copy of it. `.wma` is what is left of the read set
  (`decision.UNWRITTEN_AUDIO_EXT`, the read set less the written one). The skill has no WMA
  encoder line, and the ASF muxer writes anything under the name, so a run that would encode into
  `.wma` is refused with reason `output_extension_unsupported` by
  `runner.refuse_unwritten_output()`, whose hint names the extensions `AUDIO_CODECS` writes; `run()`
  calls it for every ffmpeg command it records or runs, beside the missing-extension rule
  (`output_extension_missing`, A159), so before the command that would write the file runs, a dry
  run included, and it is the same refusal whether the name came from `-o` or from a `.wma` input's
  default (`talk_loudnorm.wma`). What it lets through is the result that was right before: a
  command that encodes nothing (every audio codec option `copy`, no filter) from inputs whose sound
  is WMA as ffprobe names it (`runner.WMA_CODECS`: wmav1, wmav2, wmapro, wmalossless, wmavoice) and
  that hold no picture or drop it (`-vn`), the parts of a copy join (`-f concat`) read from its
  list (in a dry run, parts not yet written named `.wma` count, as each part's own command was
  checked). So `cut.py` without `--accurate` (`--segments` included) and `metadata.py` still write
  the source's WMA into ASF, a review of the first version of this change having found that
  refusing every `.wma` broke them. Only wmav1 and wmav2 were run (FFmpeg 6.1.1 encodes those two;
  wmapro, wmalossless and wmavoice have decoders only, so no fixture was made and those three are
  allowed by name, not by a run). `cut.py`'s copy is judged by its written length and re-encoded
  when it lands `--tolerance` or more off (or wrote no stream, or failed): into `.wma` that
  re-encode is refused with the same reason, the copy this run wrote is removed so no file is left
  under the name (a copy that failed wrote none: `run()` replaces an existing path only on success, so the
  file `--overwrite` named is the caller's earlier one and is left), and a note says `--tolerance -1` keeps the copy as it lands; a dry run cannot
  know the length and says so in its notes (`cut.cut_one()`). `loudness.py` and `silence.py` always
  encode, so they call the refusal before their measuring pass, beside their other output guards;
  `join.py` (an audio join encodes) and `render.py` call it before their own extension rules, which
  would name `.wma` a video container or a copied `.mp4`. `render.py` refuses where it would write the
  file: a run that reaches the delivery (not a `--stop-after` preview) of more than a single uncut clip,
  and at the delivery when any stage after `clips` made the file; a single uncut WMA clip no stage
  touches is the source itself and is copied as it was, as before #517. `waveform.py` keeps its own refusal of every audio-only extension
  (it writes a picture). Checked on FFmpeg 6.1.1 only, by probing the written file: format `aiff`
  or `caf`, one audio stream, `pcm_s16be` (`pcm_s16le` for the copy), its length within one sample
  of the same tool's `.wav`; for `.wma`, format `asf`, the source's WMA codec and the same packet
  count as ffmpeg's own copy of the window. Not changed: a tool that writes a picture given an audio-only
  extension, `.wav` included, still fails in the muxer (`kind: ffmpeg`), as before (the sweep:
  every picture tool of `tests/sweep.py`, and `join.py` of video clips); that is a class of its
  own. Code: `decision.AUDIO_CODECS`, `decision.UNWRITTEN_AUDIO_EXT`,
  `runner.refuse_unwritten_output()`, `runner._copies_wma_only()`, `cut.cut_one()`,
  `join.join_audio()`, `render.AUDIO_EXT`, `loudness.main()`, `silence.main()`. Tests:
  `test_aif_aiff_and_caf_outputs_are_written_as_that_container`,
  `test_a_wma_output_is_refused_before_ffmpeg_runs`,
  `test_a_failed_wma_copy_leaves_the_file_it_was_to_replace`,
  `test_a_render_refuses_wma_only_where_it_would_write_one`,
  `test_a_stream_copy_of_wma_sound_into_wma_is_kept`.
- **A still given to `export.py` or `join.py` is refused, `kind: input`, naming the still and
  `insert.py`** (#531, the two items "After 3.8.23" left for a decision). Option (a) of that entry:
  a delivery of one frame and a join of one frame are never meant, `insert.py STILL --duration T`
  makes the clip, and holding a still for a time nobody stated is the decision this skill leaves to
  its caller. Before, on FFmpeg 6.1.1: the `export.py` presets tried (`youtube`, `reels`, `h265`,
  `prores` and `--preset copy`) wrote one frame (0.04 s, 0.033 s for `reels`) with
  `verified: true`, `--preset gif` failed in its muxer (`kind: ffmpeg`), and the alpha presets
  refused an opaque still for its lack of alpha (`prores4444` wrote an RGBA PNG as one frame,
  verified);
  `join.py --transition none` joined one frame, verified; a transition was refused as "0.04s, too
  short for a 0.48s transition" in a real run and planned in a dry run; `--copy` was refused as a
  stream-layout mismatch; a still beside audio-only inputs was refused as a picture among sounds.
  None of these was a still working on purpose (no entry or test kept one), so every preset and
  every `--transition`, `--copy` included, now meets the same refusal through
  `_common.emit.refuse_still()`, a dry run included, wherever the still stands in the join; a
  dry run's pending input is not a still. Siblings through these two: a `render.py` project whose
  clip is a still with an `export` stage wrote one frame, verified, and is refused by the export
  stage; two clips, one a still, were refused by the join's transition rule and planned in a dry
  run, and are refused by the join now, a dry run included. The rest of the class recorded "After
  3.8.23" (`fit.py STILL --aspect`, `stabilize.py`, `reverse.py`, `scenes.py`, `graphics.py`
  without `--end`, `look.py`'s contact sheet) is not changed here. Code: `export.main()`,
  `join.main()`. Test: `test_a_still_given_to_export_or_join_is_refused` (and a clip `insert.py`
  made of the still is exported and joined).
## After 3.9.3 — the timeline of several clips takes its size from fit (#526)

- **The `fit` object wins over the frame for any number of clips, in the render and in
  `--export-timeline`** (#526, option (a) of "After 3.8.21"). The render's fit stage gives fit.py
  the `fit` object's aspect, mode, width and height and the frame's only where the object has
  none (`setdefault`), as it always did for one clip; the export writes the sequence from the
  same merge (`frame.update()` with the object's aspect, fit, width, height and fps) whatever the
  number of clips. Before, a multi-clip render gave fit.py the frame's sides in one case only
  (an aspect and one side, and no size or other aspect in the object) and otherwise fitted the
  object inside the joined picture, while the export sized the sequence from the frame alone.
  Over two 160x120 clips joined without a transition, on FFmpeg 6.1.1 (rendered with
  `--stop-after fit`, exported as FCPXML):

  | frame | fit | 3.9.1 render / sequence | now, both (= one clip, before and now) |
  |---|---|---|---|
  | 16:9 | 1:1 | 120x120 / 160x90 | 120x120 |
  | 16:9, width 320 | 4:5, crop | 192x240 / 320x180 | 320x400 |
  | 1:1 | width 200 | 200x200 / 120x120 | 200x200 |
  | 320x180 | 1:1 | 180x180 / 320x180 | 320x180 |
  | 16:9 at 25 fps | fps 24 | 24 fps / 25 fps | 24 fps |
  | width 100 | none | 100x74 / 100x76 | 100x76 |

  Why (a): one rule for one clip and for several, the rule #506 already gave a one-clip project,
  and a `fit` object over several clips keeps doing something that can be seen. Option (b), the
  frame wins, would have kept every multi-clip render's size only by making the `fit` object's
  aspect and sides mean nothing there. What the merge implies is the one-clip rule's, now for
  several clips too: a frame with both sides keeps them under a `fit` object that gives only an
  aspect (fit.py's `frame_size()` uses two given sides as they are), so frame 320x180 with `fit`
  1:1 is 320x180 with the picture fitted to it, not a square; and a `fit` object with one side
  takes the frame's other side (`fit {width 36}` under a 72x128 crop frame is 36x128, the
  picture cut to that). The rate is the object's too: the render's fit.py already took
  `fit.fps`, and the multi-clip sequence stated the frame's. No `notes` line says the object
  won: the one-clip render has never written one, and both are the documented rule.
  The frame's rate is not handed to fit.py for several clips (join.py already conformed them to
  it), and a multi-clip project with no fit stage of its own (no `fit` object, `frame.aspect` or
  `frame.fit`) still gets none: join.py delivers the frame's sides and rate.
- **A frame of one side gives join.py both sides, the other one by fit.py's rule.** join.py
  takes a lone `--width` to the first clip's aspect and rounds both sides down to even, fit.py
  and the sequence round them up (`frame_size()`): `{width 100}` over 4:3 clips rendered 100x74
  against a 100x76 sequence, `{height 75}` over a 128x72 first clip 132x74 against 136x76, and
  `{width 101}` over it 100x56 against 102x58. render.py now computes the other side with `frame_size()` from the first clip's
  displayed size (`display_size()`, as join.py and the export read it) and passes both. A side
  that is not a whole number goes to join.py as written, which refuses it as before. With this
  and the entry above, the gaps (1) and (3) of "The sequence is the project's frame" are closed;
  (2), join.py's padding before a crop, remained until #552. An effective crop
  now fits each source inside the delivery canvas with join.py's crop mode, using
  the same size as the exported sequence.
- **Two combinations the first version left apart (review of #553).** A frame of one side whose
  side the `fit` object gives too: the join is sized from the object's value (the object giving no
  other side), since fit.py derives the other side from the joined canvas and the export from the
  clip (`{width 100}` with `fit {width 200}` rendered 200x152 against 200x150). A key the `fit` object
  gives as `null` is dropped before the frame's values are merged in, as the export already read it
  (frame 320x180 with `fit {aspect 1:1, width null}` rendered 180x180 against 320x180, for one clip
  too). Both are rows of `test_a_sequence_of_several_clips_takes_the_fit_objects_frame`.
  A third: with `frame.fps` and a different `fit.fps` the clips were joined at the frame's rate and
  conformed again by fit.py, each clip rounded twice, where the sequence rounds each once at the
  delivered rate (two 0.7 s clips, frame 25 fps, fit 24 fps: 35 frames against 34; two 8-frame clips: 13
  against 12). join.py now gets the `fit` object's rate where it gives one, the frame's otherwise
  (`test_several_clips_are_joined_at_the_rate_the_fit_object_delivers`). Measured on FFmpeg 6.1.1.
  Filed as #552: (2) above.
- **Which projects render differently.** Only projects of two or more clips (an audiogram
  project joins nothing and is not one). (i) With a fit stage (a `fit` object, `frame.aspect` or
  `frame.fit`) and a frame width or height, fit.py now gets the frame's sides, except where it
  already did (an aspect and one side in the frame, no size or other aspect in the object). The
  delivered size changes where the object's aspect or sides were fitted inside the join (the
  table above); where the join already had the size fit.py now asks for (a `fit` object of only
  `duration` under a frame of both sides), the size is the same and the fit stage's command
  line, and so its `--cache` key, differ. (ii) With a frame of exactly one whole-number side,
  join.py gets both sides: the size changes where that side is odd or the first clip's aspect
  makes the other one odd, and the join's command line changes in every such project. Their exports change where a
  `fit` object exists (its aspect, mode, sides or rate now size the sequence), and a
  `fit.aspect` or `fit.fit` fit.py refuses is now refused by the export, as for one clip. A
  multi-clip frame of both sides and `frame.fit` with no aspect and no `fit` object failed in
  fit.py ("nothing to do") and now renders at the frame's size. One-clip projects are unchanged:
  `test_a_sequence_of_several_clips_takes_the_fit_objects_frame` pins their sizes and rates at
  3.9.1's (that test, run against 3.9.1's render.py, fails only its two-clip rows).
  Swept: every place that sizes a render or a sequence from `frame` or `fit` -- render.py's join
  and fit stages, `export_timeline()` for `.fcpxml`, `.edl` and `.otio` (one `timeline.build()`
  for all three; FCPXML states the size, EDL and OTIO only in the reframe note), and `batch.py`
  with a project recipe (it runs render.py, so it renders what render.py does: 120x120 for the
  first row above, before and after). `tests/sweep.py` over a 4:3 clip against a 16:9 one
  printed no differing row (the single-file tools do not read a project). `multicam.py
  --write-project` writes no frame or fit, and a delivery template is one clip. Measured on
  FFmpeg 6.1.1 only. Code: `render.main()` (the join and fit stages), `render.export_timeline()`.
  Tests: `test_a_sequence_of_several_clips_takes_the_fit_objects_frame`,
  `test_a_multi_clip_render_delivers_the_sequence_size`,
  `test_a_one_clip_sequence_takes_the_fit_objects_frame`.

## After 3.10.0 — a refused stream costs only itself, and an output is what its name says (#539)

The leftovers of #515, #517 and #520, each reproduced on FFmpeg 6.1.1 (Linux) with lavfi fixtures
before it was changed. Five classes are changed, two are left for a decision.

- **A data stream the container refuses is retried away alone; the subtitles beside it stay**
  (item 5). `run_keeping_subtitles()` retried without every subtitle and data stream when any of
  them failed the first attempt, so an MP4 with a mov_text track and a start timecode (tmcd) lost
  the track in every tool that uses the helper: written to Matroska, which takes no data stream,
  and on FFmpeg 6.1.1 to MP4 too (a copied tmcd track is refused there). The helper has
  `export.py`'s rungs now (subtitles and data, the subtitles alone, neither), and a rung is tried
  only when the source holds what it drops, so a source with one kind of stream is still encoded
  twice at most. Each retry is a `non_av_streams_dropped` fallback with `dropped`, the stream
  types it leaves out, as `export.py` records it. `dropped_non_av_streams` is read back after the
  data-only rung: false when the written file holds as many data streams as the source (the
  MOV/MP4 muxer writes a timecode track of its own from the picture's timecode tag), true into
  Matroska. Not changed: a source with a data stream and no subtitle still reports `true` after
  its retry, whatever the muxer wrote, as before. Not changed either: `color.py --retag`'s
  re-encode, which has its own two-step copy of the same streams (`-c:s copy`, no conversion,
  both dropped together). Routing it through the helper kept a mov_text track into `.mkv` and
  then reported `dropped_non_av_streams: false` beside a second audio track the re-encode leaves
  out, which `test_color_retag_fallback_keeps_extra_audio_and_subtitles_when_it_can` pins as
  `true`; what that field should say there is a decision. Seen in the sweep and not changed: a tool whose picture goes through
  `-filter_complex` (`graphics`, `overlay`, `pad`, `redact`) writes no timecode tag, so its MP4
  holds no timecode track; `source_carry` lists the timecode as dropped. Code:
  `runner.run_keeping_subtitles()`, `runner._non_av_kinds()`. Test:
  `test_a_refused_data_stream_does_not_cost_the_subtitles_beside_it`; unchanged and still passing:
  `test_run_keeping_subtitles_records_the_first_attempts_error`.
- **`metadata.py` refuses, before ffmpeg runs, a stream the output's container does not take as a
  copy** (item 6). It copies every stream (`-map 0 -c copy`), so nothing can be converted, and a
  SubRip MKV written to `.mp4` failed in the muxer (`kind: ffmpeg`) after a dry run that said
  completed. The same happened for a mov_text MP4 to `.mkv`, a timecode track to Matroska or
  WebM and an attachment outside Matroska. Each is `kind: input` now, a dry run included, naming
  the stream, with a hint: keep the source's container, or change it first with
  `export.py --preset copy`, which converts a text track. Only what MPEG-4, Matroska and WebM
  are known to refuse is judged (each case run against ffmpeg's own copy on 6.1.1); another
  container is left to its muxer. The sweep found the same failure in the source's own container:
  FFmpeg 6.1.1's MP4 muxer refuses a copied tmcd track ("Could not find tag for codec none"), so
  `metadata.py` failed for every MP4 with a start timecode. The copy is tried as it is, and when
  it is refused the track alone is left out and the muxer writes it again from the picture's
  timecode tag (a `non_av_streams_dropped` fallback; the label read back is the source's). An
  FFmpeg that takes the copy is not affected; none was run. Not changed: `color.py --retag`'s
  stream copy of such an MP4 still fails and re-encodes (`reencoded: true`, with a note). Code:
  `metadata.refuse_uncopyable_streams()`, `metadata.non_av_streams()`, `metadata.main()`. Test:
  `test_metadata_refuses_a_stream_the_output_container_does_not_take_as_a_copy`.
- **A picture is not written into an audio-only extension** (item 3). The tools that always write
  a picture took `-o x.m4a` and completed, verified, with H.264 in a file named for sound, and
  failed in the muxer for `-o x.wav` (`kind: ffmpeg`) after a dry run that said completed;
  "After 3.9.2" left this as a class of its own. One check in `run()`, beside the WebM rule,
  refuses it for every ffmpeg command (`kind: input`, reason `output_extension_audio_only`), dry
  runs included: an output extension in `AUDIO_MEDIA_EXT`, a video encoder named for it (`-c:v`
  other than `copy`), no `-vn`, and an input that can give a picture. The sweep (every
  media-writing tool of `tests/sweep.py` with `.m4a` and `.wav`, a run and a dry run each, and
  `join`, `insert`, `background` by hand): every picture tool is refused, and `audio`, `cut`,
  `loudness` and `silence` still write the sound. `metadata.py` copies, so it has the same
  refusal by its own rule when the source has a picture (a cover picture beside its sound is
  still copied). `waveform.py` keeps its older refusal. Not changed, because a stream copy is not
  judged from the command: `sync.py --replace-audio -o x.m4a` copies the picture into the `.m4a`
  (`-o x.wav` is refused in a run, where the copy fails and the re-encode is checked, but planned
  in a dry run), and `join.py --copy` was not run. Code:
  `runner._check_picture_into_audio_extension()`, `metadata.main()`. Test:
  `test_a_picture_written_into_an_audio_only_extension_is_refused_before_ffmpeg_runs`.
- **A sound-only output of `audio.py` or `loudness.py` holds a late sound's lead as silence**
  (item 1). A source whose sound starts 0.476 s after its picture came out with the sound at 0
  in `.wav` and `.flac` (no start time) and in `.m4a` only as an edit a decoder does not pad, so
  the extraction was that much early and that much shorter. Both tools re-encode, so #409's
  rule applies ("a late sound padded with silence", as `cut.py --accurate` and `silence.py`
  already do; the copy `cut.py` keeps its `audio_lead_dropped` warning, a decision of "After
  3.8.22"). `audio.py` pads first in the main track's chain, so every later stage and `--tempo`
  work on the file's clock from 0 (`--replace` reads the replacement's own lead);
  `loudness.py` pads after the trim that counts from the first sample, and its `duration` step
  expects the sound's length plus the lead. A lead of half a millisecond or less is not padded
  (`sync.py`'s bound), a source without a picture has none, and beside a copied picture the
  container holds the start and nothing changes. Seen and not changed, with a plain source too:
  `loudness.py -o x.mp3` reports `verified: false` (the MP3 is 38 ms longer than the one AAC
  frame the step allows) and `-o x.opus` of a 44.1 kHz source fails in libopus (`kind: ffmpeg`).
  Not run: an audio `join.py` and `render.py`'s audio-only delivery of such a source. Code:
  `decision.late_sound_lead()`, `decision.PAD_SOUND_FROM_ZERO`, `audio.main()`,
  `loudness._normalize()`. Test: `test_a_sound_only_output_keeps_a_late_sounds_lead_as_silence`.
- **`graphics.py`'s fades and the lower third's slide fit a window shorter than they are**
  (item 2). The 0.3 s fade in and out (drawtext's alpha, and `\fad(300,300)` on the ASS route;
  250 ms for the sticker there) was fixed: a window under 0.3 s never reached its fade-out, so
  the text vanished part way up, and one between 0.3 and 0.6 s jumped down in brightness where
  the fade-out took over (measured per frame on both routes). Each fade is `min(0.3, window / 2)`
  now, the cap the emoji overlay already had. The lower third had the same shape in position
  (0.4 s in, 0.3 s out: in a shorter window the bar jumped back where the slide-out took over,
  measured on drawtext; the ASS route's three timed lines were reasoned about, not measured); the
  two share a short window 4:3. A window of 0.6 s (0.7 s for the lower third) or
  more writes the expressions it always did. Not changed: the sticker's 0.25 s rise, which a
  window shorter than it only cuts short. Code: `graphics.main()` (`fade_s`, `in_s`, `out_s`).
  Test: `test_graphics_fades_and_slides_fit_a_window_shorter_than_they_are`.
- **Left for a decision: `caption.py`'s burn and `waveform.py` drop the source's subtitle track**
  (item 4). Reproduced; nothing changed. The timeline is kept, so the rule above would keep the
  track, but a burn may be of the very cues the track holds, and then keeping it shows them twice.
- **Matroska audio uses `.mka`** (item 7). Before this decision, a cut to `.mka` planned
  to keep picture. FFmpeg's default stream selection kept only sound, so `stream_lost` triggered
  a re-encode that explicitly mapped picture into the `.mka`. The audio extension table now
  treats `.mka` as sound-only. Every re-encoded `.mka` cut uses FLAC. Copy mode can retry
  after a recoverable muxing error, a missing stream, or a missed length tolerance. A terminal
  failure such as a full disk stops the run. Use `.mkv` to keep the picture.
- **What the review of #554 found in the five changes above, each measured on FFmpeg 6.1.1 first.**
  `waveform.py`'s older refusal of an audio extension had no `reason` while README named
  `output_extension_audio_only` for every picture tool; it gives that reason now, from its own
  place ahead of its measuring passes. The `dropped_non_av_streams` text in the contract said
  "false when the muxer writes the timecode track itself" without the condition stated above (a
  source with both a subtitle and a data stream); it says it now. `audio.py --audio-stream N`
  read the first track's start for the lead: a second track 0.476 s late beside a first at 0 was
  written 2.53 s long with the sound at 0, and is 3.0 s with the sound at 0.49 s now
  (`audio.main_track_lead()` reads the selected track's start; `loudness.py` has no
  `--audio-stream`). `metadata.py`'s preflight left `.m4a` out of the MPEG-4 family, so sound with
  a SubRip track written to `.m4a` still failed in ffmpeg after a dry run that completed; and its
  timecode retry into `.m4v` completed without the timecode (the ipod muxer writes no tmcd track
  unless asked; `source_carry` listed it as dropped), so that retry passes `-write_tmcd 1` and the
  label read back is the source's. In `graphics.py`, the lower third's two slides met at an
  instant the ASS route writes in centiseconds (0.61 for 0.614286 in a 0.5 to 0.7 s window), so
  the text's slide-out led the bar's: no frame differed at 25 or 30 fps, one did at 60 fps (the
  text 11 px ahead of the bar at 640 px wide, 2 px between the routes after); the instant is
  rounded to a centisecond for both routes when the slides fill the window. A window they fill
  exactly had a rest line of no length whose emoji PNG, which has no fade, showed for the one
  frame at that instant (saturation of the bar's corner 30.7 on that frame against 4.8 and 2.1
  beside it; 6.6 after); the line is not written. The sticker's 0.25 s pop was cut on the ASS
  route only, so in a 0.2 s window drawtext peaked at 1.18 against 2.10 (full strength 2.10); the
  pop is `min(0.25, fade)` on both, and its ASS `\move` with it. Tests: the five above, extended.
- **The padded lead is cut into frames of 4096 samples (`asetnsamples=n=4096:p=0`).** From #554's
  CI log, not measured locally: on FFmpeg 9.0.2 `loudness.py -o x.flac` of a late sound failed
  in the FLAC encoder ("invalid block size: 111305"), the pad having handed it the lead and the
  sound as one frame; 6.1.1 splits the frames itself. The split is part of
  `decision.PAD_SOUND_FROM_ZERO`, so `audio.py` and `loudness.py` both have it, for every codec
  (the lengths and onsets measured on 6.1.1 are the same with it, `.wav`, `.flac`, `.m4a`,
  `.mp3`, `.ogg` and `.opus`). Whether it clears the failure on 9 is reasoned from the encoder's
  message. Not changed, and likely to meet the same on FFmpeg 9 where a filter upstream emits one
  large frame: the same pad without the split in `cut.py --accurate` to `.flac` (`cut.cut_one()`)
  and in the re-cut `silence.py` and `cut.py --segments` use (`cut.join_from_source()`). The same
  CI run had two data streams in the fixture of
  `test_a_refused_data_stream_does_not_cost_the_subtitles_beside_it`; the new tests no longer
  assert how many data tracks a muxer writes.
- **The fade's alpha is held in 0..1.** From #554's CI on FFmpeg 9.0.2 (macOS), not reproduced
  here: the drawtext chip in a 0.5 to 0.95 s window was 6.94 on the frame at `--start` where
  every other frame was under 1, in that one window only; the same subtest passes on 6.1.1, 7.1
  and 8. Evaluated by hand, the expression is exactly 0 on that frame and on a frame at `--end`,
  and negative on a frame the window selects a hair before `--start` (1.234567 s for
  `--start 1.235` at 30000/1001: -0.0014). FFmpeg 6.1.1 draws nothing for 0 or a negative alpha
  (measured: the frame is black for -0.05 and 0), so the cause on 9 is not established. The
  expression is `max(0,min(1,...))` now, which removes the negative case by construction; on
  6.1.1 every frame of the three windows measures as before. It does not change the frame at
  `--start` itself, whose alpha was 0 already, so it may not clear the CI failure. Leaving that
  frame out of the drawtext's `enable` would, if a zero alpha is what FFmpeg 9 draws wrongly, but
  `test_a_window_or_a_length_on_a_frame_time_keeps_that_frame` pins the `enable` text of this
  drawtext, so it was not done; that needs an FFmpeg 9 run and a decision. The test is not
  loosened: one rise and one fall, which a first frame brighter than the next fails. Code:
  `graphics.main()` (`fade_a`).
