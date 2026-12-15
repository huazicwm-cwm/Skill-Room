# FLUX Best Practices — Examples and Vocabulary

Detail file for `OpenMontageInc__OpenMontage/.claude/skills/flux-best-practices/AGENTS.md`
(Black Forest Labs guide, version 1.0.0, January 2026). Open this when you need a
a worked prompt or a vocabulary list. The
rules themselves live in the main document.

## Core prompting, shown

Structure annotated:

```text
A young woman with flowing auburn hair (subject)
dancing gracefully in mid-leap (action)
in the style of classical oil painting (style)
in a moonlit garden with roses (context)
soft diffused moonlight with subtle rim lighting (lighting)
medium shot, shallow depth of field (technical)
```

Vague: `a cat sitting`
Specific: `A fluffy orange tabby cat with bright green eyes sitting regally on a vintage velvet armchair, afternoon sunlight streaming through lace curtains, warm golden hour lighting, shallow depth of field, shot on medium format film`

Front-loading — less effective: `A forest background with soft lighting where a knight in shining armor stands`
More effective: `A knight in shining armor stands in a forest, soft dappled lighting filtering through the canopy`

## Model example prompts

FLUX.1.1 [pro]: `A golden retriever puppy playing in autumn leaves, warm afternoon sunlight, shallow depth of field with bokeh background, joyful expression, professional pet photography style`

FLUX.1 Kontext (text addition): `Add the text "OPEN" as a neon sign in the window, red glowing letters with slight reflection on the glass, matching the nighttime atmosphere`
Kontext Max (multi-reference): `Replace the top half of the person in image 1 with the clothing from image 2, maintaining the pose and background`
FLUX.1 Fill: `Complete with matching ocean waves and sandy beach` (describe what fills the masked area)

FLUX.2 [klein] (narrative prose, lighting-heavy): `A cozy coffee shop interior bathed in warm afternoon light, steam rising lazily from ceramic cups, worn leather armchairs arranged around small wooden tables, bookshelves lining exposed brick walls, the soft atmosphere of a quiet afternoon with dust motes floating in sunbeams through tall windows`

FLUX.2 [max] (technical + descriptive): `Portrait of a weathered fisherman, age 70, deep wrinkles telling stories of decades at sea, salt-and-pepper beard with streaks of white, wearing a navy cable-knit sweater with visible wool texture. Shot on Hasselblad X2D with 90mm f/2.8 lens at f/4, golden hour natural light from the left creating strong rim lighting, shallow depth of field with soft bokeh from harbor lights behind, Kodak Portra 400 color science with natural grain`

FLUX.2 [pro] (balanced detail): `A modern minimalist living room with floor-to-ceiling windows overlooking a city skyline at dusk, clean white furniture with subtle textures, a single statement plant in the corner, warm ambient lighting from hidden sources, architectural photography style with clean lines and balanced composition`

FLUX.2 [flex] (typography): `A modern minimalist poster design with the headline "DESIGN SUMMIT 2025" in bold condensed sans-serif typography centered in the upper third, subtitle "Innovation Meets Creativity" in lighter weight below, date "MARCH 15-17" in small caps at the bottom, all text in white on a gradient background transitioning from deep purple #4A0080 to coral #FF6B6B, clean geometric accent lines, professional print quality`

FLUX.2 editing with a reference image:
- Style transfer: `Transform this image into a watercolor painting style, maintaining the exact composition and subject positioning`
- Object modification: `Change the car color to red while keeping everything else identical`
- Character consistency: `The same person from the reference image walking through a busy Tokyo street at night, neon lights reflecting on wet pavement`

## Multi-model pipelines

Editorial with typography: 1) FLUX.2 [max] base image, 2) FLUX.2 [flex] text overlay pass.
Character-consistent series: 1) [max] character reference, 2) [max]/[pro] variations from references, 3) [klein] quick iteration if needed.
E-commerce product pipeline: 1) [pro] bulk generations, 2) [pro]/[klein] variations (colors, angles) from references, 3) [flex] promotional text/pricing.

## Text-to-image subject and style phrases

