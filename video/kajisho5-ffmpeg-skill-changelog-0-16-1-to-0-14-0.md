# ffmpeg-skill changelog archive — 0.16.1 to 0.14.0

Verbatim release entries from the 0.x archive (`kajisho5-ffmpeg-skill-changelog-0x.md` is the index), newest first. Open this file only for a question about these versions; current behaviour is in `kajisho5__ffmpeg-skill/SKILL.md` and its `CHANGELOG.md`.

## 0.16.1 — fix two more escape_drawtext() gaps, and grid.py --pad's audio

Adversarial testing (deliberately hostile filenames -- very long, Unicode,
shell metacharacters, quotes, semicolons, `%` specifiers, literal filter-
graph syntax) found two more gaps in `escape_drawtext()`, the shared helper
every `drawtext=text=...` call site uses (`overlay.py --text`, the
`--font`/brand-font fallback, and 0.16.0's `grid.py` labels):

- An unescaped `;` split a filterchain exactly like an unescaped `,` does --
  minimal repro: `overlay.py clip.mp4 --text "a'b;c"` crashed real ffmpeg
  with `No such filter: 'c...'`. Fixed by adding `;` to the backslash-escape
  set.
- The quote character itself had no backslash escape that survives every
  call shape this codebase uses it in: both the existing `\'`-style escape
  and a POSIX-shell `'\''` close-insert-reopen escape parse fine in a
  simple `-vf` chain, but corrupt a `-filter_complex` chain with explicit
  `[label]` pads (grid.py's shape) -- confirmed by rendering the result:
  the text value doesn't end where the quote closes it, and trailing
  option text (`fontfile=...`, `fontsize=...`) leaks into the picture as
  literal burnt-in text. Fixed by dropping the quote character outright
  instead of escaping it -- losing one apostrophe from a label is a fair
  trade for the filter graph parsing correctly everywhere.
- `%` had the same problem the quote character did: the existing `\%`
  escape is not a real escape as far as drawtext's own text-expansion
  scanner (on by default, for `%{pts}`/`%{localtime}`/etc., a separate
  pass from the graph-level backslash escaping) is concerned -- a bare
  backslash-escaped `%` always logs "Stray % near ...", which is merely
  noisy on one ffmpeg build but a hard filtering failure that writes no
  output at all on another. No caller ever wants `%{...}` expansion, so
  `%` (and control characters, same underlying cause) are dropped outright
  instead of chasing a per-build-safe escape.

Also fixed a real bug CodeRabbit's review of 0.16.0 caught before it was
acted on: `grid.py --pad` held each shorter cell's video on its last frame
out to the longest clip, but a `--audio-from` track shorter than that was
mapped straight through with no padding at all -- the release note's "with
silence" claim wasn't true. Now `--pad` pads the selected audio track with
`apad`/`atrim` to match, and the docstring/help text describe what `--pad`
actually does (holds the last frame; does not add black video).

## 0.16.0 — add grid.py

New tool: composite `--cols`x`--rows` clips into one grid (e.g. a 4x2 wall
of takes or angles), each cell letterboxed (not stretched) to a common
`--cell-width`/`--cell-height` so mismatched aspect ratios and resolutions
line up cleanly. `--label auto` (default) burns each clip's own filename,
extension stripped, into its cell's bottom-right corner; `--label none`
turns that off. No audio unless `--audio-from` picks one input's track --
mixing every clip's audio together is rarely what a comparison grid needs,
so this tool never does it silently. Runs only as long as the shortest
clip by default; `--pad` instead holds each shorter clip's last frame (with
silence) out to the longest.

The per-cell label is filename-derived text reaching a `drawtext=text=...`
option, the same injection class fixed in 0.15.3 -- wrapped with the
existing `escape_drawtext()` helper from the start, with a regression test
that builds a clip literally named to look like a filter-graph breakout
payload and confirms it renders as inert literal text (not a new filter).

## 0.15.3 — fix a real filter-graph injection via --font fallback

Found by the same adversarial pass that produced 0.15.2, this time auditing
file-path/text escaping instead of colour flags. `overlay.py --font` and
`graphics.py`'s brand-font fallback both accept a fontconfig family NAME (not
a file path) and try to resolve it to a concrete file via `default_font_file()`
(`fc-match`) first -- but that resolution returns `None` whenever `fc-match`
isn't on `PATH` (true on some real systems, and always true on Windows, per
`default_font_file()`'s own docstring). When it returns `None`, both tools
fell back to `font='{args.font}'` with zero escaping, unlike the adjacent
`text='{escape_drawtext(args.text)}'` one line above it in `overlay.py`.
Since drawtext options are comma/colon-delimited, a font value like
`X',drawtext=text=OWNED` doesn't just fail to resolve a font -- the comma
ends the option (and the whole filter) early and starts an entirely new
drawtext filter, which actually rendered. Confirmed this is a real, working
injection (not theoretical): forced the `fc-match`-missing fallback path,
ran `overlay.py --font "X',drawtext=text=OWNED:fontcolor=yellow..."`, and the
injected "OWNED" text was actually burnt into the output picture.

