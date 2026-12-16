# ffmpeg-skill changelog archive — 0.16.15 to 0.1.0

Index to the verbatim 0.x release entries, newest first in each detail file below. This file keeps the milestones and the decisions that still explain how the tools behave; the full entry for any version is in the detail file for its range. There are no 0.16.8 or 0.16.6 entries in the archive. For current behaviour use `kajisho5__ffmpeg-skill/SKILL.md`, its `CHANGELOG.md`, and the contract (`python3 scripts/_contract.py --json`), not these old entries: tool counts, test counts and several defaults below were superseded in 1.x–4.x.

## How the skill grew

- **0.1.0** — initial eight tools: `probe`, `cut`, `caption`, `fit`, `sync`, `loudness`, `overlay`, `export`; npx installer.
- **0.2.0** — `color` (HDR→SDR tone mapping, `.cube` LUTs, retag), `audio` (voice clean-up, denoise, ducked music bed, downmix), `sync --fix-drift`, caption `--animate`/`--karaoke`, `fit --smooth`; VFR conformed to CFR by every re-encoding script.
- **0.3.0** — `look` (contact sheets, before/after), `silence`, `join` (xfade/acrossfade with normalisation); `--dry-run` and `--json` on every script.
- **0.4.0–0.4.1** — `verify` (real-footage PASS/FAIL kit), `multicam`, Dolby Vision detection, `color --strip-dovi`, karaoke energy timing, `--progress`/`--fast`. HDR sources stay HDR (HEVC Main10, source HLG/PQ tags) through every re-encode instead of becoming 8-bit H.264 mislabelled BT.709; audio mapping uses the first audio stream only.
- **0.5.0** — `render` (declarative `project.json` pipeline), `scenes`, `check` (platform delivery compliance with a fix command per failure).
- **0.6.0** — `graphics` (lower-third, title card, chapter chip, progress bar, countdown, corner bug), `brand.json`, `report` (single-file HTML delivery report).
- **0.7.0** — MCP server over stdio (every script a tool), `batch` (recipe or render project over a folder, content-hash cache, `--watch`), optional local `caption --transcribe`.
- **0.8.0–0.8.5** — measured validation: real-device corpus, `sync` normalised cross-correlation with runner-up-aware confidence (lags under 35% overlap ignored, sqrt-overlap weighting), `scenes` one-frame-spike cut detection, silent-input loudness reporting; SKILL.md rewritten for the agent (402→169 lines, CLI reference moved to `references/scripts.md`); audio-only files spelled out (output extension picks the codec, picture scripts refuse, visual check not needed).
- **0.9.0** — machine-readable contract: `contract --json` with `contract_version` 1.0 separate from the skill version, one ToolSpec per script, `doctor` capability report; MCP `tools/list` derived from the contract, not hand-written.
- **0.9.1** — FFmpeg 8 capability detection (listing parse no longer assumes flag width; `unknown` is distinct from `missing` and from `available`); audio extraction and `--audio-stream`, typed dynamics (`--compress`/`--limit`/`--gate`), audio-only `join`, sample-accurate audio trims with reported `precision`.
- **0.9.2** — `color --correct`: typed exposure/contrast/saturation/temperature/tint, fixed filter chain, before/after `measurements` reported as observation, never as a quality judgement.
- **0.10.0** (2026-09-06) — per-tool `doctor` `usable` (yes/no/unknown, with missing capabilities and a fix), contract `reencodes_video`/`reencodes_audio`, `export --preset copy` (true stream copy), `scenes --rank-by`, `fit --crop-x`/`--crop-y`, `cut --json` requested-vs-actual provenance, Windows filter-path double colon escaping, macOS needs `ffmpeg-full` for `subtitles`/`ass`/`drawtext`/`zscale`.
- **0.11.0** (2026-09-07) — `crop` (exact pixel rectangle; folded into `fit --rect` in 4.21.0), `insert` (still to timed clip, Ken Burns `--zoom`/`--pan`), `fit --rotate`/`--flip`/`--height`, `overlay --video` picture-in-picture and `--chromakey`, `reverse`, `stabilize` (libvidstab), `sequence` (numbered/glob image sequence), `background`, `proxy`, contract `capability_map`. 28 tools at this point.
- **0.12.0** (2026-09-07) — hardening, no new tools: a tool refuses to overwrite its own input under a different path string; failed runs leave no partial output; `error.code`/`error.retryable` added; `--audio-stream` extended to `overlay`/`graphics`/`color`; `doctor` `fonts` and `gpu_encoders` (both informational, never gate usability; GPU is build-presence only); `probe` `subtitle_stream_details`; `caption --mode mux` (soft subtitle stream, video/audio copied, codec by container: `mov_text` mp4/mov, `srt` mkv, `webvtt` webm, unknown container refused), `caption --audio-stream`, SMPTE `hh:mm:ss:ff` cue timing in `--text` (drop-frame out of scope); dry-run probe stub stops fabricating 1920×1080/30fps.
- **0.12.1–0.12.2** — stream preservation: `fit`, `color`, `graphics`, `overlay` keep the source's subtitle/data streams (stream copy, with fallback reported as `dropped_non_av_streams`); `caption --mode mux` keeps existing subtitle tracks when chaining languages. Carve-outs left then: caption burn mode, `audio` to a video container, `join`/`multicam`/`sync` (multiple inputs, no single owner), attachments.
- **0.12.3–0.12.5** — `color --correct` gains `--gamma`, `--lift`/`--gain`, `--levels-*` (0–255 in, divided by 255 for the filter), `--curves` presets; `stabilize --tripod`/`--crop`; Windows `drawtext` fontconfig crash fixed by resolving a concrete `fontfile=` by default, and `doctor` actually renders one drawtext frame instead of trusting the `-filters` listing.
- **0.12.6** — npm tarball stops shipping `__pycache__` (explicit `.npmignore`; unpacked size 913.7→496.8 kB).
- **0.13.0** — `sphere` (flat viewport from 360/spherical video via `v360`; aims a typed camera, does not track a subject). 29 tools.
- **0.14.0** — `cropdetect`, `deinterlace`, `denoise`, `redact` (exact caller-given rectangle), `waveform`. 34 tools.
- **0.15.0** — `straighten`, `freeze`, `pad`, `speedramp`, `loop`. 39 tools.
- **0.16.0** — `grid` (cols×rows composite, letterboxed cells, filename labels, no audio unless `--audio-from`; shortest clip by default, `--pad` holds the last frame and pads the chosen audio with silence). 40 tools.
- **0.16.1–0.16.15** — no new tools: the security and reliability fixes below, correctness fixes in `fit` (aspect-only never upscales past the source), `background --gradient` (static, deterministic), `freeze` (audio padded by the frame-rounded hold), `silence` on WAV, `render` fit height and `multicam` drift-trim ordering, and the fully automated release pipeline.

