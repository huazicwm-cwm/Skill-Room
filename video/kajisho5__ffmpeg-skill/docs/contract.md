# ffmpeg-skill execution contract

`ffmpeg-skill contract --json` (or `python3 scripts/_contract.py --json`) is the
machine-readable skill description a planning agent consumes instead of `SKILL.md`:
tools, needs, inputs, outputs, verification, dry-run/input/repeatability assumptions.

The whole document is about 950 KB, almost all of it the `tools` entries: 41 tools and one alias (`crop`, see "Aliases"). `--tool NAME`
(repeatable; `cut` or `cut.py`) keeps only the named tools under `tools`, in the order given,
and every other key as it is: about 55 to 85 KB for one tool. An unknown name is refused (exit
2) with the list of tools, and `doctor` does not take the flag.

Derived from the code that runs: tools are `scripts/` files not starting with `_`,
each `input_schema` comes from its `argparse` parser, and parser-inexpressible facts
(role, required components, verification/visual-check policy) live in one
`scripts/_contract.py` table. `tests/test_contract.py` checks all of it, including
the prose tool count here, in README, `SKILL.md` and `package.json`.

This is the short form; exact tables and per-tool keys are in the detail files at
the end — open the named one before relying on a pointed-at detail.

## Versions

| Field | Meaning | Changes when |
|---|---|---|
| `contract_version` | shape of this document (`2.0`) | a key is renamed, removed or changes meaning |
| `skill.version` | the npm / package.json version (`4.40.16`) | any release |

Adding a tool/flag keeps `contract_version`. Pin on it, read `skill.version` for
provenance, pin the package by version/tag, not `main`.

## Stability guarantee (4.x)

1.0.0 was published on 2026-09-11 (by accident; the number is kept). 2.0.0
(2026-09-22), 3.0.0 and 4.0.0 are the deliberate breaks, summarised below. 4.x splits
the promise by each tool's `stability`:

- **`stable`**: the 12 core ones (`render`, `look`, `caption`, `export`, `check`,
  `fit`, `cut`, `audio`, `loudness`, `graphics`, `silence`, `probe`; the MCP default
  `tools/list`). The promise holds for them for the whole of 4.x.
- **`beta`**: the other 29 and the `crop` alias. The same promise holds, except an
  argument or output key may be removed, renamed or made required in a minor release
  after one minor release listed in `deprecated`. Tool/script names stay in 4.x.

