# jianshuo claude-skills changelog archive — 2026-10-30 to 2026-10-15

Verbatim dated entries (7 dates, newest first) from the archive indexed by
`jianshuo_claude-skills-changelog-archive.md`.
Researching-company and trading-diary added; motion book launched 2026-10-25 and refined (subtitles, MP4 cover and chapter splits, gateway limits, HTML optimisation, USAGE.tsv); fetching-movie added.
Entries record the state on their date; superseded designs stand as history.
For current final form read `jianshuo_claude-skills/CHANGELOG.md`.

---

## [2026-10-30]

### Added

- **`wjs-researching-company`** — new skill: researches a listed company end-to-end and turns it into a VoiceDrop book. Three parallel data-collection agents (Unusual Whales for price/options/flow/shorts/insiders/news, ZeroHedge for coverage and sell-side commentary, and a fundamentals/news agent for earnings, guidance, and events), plus a local Futu OpenD snapshot for real-time quotes and options chains. A three-round bull-vs-bear debate follows: independent bull and bear agents each see only the other's finished arguments (not their reasoning), then an independent judge agent delivers a verdict with a four-window prediction table (1 week / 1 month / 3 months / 12 months — direction, price range, probability, confidence, and a falsification signal for each). The judge's predictions are appended to a local `predictions.tsv` for future calibration. The book is then written as a 6-chapter 科普 essay (chapter 1: what happened today; 2: company history and business; 3: market votes with money; 4: the bull case; 5: the bear case; 6: verdict — up or down, how sure, why) and published straight to `voicedrop.cn/books` via `build.mjs` — the text is exactly what the skill wrote; the cloud AI rewrite path (`write_book` MCP) is explicitly not used. Triggers: `研究一下 INTC` / `研究清楚这家公司` / `多空辩论` / `做一本公司研究书` / `/wjs-researching-company <ticker>`.

### Changed

- **`wjs-voicedrop-creating-motion-book`** — two new art style kits and `run_book.sh` engine-routing improvements:
  - **2 new art style kits**: `bauhaus` (Bauhaus-school geometric constructivism — primary colours, bold typography, flat shapes) and `kirby` (Jack Kirby–inspired comic-book energy: thick ink outlines, dynamic Kirby krackle, bold panel composition). Each ships as `lib.js` + `kit.json` and was harvested back from the Tokyo VPS into the repo.
  - **Art style assignments recorded** (2026-10-30): `home-inventory` → bauhaus, `market-oracle` → kirby. The kit library now totals **10 styles**: `kurzgesagt`, `banknote`, `flat2026`, `8bit`, `constructivism`, `ink`, `kusama`, `rickmorty`, `bauhaus`, `kirby`.
  - **`cloud/run_book.sh` improvements** (several commits): refined headless-session resume logic and lease-request handling for the Tokyo VPS one-shot render path.
- **`wjs-trading-diary`** — SKILL.md fully fleshed out (previously a stub); now documents all three operating modes (pre-trade, post-trade/account check, post-loss reflection), the append-only log discipline with `git diff --numstat` verification, the Futu OpenD API query path for fills and fees, the σ-based portfolio drift check, and the LESSONS.md rule format. Marketplace entry updated to reflect the full trigger list.

### Changed (docs)

- **README** — added `wjs-researching-company` to the skills summary table and as a new subsection in section 8 "项目体检 / 反思 / 自我维护"; updated the `wjs-voicedrop-creating-motion-book` entry to reflect the full 10-kit art style library (bauhaus and kirby added).

## [2026-10-29]

### Added

- **`wjs-trading-diary`** — new skill: a personal investment trading diary for 王建硕. Three modes — pre-trade (reads back past LESSONS.md entries and the portfolio's iron rules, calling out any violation; only proceeds after the trader explicitly confirms with a reason), post-trade / account check (pulls fills and fees from the Futu OpenD API at `127.0.0.1:11111` when available; falls back to screenshot extraction; reconciles plan vs. fill, explains portfolio drift in σ terms, and checks whether the core position has deviated ≥ 5 percentage points from target), and post-loss reflection (runs `wjs-eating-and-growing`'s five steps, then distils the outcome into a single numbered investment rule). Two append-only log files: `LOG.md` (facts: date, ticker, shares, price, fee, rationale, mood) and `LESSONS.md` (one rule per L-NNN entry). The append-only constraint is strict: after every write the skill verifies `git diff --numstat` shows zero deleted lines. Private amounts and positions are written only to the local memory repo and never to this public SKILL.md. Triggers: `下单前` / `下单后` / `成交了` / `账户体检` / `亏了` / `赚了` / `投资复盘` / `记一笔投资` / `交易日记` / `/wjs-trading-diary`.

