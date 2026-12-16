# ffmpeg-skill changelog archive — 0.16.15 to 0.16.2

Verbatim release entries from the 0.x archive (`kajisho5-ffmpeg-skill-changelog-0x.md` is the index), newest first. Open this file only for a question about these versions; current behaviour is in `kajisho5__ffmpeg-skill/SKILL.md` and its `CHANGELOG.md`.

## 0.16.15

_Automated release: version and notes generated from pull requests merged since 0.16.14._

- build(deps): bump actions/setup-python from 5 to 7 (#131)

## 0.16.14

_Automated release: version and notes generated from pull requests merged since 0.16.13._

- Add Dependabot, CodeQL, PR-labeling, CI concurrency, and more (#130)

## 0.16.13

_Automated release: version and notes generated from pull requests merged since 0.16.12._

- Auto-bump the release version too, not just tag/release/npm publish (#129)

## 0.16.12 — verify the fully-automated release pipeline end to end

No functional code changes. `.github/workflows/release.yml` was rewritten to
auto-create the git tag, GitHub Release, and npm publish on every push to
`main` that bumps `package.json`'s version, but the first real run of it
(for 0.16.11) never got an npm publish to succeed: the `NPM_TOKEN` secret
wasn't valid yet, and once the tag existed the workflow's own guard
prevented a clean re-attempt under the same version. This bump exists
solely to give the pipeline a fresh, untagged version to run against so
the whole chain — tag, GitHub Release, and npm publish — can be verified
working in one pass.

## 0.16.11 — fix a contract/reality mismatch on AAC, three batch.py/render.py reliability bugs, and a non-atomic installer

Continuing the same external audit report's architecture/data-integrity/reliability findings:

- `_contract.py` declared `encoder:aac` unconditionally `required` for `audio.py`,
  `loudness.py` and `join.py`, but all three pick their audio codec from the output
  extension via `audio_codec_for()` (falling back to AAC only when the extension
  isn't otherwise covered) -- so `doctor` reported these tools entirely unusable
  on an ffmpeg build without an AAC encoder, even though they can still produce
  e.g. a `.flac` output with no AAC involved at all. Moved to `optional` with a
  `when`, matching the pattern `cut.py`/`silence.py` already used; `join.py`'s
  `libx264` requirement was similarly conditioned on joining video inputs.
  `export.py`'s AAC `when` also named "any preset except gif", though `prores`
  (`pcm_s16le`) and `copy` (stream copy) don't use AAC either -- corrected.
- `batch.py`'s `--recipe` project mode (`{"project": "p.json", "clip_key": N}`)
  computed its cache key by hashing only that small outer dict, never the
  referenced project file's own content -- so editing `p.json` (an export preset
  swapped from `copy` to a real re-encode, captions text, anything) without
  touching the recipe file itself left the cache key unchanged, and the stale
  cached output was silently served for the new settings. Fixed by folding the
  referenced file's content into the key.
- `batch.py`'s cache file was written with a plain `write_text()`, not atomic --
  a process killed mid-write left a truncated file that the next run's
  `json.loads()` treats as corrupt and silently discards, losing every prior
  cache entry, not just the interrupted one. Fixed via a sibling temp file +
  `os.replace()`.
- `render.py`'s default work directory name came only from the output path (e.g.
  `final_work`), with no PID or timestamp -- two concurrent `render.py` runs
  targeting the same output (a `batch.py` "project" recipe processing several
  files in parallel, or simply two runs by mistake) shared the same work
  directory and clobbered each other's same-named intermediates mid-run. Fixed
  by suffixing the auto-derived default with this process's PID (an explicit
  `--work` is left as given, since the caller asked for that exact path).
- `bin/install.js` deleted an existing install (`rmSync`) before copying the new
  one in -- normal install, not just `--uninstall`. A process killed partway
  through the copy (Ctrl-C, disk full, a permission error) left the target
  either empty or half-populated, destroying a working previous install for
  nothing worse than an interrupted upgrade. Confirmed live: a simulated crash
  mid-copy left the target directory completely empty, an existing marker file
  gone. Fixed by copying into a scratch directory next to the real target first,
  then swapping it into place with a single rename.

## 0.16.10 — fix batch.py arbitrary script execution, and four fit/background/caption/freeze correctness bugs

- **Security:** `batch.py`'s recipe `steps` named the script to run for each
  step as a plain, untrusted string from `batch.json` (`run_step()` built
  `HERE / argv[0]`). `pathlib`'s `/` operator silently ignores the left side
  when the right side is itself an absolute path, and does nothing to stop a
  `../` traversal either -- so a `batch.json` the caller didn't author
  themselves (a template, a shared config, anything from outside) could name
  any Python file on disk (absolute path or `../` traversal) and have it
  executed with the caller's own privileges, once per matching media file.
  Confirmed with a live repro: a recipe step of `["/tmp/evil.py"]` executed
  and wrote a file outside the project. Fixed by validating each step's
  script name against the real, non-underscore-prefixed scripts in
  `scripts/` before running it.
- `fit.py` with only `--aspect` given (no `--width`/`--height`) bounded a
  narrower/taller target by the source's *width* instead of its height --
  a 1280x720 source asked for `--aspect 9:16` came out 1280x2276, a ~3.16x
  unrequested upscale, in both `--fit pad` and `--fit crop`. Fixed by
  bounding by whichever of the source's dimensions the new aspect actually
  needs, so the output never exceeds the source's own resolution.
- `background.py --gradient` used ffmpeg's `gradients` source filter without
  pinning its `speed` option, which defaults to `0.01` -- a slow rotation
  applied every frame. A "static" background (per this tool's own purpose:
  a title card, a placeholder behind a logo) silently drifted frame to
  frame instead of staying put, breaking the `bit_exact`/`deterministic`
  contract `_contract.py` declares for this tool. Confirmed live: the same
  pixel read a different value one second into a three-second clip. Fixed
  by pinning `speed` near the filter's own enforced floor (`1e-05`; `0`
  itself is refused) and `seed` to a fixed value.
