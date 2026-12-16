# ffmpeg-skill

**Give your coding agent a video editor.** Claude Code, Cursor, Codex or any MCP client edits footage with local FFmpeg, then checks its own output. No cloud, no API keys, Python standard library only.

Website: https://kajisho5.github.io/ffmpeg-skill/ · npm: `ffmpeg-skill` · License: MIT (FFmpeg itself has its own license; see the requirements/development detail file).

`ffmpeg-skill` is an Agent Skill for agents that read `SKILL.md`. It teaches a fixed workflow — probe → edit losslessly where possible → check → verify — and ships **41 tools** over `ffmpeg`/`ffprobe`: cut, join, silence removal, fit to duration and aspect, captions and karaoke, overlays and motion graphics, HDR → SDR and LUTs, audio clean-up and typed dynamics, sync with drift correction, multicam, loudness, delivery checks, whole-edit project rendering, and batch folders. Every tool is also callable as an MCP tool; `tools/list` advertises a core 12 by default to keep client context small, `FFMPEG_SKILL_MCP_FULL=1` lists all 41, and every tool is reachable by name through `tools/call` either way. A machine-readable contract describes the whole set.

If `ffmpeg` and `python3` are on PATH, it works offline, on footage you would rather not upload.

- **Protect source files.** A destination matching a declared input is refused. Direct edits require `--overwrite` to replace an existing output (a `batch --watch` job may replace an unchanged file it delivered earlier). The `-y` in a dry-run command takes effect only after the tool checks the destination.
- **Call typed tools.** The agent supplies named options such as `--aspect 9:16` and `--fit pad`; the tool builds the FFmpeg command and filter graph. No shell, and no filter graph accepted from the caller.
- **Verify the edit.** Tools probe source and written file, so duration, frame size and audio are checked before success is reported.

> **SPEC** (Self-Producing Execution Contract): each tool's `input_schema` is never hand-authored beside the code. It is derived at run time from the same `argparse` parser that defines the CLI, and CI fails if contract, MCP surface or docs drift from it.

Runtime use is documented in [SKILL.md](SKILL.md); agents changing this repository should read [AGENTS.md](AGENTS.md) and `docs/design-decisions.md` first. The contract (`python3 scripts/_contract.py --json`, [docs/contract.md](docs/contract.md)) is the authority on tool names, flags, dry-run semantics and error kinds; this README restates it.

## Standalone, and in an ecosystem

Standalone, this is a local FFmpeg engine: probe → edit → verify, `npx ffmpeg-skill` and nothing else. No API key, account or other repo required.

In kajisho5's ecosystem this repo is the *hands*: it cuts, measures and exports, reporting structured JSON. It does not decide what to cut, whether a deliverable is approvable, or what a caption should say (cue text is burned as written). Sibling repos read its contract, `--json` output and `doctor`; it calls none of them. Full table: overview detail file.

## Why

An agent that "knows FFmpeg" still guesses frame rates, picks codecs a container cannot hold, re-encodes what needed a stream copy, and reports "done" without opening the result. This skill removes the guessing: real files first (`probe.py` measures duration, fps, resolution, colour, audio layout), structured typed tools instead of shell strings, a contract the agent can read, verification after execution (probe, destination spec, contact sheet when the picture changed), and local-first operation.

Optional local transcription (Parakeet or a whisper, never required) powers `caption.py --transcribe` and `silence.py --transcribe`; both accept an existing transcript and refuse with install lines rather than guessing. `--engine`/`--model`, or `FFMPEG_SKILL_ASR_ENGINE`/`FFMPEG_SKILL_ASR_MODEL`, select it. Audio is never uploaded; some engines download weights on first run.

The design discipline is written up in Kajiyama, S. (2026), *What Is Verification-Driven Coding?*, Zenodo, https://doi.org/10.5281/zenodo.23720216 — which scores ffmpeg-skill itself as only partially conformant.

## Quick start

