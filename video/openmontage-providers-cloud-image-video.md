# OpenMontage Providers — Refresh, Coverage, and Cloud Image/Video/3D Detail

Detail for `OpenMontageInc__OpenMontage/docs/PROVIDERS.md`. Open for exact setup, API contracts, model IDs, limits, and pricing for the October 2026 refresh, Kling O3 on fal, current video-model coverage, xAI, Jimeng, Volcengine Ark Seedance, DashScope, Hunyuan image, fal.ai, MiniMax, Pika, Meshy, Atlas Cloud, and Kling Official. Prices and entitlements change; reconfirm before a paid batch.

## October 2026 provider refresh

See [implementation status and verified model map](OpenMontageInc__OpenMontage/docs/provider-update-plan-2026-10-03.md)
and [adapter usage](OpenMontageInc__OpenMontage/.agents/skills/provider-model-refresh/SKILL.md).

New routes cover HeyGen Avatar V, Eleven v4/Turbo, Wan 3.0 on fal/Atlas/Replicate,
GPT Image 2.5 Flare/Sunburst, Gemini 3 Pro Image (Nano Banana Pro), Ideogram 4.5
and Precise Edit, H3 Max, Gemini 3.8 TTS, Lyria 3.5, LTX-2.5, Sonic 3.6,
Inworld TTS-2/Flash and local Qwen Image 2.1. Each model uses the exact API host's
contract; an API key does not establish account entitlement.

For image/video selectors use `model`, `hosting_provider`, and optionally
`preferred_tool`. Speech uses `model_id`. Explicit tool, host and model constraints
never silently fall back. Legacy `preferred_provider` remains a ranking preference.
Several tools may share a host; ranking selects the actual tool name.

New asynchronous video/image tools return `resume_job` and optionally save
`job_path`. Resume the same job after a polling timeout instead of submitting
another paid request. Unpriced calls return `cost_usd: null` with `cost_status`,
not zero. Ideogram direct supports an unbilled `dry_run` price quote.

### Kling O3 on fal.ai (separate from official Kling and legacy fal Kling)

`kling_o3_fal_video` uses `FAL_KEY` and exact models `kling-o3-standard`,
`kling-o3-pro`, or `kling-o3-4k`. Each has `text_to_video`, `image_to_video`,
`reference_to_video`, `video_to_video_reference`, and `video_to_video_edit`.
Select video-to-video operation explicitly; all routes use the fal queue and
return an optional resumable `job_path` checkpoint. `kling_o3_fal_image` uses
model `kling-o3-image` with `text_to_image` and `image_to_image`. The original
`kling_video` adapter and its `v3/standard` default are unchanged. These are
fal-hosted endpoints, **not** `kling_official_video` or `kling_official_image`.
For the shared selectors, `video_edit` maps to O3's `video_to_video_edit`,
and `image_selector`'s `generate`/`edit` map to O3 text/image generation.

Example image-reference clip: set `preferred_tool=kling_o3_fal_video`,
`model=kling-o3-standard`, `operation=reference_to_video`, `prompt` (refer to
appearance images as `@Image1`, `@Image2`), `start_image_url` for the first
frame and `image_urls`/`image_paths` (or the selector's
`reference_image_urls`/`reference_image_paths`) for appearance references.
Do **not** use `image_url` as a first-frame alias on this route: it can
appear twice in the reference list. Ordinary `image_to_video` takes
`image_url` (or `image_path`) and optional `end_image_url`, but **not** `aspect_ratio`.
Video-to-video reference/edit take `video_url` and `prompt`; edit does not
accept `duration` or `aspect_ratio`. Native controls such as `elements`,
`multi_prompt`, `shot_type`, `keep_audio`, and `generate_audio` are validated
against the selected endpoint's published schema, not blindly copied between
routes. For image edits, use `image_urls`/`image_paths` with `image_to_image`.

These calls are paid. A configured key is not proof of entitlement or a price
quote: `estimate_cost` requires a current quote and successful results report
`cost_usd=null` when the provider gives no usage cost. The tool never retries
a paid POST automatically. If the POST times out without a request ID, **do
not resubmit** until checking the fal dashboard. No live paid O3 generation
was validated; schemas and queue behavior were tested offline.

Kling 4/Flash (a different version from O3 4K output) stays gated pending
verified public schemas and account access.
LTX-2.5 local execution requires a supplied ComfyUI API workflow and installed
weights; the direct LTX API is implemented separately. GPU and paid API output
quality require live validation in the intended environment.

