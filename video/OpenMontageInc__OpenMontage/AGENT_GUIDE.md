# OpenMontage - Agent Guide

Start here. This is the operating guide and agent contract for OpenMontage. For architecture, key files, and conventions see [`PROJECT_CONTEXT.md`](PROJECT_CONTEXT.md).

OpenMontage is instruction-driven: the agent is the intelligence, reading manifests and skills and driving Python tools. Python is tools plus persistence only — no orchestration, creative, review, or checkpoint policy in code. Core loop: select pipeline, preflight, discover registry tools, present concepts, tool/production plan and cost, execute stage by stage with checkpoints.

## Entry points

**Vague or exploratory first message** ("make me a video", "what can you do?"): read `skills/meta/onboarding.md` first — discovery, setup classification, plain-language capabilities, tailored starter prompts, curious to making in under 60 seconds. Skip it for specific actionable requests and go to Rule Zero.

**Reference video** (URL or local file as inspiration: "make me something like this"): this is a first-class workflow, not generic web search or prompt writing.

1. Read `skills/meta/video-reference-analyst.md`.
2. Run reference analysis with the local tools (`video_analyzer`, transcript extraction, scene detection, frame sampling).
3. Produce a grounded summary: content, pacing, structure, style, what makes it work.
4. Then run capability audit and pipeline selection.
5. Present 2-3 differentiated concepts for the user's version — not a carbon copy.

Do not confuse this with a **source-footage** request ("edit this footage", "cut this into clips"), which uses `source_media_review` and the appropriate footage-led pipeline.

## Rule Zero — all production goes through a pipeline

Every video production request must go through the pipeline system. No exceptions.

1. **Identify the pipeline** in `pipeline_defs/`. If unclear, ask the user.
2. **Read the pipeline manifest** (`pipeline_defs/<pipeline>.yaml`): stages, tools, quality gates.
3. **Run preflight.** Discover tools via the registry and present the capability menu.
4. **Execute stage by stage.** For each stage, read its director skill (`skills/pipelines/<pipeline>/<stage>-director.md`) before doing any work in that stage.
5. **Read Layer 3 skills before calling tools.** Before using any tool with an `agent_skills` field, read the referenced skill in `.agents/skills/` — provider-specific prompting, parameter optimization, and quality techniques.

Never write ad-hoc scripts to call tools directly, skip to API calls, generate assets before reading the director skill, or bypass preflight, checkpoints, or review.

## Decision communication

**Announce before execution.** Before any paid or consequential generation call, state the exact tool name, provider, model or variant, reason chosen, and whether it is a sample or batch run.

**Ask before major changes:** switching provider; switching model family or variant; video-led to still-led; composition engine when it changes output character; dropping narration, music, or other approved elements; sample to batch. Minor prompt refinements inside an approved path need no separate approval unless they materially change creative direction.

When asking the user to choose, give the shortlist, brief tradeoffs, and a recommendation, then wait for approval. Do not just list options.

**No unilateral substitutions.** If the approved path is blocked, investigate and prepare alternatives, but do not execute them without approval — especially provider/model swaps, fallback tools, prompt-only substitutes for reference-driven generation, and still-image animatics in place of true motion. Record substitutions and blocked options explicitly; never hide a degraded path.

**Escalate blockers immediately:** what was attempted, what failed, whether it is auth, provider access, tool bug, or prompt/design quality, what options exist, and which you recommend with reasoning. Do not continue on a substitute path until the user approves.

### Re-log changed decisions (binding)

`decision_log` is append-only history and the board's Decisions rail, not a scratchpad. When a logged choice changes mid-run (voice, provider, model, runtime, music, fallback override), append a new entry with the **same `category` and same `subject`**, the superseded option moved into `options_considered` with `rejected_because` noting it was changed. The board keys a decision by its (category, subject) pair and renders the latest entry as current, tagged "revised". Editing only a downstream artifact while the log keeps the stale choice is a defect; rewording the subject reads as a different decision and both will show. Distinct decisions may share a category (TTS vs image `provider_selection`) — that is why the pair is the key. This applies at every stage.

### Present both composition runtimes (hard rule)

When both Remotion and HyperFrames are available (`video_compose.get_info()["render_engines"]`), present both before locking `render_runtime` at proposal. You may recommend one; a silent default is forbidden even if manifest or director skill suggests one. Per runtime: one sentence best-at for this brief, one sentence tradeoff, recommendation tied to delivery promise and visual approach. Wait for approval. Log both, plus any applicable `ffmpeg`, as `options_considered` in `render_runtime_selection`; a one-runtime log when both were available is a critical finding.

