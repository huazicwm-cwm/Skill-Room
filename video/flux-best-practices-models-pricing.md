# FLUX Models, Pricing, and Pipelines — Detail

Detail for `OpenMontageInc__OpenMontage/.agents/skills/flux-best-practices/AGENTS.md`.
Source: FLUX Best Practices v1.0.0, Black Forest Labs, January 2026. Prices, rate limits, VRAM, and reference limits below are as of that version — verify at https://bfl.ai/pricing and https://docs.bfl.ai before quoting or budgeting.

## Speed and quality ranking (FLUX.2)

| Model | Relative speed | Quality | Best for |
|---|---|---|---|
| FLUX.2 [klein] 4B | Fastest | Moderate, preview | Rapid prototyping, high volume |
| FLUX.2 [klein] 9B | Very fast | Good, slightly less detail | Better-quality previews, high volume |
| FLUX.2 [pro] | Medium | High, good balance | Production workflows and workloads |
| FLUX.2 [flex] | Medium | High for text | Typography tasks |
| FLUX.2 [max] | Slower | Highest, slowest and most expensive | Final hero images, premium content |

## Pricing (January 2026)

1 credit = $0.01 USD. FLUX.2 uses megapixel-based pricing.
Formula, in cents: `(firstMP + (outputMP-1) * mpPrice) + (inputMP * mpPrice)`

| Model | 1st MP | +MP | 1MP text-to-image | 1MP image-to-image | Volume recommendation |
|---|---:|---:|---:|---:|---|
| FLUX.2 [klein] 4B | 1.4c | 0.1c | $0.014 | $0.015 | High volume, previews |
| FLUX.2 [klein] 9B | 1.5c | 0.2c | $0.015 | $0.017 | High volume, better quality |
| FLUX.2 [pro] | 3c | 1.5c | $0.03 | $0.045 | Production workloads |
| FLUX.2 [max] | 7c | 3c | $0.07 | $0.10 | Hero images, premium |
| FLUX.2 [flex] | 6c | 6c | $0.06 | $0.12 | Typography |
| FLUX.2 [dev] | — | — | Free | Free | Local dev, non-commercial |

FLUX.1 per-image prices:

| Model | Price/image | Use case |
|---|---:|---|
| FLUX.1 Kontext [pro] | $0.04 | Context-aware editing |
| FLUX.1 Kontext [max] | $0.08 | Max-quality editing |
| FLUX1.1 [pro] | $0.04 | Standard text-to-image |
| FLUX1.1 [pro] Ultra | $0.06 | Ultra high-resolution |
| FLUX1.1 [pro] Raw | $0.06 | Candid photography feel |
| FLUX.1 Fill [pro] | $0.05 | Inpainting |
| FLUX.1 [pro] | $0.05 | Original pro model |

Use the https://bfl.ai/pricing calculator for exact costs at other resolutions.

Rate limits as documented: FLUX.2 models 24 concurrent; FLUX.1 Kontext Max 6 concurrent. For rate-limit-sensitive work prefer FLUX.2 and avoid Kontext Max.

## FLUX.2 variants in full

| Model | Parameters | Best for | Speed | Reference images |
|---|---|---|---|---|
| [klein] | 4B / 9B | Fast iterations, previews, quick edits | Fastest | Up to 4 |
| [max] | — | Highest-quality generation and editing | Slowest | Up to 8–10 |
| [pro] | — | Production, balanced | Medium | Up to 8 |
| [flex] | — | Typography, text rendering | Medium | Up to 8 |
| [dev] | — | Local development | Varies | Varies |

### [klein] — rapid prototyping, previews, high volume

4B or 9B; sub-second generation; optimized for speed over maximum detail; **no prompt upsampling**, so be descriptive yourself; up to 4 references. Prompt in narrative prose, like a novelist describing a scene: front-load the subject (word order is critical), emphasize lighting and atmosphere, keep it moderately detailed at 40–70 words.

> A cozy coffee shop interior bathed in warm afternoon light, steam rising lazily from ceramic cups, worn leather armchairs arranged around small wooden tables, bookshelves lining exposed brick walls, the soft atmosphere of a quiet afternoon with dust motes floating in sunbeams through tall windows

### [max] — final production, maximum detail

Highest detail and coherence, best editing consistency, vast world knowledge, grounding search (real-time web data), strongest prompt following; up to 8 references via API, 10 in the playground. Prompt with technical specification plus descriptive prose: camera and lens for photorealism, film stock or sensor characteristics, aperture and focal length. Leverage grounding for current events, e.g. "news photo of [recent event]" — also the pick for current-events, news, weather, and location visualization.

> Portrait of a weathered fisherman, age 70, deep wrinkles telling stories of decades at sea, salt-and-pepper beard with streaks of white, wearing a navy cable-knit sweater with visible wool texture. Shot on Hasselblad X2D with 90mm f/2.8 lens at f/4, golden hour natural light from the left creating strong rim lighting, shallow depth of field with soft bokeh from harbor lights behind, Kodak Portra 400 color science with natural grain

