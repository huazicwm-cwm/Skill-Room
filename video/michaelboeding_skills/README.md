# Skills

> **Version 5.30.0** - Added search-trend-product-scout: turn category search trends and customer problems into ranked product ideas and illustrated reports

Personal collection of agent skills using the open [SKILL.md standard](https://agentskills.io). Works with Claude Code and other AI assistants. Each skill lives in `skills/<name>/SKILL.md`; read that file before using a skill. This README is the catalog and setup summary; full setup, sub-agent rosters, and usage examples are in the detail files listed at the end.

## Installation

Claude Code:

```bash
/plugin marketplace add michaelboeding/skills
/plugin install skills@michaelboeding-skills
```

Other tools: copy the `skills/` folder to your project or follow your tool's skill installation docs.

Python dependencies (many skills need them; Python 3.10+ for `google-genai`):

```bash
./scripts/install.sh        # from the skills directory
# or: pip install -r requirements.txt
```

## Setup in brief

Some skills need API keys. Copy `env.example` to `~/.config/skills/.env` (keeps keys out of git) and fill it in, or export the variables in your shell profile instead. Never commit `.env` files or hardcode keys.

| Variable | Powers |
|----------|--------|
| `OPENAI_API_KEY` | DALL-E, Sora, TTS |
| `GOOGLE_API_KEY` | Imagen, Gemini (AI Studio) |
| `ELEVENLABS_API_KEY` | ElevenLabs TTS |
| `SUNO_API_KEY` / `UDIO_API_KEY` | Suno / Udio music |
| `ANTHROPIC_API_KEY` / `XAI_API_KEY` | Claude / Grok API (model council, optional) |

Vertex AI is the default backend for all Google-powered skills, with higher rate limits (Veo: 10/day on AI Studio vs 10/min on Vertex; Gemini TTS, Lyria, and Imagen likewise higher). Set `GOOGLE_CLOUD_PROJECT` (and `GOOGLE_CLOUD_LOCATION`, e.g. `us-central1`) after `gcloud auth application-default login`, setting the project, and enabling `aiplatform.googleapis.com`; the video scripts then auto-detect Vertex AI. Full commands, key sources, credential-security rules, the dependency table, troubleshooting, and the error-message table are in the setup detail file below.

## Skills vs agents

Everything is a skill (it has a SKILL.md), in two types. **Base skills** do one thing well (generate an image, create a chart, make a video) and can be used directly or called by agents. **Agent skills** (the `-agent` suffix) orchestrate other skills, have specialized sub-agents, and handle complete workflows end to end. Agents are still skills; think of them as skills that use skills. Sub-agents are invoked automatically by their skills and should not be called directly.

## Base skills (single-purpose)

| Skill | What it does | API keys |
|-------|--------------|----------|
| [image-generation](skills/image-generation/) | Generate/edit images (Gemini, DALL-E) | `GOOGLE_API_KEY` or `OPENAI_API_KEY` |
| [icon-generation](skills/icon-generation/) | Generate app icons with transparent backgrounds | `GOOGLE_API_KEY` |
| [background-remove](skills/background-remove/) | Remove backgrounds from images (AI-based) | None (`pip install rembg`) |
| [video-generation](skills/video-generation/) | Generate videos (Veo, Sora) | `GOOGLE_API_KEY` or `OPENAI_API_KEY` |
| [voice-generation](skills/voice-generation/) | Text-to-speech (Gemini TTS, ElevenLabs, OpenAI) | `GOOGLE_API_KEY`, `ELEVENLABS_API_KEY`, or `OPENAI_API_KEY` |
| [music-generation](skills/music-generation/) | Generate music (Lyria, Suno, Udio) | `GOOGLE_API_KEY`, `SUNO_API_KEY`, or `UDIO_API_KEY` |
| [chart-generation](skills/chart-generation/) | Data-driven charts (matplotlib) | None (`pip install matplotlib`) |
| [slide-generation](skills/slide-generation/) | PowerPoint slides from JSON | None (`pip install python-pptx`) |
| [device-framer](skills/device-framer/) | Wrap screenshots/recordings in iPhone frames | None (`pip install Pillow`, `brew install ffmpeg`) |
| [media-utils](skills/media-utils/) | Concat/mix audio/video (FFmpeg) | None (`brew install ffmpeg`) |
| [docx](skills/docx/) | Create/edit Word documents (OOXML) | None |
| [pptx](skills/pptx/) | Create/edit PowerPoint (advanced) | None (`npm install pptxgenjs`) |
| [xlsx](skills/xlsx/) | Create/edit Excel spreadsheets | None |
| [pdf](skills/pdf/) | PDF forms, extraction, validation | None |

## Research skills

Focused research workflows with traceable sources. Full intake, deliverables, caveats, and validation status are in the research-and-coding detail file.

| Skill | What it does |
|-------|--------------|
| [search-trend-product-scout](skills/search-trend-product-scout/) | Research category search trends, customer problems, and competing products to rank ideas and create illustrated opportunity reports |
| [expired-patent-scout](skills/expired-patent-scout/) | Ask about brands/products and markets, research recent patent expirations, and produce illustrated product-opportunity reports |

## Coding skills

No API keys needed, except model-council's optional provider keys above.

| Skill | What it does |
|-------|--------------|
| [style-guide](skills/style-guide/) | Analyze codebase conventions, generate style guide |
| [ios-to-android](skills/ios-to-android/) | Port iOS/Swift features to Android/Kotlin |
| [android-to-ios](skills/android-to-ios/) | Port Android/Kotlin features to iOS/Swift |
| [react-to-ios](skills/react-to-ios/) | Port React/React Native features to native iOS/Swift |
| [mobile-parity-check](skills/mobile-parity-check/) | Audit iOS/Android UI and UX in simulators with matching fake data and illustrated PDF reports |
| [add-to-xcode](skills/add-to-xcode/) | Auto-register new files with Xcode projects |
| [sidequest](skills/sidequest/) | Spawn parallel Claude sessions in new terminal tabs (macOS only) |
| [debug-council](skills/debug-council/) | Multi-agent debugging with majority voting |
| [feature-council](skills/feature-council/) | Multi-agent feature implementation, synthesize best parts |
| [parallel-builder](skills/parallel-builder/) | Decompose plans into parallel tasks |
| [model-council](skills/model-council/) | Get consensus from multiple AI models |
| [auto-permissions-review](skills/auto-permissions-review-install/) | Per-session AI permission review using Claude Haiku (enable/disable are separate skill dirs) |

Councils take 3–10 agents (`debug council of 5`, `feature council of 10`); minimum 3 for meaningful voting/synthesis. Parallel-builder uses as many as the decomposition needs, up to 10. Solver parameters and rosters are in the agents detail file.

### Auto permissions review

Reduces permission prompt fatigue by auto-approving safe operations and sending ambiguous commands to Haiku for review. Per-session; each terminal enables independently.

| Tool | Default mode | Accept-edits mode (Shift+Tab) |
|------|-------------|-------------------------------|
| `Read`, `Glob`, `Grep`, `LS`, `Agent` | instant allow | instant allow |
| Simple Bash (`ls`, `cat`, `find`, `git status`) | instant allow | instant allow |
| Complex Bash (pipes, substitution) | Haiku reviews | Haiku reviews |
| `Edit`, `Write` | normal prompt (you decide) | Haiku reviews |

```
/auto-permissions-review-install   # one-time setup
/auto-permissions-review-enable    # turn on (this session)
/auto-permissions-review-disable   # turn off (this session)
```

## Agent skills (orchestrators)

### Professional agents

Business analysis, research, and strategy:

| Agent | What it does | Sub-agents | Skills used |
|-------|--------------|------------|-------------|
| [cmo-agent](skills/cmo-agent/) | AI CMO: SEO audit, content, Reddit, HN, X growth | 6 (seo, geo, content-writer, reddit, hackernews, x) | site_audit.py, chart-generation |
| [brand-research-agent](skills/brand-research-agent/) | Analyze brands from websites | 5 (visual, voice, product, audience, competitive) | None |
| [product-engineer-agent](skills/product-engineer-agent/) | Design products with specs + visuals | 5 (industrial, mechanical, user, manufacturing, innovation) | image-generation |
| [market-researcher-agent](skills/market-researcher-agent/) | Research markets (TAM/SAM/SOM) | 4 (trend, consumer, industry, opportunity) | chart-generation |
| [patent-lawyer-agent](skills/patent-lawyer-agent/) | Patent drafting + IP guidance | 5 (prior-art, patentability, claims, strategy, drafter) | image-generation |
| [patent-prosecution-agent](skills/patent-prosecution-agent/) | Office action responses + prosecution | 5 (analyzer, strategist, amendment-drafter, argument-writer, distinguisher) | patent-lawyer-agent |
| [competitive-intel-agent](skills/competitive-intel-agent/) | Analyze competitors | 4 (feature, pricing, positioning, market) | chart-generation, image-generation |
| [copywriter-agent](skills/copywriter-agent/) | Marketing copy | 4 (headlines, body, ads, CTA) | None |
| [review-analyst-agent](skills/review-analyst-agent/) | Analyze product reviews | 4 (scraper, sentiment, issues, recommendations) | chart-generation |
| [pitch-deck-agent](skills/pitch-deck-agent/) | Create pitch decks | Workflow | slide-generation, chart-generation, image-generation |

### Producer agents

Create complete media by combining generation skills. Producers run Understand → Plan (storyboard/manifest) → Generate → Assemble (FFmpeg) → Deliver.

| Agent | What it creates | Skills used |
|-------|-----------------|-------------|
| [walkthrough-script-agent](skills/walkthrough-script-agent/) | Walkthrough video scripts for app features | app-demo-agent, voice-gen |
| [video-producer-agent](skills/video-producer-agent/) | Complete videos with voiceover + music | video-gen, voice-gen, music-gen, media-utils |
| [podcast-producer-agent](skills/podcast-producer-agent/) | Podcast episodes, dialogues | voice-gen, music-gen, media-utils |
| [audio-producer-agent](skills/audio-producer-agent/) | Audiobooks, ads, jingles | voice-gen, music-gen, media-utils |
| [social-producer-agent](skills/social-producer-agent/) | Multi-asset content packs | image-gen, video-gen, voice-gen |
| [app-demo-agent](skills/app-demo-agent/) | Polished demos from screen recordings | device-framer, voice-gen, music-gen, media-utils |

Professional and producer agents chain: e.g. brand-research-agent saves `brand_profile.json` that video-producer-agent matches for style, music, and voice; or market-researcher → product-engineer → patent-lawyer → pitch-deck for a complete launch package. Worked flows and every sub-agent roster are in the agents detail file; trigger-prompt examples for all skills are in the two usage detail files.

## License

MIT

## Detail Files

- `~/workspace/custom-skills/video/michaelboeding_skills-setup-and-troubleshooting.md` — dependency table, full API-key and Vertex AI setup, credential security, troubleshooting (token limits, plugin cache, Apple Silicon), error-message table. Open with `muse.read` when installing, configuring keys, or diagnosing a failure.
- `~/workspace/custom-skills/video/michaelboeding_skills-agents-and-workflows.md` — every sub-agent roster, council/builder solver parameters and sizes, patent and producer worked flows, chaining professional with producer agents. Open with `muse.read` when choosing council size or inspecting what an agent spawns.
- `~/workspace/custom-skills/video/michaelboeding_skills-usage-research-and-coding.md` — search-trend-product-scout and expired-patent-scout intake/deliverables/caveats/validation, plus style-guide, platform ports, mobile-parity-check, add-to-xcode, sidequest, councils, and model-council usage. Open with `muse.read` before running a research or coding skill.
- `~/workspace/custom-skills/video/michaelboeding_skills-usage-media-and-professional.md` — trigger-prompt examples for base media skills, the detailed cmo-agent flow, and professional/producer agent examples. Open with `muse.read` for example phrasing.