## Invariants established in 0.x

- **Typed flags only.** No filter string, `filter_complex` or raw argv is ever accepted from the caller, and there is no fallback to hand-written raw ffmpeg when no script exposes what was asked. Every numeric flag is range-checked against the filter's real documented options before ffmpeg runs; invalid values (`--fps 0` or below, negative `--start`/`--end`, `--auto <= 0`, out-of-range `--lut-strength`) are refused with a message naming the flag, not silently defaulted.
- **Mechanical, not judgement.** Same input plus same explicit parameters gives the same verifiable output. Which cut is right, whether a grade looks cinematic, where a subject sits: that belongs to the calling agent or another skill. `sync`/`multicam` align audio by cross-correlation; that is not lip sync, and a high `confidence` only means the audio matched.
- **Fail loudly.** `verify_output()` (exists, non-empty, ffprobe reads a stream) is the single success criterion for every writing tool; output problems report `kind: "output"`, failure JSON carries `exit_code` and `commands`, and no partial file is left behind. An unmeasurable loudness in `check` is WARN, never a silent PASS. `render`'s check stage sets exit 1 on a failed delivery check.
- **Unknown is not missing.** Capability detection reports `available`/`missing`/`unknown` separately; an unreadable listing never reports an installed filter absent and never counts as a pass. Overall `doctor` `ok` does not mean every tool is usable — check the per-tool `usable`.
- **Dry-run is not always inert.** `sync`, `multicam`, `scenes`, `report` (and later `cropdetect`) genuinely run ffmpeg/ffprobe to measure under `--dry-run`; they just do not write the final artifact. `verify` accepts the flag and ignores it.
- **Streams are not silently dropped or swapped.** The audio codec follows the output extension (a `.wav` never receives AAC); multi-track inputs take an explicit `--audio-stream` rather than ffmpeg's best-stream heuristic; picture-only edits preserve subtitle/data streams or say `dropped_non_av_streams: true`. `fit --method speed` deliberately drops subtitles, which would otherwise desync.
- **Contract honesty.** AAC is an optional, `when`-gated capability for tools that pick their codec from the extension, not unconditionally required (0.16.11); `sync` re-encodes video conditionally, not never; doc tool counts and docstring flag examples are pinned by tests against the real tool list and parsers.

