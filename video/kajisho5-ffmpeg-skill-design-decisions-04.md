# ffmpeg-skill design decisions 04 of 24

Verbatim sections moved 2026-12-16 from `kajisho5__ffmpeg-skill/docs/design-decisions.md` when that file was curated into a short index; wording, code pointers and test names are unchanged. Sections, in order: 2.1.0 — handing the cut to an editor; 2.3.0 — captions that can be seen; 2.2.4 — the first bad input, named; 2.2.6 — silence is reported, not verified; 2.3.0 — short, repeated and silent inputs; 2.4.1 — a plain join keeps its picture.

## 2.1.0 — handing the cut to an editor

- **`--export-timeline` is an option on `render.py`, not a 43rd tool.** The input is a
  project file and the translation is render.py's own reading of it (paths resolved the same
  way, the same validation); a separate tool would re-implement both. Code:
  `render.export_timeline()`, `_common/timeline.py`.
- **The timeline matches the project's numbers, not a render's.** A dissolve is centred on
  each cut and trimmed `trim_head`/`trim_tail` frames either side, so the total is the sum of the
  clip lengths minus one transition per join -- what `join.py`'s xfade renders by design. Since
  the Unreleased fix after 2.2.2, `join.py` offsets each crossfade by the part's video-stream
  length (its audio's only when the sound runs more than a frame past the picture), no longer
  the *container* duration with its audio priming, so a render matches this total to the frame.
  Tests: `test_build_centres_each_dissolve_and_keeps_the_rendered_length`,
  `test_join_dissolve_of_short_parts_keeps_the_frame_count`,
  `test_join_transition_keeps_each_clips_sound_with_its_picture`.
- **What a timeline cannot carry is reported, never dropped.** Captions, graphics, overlays,
  the silence cut, fit, audio processing, loudness and the export preset go to
  `timeline.not_exported` and stderr. A caption track or a title in FCPXML would be a second
  implementation of `caption.py`/`graphics.py` whose output no one here can see.
  Test: `test_build_refuses_what_a_timeline_cannot_hold`.
- **The sequence is the project's frame, sized by fit.py's own rule, and the render delivers
  that size.** The project's `frame` goes through `frame_from_preset()` (an aspect-only frame
  takes the export preset's size when the preset has that aspect) and then `frame_size()`, the
  function fit.py sizes its output with: one side and an aspect give the other, so
  `{aspect 16:9, width 1920}` is 1920x1080 over any source (2.1.0-2.2.1 took the height from
  the source: 1920x2160 over 4K). The aspect is read with `aspect_ratio()`, which fit.py now
  reads `--aspect` with too: two sides split at `:`, each read with `int()` as fit.py read them
  in 2.2.1 (`+16:9` and `1_6:9` parse, `0:9` is a zero ratio that sizes as no aspect). So the
  export refuses `16/9` where the render hands it to fit.py, which refuses it too, and fit.py
  refuses nothing it took in 2.2.1. The sequence takes the project's `fit` object first and the
  frame only where it has none, as the render's fit stage does: for one clip since #506 (in the
  "After 3.8.14" section below), for any number of clips since #526 ("After 3.9.3", the last
  section), so a frame aspect fit.py would refuse is no longer read where `fit.aspect` replaces
  it. `frame_from_preset()` keeps 2.2.1's looser match (`16/9`, `1.78:1`) for the
  preset size: it drops nothing a 2.2.1 render was sized by.
  A render of several clips gave fit.py the frame's side only when the frame gave an aspect and
  one side and the `fit` object no width, height or other aspect (before that, `{aspect 9:16,
  width 1080}` over 16:9 clips rendered 342x608); every other `fit` object was fitted inside the
  joined picture. Since #526 it gets the frame's sides by the one-clip rule, and a frame of one
  side gives join.py the other side fit.py would compute, so a project renders the size its
  sequence states whatever its number of clips. One render gap remains, in the picture and not
  its size: join.py pads every clip into the joined frame before fit.py crops, the frame's own W x H when it gives
  both sides (as every template frame does after `frame_from_preset()`), else the first clip's
  aspect. So a multi-clip `frame.fit: crop` render keeps bars on every clip of another aspect
  than that frame, even when all the clips share one aspect, while the timeline states
  `fill`, the project's choice (the timeline follows the project, not the render's drift).
  Passing `frame.fit` to join.py would change rendered output and is not part of #526.
  Tests: `test_sequence_frame_is_the_frame_the_render_delivers`,
  `test_a_multi_clip_render_delivers_the_sequence_size`,
  `test_a_sequence_of_several_clips_takes_the_fit_objects_frame`,
  `test_the_export_and_fit_py_read_one_aspect_grammar`,
  `test_render_frame_aspect_takes_the_export_presets_size`.
