# TrendRadar README (English) — history archive

The full acknowledgments section (early-supporter table included) and the historical changelog from v6.12.0 / mcp-v4.2.0 (2026-11-21) back to v4.0.0 (2025-12-13), kept verbatim. `README-EN-detail-history-community.md` summarizes this material and holds the current community, sponsor, and latest-release notes; `README-EN.md` wins over anything here for current defaults. Releases before v4.0.0 are in the early archive listed at the end.

Historical upgrade instructions in this archive (copy-replacing `main.py`, `push_window`, tool counts of 13/14/21, switches in `main.py`) describe their release era and are superseded. Entries keep their original order, which is not strictly chronological.

---

## Acknowledgments archive

### Acknowledgments to Early Supporters

> 💡 **Special Note**:
>
> 1. **About the List**: The table below records supporters from the early stage (Angel Round) of the project. Due to the manual nature of statistics in the early days, **there may be omissions or incomplete records. If anyone was missed, it was unintentional, and we ask for your kind understanding**.
> 2. **Future Plan**: To focus limited energy back on code development and feature iteration, **this list will no longer be manually maintained as of today**.
>
> Whether your name is on the list or not, your every bit of support is the cornerstone that allows TrendRadar to be where it is today. 🙏

### Infrastructure Support

Thanks to **GitHub** for providing free infrastructure, which is the biggest prerequisite for this project to run conveniently with **one-click fork**.

### Data Support