People: `A distinguished professor in his 60s with silver hair and round spectacles, wearing a tweed jacket with leather elbow patches, deep-set thoughtful eyes, slight smile suggesting hidden wisdom`
Animals: `A majestic snow leopard with piercing blue-grey eyes, thick spotted fur dusted with snowflakes, powerful muscular build, alert posture on a rocky outcrop`
Objects: `A vintage Leica M3 camera with worn brass edges showing decades of use, black leather covering with patina, sitting on weathered wooden table`
Landscapes: `A dramatic fjord at dawn, steep granite cliffs rising from mirror-still water, wisps of morning mist, distant snow-capped peaks catching first golden light`
Architecture: `A brutalist concrete apartment building in late afternoon light, geometric shadows creating abstract patterns, warm sunlight contrasting with cool grey concrete`
Photorealistic style: `80s film photography, film grain, warm color cast, soft focus, nostalgic`
Artistic style: `anime style, large expressive eyes, clean linework, cel shading, vibrant palette`

Lighting vocabulary:
- Portrait: Rembrandt (45° key, triangle shadow on cheek), butterfly (overhead key, shadow under nose), split (90° side, half face in shadow), loop (slight angle, small nose shadow)
- Natural: golden hour (warm, soft, directional, 1 hour before sunset), blue hour (cool, ambient, just after sunset), overcast (soft, even, diffused), harsh midday (strong contrast, defined shadows)
- Atmospheric: volumetric light (rays through fog/dust), rim lighting (backlight edge glow), practical lighting (visible sources in scene), neon glow (colorful artificial urban)
- Studio/mood: softbox (even, professional), rim light (edge definition, separation), butterfly (beauty, glamour), Rembrandt (dramatic, classic portraits), dappled forest light (specular, organic patterns), god rays (dramatic, spiritual), candlelight (warm, intimate), dramatic shadows (tension, noir), high key (bright, airy, clean), low key (moody, mysterious), chiaroscuro (strong contrast, painterly)

Camera bodies: Hasselblad X2D (medium format, exceptional detail), Canon 5D Mark IV (professional DSLR), Leica M10 (rangefinder character, smooth tonality), iPhone 15 Pro (computational photography look).
Lenses: 85mm f/1.4 classic portrait creamy bokeh; 24mm f/2.8 wide environmental; 50mm f/1.2 natural perspective shallow depth of field; 135mm f/2 compressed perspective; macro extreme close-up; tilt-shift miniature/architectural correction.
Settings: f/1.4 extremely shallow depth of field; f/2.8 moderate background blur; f/8 sharp throughout; f/16 maximum sharpness long exposure; ISO 100 clean; ISO 3200 visible grain low light.
Framing: extreme close-up, close-up (head and shoulders), medium shot (waist up), full shot, wide shot, establishing shot.
Angles: eye level (natural), low angle (powerful), high angle (diminished), Dutch angle (tension), bird's eye (pattern/layout), worm's eye (dramatic upward).
Composition: rule of thirds, centered (symmetry/stability), leading lines, frame within frame, negative space (minimalist).

Full T2I examples:
- Editorial portrait: `A fashion editorial portrait of a young woman with striking features and high cheekbones, wearing an avant-garde geometric collar in silver, dramatic side lighting creating strong shadows, shot on Hasselblad with 100mm lens at f/2.8, studio background with subtle gradient, high fashion magazine style`
- Product: `A premium wireless headphone product shot, matte black finish with rose gold accents, floating at slight angle against pure white background, soft even lighting eliminating harsh shadows, reflection visible on glossy surface below, commercial catalog style, ultra sharp focus throughout`
- Landscape: `A misty morning in ancient redwood forest, towering trees disappearing into fog above, ferns covering forest floor in layers of green, single shaft of golden sunlight breaking through canopy, shot on large format camera, rich detail in bark textures, Ansel Adams inspired black and white with deep tones`
- Architectural: `Modern minimalist beach house at golden hour, floor-to-ceiling glass walls reflecting sunset colors, clean white concrete and natural wood, infinity pool merging with ocean horizon, architectural photography style, wide angle showing full structure, warm evening light`

## Image-to-image edit sentences