- **A clip of another aspect is a reframe FCPXML states and EDL and OTIO cannot.** FCPXML's
  `adjust-conform` is written on each such clip, `fill` for `frame.fit: crop` and `fit` for pad
  (the DTD reads a missing one as fit, so leaving it out exported every crop as a fit). blur
  has no conform: the clip is fitted, and the blurred background is named in `not_exported`.
  EDL and OTIO have no field for a conform, so there the reframe is named in `not_exported`
  with the project's `frame.fit`, and the editor's default decides. Each FCPXML video asset
  carries its own source's format (size and frame rate) and the sequence the frame's: with one
  format for both, a 320x180 asset under a 9:16 frame claimed to be 1080x1920.
  Test: `test_fcpxml_describes_each_source_and_states_the_conform`.
- **Times are read the way render.py's own stages read them.** `clips[].in`/`out` take
  `parse_time()`'s grammar at the source's fps, as cut.py reads them. `frame.fps` does not stand
  in: cut.py has no other fps to use, so a clip with no picture needs `@fps` on an
  `hh:mm:ss:ff` time in both paths. A chapter's `at` takes no fps, as metadata.py reads it, so
  `hh:mm:ss:ff` there needs its `@fps` in both paths too. Neither path accepts a time the
  other refuses. A time that does not parse is `kind: input` (2.1.0-2.2.1 called `float()`,
  and `--init`'s own `"in": "0:00"` was a traceback).
  Tests: `test_times_are_read_with_the_render_grammar`,
  `test_a_bad_time_is_an_input_failure_not_a_traceback`.
- **A value that is not an object is refused only where the run reads it.**
  `validate_project()` refuses it as `kind: input`, naming the key, before the first stage.
  In both paths that covers a string `frame`, a clip written as a bare path, a clip with no
  `src`, a string `audio` and a string `transition` between two or more clips. In the render
  it also covers every stage section (`"export": "reels"`, `"captions": "subs.srt"`) and the
  `snap` of a clip it cuts, up to the `--stop-after` stage: a section read only after it
  (`"captions": "subs.srt"` under `--stop-after fit`, a string `transition` under
  `--stop-after clips`) is not refused, as 2.2.1 completed those previews. A full run of each
  of these died in 2.2.1 with a traceback and nothing on stdout under `--json`. A value
  the run never reads is left as 2.2.1 left it. That is a single
  clip's `transition` (a batch.py project recipe that carries join.py's `--transition none`),
  an uncut clip's `snap`, and, in `--export-timeline`, every section it only lists in
  `not_exported`. Those projects rendered or exported in 2.2.1, and a patch release does not
  refuse them. So for these shapes the export can accept a project the render refuses, as in
  2.2.1. Refusing them in both paths is deferred to a minor release. Code:
  `render.validate_project()`, `render.require_object()`.
  Test: `test_a_bad_time_is_an_input_failure_not_a_traceback`.
- **OTIO's `source_range` is timeline length, with the speed in a `LinearTimeWarp`.** Core
  OTIO does not rescale a clip's duration by its effects; the first version stored the
  speed-scaled source length and the reference `opentimelineio` library (0.18) measured the
  track at 253 frames for a 225-frame cut. Test:
  `test_otio_track_lengths_add_up_without_counting_transitions`.