## Security fixes in 0.15–0.16

User-controlled text reaching a delimited construct was the recurring bug class; each fix is in the detail files with its repro.

- Colour flags validated by `validate_color()` — `black,drawtext=text=INJECTED` previously started a new filter (0.15.2).
- `--font` fallback escaped in `overlay`/`graphics` when `fc-match` cannot resolve a family name (0.15.3); `caption --font` sanitised for ASS Style/`force_style` by dropping `, : \ '` and controls (0.16.2).
- `escape_drawtext()`: `;` escaped; `'` and `%` dropped outright, because no escape for them survives every call shape and ffmpeg build (0.16.1).
- Caption cue text: ASS `{...}` override blocks dropped (0.16.3); blank lines inside a cue collapsed so `write_srt()` cannot split one cue into two malformed blocks (0.16.3).
- `batch` recipe steps validated against the real scripts in `scripts/` — a shared `batch.json` previously could name any Python file by absolute path or `../` and have it executed (0.16.10).
- Reliability alongside: `batch` cache key hashes the referenced project file and its cache write is atomic; `render`'s default work directory is PID-suffixed; the installer copies to a scratch directory and renames instead of deleting the old install first; the MCP server skips non-object JSON lines instead of crashing the session; same-basename output collisions in `batch` and `verify` are refused or disambiguated before anything is overwritten (0.16.4–0.16.11).

## Superseded inside the archive

- "Caption burn-in is the only mode" (0.10.0) ended with `--mode mux` in 0.12.0.
- `grid --pad` "with silence" (0.16.0) was not true of the audio until 0.16.1.
- Release tags were a manual act in 0.12.0; by 0.16.12–0.16.15 the pipeline auto-creates tag, GitHub Release and npm publish on a version bump (0.16.12 itself changed no functional code; it existed to verify that pipeline end to end after a bad `NPM_TOKEN` blocked 0.16.11's publish).
- Tool counts and test counts in the entries are historical snapshots, not current numbers.

## Detail Files

Verbatim release entries, newest first within each file. Open with `muse.read` only the range a question touches.

- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-changelog-0-16-15-to-0-16-2.md` — 0.16.15 to 0.16.2: automated releases, AAC contract fix, batch/render/installer reliability, batch arbitrary-script security fix, MCP crash, silence/WAV and `--fps` validation, caption ASS/SRT delimiter fixes. Open for the last 0.x fixes in full.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-changelog-0-16-1-to-0-14-0.md` — 0.16.1 to 0.14.0: `escape_drawtext` gaps, `grid`, colour/font filter-graph injections, and the 0.14.0/0.15.0 tool batches. Open for injection repros or those tools' original flag definitions.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-changelog-0-13-0-to-0-12-1.md` — 0.13.0 to 0.12.1: `sphere`, npm tarball, Windows drawtext crash, `stabilize`/`color --correct` expansions, subtitle-stream preservation audit. Open for stream-preservation reasoning and its carve-outs.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-changelog-0-12-0.md` — 0.12.0 alone: the hardening pass, `caption --mode mux`, SMPTE cues, doctor `fonts`/`gpu_encoders`, doc-drift fixes. Open for any 0.12.0 behaviour's original rationale.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-changelog-0-11-0.md` — 0.11.0 alone: crop/insert/rotate/flip/PiP/chromakey/reverse/stabilize/sequence/background/proxy, `capability_map`, fail-loudly verification. Open for those tools' first definitions and verification design.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-changelog-0-10-0-to-0-9-0.md` — 0.10.0 to 0.9.0: per-tool doctor usability, re-encode contract, `export --preset copy`, FFmpeg 8 detection, typed dynamics, the original machine-readable contract. Open for contract/doctor origins.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-changelog-0-8-5-to-0-1-0.md` — 0.8.5 to 0.1.0: audio-only support, eval and corpus results, MCP/batch/transcribe, graphics/brand/report, render/scenes/check, HDR preservation, and the initial eight tools. Open for early tool origins and benchmark numbers.
