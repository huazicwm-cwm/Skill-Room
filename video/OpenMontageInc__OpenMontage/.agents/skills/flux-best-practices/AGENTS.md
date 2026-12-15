# FLUX Best Practices

Version 1.0.0, Black Forest Labs, January 2026. Guidance for AI agents and LLMs working with FLUX image generation prompting and workflows; optimized for automation and consistency, though humans may also find it useful. Covers FLUX.2 and FLUX.1: text-to-image, image-to-image editing, JSON structured prompting, color specification, typography, and multi-reference editing.

Pricing, rate limits, and model limits cited here and in the detail files are as of January 2026. Verify current values at https://bfl.ai/pricing and https://docs.bfl.ai before quoting costs or budgeting. Full tables, vocabulary, and worked examples live in the detail files listed at the end; this document keeps the rules needed on every use.

## Core principles

**No negative prompts.** FLUX does not support them, and naming an unwanted element can make the model focus more on it. Describe what you want instead: not `a portrait of a woman, no glasses, no hat, no makeup`, but `a portrait of a woman with natural skin, clear face, bare head, visible eyes`. For any unwanted element, ask what would be there instead and describe that. The full substitution table is in the editing detail file.

**Structure every prompt** as subject, action, style, context, lighting, technical. Expanded: main subject, attributes (characteristics, clothing), action or pose, environment, style or medium, lighting, composition, technical (camera, lens, film stock).

**Be specific, in prose.** Specific prompts yield dramatically better results than vague ones (`a cat sitting` versus a fluffy orange tabby on a vintage velvet armchair in golden-hour light, shallow depth of field, medium format film). Write descriptive prose, not keyword lists (`woman, portrait, beautiful, blonde, studio, 8k` is weaker than a sentence describing the portrait, its lighting, and its skin texture).

**Always specify lighting.** It has the single greatest impact on image quality. Name the kind and its effect: golden hour (warm, soft, directional), overcast (soft, diffused), harsh midday (high contrast), softbox (even, professional), rim light (edge separation), Rembrandt (dramatic portrait), volumetric fog (depth), neon glow (urban), candlelight (warm, intimate), high key (bright, clean), low key (moody), chiaroscuro (strong contrast). The full lighting, camera, lens, framing, angle, and composition vocabulary is in the prompt-vocabulary detail file.

**Front-load what matters.** FLUX prioritizes elements that appear earlier in the prompt: `A knight in shining armor stands in a forest, soft dappled lighting filtering through the canopy` beats leading with the forest background.

**Length:** 30–80 words is the sweet spot; FLUX handles up to 512 tokens. Too short gives generic results, too long becomes unfocused.

**Iterate one element at a time:** core subject and action, then style and medium, then lighting and atmosphere, then technical details, then refine. Changing one element at a time shows what affects the output.

## Model selection

| Priority | Model |
|---|---|
| Speed | FLUX.2 [klein] |
| Quality | FLUX.2 [max] |
| Balance | FLUX.2 [pro] |
| Typography | FLUX.2 [flex] |
| Image editing | FLUX.2 [klein], [pro], or [max] with reference images |
| Local / free | FLUX.2 [dev] |
| Inpainting | FLUX.1 Fill |

All FLUX.2 models natively support both text-to-image and image-to-image editing via reference images, and are recommended over legacy FLUX.1 Kontext for editing. Reference limits: [klein] up to 4, [pro] up to 8, [flex] up to 8, [max] up to 8 via API and 10 in the playground, [dev] varies.

- **[klein]** (4B/9B): fastest, sub-second, for rapid prototyping, previews, mood boards, high volume, and quick edits. No prompt upsampling, so be descriptive yourself: narrative prose, front-loaded subject, heavy lighting description, 40–70 words. The 9B gives better-quality previews than the 4B.
- **[max]**: highest detail, coherence, editing consistency, world knowledge, and prompt following; slowest and most expensive. Includes grounding search for real-time information (current events, news, weather, location). Prompt with technical specification plus descriptive prose: camera, lens, aperture, focal length, film stock or sensor.
- **[pro]**: production balance of quality, speed, and cost; reliable for batch processing, marketing assets, and template-based prompt systems. Supports prompt upsampling; enable it. Standard detailed prompts, without excessive technical specification.
- **[flex]**: typography and text rendering, including multiple text elements; signage, posters, UI mockups, infographics. Adjustable steps (1–50) and guidance (1.5–10).
- **[dev]**: local development and testing, open weights on Hugging Face, ~13GB VRAM recommended, free for non-commercial use, undistilled base variants for fine-tuning. Prompt like [pro]. Check the license before commercial use.
- **Character consistency**: [max] or [pro] with multi-reference images. **Limited budget**: high volume → [klein] 4B, quality → [pro]. **Tight deadline**: [klein], or [pro] if quality matters.

