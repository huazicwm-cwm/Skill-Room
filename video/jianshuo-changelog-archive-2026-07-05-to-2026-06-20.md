# jianshuo claude-skills changelog archive — 2026-07-05 to 2026-06-20

Verbatim dated entries (8 dates, newest first) from the archive indexed by
`jianshuo_claude-skills-changelog-archive.md`.
Pre-MCP VoiceDrop API toolkit in full: style corpus and server distillation, community, Apple login, admin endpoints, articles/style/photos/recordings CRUD; distilling-style one-shot default and evaling-voicedrop-prompts.
Entries record the state on their date; superseded designs stand as history.
For current final form read `jianshuo_claude-skills/CHANGELOG.md`.

---

## [2026-07-05]

### Changed

- **`wjs-voicedrop`** — full server API sync (16 commits) expanding the toolkit with four new resource categories and a set of admin endpoints:
  - **文风语料（偷师）**: three new endpoints — `POST /files/api/style/collect` (add a sample article to the style corpus), `GET /files/api/style/dataset` (list corpus metadata: item count and total chars, no full text), `DELETE /files/api/style/dataset` (wipe the corpus). Corpus items live under `<scope>style/<id>.json`.
  - **服务端蒸馏** (`POST /agent/style/extract`): distills the accumulated corpus into a new versioned `CLAUDE.json` style entry in the background; also auto-generates a「你的写作风格」intro article. Requires a minimum corpus size (`totalChars` ≥ `min`); accepts `clearAfter: true` to wipe corpus after success. Errors: `400 insufficient-corpus` / `400 empty-dataset` / `500 distill-failed`.
  - **单篇重挖** (`POST /agent/restyle`): re-mines a single recording with a specific style version (`styleV` defaults to current head). Runs synchronously and returns the restyle result; `422` on failure, `400 bad-request` on bad params.
  - **社区** (Community feed): full set of endpoints — info-feed (`GET /files/api/community/list`), read a post with full body + photos + author (`GET .../get/<shareId>`), reply list (`GET .../replies/<shareId>`), share an article (`POST .../share/articles/<stem>.json`, optionally with `replyTo`), check if already shared (`GET .../shared/articles/<stem>.json`), unshare (`POST .../unshare/<shareId>`), report (`POST .../report/<shareId>`). Share and unshare require an Apple login session (`403 needs_apple_signin` otherwise); read operations accept any valid token. Shares are live pointers — editing the source article updates the community post instantly.
  - **Apple 登录** (`POST /files/api/auth/apple`): exchanges a Sign in with Apple `identityToken` for a session token scoped to `users/<sub>/`; required for all community write operations.
  - **Admin 专用端点**: documented a set of `FILES_TOKEN`-gated admin-only endpoints: per-user article/style read-write, community report queue and moderation (`resolve` with `remove`/`restore`), compute grant (single and batch, with optional expiry or `all:true`), full account balance list, LLM/mine log viewers, Anthropic health probe (direct vs ENAM relay), manual StatusHub push, prompt registry for mining prompt tuning, and the paint callback endpoint.
- **README** — updated `wjs-voicedrop` skills-table entry and dedicated section to reflect style corpus/偷师, server-side extraction, single-article restyle, community feed, Apple login, and admin endpoint additions; added `偷师` / `重新挖` / `voicedrop 社区` to the trigger-word list.

## [2026-07-04]

### Changed

- **`wjs-voicedrop`** — the articles list API (`GET /files/api/articles`) now returns an optional `tags` field per article: an array of tags written by the `tag_article` voice tool, removable by including `remove: true`. The field is absent when no tags exist.

## [2026-07-01]

### Changed

- **`wjs-distilling-style`** — added a default "one-shot" shortcut for everyday use: `references/oneshot-prompts.md` ships two standalone copy-paste prompts (Prompt A: Style Card + article → rewrite; Prompt B: samples → Style Card) that bundle the full 9-axis fingerprint, fact-skeleton discipline, and all 6 AI-tell countermeasures into a single call, replacing the multi-round judge blind-test loop with one inline self-check. The full judge-subagent + Turing blind-test pipeline is still there for production-grade or batch validation — the new guidance is "default to the one-shot; escalate to the full loop only when hard validation is needed."
- **README** — updated `wjs-distilling-style` skills-table entry and dedicated section to reflect the new lightweight default mode and clarify that the judge blind-test is for deep-validation only.

## [2026-06-30]

### Added

