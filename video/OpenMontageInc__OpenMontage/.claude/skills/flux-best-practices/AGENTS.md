# FLUX Best Practices

Black Forest Labs guide, version 1.0.0, January 2026. Prompting and workflow
reference for BFL FLUX image models, written for AI agents. Model lineup,
pricing, and rate limits below are as of January 2026; verify current figures
at https://bfl.ai/pricing before quoting costs. Worked examples, vocabulary
lists, and full tables are in the detail files listed at the end.

## Core rules

- **No negative prompts.** FLUX does not support them, and naming an unwanted
  element can make the model focus on it. Describe what you want instead:
  identify what you don't want, ask what would be there instead, describe that.
  Not `no glasses, no hat, no makeup` but `natural skin, clear face, bare head,
  visible eyes`.
- **Prompt structure:** subject + action/pose + style/medium + context/setting
  + lighting + camera/technical. Expand with subject attributes, environment,
  and composition when the scene needs them.
- **Be specific, in prose.** Vague prompts give generic results; keyword lists
  (`woman, portrait, beautiful, 8k`) underperform descriptive sentences.
- **Always specify lighting** — it has the single greatest impact on quality.
  Useful terms: golden hour, blue hour, overcast, harsh midday, dappled forest
  light; softbox, rim light, butterfly, Rembrandt, split, loop; volumetric
  fog, god rays, neon glow, candlelight, practical light; dramatic shadows,
  high key, low key, chiaroscuro.
- **Front-load what matters.** FLUX prioritizes elements earlier in the prompt,
  including text that must render accurately.
- **Length:** 30–80 words is the sweet spot (FLUX handles up to 512 tokens).
  Too short lacks direction; too long loses focus.
- **Iterate one change at a time:** core subject and action, then style, then
  lighting and atmosphere, then technical details, then refine. Changing one
  element at a time shows what actually affected the output.
- For photorealism, name the camera body, lens, aperture, and film stock or
  sensor character (for example Hasselblad X2D, 85mm f/1.4, Kodak Portra 400).
  Specify framing, angle, and composition (medium shot, low angle, rule of
  thirds, negative space) rather than leaving them to chance.

## Model selection

All FLUX.2 models do both text-to-image and image-to-image editing natively:
pass source image(s) as references and describe the change. Prefer FLUX.2 over
legacy FLUX.1 Kontext for editing. FLUX.2 rate limit is 24 concurrent requests;
FLUX.1 Kontext Max allows 6, so avoid it when concurrency matters.

| Need | Model | Why |
| --- | --- | --- |
| Speed, ideation, mood boards, previews | FLUX.2 [klein] 4B/9B | Fastest, sub-second; 4B moderate quality, 9B better detail; up to 4 references |
| Production balance, marketing assets, batch | FLUX.2 [pro] | High quality at medium speed, best value; prompt upsampling; up to 8 references |
| Maximum quality, hero images, character consistency | FLUX.2 [max] | Highest detail and coherence, best editing consistency, vast world knowledge, strongest prompt following, grounding search for real-time imagery (current events, news, weather/location data); slowest and priciest; up to 8 references via API, 10 in playground |
| Typography, signage, posters, UI mockups | FLUX.2 [flex] | Superior text rendering, multiple text elements; adjustable steps and guidance; up to 8 references |
| Local development, fine-tuning, offline | FLUX.2 [dev] | Open weights on Hugging Face, about 13GB VRAM, full customization, free for non-commercial use; undistilled base variants for fine-tuning; check the license before commercial use |
| Inpainting, object removal, area completion, artifact cleanup | FLUX.1 Fill | Texture-aware filling and seamless blending for masked regions |
| Legacy context editing | FLUX.1 Kontext / Kontext Max | Still available; Kontext Max takes up to 10 references. FLUX.2 with references is recommended instead |
| Legacy text-to-image | FLUX1.1 [pro] | Strong prompt adherence, reliable at volume; FLUX.2 [pro] improves on it |

