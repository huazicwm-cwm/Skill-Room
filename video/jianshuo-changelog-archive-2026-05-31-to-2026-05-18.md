# jianshuo claude-skills changelog archive — 2026-05-31 to 2026-05-18

Verbatim dated entries (11 dates, newest first) from the archive indexed by
`jianshuo_claude-skills-changelog-archive.md`.
WeChat STYLE.md split, syndicating-articles skipping X, WordPress-to-Hugo, X growth and content skills, polysync multicam migration, transcribing hardening, mining-articles, syndicating-articles added, picking-comments retired, teaching-english.
Entries record the state on their date; superseded designs stand as history.
For current final form read `jianshuo_claude-skills/CHANGELOG.md`.

---

## [2026-05-31]

### Changed

- **`wjs-syndicating-articles`** — X (Twitter) posting is now structurally skipped rather than conditionally skipped based on tweeting history. `syndicate.sh` always bypasses X, with an explicit comment noting it is "owned exclusively by `wjs-tweeting-from-articles`" — this prevents any risk of double-posting regardless of history state. Also migrated the `articles_dir` path and scheduler `WORKDIR` from the iCloud Documents location to `~/code/wechat-publish/`, and removed the now-obsolete `run-scheduled.sh.retired` file.

## [2026-05-30]

### Added

- **`wjs-converting-wp-to-hugo`** — new skill: migrates any WordPress site to a Hugo + Markdown + git static site deployed on GitHub Pages. Inputs are the WXR export (`.xml`) and the `wp-content/uploads/` folder — fully offline, zero third-party dependencies. Preserves `/archives/<id>/` URLs 100% so old links never break. Ships a TDD converter (`wxr_to_hugo.py` + `test_wxr.py`), a `verify_build.py` that asserts every old URL is present in the build, a hand-written minimal Hugo theme (CJK-friendly, zero submodules), and a GitHub Actions workflow. Security-first: WXR contains password-protected post bodies and author emails — `.gitignore` uses root-anchored patterns so sensitive files are never committed. Password-protected posts and scaffold pages always require explicit user decision before publishing. Triggers: `把 WordPress 迁成 Hugo` / `wordpress 转静态站` / `migrate WordPress to Hugo` / `WXR to Hugo` / `/wjs-converting-wp-to-hugo`.
- **README** — added `wjs-converting-wp-to-hugo` to the skills summary table and as new section 11 "博客迁移 / Blog Migration".

### Changed

- **`wjs-x-improving-content`** — state data refreshed: `state/tweets.jsonl` and `state/versions.jsonl` updated with latest tweet impression records; `state/SCOREBOARD.md` regenerated.

## [2026-05-28]

### Changed