FLUX.1 remains for specific needs: FLUX1.1 [pro] for text-to-image (FLUX.2 [pro] is better), Kontext and Kontext Max for editing (FLUX.2 with references is better; Kontext Max takes up to 10 references but only 6 concurrent requests, versus 24 for FLUX.2), and Fill for inpainting — object removal, area completion, texture-aware filling. For Fill, describe what should fill the masked area, with surrounding context, texture continuation, and lighting consistency.

Speed and quality rankings, full pricing (megapixel-based for FLUX.2, per-image for FLUX.1), per-variant prompting styles with examples, FLUX.1 details, use-case picks, and multi-model pipelines (editorial, character series, e-commerce) are in the models-and-pricing detail file.

## Text-to-image

Use the structure above. Add style cues explicitly, for example `80s film photography, film grain, warm color cast, soft focus, nostalgic` for a photorealistic retro look, or `anime style, large expressive eyes, clean linework, cel shading, vibrant palette`. Technical terms steer the result: camera body (Hasselblad X2D, Leica M10, iPhone 15 Pro), lens (85mm f/1.4 portrait bokeh, 24mm f/2.8 wide, 135mm f/2 compression, macro, tilt-shift), aperture and ISO, framing (extreme close-up through establishing shot), angle (eye level, low, high, Dutch, bird's eye), and composition (rule of thirds, centered, leading lines, frame within frame, negative space). Subject and full-scene worked examples are in the prompt-vocabulary detail file.

## Image-to-image editing

Provide the source image as a reference and describe the desired change; the model preserves context while applying the edit. Prefer passing image URLs directly to `input_image` (and `input_image_2`, etc. for multiple references) — the API fetches them automatically. Base64 also works, but URLs are simpler when available.

- Start simple: single-element changes first, then build complexity.
- Be explicit about what should change **and** what should stay: composition, outfit colors, lighting direction, style. This preservation phrasing is an editing instruction, distinct from a negative prompt.
- Avoid vague instructions: not `Make it look better`, but `Increase contrast, add warm color grading, sharpen details`. Be specific about scope: not `Change the background`, but `Replace the office background with a tropical beach at sunset, maintaining the subject's exact position and lighting direction`.
- Preserve style deliberately: `Transform to nighttime while maintaining the photorealistic style, add appropriate artificial lighting sources`.
- Break dramatic transformations into sequential edits (furniture, then fireplace, then lighting, then aging) rather than one combined instruction.
- Reference existing elements when relevant, and iterate through small edits rather than one large one.

Worked patterns for style transfer, object and attribute changes, environmental changes, and adding or modifying text are in the editing detail file.

## JSON structured prompting

Use JSON to organize complex scenes before prompting: multiple characters with distinct attributes, precise spatial positioning, complex composition, reproducible template-based prompts, programmatic generation, and production workflows with variable substitution. Then flatten the JSON into flowing prose for the actual prompt sent to the model.

- Give subjects IDs when they interact.
- Keep scene, subjects, style, and technical separate.
- Use consistent terminology throughout, and specify everything rather than assuming.
- Define explicit spatial relationships.
- Version templates for reproducibility.

Subject/scene/technical and composition/depth-layer template structures are in the editing detail file.

## Color specification

FLUX supports hex codes (`#RRGGBB`) for precise, brand-accurate color.

- Always pair hex with a descriptive name: `#FF6B6B (coral pink)`, never the code alone.
- Attach each color to a specific object, with spatial delineation when needed (`the LEFT chair in #...`) to prevent color bleeding.
- Limit the palette to 3–5 colors; more can confuse the model.
- Specify gradients with start and end colors.
- If a color is inaccurate, add the name, name the exact object, and use fewer colors. If colors are muddy, check the hex, choose lighting that will not shift colors, and add `maintaining exact color #XXXXXX` for emphasis.

Brand, interior, fashion, product, and digital-art examples, complementary/analogous/triadic schemes, and a brand hex reference (verify against current brand guidelines before use) are in the prompt-vocabulary detail file.

## Typography and text

Use FLUX.2 [flex] for the best text rendering.

- Quote the exact text: `A poster with "HELLO WORLD" in bold letters`, not unquoted.
- Specify font style precisely: not `text in a nice font`, but `text in bold geometric sans-serif similar to Futura`. Name serif, sans-serif, script, display, handwritten, or monospace, with character (condensed, Didone, calligraphic, distressed vintage, and so on).
- Describe size hierarchy (headline above subtext) and placement (centered, above doorway, bottom right, upper third).
- Front-load the text description early in the prompt for better accuracy.
- [flex] settings: higher steps (30–50) improve text quality, lower steps (10–20) are faster; higher guidance (6–10) follows the prompt more strictly, lower guidance (1.5–4) is more creative. Clean typography: steps=50, guidance=7. Artistic text: steps=30, guidance=4.
- Misspellings: keep text short (1–4 words work best), use common words, repeat the exact text. Illegible text: larger size, simpler sans-serif, high contrast, [flex]. Text not appearing: front-load, quote, specify placement, reduce other prompt complexity.

Font-style, effect (neon, metallic 3D, embossed, outlined, gradient), layout, and use-case examples (poster, book and magazine covers, signage, business card) are in the prompt-vocabulary detail file.

## Multi-reference editing

Describe relationships between images in natural language and reference images by number for precision: `The person from image 1 is sitting at the cafe table from image 2, wearing the outfit from image 3, with the warm lighting style of image 4`. This covers character consistency, style transfer, pose guidance, object composition, background replacement, two-character and group composition, selective attribute transfer, and collage-layout guidance.

- State clear image roles: what each reference provides (face/identity, pose/body, style/aesthetic, environment/background).
- Use high-quality, clear, well-lit references; avoid heavily processed or filtered images.
- Specify consistent lighting direction across combined elements.
- Specify exactly how elements relate; do not assume.
- Resolution: for the [pro] API's 9MP total limit, input images plus output count toward the total; at 1MP output, up to 8 references fit comfortably.
- Elements not transferring: be more specific about which element comes from which image, use explicit indexing (`from image 1`), reduce the number of references and complexity. Inconsistent blending: specify lighting consistency, how elements interact, and a unifying style reference. Identity drift: emphasize key identifying features, use `maintaining exact likeness`, and provide multiple angles of the same subject if available.

Worked patterns for each composition type are in the editing detail file.

## Positive alternatives, quick reference

No people → empty, solitary, deserted. No makeup → natural, fresh-faced, bare. No text → clean, unmarked, pristine. No blur → sharp, crisp, tack-sharp. No modern → traditional, vintage, classical. No dark → bright, well-lit, luminous. No busy → minimal, clean, focused. No artificial → natural, organic, authentic. The full table by category (people, skin, accessories, colors, text and logos, style, quality, objects, weather, composition), with bad/good examples and full prompt rewrites, is in the editing detail file.

## References

- https://docs.bfl.ai
- https://bfl.ai
- Pricing calculator: https://bfl.ai/pricing
- The same skill folder's `rules/` directory holds the per-topic source files this guide was compiled from, including `negative-prompt-alternatives.md`.

## Detail Files

- `~/workspace/custom-skills/video/flux-best-practices-models-pricing.md` — speed and quality rankings, January 2026 pricing tables and formula, rate limits, full FLUX.2 variant and FLUX.1 family guidance with example prompts, use-case picks, and multi-model pipelines. Open with `muse.read` when choosing a model beyond the table above, estimating cost, or planning a multi-model workflow.
- `~/workspace/custom-skills/video/flux-best-practices-prompt-vocabulary-examples.md` — lighting, camera, lens, settings, framing, angle, and composition vocabulary; subject and full-scene text-to-image examples; typography font styles, effects, layouts, and use cases; hex-color examples, color schemes, and brand hex reference. Open with `muse.read` when drafting a prompt that needs specific technical, typographic, or color language.
- `~/workspace/custom-skills/video/flux-best-practices-editing-json-positive-alternatives.md` — image-to-image and multi-reference worked patterns, sequential-edit example, JSON template structures, and the full negative-to-positive substitution table with rewrites. Open with `muse.read` when planning an edit, a multi-reference composition, a JSON template, or replacing negative phrasing.