```bash
npx ffmpeg-skill setup
```

`setup` installs the skill for every agent it finds (`~/.claude`, `~/.cursor`, `~/.codex`, `~/.agents`; Claude Code if none), installs FFmpeg when missing (brew/winget/apt, printed first; `--no-ffmpeg` never runs a package manager), and ends with `doctor`, returning its exit status. Needs Node 16+ and Python 3.10+, installs neither.

The same steps one at a time:

```bash
sudo apt install ffmpeg        # FFmpeg itself (Ubuntu/Debian; macOS/Windows in detail file)
npx ffmpeg-skill               # Claude Code (--cursor, --codex, --all for the others)
npx ffmpeg-skill doctor        # ffmpeg, ffprobe and every component the tools need
npx ffmpeg-skill contract --json | head -40
```

Captions from speech need a separately installed local engine (`pip install faster-whisper` is simplest). Re-run `npx ffmpeg-skill` to refresh an installed copy; copies do not auto-update.

`doctor`'s overall `ok` and a single tool's `usable` are different signals: `ok` is false when anything *some* tool requires is missing (e.g. a plain Homebrew `ffmpeg` without `subtitles`, or no libvidstab), even though most tools still run. Check `doctor --json`'s `tools` field for the per-tool answer.

Then talk to your agent: *"Take `interview.mp4`, keep 0:45–1:20 and 5:00–5:25, and make it a 60-second Reel."* It runs `probe.py`, `cut.py --segments 0:45-1:20,5:00-5:25 --accurate`, `fit.py --aspect 9:16 --fit crop`, `export.py --preset reels`, `check.py --platform reels` and `look.py`, then reports the measured result with the contact sheet it inspected.

### Deliver to a platform

```bash
python3 ~/.claude/skills/ffmpeg-skill/scripts/render.py talk.mp4 --template tiktok --cues cues.txt
```

One command per destination, app UI included: 9:16 crop, captions clear of TikTok's bars, −14 LUFS, export preset, then `check.py` on the written file. Caption size shrinks to fit a cue (`"fit_size": "on"`) unless a template/`--brand` states its own. Templates: `tiktok`, `reels`, `shorts`, `youtube-shorts`, `youtube`, `x`, `linkedin`, `facebook`, `podcast`, `audiogram`; `--template all` renders the seven video destinations plus a `<name>_pack.md` table. Aliases work everywhere (`ig` = `reels`, `twitter` = `x`, `fb` = `facebook`).

Tools also run directly (`S=~/.claude/skills/ffmpeg-skill/scripts`; `python3 $S/probe.py input.mp4 --compact`). On Windows, python.org installs expose `python`/`py`, not `python3`. Examples: [examples/README.md](examples/README.md); `npm run demo` runs the gallery end to end.

### Review page

Ask the agent for the review page, or run `npx ffmpeg-skill review project.json --result run.json`. One local HTML file: sources, steps with checks, result in a phone frame with safe area, timeline; press a clip/caption number, write the change, copy the built instruction back. Nothing uploaded; English/Japanese/Korean/Chinese.

## Design principles

