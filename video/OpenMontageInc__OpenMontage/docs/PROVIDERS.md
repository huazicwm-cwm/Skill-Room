# OpenMontage Provider Guide

Setup, pricing, free tiers, and what each provider unlocks. Start free, add paid
providers as needed. Exact setup steps, API contracts, model IDs, limits, and
price tables live in the detail files at the end; this page is the map and the
rules that apply across providers. Prices and entitlements change — reconfirm
before a paid batch, and never treat a configured key as proof of entitlement
or as a price quote.

## Rules that apply everywhere

- **Selectors.** Image/video selection uses `model`, `hosting_provider`, and
  optionally `preferred_tool`. Speech uses `model_id`. Explicit tool, host, and
  model constraints never silently fall back; legacy `preferred_provider` is
  only a ranking preference. Several tools may share a host — ranking selects
  the actual tool name. Each model uses the exact API host's contract.
- **Async jobs.** New asynchronous video/image tools return `resume_job` and
  optionally save `job_path`. After a polling timeout, resume the same job
  instead of submitting another paid request. Paid submissions are not retried
  automatically; if a paid POST times out without a request ID, check the
  provider dashboard before resubmitting.
- **Cost reporting.** Unpriced calls return `cost_usd: null` with
  `cost_status`, not zero; unknown pricing is never reported as free.
  Ideogram direct supports an unbilled `dry_run` price quote, as does Pika.
- **October 2026 refresh.** New routes cover HeyGen Avatar V, Eleven v4/Turbo,
  Wan 3.0 on fal/Atlas/Replicate, GPT Image 2.5 Flare/Sunburst, Gemini 3 Pro
  Image (Nano Banana Pro), Ideogram 4.5 and Precise Edit, H3 Max, Gemini 3.8
  TTS, Lyria 3.5, LTX-2.5, Sonic 3.6, Inworld TTS-2/Flash, and local Qwen
  Image 2.1. See [implementation status and verified model
  map](provider-update-plan-2026-10-03.md) and [adapter
  usage](../.agents/skills/provider-model-refresh/SKILL.md). The October 23
  additions (HeyGen Voice1/Turbo/Free and catalog TTS, xAI narration TTS,
  Voxtral3, MAI Voice2.1/Flash and Image2.6/Flash, Nano Banana2.1, FLUX3,
  Vidu Q4, Grok Imagine1.5/Lite, Fibo2, realtime voice transports, and more)
  are in [the October 23 integration
  guide](../.agents/skills/provider-refresh-oct23/SKILL.md); there is no
  Kling 4 or realtime-translation integration.
- **Migrations and expiries.** Gemini Omni is `gemini-omni-1.1-flash`; retired
  Gemini Veo/Imagen calls fail with migration guidance (Vertex and aggregator
  routes are separate). Eleven v4 uses the dialogue contract, Turbo its
  WebSocket transport. Kling 4/Flash stays gated pending verified public
  schemas and account access. The fish.audio `s2.1-pro-free` promotion ended
  2026-08-31 — estimates fall back to the paid `s2.1-pro` rate. DALL-E 2/3 shut
  down 2026-05-12 and the `gpt-image-1` family retired 2026-12-01;
  `gpt-image-2` is the replacement. Runway removed Gen-3 Alpha Turbo and
  Gen-4 Aleph on 2026-07-30.
- **Local vs hosted.** ComfyUI Partner Nodes run in the ComfyUI graph but call
  hosted services: they need network, a logged-in Comfy account, and prepaid
  credits. LTX-2.5 local execution requires a supplied ComfyUI API workflow
  and installed weights; the direct LTX API is separate. GPU and paid API
  output quality require live validation in the intended environment.

## Quick start: what to set up, in order

