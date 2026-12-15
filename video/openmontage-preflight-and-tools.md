# OpenMontage — Preflight, Provider Menu, and Tools

Detail for `OpenMontageInc__OpenMontage/AGENT_GUIDE.md`. Open before preflight, when presenting capabilities or setup options, or when choosing/inspecting tools.

## Preflight commands

Use `provider_menu_summary()` first — the human-ready rollup. The raw `support_envelope()` dump is a firehose (megabytes of JSON on a well-configured machine); pasting it into chat will bury the user.

```bash
python -c "
from tools.tool_registry import registry
import json
registry.discover()
print(json.dumps(registry.provider_menu_summary(), indent=2))
"
```

Translate its four fields into plain language:

- `composition_runtimes` — booleans for `ffmpeg`, `remotion`, `hyperframes`. Source of truth for the present-both-runtimes rule.
- `capabilities[]` — one entry per capability family with `configured / total` counts and provider lists. Ready-made for the "N of M configured" menu.
- `setup_offers[]` — unavailable tools whose install is a 1-minute env-var fix. Lead with these when offering upgrades.
- `runtime_warnings[]` — signals like "hyperframes: npm package not resolvable". Surface verbatim; these silent-failure bugs break the governance contract.

Deeper inspection only when the summary is not enough:

```bash
# Full menu — grouped available/unavailable per capability.
python -c "from tools.tool_registry import registry; import json; registry.discover(); print(json.dumps(registry.provider_menu(), indent=2))"

# Raw envelope — every tool's full contract. Slow/firehose; debugging only.
python -c "from tools.tool_registry import registry; import json; registry.discover(); print(json.dumps(registry.support_envelope(), indent=2))"

# Capability and provider catalogs.
python -c "from tools.tool_registry import registry; import json; registry.discover(); print(json.dumps(registry.capability_catalog(), indent=2))"
python -c "from tools.tool_registry import registry; import json; registry.discover(); print(json.dumps(registry.provider_catalog(), indent=2))"
```

## Provider menu presentation

Present the summary as a capability menu, not a flat tool list. Use `provider_menu()` directly only for per-tool detail the summary collapses.

```
YOUR CAPABILITIES

  Video Generation:  0/13 configured
  Image Generation:  1/7 configured
  Text-to-Speech:    1/3 configured
  Music Generation:  1/1 configured
  Composition:       3/3 configured (FFmpeg, video_stitch, video_trimmer)

  You can produce videos now with images + TTS + FFmpeg.
  Quick upgrades available — see below.
```

For each capability with unavailable providers, read `install_instructions` from the menu output and present setup options grouped by effort and by shared env var (from `dependencies`; e.g. "FAL_KEY unlocks 3 providers"):

```
QUICK SETUP OPTIONS (1-minute each — set an env var in .env)
  Video Generation (0/13 -> unlock the biggest upgrade): ...
  Image Generation (1/7 -> more style options): ...
  Text-to-Speech (1/3): ...

LOCAL OPTIONS (free, needs hardware):
  Tools with runtime=LOCAL or runtime=LOCAL_GPU — read from the menu.

Already Available:
  List what's working. The user should feel good about what they have.
```

Rules: never hardcode provider names, API key names, or setup URLs — read `install_instructions` and `dependencies` from the registry. Always show the ratio "X of Y configured". Group by capability, not individual tool. Show what they can do now, then what they could unlock. If the user declines setup, proceed with the best available path — no nagging. Never present a single unavailable tool in isolation.

## Setup offers

When tools are `UNAVAILABLE` but fixable by simple configuration, offer setup help instead of silently working around the limitation.

| Fix complexity | Action |
|---|---|
| 1-minute fix (env var) | Offer to help configure now — read `install_instructions` |
| 5-minute fix (install) | Explain what to install and why — read `install_instructions` |
| Complex fix (GPU, model download) | Note the limitation, explain what it would unlock, move on |

Always say what they are missing and what they would gain, and the cost difference (free local vs paid API). Group related fixes sharing an env var. Declined setup means proceed, no nagging.

## Capability discovery