- Simple: `Add snow to the ground`
- Attribute: `Age the person to appear 20 years older` / `Make the subject appear younger, around 25 years old`
- Style preservation: `Add rain effects to the scene while preserving the painting's impressionist brushwork and color palette`
- Environment: `Change to spring with cherry blossoms, fresh green leaves, soft warm lighting`
- Style transfer: `Transform into a watercolor painting with soft edges, transparent washes, and paper texture visible`
- Object: `Swap the coffee mug for an ornate teacup with floral pattern`
- Adding text: `Include a wooden sign with hand-painted text "Welcome Home" mounted above the door`
- Modifying text: `Update the poster text to "SUMMER SALE 2025" maintaining the design`

Sequential instead of one mega-edit (modern office → Victorian library):
1. `Change the furniture style to Victorian antique pieces`
2. `Add a stone fireplace on the right wall`
3. `Transform lighting to warm candlelit atmosphere`
4. `Apply vintage photograph aesthetic with sepia tones`

## JSON schemas (flatten to prose before sending)

Scene/subjects/technical:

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

Composition/depth layers:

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

## Hex color examples

Object association: `A product shot featuring a smartphone with a #1DA1F2 (Twitter blue) case, resting on a #14171A (near black) matte surface`
Palette: `Color palette for the scene: #2ECC71 (emerald green), #3498DB (sky blue), #F1C40F (sunflower yellow), #FFFFFF (pure white)`
Brand: `Corporate office reception with brand colors prominently featured: walls in #0066CC (company blue), accent furniture in #FF6600 (company orange), logo displayed in #FFFFFF (white) against the blue backdrop`
Interior: `Scandinavian minimalist bedroom with #F5F5F5 (warm white) walls, #8B4513 (saddle brown) wooden headboard and nightstands, #708090 (slate gray) linen bedding, and #DAA520 (goldenrod) accent lamp`
Fashion: `Editorial fashion photo: model wearing #000000 (black) cashmere turtleneck, #FF4500 (orange-red) wide-leg wool pants, #C0C0C0 (silver) geometric earrings, against a #F0F0F0 (light gray) studio backdrop`
Product: `Premium headphones product shot: #1C1C1E (space gray) aluminum body, #F5F5F7 (silver) mesh ear cups, #FF9500 (iOS orange) accent ring around controls`
Digital art: `Synthwave cityscape: #FF00FF (magenta) and #00FFFF (cyan) neon signs, #1A1A2E (deep navy) night sky, #E94560 (hot pink) setting sun on horizon, #16213E (dark blue) building silhouettes, rain-slicked streets reflecting lights`
Gradient: `Sunset sky gradient from #FF6B6B (coral) at horizon through #FFA07A (light salmon) to #87CEEB (sky blue) at top`
Complementary: `#3498DB (blue) dominant with #E67E22 (orange) accents`
Analogous: `#9B59B6 (purple), #8E44AD (deep purple), #3498DB (blue)`
Triadic: `#E74C3C (red), #F1C40F (yellow), #3498DB (blue)`

Reference brand hex values (January 2026 guide; verify current brand guidelines before use):
Twitter/X Blue #1DA1F2; Facebook Blue #1877F2; Instagram gradient #833AB4 to #FD1D1D; LinkedIn Blue #0A66C2; Apple Gray #1C1C1E; Google Blue #4285F4; Microsoft Blue #00A4EF; Amazon Orange #FF9900; Figma Purple #A259FF; Dribbble Pink #EA4C89; Behance Blue #1769FF.

## Typography examples

Font styles: `"ADVENTURE" in bold sans-serif typography`; `"Welcome" in elegant cursive script`; `"CHAPTER ONE" in classic serif typeface`; `"CODE" in monospace terminal font`; `"SALE!" in decorative display lettering`.
Hierarchy: `Large headline "BREAKING NEWS" above smaller subtext "Details inside"`
Placement: `"OPEN" sign centered in storefront window`; `"EXIT" text positioned above doorway`; `"Page 1" in bottom right corner`.
Front-load: good `A sign reading "FRESH BREAD" in a bakery window...`, weaker `A bakery window with a sign that says "FRESH BREAD"...`