Decision rules: maximum quality always means [max]; text that must
be readable always means [flex]; a tight deadline means [klein], or [pro] if
quality matters; limited budget at high volume means [klein] 4B, quality on a
budget means [pro]. Editing: fast edits [klein], production edits [pro],
complex or maximum-quality edits [max], text edits [flex]. Character
consistency across scenes: [max] or [pro] with references. Multi-model
pipelines (editorial, character series, e-commerce) are in the examples
detail file.

### Prompting each FLUX.2 variant

- **[klein]** has no prompt upsampling, so be descriptive yourself. Narrative
  prose like a novelist describing a scene, subject front-loaded (word order
  is critical), lighting emphasized heavily, 40–70 words.
- **[max]** rewards technical specification plus descriptive prose: camera and
  lens, aperture and focal length, film stock. Use grounding search for
  current events, e.g. `news photo of [recent event]`.
- **[pro]** takes standard detailed prompts without excessive technical
  specification. Enable prompt upsampling for enhanced results; good for
  template-based prompt systems and production pipelines.
- **[flex]** needs quoted exact text, explicit font style, text hierarchy
  (headline, subhead, body), and placement. Steps 1–50 (higher is better
  quality, 30–50 for text, 10–20 for speed) and guidance 1.5–10 (6–10 strict
  prompt following, 1.5–4 more creative). Clean typography: steps 50,
  guidance 7. Artistic text: steps 30, guidance 4.
- **[dev]** follows the same prompting patterns as [pro].

### FLUX.1 notes

- **Kontext:** context-aware editing that preserves unedited regions; simple,
  direct instructions work best. Be explicit about what to preserve, phrased
  positively (`maintaining the exact composition`); start with simple edits
  and build complexity; specify style preservation, reference specific artistic
  movements for style changes, and describe text placement and integration.
- **Kontext Max:** complex multi-reference composition and character
  consistency; reference images by number and specify which elements come
  from which image.
- **Fill:** describe what should fill the masked area, plus surrounding
  context, texture and pattern continuation, and lighting consistency.

## Image-to-image editing

Pass image URLs directly to `input_image` (and `input_image_2`, etc. for
multi-reference) when you have them; the API fetches URLs automatically.
Base64 also works, but URLs are preferred.

Edit patterns: simple modification (`Add snow to the ground`), attribute
change (`Age the person to appear 20 years older`), environment change, style
transfer, subject modification, object swap, adding text, modifying text.
State both what changes and what stays, including style and composition
preservation: `Transform the daytime photo to nighttime, maintaining the exact
composition, colors of the subject's outfit, and lighting direction`.

Avoid vague instructions (`Make it look better` → `Increase contrast, add warm
color grading, sharpen details`), unspecified scope (`Change the background` →
name the new background and what stays fixed), and unstated style preservation
(`Make it nighttime` → add `while maintaining the photorealistic style, add
appropriate artificial lighting sources`). For dramatic transformations, use
sequential small edits rather than one mega-edit. Start simple, reference
existing elements by name, iterate in small steps, preserve deliberately.

## Multi-reference editing

Describe relationships naturally and index explicitly: `The person from image
1 is sitting at the cafe table from image 2, wearing the outfit from image 3,
with the warm lighting style of image 4`. Assign each reference a clear role
(face/identity, pose/body, style/aesthetic, environment/background) and say
exactly which element comes from which image; do not assume. Patterns:
character consistency across scenes, style transfer, pose guidance, object
composition, background replacement, two or more characters (state left-to-right
order), selective attribute transfer (face from one, hair from another, outfit
from a third, pose from a fourth), and collage inputs for layout guidance.

Use high-quality, clear, well-lit, lightly processed references. Specify
lighting consistency across combined elements, including main light direction.
Resolution budget: on the [pro] API the total limit is 9MP counting input
images plus output, so at 1MP output up to 8 references fit comfortably.

Troubleshooting: elements not transferring → be more specific, index by image
number, reduce reference count and complexity. Inconsistent blending → specify
lighting consistency and how elements interact, use a style reference to unify.
Identity drift → emphasize key identifying features, use `maintaining exact
likeness`, provide multiple angles of the same subject.

## JSON structured prompting

