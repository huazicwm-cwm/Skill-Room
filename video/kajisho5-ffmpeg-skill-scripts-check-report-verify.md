# ffmpeg-skill scripts — check, report and verify

Per-tool detail for the kajisho5 ffmpeg-skill. Shared flags, time grammar and verdict thresholds are in `~/workspace/custom-skills/video/kajisho5__ffmpeg-skill/references/scripts.md`.

### check.py — pre-delivery compliance
```
check.py INPUT --platform youtube|shorts|reels|tiktok|x|linkedin|facebook|broadcast|podcast|custom [--no-loudness] [--content] [--compare REF [--expect-changed SPAN[@X,Y,W,H]|none]... [--expect-audio-changed SPAN|none]... [--expect-removed SPAN]... [--change-grid 32|64|96] [--change-floor N]] [--levels bt709|ebu-r103 [--levels-window S] [--levels-tolerance PCT]] [--expect-identity SIZE:MTIME_NS] [--json]
         [--max-duration S] [--aspect 9:16] [--lufs -14] [--tp -1] [--max-mb N]
```
PASS/WARN/FAIL per check with the script that fixes it. Run it as the final
step before reporting a deliverable; fix FAILs, mention WARNs. Without
`--platform` the youtube spec is assumed and the judgement rows (duration,
aspect, fps, resolution, loudness, true peak) come back as WARN with a `notes`
line, not FAIL: name the platform when the file is a delivery for it.
Every row carries `basis`: `requirement` or `guidance`. The `duration` and `file size` rows are
`guidance` when the limit is the platform table's: a file over it (or whose length or size could
not be measured) is WARN, not FAIL, with a `reason` that names the table's date
(`_platforms.UPLOAD_LIMITS_AS_OF`), and it does not make the exit code non-zero by itself. Upload
limits change often and belong to whoever uploads, who checks the platform's current one; the
encoding rows (codec, aspect, resolution, fps, pixel format, colour, loudness, true peak) are
unchanged. `--max-duration S` and `--max-mb N` state the caller's own limit, on any platform
including `custom`: those rows are `requirement` and FAIL when over or not measured (with no
`--platform` at all, `duration` is WARN like the other judgement rows).
`--platform podcast` adds two informational rows: `channels` (PASS for mono or
stereo, WARN above — podcast players downmix 5.1 unpredictably) and `chapters`
(PASS when the container carries at least one marker, WARN `none` otherwise —
write them with `metadata.py --chapters`). Neither can FAIL a delivery, and
neither appears for another platform. Since 1.14 the per-platform numbers (duration, aspects,
minimum height, fps, codecs, size, LUFS, true peak, SDR-only) come from the one delivery table
in `scripts/_platforms.py`, which `export.py` and the `render.py` templates read too -- so the
loudness a preset normalises to and the loudness this tool checks are the same value by
construction, not by two lists agreeing.
The `audio` row FAILs (under a loudness target; WARN without one) on a present-but-silent track (peak <= -50 dBFS, the join/audio
`--silence-threshold` default): measured from the loudness pass, or with one volumedetect
pass when `--no-loudness` (or a spec with no loudness target) skips it.
`--expect-identity SIZE:MTIME_NS` (2.24) ties the check to one run's output: every writing tool
reports `output_identity: {size, mtime_ns}` for the file it wrote, and check.py reports the file it
graded as `input_identity`. With the flag an `identity` row FAILs when they differ, so a check after
a run that failed (leaving an older file at the path) or that another run overwrote does not pass
someone else's file. `--compare REF` (2.24) measures the picture against a reference in one pass
(ffmpeg's `ssim` and `psnr`, frames paired in decode order): a `similarity` row with the mean SSIM,
the worst frame and its time, and the mean PSNR (`identical` when every pixel matches); WARN under a
mean SSIM of 0.98. Frames of another size are not compared (WARN, "not compared"); a different frame
count is compared pair by pair and named in `notes`, since a dropped frame shifts every later pair.
`--expect-changed` (with `--compare`) declares where the picture is allowed to differ from the
reference, and a `change_scope` row grades the measurement against it: `--expect-changed 12-18`
(a span in this file's time, both ends included, repeatable), `12-18@0,880,1920,200` (only that
rectangle of displayed pixels during the span) or `none`. A change anywhere else is a FAIL with
its span, frame count and place, and a `look.py --compare` command at its start; a declared span
in which nothing changed is a WARN (the edit probably did not apply); two files that are not
encoded alike (codec, pixel format or frame rate) are a WARN and a note. **When the two cannot be
compared (another frame size, another frame count, an unreadable frame count or a failed pass) the
row is FAIL**, since "not measured" must not read as "nothing else changed". The measure: both
pictures as 8-bit RGB, subtracted, each frame area-scaled to 32x18 tiles; a tile changed when its
largest channel is above the floor (`--change-floor`, default 24 of 255). `--change-grid 64` or
`96` (#442) cuts the frame finer, 30 or 20 px tiles at 1080p, with floors of 32 and 48 measured
across libx264, libx265, libsvtav1, libaom-av1, libvpx-vp9 and ProRes; it is refused where a tile
would be under 20 px (64 needs 1280x720, 96 needs 1920x1080). A 24x24 logo at 1080p is under the
default floor and found at 96. The JSON
`change_scope` document has `declared`, `observed`, `undeclared`, `declared_unchanged`, `floor`,
`tile` (the grid used), `frames` and `quiet_peak` (the largest tile that stayed under the floor: how close the
unchanged part came). Limits: a change much smaller than a tile is diluted (a full-contrast
change needs about a tenth of a tile, 19x19 px at 1080p on the default grid); a faint shift over the whole picture
stays under the floor in every tile, and `similarity` is the row for that; it compares the
picture only; an edit that changes the length cannot be paired and FAILs as not compared, unless
`--expect-removed` declares what it cut (below). Compare
two renders made with the same encoder settings: a different preset alone moved every frame's
largest tile to 11 in the measurements behind the default.
`--expect-audio-changed` (#442, with `--compare`) is the same for the sound, same-length edits only
(or with `--expect-removed`):
`--expect-audio-changed 2-3` (a span in this file's time, both ends included, repeatable) or `none`;
a rectangle is refused. Both first audio tracks go to 48 kHz stereo, are subtracted per channel and
cut into 0.1 s windows; a window changed when the difference is louder than -3 dB against the
louder file's own level in it (a codec's error is a fraction of the signal; replaced or muted sound
is 0 dB or more), or the two files' levels in it are more than 2.5 dB apart (a gain change). A
difference under -70 dBFS and a level under -60 dBFS are not compared. The `audio_change_scope`
row and document (`declared`, `observed`, `undeclared`, `declared_unchanged`, `window`, `floor`,
`windows`, `quiet_peak`) follow `change_scope`: FAIL on a change outside the declaration with its
time, and FAIL when not compared (a length more than 0.1 s apart, a missing track, a failed pass);
WARN when a declared span did not change, or when codec, sample rate or channels differ. Spans
are placed on whole windows; a final stretch under one window is not compared. Limits: a gain
change under about 3 dB, or a change confined to a few milliseconds, stays under the floor; sound
at 32 kbps stereo AAC or 64 kbps Opus on noise-like material reads as changed (the codec is then
what is measured); no flag sets the floor.
`--expect-removed START-END` (#442 phase 3, repeatable, with `--expect-changed` or
`--expect-audio-changed`) declares a span of the reference's time that the edit cut out. The
reference is compared with those spans taken out: a reference frame whose time is inside one (start
included, end not) is dropped, and its sound is cut at the same instants and joined. The declared
change spans stay in this file's time. The mapping is declared and not detected: when the counts
still disagree (frames, or a length more than 0.1 s apart) the row FAILs as not compared and says
how many were left; when they agree but a different part was cut, the picture after the join
differs and FAILs as an undeclared change. Both documents gain `removed`. A stream-copy cut lands
on packets: in the measurement its AAC sound came out one packet (21 ms) late, which reads as
changed throughout on noise-like sound; check the sound of a re-encoded (`cut.py --accurate`) cut.
`--content` (opt-in, one decode pass) adds three rows: `black` (share of the duration that is
black: WARN > 10%, FAIL >= 95%), `frozen` (longest frozen span: WARN > max(3 s, 30% of the
duration), FAIL when it covers >= 95%, i.e. the whole video) and `silence` (share below
-50 dBFS: WARN > 50%, FAIL >= 95%); since 2.17 one more audio-only pass adds `dropouts`
(gaps of digital silence, <= -80 dBFS for 20 ms to 1 s with sound on both sides -- lost audio
at a join, a glitched decode; WARN when there is any, never FAIL, because a noise gate makes
them on purpose); since 2.23 one more video pass adds `flashes` (single frames that differ from
both neighbours by >= 12/255 mean luma while the neighbours differ by at most a quarter of that
-- a stray frame at a cut, a decode glitch; WARN when there is any, with the first five times,
never FAIL, because a camera flash or a strobe is real) and a one-frame decode adds `first frame`
(WARN when it is one flat colour, luma spread < 4/255: the frame a feed's autoplay shows first).
Since #574 `frame timing` reads every frame's time from the packets (no decode) and holds the
steps to the file's own median step, not to the stated rate (a file with dropped frames states
an average rate the gap has already lowered): a step more than 1.5 median steps long is a gap of
round(step / median) - 1 missing frames, WARN with the first five times; a repeated time is FAIL;
one frame PASSes. A phone that lowers its rate in low light makes gaps on purpose, so they are a
WARN, never a FAIL.
A render project enables it with `"check": {"platform":
"reels", "content": true}`.
`--levels bt709|ebu-r103` (opt-in, one more decode of every frame) adds a `legal levels` row: the
share of luma samples and of chroma (Cb and Cr) samples outside the standard's legal range, counted
exactly in every frame (each plane through `lutyuv` as an out-of-range mask, its mean read by
`signalstats`; chroma at its own subsampled resolution), the worst frame and its time, and min/max
Y/U/V (a decode that fails part-way is `could not measure`, never a share of the frames read). `bt709` is the nominal range, 16-235 luma and 16-240 chroma at 8 bits (64-940 / 64-960 at
10); `ebu-r103` is EBU R 103's tolerance, luma -1 %..103 % (8-bit 14-241) and chroma as far as RGB
-5 %..105 % reaches (8-bit 5-251). Limits scale with the depth of the planes (nv12 is 8-bit) and round inward. The row
FAILs when one frame has more than `--levels-tolerance` (1 %) of its luma or chroma samples out; it
WARNs, unmeasured, on an RGB or grey picture, and a full-range file is counted against the
limited-range limits with a note. The JSON `levels` document holds the same per clip and per
`--levels-window` seconds (10; 0 for the clip only), plus `brng_pct` (signalstats' BRNG: pixels
with any component outside the fixed nominal range). It counts Y'CbCr codes; it does not convert
to RGB, so an RGB gamut error inside legal Y'CbCr codes is not counted.

### report.py — HTML delivery report
```
report.py --after FINAL [--before SOURCE] [--platform youtube] [--commands cmds.txt] [--notes notes.md] [--title T] [--no-sheets] [-o report.html]
```
One self-contained HTML: before/after facts and contact sheets, loudness,
compliance table with fixes, commands. Produce it for any multi-step job and
hand the path to the user together with the numbers. Each section it builds is a
`verification` step (`loudness` per file with audio, `compliance` for
`--platform` with `passed` saying what the table found, `contact_sheet` per
file); a section that could not be built is `ok: false` with the child's
`reason` and `message` and a `report_section_missing` warning, so the report is
`verified: false` rather than silently shorter.

### verify.py — real-footage verification kit
For a pacing master, run `verify.py master.mkv --source ORIGINAL --profile editor.json --json`.
Include the same `--protect-ranges` file used at edit time. A failing measurement exits nonzero.
```
verify.py FILES_OR_FOLDERS [--quick] [--report verify.md] [--out DIR --keep] [--seconds 6] [--json]
```
Runs the toolchain on the user's own files (phone HDR, GoPro, OBS, Log, Zoom)
and prints a PASS/FAIL table per step (probe, copy cut, accurate cut, fit,
caption, overlay, look, export, loudness, silence, plus `color --to-sdr` for
HDR and `audio --downmix` for >2 channels). Exit code 1 if anything fails.
Each step runs with `--json`, and a failed one keeps its tool's own `kind`,
`reason`, `message` and `exit_code` (`error` is the one-line table cell); a
completed one carries the tool's `verified`. Steps that do not apply are listed
under the file's `skipped` (`quick`, `no_video`, `no_audio`, `not_hdr`,
`not_multichannel`, `input_unreadable`) and as SKIP rows in the report.
`--overwrite` and `--fast` given to verify.py reach every step, so a rerun into the same
`--out` replaces the earlier outputs. The outputs are kept in `--out`, or with `--keep` alone
in a new folder; either is the result's `out_dir` (`null` when they were deleted).
Run this first when a user hands over footage from a device you have not
seen before, and fix or report what fails.