### Changed

- **`wjs-voicedrop-creating-motion-book`** — five new art style kits and engine-router improvements:
  - **5 new art style kits**: `8bit` (pixel-art / retro gaming aesthetic), `constructivism` (Soviet constructivist poster design — bold geometry, limited palette, strong typography), `ink` (Chinese ink-wash painting, bundled with NotoSerifSC-Black and NotoSerifSC-Regular woff fonts), `kusama` (Yayoi Kusama–inspired dot-pattern and vivid colour fields), `rickmorty` (Rick and Morty cartoon style). Each kit ships as `lib.js` + `kit.json`.
  - **Art style assignments recorded** (2026-10-28/29): `dudu-koala-quarrel` → flat2026, `comfort` → rickmorty, `attention-body` → kusama, `girl-talk-boy-talk` → constructivism, `russia-two-wars` → constructivism, `inside-terminal` → 8bit, `msft-goog-earnings` → ink.
  - **Engine-router update** (`cloud/run_book.sh`): the lease request now lists both `claude` and `kimi` as accepted engines; the lease response now carries the assigned engine name and earliest-resume ETA; `lease_done()` reports the actual engine used (`$ENG`) rather than hard-coding `"claude"`.

## [2026-10-28]

### Changed

- **`wjs-voicedrop-creating-motion-book`** — art style library significantly expanded; HTML delivery optimised:
  - **6 new art style kits**: `egypt`, `gothic`, `greek`, `hopper`, `matisse`, `pop` — each a self-contained Canvas animation library (`lib.js` + `kit.json`) that can be scored and selected alongside the existing `kurzgesagt` and `banknote` kits. Style fit-gap scoring works the same way; the new kits widen the palette for books whose aesthetic doesn't suit the two originals.
  - **Art style usage log**: new `kits/USAGE.tsv` records which style each book was assigned (date, slug, kit name), making it easy to spot kit distribution and avoid over-using any one style.
  - **HTML build optimisation** (step 9): `build_html.mjs` now automatically runs a new `scripts/optimize_html.mjs` at the end of every build. It bundles all JS into a single file, trims the icon font to only the glyphs used in the book (output as woff2), and injects `<link rel="preload">` headers — reducing cold-start load time from 10 s+ to the 3 s range.
  - **Player republish script**: new `scripts/republish_player.mjs <slug>` lets you push a refreshed `player/template.html` (or updated bundle/fonts) to an already-published book without re-rendering any animation frames — only the entry page, JS bundle, and font files are replaced.
  - **Player template rework**: `player/template.html` revised to match the new optimised build pipeline.
  - **Production art style assignments recorded** (2026-10-27/28): `innovative-drugs` → gothic, `quant-fund` → pop, `ruozhe-siwei` → hopper, `spacex-s1` → greek, `parent-child-meaning` → egypt, `run-long` → matisse, `acupuncture` → flat2026.

## [2026-10-27]

### Changed

- **`wjs-voicedrop-creating-motion-book`** — subtitle generation improvements in `narrate.mjs` (several commits, iterative refinement):
  - **Subtitle text source**: subtitles now use the audiobook original reading text (`<stem>.txt`) as their source, with ASR providing only sentence-level timestamps. When the source text cannot be reliably aligned to the audio, the skill falls back to the ASR-transcribed text. This produces subtitle lines that match the actual 听书 script rather than the noisier ASR output.
  - **Punctuation handling rule** (final after several iterations): unpaired punctuation (full-width and half-width — `。、！？…—` etc.) is replaced with a space; paired quotes and brackets (`「」『』""''()`) are kept as-is; no punctuation is left at a line ending (except closing `」` / `』`); opening quotes, opening brackets, and arrows are pushed to the start of the next line rather than left stranded at the end of the previous one.

## [2026-10-26]

### Changed