- `caption.py`'s cue parser could match a line's `-->`/text structure while
  one of its two timestamps still failed to parse (e.g. a malformed
  `00:00:03.15.999`); the fallback then used the *entire raw line*,
  broken timestamp included, as the caption text instead of the text
  already captured after the arrow. Fixed to fall back to just the parsed
  text.
- `freeze.py`'s mid-clip freeze rounds the video hold to a whole number of
  frames (`n = round(hold * fps)`) but padded the audio by the raw,
  unrounded `--hold` value -- up to half a frame off from what the video
  actually holds for, a permanent A/V drift from that point on. Fixed by
  padding audio by the same frame-rounded duration the video gets.
- `cut.py` passed `--start`/`--end` straight to `parse_time()` with no sign
  check, unlike `freeze.py`/`background.py`, which already refuse negative
  durations -- a negative value reached ffmpeg's `-ss` as `-5.000000`
  instead of being refused with a clear error naming the flag. Fixed by
  refusing negative `--start`/`--end` up front.

## 0.16.9 — fix the MCP server crashing on a non-object JSON-RPC line

`mcp/server.py`'s stdio loop parsed each line with `json.loads()`, which
accepts any valid JSON value, not just an object -- a bare `42`, `null`,
`true` or `[1,2,3]` line parses without error. The very next check,
`"id" not in req`, then raised an uncaught `TypeError` for a non-dict
`req` (an int/bool/None isn't iterable the way `in` needs). That check
sat outside the `try/except` wrapping `handle()`, so the exception
propagated out of the stdin loop and killed the entire stdio server
process -- not just that one malformed line, but every other in-flight
and future tool call in the session along with it. Fixed by skipping any
parsed JSON value that isn't a dict before the `"id" not in req` check.

## 0.16.7 — fix a silently-dropped render.py fit height and a multicam.py drift-trim ordering bug

- `render.py`'s single-clip fit path only ever inherited `width`/`fps` from
  `project.frame` (never `height`), and the flag-forwarding list that turns
  `project.fit`'s own keys into `fit.py` argv had no entry for `height` at
  all. A `project.json` specifying `"fit": {"height": N}` alone built an
  empty `fit.py` argv and crashed with "nothing to do"; combined with
  another `fit` key (e.g. `duration`), `height` silently never reached
  `fit.py` and the output's height was left unchanged with no error. Fixed
  by adding the missing `frame.get("height")` inheritance and the
  `("height", "--height")` forwarding entry, matching the multi-clip `join`
  path, which already handled `height` correctly.
- `multicam.py --fix-drift` computed its audio trim start (`a_start`) in
  the source's own pre-correction time axis, but applied it via `atrim=
  start=` *after* the `asetrate`/`aresample` drift-correction filters had
  already rescaled that axis in the same filter chain -- so the trim
  landed on the wrong point once the timeline had been stretched or
  compressed by the drift ratio. `sync.py` already avoids this by seeking
  with `-ss` (an input-level operation) before its own drift filters;
  `multicam.py` now applies `atrim=start=`/`asetpts` before `asetrate`/
  `aresample` in the filter chain to match.

## 0.16.5 — fix silence.py breaking on audio-only WAV, unvalidated --fps, and a LUT-strength inversion in color.py

A deep line-by-line pass over the most-used editing tools:

- `silence.py` unconditionally appended `aac_args()` (`-c:a aac`) to its
  final ffmpeg command regardless of the output container. AAC cannot be
  muxed into a `.wav` file, so silence removal crashed outright on any
  audio-only WAV input or `-o out.wav` target -- a very ordinary case
  (podcasts, voice memos) the existing test suite happened to only cover
  with `.m4a` (where AAC is always valid, masking the bug). Fixed by
  picking the codec from the output extension via `audio_codec_for()`,
  the same helper every sibling script already uses, and by adding `-vn`
  when the output is audio-only but the input has video.
- `--fps` flowed straight into `cfr_args()` / a
  `fps or source_fps or 30.0` fallback in `crop.py`, `denoise.py`,
  `redact.py`, `sphere.py`, `straighten.py`, `join.py` and `multicam.py`
  without ever being validated. `0` is falsy in Python, so `--fps 0` was
  silently discarded and fell back to the source's own fps instead of
  erroring; a negative value passed straight through to ffmpeg's `-r`/
  `fps=` filter option, which rejects it with an unhelpful crash instead
  of a clear message naming `--fps`. Fixed by refusing `--fps <= 0` up
  front in all seven scripts, matching the guard `fit.py`/`proxy.py`/
  `background.py`/`grid.py`/`insert.py`/`sequence.py` already had.
- `color.py --lut-strength` (documented "blend LUT result with the
  original, 0..1") only branched into its blend logic for the *open*
  interval `(0, 1)` -- so `--lut-strength 0`, meant to mean "no LUT at
  all", instead fell into the "apply at full strength" fallback and
  silently graded the picture at 100%, the opposite of what was asked.
  Any out-of-range value (`2.5`, `-1`) did the same instead of being
  refused. Fixed by validating the range up front and handling `0`
  explicitly as "leave the picture untouched."
- `verify.py` built every file's output prefix from only its basename
  (`stem = outdir / f.stem`), so two files with the same name from
  different folders -- ordinary for real footage pulled from multiple
  cameras/SD cards -- resolved to the identical output prefix; with
  `--keep`, the file processed second silently overwrote the first one's
  finished output, with the report still showing PASS for both and no
  collision ever flagged. Same bug class as 0.16.4's `batch.py` fix.
  Fixed by disambiguating every colliding stem with a stable per-
  collision index before any file is processed.

## 0.16.4 — fix a silent false-PASS in check.py, an infinite loop in multicam.py, and a silent output collision in batch.py

Three unrelated bugs found in a wider audit past `caption.py`:

- `check.py`: `measure_loudness()` returns `{}` when ffmpeg's `loudnorm` JSON
  doesn't parse out of stderr (unexpected/garbled output). `main()` only
  appended the `loudness`/`true peak` rows when that measurement succeeded,
  so a failed measurement made those rows vanish entirely -- not FAIL, not
  WARN, just absent -- while `check.py` still reported an overall PASS for
  a platform with a loudness requirement it never actually verified. Fixed
  by reporting `WARN` (could not measure) instead of dropping the rows: a
  silent false PASS is worse than visible noise on a compliance tool.
- `multicam.py`: `--auto` alternates cameras with
  `while t < ref_dur: ... t += args.auto`, gated by `elif args.auto:` --
  which is only false for exactly `0`, so a negative value passed the
  check and entered the loop with `t` decreasing every iteration, hanging
  forever instead of erroring on invalid input. Fixed by refusing
  `--auto <= 0` up front.
- `batch.py`: a recipe's default output extension falls back to each
  source's own extension, so files that only differ by extension don't
  collide -- but a recipe with a fixed `"ext"` (e.g. converting a folder
  of mixed `.mp4`/`.mov` masters to one format) makes two sources with the
  same stem (`clip.mp4` and `clip.mov`) resolve to the identical final
  path (`clip_out.mp4`). `process()` had no collision detection, so the
  file processed later in sorted order silently overwrote the earlier
  one's finished output, with the cache still recording both entries as
  `"ok": true`. Fixed with a pre-flight collision check across the whole
  batch, refusing before any file is processed rather than after data is
  already lost.

## 0.16.3 — fix two more caption.py delimiter bugs: ASS override injection, SRT blank-line split

Following on from 0.16.2's `--font` fix, a closer look at `caption.py` found
two more places where user-controlled cue text (from `--text`, an SRT
file, or ASR transcription) flows raw into a delimited text format:

- ASS `Dialogue:` text treats a literal `{...}` as an override block --
  real style/animation commands (`\pos`, `\fscx`, `\t`, ...), not literal
  characters. Cue text containing braces was interpreted as those
  commands instead of read out, letting a caption reposition, rescale,
  or recolor itself or later text. Fixed by dropping `{`/`}` from cue
  text before writing the ASS `Dialogue:` line (also closes the same gap
  in the karaoke word-by-word path, which built its `{\kf..}` tags from
  the same unsanitised text).
- `write_srt()` wrote cue text raw. `parse_text_cues()` turns a bare `|`
  into a newline (the documented two-line-caption syntax), so two
  adjacent pipes (`a||b`) produced cue text containing a blank line --
  and a blank line is SRT's own block separator. Writing it raw split
  one cue into two malformed half-blocks, silently dropping the text
  after the fake boundary when re-parsed. Fixed by collapsing any run of
  blank lines within a cue's text to a single newline before writing.

## 0.16.2 — fix caption.py's --font not sanitised for ASS Style/force_style

An attack-surface audit of every call site that embeds user-controlled text
into a filter/subtitle construct found that `caption.py` was the one script
that never routed `--font` through a sanitiser before using it, unlike
`overlay.py`/`graphics.py`/`grid.py`/`look.py`, which all call
`escape_drawtext()` first. `caption.py` doesn't build a `drawtext=` filter,
though -- it embeds `--font` into two different ASS constructs
`escape_drawtext()` was never designed for: the comma-delimited
`[V4+ Styles]` `Style:` line, and the comma-separated `Key=Value` list
inside a `-vf subtitles=...:force_style='...'` option. A font name
containing a comma shifted every field after it in the `Style:` line
(size, colours, bold flag, alignment, margins); a comma or colon inside
`force_style`'s `FontName=` broke the option-list/`-vf` parsing the same
way.

Fixed with a new `ass_font_name()` helper in `caption.py` that drops
`, : \ '` and control characters from the font name outright -- the same
"no real font name needs this character, so don't chase a per-context
escape" call this codebase already made for `escape_drawtext()`'s `'`/`%`.

