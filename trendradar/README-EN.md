# TrendRadar

TrendRadar collects trending news, filters it to the topics you care about, and pushes a report to your phone or email instead of making you scroll every platform. It is lightweight and self-deployable.

- Repository: https://github.com/sansan0/TrendRadar
- Official site: https://trendradar.sandev.cc/en/ · Docs: https://trendradar.sandev.cc/en/docs/quick-start/ · [AI self-hosted sources](https://trendradar.sandev.cc/en/docs/self-hosted-sources/)
- Chinese README: [README.md](README.md)
- Version in this copy: **v6.13.0**, MCP **v5.0.0** (both 2026-12-18). License: **GPL-3.0**.
- Docker images: `wantcat/trendradar` (crawl + push) and `wantcat/trendradar-mcp` (MCP AI analysis, optional).
- Check the [latest official README](https://github.com/sansan0/TrendRadar?tab=readme-ov-file) before a fresh deployment; setup steps change.

**This local copy** (2026-12-22, commit `93c400e`): isolated venv with crawl dependencies only (no fastmcp/litellm/boto3), notifications, AI analysis and translation off, local storage, no webhook, AI key or S3 secret filled in, no port exposed. Run one crawl with `.venv/bin/python -m trendradar`. Full local status is in [来源说明.md](来源说明.md); read it before enabling any paid or outbound feature here.

## What it does

Three data sources feed one report:

1. **Hotlists.** Default 11 platforms: Zhihu, Douyin, Bilibili Hot Search, Wallstreetcn, Tieba, Baidu Hot Search, Yicai, Thepaper, Ifeng, Toutiao, Weibo. Data comes from the [newsnow](https://github.com/ourongxing/newsnow) API; custom platforms can be added in `config/config.yaml` (10–15 core platforms recommended, more causes overload). A platform can set `expected_domain` to discard mismatched links, and `api_url` to use a self-hosted newsnow. Control crawl frequency reasonably; the upstream service runs on goodwill.
2. **RSS/Atom feeds**, configured in `config.yaml`, grouped and keyword-filtered like hotlists, merged into the same push, with a freshness filter (global default, per-feed override).
3. **Scheduled web search** for specific topics (policy, company news, releases). Results get their own section and **bypass keyword and AI filtering**. Topics live in `config/search_queries.txt`; see Web search below. It can run as the only source.

Filtering is either keyword rules (`config/frequency_words.txt`) or **AI smart filtering**: describe interests in plain language in `config/ai_interests.txt`, AI extracts tags, scores headlines, and pushes those at or above `ai_filter.min_score`; on failure it falls back to keywords so delivery never stops. Set `filter.method: keyword` (default) or `ai`; each schedule period can override method and interest/keyword file. Custom files go in `config/custom/keyword/` and `config/custom/ai/` with isolated tags. An empty `frequency_words.txt` pushes all news.

Reports track each item's first/last appearance, rank changes, appearance count, new items (🆕), continuity, and cross-platform spread. A personalized weight (`advanced.weight`: rank 0.6, frequency 0.3, hotness 0.1 by default; must sum to 1.0) reorders everything: raise `rank` for real-time heat, `frequency` for sustained topics.

**Push channels:** WeWork (including a plain-text route to personal WeChat), Feishu, DingTalk, Telegram, Email, ntfy, Bark (iOS, Markdown payload, batched under the 4KB APNs limit), Slack, and a generic webhook (Discord, Matrix, IFTTT, custom services). Most channels support multiple accounts separated by `;` (default cap 3 per channel, `MAX_ACCOUNTS_PER_CHANNEL`); Telegram token/chat-id pairs and ntfy topic/token pairs must stay in matching order, with empty entries allowed for tokenless ntfy topics.

**AI features** share one model config (`ai.api_key` once): analysis push (trend, sentiment, cross-platform correlation, impact; prompt in `config/ai_analysis_prompt.txt`), smart filtering, and translation to any language (`ai_translation.enabled`, `language`, prompt in `config/ai_translation_prompt.txt`, batched automatically). Analysis scope can differ from push scope, and standalone sources can be analyzed without being displayed. Some international RSS content may be refused by models for translation; choose sources accordingly.

The **HTML report** (`index.html` at repo root for GitHub/Cloudflare Pages, `output/index.html` for Docker/local, dated archives under `output/html/`) has minimalist cards, rank-history sparklines, tabs, title search (`/`), copy, dark mode (`D`), widescreen (`W`), and shortcuts (`?`). Email copies are sanitized (scripts and interactive controls stripped, about 70% smaller, under Gmail's 102KB clipping limit) with all sections expanded.

The **visual config editor** (online at https://sansan0.github.io/TrendRadar/) has a Guided mode for sources and filters with change review/restore, and a Pro mode editing all seven files with source and form side by side. Eight interface languages; Chinese and English config templates.

## Push modes and scheduling

`report.mode` in `config/config.yaml`:

| Mode | Pushes | Use when |
|---|---|---|
| `daily` | All matched news of the day, including already pushed | Daily summary |
| `current` | Matches on the current rankings each run | Tracking what is hot now |
| `incremental` | Only newly appeared matches, zero duplication | Monitoring without repeats |

Without remote storage on GitHub Actions (Lite Mode) there is no new-item detection, trend tracking, incremental mode, daily accumulation, or MCP analysis; real-time crawl, filtering, weighting and current-list push still work.

Scheduling is `schedule` in `config.yaml` plus `config/timeline.yaml` (the old `push_window`/`analysis_window` were removed in v6.0.0). Presets: `morning_evening` (new items all day plus 19:00–21:00 summary), `always_on`, `office_hours`, `night_owl` (cross-midnight), `custom`. The shipped config has `schedule.enabled: false` with preset `morning_evening`. Periods can differ by weekday/weekend, cross midnight, dedupe once per period, and independently set filter method, interests, web search, and AI analysis; overlaps are detected. On GitHub Actions, runs can drift ±15 minutes, so make periods at least 2 hours wide; use Docker for precise timing. The Actions cron in `.github/workflows/crawler.yml` is UTC (Beijing time minus 8 hours), hourly by default, and should not run more often than every 30 minutes.

Display is controlled by `report.display_mode` (`keyword` groups by keyword, `platform` by platform), `report.rank_threshold` (default 5, bold at or below), `report.sort_by_position_first` (false: news count first; true: config order first), `report.max_news_per_keyword` (0 = unlimited; a group's `@N` overrides it), and `display.region_order` plus `display.regions` switches. Shipped order: new items, hotlist, RSS, web search, standalone, AI analysis; new items and standalone default off, the rest on. A region shows only if listed in the order and switched on. The **standalone section** shows full hotlists/RSS for named sources unfiltered by keywords (`display.standalone.platforms`, `rss_feeds`, `max_items`), independently of AI standalone analysis.

## Keyword syntax

Groups in `config/frequency_words.txt` are separated by blank lines and counted independently.

| Syntax | Meaning |
|---|---|
| `word` | Normal match, any one in the group |
| `+word` | Required: must also appear |
| `!word` | Filter: exclude if present |
| `@N` | Cap this group's displayed items |
| `[GLOBAL_FILTER]` … `[WORD_GROUPS]` | Words under the first marker are excluded everywhere, highest priority (keep to 5–15) |
| `/pattern/` | Python regex, case-insensitive; `/pattern/i` accepted, flags ignored; invalid regex is treated as a normal word. Works with `+` and `!` |
| `pattern => Alias` | Display name in push/HTML; set it on the group's first word |

Priority: global filter, then group filter, then matching. Start broad, add `+` for scope, then `!` for noise. Regex avoids English substring false hits, e.g. `/\bai\b/ => AI Related` matches standalone AI but not "training".

## Deployment

**Docker (recommended for a server, NAS, or always-on PC):** clone the repo, edit `config/`, put secrets in `docker/.env`, then from `docker/` run `docker compose up -d` (both services), `docker compose up -d trendradar` (push only), or `docker compose up -d trendradar-mcp` (MCP only). Logs: `docker logs -f trendradar`. Inside the container, `python manage.py` offers `status`, `run`, `logs`, `config`, `files`, `start_webserver`/`stop_webserver`/`webserver_status` (report at `http://localhost:8080`, port via `WEBSERVER_PORT`), and `help`. Data persists in `./output`. Local build uses `docker/docker-compose-build.yml`; set `DOCKER_ARCH=arm64` for Apple Silicon/Raspberry Pi. Environment variables override `config.yaml`; restart the container after changing them.

**GitHub Actions:** click **Use this template** (not Fork; forking can break runs, issue #606), add channel secrets under Settings → Secrets and variables → Actions with the exact names below, then test once via Actions → "Hot News Crawler" → Run workflow in your own repo (refresh to see the run; do not test repeatedly). Configure one channel and confirm push works before editing keywords. Actions need a check-in every 7 days (Actions → Check In → Run workflow) or they suspend. Full features need remote S3-compatible storage (Cloudflare R2, OSS, COS): `STORAGE_BACKEND=remote`, `S3_BUCKET_NAME`, `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY`, `S3_ENDPOINT_URL`, optional `S3_REGION` (default `auto`). Enabling R2 requires a payment method for identity verification; the 10GB free tier covers this project. Optionally, three more secrets (`CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`, `CLOUDFLARE_PROJECT_NAME`) auto-deploy the report to Cloudflare Pages; if any is missing that step is skipped. The old Actions auto-storage into the repo is discontinued.

**Local (uv, no Python install needed):** install uv (`curl -LsSf https://astral.sh/uv/install.sh | sh`, or the PowerShell installer on Windows), then `git clone https://github.com/sansan0/TrendRadar.git`, `uv sync`, `uv run python -m trendradar`. Windows and Mac also have `setup-windows.bat` / `setup-windows-en.bat` and `setup-mac.sh`. Edit `config/config.yaml` before running. A project-root `.env` is loaded at startup and by `--doctor`; existing environment variables take precedence.

**Secret names** (GitHub Secrets or `docker/.env`, never in `config.yaml`): `WEWORK_WEBHOOK_URL` (plus `WEWORK_MSG_TYPE=text` for personal WeChat), `FEISHU_WEBHOOK_URL`, `DINGTALK_WEBHOOK_URL`, `TELEGRAM_BOT_TOKEN` + `TELEGRAM_CHAT_ID`, `EMAIL_FROM` + `EMAIL_PASSWORD` + `EMAIL_TO` (optional `EMAIL_SMTP_SERVER`/`EMAIL_SMTP_PORT`; SMTP auto-detected for Gmail, QQ, Outlook, 163/126, Sina, Sohu, 189, Aliyun, Yandex, iCloud; use an authorization/app password, not the account password; all recipients see each other's addresses; email needs `storage.formats.html: true`), `NTFY_TOPIC` (optional `NTFY_SERVER_URL`, `NTFY_TOKEN`; free tier 250 messages/day, the topic name is the password so make it long, random, and non-Chinese), `BARK_URL`, `SLACK_WEBHOOK_URL`, `GENERIC_WEBHOOK_URL` (optional `GENERIC_WEBHOOK_TEMPLATE` JSON with `{title}` and `{content}`, e.g. Discord `{"content": "{content}"}`). Feishu must use a Custom Group Bot; the old BotBuilder was discontinued 2026-06-30, and AI-analysis pushes may occasionally be delayed a few minutes by platform review. DingTalk bots are created on PC only with a custom keyword such as "热点". Step-by-step setup for every channel is in the features/deployment detail file.

**Storage and timezone:** Docker/local keep SQLite under `output/` (`news/`, `rss/`, `search/` databases); Actions use remote storage. Retention defaults to keeping everything; `storage.local.retention_days` / `storage.remote.retention_days` enable cleanup (0 = forever). `app.timezone` defaults to `Asia/Shanghai`.

## AI configuration

Enable analysis push with `AI_ANALYSIS_ENABLED=true` and `AI_API_KEY`; that is the whole setup for the default model. Models use LiteLLM 1.114.1 (`provider/model`, 100+ providers) with retries and ordered fallback:

| Provider | `AI_MODEL` / `ai.model` | Notes |
|---|---|---|
| DeepSeek (default) | `deepseek/deepseek-flash` | Leave `AI_API_BASE` blank for direct access; legacy `deepseek-v4-flash` still works |
| OpenAI | `openai/gpt-4o`, `openai/gpt-4o-mini` | |
| Google Gemini | `gemini/gemini-3.5-flash-lite` | Temperature omitted when unsupported |
| OpenAI-compatible gateway | `openai/<gateway-model-id>` | Set `AI_API_BASE` to the gateway URL |

Optional `ai.*` settings in `config.yaml`: `temperature` (1.0), `max_tokens` (5000; 0 omits the limit), `timeout` (120s; `AI_TIMEOUT` overrides, but the bundled Compose/Actions files do not forward it, so set `ai.timeout` there), `num_retries` (1), `fallback_models` ([]). A fallback from another provider does not inherit the primary key, base URL, or headers; give it its own credentials in the process environment. Push can be original content only, AI analysis only (`only_analysis`), or both. Analysis mode is `follow_report`, `daily`, `current`, or `incremental`, with its own time window and daily cap.

## Web search

Uses the DeepSeek Web Search API by default and reuses a DeepSeek `AI_API_KEY`; or set `WEB_SEARCH_API_KEY` / `DEEPSEEK_API_KEY`, or `web_search.providers.deepseek.api_key`. Topics in `config/search_queries.txt` are separated by blank lines, with an optional `[GLOBAL_FILTER]` block, `[SEARCH_TOPICS]` marker, and `[Topic Name]` titles. Modifiers: `site:domain`, `-site:domain`, `!word`, `@N` item cap, `~Nd` freshness (`~0d` unlimited).

```yaml
web_search:
  enabled: true            # or WEB_SEARCH_ENABLED=true
  provider: "deepseek"
  query_mode: "direct"     # smart = AI distills plain-language prompts, cached daily
  fetch_count: 20          # wide recall per query
  max_items_per_topic: 8
  min_score: 0.45          # relevance threshold 0-1
  min_authority: 0         # -1 any, 0 normal, 3 authoritative, 4 official
  freshness_days: 7
  dedup_days: 7            # no repeat URL within this window
```

Toggle per period with `search: true/false` in `timeline.yaml`; keep `ai_analysis.include_web_search: true` for the "Web Search Topic Insights" analysis section.

## MCP analysis

The MCP server (31 tools, 5 config resources) lets an MCP client query and analyze accumulated data in natural language: latest/by-date news, trending topics, search across hotlist/RSS/web-search history, topic trend, data insights, sentiment, related news, summaries, article reading (`read_article`, batch up to 5, via Jina or DeepSeek Fetch), live web search, channel format guide and push-to-all-channels, storage sync/status, version check, and crawl triggering. Tool results use a `{success, summary, data, error}` shape. Hotlist/RSS queries read local `output/` data only; bundled test data covers 2025-12-21 to 2025-12-27, so deploy and accumulate at least a day for current answers. Live search and article fetch need a DeepSeek key.

**Stdio (recommended):** point the client at `uv --directory /path/to/TrendRadar run python -m mcp_server.server` (Windows paths need doubled backslashes; restart the client after saving). Cherry Studio has a GUI flow in [README-Cherry-Studio.md](README-Cherry-Studio.md); conversation examples are in [README-MCP-FAQ-EN.md](README-MCP-FAQ-EN.md).

**HTTP:** `start-http.bat` / `./start-http.sh` or `uv run trendradar-mcp --transport http` listen on `http://127.0.0.1:3333/mcp`. Since mcp-v5.0.0 the default bind is loopback, not `0.0.0.0`; `--host 0.0.0.0` opts back in. In Compose, `MCP_PORT` changes only the host port; the container still listens on 3333, published on `127.0.0.1` by default. The server is FastMCP 4.2.10 and respects the CLI options passed to `trendradar-mcp`.

**Remote access:** either an HTTPS reverse proxy or an SSH tunnel; do not expose port 3333 directly. For the proxy, set `MCP_HTTP_TOKEN` to a random secret (`python -c "import secrets; print(secrets.token_urlsafe(32))"`, kept out of source control and URLs; empty disables auth), recreate the service, and verify an unauthenticated `curl -i http://127.0.0.1:3333/mcp` returns `401` with `WWW-Authenticate: Bearer` before exposing it. Nginx must forward `Authorization`, disable buffering, and allow long reads (`proxy_read_timeout 3600s`). Clients send `Authorization: Bearer <token>` on every request. For a tunnel, keep MCP on loopback with no public proxy and run `ssh -N -L 127.0.0.1:13333:127.0.0.1:3333 user@your-vps`, then connect to `http://127.0.0.1:13333/mcp`.

If HTTP will not start, check port 3333 occupancy, reinstall dependencies with the setup script, and read `uv run python -m mcp_server.server --transport http --port 3333` output (or pick another port). If a client cannot connect, verify the `uv` path, project path (avoid Chinese characters), firewall, and try `127.0.0.1` instead of `localhost`. Tool errors usually mean missing data for the date range, a wrong platform id, or a missing/malformed `config/config.yaml` or `config/frequency_words.txt`.

## Security

Keep webhooks, tokens, and API keys in GitHub Secrets or `.env`, never in `config.yaml` or any public repo; if one leaks, delete and regenerate it. The same applies to `MCP_HTTP_TOKEN`. Treat ntfy topic names as passwords. This is an open-source project, not a commercial product: report issues on GitHub with screenshots and error logs. If you reuse the core code or logic, credit the source repository in your README.

## Detail Files

- `~/workspace/custom-skills/trendradar/README-EN-detail-features-deployment-channels.md` — full feature descriptions, Cloudflare Pages steps, Quick Start, and step-by-step setup for every push channel. Open with `muse.read` when configuring a channel or checking a feature's exact behavior.
- `~/workspace/custom-skills/trendradar/README-EN-detail-configuration.md` — full configuration guide: platforms, keyword examples, push modes, weights, message format, Docker commands, display regions, scheduling, cron, multi-account, storage, AI, and web search. Open with `muse.read` before editing `config/` files beyond the summaries above.
- `~/workspace/custom-skills/trendradar/README-EN-detail-mcp-related.md` — MCP client configs (Cursor, VSCode/Cline/Continue, Inspector, Cherry Studio pointers), remote-access examples, MCP FAQ, related projects, and license. Open with `muse.read` when wiring an MCP client. Its Inspector tool list is outdated; the count above is current.
- `~/workspace/custom-skills/trendradar/README-EN-detail-history-community.md` — acknowledgments, sponsors, community contacts, SanFrame, and the complete changelog. Open with `muse.read` for version history or upgrade notes; historical defaults there are superseded by this file.
- `~/workspace/custom-skills/trendradar/来源说明.md` — this local copy's source commit, isolation measures, disabled features, and run command. Open with `muse.read` before running or enabling anything in this installation.
- `~/workspace/custom-skills/trendradar/README-Cherry-Studio.md` and `~/workspace/custom-skills/trendradar/README-MCP-FAQ-EN.md` — Cherry Studio MCP deployment walkthrough and MCP conversation FAQ. Open with `muse.read` when setting up that client or drafting MCP questions.