| Step | Cost | Set up | Unlocks |
|------|------|--------|---------|
| 1 | $0 | Pexels + Pixabay | Stock photos and videos |
| 2 | $0 | Google API key | TTS, 700+ voices; 1M chars/month free each for Standard, WaveNet, and Neural2; $300 new-account credit (90 days) |
| 3 | $0 | ElevenLabs | Premium TTS + music + SFX, 10K chars/month free |
| 4 | $0 | Piper (local) | Fully offline TTS |
| 5 | ~$0.03/image | fal.ai | FLUX/Recraft/Seedream images; Kling/Veo/Seedance/MiniMax/Gemini Omni video |
| 6 | ~$0.05/image | OpenAI | GPT Image 2 + OpenAI TTS |
| 7 | ~$0.04/image | Google image (shares the Google key) | Gemini image routes; retired Imagen calls fail with migration guidance |
| 8 | pay-as-you-go | Kling Official | Direct Kling video, image, TTS, avatar, lip-sync (separate from fal Kling) |
| 9 | pay-as-you-go | Volcengine Ark | Direct Seedance 2.0 Standard/Fast/Mini and 2.5 |
| 10 | $12/month | Runway | Gen-4 video plus Seedance 2.5, Gemini Omni, MiniMax H3 routes |
| 11 | pay-as-you-go | Hunyuan cloud | Chinese-friendly image + T2V/I2V video |
| 12 | pay-as-you-go | HeyGen | Avatar videos, multi-model video gateway |
| 13 | pay-as-you-go | Suno | Full songs with vocals and lyrics |
| 14 | $0 + GPU | Local video gen | WAN 2.2/2.1, Hunyuan, CogVideo, LTX |
| 15 | $0 + GPU | Local Diffusion | Stable Diffusion images |
| 16 | pay-as-you-go | MiniCut CLI (`minicut login`, no env var) | `minicut_image` (GPT Image 2), `minicut_tts` (ElevenLabs v3), `minicut_music` (Lyria 3.5); each job shows its price and waits for a yes |

Minimum to produce a video: FFmpeg + Node.js, both free and local. Remotion
animates still images into video, so no video-generation API is required;
add Piper for narration and Pexels/Pixabay for stock. You do not need every
provider — selectors route to what is configured, subject to the no-silent-
fallback rule for explicit constraints above.

## Provider index

Env vars go in `.env`. Optional overrides are in the detail files.

