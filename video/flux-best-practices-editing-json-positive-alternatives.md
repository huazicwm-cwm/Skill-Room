# FLUX Editing Patterns, JSON Templates, and Positive Alternatives — Detail

Detail for `OpenMontageInc__OpenMontage/.agents/skills/flux-best-practices/AGENTS.md`.
Source: FLUX Best Practices v1.0.0, Black Forest Labs, January 2026. Open this for image-to-image and multi-reference worked patterns, JSON template structures, and the full negative-to-positive substitution table.

## Image-to-image worked patterns

- Style transfer: reference = source image; prompt `Transform this image into a watercolor painting style, maintaining the exact composition and subject positioning`
- Object modification: `Change the car color to red while keeping everything else identical`
- Character consistency: reference = character image; prompt `The same person from the reference image walking through a busy Tokyo street at night, neon lights reflecting on wet pavement`
- Simple modification: `Add snow to the ground`
- Attribute change: `Age the person to appear 20 years older`; `Make the subject appear younger, around 25 years old`
- Explicit preservation: `Transform the daytime photo to nighttime, maintaining the exact composition, colors of the subject's outfit, and lighting direction`
- Style preservation: `Add rain effects to the scene while preserving the painting's impressionist brushwork and color palette`
- Environmental change: `Change to spring with cherry blossoms, fresh green leaves, soft warm lighting`
- Style transfer variant: `Transform into a watercolor painting with soft edges, transparent washes, and paper texture visible`
- Object editing: `Swap the coffee mug for an ornate teacup with floral pattern`
- Adding text: `Include a wooden sign with hand-painted text "Welcome Home" mounted above the door`
- Modifying text: `Update the poster text to "SUMMER SALE 2025" maintaining the design`

Dramatic transformations: break into sequential edits instead of one combined instruction. Instead of `Transform this modern office into a Victorian library with completely different furniture, add a fireplace, change the lighting to candlelit, and age the photograph`, run:

1. `Change the furniture style to Victorian antique pieces`
2. `Add a stone fireplace on the right wall`
3. `Transform lighting to warm candlelit atmosphere`
4. `Apply vintage photograph aesthetic with sepia tones`

## Multi-reference worked patterns

- Natural-language relationships: `The person from image 1 is sitting at the cafe table from image 2, wearing the outfit from image 3, with the warm lighting style of image 4`
- Explicit indexing: `Combine the face from image 1 with the hairstyle from image 2 on the body pose from image 3`
- Character consistency: `The same person from image 1, now seated at a desk in a modern office, same clothing and hairstyle, different environment` — and use the same approach sequentially across scenes.
- Style transfer: `Apply the color grading and mood from image 2 to the scene in image 1`
- Pose guidance: `The person from image 1 in the exact pose shown in image 2, placed in the environment from image 3`
- Object composition: `Place the product from image 1 on the table setting from image 2, using the lighting style from image 3`
- Background replacement: `Keep the subject from image 1 exactly as shown, replace the background with the beach scene from image 2, match the lighting naturally`
- Two characters: `Image 1 (person A) and image 2 (person B) having a conversation at a coffee shop table, person A on the left gesturing, person B on the right listening intently`
- Group composition: `The three people from images 1, 2, and 3 standing together for a group photo, arranged left to right in that order, friendly poses, outdoor park setting`
- Selective attribute transfer: `The face and expression from image 1, the hairstyle from image 2, wearing the outfit from image 3, in the pose from image 4`
- Partial transfer from a collage layout: `Arrange the scene using the layout shown in the collage input: Person from image 1 in the left position; Object from image 2 in the center position; Background element from image 3 filling the right side`

Clear image roles — state what each reference provides:

```text
Image 1: face/identity reference
Image 2: pose/body reference
Image 3: style/aesthetic reference
Image 4: environment/background reference
```

Explicit relationships — do not assume; specify exactly how elements relate:

```text
Create a scene combining:
- The woman from image 1 (keep exact face, expression, hair)
- Wearing the vintage dress from image 2 (exact pattern and cut)
- In the pose from image 3 (seated position, arm placement)
- Set in the library from image 4 (bookshelves, furniture)
- Using the warm lighting style from image 5 (golden hour quality)

Position her in the center of frame, medium shot, looking slightly
to the right with a thoughtful expression.
```

Consistent lighting when combining: `...ensure the lighting direction matches across all elements, with main light source from the upper left`

## JSON template structures

Subject/scene/technical structure:

```json
{
  "subjects": [
    {
      "type": "person",
      "description": "elderly craftsman with weathered hands",
      "position": "seated at workbench",
      "action": "carefully carving wood"
    }
  ],
  "scene": { "setting": "traditional workshop", "time": "morning" },
  "technical": { "lighting": "natural window light from right" }
}
```

Composition/depth structure:

```json
{
  "composition": {
    "layout": "triangular",
    "focal_point": "center-left intersection",
    "depth_layers": [
      { "layer": "foreground", "elements": ["flowers in vase"], "focus": "soft blur" },
      { "layer": "midground", "elements": ["main subject"], "focus": "sharp" },
      { "layer": "background", "elements": ["window", "garden view"], "focus": "soft blur" }
    ]
  }
}
```

