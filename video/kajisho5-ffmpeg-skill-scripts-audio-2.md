# ffmpeg-skill scripts — audio.py (continued)

Per-tool detail for the kajisho5 ffmpeg-skill. Shared flags, time grammar and verdict thresholds are in `~/workspace/custom-skills/video/kajisho5__ffmpeg-skill/references/scripts.md`.

### audio.py (continued) — EQ, dynamics, tempo, channels, multi-track

Command syntax, voice/denoise, ducking, beds, pan, limiter and gain envelope are in the audio-1 detail file.

`--eq BAND` (repeatable), `--eq-file FILE` and `--eq-max-gain DB` (#804) are a typed parametric EQ: `TYPE:FREQ[:GAIN][:q=Q][:order=1|2]`
with TYPE `peak` (ffmpeg's `equalizer`, Q 1), `lowshelf` / `highshelf` (Q 0.7071) or `highpass` / `lowpass` (-3 dB at FREQ, 2 poles,
`order=1` for one; no gain), e.g. `--eq peak:1000:+3:q=1.0 --eq lowshelf:120:-2 --eq highpass:40`. All are IIR biquads, so the
sound is not delayed and the length is kept (a click at sample 4800 comes out at 4800; a 12 kHz low-pass moves it one sample).
The bands run in the order given, on the main track (not the beds), after `--voice` and before `--gain`, the gate, the
compressor and the limiter, in double precision; `--voice` keeps its own highpass and `--eq` adds to it. Frequency
20 Hz..min(20 kHz, 0.45 x the rate the bands run at: the track's, or `--sample-rate` when lower), gain -24..+24 dB, Q 0.1..20, at
most 31 bands: anything outside is refused before ffmpeg runs (`eq_out_of_range`), as are a band over `--eq-max-gain` (`eq_over_max_gain`,
either sign), an unknown type or option (`eq_band_invalid`), `--eq` with `--eq-file` (`eq_flags`) and `--eq` beside `--track`.
`--eq-file` is JSON: `{"bands": [{"type": "peak", "freq_hz": 1000, "gain_db": 3, "q": 1.0}, ...]}` (the same bands, the same
checks), or a curve `{"grid": "third_octave", "gains_db": {"63": 1.5, "125": 1.0, ...}}` on the `octave` (31.5 Hz..16 kHz) or
`third_octave` (ISO 266, 25 Hz..20 kHz) grid, a centre left out being 0 dB and one the grid lacks `eq_grid_centre`. A curve is
one peaking band per centre (Q 0.8 octave, 2 third-octave) whose gains are solved so that the response averaged over each
band is the gain asked: neighbouring bands overlap, so the gains applied differ from the asked ones (`target_db` beside `gain_db`
in `eq`, `eq_curve.max_fit_error_db` the modelled error left), and a curve that is not smooth needs larger ones (a lone +6 dB
centre takes +16 dB there and -8.7 dB beside it). On pink noise the third-octave and octave bands of the output measured within
0.15 and 0.09 dB of the input's plus the gain asked (`loudness.py --measure-only --bands`). A gain of 0 applies no band: the sound is
bit for bit the input's. `--eq-max-gain` holds a curve's asked and applied gains both. A boost raises the level, and a peak at
full scale in a 16-bit file is a clip: the `eq_peak` step measures the written file and fails with `reason: clipped`; follow a boost
with `loudness.py` for final levels. Result: `eq` (the bands applied), `eq_curve` (a curve only).
The typed dynamics flags speak dB where the filter takes a linear value: a knee
(`--comp-knee`, `--gate-knee`) is 0..18.06 dB, the filters' linear 1..8, default 9.03 dB
(2.82843); the defaults `--help` gives are ffmpeg's own, in the flag's unit (A135).
`--bitrate` is the AAC rate beside a picture (192k) and the rate of a lossy audio output's
codec (`.m4a`/`.aac` 256k, `.mp3` `-q:a 0`, `.ogg` `-q:a 6`, `.opus` 128k when it is not given);
`.wav`, `.aif`/`.aiff` and `.caf` (PCM), and `.flac` and `.mka` (FLAC), refuse it (A143). A `--music-fade-out` on a bed shorter than the output (and
not `--music-loop`ed) ends where the bed ends (A142).
With `--replace`, `--music` or a kept picture the sound is padded with silence or trimmed to the
source's length counted in samples at the track's rate (`apad=whole_len=N,atrim=end_sample=N`),
so it is exact to the sample, not to the millisecond (#478). Sound that starts after the picture
keeps its start and still ends with the picture (a trim on the timestamp follows the count).
A fade-out ends where the output ends, which is `--length-samples` when that is given.
`--tempo FACTOR` (0.1..10) changes the main track's tempo and keeps its pitch: `atempo` stages of
0.5..2.0 whose product is the factor (3 is `atempo=2,atempo=1.5`, 0.3 is `atempo=0.5,atempo=0.6`).
atempo's own output length is close to, not exactly, the input's divided by the factor, so
`--length-samples N` pads with silence or trims the output to exactly N samples per channel at the
track's rate; the result's `length_samples` verification step decodes the written track and counts
them (exact for PCM/FLAC/ALAC, within one codec frame for a lossy codec). Both need an audio output,
or for `--tempo` a `--replace` track beside the picture: the input's own sound beside its
stream-copied picture would drift from it (`fit.py --method speed` retimes both). `timing` reports
`{tempo, atempo, length_samples, sample_rate}`.
`--channel N` keeps channel N of the track (0-based, `pan=mono|c0=cN`, first in the chain) as a
1-channel output, or both sides of a stereo one with `--stereo`; an index past the track's channels
and `--downmix` are refused. `--sample-rate HZ` (1000..768000) resamples the output (`aresample`,
after the mix and the fades; `--length-samples` counts in this rate). Each is read back from the
output by probe as a verification step, `channels` and `sample_rate` (`expected`, `measured`), and
the `audio` block reports `channel` and `sample_rate`.
For a stereo recording with only the right microphone usable, run
`audio.py in.wav --channel 1 --stereo -o recovered.wav`. FFmpeg's equal-power mono-to-stereo
upmix sends the same signal to L and R at 1/√2 of the selected channel's amplitude (about
−3.01 dB per side). Run `loudness.py` after this for final levels.

`--track FILE` (repeatable, #420) writes several audio streams into one file, one per source: the
input's own sound (`--audio-stream N`) first, then the first audio stream of each FILE, after the
input's picture (stream-copied; an audio input writes no picture). Each track is written as it is
(no filter runs): its own channel layout, sample rate and length (nothing is padded or trimmed), as
PCM 24-bit in `.mov` and `.mkv` and AAC (`--bitrate`, default 192k) in `.mp4`. `--track-name NAME`
(alias `--track-title`, as caption.py's) and `--track-lang CODE` (alias `--track-language`) are repeated in the same
order, the input's own sound first; an empty value leaves that track as its source has it. Either
label may also be given with no `--track` at all (#807): it then names the input's own sound alone,
written by the same path, and the refusals beside the labels alone name the label flags, not `--track`.
A language is an ISO 639-2 code of three lowercase letters. `.mov` keeps only the languages QuickTime
has a code for (`eng`, `jpn`, `fra`, `ger`, `chi` ...; `deu` and `zho` read back as none), `.mp4` and `.mkv` keep
any; a name is the title tag in `.mkv` and the handler name in `.mov` and `.mp4`. The result's `tracks`
lists each stream of the written file: `index`, `file` (its source), `title`, `language`,
`channels` and `duration` (the decoder's count, seconds), read back from the output; a
`track_tags` step compares the names and languages asked with the file (`verified` is false when
one was not kept) and the `streams` step counts the audio streams. A track longer than the picture
is kept whole and warned (`track_longer_than_picture`). Refused, with `error.reason`: an output that is
not `.mov`, `.mkv` or `.mp4` (`track_container`; a WAV holds one stream, and FFmpeg's MXF muxer
stores no names or languages and cuts every track to the shortest), a flag that changes the sound
(`track_rebuilds_sound`: run audio.py on each stem first, then add the results), more titles or
languages than tracks (`track_labels`), and a language that is not three letters (`track_language`).
A BWF or multitrack WAV with a start timecode is not written.

