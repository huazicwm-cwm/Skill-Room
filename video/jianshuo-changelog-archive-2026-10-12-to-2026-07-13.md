# jianshuo claude-skills changelog archive — 2026-10-12 to 2026-07-13

Verbatim dated entries (12 dates, newest first) from the archive indexed by
`jianshuo_claude-skills-changelog-archive.md`.
Explaining-tv-slang, publishing-books-to-x, VoiceDrop MCP tool count 32 to 44, creating-video-book, reading-aloud voice rules, post-processing skeleton, choosing-cover, and the verify_code login fix.
Entries record the state on their date; superseded designs stand as history.
For current final form read `jianshuo_claude-skills/CHANGELOG.md`.

---

## [2026-10-12]

### Added

- **`wjs-explaining-tv-slang`** — new skill: explains American/British TV show lines, catchphrases, idioms, and slang in a way that goes beyond the literal translation — the goal is to understand what the line is *doing* in that moment (teasing, refusing, backing down, being sarcastic). Structured as a 10-section deep-dive per expression: literal vs. actual meaning, etymology / why people say it this way, tone & offensiveness table (formality / offensiveness / emotion / regional/demographic / era), whether and when a non-native speaker can safely use it, natural Chinese equivalents (how a Chinese speaker would say the same thing in the same situation, not word-for-word), example sentences covering different registers with stress/intonation guidance, in-show context analysis, how to respond, near-synonyms/variants/easily-confused words, and pronunciation (contractions, reductions, connected speech). Also includes a **batch/SRT mode**: scans a subtitle file, skips ordinary vocabulary, and outputs each slang term in a compact one-line quick-lookup format with a final summary table. Fact discipline is built in: episode citations require WebSearch verification before stating them; Gen Z / post-2023 internet slang is also checked live before answering. Explanations are always logged to a personal notebook at `~/code/tv-slang/notebook.md` (append-only) for review later; the skill also supports a quiz/review mode that randomly samples notebook entries, presents scene contexts, and reveals answers after the user guesses. Triggers: `美剧口头语` / `台词什么意思` / `这是什么梗` / `这个口头语怎么用` / `what does 'X' mean in this show` / `/wjs-explaining-tv-slang`.
- **README** — added `wjs-explaining-tv-slang` to the skills summary table and as a new subsection in section 7 "英语教学 / English Teaching".

## [2026-08-20]

### Added

- **`wjs-publishing-books-to-x`** — new skill: publishes 王建硕's own VoiceDrop books (`voicedrop.cn/books`) as X/Twitter threads, one book per thread. Filters the community bookshelf down to books authored by 王建硕 or unattributed (early books had no author field) so it never speaks for another community writer; deduplicates against `state/history.jsonl`. Thread structure is a fixed contract: tweet 1 is the hook plus the book cover image (uploaded via `xurl media upload --category tweet_image`), tweets 2…N-2 extract 6–10 concrete points from the book's chapter summaries and body (quotable numbers, metaphors, counter-intuitive claims — never a table of contents), tweet N-1 links the free full read at `voicedrop.cn/books/<slug>/`, and the final tweet describes how the book was actually written in VoiceDrop (seed idea → chapters grow → one-line edits). Per-tweet weight cap ≤280 (Chinese char = 2) buffered to ~120 Chinese chars; no hashtag / emoji / @; links only in the last two tweets. Posts via chained `xurl` `/2/tweets` replies with 5-second sleeps and grep-based id parsing (X returns raw newlines in `text` that `jq` rejects). Failure halts the chain rather than skipping a tweet (would break the reply chain). Includes a launchd daemon (`com.jianshuo.wjs-publishing-books-to-x`) that runs `daily.sh` every day at 10:10 to pick the newest unpublished book, draft via `claude -p`, validate weighted length, and post; `DRY_RUN=1` previews without posting. Multi-book runs are throttled to ≥4-hour spacing to avoid X's flood detection.

## [2026-08-19]

### Changed

- **`wjs-voicedrop`** — updated MCP tool count from 32 to 44, and added a new capability category: 书架读书与写书修书 (bookshelf read / write / edit). The description now reflects the full current surface of voicedrop.cn/mcp.

## [2026-08-17]

### Added

