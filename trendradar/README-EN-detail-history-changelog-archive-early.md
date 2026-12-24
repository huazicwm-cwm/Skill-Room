# TrendRadar README (English) — history archive (early releases)

Historical changelog from v3.5.0 (2025-12-03) back to the earliest entry, 2025-05-26, kept verbatim. `README-EN-detail-history-community.md` summarizes this material and holds the current community, sponsor, and latest-release notes; `README-EN.md` wins over anything here for current defaults. Releases from v4.0.0 onward, plus the acknowledgments, are in the archive listed at the end.

Historical upgrade instructions here (copy-replacing `main.py`, `push_window`, tool counts of 13/14, switches in `main.py`) describe their release era and are superseded. Entries keep their original order, which is not strictly chronological.

---

## Historical changelog archive (v3.5.0 and earlier)

### 2025/12/03 - v3.5.0

**🎉 Core Feature Enhancements**

1. **Multi-Account Push Support**
   - All push channels (Feishu, DingTalk, WeWork, Telegram, ntfy, Bark, Slack) support multiple account configuration
   - Use semicolon `;` to separate multiple accounts, e.g., `FEISHU_WEBHOOK_URL=url1;url2`
   - Automatic validation for paired configurations (e.g., Telegram's token and chat_id)

2. **Push Region Configuration**
   - Customize display order of all regions via `display.region_order` (v5.2.0, replaces `reverse_content_order`)
   - Control visibility of each region via `display.regions` (hotlist, new items, RSS, standalone, AI analysis)

3. **Global Filter Keywords**
   - Added `[GLOBAL_FILTER]` region marker for filtering unwanted content globally
   - Use cases: Filter ads, marketing, low-quality content, etc.

**🐳 Docker Dual-Path HTML Generation Optimization**

- **Bug Fix**: Resolved issue where `index.html` could not sync to host in Docker environment
- **Dual-Path Generation**: Daily summary HTML is generated to two locations simultaneously
  - `index.html` (project root): For GitHub Pages access
  - `output/index.html`: Accessible on host via Docker Volume mount
- **Compatibility**: Ensures web reports are accessible in Docker, GitHub Actions, and local environments

**🐳 Docker MCP Image Support**

- Added independent MCP service image `wantcat/trendradar-mcp`
- Supports Docker deployment of AI analysis features via HTTP interface (port 3333)
- Dual-container architecture: News push service and MCP service run independently, can be scaled and restarted separately
- See [Docker Deployment - MCP Service](README-EN-detail-configuration.md#6-docker-deployment) for details

**🌐 Web Server Support**

- Added built-in web server for browser access to generated reports
- Control via `manage.py` commands: `docker exec -it trendradar python manage.py start_webserver`
- Access URL: `http://localhost:8080` (port configurable)
- Security features: Static file service, directory restriction, localhost binding
- Supports both auto-start and manual control modes

**📖 Documentation Optimization**

- Added [Report Configuration](README-EN-detail-configuration.md#7-how-is-the-push-content-displayed) section: report-related parameter details
- Added [Push Window Configuration](README-EN-detail-configuration.md#8-when-will-i-receive-pushes) section: push_window configuration tutorial
- Added [Execution Frequency Configuration](README-EN-detail-configuration.md#9-how-often-does-it-run) section: Cron expression explanation and common examples
- Added [Multi-Account Push Configuration](README-EN-detail-configuration.md#10-push-to-multiple-groupsdevices) section: multi-account push configuration details
- Optimized all configuration sections: Unified "Configuration Location" instructions
- Simplified Quick Start configuration: Three core files at a glance
- Optimized [Docker Deployment](README-EN-detail-configuration.md#6-docker-deployment) section: Added image description, recommended git clone deployment, reorganized deployment methods

**🔧 Upgrade Instructions**:
- **GitHub Fork Users**: Update `main.py`, `config/config.yaml` (Added multi-account push support, existing single-account configuration unaffected)
- **Docker Users**: Update `.env`, `docker-compose.yml` or set environment variables `REVERSE_CONTENT_ORDER`, `MAX_ACCOUNTS_PER_CHANNEL`
- **Multi-Account Push**: New feature, disabled by default, existing single-account configuration unaffected


### 2025/11/28 - v3.4.1

**🔧 Format Optimization**

1. **Bark Push Enhancement**
   - Bark now supports Markdown rendering
   - Enabled native Markdown format: bold, links, lists, code blocks, etc.
   - Removed plain text conversion to fully utilize Bark's native rendering capabilities

2. **Slack Format Precision**
   - Use dedicated mrkdwn format for batch content processing
   - Improved byte size estimation accuracy (avoid message overflow)
   - Optimized link format: `<url|text>` and bold syntax: `*text*`

3. **Performance Improvement**
   - Format conversion completed during batching process, avoiding secondary processing
   - Accurate message size estimation reduces send failure rate

**🔧 Upgrade Instructions**:
- **GitHub Fork Users**: Update `main.py`，`config.yaml`


### 2025/11/26 - mcp-v1.0.3

  **MCP Module Update:**
  - Added date parsing tool resolve_date_range to resolve AI model date calculation inconsistencies
  - Support natural language date expression parsing (this week, last 7 days, last month, etc.)
  - Tool count increased from 13 to 14


### 2025/11/25 - v3.4.0

**🎉 Added Slack Push Support**

1. **Team Collaboration Push Channel**
   - Supports Slack Incoming Webhooks (globally popular team collaboration tool)
   - Centralized message management, suitable for team-shared trending news
   - Supports mrkdwn format (bold, links, etc.)

2. **Multiple Deployment Methods**
   - GitHub Actions: Configure `SLACK_WEBHOOK_URL` Secret
   - Docker: Environment variable `SLACK_WEBHOOK_URL`
   - Local: `config/config.yaml` configuration file


> 📖 **Detailed Configuration Tutorial**: [Quick Start - Slack Push](README-EN-detail-features-deployment-channels.md#-quick-start)

- Optimized the one-click installation experience for setup-windows.bat and setup-windows-en.bat

**🔧 Upgrade Instructions**:
- **GitHub Fork Users**: Update `main.py`, `config/config.yaml`, `.github/workflows/crawler.yml`


### 2025/11/24 - v3.3.0

**🎉 Added Bark Push Support**

1. **iOS Exclusive Push Channel**
   - Supports Bark push (based on APNs, iOS platform)
   - Free, open-source, clean, efficient, ad-free
   - Supports both official server and self-hosted server

2. **Multiple Deployment Methods**
   - GitHub Actions: Configure `BARK_URL` Secret
   - Docker: Environment variable `BARK_URL`
   - Local: `config/config.yaml` configuration file

> 📖 **Detailed Configuration Tutorial**: [Quick Start - Bark Push](README-EN-detail-features-deployment-channels.md#-quick-start)

**🐛 Bug Fix**
- Fixed issue where `ntfy_server_url` in `config.yaml` was ignored ([#345](https://github.com/sansan0/TrendRadar/issues/345))

**🔧 Upgrade Instructions**:
- **GitHub Fork Users**: Update `main.py`, `config/config.yaml`, `.github/workflows/crawler.yml`


### 2025/11/23 - v3.2.0

**🎯 New Advanced Customization Features**

1. **Keyword Sorting Priority Configuration**
   - Two sorting strategies: Popularity first vs Config order first
   - For different use cases: Hot topic tracking or personalized focus

2. **Display Count Precise Control**
   - Global config: Unified limit for all keywords
   - Individual config: Use `@number` syntax to set specific limits
   - Effectively control push length, highlight key content

> 📖 **Detailed Tutorial**: [Keyword Configuration - Advanced Settings](README-EN-detail-configuration.md#keyword-advanced-settings)

**🔧 Upgrade Instructions**:
- **GitHub Fork Users**: Update `main.py`, `config/config.yaml`

### 2025/11/22 - v3.1.1

- **Fixed data anomaly crash issue**: Resolved `'float' object has no attribute 'lower'` error encountered by some users in GitHub Actions environment
- Added dual protection mechanism: Filter invalid titles (None, float, empty strings) at data acquisition stage, with type checking at function call sites
- Enhanced system stability to ensure normal operation even when data sources return abnormal formats

**Upgrade Instructions** (GitHub Fork Users):
- Required update: `main.py`
- Recommended: Use minor version upgrade method - copy and replace the file above


### 2025/11/18 - mcp-v1.0.2

  **MCP Module Update:**
  - Fix issue where today's news query may return articles from past dates


### 2025/11/20 - v3.1.0

- **Added Personal WeChat Push Support**: WeWork application can push to personal WeChat without installing WeWork APP
- Supports two message formats: `markdown` (WeWork group bot) and `text` (personal WeChat app)
- Added `WEWORK_MSG_TYPE` environment variable configuration, supporting GitHub Actions, Docker, docker compose and other deployment methods
- `text` mode automatically strips Markdown syntax for clean plain text push
- See "Personal WeChat Push" configuration in Quick Start

**Upgrade Instructions** (GitHub Fork Users):
- Required updates: `main.py`, `config/config.yaml`
- Optional update: `.github/workflows/crawler.yml` (if using GitHub Actions)
- Recommended: Use minor version upgrade method - copy and replace the files above


### 2025/11/12 - v3.0.5

- Fixed email sending SSL/TLS port configuration logic error
- Optimized email service providers (QQ/163/126) to default use port 465 (SSL)
- **Added Docker environment variable support**: Core config items (`enable_crawler`, `report_mode`, `push_window`, etc.) support override via environment variables, solving config file modification issues for NAS users (see [🐳 Docker Deployment](README-EN-detail-configuration.md#6-docker-deployment) chapter)


### 2025/10/26 - mcp-v1.0.1

  **MCP Module Update:**
  - Fixed date query parameter passing error
  - Unified time parameter format for all tools


### 2025/10/31 - v3.0.4

- Solved Feishu error due to overly long push content, implemented batch pushing


### 2025/10/23 - v3.0.3

- Expanded ntfy error message display range


### 2025/10/21 - v3.0.2

- Fixed ntfy push encoding issue

### 2025/10/20 - v3.0.0

**Major Update - AI Analysis Feature Launched** ✨

- **Core Features**:
  - New MCP (Model Context Protocol) based AI analysis server
  - 13 smart analysis tools: basic query, smart search, advanced analysis, system management
  - Natural language interaction: Query and analyze news data through conversation
  - Multi-client support: Claude Desktop, Cherry Studio, Cursor, Cline, etc.

- **Analysis Capabilities**:
  - Topic trend analysis (popularity tracking, lifecycle, viral detection, trend prediction)
  - Data insights (platform comparison, activity stats, keyword co-occurrence)
  - Sentiment analysis, similar news finding, smart summary generation
  - Historical related news search, multi-mode search

- **Update Note**:
  - This is an independent AI analysis feature, does not affect existing push functionality
  - Optional use, no need to upgrade existing deployment


### 2025/10/15 - v2.4.4

- **Updates**:
  - Fixed ntfy push encoding issue + 1
  - Fixed push time window judgment issue

- **Upgrade Note**:
  - Recommended minor version upgrade


### 2025/10/10 - v2.4.3

> Thanks to [nidaye996](https://github.com/sansan0/TrendRadar/issues/98) for discovering the UX issue

- **Updates**:
  - Refactored "Silent Push Mode" naming to "Push Time Window Control", improving feature comprehension
  - Clarified push time window as optional additional feature, can work with three push modes
  - Improved comments and documentation, making feature positioning clearer

- **Upgrade Note**:
  - This is just refactoring, upgrade optional


### 2025/10/8 - v2.4.2

- **Updates**:
  - Fixed ntfy push encoding issue
  - Fixed missing config file issue
  - Optimized ntfy push effect
  - Added GitHub Pages image segmented export feature

- **Upgrade Note**:
  - Recommend major version update


### 2025/10/2 - v2.4.0

**Added ntfy Push Notification**

- **Core Features**:
  - Supports ntfy.sh public service and self-hosted servers

- **Use Cases**:
  - Suitable for privacy-conscious users (supports self-hosting)
  - Cross-platform push (iOS, Android, Desktop, Web)
  - No account registration needed (public servers)
  - Open-source and free (MIT License)

- **Upgrade Note**:
  - Recommend major version update


### 2025/09/26 - v2.3.2

- Fixed email notification config check being missed ([#88](https://github.com/sansan0/TrendRadar/issues/88))

**Fix Description**:
- Solved the issue where system still prompted "No webhook configured" even with correct email notification setup


### 2025/09/22 - v2.3.1

- **Added email push feature**, supports sending trending news reports to email
- **Smart SMTP Recognition**: Auto-detects Gmail, QQ Mail, Outlook, NetEase Mail and 10+ email service providers
- **Beautiful HTML Format**: Email content uses same HTML format as web version, well-formatted, mobile-adapted
- **Batch Sending Support**: Supports multiple recipients, separated by commas
- **Custom SMTP**: Can customize SMTP server and port
- Fixed Docker build network connection issue

**Usage Notes**:
- Use cases: Suitable for users needing email archiving, team sharing, scheduled reports
- Supported emails: Gmail, QQ Mail, Outlook/Hotmail, 163/126 Mail, Sina Mail, Sohu Mail, etc.

**Upgrade Note**:
- This update has many changes, if upgrading, recommend major version upgrade


### 2025/09/17 - v2.2.0

- Added one-click save news as image feature, easily share trending topics you care about

**Usage Notes**:
- Use case: After enabling web version feature (GitHub Pages)
- How to use: Open webpage on phone or PC, click "Save as Image" button at top
- Actual effect: System auto-creates beautiful image of current news report, saves to phone album or desktop
- Sharing convenience: Directly send this image to friends, Moments, or work groups, letting others see your discovered important info


### 2025/09/13 - v2.1.2

- Solved DingTalk push capacity limit causing news push failure (using batch push)


### 2025/09/04 - v2.1.1

- Fixed Docker unable to run properly on certain architectures
- Officially released official Docker image wantcat/trendradar, supports multi-architecture
- Optimized Docker deployment process, can use quickly without local build


### 2025/08/30 - v2.1.0

**Core Improvements**:
- **Push Logic Optimization**: Changed from "push every execution" to "controllable push within time window"
- **Time Window Control**: Can set push time range, avoid non-work hour disturbance
- **Push Frequency Options**: Supports single push or multiple pushes within time window

**Upgrade Note**:
- This feature is disabled by default, need to manually enable push time window control in config.yaml
- Upgrade requires updating both main.py and config.yaml files


### 2025/08/27 - v2.0.4

- This version is not a bug fix, but an important reminder
- Please keep webhooks properly, do not make public, do not make public, do not make public
- If you deployed this project on GitHub via fork, please put webhooks in GitHub Secret, not config.yaml
- If you already exposed webhooks or put them in config.yaml, suggest deleting and regenerating


### 2025/08/06 - v2.0.3

- Optimized GitHub Pages web version effect, convenient for mobile use


### 2025/07/28 - v2.0.2

- Refactored code
- Solved version number easily being missed for modification


### 2025/07/27 - v2.0.1

**Fixed Issues**:

1. Docker shell script line ending as CRLF causing execution exception issue
2. frequency_words.txt being empty causing news sending also empty logic issue
  - After fix, when you choose frequency_words.txt empty, will **push all news**, but limited by message push size, please adjust as follows
    - Option 1: Turn off mobile push, only choose GitHub Pages deployment (this is the way to get most complete info, will re-sort all platform trending by your **custom trending algorithm**)
    - Option 2: Reduce push platforms, prioritize **WeWork** or **Telegram**, these two pushes I made batch push feature (because batch push affects push experience, and only these two platforms give very little push capacity, so had to make batch push feature, but at least can ensure complete info)
    - Option 3: Can combine with Option 2, mode choose current or incremental can effectively reduce one-time push content


### 2025/07/17 - v2.0.0

**Major Refactoring**:
- Config management refactoring: All configs now managed through `config/config.yaml` file (main.py I still didn't split, convenient for you to copy and upgrade)
- Run mode upgrade: Supports three modes - `daily` (daily summary), `current` (current rankings), `incremental` (incremental monitoring)
- Docker support: Complete Docker deployment solution, supports containerized operation

**Config File Description**:
- `config/config.yaml` - Main config file (application settings, crawler config, notification config, platform config, etc.)
- `config/frequency_words.txt` - Keyword config (monitoring vocabulary settings)


### 2025/07/09 - v1.4.1

**New Feature**: Added incremental push (configure FOCUS_NEW_ONLY at top of main.py), this switch only cares about new topics not sustained heat, only sends notification when new content appears.

**Fixed Issue**: Under certain circumstances, some news containing special symbols caused occasional formatting exceptions.


### 2025/06/23 - v1.3.0

WeWork and Telegram push messages have length limits, I adopted splitting messages for pushing. Development docs see [WeWork](https://developer.work.weixin.qq.com/document/path/91770) and [Telegram](https://core.telegram.org/bots/api)


### 2025/06/21 - v1.2.1

Before this version, not only main.py needs copy replacement, crawler.yml also needs you to copy replacement
https://github.com/sansan0/TrendRadar/blob/master/.github/workflows/crawler.yml


### 2025/06/19 - v1.2.0

> Thanks to Claude Research for organizing various platform APIs, helping me quickly complete platform adaptation (although code is more redundant~

1. Supports Telegram, WeWork, DingTalk push channels, supports multi-channel config and simultaneous push


### 2025/06/18 - v1.1.0

> **200 stars⭐** reached, continue celebrating with everyone~

1. Important update, added weight, news you see now is hottest most concerned appearing at top
2. Updated documentation usage, because recently updated many features, and previous usage docs I was lazy wrote simple (see ⚙️ frequency_words.txt complete configuration tutorial below)


### 2025/06/16 - v1.0.0

1. Added project new version update reminder, default on, if want to turn off, can change "FEISHU_SHOW_VERSION_UPDATE": True to False in main.py


### 2025/06/13+14

1. Removed compatibility code, students who forked before, directly copying code will show exception on same day (will recover normal next day)
2. Feishu and html bottom added new news display


### 2025/06/09

**100 stars⭐** reached, writing small feature to celebrate

frequency_words.txt file added **required word** feature, using + sign

1. Required word syntax as follows:
   Tang Monk or Pig must both appear in title, will be included in push news

```
+Tang Monk
+Pig
```

2. Filter word priority higher:
   If title filter word matches Tang Monk reciting sutras, then even if required word has Tang Monk, also not display

```
+Tang Monk
!Tang Monk reciting sutras
```


### 2025/06/02

1. **Webpage** and **Feishu messages** support phone directly jumping to detailed news
2. Optimized display effect + 1


### 2025/05/26

1. Feishu message display effect optimized

---

## Detail Files

- `~/workspace/custom-skills/trendradar/README-EN-detail-history-changelog-archive.md` — acknowledgments with the early-supporter table, and the historical changelog from v6.12.0 / mcp-v4.2.0 (2026-11-21) back to v4.0.0 (2025-12-13). Open with `muse.read` for exact notes on those releases.
- `~/workspace/custom-skills/trendradar/README-EN-detail-history-community.md` — current community contacts, sponsors, SanFrame, latest releases, breaking-change index, and history summary. Open first for anything current.
- `~/workspace/custom-skills/trendradar/README-EN.md` — main English README; current defaults and local-copy status. Open before relying on any historical default here.
