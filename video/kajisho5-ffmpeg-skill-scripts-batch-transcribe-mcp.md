# ffmpeg-skill scripts — batch, transcription and MCP

Per-tool detail for the kajisho5 ffmpeg-skill. Shared flags, time grammar and verdict thresholds are in `~/workspace/custom-skills/video/kajisho5__ffmpeg-skill/references/scripts.md`.

### batch.py — same recipe over a folder, cached
```
batch.py FOLDER --recipe batch.json [--force] [--watch SECONDS] [--jobs N|auto] [--json]
```
`batch.json` holds either `steps` (a list of script argv with `{in}`/`{out}`
placeholders, chained) or `project` (a render project applied per file).
Outputs land in `output_dir` with `suffix`, named with the source's extension
unless the recipe sets `ext` -- except a `.webm` source, whose output is `.mp4`
(the steps re-encode to H.264/AAC, which WebM cannot hold; a recipe that keeps
WebM sets `"ext": "webm"`). `glob` matches names without regard to case on every
platform (`"*.mp4"` finds `GOPR0001.MP4`; the letters inside a `[...]` class keep
theirs), and a glob that matches nothing is a note. A cache skips files already
done with the same recipe: an item's key is its source's `file_key()` (name,
size, mtime in nanoseconds, first and last MiB), the recipe, the GPU setting,
the files the steps name (a path built from the first step's `{in}`, such as
`--image {in}.png`, keyed per item by that file's content; one built from a later step's
`{in}`, an intermediate, makes the item run every time, `cache_miss.reason:
side_input_unresolved`) and, for a project recipe, the project file and every
file it names (music, cues, brand and its logo and font, overlays, chapters,
the clips other than the one each item replaces), read again on every
`--watch` pass. A step that names no `{out}` and no `-o` of its own but reports an output
file (its default output: `metadata.py {in}` writes `<stem>_meta.mp4` beside the source) is
refused, `error.reason: step_writes_without_out`, and the batch stops at that item (the
later rows are `skipped: "recipe_refused"`): its file is not what the next step reads nor
what is delivered. A dry run says so with nothing written; a real run has written that one
file and names it. A step before the last that also writes side files beside its
intermediate (`caption.py --text`'s `.srt`) loses them with the item's work directory: a
`batch_side_file_not_delivered` skip names them. A Ctrl-C while the last step runs reports
a file it had already written at the final path as the row's `kept`. Use `--dry-run` to preview the plan. The recipe's
keys are `glob`, `steps`, `project`, `clip_key`, `output_dir`, `suffix` and `ext`; any
other key is refused before an item runs, with the nearest valid name when one is close, else
with the list of valid keys.
A recipe that runs `cut.py` rolls its calls up: each of those `results` rows carries
`cut_reencoded` (each call's `reencoded`) and `cut_reencode_reasons` (each
`reencode_reason` its calls named, once per call),
and the top level `cut_stream_copy` (`{calls, stream_copy, reencoded,
stream_copy_rate}`) and `cut_reencode_reasons` (counts per reason; `unknown` for a
re-encoded call cached by an earlier 2.x batch); both are `null`
when no `cut.py` step ran. Under `--dry-run` they count the calls' plans, and a planned stream
copy may still re-encode in a real run: each row then carries `cut_possible_reencode_reason`, every
`cut.py` call's `possible_reencode_reason`. A row a real run serves from the cache is served by the
dry run too (`cached: true`): its calls are what the run that stored it measured, and the summary
line counts them apart from the plans.

**`--jobs N` (1.17)** processes N files at once (threads: the work is
subprocess waiting). Capped at `min(N, cpu_count, 8)` — every item is itself an
ffmpeg that already threads across cores, so beyond a few concurrent encodes
the jobs contend and wall-clock stops improving while memory does not. A number
above the cap is clamped with a note, not refused, and both `jobs` and
`jobs_requested` are in the result. `--jobs auto` is `min(cpu_count, 4)`.

- **One timeout budget for the whole batch**, not one per item: `--timeout` is
  computed into a deadline once, no new item starts after it, and the run exits
  124 `kind: timeout` with the items that never started marked
  `"skipped": "timeout"`. That shared budget applies when a `--timeout` was
  actually given, or when `--jobs > 1` asked for the batch to be treated as one
  piece of work; the default sequential path with the default timeout is 1.16's
  behaviour exactly, where a long folder was never cut off part-way.
- **Determinism**: every item is written into its own slot in one list indexed
  by position in the sorted file list — cached hits included, which is what keeps
  the table in file order when the cache is only partially warm — and each item's
  log lines are buffered and flushed in file order, so the per-item table and the
  log read exactly as a serial run's whatever order the encodes finish in.
- **A failed item is a row, not a dead run**: a step that fails makes its row
  `ok: false` with `error: {step, tool, kind, message, code, reason, details,
  hint, exit_code}` taken from that step's own JSON document (a worker that raised:
  `exception` and its message), and the summary and the table are still printed.
  A recipe error that is the same for every item (a step script outside
  `scripts/`, no steps) is refused before any item runs.