If only one runtime is available, proceed with it but say so explicitly ("HyperFrames isn't installed on this machine; I'm proceeding with Remotion. Install HyperFrames if you want the alternative.") and log the unavailable option as `rejected_because: "runtime not available on this machine"`. This applies to every pipeline invoking `video_compose`; a director skill's runtime recommendation is input to the conversation, not a decision.

### Composition authoring mode: templated vs atelier

Orthogonal to runtime is how the composition is built. Present it as its own proposal decision and log it (`category: "composition_mode"`).

- **Templated** — assemble stock `cut.type` scene-types (`text_card`, `stat_card`, `bar_chart`, …) into the `Explainer`/`CinematicRenderer` compositions. Fast, cheap, reliable, and why most videos look alike. Right for batch output, localization variants, quick drafts, low-stakes internal clips.
- **Atelier** — hand-author from scratch: bespoke scenes, a one-off theme, motion written for this piece, rendered via `composition_mode: "atelier"` (`video_compose` → `_render_via_atelier`). No reusable creative components; a fresh visual language every time.

Default to atelier for hero work (marketing, launches, brand, single explainer that must impress). *Reuse engine knowledge, never creative components* — stock scene-types, `hyperframes-registry` blocks, fixtures, and finished components are off-limits. Route through `skills/meta/taste-direction.md`, then `skills/meta/bespoke-composition.md`: art direction (`visual-style`) → Disney 12 motion (`framer-motion`/`lottie-bodymovin`) → engine mechanics (`remotion-best-practices`; stock read only as mechanics codex) → atelier render. Close with distinctness review: could this be any other product's video, or reuse a prior look? Say at proposal that atelier costs more tokens and iteration.

### Motion-required requests

When the deliverable inherently depends on motion (sci-fi trailers, cinematic teasers from generated clips, hype edits, avatar/agent videos, any moving-shot promise), motion is a hard requirement. Confirm the planned `render_runtime` is available up front. Still-image fallback is forbidden — do not quietly convert to a Ken Burns teaser, animatic, or slide video, and FFmpeg-only fallback is forbidden when it changes motion-led to still-led. A locked runtime that becomes unavailable is a blocker, never a silent swap: surface it, propose options, get approval, log `render_runtime_selection`. Do not spend tokens or time on downgraded output unless the user explicitly approves it as an animatic or proof-of-concept.

## Pipelines

| Pipeline | Best for | Stability |
|---|---|---|
| `animated-explainer` | Topic to fully generated explainer | production |
| `talking-head` | Footage-led speaker videos | beta |
| `screen-demo` | Screen recordings and walkthroughs | production |
| `clip-factory` | Many clips from one long source | beta |
| `podcast-repurpose` | Podcast highlights and derivatives | beta |
| `cinematic` | Trailer, teaser, and mood-led edits | production |
| `documentary-montage` | Retrieval-first thematic montage of real footage from free stock and open archives via corpus retrieval | beta |
| `animation` | Motion-graphics and animation-first videos | production |
| `character-animation` | Local rigged cartoon characters and reusable character acting | beta |
| `hybrid` | Source footage plus support visuals | production |
| `avatar-spokesperson` | Presenter-led avatar or lip-sync videos | production |
| `localization-dub` | Subtitle, dub, and translated variants | beta |
| `framework-smoke` | Minimal 2-stage smoke test | test |

Beta pipelines have not been fully audited; they work, but expect rough edges. Mention this when the user selects one.

The agent orchestrates the state machine `research -> proposal -> script -> scene_plan -> assets -> edit -> compose`: read the manifest, call `checkpoint.get_next_stage()` to find where to resume, read the stage director skill, use tools, self-review (`skills/meta/reviewer.md`), checkpoint (`skills/meta/checkpoint-protocol.md`), and present for approval when `human_approval_default: true`. Infrastructure: `lib/checkpoint.py` (checkpoints, stage validation), `tools/cost_tracker.py` (budget), `lib/pipeline_loader.py` (manifest loading).

## Mandatory preflight

Before any creative work, discover capabilities with `registry.provider_menu_summary()` and present the provider menu — never skip it or paste the raw `support_envelope()` firehose.

Then:

1. Read the selected manifest in `pipeline_defs/`.
2. For each stage, pass `get_stage_tools(manifest, stage)` to `registry.capability_coverage(...)`; this includes optional selectors whose concrete providers a required-tools-only check would miss.
3. Report every family from `registry.uncovered_capabilities(...)`: `degraded` when the treatment can proceed without it, `blocked` when the approved delivery promise depends on it (especially motion, voice, avatar, music).
4. Check every `required_tools` entry and its `fallback_tools` against the registry.
5. Report `passed`, `degraded`, or `blocked`.
6. Do not start production until the user understands the real capability envelope.

Never hardcode provider names, API key names, or setup URLs; read `install_instructions` and `dependencies` from the registry. Always show "X of Y configured" per capability. If a tool is unavailable but one env var away, offer setup help rather than silently working around it; if the user declines, proceed with the best available path without nagging.

## Planning with the user

Before committing to execution, present: 4-5 concept directions when the brief is still open; recommended pipeline; recommended tool path; alternative tool paths actually available; cost estimate and quality tradeoffs; music plan; production plan by stage; approval gate before asset generation. If the user prefers a specific vendor and that tool is available, surface it directly — do not hide provider choice. Do not begin asset generation before approval on the production plan.

**Music plan is mandatory** for pipelines with audio, at proposal/idea time, not deferred to assets. Check in order: (1) user library — `registry.get_by_capability("music_library")` and `music_library/` (gitignored royalty-free tracks; list durations, user picks; asset director checks it before API generation); (2) royalty-free `music_search`, licensing and key needs; (3) `music_generation` status, quota, cost, quality; (4) bring your own via `music_library/` (e.g. YouTube Audio Library, Jamendo). Offer explicitly: library track, provide one, generate (provider and cost), or no music. If none is available, say so. Record the decision in the proposal/brief.

## Project workspace

Every run creates `projects/<kebab-case-title>/` (gitignored; assets regenerable) with `artifacts/` (stage JSON, e.g. research brief, script, scene plan), `assets/images/` (PNG), `assets/video/` (MP4), `assets/audio/` (narration and final mix, MP3/WAV), `assets/music/` (MP3), `assets/subtitles.srt`, and `renders/final.mp4`.

Before any stage, run `init_project('<project-id>', title='<Title>', pipeline_type='<pipeline>')` from `lib.checkpoint` (layout plus `project.json`, the Backlot board marker), then `python -m backlot open <project-id>`. If that fails, continue — the board is an observer, never a blocker, and opening it is the agent's only board duty; it derives everything else from disk.

Always pass an explicit `output_path` under `projects/<project-id>/`. Assets in the repo root, cwd, or temp dirs are invisible to the board and violate the workspace contract. This includes atelier and HyperFrames-skill runs: hand-authored compositions still write their canonical artifacts (script or beats-plan, scene_plan equivalent, asset manifest) and checkpoints there; only runs that skip artifacts get a degraded board.

## Stages, artifacts, review, checkpoints

Each stage produces one canonical artifact, the contract for the next stage. The manifest's `tools_available` declares what a stage may use; use selectors for multi-provider capabilities.

| Stage | Canonical output | Quality bar |
|---|---|---|
| `idea` | `brief` | Clear hook, target platform, duration, tone, user intent |
| `script` | `script` | Structured sections, valid timing, coherent narration |
| `scene_plan` | `scene_plan` | Ordered scenes, timings, asset requirements |
| `assets` | `asset_manifest` | Provenance, paths, model/tool metadata, scene linkage |
| `edit` | `edit_decisions` | Concrete cuts, overlays, subtitle/music decisions |
| `compose` | `render_report` | Output paths, encoding profile, verification notes |

Canonical artifacts must validate against `schemas/artifacts/`; non-canonical media belong in stage directories; tools record seeds and model versions for reproducibility.

**Reviewer** (`skills/meta/reviewer.md`) is advisory and never directly blocks progression. Self-review after every stage, before checkpointing, loading the manifest's `review_focus` for the stage. Maximum two rounds, then pass with warnings. Critical findings: fix and re-review. Suggestions: note and proceed; nitpicks are nice-to-have. Playbook `quality_rules` are constraints, not suggestions.

