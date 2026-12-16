# Roadmap history: 1.14.0 to 1.16.0 (shipped)

Shipped-release record as written at the time: states, counts and "today" refer to that release, and later releases supersede them where they differ. The current roadmap (`docs/roadmap.md`) and `CHANGELOG.md` govern what is true now.

| version | state | evidence |
|---|---|---|
| 1.14.0 | shipped + evaluated | eval 15 at 1.14.0 (`iteration-15.json`) |
| 1.15.0 | shipped + evaluated | eval 16 at 1.15.0 (`iteration-16.json`) |
| refactor after 1.15.0 | shipped, eval pending | contract + MCP snapshots and every `--help` byte-identical; 323/323 cases |
| 1.16.0 | shipped + evaluated | eval 17 at 1.16.0 (`iteration-17.json`); contract and MCP snapshots additive only; tool count still 42 |
| 1.16.1 | shipped + evaluated | caption-break patch from eval 17: a Thai run and a katakana word are never broken inside, `caption.py` reports `overlong` lines; eval 18 graded the tree that carries it and reported no wrapping defect |

## 1.14.0 — delivery templates (shipped + evaluated, eval 15)

Eval 14's delivery baseline: the destination is named ("make this a TikTok", 「リールにして」),
the chain behind it is always the same, and four of seven producing runs paid a second full
encode because `export.py` ran without `--normalize` first.

- `render.py --template tiktok|reels|shorts|youtube|linkedin|podcast`: one call for the whole
  chain a platform name implies (reframe, captions when cues are given, platform export,
  `check.py`), with `--normalize` on by default whenever a platform is named, so a delivery is
  one encode rather than two.
- **Blurred-background fit**: `fit.py --fit pad --pad-fill blur` as the template default for
  16:9 into 9:16, instead of two thirds black bars (the dl8 case).
- **Social pack**: `--template all` renders the same source to every vertical destination in one
  run, sharing the decode and the caption pass.
- **Sticker, hook and meme graphics** in `graphics.py`: the hook card (an opening caption on a solid or blurred plate), the
  top/bottom meme caption and the sticker-style label that short-form deliverables ask for,
  drawn from the same brand kit as the existing lower-thirds.
- `export.py` presets for shorts / tiktok / linkedin as named targets (today aliases of
  reels / youtube), `youtube-hdr` (HEVC Main10 HDR10 kept), `youtube-av1`; a preset carries its
  loudness spec so `--normalize` and `check.py` read one table.