- **`ok` is "every step completed"; `verified` is beside it**: a step that
  completed with `verified: false` (an export's loudness miss) leaves the row
  `ok: true`, `verified: false`, with `unverified: [{step, tool, failed}]`; the
  batch's own `verification` has one `item` step per row and a note names the
  unverified items. A row also carries its steps' `diagnostics` (tagged with `step`).
- **Ctrl-C** (or SIGTERM) stops the running steps and exits 130 (143)
  `kind: interrupted` with a row for every input: finished, `interrupted: true`
  (stopped while running) or `"skipped": "interrupted"` (not started), so `total`
  is the folder's count.
- **The cache serves an output only while it is the file the batch wrote**: an
  entry keeps the output's size and mtime, and an output replaced or edited since
  is processed again (`cache_miss: {reason: output_changed, expected, actual}` on
  the row, a `batch_cache_output_changed` warning; an entry from 2.10.11 or
  earlier has no such record and is processed again once, `entry_unverifiable`).
  A `.ffskill_cache.json` that does not parse is started empty with a
  `batch_cache_reset` warning and a line in `output_dir/.ffskill-audit.jsonl`.
- Each item's intermediates go in a new directory of its own under the work
  directory (`<workdir>/<index>-<random>/`), removed with them when the item
  ends, whatever the outcome (3.1.6, #415): step file names are stem-derived, so
  `clip.mp4` and `clip.mov` sharing a directory, or a rerun meeting an earlier
  run's files, were refused as someone else's. A step that names no `{out}`
  (`check.py`) passes its input on; when the last step writes nothing, the last
  file written is delivered as the item's output, under its own extension (`.mp4`
  for a video source) unless the recipe sets `ext`. A recipe in which no step names
  `{out}` (a QC pass: `check.py`/`probe.py` on every file) writes nothing: each
  row has `written: false` (`output` keeps its path string), a note says so, and `ok` follows the steps' exit codes.
  Final names that differ only in case are a
  collision (they are one file on macOS and Windows).
- `--watch` composes: each pass is parallel, passes are sequential. A pass processes a
  source only once it has settled: the same size and mtime as at the previous poll, or, the
  first time it is seen, last modified at least one interval ago. Until then its row is
  `"skipped": "settling"` (`ok: false`, not cached), so a file still being copied, downloaded
  or recorded into the folder is not delivered as a fraction of itself; a writer that pauses
  longer than the interval can still be read early, and the pass after it changes again
  processes it again. An output an earlier pass of the same watch delivered, unchanged since,
  is that pass's own and is replaced without `--overwrite`; one someone else replaced or edited,
  or one an earlier run left, is still refused (`output_exists`).
- A `project` recipe's relative paths (`clips[].src`, `audio.music`, `brand`, `captions.srt`,
  `overlays[].image`, `chapters`, ...) are read against the project file's directory, as
  `render.py` reads them: each item's copy of the project carries them absolute.