- **`wjs-evaling-voicedrop-prompts`** — new skill: evaluates whether a change to VoiceDrop's mining system prompt (`MINE_SYSTEM` in `agent/src/prompts/mine.js`) is actually better than the live version. Runs a local eval harness against a golden fixture set, dispatches blind pairwise judge subagents (A/B order randomised — half the fixtures put the candidate as A, half as B — using a different model family than the generator to eliminate position bias), aggregates a win-rate verdict, and promotes the candidate only when win-rate ≥ 70%, no deterministic regressions, and the user explicitly approves. Ships `references/judge-rubric.md` covering five scoring dimensions: structural completeness, 王建硕 voice fidelity, fact-skeleton preservation, sentence rhythm, and paragraph density. Triggers: `评估 prompt` / `挖矿 prompt 改好了吗` / `eval prompt` / `比一比两版 prompt` / `/wjs-evaling-voicedrop-prompts`.
- **README** — added `wjs-evaling-voicedrop-prompts` to the skills summary table and as a new subsection in section 1 "公众号 / WeChat".

### Changed

- **`wjs-voicedrop`** — expanded trigger surface: `vd`, `voicedrop`, and `口述` are now recognised as broad entry-point aliases for any VoiceDrop-related operation (recordings, articles, style, photos, mining, compute), in addition to the existing specific command triggers.

## [2026-06-29]

### Changed

- **`wjs-voicedrop`** — major expansion from a two-task companion (list articles + distill style) into a **full VoiceDrop API toolkit** covering all account resources with versioned CRUD:
  - **Authentication**: ships a built-in `vd-login.mjs` (Node ≥ 20, zero dependencies) implementing the 6+4 phone-device pairing protocol — the skill can now log itself in without any other tool. Also accepts an App-copied anon token.
  - **Articles**: list / read full body / write (versioned — every PUT appends a new version, HEAD advances) / version history / undo-redo (`PATCH /head`) / delete (including `.srt`, `.empty`, `.blocked` sidecar files).
  - **Style (`/files/api/style`)**: storage upgraded to versioned `CLAUDE.json` (schema-3, same history/undo/rollback system as articles). The old `download/upload CLAUDE.md` pattern is retired; `PUT /files/api/style` is now the single write path, with full `PATCH /style/head` rollback support. Style is automatically injected into the miner's system prompt on next mining run.
  - **Photos**: list (via `GET /list` filtered to `photos/`), upload, private download, and public (no-token) download via `/files/api/photo/<full-R2-key>`.
  - **Audio recordings**: list (via `GET /list` filtered to `VoiceDrop-*.m4a`, sorted by `uploaded` time — not filename, which is an unreliable clock), download.
  - **Operations**: mine trigger (Worker `POST /agent/mine/trigger`, or Pages fallback), compute-credit balance, ledger, public share link generation, WeChat draft posting.
  - **Full interface quick-reference table** added covering every resource and operation.
  - **Distill workflow** updated: sample material now taken from `articles[*].body` (finished Markdown prose) via the articles API; style written via versioned `PUT /files/api/style` rather than raw file upload.
- **README** — updated `wjs-voicedrop` skills-table entry and dedicated section to reflect the full API toolkit scope, new auth flow, and expanded resource coverage.

## [2026-06-25]

### Changed

- **`wjs-voicedrop`** — `list` mode redesigned: instead of listing raw R2 files grouped by type (pending recordings / processed articles / empty/silent files / style settings), it now calls the dedicated articles API (`jianshuo.dev/files/api/articles`) to surface completed articles with their title, stem, version number, and section count — ordered newest-first. The old file-browser view is replaced by an article-centric view. The `distill` mode now reads `articles[*].body` (finished Markdown prose) from the same articles API rather than raw transcripts when selecting sample material for style fingerprinting. New trigger phrase added: `voicedrop 文章`.
- **README** — updated `wjs-voicedrop` table entry and dedicated skill section to reflect the articles-API-based list mode and the new `voicedrop 文章` trigger phrase.

## [2026-06-21]

### Added