- **`wjs-publishing-wechat`** — SKILL.md significantly condensed and streamlined across five iterative commits: verbose multi-bullet "不要做的事" list collapsed to a single inline rule; 盘古之白 section shortened (noting that `upload-draft.sh` already runs `pangu.py` automatically, so Claude doesn't need to); word-count script reformatted as a proper fenced code block; "介绍 skill 的文章：末尾必须附安装方法" section simplified from a per-platform table to a single agent-invocation instruction ("tell your AI agent to install the SKILL.md URL"); wording tightened throughout without changing any underlying capabilities or workflow steps.
- **`wjs-x-increasing-follower`** — daily analytics data ingested: `daily.jsonl` now includes 2026-05-27 (840 profile visits, 102 new follows, ratio 0.121). Experiment #1 (Bio rewrite) state updated with a note flagging the 2026-05-27 spike as an outlier viral day (a quoted-tweet drove anomalous curiosity traffic — ratio 0.121 is not a representative conversion signal; evaluation window extended by one day). After-value for Experiment #1 updated to the current live bio text. SCOREBOARD.md regenerated.

## [2026-05-27]

### Added

- **`wjs-x-increasing-follower`** — new skill: treats X follower growth as an engineering discipline with numbered A/B experiments. Every profile change is tracked with a hypothesis, a before-state for rollback, and a verdict measured against a north-star metric of new followers ÷ profile visits (conversion ratio) — immune to one-off viral traffic spikes. `daily-check.sh` ingests the X Analytics CSV export, scores running experiments, and surfaces keep / rollback recommendations (rollback always requires explicit user confirmation; never silently mutates bio). Triggers: `涨粉` / `X 涨粉实验` / `A/B 测我的 profile` / `今天的涨粉检查` / `/wjs-x-increasing-follower`.
- **`wjs-x-improving-content`** — new skill: treats X tweet quality as an engineering problem — iterates on `prompts/x/prompt.md`, attributes each tweet to the git-SHA-versioned prompt that generated it, and measures effectiveness by median impressions per mature tweet (≥3 days old). Content-feature analysis (angle / length / topic) is the most actionable signal for prompt edits; version comparisons give directional guidance only (≥5 mature tweets per version required before a verdict). Data comes from the X Analytics Content CSV export (`inbox/` directory). Paired companion to `wjs-x-increasing-follower`: that one optimises profile→follow conversion; this one optimises prompt→impression. Triggers: `改 X 的 prompt` / `X 内容改进` / `哪版 prompt 最好` / `/wjs-x-improving-content`.
- **README** — added `wjs-x-increasing-follower` and `wjs-x-improving-content` to the skills summary table and as new section 10 "X 增长 / X Growth".

### Changed

- **`wjs-publishing-wechat`** — iterative content updates.
- **`wjs-tweeting-from-articles`** — iterative workflow updates.
- **`wjs-syndicating-articles`** — iterative update.

## [2026-05-26]

### Changed

- **`wjs-tweeting-from-articles`** — continued iterative workflow refinements across the day: further updates to article-selection logic, scheduling, and tweet-generation flow. (7 commits, including a handful dated 2026-05-27 in UTC.)
- **`wjs-editing-multicam`** — iterative update to the polysync-driven multicam edit pipeline.
- **`wjs-overlaying-video`** — three iterative updates to the HyperFrames-based post-production overlay workflow.
- **`wjs-uploading-video`** — minor update to the YouTube upload flow.

## [2026-05-25]

### Changed

- **`wjs-syncing-multicam`** — implementation migrated to the open-source **`polysync`** pip package (`pip install polysync`; driven via `polysync sync` / `polysync verify`). Added multi-probe drift detection with linear fit — corrects 5–50 ppm clock drift between cameras over long shoots. Added auto-selection of the loudest audio stream per file, handling Sony FX6 MXF clips where `a:0`/`a:1` are silent and the room mic sits on `a:2`/`a:3`. Reference input now also receives a `.sync.json` sidecar (`delta_seconds: 0`) so downstream tools can treat all inputs uniformly.
- **`wjs-editing-multicam`** — implementation migrated to `polysync` (`polysync edit` builds the decision list; `polysync render-cuts` / `render-pip` render). New render flags: `--log slog3` (S-Log3 → Rec.709 LUT applied after downscale for speed); `--rotate N:DEG` (per-cam rotation for physically-tilted cameras without a rotation flag); `--width`/`--height`/`--fill` (vertical output for 小红书/Shorts/Reels); `--duck-audio` + `--audio-cams` (speaker-gated multi-mic mix — keeps the active speaker's close mic and ducks the rest, replacing the single-cam soundtrack with a much cleaner signal). Added detailed preflight checklist covering color profile, orientation check, and delivery format. Documented per-mic baseline-normalized speaker attribution and deliberate cutaway injection for richer cut logic beyond raw energy-switching.
- **`wjs-tweeting-from-articles`** — added batch scheduling mode: enqueue multiple articles at once and auto-post at a configurable interval (every N hours). Updated `pick-next-article.sh` selection logic; cleared stale state files (`today-angle.txt`, `today-tweet.txt`). Continued iterative workflow refinements.
- **`wjs-transcribing-audio`** — hardened the Whisper path: explicit 10-min chunking at 64 kbps mono MP3 for resilience under flaky proxies; added offline local `openai-whisper` (medium model) as a quality-floor fallback when no API access is available; tightened guidance on never using `response_format=srt` — always request word-level timestamps and assemble cues with the punctuation-aware assembler. Continued iterative routing improvements.
- **`wjs-publishing-wechat`** — added **加粗加红** enforcement rule: every article must contain 2–4 `**bold**` spans (rendered as red `<strong>` by `upload-draft.sh`), placed on key conclusions and core concept words — never on whole paragraphs or transitions. Zero instances = article is not finished. Also enforced 盘古之白 (space between CJK and Latin/digit runs).
- **`wjs-converting-text-to-video`** — iterative update to the daily upload batch script.
- **README** — updated `wjs-syncing-multicam` and `wjs-editing-multicam` sections to reference the `polysync` package, the drift-correction approach, and new render flags (log grading, rotation, vertical output, speaker-gated audio); updated `wjs-publishing-wechat` to document the 加粗加红 requirement; updated `wjs-tweeting-from-articles` to note batch scheduling mode.

## [2026-05-24]

### Added

- **`wjs-mining-articles`** — new skill: turns a video's SRT into multiple standalone 微信公众号 articles. Reads the transcript, identifies 2–6 distinct topics (or more for long interviews), polishes each into an 800–1000-word article in 王建硕's natural written voice, creates WeChat drafts, and optionally queues posts to X. Supports both monologue and interview/dialogue sources — for interviews Claude asks the user to confirm which speaker is 王建硕 before extracting his perspective, and automatically skips mic-check chatter, setup banter, and off-camera breaks. Triggers: `把这个视频写成文章` / `从字幕里挖文章` / `这个 SRT 能写几篇` / `把对谈写成文章` / `/wjs-mining-articles <srt>`.
- **README** — added `wjs-mining-articles` to the skills summary table and as a new subsection in section 1 "公众号 / WeChat".

### Changed

- **`wjs-syndicating-articles`** — iterative workflow refinements (38 commits across the day, consolidating scripts and edge-case handling).
- **`wjs-publishing-wechat`** — minor wording fix in the formatting section; further iterative content updates.
- **`wjs-tweeting-from-articles`** — updated `pick-next-article.sh`; cleared stale state files (`today-angle.txt`, `today-tweet.txt`); further iterative updates.
- **`wjs-transcribing-audio`** — multiple iterative updates to transcription routing and SRT assembly.
- **`wjs-overlaying-video`** — extensive iterative updates to the HyperFrames-based post-production workflow and overlay logic.
- **`wjs-segmenting-video`** — workflow refinements to the topic-boundary detection and clip-extraction pipeline.
- **`wjs-reframing-video`** — workflow refinements to the speaker-tracking crop logic.
- **`wjs-converting-text-to-video`** — updated `daily-upload-batch.sh` upload script.

## [2026-05-23]

### Added

- **`wjs-syndicating-articles`** — new skill: syndicates the latest unpublished 微信公众号 article across social platforms in one run. Extracts a ≤120-character core copy, then posts to API platforms (X / Bluesky / Threads / LinkedIn) when credentials exist and writes a copy-paste outbox (`outbox/<date>-<slug>/`) for manual platforms (Facebook / 小红书 / 即刻 / 知乎). Fully idempotent via `state/history.jsonl` — re-runs only retry platforms that didn't succeed. Missing or expired credentials auto-degrade to the outbox without failing other platforms. Supports `--dry-run`, `--open`, and `--mark <slug> <platform>`. Triggers: `分发文章到各平台` / `同步到社交平台` / `今天的文章发各平台` / `/wjs-syndicating-articles`.
- **README** — added `wjs-syndicating-articles` to the skills summary table and as a new subsection in section 6 "分发 / 上传 / 推广".

### Changed

- **`wjs-publishing-wechat`** — added two new formatting sections: (1) **加粗加红**: every article must include 2–4 `**bold**` spans, rendered as red by `upload-draft.sh`; placed on key conclusions / core concept words, never on whole paragraphs or transitions; (2) **命令/代码**: standalone commands must be formatted as full code blocks (淡底色 HTML `<section>` or fenced `bash` block), not inline code.

## [2026-05-21]

### Removed

- **`wjs-picking-comments`** — retired the dedicated comment-picking skill. The 上篇精选留言 footer idea didn't pan out; the skill and all its scripts (`build-footer.py`, `capture-comment-url.sh`, `fetch-latest-from-rss.py`, `inject-footer.py`, `select-elected-comments.py`) have been deleted.

### Changed

- **`wjs-publishing-wechat`** — removed Step 5.5 (the 精选留言 footer integration step) from the publishing workflow now that `wjs-picking-comments` is gone. The `discover-prev-elected.sh` script reference and related "Done When" checklist item were removed. The workflow summary now goes directly from cover/illustration generation (step 7) to outputting publish instructions (step 8). Minor wording cleanup in the Raw HTML 块透传 description (example updated from "上篇精选 footer" to generic "引用/注释卡片").

## [2026-05-20]

### Added

- **`wjs-teaching-english`** — new skill: turns a single English word into a self-contained HLS "supercut" lesson built from the mira video base. Stitches every season2 clip where the word is spoken (via the search-app `/api/playlist`, COS URLs) into one `.m3u8`, prepended with a bilingual word-intro card (word + IPA + 中文 gloss + usage, Volcano TTS) and appended with a 关注王建硕 CTA card. No MP4 is burned — only the two cards are rendered as small `.ts` files, encoded to match the supercut's codec/fps so the first HLS discontinuity needs no decoder re-init. Triggers: `teach <word>` / `讲讲 <word>` / `学英语 <word>` / `把 <word> 做成视频` / `/wjs-teaching-english <word>`.
- **README** — added `wjs-teaching-english` to the skills summary table and added new section 7 "英语教学 / English Teaching"; renumbered former sections 7–8 to 8–9.

## [2026-05-18]

### Added

- **`wjs-converting-text-to-video`** — new skill: turns a 王建硕-style WeChat `article.md` into a narrated portrait video (1080×1920, 30–90 s). Full 9-step pipeline: (1) split article into 5–10 visual scenes using a 16-template mix (Hero / Contrast / List / Stat / Quote / Geometric); (2) enforce Scene Mix Rule (≥4 template types, ≥1 color-flip, font-size span ≥240 px, ≥2 rhythm switches); (3) write narration chunks; (4) TTS via Volcano 火山引擎 (default: 阿虎对话 `zh_male_ahu_conversation_wvae_bigtts`, with documented backup voices); (5) generate abstract watercolor background with GPT Image 2 (6 themes: tech / personal / reflection / warning / growth / abstract); (6) author HyperFrames CSS/GSAP `index.html` with ≥3 Modern Motion Techniques (kinetic typography, mask reveal, number ticker, etc.); (7) add SFX (tick/chime/bell); (8) lint → inspect → render via HyperFrames CLI; (9) daily-cron upload to YouTube (portrait → Shorts). Triggers: "把这篇文章做成视频" / "做一个解说视频" / "讲解视频" / `/wjs-converting-text-to-video`.
- **README** — added `wjs-converting-text-to-video` to skills table and as new section 2 "文章转视频 / Article to Video"; renumbered subsequent sections 2–7 → 3–8; added article-to-video entry in the 典型工作流串接 pipeline diagrams.

