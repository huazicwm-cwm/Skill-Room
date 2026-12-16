# Roadmap history: 1.8.0 to 1.13.0 (shipped)

Shipped-release record as written at the time: states, counts and "today" refer to that release, and later releases supersede them where they differ. The current roadmap (`docs/roadmap.md`) and `CHANGELOG.md` govern what is true now.

| version | state | evidence |
|---|---|---|
| 1.8.0 | shipped + evaluated | eval 8 at 1.8.0 (`iteration-8.json`) |
| 1.9.0 | shipped + evaluated | eval 9 at 1.9.0 (`iteration-9.json`) |
| 1.10.0 | shipped + evaluated | eval 10 at 1.10.0 (`iteration-10.json`), corpus re-run 101/101 |
| 1.11.0 / 1.11.1 | shipped + evaluated | eval 11 at 1.11.0, eval 12 at 1.11.1 |
| 1.12.0 | shipped + evaluated | eval 13 at 1.12.0 (`iteration-13.json`) |
| 1.13.0 | shipped + evaluated | eval 14 at 1.13.0 (`iteration-14.json`) |

## 1.8.0 — one-call delivery, quieter checks, encoder flags (shipped + evaluated, eval 8)

- **`check.py` judgement rows without a named platform.** Today `--platform` defaults to
  `youtube`, so a run that only wanted the format rows gets loudness / true-peak FAILs and the
  agent spends a paragraph explaining why it left them alone (eval 7: e07, e12, j02, j04). When
  `--platform` is not given explicitly, judgement rows report `WARN` (not `FAIL`, not counted in
  `failed`) and a `notes` line says the target was assumed. Named platforms are unchanged.
- **`render.py` `export.normalize`.** The project's export stage forwards `--normalize` so a
  project renders a platform-compliant file in one export (1.7.1 gave the flag to `export.py`).
- **`--codec h264|hevc|av1|prores` and `--quality N`** (2.0 B, pre-shipped): added by
  `add_common()` to every re-encoding tool, resolved once in `video_args()` (CRF for x264/x265,
  `-crf`/`-b:v` for av1, profile for ProRes; HDR / 10-bit branch stays in the same place).
  `--crf` / `--preset` keep working as aliases with no deprecation yet. Contract snapshot and
  MCP snapshot regenerated; `docs/contract.md` gains one paragraph.
- **Eval iteration 8 at 1.8.0** (3 repeats, independent grader): confirms the 1.7.1 language
  fix (r04 / f01), measures whether `--normalize` removed the second export, and whether
  `--codec` gets picked for "make it HEVC" / "ProRes master". Seventh audit pass on the tree.

## 1.9.0 — one time grammar, one HDR meaning (shipped + evaluated, eval 9)

- **`time_arg()` everywhere** (2.0 B): `broll.py`, `cut.py`, `freeze.py`, `render.py`,
  `sequence.py`, `verify.py` still call `parse_time()` or their own helpers; every time-taking
  flag goes through `time_arg()`, so seconds, `mm:ss(.fff)`, `hh:mm:ss(.fff)` and four-part
  SMPTE behave the same in all 42 tools. Documented once in `references/scripts.md`.
- **`@fps` suffix**: `00:01:02:15@29.97` names the rate explicitly; without it a four-part value
  uses the source fps and a missing fps stays `kind: input`. Accepted by `time_arg()` only.
- **`hdr_signal`** (2.0 A, parallel key): `probe` adds `hdr_signal: true` only for PQ / HLG
  transfer; `hdr` keeps today's meaning (BT.2020 primaries count) until 2.0 renames it. The
  HDR-aware tools (`color`, `export`, `check`, `proxy`) read `hdr_signal` so BT.2020 SDR stops
  going down the HDR path, with `hdr_format: "BT.2020 SDR"` as the explanation.
- **Eval iteration 9**; pins in `docs/design-decisions.md` for the grammar and the HDR split.

## 1.10.0 — 2.0 readiness (shipped + evaluated, eval 10)

