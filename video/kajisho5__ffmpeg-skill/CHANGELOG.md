# Changelog

> `main` moves ahead of the last published npm/GitHub release; a dependent repo should pin a tagged version, not `main`. See README § Development, "Releasing".

Latest release: **4.40.16**. This file keeps the current state, the changes that still govern how the tools are called, and an index of recent additions. The full release-by-release history (0.1.0–4.40.16) is preserved verbatim in the detail files listed at the end; open the one for the version range you need instead of loading all of it.

## Unreleased

(nothing yet)

A change records itself as a fragment, `changelog.d/<slug>.md` (format in `changelog.d/README.md`), never as lines under `## Unreleased`, so two open PRs do not conflict. The release folds the fragments into the new version's section (since 4.8.4).

## Current behaviour worth knowing before calling a tool

These are the end states of the 4.40.x fixes; the archive holds how each arrived.

- An option the call does not read is refused instead of dropped, in one shared step across 16 tools (4.40.8), including `color.py --lut-strength` without `--lut` (4.40.16). The refusal names the option the way the caller typed it, for every option with two spellings (4.40.15).
- A language code that is not one is refused wherever it is read; the locale form `ja_JP` stays accepted as a hint (4.40.14).
- `--fps 0` or below is refused by every tool that takes it; `--fps` also takes a rational such as `30000/1001` and the rate is written exactly, so NTSC rates stay on grid (4.40.13, 4.40.3).
- A composite time (`mm:ss`, `hh:mm:ss`, `hh:mm:ss:ff`) with a non-numeric field or minutes/seconds of 60+ is refused, `kind: input` (4.40.5).
- `caption.py` burns Thai, Lao, Khmer, Myanmar and Indic cues through the generated ASS with `shaping=complex`; the `subtitles=` filter silently dropped Thai tone marks (4.40.12).
- A side file a tool writes itself (EDL, project, chapters, SRT/ASS, timeline export, report) is rechecked under its output lock before writing: a file another process created or edited at that path during the run is refused (`output_exists`) unless `--overwrite` (4.40.7).
- On FFmpeg 9.1+ every AAC track is written with `-aac_coder fast`; 9.1's default and the older `twoloop` never return on some mono sound (4.26.2, superseding 4.3.1).

## Recent additions (4.30–4.40)

- **Audio**: `--music-start`/`--effects-start` place a bed sample-accurately (4.40.0); `--gain-envelope`/`--gain-point` ride level per sample (4.37.0); `--eq`/`--eq-file`/`--eq-max-gain` typed parametric EQ, refused never clamped (4.36.0); `--pan`/`--pan-law` and bed pans (4.35.0); `--limit-mode true-peak` holds the ceiling between samples (4.32.0); `--track-name`/`--track-lang` without `--track` label the input's own sound (4.40.2).
- **Picture**: `fit.py --crop-path` moves the crop window over time (4.34.0); `export.py --preset png-sequence` writes an alpha source as numbered RGBA PNGs plus `manifest.json` (4.39.0); `--hw` uses NVIDIA NVENC off macOS, VideoToolbox on Apple Silicon (4.31.0).
- **Measurement**: `loudness.py --measure-only --bands` per-band levels and stereo width (4.33.0); `check.py --content` black/frozen/silence rows name their spans (4.38.1).
- **Timelines and setup**: `render.py --export-timeline edit.xml` writes Final Cut Pro 7 XML (XMEML) for Premiere Pro and DaVinci Resolve (4.40.6); `setup --preview` lists destinations and the FFmpeg install action without installing (4.40.1).
- **Guards**: `silence.py`'s no-pause hint names a threshold that finds the pauses, not one that removes speech (4.30.0); vertical safe zones for reels/tiktok/shorts clear the status bar, header and icon column (4.29.0).

## Breaking and migration changes still in force

- **Python 3.10 deprecated (4.38.0)**: works through 4.x, `removed_in: 5.0.0`; `doctor` and the installer warn once, naming Python 3.11+.
- **`join.py` joins end to end by default (4.26.0)**: default `--transition none`, not the old 0.5 s fade; pass `--transition fade` for the old output. `render.py` projects are unchanged (a project's `transition` is still a 0.5 s fade unless it says otherwise). `--duration` with `--transition none` is accepted again, a non-zero value ignored with a note; `--duration` with no `--transition` is still refused (4.39.2).
- **`crop.py` folded into `fit.py` (4.21.0)**: `fit.py --rect W:H:X:Y` cuts an exact pixel box; `crop.py` stays as an alias but leaves the tool count (now 41), SKILL.md's table and `tools/list`.
- **`overlay.py` emoji options removed (4.22.3)**: `--emoji-assets`, `--emoji-scale`, `--emoji-max` are gone there; `caption.py` and `graphics.py` keep theirs.
- **4.0.0 stability split**: the 12 core tools are `stable` for the whole of 4.x; the other 30 are `beta` (an argument or output key may change in a minor release after one minor in `deprecated`). Migration table: `docs/contract.md`, "What 4.0 changed".
- **Export loudness by default (4.0.0)**: `export.py` platform presets meet the platform's loudness in the same call; `--no-normalize` keeps the old measure-and-report behaviour.
- **Unnamed speech is not transcribed as English (4.0.0)**: with no language named, no detectable language and only an English-only Parakeet model, the call is refused (`english_only`) before anything is written. Name the language or install a Whisper engine.
- **`check.py --platform` length/size rows are guidance (3.8.0)**: over the platform table's limit is WARN, not FAIL, and no longer sets exit 1. A limit the caller states with `--max-duration` or `--max-mb` is still FAIL.
- **3.0.0 floors**: FFmpeg `>=6.1` and Python `>=3.10`; older builds are refused with install steps. `cut.py` keeps the MP4 edit list on a single stream copy by default, re-encodes SDR HEVC as HEVC, and `--vfr-guard` defaults to `sampled`.
- **2.0.0 removals**: `--crf` is refused on every re-encoding tool that has `--quality` (`export.py` keeps its own `--crf`); an existing output is refused without `--overwrite`; `probe`'s `hdr` is true only for PQ/HLG or Dolby Vision, with `bt2020_or_hdr` carrying the old meaning.
- **1.0.0 was an accidental major**: no user-facing change over 0.16.15; treat 1.0.x as 0.16.x under a different name. Version numbers are never reused on npm.

## Where the rest lives

Runtime use is documented in `SKILL.md`; the contract (`python3 scripts/_contract.py --json`, `docs/contract.md`) is the authority on tool names, flags, dry-run semantics and error kinds. Behaviours that look like bugs but are decisions are in `docs/design-decisions.md` and `docs/design-decisions.d/`.

## Detail Files

Full verbatim release entries, newest first within each file. Open with `muse.read` only the range a question touches.

- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-changelog-4x.md` — 4.40.16 to 4.0.0: every 4.x fix and addition in full, including the 4.0.0 review page and stability split.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-changelog-3-15-to-3-8.md` — 3.15.1 to 3.8.0: setup command, render/compare and audit-fix waves, platform-guidance change.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-changelog-3-7-to-3-0.md` — 3.7.0 to 3.0.0: audio tempo/sample tools, security hardening, the 3.0.0 floors and cut defaults.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-changelog-2x.md` — 2.24.1 to 2.0.0: verification reporting, colour conversion fixes, the 2.0.0 removals.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-changelog-1x.md` — 1.26.0 to 1.0.0: delivery templates, emoji/shaping, caption fitting, the accidental 1.0.0.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-changelog-0x.md` — 0.16.15 to 0.1.0: tool-by-tool additions from the initial eight tools, contract/doctor, early security fixes.