Fixed by wrapping both fallback values with the existing `escape_drawtext()`
helper, matching the already-safe `text=` pattern next to it:

- `overlay.py`'s `font='{args.font}'` fallback (line ~250)
- `graphics.py`'s `font_opts()` fallback (`font='{font or brand.get(...)}'`)

## 0.15.2 — fix a real filter-graph injection via colour flags

Found by adversarial testing: every flag that string-formats a colour straight
into an ffmpeg filter graph accepted the value verbatim, with no validation.
Since ffmpeg filter options are comma/colon-delimited, a value like
`black,drawtext=text=INJECTED` doesn't just set an odd colour -- the comma
ends the colour filter early and starts an entirely new one. Confirmed this is
a real, working injection, not a theoretical one: rendered a frame with
`pad.py --color 'black,drawtext=text=INJECTED:fontcolor=white'` and the
injected text was actually burnt into the output picture.

Added `validate_color()` to `_common.py` (refuses anything that isn't a named
colour, `0xRRGGBB[AA]`, or `#RRGGBB[AA]`, optionally with an `@alpha` suffix)
and applied it to every colour-like flag that reaches a filter graph
unescaped:

- `pad.py --color`, `straighten.py --fill-color`, `waveform.py --background`
  and `--color` (new tools, this release cycle)
- `background.py --color`/`--gradient`, `fit.py --pad-color`,
  `export.py --pad-color`, `join.py --pad-color`, `overlay.py --chromakey`/
  `--font-color`/`--border-color`/`--box-color` (pre-existing tools -- this
  gap predates the recent tool additions)

`caption.py`'s colour flags were already safe (routed through the existing
`color_hex()`/`ass_color()` strict RRGGBB validators) and needed no change.

This is the same "no filter graph accepted from the caller" invariant every
other typed flag in this codebase already holds to -- colour flags were the
one place a free-form string still reached a filter graph unescaped. New
regression test proves the exploit across all 9 fixed call sites and that
real colour values still work; full suite (183 tests) and the contract suite
(67 tests) both pass.

## 0.15.1 — bug-check pass on the 39-tool set

Found and fixed while auditing the tools added across 0.13.0-0.15.0:

- `freeze.py`: `--at 0` (freeze on the very first frame -- the default when
  no `--mode`/`--at` is given at all combines with a source that starts
  right where you'd freeze it) crashed ffmpeg: the general insert-mode
  filter graph trims an empty "head" segment when `at == 0`, and filtering
  an empty stream fails. Added a dedicated `at == 0` branch that pads the
  front of the clip instead (`tpad` `start_mode=clone`), symmetric to
  `--mode extend`'s handling of the clip's end.
- `waveform.py`: `--audio-stream` was validated but never actually wired
  into the filter graph, which unconditionally read `[0:a]` -- every
  multi-track input visualized track 0 regardless of which track was
  requested, while the output's audio correctly followed `--audio-stream`.
  Now the filter reads `[0:a:{audio_stream}]`.
- `loop.py`: re-encoded with a hardcoded `libx264`/no `cfr_args`, unlike
  every other re-encoding tool -- an HDR source silently became SDR mislabelled
  BT.709, and VFR sources weren't conformed. Switched to `video_args(meta,
  ...)` and `cfr_args(meta)`, and added the `--crf`/`--preset` flags every
  other tool exposes (previously `--fast` silently had no effect).
- `_contract.py`: `cropdetect.py` always runs a real `cropdetect` measurement
  regardless of `--dry-run` (like `scenes.py`/`sync.py`/`multicam.py`/
  `report.py`), but wasn't declared in `DRY_RUN_ANALYSIS` -- the
  machine-readable contract falsely claimed `--dry-run` ran no ffmpeg for
  it. Registered alongside the other analysis-only tools.

Found via a fresh worktree off `main` post-merge, adversarial testing of
edge cases (zero/boundary values, multi-track inputs) rather than only the
happy paths the original PRs' tests covered. New regression tests for all
four; full suite (181 tests) and the contract suite (67 tests) both pass.

## 0.15.0 — 5 more tools: straighten, freeze, pad, speedramp, loop

Five more mechanical, typed-flag FFmpeg capabilities:

- `straighten.py` — rotates by an arbitrary angle for horizon correction
  (`rotate` filter), `--fit crop` (scale to fill, no visible gap) or `--fit
  pad` (keep the full picture, fill the corners). Distinct from `fit.py
  --rotate`'s exact 90-degree turns.
- `freeze.py` — holds a frame for N seconds (`tpad`/`concat`), `--mode
  insert` (pushes the rest of the clip later) or `--mode extend` (only at
  the clip's end, no push).
- `pad.py` — adds black/silent padding at the start and/or end of the
  timeline (`tpad`/`apad`). Distinct from `fit.py --fit pad`'s per-frame
  letterbox bars.
- `speedramp.py` — steps through different constant speeds across a clip
  via repeatable `--segment START-END:FACTOR` pieces (setpts/atempo per
  segment, concatenated). Distinct from `fit.py`'s single whole-clip speed
  factor.
- `loop.py` — repeats a clip `--times` N or to a target `--duration`
  (`-stream_loop`).

Same conventions as every other tool here: every numeric flag range-checked
before ffmpeg runs, no subject detection or judgement (straighten doesn't
measure the tilt, loop doesn't smooth the seam, freeze doesn't pick where
to hold -- the calling agent supplies all of that).

Registered in `_contract.py`'s `TOOL_META`/`REENCODE_META` (39 tools total,
up from 34); 19 new regression tests in `tests/test_all.py`, including a
pixel-level check that `straighten.py --fit crop` leaves no black corner.

## 0.14.0 — 5 new tools: cropdetect, deinterlace, denoise, redact, waveform

Five mechanical, typed-flag FFmpeg capabilities that had no wrapper yet:

- `cropdetect.py` — measures existing black letterbox/pillarbox bars (FFmpeg's
  `cropdetect` filter) and reports the `crop.py`-ready rectangle. Analysis only,
  writes no file. Distinct from `fit.py --fit crop`, which crops to a target
  aspect ratio it computes itself with no black-bar measurement involved.
- `deinterlace.py` — deinterlaces old interlaced source footage (`yadif`),
  `--mode frame` (keeps fps) or `--mode field` (doubles fps), `--parity`.
- `denoise.py` — video noise/grain reduction (`hqdn3d`), `--strength low/
  medium/high` or individual spatial/temporal luma/chroma overrides. Distinct
  from `audio.py --denoise`, which only touches audio.
- `redact.py` — blurs or pixelates an exact caller-given pixel rectangle for
  the whole clip (privacy/compliance redaction: faces, plates). Same
  rectangle convention as `crop.py`; does not locate anything itself.
- `waveform.py` — renders an audio track as a waveform or spectrum
  visualization video (`showwaves`/`showspectrum`), for audio-only inputs
  with no picture worth showing.

All five follow this skill's typed-flags-only convention: every numeric flag
is range-checked against FFmpeg's own real documented AVOptions before
ffmpeg runs, and none introduces any subject detection or judgement --
cropdetect measures existing bars, redact blurs the exact rectangle it's
given, neither decides what belongs in frame.

Registered in `_contract.py`'s `TOOL_META`/`REENCODE_META` (34 tools total,
up from 29); 22 new regression tests in `tests/test_all.py` cover the
functional path and validated ranges for each tool.

