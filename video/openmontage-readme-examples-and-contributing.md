# OpenMontage — Showcase Examples, Starter Prompts, Contributing

Detail for `OpenMontageInc__OpenMontage/README.md`. Open when you want a worked example with its cost, a starter prompt for a given budget tier, or the contribution/testing/community routes. The repo's `PROMPT_GALLERY.md` holds more tested prompts with expected costs; `make demo` renders zero-key demo videos.

## Showcase videos

Monty the Clapper is the project's official mascot.

- **SIGNAL FROM TOMORROW** — cinematic sci-fi trailer: concept, script, scene plan, Veo-generated motion clips, soundtrack, Remotion composition. https://github.com/user-attachments/assets/f77ce7a4-68b8-4f94-a287-e94bf50a32e1
- **THE LAST BANANA** — 60-second Pixar-style animated short (lonely banana befriends a kiwi): 6 Kling v3 clips via fal.ai, Google Chirp3-HD narration, royalty-free piano, TikTok-style word-level captions, Remotion. Total cost $1.33. https://github.com/user-attachments/assets/8daca07f-cdf8-4bec-89c3-9dc2176363fa
- **OBJECTS IN OVERDRIVE** — 54-second music-driven 3D showcase, ten objects with distinct choreography (gravity-shifting furniture, frozen car drifts, cloth impacts, refractive lenses, gears, acrobatic robot): custom Blender animation/physics, kinetic typography, phonk soundtrack, Blender Eevee/Cycles + FFmpeg, no narration. https://github.com/user-attachments/assets/0a71333b-9b05-40b5-8800-a0a679e9b433
- **Reimagine Your Universe** — 50-second vertical transformation film across objects, eras, materials, scale: five generated motion scenes, sparse Google Chirp narration, Pixabay score, bespoke HyperFrames composition. About $4. https://github.com/user-attachments/assets/88962725-97a0-4aac-a08e-34aaa9d8bb92
- **Products Come to Life** — 60-second product film from approved hero stills: five hard-surface products disassemble and reassemble, each still pinned as first and last frame so motion is invented without losing product identity; image-to-video, bespoke sound, narration, custom composition. https://github.com/user-attachments/assets/c947070c-95ee-4d73-8d76-0bd3dc4826eb
- **Imagine the Possibilities with OpenMontage** — seven generated worlds, music only: three image models (campaign, fashion, miniature-world artwork), four video models (architecture, material transformation, living greenhouse, creature encounter), unified soundtrack, Monty the Clapper close. Source generation about $5. https://github.com/user-attachments/assets/6815c2d2-17a3-4057-b9a0-893fc9c05bef
- **How Salt Made History** — 100-second cinematic documentary (salt funded empires, shaped trade routes, gave us "salary"): real-world footage, original narration, hand-authored motion graphics (etched title, etymology reveal, animated maps, timeline, closing thesis). https://github.com/user-attachments/assets/a524f02a-2d18-42ca-a2c4-d3dc09503546
- **One Prompt Built This Complete 3D World** — continuous 60-second journey through one editable fantasy world (terrain regions, inhabited village, waterways, ruins, vegetation, late hero-landmark reveal): textured 3D assets, cinematic lighting, atmospheric music, planned camera path. https://github.com/user-attachments/assets/61919fb8-9dd1-446c-b833-dca82f6a3af8

The project's YouTube channel (@OpenMontage) posts each new video with its full prompt, pipeline, tools, and cost.

## Starter prompts by tier

Reference-driven:

- "Here's a YouTube short I love. Make me something like this, but about CRISPR for high school students."
- "Analyze this Reel and give me 3 original variants I could make for my own product launch."
- "I like the pacing and hook in this video. Keep that energy, but turn it into a 45-second explainer about black holes."

Zero keys:

- "Make a 45-second animated explainer about why the sky is blue"
- "Create a 60-second video about the history of the internet, with narration and captions"
- "Make a data-driven explainer about coffee consumption around the world"

Free real-footage documentary:

- "Make a 90-second documentary montage about what a city feels like at 4am. Use real footage only, no narration, elegiac tone."
- "Create a 60-second Adam-Curtis-style archival collage about 1950s consumer optimism. Prefer Archive.org and Wikimedia footage."
- "Cut together a dreamlike montage about coming home in the rain using real stock footage only. Music yes, narration no."

With an image/video provider (about $0.15–$1.50):

- "Create a 30-second Ghibli-style animated video of a magical floating library in the clouds at golden hour"
- "Make a 30-second anime-style animation of an underwater temple with bioluminescent coral and ancient ruins"
- "Create an animated explainer about how CRISPR gene editing works, using AI-generated visuals"
- "Make a product launch teaser for a fictional smart water bottle called AquaPulse"

Full setup (about $1–$3):

- "Create a cinematic 30-second trailer for a sci-fi concept: humanity receives a warning from 1000 years in the future"
- "Make a 90-second animated explainer about quantum computing for middle school students, with a fun narrator voice and custom soundtrack"

## Contributing

Add a tool: create a Python file in the appropriate `tools/` subdirectory, inherit from `BaseTool` and implement the tool contract, and the registry auto-discovers it (no manual registration); add a skill file if the tool needs usage guidance.

Add a pipeline: create a YAML manifest in `pipeline_defs/`, create stage director skills in `skills/pipelines/<your-pipeline>/`, and reference existing tools or add new ones.

References: `docs/ARCHITECTURE.md` (technical reference), `docs/PROVIDERS.md` (provider setup/pricing/free tiers), `docs/PR_REVIEW_GUIDE.md`, `AGENT_GUIDE.md` (agent contract).

## Testing

```bash
make test-contracts   # contract tests, no API keys needed
make test             # all tests
```

## Community and contact

GitHub Discussions (github.com/calesthio/OpenMontage/discussions): Show and Tell, Ideas, Q&A. Bugs, feature requests, and workflow discussion go to GitHub Issues and Discussions so they stay visible. Updates: @calesthioailabs on X, @OpenMontage on YouTube, @openmontageinc on Instagram. Sponsorship: github.com/sponsors/calesthio.
