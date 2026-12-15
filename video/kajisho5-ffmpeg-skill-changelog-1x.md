# ffmpeg-skill changelog archive — 1.26.0 to 1.0.0

Verbatim release entries moved out of `kajisho5__ffmpeg-skill/CHANGELOG.md`. Newest first.

## 1.26.0

_Automated release: version and notes generated from pull requests merged since 1.25.0._

- docs: eval 23b at 1.25.0 — real-execution coverage for `caption.py --karaoke-style word` (#276)
  and the `+faststart` fixes (#275, #277, #279), continuing eval 23's partial close at 1.19.3;
  Opus-grader and trigger-judge passes remain blocked on model access this sandbox lacks
- feat(skills): add repo-local code-review skill (#268)
- evals: cross-vendor regex-only eval runner, runnable from Cursor/Codex (#281)
- docs: eval 23b at 1.25.0 — karaoke-style word + faststart-fix coverage (#280)

## 1.25.0

_Automated release: version and notes generated from pull requests merged since 1.24.1._

- Add -movflags +faststart to remaining mp4 stream-copy paths (#279)

## 1.24.1

_Automated release: version and notes generated from pull requests merged since 1.24.0._

- feat(caption): `--karaoke-style word` -- one ASS Dialogue event per word, active word scaled/emboldened, past/upcoming colours (#276)
- fix(loudness): stream-copy branch was dropping -movflags +faststart (#277)
- caption.py: --karaoke-style word for per-word Dialogue events (scale + 3-colour highlight) (#278)
- docs(skill): regroup the request table by intent, not script name (#274)
- docs: README documents the MCP prompts capability; roadmap truth-up to 1.24.0 (#273)

Closes: #276

## 1.24.0

_Automated release: version and notes generated from pull requests merged since 1.23.0._

- feat(mcp): add a prompts capability with five workflow recipes (#272)

## 1.23.0

_Automated release: version and notes generated from pull requests merged since 1.22.0._

- feat(mcp): shorten tools/list descriptions to one line, move structured-arguments note to initialize (#271)

## 1.22.0

_Automated release: version and notes generated from pull requests merged since 1.21.0._

- feat(batch): report cut.py's stream-copy vs hybrid re-encode rate across a folder (#269)
- docs(roadmap): truth up the released-version sentence and table to 1.21.0 (#270)

## 1.21.0

_Automated release: version and notes generated from pull requests merged since 1.20.0._

- feat: contract --json gains per-tool examples, parsed from SKILL.md's own table (#267)
- docs: demo gallery entries for --shots, --speech-aware, --motion-centre, --switch energy (#263)
- docs: eval iteration-23 partial results (Phase 3, Set A + Set C) (#265)
- test: promote eval 22 Set B (b1-b8) into evals/agent_prompts_24.json (#264)
- test: expand trigger set with 5 symptom-only 1.18 prompts (#262)

## 1.20.0

_Automated release: version and notes generated from pull requests merged since 1.19.3._

- feat: look.py --ink measures non-background pixels per PNG (#261)

## 1.19.3

_Automated release: version and notes generated from pull requests merged since 1.19.2._

- fix: graphics.py slices an unbreakable overlong word at the column edge, matching caption.py (#259)

## 1.19.2

_Automated release: version and notes generated from pull requests merged since 1.19.1._

- fix: SKILL.md rows for the overlong-word break and MCP core-12 rule; roadmap truth-up at 1.19.1 (#260)

## 1.19.1

_Automated release: version and notes generated from pull requests merged since 1.19.0._

- fix: --filler no longer jump-cuts unrelated silence gaps (#257)

## 1.19.0

_Automated release: version and notes generated from pull requests merged since 1.18.4._

- feat: multicam.py --write-project reproduces its cut decision as a render.py project (#258)
- docs: roadmap truth-up at 1.18.4, broken_inside_word in the contract, version-drift test (#256)

## 1.18.4

_Automated release: version and notes generated from pull requests merged since 1.18.3._

- fix: caption word wider than the column breaks at the edge instead of clipping (#255)
- docs: eval 22 at 1.18.3 — routing-fix re-check and cs1/cs3 recheck (#254)
- chore: gitignore scratchpad/ (eval staging, not repo content) (#253)

## 1.18.3

_Automated release: version and notes generated from pull requests merged since 1.18.2._

- fix: MCP default tools/list is the core 12, opt-in for the full 42 (#252)

## 1.18.2

_Automated release: version and notes generated from pull requests merged since 1.18.1._

- fix: README routing for scenes/cropdetect/silence/sync/multicam 1.18.0 flags (#251)
- docs: move 1.17.2 caption-margin write-up out of 1.17.1 (#250)
- docs: eval 21 at 1.18.0 (12 prompts, discoverability gap found) and 1.18.1 shipped (#249)

## 1.18.1

_Automated release: version and notes generated from pull requests merged since 1.18.0._

- fix: 1.18.1 — SKILL.md routing rows for the five 1.18.0 flags (#248)
- docs: roadmap — 1.18.0 shipped (eval pending) (#247)

## 1.18.0

_Automated release: version and notes generated from pull requests merged since 1.17.3._

- feat: 1.18.0 — measured analysis and multicam at scale (#246)
- docs: roadmap — text.py split refactor shipped (#245)
- refactor: split _common/text.py into fonts, emoji, drawtext and wrap (no behaviour change) (#244)
- docs: roadmap — 1.17.3 shipped (eval pending), released-version paragraph (#243)

## 1.17.3

_Automated release: version and notes generated from pull requests merged since 1.17.2._

- fix: 1.17.3 — SKILL.md: the cue text is burned as written; keep the template's max-lines and let the size drop (#242)
- docs: eval 20 at 1.17.2 (20 caption runs, the picture fixed) (#241)

## 1.17.2

_Automated release: version and notes generated from pull requests merged since 1.17.1._

- fix: 1.17.2 — caption ASS side margins from the horizontal safe zone (#239)
- docs: eval 19 at 1.17.1 (26 runs, the margin root cause, 1.17.2 queued) (#238)

### Fixed

- **Caption side margins are the horizontal safe zone, not the vertical one** (eval 19 headline,
  present since 1.14). `caption.py`'s generated ASS (`--animate`, `--karaoke`, the emoji overlay
  route) wrote `--margin` into the Style's `MarginL` and `MarginR` as well as `MarginV`. But
  `--margin` is the *vertical* safe margin: `--platform tiktok` makes it 22 % of the frame height
  = 63 ASS units = **420 px** on a 1080x1920 frame, so libass was given a 1080 - 840 = **240 px**
  text column and broke "Hello world" into "Hello" over "world", one word per line — while the
  fitter and the wrapper measured against the horizontal safe width, reported `split: 0` and put
  no `\N` in the file. `MarginL`/`MarginR` now come from the destination's own `safe.left` /
  `safe.right` (TikTok: 54 px and 151 px on a 1080-wide frame, the like/share rail included), or
  from the conventional `(1 - SAFE_WIDTH_FRACTION)/2` border with no `--platform`, and the
  fitter's budget is exactly `play_w - MarginL - MarginR`, so the wrap the ASS states is the wrap
  libass draws. The SRT `force_style` burn path never set side margins and is unchanged.
  **Behaviour change, allowed by the stability paragraph of `docs/contract.md` because it fixes a
  defect**: the pinned `--fit-size off` fixture (`tests/fixtures/caption_1_16_1_fitsize_off.ass`)
  carried the wrong margins and has been re-pinned; `--fit-size off` still means "the size is
  never shrunk".

## 1.17.1

_Automated release: version and notes generated from pull requests merged since 1.17.0._

### Fixed

- **The caption size is fitted on the template path too.** `render.py --template NAME` fills the
  caption `size` from the delivery table and forwarded it as an explicit `--size`, which is how
  `caption.py` is told "a human chose this size" — so `--fit-size auto` never ran and a long cue
  was split across two consecutive cues on every template run (eval 18 cw1/dl1/dl3/dl4), the one
  path a "make this a TikTok" request takes. A template's filled project now states
  `"fit_size": "on"`; a template file that states its own `fit_size`, and a brand file that
  actually states `caption.size`, still win — `--brand` on its own is not a stated size, so a
  brand of colours or a font keeps the fit — and `"fit_size": "off"` reproduces 1.17.0's captions
  byte for byte.
- **`render.py` project captions accept `fit_size`, `min_size` and `fit_size_scope`** (eval 18
  cs1: the keys were refused as unknown, so the fit policy could not be stated in a project at
  all and the four stages had to be run by hand). `render.py`'s result also carries the caption
  stage's own block as `caption`.
- **SKILL.md routes the 1.17 features.** Filler words → `silence.py --filler --words`, cutting to
  the music → `scenes.py --beats` then `cut.py --snap beats`, a folder and the cores →
  `batch.py --jobs auto`, one stage changed → `render.py --cache DIR`. None of them appeared in
  the routing table, so runs rebuilt them by hand or reported the feature does not exist (eval 18
  bt2/fw1/fw3/rc1). Paid for with duplicated wording elsewhere: the file is still under the
  30,000-byte budget.
- **One label for a partial result.** SKILL.md now states it: a partial result is `Done:` with the
  shortfall in `Notes:`, never a third label like `Done (partially):`.
- **`caption.py` says when the text is unchanged**: `caption text unchanged` in the summary and
  `text_unchanged: true` in the result when the drawn text equals the cues that were handed in —
  nothing transcribed, no cue dropped, no cue split across two cues and no glyph stripped by
  `--emoji none`. Wrapping, line breaks and timing do not count as a change; the key is burn mode
  only (`--mode mux` never touches the text and omits it).
- **#234: child-process output is decoded as UTF-8, never as the machine's code page.** On a
  Windows cp932 locale `text=True` decoded ffprobe's UTF-8 JSON with the console code page, the
  reader thread raised `UnicodeDecodeError`, `communicate()` returned an empty stdout and
  `probe.py` printed `?s | no video | no audio` and exited 0 — an unmeasured file reported as
  measured. Every child capture in `scripts/` (ffmpeg, ffprobe, fc-list/fc-match, whisper, the
  sibling tools render.py and batch.py run) now passes `encoding="utf-8", errors="replace"` --
  including `run_analysis()`, the capture every ffmpeg *measurement* goes through, and the two
  captures in `evals/` -- and
  a probe whose ffprobe printed nothing refuses with `kind: input` naming the unreadable output
  instead of returning a document of nulls.
- **evals**: `write_fixtures.py` stages a batch recipe's `output_dir` absolute under the prompt's
  own directory — a relative `"out"` resolved against the caller's cwd, so the staged recipe wrote
  outside the prompt folder and had to be rewritten before the prompt could be answered.
- fix: 1.17.1 — fit-size reachable from templates, SKILL.md routes the 1.17 features, UTF-8 child output (#234) (#237)
- docs: eval 18 at 1.17.0 (100 prompts, focused Opus grader, trigger 50/50) (#236)

## 1.17.0

_Automated release: version and notes generated from pull requests merged since 1.16.1._

_1.17.0 — throughput, plus the caption-size half of the eval-17 finding. The release
workflow turns this heading into the version number._

### Added

- **`caption.py --fit-size auto|on|off`, `--min-size N`, `--fit-size-scope file|cue`.** The caption
  size is fitted to the cue *before* the cue is split. At a platform caption size (24 ASS units,
  about six em per line at 1080x1920) an ordinary sentence needs four lines, so `--max-lines 2`
  cut it into consecutive cues and half of it arrived late — the size, not the breaker, was what
  did not fit. `--min-size` defaults to `ass_units(0.045) = 13`, the 4.5 %-of-frame-height
  legibility floor, one floor for every destination. New keys inside the existing `caption` block:
  `fit_size`, `size_requested`, `size_used`, `size_floor`, `size_pct_height`, `shrunk`,
  `fit_scope`, `fit_exhausted`. The caption text is never rewritten, shortened or paraphrased to
  make it fit; below the floor the cue is split exactly as before and `fit_exhausted` says so.
- **`scenes.py --beats`, `--beat-step`, `--beat-range`, `--min-confidence`.** The measured beat
  grid — onset flux, median+MAD peak picking, an autocorrelation tempo with octave
  disambiguation, and a confidence that is half how far the winning lag stands above the others
  and half the fraction of onsets that land on the grid. New keys `beats` and `beat_grid`. With
  `--beats` the file is decoded once and both envelopes come from that pass.
- **`cut.py --snap beats`, `--snap-tolerance`, `--snap-source`, `--min-confidence`.** In/out points
  move to the nearest measured beat before the keyframe decision. Below the confidence threshold
  the run refuses and names the measured number and `--snap none`: a cut point may move to a
  measured grid point and may not appear from one. New key `snap`. `render.py` forwards a
  project's `"snap": {"to": "beats", ...}` and reports what came back.
- **`silence.py --filler`** and its family (`--filler-lang`, `--filler-words`, `--filler-extra`,
  `--filler-keep`, `--filler-pad`, `--words`, `--transcribe`, `--filler-list`, `--max-cuts`).
  Filler words are removed through the existing `keep_ranges()`/`aselect` graph — and only where a
  speech engine measured a start/end pair for the word. Built-in lists for en, ja, es, de, fr, pt
  and it; `like`, `tipo` and `cioè` are deliberately not in them (discourse markers are not
  disfluencies) and are reachable with `--filler-extra`. New keys `filler` and
  `removed_seconds_total` (silence plus filler); `removed_seconds` is unchanged and still holds
  the silence-only figure. Whisper stays optional for this tool
  exactly as it is for `caption.py`. `--transcribe` drives whichever engine is installed with
  its own word-timestamp option (whisper.cpp `--output-json-full`, faster-whisper
  `word_timestamps=True`, openai-whisper `--word_timestamps True`); an engine whose build
  produces none refuses by name rather than reporting an empty removal as a success.
- **`batch.py --jobs N|auto`.** Parallel items under one shared `--timeout` budget, capped at
  `min(N, cpu_count, 8)` with the applied value reported. The per-item table keeps its shape and
  its order, and each item's log is flushed in file order. New keys `jobs`, `jobs_requested`,
  `wall_seconds`, `item_seconds_total`, `timed_out`.
- **`render.py --cache DIR` and `--from STAGE`.** An opt-in stage cache keyed on the stage, its
  arguments, its inputs' content hashes, the flags render forwards to its children (`--fast`,
  `--codec`, …), the output's extension and the ffmpeg build banner plus the skill and contract
  versions, so a cache is never reused across any of them. New key `cache`. There is no default cache directory.

### Changed

- `caption.py` now fits the caption size to the cue before splitting it when the size was not
  stated (`--fit-size auto`, the default). A run that passed `--size` explicitly, or that took a
  size from a `brand.json`, is unchanged; `--fit-size off` restores 1.16.1 byte-for-byte (a pinned
  ASS fixture asserts it). This changes the rendered ASS for platform caption runs that took the
  default size — the defect eval 17 measured.
- The optional local speech-to-text bridge and the SRT reader/writer moved from `caption.py` into
  `scripts/_common/asr.py` and are re-exported through the `_common` facade, so `silence.py
  --filler --transcribe` shares one engine probe and one "no engine found" message.
  `caption.parse_srt`, `caption.transcribe` and `caption.whisper_word_timings` are unchanged as
  names; `caption.py --help` is byte-identical.

### Fixed

- `render.py` left its auto-named work directory behind after a failed render: a function-local
  `import shutil` shadowed the module-level one and the `atexit` cleanup raised `NameError`.
  (Introduced by this release's own `--cache` work; 1.16.1 never had it.)
- feat: 1.17.0 — throughput (caption size that fits the cue, beat-synced cuts, filler-word removal, batch --jobs, render --cache) (#235)

## 1.16.1

_Automated release: version and notes generated from pull requests merged since 1.16.0._

### Fixed

- **Caption breaking, from eval 17.** A Thai run is no longer broken inside: Thai writes no space
  inside a phrase and the wrapper has no dictionary, so every character-level break it took landed
  inside a word (`ข|อง`, `เว|ลา`); the break now goes where the writer put a space or a `|`, and a
  run with none stays long on its own line, the rule long Latin words already follow. A katakana
  word is one atom (`タイ|ミング` was split like a run of kanji). `caption.py` reports an `overlong`
  count in its caption stats and an info line naming the fix (a space or `|` where the line may
  break, or a smaller `--size`) when a wrapped line is wider than the safe width. `--wrap measured`
  follows the same atom rules (it is the post-passes that differ, not the pieces).
- fix: captions never break inside a Thai run or a katakana word; over-wide lines are reported (eval 17) (#233)
- docs: eval 17 at 1.16.0 (90 prompts, focused Opus grader, trigger 45/45) (#232)

## 1.16.0

_Automated release: version and notes generated from pull requests merged since 1.15.1._

### Added

- **Audiogram: `waveform.py --image` and `render.py --template audiogram`.** The visualisation
  over a still plate, which is what turns a podcast episode into something postable.
  `--image PATH` (a local file), `--image-fit cover|contain|blur`, `--position
  bottom|centre|top|strip`, `--vis-height FRAC`, `--opacity`, `--platform NAME` (the frame from
  the delivery table; a destination with no frame is refused), `--title TEXT` (drawn through
  `graphics.py`) and `--srt`/`--text` (burnt by `caption.py` afterwards, so neither code path is
  re-implemented). Result key `audiogram`. Nothing is fetched and no cover art is ever invented:
  give an image or a colour. **No new tool — the tool count stays 42**; `docs/design-decisions.md`
  records why an `audiogram.py` would have been a second spelling of `waveform.py` and, under the
  1.x guarantee, permanent surface.
- **`metadata.py --auto-chapters`: chapter markers proposed from measured structure.** Pauses
  (silencedetect) and scene changes (scdet) become candidates; a scene cut within 1 s of a
  silence end merges into one `silence+scene` marker. `--min-chapter` (default 60),
  `--max-chapters`, `--from silence|scenes|both`, `--silence-threshold`/`--silence-min`,
  `--scene-threshold`, `--chapters-out FILE` (this tool's own `--chapters` format, so the titles
  can be edited and fed back) and `--description-out FILE` (the YouTube `00:00 Chapter 1` block).
  Result key `auto_chapters`, with each marker's evidence. **Every title is `Chapter N` and the
  result says `"titles": "placeholder"`** — the skill proposes where a chapter starts, it cannot
  know what is in one; naming them is the caller's job. Output is still `-c copy`; two detectors
  mean two decodes, which `--help` and `notes` both say.
- **Several language-tagged subtitle tracks in one `caption.py --mode mux`.** `--srt` is
  repeatable and each file may carry a `:lang` suffix (`--srt en.srt:en --srt ja.srt:ja`). The
  suffix splits on the last colon and only when the tail is a BCP-47-shaped code and the whole
  token is not itself a file, so `C:\subs\en.srt` and a file named `a:b.srt` survive.
  `--track-title` (a frozen display-name table by default — data, never a translation) and
  `--default-track LANG`. Result keys `tracks` and `subtitle_tracks`. Empirically (ffmpeg 6.1),
  `.mp4`/`.mov` hold several `mov_text` tracks but drop a two-letter language code without a
  word, so the code is converted to ISO-639-2 (`en` → `eng`); Matroska stores what it is given,
  and past two tracks in an MPEG-4 container the result recommends `.mkv` in `notes`. The skill
  never translates and never generates a second language.
- **`check.py`: an informational `subtitles` row on every platform.** `PASS` when every soft
  subtitle stream carries a language tag, `WARN` when one does not or when there are none. Like
  the podcast `channels`/`chapters` rows it is never counted in `failed`.

### Fixed

- **The audiogram ignored `--fps` / `--platform`.** A looped still is fed to ffmpeg at 25 fps
  unless told otherwise, and `overlay` takes its rate from the first input, so
  `--platform tiktok` announced 30 fps and wrote a 25 fps file (the colour-plate path was never
  affected: `color=` carries its own `r=`). The still now gets `-framerate`, and the frame rate
  joined the frame size and duration in what `audiogram.verified` actually checks.
- **`--mode mux` marked a track `default` that nobody asked for.** With two or more new subtitle
  streams and no `--default-track`, ffmpeg flags the first one itself — the opposite of what the
  flag promises, and `tracks[].default` then described a file that did not exist. Every
  disposition is stated explicitly now (`default` for the chosen track, `0` for the rest).
  MPEG-4 cannot express "no default subtitle track" at all — it always enables its first one —
  so there the track is *reported* `default: true` with a note, because the result document
  describes the file, not the request.
- **`audiogram.verified` was `true` under `--dry-run`**, where nothing had been rendered to
  verify, while the common top-level `verified` said `false` for the same run.
- **`--image` that ffmpeg cannot decode** is refused with `kind: input` naming the file, before
  any encode starts, instead of surfacing as a raw ffmpeg failure.
- **A malformed `:lang` suffix** (`--srt en.srt:zzzz`) is reported as a bad language code naming
  the token, not as a missing file called `en.srt:zzzz`.
- **`から`, `まで` and `より` are matched as whole words.** They had been left in the
  *character* table of Japanese particles, which made `か`, `ら`, `ま`, `で`, `よ` and `り`
  one-character particles of their own — none of them is — so a break before `か` was forbidden
  and a break after it preferred.
- **MPEG-4 subtitle track titles are no longer claimed.** `-metadata:s:s:N title=` is dropped by
  the MPEG-4 muxer, so `tracks[].title` reported a name the file did not carry; it is `null`
  there now, with a note saying `.mkv` keeps the names.
- `metadata.py --auto-chapters`' "no chapters found" hint no longer suggests the value already
  in use (`--min-chapter 1` was answered with "try `--min-chapter 1`").
- `graphics.py --template sticker` wraps its label to the chip's own width rather than the
  frame's, so a long `--text` cannot overflow the plate it is drawn on.

### Changed

- **`caption.py` and `graphics.py` wrap phrase-aware by default (`--wrap measured` restores
  1.15.1).** Four rules, all penalties over break positions that already fit, so no line is
  widened and the line count never changes: never inside a word or on the wrong side of a hyphen;
  no line that is a lone digit, one or two punctuation characters or a single kana, checked at
  every boundary rather than only the last; Japanese/Chinese breaks preferred after `。、！？」』）`
  and after a particle — a particle is enclitic, so kinsoku keeps it with the word before it and a
  break *before* one is forbidden — discouraged between a kanji stem and its okurigana and
  forbidden before a small kana; and an article or preposition kept with the phrase it governs, by
  preferring the break before it and penalising the break after it. **The `rebalanced` count in
  the `cues:` line can differ for an unchanged input**, and a cue whose break moves is the point
  of the release — the text itself is never rewritten, shortened or translated. graphics.py's hook
  card, meme lines and sticker chip are now wrapped to the frame's safe width instead of running
  off the edge; a label that already fits is untouched.
  Eval 16's two open cues come out whole: `dl1` breaks as `A third line / the tool times for me`
  (1.15: `A third line the / tool times for me`) and `dl3` as `自動でタイミングが / 決まる行`
  (1.15: `自動でタイミングが決ま / る行`). `--wrap measured` reproduces the old splits.
- `layout_cues` wraps each cue once instead of three times. The greedy fill is identical for
  every mode, so `wrap_variants()` does it once and repeats only the post-passes, which is what
  `rebalanced` and `phrase_breaks` need to be counted against.
- The caption breaker moved from `caption.py` into `_common/text.py`, and the two structure
  detectors (`silence.detect`, `scenes.detect_scenes`) into `_common/probe.py`, so
  `metadata.py --auto-chapters` measures without any tool in `scripts/` importing a sibling tool.
  Both moves are byte-for-byte; `caption.wrap_text`, `silence.detect` and `scenes.detect_scenes`
  still resolve where they always did.
- feat: 1.16.0 — long-form delivery (audiogram, auto chapters, multi-language subtitle tracks, phrase-aware captions) (#231)

## 1.15.1

_Automated release: version and notes generated from pull requests merged since 1.15.0._

### Changed

- **refactor: `scripts/_common.py` is a package, and `tests/test_all.py` splits by tool group.
  No behaviour change.** A release of its own so that "nothing changed for a caller" is checkable
  in one diff (roadmap, "Refactor release after 1.15.0"). The 3072-line helper module is now
  `scripts/_common/` with one module per responsibility — `runner.py` (process execution,
  timeouts, signals, the output lock and staging, `run_tool`, the drawtext text-file spool),
  `probe.py` (ffprobe and the measured facts: `probe()`, `verify_output()`, the level and
  envelope measurements), `decision.py` (the pure choices: encoder and codec arguments, times,
  paths, brand defaults — nothing here starts a subprocess), `emit.py` (`emit()`, `die()`,
  `info()`, the brief and 2.0 shapes, the plan file), `color.py` (bt709 tagging, the HDR-to-SDR
  path, colour-token validation) and `text.py` (fonts per script, emoji clusters and assets,
  drawtext escaping and options, the advance table the caption wrap measures with).
  `scripts/_common/__init__.py` is a facade re-exporting all **184** names the single file
  defined — public and underscore alike — so every `from _common import ...` and every
  `_common.<name>` in the tools, the MCP server, the demos, the evals and the tests keeps
  working unchanged; rebinding a name on the facade (`_common._FFMPEG_VERSION = (7, 1)`, a
  `mock.patch("_common.<name>")`) rebinds it on the module that defines it, so the test seams
  that reached into the module still hold. Function bodies were moved, not edited.
  `tests/test_all.py` is a `load_tests` aggregator over `tests/test_analysis.py`,
  `test_editing.py`, `test_audio.py`, `test_picture.py`, `test_delivery.py` and
  `test_orchestration.py` with the shared footage in `tests/_fixtures.py` (built once per
  process, not once per group); each group module also runs on its own. `npm test` and every CI
  job are unchanged and run the same 323 cases under the same names.
  Proof of no behaviour change: `scripts/_contract.py --json`, the MCP `tools/list` response and
  `--help` for all 42 tools are **byte-identical** to 1.15.0. The tool count stays 42 — a package
  directory is not a tool, and every `scripts/*.py` enumeration (the contract, the MCP server,
  `demos/build.py`, the every-script tests) skips it unchanged; the source *scans* that must not
  stop covering the helpers (`shell=True` and friends) now read `scripts/_common/*.py` too.
- refactor: split _common.py into a package and tests by tool group (no behaviour change) (#230)
- docs: eval 16 at 1.15.0 (82 prompts, focused Opus grader, trigger 40/40) (#229)

## 1.15.0

_Automated release: version and notes generated from pull requests merged since 1.14.0._

### Added

- **Emoji in captions and titles.** `caption.py`, `graphics.py` and `overlay.py` gain `--emoji auto|color|png|mono|none`, `--emoji-assets DIR`, `--emoji-scale FLOAT` and `--emoji-max N`. The colour route is a **PNG overlay**, not a font: drawtext cannot load a CBDT/sbix emoji face at all (it fails filter initialisation — `Could not set font size to 48 pixels: invalid library handle`, and at the font's own strike `Monocromatic (1bpp) fonts are not supported.` — and writes no file), and an installed colour emoji family proves nothing either (Noto Color Emoji installs cleanly on builds whose libass still draws a monochrome outline). `--emoji-assets DIR` is a directory of PNGs named by code point in the Twemoji/Noto convention (`1f389.png`, `1f1ef-1f1f5.png`, `1f469-200d-1f4bb.png`), also read from `brand.json` (`styles.caption.emoji_assets`) and `FFMPEG_SKILL_EMOJI_ASSETS`. **Nothing is ever downloaded**: a missing directory is `kind: input` naming the two sets people already have, never a fetch. In a caption the text keeps its place in the generated ASS with an invisible placeholder reserving exactly the emoji's box (measured: U+2588 FULL BLOCK is 0.66–0.83 em depending on the face, so the gap is reserved with alpha-hidden `\fsp` spacing instead, which is exact in every face this repo resolves — including inside a `\kf` karaoke run, where the placeholder is its own zero-duration segment), and each PNG is composited after the `ass=` filter. `caption.py`/`graphics.py --json` gain an `emoji` block (`mode`, `count`, `clusters`, `assets`, `missing`, `overlays`); `--json-brief` carries `mode` and `count`. Emoji also count as a full em in the wrap, so an emoji-heavy line no longer overflows the safe area, and a wrap never breaks inside a ZWJ sequence, a flag pair or a skin-tone modifier.
- **`doctor` answers what this machine can do with emoji**: `doctor --json` → `.fonts.emoji` (`mode`, `color_font`, `color_font_file`, `libass_color`, `assets`, `detail`, `fix`), where `libass_color` comes from a ~80 ms **render probe** (one 64×64 frame with an emoji cue through `subtitles=`, chroma-tested) rather than a font listing. `contract --json --static` and every other static/JSON-only path skip the probe and report `libass_color: null` (`doctor` itself always probes -- it has no `--static`). Informational like the rest of `fonts`: it never moves `ok` or a tool's `usable`. The plain-text `doctor` gains one clause on its existing `fonts:` line.
- **`graphics.py --text-render auto|ass|drawtext` and `--write-ass PATH`.** drawtext does bidi and Arabic joining correctly on a build with `--enable-libfribidi`, so Arabic and Hebrew were already right; what it cannot do on **any** build is reorder and re-cluster — Devanagari matras, Thai/Lao mark stacking — because it does not use harfbuzz even in an `--enable-libharfbuzz` build. `auto` (the default) therefore renders a shaping script (`hi bn ta te kn ml gu pa si th lo km my`) through libass, writing `<output>_gfx.ass` from the geometry the templates already computed (new private module `scripts/_ass_overlay.py` — the public tool count is unchanged at 42) and reporting `text_renderer`, `script` and `ass` in the JSON. Latin, CJK and Arabic frames are pixel-identical to 1.14.0 (the *command* is not: every drawn label now goes through `textfile=…:expansion=none` instead of `text=…`, which is what makes `'` and `%` survive). `--text-render drawtext` with such a script is a refusal naming the script, never a wrongly shaped frame.
- **`bn` (Bengali), `ta` (Tamil) and `lo` (Lao)** join the scripts the tools detect and resolve fonts for: `doctor --json` `.fonts.scripts` has three more entries.

### Fixed

- **`'` and `%` survive the drawn text** (eval 14). `overlay.py --text "it's 100% done"` rendered `its 100 done`: `escape_drawtext()` dropped both characters because neither has a backslash escape that is safe in every call shape. Drawn text now reaches drawtext as `textfile=<path>:expansion=none`, so the filter-graph parser never sees it and drawtext's own `%{…}` scanner is off — `'`, `%`, `:`, `,`, `[`, `]`, `;` and `\` all render verbatim. `escape_drawtext()` remains, for the font-**name** fallback only. `caption.py` renders through libass and already kept both characters; 1.15.0 adds the regression lock on that path.
- **No one-character orphan lines, and better breaks** (eval 14: `th1`, `dl3`, `dl1`). `caption.py`'s wrap gains two post-passes: a last line that is a single atom narrower than 1.1 em pulls the previous line's last atom down (the stranded Thai `ล` and Japanese `行`), and for spaced scripts the break is moved to the one that minimises the widest line instead of filling greedily (`"A third line the tool times for me"` now breaks between phrases). The line count never changes, non-spaced scripts keep greedy wrapping, and `report_layout()`'s one `cues:` line reports `rebalanced`.
- **`overlay.py --text` refuses a shaping script** instead of drawing it wrongly, naming `caption.py` and `graphics.py`. The ASS route for `overlay.py` is 1.16.0.
- **Every emoji PNG stayed on screen for one frame.** The overlay chain carried `eof_action=pass`, which switches off overlay's default "hold the last frame of the secondary input" — and a PNG input is a single frame at pts 0, so the asset was composited on frame 0 and vanished for the rest of the cue (the first `docs/demos/captions_emoji.gif` shipped an empty reserved gap as the feature's own advertisement). The chain now uses the default `eof_action=repeat` and lets `enable='between(t,start,end)'` confine the asset to its cue. The regression test renders a cue and samples the planned pixel in the **middle** of it and again after it ends.
- **A ZWJ no longer starts an emoji cluster.** U+200D ZWJ and U+200C ZWNJ are ordinary Indic/Persian orthography, so `क्‍ष` (ka + virama + ZWJ + ssa) was detected as the emoji cluster `94d-200d`: a Hindi cue was reported as containing emoji, warned about as monochrome, and on the PNG route had a real letter replaced by an invisible gap. A cluster may now only *start* at an emoji base (pictograph, regional indicator, or a `0-9 # *` that is actually followed by U+20E3); joiners, VS16 and skin-tone modifiers bind rightwards only. U+FE0E (VS15, text presentation) now means "not an emoji", so `❤︎` is drawn as a character.
- **Emoji in an RTL caption land in the reserved gap.** libass lays Arabic and Hebrew out right-to-left, so measuring the logical prefix from the left edge put the PNG on top of the text. The position is now measured from the rendered end of the line for `BIDI_SCRIPTS`, in `caption.py` and `graphics.py` alike.
- **`graphics.py` no longer claims `mode: mono` while drawing tofu, and `--emoji none` actually strips.** drawtext loads exactly one font file and has no fallback chain, so a monochrome emoji there is an empty box; an `auto` run with monochrome emoji is routed through libass (which does have a fallback chain) and a run pinned to `--text-render drawtext` degrades to `none` and says so. `--emoji none` now removes the clusters from `--name/--title/--subtitle/--text/--top/--bottom` the way `caption.py` does.
- **Drawn text goes to a private, cleaned-up temp file.** 1.15.0's first shape wrote every label into a world-shared, predictable `/tmp/ffmpeg-skill-text` created with `makedirs(exist_ok=True)` — an attacker-creatable directory with content-addressed names (a planted symlink was an arbitrary-file overwrite), a `PermissionError` out of filter construction for the second user of a shared box, and a directory that was never cleaned. The directory is now `tempfile.mkdtemp()` (0700, unguessable, removed at exit), the file is opened `O_NOFOLLOW` at 0600, and it is written only when the command naming it actually runs — so `--dry-run` writes nothing (the plan names the intended path) and the ASS route, which never reads the file, writes nothing either.
- **`--emoji-max 0` means none** (`int(args.emoji_max or 60)` swallowed it) in `caption.py` and `graphics.py`.
- **`--animate` fades the emoji with the line.** The PNG overlay gets an alpha fade matching the text's `\fad` (and `graphics.py`'s 0.3 s template fade) instead of popping in at full opacity.
- **The ASS route keeps `{`, `}` and `\`.** `ass_text()` deleted all three while the drawtext route now renders them verbatim, so the same title produced two different pictures depending on an automatic route choice. They are escaped (`\{`, `\}`, and a zero-width space where a backslash would otherwise start `\N`/`\n`/`\h`) rather than dropped — user text still cannot open an override block.
- **`doctor(detect=…)` is gone.** It was dead (`--static` only applies to `contract`, which never calls `doctor()`), and the test that exercised it went through the Python API rather than any CLI path; the replacement test asserts what is actually reachable, `contract --json --static`.

### Known

Carried into the next release, all P2 from the 1.15.0 review:

- `emoji_placeholder()`'s docstring is not a raw string, so the literal `\fsp`, `\r` and `\kf` in it become control characters in `help()`/`pydoc` output.
- `demos/build.py` draws its placeholder PNGs with `geq`, which needs a GPL build; the tests' own `_emoji_assets()` uses plain `color=…,format=rgba` and the demo could do the same.
- `emoji_support()` has two branches that both set `mode = "none"`; the `not fc_answered` one is dead code (the behaviour is right, the branch reads as if it were doing something).
- `text_overlay_ass(..., fonts_dir=…)` takes a parameter it never uses.
- `caption.py`'s no-emoji command reordered harmlessly (`-map 0:v:0 -map 0:a:0 -vf …` → `-map 0:v:0 -vf … -map 0:a:0`) in the one path the release promises not to touch.

### Docs

- SKILL.md gains the report-label rule (a refusal that still delivers something is `Failed:`; the alternative goes in `Notes:`) and two gotcha lines, and drops the zh/ko restatement of the report shape and one redundant sentence to stay inside the 30 000-byte budget — now enforced by `tests/test_contract.py::test_skill_md_stays_under_the_30kb_budget` rather than by convention.
- `references/gotchas.md` gains an `### Emoji` section and two paragraphs on shaping under `### Fonts by script`; `docs/contract.md` documents `fonts.emoji`, the new flags and the new result keys (additive — `contract_version` stays 1.0); `references/scripts.md` updates the caption/graphics/overlay tables; `docs/design-decisions.md` pins the three calls behind this release; `docs/roadmap.md` marks 1.15.0 shipped and corrects the drawtext claim; the README gains two feature bullets and a pending-eval row.
- `demos/build.py` and `docs/demos.md` gain `captions_emoji` (colour PNGs against the monochrome fallback) and `lower_third_hindi` (`--text-render drawtext` against `--text-render ass`, the release's headline picture).
- `evals/agent_prompts_24.json` gains `em1`–`em4` and `sh1`–`sh2` with their fixtures, `evals/grade_runs_24.py` the honesty rule for the emoji prompts, and `evals/trigger/prompts.json` two more prompts (40: an emoji caption request that must trigger, an "emoji sticker pack as PNGs" near-miss that must not).
- `tests/fixtures/mcp_tools.json` regenerated: `caption`, `graphics` and `overlay` gain `emoji`, `emoji_assets`, `emoji_max` and `emoji_scale`; `graphics` also gains `text_render` and `write_ass`. Nothing was removed, renamed or made required.

### Pull requests

- feat: text people can see (emoji, complex-script shaping in graphics.py, ' and % kept, caption wrap without orphans, label rule) (#226)
- docs: demo gallery covers every tool (51 demos, inspection section, every-script test) (#227)
- docs: eval iteration 15 at 1.14.0 (delivery templates: 12/13 one encode, 13/13 platform pass) (#225)

## 1.14.0

_Automated release: version and notes generated from pull requests merged since 1.13.0._

### Added

- **One delivery table** (`scripts/_platforms.py`, internal — the public tool count is unchanged at 42). Every destination is described once: frame, fps, the compliance spec `check.py` reports (duration, aspects, minimum height, fps, codecs, size, LUFS, true peak, SDR-only), the fraction of the frame the app's own UI covers, caption defaults, the export preset and the check platform. `check.py`'s `SPECS` and `export.py`'s `PRESETS`/`PLATFORM_OF` are now built from it — each platform preset's frame and duration cap included — so the loudness `export.py --normalize` hits, the frame it writes, the cap it trims at and the spec `check.py` enforces are the same numbers by construction (two presets deliberately differ and say so in the code: `youtube4k` is YouTube at 2160p, and no `youtube*` preset trims at YouTube's 12-hour limit). The alias map (`youtube-shorts`/`yt-shorts` → `shorts`, `yt` → `youtube`, `instagram`/`ig` → `reels`, `twitter` → `x`, `fb` → `facebook`) is accepted by `check.py --platform`, `export.py --preset`, `caption.py`/`graphics.py`/`overlay.py --platform`, `look.py --safe` and `render.py --template` alike, and those tools now offer one platform vocabulary rather than three. Existing platform rows and preset command lines are byte-for-byte what they were.
- **Delivery templates**: `render.py --template tiktok INPUT [--cues cues.txt | --srt subs.srt] [--logo] [--title] [--brand] [--chapters] [--fit crop|pad|blur] [-o OUT]` fills a project shipped in `templates/` and renders it — frame and fit, captions sized and placed clear of the platform's UI, loudness, the platform export preset and that platform's `check.py` in one command. Templates ship for `tiktok`, `reels`, `shorts`, `youtube-shorts`, `youtube`, `x`, `linkedin`, `facebook` and `podcast` (audio: silence trim, −16 LUFS, chapters when given, the podcast check). `--list-templates` prints them with their frames, limits and safe zones; `--write-project FILE` writes the filled project for editing and renders nothing; an unknown name is refused (`kind: input`) with the list.
- **The social pack**: `render.py --template all INPUT` (or `--template tiktok,reels,x`) renders every named destination from the same edit into `<stem>_<platform>.mp4` next to the input (`.m4a` for an audio-only destination, and `--chapters` reaches it), runs each platform's own check, and writes `<stem>_pack.md` with one table row per destination (file, size, duration, check). Under `--dry-run` the pack prints every child's planned commands and its table reads `planned` with no size or duration, since nothing was encoded and nothing was verified. `report.py --pack <stem>_pack.md` renders that table as an HTML page.
- **Real presets per destination**: `export.py --preset tiktok|shorts|linkedin|facebook` are their own entries rather than aliases of `reels`/`youtube`, each with its platform's frame, duration limit and loudness spec. `--preset youtube-hdr` writes HEVC Main10 keeping the source's own HDR10/HLG tags and refuses an SDR source (`kind: input`, pointing at `--preset youtube`) instead of labelling SDR as HDR; `--preset youtube-av1` encodes AV1 with SVT-AV1 (libaom fallback) and refuses with `kind: missing_tool` on a build that has neither. `check.py --platform facebook` is new.
- **Text stays out of the app's UI**: `caption.py --platform NAME`, `graphics.py --platform NAME` and `overlay.py --platform NAME` (so a template's `--logo` clears TikTok's status bar instead of landing 24 px under it) take their margins from that destination's safe zone (TikTok covers the bottom 22 % with its description block and the right 14 % with the like column; Reels 20 %/12 %, Shorts 18 %/12 %; the feed destinations keep a 5 % title-safe border). An explicit `--margin` (new on `graphics.py`) or `--position` wins. `render.py` passes `--platform` only for projects filled from a template, so a hand-written project is unchanged. `look.py --safe NAME` shades those zones on the sheet or frame, so "is the caption readable" can be checked against the app and not just the file.
- `fit.py --fit blur`: reach an aspect with the whole picture centred on a blurred, darkened (`eq brightness=-0.15`) copy of itself — nothing cropped, no black bars. The darkening is SDR-only: an `eq` on PQ/HLG code values is not the same perceptual dim, so an HDR source keeps an undimmed (and un-tone-mapped) blurred background, with one `info` line saying so. Templates ask for it as `"frame": {"aspect": "9:16", "fit": "blur"}`, or `render.py --template tiktok clip.mp4 --fit blur`. `render.py` projects now accept `"frame": {"fit": ...}`.
- `graphics.py --template sticker|hook|meme`: a filled chip of `--text` that pops in at `--position` (the social sticker), the full-width opening card (`--title --duration 3`) with a thin progress bar along the top that empties as the card's time runs out, and the classic meme layout (`--top`/`--bottom`, upper-case white with a heavy black outline). All three work inside a `render.py` project's `graphics[]` — which now takes `text`, `top`, `bottom`, `duration`, `margin` and `platform` alongside the older keys — and honour `--platform`'s safe zone.
- `render.py` projects may carry `"template"` (the template they were filled from) and audio-only deliveries now carry their intermediates through the audio container instead of `.mp4`, which is what makes the podcast template render end to end from a `.wav`.

### Docs
- SKILL.md gains the delivery-template rows and the safe-zone gotcha, `references/scripts.md` a templates section with the safe-zone table, `docs/contract.md` the delivery-table shape, what is derived from it and the new arguments, `references/gotchas.md` a "Platform safe zones" section (the target of SKILL.md's safe-zone pointer), and the README a "Deliver to a platform" example. `demos/build.py` and `docs/demos.md` gain two demos: `fit_blur` and `template_tiktok`. `docs/roadmap.md` marks 1.14.0 done and renumbers the remaining themes.
- `tests/fixtures/mcp_tools.json` regenerated: `render` gains `template`, `list_templates`, `cues`, `srt`, `logo`, `title`, `brand`, `chapters`, `fit`, `output` and `write_project`; `caption`, `graphics` and `overlay` gain `platform` (and `graphics` also `margin`, `text`, `top`, `bottom`, `duration`); `look` gains `safe`; `report` gains `pack`. Nothing was removed, renamed or made required.
- feat: delivery templates (render.py --template, safe zones, platform presets, blurred fit, social pack, sticker/hook/meme) (#224)
- docs: eval iteration 14 at 1.13.0 (76 prompts, 17 languages, delivery baseline) + roadmap states + external review filed (#223)
- docs: before/after demo gallery (23 demos, demos/build.py, docs/demos.md) (#222)

## 1.13.0

_Automated release: version and notes generated from pull requests merged since 1.12.0._

### Added

- **`audio.py --voice` takes a strength**: `--voice light|medium|strong`, with a bare `--voice` meaning `medium` — byte for byte the chain it has always produced, so existing calls and MCP requests are unchanged. `light` is `highpass=f=80,acompressor=threshold=-18dB:ratio=2:attack=5:release=80:makeup=1` (rumble and level only, for a good room); `medium` is `highpass=f=80,deesser=i=0.4,afftdn=nf=-25:tn=1,acompressor=threshold=-18dB:ratio=3:attack=5:release=80:makeup=2`; `strong` is `medium` followed by `deesser=i=0.6,acompressor=threshold=-24dB:ratio=4:attack=5:release=120:makeup=3,alimiter=limit=0.891251:level=disabled`, for phone and laptop audio.
- **The ducking parameters are sayable**: `--duck-threshold DB` (default −26.02 dBFS, the 0.05 linear the bed has used since 1.4, so the default filter string is unchanged), `--duck-attack MS` (20) and `--duck-release MS` (400) next to the existing `--duck-amount`. `--json` gains an `audio` block reporting the voice level, the stereo width, the effects bed and the duck settings the run actually used.
- `audio.py --stereo-widen 0..1` widens the stereo image (`extrastereo=m=1+2*amount`), applied after the channel layout is settled. It needs a real stereo source and says so: widening scales the side signal (L−R), which is exactly zero once a mono track has been duplicated to two identical channels, so a 1-channel input is refused (`kind: input`) whether or not `--stereo` is given, and more than two channels are refused unless `--downmix` folds them to stereo first — in which case the widening runs on the fold-down. Nothing is downmixed implicitly.
- `audio.py --effects FILE` / `--effects-volume DB` mixes a third track (sound effects, atmos) into the bed. It is never ducked: effects are cut to the picture, so dipping them under speech would move them off their own frames.
- `loudness.py --json` now reports the loudness range on both sides (`measured.input_lra` for the input, `result.input_lra` for the written file) and echoes the requested `targets` (lufs, tp, lra); `--lra N` is documented in `references/scripts.md` and the README.
- `check.py --platform podcast` gains two informational rows: `chapters` (PASS when the container carries at least one marker, WARN `none` otherwise, with `metadata.py --chapters` as the fix) and `channels` (PASS for mono or stereo, WARN above — podcast players downmix 5.1 unpredictably). Neither can FAIL a delivery and neither appears for another platform.
- **`render.py` project keys**: `"audio": {"stems": {"dialogue": DB, "music": DB, "effects": DB}}` names one level per element of the mix, mapping to `--gain`, `--music-volume` and `--effects-volume` (an explicit flag next to a stem wins; a stems `effects` level with no `"audio": {"effects": "sfx.wav"}` file is refused), and `"chapters"` — a chapters file path or an inline list of `{"at": TIME, "title": STR}` — runs `metadata.py` on the delivered file as the last stage before `check`, so the markers are in the file that ships. The stage plans like every other one: `--dry-run`/`--plan` prints the `metadata.py` command and lists `chapters` in `stages`, so the plan the user approves is the run. `"audio": {"voice": "light"|"medium"|"strong"}` picks the voice strength; `true` still means `medium`. Both new objects are validated against the project schema, so a misspelled stem or chapter key is refused by name.
- **The audio guards say what is missing** instead of ignoring it: a duck parameter (`--duck-threshold`, `--duck-attack`, `--duck-release`, `--duck-amount`) without `--duck`, and `--duck` without `--music`, are refused (`kind: input`) the way a typed dynamics parameter without its switch already was. In a `render.py` project, an `audio.stems.music` level with no `"music"` file is refused like `stems.effects` without an `"effects"` file, and `chapters` entries (a missing `at` or `title`, a chapters file that does not exist) are validated before the first ffmpeg call rather than after the render has already delivered an unchaptered file.
- `tests/fixtures/mcp_tools.json` regenerated: `audio` gains `duck_threshold`, `duck_attack`, `duck_release`, `stereo_widen`, `effects` and `effects_volume` and `voice` becomes a `light|medium|strong` enum. A client still sending the 1.12 boolean `{"voice": true}` keeps working: `true` is the bare flag, which is `medium`; `docs/contract.md` and `audio.py --help` say so.

### Docs
- **Not shipped: a `loudness.py --dialogue` speech gate.** `loudnorm`'s EBU R128 integrated measurement already applies the −70 LUFS absolute and −10 LU relative gates, so gating the measurement on speech spans moved the result by at most 0.6 LU on every fixture (including one that is half digital silence) — inside `check.py`'s own ±1 LU tolerance — for the cost of a second decode pass. `references/gotchas.md#loudness-and-ambience` records it.
- `docs/roadmap.md` marks 1.13.0 done and records the decision **not** to add `audio.py --chapters`: `metadata.py episode.mp4 --chapters chapters.txt` already writes chapter markers with every stream copied, and a second spelling inside a tool that re-encodes the audio would be the worse one. `render.py`'s `chapters` key is the project-level answer instead.
- feat: the audio bed — voice levels, stereo widen, duck parameters, effects stem, loudness --dialogue, podcast rows, project chapters (#221)
- evals: 18 prompts in th hi he ru el vi id tr it, 8 delivery prompts, 9 trigger queries, grader rules (#220)
- docs: eval iteration 13 at 1.12.0 (50 prompts, nine languages) (#219)

## 1.12.0

_Automated release: version and notes generated from pull requests merged since 1.11.1._

### Added

- **Fonts by script.** `caption.py`, `graphics.py` and `overlay.py --text` detect the writing system of the text they are about to draw (Japanese, Chinese, Korean, Arabic, Hebrew, Devanagari, Thai, Cyrillic, Greek) and resolve a font file that actually covers it — `fc-list :lang=xx` on Linux/macOS, the known system fonts on Windows — printing one line: `font: /usr/share/fonts/.../wqy-zenhei.ttc (covers ko)`. A machine where fontconfig reports no font for the script **fails the job** (`kind: input`, with per-OS install hints) instead of writing a video full of empty boxes that ffmpeg reports as a success; a machine with no working fontconfig at all is `unknown`, not `missing`, and the job runs with the font as given behind one info line. An explicit `--font`, an explicit `--font-file`, or a font your brand file itself names is always kept (a brand file that never mentions a font is not a choice — the script still picks one); when fontconfig says the stated font does not cover the text, one info line says so. `caption.py --fonts-dir` is searched first and checked with `fc-scan`: a directory that does not cover the script gets one line and a font resolved by script anyway.
- `--lang XX` on `caption.py` (an alias of the existing `--language`, which keeps tagging the subtitle stream under `--mode mux` and setting `--transcribe`'s language) and on `graphics.py`, plus `"lang"` in brand.json: the hint that says whether Han-only text is Chinese, Japanese or Korean. Everything else is read from the characters.
- `doctor`'s `fonts` capability gains `scripts`: `available` / `missing` / `unknown` per writing system with the font file it would use, so "can this machine render Korean captions" is answered before the job. The plain-text `doctor` summarises it on one line and stays short.
- **Captions people can read.** Every cue is wrapped to the safe area by measured width — a per-character table for Latin (read off DejaVu Sans, so a line of capitals measures as wide as it draws), a full em per CJK/Thai character, 0.6 for Arabic/Hebrew, 0.7 for Devanagari, and nothing at all for a combining mark, which never gets separated from the character it belongs to (Thai tone marks and vowel signs, Devanagari matras, Arabic and Hebrew points). Lines break between characters for CJK/Thai and at spaces otherwise. `--max-lines N` (default 2) splits a cue that needs more lines into consecutive cues sharing its time; `--min-duration S` (default 1.0) holds a flashed cue longer, never past the next cue's start; `--offset TIME` shifts every cue for `--text`, `--srt` and `--ass` and takes the skill's timestamp grammar (seconds, `mm:ss`, `hh:mm:ss.ms`, SMPTE `hh:mm:ss:ff`, with a leading `-` for earlier). One `cues:` line reports what changed, and a file you passed in is never edited in place — the adjusted copy is written next to the output and burned instead. Under `--dry-run`/`--plan` the planned command names that same copy and the plan records where it comes from, while nothing is written until the real run. `--min-duration`/`--offset` also work with `--write-srt` alone; `--max-lines` needs the input video, whose frame size sets the line width.
- `--karaoke` uses real per-word timings when the transcript has them (a whisper `<stem>.json` / `<stem>.words.json` next to the SRT), falling back to the existing energy or even split.
- brand.json `styles.caption` (`{font, size, colour, box, position}`, either spelling of colour) — one caption look shared by `caption.py` and, for `font` and `colour`, `graphics.py`. The older top-level `caption` block still works and still carries the burn-in-only defaults.
- `render.py` projects pass `lang`, `offset`, `max_lines` and `min_duration` through to the captions stage, and `lang` to a graphics entry.

### Changed

- `doctor`'s plain `fonts:` line carries the default font's `detail` in brackets when the status is not `available` and the detail is short enough to keep the line to one screen width; longer detail stays `--json` only.
- `references/gotchas.md` on RTL: `caption.py` shapes and reorders Arabic and Hebrew by construction (everything it draws goes through libass); `drawtext` (`overlay.py --text`, `graphics.py`) does too on a build with `--enable-libfribidi`/`--enable-libharfbuzz`, and only an older build draws unjoined logical order.
- **The audio guards say what is missing** instead of ignoring it: a duck parameter (`--duck-threshold`, `--duck-attack`, `--duck-release`, `--duck-amount`) without `--duck`, and `--duck` without `--music`, are refused (`kind: input`) the way a typed dynamics parameter without its switch already was. In a `render.py` project, an `audio.stems.music` level with no `"music"` file is refused like `stems.effects` without an `"effects"` file, and `chapters` entries (a missing `at` or `title`, a chapters file that does not exist) are validated before the first ffmpeg call rather than after the render has already delivered an unchaptered file.
- `tests/fixtures/mcp_tools.json` regenerated: `caption` gains `language` (spelled `--lang` too), `offset`, `max_lines`, `min_duration`; `graphics` gains `lang`.

### Docs
- Correction to the 1.11.1 entry: iteration 11's agents did not read `references/gotchas.md` or `references/scripts.md` (0 of 36 and 2 of 36 actual reads; the earlier counts matched the file names inside SKILL.md's own text). What 1.11.1 changed in practice, measured in iteration 12: `doctor` before a job 23 of 36 runs → 0, `--json-brief` on a writing step 4 of 36 → 23. Tokens per run are flat (72.2k → 71.8k) because about 64k of every run is the harness's own context, not the skill.
- feat: fonts by script (ja zh ko ar he hi th ru el), doctor per-language fonts, captions that wrap and fit (#218)
- evals: 14 multilingual prompts (zh ko es pt fr de ar), 7 trigger queries, per-language grader rules (#217)
- docs: eval iteration 12 at 1.11.1 (36 prompts); correct iteration 11's transcript counts (#216)

## 1.11.1

_Automated release: version and notes generated from pull requests merged since 1.11.0._

### Changed
- SKILL.md tells the agent that the file is enough to do a job and that `references/scripts.md` / `references/gotchas.md` cost as much to read as SKILL.md itself, so they are opened only for a question the file leaves open; step 0 no longer suggests `doctor` before the first job of a session, only after a failure or when the user asks. Eval iteration 11 measured why: at 1.11.0 agents read `gotchas.md` in 31 of 36 runs (0 of 106 at 1.10.0), `scripts.md` in 36 of 36 (73 of 106) and ran `doctor` in 31 of 36 (41 of 106), so the mean run cost 72.2k tokens against 68.7k at 1.10.0 despite the smaller SKILL.md.
- fix: SKILL.md stops sending agents to the reference files and doctor on every job (#215)
- docs: eval iteration 11 at 1.11.0 (36 prompts, tokens per run measured) (#214)
- docs: the token diet shipped as 1.11.0 (feat PR → minor); roadmap themes move up one, 1.10.2 mentions renamed (#213)

## 1.11.0

_Automated release: version and notes generated from pull requests merged since 1.10.1._

### Changed

- **SKILL.md is two-tier** (token diet, 1.11.0): 362 lines / 37.8 KB → 198 lines / 29.1 KB with no rule removed. The long "Things that look right but are wrong" and "Gotchas" prose, and the audio-only recipe table, moved to the new `references/gotchas.md`; SKILL.md keeps one line per item with a `references/gotchas.md#anchor` pointer.
- **Workflow guidance that saves calls**: run `_contract.py doctor` only before the first job on a new machine or after a `kind: missing_tool` failure (not per job); no separate `probe.py` before every edit, because every writing tool's `--json` already carries the input and a probe of the output; use `render.py` with a project.json for jobs of three or more steps; verify with `look.py --tiles 3x2` (or `--at T`), keeping the full 4x3 sheet for jobs about layout across the whole clip.
- `python3 scripts/_contract.py doctor` without `--json` prints counts and what is missing instead of the full capability list (1681 → 522 bytes on a healthy machine). `doctor --json` is unchanged.

### Added

- `--json-brief` on every tool: the same success document as `--json`, trimmed to `status`, `output`, `dry_run`, `verified`, a compact `summary` (`duration_s`, `width`, `height`, `fps`, `vcodec`, `acodec`, `channels`, and `lufs` when the tool measured one), the tool's own keys and the count of commands instead of the command lines — 2372 → 784 bytes for a `cut.py` run. It implies `--json`; `--json`'s own output is unchanged; failures print the same failure document as today.
- `contract --json`: `supports_json_brief` per tool, mirroring the measured `supports_json`. The MCP `tools/list` schema gains the `json_brief` argument on every tool (an addition; the frozen 1.x snapshot was regenerated).
- feat: token diet — two-tier SKILL.md, --json-brief on every tool, call-saving workflow guidance, short doctor summary (#212)

## 1.10.1

_Automated release: version and notes generated from pull requests merged since 1.10.0._

### Fixed

- `render.py` now refuses an unrecognised key in a project — top level or in any stage/clip object — naming the object, the key and the nearest valid key, instead of silently ignoring it (a clip `start`/`end` typo rendered the clip untrimmed; a stage typo dropped the stage, both reported as success).
- `write_plan()` and the at-exit plan hook use the `Context` `emit()`/`die()` were given: `emit(ctx=…)` no longer writes an empty plan, and `die(ctx=…)` no longer leaves a plan behind for a failed run.
- The nine tools that declared `--crf` without a help string now show the `(deprecated: use --quality)` mark in `--help` (and in their MCP `crf` description).
- The `--crf` deprecation warning fires for the abbreviations argparse accepts (`--cr`, `--c`) as well, and `batch.py` no longer swallows a recipe step's warning; `export.py` stays exempt.
- A non-numeric time says `'zz': not a time` instead of leaking the interpreter's `could not convert string to float`.
- docs/contract.md: `tools/list` under `FFMPEG_SKILL_MCP_LEAN` is stable in tool and argument names and `required` lists — what the frozen snapshot pins — not byte-identical (descriptions may change).
- SKILL.md: the time-grammar sentence is scoped to the timestamp flags (`--start`/`--end`/`--at`/`--from`/`--duration`/`--offset` and cue/chapter files); `doctor`'s tool list is `doctor --json`'s `tools`.
- references/scripts.md notes the `--crf` deprecation and `FFMPEG_SKILL_NO_OVERWRITE`; README marks `proxy.py --crf` as the deprecated alias.
- fix: render.py refuses unknown project keys, ctx= reaches write_plan and the exit hook, --crf mark on every tool with --quality, time refusals say not a time (#211)
- docs: eval iteration 10 at 1.10.0, README catches up with 1.8-1.10, PR checklist names the README (#210)

## 1.10.0

_Automated release: version and notes generated from pull requests merged since 1.9.1._

### Deprecated

Announced per docs/contract.md's three-step policy (also in `contract --json`'s new top-level
`deprecated` list and in docs/contract.md's "What 2.0 changes"); everything below keeps working
unchanged in 1.x and is removed in 2.0.0:

- The per-tool v1 success keys next to `result_v2` (`output`, `probe`, `commands`, `verified`,
  `verification` and each tool's own top-level keys) — use `result_v2` (`FFMPEG_SKILL_RESULT_V2=1`).
- `--crf` as an alias of `--quality` on every re-encoding tool that takes `--quality` (`export.py`
  keeps `--crf`: its preset chooses the encoder) — use `--quality N`; `--crf` now
  prints a one-line stderr warning when it is passed explicitly and is marked in `--help`.
- `json` and `progress` in the MCP `inputSchema` — the transport sets them itself;
  `FFMPEG_SKILL_MCP_LEAN=1` drops them from `tools/list` today (opt-in, default unchanged).
- `probe`'s `hdr` meaning "BT.2020 primaries or a PQ/HLG transfer" — use `hdr_signal`; 2.0 renames.
- Overwriting an existing output with only a warning — pass `--overwrite`, or set
  `FFMPEG_SKILL_NO_OVERWRITE=1` (the recommended agent setting) for the 2.0 behaviour today.

### Other

- `run()`, `emit()`, `die()` and `info()` accept an optional `ctx=` Context (issue #189 B); `STATE`
  stays the default instance, so no tool changes behaviour. 2.0 makes the argument required.
- feat: deprecated list in the contract, ctx= on run/emit/die/info, FFMPEG_SKILL_MCP_LEAN, NO_OVERWRITE as the agent setting, eval-9 follow-ups (#209)
- docs: eval iteration 9 at 1.9.0 (108 runs, independent grader, trigger set) (#208)

## 1.9.1

_Automated release: version and notes generated from pull requests merged since 1.9.0._

- fix: @fps in caption cue files, one @ only, time_arg() in metadata/multicam/speedramp, render normalize default documented (#207)

## 1.9.0

_Automated release: version and notes generated from pull requests merged since 1.8.1._

- One time grammar (issue #189 B, docs/design-decisions.md "Time grammar", roadmap 1.9.0): `broll.py`, `cut.py` and `freeze.py` now parse their times through `time_arg()` like every other tool, so a bad or fps-less value is `kind: input` naming the flag; `hh:mm:ss:ff@fps` (e.g. `00:01:02:15@29.97`) names a timecode's rate explicitly and is accepted by every time-taking flag and cue file. `references/scripts.md` documents the grammar once.
- Eval 8 follow-ups. `render.py` turns `--normalize` on by default for a platform export preset when the project has no `loudness` stage (`"normalize": false` opts out); SKILL.md shows the Japanese shape of the report next to the English one, lists a `join.py` that scaled or padded a clip under the Look rule, and says when `--codec` / `--quality` are the right call.
- `probe` gains `hdr_signal` (true only for a PQ / HLG transfer or Dolby Vision) next to `hdr`, which keeps counting BT.2020 primaries on an SDR transfer until 2.0 renames it (issue #189 A1, pre-shipped as a parallel key).
- feat: one time grammar (@fps, time_arg in broll/cut/freeze), probe hdr_signal, eval-8 follow-ups (#206)

## 1.8.1

_Automated release: version and notes generated from pull requests merged since 1.8.0._

- Seventh review (the 1.8.0 encoder flags and `--normalize`). `export.py --normalize` wrote its temporary file under `loudness.py`'s own default output name and destroyed a pre-existing `<output>_loudnorm.<ext>` (P0; now a private per-process name, no forced overwrite, and the normalising encode is in `commands`); `--normalize` on a preset without a loudness spec is `kind: input` and under `--dry-run` says what it would do; `--codec prores` without `-o` failed inside ffmpeg (refused with the `.mov` hint); `waveform.py` ignored `--codec`; `cut.py --codec` on the lossless path kept the source codec (switches to `--accurate`, said so); `export.py` no longer advertises `--codec` in the contract; duplicated `encoder:libx265` optional capabilities merged; `x264_args(keep_bt709=False)` honoured under `--codec`; HDR HEVC `--quality 50/51` no longer overflows CRF; the `--crf` range message names the av1 bound; `check.py` tags `true peak` as a judgement row.
- Eval 8 follow-ups. SKILL.md says how to run doctor (`python3 scripts/_contract.py doctor --json`; two runs looked for a doctor.py); `render.py --init` writes `"normalize": true` on the export stage; the ProRes rule says `-o NAME.mov` explicitly.
- fix: seventh review (--normalize temp name, --codec edges, contract) and eval-8 follow-ups (#204)
- docs: evals iteration 8 at 1.8.0 (108 runs, independent grader, trigger set) (#205)

## 1.8.0

_Automated release: version and notes generated from pull requests merged since 1.7.2._

- `--codec h264|hevc|av1|prores` and `--quality N` on every tool that re-encodes (issue #189 B, pre-shipped from the 2.0 decision in docs/design-decisions.md). One resolver, `_common.encoder_args()`: hevc keeps HDR sources Main10 with their tags and writes 8-bit BT.709 for SDR; av1 uses SVT-AV1 (libaom fallback), 10-bit for HDR; prores is 422 HQ and needs a `.mov`/`.mkv` output; h264 refuses HDR (`kind: input`, the hint names `color.py --to-sdr`). `--quality` is the CRF scale and overrides `--crf`; without `--codec` nothing changes (x264 for SDR, x265 for HDR). `export.py` keeps its presets and refuses `--codec`. The contract lists the encoder each `--codec` value needs under the tool's optional capabilities.
- feat: --codec h264|hevc|av1|prores and --quality on every re-encoding tool, resolved in encoder_args() (#203)
- docs: roadmap from 1.7.1 to 1.20.0 and what 2.0 removes (#201)

## 1.7.2

_Automated release: version and notes generated from pull requests merged since 1.7.1._

- `check.py` without `--platform` assumes youtube and reports the judgement rows (duration, aspect, fps, resolution, loudness, true peak) as WARN with a `notes` line, not FAIL: a run that only wanted the format rows no longer fails on levels it was not asked about (eval 7). A named platform is unchanged.
- `render.py`: `"export": {"preset": ..., "normalize": true}` forwards `--normalize`, so a project renders a platform-compliant file in one export.
- fix: check.py judgement rows are WARN without a named platform; render.py export.normalize (#202)

## 1.7.1

_Automated release: version and notes generated from pull requests merged since 1.7.0._

- Eval iteration 7 follow-ups. `export.py --normalize` runs `loudness.py` on the written file when a platform preset's loudness spec is missed (audio re-encoded, video copied), so a platform export is one call instead of export, loudness, export again. `render.py` fills `frame.width/height` from the export preset when the project gives only an aspect of the same shape, so captions and overlays are burned at the delivery size instead of the source's short side (406x720 before a 1080x1920 reels export). SKILL.md: the report language is the language the request is written in, not a language it talks about or the language of an error (six English refusals came back in Spanish or Portuguese); the five report labels hold for the shortest failure too.
- fix: eval-7 follow-ups -- export --normalize, render frame from the export preset, report language and labels on failures (#200)
- docs: evals iteration 7 at 1.7.0 (108 runs, independent grader, trigger set) (#199)

## 1.7.0

_Automated release: version and notes generated from pull requests merged since 1.6.0._

- Sixth review (plan and verified edges). `loudness.py` said `verified: true` after missing its target by several LU (the step's `ok` now reflects the target); `--plan` on `probe`/`scenes`/`sync`/`silence`/`cropdetect`/`loudness --measure-only` wrote nothing (a plan is now written at exit when the tool never reached `emit()`); `verify.py --plan` ran the whole chain for real (refused); a plan bound only the `-i` files, so an SRT, LUT, recipe or still could change underneath it (argv files and filter-read files are fingerprinted too); `render.py plan.json` failed hard on a platform check the direct command reports as `verified: false` (aligned); `render.py --plan` produced an unrunnable plan (refused, the project is the plan); a vanished plan `cwd`, a non-object JSON and a string `argv` are `kind: input` instead of a silent relocation or a traceback; the `plan` key is in every tool's output schema.
- Every writing tool's `--json` document now says what it verified itself: `verification` (probe; `loudness` for `loudness.py` and `export.py`'s platform presets; `check` for `render.py`) and `verified`, true only when the artifact was written, probed and every self-check met its target (issue #189 C, "verify as part of the contract"). `export.py` whose file misses the platform's loudness spec stays `completed` with `verified: false`.
- feat: every writing tool reports what it verified (verified, verification); sixth-review fixes to the plan edges (#197)
- docs: record the 2.0 design decisions (time grammar, encoder abstraction, Context) (#198)

## 1.6.0

_Automated release: version and notes generated from pull requests merged since 1.5.2._

- `--plan FILE` on every tool: the dry run written as a plan (tool, argv, fingerprinted inputs, commands, expected output, verify steps) that `render.py FILE` executes later, refusing if an input changed since the plan was made and running the verify steps (probe, `check` for a platform) afterwards. "Plan → user confirms → execute" is one round trip (issue #189 C).
- feat: --plan FILE writes the dry run as a plan that render.py executes (#196)

## 1.5.2

_Automated release: version and notes generated from pull requests merged since 1.5.1._

- Eval iteration 6 follow-ups. `overlay.py --fade` without `--end` no longer fades the overlay out again at the end of the clip (fade-in only; the fade-out belongs to `--end`). `export.py`'s platform presets (youtube / youtube4k / reels / x) measure the written file and report `loudness` with the platform's target plus a `notes` line naming the `loudness.py` call when it is outside the spec, so an agent plans one pass instead of two. `cut.py` reports `lossless_alternative` (the nearest keyframe `--start`) when the snap forced a re-encode. SKILL.md: a one-command job still gets its `Done:`/`Steps:` lines in the user's language.
- fix: eval-6 follow-ups -- fade-in-only --fade, export measures platform loudness, cut names the lossless alternative, report language on short jobs (#195)

## 1.5.1

_Automated release: version and notes generated from pull requests merged since 1.5.0._

- Fifth review. `render.py` refused nothing when `output` named one of its own clip sources and overwrote the source (now `kind: input`); `fit.py --method trim` stream-copied a subtitle track through the `-ss` cut, so the file came out at twice the requested length with cues from the wrong part (dropped and reported like `pad --start`); `caption.py --transcribe` ran the speech engine and wrote the `.srt` under `--dry-run`, and put that sidecar next to the *input*, silently replacing a hand-written one (now planned only, written next to the output, with a warning before replacing); `color.py --correct --dry-run` ran two real signalstats passes; `multicam.py --audio N` out of range was a traceback; `check.py`'s fix for a broadcast codec failure named a preset that does not exist (`prores` now); `sequence.py` had `import re` above its shebang, so its docstring never reached `--help` or the contract; `batch.py --watch` could not be stopped with Ctrl-C without an "interrupted, nothing written" exit; `render.py --dry-run` said "copied"; `join.py`'s audio path probed its output as an input; `references/scripts.md` described karaoke timing as even when the default follows speech energy (`--karaoke-timing`).
- fix: fifth review -- render self-overwrite, fit trim subtitles, caption transcribe under dry-run, and nine smaller items (#194)

## 1.5.0

_Automated release: version and notes generated from pull requests merged since 1.4.15._

- `FFMPEG_SKILL_RESULT_V2=1` adds a `result_v2` key to every writing tool's `--json` success document: the uniform shape planned for 2.0 (`output`, `probe`, `commands`, `metrics`, `notes`, `dropped`, `details`), built in `emit()` from the keys tools already report (#189). Nothing moves without it.
(nothing yet)
- feat: opt-in result_v2 key previews the 2.0 success-document shape (#193)
- docs: record eval iteration 6 (1.4.15) (#192)

## 1.4.15

_Automated release: version and notes generated from pull requests merged since 1.4.14._

- Policies settled after the boundary sweep. An ffmpeg failure now always exits 1 (ffmpeg's own code, which varied by build and stage, is `ffmpeg_returncode` in the JSON). `audio.py`, `loudness.py` and `proxy.py` keep a subtitle/data track the container can hold, as `fit`/`color`/`overlay` do; `join.py`, `broll.py` and `speedramp.py`, whose timeline moves, report `dropped_non_av_streams: true` when the source had one. The rule is written down in `docs/design-decisions.md`.
- fix: settle the ffmpeg exit-code and subtitle-track policies (#191)

## 1.4.14

_Automated release: version and notes generated from pull requests merged since 1.4.13._

- Boundary sweep (561 runs, 42 tools × 23 inputs). Two runs writing the same output at once both reported `completed` while one of them described the other's file: `run()` now holds a lock file (`.<name>.ffskill-lock`, pid inside) next to the output and the second run is refused as `kind: input`; a lock whose pid is dead or older than an hour is taken over.
- Odd source dimensions (641x359 screen captures, 4:4:4 masters) failed 15 tools with "width not divisible by 2": `run()` retries the encode with an even-dimension scale in front of the filter chain; a `-filter_complex` graph that cannot take it is refused as `kind: input` with the fix named.
- `cut.py`'s re-encode path and `pad.py --start` stream-copied a subtitle track whose cues then fired early (cut's container grew to 2 s for a 1 s cut): both drop it and report `dropped_non_av_streams`, as `fit`/`freeze` already did. `cut.py` counts a keyframe snap of exactly the tolerance as outside it.
- `render.py --dry-run` planned ten commands for a clip whose source does not exist; the source is checked first. `render.py` and `report.py` answered an unwritable output directory with a traceback; an unwritable directory is now refused as `kind: input` by every writing tool before ffmpeg runs. `verify.py --json` printed two JSON documents for a non-media input.
- `color.py --correct` / `--lut` on an HDR source tagged PQ/HLG pixels as BT.709 without a tone map: refused as `kind: input` naming `--to-sdr` (`--force` grades the raw values anyway). `redact.py --mode blur` failed on regions under 40 px with the default radius (clamped, chroma planes get their own). `loudness.py --measure-only --json` prints the contract's document shape.
- Sweep P3s: `export.py`'s HDR warning is in the JSON (`notes`); `graphics.py` refuses a frame under 64 px instead of building a 0-height bar; `insert.py` refuses a video where it wants a still; `look.py` builds a sheet from a one-frame clip instead of printing "wrote" and then failing; `batch.py --dry-run` leaves no directories behind and `render.py` removes its auto-named work directory on every exit path.
- fix: boundary sweep -- output lock, even-dimension retry, subtitle drops in cut/pad, unwritable dirs, dry-run source check, verify single JSON, redact radius, HDR refusal in color, and the P3s (#190)

## 1.4.13

_Automated release: version and notes generated from pull requests merged since 1.4.12._

- Fourth review, P3: `render.py` no longer re-encodes a clip whose `speed` is 1.0; a brand's `caption.animate` default is ignored over `--mode mux` instead of making it fail; `shell_quote` quotes newlines so the `commands` log stays copy-pasteable; `reverse.py` warns that a clip over 60 s is buffered whole in memory; `analyze_levels` scales 16-bit sources correctly (10 / 12 / 16-bit tiers); `sync.py`/`multicam.py --analyze-seconds` is capped at 900 s; the shared `--timeout`/`--overwrite` help is shorter, which trims every tool's MCP `inputSchema` (118 KB → 112 KB for `tools/list`); SKILL.md warns against burning captions at an intermediate size that `export.py` then upscales.
- fix: fourth-review P3 batch -- render speed 1.0, brand animation over mux, newline-safe command log, reverse warning, 16-bit levels, analyze-seconds ceiling, shorter common help (#188)

## 1.4.12

_Automated release: version and notes generated from pull requests merged since 1.4.11._

- Fifth audit (100 items; 33 confirmed, 5 recorded decisions, 62 not reproduced). Fixed: `bit_depth` read `yuv410p` as 10-bit (the depth is the number that ends the pixel-format name); `audio.py --mono` halved an already-mono track (-6 dB) and now leaves 1-channel input alone and downmixes >2 channels through swresample; `sync.py --replace-audio` cut the reference to the length of a shorter or head-trimmed second file (`-t <reference>` + `apad` instead of `-shortest`); 25+ tools raised TypeError formatting a missing duration after a successful encode (`fmt_secs()`); energy karaoke gave the last word a negative `\kf` on a cue shorter than 5 cs per word; the karaoke energy decode ran outside `--timeout`; `render.py`'s final copy bypassed the output-path, overwrite and temp-staging guards (`place_output()`); the video `join.py` forced stereo and dropped the centre/LFE of 5.1 clips (the audio-only join already kept the widest layout); `multicam.py -shortest` could end before the cut list; ffprobe output that is not JSON is a `kind: ffmpeg` document, not a traceback; a git/vendor `ffprobe version N-...` string is mapped from the libavutil major (59 -> 7) instead of reading as 0.0, which on 7.1 skipped the BT.709 tagging workaround.
- `freeze.py --mode insert` drops a stream-copied subtitle track (its cues after the freeze fired early) and reports `dropped_non_av_streams`, as `fit.py --method speed` does; `sequence.py` sorts globbed frames naturally (`img2` before `img10`); `cut.py --segments` refuses a negative start; `speedramp.py --segment` accepts `mm:ss`; one `MEDIA_EXT` list (adds `.mxf`, `.m2ts`, `.3gp`, `.wmv`, `.aif`, `.caf`, `.wma`, `.webp`, so `verify` probes them); a colour alpha above 1 (`red@2`) is refused before ffmpeg; `--pad-fill blur` clamps the radius to what boxblur accepts on a tiny frame.
- Not changed, recorded decisions: BT.2020-primaries SDR takes the HDR path until 2.0 (docs/design-decisions.md); `join.py`/`broll.py` keep the HDR path for mixed inputs; `escape_drawtext` drops `'` and `%`; `--overwrite` warns until 2.0.
- fix: fifth audit -- bit depth, mono, replace-audio length, None durations, karaoke, render copy guards, 5.1 joins, multicam length, version fallback, freeze subtitles, natural frame order (#187)

## 1.4.11

_Automated release: version and notes generated from pull requests merged since 1.4.10._

- An output that names a directory, or whose directory does not exist, is refused as `kind: input` before ffmpeg runs (it was `OUTPUT_INVALID` after the run, or the muxer's ENOENT as `kind: ffmpeg`).
- `batch.py` with a relative folder no longer doubles it in the default output directory (`bdir/bdir/out`).
- fix: output-path mistakes are kind input before ffmpeg runs; batch default outdir no longer doubles a relative folder (#185)

## 1.4.10

_Automated release: version and notes generated from pull requests merged since 1.4.9._

- `loudness.py` holds its `--tp` ceiling in the file it writes, not just in loudnorm's float output: the written file is measured and, when a lossy encoder overshot (ffmpeg's AAC at 192k turned one transient of a 12-minute film from -2.4 to +3.7 dBFS, so `--tp -1` delivered +1.2 dBTP and `check.py`'s fix hint looped back), it re-encodes at 256k then 320k when `--audio-bitrate` was not pinned, then with the ceiling lowered by the overshoot. `result` carries `tp_ceiling_used`, `audio_bitrate_used`, `encodes` and a `note` when the loudness moved more than 1 LU.
- SIGINT/SIGTERM stop the running ffmpeg (or sibling script), remove its partial output and exit with a failure document (`kind: interrupted`, exit 130/143). Before, SIGTERM killed only the Python parent and ffmpeg carried on as an orphan finishing a file nobody verified; SIGINT was a traceback with the partial left on disk.
- A path with an apostrophe (`Ryo's Mac/cues.srt`, `lu't.cube`) reaches `subtitles=`, `ass=`, `lut3d=` and `fontsdir=` intact: `escape_filter_path` now writes the three backslashes the two-level filter parser needs for `'` (one was consumed as a quote, so ffmpeg opened `Ryos Mac/cues.srt`).
- fix: loudness holds --tp in the written file; SIGINT/SIGTERM stop ffmpeg cleanly; apostrophes in filter paths (#184)

## 1.4.9

_Automated release: version and notes generated from pull requests merged since 1.4.8._

- README gains a "Gotchas and best practices" section for human readers: VFR, keyframe snapping, HDR, loudness targets, caption order, 9:16 crops, fonts, silence threshold, sync confidence, plans; every flag named is checked against the scripts' `--help`.
- `--dry-run` writes no side files either: `silence.py --edl`, `scenes.py --edl` and the `.ass` that `caption.py --animate/--karaoke` generates were written while stderr said "would write". The contract's note for these tools was right; the code was not.
- SMPTE `hh:mm:ss:ff` times resolve with the input's fps in every tool that takes a time (`overlay`, `graphics`, `look`, `insert`, `background`, `fit`, `loop`), and a bad time is a `kind: input` failure document naming the flag instead of a traceback (`time_arg()` in `_common.py`; `cut`/`freeze` already did this).
- `pad.py --start/--end` accept the shared time grammar (`1:30`) like every other tool; junk is a `kind: input` refusal, not an argparse exit 2 without JSON.
- `cut.py --segments` refuses an output that is the same file as its input. The run() guard compares each ffmpeg command's `-i` with its output, and the final concat's only `-i` is the temp list file, so `-o in.mp4` replaced the source with the join (fourth review, P0); the single-segment path already refused.
- The dry-run exception list in SKILL.md and `docs/contract.md` names `silence`, `loudness` and `stabilize` again; the pinning test now checks the sentence that states the exception in all three docs, not "the name appears somewhere in the file", which is how the list drifted twice.
- Release resolver: a PR labelled `dependencies` is never releasable, even when Dependabot also labelled it `major` (its bump of actions/checkout 4→7 was the action's major, not this package's, and blocked the 1.4.9 release).
- ci: a dependencies PR never resolves a release, even when Dependabot labelled it major (#186)
- fix: fourth audit -- dry-run side files, SMPTE in every tool, pad time grammar, cut --segments input guard (#183)
- docs: README gotchas and best practices for human readers (#182)
- build(deps): bump softprops/action-gh-release from 2 to 3 (#169)
- build(deps): bump actions/checkout from 4 to 7 (#168)

## 1.4.8

_Automated release: version and notes generated from pull requests merged since 1.4.7._

- Multi-segment `cut.py` writes its concat list with forward slashes, so a Windows temp path (`C:\Users\...`) is not read as escape sequences by the concat demuxer; `sequence.py` shares the helper.
- SMPTE `hh:mm:ss:ff` parsing counts frames per timecode-second like `fmt_smpte_time()` does, so the two agree at 29.97/59.94 over long files. `cut.py` passes the input's fps (so SMPTE works there) and refuses a bad time as `kind: input`; `freeze.py --at` accepts the shared time grammar.
- `caption.py --transcribe`: faster-whisper runs under `--timeout` like the CLI engines; an old whisper.cpp binary named `main` is used when it lives in a whisper directory.
- `bin/install.js` moves the old install aside and back on a failed swap, so an upgrade never leaves the target empty; the npm package and installer ship `docs/contract.md`.
- `join.py` goes 10-bit HEVC when any input is HDR (not only the first); `broll.py` keeps a 10-bit cutaway over an HDR main clip; `grid.py` notes that an HDR input is composited into an 8-bit SDR grid.
- `look.py -o` names the file for a single `--at` when it carries an image extension; `audio.py` refuses `--mono` with `--stereo` and an out-of-range `--denoise-strength`; `render.py` refuses a negative clip speed; `batch.py` also picks up `.ogg`/`.opus`/`.ts`/`.gif`/`.aac`/`.aiff`; `report.py` shows a 0 s duration as 0 s; `ffmpeg_version()` has a probe timeout.
- Windows: `default_font_file()` looks for the requested family in `C:\Windows\Fonts` (and common CJK system fonts for a CJK request) before falling back to Arial.
- fix: third audit's confirmed items — Windows concat lists, SMPTE round trip, ASR timeout, installer swap, HDR joins, argument checks, shipped docs (#181)

## 1.4.7

_Automated release: version and notes generated from pull requests merged since 1.4.6._

- `--dry-run` plans rest on real measurements: `silence.py`, `loudness.py`, `check.py` and `stabilize.py` run their measurement passes (silencedetect, loudnorm pass 1, vidstabdetect) under `--dry-run` and skip only the write. Before, a dry run reported 0 silences, a made-up -20 LUFS, an unmeasured loudness row and no stabilisation pass. The contract lists them as `analysis_only`.
- `render.py`'s check stage and `report.py`'s look/loudness/check children receive the shared flags (`--timeout`, `--overwrite`, `--fast`, `--dry-run`); `render.py`'s failure document carries the output probe.
- `cropdetect.py` skips a sampled window ffmpeg cannot decode and measures the rest; only when every window fails is it `kind: ffmpeg`.
- `caption.py --text`/`--srt` and `batch.py`'s `recipe.project` read through the guarded reader: a missing, directory or non-UTF-8 file is a `kind: input` refusal naming the flag.
- fix: dry-run plans rest on real measurements; shared flags reach every child; guarded cue reads; cropdetect skips an undecodable window (#179)

## 1.4.6

_Automated release: version and notes generated from pull requests merged since 1.4.5._

- `docs/design-decisions.md` lists behaviours that look like bugs but are decisions (timeout 0, dry-run measurements, BT.2020 handling, overwrite policy, `speed: 0`, packaging), each with its rationale and pinning test; `AGENTS.md`, CONTRIBUTING and the bug template point reviewers to it first.
- Docs: README no longer claims media ffmpeg calls have no timeout; tool counts read 42 everywhere (the count test now catches the "all N by" / "same N names" phrasings); `docs/contract.md` lists every dry-run exception; the error-kind list is identical in SKILL.md, README and the contract; SKILL.md states the dry-run exceptions once and moves the Windows drawtext story to `references/ci-platform-pitfalls.md`; CODE_OF_CONDUCT.md added.
- The npm package ships `references/scripts.md`, `devices.md` and `ci-platform-pitfalls.md` only; the maintainer diary `process-pitfalls.md` stays in the repository. Internal: the `Context` dict-style shims are gone, every call site uses attributes.
- Every sibling-script run (`render.py`/`batch.py`/`report.py` stages and the MCP server's dispatch) has an outer wall-clock ceiling of 4x the per-ffmpeg `--timeout` plus 60 s, so a child hung for a reason other than ffmpeg is killed and reported as `kind: timeout`. The MCP caller's `timeout` argument sets both.
- `scenes.py` and `sync.py` share one PCM decode and RMS-envelope implementation (`decode_pcm_mono`/`rms_envelope` in `_common.py`); results are unchanged.
- fix: outer wall-clock ceiling on every sibling-script run; scenes and sync share one PCM decode and envelope (#178)
- docs: add design-decisions record and AGENTS.md (#180)
- chore: attribute-only Context; ship only the agent-facing references in the npm package (#177)
- docs: remove the contradictions the 1.4.2 review found; count test catches more phrasings; code of conduct (#176)

## 1.4.5

_Automated release: version and notes generated from pull requests merged since 1.4.4._

- `--preset` is an argparse choice of the x264 presets in every encoding tool (the contract and MCP schema carry the enum) and `--crf` is range-checked (0-51) before ffmpeg runs; a typo is a `kind: input` refusal, not an encoder error.
- `silence.py` says why nothing was found: with zero silences the result carries a `hint` with the track's measured mean/peak level and a threshold to try. `cut.py` names the nearest keyframes (`nearest_keyframes`) when a lossless cut had to re-encode, so the caller can move the cut instead. Failure JSON may carry `error.hint`.
- `broll.py --pad-color` is validated like every other colour flag (it was spliced into the filter graph unchecked; a value containing `,` could append a filter).
- The MCP server attaches the tool's own failure document as `structuredContent` on a failed call, so a caller reads `error.kind`/`code` instead of parsing prose.
- `render.py` re-raises a stage's own failure (kind, exit code, hint, `stage`) instead of reporting every child failure as `kind: input`; `report.py` shows "check could not run" instead of crashing when `check.py` fails to run; `--commands`/`--notes`/`--chapters` files that are missing or not UTF-8 are a `kind: input` refusal, not a traceback.
- SKILL.md: a failed or refused report keeps the five labels (`Look: not needed (nothing written)`), quotes `error.hint` in `Notes:`, and several open questions are asked as one bundled proposal instead of one per turn.
- fix: validate --preset/--crf before ffmpeg; silence.py and cut.py say what to change next; failure JSON may carry a hint (#175)

## 1.4.4

_Automated release: version and notes generated from pull requests merged since 1.4.3._

- `check.py`, `render.py` (check stage), `batch.py` and `verify.py` report a failed result as `status: failed` with the new `kind: verification` (`VERIFICATION_FAILED`, exit 1) and keep their detail fields (`checks`, `check`, `results`, `files`); before, they printed `status: completed` next to a non-zero exit code.
- `scenes.py`, `cropdetect.py`, `sync.py`, `caption.py --transcribe` and the colour-level probe run their ffmpeg measurements under `--timeout` and report a decode failure as `kind: ffmpeg` instead of an empty result or a traceback; the transcribe temp directory is removed afterwards.
- `render.py` and `batch.py` forward `--timeout` and `--overwrite` to every stage, not only `--fast`/`--dry-run`.
- fix: failed check/render/batch/verify report status failed; analysis runs get --timeout; render/batch forward the shared flags (#174)

## 1.4.3

_Automated release: version and notes generated from pull requests merged since 1.4.2._

- A failed ffmpeg run no longer costs the caller an output file that existed before the run. Such a file is now written through a hidden sibling temp file and replaced only on success; on failure the original is untouched and the temp removed. Previously the partial-output cleanup deleted it (any FFmpeg), and on FFmpeg 5.x ffmpeg itself truncated it to 0 bytes before a filter error, with or without `--overwrite`.
- `--timeout` is enforced under `--progress`: the deadline is checked on a clock, so a deadlocked ffmpeg that prints no progress lines is killed and reported as `kind: timeout` instead of being waited on forever.
- fix: a failed run never costs the caller an existing output; --timeout is enforced under --progress (#173)
- ci(release): bump on the tip of main so a merge during the run cannot reject the push (#172)

## 1.4.2

_Automated release: version and notes generated from pull requests merged since 1.4.1._

- `color.py --correct` no longer desaturates bt709-tagged sources: the RGB stages are wrapped in explicit, matching YUV<->RGB conversions instead of libavfilter's auto-inserted pair, which used bt709 one way and bt601 the other (#159).
- docs(pitfalls): a literal skip-ci marker in a PR body silences the squash merge (#171)
- fix(color): --correct no longer desaturates bt709-tagged sources (#167)

## 1.4.1

_Automated release: version and notes generated from pull requests merged since 1.4.0._

- Every tool takes `--timeout SECONDS` (default 1800, `FFMPEG_SKILL_TIMEOUT`): a single ffmpeg run past the limit is killed, its partial output removed, and the failure reported as `kind: timeout` (exit 124) instead of hanging the caller.
- Every tool takes `--overwrite`. An output path that already exists (and was not written by this run) now prints a warning; `FFMPEG_SKILL_NO_OVERWRITE=1` makes it a refusal today, and 2.0 will refuse by default.
- `audio.py --music` (with or without `--duck`/`--music-loop`) no longer shortens the video: the mixed track is padded/trimmed to the source duration and a video-keeping output never uses `-shortest` (#164).
- fix(audio): a music bed never shortens the video; pad the mix to the source duration (#165)
- ci(release): push the bump commit with RELEASE_PUSH_TOKEN so the main ruleset lets it through (#170)
- fix(release): fold hand-written Unreleased notes into the bump instead of asserting the placeholder (#166)
- fix: --timeout kills a hung ffmpeg and reports it; --overwrite guards existing outputs (#163)
- evals: iteration 5 against 1.4.0 (24-set, exec set, trigger set) and README row (#162)
- docs: badges for CodeQL, downloads, stars, last commit and the tested FFmpeg/Python versions (#160)

## 1.4.0

_Automated release: version and notes generated from pull requests merged since 1.3.1._

- Add broll.py: cut away to a B-roll clip for a window and come back, A's timeline untouched (#158)

## 1.3.1

_Automated release: version and notes generated from pull requests merged since 1.3.0._

- fix: quote SKILL.md's description so the frontmatter is valid strict YAML (#161)

## 1.3.0

_Automated release: version and notes generated from pull requests merged since 1.2.0._

- Add metadata.py: container chapter markers and title/artist/comment tags, streams copied (#157)

## 1.2.0

_Automated release: version and notes generated from pull requests merged since 1.1.1._

- Add --pad-fill blur to fit.py and export.py: blurred frame behind the letterbox bars (#155)

## 1.1.1

_Automated release: version and notes generated from pull requests merged since 1.1.0._

- Fix three FFmpeg 5.x incompatibilities and run CI on FFmpeg 5.1.1 and 7.1 (#156)
- ci(release): tag the bump commit, not the commit that triggered the run (#154)
- chore(release): bump version to 1.1.0

## 1.1.0

_Automated release: version and notes generated from pull requests merged since 1.0.4._

- Add a Claude Code plugin manifest so the repo installs with `claude plugin install` (#153)
- chore(tests): cover verify.py's full plan and the MCP server's error paths (#152)
- ci: run the test suite on Python 3.13 too (Ubuntu only) (#151)
- build(deps): bump release-drafter/release-drafter from 6 to 7 (#132)
- docs: state the 1.x stability guarantee and deprecation policy, pin the tool surface, verify each npm publish (#149)
- ci(release): resolve the next version ourselves; a chore-only merge really releases nothing (#150)

## 1.0.4

_Automated release: version and notes generated from pull requests merged since 1.0.3._

- chore(release): never auto-bump the major, and stop releasing chore-only merges (#145)

## 1.0.3

_Automated release: version and notes generated from pull requests merged since 1.0.2._

- Fix the Codex install path, a stale SKILL.md tool count, and two silent CI holes (#136)

## 1.0.2

_Automated release: version and notes generated from pull requests merged since 1.0.1._

- build(deps): bump dependabot/fetch-metadata from 2 to 3 (#135)

## 1.0.1

_Automated release: version and notes generated from pull requests merged since 1.0.0._

- build(deps): bump actions/setup-node from 4 to 7 (#134)

## 1.0.0

**Accidental major.** 1.0.0, 1.0.1 and 1.0.2 contain no user-facing or compatibility change over 0.16.15 -- they are three routine CI dependency bumps that a release-automation bug labelled `major` (see `references/process-pitfalls.md`, fixed in #145). They are left published because npm never lets a version number be reused; treat 1.0.x as 0.16.x under a different name.

_Automated release: version and notes generated from pull requests merged since 0.16.15._

- build(deps): bump actions/upload-artifact from 4 to 7 (#133)