- **`wjs-voicedrop`** — new SKILL.md formalizing two companion tasks for the VoiceDrop iOS app: **list** (pulls all files from the R2 inbox at `jianshuo.dev/files` and groups them by type — pending recordings, processed articles, empty/silent files, style settings) and **distill** (extracts a compact writing-style rule set from sample articles in a format ready to paste into VoiceDrop's "Settings → Writing Style" field, with optional one-command upload via the Files API). Auth is a bearer token from the VoiceDrop app (Settings → Access Token) or `FILES_TOKEN` from `~/code/.env` for the admin. Triggers: `voicedrop list` / `列出 VoiceDrop 文件` / `voicedrop distill` / `蒸馏 VoiceDrop 文风` / `/wjs-voicedrop`.
- **README** — added `wjs-voicedrop` to the skills summary table and as a new subsection in section 1 "公众号 / WeChat".

### Changed

- **`wjs-distilling-style`** — three significant additions: (1) **Card form guidance** — the 9-axis fingerprint should expand into ~30–45 fine-grained actionable dimensions grouped in a table (sentence rhythm / punctuation / paragraph / vocabulary / tone / argument / metaphor / opening / closing / anchor discipline / red lines); anchoring examples stay in the distillation process but are kept brief in the final card so they're not misread as formulas; (2) **Turing blind-test protocol** — a second validation layer beyond the similarity judge: mix AI rewrites with real samples, have a fresh, different-model judge blindly classify each as "real" or "AI-written", aiming for ≤50% accuracy (guessing level); full procedure in `references/turing-blindtest.md`; 6 most common AI tell-signs and their counters in `references/ai-tells.md`; these 6 counter-measures should be embedded in every Style Card; (3) **Honest ceiling disclaimer** — for balanced test sets the floor is ~50%; single articles can fool even sharp judges (especially plain observation/narrative pieces); the skill's strongest use case is rewriting the author's own real material, not generating synthetic corpora.
- **`wjs-publishing-wechat`** — red highlight color standardized to pure `#ff0000` (was `#c0392b`); inline code style simplified (removed `font-size` override); related-articles section CSS cleaned up.
- **Marketplace** (`.claude-plugin/marketplace.json`) — renamed from `wjs-skills` to `claude-skills` to match the repository name; expanded skill registry from 14 to all 31 `wjs-*` skills so every skill can be installed by name.

## [2026-06-20]

### Added

- **`wjs-distilling-style`** — new skill: captures any writer's voice from a handful of sample articles and rewrites target text to match. Uses a 9-axis Style Fingerprint (sentence rhythm, paragraph length, vocabulary, tone, argument structure, metaphor use, emotional intensity, opening/closing conventions, author red lines) where each axis must be anchored with 2–3 verbatim sample sentences — abstract rules without real examples don't transfer. An independent "judge" subagent blind-tests every rewrite (only sees the Style Card anchors and the rewritten draft, never the original), scores each axis 1–5, and lists specific out-of-voice sentences; self-assessment is explicitly banned as the single biggest failure mode. A fact-skeleton discipline (list the source text's information points before rewriting, change only how things are said, never add or remove facts) prevents style transfer from becoming content editing. Style Cards are stored in a local `~/code/style-cards/<author-slug>/` library and never synced to the public repo, so others' drafts don't leak. Two modes: **distilling** (samples → `style-card.md`) and **rewriting** (target + Style Card → rewritten draft, up to 2–3 judge rounds). Triggers: `蒸馏文风` / `提炼XX的风格` / `把这篇改成XX的味儿` / `mimic this writer` / `match this author's style` / `/wjs-distilling-style`.
- **`wjs-publishing-appstore`** — new skill: companion to `wjs-publishing-testflight` covering the App Store submission step. Assumes the TestFlight CI pipeline is already in place and adds three scripts: `scaffold-metadata.sh` (creates the `fastlane deliver` metadata tree seeded from VoiceDrop copy), `shoot.sh` (scripted `simctl` screenshot capture — iPhone 6.9" is the only mandatory size for iPhone-only apps, one locale per run), and `release_lane.rb` (the `release` fastlane lane to paste into the existing Fastfile, with `submit_for_review: true` and encryption/IDFA compliance answers). Documents first-submission App Store Connect console prerequisites (age rating questionnaire expanded in 2025 with fields fastlane doesn't cover, pricing = Free, content rights, App Privacy nutrition label), iOS 26 Simulator quirks (mic-permission dialog cannot be suppressed via `simctl privacy grant`; ghost Liquid Glass tab labels are sim-only), the globally-unique `name` field trap, and the robust two-step ship pattern (let `beta` lane finish processing before dispatching `release skip_build:true`). Reference implementations: VoiceDrop and Cathier. Triggers: `提交 App Store` / `上架` / `app store 审核` / `准备截图和文案` / `submit for review` / `/wjs-publishing-appstore`.
- **README** — added `wjs-distilling-style` and `wjs-publishing-appstore` to the skills summary table; added `wjs-distilling-style` as a new subsection in section 9 "思维框架 / Perspective" and `wjs-publishing-appstore` as a new subsection in section 13 "iOS 持续集成 / iOS CI".

### Changed

- **`wjs-mining-voicedrop`** — safety change: R2 audio files are now **never deleted**. Previously the inbox entry was deleted from R2 after a confirmed successful run; now the skill marks processed files by creating sidecar marker files (`.processed` for completed items, `.empty` for short/silent files) in R2 instead of deleting them. This makes repeated runs idempotent without risking data loss if a step fails after the file has been downloaded but before the user confirms a draft.