| Provider | Env var | Tools | Cost |
|----------|---------|-------|------|
| Pexels | `PEXELS_API_KEY` | `pexels_image`, `pexels_video` | Free, no attribution, commercial use |
| Pixabay | `PIXABAY_API_KEY` | `pixabay_image`, `pixabay_video` | Free, no attribution; standard API caps images at 1280px |
| Google | `GOOGLE_API_KEY` or `GEMINI_API_KEY` (latter wins) | `google_tts`, `google_imagen`, `google_music`, `gemini_omni_video`, `veo_video` (retired Veo/Imagen calls fail with migration guidance) | TTS free tier; image/Lyria/Omni paid only |
| ElevenLabs | `ELEVENLABS_API_KEY` | `elevenlabs_tts`, `music_gen` | Free 10K chars/mo, then plans |
| fish.audio | `FISH_AUDIO_API_KEY` | `fish_audio_tts` | Paid per UTF-8 byte; `model` required, no default |
| Doubao Speech | `DOUBAO_SPEECH_API_KEY`, `DOUBAO_SPEECH_VOICE_TYPE` | `doubao_tts` | Character package/usage; strong Mandarin |
| DashScope | `DASHSCOPE_API_KEY` | `dashscope_image`, `dashscope_tts`, `dashscope_asr` | Pay-as-you-go; Qwen image/TTS/ASR, word timestamps |
| Azure AI Speech | `AZURE_SPEECH_KEY`, `AZURE_SPEECH_REGION` | `azure_stt`, `azure_tts` | Free F0 allowance, then ~$1/audio-hour STT, ~$16/1M chars TTS |
| OpenAI | `OPENAI_API_KEY` | `openai_tts`, `openai_image` | Paid only, prepaid billing |
| xAI | `XAI_API_KEY` | `grok_image`, `grok_video` | Paid only |
| fal.ai | `FAL_KEY` | `flux_image`, `recraft_image`, `seedream_image`, `kling_video`, `kling_o3_fal_video`, `kling_o3_fal_image`, `veo_video`, `seedance_video`, `gemini_omni_fal`, `minimax_fal_video`, `fal_elevenlabs_tts`, `fal_elevenlabs_music` | Pay-as-you-go, no free tier |
| Atlas Cloud | `ATLASCLOUD_API_KEY` (aliases `ATLAS_CLOUD_API_KEY`, `ATLAS_API_KEY`) | `atlas_image`, `atlas_video` | Pay-as-you-go |
| MiniMax direct | `MINIMAX_API_KEY`, optional `MINIMAX_REGION=global\|cn` | `minimax_image`, `minimax_video` | Pay-as-you-go |
| Kling Official | `KLING_API_KEY`, optional `KLING_API_BASE_URL` (default `https://api-singapore.klingai.com`) | `kling_official_video`, `kling_official_image`, `kling_tts`, `kling_avatar`, `kling_lip_sync` | Pay-as-you-go |
| Volcengine Ark | `ARK_API_KEY` (key body only, no `Bearer ` prefix) | `seedance_ark` | Token-billed; Seedance 2.5 needs an explicit custom price |
| Volcengine Jimeng | `VOLC_ACCESSKEY`, `VOLC_SECRETKEY` | `jimeng_video` | ~$0.05/sec; IAM V4 signing |
| Tencent Hunyuan | `TENCENT_TOKENHUB_API_KEY` | `hunyuan_image`, `hunyuan_cloud_video` | Credits; image ~$0.08, video ~$0.25–0.83/gen |
| Pika | `PIKA_API_KEY` | `pika_video` | Prepaid, $0.01–0.10/sec by operation/resolution |
| Meshy | `MESHY_API_KEY` | `meshy_3d` | Prepaid credits, 5–30 per GLB; no free API tier |
| Runway | `RUNWAY_API_KEY` | `runway_video` | 125 one-time free credits; API needs a paid plan |
| Higgsfield | `HIGGSFIELD_API_KEY` + `HIGGSFIELD_API_SECRET` (or `HIGGSFIELD_KEY=key:secret`) | `higgsfield_video` | Subscription $15–84/mo |
| HeyGen | `HEYGEN_API_KEY` | `heygen_video` | Prepaid API balance, separate from web credits |
| Suno | `SUNO_API_KEY` (via sunoapi.org) | `suno_music` | Pay-as-you-go credits |
| MiniCut | none (`minicut login`) | `minicut_image`, `minicut_tts`, `minicut_music` | Per job, price shown before approval |
| Local GPU video | `VIDEO_GEN_LOCAL_ENABLED=true`, `VIDEO_GEN_LOCAL_MODEL` | `wan_video`, `hunyuan_video`, `cogvideo_video`, `ltx_video_local` | Free, CUDA GPU required |
| Local Diffusion | install only | `local_diffusion` | Free, GPU required |
| Piper | install only | `piper_tts` | Free, CPU, offline |
| Remotion / HyperFrames | none (Node.js) | `video_compose`, `hyperframes_compose` | Free, CPU |
| ComfyUI | optional `COMFYUI_SERVER_URL`, `COMFYUI_VIDEO_SERVER_URL` (default `http://localhost:8188`) | `comfyui_video` | Local GPU, or paid Partner Node credits |
| Modal LTX-2 | `MODAL_LTX2_ENDPOINT_URL` | `ltx_video_modal` | Self-hosted cloud GPU, ~$0.99/hr A100 |

Local model choices for `VIDEO_GEN_LOCAL_MODEL`: `wan2.2-ti2v-5b` (default,
12GB+ VRAM), `wan2.1-1.3b` (6GB+), `wan2.1-14b` (24GB+), `hunyuan-1.5` (12GB+),
`ltx2-local` (8GB+), `cogvideo-5b` (10GB+), `cogvideo-2b` (6GB+).

## Current video model coverage

Only documented, currently exposed model identifiers are wired; provider pages
without a public API contract got no speculative model strings. Replicate,
HeyGen, and Higgsfield were not updated for these exact versions for that
reason.

| Model | Direct | fal.ai | Runway | ComfyUI Partner Node (hosted, paid) | Local |
|-------|--------|--------|--------|-------------------------------------|-------|
| Gemini Omni Flash | Google `gemini_omni_video` (`gemini-omni-1.1-flash`) | `gemini_omni_fal` | `runway_video` `gemini_omni_flash` | Legacy `GeminiVideoOmni` is not a stable 1.1 fallback; migrate to `GeminiVideoOmniV2` | No local weights |
| Seedance 2.5 | Volcengine `seedance_ark` variant `2.5` | `seedance_video` version `2.5` | `runway_video` `seedance2_5` | `ByteDance2TextToVideoNode` | No local weights |
| MiniMax H3 | `minimax_video` `MiniMax-H3` | `minimax_fal_video` (`hailuo-03`) | `runway_video` `hailuo3` | `MinimaxHailuo03TextToVideoNode` | Official open weights + exported API workflow |
| Pika H3 Flex | Pika API `pika_video` `pika-h3-flex` | — | — | — | Community LoRA path on Hugging Face for an H3 ComfyUI graph, unverified |

