# Deliberate behaviours (read before filing a bug)

These are behaviours that look like defects on a first read but are decisions, each with its
reason and the test that pins it. Report one only if the rationale no longer holds, and then say
which sentence is wrong. Check a decision against the code it names, not against this note.
Three review rounds on 2026-09-12 re-reported several of these; that is why this record exists.

This file is the short index. The 134 sections it used to hold (741 decision bullets, by topic
then by release) were moved verbatim on 2026-12-16 into the 24 detail files listed at the end,
in the same order, wording unchanged. Decisions after the last of those sections are one file
each in [design-decisions.d/](design-decisions.d/), named by the date added; its README says
how a new one is added. Search all of it together:

`grep -rn WORD ~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-design-decisions-*.md docs/design-decisions.d/`

One caution about this copy: upstream, `design-decisions.md` keeps its sections in place and
contract tests pin its last section and contents list (see
`design-decisions.d/2026-11-28-one-file-per-decision.md`). This curated index is for reading in
session; a change meant for upstream must follow that rule and the `.d/` README, not ship this
index as the file.

## Reading the record

- **Order is not chronology.** Topic sections come first, then release sections in the order
  added, and later blocks were inserted out of version order (3.0.0 before 1.15.0; 4.8/4.12/
  4.16 before 3.4.3; 4.20.1 before 4.18.0). When two entries disagree, the one under the newer
  version heading wins; "later in the file" proves nothing.