- **`wjs-voicedrop-creating-motion-book`** — MP4 rendering improvements and online gateway updates following the first full production run:
  - **Auto cover title card**: `render_chunks.mjs` now automatically invokes the new `add_cover.mjs` script after render completes, prepending a 1-second book-cover title frame to the full-book MP4 and embedding it as cover thumbnail metadata. Pass `--no-cover` to skip; the script is idempotent (won't double-add).
  - **Per-chapter MP4 splits**: new `split_chapters.mjs` script splits the finished full-book MP4 into individual chapter files under `成片/分章/NN_章名.mp4`, reusing already-rendered segment video and re-cutting the audiobook audio track — no re-render needed. Chapter splits omit the cover title card by default; pass `--cover` to include it.
  - **Online gateway limits raised**: concurrent builds raised from 1 to 2, daily cap from 2 to 5 per 24 hours, now configurable via `VIDEO_MAX_CONCURRENT` / `VIDEO_MAX_PER_DAY` environment variables in `/opt/claude-agent/.env` (code built-in defaults remain 1 / 2 until the new config is deployed).
  - **Kit and reference updates**: `kits/kurzgesagt/lib.js` and `kits/banknote/lib.js` refined; `references/踩坑.md` updated with production lessons from the 2026-10-25 first full VPS run.

## [2026-10-25]

### Added

- **`wjs-voicedrop-creating-motion-book`** — new skill (renamed and significantly expanded from `wjs-creating-motion-book`): turns a whole VoiceDrop 书架 book into a chaptered explainer animation. Narration comes directly from the book's own audiobook mp3 (书架「听本章」) — no new TTS spending, no new script writing; ASR provides the sentence-level timestamps that drive every scene cut. Default output is a vertical 1080×1920@30 (视频号 9:16) HTML player; MP4 rendering is optional and macOS-only. The 10-step pipeline covers: fetching book metadata and chapter list from VoiceDrop MCP → art-style selection (scoring candidates on 7 dimensions, reusing kit library `kurzgesagt` / `banknote` where fit-gap ≤ 2) → project scaffolding (`new_book.mjs`) → audiobook fetch + ASR (`narrate.mjs`) → parallel chapter animation agents → final assembly (`assemble.mjs`) → mandatory smoke check (`smoke.mjs`, zero-pixel, ~15s on Mac / ~2 min on VPS) → review agent → QA (`qa_batches.mjs`, `framing_sheet.mjs`) → HTML build (`build_html.mjs`) and optional MP4 chunked render (`render_chunks.mjs`). Headless cloud path: `bash cloud/run_book.sh <slug>` spins up a Tokyo Vultr `vhp-8c-16gb-amd` ($0.132/hr), runs the full pipeline via `claude -p`, publishes to `voicedrop.cn/books/<slug>/video/`, then destroys the machine (a `reaper.sh` cron force-destroys any motion-book machine open > 6 hours). A public web entry point (`lab.jianshuo.dev/api/video-book?slug=`) auto-triggers on first visit and returns status on subsequent checks; bookshelf gate limits to one concurrent build and at most 2 per day. The `--continue` recovery path lets a resumed session pick up half-finished work on a new machine. Key constraint for headless mode: sub-agents must all be launched in the same message as foreground agents (no background agents, no "wait for notification" turns) — `claude -p` kills the process on turn end.

### Removed

- **`wjs-creating-motion-book`** — deleted; the skill has been renamed to `wjs-voicedrop-creating-motion-book` (see Added above) and the marketplace entry updated accordingly.

### Changed

- **README** — added `wjs-voicedrop-creating-motion-book` to the skills summary table and as a new subsection at the end of section 2 "Article to Video"; removed the deleted `wjs-creating-motion-book` entry.

## [2026-10-15]

### Added

- **`wjs-fetching-movie`** — new skill: turns a movie list into Relisten-ready HEVC mp4 files filed under `~/Movies/Relisten/`. For each film the skill confirms the IMDb identity, finds a legal source (in order: a DRM-free file the user already owns on this Mac → Internet Archive public-domain / openly-licensed copies → official free full-length uploads on YouTube/similar platforms via `yt-dlp`), fetches English and Chinese subtitles (first from the source itself, then OpenSubtitles hash-matched, then Whisper-transcribed + translated as a fallback), and repackages with `hevc_videotoolbox` (`-q:v 55`, `hvc1` tag, AAC 128k stereo downmix, `+faststart`) targeting ~1–2 GB per 90-minute film. Two embedded subtitle tracks are labelled `eng`/English (default) and `chi`/中文 so Relisten can display them. An automatic QA pass (`ffprobe` track-language check + 3-point subtitle/audio alignment spot-check) runs before delivery. Companion scripts: `ia_search.py` (Internet Archive discovery), `opensubs.py` (OpenSubtitles API with moviehash precision), `pack.sh` (encode + mux). Hard-coded legal boundary: torrents, magnet links, link-aggregator sites, and DRM-bypass (Apple TV / Netflix purchases) are explicitly off-limits; if no legal downloadable source exists the skill reports why and suggests legitimate purchase/rip paths. Triggers: `找电影` / `下载这几部电影` / `给 relisten 准备片子` / `电影列表` / `/wjs-fetching-movie`.
- **README** — added `wjs-fetching-movie` to the skills summary table and as a new subsection under section 7 "英语教学 / English Teaching".

