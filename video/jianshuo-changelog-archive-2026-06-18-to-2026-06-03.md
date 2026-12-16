# jianshuo claude-skills changelog archive — 2026-06-18 to 2026-06-03

Verbatim dated entries (11 dates, newest first) from the archive indexed by
`jianshuo_claude-skills-changelog-archive.md`.
Mining-voicedrop and never-delete R2 rule, WeChat privacy and title gates, TestFlight skill, related-reading and permalink backfill, X follower experiment state, cleaning-spam, WeChat formatting rules, polishing-x-engagement, Hugo publishing and looping-feedback.
Entries record the state on their date; superseded designs stand as history.
For current final form read `jianshuo_claude-skills/CHANGELOG.md`.

---

## [2026-06-18]

### Added

- **`wjs-mining-voicedrop`** — new skill: closes the VoiceDrop loop on the Mac side. The VoiceDrop iOS app records a voice memo the moment you start speaking and uploads it to R2 as soon as you stop; this skill pulls every unprocessed `VoiceDrop-*.m4a` from the R2 inbox at `jianshuo.dev/files`, transcribes each one via `wjs-transcribing-audio` (Chinese: Volcano/豆包 ASR with AI typo correction), and passes the resulting SRT to `wjs-mining-articles` to produce WeChat public-account article drafts. The only new code is `scripts/voicedrop-inbox.sh` (`list` / `download` / `delete`, credentials read from `~/code/.env` at runtime and never written to code); everything else delegates to existing skills. Safety rule: R2 deletion only happens after a fully successful run (download to archive → transcribe → mine → user confirms at least one draft); on any failure — or if the user doesn't pick a topic — the file stays in the inbox for the next run. Short/zero-length files are detected via `ffprobe` and skipped without deletion. Triggers: `处理 VoiceDrop 录音` / `把新录音挖成文章` / `口述备忘变文章` / `处理一下我的录音` / `/wjs-mining-voicedrop`.
- **README** — added `wjs-mining-voicedrop` to the skills summary table and as a new subsection in section 1 "公众号 / WeChat".

### Changed

- **`wjs-publishing-wechat`** — two new mandatory workflow gates added (iterative updates across 7 commits):
  - **Step 1.5: 隐私扫描 (privacy scan)** — a hard gate inserted between polishing (Step 1) and title generation (Step 2): Claude scans every sentence for personal information — specific names, restaurant/venue names, precise locations/addresses, phone numbers, email addresses, WeChat IDs — and redacts or generalises any it finds before text is finalised. Uncertain items are surfaced to the user rather than silently deleted. Result is always reported: "隐私扫描：无" when nothing is found, otherwise each hit is added to the change log tagged "隐私". Detailed redaction rules and substitution examples live in `STYLE.md` section 10 (城市-level place names are kept; exact addresses and venue names are not).
  - **Step 5.5: 发布前选标题 (title selection gate)** — a hard gate inserted between file-pack creation (Step 5) and `upload-draft.sh` (Step 6): Claude must stop and present four title candidates — A (the current `meta.json` title, so "keep as-is" is explicit) plus B/C/D (three punchier alternatives grounded in real facts, concrete numbers, or counter-intuitive contrasts — never clickbait or marketing copy) — and wait for the user to pick one before uploading. The selected title is written back to `meta.json`; cover image is not regenerated unless the user asks.
  - Both gates appear as new items in the skill's Done Criteria checklist.

## [2026-06-17]

### Added

- **`wjs-publishing-testflight`** — new skill: sets up fastlane + GitHub Actions CI/CD for any iOS project, using the Cathier project as the reference implementation. Every push to `main` triggers a build on `macos-15` (Xcode 26.2): queries App Store Connect for the latest build number, increments it, runs `match` in readonly mode for code signing, builds an `app-store` IPA, and uploads to TestFlight. Auto-release logic fires on every 10th build (`build_num % 10 == 0`), bumping the minor marketing version and submitting to App Store review automatically; the developer can also trigger a release manually by changing `MARKETING_VERSION` in `pbxproj` and pushing. Ships three lanes (`beta`, `bump`, `release`), a complete `Appfile` / `Matchfile` / `Fastfile` / `Gemfile`, a ready-to-paste `build.yml` GitHub Actions workflow, and a step-by-step secrets setup guide. Triggers: `testflight` / `fastlane` / `自动构建` / `CI TestFlight` / `/wjs-publishing-testflight`.
- **README** — added `wjs-publishing-testflight` to the skills summary table and as new section 13 "iOS 持续集成 / iOS CI".

### Changed

- **`wjs-publishing-wechat` (`scripts/build-recent-articles.py`)**: The end-of-article related-reading block is now randomly shuffled (was newest-first), so every past article gets equal exposure rather than always surfacing the same recent ones. The section heading was also renamed from "最近文章" to "扩展阅读" to better reflect its purpose as a discovery aid rather than a chronological feed.
- **`wjs-publishing-wechat` (`scripts/upload-draft.sh`)**: Added a fixed Tokyo VPS proxy (`66.42.45.128:8888`) as the HTTPS/HTTP proxy for all outbound API traffic. This keeps the WeChat API exit IP stable and whitelisted, preventing intermittent `40164` (IP not in whitelist) errors that occurred when the local machine's IP changed.