A beta tool becomes stable in a minor release with a CHANGELOG line; a stable tool
does not become beta before 5.0. Promised unchanged: tool ids and script names; CLI
arguments (never removed, renamed or newly required; optional ones may be added);
`--json`, `contract --json` and `doctor --json` keys (never removed or retyped; new
ones may be added); exit codes (0 success, 1 failure incl. ffmpeg, 2
unknown/undecidable in `doctor`, 124 timeout, 127 missing tool, 128+signal
interrupted); `contract_version` `2.0`; MCP names and `inputSchema` properties
(derived from the above). Behaviour for the same input/arguments may change only to
fix a defect or track an FFmpeg change, with a CHANGELOG line. One owner-decided
exception (2026-11-27, #681): `join.py` joins end to end with no `--transition`
(up to 4.17.0 the default was a 0.5 s `fade`; `--transition fade` restores it,
`--duration` alone is refused, `render.py` projects keep the fade default).

Not covered: `--help`/stderr wording, `details`/`notes` free text, `_*.py`
internals, evals, `.claude/` skills. Enforced against
`tests/fixtures/mcp_tools.json` (regenerate: `UPDATE_MCP_SNAPSHOT=1`).

## Deprecation policy

Three steps: **deprecate** in a minor (old form works, warning + CHANGELOG +
`--help` mark it); **keep** two further minors or 90 days, whichever longer;
**remove** only in the next major. Defect fixes are patches with a CHANGELOG line,
not deprecations. `contract --json` carries `deprecated`/`removed` lists of
`{"what", "since", "replacement", "removed_in", "where"}`. Current entry since
4.38.0: **running on Python 3.10** (`removed_in: 5.0.0`, #838); it works through 4.x,
`doctor` and the installer warn for Python 3.11+. Floors since 3.0.0: Python 3.10+,
FFmpeg 6.1+; a readable older ffmpeg/ffprobe is refused (`kind: missing_tool`,
`error.reason: ffmpeg_unsupported`; unreadable git/vendor versions are not), and
`doctor` lists floors missed in `unsupported` with `ok: false`.

**2.0.0 waived the 90-day half of step 2** (deprecations from 1.10.0, 2026-09-13;
sixteen minors carried them). **3.0.0 waived the 90-day half of step 2**
(deprecations from 2.10.9/2.14.0; ten minors carried both).

## What 2.0 changed

`removed` is the machine-readable form. `--crf` as a `--quality` alias removed
(`export.py` keeps its own); `json`/`progress` left out of MCP schemas; `probe`'s
`hdr` narrowed to PQ/HLG/Dolby Vision (`bt2020_or_hdr` keeps the 1.x meaning);
overwriting refused unless `--overwrite`; `result_v2` and
`FFMPEG_SKILL_RESULT_V2` removed, flat typed keys stay.

## What 3.0 changed

FFmpeg `>=6.1`, Python `>=3.10 (standard library only)`. `cut.py`: edit list kept by
default (`--no-edit-list` restores 2.x), SDR HEVC re-encode stays HEVC
(`--no-keep-hevc` for x264), `--vfr-guard` defaults to `sampled`. `precision` equals
`least_exact_precision`; `keyframe_snapped` equals `start_snapped`.
`contract_version` became `2.0`.

## What 4.0 changed

Nothing removed; relied-on behaviours changed: the stability split; `export.py`
single-file video delivery (not GIF) missing a required property exits 1,
`kind: verification`, file kept (loudness miss still only `verified: false`);
`fit.py --duration` speed factor above 1.15 or below 1/1.15 refused
(`fit_method_required`) without `--method speed|trim` or `--smooth
blend|interpolate`; delivery templates also run `check.py --content`; platform
`export.py` corrects loudness by default (`--no-normalize` to only report);
`join.py --copy` refuses AAC drift over 50 ms (`join_copy_mismatch`);
`--transcribe --engine auto` refuses to assume English on an English-only Parakeet
(`english_only`/`engine_failed`); empty/directory/non-media/unreadable inputs and
unknown output extensions get `kind: input` with a named `error.reason`.

## Skill

```json
{
  "contract_version": "2.0",
  "deprecated": [{"what": "running on Python 3.10", "since": "4.38.0", "replacement": "Python 3.11 or later", "removed_in": "5.0.0", "where": "behaviour"}],
  "removed": [{"what": "...", "since": "1.10.0", "replacement": "...", "removed_in": "2.0.0", "where": "cli | json | mcp | behaviour"},
              {"what": "running on FFmpeg 5.x (the requirements.ffmpeg floor)", "since": "2.14.0", "replacement": "FFmpeg 6.1 or later; ...", "removed_in": "3.0.0", "where": "behaviour"}],
  "skill": {"id": "ffmpeg-skill", "version": "4.40.16", "execution_mode": "local", "kind": "execution",
            "entrypoints": {"cli": "...", "mcp": "...", "contract": "...", "doctor": "..."},
            "not_provided": ["AI reasoning", "decisions", "production plans", "project IR", "approvals", "network access", "transcription engine"]},
  "requirements": {"python": ">=3.10 (standard library only)", "ffmpeg": ">=6.1", "ffprobe": ">=6.1"},
  "execution": {"shell": false, "arbitrary_executables": false, "network": false,
                "model_downloads": {"when": "...", "in_process": {"faster-whisper": "..."},
                                    "child_process": {"parakeet-mlx": "...", "openai-whisper": "..."},
                                    "none": ["whisper.cpp", "parakeet.cpp"], "offline": "..."},
                "input_mutation": false}
}
```

ffmpeg-skill is an execution skill: it measures, transforms and verifies media with
local FFmpeg. It does not reason, plan, decide, or hold a project model.

## ToolSpec

One entry per tool under `tools`, sorted by id: `id`, `name`, `version`,
`executable`, `examples[]`, `role`, `capabilities`, `inputs`, `outputs`,
`input_schema`, `output_schema`, `supports_dry_run`/`dry_run`, `supports_json`,
`supports_json_brief`, `mutates_input` (always `false`), `stability`,
`produces_artifact`, `verification`, `requires_visual_verification`,
`unverified_properties`, `reencodes_video`/`reencodes_audio`
(`always`/`never`/`conditional` when that stream is present), `audio_only`,
`video_required`, `deterministic_inputs`, `idempotency_hint`, `mcp`, `alias_of`.
Definitions: ToolSpec detail file.

### Aliases

A folded tool keeps script/CLI/MCP name/schema, marked `alias_of`, unadvertised but
callable. `crop` is the one alias (`fit.py --rect W:H:X:Y`); no `--x/--y` = centred.

### Roles

Every tool is in exactly one row; a test compares this and the verification table
with `contract --json`. A parenthesis is a note, not part of a name.

| Role | Tools |
|---|---|
| `analysis` (measures, writes no media) | cropdetect, probe, scenes (`--sheet` draws a contact sheet PNG, `--edl` writes a text list) |
| `analysis_and_execution` (measures by default or with a flag, can also write) | loudness (`--measure-only`), silence (`--list`), sync (offset JSON without `-o`) |
| `execution` (writes a new artifact) | audio, background, batch, broll, caption, color, crop, cut, deinterlace, denoise, export, fit, freeze, graphics, grid, insert, join, loop, metadata, multicam, overlay, pad, proxy, redact, render, reverse, sequence, speedramp, sphere, stabilize, straighten, waveform |
| `verification` (checks or shows an artifact) | check, look, report, verify |

`batch` writes per input only when a step names `{out}` (or a render project); a step
writing a default output without `{out}`/`-o` is refused
(`step_writes_without_out`), later rows `skipped: "recipe_refused"`.

### Verification policy

"Probe first, verify last", per tool:

| Tool | After it wrote an artifact, run |
|---|---|
| audio, batch, cut, metadata, silence, sync | probe |
| export, loudness | probe, check |
| background, broll, caption, color, crop, deinterlace, denoise, fit, freeze, graphics, grid, insert, join, loop, multicam, overlay, pad, proxy, redact, reverse, sequence, speedramp, sphere, stabilize, straighten, waveform | probe, look |
| render | probe, check, look |
| check, cropdetect, look, probe, report, scenes, verify | nothing (they measure or are the verification) |

`requires_visual_verification` is true exactly where the row names `look`, per tool
not per run (audio-only `join`/render templates need none). `check` rows carry
`kind: format|judgement`, `basis: requirement|guidance` (platform upload limits are
guidance WARN; caller-stated limits are requirements). `--content`, `--compare`,
`--expect-*`, `--change-grid`, `--levels` rows: ToolSpec detail file.

### Dry run

Measured by tests, not declared: planned commands, `dry_run: true`, no output probe.
Exceptions (`dry_run` field): `probe`/`check` read-only; `sync`, `multicam`,
`scenes`, `cropdetect`, `report`, `silence`, `loudness`, `stabilize` still measure;
`overlay` text measure on FFmpeg 8.0–8.1.0; `metadata --auto-chapters`/`cut --snap
beats` decode; `render`/`batch` dry-run stages; `verify` none. Usage record still
appends; missing filter/encoder reports match real runs.

`--codec h264|hevc|av1|prores`/`--quality N` on every re-encoding tool
(`export.py` refuses `--codec`); `--hw`/`--no-hw` select VideoToolbox (Apple
Silicon) or NVENC, `FFMPEG_SKILL_HW=1` is the machine default, and a build without
libx264/libx265 uses VideoToolbox anyway. `FFMPEG_SKILL_ENCODE` (unreleased, #576)
pins house encode settings; `locked` refuses conflicts. `--plan FILE` writes a
fingerprinted plan `render.py FILE` executes, refusing changed inputs. Colour,
fit/audition/render specifics: dry-run detail file.

### Repeatability

No state, no randomness; `deterministic_inputs` false only for `verify`,
`cropdetect`. `idempotency_hint`: `bit_exact` (probe, check, scenes, look, metadata,
background), `content_equivalent` (encoding ones, cut, sync, report; render without
`--cache`), `cached` (batch; render with `--cache DIR`), `environment_dependent`
(verify, cropdetect). GPU encodes are `content_equivalent` at best; `encoder` says
what ran.

## `provides`, `capability_map`, delivery

`provides` re-indexes the 41 tools and `crop` by Capability id (`ffmpeg-skill.cut`,
`EXPERIMENTAL`); `capability_map` maps abstract goals (`video.trim`,
`subtitle.burn`, `media.proxy`, …) to a tool, sometimes with fixed `params`. Both
are additive, execute nothing, and stay mechanical — no `video.highlight`.

`scripts/_platforms.py` is the one delivery table (tiktok, reels, shorts, youtube
variants, x, linkedin, facebook, podcast, broadcast/custom): `frame`, `fps`,
`spec`, `safe`, `caption`, `preset`, `check`; check/export derive from it, one alias
map (`yt-shorts`, `yt`, `ig`, `twitter`, `fb`) serves all delivery tools, and shipped
templates set `check.content: true` (FAIL keeps the file, `kind: verification`).

## Capabilities

Names: `ffmpeg`, `ffprobe`, `encoder:<name>`, `decoder:<name>`, `filter:<name>`,
`bsf:<name>`, `external:whisper`, `external:parakeet`. `doctor --json` adds
`available`/`missing`/`missing_optional` (`--static` omits detection) and prints no
environment values beyond lists, versions, binary paths and font paths — read a
pasted `doctor` before posting it.

Whisper/Parakeet are optional for `--transcribe`, never dependencies.
`--engine auto`/`FFMPEG_SKILL_ASR_ENGINE`: Parakeet for English, Whisper otherwise;
model from `--model`/`FFMPEG_SKILL_ASR_MODEL` (default `base`). Audio is never
uploaded; first use may fetch weights (child processes, user files, or
faster-whisper is a Python library the skill runs inside its own process, so its
download is in-process; `HF_HUB_OFFLINE=1` for cache-only).

`doctor` states `available`/`missing`/`unknown` (unreadable listing, folded into
neither); exit 0/1/2 for available/missing-or-below-floor/unknown, `ok` only for 0.
Also `unsupported`, `covered_by`, per-tool `usable`/`fix`, binary paths/sources,
`ffmpeg_license`, `ffmpeg_tested` (6.x–9.x), `ffmpeg_security` (offline, checked
2026-10-22), `gpu_encoders`, `hw`, `fonts` (per-script incl. Vietnamese, emoji by
render probe; `missing` script refuses text, `unknown` warns). Fields:
capabilities/doctor detail file.

## Invocation

Structured arguments canonical: positionals in schema order, `key` → `--key`,
booleans bare, arrays repeated, `output` → `-o`, `loudness.lufs` → `-I`, `--json`
appended except `probe`/`look`. Leading-`-` values use `--flag=value`/after `--`.
MCP `argv` is `canonical: false`. No shell. Inputs carry
`-protocol_whitelist file`; `FFMPEG_SKILL_ROOTS` bounds paths
(`path_outside_roots`, temp/`templates/` exempt).

## JSON output

Success: `output_schema` document, `status: "completed"`, `output`, `dry_run`,
`commands`, output `probe` if written. `verified` = every step passes;
`lossless` = traced stream copy only; dry runs false both. Non-finite numbers become
strings/`null`. Success is `verify_output`, not ffmpeg's exit code.

Failure (127 if ffmpeg/ffprobe missing): stderr message, and with `--json`:

```json
{"status": "failed", "exit_code": 1,
 "error": {"kind": "input | ffmpeg | output | missing_tool | timeout | verification | interrupted", "message": "...",
           "code": "INPUT_INVALID | DEPENDENCY_MISSING | FFMPEG_EXECUTION_FAILED | OUTPUT_INVALID | TIMEOUT | VERIFICATION_FAILED | INTERRUPTED | INTERNAL_ERROR",
           "retryable": false,
           "hint": "optional: what to change", "reason": "optional, on a refusal: a code from error_reasons",
           "details": {"path": "optional, with reason: the facts the message is written from"}},
 "commands": ["ffmpeg ..."]}
```

`code` relabels `kind`; `retryable` always `false` today. Refusals carry
`error.reason` (`json_output.error_reasons`) and `error.details`, forwarded by
parent tools. Timeout/interrupted: 124 or 130/143, kept deliverable named. Writing
tools report `verification`/`unverified` (unmeasurable steps fail, never vanish),
`source_carry`, and `diagnostics`. Audit log and opt-in usage record
(`FFMPEG_SKILL_USAGE_LOG`, value-free, sent nowhere): JSON detail files, which also
hold every per-tool key verbatim.

## MCP relationship

`mcp/server.py` is a transport deriving `tools/list` schemas from the contract at
start-up; progress is opt-in (`progressToken`), at most twice a second. Schemas omit
transport-set `json`/`progress`. `readOnlyHint`: `probe`, `check`, `cropdetect`
(`FFMPEG_SKILL_READ_ONLY=1`, `--plan` refused); others `destructiveHint: true`.
Default list is the core 12; `FFMPEG_SKILL_MCP_FULL=1` all 41,
`FFMPEG_SKILL_MCP_TOOLS=a,b` a subset; all stay callable. Five prompts (`reel`,
`podcast`, `multicam`, `delivery_check`, `hdr`).

## Consuming the contract from an agent

1. Run `contract --json` once; register by `skill.id` and tool `id`.
2. Resolve `capabilities.required` against `available` before planning.
3. Pick by `role`, `inputs`/`outputs`, `video_required`, `audio_only`.
4. Build from `input_schema` and the mapping; plan with `--dry-run`.
5. Run, parse `output_schema`, run `verification.tools`, adding `look` when
   `requires_visual_verification` and the output has video.

Measurement documents are this skill's own shapes; convert in the adapter. No
agent-specific code lives here.

## Where things live

- `scripts/_platforms.py` delivery table; `templates/*.json` render templates
- `scripts/_contract.py` generator (`--json`, `--static`, `doctor`); `bin/install.js` CLI
- `tests/test_contract.py` consistency/MCP/dry-run/JSON/verification tests
- `evals/contract/` contract-only questions; `tests/release_check.sh` packed-copy check

Pacing profiles (`silence --extract-profile`/`--profile`; presets `sns-short`,
`youtube-talk`, `podcast-natural`) and the `verify.py` master gate: invocation/MCP/
pacing detail file.

## Detail Files

In `~/workspace/custom-skills/video/`, holding the full text condensed above. Open
with `muse.read` when the subject is in play:

- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-contract-versions-stability.md` — versions, stability, deprecation/waivers, full What 2.0/3.0/4.0 tables.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-contract-toolspec-roles-verification.md` — ToolSpec fields, aliases, roles, verification, `check` rows.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-contract-dry-run-repeatability.md` — dry-run exceptions, codec/hw/encode policy, `--plan`, repeatability.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-contract-provides-delivery.md` — `provides`, `capability_map`, delivery table, presets, templates.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-contract-capabilities-doctor.md` — capabilities, ASR engines/downloads, every `doctor` field, fonts, emoji.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-contract-json-1.md` — JSON core rules, per-tool keys to 1.17.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-contract-json-2.md` — per-tool keys 1.17.1 to encode/preview.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-contract-json-3.md` — encoder/hw, transcription, `cut.py` keys.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-contract-json-4.md` — keys in 2.18, 2.20, after 2.21/2.22.1, after 3.1.8.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-contract-json-5.md` — picture/placement/zoom/alpha/font keys.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-contract-json-6.md` — ASR/ffmpeg failure classes, success/failure documents, error reasons.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-contract-json-7.md` — source carry-over, diagnostics, audit log, usage record.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-contract-invocation-mcp-pacing.md` — invocation/roots, MCP translation/annotations/prompts, consuming, pacing/master gate.
