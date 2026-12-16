# michaelboeding/skills — setup, dependencies, and troubleshooting

Detail for `michaelboeding_skills/README.md`. Open when installing, configuring API keys or Vertex AI, or diagnosing a failure.

## Python dependencies

Many skills require Python packages. From the skills directory run `./scripts/install.sh`, or install manually with `pip install -r requirements.txt`. Requirements: Python 3.10+ (for `google-genai`) and pip.

| Package | Version | Used by |
|---------|---------|---------|
| `google-genai` | ≥1.0.0 | image-generation, video-generation, voice-generation, music-generation |
| `matplotlib` | ≥3.7.0 | chart-generation |
| `numpy` | ≥1.24.0 | chart-generation |
| `python-pptx` | ≥0.6.21 | slide-generation |
| `Pillow` | ≥10.0.0 | slide-generation, image processing |
| `rembg` | ≥2.0.50 | background-remove, icon-generation |

Optional: `ffmpeg` (`brew install ffmpeg`) for media-utils and audio/video processing. Producer agents need FFmpeg for assembly (`brew install ffmpeg` on macOS, `apt install ffmpeg` on Linux) and `pip install google-genai`.

`requirements.txt` also lists `certifi>=2024.0.0` (macOS SSL), `markdown>=3.4.0`, and `weasyprint>=60.0` (patent-lawyer-agent PDF export). OpenAI and ElevenLabs are called via urllib, so no pip package is needed for them unless the optional SDK lines in `requirements.txt` are uncommented.

## API keys

Some skills require API keys. Copy the example file to your config directory (keeps keys safe from git) and edit it:

```bash
mkdir -p ~/.config/skills
cp env.example ~/.config/skills/.env
# Edit ~/.config/skills/.env with your keys
```

The scripts check `~/.config/skills/.env` first, then `~/.env`, then `.env` in the repo (local development only). Alternatively, export the variables in your shell profile (`~/.bashrc`, `~/.zshrc`, or `~/.bash_profile`) and restart the terminal or `source` the profile:

```bash
export OPENAI_API_KEY="sk-..."          # DALL-E, Sora, TTS
export GOOGLE_API_KEY="..."             # Imagen, Gemini (AI Studio)
export ELEVENLABS_API_KEY="..."         # ElevenLabs TTS
export SUNO_API_KEY="..."               # Suno music
export UDIO_API_KEY="..."               # Udio music
export ANTHROPIC_API_KEY="sk-ant-..."   # Claude API (model council, optional)
export XAI_API_KEY="..."                # Grok API (model council, optional)
```

Where to get keys: OpenAI https://platform.openai.com/api-keys · Google AI Studio https://aistudio.google.com/apikey · Google Cloud https://console.cloud.google.com/ · ElevenLabs https://elevenlabs.io · Suno https://suno.com · Udio https://udio.com · Anthropic https://console.anthropic.com/ · xAI https://console.x.ai/

Optional for cmo-agent: `GOOGLE_PSI_API_KEY` for PageSpeed Insights scores, and the `lighthouse` CLI for a full browser audit.

## Google Cloud / Vertex AI (default for Google skills)

Vertex AI is the default backend for all Google-powered skills, with higher rate limits: Video (Veo) 10/day on AI Studio vs 10/min on Vertex; Voice (Gemini TTS), Music (Lyria), and Image (Imagen) are limited on AI Studio and higher on Vertex.

One-time setup:

```bash
# 1. Install Google Cloud SDK: https://cloud.google.com/sdk/docs/install
# 2. Login and set project
gcloud auth application-default login
gcloud config set project YOUR_PROJECT_ID
# 3. Enable Vertex AI API
gcloud services enable aiplatform.googleapis.com
# 4. Export project (add to .env or shell profile)
export GOOGLE_CLOUD_PROJECT="your-project-id"
export GOOGLE_CLOUD_LOCATION="us-central1"  # or us-east4
```

The video generation scripts auto-detect and use Vertex AI when `GOOGLE_CLOUD_PROJECT` is set.

## Credential security

Do store keys in `~/.config/skills/.env`, use `gcloud auth` for local dev, use service accounts for CI/CD, and rotate keys if exposed. Don't commit `.env` files to git, hardcode keys in scripts, share API keys publicly, or store keys in a repo even if private.

For CI/CD or production: use a service account (`export GOOGLE_APPLICATION_CREDENTIALS="/path/to/service-account.json"`), or Workload Identity on GKE/Cloud Run, which authenticates automatically with no keys.

## Troubleshooting

**Agents hitting token limits.** On `API Error: Claude's response exceeded the 32000 output token maximum`, add `export CLAUDE_CODE_MAX_OUTPUT_TOKENS=64000` to `~/.bashrc` or `~/.zshrc` and restart Claude Code. It only uses more when needed. This commonly happens with `feature-council` on complex features; 64K allows full outputs without truncation.

**Missing API key.** On e.g. `OPENAI_API_KEY environment variable not set`: get the key from the provider, export it (`export OPENAI_API_KEY="sk-your-key-here"`), add the export to your shell profile for persistence, and restart the terminal or `source ~/.bashrc`.

**API rate limit / quota exceeded.** Wait a few minutes and retry, check the provider usage dashboard, upgrade the plan if needed, or try a different API (e.g. Google instead of OpenAI).

**Generation failed.** Common causes: content policy violation (rephrase the prompt), network error (check the connection), invalid parameters (check the error message).

**Skill not triggering.** Use explicit trigger phrases (e.g. "generate an image of..."), check the plugin is installed (`/plugin list`), and update it (`/plugin update skills@michaelboeding-skills`).

**Plugin not updating / missing skills.** Run `./scripts/update-plugin.sh` from the skills repo directory, or clear the cache manually (`rm -rf ~/.claude/plugins/cache/michaelboeding-skills` and `rm -rf ~/.claude/plugins/cache/temp_local_*`), then `/plugin update skills@michaelboeding-skills` in Claude Code and restart Claude Code (quit and reopen; required for changes to take effect).

**Script errors.** Ensure Python 3 is installed (`python3 --version`), check the key is exported without printing it (`test -n "$OPENAI_API_KEY" && echo set`), and run the script directly to see detailed errors, e.g. `python3 ~/.claude/plugins/marketplaces/michaelboeding-skills/skills/image-generation/scripts/dalle.py --prompt "test"`.

**Architecture mismatch (Apple Silicon).** `dlopen(...pydantic_core...incompatible architecture (have 'x86_64', need 'arm64'))` means pip installed x86_64 packages under Rosetta. Fix: `/usr/bin/arch -arm64 pip3 install --force-reinstall pydantic pydantic-core google-genai`. Prevention: run `./scripts/install.sh` (auto-detects Apple Silicon), or ensure Claude Code isn't running under Rosetta (right-click app → Get Info → uncheck "Open using Rosetta" → restart).

## Error messages

| Error | Meaning | Solution |
|-------|---------|----------|
| `API_KEY environment variable not set` | Missing API key | Export the required key (see API keys above) |
| `API error (401)` | Invalid API key | Check the key is correct and active |
| `API error (429)` | Rate limit exceeded | Wait and retry, or use a different API |
| `API error (400)` | Bad request | Check prompt/parameters |
| `Content policy violation` | Prompt rejected | Rephrase to be appropriate |
| `Text too long` | Exceeded character limit | Shorten the text or split into parts |
