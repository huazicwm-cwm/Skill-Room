# OpenMontage — Style Playbooks, Ink Theater, and Layer 3 Skills

Detail for `OpenMontageInc__OpenMontage/AGENT_GUIDE.md`. Open when choosing a style playbook, for hand-drawn doodle briefs, or when looking up a Layer 3 skill by task rather than through a tool's `agent_skills` pointer.

## Style playbooks

| Playbook | Best for |
|---|---|
| `clean-professional` | Corporate, educational, SaaS |
| `premium-minimalist` | Investor updates, expert explainers, product narratives |
| `flat-motion-graphics` | Social media, TikTok, startups |
| `minimalist-diagram` | Technical deep-dives, architecture |
| `anime-ghibli` | Narrative animations, nature-themed stories, emotional storytelling, fantasy visuals |
| `ink-sketch` (Ink Theater) | Hand-drawn ink-on-white doodle animation. **Style id, not a YAML playbook** — there is no `styles/ink-sketch.yaml`; route through `skills/creative/ink-theater.md` |

The YAML playbooks are the files in `styles/`; `list_playbooks()` in `styles/playbook_loader.py` is the authoritative list.

## Hand-drawn doodle → Ink Theater / Ink Puppet

For any brief wanting a hand-drawn ink doodle look — "a sketch that comes to life", "a pencil/stick figure that walks or dances", "a little character that acts out the idea", whiteboard-doodle explainers — use the Ink Theater engine plus Ink Puppet mocap system (`skills/creative/ink-theater.md`, `ink-theater/README.md`). It is a style plus reusable engine, not a new pipeline:

- Illustration / contraption pieces run on the `animation` pipeline.
- A mocap character (draws itself → walks / dances / waves via `InkPuppet.choreograph([...])`) runs on `character-animation`.
- `/ink-art` creates a vector doodle from scratch.
- `/animated-drawing` animates a supplied drawing with mocap (raster; `skills/creative/animated-drawing.md`).

Never hand-tune character motion — the agent only chooses named mocap clips.

## Layer 3 skills by category

`.agents/skills/` is large. When not arriving through a tool's `agent_skills` pointer, find the file by what you are trying to do:

| Category | Skills |
|---|---|
| Composition runtime | `remotion`, `remotion-best-practices`, `synthetic-screen-recording` (fake terminal/UI demos via Remotion TerminalScene), `threejs-world-generation` (semantic terrain and free-viewpoint HyperFrames worlds) |
| Animation knowledge (generic) | `gsap-core`, `gsap-timeline`, `gsap-plugins` (SplitText / MorphSVG / DrawSVG / MotionPath / Flip / CustomEase), `gsap-utils`, `gsap-react`, `gsap-performance`, `gsap-scrolltrigger`, `gsap-frameworks`, `framer-motion` (Disney 12 principles), `lottie-bodymovin` (Lottie export) |
| Character animation | `character-rigging`, `svg-character-animation`, `pose-library-design`, `canvas-procedural-animation`, `character-animation-qa` |
| Image generation | `bfl-api`, `flux-best-practices` |
| Video generation | `seedance-2-0` (preferred premium default — cinematic, trailer, multi-shot, synced audio, lip-sync), `gemini-omni` (conversational video editing, reference tags, timecoded beats), `ai-video-gen`, `ltx2` |
| Audio | `elevenlabs`, `music`, `sound-effects`, `acestep`, `text-to-speech`, `azure-text-to-speech` (optional cloud TTS — tool `azure_tts`, same Speech key as `azure_stt`), `setup-api-key` |
| Speech-to-text | `speech-to-text` (whisper `transcriber` — default, offline), `azure-speech-to-text` (optional cloud STT — tool `azure_stt`, preferred when `AZURE_SPEECH_KEY` is set) |
| Avatar / lip-sync | `avatar-video`, `heygen`, `create-video`, `faceswap`, `video-translate`, `agents` |
| Capture | `playwright-recording` (browser flows), `ffmpeg` (post) |
| Visualization | `beautiful-mermaid`, `d3-viz`, `manim-composer`, `manimce-best-practices`, `manimgl-best-practices` |
| Media editing | `video-edit`, `video-download`, `video-understand`, `video-toolkit`, `visual-style` |

Meta routing files:

- Picking an animation runtime: `skills/meta/animation-runtime-selector.md` routes between Remotion primitives, GSAP plugins, framer-motion, Lottie, Manim, D3.
- Picking a screen-recording mode (real capture vs synthetic terminal): `pipeline_defs/screen-demo.yaml` plus `skills/pipelines/screen-demo/idea-director.md`.
