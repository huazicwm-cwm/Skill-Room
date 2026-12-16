# ffmpeg-skill scripts — render.py

Per-tool detail for the kajisho5 ffmpeg-skill. Shared flags, time grammar and verdict thresholds are in `~/workspace/custom-skills/video/kajisho5__ffmpeg-skill/references/scripts.md`.

### render.py — the whole edit in one project.json
```
render.py --init project.json                # starter file
render.py project.json [--fast] [--dry-run] [--stop-after STAGE] [--work DIR --keep]
render.py project.json --cache DIR [--from STAGE]    # reuse identical stages from a previous run
render.py plan.json [--audit-log FILE]       # execute a plan written by <tool> --plan plan.json
render.py project.json --export-timeline edit.xml|edit.fcpxml|edit.edl|edit.otio   # the cut for an editor, nothing rendered
render.py project.json --intermediate-preset medium   # the stages' own encoder preset instead of superfast
render.py v2.json --compare-project v1.json   # check the render changed only what the project edit changed
render.py project.json --staged               # every stage writes its own file (the default before #357)
render.py project.json --preview              # the whole project as laid out, small and fast: <output>_preview.mp4
```
One encode (#357): a project of one uncut clip whose stages are `fit`, `captions` and `loudness`
(any of them) before a platform `export`, as every video `--template` with `--cues` and no logo,
title or graphics, is encoded once. fit, caption and loudness run as themselves up to their encode
(captions laid out against the frame fit plans, loudness measured on the source) and the export
reads the source through their filters: one lossy generation instead of three, and on a 30 s 1080p
reels render about half the time (docs/design-decisions.md has the measurement). `render_path` says `fused` or `staged`, `render_path_reason` why
a project was staged (`--staged`, `--cache`, `--stop-after`, `--preview`, a cut, a graphics/overlay/audio/silence
stage, a VFR, rotated, HDR or multi-track source, a fit that retimes or trims, emoji drawn as overlays).
`--preview` (#581) runs every stage at the project's own frame with the `--fast` preset, so captions,
graphics and overlays sit where the final's do, then `proxy.py` makes the delivered picture small (the
short side 540, never enlarged) as `<output>_preview.mp4`; the output itself is not written and no
check runs; the result says `preview: true`. It refuses `--stop-after`, `--export-timeline`,
`--write-project`, `--compare-project`, a plan, a template pack and an audio-only output.
Every result (a dry run's too) has `clips`: each clip's `speed_factor` and, for a one-clip project,
the fit stage's `crop` or `placed` (#581); a dry run takes the window from fit.py's own dry run of the
clip's picture when the fit stage's input is a cut not yet written. Several clips are framed by
join.py and have none.
A real render first runs its own dry run; when that is refused because a stage needs a filter or an
encoder this build lacks (`filter_missing`, `encoder_missing`), the real run is refused with the dry
run's document before the first stage encodes, not after the stages before it (`waveform.py` with a
title or captions does the same).
`--compare-project OLD.json` (#442 phase 4) takes the expected change from the edit instruction,
not from what the agent says it did: the difference between OLD.json and this project becomes
`check.py --compare OLD's-output` with `--expect-changed`, `--expect-audio-changed` and
`--expect-removed`, run after the last stage. Keep the previous project and its render (copy
`project.json` to `v1.json` before editing, and give the new one another `output`). What maps: a
caption cue whose text or times changed is its own span (every cue when a style key changed or
the cues are an ASS file); an overlay or graphic entry added, removed or changed is its old and new
window (no end: to the end); `brand`/`template` are the whole picture, `audio`/`loudness` the whole
sound, `export` both; a later `in` on the first clip and an earlier `out` on the last are removed
spans in the previous render's time, and the cues and layers that moved with the head keep their
content (a video layer, a graphic running to the end, a fading whole-clip overlay and, under an
audio block, a loudness stage or a normalising export, the sound do not). Anything else on the
timeline (a clip added, removed or re-timed otherwise, `transition`, `silence`, `fit`, `frame`,
`audiogram`, `snap`) is refused before the first stage, `--dry-run` included
(`project_diff_not_derivable`, each reason in `details.not_derivable`), since the check would rest
on a guess. The result's `compare_project` holds the derived values, the `differences` they came
from, check.py's document and `ok`: its `change_scope` and `audio_change_scope` rows; `ok: false`
fails the render (`kind: verification`, the file kept). Spans are the window as written, ends
included (an overlay `"end": 2` draws on the frame at 2.000 s, so a 2 s head trim leaves that frame
changed); the floors and limits are check.py's (check-report-verify detail file). Not with `--stop-after`,
`--export-timeline`, `--write-project`, a pack or a plan.
The optional `stage_pictures` object keeps the fit and export stages' frame geometry under
their stage names. Each report measures its own stage's frame and counts cropped pixels
from that stage's input. `picture` carries the last sizing stage's report when available.
Cache hits replay recorded geometry. Dry runs omit both fields.
A `captions` block with `text` (a cue file) delivers the SRT the captions stage generates as
`<output>.srt` beside the output (`caption_srt`), guarded with the output before the first stage;
it is not delivered (a `caption_srt_not_delivered` skip) when the stage came from `--cache` or the
export trimmed the delivery. A Ctrl-C while a stage that writes the delivery runs (the export)
names a file it had already written there as kept, unverified; a file that was there before and
that the stage left alone is not claimed, and the work directory's files are not called kept when
the directory goes at exit. A stage's `--cache` key also covers the logo and font file its
`--brand` file names.
`--intermediate-preset` (2.15; default `superfast` since 2.16, `veryfast` in 2.15): when the project has an export stage that
re-encodes (any preset but `copy`) and the run goes that far (no `--stop-after` before it), the
stages before it that encode with x264 or x265 (clips, fit, join, silence, captions, graphics,
overlays, audiogram; x265 on the HDR path) encode with this preset instead of `medium`. export.py re-encodes their output and its own
preset sets the delivered quality, so the earlier `medium` passes cost time the file does not
keep: a 30 s 1080p reels render took 41.7 s instead of 51.8 s on FFmpeg 8.0.1 (SSIM 0.997
between the two deliveries); `superfast` (2.16) took it to 30 s from veryfast's 33 s on 8.0.1, the
same time on 6.1, at the same quality. `medium` restores the stages' default; `--fast` still overrides
everything; a stage given its own `--preset` keeps it. The result names it as
`intermediate_preset` (`null` when not applied, and on a one-encode render, which has no intermediate).
`--export-timeline FILE` (2.1) writes the project's cut as an editor timeline instead of
rendering it: `.xml` (Final Cut Pro 7 XML / XMEML v5: Premiere Pro and Resolve natively),
`.fcpxml` (FCPXML 1.10: Final Cut Pro, DaVinci Resolve), `.edl` (CMX 3600: Premiere, Resolve,
Avid) or `.otio` (OpenTimelineIO JSON: Resolve natively, others through
OTIO's adapters). Clips keep their in/out and speed (an M2 line, a `timeMap`, or a
`LinearTimeWarp`). XMEML writes a `Time Remap`; a retimed clip's start sits on its speed-adjusted grid, and
`timeline.notes` says when that moves it by more than half a source frame. It refuses speeds above 100x; `.fcpxml` and
`.otio` keep the exact source range. `transition` becomes a cross dissolve centred on each cut. XMEML's clips
abut at that cut and use their trimmed source handles under the transition, so its span and cut match FCPXML and OTIO; the clips are trimmed so the
timeline is exactly as long as `join.py`'s crossfade would render it; `audio.music` is its own
track; inline `chapters` are markers. Times take the render's own grammar (`"0:05"`,
`hh:mm:ss:ff` at the source's fps; an `out` past a source's end ends at it, as the render
cuts it, with a note; a chapter metadata.py would refuse is refused). Source positions count
from each source's start timecode (EDL source timecodes at the source rate, drop-frame where the source's is;
the FCPXML asset's `start`; OTIO's `available_range`), so a conform
finds the frames (3.1.6). XMEML can state only an integer timebase plus an NTSC flag, so `.xml`
keeps the sequence rate strict: each `<file>` uses the source rate labelled as the nearest whole rate or, for the
24/30/48/60/120 family only, the nearest NTSC rate, in either case strictly within 0.1%,
while clipitem in/out are counted at the sequence rate; otherwise it refuses the source by name with `.fcpxml` and
`.otio` instead. The sequence is the project's `frame` sized by
fit.py's rule (`{aspect 16:9, width 1920}` is 1920x1080; an aspect alone takes the export
preset's size when the preset has that aspect; an aspect fit.py refuses, such as `16/9`, is
refused unless the project's own `fit.aspect` replaces it in the render), with the project's
`fit` object's aspect, mode, sides and rate in place of the frame's where it gives them, as
the render's fit stage takes them, for one clip or several (#526). A multi-clip
project with an effective `fit: crop` crops each source into the delivery canvas
at the join, so a clip of another aspect fills the frame without padding (#552).
A clip of another aspect gets its spatial conform in FCPXML (`adjust-conform`: `fill` for `frame.fit: crop`,
`fit` for pad); XMEML has no conform field that Premiere and Resolve both honour, so XMEML,
EDL and OTIO leave it to the editor and name it in `not_exported`. XMEML writes a retimed clip's
in/out/duration in the speed-adjusted sequence timebase, so `out - in` equals `end - start`; the
video and linked A1 clipitems carry the matching constant Time Remap effect (`mediatype` video
and audio respectively). A1 gets the matching Cross Fade (+3dB) under a
video dissolve when both clips have sound; in XMEML, when only one has, the sound is cut, not faded, and
`timeline.notes` says so. The music bed stays on its own track. Everything else in the project -- captions,
graphics, overlays, the silence cut, fit, a reframe the format cannot state (and `blur`'s
background), audio processing, loudness, export -- is listed in the result's
`timeline.not_exported` and on stderr, never dropped silently. Media paths are absolute file URLs to the sources, nothing is
copied or encoded, and the existing-output rule applies (`--overwrite` to replace). The
timeline follows the project's numbers exactly; a render of the same project can come out a
few frames longer, because `join.py` offsets its crossfades by each part's container duration,
audio included.
A plan is a single tool's dry run as an artifact: `cut.py in.mp4 --start 2 --end 8
--plan cut.json` writes `{plan_version, tool, argv, inputs (path, size, sha256 of
head+tail), unbound_inputs, commands, output, verify}` and runs nothing
(`unbound_inputs`: inputs that did not exist yet, so carry no fingerprint).
`render.py cut.json` re-fingerprints the inputs (refusing, `kind: input`,
`error.reason: plan_inputs_changed`, if any changed since the plan: every input's
`{path, status, expected, actual}` -- `actual` `"missing"` for a file that is gone --
plus `plan_sha256` and `checked_at` are in `error.details`, and one JSON line goes
to `<plan>.audit.jsonl`, or to `--audit-log FILE`; a log that cannot be written is
a `diagnostics.warnings` entry, never the failure, and a `--dry-run` writes none),
runs the tool with the planned argv, then the verify steps (probe; `check`
for a `--platform` or a platform export preset; add `"content": true` to a check
step for the black/frozen/silence rows), and reports `plan`, `plan_sha256`, `tool`,
`tool_result`, `check` and `unbound_inputs` (each also a `diagnostics.warnings`
entry: nothing checked those files). Show the plan to the user, get the yes, execute:
one round trip instead of re-deriving the command.
Render's `verified` is every stage's: each stage's own verification steps (beyond
its intermediate's probe) are in the result's `verification`, tagged with `stage`,
and each stage's notes are in `notes`, prefixed with its tool -- an export that
misses its platform loudness leaves the render `completed` with `verified: false`
and the note naming the fix. `"check": {"platform": ...}`, `{"content": true}` or
both run `check.py` after the last stage (content alone: the black/frozen/silence
rows, youtube's spec assumed, as `check.py --content` without `--platform`); under
`--dry-run` the check is a `check_dry_run` entry in `diagnostics.skipped`.