- **Verified here: structure and arithmetic; not verified here: an editor opening the file.**
  All three formats were read back by the reference OTIO library and its FCPXML / CMX 3600
  adapters at the right length, but none of Final Cut, Resolve or Premiere is available in this
  environment, and OTIO's own FCPXML adapter ignores dissolves, markers and retiming, so those
  parts of the FCPXML are checked against Apple's FCPXML 1.10 DTD with `xmllint --dtdvalid`, by
  hand: the DTD ships inside Final Cut, not in this repository, so no test reads it. 2.1.0 made
  the same claim and its files did not validate: the music bed came after the chapter markers
  inside the first clip, where the DTD's `asset-clip` holds `timeMap`, then the `adjust-*`
  elements (`adjust-conform`), then anchored items (the connected music clip), then markers.
  That order is pinned by `test_fcpxml_spine_matches_the_cut` and
  `test_fcpxml_keeps_the_dtd_child_order_on_a_retimed_first_clip`. OTIO's FCPXML adapter
  reads each clip's offset at its asset's frame rate and compares the frame counts across
  rates, so a project mixing source rates reads back there with gaps the file does not have
  (the file's offsets are rational seconds). The editor round trip is on #143's real-hands
  checklist.


## 2.3.0 — captions that can be seen

- **A burn that draws nothing is a refusal, not a warning.** `caption.py` counts the non-blank
  cues overlapping `[0, duration]`; none (a cue file timed for a longer cut, all-blank text, an
  `--ass` without `Dialogue` lines) is `kind: input`, because the output would be the input
  re-encoded and `verified: true` would be false at the layer a caller reads. Some cues outside
  is only a warning with `cues_outside`: trimming a clip out of a longer transcript is normal.
  With no probed duration every non-blank cue counts as drawn. `--mode mux` is not checked; a
  soft track draws nothing by itself. Tests: `test_caption_refuses_cues_that_are_never_visible`,
  `test_caption_reports_cues_burned_and_outside`, `test_waveform_srt_outside_the_render_is_refused_as_input`.
- **A cue ends with the picture it is laid on (#776).** `--min-duration` never lengthens a cue
  past the end of the input's picture, and a cue whose own end is past it is held there too, in a
  burn and a mux, for every cue source (`--srt`, `--text`, `--transcribe`): a muxed track that
  ran on made the delivery longer than its picture (a 3.13 s picture in a 3.8 s container, which
  a copy export keeps), and in a burn the adjusted SRT named times no frame has. Each held cue
  is a note (`cue N ends with the picture at T s, not at U s (--min-duration)` or `(its own
  end)`), beside the adjusted copy's note and, in a burn, `caption.extended`, which counts only a
  cue that ends later than asked. A cue
  that starts at or after the picture's end keeps its own times and is not lengthened: it is
  `cues_outside` in a burn (above), and dropping it from a mux would remove text the caller
  wrote. The tracks after the first in a multi-track mux keep their files' times, as they keep
  their lengths (the 3.8.6 section). The picture's end is the video stream's own end on the
  file's clock (`emit.own_end` less `emit.file_origin`); with none known nothing is held. Code:
  `caption.layout_cues()`. Test: `test_a_cue_ends_with_the_picture_it_is_laid_on`.
- **Whitespace-only text flags are missing, not text.** `graphics.py` maps a blank
  `--title`/`--name`/`--subtitle`/`--text`/`--top`/`--bottom` to unset before the template's own
  "needs --title" check; non-blank text is drawn exactly as given (not stripped). `overlay.py
  --text "  "` is refused. Test: `test_graphics_and_overlay_refuse_blank_text`.

## 2.2.4 — the first bad input, named

- **Every bad extra input is refused together, before ffmpeg runs.** The same rule 2.2.0/2.2.1
  gave `join.py` and `render.py`: `audio.py` checks every `--replace` / `--music` / `--effects`
  file (missing, empty, unreadable, or no audio stream) and names all of them in one
  `kind: input` refusal with `problems: [{flag, path, reason}]`, under `--dry-run` too (a file
  that does not exist yet stays pending, as in join.py). `render.py`'s real run now adds the
  ffprobe readability check to its clip-source preflight, so every unreadable source is named at
  once, as its dry run already did through join; the dry run itself is unchanged. `sync.py` and
  `multicam.py` name the file that is too short to analyse. No success path's command line
  changed. Tests: `test_audio_beds_without_audio_are_refused_together`,
  `test_render_real_run_names_every_unreadable_clip_source`, `test_sync_too_short_names_the_file`,
  `test_multicam_too_short_names_the_file`.


## 2.2.6 — silence is reported, not verified

- **A silent track warns by default, and refuses only on request.** `audio.py` measures the
  whole-file peak of each `--music` / `--replace` / `--effects` file and, under `--duck`, the
  voice. Default `--on-silent warn` still mixes it (a deliberately silent placeholder bed is a
  real use, and join.py's `--on-silent` takes the same default and -50 dBFS peak threshold) but
  names it under `silent` and in a note; `--on-silent fail` makes it one more `problems` entry in
  the 2.2.4 refusal. Peak rather than mean: a sparse effects track with a quiet mean is not
  silent. Tests: `test_audio_silent_beds_warn_by_default_and_fail_on_request`,
  `test_audio_duck_under_a_silent_voice_is_reported`.
- **Non-finite numbers are strings, not `-Infinity`.** `print_json` maps -inf/inf to `"-inf"` /
  `"inf"` and NaN to `null` and serialises with `allow_nan=False`: a JSON-valid document beats a
  numeric type for a value that has no JSON number, and `"-inf"` is what `loudness.py` already
  reported. A silent export's note says the audio is silent; loudness.py cannot fix that, so it
  is neither recommended nor run by `--normalize`. Test:
  `test_audio_every_tool_json_on_silent_input_parses_strictly`.
- **`check.py --content` is opt-in, and its thresholds are loose.** The black / frozen /
  silence rows cost a full decode of the file (one pass, blackdetect + freezedetect +
  silencedetect), where the default rows cost an ffprobe and one audio pass; and a black
  intro, a held title card or a silent B-roll montage are real edits, so they would be noise on
  every delivery. Thresholds: `black` WARN above 10% of the duration, FAIL at >= 95% (all
  black, allowing blackdetect's last-frame shortfall); `frozen` WARN when the longest frozen
  span exceeds max(3 s, 30% of the duration) -- a 3 s title hold is normal, a stuck third of a
  short is not -- FAIL at >= 95% (the whole video frozen); `silence` WARN above 50% below
  -50 dB, FAIL at >= 95%. Only FAIL means "almost certainly a broken render". The default row
  set is byte-identical without the flag. Tests: `test_check_content_rows`,
  `test_check_default_rows_unchanged_without_content`.
- **`check.py`'s `audio` row flags a silent track even without `--content`: FAIL under a loudness target, WARN with none (a muted screen recording is legitimate).** A present
  stream at or below -50 dBFS peak (2.2.6's threshold) is the empty-TTS / muted-export case
  that "present" used to pass; it costs nothing when the loudness pass ran (its true peak is
  read) and one volumedetect pass when loudness is skipped. Test:
  `test_check_audio_row_fails_on_silent_track`.

## 2.3.0 — short, repeated and silent inputs

- **A short or repeated join input warns; it never refuses.** A clip under 2 frames (audio-only:
  0.05 s) is almost always a failed earlier step, but a repeated clip (an intro used twice, a
  loop) is a real edit, and the frame count cannot tell a deliberate one-frame flash from a bug.
  Both are named under `short_segments` / `duplicates` and in notes; `verified` and the ffmpeg
  command are unchanged. Test: `test_join_warns_on_short_segments_and_duplicates`.
- **A silent waveform input warns by default, like audio.py.** `waveform.py --on-silent`
  takes audio.py's default (`warn`) and -50 dBFS peak threshold; `verified` stays about the
  render (size, rate, duration) so the top-level and `audiogram.verified` never disagree, and
  `silent` is the key a caller reads. `--dry-run` measures nothing and says `null`. Test:
  `test_waveform_silent_input_warns_or_fails`.
- **"Found no speech" is not "no engine".** An engine that ran and returned no cue is refused
  as `kind: input`, `reason: "no_speech"`, naming the engine and the caller's input rather than
  the engine's deleted temporary SRT. Tests: `AsrNoSpeechTests`.

## 2.4.1 — a plain join keeps its picture

- **A plain `join.py` cut gives each clip one length, as a crossfade does.** The concat filter
  starts the next clip after the *longer* stream of this one, so the picture of a clip whose sound
  runs past it -- a music bed padded to the container, or only an AAC tail -- got a hole (measured:
  0.3 s, and one frame from a 20 ms tail). `clip_length` decides the length for both paths: the
  sound's when it runs more than a frame past the picture (the last frame is held; narration is never
  cut), the picture's otherwise (the tail is trimmed). Tests:
  `test_join_none_holds_a_picture_shorter_than_its_sound`,
  `test_join_none_trims_a_sound_tail_under_a_frame`.
- **That length is a whole number of frames of the join's rate, and its sound the samples those
  frames last** (#455, #468). The rate is an exact fraction (the first clip's `r_frame_rate`, so
  30000/1001 and not 29.97, or `--fps` through `timeline.exact_rate`); the picture's length is
  rounded to the nearest frame, a sound past it rounded *up* to the frame that covers it (narration
  is still never cut), and the transition to the nearest whole frame (at least one). The graph cuts
  with `trim=end_frame` and `apad=whole_len`/`atrim=end_sample`, sample counts taken from the
  running frame total so the sound never drifts more than a sample from the picture, and
  `acrossfade=ns` overlaps exactly the frames xfade does. Each xfade offset is its frame's time
  rounded *down* to the microsecond, because xfade starts on the first frame at or after it: a
  length or offset written to the millisecond and rounded up put the next clip or the fade one
  frame late (one-frame holes from about 8 s for 60 five-frame clips; 138 frames where 137 were
  due). The picture chain keeps the fps filter's time base (one frame) instead of `settb=AVTB`, so
  every timestamp downstream is a frame number and a microsecond offset rescales to its frame on
  any FFmpeg. `clip_frames`, `transition_frames` and `frame_rate` report what was used. Code:
  `join.output_rate()`, `join.clip_frames()`, `join.frame_time()`. Tests:
  `test_join_clip_lengths_are_whole_frames_and_samples`, `test_join_transition_starts_on_its_frame`.

