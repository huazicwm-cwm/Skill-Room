# OpenMontage — Setup, API Keys, and Local GPU

Detail for `OpenMontageInc__OpenMontage/README.md`. Open when installing OpenMontage, fixing an existing environment, or deciding which optional keys to add. Provider pricing and free tiers live in the repo's `docs/PROVIDERS.md` and drift; check there before quoting costs.

## Manual install (no `make`)

Prerequisites and the standard `make setup` install are in the README's Quick start. FFmpeg installs via `brew install ffmpeg`, `sudo apt install ffmpeg`, or ffmpeg.org.

macOS/Linux:

```bash
python3 -m venv .venv && source .venv/bin/activate && python -m pip install 'pip>=26.2.2' && python -m pip install -r requirements.txt && cd remotion-composer && npm install && cd .. && python -m pip install piper-tts && cp .env.example .env
```

Windows PowerShell:

```powershell
py -3 -m venv .venv; .\.venv\Scripts\Activate.ps1; python -m pip install 'pip>=26.2.2'; python -m pip install -r requirements.txt; cd remotion-composer; npm install; cd ..; python -m pip install piper-tts; Copy-Item .env.example .env
```

Windows: if `npm install` fails with `ERR_INVALID_ARG_TYPE`, use `npx --yes npm install` instead.

Existing environments: activate the project environment, run `python -m pip install --upgrade 'pip>=26.2.2' 'certifi>=2026.10.19'`, then restart long-running Python processes. Those minimums update both the application CA bundle and pip's bundled CA store for the eMudhra intermediate CA compromise. Update the OS trust store too, since pip may also use system certificates; custom CA bundles need separate maintenance. `make install` and `make install-dev` enforce the Python package minimums on later installs.

## Optional API keys (`.env`)

Every key is optional; more keys unlock more tools.

| Variable | Unlocks |
|---|---|
| `FAL_KEY` | FLUX images; Google Veo, Kling, MiniMax video; Recraft images |
| `ATLASCLOUD_API_KEY` | Atlas Cloud: Seedream/Nano Banana/GPT Image; Kling/Seedance/Hailuo video |
| `KLING_API_KEY` | Official Kling video, image, TTS, avatar, lip sync |
| `KLING_API_BASE_URL` | Optional; default is the Singapore API endpoint |
| `PEXELS_API_KEY` | Free stock footage and images |
| `PIXABAY_API_KEY` | Free stock footage and images |
| `UNSPLASH_ACCESS_KEY` | Free stock images |
| `SUNO_API_KEY` | Full songs and instrumentals |
| `ELEVENLABS_API_KEY` | Premium TTS, AI music, sound effects |
| `OPENAI_API_KEY` | OpenAI TTS, GPT Image 2 |
| `XAI_API_KEY` | Grok image generation/edits and video generation |
| `GOOGLE_API_KEY` | Google Imagen images, Google TTS (700+ voices) |
| `ARK_API_KEY` | Volcengine Ark direct: Seedance 2.0 Standard/Fast/Mini |
| `HEYGEN_API_KEY` | HeyGen gateway: Veo, Sora, Runway, Kling |
| `RUNWAY_API_KEY` | Runway Gen-4 direct |

## Free local video generation (GPU)

```bash
make install-gpu
```

Then in `.env`: `VIDEO_GEN_LOCAL_ENABLED=true` and `VIDEO_GEN_LOCAL_MODEL=wan2.2-ti2v-5b` (alternatives: `wan2.1-1.3b`, `wan2.1-14b`, `hunyuan-1.5`, `ltx2-local`, `cogvideo-5b`).

## Capability check commands

```bash
python -c "from tools.tool_registry import registry; import json; registry.discover(); print(json.dumps(registry.support_envelope(), indent=2))"
python -c "from tools.tool_registry import registry; import json; registry.discover(); print(json.dumps(registry.provider_menu(), indent=2))"
```

For day-to-day preflight, the existing detail `openmontage-preflight-and-tools.md` (written for `AGENT_GUIDE.md`) covers the human-ready `provider_menu_summary()` rollup and warns against pasting the raw `support_envelope()` dump into chat.

## Backlot commands

```bash
python -m backlot open                  # library: every project on disk
python -m backlot open <project-id>     # one production's live board
python scripts/backlot_simulate_run.py  # simulated production, no real run needed
```

How Backlot works: `backlot/README.md` in the repo.