1. **Probe first.** No tool decides from the file name. `probe.py` measures duration, fps with variable-frame-rate detection, resolution, rotation, bit depth, HDR format including Dolby Vision, colour tags and every audio stream before anything is cut.
2. **Lossless when possible.** `cut.py` and `loudness.py` stream-copy what they need not touch; `join.py` re-encodes so it can crossfade and conform mismatched clips (`--copy --transition none` stream-copies matching clips). Re-encode only for frame-accurate cuts, filters, format changes, or a keyframe farther than tolerance.
3. **Plan before render.** Every tool takes `--dry-run` (print commands, write nothing; `verify` ignores it), `--plan FILE` (fingerprinted plan `render.py FILE` executes later, refusing changed inputs), `--json`, `--fast`, `--progress`, `--timeout` (hung ffmpeg killed/reported; interrupt removes partial output) and `--overwrite`.
4. **Machine-readable contract.** `contract --json` describes all 41 tools (plus `crop`, an alias of `fit --rect`, marked `alias_of`): parser-generated input schema, output schema, role, required/conditional FFmpeg capabilities, dry-run support, verification tools to run afterwards, visual-check requirement, `mutates_input: false`, and `provides` capability ids (`ffmpeg-skill.cut`, …).
5. **Contract-derived MCP.** `mcp/server.py` builds `tools/list` from the contract; names, order and `inputSchema` cannot drift from the scripts.
6. **Capability detection.** `doctor` reads `ffmpeg -encoders / -decoders / -filters / -bsfs` and reports which needed components (libx264, libass, zscale, loudnorm, xfade, …) this build has, before a job fails inside ffmpeg.
7. **Unknown is not missing.** An unreadable listing makes affected capabilities `unknown` — never `missing`, never silently `available`.
8. **Verify the result.** Probe the output; if the picture changed, run `look.py` and inspect the PNG — the report needs a `Look:` line naming it (audio-only: `Look: not needed`). Inspection is the calling agent's vision: nothing here detects faces/subjects, and highlight ranking is by measured proxy, never content.
9. **One label per report.** `Done:` for finished, `Failed:` for failure/refusal, partial results are `Done:` with the shortfall in `Notes:` — never a third label.
10. **Keep originals.** No tool overwrites its input. Outputs are new files named `<input>_<operation>.<ext>` unless told otherwise.

## Tools

41 public tools, Python 3.10+ standard library, all with `--help`, `--dry-run`, `--json`, `--plan FILE`, and non-zero exit with a reason on stderr on failure. `--json-brief` prints the same result trimmed to what a caller acts on, for roughly a third of the bytes. Every re-encoding tool except `export.py`, `render.py` and `batch.py` takes `--codec h264|hevc|av1|prores` and `--quality N`; those plus `export.py` take `--hw`/`--no-hw` (opt-in GPU encode). Time flags take seconds, `mm:ss`, `hh:mm:ss.fff` or SMPTE `hh:mm:ss:ff` with optional `@fps`, except `audio.py --music-start`/`--effects-start`, which take numeric seconds only.

| Group | MCP default / all | Tools |
|---|---|---|
| Analysis and inspection | 2 / 3 | **probe**, **look**, scenes |
| Editing | 3 / 23 | **cut**, **fit**, **silence**, join, cropdetect, deinterlace, denoise, redact, sphere, straighten, insert, background, reverse, stabilize, sequence, waveform, freeze, pad, speedramp, loop, broll, metadata, grid |
| Audio | 2 / 3 | **audio**, **loudness**, sync |
| Picture | 2 / 4 | **caption**, **graphics**, overlay, color |
| Delivery | 2 / 4 | **export**, **check**, proxy, report |
| Orchestration | 1 / 4 | **render**, batch, multicam, verify |
| **Total** | **12 / 41** | bold = core 12, `stability: stable`; other 29 are `beta` |

One tool per job, because each promises something different and measures that promise after the run; a value that cannot be read fails its step as `not_measured`, it does not pass. Per-flag reference: [references/scripts.md](references/scripts.md). Full tool-by-tool behaviour is in the tools and audio detail files. Not tools but part of the surface: `mcp/server.py` and `scripts/_contract.py` (`contract --json`, `doctor`).

**Audio is a first-class input.** WAV, FLAC, MP3, M4A/AAC, OGG, Opus and MKA go through `probe`, `cut`, `join`, `silence`, `loudness`, `audio`, `sync` and `check --platform podcast` with the same commands as video. An audio extension on a video input drops the picture; picture tools refuse an audio file with "input has no video stream" instead of inventing a picture. Codec-by-extension mapping, sample-accurate trims, typed dynamics/EQ, placed beds, gain envelopes and podcast loudness are in the tools and audio detail files.

## Built for agents