- **Superseded text stays, marked in place.** Many entries keep the old behaviour as history and
  state its replacement in the same entry or a later one. Known cases not to quote as current:
  Python 3.9 and FFmpeg 5.x deprecations (support removed in 3.0.0; floors are Python 3.10 and
  FFmpeg 6.1); 2.x cut defaults (edit list and keep-HEVC opt-in, VFR guard `average`,
  `precision`/`keyframe_snapped` meanings — all replaced in 3.0.0); intermediate preset
  `veryfast` (2.15.0) replaced by `superfast` (2.16.0); `join.py` crossfade by default
  (replaced after 4.17.0 by `--transition none`; a render project still defaults to a 0.5 s
  fade); `crop.py` as a tool (folded into `fit.py` after 4.18.0, kept as an unadvertised
  alias); HDR/BT.2020 RGB "not converted" (replaced by #559, after 4.6.1); platform length and
  size limits as FAIL in `check.py` (now WARN, guidance, #485 — `export.py` still fails its own
  trim against the same table); SKILL.md ordinary edits asking for `--json` (now `--json-brief`).
- **A few things are recorded as open, not decided.** Caption-burn and waveform dropping a
  subtitle track; the PAD_SOUND split not applied to the accurate/segments re-cut; a fade-alpha
  clamp that may not clear an FFmpeg 9 failure. The detail entries say so; do not cite them as
  settled decisions, and do not re-report them as new findings either.

## Principles the decisions add up to

- **Nothing happens silently.** Every refusal, skip, fallback, drop and swallowed error leaves a
  structured record in the `--json` document (`refuse(kind, reason, details)`,
  `diagnostics.warnings/fallbacks/skipped`), not only a stderr line. There are no stderr-only
  warnings.
- **A degraded result is never reported as the one asked for.** `verified` is the conjunction of
  what the tool itself measured, across stages, cache replays and batch items. Unmeasured is
  `null` or `not_measured`, never `false`, 0 or a guess; absence of a check never reads as a
  pass. (`batch.py`'s `ok` counts completion, with `verified` separate — deliberate.)
- **Measure against a yardstick the tool did not make.** Preset maxima, input pre-measurements,
  source packet and frame hashes, a caller-declared change scope. Thresholds come from
  measurements on real footage and encodes, with their limits stated.
- **The caller declares intent; the tool does not guess it.** Alpha, crossfades, change scope,
  premultiplied sources, stated durations for stills: declared or asked, never detected or
  inferred. A refusal names the tool or flag that does the job.
- **Refuse, warn and fall back are three different verdicts.** Refuse before encoding when the
  request cannot be done honestly (container/codec/extension mismatch, a flag value that cannot
  be honoured, an output that would lie about its contents); warn on judgement calls that may
  be the edit (flashes, dropouts, a mostly-bars picture, platform guidance); fall back only to
  a correct route, and record it. An existing output is refused without `--overwrite`, side
  files included, dry runs included, and rechecked where the file is replaced.
- **Exactness is to the frame and the sample, on one clock.** Picture and sound shift by one
  constant; VFR is conformed in-graph on a grid laid from the cut's start; geometry uses the
  displayed frame in square pixels; times count from the file's first frame.
- **Colour tags must be true.** BT.601 and RGB sources are converted to the BT.709 (or BT.2020)
  the output is tagged with, drawn colours are drawn in that matrix, an untagged source is
  labelled rather than converted, and `--retag` rewrites the tags in the bitstream and checks
  them. Scoped exceptions (grid's HDR sheet without a tone map, `--correct` through BT.601,
  `--lut` through BT.709) are decisions with reasons in detail file 01, not oversights.
- **Dry run predicts the real run.** It writes nothing, runs the same refusals and preflight,
  and measurement passes still run (`analysis_only`) because a plan built on a fake measurement
  is not a plan. Pending inputs get labelled placeholders, never invented numbers. `verify`
  accepts `--dry-run` and ignores it, and says so.
- **Lose the smallest thing, and declare the loss.** Runged retries drop only the refused
  stream kind; subtitles, data, extra audio tracks and a late sound's lead are preserved where
  the container allows, and every drop is named.
- **One name per meaning, one shared mechanism, additive surface.** New capability is a flag or
  mode on the owning tool, not a new tool; keys are added, never renamed or retyped; existing
  calls do not change meaning silently, and the named exceptions (owner decisions, defect
  fixes, the feature-freeze budget) are recorded where they happen. Grandfathered collisions
  that remain, such as `--rect` meaning W:H:X:Y in fit and X:Y:W:H in redact, are stated as
  traps rather than renamed away.
- **Offline, bounded, least privilege.** No runtime network fetch (the FFmpeg advisory table is
  hand-maintained and dated), `-protocol_whitelist file` on every input, no child inherits the
  caller's stdin, `FFMPEG_SKILL_ROOTS` can only narrow. `FFMPEG_SKILL_TIMEOUT=0` means no limit;
  the default is 1800 s, and the outer ceiling is 4x the per-call limit plus 60 s.
- **A class that keeps coming back gets a guard, not another fix.** A reported defect is swept
  across sibling tools before it is fixed, the fix changes the shared mechanism, and every
  decision is pinned by a named test, with the FFmpeg versions actually measured stated and
  reasoned-not-measured scope marked as such.

## Detail Files

Each file holds its sections verbatim, with rationale, code pointers and test names. Open the
one covering the area in question with `muse.read` before reporting a defect there; grep across
all of them (command above) when the area is unclear.

- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-design-decisions-01.md` — Time limits, dry run, colour (BT.2020/BT.601/RGB conversion, drawn colours, retag, --correct/--lut legs). Open with `muse.read` when a behaviour in that area looks like a bug, before reporting it.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-design-decisions-02.md` — Outputs and files, arguments, process and packaging; 2.0 decisions; 3.0.0 floors and cut defaults; external reviews 2026-09-13/14. Open with `muse.read` when a behaviour in that area looks like a bug, before reporting it.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-design-decisions-03.md` — 1.15.0 text people can see; 1.16.0 long-form delivery; 1.17.0 throughput. Open with `muse.read` when a behaviour in that area looks like a bug, before reporting it.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-design-decisions-04.md` — 2.1.0 editor handoff; 2.3.0 captions; 2.2.4 first bad input; 2.2.6 silence reported; 2.3.0 short/repeated/silent inputs; 2.4.1 plain join. Open with `muse.read` when a behaviour in that area looks like a bug, before reporting it.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-design-decisions-05.md` — 2.6.0 GPU; 2.7.0 second speech engine. Open with `muse.read` when a behaviour in that area looks like a bug, before reporting it.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-design-decisions-06.md` — 2.8.0 cuts that say what they did (whole section). Open with `muse.read` when a behaviour in that area looks like a bug, before reporting it.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-design-decisions-07.md` — 2.10.x geometry, accurate-cut start, delogo, video layer, FFmpeg 8.0.1, doctor advisory and Python 3.9 deprecation. Open with `muse.read` when a behaviour in that area looks like a bug, before reporting it.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-design-decisions-08.md` — 2.11.0-2.12.0 nothing happens silently; FFmpeg 5.x deprecation; intermediate presets; check dropouts; cut join fades; Windows font path. Open with `muse.read` when a behaviour in that area looks like a bug, before reporting it.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-design-decisions-09.md` — 2.18 VDC items; 2.19 filler words; 2.20 independent yardstick; 2.21.1 early-ending streams; 2.22 silence reporting; 2.23 flashes/first frame; 2.24 join --copy, cut --remove, compare, export --max-mb/--repair; incomplete indexed input; 3.1.5 one clock. Open with `muse.read` when a behaviour in that area looks like a bug, before reporting it.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-design-decisions-10.md` — 3.1.5 square pixels and geometry audit; 3.1.7 and 3.1.8 earlier fixes reaching further; delivery masters. Open with `muse.read` when a behaviour in that area looks like a bug, before reporting it.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-design-decisions-11.md` — Broadcast legal levels; alpha path beyond export; smart cut; what the output lost; outside reports; plugin install contents. Open with `muse.read` when a behaviour in that area looks like a bug, before reporting it.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-design-decisions-12.md` — Declared change scope for check --compare (picture, sound, removed spans, two projects); dropped/repeated frames; untested FFmpeg said not refused; timed zoom; protocol allow-list and roots; join without crossfade; non-finite numbers; MCP Registry publishing. Open with `muse.read` when a behaviour in that area looks like a bug, before reporting it.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-design-decisions-13.md` — Fold-down/tone map/overlay levels; MCP annotations; npm tag finishing; platform limits as guidance; unstated lengths and sample-trimmed sound; millisecond lengths; flag values refused; dry-run contract and pending inputs. Open with `muse.read` when a behaviour in that area looks like a bug, before reporting it.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-design-decisions-14.md` — render/batch/sequence audit findings; four old grouped issues; captions and text drawing; compositing, time and edge inputs. Open with `muse.read` when a behaviour in that area looks like a bug, before reporting it.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-design-decisions-15.md` — Windows/starts/lengths on the frame or sample named; where cut, smart cut and silence cut; audio, sync, multicam, scenes, waveform. Open with `muse.read` when a behaviour in that area looks like a bug, before reporting it.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-design-decisions-16.md` — Frame size, colour tags, delivery limits, verify outputs; tests/CI/distribution/site; odd positions, CFR conform, timeline aspect. Open with `muse.read` when a behaviour in that area looks like a bug, before reporting it.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-design-decisions-17.md` — Shared code and MCP server; leftovers of old grouped issues; side inputs as outputs, blurred pad, sequence frames; digit-leading brand colour. Open with `muse.read` when a behaviour in that area looks like a bug, before reporting it.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-design-decisions-18.md` — Decided items of #510; variable-frame-rate sources in reverse/speedramp/freeze and multi-clip timeline. Open with `muse.read` when a behaviour in that area looks like a bug, before reporting it.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-design-decisions-19.md` — Streams kept (late sound, audio-only extensions, subtitles); stills where a clip is expected, RGB stabilize, fit placement; caches; VFR cut grid and holds. Open with `muse.read` when a behaviour in that area looks like a bug, before reporting it.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-design-decisions-20.md` — Audio-only output extensions and stills to export/join; multi-clip timeline size from fit; refused stream costs only itself, output is what its name says. Open with `muse.read` when a behaviour in that area looks like a bug, before reporting it.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-design-decisions-21.md` — HDR/BT.2020 RGB matrix; npx setup; file names and unusable inputs; review page; one name per meaning; numeric ranges refused in one place; one file per -o; answer is a command. Open with `muse.read` when a behaviour in that area looks like a bug, before reporting it.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-design-decisions-22.md` — AAC coder naming; mostly-bars picture; frame to look at; no child gets caller stdin; small frames and Lanczos; unmeasured substitution null; first result line; recurring class gets a guard; J/L cuts; HDR RGB matrix; several audio tracks; where caption/overlay/graphics drew. Open with `muse.read` when a behaviour in that area looks like a bug, before reporting it.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-design-decisions-23.md` — Copy verified against keyframes; word-timed cuts; review-page materials; house encoder settings; crop.py folded into fit.py; change floor and --change-grid; caller subtitle times/colours/LUTs in 0-9. Open with `muse.read` when a behaviour in that area looks like a bug, before reporting it.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-design-decisions-24.md` — Project preview, cut joins to listen to, per-clip decisions; template render encoded once; ordinary edit asks for brief document; SKILL.md rows; FLV/NUT/MPEG-TS lengths; #696 items; scenes --find. Open with `muse.read` when a behaviour in that area looks like a bug, before reporting it.
- `~/workspace/custom-skills/video/kajisho5__ffmpeg-skill/docs/design-decisions.d/` — decisions
  after the last section above, one file each, dated. Read alongside the detail files; a new
  decision is added there, never appended here.