## [2026-06-15]

### Changed

- **`wjs-publishing-wechat` — auto-injected "最近文章" link list**: `upload-draft.sh` now automatically appends a list of recently published articles to the end of each new post. Links use WeChat's native `mp_article_text_link` format (`data-linktype="2"`) so they are clickable in-app. The feature is driven by a new `scripts/build-recent-articles.py` helper that reads `publish.json` permalink ledgers from sibling article folders and writes an idempotent `<!--RECENT_ARTICLES_START/END-->` block into `article.md`. Defaults to 5 links; controlled by `WECHAT_RECENT_COUNT=N`. Disable with `WECHAT_PUBLISH_NO_RECENT=1`.
- **`wjs-publishing-wechat` — new `scripts/backfill-permalinks.py`**: One-time maintenance script that pulls the full published-article list from the WeChat MP web backend (`appmsgpublish` API, gated by browser session cookie) and backfills `permalink` + `published_at` into each local `publish.json` by exact title match. Auth via `WECHAT_MP_COOKIE`/`WECHAT_MP_TOKEN`/`WECHAT_MP_FAKEID` env vars or a session file at `~/.config/wjs-wechat/mp-session.env`. When credentials are configured, `upload-draft.sh` also calls this on each publish run to keep the ledger current. Supports `--dry-run`.
- **`wjs-publishing-wechat` (`scripts/gen-illustration.sh`)**: Removed the fixed center-crop to 1024×576 (16:9). The script now only resamples to 1024 px wide (proportional) and lets the model pick the aspect ratio that fits the content (3:2 / 4:3 for two-column comparisons, wide strip for single-row flows, portrait for deep hierarchies). This fixes labels being clipped at the top and bottom of tall illustrations.

## [2026-06-13]

### Changed

- **`wjs-x-increasing-follower`** — daily analytics ingested covering 2026-05-28 through 2026-06-12 (16 new days added to `state/daily.jsonl`). Experiment #1 (Bio 重写: 身份锚+硬证明+关注CTA) formally settled as **kept**: clean-traffic-day analysis (excluding the 2026-05-27 viral outlier and the 2026-05-23–26 impressions spike that inflated the baseline) shows conversion holding healthy at 36–48% on normal days, making the earlier -17% signal an artefact of baseline contamination rather than a real regression. Experiment #4 (置顶一条最强 thread) activated with an 8-day measurement window. `SCOREBOARD.md` regenerated: latest 7-day median conversion ratio 0.274, 90-day 0.333.

## [2026-06-10]

### Added

- **`wjs-cleaning-spam`** — new skill: cleans up 同城引流 spam replies (emoji-chain drain-account type) from 王建硕's X/Twitter posts. Because the X API block endpoint was removed (v2 returns code 34), the only programmatic weapons are **hide reply** (removes the reply from the thread for all non-author viewers) and **mute account** (suppresses future notifications). Workflow: (1) dry-run — outputs `flagged` and `borderline` JSON lists; (2) Claude manually reviews borderline entries to distinguish real comments from spam variants hiding invisible Unicode characters (U+034F, zero-width chars); (3) apply — hides + mutes the final confirmed set. State is stored in `state/cleaned.jsonl` so reruns are idempotent and rate-limit pauses (≈50 hides per 15 min) resume automatically. Covers the past 7 days only (X recent-search window limit). Ships a `scripts/clean_spam.py` with `--apply` and `--ids` flags. Triggers: `把这些spam删掉` / `清理X垃圾回复` / `推文下面好多引流号` / `clean spam replies` / `/wjs-cleaning-spam`.
- **README** — added `wjs-cleaning-spam` to the skills summary table and as a new subsection in section 10 "X 增长 / X Growth".

## [2026-06-09]

### Changed

- **`wjs-publishing-wechat` (STYLE.md)** — added three new formatting rules: (1) technical expressions and pseudocode (non-command forms such as `输出 = 函数（输入）` or `while true`) must use inline `` `code` `` — triple-backtick single-line wraps are explicitly banned because `md2wechat` renders them as empty `<code></code>` and the content is lost; (2) two or more parallel rhetorical questions inside a paragraph (e.g. "有什么工具？有什么 skill？") should be split into a `- ` bullet list, one question per item; (3) a rhetorical lead-in sentence that opens a new section (e.g. "那 Harness 是什么？") should stand alone as its own paragraph and be wrapped in `**bold**` to give readers a visible structural cue.

## [2026-06-08]

### Changed

- **`wjs-publishing-wechat` (scripts/gen-illustration.sh)** — illustration output is now always post-processed to a fixed 1024×576 (16:9) size: the image is first resampled to 1024 px wide (proportional), then center-cropped to 576 px tall. Previously the aspect ratio was model-chosen; now it is consistently 16:9.
- **`wjs-publishing-wechat` (STYLE.md)** — added a formatting rule for ordered lists with 10 or more items: use `<p>N. 内容</p>` instead of `<ol>`, because WeChat renders `<ol>` via CSS counters that only show single digits (10 appears as 0).