Families: sans-serif `"MINIMAL" in clean geometric sans-serif, Swiss modernist style`, `"TECH SUMMIT" in bold condensed grotesque typeface`, `"future" in thin uppercase sans-serif`; serif `"The New Yorker" in traditional serif typeface, editorial masthead`, `"LUXURY" in high-contrast Didone serif`, `"Wisdom" in old-style serif`; script `"With Love" in flowing calligraphic script`, `"Signature" in connected brush script`, `"Romance" in formal copperplate script`; display `"ROCK CONCERT" in distressed vintage concert poster lettering`, `"CIRCUS" in ornate Victorian display type`, `"RETRO" in 1970s rounded bubble letters`; handwritten `"Note to self" in casual handwritten style`, `"Thanks!" in quick marker pen handwriting`, `"ideas" in sketchy pencil handwriting`; monospace `"CODE_COMPLETE" in terminal monospace`, `"SYSTEM" in typewriter monospace`, `"DEBUG" in LCD-style digital monospace`.

Effects: neon `Glowing neon sign spelling "OPEN 24/7" in pink neon tubes with blue outline, slight glow and reflection, night scene`; metallic `"GOLD" in three-dimensional metallic gold letters with realistic reflections and subtle shadows`; embossed `"PREMIUM" embossed into leather surface`; outlined `"MODERN" in outline-only letters, no fill, thin white stroke on dark background`; gradient `"SUMMER" with gradient fill from #FF6B6B (coral) at top to #4ECDC4 (teal) at bottom`.

Use cases:
- Poster: `Event poster with "SUMMER FEST 2025" as large headline in bold condensed sans-serif at top, "JULY 15-17" as medium subheading in regular weight, "Central Park, NYC" as small body text at bottom, all in white text on #FF6B35 (sunset orange) background`
- Book cover: `Book cover design: "THE GREAT GATSBY" in elegant art deco gold lettering centered in upper third, author name "F. SCOTT FITZGERALD" in smaller gold caps below, #1A1A2E (midnight blue) background with geometric gold accents`
- Magazine: `Fashion magazine cover with "VOGUE" in classic serif masthead at top, cover line "SPRING COLLECTION" in bold sans-serif, "The New Rules of Style" in lighter weight italic, all in white against dramatic portrait`
- Signage: `Vintage diner sign: "MEL'S DINER" in red neon script lettering, "OPEN" below in separate green neon block letters, chrome border, 1950s Americana aesthetic`
- Business card: `Minimalist business card with "JOHN SMITH" in medium weight sans-serif, "Creative Director" in lighter weight below, contact details in small type at bottom, #2C3E50 (dark blue) text on white background`

Layouts: centered `"WELCOME" in large caps at center, perfectly balanced with equal margins`; left-aligned block with header and tagline flush left; text on a circular path `"GOING IN CIRCLES"`; overlay `"ADVENTURE AWAITS" in bold white text overlaid on landscape photograph, positioned in lower third with slight shadow for readability`.

## Multi-reference sentences

- Explicit indexing: `Combine the face from image 1 with the hairstyle from image 2 on the body pose from image 3`
- Character: `The same person from image 1, now seated at a desk in a modern office, same clothing and hairstyle, different environment`
- Style: `Apply the color grading and mood from image 2 to the scene in image 1`
- Pose: `The person from image 1 in the exact pose shown in image 2, placed in the environment from image 3`
- Object: `Place the product from image 1 on the table setting from image 2, using the lighting style from image 3`
- Background: `Keep the subject from image 1 exactly as shown, replace the background with the beach scene from image 2, match the lighting naturally`
- Two characters: `Image 1 (person A) and image 2 (person B) having a conversation at a coffee shop table, person A on the left gesturing, person B on the right listening intently`
- Group: `The three people from images 1, 2, and 3 standing together for a group photo, arranged left to right in that order, friendly poses, outdoor park setting`
- Selective transfer: `The face and expression from image 1, the hairstyle from image 2, wearing the outfit from image 3, in the pose from image 4`
- Collage layout: person from image 1 left, object from image 2 center, background element from image 3 right.

Explicit-relationship example:

```text
Create a scene combining:
- The woman from image 1 (keep exact face, expression, hair)
- Wearing the vintage dress from image 2 (exact pattern and cut)
- In the pose from image 3 (seated position, arm placement)
- Set in the library from image 4 (bookshelves, furniture)
- Using the warm lighting style from image 5 (golden hour quality)
Position her in the center of frame, medium shot, looking slightly to the right with a thoughtful expression.
```

Role assignment example: image 1 face/identity, image 2 pose/body, image 3 style/aesthetic, image 4 environment/background. Lighting consistency: `ensure the lighting direction matches across all elements, with main light source from the upper left`.