- **Not shipped:** `look.py --best-frame` (a thumbnail candidate picked by measured sharpness and
  exposure, written at the platform's thumbnail size and embedded by `report.py`) was planned for
  this release and was never built. No released version has the flag; `look.py --at` with a time
  the caller chooses is what exists.
- Eval 15 on the delivery prompts (`dl1`–`dl8`), three repeats, measuring the encode count per
  delivery rather than pass/fail alone.

## 1.15.0 — text people can see (shipped + evaluated, eval 16)

The defects eval 14 found in the text path. Everything added is additive: new flags, new result
keys, one new private module, one new doctor row.

- **Complex-script shaping for `graphics.py`.** The roadmap used to say "drawtext cannot shape";
  the measurement says something narrower. On a build with `--enable-libfribidi`, drawtext gets
  bidi and Arabic joining right — Arabic and Hebrew were already correct. What it cannot do on
  any build is **reorder and re-cluster** (Devanagari matras, Thai/Lao mark stacking), because it
  does not use harfbuzz even in an `--enable-libharfbuzz` build. `graphics.py --text-render auto`
  therefore renders those scripts through libass (a generated `<output>_gfx.ass`, private helper
  `scripts/_ass_overlay.py`) and reports `text_renderer: "ass"`; `--text-render drawtext` with
  such a script is a refusal naming the script, never a wrongly shaped frame. Latin, CJK and
  Arabic frames are pixel-identical to 1.14.0 (the drawtext command line changed: the label moved
  into `textfile=…:expansion=none`). `overlay.py --text` gets the refusal; its own libass route, planned
  for 1.16.0, was never built — the refusal routes to `caption.py` / `graphics.py`.
- **Emoji in captions and titles.** Colour emoji through drawtext is not available at all (a
  CBDT/sbix face fails filter initialisation and writes no file), and an installed colour emoji
  font proves nothing — Noto Color Emoji is present on the dev box and libass still renders
  monochrome. So the colour route is a PNG overlay: `--emoji-assets DIR` (Twemoji/Noto PNGs named
  by code point), the ASS reserving the gap and the PNG composited on top. `doctor --json`
  `.fonts.emoji` answers what this machine can do, from a render probe. Nothing is downloaded.
- **`'` and `%` survive.** `overlay.py --text` and `graphics.py`'s labels dropped both; drawn text
  now goes to drawtext as `textfile=<path>:expansion=none`, so the graph parser never sees it.
  (`caption.py` went through libass and was already correct; there is now a regression lock.)
- **No one-character orphan lines**, and a balanced break for spaced scripts: the measured wrap
  never leaves a single character alone on a line (`th1`, `dl3`) and prefers the break that
  minimises the widest line (`dl1`).
- Eval 16 re-ran the caption and graphics prompts in every script the set covers, plus six new
  emoji/shaping prompts (`em1`–`em4`, `sh1`–`sh2`). Three of the four targets landed: Devanagari
  and Thai correctly shaped in 4/4 runs (hi1's garble is gone), emoji visible in colour in every
  run given PNG assets and reported monochrome in the one that was not, and the `Failed:` label
  rule on all three refuse-the-verb prompts. The one that did not: the caption breaker still
  splits phrases (`dl1` "A third line the tool / times for me", `dl4` a lone "subtítulos"); the
  one-character ban removed the `th1`/`dl3` orphans but not the cause. A phrase-aware breaker is
  the first item of 1.16.0.

## Refactor release after 1.15.0 — no behaviour change (shipped, eval pending)

A release of its own so that "nothing changed for a caller" is checkable in one diff: no flag,
no JSON key, no exit code, no contract field moves. The contract snapshot and the MCP snapshot
came out byte-identical, as did `--help` for all 42 tools.

- **`scripts/_common.py` is a package**: `runner` (process execution and timeouts),
  `probe` (ffprobe and the measured facts), `decision` (the copy-vs-re-encode and capability
  choices), `emit` (result documents, `die()`, `info()`), `color` (colour tags, HDR paths) and
  `text` (fonts, script detection, emoji, drawtext), which the plan did not name separately and
  which is the second-largest of the six.
  `scripts/_common/__init__.py` is a facade that re-exports all 184 names the single file
  defined, so every `from _common import ...` and every `_common.<name>` in every tool and test
  keeps working unchanged — including the ones tests rebind (`_common._FFMPEG_VERSION`), which
  the facade mirrors onto the module that defines them.
- **`tests/test_all.py` split by tool group** (analysis, editing, audio, picture, delivery,
  orchestration) with the shared fixtures in `tests/_fixtures.py`; `test_all.py` is now a
  `load_tests` aggregator over the six, so `npm test` runs the same 323 cases under the same
  names. The footage is built once per process, not once per group.
- No eval iteration of its own: the release is proved by the existing suite plus the two
  snapshots, and the next themed eval runs on top of it.

## 1.16.0 — long-form delivery (shipped + evaluated, eval 17)

- **Phrase-aware caption breaking** (eval 16 follow-up): `caption.py`/`graphics.py --wrap
  phrase|measured`, default `phrase`. Four rules over the break positions that already fit, so
  no line is widened and the line count never changes — never inside a word or on the wrong side
  of a hyphen; no lone digit, punctuation pair or single kana on its own line, at every boundary
  rather than only the last; Japanese/Chinese sentence ends preferred, a particle kept with the
  word before it (kinsoku: a line may not open with one), never a break inside a word; an article
  or preposition kept with the phrase it governs in six Latin-script languages. The
  `dl1`/`dl3`/`dl4`/`th1` cues are the regression lock, and each now breaks as one whole phrase
  per line. `--wrap measured` restores 1.15 exactly. The label lines (`Done:`/`Steps:`/`Check:`) are now stated in SKILL.md to carry the user's
  language (`dl4`, `id1`).
- **Audiogram**: `waveform.py --image` plus `templates/audiogram.json` and a `render.py`
  `audiogram` stage — an audio episode over a still or brand plate, with a title and captions.
  **No new tool** (`docs/design-decisions.md` records why), so the count stays 42, and a run with
  none of the new flags builds the same command line 1.15 did.
- **Auto chapters**: `metadata.py --auto-chapters` proposes markers from measured pauses and
  scene changes, with `--chapters-out`/`--description-out`. Every title is `Chapter N` and the
  result says `"titles": "placeholder"` — the skill proposes the timestamps, the caller names
  them.
- **Multi-language subtitle tracks**: `caption.py --mode mux --srt file:lang`, repeatable, with
  `--track-title` and `--default-track`; the result lists every stream under `tracks` and
  `check.py` gains an informational `subtitles` row.
- Eval 17 (`iteration-17.json`): audiogram 2/2, auto chapters 2/2 with `Chapter N` titles only,
  multi-language tracks correct, 16/16 delivery outputs pass their platform check, trigger 45/45,
  tokens flat. The caption breaker, though, **does not get to act** at the platform caption
  sizes: at TikTok/Shorts size a line holds about 6 em, a five-word cue cannot fit two lines,
  and `caption.py` splits it into two-line cues exactly as 1.15.1 did (byte-identical ASS on
  `cw1`, `dl1`, `dl4`). Thai still breaks inside words in both versions (no dictionary), and
  1.16.0's balancing moves that break towards the middle of the run; a katakana word gets split
  (`タイ|ミング`). The `dl3` orphans are gone. Follow-ups: 1.16.1 (shipped: a Thai run is one atom, broken only at a space
  or `|`; a katakana word is one atom; `caption.py` counts lines wider than the safe width as
  `overlong` and names the fix) and, in 1.17.0, a caption size that fits the cue before the
  cue is split.

