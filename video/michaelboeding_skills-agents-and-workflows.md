# michaelboeding/skills — sub-agents, councils, and agent workflows

Detail for `michaelboeding_skills/README.md`. Open when choosing council size, inspecting which sub-agents an agent skill spawns, or chaining professional and producer agents.

The sub-agents below are invoked automatically by their skills and should not be called directly.

## Council and builder solvers

- **Debug solvers** (`debug-solver-1` through `debug-solver-10`, for debug-council): independent bug finding and fixing; root cause analysis, finding the one correct fix, chain-of-thought debugging.
- **Feature solvers** (`feature-solver-1` through `feature-solver-10`, for feature-council): independent feature implementation; codebase pattern matching, edge case coverage, comprehensive implementation.
- **Builder solvers** (`builder-solver-1` through `builder-solver-10`, for parallel-builder): implement an assigned piece of a decomposed plan; file ownership, shared contracts, parallel execution, integration.
- **Style analyzers** (for style-guide): `style-structure` (folder organization, file layout, module patterns), `style-naming` (files, variables, functions, classes), `style-patterns` (error handling, data access, logging, configuration), `style-testing` (test location, naming, structure, assertions), `style-frontend` (component patterns, styling, state if applicable). Language-agnostic detection with real examples from the codebase and structured output.

Debug and feature agents share temperature 0.7 for sampling diversity, tools Read/Grep/Glob/LS, ultrathink (extended thinking), and independent codebase exploration. Builder agents differ: temperature 0.4 for consistency, full tools including Write and Shell, assigned pieces only, shared contracts followed exactly.

Council size by stakes, for both `debug council` and `feature council`: `of 3` fast/simple, `of 5` standard, `of 10` critical.

## Professional-agent sub-agents

- **CMO specialists** (cmo-agent, 6 in parallel): `seo-analyst` (technical SEO audit with exact HTML fix snippets), `geo-analyst` (AI search visibility: ChatGPT, Perplexity, Google AI Overview), `content-writer` (full 1500–3000 word SEO articles + 4-week content calendar), `reddit-scout` (active threads + copy-paste-ready comments with risk assessment), `hackernews-scout` (Show HN submission + founder comment + objection responses), `x-scout` (tweet threads + standalone tweets + 7-day calendar + influencer mapping). Also `site_audit.py`: stdlib-only technical SEO crawler with 3-tier scoring (static analysis, PageSpeed Insights API, Lighthouse CLI).
- **Brand analysts** (brand-research-agent, 5): `visual-analyst` (colors, typography, logo, imagery), `voice-analyst` (tone, messaging, taglines, copy), `product-analyst` (offerings, features, USPs, pricing), `audience-analyst` (demographics, psychographics, pain points), `competitive-analyst` (market position, competitors, differentiation). Web scraping, pattern extraction, structured brand profile output.
- **Product engineers** (product-engineer-agent, 5 + visuals): `industrial-designer` (form, ergonomics, aesthetics; generates concept renders), `mechanical-engineer` (mechanism, materials, assembly; generates exploded views), `user-researcher` (user needs, pain points, usability), `manufacturing-advisor` (feasibility, costs, production), `innovation-scout` (existing solutions, patents, differentiation).
- **Market researchers** (market-researcher-agent, 4): `trend-analyst` (market size, growth, trends, outlook), `consumer-researcher` (segments, behavior, needs), `industry-analyst` (structure, players, dynamics), `opportunity-finder` (gaps, opportunities, entry points).
- **Patent analysts** (patent-lawyer-agent, 5): `prior-art-searcher`, `patentability-analyst` (novelty, non-obviousness), `claims-strategist`, `ip-strategy-advisor` (protection strategy, timing, costs), `patent-drafter` (complete applications with generated figures).
- **Prosecution specialists** (patent-prosecution-agent, 5): `office-action-analyzer` (parse rejections, map claims), `prosecution-strategist` (amend vs argue), `claim-amendment-drafter`, `argument-writer` (legal arguments, remarks), `prior-art-distinguisher`.
- **Copywriters** (copywriter-agent, 4): `headlines-writer`, `body-copy-writer`, `ad-copy-writer`, `cta-specialist`.
- **Competitive analysts** (competitive-intel-agent, 4): `feature-analyst`, `pricing-analyst`, `positioning-analyst`, `market-position-analyst`.
- **Review analysts** (review-analyst-agent, 4): `review-scraper`, `sentiment-analyzer`, `issue-identifier`, `improvement-recommender`.

## How agents use skills — worked flows

**patent-lawyer-agent** ("Draft a patent for my self-watering planter"): prior-art-searcher finds existing patents, patentability-analyst assesses novelty, claims-strategist drafts claims, ip-strategy-advisor recommends approach, patent-drafter writes the full application; it then calls image-generation for patent figures and chart-generation for the patent landscape. Output: complete patent document + generated figures.

**patent-prosecution-agent** (after an office action): office-action-analyzer parses rejections, prior-art-distinguisher analyzes cited art, prosecution-strategist picks strategy, claim-amendment-drafter rewrites claims, argument-writer drafts remarks. Output: complete office action response + PDF.

**Producers** run Understand (parse duration, style, assets) → Plan (storyboard/manifest) → Generate (Veo, Gemini TTS, Lyria, etc.) → Assemble (FFmpeg) → Deliver (final file + offer adjustments). Example, a 30-second product video for wireless earbuds: ask duration/style/product images; plan 5 scenes (reveal, features, lifestyle, CTA); generate 5 Veo 3.1 clips, a Gemini TTS voiceover, and Lyria background music; concat with transitions and mix voice over ducked music; deliver `final_product_video.mp4`.

**Combining professional and producer agents.** "Analyze Nike's brand, then create a product video for my sneakers": brand-research-agent analyzes nike.com, extracts colors/typography/voice/audience, saves `brand_profile.json`; video-producer-agent uses it to match Nike's visual style, music mood, and voice guidelines. Or a launch package: market-researcher-agent (TAM/SAM/SOM report) → product-engineer-agent (spec with BOM) → patent-lawyer-agent (IP assessment) → pitch-deck-agent (investor presentation).