---

## Current Video Model Coverage

The following integrations are based on documented, currently exposed model
identifiers. Provider pages without a public API contract were not given
speculative model strings.

| Model | Direct provider | fal.ai | Runway | ComfyUI Partner Nodes | Local ComfyUI |
|-------|-----------------|--------|--------|-----------------------|---------------|
| **Gemini Omni Flash** | Google `gemini_omni_video` (`gemini-omni-1.1-flash`) | `gemini_omni_fal` (T2V, I2V, references, editing) | `runway_video` model `gemini_omni_flash` | Legacy `GeminiVideoOmni` mapping is not a stable 1.1 fallback; migrate separately to `GeminiVideoOmniV2` | Not available as local weights |
| **Seedance 2.5** | Volcengine `seedance_ark` model variant `2.5` | `seedance_video` model version `2.5` | `runway_video` model `seedance2_5` | `ByteDance2TextToVideoNode` (hosted, paid credits) | Not available as local weights |
| **MiniMax H3** | `minimax_video` model `MiniMax-H3` | `minimax_fal_video` (`hailuo-03`) | `runway_video` model `hailuo3` | `MinimaxHailuo03TextToVideoNode` (hosted, paid credits) | Supported with official open weights and an exported API workflow |
| **Pika H3 Flex** | Pika API `pika_video` model `pika-h3-flex` | Not offered | Not offered | Not offered | Open-weight LoRA adapters on Hugging Face for a MiniMax H3 ComfyUI graph via `comfyui_video` custom workflows (community path, unverified) |

ComfyUI Partner Nodes run inside the ComfyUI graph but call hosted services;
they require network access, a logged-in Comfy account, and prepaid credits.
Only the MiniMax H3 open-weight workflow in this table is a local model path.

Replicate, HeyGen, and Higgsfield were not updated for these exact model
versions because their public API documentation did not expose a current,
stable contract for them at the time of this update.

---

## Cloud Providers

### xAI — Grok Image + Video

> **Best if you want one provider for image edits and reference-conditioned short video.** Grok covers both image generation/editing and video generation under one key.

**Tools unlocked:** `grok_image`, `grok_video`
**Env var:** `XAI_API_KEY`

#### Setup

1. Create an xAI developer account
2. Generate an API key in the xAI developer console
3. Add to `.env`: `XAI_API_KEY=xai-...`

#### What it's best for

- Image editing and style transfer
- Multi-image composites into one generated frame
- Short reference-image videos where a person, garment, or product must carry into motion

#### Pricing

Current xAI docs pricing for the Grok media models:

| Model | Price |
|------|-------|
| `grok-imagine-image` | $0.02 per generated image |
| `grok-imagine-image` input images (edits/composites) | $0.002 per input image |
| `grok-imagine-video` at 480p | $0.05/sec |
| `grok-imagine-video` at 720p | $0.07/sec |
| `grok-imagine-video` input images | $0.002 per input image |

OpenMontage now uses those published rates in the Grok tool estimators.

---

### Volcengine Jimeng — 即梦 AI Video Generation

> **Direct ByteDance API via V4 signing.** Calls the Volcengine visual API (visual.volcengineapi.com) with HMAC-SHA256 request signing using IAM AK/SK credentials. Supports text-to-video and image-to-video via Jimeng 3.0 Pro.

**Tools unlocked:** `jimeng_video`
**Env vars:** `VOLC_ACCESSKEY` (Access Key ID) + `VOLC_SECRETKEY` (Secret Access Key)

#### Setup