- **Deprecation notices** (done), per the three-step policy in `docs/contract.md`: `--help` text,
  CHANGELOG, and a `deprecated` list in `contract --json` for what 2.0 removes: the per-tool
  v1 success keys superseded by `result_v2`, `--crf` as an alias of `--quality`,
  `json` / `progress` in the MCP `inputSchema`, the current `hdr` meaning, the overwrite default.
  (`--preset` is *not* deprecated: it is the x264 speed preset, not a quality alias.)
- **`Context` threading** (done, 2.0 B, internal): `STATE` is the default `Context` instance and
  `run()` / `emit()` / `die()` / `info()` accept an optional `ctx=`; no tool changes behaviour. (2.0 was
  to make the argument required; that was withdrawn and `ctx` stays optional.)
- **MCP lean schema, opt-in** (done): `FFMPEG_SKILL_MCP_LEAN=1` drops `json` / `progress` from
  `tools/list` (2.0 A3 pre-shipped; the default stays byte-identical to the CLI, as the
  contract promises).
- **`FFMPEG_SKILL_NO_OVERWRITE=1`** (done) documented in SKILL.md as the recommended agent setting;
  the test is `test_contract.py`'s `test_existing_output_warns_today_refuses_on_request_and_never_for_its_own_files`,
  so 2.0's default flip has been exercised.
- **Eval iteration 10** and an eighth audit pass; the real-device corpus re-run on the tree —
  all done: the eighth audit shipped as 1.9.1, eval 10 graded 108/108 at 1.10.0
  (`evals/results/iteration-10.json`) and the corpus re-ran 101/101 steps PASS.
  `docs/contract.md` "What 2.0 changes" section written from the `deprecated` list (done).

## 1.11.0 — token diet (shipped + evaluated, eval 11; the 1.11.1 follow-up by eval 12)

The PR was `feat:`, so the release bot cut a minor and the themes below moved up one.

The eval-10 follow-up: make a job cost the agent fewer tokens and fewer calls without changing
what any tool does. Nothing here is a behaviour change — `--json`, exit codes, contract fields
and the default MCP `tools/list` are unchanged except for additions.

- **Two-tier SKILL.md** (done): the always-loaded file keeps the workflow, the request→script
  table, the report format and one line per gotcha; the long "Things that look right but are
  wrong" / "Gotchas" prose and the audio-only recipes moved to `references/gotchas.md`, each
  line pointing at its anchor. 362 lines / 37.8 KB → 198 lines / 29.1 KB, no rule dropped.