`npx ffmpeg-skill contract --json` (`--static` skips environment detection; `--tool cut` returns one tool, ~60 KB not ~950 KB) states per tool: parser-generated `input_schema`, `output_schema`, `role`, `capabilities`, measured dry-run/json support, `verification`, `requires_visual_verification`, `mutates_input: false`, `stability`, plus `deprecated`/`removed` and `contract_version` 2.0. Failures carry `error.kind` (`input|ffmpeg|output|missing_tool|timeout|verification|interrupted`), refusals a stable `error.reason`/`error.details`, self-decided warnings/fallbacks `diagnostics`. Field reference: [docs/contract.md](docs/contract.md).

**MCP.** `mcp/server.py` is a stdio JSON-RPC transport with no tool table of its own. Default `tools/list` is the core 12 (`render`, `look`, `caption`, `export`, `check`, `fit`, `cut`, `audio`, `loudness`, `graphics`, `silence`, `probe`); `FFMPEG_SKILL_MCP_FULL=1` lists all 41; `FFMPEG_SKILL_MCP_TOOLS=probe,cut,…` lists a named subset; unlisted tools stay callable. Set `FFMPEG_SKILL_ROOTS` (recommended over MCP) to refuse inputs/outputs outside named directories. Five prompt recipes (`reel`, `podcast`, `multicam`, `delivery_check`, `hdr`) are advertised via `prompts/list`. Progress notifications, argv safety, read-only vs destructive hints, and measured `tools/list` sizes are in the contract/MCP/doctor detail file.

**Doctor.** `npx ffmpeg-skill doctor [--json|--usage]` resolves capabilities as `available`/`missing`/`unknown` (exit 0/1/2), reports font coverage, per-tool `usable` with a `fix`, compiled-in GPU encoders (not proof a job runs), a dated CVE check (advice only), and the opt-in local usage record (`FFMPEG_SKILL_USAGE_LOG`, off by default, no paths/values/text). GPU encode is opt-in (`--hw`/`FFMPEG_SKILL_HW=1`): VideoToolbox on Apple Silicon, NVENC off macOS (SDR only), CPU fallback reported; exception: an LGPL build with no libx264/libx265 uses VideoToolbox by default.

## Gotchas that bite first

- **Variable frame rate** (phone/screen recordings): `probe.py` flags it, re-encoders conform to constant rate, `cut.py` switches copy-cuts to frame-accurate when timing is variable or too short to judge.
- **Lossless cuts snap to keyframes**, up to one GOP early; `cut.py` re-encodes when snap exceeds 0.5 s (`--tolerance`). `--smart` re-encodes only partial GOPs at cut points for H.264. A single `.mp4`/`.mov` copy keeps its edit list, so picture starts where asked unless a keyframe lands later.
- **HDR stays HDR.** Convert deliberately with `color.py --to-sdr` before H.264 deliverables or LUTs; platform export presets are SDR and warn on HDR input. Tone mapping needs `zscale`; `--peak` is the source mastering peak.
- **Loudness:** −14 LUFS / −1 dBTP for YouTube/social (default), `-I -16 --tp -1.5` podcast, `-I -23` broadcast. A clip at −40 LUFS or below is room tone; raising it raises noise.
- **Alpha is kept only when asked** (`--keep-alpha` on `color`/`graphics`/`overlay`); without it a lost alpha is reported `verified: false`, not silently passed.
- **Frame changes first, text second.** Reframe, then caption. Cropping 16:9 to 9:16 discards 70% of width; centre is the default, pass `--crop-x`/`--crop-y` or pad with blur, and look at the contact sheet.
- **Captions:** phrase-aware wrapping by default, size fitted to the cue on the delivery path, font picked by script (missing font fails rather than rendering boxes), text never rewritten. Filler-word removal and beat-synced cuts require measured timings/grid and refuse rather than guess.
- **Silence finds nothing?** Default threshold −35 dBFS; the tool hints the threshold that finds the quietest pause. Check `--list` before cutting. Sync confidence below 0.3 is probably wrong; recordings over ten minutes from separate devices need `--fix-drift`.
- **Nothing happens silently.** Refusals name `error.reason`/`error.details`; fallbacks, skipped steps and warnings land in `diagnostics`. Existing outputs are refused without `--overwrite`.
- **Long masters need a longer `--timeout`** (default 1800 s per ffmpeg call; a full hour of 1080p re-encode exceeded it on a 4-core machine). Pass `--timeout 0`, a larger value, or `--fast`. Long chains belong in one `render.py` project, not hand-chained re-encodes.