## Positive alternatives to negative prompts — full table

People and crowds:

| Instead of | Use |
|---|---|
| "no people" | "empty", "deserted", "solitary", "abandoned" |
| "no crowds" | "quiet", "peaceful", "secluded", "private" |
| "without background people" | "isolated subject", "clean background", "solo figure" |

Bad: `A beach scene, no people` — Good: `A deserted beach at dawn, pristine untouched sand, solitary seagull`

Skin and appearance:

| Instead of | Use |
|---|---|
| "no makeup" | "natural skin", "bare face", "fresh-faced" |
| "no blemishes" | "clear skin", "smooth complexion", "healthy glow" |
| "no wrinkles" | "youthful skin", "smooth features" |

Bad: `Portrait of woman, no makeup, no blemishes` — Good: `Portrait of a woman with natural clear skin, fresh-faced with a healthy glow`

Accessories:

| Instead of | Use |
|---|---|
| "no glasses" | "visible eyes", "unobstructed gaze", "clear eye contact" |
| "no hat" | "bare head", "visible hair", "uncovered head" |
| "no jewelry" | "minimal accessories", "understated", "unadorned" |

Bad: `Man portrait, no glasses, no hat` — Good: `Portrait of a man with clear direct gaze, wind-swept visible hair`

Colors:

| Instead of | Use |
|---|---|
| "no color" | "monochrome", "black and white", "grayscale" |
| "not colorful" | "muted tones", "subdued palette", "desaturated" |
| "no bright colors" | "neutral tones", "earth tones", "soft pastels" |

Bad: `Landscape photo, no bright colors` — Good: `Landscape in muted earth tones, soft morning light, desaturated palette`

Text, watermarks, logos:

| Instead of | Use |
|---|---|
| "no text" | "clean surfaces", "unmarked", "text-free" |
| "no watermark" | "pristine image", "clean composition" |
| "no logos" | "unbranded", "plain", "logo-free surface" |

Bad: `Product photo, no watermark, no text` — Good: `Clean product photography with pristine unmarked surfaces, minimal unbranded design`

Style and era:

| Instead of | Use |
|---|---|
| "not modern" | "traditional", "classical", "vintage", "historical" |
| "no CGI look" | "photorealistic", "authentic", "natural", "organic" |
| "not cartoonish" | "realistic", "lifelike", "naturalistic" |

Bad: `Building design, not modern, no futuristic elements` — Good: `Traditional Victorian architecture with classical ornate details and period-accurate features`

Quality and artifacts:

| Instead of | Use |
|---|---|
| "no blur" | "sharp focus", "crisp details", "tack-sharp" |
| "no noise" | "clean image", "smooth gradients", "low ISO" |
| "no artifacts" | "pristine quality", "clean render", "flawless" |

Bad: `Portrait, no blur, no noise` — Good: `Tack-sharp portrait with pristine image quality, smooth skin tones, crisp details`

Objects:

| Instead of | Use |
|---|---|
| "no cars" | "pedestrian area", "car-free zone", "walking street" |
| "no buildings" | "open landscape", "natural scenery", "wilderness" |
| "no furniture" | "empty room", "bare space", "minimalist interior" |

Bad: `Street scene, no cars, no modern buildings` — Good: `Historic cobblestone walking street lined with traditional stone buildings from the 1800s`

Weather and environment:

| Instead of | Use |
|---|---|
| "no rain" | "clear sky", "dry weather", "sunny day" |
| "no clouds" | "clear blue sky", "cloudless", "perfect visibility" |
| "not dark" | "well-lit", "bright", "daylight", "illuminated" |

Bad: `Outdoor portrait, no rain, no clouds, not dark` — Good: `Outdoor portrait under clear blue sky on a bright sunny day, perfect natural lighting`

Composition:

| Instead of | Use |
|---|---|
| "no distractions" | "clean composition", "focused framing", "minimal elements" |
| "nothing in background" | "solid background", "isolated subject", "clean backdrop" |
| "no clutter" | "organized", "tidy", "minimal", "streamlined" |

Bad: `Product shot, no distractions, nothing in background` — Good: `Product on clean white seamless backdrop, isolated subject, minimal focused composition`

Full rewrites:

- Negative-heavy: `Portrait of a woman, no glasses, no makeup, no wrinkles, no blemishes, no bright colors, no distracting background, no harsh lighting`
- Positive rewrite: `Portrait of a youthful woman with clear natural skin and visible bright eyes, fresh-faced with a healthy glow, wearing muted earth tones against a soft blurred neutral background, gentle diffused lighting creating soft shadows`
- Negative-heavy: `Landscape photo, no people, no buildings, no power lines, no modern elements, no overcast sky, no dead trees`
- Positive rewrite: `Pristine wilderness landscape with lush green living forest, clear blue sky, untouched natural scenery stretching to the horizon, peaceful solitude with only birdsong and wind, golden hour sunlight filtering through healthy foliage`
