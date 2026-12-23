# TrendRadar README (English) — detail

Full core-feature descriptions, Cloudflare Pages deployment, Quick Start, and per-channel GitHub Secrets setup (WeWork, personal WeChat, Feishu, DingTalk, Telegram, Email, ntfy, Bark, Slack, generic webhook).

Curated companion to `README-EN.md` in this directory; open the main file first for current defaults and breaking changes.

---

## ✨ Core Features

### **Multi-Platform Trending News Aggregation**

- Zhihu (知乎)
- Douyin (抖音)
- Bilibili Hot Search
- Wallstreetcn (华尔街见闻)
- Tieba (贴吧)
- Baidu Hot Search
- Yicai (财联社)
- Thepaper (澎湃新闻)
- Ifeng (凤凰网)
- Toutiao (今日头条)
- Weibo (微博)

Default monitoring of 11 mainstream platforms, with support for adding custom platforms.

> 💡 For detailed configuration, see [Configuration Guide - Platform Configuration](README-EN-detail-configuration.md#1-platform-configuration)

### **RSS Feed Support** (v4.5.0 New)

Supports RSS/Atom feed crawling, keyword-based grouping and statistics (consistent with trending format):

- **Unified Format**: RSS and trending use the same keyword matching and display format
- **Simple Config**: Add RSS sources directly in `config.yaml`
- **Merged Push**: Trending and RSS are merged into a single notification
- **Freshness Filter**: Automatically filters out articles older than a specified number of days to avoid repeated pushes. Supports both global default and per-feed settings

> 💡 RSS uses the same `frequency_words.txt` for keyword filtering as trending

### **Web Search Support** (v6.12.0 New)

As TrendRadar's **third data source** alongside hotlists and RSS feeds, Web Search works like a personal research assistant that checks the open web on schedule for specific topics you care about (regulations, company updates, open-source releases, official announcements):

- **Dedicated Display, Never Over-Filtered**: Because you explicitly choose each search topic, results appear in their own "Web Search" section and **bypass `frequency_words.txt` and AI filtering**
- **Simple Blank-Line Syntax**: Write topics in `config/search_queries.txt` separated by a blank line; supports handy modifiers like `site:gov.cn` (restrict to official sites), `-site:` (block domains), `!word` (exclude words), `@N` (item cap), and `~Nd` (freshness window)
- **Built-In Quality Funnel**: Fetches wide results and narrows them down by relevance score (`min_score`), site authority (`min_authority`), per-topic count cap (`max_items_per_topic`), and cross-day deduplication
- **Plain-Language Smart Queries**: Set `query_mode: "smart"` to write natural-language prompts — AI distills them into crisp search queries and caches them daily to avoid extra calls
- **Independent Scheduling & AI Synthesis**: Toggle `search` per time period in `timeline.yaml`, automatically include findings in AI analysis ("Web Search Topic Insights"), or run TrendRadar in **Web-Search-only mode**

> 💡 For step-by-step setup, see [Configuration Guide - Let TrendRadar search the web on a schedule](README-EN-detail-configuration.md#13-let-trendradar-search-the-web-on-a-schedule)

### **Visual Configuration Editor**

In Guided mode, try changing one news source or keyword and copy the corresponding file into your project. Return to the same browser to resume that step. Open **Changes & restore** to compare your edits with the bundled defaults.

Pro mode lets you edit all seven files side by side, including the main settings, timeline, keyword rules, search topics and three AI text files. Select a field or text section in the source to locate its form control. Edits in the form update the source.

The interface supports Simplified Chinese, Traditional Chinese, English, German, Japanese, Korean, Russian and Turkish. Configuration templates are available in Chinese and English.

👉 **Try it online**: [https://sansan0.github.io/TrendRadar/](https://sansan0.github.io/TrendRadar/)

<img src="/_image/editor.png" alt="Visual Configuration Editor" width="80%">

### **Smart Push Strategies**

**Three Push Modes**:

| Mode | Target Users | Push Feature |
|------|--------------|--------------|
| **Daily Summary** (daily) | Managers/Regular Users | Push all matched news of the day (includes previously pushed) |
| **Current Rankings** (current) | Content Creators | Push current ranking matches (continuously ranked news appear each time) |
| **Incremental Monitor** (incremental) | Traders/Investors | Push only new content, zero duplication |

> 💡 **Quick Selection Guide:**
> - Don't want duplicate news → Use `incremental`
> - Want complete ranking trends → Use `current`
> - Need daily summary reports → Use `daily`
>
> For detailed comparison and configuration, see [Configuration Guide - Push Mode Details](README-EN-detail-configuration.md#3-which-push-mode-should-i-choose)

**Additional Features** (Optional):

| Feature | Description | Default |
|---------|-------------|---------|
| **Scheduling System** | Per-day-of-week scheduling: assign different time periods, push modes, web search switches, and AI analysis strategies to each day (Mon–Sun). **Each period can independently set its filter method (keyword/AI) and interest focus**, enabling different content at different times. 5 built-in presets (always_on / morning_evening / office_hours / night_owl / custom), or define your own. Supports weekday vs weekend differentiation, cross-midnight periods, per-period once-only dedup, and overlap conflict detection (v6.0.0 + v6.5.0 + v6.12.0) | morning_evening |
| **Content Order Configuration** | Use `display.region_order` to adjust display order of all regions (hotlist, RSS, web search, new items, standalone, AI analysis); use `display.regions` to toggle each region on/off (v5.2.0 + v6.12.0) | See config |
| **Display Mode Switch** | `keyword`=group by keyword, `platform`=group by platform (v4.6.0 new) | keyword |

> 💡 For detailed configuration, see [Configuration Guide - Report Configuration](README-EN-detail-configuration.md#7-how-is-the-push-content-displayed) and [Configuration Guide - Scheduling System](README-EN-detail-configuration.md#8-when-will-i-receive-pushes)

### **Precise Content Filtering**

Set personal keywords (e.g., AI, BYD, Education Policy) to receive only relevant trending news, filtering out noise.

> 💡 **Basic Configuration**: [Keyword Configuration - Basic Syntax](README-EN-detail-configuration.md#keyword-basic-syntax)
>
> 💡 **Advanced Configuration**: [Keyword Configuration - Advanced Settings](README-EN-detail-configuration.md#keyword-advanced-settings)
>
> 💡 You can also skip filtering and receive all trending news (leave frequency_words.txt empty)


### **AI Smart News Filtering** (v6.5.0 New)

Describe your interests in natural language and let AI automatically classify news — replacing traditional keyword matching

- **Natural Language Interests**: Write your focus areas in everyday language in `ai_interests.txt`, no keyword syntax to learn
- **Two-Stage Smart Processing**: AI first extracts structured tags from interest descriptions, then batch-classifies and scores news against those tags
- **Score Threshold Control**: Fine-tune push quality with `ai_filter.min_score` — only highly relevant news gets delivered
- **Auto Fallback**: Automatically falls back to keyword matching if AI filtering fails, ensuring uninterrupted push delivery
- **Smart Tag Updates**: When interests change, AI evaluates the change magnitude to decide incremental or full reclassification
- **Flexible Switching**: `filter.method` supports `keyword` (default) and `ai` modes, Timeline can override per time period
- **Per-Period Personalization**: Different time periods can use different keyword files or AI interest descriptions. For example: mornings use a "tech keyword list" for quick filtering, evenings switch to "finance interests" for AI deep filtering

```yaml
# config.yaml quick enable example
filter:
  method: ai          # keyword (default) | ai
ai_filter:
  min_score: 6         # Minimum push score threshold (1-10)
```

> 💡 AI filtering shares model config with AI analysis/translation — just configure `ai.api_key` once

### **Trending Analysis**

Real-time tracking of news popularity changes helps you understand not just "what's trending" but "how trends evolve."

- **Timeline Tracking**: Records complete time span from first to last appearance
- **Popularity Changes**: Tracks ranking changes and appearance frequency across time periods
- **New Detection**: Real-time identification of emerging topics, marked with 🆕
- **Continuity Analysis**: Distinguishes between one-time hot topics and continuously developing news
- **Cross-Platform Comparison**: Same news across different platforms, showing media attention differences

> 💡 Push format reference: [Configuration Guide - Push Format Reference](README-EN-detail-configuration.md#5-what-will-the-messages-look-like)

### **Personalized Trending Algorithm**

No longer controlled by platform algorithms, TrendRadar reorganizes all trending searches

> 💡 Weight adjustment guide: [Configuration Guide - Advanced Configuration](README-EN-detail-configuration.md#4-how-to-adjust-hotness-algorithm)

### **Multi-Channel Multi-Account Push**

Supports **WeWork** (+ WeChat push solution), **Feishu**, **DingTalk**, **Telegram**, **Email**, **ntfy**, **Bark**, **Slack**, **Generic Webhook** (connect to Discord, IFTTT, or any platform) — messages delivered directly to phone and email.

> 💡 For detailed configuration, see [Configuration Guide - Multi-Account Push Configuration](README-EN-detail-configuration.md#10-push-to-multiple-groupsdevices)

### **AI Multi-Language Translation** (v5.2.0 New)

Translate push content into any language, breaking language barriers — whether reading domestic trends or subscribing to international news via RSS, access everything in your native language

- **One-Click Translation**: Set `ai_translation.enabled: true` and target language in `config.yaml`
- **Multi-Language Support**: Supports English, Korean, Japanese, French, and any other language
- **Smart Batch Processing**: Automatically batches translations to reduce API calls and save costs
- **Custom Style**: Customize translation style and terminology via `ai_translation_prompt.txt`
- **Shared Model Config**: Shares the `ai` config section with AI analysis feature

```yaml
# config.yaml quick enable example
ai_translation:
  enabled: true
  language: "English"  # Target translation language
```

> 💡 Translation shares model config with AI analysis — just configure `ai.api_key` once to use both features

**RSS Source References**: Here are some RSS feed collections for your reference
- [awesome-tech-rss](https://github.com/tuan3w/awesome-tech-rss) - Tech, startup, and programming blogs & media
- [awesome-rss-feeds](https://github.com/plenaryapp/awesome-rss-feeds) - Mainstream news media RSS from countries worldwide

> ⚠️ Some international media content may involve sensitive topics that AI models might refuse to translate. Please filter subscription sources based on your actual needs

### **HTML Report Browser Enhancement & Email Compatibility** (v6.6.0 New · v6.12.0 Overhaul)

Open the generated HTML report in a browser for a calm minimalist layout and rich micro-interactions (while emails receive a dedicated clean edition):

- **Unified Minimalist Design & Zero Emojis**: Clean hairline-bordered white cards with subtle semantic badges across Hotlist, RSS, Web Search, Standalone, New Items, and AI Analysis in both light and dark modes
- **Rank-Change Sparkline & Timestamp Popover**: Hover or click any hotlist rank pill to inspect its inverted-Y rank history chart and per-timestamp changes (including off-list gaps)
- **Header Metric Tooltips & Click-to-Jump**: Hover top-bar stats for breakdowns across all three data sources and click to jump directly to any section
- **Widescreen & Segmented Section Navigation**: Auto-switches to 1200px wide layout on desktop with smooth sliding section switcher and per-group tabs
- **Fast Reading & One-Click Copy**: Press `/` to filter titles and snippets live; copy items from hotlist numbers, RSS cards, search query chips, or AI insight blocks; frosted floating dock includes a live reading-progress ring and clickable shortcuts panel (`W`, `D`, `/`, `?`)
- **Email-Safe Sanitization**: Automatically strips scripts, interactive controls, and overlays before sending emails (~70%+ smaller, well below Gmail's 102KB clipping limit) while expanding all topics vertically

> 💡 Local browser reports keep full interactivity while email pushes stay lightweight and clean with zero broken buttons

### **Flexible Storage Architecture (v4.0.0 Major Update)**

**Multi-Backend Support**:
- **Remote Cloud Storage**: GitHub Actions environment default, supports S3-compatible protocols (R2/OSS/COS, etc.), data stored in cloud, keeping repository clean
- **Local SQLite**: Traditional SQLite database, stable and efficient (Docker/local deployment)
- **Auto Selection**: Auto-selects appropriate backend based on runtime environment

> 💡 For storage configuration details, see [Configuration Details - Storage Configuration](README-EN-detail-configuration.md#11-where-is-the-data-saved)

### **Multi-Platform Deployment**
- **GitHub Actions**: Cloud automated operations (7-day check-in cycle + remote cloud storage)
- **Docker Deployment**: Supports multi-architecture containerized operation
- **Local Running**: Python environment direct execution


### **AI Analysis Push (v5.0.0 New)**

Use AI models to deeply analyze push content, automatically generate trending insights report

- **Smart Analysis**: Automatically analyze trending topics, keyword popularity, cross-platform correlation, potential impact
- **Multiple providers** via LiteLLM, including DeepSeek, OpenAI, Gemini and local Ollama. Backup models are tried in order.
- **Independent Analysis Mode**: AI analysis scope can differ from push content — push only new items (less noise), while AI analyzes the full day's news (complete trend picture)
- **Flexible Push**: Choose original content only, AI analysis only, or both
- **Custom Prompts**: Customize analysis perspective via `config/ai_analysis_prompt.txt`

> 💡 Detailed configuration tutorial: [Let AI help me analyze hot topics](README-EN-detail-configuration.md#12-let-ai-help-me-analyze-hot-topics)

### **Independent Display Section (v5.0.0 New)**

Provide complete trending display for specified platforms, unaffected by keyword filtering

- **Full Trending**: Specified platforms show complete trending list, for users who want to see full rankings
- **RSS Independent Display**: RSS source content can be fully displayed, not limited by keywords
- **AI Deep Analysis**: Independently enable AI trend analysis on full hotlists, without displaying in push
- **Flexible Configuration**: Support configuring display platforms, RSS sources, max count

> 💡 Detailed configuration tutorial: [Report Configuration - Independent Display](README-EN-detail-configuration.md#7-how-is-the-push-content-displayed)

### **AI Smart Analysis (v3.0.0 New)**

Use an MCP client to query news and analyze trends. If your data lives on another computer or a VPS, connect via [HTTPS with a Bearer token](README-EN-detail-mcp-related.md#https-reverse-proxy) or an [SSH tunnel](README-EN-detail-mcp-related.md#ssh-tunnel) without exposing port 3333 to the public internet.

> **💡 Usage Tip**: AI features require local news data support
> - Project includes test data for immediate feature experience
> - Recommend deploying the project yourself to get more real-time data
>
> See [AI Analysis](README-EN-detail-mcp-related.md#-ai-analysis) for details

### **Web Deployment**

After running, the `index.html` generated in the root directory is the complete news report page.

> **Deployment**: Click **Use this template** to create your repository, then deploy to Cloudflare Pages or GitHub Pages.
>
> **💡 Tip**: Enable GitHub Pages for an online URL. Go to Settings → Pages to enable. [Preview Effect](https://sansan0.github.io/TrendRadar/)
>
> ⚠️ The GitHub Actions auto-storage feature has been discontinued (this approach caused excessive load on GitHub servers, affecting platform stability).

<a id="cloudflare-deploy"></a>

### ☁️ Auto-Deploy to Cloudflare Pages (Optional · Faster Access in China)

GitHub Pages can be slow to access from mainland China, while [Cloudflare Pages](https://pages.cloudflare.com/) offers more friendly access speeds. Once configured, GitHub Actions will automatically push the latest `index.html` to Cloudflare Pages on every run — no manual operation needed.

> **Prerequisite**: You have completed the [GitHub Actions deployment](#-quick-start) and can generate the web report normally.

**① Create a Cloudflare Pages project**

Log in to the [Cloudflare Dashboard](https://dash.cloudflare.com/) → **Workers & Pages** → **Create** → **Pages** → choose **Upload assets**, enter a project name (e.g. `trendradar`, remember it), and upload any file to complete the initial creation (it will be overwritten by Actions later).

**② Get your API Token and Account ID**

- **API Token**: Top-right avatar → **My Profile** → **API Tokens** → **Create Token** → **Create Custom Token**, set permissions to `Account` → `Cloudflare Pages` → `Edit`, then copy the token after creation (shown only once).
- **Account ID**: Found in the right sidebar of the **Workers & Pages** page (or at the bottom-right of any domain's **Overview** page).

**③ Add 3 Secrets to your GitHub repository**

Go to `Settings` → `Secrets and variables` → `Actions` → `New repository secret`, and add the following:

| Name | Secret (Value) |
|:---|:---|
| `CLOUDFLARE_API_TOKEN` | The API Token created above |
| `CLOUDFLARE_ACCOUNT_ID` | Your Cloudflare Account ID |
| `CLOUDFLARE_PROJECT_NAME` | Your Cloudflare Pages project name (e.g. `trendradar`) |

Once configured, the next GitHub Actions run will deploy automatically, accessible at `https://<project-name>.pages.dev`.

> 💡 **Note**: If any of the three secrets is missing, Cloudflare deployment is skipped automatically without affecting news push or other features. To bind a custom domain, configure it under **Custom domains** in your Pages project.

### **Reduce APP Dependencies**

Transform from "algorithm recommendation captivity" to "actively getting the information you want"

**Target Users:** Investors, content creators, PR professionals, news-conscious general users

**Typical Scenarios:** Stock investment monitoring, brand sentiment tracking, industry trend watching, lifestyle news gathering


| Web Effect (Email Push) | Feishu Push Effect | AI Analysis Push Effect |
|:---:|:---:|:---:|
| ![Web Effect](_image/github-pages.png) | ![Feishu Push Effect](_image/feishu.jpg) | ![AI Analysis Push Effect](_image/ai.jpg) |


<br>

## 🚀 Quick Start

> **Reminder**: You should first **[check the latest official documentation](https://github.com/sansan0/TrendRadar?tab=readme-ov-file)** to ensure the configuration steps are up to date.

### Choose the Deployment Method That Fits You

#### Ⓐ Option A: Docker Deployment (Recommended 🔥)

* **Features**: More stable than GitHub Actions
* **Best for**: Users with their own server, NAS, or an always-on PC

👉 **[Jump to Docker Deployment Tutorial](README-EN-detail-configuration.md#6-docker-deployment)**

#### Ⓑ Option B: GitHub Actions Deployment (This Chapter ⬇️)

* **Features**: Data is stored in **Remote Cloud Storage** (no longer written to Git repo)
* **Storage**: Configure cloud storage service (e.g. Cloudflare R2, Alibaba Cloud OSS, Tencent Cloud COS, etc.)
* **Note**: Requires periodic check-in renewal (every 7 days)

<a id="local-deploy"></a>

#### Ⓒ Option C: Local Deployment (uv)

* **Features**: Run directly on your machine, no Docker needed, great for development or Docker-free environments
* **Best for**: Windows / Mac / Linux users (no Python required, uv manages it automatically)
* **Steps**:

   **1. Install uv** (skip if already installed, no Python required)

   ```bash
   # macOS / Linux
   curl -LsSf https://astral.sh/uv/install.sh | sh

   # Windows (PowerShell)
   powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
   ```

   **2. Clone and run**

   ```bash
   git clone https://github.com/sansan0/TrendRadar.git
   cd TrendRadar
   uv sync          # Automatically installs Python and project dependencies
   uv run python -m trendradar
   ```

   > 💡 **Tips**:
   > - uv automatically manages Python versions, no manual Python installation needed
   > - Windows users can also double-click `setup-windows.bat` (or `setup-windows-en.bat`) for one-click setup
   > - Mac users can use `bash setup-mac.sh`
   > - Before running, edit `config/config.yaml` to set up push channels and other settings, refer to the basic configuration flow below

### 1️⃣ Step 1: Get project code

   Click the green **[Use this template]** button in the upper right corner of this repository → select "Create a new repository".

   > ⚠️ Note:
   > - Any mention of "Fork" in this document can be understood as "Use this template"
   > - Using Fork may cause runtime issues, see [Issue #606](https://github.com/sansan0/TrendRadar/issues/606)

   <br>

### 2️⃣ Step 2: Setup GitHub Secrets

   In your Forked repository, go to `Settings` > `Secrets and variables` > `Actions` > `New repository secret`

   **📌 Important Instructions (Please Read Carefully):**

   - **One Name for One Secret**: For each configuration item, click the "New repository secret" button once and fill in a pair of "Name" and "Secret"
   - **Cannot See Value After Saving is Normal**: For security reasons, after saving, you can only see the Name when re-editing, but not the Secret value
   - **DO NOT Create Custom Names**: The Secret Name must **strictly use** the names listed below (e.g., `WEWORK_WEBHOOK_URL`, `FEISHU_WEBHOOK_URL`, etc.). Do not modify or create new names arbitrarily, or the system will not recognize them
   - **Can Configure Multiple Platforms**: The system will send notifications to all configured platforms

   **Configuration Example:**

   <img src="_image/secrets.png" alt="GitHub Secrets Configuration Example"/>

   As shown above, each row is a configuration item:
   - **Name**: Must use the fixed names listed in the expanded sections below (e.g., `WEWORK_WEBHOOK_URL`)
   - **Secret (Value)**: Fill in the actual content obtained from the corresponding platform (e.g., Webhook URL, Token, etc.)

   <br>

<details>
<summary> <strong>👉 Click to expand: WeWork Bot</strong> (Simplest and fastest configuration)</summary>
<br>

**GitHub Secret Configuration (⚠️ Name must match exactly):**
- **Name**: `WEWORK_WEBHOOK_URL` (Please copy and paste this name, do not type manually to avoid typos)
- **Secret (Value)**: Your WeWork bot Webhook address

<br>

**Bot Setup Steps:**

#### Mobile Setup:
1. Open WeWork App → Enter target internal group chat
2. Click "…" button at top right → Select "Message Push"
3. Click "Add" → Name input "TrendRadar"
4. Copy Webhook address, click save, paste the copied content into GitHub Secret above

#### PC Setup Process Similar
</details>

<details>
<summary> <strong>👉 Click to expand: Personal WeChat Push</strong> (Based on WeWork app, push to personal WeChat)</summary>
<br>

> This solution is based on WeWork's plugin mechanism. The push style is plain text (no markdown format), but it can push directly to personal WeChat without installing WeWork App.

**GitHub Secret Configuration (⚠️ Name must match exactly):**
- **Name**: `WEWORK_WEBHOOK_URL` (Please copy and paste this name, do not type manually)
- **Secret (Value)**: Your WeWork app Webhook address

- **Name**: `WEWORK_MSG_TYPE` (Please copy and paste this name, do not type manually)
- **Secret (Value)**: `text`

<br>

**Setup Steps:**

1. Complete the WeWork bot Webhook setup above
2. Add `WEWORK_MSG_TYPE` Secret with value `text`
3. Follow the image below to link personal WeChat
4. After configuration, WeWork App can be deleted from phone

<img src="_image/wework.png" title="Personal WeChat Push Configuration"/>

**Notes**:
- Uses the same Webhook address as WeWork bot
- Difference is message format: `text` for plain text, `markdown` for rich text (default)
- Plain text format will automatically remove all markdown syntax (bold, links, etc.)

</details>

<details>
<summary> <strong>👉 Click to expand: Feishu Bot</strong> (Message display is relatively friendly)</summary>
<br>

> **Note**: The original "Feishu BotBuilder" will be discontinued on June 30, 2026. Please use the **Custom Group Bot** method below. Existing BotBuilder webhook URLs will no longer work and need to be reconfigured.

**Note**: If **AI Analysis** is enabled, Feishu push notifications may occasionally (approx. 5% probability) experience a few minutes of delay. This is likely due to the platform's internal compliance auditing for AI-generated content.

**GitHub Secret Configuration (⚠️ Name must match exactly):**
- **Name**: `FEISHU_WEBHOOK_URL` (Please copy and paste this name, do not type manually)
- **Secret (Value)**: Your Feishu custom bot Webhook address (format: `https://open.feishu.cn/open-apis/bot/v2/hook/xxxxxxxxx`)

**Configuration Steps:**

1. Enter the target group, click the **More** button at the top right of the group, and click **Settings**.

![Group Settings](_image/feishu-bot/step1-group-settings.png)

2. In the **Settings** panel on the right, click **Group Bots**.

![Group Bots](_image/feishu-bot/step2-group-bot.png)

3. In the **Group Bots** panel, click **Add Bot**.

4. In the **Add Bot** dialog, find and click **Custom Bot**.

![Select Custom Bot](_image/feishu-bot/step3-custom-bot.png)

5. Set the custom bot's avatar, name (e.g., "TrendRadar Trending Monitor") and description, then click **Add**.

![Set Bot Info](_image/feishu-bot/step4-set-name.png)

6. Copy the custom bot's **webhook address**, and click **Done**.

> ⚠️ Please keep this webhook address safe. Do not publish it on GitHub, blogs, or any publicly accessible websites to prevent unauthorized use.

![Copy Webhook URL](_image/feishu-bot/step5-webhook-url.png)

7. Configure the copied Webhook address in GitHub Secrets as `FEISHU_WEBHOOK_URL`.

> 💡 After configuration, you can click the bot avatar next to the group name to enter the custom bot details page and manage its settings.
>
> 📖 Official documentation: [Custom Bot Guide](https://open.feishu.cn/document/client-docs/bot-v3/add-custom-bot)

</details>

<details>
<summary> <strong>👉 Click to expand: DingTalk Bot</strong></summary>
<br>

**GitHub Secret Configuration (⚠️ Name must match exactly):**
- **Name**: `DINGTALK_WEBHOOK_URL` (Please copy and paste this name, do not type manually)
- **Secret (Value)**: Your DingTalk bot Webhook address

<br>

**Bot Setup Steps:**

1. **Create Bot (PC Only)**:
   - Open DingTalk PC client, enter target group chat
   - Click group settings icon (⚙️) → Scroll down to find "Bot" and click
   - Select "Add Bot" → "Custom"

2. **Configure Bot**:
   - Set bot name
   - **Security Settings**:
     - **Custom Keywords**: Set "Trending" or "热点"

3. **Complete Setup**:
   - Check service terms agreement → Click "Done"
   - Copy the obtained Webhook URL
   - Put URL into GitHub Secrets `DINGTALK_WEBHOOK_URL`

**Note**: Mobile can only receive messages, cannot create new bots.
</details>

<details>
<summary> <strong>👉 Click to expand: Telegram Bot</strong></summary>
<br>

**GitHub Secret Configuration (⚠️ Name must match exactly):**
- **Name**: `TELEGRAM_BOT_TOKEN` (Please copy and paste this name, do not type manually)
- **Secret (Value)**: Your Telegram Bot Token

- **Name**: `TELEGRAM_CHAT_ID` (Please copy and paste this name, do not type manually)
- **Secret (Value)**: Your Telegram Chat ID

**Note**: Telegram requires **two** Secrets, please click "New repository secret" button twice to add them separately

<br>

**Bot Setup Steps:**

1. **Create Bot**:
   - Search `@BotFather` in Telegram (note case, has blue verification checkmark, shows ~37849827 monthly users, this is official, beware of fake accounts)
   - Send `/newbot` command to create new bot
   - Set bot name (must end with "bot", easily runs into duplicate names, so think creatively)
   - Get Bot Token (format like: `123456789:AAHfiqksKZ8WmR2zSjiQ7_v4TMAKdiHm9T0`)

2. **Get Chat ID**:

   **Method 1: Via Official API**
   - First send a message to your bot
   - Visit: `https://api.telegram.org/bot<Your Bot Token>/getUpdates`
   - Find the number in `"chat":{"id":number}` in returned JSON

   **Method 2: Using Third-Party Tool**
   - Search `@userinfobot` and send `/start`
   - Get your user ID as Chat ID

3. **Configure to GitHub**:
   - `TELEGRAM_BOT_TOKEN`: Fill in Bot Token from step 1
   - `TELEGRAM_CHAT_ID`: Fill in Chat ID from step 2
</details>

<details>
<summary> <strong>👉 Click to expand: Email Push</strong> (Supports all mainstream email providers)</summary>
<br>

- Note: To prevent email bulk sending abuse, current bulk sending allows all recipients to see each other's email addresses.
- If you haven't configured email sending before, not recommended to try

> ⚠️ **Important Configuration Dependency**: Email push requires HTML report file. Make sure `storage.formats.html` is set to `true` in `config/config.yaml`:
> ```yaml
> storage:
>   formats:
>     sqlite: true
>     txt: false
>     html: true   # Must be enabled, otherwise email push will fail
> ```
> If set to `false`, email push will report error: `Error: HTML file does not exist or not provided: None`

<br>

**GitHub Secret Configuration (⚠️ Name must match exactly):**
- **Name**: `EMAIL_FROM` (Please copy and paste this name, do not type manually)
- **Secret (Value)**: Sender email address

- **Name**: `EMAIL_PASSWORD` (Please copy and paste this name, do not type manually)
- **Secret (Value)**: Email password or authorization code

- **Name**: `EMAIL_TO` (Please copy and paste this name, do not type manually)
- **Secret (Value)**: Recipient email address (multiple separated by comma, or can be same as EMAIL_FROM to send to yourself)

- **Name**: `EMAIL_SMTP_SERVER` (Optional, please copy and paste this name)
- **Secret (Value)**: SMTP server address (leave empty for auto-detection)

- **Name**: `EMAIL_SMTP_PORT` (Optional, please copy and paste this name)
- **Secret (Value)**: SMTP port (leave empty for auto-detection)

**Note**: Email push requires at least **3 required** Secrets (EMAIL_FROM, EMAIL_PASSWORD, EMAIL_TO), the last two are optional

<br>

**Supported Email Providers** (Auto-detect SMTP config):

| Provider | Domain | SMTP Server | Port | Encryption |
|----------|--------|-------------|------|-----------|
| **Gmail** | gmail.com | smtp.gmail.com | 587 | TLS |
| **QQ Mail** | qq.com | smtp.qq.com | 465 | SSL |
| **Outlook** | outlook.com | smtp-mail.outlook.com | 587 | TLS |
| **Hotmail** | hotmail.com | smtp-mail.outlook.com | 587 | TLS |
| **Live** | live.com | smtp-mail.outlook.com | 587 | TLS |
| **163 Mail** | 163.com | smtp.163.com | 465 | SSL |
| **126 Mail** | 126.com | smtp.126.com | 465 | SSL |
| **Sina Mail** | sina.com | smtp.sina.com | 465 | SSL |
| **Sohu Mail** | sohu.com | smtp.sohu.com | 465 | SSL |
| **189 Mail** | 189.cn | smtp.189.cn | 465 | SSL |
| **Aliyun Mail** | aliyun.com | smtp.aliyun.com | 465 | TLS |
| **Yandex Mail** | yandex.com | smtp.yandex.com | 465 | TLS |
| **iCloud Mail** | icloud.com | smtp.mail.me.com | 587 | SSL |

> **Auto-detect**: When using above emails, no need to manually configure `EMAIL_SMTP_SERVER` and `EMAIL_SMTP_PORT`, system auto-detects.
>
> **Feedback Notice**:
> - If you successfully test with **other email providers**, please open an [Issue](https://github.com/sansan0/TrendRadar/issues) to let us know, we'll add to support list
> - If above email configurations are incorrect or unusable, please also open an [Issue](https://github.com/sansan0/TrendRadar/issues) for feedback to help improve the project
>
> **Special Thanks**:
> - Thanks to [@DYZYD](https://github.com/DYZYD) for contributing 189 Mail (189.cn) configuration and completing self-send-receive testing ([#291](https://github.com/sansan0/TrendRadar/issues/291))
> - Thanks to [@longzhenren](https://github.com/longzhenren) for contributing Aliyun Mail (aliyun.com) configuration and completing testing ([#344](https://github.com/sansan0/TrendRadar/issues/344))
> - Thanks to [@ACANX](https://github.com/ACANX) for contributing Yandex Mail (yandex.com) configuration and completing testing ([#663](https://github.com/sansan0/TrendRadar/issues/663))
> - Thanks to [@Sleepy-Tianhao](https://github.com/Sleepy-Tianhao) for contributing iCloud Mail (icloud.com) configuration and completing testing ([#728](https://github.com/sansan0/TrendRadar/issues/728))

**Common Email Settings:**

#### QQ Mail:
1. Login QQ Mail web version → Settings → Account
2. Enable POP3/SMTP service
3. Generate authorization code (16-letter code)
4. `EMAIL_PASSWORD` fill authorization code, not QQ password

#### Gmail:
1. Enable two-step verification
2. Generate app-specific password
3. `EMAIL_PASSWORD` fill app-specific password

#### 163/126 Mail:
1. Login web version → Settings → POP3/SMTP/IMAP
2. Enable SMTP service
3. Set client authorization code
4. `EMAIL_PASSWORD` fill authorization code
<br>

**Advanced Configuration**:
If auto-detect fails, manually configure SMTP:
- `EMAIL_SMTP_SERVER`: Like smtp.gmail.com
- `EMAIL_SMTP_PORT`: Like 587 (TLS) or 465 (SSL)
<br>

**Multiple Recipients (note: English comma separator)**:
- EMAIL_TO="user1@example.com,user2@example.com,user3@example.com"

</details>

<details>
<summary> <strong>👉 Click to expand: ntfy Push</strong> (Open-source, free, self-hostable)</summary>
<br>

**Two Usage Methods:**

### Method 1: Free Use (Recommended for Beginners) 🆓

**Features**:
- ✅ No account registration, use immediately
- ✅ 250 messages/day (enough for 90% users)
- ✅ Topic name is "password" (need to choose hard-to-guess name)
- ⚠️ Messages unencrypted, not for sensitive info, but suitable for our non-sensitive project info

**Quick Start:**

1. **Download ntfy App**:
   - Android: [Google Play](https://play.google.com/store/apps/details?id=io.heckel.ntfy) / [F-Droid](https://f-droid.org/en/packages/io.heckel.ntfy/)
   - iOS: [App Store](https://apps.apple.com/us/app/ntfy/id1625396347)
   - Desktop: Visit [ntfy.sh](https://ntfy.sh)

2. **Subscribe to Topic** (choose a hard-to-guess name):
   ```
   Suggested format: trendradar-{your initials}-{random numbers}

   Cannot use Chinese

   ✅ Good example: trendradar-zs-8492
   ❌ Bad example: news, alerts (too easy to guess)
   ```

3. **Configure GitHub Secret (⚠️ Name must match exactly)**:
   - **Name**: `NTFY_TOPIC` (Please copy and paste this name, do not type manually)
   - **Secret (Value)**: Fill in your subscribed topic name

   - **Name**: `NTFY_SERVER_URL` (Optional, please copy and paste this name)
   - **Secret (Value)**: Leave empty (default uses ntfy.sh)

   - **Name**: `NTFY_TOKEN` (Optional, please copy and paste this name)
   - **Secret (Value)**: Leave empty

   **Note**: ntfy requires at least 1 required Secret (NTFY_TOPIC), the last two are optional

4. **Test**:
   ```bash
   curl -d "Test message" ntfy.sh/your-topic-name
   ```

---

### Method 2: Self-Hosting (Complete Privacy Control) 🔒

**Target Users**: Have server, pursue complete privacy, strong technical ability

**Advantages**:
- ✅ Completely open-source (Apache 2.0 + GPLv2)
- ✅ Complete data self-control
- ✅ No restrictions
- ✅ Zero cost

**Docker One-Click Deploy**:
```bash
docker run -d \
  --name ntfy \
  -p 80:80 \
  -v /var/cache/ntfy:/var/cache/ntfy \
  binwiederhier/ntfy \
  serve --cache-file /var/cache/ntfy/cache.db
```

**Configure TrendRadar**:
```yaml
NTFY_SERVER_URL: https://ntfy.yourdomain.com
NTFY_TOPIC: trendradar-alerts  # Self-hosting can use simple name
NTFY_TOKEN: tk_your_token  # Optional: Enable access control
```

**Subscribe in App**:
- Click "Use another server"
- Enter your server address
- Enter topic name
- (Optional) Enter login credentials

---

**FAQ:**

<details>
<summary><strong>Q1: Is the free version enough?</strong></summary>

250 messages/day is enough for most users. With 30-minute crawl intervals, about 48 pushes/day, completely sufficient.
</details>

<details>
<summary><strong>Q2: Is the Topic name really secure?</strong></summary>

If you choose a random, sufficiently long name (like `trendradar-zs-8492-news`), brute force is nearly impossible:
- ntfy has strict rate limiting (1 request/second)
- 64 character choices (A-Z, a-z, 0-9, _, -)
- 10 random characters have 64^10 possibilities (would take years to crack)
</details>

---

**Recommended Choice:**

| User Type | Recommended | Reason |
|-----------|-------------|--------|
| Regular Users | Method 1 (Free) | Simple, fast, enough |
| Technical Users | Method 2 (Self-Host) | Complete control, unlimited |
| High-Frequency Users | Method 3 (Paid) | Check official website |

**Related Links:**
- [ntfy Official Docs](https://docs.ntfy.sh/)
- [Self-Hosting Tutorial](https://docs.ntfy.sh/install/)
- [GitHub Repository](https://github.com/binwiederhier/ntfy)

</details>

<details>
<summary>👉 Click to expand: <strong>Bark Push</strong> (iOS exclusive, clean & efficient)</summary>
<br>

**GitHub Secret Configuration (⚠️ Name must be exact):**
- **Name**: `BARK_URL` (copy and paste this name, don't type manually)
- **Secret**: Your Bark push URL

<br>

**Bark Introduction:**

Bark is a free open-source push tool for iOS platform, featuring simplicity, speed, and no ads.

**Usage Methods:**

### Method 1: Use Official Server (Recommended for beginners) 🆓

1. **Download Bark App**:
   - iOS: [App Store](https://apps.apple.com/us/app/bark-customed-notifications/id1403753865)

2. **Get Push URL**:
   - Open Bark App
   - Copy the push URL displayed on the home page (format: `https://api.day.app/your_device_key`)
   - Configure the URL to GitHub Secrets as `BARK_URL`

### Method 2: Self-Hosted Server (Complete Privacy Control) 🔒

**Suitable for**: Users with servers, pursuing complete privacy, strong technical skills

**Docker One-Click Deployment**:
```bash
docker run -d \
  --name bark-server \
  -p 8080:8080 \
  finab/bark-server
```

**Configure TrendRadar**:
```yaml
BARK_URL: http://your-server-ip:8080/your_device_key
```

---

**Notes:**
- ✅ Bark uses APNs push, max 4KB per message
- ✅ Supports automatic batch sending, no worry about long messages
- ✅ Push format is Markdown (sent in the Bark `markdown` payload field)
- ⚠️ Only supports iOS platform

**Related Links:**
- [Bark Official Website](https://bark.day.app/)
- [Bark GitHub Repository](https://github.com/Finb/Bark)
- [Bark Server Self-Hosting Tutorial](https://github.com/Finb/bark-server)

</details>

<details>
<summary>👉 Click to expand: <strong>Slack Push</strong></summary>
<br>

**GitHub Secret Configuration (⚠️ Name must be exact):**
- **Name**: `SLACK_WEBHOOK_URL` (copy and paste this name, don't type manually)
- **Secret**: Your Slack Incoming Webhook URL

<br>

**Slack Introduction:**

Slack is a team collaboration tool, Incoming Webhooks can push messages to Slack channels.

**Setup Steps:**

### Step 1: Create Slack App

1. **Visit Slack API Page**:
   - Open https://api.slack.com/apps?new_app=1
   - Login to your Slack workspace if not logged in

2. **Choose Creation Method**:
   - Click **"From scratch"**

3. **Fill in App Information**:
   - **App Name**: Enter app name (e.g., `TrendRadar` or `Hot News Monitor`)
   - **Workspace**: Select your workspace from dropdown
   - Click **"Create App"** button

### Step 2: Enable Incoming Webhooks

1. **Navigate to Incoming Webhooks**:
   - Find and click **"Incoming Webhooks"** in left menu

2. **Enable Feature**:
   - Find **"Activate Incoming Webhooks"** toggle
   - Switch from `OFF` to `ON`
   - Page will auto-refresh showing new configuration options

### Step 3: Generate Webhook URL

1. **Add New Webhook**:
   - Scroll to page bottom
   - Click **"Add New Webhook to Workspace"** button

2. **Select Target Channel**:
   - System will show authorization page
   - Select channel to receive messages from dropdown (e.g., `#hot-news`)
   - ⚠️ For private channels, must join the channel first

3. **Authorize App**:
   - Click **"Allow"** button to complete authorization
   - System will auto-redirect back to config page

### Step 4: Copy and Save Webhook URL

1. **View Generated URL**:
   - In "Webhook URLs for Your Workspace" section
   - You'll see the newly generated Webhook URL
   - Format: `https://hooks.slack.com/services/T00000000/B00000000/XXXXXXXXXXXXXXXXXXXXXXXX`

2. **Copy URL**:
   - Click **"Copy"** button on the right of URL
   - Or manually select and copy URL

3. **Configure to TrendRadar**:
   - **GitHub Actions**: Add URL to GitHub Secrets as `SLACK_WEBHOOK_URL`
   - **Local Testing**: Fill URL in `config/config.yaml` `slack_webhook_url` field
   - **Docker Deployment**: Add URL to `docker/.env` file as `SLACK_WEBHOOK_URL` variable

---

**Notes:**
- ✅ Supports Markdown format (auto-converts to Slack mrkdwn)
- ✅ Supports automatic batch sending (4KB per batch)
- ✅ Suitable for team collaboration, centralized message management
- ⚠️ Webhook URL contains secret key, never make it public

**Message Format Preview:**
```
*[Batch 1/2]*

📊 *Trending Topics Statistics*

🔥 *[1/3] AI ChatGPT* : 2 articles

  1. [Baidu Hot] 🆕 ChatGPT-5 Official Release *[1]* - 09:15 (1 time)

  2. [Toutiao] AI Chip Stocks Surge *[3]* - [08:30 ~ 10:45] (3 times)
```

**Related Links:**
- [Slack Incoming Webhooks Official Docs](https://api.slack.com/messaging/webhooks)
- [Slack API App Management](https://api.slack.com/apps)

</details>

<details>
<summary>👉 Click to expand: <strong>Generic Webhook Push</strong> (Supports Discord, Matrix, IFTTT, etc.)</summary>
<br>

**GitHub Secret Configuration (⚠️ Name must be exact):**
- **Name**: `GENERIC_WEBHOOK_URL` (copy and paste this name, don't type manually)
- **Secret**: Your Webhook URL

- **Name**: `GENERIC_WEBHOOK_TEMPLATE` (optional, copy and paste this name)
- **Secret**: JSON template string, supports `{title}` and `{content}` placeholders

<br>

**Generic Webhook Introduction:**

Generic Webhook supports any platform that accepts HTTP POST requests, including but not limited to:
- **Discord**: Push to channels via Webhook
- **Matrix**: Push via Webhook bridge
- **IFTTT**: Trigger automation workflows
- **Custom Services**: Any custom service supporting Webhooks

**Configuration Examples:**

### Discord Configuration

1. **Get Webhook URL**:
   - Go to Discord Server Settings → Integrations → Webhooks
   - Create new Webhook, copy URL

2. **Configure Template**:
   ```json
   {"content": "{content}"}
   ```

3. **GitHub Secret Configuration**:
   - `GENERIC_WEBHOOK_URL`: Discord Webhook URL
   - `GENERIC_WEBHOOK_TEMPLATE`: `{"content": "{content}"}`

### Custom Templates

Templates support two placeholders:
- `{title}` - Message title
- `{content}` - Message content

**Template Examples**:
```json
# Default format (used when empty)
{"title": "{title}", "content": "{content}"}

# Discord format
{"content": "{content}"}

# Custom format
{"text": "{content}", "username": "TrendRadar"}
```

---

**Notes:**
- ✅ Supports Markdown format (same as WeWork format)
- ✅ Supports automatic batch sending
- ✅ Supports multi-account configuration (use `;` separator)
- ⚠️ Template must be valid JSON format
- ⚠️ Different platforms have different message format requirements, please refer to target platform documentation

</details>

> ⚠️ Note:
> - For first deployment, suggest completing **GitHub Secrets** configuration first (choose one push platform), then jump to [Step 3] to test push success.
> - **Don't modify** `config/config.yaml` and `frequency_words.txt` temporarily, adjust these configs after push test succeeds as needed.

   <br>

### 3️⃣ Step 3: Manual Test News Push

   > ⚠️ Reminder:
   > - Complete Step 1-2 first, then test immediately! Test success first, then adjust configuration (Step 4) as needed.
   > - IMPORTANT: Enter your own forked project, not this project!

   **How to find your Actions page**:

   - **Method 1**: Open your forked project homepage, click the **Actions** tab at the top
   - **Method 2**: Direct access `https://github.com/YourUsername/TrendRadar/actions`

   **Example comparison**:
   - ❌ Author's project: `https://github.com/sansan0/TrendRadar/actions`
   - ✅ Your project: `https://github.com/YourUsername/TrendRadar/actions`

   **Testing steps**:
   1. Enter your project's Actions page
   2. Find **"Hot News Crawler"** and click in
      - If you don't see this text, refer to [#109](https://github.com/sansan0/TrendRadar/issues/109) to solve
   3. Click **"Run workflow"** button on the right to run
   4. Wait about 1 minute, messages will be pushed to your configured platform

   > ⚠️ Note:
   > - Don't test too frequently to avoid triggering GitHub Actions limits
   > - After clicking Run workflow, you need to **refresh the browser page** to see the new run record

   <br>

### 4️⃣ Step 4: Configuration Notes (Optional)

   The default configuration is ready to use. If you need personalized adjustments, just understand the following files:

   | File | Purpose |
   |------|---------|
   | `config/config.yaml` | Main config file: push mode, time window, platform list, hotspot weights, etc. |
   | `config/frequency_words.txt` | Keyword file: set your interested keywords, filter push content |
   | `.github/workflows/crawler.yml` | Execution frequency: control how often to run (⚠️ modify carefully) |

   👉 **Detailed Configuration Tutorial**: [Configuration Guide](README-EN-detail-configuration.md#configuration-guide)

   <br>

### 5️⃣ Step 5: GitHub Actions Check-In & Remote Cloud Storage

   **v4.0.0 Important Change**: Introduced the "Activity Detection" mechanism; GitHub Actions need periodic check-ins to maintain operation.

   - **Running Cycle**: Valid for **7 days**—service will automatically suspend when countdown ends.
   - **Renewal Method**: Manually trigger the "Check In" workflow on the Actions page to reset the 7-day validity period.
   - **Operation Path**: `Actions` → `Check In` → `Run workflow`
   - **Design Philosophy**:
     - If you forget for 7 days, maybe you don't really need it. Letting it stop is a digital detox, freeing you from the constant impact.
     - GitHub Actions is a valuable public computing resource. The check-in mechanism aims to prevent wasted computing cycles, ensuring resources are allocated to truly active users who need them. Thank you for your understanding and support.

   ---

   **You can also choose NOT to configure remote cloud storage**, but then you will be in **Lite Mode** with some advanced features unavailable.

   **Two Deployment Modes Comparison:**

   | Mode | Configuration Required | Features |
   |------|------------------------|----------|
   | **Lite Mode** | No storage configuration needed | Real-time crawling + Keyword filtering + Multi-channel push |
   | **Full Mode** | Configure remote cloud storage | Lite Mode + New detection + Trend tracking + Incremental push + AI analysis |

   **Lite Mode Description**:
   - ✅ Available: Real-time news crawling, keyword filtering, hotspot weight ranking, current list push
   - ❌ Not Available: New news detection (🆕), trend tracking, incremental mode, daily summary accumulation, MCP AI analysis

   **Full Mode Description**: Configure remote cloud storage to unlock all features. Continue with the configuration below.

   <details>
   <summary>👉 Click to expand: <strong>Remote Cloud Storage Configuration (Determines Feature Completeness) (Optional)</strong></summary>
   <br>

   **⚠️ Prerequisites for Cloudflare R2 Configuration:**

   According to Cloudflare platform rules, enabling R2 requires binding a payment method.

   * **Purpose**: Verify identity only, **no charges will be incurred**.
   * **Payment**: Supports dual-currency credit cards or regional PayPal.
   * **Usage**: R2's free tier (10GB storage/month) is sufficient for this project's daily operation, no need to worry about costs.

   ---

   **GitHub Secret Configuration:**

   **Required Configuration (4 items):**

   | Name | Secret (Value) Description |
   |------|----------------------------|
   | `S3_BUCKET_NAME` | Bucket name (e.g., `trendradar-data`) |
   | `S3_ACCESS_KEY_ID` | Access key ID |
   | `S3_SECRET_ACCESS_KEY` | Access key |
   | `S3_ENDPOINT_URL` | S3 API endpoint (e.g., R2: `https://<account-id>.r2.cloudflarestorage.com`) |

   **Optional Configuration:**

   | Name | Secret (Value) Description |
   |------|----------------------------|
   | `S3_REGION` | Region (default `auto`, some providers may require specification) |

   > 💡 **More storage configuration options**: See [Storage Configuration Details](README-EN-detail-configuration.md#11-where-is-the-data-saved)

   <br>

   **How to Get Credentials (Using Cloudflare R2 as Example):**

   1. Visit [Cloudflare Dashboard](https://dash.cloudflare.com/) and log in
   2. Select `R2` in left menu → Click `Create Bucket` → Enter name (e.g., `trendradar-data`)
   3. Click `Manage R2 API Tokens` at top right → `Create API Token`
   4. Select `Object Read & Write` permission → After creation, it will display `Access Key ID` and `Secret Access Key`
   5. Endpoint URL can be found in bucket details page (format: `https://<account-id>.r2.cloudflarestorage.com`)

   </details>

   <br>

### 6️⃣ Step 6: Enable AI Analysis Push

   This is a core feature of v5.0.0, letting AI summarize and analyze news for you. Highly recommended.

   Set `AI_API_KEY` in GitHub Secrets. For direct DeepSeek access, keep the default `ai.model` value of `deepseek/deepseek-flash` in `config/config.yaml`. To override it, set `AI_MODEL` to `provider/model`.

   That's it! No complex deployment needed. You'll see the smart analysis report in the next push.

   <br>

### 7️⃣ Step 7: 🎉 Deployment Success!

   Congratulations! Now you can start enjoying the efficient information flow brought by TrendRadar.

   💬 Many users are sharing their experiences on the official account, we look forward to your insights~

   - Want to learn more tips and advanced techniques?
   - Need quick answers to problems?
   - Have great ideas to share?

   👉 Follow the WeChat Official Account「**[Silicon Tea Room](README-EN-detail-history-community.md#-support-project)**」, your likes and comments are the motivation for continuous updates.

   <br>

### 8️⃣ Step 8: Advanced: Choose Your AI Assistant

   TrendRadar provides two ways to use AI to meet different needs:

   | Feature | ✨ AI Analysis Push (Step 6) | 🧠 AI Smart Analysis |
   | :--- | :--- | :--- |
   | **Mode** | **Passive Receipt** (Daily Report) | **Active Conversation** (Deep Research) |
   | **Scenario** | "What's big today?" | "Analyze AI industry changes over the past week" |
   | **Deployment** | Minimalist (Just add Key) | Advanced (Requires Local/Docker) |
   | **Client** | Mobile | PC |

   👉 **Conclusion**: Start with **AI Analysis Push** for daily needs; if you are a data analyst or need deep mining, try **[MCP Smart Analysis](README-EN-detail-mcp-related.md#-ai-analysis)**.

<br>

<a name="configuration-guide"></a>