- **`wjs-creating-video-book`** — new skill: turns a book into per-chapter YouTube videos, using VoiceDrop audiobook mp3s as the audio track (no re-synthesis). For each chapter the skill extracts 1–3 core ideas, generates an editorial-illustration image per idea with GPT Image 2, applies a Ken Burns zoom-pan and 1-second crossfade between images, and renders the central ideas as large-text overlays (≤12 characters + one-line caption, Pillow-composited). Output is a 1920×1080 16:9 MP4 per chapter at 30fps. A `style.md` enforces a consistent visual style across all chapters. After upload the full chapter transcript is posted as a pinned YouTube comment thread (one root comment + per-section replies). Includes a copyright check gate — the workflow stops to confirm user rights before publishing full-chapter readings of in-copyright books.

### Changed

- **`wjs-uploading-video`** — operational refinements including documented behaviour of `uvx`-based invocation as the workaround when Homebrew Python upgrades between major versions (3.13→3.14) wipe site-packages; `--dir` vs `--video` flag guidance clarified, and YouTube daily video-upload rate-limit (`429 rateLimitExceeded`) documented as a separate, per-project anti-abuse limit distinct from the API quota unit limit, with reset time (midnight US Pacific).
- **`wjs-converting-text-to-video`** — iterative refinements to the scene design and HyperFrames composition workflow.

## [2026-08-15]

### Changed

- **`wjs-voicedrop-reading-aloud`** — three operational refinements based on hands-on testing: (1) **Voice instruction effectiveness rule** added: the seed-tts-2.0 model responds strongly to dramatic, emotionally exaggerated instructions (crying, whispering, excited shouting, judge-announcing, +50% duration-level changes) but barely responds to subtle stage directions ("语气一沉") or mechanical precision cues ("停顿一秒", "放慢一倍"). Guidance now says to exaggerate rather than understate — "请把声音压到接近耳语，凑近话筒，像说破一个秘密" beats "压低声音"; (2) **Voice table updated to 8 voices**: the default voice for casual speech / sarcasm / inner monologue ("大白话/吐槽/内心 OS") switched from 反卷青年 (male) to 爽快思思 (female, `zh_female_shuangkuaisisi_uranus_bigtts`) so the register contrast with the male narrator is immediately audible; 反卷青年 is kept as a male backup for the same role; (3) **Silent-instruction troubleshooting expanded** from one root cause to three confirmed ones: ① `context_texts`/`section_id` must be nested inside `additions` (JSON string), not placed at the `req_params` top level — the top-level placement is silently ignored; ② when `context_texts` carries multiple entries, only the first takes effect — a global instruction and a per-segment instruction can't be stacked in the same array (the global, listed first, knocks out everything after it); ③ paraphrase wrappers ("按照这个指示朗读：X") dilute effectiveness — direct, literal instructions are strongest.

## [2026-08-14]

### Added

- **`wjs-voicedrop-reading-aloud`** — new skill: turns text (a passage, file, URL, or VoiceDrop article) into an expressive audiobook mp3 using Volcano Engine Doubao seed-tts-2.0 synthesis. The core step is *arranging* a reading script rather than transcribing: different content types (narration, quotes, casual asides) are assigned distinct `_uranus_bigtts` voices, performance cues are embedded as `[action/emotion hints]`, and the script is processed by `tts.py --script` which parses `@voice` section declarations and cue segments into proper `context_texts` API calls (bare API calls read the brackets aloud). The arranged script is shown to the user for approval before synthesis; the finished mp3 is delivered via SendUserFile. Includes a 7-voice tested table, anti-pattern guide (cue density limits, bracket-leakage detection, unsupported voice types), and a QA checklist (afinfo duration check + ASR spot-check).

## [2026-08-07]

### Added

- **`wjs-voicedrop-post-processing`** — new skeleton skill for headless, unattended post-processing of freshly mined VoiceDrop articles. Invoked by a launchd daemon (`com.jianshuo.voicedrop-postprocess`, 5-minute polling interval) via `claude -p` with the article stem as argument. Currently does a minimal health check (body non-empty, title present) and emits `postprocess ok: <stem> — <title>（<N>字）` on success; exits non-zero on failure so the poller retries next round. The write-version-only / no-publish / no-delete / no-community constraints are enforced at the caller level. The post-processing action slot (step 2) is a defined stub, ready to be replaced with cover selection, tagging, quality scoring, or summary generation once the design is settled — the poller requires no changes when that happens.

