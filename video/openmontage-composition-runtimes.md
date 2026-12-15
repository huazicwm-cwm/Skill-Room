# OpenMontage — Composition Runtimes and Remotion Scenes

Detail for `OpenMontageInc__OpenMontage/AGENT_GUIDE.md`. Open at proposal when choosing a render runtime, when a runtime is unavailable, or when designing Remotion scenes.

## The three engines inside `video_compose`

Parallel, not ranked. The choice is made at proposal and locked in `edit_decisions.render_runtime` (from `proposal_packet.production_plan.render_runtime`, carried through unchanged). `video_compose` routes on this field (`_render_via_hyperframes`, `_remotion_render`, `_render_via_ffmpeg`); silent runtime swaps are forbidden. If the chosen runtime becomes unavailable at compose time, surface a structured blocker and get approval plus a logged `render_runtime_selection` decision before any substitute. See `skills/core/hyperframes.md` for the Remotion-vs-HyperFrames decision matrix.

Check availability:

```bash
python -c "
from tools.tool_registry import registry
registry.discover()
info = registry._tools['video_compose'].get_info()
print('Render engines:', info.get('render_engines'))
print('Remotion note:', info.get('remotion_note'))
print('HyperFrames note:', info.get('hyperframes_note'))
"
```

| Engine | Used for | Requires |
|---|---|---|
| **FFmpeg** | Video-only cuts, concat, trim, subtitle burn | `ffmpeg` binary (always available) |
| **Remotion** | React composition: stills → animated video, text/stat cards, charts, callouts, comparisons, spring-physics transitions, word-level caption burn, TalkingHead avatar | Node.js (`npx`) + `remotion-composer/` + `node_modules` |
| **HyperFrames** | HTML/CSS/GSAP: kinetic typography, product promos, launch reels, website-to-video, registry-block scenes, SVG character rigs | Node.js ≥ 22 + FFmpeg + `npx` (via `npx hyperframes`) |

Know both Remotion and HyperFrames exist at proposal time so the visual approach is designed intentionally: do not default to Remotion for motion-graphics-heavy concepts HTML/GSAP expresses more naturally, and do not default to HyperFrames for briefs reusing the existing React scene stack.

## Unavailable-runtime cases

- Remotion not available and `render_runtime="remotion"` was **not** locked: `video_compose` may use FFmpeg Ken Burns motion on stills. It works but is less engaging — mention the tradeoff in the proposal.
- `render_runtime="remotion"` locked and Remotion unavailable: blocker. Escalate, do not silently swap.
- `render_runtime="hyperframes"` locked and HyperFrames unavailable (Node < 22, missing `ffmpeg`/`npx`, or `hyperframes doctor` issues): blocker. Do not substitute Remotion or FFmpeg without user approval and a logged `render_runtime_selection` decision.

## Designing around Remotion when it is available

- Explainer with `flat-motion-graphics` playbook → Remotion animated scenes, not Ken Burns.
- Data-driven video → Remotion stat cards and charts, not static image screenshots.
- Any still-image pipeline → Remotion spring animations, not FFmpeg pan-and-zoom.
- Screen demo of a CLI/terminal/install flow → `TerminalScene` (synthetic screen recording), not OS-level capture. See `.agents/skills/synthetic-screen-recording/SKILL.md`. Faster, deterministic, privacy-safe. Use real capture (`screen_recorder`, `cap_recorder`, `playwright-recording`) only when the demo is a real app UI or needs unpredictable live behavior.

## Remotion scene types

`remotion-composer/SCENE_TYPES.md` is the authoritative list and cut schemas. Current `cut.type` scene types: `text_card`, `stat_card`, `callout`, `comparison`, `hero_title`, `terminal_scene`, `anime_scene`, `bar_chart`, `line_chart`, `pie_chart`, `kpi_grid`, `progress_bar`. Overlay types: `section_title`, `stat_reveal`, `hero_title`, `provider_chip`.

These stock types are the templated path — fast and reliable, but why videos look alike. For hero work prefer atelier mode (hand-authored composition); read the types as a mechanics codex, not a menu to assemble. See `skills/meta/bespoke-composition.md`.
