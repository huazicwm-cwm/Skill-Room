# OpenMontage

**The first open-source, agentic video production system.** [openmontage.video](https://openmontage.video) · [GitHub](https://github.com/calesthio/OpenMontage) · License: [GNU AGPLv3](LICENSE) · Translations: [Português (Brasil)](README_pt-BR.md), [Español](README_es.md), [简体中文](README_zh-CN.md)

OpenMontage turns an AI coding assistant into a full video production studio. Describe what you want in plain language; the agent handles research, scripting, asset generation, editing, and final composition. It works with Claude Code, Cursor, Copilot, Windsurf, and Codex — any assistant that can read files and run code. Per-platform config files (`CLAUDE.md`, `CURSOR.md` + `.cursor/rules/`, `COPILOT.md` + `.github/copilot-instructions.md`, `CODEX.md`, `.windsurfrules`) all point to the shared [`AGENT_GUIDE.md`](AGENT_GUIDE.md) (operating guide and agent contract) and [`PROJECT_CONTEXT.md`](PROJECT_CONTEXT.md) (architecture reference).

The distinguishing capability: besides image-based videos, OpenMontage makes a real **video video** on free/open-source workflows. The agent builds a corpus from free stock footage and open archives, retrieves actual motion clips, edits them into a timeline, and renders a finished piece — not the usual "animate a handful of stills and call it video."

Stated scale: 10+ production pipelines, 100+ production tools, 60+ provider integrations, and 700+ agent skill and production-knowledge files. Treat those counts as the project's own claim; the tool registry and `pipeline_defs/` are the live inventory.

## Start from a video you already love

Paste a **YouTube video, Short, Reel, TikTok, or local clip**. The agent analyzes transcript, pacing, scenes, keyframes, and style, then returns 2–3 differentiated concepts, an honest tool path, cost estimates, and a sample before full production:

```text
"Here's a YouTube Short I love. Make me something like this, but about quantum computing."
```

The plan states what it keeps from the reference (pacing, hook style, structure, tone), what it changes (topic, visual treatment, angle, narration), what it will cost at the target duration before any asset generation, and what it will actually look like with the tools currently available.

## Quick start

Prerequisites: Python 3.10+, FFmpeg, Node.js on a patched line (22.23.4+, 24.22.1+, or 26.12.1+; `.node-version` selects 22.23.4), and an AI coding assistant.

```bash
git clone https://github.com/calesthio/OpenMontage.git
cd OpenMontage
make setup
```

Then open the project in the assistant and say what you want, for example "Make a 60-second animated explainer about how neural networks learn", or for the real-footage path: "Make a 75-second documentary montage about city life in the rain. Use real footage only, no narration, elegiac tone, with music."

The agent researches with live web search, generates images, writes and narrates the script with voice direction, finds royalty-free music, burns in word-level subtitles, and renders — subject to the approval gates and self-review under Production governance below.

Manual install without `make`, the Windows npm workaround, the pip/certifi CA-compromise minimums for existing environments, the full optional API-key list, and free local GPU generation are in the setup detail file below. All API keys are optional — more keys simply unlock more tools.

For an agent operating this repo, the README's contract is: read `AGENT_GUIDE.md`, then `PROJECT_CONTEXT.md`; do not improvise the workflow — real work goes through `pipeline_defs/`, stage director skills in `skills/pipelines/`, and tool discovery via the registry; check the actual capability envelope before promising anything; treat every video request as a pipeline selection problem (pick pipeline, read manifest, read stage skill, then use tools).

## What you get with zero API keys

| Capability | Free tool | What it does |
|---|---|---|
| Narration | Piper TTS | Offline text-to-speech |
| Open footage | Archive.org + NASA + Wikimedia Commons | Archival footage, educational media, documentary texture |
| Extra stock | Pexels + Unsplash + Pixabay | Stock footage/images; developer keys are free |
| Composition (React) | Remotion | Spring-animated image scenes, text/stat cards, charts, TikTok-style word-level captions, TalkingHead |
| Composition (HTML/GSAP) | HyperFrames | Kinetic typography, product promos, launch reels, registry blocks, website-to-video, rigged SVG character animation |
| Post-production | FFmpeg | Encoding, subtitle burn-in, audio mixing, color grading |
| Subtitles | Built-in | Captions with word-level timing |

The render runtime is picked at proposal time and locked as `render_runtime`; silent swaps are a governance violation. Remotion is the default for data-driven explainers and the existing React scene stack; HyperFrames is the default for motion-graphics-heavy briefs that express naturally as HTML + GSAP, including the character-animation pipeline's SVG/GSAP rig output. `skills/core/hyperframes.md` holds the full decision matrix.

Three free-ish paths:

- **Image-based video:** Piper narrates, images provide the visuals, Remotion animates them into a polished edit.
- **Local character animation:** SVG rigs, pose libraries, and GSAP timelines rendered by HyperFrames to `projects/<project-name>/renders/final.mp4`.
- **Real-footage video:** the documentary montage pipeline builds a CLIP-searchable corpus from Archive.org, NASA, Wikimedia Commons, and optional free-key sources (Pexels, Unsplash), then cuts actual motion footage into a finished video. To get this path, ask for a documentary montage, tone poem, or stock-footage collage and explicitly say **use real footage only**.

Starter prompts by budget tier, showcase videos with their techniques and costs, and `make demo` are in the examples detail file below; [`PROMPT_GALLERY.md`](PROMPT_GALLERY.md) has more tested prompts with expected costs.

## Backlot: the living storyboard

Backlot is a local board that fills itself in as a pipeline runs — stages light up, the script lands as a screenplay page, scene cards shimmer while assets generate, and every provider decision and dollar spent is on the wall. It opens automatically when a production starts and derives everything from the project files the pipeline already writes; no setup or reporting step.

Asset generation pauses on a scene-by-scene contact sheet (takes, prompts, per-asset cost, quality scores), so visuals are approved before the render. Creative gates hold until answered in chat; the board shows what is waiting and why. The library lists every production on the machine, live-first, and **REPLAY RUN** replays a finished production from its timestamps, scrubbable end to end. Commands and internals: setup detail file below and [`backlot/README.md`](backlot/README.md).

## Pipelines

Each pipeline is a complete workflow from idea to finished video. `pipeline_defs/` is the authoritative list; the main ones are:

| Pipeline | Produces | Best for |
|---|---|---|
| Animated Explainer | Explainer with research, narration, visuals, music | Education, tutorials, topic breakdowns |
| Animation | Motion graphics, kinetic typography, animated sequences | Social media, product demos, abstract concepts |
| Avatar Spokesperson | Avatar-driven presenter videos | Corporate comms, training, announcements |
| Character Animation | Rigged SVG/GSAP character acting | Cartoon character scenes, local/free production |
| Cinematic | Trailer, teaser, mood-driven edits | Brand films, teasers, promotion |
| Clip Factory | Batch of ranked short-form clips from one long source | Repurposing long content for social |
| Documentary Montage | Thematic montage from a CLIP-indexed corpus of free stock and open archives (Pexels, Archive.org, NASA, Wikimedia, Unsplash) | Video essays, mood pieces, real-footage video without paid generation APIs |
| Hybrid | Source footage plus AI-generated support visuals | Enhancing existing footage with graphics |
| Localization & Dub | Subtitle, dub, translate existing video | Multi-language distribution |
| Podcast Repurpose | Podcast highlights to video | Podcast marketing, audiograms |
| Screen Demo | Polished screen recordings and walkthroughs | Product demos, tutorials, documentation |
| Talking Head | Footage-led speaker videos | Presentations, vlogs, interviews |

Every pipeline follows the same flow:

```text
research -> proposal -> script -> scene_plan -> assets -> edit -> compose
```

Each stage has a director skill — a Markdown instruction file for executing that stage. The agent reads the skill, uses the tools, self-reviews, checkpoints state, and asks for human approval at creative decision points.

Web research is a first-class stage: before any script is written, the agent searches YouTube, Reddit, Hacker News, news sites, and academic sources — 15–25+ searches per the project — and cites data points, audience questions, trending angles, and visual references in a structured research brief.

## How it works

Agent-first architecture: there is no code orchestrator; the AI coding assistant is the orchestrator. It reads the pipeline manifest (YAML: stages, tools, review criteria, success gates), reads the stage director skill (Markdown: how to execute), calls Python tools, self-reviews against schema, playbook, and quality checks, checkpoints state as resumable JSON with decision log and cost snapshot, presents for approval, passes a pre-compose validation gate (delivery promise, slideshow risk, renderer governance), renders with Remotion, HyperFrames, or FFmpeg matched to the visual grammar, then runs post-render self-review (ffprobe, frame extraction, audio analysis, promise verification). The final video is presented only if self-review passes.

Python provides tools and persistence. Creative decisions, orchestration logic, review criteria, and quality standards live in readable YAML manifests and Markdown skills that can be inspected and customized; every decision is logged with alternatives, confidence scores, and reasoning.

Repository layout: `tools/` (registered production tools: `video/` 20+ generation providers plus compose/stitch/trim, `audio/` 10+ speech providers plus music/mixing/enhancement, `graphics/` 15+ image providers plus diagrams/code snippets/math, `enhancement/`, `analysis/`, `avatar/`, `subtitle/`), `pipeline_defs/` (YAML manifests), `skills/` (`pipelines/`, `creative/`, `core/`, `meta/`), `schemas/` (20+ JSON Schemas), `styles/` (visual style playbooks), `remotion-composer/` (React/Remotion engine), `lib/` (config, checkpoints, pipeline loader), `tests/` (contract tests, QA integration, eval harness). `docs/ARCHITECTURE.md` is the full technical reference.

Three-layer knowledge architecture: Layer 1, `tools/` + `pipeline_defs/` — what exists; Layer 2, `skills/` — how OpenMontage wants it used; Layer 3, `.agents/skills/` — deep external technology knowledge. Each tool declares which Layer 3 skills it relies on.

## Providers, styles, output

Every capability supports free/local alternatives alongside premium cloud APIs, with no vendor lock-in: the scored selector ranks providers and picks the best match. Categories span video generation (Kling, Seedance, Veo, Runway, Grok, MiniMax, local WAN/Hunyuan/CogVideo/LTX, stock), image generation (FLUX, Imagen, GPT Image, Seedream, Recraft, local diffusion, stock), TTS (ElevenLabs, Google, OpenAI, Piper, and others), music/SFX (Suno, ElevenLabs), plus always-free post-production, enhancement, analysis, and avatar/lip-sync tools. The full provider tables and platform output profiles (YouTube 16:9/4K, Shorts/Reels/TikTok 1080x1920, Instagram feed 1080x1080, LinkedIn, cinematic 2560x1080) are in the providers detail file below; [`docs/PROVIDERS.md`](docs/PROVIDERS.md) is authoritative for setup, pricing, and free tiers.

Style playbooks in `styles/` define the visual language — typography, color palettes, motion styles, audio profiles, quality rules — applied consistently across all generated assets. `styles/` itself (and `list_playbooks()` in `styles/playbook_loader.py`) is the authoritative playbook list.

Local LLM support via Ollama and LM Studio is stated as coming soon, not a current capability; until it lands, orchestration needs one of the coding assistants above.

## Production governance

- **Human approval gates are enforced, not suggested.** Proposal, script, scene plan, generated assets, and publish pause for sign-off; the checkpoint writer rejects a "completed" gated stage without recorded approval, and superseded checkpoints are archived so the audit trail survives revisions. Review happens visually on the Backlot board.
- **Pre-compose validation** blocks a render that violates the delivery promise (e.g. a "motion-led" video that is 80% stills), has critical slideshow risk, or lacks the renderer family — catching broken plans before GPU time is spent.
- **Post-render self-review** runs ffprobe validation, extracts frames at 4 positions to check for black frames and broken overlays, analyzes audio for silence and clipping, verifies the delivery promise, and checks subtitles. A failed review means the video is not presented.
- **Slideshow risk scoring** covers 6 dimensions: repetition, decorative visuals, weak motion, shot intent, typography overreliance, unsupported cinematic claims.
- **Source media inspection:** user-supplied footage is probed (resolution, codec, audio channels, duration) and turned into planning implications before any creative decision; content is never hallucinated from filenames.
- **Scored provider selection:** 7 dimensions weighted task fit 30%, output quality 20%, control features 15%, reliability 15%, cost efficiency 10%, latency 5%, continuity 5%. The winner, its score, and all alternatives are logged. Loose brief context (e.g. "Pixar-style animated short with character consistency") is normalized into scorer-friendly intent and style signals, and selector output surfaces the chosen provider's `agent_skills` so the right Layer 3 skill can be read before prompting.
- **Decision audit trail:** provider selection, style/playbook choice, music, voice, renderer family, and any fallback or downgrade are logged with alternatives, confidence, and reasoning, persisting across all stages.
- **Budget controls:** estimate before execution, reserve before the call, reconcile actual spend after; modes `observe` (track only), `warn` (log overruns), `cap` (hard limit); per-action approval above a threshold (default $0.50); total budget cap default $10, configurable.

## Contributing, testing, community

How to add a tool or pipeline, the test commands, and community/contact routes are in the examples detail file below.

## Detail Files

- `~/workspace/custom-skills/video/openmontage-readme-setup-and-keys.md` — prerequisites in full, manual install for macOS/Linux and Windows, pip/certifi CA minimums, every optional `.env` API key and what it unlocks, local GPU setup, capability-check and Backlot commands. Open when installing, repairing an environment, or deciding which keys to add.
- `~/workspace/custom-skills/video/openmontage-readme-providers-and-output.md` — full provider tables by category, post/enhancement/analysis/avatar tools, composition engine details, and platform output profiles. Open when choosing a provider or render profile; `docs/PROVIDERS.md` in this repo outranks it on pricing and availability.
- `~/workspace/custom-skills/video/openmontage-readme-examples-and-contributing.md` — the eight showcase videos with techniques, costs, and links; starter prompts by budget tier; how to add a tool or pipeline; testing and community routes. Open for a worked example, a starter prompt, or contribution steps.
- `~/workspace/custom-skills/video/openmontage-preflight-and-tools.md` — preflight and provider-menu handling for `AGENT_GUIDE.md`. Open before preflight or when presenting capabilities and setup options.
- `~/workspace/custom-skills/video/openmontage-composition-runtimes.md` — render-runtime selection and Remotion scenes for `AGENT_GUIDE.md`. Open at proposal when choosing a runtime or designing Remotion scenes.
- `~/workspace/custom-skills/video/openmontage-styles-and-layer3.md` — style playbooks including Ink Theater, and Layer 3 skill lookup, for `AGENT_GUIDE.md`. Open when choosing a playbook or for hand-drawn doodle briefs.
