# ffmpeg-skill changelog archive — 3.8.12 to 3.8.10

Verbatim release entries from the 3.15.1–3.8.0 archive (`kajisho5-ffmpeg-skill-changelog-3-15-to-3-8.md` is the index), newest first. Open this file only for a question about these versions; current behaviour is in `kajisho5__ffmpeg-skill/SKILL.md` and its `CHANGELOG.md`.

## 3.8.12
_Automated release: version and notes generated from pull requests merged since 3.8.11._

### Fixed

- **A window or a length on the picture keeps the frame it names** (#470's open items).
  `overlay.py --start/--end`, `graphics.py`'s windows, `broll.py`'s cutaway and `fit.py --method
  trim` without sound wrote a frame's time to the millisecond, which at 30000/1001 is past the
  frame (frame 37 at 1.2345667 s is "1.235"). `broll.py --at 1.2345666 --from 1.2345666
  --duration 1.0343666` put B's frames 39-68 on frames 38-67 and puts 37-67 on 37-67; an
  `overlay.py` window of frames 37-67 is on 37-67, where a 25 fps `--image`/`--video` layer was
  on 36, 38-65 and 67 (overlay's `enable` is evaluated on the layer's frames too, so the window
  is in the layer's x position now) and `--text` on 38-67; `fit.py --method trim --duration
  1.2345666` writes the 37 frames asked, not 38. The bounds sit half a frame from the frames
  they select, so these commands change for windows in whole milliseconds too. An SMPTE time at
  23.976, 29.97, 47.952, 59.94 or 119.88 is counted at the exact N * 1000 / 1001 (`00:00:01:07` was
  1.2345679 s, past frame 37). Not changed: the emoji PNGs `caption.py` and `graphics.py`'s ASS
  route lay over a libass line, and `fit.py --method speed` without sound (38 frames for 37 on
  FFmpeg 6.1.1).
- **A cutaway's sound, `broll.py --audio b`'s mute and `sync.py --trim-second`'s delay are
  placed to the sample.** `--audio b` muted the A-roll
  per 1024-sample audio frame (48128-96255 for 48000-95999) and is evaluated per sample now. A
  cutaway's sound starts with its first frame, the A-roll's first at or after `--at` (`--at 1.001`
  at 25 fps: 1.040 s, where the sound started at 1.001 s and the picture at 1.04 s). `sync.py
  --trim-second --fine-ms 0.25` started the second file's sound at sample 11232 for an offset of
  0.2343 s and starts it at 11246; at the default `--fine-ms 1` without `--fix-drift` the command
  is unchanged. `fit.py --method speed`'s retimed sound keeps the length `atempo` gives it (some
  milliseconds off the target): padding it to the sample did not end on FFmpeg 8.0.1.
- **`pad.py --start` and `freeze.py --at 0 --mode insert` delay the sound by the frames put ahead
  of the picture.** The picture is padded by whole frames: `--start 0.23425` at 25 fps is 6
  frames (0.240 s), and the sound was delayed by 0.23425 s, 5.75 ms ahead of its picture; it is
  delayed by 0.240 s now (`--start 0.05` at 30 fps: 0.0667 s for 0.050 s). The silence after a
  clip is unchanged.
- **`loop.py` fills the gap a sound that outlasts the picture leaves before each repeat on the
  clip's own rate.** On FFmpeg 6.1.1 the next repeat's first frame was shown twice, from a frame
  before its sound; the graph now repeats the last frame and puts each repeat's frames on the
  grid once, so the frames written no longer depend on FFmpeg's default frame-rate handling
  (7.1 and 8 held the last frame instead; not measured locally). A clip without that gap writes
  the command it did.

All of it measured on FFmpeg 6.1.1 only (docs/design-decisions.md, "After 3.8.11").
- fix: a window, a start or a length lands on the frame or the sample it names (#514)

## 3.8.11
_Automated release: version and notes generated from pull requests merged since 3.8.10._

### Fixed

- **Compositing and time tools** (#460: A168, A169, A170, A173, A174, A177, A178, A179, A180).
  `loop.py --crossfade` put a picture that starts 0.2 s after its sound 200 ms behind it in every
  repeat; both streams are now shifted by the picture's start. `background.py --angle` outside
  0-90 failed as `kind: ffmpeg`, and inside it the far end of the gradient was a seeded random
  point; C1 now sits on the corner the direction starts from and C2 on the opposite one, at any
  angle (the picture at 0 and 90 changes too). `redact.py` blur/pixelate at an odd `--x`/`--y`
  left the rectangle's last column and row as they were and changed one outside it; `crop.py` cut
  one pixel left of / above an odd position. An MP4/MOV's chapter text track was copied as a stray
  data track holding the old titles by `metadata.py` (also `--clear-chapters`), `color.py
  --retag`/`--strip-dovi`, export's data ladder and the tools that keep subtitle/data streams
  through `run_keeping_subtitles`; the muxer's own chapter track is now the only one. `reverse.py`'s `memory_heavy` warning is
  keyed on the decoded frames (size, chroma, depth, count; the estimate `loop.py --boomerang`
  uses) instead of a length over 60 s. A `graphics.py --template sticker` at a bottom position
  dropped into place on the drawtext route; it rises, as on the ASS route. `grid.py` labels keep
  an apostrophe and a percent sign. `broll.py` judges cutaway overlap by time, so windows given
  out of order are no longer refused as overlapping. `freeze.py` holding the last frame (no
  `--at`) keeps the subtitle track, as `--mode extend` does.
- **Edge-case inputs** (#461: A234, A235, A238, A255, A256, A258). `reverse.py` on a variable
  frame rate wrote 51 frames for 49 that ran 81 ms past its sound; the graph now closes on the
  rate the output is written at. `straighten.py --fit crop` wrote 1920x1080 as 1918x1078 (and a
  SAR such as 6112:6111); it writes the displayed size, even, with square pixels. Matroska
  attachments (a subtitle track's fonts) are kept into `.mkv`/`.mka`/`.mks` by the tools that keep
  subtitles (`run_keeping_subtitles`, `export.py` including `--preset copy`, `caption.py --mode
  mux`, `color.py`'s re-encoding retag); `source_carry` gains `attachments` and `video_streams` (a
  second playable picture the tool left out), both with the `source_items_dropped` warning when
  dropped. `render.py`'s result carries `source_carry` for a project whose clips are one file with
  no other picture or sound source. README and the contract's `commands` description say that a
  line naming a file the tool removed at exit (a concat list, an ffmetadata file, ...) cannot be
  run again as printed.
- fix: compositing, time and edge-input findings of the audit (#460, #461) (#513)

## 3.8.10
_Automated release: version and notes generated from pull requests merged since 3.8.9._

### Fixed

- **Captions and text drawing: the thirteen open items of audit #457, and #505.**
  - Gurmukhi, Gujarati, Telugu, Kannada, Malayalam, Sinhala, Khmer and Myanmar text is detected
    (A65). It was read as Latin, so `caption.py`, `graphics.py` and `overlay.py --text` drew it in
    the Latin font and reported the run verified; now a font that covers the script is picked (or
    the job is refused when none is installed), `graphics.py` renders it through libass, and
    `overlay.py --text` refuses it as it refuses Devanagari. A `grid.py` label in one of them is
    drawn with a font that covers it (by drawtext, unshaped, as a Thai label is). `doctor --json`
    lists the eight under `fonts.scripts`.
  - `--wrap phrase` treats the fullwidth `，；：．` as the kinsoku table treats `、` and `。` (A54: a
    line opened with `，`). Its first fill no longer breaks before one of those characters (or after
    an opening bracket), and the orphan and weak-line passes no longer move one down to open a
    line: both happened in cues of three or more lines and in the pieces of a cue split past
    `--max-lines`. A break after `，；：` is preferred, as after `、`. Where no allowed break fits
    (a bracketed run wider than the line, a line of about 3 em, two such characters in a row) a
    forbidden one is still taken. `--wrap measured` is unchanged. `graphics.py`'s wrapped titles
    go through the same wrap and get the same fix.
  - `caption.py`: an emoji PNG in a left- or right-aligned caption is placed from the Style's side
    margins, not `--margin` (A62): on the left it covered the first words.
  - `--karaoke` with usable word timings that match the cue's word count waits for the first word (A59) instead of leading the
    speech by the cue's opening silence, and `--offset` moves the word timings with the cues
    (#505): `--offset 0.05` had cut the first word short and `0.2` dropped the timings for an even
    split.
  - `--animate slide` ends where the line is drawn without it, for every `--position`, a cue's
    `{\anN}` and a platform's side margins (A56); it always ended at the bottom centre.
  - `--karaoke-style word` with `--animate`: the caption fades out at the cue's end, not at the
    end of the first word, and a slide or a pop carries on across the word events instead of
    jumping (A57).
  - The size fit measures against the `--karaoke-style word` budget (A58), so a cue reported as
    fitting is not split.
  - `--mode mux` adds a soft subtitle track without wrapping or splitting it at the burn-in size
    (A55; one cue on a 360x640 video became three); a `--max-lines` other than the default 2, or `--wrap measured`,
    with `--mode mux` is refused (the default is accepted and has no effect there).
  - The emoji placeholder no longer resets the line's own overrides for the text after an emoji
    (A69): the pop animation, a per-cue size and a cue's italics, bold and colour now carry past
    it (`caption.py` and `graphics.py`'s ASS route).
  - `doctor --json` `fonts.emoji.mode` is `mono` when libass draws an emoji glyph and no colour
    emoji family is installed (A64); it said `none`, and a `caption.py --emoji auto` run left the
    emoji out of the text.
  - `font_used.file` under `caption.py --bold` names the face fontconfig matches for the family at
    bold weight (A70), on Linux and macOS, where the face is resolved through fontconfig; it named
    the regular face. With `--ass`, or `--fonts-dir` and no script font, it stays `null`.
  - In a burn, `--language` is the script and wrap hint only (A71): `--language ja_JP` was refused
    as `--srt: 'ja_JP' is not a language code`; the wrap now reads `ja_JP` as `ja`, as the font
    pick already did. With `--mode mux` the refusal names `--language`,
    and a `--text`/`--transcribe` track's tag is checked as an `--srt` one is.
  - An SRT burn draws text in braces (A68): ffmpeg's SRT reader hands `{curly}` to libass as an
    override block, which draws nothing, while the result said `text_unchanged: true`. Such cues
    are drawn through the generated ASS, braces included, and a note says so; `{\...}` blocks on
    their own are left to ffmpeg's reader as before.
- fix: captions and text drawing, the open items of audit #457, and #505 (#511)