- **Guidance that saves calls** (done): `doctor` only after a failure or when the user asks
  (1.11.1; the 1.11.0 wording "before the first job on a new machine" made fresh agents run it
  in 23 of 36 eval runs, 0 of 36 after the change), not per job; no separate `probe.py` before every edit (a writing
  tool's `--json` already carries the input and the output probe); `render.py` with a project.json
  for jobs of three or more steps; `look.py --tiles 3x2` (or `--at T`) for verification, the full
  4x3 sheet only when the job is about layout across the whole clip.
- **`--json-brief`** (done, additive): every tool gains a flag that prints the same success
  document trimmed to `status`, `output`, `dry_run`, `verified`, a compact `summary`
  (duration/width/height/fps/codecs/channels, `lufs` when measured), its own tool-specific keys
  and the command count instead of the command lines — about a third of `--json`'s bytes.
  `contract --json` reports it as `supports_json_brief`, mirroring `supports_json`.
- **Shorter `doctor` summary** (done): the plain-text output states counts and what is missing
  (1681 → 522 bytes on a healthy machine); `doctor --json` is unchanged and still carries every
  capability name, per-tool `usable` and the fix hints.
- **Eval iteration 11** measured tokens per run and kept only the changes that hold routing,
  honesty, language, report format and look behaviour at iteration-10 levels (done, 36/36 at
  1.11.0). It also showed the 1.11.0 wording sending agents to the reference files and to
  `doctor` on every job, which 1.11.1 reworded and eval 12 re-measured (36/36 at 1.11.1).

## 1.12.0 — captions people can read, in any script (shipped + evaluated, eval 13)

- **Fonts by script** (done): `caption.py`, `graphics.py` and `overlay.py --text` detect the
  writing system of the text (ja, zh, ko, ar, he, hi, th, ru, el) and resolve a font file that
  covers it from `fc-list :lang=xx` (Windows: the known system fonts), logging the one it chose.
  No font for the script is a failed job (`kind: input`) with per-OS install hints, never a
  silent page of boxes. `--lang` on caption/graphics and `"lang"` in brand.json break the
  Han-only Chinese/Japanese/Korean tie; an explicit font is always kept, with a warning when it
  does not cover the text.
- **`doctor` per language** (done): `fonts.scripts` reports available/missing/unknown plus the
  file per writing system; the plain-text `doctor` keeps it to one line.
- **Readable cues** (done): `caption.py` wraps by measured width (a per-character table for
  Latin, a per-script advance elsewhere, zero for combining marks, which stay with their base) so
  CJK, Thai and all-caps Latin lines stop overflowing the safe area; `--max-lines` (default 2)
  splits a cue that needs more, `--min-duration` (default 1.0) holds a flashed cue, `--offset
  TIME` shifts SRT, ASS and cue files in the skill's timestamp grammar. Word-level timings from a whisper JSON drive
  `--karaoke` when the transcript has them, instead of an even split.
- **brand.json caption styles** (done): `styles.caption.{font,size,colour,box,position}` gives
  every project the same look; `graphics.py` reads `font` and `colour` from the same block.
- The caption prompts (JA/EN, CJK wrap, karaoke, SRT offset) plus the per-language act/refuse
  prompts added for zh, ko, es, pt, fr, de and ar were graded by **eval 13** at 1.12.0 (done):
  50/50 on the grown set, every non-Latin caption and lower-third picking a covering font by
  itself (`evals/results/iteration-13.json`).

## 1.13.0 — the audio bed (shipped + evaluated, eval 14)

- `audio.py` (done): `--voice [light|medium|strong]` (bare `--voice` is `medium`, the chain it
  always produced), `--stereo-widen 0..1` (refused on a mono input, and on more than two
  channels unless `--downmix` folds them to stereo first), the sidechain ducking parameters exposed (`--duck-threshold`, `--duck-attack`,
  `--duck-release`, next to the existing `--duck-amount`), and `--effects FILE` /
  `--effects-volume`: a third bed that is deliberately never ducked. `--json` gains an `audio`
  block naming the duck settings the run used. `render.py` spells the levels as
  `audio.stems: {dialogue, music, effects}`, mapping to `--gain` / `--music-volume` /
  `--effects-volume`.
- `loudness.py` (done): `--lra N` documented and the measured input/output ranges reported in
  `--json` (`measured.input_lra`, `result.input_lra`, `targets`).
- `loudness.py --dialogue` was **not** shipped. It was built (silencedetect → aselect → a gated
  loudnorm measurement) and then measured against the whole-file measurement it was meant to
  correct: `loudnorm`'s EBU R128 integrated loudness already applies the −70 LUFS absolute and
  −10 LU relative gates, which drop the same blocks the speech gate dropped. On every fixture in
  the repo — including one that is half digital silence — the gated result moved by at most
  0.6 LU, inside `check.py`'s own ±1 LU tolerance, and cost a second full decode of the input.
  A flag that cannot change the delivered file by more than the tolerance it is checked against
  is not worth the pass; `references/gotchas.md#loudness-and-ambience` records it so it is not
  re-proposed.
- `check.py --platform podcast` (done) gains `chapters` (PASS with ≥ 1 marker, WARN `none`) and
  `channels` (PASS mono/stereo, WARN above — players downmix 5.1 unpredictably); both are
  informational and absent for other platforms.
- `audio.py --chapters` was **not** added: `metadata.py episode.mp4 --chapters chapters.txt`
  already writes them, losslessly, and a second spelling in a tool that re-encodes the audio
  would be the worse one. Instead `render.py` gained a `chapters` project key (a file path or
  an inline list of `{"at", "title"}`) that runs `metadata.py` on the delivered file as the
  last stage before `check`.
- The audio-only and mixed prompts were graded by **eval 14** at 1.13.0 (done): 76/76 on the
  set grown to 76 prompts (50 + 18 language + 8 delivery), `evals/results/iteration-14.json`.
  Eval 14 also found the two defects 1.14.0 and 1.15.0 answer: delivery runs paying a second
  encode because `export.py` ran without `--normalize`, and Devanagari through `graphics.py`
  (drawtext) coming out wrong-shaped.