Use JSON structure to plan complex scenes: multiple characters with distinct
attributes, precise spatial positioning, reproducible template-based prompts,
programmatic generation with variable substitution. Keep scene, subjects,
style, and technical concerns separate; give interacting subjects IDs; use
consistent terminology; specify everything rather than assuming; version
templates for reproducibility. Flatten the JSON into flowing prose for the
actual prompt sent to the model. Example schemas are in the detail file.

## Hex color specification

FLUX supports hex codes (`#RRGGBB`) for brand-accurate color. Three rules:
always pair the code with a color name (`#FF6B6B (coral pink)`, never the code
alone); associate each color with a specific object; limit the palette to
3–5 colors, since more confuses the model. Specify gradients by start and end
colors, and name the scheme when it helps (complementary, analogous, triadic,
monochromatic).

Troubleshooting: inaccurate color → add the name, name the exact object, use
fewer colors. Color bleeding → delineate which object gets which color, use
spatial descriptions (`the LEFT chair in #...`). Muddy colors → check the hex
value, choose lighting that will not shift colors, add `maintaining exact
color #XXXXXX` for emphasis. Worked examples and reference brand hex values
are in the detail file; verify brand values against current brand guidelines.

## Typography and text

Use FLUX.2 [flex] for best results. Always quote the exact text
(`A poster with "HELLO WORLD" in bold letters`), specify font style (serif,
sans-serif, script, display, handwritten, monospace — be specific, e.g. `bold
geometric sans-serif similar to Futura`, not `a nice font`), describe the size
hierarchy, indicate placement (centered, upper third, bottom right corner),
and front-load the text description. Effects worth naming: neon tubes with
glow and reflection, metallic 3D letters, embossed/debossed, outline-only,
gradient fill.

Troubleshooting: misspelled words → keep text short (1–4 words work best),
use common words, repeat the exact text. Illegible text → larger size, simpler
sans-serif, high contrast with the background, [flex]. Text not appearing →
front-load it, quote it, specify placement, reduce other prompt complexity.

## Positive alternatives, quick reference

| Instead of | Use |
| --- | --- |
| no people | empty, solitary, deserted |
| no makeup | natural, fresh-faced, bare |
| no text / watermark / logos | clean, unmarked, pristine, unbranded |
| no blur / noise / artifacts | sharp, crisp, tack-sharp, clean render |
| no modern | traditional, vintage, classical |
| not dark | bright, well-lit, luminous |
| no clutter / distractions | minimal, clean, focused, organized |
| no CGI / artificial | photorealistic, natural, organic, authentic |
| no glasses / hat / jewelry | visible eyes, bare head, minimal accessories |
| no bright colors | muted earth tones, desaturated palette |
| no cars / buildings / furniture | pedestrian walking street, open wilderness, bare minimalist space |
| no rain / clouds | clear blue sky, bright sunny day |

Full category tables with bad/good examples and two complete prompt rewrites
are in the positive-alternatives detail file.

## References

- https://docs.bfl.ai
- https://bfl.ai
- https://bfl.ai/pricing (verify current pricing and rate limits)

## Detail Files

- `~/workspace/custom-skills/video/flux-best-practices-examples-and-vocabulary.md` — worked prompts for every model, T2I subject/style/lighting/camera/framing vocabulary, I2I and multi-reference example sentences, JSON schemas, hex-color and typography examples with reference brand hex values, and multi-model pipelines. Open it with `muse.read` when drafting a prompt and you want a concrete example or word list to copy from.
- `~/workspace/custom-skills/video/flux-best-practices-positive-alternatives.md` — full positive-alternative tables by category (people, skin, accessories, colors, text, style, quality, objects, weather, composition), each with a bad/good example, plus two complete negative-heavy prompt rewrites. Open it with `muse.read` when a prompt needs an unwanted element removed and the quick-reference table above does not cover it.
- `~/workspace/custom-skills/video/flux-best-practices-pricing-jan2026.md` — FLUX.2 megapixel pricing table and formula and FLUX.1 per-image prices, as stated in the January 2026 guide. Open it with `muse.read` when estimating cost, then verify against https://bfl.ai/pricing before quoting.
