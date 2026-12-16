# Roadmap

The released version today is **4.40.16** (notes in CHANGELOG.md); **4.0.0** (notes in CHANGELOG.md), the third deliberate break: the 12 core tools keep
the stable promise and the rest are `beta`; a platform export meets its loudness by default (`--no-normalize` keeps
3.x's report-only); a stream-copy join of AAC clips that would drift more than 50 ms is refused; and a standalone
review page shows a project's plan and result (docs/contract.md "What 4.0 changed"). There are 41 tools, plus the
`crop` alias.

This file is the forward plan and the open leftovers. Shipped work is recorded in `CHANGELOG.md`; the
release-by-release roadmap blocks for 1.8.0–1.25.0, the superseded themes, 2.0.0 and Eval 25, with their
eval evidence, are in the detail files at the end. A heading marked **planned** describes intent only: nothing under it exists in a released
version. `resolve_version.py` turns `feat` PRs into a minor and `fix` PRs into a patch.

## Where things stand

- The 4.x stability split (docs/contract.md): the 12 core tools (`render`, `look`, `caption`, `export`,
  `check`, `fit`, `cut`, `audio`, `loudness`, `graphics`, `silence`, `probe` — also the MCP default
  `tools/list`, opt into the full set with `FFMPEG_SKILL_MCP_FULL=1`) keep the stable promise for all of
  4.x; the rest are `beta` and may lose or rename an argument or output key in a minor after one minor
  listed in `deprecated`. Names stay.
- 2.0.0 removed the `--crf` alias (use `--quality`; `export.py` keeps its own `--crf`), refuses an
  existing output without `--overwrite`, narrowed `hdr` to a real HDR signal (`bt2020_or_hdr` keeps the
  1.x meaning), and dropped `json` / `progress` from the MCP schema. Two planned items were deliberately
  not done: `result_v2` was withdrawn (the flat keys stay the one shape) and `ctx` stays optional.
- GPU encoding shipped differently from the old plan: `--hw` / `--no-hw` on every re-encoding tool,
  never automatic. On macOS it is Apple VideoToolbox (h264/hevc/prores; AV1 stays on SVT-AV1);
  `FFMPEG_SKILL_HW=1` makes it a machine default except for `export.py`'s delivery presets, which take
  only an explicit `--hw` (or `render.py`/`batch.py --hw`, explicit for every stage). Since 4.26.0 NVENC is the off-macOS value of the same flag (#694), its quality
  mapping measured on one clip on an RTX 4070, not a bench. A job the GPU refuses is re-encoded on the
  CPU; every result names the `encoder` that ran and carries `hw`, and a GPU encode notes its quality is
  not CRF-equivalent (`--quality` maps to `-q:v` by an approximate SSIM fit, at 1.1–3.5× the bytes).
  vaapi / qsv are not planned: each needs a real-hardware-verified quality mapping and refusal list.
- Decisions that look like gaps: `loudness.py --dialogue` was built and dropped (the gated measurement
  moved results by at most 0.6 LU, inside `check.py`'s ±1 LU tolerance — see
  `references/gotchas.md#loudness-and-ambience`); `audio.py --chapters` was not added (`metadata.py`
  writes chapters losslessly, and `render.py` has a `chapters` project key); `batch.py --resume` was not
  built (the content-hash cache already skips finished items); `look.py --best-frame` was planned for
  1.14.0 and never built (`look.py --at` with a caller-chosen time is what exists); `overlay.py --text`
  refuses scripts drawtext cannot shape and routes to `caption.py` / `graphics.py --text-render ass`
  instead of growing its own libass route.

## Open leftovers (not started, not scheduled)

These survived from earlier roadmap blocks. None is committed work; each needs a fresh decision
before anyone picks it up, and the feature items among them also need a freeze exception while the
freeze below holds.

- **Real-device multicam corpus** (phone + camera + lav), carried since 1.18.0 with issue #143.
  Eval 21/22 used synthetic fixtures only.
- **Eval gaps.** Eval 23 stays open: the Opus/independent-model quality pass, the 55-prompt trigger
  judge (`evals/trigger/`), and Set B (whisper/TTS) / Set D still need a model call independent of the
  one producing the run. Eval 25's agent prompts (tt1/tt2/tl1/tl2) never ran — the sandbox refused
  headless tool-using agents — so routing to the 2.1/2.2 features is unmeasured, and its proposed
  SKILL.md fix for multicam's cut-list `--edl` vs a CMX EDL is unapplied. The 1.18.4 overlong-word
  slice still wants a `cs2` re-run graded on the produced stills, not unit tests.
- **Cross-vendor eval number.** `evals/run.py` grades any harness's transcript by regex, which closed
  the tooling half of design decision P1-8; no non-Claude routing number is published because the
  maintainer cannot run another vendor's model from this environment.
- **Superseded-theme items never built** (the 1.19.0 observability/portability and 1.20.0 ergonomics
  themes; their version numbers were reused for unrelated releases): `--trace FILE` per-ffmpeg-run
  metrics, `report.py` before/after pairs and loudness graphs, `verify.py --install`, the Windows
  path/font audit with the full real-device corpus in CI, ffmpeg 8/9 fixture refresh with a
  compatibility table, and a second-turn eval set. The rest of those themes shipped under other
  numbers (contract `examples` in 1.21.0, one-line MCP descriptions in 1.23.0, MCP `prompts` in
  1.24.0).

## After 4.x — what #633 leaves open (planned, not started)

Issue #633 listed ways to make the tools cheaper to use after 4.0. Most of it shipped or is in an
open pull request (as of 2026-11-28). The items below are the ones that are neither, written down so the issue can
close. Nothing here exists in any released version.

Two facts apply to every item:

- **The feature freeze holds** (`.github/code-budget.json`, `feature_freeze`, since 2026-11-19). Each
  item needs the owner's decision as a freeze exception before it is built, and that decision is
  recorded in the code budget, as the other exceptions are.
- **Measure first.** The benchmark of 2026-11-21 (#633's last comment) found that tool choice was
  not where small models went wrong: the misses were requests no tool took in one call, and the
  extra calls came from the workflow. Items that exist to fix routing wait until a run shows
  routing failures.

### Finding and choosing a tool

- **A `find` lookup.** One tool (and one command) that takes a request in plain words and returns
  the tool, the flags and an example command from the contract.
  - Why: the MCP server lists 12 tools by default. The other tools can be called by name, but a
    caller that has not seen them cannot find them. Other agent hosts load tool definitions on
    demand in the same way (#633, comment of 2026-11-19).
  - Known: `contract --json` carries `examples` for every tool, and the request table covers each
    tool. The answer would be read from those, not written again by hand.
  - Done when: every request row returns a command that passes its tool's own parser under
    `--dry-run`, a test runs them all, and the MCP advertisement budget does not grow by more than
    the one tool.
- **One front door: goal, plan, preview, approval, run, check** (#633 idea 1).
  - Why: one call from a goal (source, platform, what to keep, captions or not) to a checked
    delivery, so the caller does not choose among the tools and does not forget the final check.
  - Known: most parts exist. `render.py --template` fills a project from a few arguments, saved
    plans are refused when their inputs changed (`plan_inputs_changed`), the review page shows
    plan and result (4.0.0), and the template's `check` stage runs last. `render.py --preview`
    shipped in 4.23.0 (#783). What is missing is the one entry point that ties them together and waits for a yes.
  - Done when: one call writes the project and returns the plan and a preview without encoding
    the delivery; a second call with the same plan runs it and ends with `check.py`; a changed
    input between the two is refused.
- **Fewer verbs on the surface** (#633 idea 3). About eight verbs (trim, frame, sound, text, look,
  check, deliver, assemble), with the existing tools as their modes.
  - Why: fewer routing mistakes and less context spent on tool lists.
  - Known: the contract already has aliases (`alias_of`, used when `crop` became `fit --rect` in
    #769), and the MCP core set is a first grouping. #777 shortens SKILL.md's request table.
  - Done when: the contract states each verb and the tools it maps to, every old tool name keeps
    working, SKILL.md and the MCP listing present the verbs, and SKILL.md is shorter, not longer.

### Rendering

- **One encode for a whole project** (#633 idea 2, #357). #785 (merged 2026-11-28) renders a `--template` project
  with fit, captions and loudness as one encode. Projects with cuts or joins, silence, graphics,
  overlays or an audio stage, and sources that are variable frame rate, rotated, HDR or carry
  several audio tracks, still render in stages there (each has a named `render_path_reason`).
  - Why: each stage removed saves about one encode and one generation of quality loss.
  - Known: this needs each tool to state what it reads, writes and applies, so a chain can be
    checked before it runs. #785's planning step (each stage stops at the command that would write
    its file) is the starting point.
  - Done when: a project with cuts and overlays renders in one encode where its steps allow it,
    falls back with a named reason where they do not, and a test compares it with the staged
    render the way #785's test does.
- **Edit on a proxy, conform at the end** (#633 idea 5).
  - Why: on long or 4K sources most of the time goes to waiting on full-size encodes.
  - Known: `proxy.py` makes the small copy, and #783's `render.py --preview` renders a project
    small. Project and brand sizes are pixels of the final frame (#783), so decisions taken on a
    proxy must be stored in source time and final-frame units, not proxy pixels.
  - Done when: a project whose cuts, crops and caption positions were set against a proxy renders
    against the original with the same decisions, and a test checks the cut points and the crop
    box on both.

### Delivery

- **The rest of "deliver as one step"** (#633 idea 4). A template already exports the preset,
  meets the loudness by default (#579, 4.0.0), and runs the platform check with content rows
  (#575, 4.0.0; frame timing in #751). Two parts are left.
  - A size limit: `export.py --max-mb` exists, but a project's `export` block takes only
    `preset`, `fit`, `crf` and `normalize`, so a template cannot ask for one.
  - A contact sheet in the result: the review page shows six stills of the output, but it is for
    standalone use only, and the render's own result names no contact sheet.
  - Done when: a project states a size limit and the result says whether it was met, and the
    render's result names a contact sheet of the output.

### The edit's record

- **The project file as the memory of an edit** (#633 idea 6).
  - Why: after a lost context, or when the edit passes to a person or another agent, the work
    starts from one file instead of a chat history. It also makes review possible (#581).
  - Known: `render.py` and `multicam.py --write-project` write projects, and the review page saves
    an edited one. None of them records what was asked, what ran and what was measured. The usage
    record in #781 is a different thing: it is per machine and keeps no values.
  - Done when: each step appends what was asked, what ran and what was measured to the project;
    re-running or undoing one step starts from that file; a test hands the file to a fresh run
    and gets the same output.

## Not planned

- A new tool where an option on an existing one fits: the tool table is the contract's
  surface, and adding a tool is allowed but is the last resort (none is planned above).

## Detail Files

Earlier roadmap blocks as written at the time. Open with `muse.read` only the range a
question touches.

- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-roadmap-1-8-to-1-13.md` — 1.8.0–1.13.0: delivery/check/encoder flags, time grammar and HDR signal, 2.0 readiness, token diet, captions in any script, the audio bed; evals 8–14.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-roadmap-1-14-to-1-16.md` — 1.14.0–1.16.0 and the no-behaviour-change refactor: delivery templates, complex-script shaping and emoji, phrase-aware caption breaking, audiogram, auto chapters; evals 15–17.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-roadmap-1-17.md` — 1.17.0–1.17.3: caption size fitting, filler removal, beat cuts, batch/cache, and the template-path and caption-margin patches; evals 18–20.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-roadmap-1-18-to-1-25.md` — 1.18.0–1.25.0: measured analysis and multicam, routing fixes, MCP core set, overlong-word slice, contract examples, MCP prompts, karaoke word style and faststart; evals 21–23b and the cross-vendor runner.
- `~/workspace/custom-skills/video/kajisho5-ffmpeg-skill-roadmap-superseded-themes-2-0-eval-25.md` — the superseded 1.19.0/1.20.0/1.21.0 themes as written, the 2.0.0 breaks, and the partial Eval 25.
