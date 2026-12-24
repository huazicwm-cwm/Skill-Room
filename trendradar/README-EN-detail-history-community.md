# TrendRadar README (English) — history & community

Acknowledgments, sponsors, community contacts, SanFrame, and the changelog through **v6.13.0 / mcp-v5.0.0 (2026-12-18)**. Curated companion to `README-EN.md` in this directory; open the main file first — it wins for current defaults and breaking changes. The full historical changelog and early-supporter table are archived verbatim in the detail files listed at the end.

Sibling detail: [Quick Start / features / deployment / channels](README-EN-detail-features-deployment-channels.md) · [Configuration](README-EN-detail-configuration.md) · [AI analysis / MCP clients / related projects](README-EN-detail-mcp-related.md)

<a name="-support-project"></a>
<a name="community"></a>

## Community & support

- **GitHub Issues** for specific technical problems; include screenshots and error logs so the problem can be located quickly.
- **WeChat Official Account** (“Silicon-based Tea Room”, `_image/weixin.png`): comment under the relevant article; if asking in the background, liking/recommending the article first is the author's preferred icebreaker. The illustrated MCP deployment tutorial is there — reply "mcp" to get it.
- **QQ group 1007671021** (`_image/qq-group.png`).
- This is open-source sharing, not a commercial product: treat the author as a friend, not customer service.
- **Sponsors:** [sponsorship and partnership details](https://trendradar.sandev.cc/en/sponsors/). The "One-Yuan Appreciation" channel reopened with v5.0.0 to cover API costs; financial supporters are thanked in the archive.
- **Attribution:** if you use the core code or draw on its logic, the author asks you to credit the source and link the repository in your README or documentation.

## Acknowledgments

- **Data:** hotlist data comes from the [newsnow](https://github.com/ourongxing/newsnow) API. Its author raised no server-pressure concerns, but that rests on goodwill — star the project, and control crawl frequency reasonably in Docker instead of being greedy.
- **Infrastructure:** GitHub's free infrastructure makes one-click fork deployment possible.
- **Promotion** (chronological): [Appinn (小众软件)](https://mp.weixin.qq.com/s/fvutkJ_NPUelSW9OGK39aA), [LinuxDo](https://linux.do/), [Ruan Yifeng's Weekly](https://github.com/ruanyf/weekly).
- **Early supporters:** 73+ "Angel Round" supporters are recorded in the archive. The list was kept manually, may omit people unintentionally, and is no longer maintained.

## SanFrame, by the creator of TrendRadar

[SanFrame](https://ocr.sandev.cc/en/) is a workspace for your clipboard and files: drag screenshots, copied text, and files together to group them into notes, boards, or plans, revisit linked images, and archive in one click. AI assistance and device transfers are optional. Windows / macOS, all features free, no account required, [zero telemetry](https://ocr.sandev.cc/en/privacy/). Banner: `_image/banner-sanframe.webp`.

## 📝 Changelog

Latest upstream: [original repository changelog](https://github.com/sansan0/TrendRadar?tab=readme-ov-file#-changelog).

### 2026-12-18 — v6.13.0

- **Visual editor** in eight interface languages. Guided mode walks through sources and filters; Pro mode edits seven files with source and form views side by side. Preview reports, review changes, or restore earlier settings before exporting.
- **DeepSeek Flash** defaults to `deepseek/deepseek-flash`; existing `deepseek/deepseek-v4-flash` configurations still work unchanged.
- **AI analysis** uses LiteLLM 1.114.1, handles temperature separately for primary and fallback models, and fixes a Windows tokenizer checksum failure caused by line endings.
- **Local configuration** loads the project's `.env` at startup and during `--doctor`; existing environment variables take precedence. News queries no longer wait for the model library to load.

### 2026-12-18 — mcp-v5.0.0

> **Breaking change for remote HTTP clients.** The default HTTP bind address changed from `0.0.0.0` to `127.0.0.1` for the command line and both startup scripts (`start-http.bat`, `start-http.sh`). To connect from another machine, use an [HTTPS reverse proxy](README-EN-detail-mcp-related.md#https-reverse-proxy) or an [SSH tunnel](README-EN-detail-mcp-related.md#ssh-tunnel). Local and stdio clients need no changes.

- **Remote authentication** is optional: set `MCP_HTTP_TOKEN` to require a Bearer token on every request; empty disables it. Before exposing the HTTPS proxy, verify a request without a token returns `401`.
- **Docker Compose** applies `MCP_PORT` only to the host; the container still listens on `3333`. Update both the Compose file and the MCP image to use token authentication.
- **Client connections** respect the options passed to `trendradar-mcp`; the handshake reports the TrendRadar MCP version, and the startup log lists FastMCP 4.2.10 separately.

### Breaking changes worth knowing when upgrading old installs

| Version | Break |
|---|---|
| v6.0.0 (2026-02-09) | `config.yaml` 2.0.0; `push_window` / `analysis_window` incompatible — scheduling moved to `timeline.yaml` |
| v5.3.0 (2026-01-19) | LiteLLM migration: `ai.provider` removed (use `model: "provider/model_name"`), `ai.base_url` → `ai.api_base`, `AI_PROVIDER` removed, `AI_BASE_URL` → `AI_API_BASE` |
| mcp-v3.0.0 (2026-01-10) | All tool returns unified to `{success, summary, data, error}` |
| mcp-v2.0.0 (2025-12-30) | TXT storage removed; SQLite only |

One security note from v2.0.4 (2025-08-27) still applies: keep webhooks secret — in GitHub Secrets for fork deployments, never in `config.yaml` — and delete/regenerate any that were exposed.

### History in brief (full text in the archive)

- **v6.12 / mcp-v4.2 (2026-11-21):** third data source — scheduled web search (DeepSeek Search by default) with a relevance/authority/freshness/dedupe funnel, its own report section bypassing keyword and AI filtering, editor and timeline integration; minimalist HTML report with rank-history sparkline popovers; email-safe HTML sanitization (~70% smaller, under Gmail's 102KB clipping limit). MCP gained four web-search tools, DeepSeek Fetch in `read_article`, `config://search-queries`, and `search/{date}.db` sync.
- **v6.11 (2026-10-13):** Chinese/English editor and config templates; optional Cloudflare Pages report deployment; `uv` local deploy; one immediate RSS retry; timestamp, regex-filter, and AI-parameter fixes.
- **v6.10–v6.7 (2026-05-15 to 06-19):** AI translation batching and ordering protection; `expected_domain` link validation and custom `api_url` for self-hosted newsnow (v6.9); HTML metadata, dark-mode auto-adaptation, version-check CDN fallback GitHub → jsDelivr → Cloudflare (v6.8); Markdown export and RSS GUID deduplication, guid before url (v6.7). mcp-v4.0 (2026-02-09) added pushing any AI message to all 9 channels with per-channel format guide and byte-limit batch splitting.
- **v6.6–v6.5 (2026-03-12 to 03-28):** browser HTML report with widescreen, tabs, title search, dark mode, copy, export, and keyboard shortcuts (`W`/`D`/`/`/`?`); AI smart filtering from plain-language `ai_interests.txt` with keyword fallback, per-period filter/interests, AI analysis scope independent of push mode, `config/custom/keyword|ai` tag isolation, `max_news_per_keyword`, period-overlap detection.
- **v6.0 (2026-02-09):** unified scheduling in `timeline.yaml` with five presets (`always_on`, `morning_evening`, `office_hours`, `night_owl`, `custom`, plus user presets), weekday/weekend and cross-midnight periods; visual editor timeline tab with week view; AI prompt v2.0.0; standalone-source AI summaries (`ai_analysis.include_standalone`).
- **v5.x (2026-01-10 to 01-28):** five-section report (trending, RSS, new items, independent display, AI analysis) with sentiment analysis and `only_analysis`/`both` modes (v5.0); AI translation and region order/switches (v5.2); LiteLLM migration with retries and fallback models (v5.3); independent AI analysis mode/window (v5.4); visual config editor (v5.5). MCP mcp-v3.2 (2026-02-02): `read_article`/`read_articles_batch` via Jina Reader.
- **v4.x (2025-12-13 to 2026-01-02):** storage refactor to local SQLite plus S3-compatible remote (e.g. Cloudflare R2) with retention and timezone support (v4.0); RSS/Atom feeds and `output/{type}/{date}.db` (v4.5); `display_mode` keyword/platform (v4.6); keyword `/regex/` syntax with `=> alias` display names (v4.7). MCP: storage sync tools, `aggregate_news`, `compare_periods`, `find_related_news`, unified trending+RSS search.
- **v3.x (2025-10-20 to 12-03):** MCP AI analysis launched (v3.0, independent of push); personal-WeChat push via WeWork app with `markdown`/`text` formats (v3.1); keyword sort priority and `@number` display caps (v3.2); Bark (v3.3) and Slack (v3.4) channels; multi-account push (`;`-separated), `[GLOBAL_FILTER]`, Docker dual-path `index.html`, MCP Docker image `wantcat/trendradar-mcp` on port 3333, built-in web server on port 8080 (v3.5).
- **v2.x (2025-07-17 to 10-15):** `config/config.yaml` + `frequency_words.txt`, `daily`/`current`/`incremental` modes, Docker (v2.0); empty `frequency_words.txt` pushes all news; push time-window control (v2.1, later replaced by `timeline.yaml`); official `wantcat/trendradar` multi-arch image; save-as-image (v2.2); email push with SMTP auto-detection (v2.3); ntfy push (v2.4).
- **v1.x (2025-05-26 to 07-09):** Feishu display work, tap-to-article links, `+required` / `!filter` keyword syntax (2025-06-09), version-update reminder (v1.0), weight ranking (v1.1), Telegram/WeWork/DingTalk multi-channel push (v1.2), split pushes for length limits (v1.3), incremental push (v1.4).

## Detail Files

- `~/workspace/custom-skills/trendradar/README-EN-detail-history-changelog-archive.md` — verbatim archive: full acknowledgments with the early-supporter table (masked names, amounts, dates) and the historical changelog from v6.12.0 / mcp-v4.2.0 back to v4.0.0 (2025-12-13), including superseded per-release upgrade instructions. Open with `muse.read` when an exact old-release note, supporter record, or historical default is needed; do not treat its defaults as current.
- `~/workspace/custom-skills/trendradar/README-EN-detail-history-changelog-archive-early.md` — verbatim historical changelog continued: v3.5.0 (2025-12-03) back to 2025-05-26. Open with `muse.read` for exact notes on releases before v4.0.0.
- `~/workspace/custom-skills/trendradar/README-EN.md` — main English README; current defaults, breaking changes, and local-copy status. Open before relying on anything historical here.
- `~/workspace/custom-skills/trendradar/README-EN-detail-features-deployment-channels.md` — quick start, core features, deployment, push channels. Open for setup or channel questions.
- `~/workspace/custom-skills/trendradar/README-EN-detail-configuration.md` — configuration guide, including Docker deployment. Open for config keys and scheduling.
- `~/workspace/custom-skills/trendradar/README-EN-detail-mcp-related.md` — AI analysis, MCP clients, HTTPS reverse proxy / SSH tunnel, related projects. Open for remote MCP access after the mcp-v5.0.0 bind change.