This project uses the API from [newsnow](https://github.com/ourongxing/newsnow) to fetch multi-platform data. Special thanks to the author for providing this service.

After communication, the author indicated no concerns about server pressure, but this is based on their goodwill and trust. Please everyone:
- **Visit the [newsnow project](https://github.com/ourongxing/newsnow) and give it a star**
- When deploying with Docker, please control the frequency reasonably and avoid being overly greedy

### Promotion Support

> Thanks to the following platforms and individuals for recommendations (in chronological order)

- [Appinn (小众软件)](https://mp.weixin.qq.com/s/fvutkJ_NPUelSW9OGK39aA) - Open source software recommendation platform
- [LinuxDo Community](https://linux.do/) - Tech enthusiasts community
- [Ruan Yifeng's Weekly](https://github.com/ruanyf/weekly) - Influential tech weekly in Chinese tech circle

### Community Support

> Thanks to **financial supporters**. Your generosity has transformed into snacks and drinks beside my keyboard, accompanying every iteration of this project
>
> **Return of "One-Yuan Appreciation"**:
> With the release of v5.0.0, the project enters a new phase. To support growing API costs and caffeine consumption, the "One-Yuan Appreciation" channel is now reopened. Every bit of your kindness translates into Tokens and motivation in the code world. 🚀 [Support Now](README-EN-detail-history-community.md#-support-project)

| Supporter | Amount (CNY) | Date | Note |
| :-------: | :----------: | :--: | :--: |
| D*5 | 1.8 * 3 | 2025.11.24 | |
| *鬼 | 1 | 2025.11.17 | |
| *超 | 10 | 2025.11.17 | |
| R*w | 10 | 2025.11.17 | Great agent work! |
| J*o | 1 | 2025.11.17 | Thanks for open source |
| *晨 | 8.88 | 2025.11.16 | Nice project |
| *海 | 1 | 2025.11.15 | |
| *德 | 1.99 | 2025.11.15 | |
| *疏 | 8.8 | 2025.11.14 | Great project |
| M*e | 10 | 2025.11.14 | Open source is not easy |
| **柯 | 1 | 2025.11.14 | |
| *云 | 88 | 2025.11.13 | Good project |
| *W | 6 | 2025.11.13 | |
| *凯 | 1 | 2025.11.13 | |
| 对*. | 1 | 2025.11.13 | Thanks for TrendRadar |
| s*y | 1 | 2025.11.13 | |
| **翔 | 10 | 2025.11.13 | Wish I found it earlier |
| *韦 | 9.9 | 2025.11.13 | TrendRadar is awesome |
| h*p | 5 | 2025.11.12 | Support Chinese open source |
| c*r | 6 | 2025.11.12 | |
| a*n | 5 | 2025.11.12 | |
| 。*c | 1 | 2025.11.12 | Thanks for sharing |
| ... | ... | ... | **(More 50+ supporters)** |

---

## Historical changelog archive (through v6.12.0 / mcp-v4.2.0)

### 2026/11/21 - v6.12.0

- **New 3rd Data Source — Scheduled Web Search**: Beyond trending hotlists and RSS feeds, TrendRadar can now actively search the web on your schedule for specific topics (policies, company news, open-source releases, official announcements). Results appear in a dedicated Web Search section without being filtered out by `frequency_words.txt` or AI filtering
- **Quality & Relevance Filtering Funnel**: Powered by DeepSeek Search API by default (with an extensible multi-provider architecture), filtering wide recalls by relevance score (`min_score`), site authority (`min_authority`), freshness window, per-topic display cap, and cross-day deduplication — plus optional `smart` mode to distill plain-language prompts into crisp search queries (cached daily)
- **Full Pipeline & Visual Editor Integration**: Web Search integrates with all push channels (Feishu, DingTalk, WeWork, Telegram, Email, etc.), adds a dedicated "Web Search Topic Insights" section to AI analysis, supports per-period toggling in `timeline.yaml`, and adds visual editing for `web_search` and `search_queries.txt` in the web editor
- **Modern Minimalist HTML Report & Rank Timeline Popover**: Redesigned every section into crisp neutral cards with unified outline SVG icons (zero emojis); hover or click any hotlist rank pill to view an inverted-Y rank-change sparkline chart and timestamp breakdown (including off-list gaps); added glassmorphic header metric tooltips, click-to-jump navigation, and a frosted floating dock with reading-progress ring and clickable shortcuts panel
- **Email-Safe HTML Sanitization**: Automatically strips scripts, dead buttons, and interactive overlays before emailing (reducing email size by ~70%+ to stay safely below Gmail's 102KB clipping limit) while expanding every topic and section vertically

### 2026/11/21 - mcp-v4.2.0

- **4 New Web Search MCP Tools**: AI clients can query saved web search results (`get_latest_web_search`), search historical web findings (`search_web_history`), check web search status (`get_web_search_status`), and run on-demand live searches (`live_web_search`)
- **DeepSeek Fetch for Article Reading**: `read_article` now supports DeepSeek Fetch to retrieve clean Markdown bodies directly from search results or news URLs
- **Config Resource & Remote Sync**: Added the `config://search-queries` MCP resource and extended remote storage sync to cover `search/{date}.db`

### 2026/10/13 - v6.11.0

- **Chinese and English Configuration Editing**: Switch the visual editor between Chinese and English and use English configuration templates to set application options, keywords, and schedules in your preferred language
- **More Deployment Options**: Optionally deploy web reports to Cloudflare Pages automatically after crawling; added local deployment instructions using `uv` for running on your own computer
- **Crawling and Configuration Reliability**: Retry temporary RSS request failures just once, immediately; fix fractional seconds and timezone offsets in timestamp parsing, regex matching in global filters, and custom AI parameter forwarding; avoid creating an empty database when a remote storage existence check fails

### 2026/02/09 - mcp-v4.0.0

- **🔥 Push any AI message to all channels**: Send AI-generated content to Feishu, DingTalk, Telegram, Email and all 9 channels with one call — Markdown auto-adapts to each platform's native format
- **New format guide tool**: `get_channel_format_guide` tells AI what each channel supports and its limitations, so generated content looks great everywhere
- **Smart batch splitting**: Long messages auto-split per channel byte limits (Feishu 30KB, DingTalk 20KB, etc.), reads config from config.yaml
- **Fixed channel detection**: ntfy no longer falsely reported as "configured" due to default server URL
- **Code reuse**: Batch utilities now imported from trendradar core instead of duplicated

### 2026/06/19 - v6.10.0

- **AI Translation Batch Processing**: Automatically splits large translation requests into batches, preventing single-request overflow failures
- **Module Refactoring**: Split context.py and \_\_main\_\_.py, extracted AI filter pipeline into a standalone module for clearer responsibilities and easier maintenance
- **Fixed Feishu Source Label Display**: Fixed source labels and AI standalone source overview being swallowed by CommonMark rendering in Feishu cards

### 2026/06/02 - v6.9.0

- **Platform Domain Safety Validation**: New `expected_domain` config option validates returned data link domains — mismatched data is automatically discarded with a warning, effectively preventing link hijacking or data tampering
- **Custom Platform API URL**: Support self-hosting newsnow and configuring `api_url` to use your own data source

### 2026/05/23 - v6.8.0

- **HTML Report Major Enhancement**: Added report metadata display (generation time, data sources, version), dark mode auto-adaptation, improved Tab bar interaction, and trend arrow visualization for a significantly better browser reading experience
- **Version Check CDN Multi-Source Fallback**: Version check API now supports automatic fallback across GitHub → jsDelivr → Cloudflare CDN sources, ensuring reliable update notifications even in restricted network environments
- **Display Region Toggles**: HTML reports and emails now properly respect `display.regions.ai_analysis` and `display.regions.standalone` switches — disabled regions are no longer rendered
- **Export Button Fix**: Fixed dropdown menu icons disappearing after clicking the export button
- **Markdown Export Fix**: Fixed JS newline character escaping error in HTML report Markdown export

### 2026/05/15 - v6.7.0

- **Markdown Export**: New Markdown option in the report export dropdown — generate structured text with clickable links, perfect for LLM processing and cross-platform sharing ([#1121](https://github.com/sansan0/TrendRadar/issues/1121))
- **RSS GUID Deduplication**: RSS storage now supports GUID field with priority order guid > url, preventing duplicate entries caused by URL changes for the same article
- **Empty Title Protection**: Full-chain fallback logic across parser, renderer, and translation backfill ensures items without titles still display properly
- **Translation Quality Enhancement**: Translation prompt now enforces numbered-item ordering preservation; empty translation results no longer overwrite original titles

### 2026/03/28 - v6.6.0

- **HTML Report Browser Enhancement**: Open the HTML report in a browser to unlock widescreen layout, Tab navigation for keyword groups and standalone sections, real-time title search, and more — email clients still show the original narrow layout with zero regression
- **Dark Mode**: One-click toggle for dark theme with automatic preference persistence, ideal for nighttime reading
- **One-Click Copy**: Hover over a news number to copy the title and link instantly for quick sharing
- **Export Optimization**: Full-page and segmented screenshots merged into a dropdown export button; screenshots auto-revert to clean layout
- **Keyboard Shortcuts**: `W` widescreen toggle, `D` dark mode, `/` search, `?` view all shortcuts
- **Reading Progress Bar**: Real-time reading progress displayed at the top of the page

### 2026/03/12 - v6.5.0

- **AI Smart News Filtering**: No more manual keyword setup! Describe your interests in everyday language in `ai_interests.txt` (e.g., "I want AI and renewable energy news"), and AI automatically extracts tags, scores every headline, and only pushes what truly matters to you. If AI filtering encounters issues, it auto-falls back to keyword matching — push delivery never stops
- **Per-Period Filter Strategy & Interests**: Each time period in Timeline can now independently choose its filtering method and what topics to focus on. For example: mornings use a "tech keyword list" for quick filtering, evenings switch to "finance AI interests" for in-depth AI filtering — same system, different content at different times
- **AI Analysis Independent from Push Mode**: AI analysis scope can differ from push content. For example: push only delivers new items (avoiding repeated notifications), while AI analyzes the full day's news (capturing complete trends). Each time period can also set its own AI analysis mode
- **AI Filter Token Savings**: Previously analyzed news won't be re-processed; when you edit your interests, AI auto-evaluates the change magnitude — minor tweaks only update affected tags, major changes trigger full reclassification
- **Multi-File Config & Tag Isolation**: Custom keyword files go in `config/custom/keyword/`, AI interest files go in `config/custom/ai/` — tags from different files are fully isolated and independent
- **AI Translation Precision Control**: Independently toggle translation for hotlist, RSS, and standalone sections; regions with display turned off are automatically skipped, saving tokens
- **Remote Storage Batch Upload**: Multiple write operations are batched and submitted to cloud in one go, reducing API call count
- **Per-Group Display Limit**: New `max_news_per_keyword` controls max items shown per keyword/tag group, preventing a single hot topic from filling the entire push
- **Time Period Conflict Detection**: Overlapping time periods are automatically detected — system alerts you to fix the config, preventing unexpected behavior
- Various bug fixes

### 2026/02/09 - v6.0.0

> **Breaking Change**: Config file upgrade (config.yaml 2.0.0), old `push_window` and `analysis_window` configs are no longer compatible, please refer to the new config.yaml for migration

- **Unified Scheduling System**: New `timeline.yaml` — one config to control when to crawl / push / AI analyze
- **5 Preset Templates**: `always_on` (24/7, default), `morning_evening` (morning & evening summary), `office_hours` (work hours), `night_owl` (late night), `custom` (fully customizable); you can also add your own templates under `presets:` — just use a unique key, then set it in config.yaml
- **Flexible Time Period Config**: Supports weekday/weekend differentiation, cross-midnight time periods, per-period once deduplication
- **Visual Config Editor**:
  - New `timeline.yaml` editor tab, alongside config.yaml / frequency_words.txt
  - Preset mode card selector: click to switch, auto-syncs config.yaml's `schedule.preset`
  - Week view timeline: 7 days × 24 hours horizontal bars, color-coded for push/analysis/crawl status
  - Interactive controls: toggles, dropdowns, time pickers — right-side changes sync to left-side YAML in real time
  - Week mapping dropdown: dynamically populated from day plans, configure scheduling by drag and click
- **AI Prompt Stability Overhaul** (ai_analysis_prompt.txt v2.0.0):
  - Formatting rules extracted from JSON values into a standalone spec section, reducing AI output format inconsistencies
  - JSON template simplified: field descriptions shortened to one sentence + word limit
  - Removed Markdown from system prompt to align with the "no Markdown" instruction
  - All JSON fields declared optional — missing any field won't cause errors, improving fault tolerance
- **Standalone Source AI Summaries** (`ai_analysis.include_standalone`):
  - New independent toggle: when enabled, AI generates a concise summary for each standalone source
  - Decoupled from display: AI can analyze full hotlist data without enabling standalone display in push notifications
  - Supports both trending platforms and RSS feeds, including rank/time/trajectory data
  - Trajectory analysis linked with `include_rank_timeline`: uses trajectory data for deep trend analysis when enabled, falls back to rank-based summary when disabled
  - New `standalone_summaries` JSON field ("Source Snapshot"), all notification channels adapted for rendering


### 2026/01/28 - v5.5.0

> Like the MCP feature, I'm not creating a separate repo for this tool either — it's pure frontend, so bundling it together

- Added visual configuration editor for TrendRadar


### 2026/02/02 - mcp-v3.2.0

- **New read_article tool**: Read a single article body via Jina AI Reader (Markdown format)
- **New read_articles_batch tool**: Batch read multiple articles (up to 5, auto rate-limited)
- **Recommended workflow**: `search_news(query="keyword", include_url=True)` → `read_article(url=...)` to read article body
- **Docs update**: README-MCP-FAQ.md and README-MCP-FAQ-EN.md added Q19-Q20 for article reading


### 2026/01/23 - v5.4.0

- Added independent control for AI analysis mode, options: follow_report | daily | current | incremental
- Added time window control for AI analysis, supporting custom execution periods and daily frequency limits
- Added configuration file version management function
- Fixed several bugs

### 2026/01/19 - v5.3.0

> **Major Refactor: AI Module Migration to LiteLLM**

- **Unified AI Interface**: Replaced manual implementation with LiteLLM, supporting 100+ AI providers
- **Simplified Configuration**: Removed `provider` field, now using `model: "provider/model_name"` format
- **New Features**: Auto-retry (`num_retries`), fallback models (`fallback_models`)
- **Configuration Changes**:
  - `ai.provider` → Removed (merged into model)
  - `ai.base_url` → `ai.api_base`
  - `AI_PROVIDER` environment variable → Removed
  - `AI_BASE_URL` environment variable → `AI_API_BASE`
- **Model Format Examples**:
  - DeepSeek: `deepseek/deepseek-chat`
  - OpenAI: `openai/gpt-4o`
  - Gemini: `gemini/gemini-2.5-flash`
  - Anthropic: `anthropic/claude-3-5-sonnet`

### 2026/01/17 - v5.2.0

> See config.yaml for details

**🌐 AI Translation**

- **Multi-language Translation**: Translate push content to any language
- **Batch Translation**: Smart batch processing to reduce API calls
- **Custom Prompts**: Customize translation style

**🔧 Configuration Optimization**

- **Standalone AI Model Config**: Analysis and translation share model config
- **Unified Region Switches**: Unified management of push region display
- **Custom Region Order**: Customize display order of each region

**✨ AI Analysis Enhancement**

- **AI Analysis Embedded in HTML**: Analysis results directly embedded in HTML reports, used by email notifications
- **Rich Style AI Section**: Gradient blue card layout, clearly separating analysis dimensions
- **Ranking Timeline Support**: AI can access precise ranking at each crawl time point
- **Section Reorganization (7→4)**: Consolidated into Core Trends, Sentiment & Controversy, Signals & Anomalies, Outlook & Strategy

**🔧 Multi-Model Adaptation**

- **Universal Parameter Passthrough**: Pass any advanced parameters to API
- **Gemini Adaptation**: Native parameter support with relaxed safety settings

**🐛 Bug Fixes**

- Fixed various known issues, improved system stability


### 2026/01/10 - mcp-v3.0.0~v3.1.5

- **Breaking Change**: All tool return values unified to `{success, summary, data, error}` structure
- **Async Consistency**: All 21 tool functions wrapped with `asyncio.to_thread()` for sync calls
- **MCP Resources**: Added 4 resources (platforms, rss-feeds, available-dates, keywords)
- **RSS Enhancement**: `get_latest_rss` supports multi-day queries (days param), cross-date URL deduplication
- **Regex Matching Fix**: `get_trending_topics` supports `/pattern/` regex syntax and `display_name`
- **Cache Optimization**: Added `make_cache_key()` function with param sorting + MD5 hash for consistency
- **New check_version Tool**: Check TrendRadar and MCP Server version updates simultaneously


### 2026/01/10 - v5.0.0

> **Dev Anecdote**:
> A salute to a certain 'C' model provider that accompanied me for over two years, only to slap me with `"This organization has been disabled"` right after I renewed my subscription.

**✨ "Five Major Sections" Content Refactoring**

This update refactors the push message structure into five distinct core sections:

1.  **📊 Trending News**: Aggregated trending topics from across the web, precisely filtered by your keywords.
2.  **📰 RSS Feeds**: Your personalized subscription content, supporting keyword-based grouping.
3.  **🆕 New Items**: Real-time capture of brand new trending topics since the last run (marked with 🆕).
4.  **📋 Independent Display**: Complete trending lists or RSS feeds from specified platforms, **completely unaffected by keyword filtering**.
5.  **✨ AI Analysis**: Deep insights driven by AI, including trend overview, popularity trends, and **critically important** sentiment analysis.

**✨ AI Smart Analysis Push Feature**

- **AI Analysis Integration**: Use AI models to deeply analyze push content, automatically generate trending insights, keyword analysis, cross-platform correlation, potential impact assessment
- **Sentiment Analysis**: New deep sentiment recognition to accurately capture positive, negative, controversial, or concerned public opinions (v5.0.0 key enhancement)
- **Multi AI Provider Support**: Supports DeepSeek (default, cost-effective), OpenAI, Google Gemini, and any OpenAI-compatible API
- **Two Push Modes**: `only_analysis` (AI analysis only), `both` (push both)
- **Custom Prompts**: Customize AI analysis role and output format via `config/ai_analysis_prompt.txt`
- **Multi-dimensional Analysis**: AI can analyze ranking changes, trending duration, cross-platform performance, trend prediction


### 2026/01/02 - v4.7.0

- **Fix RSS HTML Display**: Fixed RSS data format mismatch causing rendering issues, now displays correctly grouped by keyword
- **New Regex Syntax**: Keyword config supports `/pattern/` regex syntax, solves English substring mismatch issues (e.g., `ai` matching `training`) [📖 View Syntax Details](README-EN-detail-configuration.md#keyword-basic-syntax)
- **New Display Name Syntax**: Use `=> alias` to give complex regex a friendly name, cleaner push notifications (e.g., `/\bai\b/ => AI Related`)
- **Can't Write Regex?** README now includes AI prompt guide - just tell ChatGPT/Gemini/DeepSeek what you want to match


### 2025/12/30 - mcp-v2.0.0

- **Architecture Refactoring**: Removed TXT support, unified to SQLite database
- **RSS Query**: Added `get_latest_rss`, `search_rss`, `get_rss_feeds_status`
- **Unified Search**: `search_news` supports `include_rss` parameter to search both trending and RSS


### 2026/01/01 - v4.6.0

- **Fix RSS HTML Display**: Merged RSS content into trending HTML page, grouped by source
- **New display_mode Config**: Support `keyword` (group by keyword) and `platform` (group by platform) display modes


### 2025/12/30 - v4.5.0

- **RSS Feed Support**: Added RSS/Atom feed crawling, keyword-based grouping and statistics (consistent with trending format)
- **Storage Structure Refactoring**: Flattened directory structure `output/{type}/{date}.db`
- **Unified Sorting Config**: `sort_by_position_first` affects both trending and RSS
- **Config Structure Refactoring**: `config.yaml` reorganized into 7 logical groups (app, report, notification, storage, platforms, rss, advanced) with clearer config paths


### 2025/12/26 - mcp-v1.2.0

  **MCP Module Update - Optimized toolset, added aggregation & comparison features, merged redundant tools:**
  - Added `aggregate_news` tool - Cross-platform news deduplication and aggregation
  - Added `compare_periods` tool - Period comparison analysis (week-over-week/month-over-month)
  - Merged `find_similar_news` + `search_related_news_history` → `find_related_news`
  - Enhanced `get_trending_topics` - Added `auto_extract` mode for automatic trending extraction
  - Fixed miscellaneous bugs
  - Updated README-MCP-FAQ.md documentation in both Chinese and English (Q1-Q18)


### 2025/12/20 - v4.0.3

- Added URL normalization to fix duplicate push issues caused by dynamic parameters (e.g., Weibo's `band_rank`)
- Fixed incremental mode detection logic to correctly identify historical titles


### 2025/12/13 - mcp-v1.1.0

**MCP Module Update:**
- Adapted for v4.0.0, while maintaining compatibility with v3.x data.
- Added storage sync tools:
  - `sync_from_remote`: Pull data from remote storage to local
  - `get_storage_status`: Get storage configuration and status
  - `list_available_dates`: List available dates in local/remote storage


### 2025/12/17 - v4.0.1

- StorageManager adds push record proxy methods
- S3 client switches to virtual-hosted style for better compatibility (supports Tencent Cloud COS and more services)


### 2025/12/13 - v4.0.0

**🎉 Major Update: Comprehensive Refactoring of Storage and Core Architecture**

- **Multi-Storage Backend Support**: Introduced a brand new storage module supporting local SQLite and remote cloud storage (S3-compatible protocols, e.g., Cloudflare R2), adaptable to GitHub Actions, Docker, and local environments.
- **Database Structure Optimization**: Refactored SQLite database table structures to improve data efficiency and query performance.
- **Enhanced Features**: Implemented date format standardization, data retention policies, timezone configuration support, and optimized time display. Fixed remote storage data persistence issues to ensure accurate data merging.
- **Cleanup and Compatibility**: Removed most legacy compatibility code and unified data storage and retrieval methods.

---

## Detail Files

- `~/workspace/custom-skills/trendradar/README-EN-detail-history-changelog-archive-early.md` — historical changelog continued: v3.5.0 (2025-12-03) back to 2025-05-26. Open with `muse.read` for exact notes on releases before v4.0.0.
- `~/workspace/custom-skills/trendradar/README-EN-detail-history-community.md` — current community contacts, sponsors, SanFrame, latest releases, breaking-change index, and history summary. Open first for anything current.
- `~/workspace/custom-skills/trendradar/README-EN.md` — main English README; current defaults and local-copy status. Open before relying on any historical default here.