### caption.py --transcribe — optional local speech-to-text
For Vietnamese, run `doctor --json` and inspect `fonts.scripts.vi`. Use an installed
multilingual Whisper model, for example
`caption.py input.mp4 --transcribe --lang vi --engine faster-whisper --model base`.
To use reviewed captions, pass `--srt vi.srt --lang vi`; keep the SRT in UTF-8.
If automatic lookup cannot verify the font, inspect the burned accents or point
`--fonts-dir` and `--font` at a known face such as Noto Sans or DejaVu Sans.
The burn-in tests use supplied cues and leave speech-recognition accuracy for review.
If `parakeet-mlx`, `parakeet-cli` (parakeet.cpp, with a `.gguf`), `whisper-cli` (whisper.cpp),
`faster-whisper` or `whisper` is installed,
`caption.py input.mp4 --transcribe [--language ja] [--model base] [--engine auto]` writes the
SRT from the audio and burns it (combine with `--animate pop --karaoke`). `--engine auto` (default,
or `FFMPEG_SKILL_ASR_ENGINE`) runs Parakeet for English speech -- an English `--language`, else
English from whisper.cpp's language detector -- and Whisper for any other language. When neither
can name the language, a Whisper engine that can run goes first. When none can (none installed, or
every one failed), an English-only Parakeet model is not run on speech nobody named: the call is
refused before anything is written (`reason: english_only`), so pass `--language`
(`--filler-lang` for `silence.py`), `en` included, or install a Whisper engine for other languages.
`--engine parakeet-mlx|parakeet.cpp|whisper.cpp|faster-whisper|openai-whisper` forces one (a
missing one is `kind: missing_tool`; an installed one that fails is `kind: input`, `reason:
engine_failed`, with its own error line in `detail`). Without a language whisper.cpp is passed
`-l auto` (its own default is English), else the named or detected language, and `-mc 0` (no
previous-text context, so one hallucinated line is not repeated to the end of the file; #318). `--model` is the
whisper model (default `FFMPEG_SKILL_ASR_MODEL`, this machine's default, else `base`); a Parakeet engine takes it only when it names a Parakeet model
(`mlx-community/parakeet-*` or a `.gguf`), else `PARAKEET_MODEL` / `PARAKEET_CPP_MODEL`, else the
English `tdt-0.6b-v2`. A Parakeet model in `FFMPEG_SKILL_ASR_MODEL` goes to the Parakeet engines
only (the Whisper engines keep `base`); one given with `--model` goes to whichever engine runs.
A non-English `--language` on an English-only Parakeet model is refused; a
multilingual (v3) model assumes no language, so it runs when the language is not known. The result's
`transcription` names the engine, model and routing. `silence.py --transcribe` (with `--filler`
or a sentence flag) takes the same `--engine` and `--model`.
Nothing is required: without an engine it prints install hints and the user can supply `--text`
cues instead. When engines are installed but none transcribed, the refusal names each and why
instead (`reason: engine_failed`, or `english_only` for a Parakeet engine auto passed over for
another language). The skill's own code downloads nothing, and every engine transcribes on this
machine -- the audio is never uploaded. An engine may fetch its *model weights* the
first time it runs: parakeet-mlx downloads `mlx-community/parakeet-tdt-0.6b-v2` (or the `--model` /
`PARAKEET_MODEL` repo) from Hugging Face into its cache; faster-whisper (also from Hugging Face)
and openai-whisper (from OpenAI) fetch theirs on first use too. faster-whisper is a library that
runs inside the skill's own process, so its download is made from that process.
`HF_HUB_OFFLINE=1` keeps the Hugging Face ones on the cached copy afterwards. parakeet.cpp and
whisper.cpp only read a model file you downloaded. Always tell the user which engine was used,
and treat the transcript as a draft to review.

### MCP server — the toolkit for any MCP client
`python3 mcp/server.py` speaks MCP over stdio; each script is a tool taking
named args (flags without dashes, underscores for hyphens) or `argv`. Config
for Claude Desktop / Claude Code:
`{"mcpServers": {"ffmpeg-skill": {"command": "python3", "args": ["~/.claude/skills/ffmpeg-skill/mcp/server.py"]}}}`.
Inside this skill, call the scripts directly; the server is for other hosts.
