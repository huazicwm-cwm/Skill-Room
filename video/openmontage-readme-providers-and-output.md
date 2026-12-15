# OpenMontage — Providers, Post Tools, and Output Profiles

Detail for `OpenMontageInc__OpenMontage/README.md`. Open when choosing a provider, checking what a category offers, or picking a render profile. Providers change fast, so `docs/PROVIDERS.md` in the repo (setup, pricing, free tiers) and the tool registry are authoritative over this list; the counts in the headings are the project's stated scale.

## Video generation (20+ providers)

| Provider | Type | Notes |
|---|---|---|
| Kling (fal.ai) | Cloud API | High quality, fast via fal.ai gateway |
| Kling Official | Cloud API | Official direct API, separate `kling_official` provider |
| Atlas Cloud | Cloud API | Gateway for Seedance, MiniMax, Hunyuan, other multimodal models |
| Seedance 2.0 (Volcengine Ark) | Cloud API | Official direct API, separate `seedance_ark` provider |
| Seedance 2.5 / 2.0 | Cloud API | Text, image, and reference-driven workflows through supported gateways |
| Gemini Omni Flash | Cloud API | Conversational multimodal video generation and editing |
| Runway Gen-4 | Cloud API | Gen-3 Alpha Turbo / Gen-4 Turbo / Gen-4 Aleph |
| Google Veo 3.1 | Cloud API | Premium cinematic video via Google GenAI or fal.ai |
| Grok Imagine Video | Cloud API | Reference-image video, xAI-native short-form |
| Higgsfield | Cloud API | Multi-model orchestrator, Soul ID for character consistency |
| MiniMax / H3 | Cloud API | Cost-effective; text, image, reference-driven H3 workflows |
| HeyGen | Cloud API | Multi-model gateway |
| WAN 2.1 / 2.2 | Local GPU | Free local variants plus accelerated ComfyUI workflows |
| Hunyuan | Local GPU | Free, high quality |
| CogVideo | Local GPU | Free, 2B and 5B variants |
| LTX-Video | Local GPU / Modal | Free locally, or self-hosted cloud |
| Pexels, Pixabay, Wikimedia Commons | Stock | Free stock/archival footage |

## Image generation (15+ providers)

FLUX (cloud, state-of-the-art quality); Google Imagen 4 (multiple aspect ratios); Grok Imagine Image (edits, style transfer, multi-image compositing); GPT Image 2 (OpenAI); Seedream 5.0 (text-to-image and editing via gateways); Nano Banana 2 (multimodal generation/editing); Atlas Cloud (multiple model families); Recraft (design-focused); Kling Official (image and reference workflows); Local Diffusion (Stable Diffusion, free, local GPU); Pexels/Pixabay/Unsplash stock; ManimCE (local mathematical animations).

## Text-to-speech (10+ providers)

ElevenLabs (premium); Google TTS (700+ voices, 50+ languages, best for localization); Kling Official TTS (when a `voice_id` is known); OpenAI TTS (fast, affordable); Piper (free, offline, local); Azure Speech (fast multilingual); DashScope / Doubao / Fish Audio (additional multilingual and expressive options).

## Music and sound

Suno AI (full songs with vocals and lyrics, any genre, up to 8 minutes); ElevenLabs Music; ElevenLabs SFX.

## Post-production (always available, always free)

FFmpeg (composition, encoding, subtitle burn-in, audio muxing); Video Stitch (multi-clip assembly, crossfades, picture-in-picture, spatial layouts); Video Trimmer (precision cutting); Audio Mixer (multi-track, ducking, fades); Audio Enhance (noise reduction, normalization); Color Grade (LUT-based); Subtitle Gen (SRT/VTT from timestamps).

Enhancement: Upscale (Real-ESRGAN), Background Remove (rembg/U2Net), Face Enhance, Face Restore (CodeFormer/GFPGAN).

Analysis: Transcriber (WhisperX, word-level timestamps), Scene Detect, Frame Sampler, Video Understand (CLIP/BLIP-2).

Avatar and lip sync: Talking Head (SadTalker/MuseTalk), Lip Sync (Wav2Lip), Kling Avatar (cloud presenter), Kling Lip Sync (explicit face selection).

## Composition engines

- **Remotion** (local, Node.js): React-based programmatic video — spring-animated image scenes, stat reveals, section titles, hero cards, TikTok-style word-by-word captions, transitions (fade/slide/wipe/flip), Google Fonts, audio fade curves, TalkingHead composition. With no video generation providers configured, the agent generates stills and Remotion animates them.
- **HyperFrames** (local, Node.js ≥ 22): HTML/CSS/GSAP programmatic video — kinetic typography, product promos, launch reels, custom motion graphics, registry blocks (data charts, grain overlays, shader transitions), website-to-video, rigged SVG character animation. Consumed via `npx hyperframes`; no monorepo checkout needed.
- **FFmpeg** (local): core assembly, encoding, subtitle burn, audio muxing, color grading.

The locked `render_runtime` is carried through `edit_decisions` (`skills/core/hyperframes.md` in the repo; see also `openmontage-composition-runtimes.md` beside this file).

## Platform output profiles

| Profile | Resolution | Aspect |
|---|---|---|
| YouTube Landscape | 1920x1080 | 16:9 |
| YouTube 4K | 3840x2160 | 16:9 |
| YouTube Shorts | 1080x1920 | 9:16 |
| Instagram Reels | 1080x1920 | 9:16 |
| Instagram Feed | 1080x1080 | 1:1 |
| TikTok | 1080x1920 | 9:16 |
| LinkedIn | 1920x1080 | 16:9 |
| Cinematic | 2560x1080 | 21:9 |