### [pro] — production balance

Good quality-to-speed ratio, reliable and consistent, suitable for batch processing and template-based prompt systems, supports prompt upsampling (enable it for enhanced results), up to 8 references. Standard detailed prompts work without excessive technical specification; balance specificity against generation speed.

> A modern minimalist living room with floor-to-ceiling windows overlooking a city skyline at dusk, clean white furniture with subtle textures, a single statement plant in the corner, warm ambient lighting from hidden sources, architectural photography style with clean lines and balanced composition

### [flex] — typography and text

Superior text rendering, handles multiple text elements, adjustable steps (1–50) and guidance (1.5–10), best for signage, posters, and UI mockups, up to 8 references. Typography prompting rules and settings are in the main document.

> A modern minimalist poster design with the headline "DESIGN SUMMIT 2025" in bold condensed sans-serif typography centered in the upper third, subtitle "Innovation Meets Creativity" in lighter weight below, date "MARCH 15-17" in small caps at the bottom, all text in white on a gradient background transitioning from deep purple #4A0080 to coral #FF6B6B, clean geometric accent lines, professional print quality

### [dev] — local development and testing

Open weights on Hugging Face, runs locally (~13GB VRAM recommended), full customization, free for non-commercial use, undistilled base variants available for fine-tuning. Prompting patterns from [pro] work well. Use it to experiment with prompt variations before production; check the license for commercial-use restrictions.

## FLUX.1 family in full

FLUX.2 is the latest generation and recommended for most uses; FLUX.1 remains for specific needs.

| Model | Purpose | Notes |
|---|---|---|
| FLUX1.1 [pro] | Text-to-image | FLUX.2 [pro] offers improved results |
| FLUX.1 Kontext | Image-to-image | FLUX.2 with references recommended |
| FLUX.1 Kontext Max | Image-to-image | FLUX.2 [max] with references recommended |
| FLUX.1 Fill | Inpainting | Useful for specific inpainting tasks |

### FLUX1.1 [pro]

Fast, reliable text-to-image: strong prompt adherence, production-grade architecture, consistent results, scalable for high volume, $0.04 per image. Standard descriptive prompts with clear subject and style.

> A golden retriever puppy playing in autumn leaves, warm afternoon sunlight, shallow depth of field with bokeh background, joyful expression, professional pet photography style

### FLUX.1 Kontext

Context-aware editing: understands image context, preserves unedited regions, style transfer and object modification, basic to complex transformations. Simple, direct instructions work best; be explicit about what should not change and what to preserve (for dramatic changes, be specific about preservation), reference specific artistic movements, and describe text placement and integration. Start with simpler edits and build complexity; specify style preservation when needed; use for incremental refinement.

> Add the text "OPEN" as a neon sign in the window, red glowing letters with slight reflection on the glass, matching the nighttime atmosphere

### FLUX.1 Kontext Max

Advanced multi-reference editing: up to 10 reference images, best editing consistency across references in its family, complex scene composition, character consistency, 6 concurrent requests. Plan references carefully, describe relationships in natural language, reference images by number for precision, and specify which elements come from which image.

> Replace the top half of the person in image 1 with the clothing from image 2, maintaining the pose and background

### FLUX.1 Fill

Specialized inpainting: clean object removal, intelligent background completion, texture-aware filling, seamless blending. Use to remove unwanted objects, complete partial images, replace regions, and clean up artifacts. Describe what should fill the masked area, with context about surrounding areas, texture and pattern continuation, and lighting consistency.

> Complete with matching ocean waves and sandy beach

## Use-case picks and multi-model pipelines

- Creative exploration / ideation — [klein]: fast iterations, concept testing, mood boards, prompt variations.
- Production marketing assets — [pro]: consistent quality, reasonable speed, cost-effective at scale, reliable for automation.
- Hero / premium — [max]: maximum detail and coherence, grounding search, worth the premium for key visuals.
- Typography / signage / posters — [flex]: superior text, adjustable quality, readable text, UI mockups and infographics.
- Character consistency — [max] or [pro]: multi-reference (up to 8–10), best editing consistency, identity across scenes, superior to FLUX.1 Kontext.
- Photo editing / retouching — [klein], [pro], or [max] with references: style transfer, object modification, attribute changes; better than FLUX.1 Kontext.
- Real-time information — [max]: grounding search for current events, recent news, weather/location data.
- Local development / testing — [dev]: no API costs, full control, fine-tuning, offline.

Pipelines:

- Editorial with typography: 1) [max] generate base image, 2) [flex] add text overlay pass.
- Character-consistent series: 1) [max] create character reference, 2) [max]/[pro] generate variations from references, 3) [klein] quick iteration on variations if needed.
- E-commerce product pipeline: 1) [pro] bulk product generations, 2) [pro]/[klein] variations (colors, angles) from references, 3) [flex] add promotional text/pricing.