Two layers: selector tools (capability-level routing such as `tts_selector`, `video_selector`) and provider tools (concrete registry tools calling a specific backend). Always inspect the registry first; do not rely on memory or old docs when it can answer.

For finalist tools inspect `capability`, `provider`, `usage_location`, `supports`, `fallback_tools`, and `related_skills`. Each tool also declares `best_for`, `install_instructions`, `runtime` (`LOCAL`, `API`, `LOCAL_GPU`, `HYBRID`), and `status` — read these, do not assume strengths from memory.

## Tool families

Do not maintain hardcoded tool lists; query the registry at runtime (`capability_catalog()` grouped by capability, `provider_catalog()` grouped by provider). Families to look for:

- **tts** — text-to-speech; route via `tts_selector`.
- **video_generation** — cloud, local GPU, stock; route via `video_selector`.
- **image_generation** — cloud, local GPU, stock; route via `image_selector`.
- **music_generation** — music and sound effects.
- **video_post** — composition, stitching, trimming (FFmpeg, always local).
- **audio_processing** — mixing, enhancement (FFmpeg, always local).
- **analysis** — transcription, scene detection, frame sampling.
- **avatar** — talking head and lip sync.
- **character_animation** — local character specs, SVG rigs, pose libraries, action timelines, previews, QA.
- **3d_world_generation** — local semantic terrain, procedural biome scattering, explicit landmarks, diagnostic passes, deterministic HyperFrames/Three.js camera fly-throughs. Route through `threejs_world`; read `skills/creative/3d-world-generation.md` plus `.agents/skills/threejs-world-generation/SKILL.md`.
- **3d_asset_acquisition** — rights-safe GLTF/GLB catalogs for production-tier Three.js worlds. Route through `threejs_asset_catalog`; never substitute blockout primitives for a requested detailed or reference-grade environment.
- **3d_asset_generation** — unique textured/PBR meshes from text or concept images. Text-described hero assets through `atlas_3d`; image-conditioned assets and regional object extraction through `fal_3d`; text, single-image, and two-to-four-view assets through `meshy_3d` when `MESHY_API_KEY` is the configured key. Read `.agents/skills/3d-asset-generation/SKILL.md`. Announce provider/model/unit cost before every first paid call and sample before batching.
- **3d_world_rendering** — production assembly, terrain, lighting, materials, camera, and image-sequence rendering in Blender. Route through `blender_world`; Three.js is for interactive/blockout review, not a substitute when reference-grade scene density is requested.
- **enhancement** — upscale, background removal, face enhance, color grading.

## Selectors

Selectors auto-discover providers from the registry; adding a provider tool makes it available through the selector with no selector code changes. Routing: user preference > availability > discovery order. Input schemas are adapted between providers transparently.

| Selector | Routes to |
|---|---|
| `tts_selector` | All `capability="tts"` tools (e.g. ElevenLabs, Google TTS, OpenAI, Piper, Azure, fish.audio) |
| `image_selector` | All `capability="image_generation"` tools (e.g. FLUX, Google Imagen, GPT Image, Recraft) |
| `video_selector` | All `capability="video_generation"` tools |

## Tool class naming and calling

Classes are PascalCase without a "Tool" suffix: `tools.audio.music_gen` → `MusicGen`, `tools.video.video_compose` → `VideoCompose`, `tools.audio.audio_mixer` → `AudioMixer`, `tools.audio.elevenlabs_tts` → `ElevenLabsTTS`, `tools.analysis.transcriber` → `Transcriber`, `tools.subtitle.subtitle_gen` → `SubtitleGen`. When in doubt: `grep "^class " tools/<path>.py`.

Call via `.execute(params_dict)`, returning a `ToolResult` with `.success`, `.data`, `.error` — not `.run()`.

## Quick lookup

| Question | Where to look |
|---|---|
| What tools exist? | `tools/tool_registry.py`, `registry.support_envelope()` |
| What providers for a capability? | `registry.capability_catalog()` |
| What tools for a vendor? | `registry.provider_catalog()` |
| How does a tool work? | Its `usage_location` from the registry |
| How should a stage behave? | `skills/pipelines/<pipeline>/...` |
| Checkpoint/review policy? | `skills/meta/` |
