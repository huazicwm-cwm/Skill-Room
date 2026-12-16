# ffmpeg-skill changelog archive — 4.3.6 to 4.2.0

Verbatim release entries moved out of `kajisho5__ffmpeg-skill/CHANGELOG.md`, newest first. Index and summary: `kajisho5-ffmpeg-skill-changelog-4x.md` in this folder.

## 4.3.6

_Automated release: version and notes generated from pull requests merged since 4.3.5._

### Fixed

- **MCP on Windows: a `tools/call` is answered while the client keeps its pipe open (#664).** From
  3.10.0 the response was written only when the client closed stdin: the tool ran and wrote its
  file, but its process had inherited the server's stdin (the client's JSON-RPC pipe) and did not
  finish exiting while that stayed open. A client that waits for the answer waited for ever. Every
  child this skill starts now gets its own stdin. Reported, traced and fixed in one word by
  @haikal2715.
- **A time given in milliseconds is cut on its frame (#653).** At 30000/1001, `cut.py --start 1.902`
  kept one frame fewer than `--start 1.9019` and `--end 1.902` one more: a boundary rounded to the
  millisecond fell just after its frame. `cut.py` now cuts a start or end on the nearest frame when
  that frame is within half a millisecond; `requested_start` and `requested_end` stay what was
  asked. By @zfareed.
- **Twenty options have their help text (#558).** `--help` showed twenty options of `graphics.py`,
  `join.py`, `look.py`, `multicam.py`, `overlay.py`, `silence.py` and others with nothing after the
  name; each now says what it takes, and a test refuses an option without help. By @zfareed.
- fix: MCP on Windows answers a tool call, a millisecond time is cut on its frame, twenty options have help (#668)

## 4.3.5

_Automated release: version and notes generated from pull requests merged since 4.3.4._

### Fixed

- **`look.py --at` no longer enlarges the frame.** Every frame was written at `--width` (default
  1280): a 720x1280 clip's frame came out 1280x2276, interpolated and over 2 MB. A frame taken to
  inspect is now at most `--width` wide and never wider than the source; contact sheets and
  `--compare` images keep the width asked. Found by a reader's test of 4.2.2.
- fix: look.py --at no longer enlarges the frame (#667)

## 4.3.4

_Automated release: version and notes generated from pull requests merged since 4.3.3._

### Fixed

- **A picture that ends up mostly bars is said (#665).** A 720x1280 clip through
  `export.py --preset youtube` was written as 1920x1080 with the picture a third of the frame,
  `verified: true`, and no word about it; the same for a landscape clip into `reels` and for
  `fit.py --aspect 9:16` with its default `pad`. `diagnostics.warnings` now carries
  `picture_small_in_frame` (the fraction, the source size, the frame) when a solid-colour pad leaves
  the picture less than half of the frame, and the message names `--fit crop` and the presets of
  the other shape. The file written is unchanged. Found by a reader's test of 4.2.2.
- fix: a picture that ends up mostly bars is said (#666)

## 4.3.3

_Automated release: version and notes generated from pull requests merged since 4.3.2._

- fix: leave unestablished fonts-dir selections unresolved (#662)

## 4.3.2

_Automated release: version and notes generated from pull requests merged since 4.3.1._

- fix: an incomplete indexed input fails before its partial output is accepted (#661)

## 4.3.1

_Automated release: version and notes generated from pull requests merged since 4.3.0._

### Fixed

- **FFmpeg 9.1: a tool that writes AAC no longer runs until its time limit (#659).** 9.1 made a new
  coder the AAC encoder's default, and on some sound it never returns: `sync.py --replace-audio`
  with a second file starting 0.1 s or 2.5 s late (mono, 192k) left a 48-byte file on Windows with
  FFmpeg 9.1.0. From 9.1 on, every AAC track is written with the coder that was the default until
  then (`-aac_coder twoloop`, visible in the plan); on older builds the commands are unchanged. A
  command that names a coder keeps it.
- fix: from FFmpeg 9.1 on, AAC is written with the coder that was the default until then (#660)

## 4.3.0

_Automated release: version and notes generated from pull requests merged since 4.2.2._

- **A wrong call is answered with the corrected command.** Where every mistake on the line has one answer, the usage error ends with `try:` and the whole command, ready to copy: `denoise.py --strength strong` gets `--strength high`, `silence.py --threshold -30dB --min-silence 0.8s` gets `--threshold=-30 --min-silence 0.8`, `cut.py --strat 1` gets `--start 1`. Nothing is suggested when a mistake has no single answer.
- **Three things most models asked for.** `proxy.py --height 360` (the width follows), `redact.py --rect 100:40:180:60` (the rectangle in one value) and `metadata.py --chapter 0:00=Intro --chapter 1:30=Main` (chapters without a file). Each came from most of nine models given the same tasks blind.
- `tests/first_try.py` gives a blind call a two-minute clip and real files for the names it invents (`b.mp4`, `music.mp3`, `a.srt`, `logo.png`), so a refusal is about the call. The strongest model's calls that run on the first try read 48 of 126 with it (39 before).
- feat: the corrected command after a wrong call, and three options most models asked for (#656)

## 4.2.2

_Automated release: version and notes generated from pull requests merged since 4.2.1._

- **An output that ffmpeg would split into files of its own naming is refused.** `-o out.m3u8` wrote `out0.ts`, `-o out.mpd` wrote `init-stream0.m4s` and `-o frame%03d.png` wrote `frame001.png` onward; files of those names that already existed were replaced without `--overwrite`, and the tool failed only afterwards (#562). Every tool now refuses such a name before anything runs, dry runs included, as `output_extension_unsupported`. A literal percent in a name (`100%.mp4`) and `look.py`'s single image are written as before. Thanks to @zfareed, whose #568 worked out which names ffmpeg expands.
- Seven range checks that the shared step of 4.1.3 had made unreachable are removed (`straighten --degrees`, `cropdetect --limit`, `overlay --opacity` and `--chromakey-blend`, `stabilize --zoom`, `audio --stereo-widen` and `--denoise-strength`); the answer for a value outside the range is the shared one.
- fix: an output ffmpeg would split into files it names is refused, and seven unreachable range checks go (#655)
- Build(deps): Bump release-drafter/release-drafter/autolabeler (#649)
- Build(deps): Bump release-drafter/release-drafter from 7.10.0 to 7.11.0 (#650)

## 4.2.1

_Automated release: version and notes generated from pull requests merged since 4.2.0._

- **A half frame rounds up in the timeline.** 0.5 s at 25 fps is frame 13 in a timeline, in its EDL and in the output's start timecode, as `decision.py` and FFmpeg count it; Python's `round()` had made it 12 (#638, contributed by @dchaudhari7177 in #644).
- **`render.py --cache DIR --dry-run` leaves the disk alone.** It created the directory and wrote and removed a file named `.writable` there, which deleted a caller's file of that name (contributed by @xunguangzlj-cloud in #561).
- **`join.py --copy` reads the whole stream when the tail was not read.** Some ffprobe builds answer the head interval and stop; the measured span then ended early (#566, contributed by @Ethereal49 in #567).
- fix: three fixes from outside contributors (half-frame rounding, dry-run cache, join span), with their ledger lines (#654)

## 4.2.0

_Automated release: version and notes generated from pull requests merged since 4.1.3._

- **Ten options take the name people reach for.** An angle is `--angle`, a length of time `--duration`, a text size `--font-size`, a strength `--strength`, the fill of a frame `--pad-color`: decided in 4.1.1, and until now a tool that held an older name answered the decided one with a hint. Now it runs: `straighten.py --angle 2` (and `--pad-color`), `freeze.py --duration 2`, `cropdetect.py --duration 5`, `verify.py --duration 6`, `caption.py --font-size 40`, `metadata.py --min-silence 1`, `stabilize.py --strength 6`, `grid.py --audio 0` (and `--pad-color`). The older spellings (`--degrees`, `--hold`, `--seconds`, `--size`, `--silence-min`, `--shakiness`, `--fill-color`, `--audio-from`, `--background`) keep working, and MCP argument names are unchanged. Eight recorded first-try stumbles are now calls that run.
- **Eight more spellings, chosen by measuring.** The same 126 tasks were given blind to nine models, from an 8B open model up; where most of them used the same word for an option a tool already has, that word now runs: `silence.py --padding` and `--min-duration`, `loudness.py --target` and `--true-peak`, `loop.py --count`, `sphere.py --fov`, `broll.py --broll` and `--start`. Calls that ran on the first try went from 33 to 39 of 126 for the strongest model, 22 to 29 for a 26B model and 2 to 6 for an 8B one. A refused number is now named by the spelling that was typed.
- feat: options take the name people reach for, as a second spelling (#652)
- docs: a new basketball take in the showcase and the gallery, and README buttons and badges (#651)