Kling has three distinct routes that must not be conflated: legacy fal
`kling_video` (default `v3/standard`), fal-hosted Kling O3
(`kling_o3_fal_video`/`kling_o3_fal_image`, models `kling-o3-standard`,
`kling-o3-pro`, `kling-o3-4k`, `kling-o3-image`), and the official direct API
(`kling_official_video`/`kling_official_image`, provider `kling_official`
vs fal's `kling`). O3 operation/argument rules — including not using
`image_url` as a first-frame alias on reference-to-video — are in the cloud
image/video detail file. No live paid O3 generation was validated; schemas
and queue behavior were tested offline.

## Choosing by capability

- **Image:** FLUX/Recraft/Seedream (fal), GPT Image 2, Gemini image
  (retired Imagen calls fail with migration guidance), Grok, Kling Official, Qwen-Image, Hunyuan Image, Atlas, MiniMax,
  local Diffusion; Pexels/Pixabay for free stock.
- **Video:** Kling (three routes above), Seedance (Ark/fal/Runway/Atlas/
  ComfyUI), Gemini Omni, MiniMax H3, Pika H3 Flex, Veo via aggregators (direct retired calls fail), Grok, Runway native,
  Higgsfield, HeyGen, Jimeng, Hunyuan cloud; local WAN/Hunyuan/CogVideo/LTX
  and ComfyUI workflows. Without any video provider, generate stills and let
  Remotion animate them — the default explainer/animation path.
- **TTS:** ElevenLabs for quality, Google for localization (50+ languages)
  and the free tier, Doubao/DashScope for Mandarin, fish.audio for emotion
  tags and cloned voices, Azure on existing Azure credentials, OpenAI and
  Kling Official when already configured, Piper offline.
- **STT:** Azure Fast Transcription (word timestamps, diarization, no GPU),
  DashScope Qwen-ASR (word-level, public audio URL required), or local
  faster-whisper `transcriber` offline.
- **Music/SFX:** ElevenLabs, Suno for full songs, Google Lyria for background
  music, MiniCut Lyria 3.5.
- **Avatar/lip-sync:** Kling Official cloud avatar and lip-sync (opt-in;
  registry discovery does not replace local tools), HeyGen avatars, local
  SadTalker/Wav2Lip.
- **3D:** Meshy textured GLB from text, one image, or 2–4 images of one object.
- **Post/analysis/enhancement:** local FFmpeg tools, scene detection, frame
  sampling, CLIP/BLIP-2, background removal, upscaling, face restore — all
  free and local; installs are in the local detail file.

## Detail Files

- `~/workspace/custom-skills/video/openmontage-providers-cloud-image-video.md` — October 2026 refresh and Kling O3 rules, current coverage table in full, and setup/API/pricing for xAI, Jimeng, Volcengine Ark Seedance, DashScope, Hunyuan image, fal.ai, MiniMax, Pika, Meshy, Atlas Cloud, and Kling Official. Open with `muse.read` before configuring or paying for any of these, or when exact model IDs, argument limits, or rates matter.
- `~/workspace/custom-skills/video/openmontage-providers-speech-music-stock.md` — setup/API/pricing for ElevenLabs, fish.audio, Doubao Speech, Hunyuan video, Azure Speech STT/TTS, Google (TTS/Imagen/Omni/Lyria pricing and voice types), OpenAI, Runway, Higgsfield, HeyGen, Suno, Pexels, and Pixabay. Open with `muse.read` before configuring or paying for any of these.
- `~/workspace/custom-skills/video/openmontage-providers-local.md` — Remotion, HyperFrames, Piper, ComfyUI workflows and Partner Node costs, local GPU video (WAN 2.2 operations, chaining, VRAM/offload), local Diffusion, Modal LTX-2, other local tools and installs, and the October 23, 2026 additions/migrations. Open with `muse.read` for local rendering/generation setup or the October 23 routes.