## [2026-08-02]

### Added

- **`wjs-voicedrop-choosing-cover`** — new skill for deciding whether a VoiceDrop article should get an AI-generated cover image (题图), and if so which style and prompt to use. Works in four steps: (1) check whether existing `[[photo:KEY]]` real photos already serve as cover — AI art is skipped when a relevant real photo exists; (2) pick the image style that matches the article's tone from six options (思辨/概念图, 生活随笔/水彩, 怀旧/胶片油画, 科技/编辑部封面, 幽默/轻插画, 哀伤/素描淡彩); (3) assemble a production-ready prompt locked to VoiceDrop's 2.45:1 / 1568×640 spec with a title of 6–10 characters and an embedded avoid-list; (4) optionally trigger image generation. Outputs a three-line contract (verdict → style → prompt) and contains four built-in red-flag checks (repeat style, real-photo override, wrong spec, mismatch tone) that force a redo rather than silently producing a wrong cover.

## [2026-07-30]

### Fixed

- **`wjs-voicedrop`** (SKILL.md) — applied the final code-level correction to the step-2 login example: the inline `call()` snippet now passes `"verify_code": "<redacted example>"` (not `"code"`) alongside `"pairing"`. The conceptual fix was described in the 2026-07-23 entry; the 2026-07-24 commit landed it in the actual code block inside SKILL.md.

## [2026-07-23]

### Fixed

- **`wjs-publishing-wechat`** (`scripts/upload-draft.sh`) — added `--json` flag to the `md2wechat create_draft` call. Newer versions of `md2wechat` no longer emit parseable JSON by default, so the script was aborting (via `set -e`) *after* the draft had already been created on WeChat's servers — producing duplicate drafts on every re-run. With `--json`, the structured `{success, data, …}` envelope is always returned and `media_id` is correctly written back to `publish.json`.
- **`wjs-voicedrop`** — corrected the login step-2 parameter name from `code` to `verify_code` in both the quick-reference code example and the full curl-based invocation snippet. The 6-digit hex `code` belongs exclusively to step 1; step 2 takes `verify_code` (the 4-digit number shown on the phone) plus `pairing` (the handle returned by step 1). Using `code` in step 2 caused a confusing parameter collision with step 1.

## [2026-07-14]

### Changed

- **`wjs-voicedrop`** — major architecture pivot: the skill is now a **thin MCP gateway** rather than a self-contained HTTP API toolkit. All VoiceDrop capabilities (articles, style, mining, community, compute, sharing, etc.) have moved into the VoiceDrop MCP server at `voicedrop.cn/mcp` (32 tools); this skill's only job is to broker the login that connects Claude Code to that MCP. The built-in `vd-login.mjs` Node script was removed — login is now handled via the MCP's own `login` tool using the same two-step 6+4 handshake (6-hex code → phone shows 4-digit code → done). When the MCP tools (`list_articles`, `read_style`, `community_feed`, `credit_balance`, etc.) are already present in the session, the skill instructs Claude to skip the SKILL.md entirely and use them directly. Trigger words narrowed to: `voicedrop` / `voicedrop 登录` / `接 voicedrop mcp` / `voicedrop token` / `/wjs-voicedrop`.
- **README** — updated `wjs-voicedrop` skills-table entry and dedicated section to reflect the MCP-gateway architecture; removed the API-toolkit bullet list and replaced it with a concise three-point explanation of when to skip the skill vs. how to log in.

## [2026-07-13]

### Changed

- **`wjs-voicedrop`** — audio listing switched to a dedicated fast endpoint: `GET /files/api/recordings` is now the recommended way to list voice recordings (~0.5 s, index-direct, same data source as the app's "My Recordings" view), returning per-recording status fields (`hasArticles`, `isEmpty`, `blocked`, `hasTags`). The old generic `GET /files/api/list` filtered to `VoiceDrop-*.m4a` (~2.5 s full scan) is kept as a fallback for when other file types need to be browsed at the same time.

