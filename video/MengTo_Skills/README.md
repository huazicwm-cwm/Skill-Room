# Agent Skills

These are the skills I open sourced from my landing pages, games and films. Give a linked `SKILL.md` to Codex, Claude Code or Cursor with the page or scene you want to build.

![Exuvia in the rain and Folvra’s coin handoff above Saltmere’s coastal atlas and the Cloud Pass motorbike ride](assets/landing-page-skills.gif)

This snapshot contains **301 skills** across twelve categories (counts verified 2026-12-15). Use `find agent-skills -name SKILL.md | sort` for the source of truth. [Browse all skills by category](agent-skills/) · [Runnable demos and recreation prompts](DEMOS.md) · [Screenshot gallery](SCREENSHOTS.md)

Use these skills when you want repeatable design direction, reusable game architecture and gameplay QA, procedural implementation steps, copy/paste snippets, common pitfalls and guardrails, or reusable workflows instead of one-off chat answers.

## Showcase projects

Full how-I-made-it notes, dated additions and per-project skill sets are in the showcase detail file (see Detail Files). The entry points:

- **[Exuvia](https://threeui.com/exuvia)** — 3D robot that follows the cursor and scans the interface; rain collects on glass buttons and drips off. [Project Scan UI](agent-skills/web-design/project-scan-ui/SKILL.md) · [Rain on Controls](agent-skills/web-design/rain-on-controls/SKILL.md) · [Refract Rain Glass](agent-skills/web-design/refract-rain-glass/SKILL.md) · [Render Depth Snow](agent-skills/web-design/render-depth-snow/SKILL.md)
- **[Folvra](https://threeui.com/folvra)** — ink ledger with transparent PNG layers that animate and reveal ink on hover. [Animate Ink Landscapes](agent-skills/web-design/animate-ink-landscapes/SKILL.md) · [Reveal Ink on Hover](agent-skills/web-design/reveal-ink-on-hover/SKILL.md)
- **[Saltmere](https://threeui.com/saltmere)** — coastal field station with 3D instruments, a crane that dissolves into particles and interactive terrain maps. [Hover Particle Dissolve](agent-skills/3d/hover-particle-dissolve/SKILL.md) · [Interactive Topography](agent-skills/3d/interactive-topography/SKILL.md)
- **[Cloud Pass](https://threeui.com/cloud-pass)** — endless Three.js motorcycle ride; short road stretches repeat, distant hills move slowly, scroll fisheye widens the view. [Endless Riding Parallax](agent-skills/3d/endless-riding-parallax/SKILL.md) · [Scroll Fisheye Dolly Zoom](agent-skills/3d/scroll-fisheye-dolly-zoom/SKILL.md)
- **[Room 07](https://mengto.com/)** — five Three.js skills, each with a scene from the room and a working code example; [install all five together](ROOM-07.md#use-the-skills): [cyberpunk room](agent-skills/3d/build-a-cyberpunk-room/SKILL.md), [readable 3D books](agent-skills/3d/build-readable-3d-books/SKILL.md), [inspect a game cartridge](agent-skills/3d/inspect-game-cartridges/SKILL.md), [retro consoles](agent-skills/3d/model-retro-consoles/SKILL.md), [station sign above the bed](agent-skills/3d/animate-a-station-sign/SKILL.md).
- ***Halcyon*** — 2D pixel art souls-like in the browser; each skill includes a starter you can open and play with no install, art drawn in code: [Pixel game](agent-skills/game-development/pixel-game/SKILL.md), [Pixel game shaders](agent-skills/game-development/pixel-game-shaders/SKILL.md), [Animated pixel backgrounds](agent-skills/game-development/animated-pixel-backgrounds/SKILL.md).
- ***Tideworks · Last Tram*** — [Japanese driving town](agent-skills/game-development/build-japanese-driving-towns/SKILL.md), [custom car garage](agent-skills/game-development/build-custom-car-garages/SKILL.md), [liquid-chrome wordmark](agent-skills/procedural-film/animate-chrome-wordmarks/SKILL.md).
- **Cinder Flight** — portrait-hero techniques: [Black Liquid Glass](agent-skills/ui/black-liquid-glass/SKILL.md), [Sculpt Wax Seals](agent-skills/3d/sculpt-wax-seals/SKILL.md), [Stage 3D Portraits](agent-skills/3d/stage-3d-portraits/SKILL.md), [Light Shallow-Focus Groves](agent-skills/3d/light-shallow-focus-groves/SKILL.md), [Fold Origami Lettering](agent-skills/web-design/fold-origami-lettering/SKILL.md).
- **Image-to-code landing pages** — design each page as an image first, build it to match, keep the AI slop out: [Image to Code](agent-skills/web-design/image-to-code/SKILL.md), [No AI Design Slop](agent-skills/ui/no-ai-design-slop/SKILL.md), [3D Sky Background](agent-skills/3d/3d-sky-background/SKILL.md).
- ***What the Hand Remembers*** — eight procedural-filmmaking skills for a first-person Three.js short, plus the chrome wordmark above (9 in the category). [Filmmaking guide](agent-skills/procedural-film/README.md)

## Categories

Every skill with its description is in the catalog detail file (see Detail Files). Category guides, where they exist, are linked.

| Category | Skills | Covers |
| --- | ---: | --- |
| [web-design](agent-skills/web-design/README.md) | 117 | Landing pages, ink and glass effects, motion/scroll, WebGL, CSS treatments, layout systems, visual styles |
| [3d](agent-skills/3d/README.md) | 51 | Atmospheric Three.js scenes, water, sky, materials, characters, Room 07, Cinder Flight |
| [game-development](agent-skills/game-development/README.md) | 46 | Playable Three.js/browser games: Halcyon, Bellwater, Brackenmere, Tideworks, systems, QA, release |
| [codex](agent-skills/codex/) | 20 | Capture/prompting workflows, audits, image generation, publishing, X writing |
| [illustration](agent-skills/illustration/README.md) | 15 | Hand-written SVG spot-illustration styles, each with example cards, palette, drawing kit, renderer and linter |
| [video-editing](agent-skills/video-editing/) | 12 | Tutorial films, 9:16 shorts, techniques shorts, weekly roundup, release workflows |
| [ui](agent-skills/ui/) | 9 | Liquid/moss glass controls, menus, captions, AI-slop audit, design-first prompting |
| [procedural-film](agent-skills/procedural-film/README.md) | 9 | First-person short filmmaking in Three.js, plus liquid-chrome wordmarks |
| [game-combat](agent-skills/game-combat/README.md) | 7 | Elemental spells and fire/ice/lightning/water VFX languages, combat animation and polish |
| [media](agent-skills/media/) | 7 | Image sourcing, AI avatar/digital twin, HTML explainer and reel video |
| [workflow](agent-skills/workflow/README.md) | 5 | Shipping, scoring to target, progress screenshots, thread management, ThreeUI releases |
| [mac-development](agent-skills/mac-development/README.md) | 3 | Native Mac apps hosting three.js, device reverse engineering, Dream Loop realism |

## Agent support

The format is intentionally plain Markdown and folder-based.

- **Codex**: load the relevant `SKILL.md` before acting. Repo behavior belongs in `AGENTS.md`; browser work in this repo should use the Codex browser.
- **Claude Code**: reference the relevant skill from `CLAUDE.md`, copy it into a Claude skills setup, or open the `SKILL.md` directly as working context.
- **Cursor**: point Cursor rules or chat context at the specific skill folder. Keep reusable snippets, constraints, and defaults easy to paste.
- **Other agents**: use the same contract: read the narrowest matching skill first, then follow its steps and linked references.

## Philosophy

1. **Prompts are assets.** If it’s good once, it should be reusable: store prompts as files, version them, build libraries and stylecards.
2. **Specs beat vibes.** Consistent output comes from clear constraints, clear hierarchy, and “change 1–2 things only” iteration.
3. **References beat paragraphs.** Screenshots and examples carry fonts, spacing, colors, layout rhythm and icon style.
4. **Skills are operating procedures.** Good skills tell the agent exactly when to use them, what to do first, what defaults to apply, and what mistakes to avoid.

## Folder contract and conventions

```txt
agent-skills/<category>/<skill-name>/
  SKILL.md            # required: frontmatter + workflow
  REFERENCES.md       # optional: links only
  ARTICLE.md          # optional: long-form explanation
  assets/             # optional: images, templates, examples
  scripts/            # optional: helper scripts
  demo/               # optional: visual or interaction proof
    index.html         # standalone HTML, CSS, and JavaScript
    PROMPT.md          # exact recreation and remix prompts
    assets/            # local demo assets when required
```

- `SKILL.md` is the skill an agent loads and follows. `REFERENCES.md` is links only; keep `SKILL.md` lean.
- Visual and interaction skills may include a portable `demo/index.html` and `demo/PROMPT.md`. Workflow skills may include fictional `demo/input.md` and `demo/expected-output.md` handoffs when they materially improve proof.
- Keep skills **procedural** (steps, patterns, guardrails), not encyclopedic.
- Prefer explicit triggers: “Use when...” beats vague descriptions.
- Prefer defaults: durations, spacing, hierarchy, commands, and acceptance checks.

## Adding a skill

1. Create `agent-skills/<category>/<skill-name>/` with `SKILL.md` (frontmatter `name`, `description`; content: when to use, workflow, pitfalls, recipes, what to ask).
2. Add a portable demo when visual or interaction proof is useful: `demo/index.html` with inline CSS and JavaScript, `demo/PROMPT.md` with minimal, recreation, and remix prompts, local files under `demo/assets/`.
3. Optionally add `REFERENCES.md` (doc links only).
4. Test the contract: clear trigger, concrete workflow, reusable snippets or commands, pitfalls and acceptance checks, no secrets or private client info.
5. Commit small, one skill per commit: `Add <skill-name> skill` or `Update <skill-name> skill`.

Writing style: like Meng To — skimmable, practical, confident. Prefer constraints and defaults, avoid fluff, keep long explanations in `ARTICLE.md` and references in `REFERENCES.md`, not in the workflow.

Maintenance: keep category README files current as the library grows; add install notes for Codex, Claude Code, and Cursor once the preferred setup is stable; add lightweight validation for required frontmatter; keep imported skills portable — no secrets, no private paths, no hidden account assumptions.

Repository: https://github.com/MengTo/Skills

## License

MIT License. See [LICENSE](LICENSE).

## Detail Files

- `../MengTo_Skills-catalog.md` — the full current-library catalog: every one of the 301 skills by category with its description, including the long game-combat VFX and video-editing entries. Open with `muse.read` when choosing a specific skill or checking what a category contains.
- `../MengTo_Skills-showcase-and-recent.md` — full showcase how-I-made-it notes, the dated Dec 2–10 additions (Kyoto Machiya, Bellwater, Stillhertz, Brackenmere and others), earlier capture/prompting workflows, and the Exuvia, Stillhertz, Saltmere and procedural-film skill sets with preview/demo links. Open with `muse.read` when a project name or a recent addition is the starting point.
- `../MengTo_Skills-repo-structure.md` — the partial repo directory-tree snapshot and the author's push path. Open with `muse.read` only for the tree's shape; it is not the full listing.