1. Go to [console.volcengine.com/iam/keymanage](https://console.volcengine.com/iam/keymanage)
2. Create a Volcengine account if you don't have one
3. Create an Access Key pair (AK + SK)
4. Ensure your account has access to Jimeng AI (即梦) video generation service
5. Add to `.env`: `VOLC_ACCESSKEY=...` and `VOLC_SECRETKEY=...`

#### What it's best for

- Direct ByteDance/Volcengine API quota usage
- Jimeng 3.0 Pro text-to-video and image-to-video
- Chinese-language prompt understanding
- Configurable frame count (121=5s, 241=10s) and aspect ratio

#### API notes

Authentication uses Volcengine IAM V4 signing (HMAC-SHA256), not a Bearer token. The signing process builds a canonical request, derives a signing key from SK → date → region → service, and signs the request.

API flow: `POST ?Action=CVSync2AsyncSubmitTask` → poll `POST ?Action=CVSync2AsyncGetResult` → download `video_url`.

The implementation uses the compatible generic `CVSync2Async*` route (API version `2022-08-31`) rather than the model-specific `2024-06-06` actions presented in the public API explorer. This is intentional — the generic route supports the same Jimeng 3.0 Pro model via `req_key` while remaining stable across model updates.

The `req_key` for video is `jimeng_ti2v_v30_pro`. Success code is `10000`. Task statuses: `in_queue`, `generating`, `done`, `not_found`, `expired`.

**Authoritative API reference:** [Jimeng TI2V V30 Pro SubmitTask](https://api.volcengine.com/api-docs/view?action=JimengTI2VV30PROSubmitTask&serviceCode=cv&version=2024-06-06)

**Schema constraints** (enforced by `input_schema` to prevent paid-call failures):
- `prompt`: max 800 characters
- `frames`: must be exactly `121` (5s) or `241` (10s) at 24fps
- `seed`: `-1` for random, or any non-negative integer

#### Pricing

| Model | Price |
|------|-------|
| Jimeng 3.0 Pro (video) | ~$0.05/sec (check Volcengine console for actual rate) |

---

### Volcengine Ark — Direct Seedance 2.0 and 2.5 Video Generation

> **Official direct Seedance API.** Calls Volcengine Ark without routing through fal.ai or Replicate, while keeping those existing provider paths available as independent fallbacks.

**Tool unlocked:** `seedance_ark`

**Env var:** `ARK_API_KEY`

#### Setup

1. Open the [Volcengine Ark API key console](https://console.volcengine.com/ark/region:cn-beijing/apiKey)
2. Enable the Seedance model family and confirm that the account has balance or a valid resource package
3. Create a long-lived API key
4. Add the key body to `.env`: `ARK_API_KEY=...`

Do not include the `Bearer ` prefix in the environment value. The tool adds the authorization scheme when it sends a request.

Optional overrides:

```bash
ARK_SEEDANCE_MODEL=doubao-seedance-2-0-260128
ARK_BASE_URL=https://ark.cn-beijing.volces.com/api/v3
ARK_CNY_PER_USD=7.2
```

#### Models and capabilities

| Variant | Default model ID | Output |
|---------|------------------|--------|
| 2.5 | `doubao-seedance-2-5-260628` | 480p or 720p; 4–30 seconds |
| Standard | `doubao-seedance-2-0-260128` | 480p, 720p, 1080p, or 4K |
| Fast | `doubao-seedance-2-0-fast-260128` | 480p or 720p |
| Mini | `doubao-seedance-2-0-mini-260615` | 480p or 720p |

The adapter supports:

- text-to-video, first-frame image-to-video, and multimodal reference-to-video
- local image and audio inputs encoded as validated Data URIs
- remote reference image, video, and audio URLs
- task create, query, cancel, and bounded polling
- synchronized audio, optional last-frame return, web search for text-only requests, and output download
- pre-submit dry-run and token-based cost estimates

Seedance 2.5 accepts up to 30 image, 10 video, and 10 audio references.
Select it with `model: "2.5"` (or its exact model ID). Because the public
documentation does not establish a stable default token price for this model,
OpenMontage requires `custom_price_cny_per_million_tokens` before presenting a
cost estimate; unknown pricing is never reported as free.

Local reference videos are intentionally rejected because the public API does not document video Data URI support. Use a provider-accessible HTTPS URL or an Ark asset reference instead.

#### API and billing notes

The asynchronous API flow is:

`POST /contents/generations/tasks` → `GET /contents/generations/tasks/{id}` → download the successful result URL.

Queued tasks can be cancelled with `DELETE /contents/generations/tasks/{id}`. Task records are retained for a limited period, and successful result URLs are short-lived, so the tool downloads outputs promptly.

Ark bills Seedance by completion tokens. Rates vary by model, resolution, and whether the request includes reference video. OpenMontage estimates cost before submission and reconciles against provider-returned usage when available. Check the Ark console for current rates before a paid run; custom endpoint IDs and Seedance 2.5 require an explicit custom price so unknown pricing is never treated as free.

Official references: [Seedance model list](https://www.volcengine.com/docs/82379/1366799), [create task](https://www.volcengine.com/docs/82379/1520757?lang=zh), [query task](https://www.volcengine.com/docs/82379/1521309?lang=zh).

---

### Alibaba DashScope — Qwen Image + TTS + ASR

> **Best for Chinese-language production.** One key unlocks Qwen-Image generation, Qwen-TTS Mandarin narration, and Qwen-ASR with word-level timestamps — the only DashScope path that provides word-level granularity for subtitle alignment.

**Tools unlocked:** `dashscope_image`, `dashscope_tts`, `dashscope_asr`
**Env var:** `DASHSCOPE_API_KEY`

#### Setup

1. Go to [dashscope.aliyun.com](https://dashscope.aliyun.com/)
2. Create an Alibaba Cloud account if you don't have one
3. Generate an API key in the DashScope console
4. Add to `.env`: `DASHSCOPE_API_KEY=sk-...`

#### What it's best for

- Chinese-language image generation with strong prompt understanding (Qwen-Image)
- Natural Mandarin narration (Qwen-TTS, Cherry voice)
- Word-level timestamp transcription for subtitle alignment (Qwen-ASR filetrans)
- Replacing the broken `whisperx` slot for ASR

#### API notes

DashScope's `/compatible-mode/v1/` only supports `/chat/completions` and `/embeddings`. Image gen, TTS, and ASR all use DashScope-native endpoints with nested `{model, input, parameters}` request shape — not OpenAI-compatible paths.

The ASR tool (`qwen3-asr-flash-filetrans`) uses an async submit-poll pattern. Audio must be at a publicly accessible URL (local files are not supported). Word timestamps are in milliseconds, normalized to seconds by the tool.

#### Pricing

| Model | Price |
|------|-------|
| `qwen-image-2.0-pro` | ~$0.02 per image (check console for current rates) |
| `qwen3-tts-flash` | ~$0.000015 per character |
| `qwen3-asr-flash-filetrans` | Per-minute billing (check console) |

---

### Tencent Hunyuan Cloud — Image Generation

> **Chinese-friendly first-party image generation.** `hunyuan_image` accesses
> Hunyuan Image 3.0 through Tencent TokenHub with Bearer-token authentication.
> It supports seeded text-to-image, up to three reference images, custom
> resolutions, prompt rewriting, and watermark controls.

**Tool unlocked:** `hunyuan_image`

**Env var:** `TENCENT_TOKENHUB_API_KEY`

Generate an API key in the Tencent Cloud TokenHub console and add it to
`.env`. The tool reports approximately $0.08 per generated image based on
TokenHub's credit price. It is available through `image_selector`; shared
reference-image inputs are normalized to the provider's `images` array.

---

### fal.ai — Multi-Model Gateway

> **Broad single-key coverage.** One API key unlocks image and video providers across multiple models.

**Tools unlocked:** `flux_image`, `recraft_image`, `seedream_image`,
`kling_video`, `kling_o3_fal_video`, `kling_o3_fal_image`, `veo_video`,
`seedance_video`, `gemini_omni_fal`,
`minimax_fal_video`, `fal_elevenlabs_tts`, `fal_elevenlabs_music`
**Env var:** `FAL_KEY`

#### Setup

1. Go to [fal.ai](https://fal.ai/) and click **Sign up** (GitHub or Google)
2. Navigate to [fal.ai/dashboard/keys](https://fal.ai/dashboard/keys)
3. Click **Create Key**, copy it
4. Add to `.env`: `FAL_KEY=your-key-here`

#### Pricing

No subscription — pure pay-as-you-go, no minimum spend.

**Image generation:**

| Model | Price | Per $1 |
|-------|-------|--------|
| FLUX Pro v1.1 | $0.05/image | 20 images |
| FLUX Dev | $0.03/image | 33 images |
| Recraft v3 | ~$0.04/image | 25 images |
| Seedream 5 Pro (up to 1536x1536) | $0.0675/image | ~14 images |
| Seedream 5 Pro (up to 2048x2048) | $0.135/image | ~7 images |

**Video generation:**

| Model | Price | Per $1 |
|-------|-------|--------|
| Kling 2.5 Turbo Pro | $0.07/sec | 14 seconds |
| Seedance 2.5 | endpoint-dependent | 4–30 seconds |
| Gemini Omni Flash | endpoint-dependent | 3–10 seconds |
| MiniMax H3 (`hailuo-03`) | endpoint-dependent | 4–15 seconds |
| Veo 3 | $0.40/sec | 2.5 seconds |
| WAN 2.5 | $0.05/sec | 20 seconds |

**Free tier:** None — but $0 to start, you only pay for what you use.

The same key can also access ElevenLabs speech and music through fal.ai. Use
`fal_elevenlabs_tts` when direct ElevenLabs credentials are unavailable, or
select it through `tts_selector` with `preferred_provider: "fal.ai"`.

---

### MiniMax — Official Direct Image and Video API

> **First-party image and video generation.** The direct MiniMax API supports
> seeded image generation plus MiniMax H3 video generation with text, first/last
> frames, image/video/audio references, and global or mainland-China routing.

**Tools unlocked:** `minimax_image`, `minimax_video`

**Env var:** `MINIMAX_API_KEY`

**Optional region:** `MINIMAX_REGION=global` (default) or `cn`

#### Setup

1. Create a MiniMax Open Platform account.
2. Generate an API key in the account's API-key page.
3. Add `MINIMAX_API_KEY=...` to `.env`.
4. For a mainland-China account, also set `MINIMAX_REGION=cn`.

`MINIMAX_BASE_URL` may be used for a documented private/enterprise endpoint
override. The default global and mainland-China hosts are selected from
`MINIMAX_REGION`.

#### MiniMax H3 video

Use `minimax_video` with `model: "MiniMax-H3"`. The tool uses the v2 task
contract (`POST /v2/video_generation`, then
`GET /v2/query/video_generation/{task_id}`) and supports 4–15 second 2K clips.
Older Hailuo models continue to use the v1 API. MiniMax H3 reference generation
can combine images, video, and audio; reference audio requires a visual
reference.

#### Pricing

| Models | Global pay-as-you-go price |
|--------|----------------------------|
| `image-01`, `image-01-live` | $0.0035 per generated image |

MiniMax also offers subscription token plans with included daily image quota.
OpenMontage conservatively reports the standard pay-as-you-go amount in cost
estimates and generation results.

The tools are automatically discoverable through the image and video selectors;
choose them with `preferred_provider: "minimax"`.

---

### Pika — Pika H3 Flex Video Generation

> **Pika's post-trained H3 model for professional iteration.** `pika_video`
> generates 3–15 second clips with native synchronized stereo audio (dialogue,
> ambience, music) from text, a first and/or last frame, or up to 12 ordered
> image, video and audio references. 480p and 768p are native; 1080p, 2k and 4k
> are produced by a single service-side upscale. Open weights are also
> published on Hugging Face; this tool uses the hosted Pika API.

**Tools unlocked:** `pika_video`
**Env var:** `PIKA_API_KEY`
**Support:** [support@pika.art](mailto:support@pika.art) for API, billing and key issues

#### Setup

1. Sign in at [dev.pika.art](https://dev.pika.art) and create an organization.
2. Open **API Keys** and create a key.
3. Add funds under **Billing**. Generation is prepaid; jobs fail with
   `insufficient_balance` until the organization has a balance.
4. Add to `.env`:
   ```bash
   PIKA_API_KEY=your-pika-api-key
   ```

Optional: `PIKA_API_BASE_URL` overrides `https://api.dev.pika.art`.

#### What It's Best For

- **Native audio in one pass** — dialogue, ambience and music are generated with the picture, lip-synced when the speaker is on screen
- **Reference-guided animation** — up to 9 images, 3 videos and 3 audio clips steer subject, motion and soundtrack
- **First/last-frame control** — pin approved stills as the opening and closing frames
- **Multi-shot storytelling and motion graphics** — "Cut to:" shot lists and on-screen text in a single prompt
- **One API from draft to delivery** — iterate at 480p, then rerun the approved take at 1080p, 2k or 4k

#### API Notes

The Pika API is asynchronous with a submit-then-poll pattern. Auth is an
`X-API-Key` header.

```text
# Submit
POST https://api.dev.pika.art/v1/media/pika/pika-h3-flex/{text-to-video|image-to-video|reference-to-video}

# Poll until status is completed or failed
GET  https://api.dev.pika.art/v1/media/jobs/{request_id}
```

- `duration` is 3–15 whole seconds; output rounds up to the model's frame grid and runs slightly long.
- `rewrite` (default on) lets Pika improve the prompt. Turn it off for exact prompt control.
- Audio is always generated; `generate_audio: false` is rejected rather than ignored.
- Local frames and reference files are uploaded through Pika's presigned upload flow, not a third-party host.
- Request schemas and prices are pinned in `OpenMontageInc__OpenMontage/tools/provider_contracts/pika_h3_flex.json` from the public catalog and validated before any paid submission.
- `dry_run: true` returns the exact quoted price from Pika's free quote endpoint without generating.
- On a polling timeout the result carries `resume_job`; pass it back to keep waiting on the same job instead of paying twice. The tool never retries a paid submission automatically.

#### Fallback Tools

If `pika_video` returns an error, the agent may retry with: `minimax_video`, `seedance_video`, `veo_video`, `kling_video`

#### Pricing

Billed per output second, charged only for successful generations, to the
user's own Pika organization. OpenMontage reports the settled charge from the
job record as the actual cost.

| Operation | 480p | 768p | 1080p | 2k | 4k |
|-----------|------|------|-------|----|----|
| Text-to-video, image-to-video | $0.01/s | $0.02/s | $0.035/s | $0.04/s | $0.08/s |
| Reference-to-video (output) | $0.03/s | $0.06/s | $0.075/s | $0.08/s | $0.10/s |
| Reference video input (per input second) | $0.03/s | $0.06/s | $0.075/s | $0.08/s | $0.10/s |

A 768p 10 second clip is about $0.20; a 4k 15 second clip about $1.20.
OpenMontage's default budget policy asks for approval above $0.50 per action,
so 4k runs of 7 seconds or more will prompt the user.

> **Free tier:** None guaranteed; generation is prepaid. Pika may run promotional allowances for some operations, in which case the job settles at $0 and the result carries `data.free_generation` with the promo details. Check the balance at [dev.pika.art](https://dev.pika.art) before a production run.

---

### Meshy — 3D Asset Generation

**Tool:** `meshy_3d`
**Env var:** `MESHY_API_KEY`
**Skill:** `OpenMontageInc__OpenMontage/.agents/skills/3d-asset-generation/SKILL.md`
**Sign up:** [meshy.ai/settings/api](https://www.meshy.ai/settings/api)

Meshy generates one textured GLB per request for the `3d_asset_generation`
capability. The tool calls the Meshy API directly; no gateway key is involved.

| Operation | Input | Meshy endpoint (API v2) |
|-----------|-------|-------------------------|
| `text_to_3d` | `prompt` (up to 800 characters) | `POST /openapi/v2/text-to-3d` |
| `image_to_3d` | One `image_url` or local `image_path` | `POST /openapi/v2/image-to-3d` |
| `multi_image_to_3d` | Two to four `image_urls` or local `image_paths` of the same object | `POST /openapi/v2/multi-image-to-3d` |

Each operation is one Meshy task that makes the mesh and, unless `texture` is
false, its texture. The tool reads the task on `GET /openapi/v2/tasks/{id}` and
waits as long as Meshy's `Retry-After` header asks. `texture_model` picks the
texture model: `meshy-7` (default; PBR maps and `texture_prompt`), `meshy-n1`
(base color only, from the input images), or `meshy-6-lite` (2K draft).

Meshy bills prepaid credits per task (checked against
[docs.meshy.ai/api/v2/models](https://docs.meshy.ai/api/v2/models) on
2026-12-04):

| `ai_model` | Mesh only | Mesh with 2K textures |
|------------|-----------|-----------------------|
| `latest` / `meshy-7.1` | 20 credits | 30 credits |
| `meshy-6` | 20 credits | 30 credits |
| `meshy-6-lite` | 5 credits | 15 credits |

`estimate_cost()` converts credits at $0.02 each, the Pro monthly rate ($20 for
1,000 credits). Larger plans pay less per credit, so treat the dollar figure as
an upper estimate; the credit count is in `data.credits`.

Things to know before a paid run:

- Local images are sent to Meshy as base64 data, at most 20 MB each, in
  `.jpg`, `.jpeg`, `.png`, or `.webp`.
- The tool never resubmits on its own. A failed or timed-out run reports the
  Meshy task id it created and the credits it used, so the result can be
  recovered from the Meshy dashboard instead of being paid for twice. While
  polling, only rate limits, server errors, and network failures are retried;
  any other error stops the run at once.
- Meshy keeps the generated files for 3 days; the tool downloads the GLB as soon
  as the task succeeds.
- Generation is not seeded; rerunning the same input produces a different mesh.
- Rigging, animation, retexturing, and remeshing of existing models are not
  exposed by this tool.

> **Free tier:** None for the API. Creating tasks needs a paid Meshy plan with API credits.

---

### Atlas Cloud — Image and Video Gateway

**Tools:** `atlas_image`, `atlas_video`
**Env var:** `ATLASCLOUD_API_KEY` (aliases: `ATLAS_CLOUD_API_KEY`, `ATLAS_API_KEY`)
**Skill:** `OpenMontageInc__OpenMontage/.agents/skills/atlas-cloud/SKILL.md`

Atlas Cloud provides one endpoint and key for the following explicitly cataloged
routes. OpenMontage validates each model's real schema instead of treating task
suffixes or parameter names as interchangeable.

| Family | Supported routes | Current Atlas rate |
|---|---|---:|
| Seedance 2.5 | text/image/reference to video | $0.134/sec |
| Seedance 2.0 | text/image/reference to video | $0.112/sec |
| Gemini Omni Flash | text/image/reference to video; video edit; developer text/image/reference | $0.112–0.140/sec |
| MiniMax H3 | text/image/reference to video | $0.100/sec |
| Seedream 5.0 Pro | text to image; edit; layer decomposition | $0.022–0.045/image |
| GPT Image 2 | text to image; edit | $0.009–0.010/image |
| Nano Banana 2 | text to image; edit | $0.080/image |

Inspect `get_info()["model_catalog"]` for exact IDs, operations, media shapes,
durations, and resolutions. Prices are estimates sourced from each model's
machine-readable Atlas page and should be reconfirmed before a paid batch.

---

### Kling Official — Direct API

> **Official Kling path.** This is separate from `kling_video` via fal.ai: it uses Kling's official `Authorization: Bearer <KLING_API_KEY>` API, provider name `kling_official`, and direct Classic/Turbo/Omni task protocols.

**Tools unlocked:** `kling_official_video`, `kling_official_image`, `kling_tts`, `kling_avatar`, `kling_lip_sync`
**Env vars:** `KLING_API_KEY`, optional `KLING_API_BASE_URL`

#### Setup

1. Create or open a Kling AI Open Platform account.
2. Generate an official API key in the Kling API console.
3. Add to `.env`:
   ```bash
   KLING_API_KEY=your-key-here
   # Optional, defaults to Singapore:
   KLING_API_BASE_URL=https://api-singapore.klingai.com
   ```

#### What It Is Best For

- Direct official Kling API provenance rather than fal.ai gateway routing
- Text-to-video, image-to-video, and deep Video Omni reference workflows via `kling_official_video`
- Text-to-image, image edit/reference, and Image Omni multi-reference or series workflows via `kling_official_image`
- Text-to-speech via `kling_tts` when you already know the official Kling `voice_id`
- Cloud avatar presenter clips via `kling_avatar`, without replacing local `talking_head`
- Cloud lip-sync via `kling_lip_sync`, with explicit face selection for multi-person videos
- Accounts that need to use official Kling model permissions, resource packs, or regional endpoints

#### Notes

- `provider="kling_official"` is intentionally different from fal.ai's `provider="kling"`.
- Official Kling is a paid remote API. OpenMontage uses conservative cost estimates and includes high-cost factors such as Omni references, series output, 4k mode, and native sound.
- Local image paths are sent as raw base64 for supported Classic/image-generation fields. Turbo image-to-video requires a URL and will not silently upload through fal.ai.
- Video Omni and Image Omni can pass official `element_id` references through `element_list`; Elements remain an internal Kling Official helper, not a standalone OpenMontage capability.
- Account Usage is available as a low-frequency diagnostic helper under `OpenMontageInc__OpenMontage/tools/_kling/account.py`; it is not a selector or pipeline tool.
- `callback_url` is passed through and recorded when supplied, but OpenMontage still polls tasks by default.
- `kling_tts` requires an explicit `voice_id`; OpenMontage does not guess a default official voice.
- `kling_avatar` and `kling_lip_sync` register under the existing `avatar` capability and coexist with local SadTalker/Wav2Lip tools. Current avatar pipelines must opt into them explicitly; registry discovery alone does not replace local tools.
- Official Kling audio effects and video effects are documented but intentionally not registered as OpenMontage tools yet, because current pipelines do not have a stable sound-effects or video-effects capability slot for them.

---