## [2026-06-07]

### Changed

- **`wjs-publishing-wechat` (STYLE.md)** — replaced the `**加粗**` (bold + red) emphasis convention with plain inline red: key conclusions and concept words are now marked with `<span style="color:#c0392b;">…</span>` (colour only, no bold). The section heading was renamed from "加粗加红" to "标红" to match. The 2–4 highlights-per-article rule and placement guidance (key conclusions, core concepts — not whole paragraphs or headings) are unchanged.

## [2026-06-05]

### Added

- **`wjs-polishing-x-engagement`** — new skill: rewrites a plain Chinese tweet into 2–3 high-engagement versions, each built on two building blocks — a **verified real fact** (looked up live via `web_search`, never fabricated) + an **engagement hook** (leaves a gap readers instinctively want to fill). Five hook types in the rotation: historical-pattern extrapolation (strongest), question, fill-in-the-blank, counter-intuitive reveal, and binary-choice. Style rules are strict: short, plain, conversational — no literary flourish, no filler adjectives. Every output includes a fact source line for the user to verify before posting; when a strong archival image exists `image_search` surfaces it. Triggers: `润色这条推` / `改写这条推文` / `让它更有互动` / `帮我把这条发得更好` / `/wjs-polishing-x-engagement`.
- **README** — added `wjs-polishing-x-engagement` to the skills summary table and as a new subsection in section 10 "X 增长 / X Growth".

## [2026-06-04]

### Added

- **`wjs-publishing-hugo`** — new skill: conversational Hugo blog backend. No CMS, no `/admin` page — tell Claude what to post and it edits `content/`, adds images, commits, pushes, and auto-deploys via the repo's existing CI. Ships `scripts/new-post.py` (generates correct front matter with timezone-aware dates, URL, and categories), `scripts/categories.sh` (lists existing categories to avoid duplicates and supports bulk rename/merge), `scripts/add-image.py` (places images under `static/uploads/<year>/`, auto-resizes above 2000 px), and `scripts/publish.sh`. Adapts to any Hugo repo's existing front matter conventions — reads a sample post before writing. Triggers: `发一篇博客` / `给 Hugo 加文章` / `博客后台` / `/wjs-publishing-hugo`.
- **`wjs-looping-feedback`** — new skill: installs a self-driving feedback loop into any website repo using only the repo owner's own GitHub Actions and auth (Pro/Max OAuth token or `ANTHROPIC_API_KEY` — no hosted service, no extra billing). A floating "提个建议" button lets allowlisted visitors submit suggestions as prefilled GitHub Issues; the `feedback.yml` workflow gates on the allowlist, invokes Claude Code to make the requested change per `.feedback/INSTRUCTIONS.md`, auto-commits to `main`, updates a `/_feedback` dashboard with every suggestion and its commit, and closes the issue. One-click revert via a `revert: #N` issue. Supports Hugo, Next.js, Astro, and static sites. Includes a note on the GitHub Pages `workflow_run` bridge needed when the deploy itself is a GitHub Actions workflow. Triggers: `给网站加个反馈对话框` / `提一句话就自动改网站` / `feedback loop` / `/wjs-looping-feedback`.
- **README** — added `wjs-publishing-hugo` and `wjs-looping-feedback` to the skills summary table; added dedicated sections (section 11 expanded to cover both Hugo blog skills, new section 12 for the feedback loop skill); section 11 renamed from "博客迁移 / Blog Migration" to "Hugo 博客 / Hugo Blog".

### Changed

- **`wjs-converting-wp-to-hugo`** — iterative refinements to the WordPress → Hugo migration pipeline (2 commits).

## [2026-06-03]

### Changed

- **`wjs-publishing-wechat`** — major structural refactor across 19 commits: (1) a new **`STYLE.md`** file extracted as the dedicated style-authority document for 王建硕's WeChat writing voice — covers the first principle (light polish, <5% edits), voice DNA (assertive conclusions, oral register preserved, AI referred to as "他" not "它", human-subject sentence preference), length constraints (800–1000 characters default, hard cap 1500), bold-red rules (2–4 `**...**` per article on key conclusions and concepts, never on whole paragraphs or headings), full typography guide (盘古之白, raw-HTML blockquote, fenced code blocks), paragraph-break rules, title/summary guidelines, and a 10-row "never do" red-line checklist; (2) **SKILL.md** restructured to focus exclusively on workflow and mechanism (scripts, image generation, HTML conversion, publishing steps) — all style decisions now delegate to STYLE.md, which wins in any conflict; (3) new **`scripts/open-draft-edit.sh`** script for opening a WeChat draft directly for editing; (4) iterative updates to `scripts/upload-draft.sh` and `scripts/publish.sh`; (5) skill-level README.md rewritten in Chinese.