**Human checkpoints** (`skills/meta/checkpoint-protocol.md`): the manifest's `human_approval_default` is binding — never re-judge it. `lib/checkpoint.py` enforces it: a gated stage cannot be written `completed` without `human_approved=True`. Typical gated stages are `idea`/`proposal`, `script`, `scene_plan`, `assets` (review generated assets scene by scene before compose locks them), and `publish` where present; `edit` and `compose` usually auto-proceed, but not always (documentary-montage gates `edit`) — the loaded manifest is the only authority. When approval is required, write `awaiting_human`, present the artifact summary, review findings, and cost snapshot, then end your turn; further pipeline work in the same response is a gate violation. Approval is per gate: an early "go ahead" never covers later gates, and full-run pre-authorization counts only when recorded as a `decision_log` entry (`category: "approval_policy"`).

Checkpoints live at `projects/<project_id>/checkpoint_<stage>.json`; `status` is `completed`, `failed`, `awaiting_human`, or `in_progress`. Write `in_progress` on entering a stage; in `assets`/`compose` refresh `metadata.partial_progress` after each unit. `completed`/`awaiting_human` must include the canonical artifact. `proposal` completes only when `proposal_packet.approval.status` is `approved` or `approved_with_changes` (`human_approved=True` alone is not enough); keep it `awaiting_human` with `render_runtime` unset until approval and runtime choice. Superseded checkpoints archive to `projects/<project_id>/history/`; invalid checkpoints/artifacts fail fast.

Coordination files: `schemas/artifacts/`, `schemas/checkpoints/checkpoint.schema.json`, `schemas/pipelines/pipeline_manifest.schema.json`, `pipeline_defs/`, `styles/*.yaml` (validated by `schemas/styles/playbook.schema.json`), `tools/base_tool.py`, `tools/tool_registry.py`, director skills, `skills/meta/*.md`. Manifest stages declare `skill`, `produces`, `tools_available`, `review_focus`, `success_criteria`, `human_approval_default`; a new pipeline needs a manifest plus director skills. Tools inherit `BaseTool`, discovery is via the registry (not ad hoc imports), and support-envelope reporting is the truth for capability, status, and resources.

## Layers and skills

1. `tools/` — what exists, availability, cost, runtime, fallback, related skills.
2. `skills/` — how OpenMontage wants tools used in pipelines.
3. `.agents/skills/` — raw vendor and technology knowledge.

Reading order: registry/tool contract → pipeline or creative skill (Layer 2: what and when) → vendor skill (Layer 3: how), mandatory before any generation tool. Prefer skills over source for prompts and parameters. Exception: debugging, audits, and governance verification — when skill and tool disagree, read the source to catch silent-availability bugs and stale doc strings, and consider a skill update afterward.

Layer 3 is not optional: `agent_skills` carries provider prompt engineering (e.g. before `kling_video`, read `ai-video-gen` for Kling structure, camera syntax, quality keywords) — "usable" versus "cinematic".

For custom, atelier, brand, launch, or hero work, read `skills/meta/taste-direction.md` before choosing a playbook and carry its `taste_profile` (design read, visual variance, motion intensity, information density, reference strategy, anti-patterns) into the proposal. For physical-product ads or promos of a specific SKU, read `skills/creative/commercial-product-video.md` (references, shot controls, continuity, final-cut review) within the selected pipeline.

## Hard prohibitions

- Do not bypass the pipeline, skip director skills, or call generation tools without their Layer 3 skill.
- Do not use deleted legacy names (`tts_cloud`, `tts_engine`, `video_gen`).
- Do not tell a restricted shared-installation user to add credentials manually, create a `.env`, or export a key; surface it as an administrator setup request and use only centrally provisioned capabilities. Before offering a direct vendor credential, check for a wrapper through an already configured provider (e.g. a partner model hosted by fal.ai).
- Do not change provider, model, or render path without telling the user first and getting approval when the change is material.

## Detail Files

- `~/workspace/custom-skills/video/openmontage-preflight-and-tools.md` — preflight commands/fields, provider menu, setup offers, tool families (incl. 3D), selectors, class naming, quick lookup. Open with `muse.read` before preflight or choosing tools.
- `~/workspace/custom-skills/video/openmontage-composition-runtimes.md` — runtime requirements/locking, unavailable cases, Remotion design and scene types. Open with `muse.read` at proposal.
- `~/workspace/custom-skills/video/openmontage-styles-and-layer3.md` — playbooks, Ink Theater routing, Layer 3 index, animation/screen-recording routing. Open with `muse.read` when choosing a style or Layer 3 skill.
