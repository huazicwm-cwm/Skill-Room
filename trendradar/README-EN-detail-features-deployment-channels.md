# TrendRadar README (English) — detail: features, deployment, channels

Core features, deployment options, Quick Start, and the GitHub Secrets each push channel needs. Companion to `README-EN.md` here; open that first for current defaults and breaking changes. Per-channel setup is in the detail file at the end.

## Core features

### Data sources

**Hotlists.** Default monitoring covers 11 platforms — Zhihu (知乎), Douyin (抖音), Bilibili Hot Search, Wallstreetcn (华尔街见闻), Tieba (贴吧), Baidu Hot Search, Yicai (财联社), Thepaper (澎湃新闻), Ifeng (凤凰网), Toutiao (今日头条), Weibo (微博) — and custom platforms can be added. See [Configuration Guide - Platform Configuration](README-EN-detail-configuration.md#1-platform-configuration).

**RSS feeds** (v4.5.0). RSS/Atom crawling with the same keyword grouping, statistics, and display format as hotlists. Add sources in `config.yaml`; trending and RSS merge into one notification. A freshness filter drops articles older than a set number of days (global default plus per-feed override) to avoid repeat pushes. RSS uses the same `frequency_words.txt` keyword filtering as trending. Feed collections: [awesome-tech-rss](https://github.com/tuan3w/awesome-tech-rss), [awesome-rss-feeds](https://github.com/plenaryapp/awesome-rss-feeds). Some international media content involves sensitive topics AI models may refuse to translate, so filter sources to your needs.

**Web Search** (v6.12.0), the third data source beside hotlists and RSS: scheduled checks of the open web for topics you choose (regulations, company updates, open-source releases, official announcements).

- Results get their own “Web Search” section and **bypass `frequency_words.txt` and AI filtering**, since you chose each topic explicitly.
- Topics go in `config/search_queries.txt`, separated by a blank line. Modifiers: `site:gov.cn` (restrict to official sites), `-site:` (block domains), `!word` (exclude words), `@N` (item cap), `~Nd` (freshness window).
- Quality funnel: wide fetch, then narrowing by relevance score (`min_score`), site authority (`min_authority`), per-topic cap (`max_items_per_topic`), and cross-day deduplication.
- `query_mode: "smart"` accepts natural-language prompts; AI distills them into search queries and caches them daily to avoid extra calls.
- Toggle `search` per time period in `timeline.yaml`, include findings in AI analysis (“Web Search Topic Insights”), or run in Web-Search-only mode.

Setup: [Configuration Guide - Let TrendRadar search the web on a schedule](README-EN-detail-configuration.md#13-let-trendradar-search-the-web-on-a-schedule).

### Filtering

**Keywords.** Set personal keywords (e.g. AI, BYD, education policy) in `config/frequency_words.txt` to receive only relevant news; leave the file empty to receive everything. Syntax: [basic](README-EN-detail-configuration.md#keyword-basic-syntax) and [advanced](README-EN-detail-configuration.md#keyword-advanced-settings).

**AI smart filtering** (v6.5.0) replaces keyword matching with natural-language interests in `ai_interests.txt`: AI extracts structured tags, then batch-classifies and scores news against them; only items at or above `ai_filter.min_score` are pushed, with automatic fallback to keyword matching on failure. When interests change, AI judges the magnitude and chooses incremental or full reclassification. `filter.method` is `keyword` (default) or `ai`; the timeline can override per period, with different keyword files or AI descriptions per period (e.g. mornings tech keywords, evenings finance interests).

```yaml
filter:
  method: ai          # keyword (default) | ai
ai_filter:
  min_score: 6         # Minimum push score threshold (1-10)
```

AI filtering, AI analysis, and AI translation share one model config: set `ai.api_key` once.

**Independent display** (v5.0.0). Specified platforms show their complete trending list, unaffected by keyword filtering; RSS sources can likewise display in full. AI trend analysis can run on full hotlists without being displayed in the push. Display platforms, RSS sources, and max count are configurable. See [Report Configuration - Independent Display](README-EN-detail-configuration.md#7-how-is-the-push-content-displayed).

### Push modes, scheduling, display

| Mode | Target users | Behavior |
|---|---|---|
| `daily` (Daily Summary) | Managers / regular users | All matched news of the day, including previously pushed |
| `current` (Current Rankings) | Content creators | Current ranking matches; continuously ranked news appears each time |
| `incremental` (Incremental Monitor) | Traders / investors | Only new content, zero duplication |

No duplicates → `incremental`; complete ranking trends → `current`; daily summary → `daily`. Details: [Push Mode Details](README-EN-detail-configuration.md#3-which-push-mode-should-i-choose).

- **Scheduling system** (default preset `morning_evening`): per day of week, assign time periods, push modes, web-search switches, and AI analysis strategies; each period independently sets its filter method (keyword/AI) and interest focus. Five presets — `always_on`, `morning_evening`, `office_hours`, `night_owl`, `custom` — or define your own. Supports weekday/weekend differentiation, cross-midnight periods, per-period once-only dedup, and overlap conflict detection (v6.0.0 + v6.5.0 + v6.12.0).
- **Content order**: `display.region_order` orders all regions (hotlist, RSS, web search, new items, standalone, AI analysis); `display.regions` toggles each on/off (v5.2.0 + v6.12.0).
- **Display mode**: `keyword` (group by keyword, default) or `platform` (group by platform, v4.6.0).

See [Report Configuration](README-EN-detail-configuration.md#7-how-is-the-push-content-displayed) and [Scheduling System](README-EN-detail-configuration.md#8-when-will-i-receive-pushes).

**Multi-channel, multi-account push**: WeWork (plus a personal-WeChat solution), Feishu, DingTalk, Telegram, Email, ntfy, Bark, Slack, and generic webhook (Discord, IFTTT, or any platform). See [Multi-Account Push Configuration](README-EN-detail-configuration.md#10-push-to-multiple-groupsdevices) and the channel detail file below for secrets setup.

### Trend analysis and ranking

Tracking records each item's span from first to last appearance, ranking/frequency changes, emerging topics marked 🆕, one-time versus continuously developing news, and the same news across platforms. The personalized hotness algorithm reorganizes trending searches instead of following platform algorithms; weights: [Advanced Configuration](README-EN-detail-configuration.md#4-how-to-adjust-hotness-algorithm). Push format: [Push Format Reference](README-EN-detail-configuration.md#5-what-will-the-messages-look-like).

### AI analysis, translation, and MCP

**AI analysis push** (v5.0.0) analyzes trending topics, keyword popularity, cross-platform correlation, and potential impact. Multiple providers via LiteLLM, including DeepSeek, OpenAI, Gemini, and local Ollama; backup models are tried in order. Analysis scope can differ from push content — push only new items while AI analyzes the full day. Push original content only, AI analysis only, or both. Customize the perspective in `config/ai_analysis_prompt.txt`. Tutorial: [Let AI help me analyze hot topics](README-EN-detail-configuration.md#12-let-ai-help-me-analyze-hot-topics). Enabling it is Step 6 of Quick Start below.

**AI translation** (v5.2.0): set `ai_translation.enabled: true` and `ai_translation.language` (e.g. `"English"`; also Korean, Japanese, French, or any other language) in `config.yaml`. Translations are batched to reduce API calls; style and terminology are customizable via `ai_translation_prompt.txt`.

**AI smart analysis via MCP** (v3.0.0): query news and analyze trends conversationally from an MCP client. If data lives on another computer or a VPS, connect via [HTTPS with a Bearer token](README-EN-detail-mcp-related.md#https-reverse-proxy) or an [SSH tunnel](README-EN-detail-mcp-related.md#ssh-tunnel) without exposing port 3333 publicly. AI features need local news data; test data is included for immediate trial, but self-deploy for real-time data. See [AI Analysis](README-EN-detail-mcp-related.md#-ai-analysis).

Choose between the two AI modes: analysis push is passive receipt (daily report on mobile, just add a key); MCP is active conversation for deep research (PC, local/Docker). Start with the push.

### Visual configuration editor

Try it online: [https://sansan0.github.io/TrendRadar/](https://sansan0.github.io/TrendRadar/) (screenshot: `_image/editor.png`). Guided mode: change one news source or keyword, copy the file into your project, return to the same browser to resume, and use **Changes & restore** to compare against bundled defaults. Pro mode edits all seven files side by side — main settings, timeline, keyword rules, search topics, three AI text files; selecting a source field/section locates its form control, and form edits update the source. Interface: Simplified/Traditional Chinese, English, German, Japanese, Korean, Russian, Turkish. Templates: Chinese and English.

### HTML report and email edition

The generated root `index.html` is the complete report page. In a browser (v6.6.0, overhauled v6.12.0): minimalist hairline-bordered white cards, subtle semantic badges, zero emojis, light/dark modes, across Hotlist, RSS, Web Search, Standalone, New Items, and AI Analysis.

- Rank pill hover/click: inverted-Y rank-history sparkline and per-timestamp changes, including off-list gaps.
- Header metrics: breakdown tooltips across all three data sources, click-to-jump; desktop 1200px widescreen, sliding section switcher, per-group tabs.
- `/` filters titles/snippets live; copy from hotlist numbers, RSS cards, search chips, or AI blocks; frosted dock with reading-progress ring and shortcuts (`W`, `D`, `/`, `?`).
- Email edition is sanitized: scripts/controls/overlays stripped (about 70%+ smaller, below Gmail's 102KB clipping limit), topics expanded vertically — no broken buttons, while local reports keep full interactivity.

**Web deployment**: deploy the generated report to [Cloudflare Pages](https://pages.cloudflare.com/) or GitHub Pages (Settings → Pages to enable). The GitHub Actions auto-storage feature has been discontinued — it caused excessive load on GitHub servers — which is separate from the remote cloud storage below.

<a id="cloudflare-deploy"></a>

#### Auto-deploy to Cloudflare Pages (optional, faster access in China)

GitHub Pages can be slow from mainland China; Cloudflare Pages is friendlier. Once configured, Actions pushes the latest `index.html` there on every run. Prerequisite: GitHub Actions deployment (Quick Start below) already generating the report.

1. **Create the project**: [Cloudflare Dashboard](https://dash.cloudflare.com/) → **Workers & Pages** → **Create** → **Pages** → **Upload assets** → enter a project name (e.g. `trendradar`, remember it) → upload any file to finish creation; Actions overwrites it later.
2. **Get token and account ID**: API Token via avatar → **My Profile** → **API Tokens** → **Create Token** → **Create Custom Token**, permission `Account` → `Cloudflare Pages` → `Edit` (shown only once, copy it). Account ID is in the right sidebar of **Workers & Pages**, or bottom-right of any domain's **Overview** page.
3. **Add three GitHub Secrets** (Settings → Secrets and variables → Actions → New repository secret): `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`, `CLOUDFLARE_PROJECT_NAME` (e.g. `trendradar`).

The next Actions run deploys automatically to `https://<project-name>.pages.dev`. If any of the three secrets is missing, Cloudflare deployment is skipped without affecting news push or other features. Bind a custom domain under **Custom domains** in the Pages project.

### Storage

Flexible storage (v4.0.0), auto-selected by runtime environment: remote cloud storage (GitHub Actions default; S3-compatible R2/OSS/COS etc., data in the cloud, repository stays clean) or local SQLite (Docker/local deployment). See [Storage Configuration](README-EN-detail-configuration.md#11-where-is-the-data-saved). Whether remote storage is configured decides Lite vs Full mode in Quick Start Step 5.

TrendRadar's point is actively getting the information you want instead of algorithm-recommendation captivity — for investors, content creators, PR professionals, and news-conscious users (stock monitoring, brand sentiment, industry trends, lifestyle news). Example screenshots: `_image/github-pages.png` (web/email), `_image/feishu.jpg`, `_image/ai.jpg`.

## Quick Start

First [check the latest official documentation](https://github.com/sansan0/TrendRadar?tab=readme-ov-file) so the steps are current.

### Choose a deployment method

- **A. Docker (recommended)**: multi-architecture containerized operation, more stable than GitHub Actions; for users with a server, NAS, or always-on PC. Tutorial: [Docker Deployment](README-EN-detail-configuration.md#6-docker-deployment).
- **B. GitHub Actions** (the steps below): data goes to remote cloud storage when configured, no longer written to the git repo; storage (Cloudflare R2, Alibaba Cloud OSS, Tencent Cloud COS, etc.) is optional but required for Full Mode (Step 5); check-in renewal every 7 days.
<a id="local-deploy"></a>
- **C. Local (uv)**: run directly, no Docker and no Python needed (uv manages it); Windows/Mac/Linux, good for development.

  ```bash
  # 1. Install uv (skip if installed)
  # macOS / Linux
  curl -LsSf https://astral.sh/uv/install.sh | sh
  # Windows (PowerShell)
  powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

  # 2. Clone and run
  git clone https://github.com/sansan0/TrendRadar.git
  cd TrendRadar
  uv sync          # installs Python and dependencies automatically
  uv run python -m trendradar
  ```

  Windows users can instead double-click `setup-windows.bat` (or `setup-windows-en.bat`); Mac users can run `bash setup-mac.sh`. Before running, edit `config/config.yaml` for push channels and other settings.

### Step 1: Get the project code

Click the green **Use this template** button at the top right of the repository → **Create a new repository**. Any mention of “Fork” in this document means “Use this template”; actually forking may cause runtime issues (see [Issue #606](https://github.com/sansan0/TrendRadar/issues/606)).

### Step 2: Set up GitHub Secrets for your push channel(s)

In your repository: **Settings → Secrets and variables → Actions → New repository secret** (example screenshot: `_image/secrets.png`).

- One name per secret: click “New repository secret” once per configuration item and fill in one Name/Secret pair.
- After saving, only the Name is visible on re-edit, not the Secret value. That is normal.
- Names must **strictly** match the list below — do not modify or invent names, or the system will not recognize them.
- Several platforms can be configured; notifications go to all of them.

| Channel | Required secrets | Optional secrets |
|---|---|---|
| WeWork bot | `WEWORK_WEBHOOK_URL` | — |
| Personal WeChat | `WEWORK_WEBHOOK_URL`, `WEWORK_MSG_TYPE` (= `text`) | — |
| Feishu bot | `FEISHU_WEBHOOK_URL` | — |
| DingTalk bot | `DINGTALK_WEBHOOK_URL` | — |
| Telegram bot | `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` | — |
| Email | `EMAIL_FROM`, `EMAIL_PASSWORD`, `EMAIL_TO` | `EMAIL_SMTP_SERVER`, `EMAIL_SMTP_PORT` (auto-detected if empty) |
| ntfy | `NTFY_TOPIC` | `NTFY_SERVER_URL`, `NTFY_TOKEN` |
| Bark (iOS) | `BARK_URL` | — |
| Slack | `SLACK_WEBHOOK_URL` | — |
| Generic webhook | `GENERIC_WEBHOOK_URL` | `GENERIC_WEBHOOK_TEMPLATE` |

Where each value comes from, plus channel warnings, are in the channel detail file below.

For a first deployment, configure **one** push platform here, then go to Step 3 and test. Do not modify `config/config.yaml` or `frequency_words.txt` yet; adjust them after the push test succeeds.

### Step 3: Manual test push

Complete Steps 1–2 first, test immediately, and only then adjust configuration. Use **your own** repository, not the author's: `https://github.com/YourUsername/TrendRadar/actions`, not `https://github.com/sansan0/TrendRadar/actions`.

1. Open your project's **Actions** tab (or the URL above).
2. Click **Hot News Crawler** (if that text is missing, see [#109](https://github.com/sansan0/TrendRadar/issues/109)).
3. Click **Run workflow**; after about a minute the message is pushed to your configured platform.
4. Refresh the browser page to see the new run record. Do not test too frequently, to avoid GitHub Actions limits.

<a id="configuration-guide"></a>

### Step 4: Configuration files (optional)

The default configuration works as-is. For personalization:

| File | Purpose |
|---|---|
| `config/config.yaml` | Main config: push mode, time window, platform list, hotspot weights, etc. |
| `config/frequency_words.txt` | Keywords that filter push content |
| `.github/workflows/crawler.yml` | Execution frequency — modify carefully |

Full tutorial: [Configuration Guide](README-EN-detail-configuration.md#configuration-guide).

### Step 5: GitHub Actions check-in and remote cloud storage

Since v4.0.0 an activity-detection mechanism requires periodic check-ins: each cycle is valid for **7 days**, then the service suspends. Renew via **Actions → Check In → Run workflow**. Intent: keep public GitHub Actions cycles for active users; forgetting for 7 days is a digital detox.

Remote cloud storage is optional, but without it you are in Lite Mode:

| Mode | Configuration | Features |
|---|---|---|
| Lite | No storage configured | Real-time crawling, keyword filtering, hotspot weight ranking, current-list push, multi-channel push |
| Full | Remote cloud storage configured | Lite plus new-item detection (🆕), trend tracking, incremental mode, daily summary accumulation, AI analysis, MCP AI analysis |

To configure Full Mode storage (Cloudflare R2 example): enabling R2 requires binding a payment method for identity verification only — dual-currency credit card or regional PayPal, no charges; the R2 free tier (10GB/month) is enough for daily operation.

| Secret | Value |
|---|---|
| `S3_BUCKET_NAME` | Bucket name, e.g. `trendradar-data` |
| `S3_ACCESS_KEY_ID` | Access key ID |
| `S3_SECRET_ACCESS_KEY` | Secret access key |
| `S3_ENDPOINT_URL` | S3 API endpoint, e.g. R2 `https://<account-id>.r2.cloudflarestorage.com` |
| `S3_REGION` (optional) | Region; default `auto`, some providers require specifying it |

Getting R2 credentials: [Cloudflare Dashboard](https://dash.cloudflare.com/) → **R2** → **Create Bucket** (name e.g. `trendradar-data`) → **Manage R2 API Tokens** → **Create API Token** → `Object Read & Write` permission → copy the Access Key ID and Secret Access Key shown; the endpoint URL is on the bucket details page. More options: [Storage Configuration Details](README-EN-detail-configuration.md#11-where-is-the-data-saved).

### Step 6: Enable AI analysis push

Set `AI_API_KEY` in GitHub Secrets. For direct DeepSeek access, keep the default `ai.model` value `deepseek/deepseek-flash` in `config/config.yaml`; to override, set `AI_MODEL` to `provider/model`. The smart analysis report appears in the next push.

Deployment is then complete. Community and support channels, including the WeChat Official Account “Silicon Tea Room”, are in [history/community detail](README-EN-detail-history-community.md#-support-project).

## Detail Files

- `README-EN-detail-features-deployment-channels-channels.md` — step-by-step setup for every push channel (WeWork, personal WeChat, Feishu, DingTalk, Telegram, Email with provider SMTP table, ntfy free/self-hosted, Bark, Slack, generic webhook/Discord). Open with `muse.read` when configuring or debugging a channel.