Full gotchas and FAQ — raw ffmpeg arguments (not accepted), missing options, what `verified` cannot tell you, vertical-crop recipe, Vietnamese captions, karaoke engines, Remotion comparison, dry-run validation limits, delogo limits, no face/subject tracking, GPU paths — are in the gotchas and FAQ detail files.

## Requirements and stability

- FFmpeg 6.1+ (older builds are refused, `error.reason: ffmpeg_unsupported`; git builds with non-release versions are not refused) and Python 3.10+, standard library only. Python 3.10 is deprecated since 4.38.0; 5.0.0 requires 3.11+. Node 16+ only for the `npx` installer.
- Required by at least one tool: `libx264`, `aac`, and the `drawtext`, `subtitles`, `loudnorm`, `xfade`, `acrossfade`, `amix`, `overlay`, `scdet`, `silencedetect`, `cropdetect`, `tile`, `tpad`, `boxblur`, `hqdn3d`, `yadif`, `reverse`, `rotate`, `showwaves`, `v360`, `xstack`, `vidstabdetect`/`vidstabtransform` filters. Conditional: `libx265`, `prores_ks`, `zscale`, `libmp3lame`, `libopus`, `libvorbis`, `ass`. `doctor` reports what this build has; apt and gyan.dev builds carry all, some Homebrew bottles lack libass/libfreetype/libzimg — on macOS install `ffmpeg-full` (keg-only; the skill auto-uses it when PATH has Homebrew's lean `ffmpeg`).
- CI exercises FFmpeg 6.1, 7.1, 8.x, 9.x and 8.0.1 on Python 3.10 and 3.13 across Linux, macOS and Windows.
- **Stability (4.x):** the 12 core tools keep every name, CLI argument, JSON key and exit code until 5.0; the 29 beta tools may drop/rename an argument or key in a minor release after one minor of notice in `deprecated`. Pin a tagged version, not `main`. Breaking-change history for 2.0/3.0/4.0 is in the requirements/development detail file and [docs/contract.md](docs/contract.md).

Other install routes, updating and troubleshooting: install/updating detail file. Development/release and the docs index: requirements/development detail file. Test/eval history and timings: testing detail files.

## Detail Files

Detail beside the skill directory; relative links inside resolve from `~/workspace/custom-skills/video/`. Open with `muse.read` only when needed.

- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-overview-ecosystem.md` — use cases, demos/showcase provenance, ecosystem routing, transcription detail. For sibling-repo routing.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-tools.md` — all 41 tool rows, flag-level. Before calling a non-core tool.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-audio.md` — audio-as-input rules. For audio edge cases.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-contract-mcp-doctor.md` — SPEC, contract fields, MCP, doctor/GPU/CVE/usage log. For framework integration.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-gotchas.md` — full gotchas. When a result looks wrong.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-faq.md` — full FAQ. For verified limits, captions, HDR, tracking, GPU questions.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-testing-compatibility.md` — compatibility, parser history, corpus/eval results. For evidence.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-testing-timings.md` — caption-delivery control, one-hour timings, long-edit planning. For timeout planning.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-install-updating.md` — install routes, updating, troubleshooting. To install or debug a copy.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-requirements-development.md` — requirements, stability/breaking changes, development/release, docs, license. To contribute.
