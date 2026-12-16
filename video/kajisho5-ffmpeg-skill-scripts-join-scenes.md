# ffmpeg-skill scripts — join and scenes

Per-tool detail for the kajisho5 ffmpeg-skill. Shared flags, time grammar and verdict thresholds are in `~/workspace/custom-skills/video/kajisho5__ffmpeg-skill/references/scripts.md`.

### join.py — concatenate with transitions
```
join.py CLIP1 CLIP2 [...] [--transition none|fade|dissolve|wipeleft|slideleft|fadeblack|fadewhite|circleopen]
        [--duration 0.5] [--width W --height H] [--fps N] [--fit pad|crop] [-o OUT]
join.py CLIP1 CLIP2 [...] --copy --transition none [-o OUT]
join.py CLIP1 CLIP2 [...] --transition none --audio-lead S | --audio-lag S [-o OUT]
join.py --list parts.txt [--on-missing fail|skip] [--on-silent warn|fail|skip] [--allow-silent N[,N]] [--silence-threshold -50] [...]
```
The default is `--transition none` (after 4.17.0, #681): the clips play end to end and the join is their
summed length (`expected_duration`). A crossfade is asked for by name, `--transition fade` (or
`dissolve`, `fadeblack`, ...), with `--duration` its length (default 0.5 s); `--duration` with no
`--transition` is refused (`kind: input`) rather than ignored, and with `--transition none`
named it is ignored, a non-zero value named in the result's `notes`. Up to 4.17.0 the default was a 0.5 s
`fade`, so a call with no `--transition` now writes a longer file: pass `--transition fade` for
the old output.
A still picture among the clips is refused (`kind: input`), with any `--transition` and `--copy`:
it has no length to place, and `insert.py` makes a clip of it.
`--audio-lead S` (J-cut) and `--audio-lag S` (L-cut) move each clip's sound against its picture at
every boundary, sync kept: lead = the next clip's sound starts S before its picture (picture from
S into the next clip, sound without the previous clip's last S); lag = the previous clip's sound runs
S past the picture change. S is whole frames of the output rate; the joined length is the clips'
sum less S per boundary (`expected_duration`), and the result carries `audio_lead_seconds` /
`audio_lag_seconds`. Refused (`error.reason`): with a transition (`audio_cut_transition`), with
`--copy` (`audio_cut_copy`), both together (`audio_cut_both_flags`), S under one frame or not
shorter than a clip (`audio_cut_too_long`); an audio-only join has no picture to move against.
`--copy --transition none` (2.24) joins by stream copy (the concat demuxer, `-c copy`), no
re-encode, for clips that already match: the first video and first audio stream of every clip must
have the same codec, profile, size, pixel format, frame rate, time base, sample aspect, colour
tags (matrix, range, transfer, primaries), sample rate and channels (cover art is not the video
stream) (and the same codec configuration), no clip may hide frames
before its start with an edit list, every clip must lay out its streams as the first one does
(count and order, cover art included: the concat demuxer maps by position), and in each clip
picture and sound must start, and end (start plus length), within 50 ms of each other (the demuxer starts the next clip where this one's container ends, so the shorter
stream would leave that gap). Anything else is refused before ffmpeg runs (`kind: input`,
`reason: join_copy_mismatch`, `details.clips: [{index?, path, differs}]` naming what differs).
For AAC in MP4/MOV/M4V output, the preflight also measures the leading samples to skip
on each clip after the first. A copy join can retain that padding at the seams. When the
marked padding totals more than 50 ms, the copy is refused and `details.aac_priming_ms`
reports the total. Drop `--copy` to decode each clip before joining independently encoded AAC.
The join is written beside the output and measured before it is renamed into place: its video
packet count must equal the clips' total and its video length their summed length. `mode` is
`copy`. `--copy` does not take `--width`, `--height`, `--fps`, `--sample-rate`, `--channels` or a transition, and an
audio-only join (which resamples every clip to one format) is refused with it.
`--list FILE` (2.2) reads the clips from a file, one per line in order, paths relative to the
file (blank lines and `#` comments ignored; ffmpeg's `file 'x.wav'` lines and the `ffconcat version` header accepted,
any other concat directive -- `inpoint`, `outpoint`, `duration`, the argument-free `stream` -- refused, since join.py
applies none, unless the line names a file that is there), for the
segments a TTS or render step wrote. Every input -- listed or given as arguments -- is checked
before anything runs: missing, empty (0 bytes) or unreadable as media. By default all of them
are named in one refusal (`kind: input`, `problems: [{index, path, reason}]`, nothing encoded);
`--on-missing skip` joins the usable ones and reports the rest under `skipped` (always present,
`[]` when nothing was). A list with no entries is refused as such, and a skip that leaves fewer
than two inputs is refused rather than "joining" one file. Under `--dry-run` an input that does
not exist yet is an earlier step's output, with either `--on-missing`: it stays in the plan and
is named under `pending: [{index, path}]` and in `notes` (never `skipped`). Its extension stands
in for its streams (any audio extension the skill reads, `.aiff` and `.caf` included: no
picture), so a pending `.mp4` next to measured audio is refused as the mix a real run would
refuse; `expected_duration` is null while any input is pending, and `notes` names the planned
frame, rate or xfade offsets that rest on a pending input's unmeasured placeholder.
Every existing input with an audio stream is also measured (one volumedetect pass, skipped under `--dry-run`): a peak at or below `--silence-threshold` (default -50 dBFS) is silent, the trace of a TTS
call that wrote a valid but empty file. `--on-silent warn` (default) joins it and names it under
`silent: [{index, path, peak_db, at, end}]` (`at`/`end`: where it sits in the output, seconds)
and in `notes`; `fail` refuses it in the same `kind: input` document (`silent (peak -91.0 dBFS)`);
`skip` leaves it out under `skipped`. A pause that is meant to be silent: `--allow-silent 3,7`
(1-based) joins those inputs whatever `--on-silent` says and lists them with `intended: true`,
no warning. A clip without an audio stream is never silent.
Two warnings never refuse or change the command: `short_segments: [{index, path, duration}]`
names a clip shorter than 2 frames at the join's fps (audio-only: 0.05 s), and
`duplicates: [{path, indices}]` a path listed more than once (a repeat can be intended); both
are always present (`[]` when none) and noted.
Normalises every clip to one frame size, fps, `yuv420p`, 48 kHz and one
channel layout (the widest clip's -- a 5.1 clip keeps 5.1 -- or `--channels`;
silent track generated for clips without audio), then chains `xfade` +
`acrossfade` (or `concat` for `--transition none`). Every clip has one length for picture and sound
-- the video stream's, or the audio's when it runs more than a frame longer --
and the shorter stream is padded (silence / last frame held), so every clip's
sound stays with its picture and a plain cut leaves no hole in the video. Output length = sum of clip lengths −
transition × (n−1); `verified` checks the output's video-stream length against it. With a
transition, clips must be longer than 2 × the transition. `--transition none` (the default) is a plain cut.
A subtitle/data track in the source is not carried into the retimed/concatenated
output; the result says so with `dropped_non_av_streams: true`.

### scenes.py — scene changes and highlight candidates
```
scenes.py INPUT [--threshold 10] [--min-scene 1] [--highlights N [--target SECONDS] [--max-scene 15] [--edl picks.txt]] [--sheet scenes.png] [--json]
scenes.py INPUT --beats [--beat-step 0.01] [--beat-range 60-200] [--min-confidence 0.5] [--json]   # INPUT may be audio-only
scenes.py INPUT [--shots] [--audio-peaks] [--speech] [--json]
scenes.py INPUT --find "TEXT" --words words.json [--nth N] [--json]   # when it is said (#692)
```
Lists scenes with audio energy, the loudest moments, and (with
`--highlights`) proposes N ranges that add up to `--target` seconds, biased to
the loudest window of each scene; each range lies inside its scene (it starts at the cut or on
the 0.5 s grid after it, to the hundredth rounded inward). Review the sheet + JSON, adjust the EDL, then
`cut.py --segments`. Cut detection is a one-frame spike test (benchmark on
hard cuts between real single takes: precision 0.95, recall 1.00 at the default
threshold; raise `--threshold` to 12 for 0.98 precision at 0.94 recall).
Dissolves and very slow fades are not cuts and will be missed. Highlights are
a proposal engine, not a judgement of content: tell the user what it picked
and why (energy, scene length).

**`--find TEXT --words FILE` (#692)** answers when a word or phrase is said, from the same words
file `cut.py --words` reads (a whisper JSON with word timings; a word without one refuses the file,
`kind: input`, as `cut.py` does). Nothing else runs: no scene detection, and `--highlights`, `--edl`,
`--target`, `--sheet`, `--beats`, `--shots`, `--audio-peaks` and `--speech` are refused alongside it.
The result's `find` is `{text, words_file, count, nth, matches}`; each match is `{text, start, end,
confidence, words}`, where `start`/`end` are the words' own times, `confidence` is the lowest of their
`probability` values (`null` when a word has none) and `words: [first, last]` are the indices
`cut.py --words FILE --word-segments FIRST-LAST` takes. Case, punctuation (an apostrophe or hyphen
inside a word stays) and full/half width are set aside; a phrase matches consecutive whole words whose
letters, joined, are its letters, so `sale` is not found in `sales`, and in a script without spaces a
token-split word is found from its tokens (and, with nothing to mark where a word ends there, a
token that begins a longer word is found too). Matches do not overlap. `--nth N` keeps the N-th (1 is the
first); `count` still says how many there were. Not said is an answer: `status: completed`,
`matches: []` and a `notes` line. Turning "right after X" into a cut point is the caller's (`end`).
"Where X is shown" has no search here: look with `look.py --tiles`.

**`--beats` (1.17)** measures the music's beat grid and reports it:

```json
"beats": [0.0, 0.5, 1.0, ...],            // 25 of them over a 12 s click track
"beat_grid": {"tempo_bpm": 120.0, "interval": 0.5, "confidence": 0.997,
              "supported_beats": [0.0, 0.5, 1.0, ...],   // the 24 an onset marks
              "phase": 0.0, "onsets": 24, "supported": 24, "unsupported": 1,
              "method": "rms-flux-autocorrelation", "step_s": 0.01,
              "range_bpm": [60, 200], "usable": true}
```

Method: onset strength as the half-wave-rectified first difference of
`log(envelope)`, peaks above `median + 1.5·MAD` over a ±1 s window with a 60 ms
refractory gap, tempo from the autocorrelation of the onset signal inside
`--beat-range` with its half and double checked, phase chosen to catch the most
onset strength. `confidence` is half how far the winning lag stands above the
other lags (in standard deviations) and half the fraction of onsets that land
on the grid. With `--beats` the file is decoded once, at 22050 Hz, and the
`supported + unsupported == len(beats)` always, and `supported_beats` is that
supported subset — the list `cut.py --snap beats` moves onto.

**Audio-only input and timing (after 3.2.0).** INPUT may be a WAV, FLAC, MP3 or any
file with no video stream: no scene detection runs, the file is one scene from 0 to
its duration, and the document carries `"audio_only": true`. `--beats`,
`--audio-peaks`, `--speech` and `--highlights` measure the sound; `--sheet` and
`--shots` need a picture and are refused (`kind: input`). Three things set how close
the grid is to the music, each of which was off by tens of ms before:
`beat_grid.step_s` is the envelope's real step (220 samples at 22050 Hz = 9.977 ms
for `--beat-step 0.01`; timing it as 10 ms stretched every time by 0.23 %, 68 ms over
30 s); the tempo and phase are refitted by weighted least squares to the strongest
onset at each grid point, so a tempo between two envelope steps (90 BPM = 0.6667 s)
is not rounded to one (0.67 s, 3.3 ms a beat); and each onset is placed on the
decoded samples (`onset_refinement: "pcm-window-ratio"`) instead of at the start of
its 10 ms block. A grid point within 10 ms before 0 s is the beat at `0.0`; one further before is not reported (it would make `0.0` a snap target the grid does not mark). Measured on
synthetic click tracks at 90 and 120 BPM (first click at 0, 0.137 and 0.25 s): every
beat within 1 ms on WAV/FLAC, 9 ms on MP3 (the encoder's pre-echo), 6 ms through AAC;
the test holds every click to 20 ms.

With `--beats` the file is decoded once, at 22050 Hz, and the 0.5 s scene
envelope is derived from that same pass rather than from a second 8 kHz decode.
One consequence worth knowing: `scenes.py X --json` and `scenes.py X --beats
--json` report very slightly different `audio_rms`/`audio_peak` figures for the
same file, because the two envelopes are built from PCM at different rates. The
scene boundaries and their ranking are unaffected; only the fourth decimal of
the level moves. `--beats` also holds ~2.75x the samples in memory, which is
worth knowing on a feature-length input.

**A beat grid is a measurement of the music's periodicity, not of where a cut
belongs.** A low confidence means the audio has no steady pulse — speech,
ambience, rubato — and the skill will not snap to a grid it cannot measure.
`scenes.py` is the analysis tool, so it *reports* a weak measurement
(`usable: false`) rather than refusing it; refusing belongs to the tools that
would change a file on the strength of it (`cut.py --snap beats`). `--edl` with
`--beats` is unchanged: beats are never written as an EDL, because a beat is
not a cut. No audio stream is a `kind: input` refusal.

**`--shots`, `--audio-peaks`, `--speech` (1.18)** are three independent
measurements that combine with each other and with `--beats`/`--highlights`:

- `--shots` labels each already-detected scene `static`/`pan`/`motion` by a
  lightweight block-matching optical-flow proxy (frames decoded at 4 fps,
  48x27, no external dependency), reporting `shots: [{start, end, label,
  flow_magnitude}]`. A shot too short to sample two frames is `static` with
  `flow_magnitude: 0` — there is nothing to measure motion between. A proxy,
  the same spirit as `--rank-by`: it reports what a coarse block match saw,
  not what is interesting about the shot.
- `--audio-peaks` reports loudness peaks as measured dBFS: `audio_peaks_db:
  [{time, level}]`. This is a new key, kept separate from the pre-existing
  (always-on) `audio_peaks` list, whose entries are an unrelated unitless RMS
  figure used for `--highlights` scoring — a different unit needed a
  different key so `audio_peaks`'s meaning does not change underneath a
  caller reading it since 1.0.
- `--speech` reports a per-second zero-crossing-rate ratio,
  `speech: [{time, speech_music_ratio}]` — speech's rapid consonant
  transients raise the zero-crossing rate; sustained tones (music, room
  tone) cross zero at a steadier rate. `1.0` means "typical for this file's
  own median," not an absolute threshold. This is a measured number, not a
  speech/music classification — nothing here decides which stretch is which.
