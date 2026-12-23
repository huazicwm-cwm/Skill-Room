# TrendRadar README (English) — detail

Full configuration guide: platforms, keyword syntax, push modes, weights, message format, Docker, display regions, scheduling, cron, multi-account push, storage, AI analysis/translation, and scheduled web search.

Curated companion to `README-EN.md` in this directory; open the main file first for current defaults and breaking changes.

---

## ⚙️ Configuration Guide

> **📖 Reminder**: This chapter provides detailed configuration explanations. Suggest completing [Quick Start](README-EN-detail-features-deployment-channels.md#-quick-start) basic configuration first, then refer to detailed options here as needed.

### 1. Platform Configuration

<details id="custom-monitoring-platforms">
<summary>👉 Click to expand: <strong>Custom Monitoring Platforms</strong></summary>
<br>

**Configuration Location:** `platforms` section in `config/config.yaml`

This project's news data comes from [newsnow](https://github.com/ourongxing/newsnow). You can click the [website](https://newsnow.busiyi.world/), click [More], to see if there are platforms you want.

For specific additions, visit [project source code](https://github.com/ourongxing/newsnow/tree/main/server/sources), based on the file names there, modify the `platforms` configuration in `config/config.yaml` file:

```yaml
platforms:
  enabled: true                       # Enable trending platform crawling
  sources:
    - id: "toutiao"
      name: "Toutiao"
    - id: "baidu"
      name: "Baidu Hot Search"
    - id: "wallstreetcn-hot"
      name: "Wallstreetcn"
    # Add more platforms...
```

> 💡 **Shortcut**: If you don't know how to read source code, you can copy from others' organized [Platform Configuration Summary](https://github.com/sansan0/TrendRadar/issues/95)

> ⚠️ **Note**: More platforms is not always better, suggest choosing 10-15 core platforms. Too many platforms will cause information overload and actually reduce user experience.

</details>

### 2. Keyword Configuration

**Configuration Location:** `config/frequency_words.txt`

Configure monitoring keywords in `frequency_words.txt` with seven syntax types, region markers, and grouping features.

| Syntax Type | Symbol | Purpose | Example | Matching Logic |
|------------|--------|---------|---------|----------------|
| **Normal** | None | Basic matching | `Huawei` | Match any one |
| **Required** | `+` | Scope limiting | `+phone` | Must include both |
| **Filter** | `!` | Noise exclusion | `!ad` | Exclude if included |
| **Count Limit** | `@` | Control display count | `@10` | Max 10 news (v3.2.0 new) |
| **Global Filter** | `[GLOBAL_FILTER]` | Globally exclude content | See example below | Filter under any circumstances (v3.5.0 new) |
| **Regex** | `/pattern/` | Precise matching | `/\bai\b/` | Match using regex (v4.7.0 new) |
| **Display Name** | `=> alias` | Custom display text | `/\bai\b/ => AI Related` | Show alias in push/HTML (v4.7.0 new) |

#### 2.1 Basic Syntax

<a name="keyword-basic-syntax"></a>

<details>
<summary>👉 Click to expand: <strong>Basic Syntax Tutorial</strong></summary>
<br>

##### 1. **Normal Keywords** - Basic Matching
```txt
Huawei
OPPO
Apple
```
**Effect:** News containing **any one** of these words will be captured

##### 2. **Required Words** `+word` - Scope Limiting
```txt
Huawei
OPPO
+phone
```
**Effect:** Must include both normal word **and** required word to be captured

##### 3. **Filter Words** `!word` - Noise Exclusion
```txt
Apple
Huawei
!fruit
!price
```
**Effect:** News containing filter words will be **excluded**, even if it contains keywords

##### 4. **Count Limit** `@number` - Control Display Count (v3.2.0 new)
```txt
Tesla
Musk
@5
```
**Effect:** Limit maximum news count for this keyword group

**Priority:** `@number` > Global config > Unlimited

##### 5. **Global Filter** `[GLOBAL_FILTER]` - Globally Exclude Content (v3.5.0 new)
```txt
[GLOBAL_FILTER]
advertisement
promotion
marketing
shocking
clickbait

[WORD_GROUPS]
technology
AI

Huawei
HarmonyOS
!car
```
**Effect:** Filters news containing specified words under **any circumstances**, with **highest priority**

**Use Cases:**
- Filter low-quality content: shocking, clickbait, breaking news, etc.
- Filter marketing content: advertisement, promotion, sponsorship, etc.
- Filter specific topics: entertainment, gossip (based on needs)

**Filter Priority:** Global Filter > Group Filter(`!`) > Group Matching

**Region Markers:**
- `[GLOBAL_FILTER]`: Global filter region, words are filtered under any circumstances
- `[WORD_GROUPS]`: Keyword groups region, maintains existing syntax (`!`, `+`, `@`)
- If no region markers are used, all content is treated as keyword groups (backward compatible)

**Matching Examples:**
```txt
[GLOBAL_FILTER]
advertisement

[WORD_GROUPS]
technology
AI
```
- ❌ "Advertisement: Latest tech product launch" ← Contains global filter word "advertisement", rejected
- ✅ "Tech company launches new AI product" ← No global filter words, matches "technology" group
- ✅ "AI technology breakthrough draws attention" ← No global filter words, matches "AI" in "technology" group

**Important Notes:**
- Use global filter words carefully to avoid over-filtering and missing valuable content
- Recommended to keep global filter words under 5-15
- For group-specific filtering, prioritize using group filter words (`!` prefix)

##### 6. **Regex** `/pattern/` - Precise Matching (v4.7.0 new)

Normal keywords use substring matching, which is convenient for Chinese but may cause false matches in English. For example, `ai` would match the `ai` in `training`.

Use regex syntax `/pattern/` to achieve precise matching:

```txt
/(?<![a-z])ai(?![a-z])/
artificial intelligence
```

**Effect:** Match using regular expressions, supports all Python regex syntax

**Common Regex Patterns:**

| Need | Regex | Description |
|------|-------|-------------|
| Word boundary | `/\bword\b/` | Match standalone word, e.g., `/\bai\b/` matches "AI" but not "training" |
| Non-letter boundary | `/(?<![a-z])ai(?![a-z])/` | Looser boundary, suitable for mixed Chinese-English |
| Start match | `/^breaking/` | Only match titles starting with "breaking" |
| End match | `/release$/` | Only match titles ending with "release" |
| Multiple options | `/apple\|huawei\|xiaomi/` | Match any one (note escaped `\|`) |

**Matching Examples:**
```txt
# Config
/(?<![a-z])ai(?![a-z])/
artificial intelligence
```

- ✅ "AI is the future" ← Matches standalone "AI"
- ✅ "Hello ai here" ← Non-letter boundaries, matches "ai"
- ✅ "Artificial intelligence grows rapidly" ← Matches "artificial intelligence"
- ❌ "Resistance training is important" ← "ai" in "training" doesn't match
- ❌ "The maid cleaned the room" ← "ai" in "maid" doesn't match

**Combined Usage:**
```txt
# Regex + Normal + Filter
/\bai\b/
artificial intelligence
machine learning
!advertisement
```

**Notes:**
- Regex automatically enables case-insensitive matching (`re.IGNORECASE`)
- Supports JavaScript-style `/pattern/i` syntax (flags are ignored since case-insensitive is always enabled)
- Invalid regex syntax will be treated as normal words
- Regex can be used for normal words, required words(`+`), and filter words(`!`)

**💡 Can't Write Regex? Let AI Help!**

If you're not familiar with regular expressions, just ask ChatGPT / Gemini / DeepSeek to generate one:

> I need a Python regex to match the word "ai" but not match "ai" in "training".
> Please give me the regex in `/pattern/` format without extra explanation.

AI will give you something like: `/(?<![a-zA-Z])ai(?![a-zA-Z])/`

##### 7. **Display Name** `=> alias` - Custom Display Text (v4.7.0 new)

Regex patterns can look unfriendly in push notifications and HTML pages. Use `=> alias` syntax to set a display name:

```txt
/(?<![a-zA-Z])ai(?![a-zA-Z])/ => AI Related
artificial intelligence
```

**Effect:** Push notifications and HTML pages show "AI Related" instead of the complex regex

**Syntax Format:**
```txt
# Regex + Display Name
/pattern/ => Display Name
/pattern/i => Display Name    # Supports flags syntax (flags are ignored)
/pattern/=>Display Name       # Spaces around => are optional

# Normal Word + Display Name
deepseek => DeepSeek News
```

**Example:**
```txt
# Config
/(?<![a-zA-Z])ai(?![a-zA-Z])/ => AI Related
artificial intelligence
```

| Original Config | Push/HTML Display |
|----------------|-------------------|
| `/(?<![a-z])ai(?![a-z])/` + `artificial intelligence` | `(?<![a-z])ai(?![a-z]) artificial intelligence` |
| `/(?<![a-z])ai(?![a-z])/ => AI Related` + `artificial intelligence` | **`AI Related`** |

**Notes:**
- Display name only needs to be set on the first word of a group
- If multiple words have display names, the first one is used
- Without display name, all words in the group are concatenated

---

#### 🔗 Group Feature - Importance of Empty Lines

**Core Rule:** Use **empty lines** to separate different groups, each group is independently counted

##### Example Configuration:
```txt
iPhone
Huawei
OPPO
+launch

A-shares
Shanghai Index
Shenzhen Index
+fluctuation
!prediction

World Cup
Euro Cup
Asian Cup
+match
```

##### Group Explanation and Matching Effects:

**Group 1 - Phone Launches:**
- Keywords: iPhone, Huawei, OPPO
- Required: launch
- Effect: Must include phone brand name and "launch"

**Matching Examples:**
- ✅ "iPhone 15 officially launched with pricing" ← Has "iPhone" + "launch"
- ✅ "Huawei Mate60 series launch livestream" ← Has "Huawei" + "launch"
- ✅ "OPPO Find X7 launch date confirmed" ← Has "OPPO" + "launch"
- ❌ "iPhone sales hit record high" ← Has "iPhone" but missing "launch"

**Group 2 - Stock Market:**
- Keywords: A-shares, Shanghai Index, Shenzhen Index
- Required: fluctuation
- Filter: prediction
- Effect: Include stock-related words and "fluctuation", but exclude "prediction"

**Matching Examples:**
- ✅ "A-shares major fluctuation analysis today" ← Has "A-shares" + "fluctuation"
- ✅ "Shanghai Index fluctuation reasons explained" ← Has "Shanghai Index" + "fluctuation"
- ❌ "Experts predict A-shares fluctuation trends" ← Has "A-shares" + "fluctuation" but contains "prediction"
- ❌ "A-shares trading volume hits new high" ← Has "A-shares" but missing "fluctuation"

**Group 3 - Football Events:**
- Keywords: World Cup, Euro Cup, Asian Cup
- Required: match
- Effect: Must include cup name and "match"

**Matching Examples:**
- ✅ "World Cup group stage match results" ← Has "World Cup" + "match"
- ✅ "Euro Cup final match time" ← Has "Euro Cup" + "match"
- ❌ "World Cup tickets on sale" ← Has "World Cup" but missing "match"

#### 🎯 Configuration Tips

##### 1. **From Broad to Strict Strategy**
```txt
# Step 1: Start with broad keywords for testing
Artificial Intelligence
AI
ChatGPT

# Step 2: After finding mismatches, add required words
Artificial Intelligence
AI
ChatGPT
+technology

# Step 3: After finding noise, add filter words
Artificial Intelligence
AI
ChatGPT
+technology
!advertisement
!training
```

##### 2. **Avoid Over-Complexity**
❌ **Not Recommended:** Too many words in one group
```txt
Huawei
OPPO
Apple
Samsung
vivo
OnePlus
Meizu
+phone
+launch
+sales
!fake
!repair
!second-hand
```

**Recommended:** Split into precise groups
```txt
Huawei
OPPO
+new product

Apple
Samsung
+launch

phone
sales
+market
```

</details>

#### 2.2 Advanced Settings (v3.2.0 new)

<a name="keyword-advanced-settings"></a>

<details>
<summary>👉 Click to expand: <strong>Advanced Settings Tutorial</strong></summary>
<br>

##### Keyword Sorting Priority

**Config Location:** `config/config.yaml`

```yaml
report:
  sort_by_position_first: false  # Sorting priority config
```

| Value | Sorting Rule | Use Case |
|-------|-------------|----------|
| `false` (default) | News count ↓ → Config position ↑ | Focus on popularity trends |
| `true` | Config position ↑ → News count ↓ | Focus on personal priority |

**Example:** Config order A, B, C, news count A(3), B(10), C(5)
- `false`: B(10) → C(5) → A(3)
- `true`: A(3) → B(10) → C(5)

##### Global Display Count Limit

```yaml
report:
  max_news_per_keyword: 10  # Max 10 per keyword (0=unlimited)
```

**Docker Environment Variables:**
```bash
SORT_BY_POSITION_FIRST=true
MAX_NEWS_PER_KEYWORD=10
```

**Combined Example:**
```yaml
# config.yaml
report:
  sort_by_position_first: true   # Config order priority
  max_news_per_keyword: 10       # Global default max 10 per keyword
```

```txt
# frequency_words.txt
Tesla
Musk
@20              # Key focus, show 20 (override global)

Huawei           # Use global config, show 10

BYD
@5               # Limit to 5
```

**Final Effect:** Display in config order: Tesla(20) → Huawei(10) → BYD(5)

</details>

### 3. Which push mode should I choose?

<details>
<summary>👉 Click to expand: <strong>Detailed Comparison of 3 Modes</strong></summary>
<br>

**Configuration Location:** `report.mode` in `config/config.yaml`

```yaml
report:
  mode: "daily"  # Options: "daily" | "incremental" | "current"
```

#### Detailed Comparison Table

| Mode | Target Users | Push Timing | Display Content | Typical Use Case |
|------|----------|----------|----------|--------------|
| **Daily Summary**<br/>`daily` | 📋 Managers/Regular Users | Scheduled push (default hourly) | All matched news of the day<br/>+ New news section | **Example**: Check all important news of the day at 6 PM<br/>**Feature**: See full-day trend, don't miss any hot topic<br/>**Note**: Will include previously pushed news |
| **Current Rankings**<br/>`current` | 📰 Content Creators | Scheduled push (default hourly) | Current ranking matches<br/>+ New news section | **Example**: Track "which topics are hottest now" hourly<br/>**Feature**: Real-time understanding of current popularity ranking changes<br/>**Note**: Continuously ranked news appear each time |
| **Incremental Monitor**<br/>`incremental` | 📈 Traders/Investors | Push only when new | Newly appeared frequency word matches | **Example**: Monitor "Tesla", only notify when new news appears<br/>**Feature**: Zero duplication, only see first-time news<br/>**Suitable for**: High-frequency monitoring, avoid information disturbance |

#### Actual Push Effect Example

Assume you monitor "Apple" keyword, execute once per hour:

| Time | daily Mode Push | current Mode Push | incremental Mode Push |
|-----|--------------|----------------|-------------------|
| 10:00 | News A, News B | News A, News B | News A, News B |
| 11:00 | News A, News B, News C | News B, News C, News D | **Only** News C |
| 12:00 | News A, News B, News C | News C, News D, News E | **Only** News D, News E |

**Explanation**:
- `daily`: Cumulative display of all news of the day (A, B, C all retained)
- `current`: Display current ranking news (ranking changed, News D on list, News A off list)
- `incremental`: **Only push newly appeared news** (avoid duplicate disturbance)

#### Common Questions

> **💡 Encountered this problem?** 👉 "Execute once per hour, news output in first execution still appears in next hour execution"
> - **Reason**: You might have selected `daily` (Daily Summary) or `current` (Current Rankings) mode
> - **Solution**: Change to `incremental` (Incremental Monitor) mode, only push new content

#### ⚠️ Incremental Mode Important Notice

> **Users who selected `incremental` (Incremental Monitor) mode, please note:**
>
> 📌 **Incremental mode only pushes when there are new matching news**
>
> **If you haven't received push notifications for a long time, it may be because:**
> 1. No new hot topics matching your keywords in current time period
> 2. Keyword configuration is too strict or too broad
> 3. Too few monitoring platforms
>
> **Solutions:**
> - Solution 1: 👉 [Optimize Keyword Configuration](#2-keyword-configuration) - Adjust keyword precision, add or modify monitoring keywords
> - Solution 2: Switch push mode - Change to `current` or `daily` mode for scheduled push notifications
> - Solution 3: 👉 [Add More Platforms](#1-platform-configuration) - Add more news platforms to expand information sources

</details>

### 4. How to adjust hotness algorithm?

<details>
<summary>👉 Click to expand: <strong>Customize Hotspot Weights</strong></summary>
<br>

**Configuration Location:** `advanced.weight` section in `config/config.yaml`

```yaml
advanced:
  weight:
    rank: 0.6           # Ranking weight
    frequency: 0.3      # Frequency weight
    hotness: 0.1        # Hotness weight
```

Current default configuration is balanced.

#### Two Core Scenarios

**Real-Time Trending Type**:
```yaml
advanced:
  weight:
    rank: 0.8           # Mainly focus on ranking
    frequency: 0.1      # Less concern about continuity
    hotness: 0.1
```
**Target Users**: Content creators, marketers, users wanting to quickly understand current hot topics

**In-Depth Topic Type**:
```yaml
advanced:
  weight:
    rank: 0.4           # Moderate ranking focus
    frequency: 0.5      # Emphasize sustained heat within the day
    hotness: 0.1
```
**Target Users**: Investors, researchers, journalists, users needing deep trend analysis

#### Adjustment Method
1. **Three numbers must sum to 1.0**
2. **Increase what's important**: Increase `rank` for rankings, `frequency` for continuity
3. **Suggest adjusting 0.1-0.2 at a time**, observe effects

Core idea: Users pursuing speed and timeliness increase ranking weight, users pursuing depth and stability increase frequency weight.

</details>

### 5. What will the messages look like?

<details>
<summary>👉 Click to expand: <strong>Message Style Preview</strong></summary>
<br>

#### Push Example

📊 Trending Keywords Stats

🔥 [1/3] AI ChatGPT : 2 items

  1. [Baidu Hot] 🆕 ChatGPT-5 officially launched [**1**] - 09:15 (1 time)

  2. [Toutiao] AI chip concept stocks surge [**3**] - [08:30 ~ 10:45] (3 times)

━━━━━━━━━━━━━━━━━━━

📈 [2/3] BYD Tesla : 2 items

  1. [Weibo] 🆕 BYD monthly sales break record [**2**] - 10:20 (1 time)

  2. [Douyin] Tesla price reduction promotion [**4**] - [07:45 ~ 09:15] (2 times)

━━━━━━━━━━━━━━━━━━━

📌 [3/3] A-shares Stock Market : 1 item

  1. [Wallstreetcn] A-shares midday review [**5**] - [11:30 ~ 12:00] (2 times)

🆕 New Trending News (Total 2 items)

**Baidu Hot** (1 item):
  1. ChatGPT-5 officially launched [**1**]

**Weibo** (1 item):
  1. BYD monthly sales break record [**2**]

Updated: 2025-01-15 12:30:15

#### Message Format Explanation

| Format Element | Example | Meaning | Description |
| ------------- | ------- | -------- | ----------- |
| 🔥📈📌 | 🔥 [1/3] AI ChatGPT | Popularity Level | 🔥 High (≥10) 📈 Medium (5-9) 📌 Normal (<5) |
| [Number/Total] | [1/3] | Rank Position | Current group rank among all matches |
| Keyword Group | AI ChatGPT | Keyword Group | Group from config, title must contain words |
| : N items | : 2 items | Match Count | Total news matching this group |
| [Platform] | [Baidu Hot] | Source Platform | Platform name of the news |
| 🆕 | 🆕 ChatGPT-5 officially launched | New Mark | First appearance in this round |
| [**number**] | [**1**] | High Rank | Rank ≤ threshold, bold red display |
| [number] | [7] | Normal Rank | Rank > threshold, normal display |
| - time | - 09:15 | First Time | Time when news was first discovered |
| [time~time] | [08:30 ~ 10:45] | Duration | Time range from first to last appearance |
| (N times) | (3 times) | Frequency | Total appearances during monitoring |
| **New Section** | 🆕 **New Trending News** | New Topic Summary | Separately shows newly appeared topics |

</details>


### 6. Docker Deployment

<details>
<summary>👉 Click to expand: <strong>Complete Docker Deployment Guide</strong></summary>
<br>

**Image Description:**

TrendRadar provides two independent Docker images, deploy according to your needs:

| Image Name | Purpose | Description |
|---------|------|------|
| `wantcat/trendradar` | News Push Service | Scheduled news crawling, push notifications (Required) |
| `wantcat/trendradar-mcp` | AI Analysis Service | MCP protocol support, AI dialogue analysis (Optional) |

> 💡 **Recommendations**:
> - Only need push functionality: Deploy `wantcat/trendradar` image only
> - Need AI analysis: Deploy both images

---

#### Method 1: Using docker compose (Recommended)

1. **Create Project Directory and Config**:

   ```bash
   # Clone project to local
   git clone https://github.com/sansan0/TrendRadar.git
   cd TrendRadar
   ```

   > 💡 **Note**: Key directory structure required for Docker deployment:
```
current directory/
├── config/
│   ├── config.yaml                 # Core config (required)
│   ├── frequency_words.txt         # Keyword config (required)
│   ├── timeline.yaml               # Timeline config
│   ├── ai_analysis_prompt.txt      # AI analysis prompt (optional)
│   ├── ai_translation_prompt.txt   # AI translation prompt (optional)
│   ├── ai_interests.txt            # AI interest filtering config (optional)
│   ├── ai_filter/                  # AI filter prompts
│   │   ├── prompt.txt
│   │   ├── extract_prompt.txt
│   │   └── update_tags_prompt.txt
│   └── custom/                     # User custom config (optional)
│       ├── ai/                     # Custom AI prompts
│       └── keyword/                # Custom keyword files
└── docker/
    ├── .env                        # Sensitive info + Docker-specific config
    └── docker-compose.yml          # Docker Compose orchestration file
```

2. **Config File Description**:

   **Configuration Division Principles (v4.6.0 optimized)**:

   | File | Purpose | Change Frequency | Description |
   |------|---------|-----------------|-------------|
   | `config/config.yaml` | **Core config** | Low | Report mode, push settings, storage format, push window, AI analysis toggle, platform enable/disable, etc. |
   | `config/frequency_words.txt` | **Keyword config** | High | Set your interested trending keywords, supports groups, regex, aliases, and advanced syntax |
   | `config/timeline.yaml` | **Timeline config** | Low | Controls news timeline display and filtering rules |
   | `config/ai_analysis_prompt.txt` | **AI analysis prompt** | Medium | Customize AI analysis role definition and output format (v5.0.0+) |
   | `config/ai_translation_prompt.txt` | **AI translation prompt** | Low | Customize AI translation prompt template |
   | `config/ai_interests.txt` | **AI interest filtering** | Medium | Define rules for AI to auto-filter news based on interests |
   | `config/ai_filter/` | **AI filter prompts** | Low | Internal prompts for AI filter module (usually no need to modify) |
   | `config/custom/` | **User custom extensions** | As needed | `custom/ai/` for custom AI prompts, `custom/keyword/` for custom keyword files |
   | `docker/.env` | **Sensitive info + Docker-specific config** | Low | Webhook URLs, API Keys, S3 credentials, scheduled tasks, **not tracked by git** |

   > 💡 **Division Guidelines**:
   > - **Feature behavior** → Edit `config.yaml` (e.g., enable/disable platforms, adjust push mode)
   > - **Content of interest** → Edit `frequency_words.txt` (e.g., add new keywords to follow)
   > - **AI output style** → Edit `ai_analysis_prompt.txt` or `ai_translation_prompt.txt`
   > - **Keys & credentials** → Edit `docker/.env` (API Keys, Webhook URLs, and other sensitive info go here)
   > - **Custom extensions** → Use `config/custom/` directory to avoid default configs being overwritten by upgrades

   **⚙️ Environment Variable Override Mechanism (v3.0.5+)**

   If you encounter **config.yaml modifications not taking effect** in NAS or other Docker environments, you can directly override configs via environment variables:

   | Environment Variable | Corresponding Config | Example Value | Description |
   |---------------------|---------------------|---------------|-------------|
   | `WEBSERVER_PORT` | - | `8080` | Web server port |
   | `FEISHU_WEBHOOK_URL` | `notification.channels.feishu.webhook_url` | `https://...` | Feishu Webhook (multi-account use `;` separator) |
   | `AI_ANALYSIS_ENABLED` | `ai_analysis.enabled` | `true` / `false` | Enable AI analysis (v5.0.0 new) |
   | `AI_API_KEY` | `ai.api_key` | `sk-xxx...` | AI API Key (shared by ai_analysis and ai_translation) |
   | `AI_MODEL` | `ai.model` | `deepseek/deepseek-flash` | Model identifier |
   | `AI_API_BASE` | `ai.api_base` | `https://example.com/v1` | Custom API endpoint. Leave blank for direct DeepSeek access |
   | `S3_*` | `storage.remote.*` | - | Remote storage config (5 params) |

   **Config Priority**: Environment Variables > config.yaml

   **Usage Method**:
   - Modify `.env` file, uncomment and fill in needed configs
   - Or add directly in NAS/Synology Docker management interface's "Environment Variables"
   - Restart container to take effect: `docker compose up -d`


3. **Start Service**:

   **Option A: Start All Services (Push + AI Analysis)**
   ```bash
   # Pull latest images
   docker compose pull

   # Start all services (trendradar + trendradar-mcp)
   docker compose up -d
   ```

   **Option B: Start News Push Service Only**
   ```bash
   # Start trendradar only (scheduled crawling and push)
   docker compose pull trendradar
   docker compose up -d trendradar
   ```

   **Option C: Start MCP AI Analysis Service Only**
   ```bash
   # Start trendradar-mcp only (AI analysis interface)
   docker compose pull trendradar-mcp
   docker compose up -d trendradar-mcp
   ```

   > 💡 **Tips**:
   > - Most users only need to start `trendradar` for news push functionality
   > - Only need to start `trendradar-mcp` when using ChatGPT/Gemini for AI dialogue analysis
   > - Both services are independent and can be flexibly combined

4. **Check Running Status**:
   ```bash
   # View news push service logs
   docker logs -f trendradar

   # View MCP AI analysis service logs
   docker logs -f trendradar-mcp

   # View all container status
   docker ps | grep trendradar

   # Stop specific service
   docker compose stop trendradar      # Stop push service
   docker compose stop trendradar-mcp  # Stop MCP service
   ```

#### Method 2: Local Build (Developer Option)

If you need custom code modifications or build your own image:

```bash
# Clone project
git clone https://github.com/sansan0/TrendRadar.git
cd TrendRadar

# Modify config files
vim config/config.yaml
vim config/frequency_words.txt

# Use build version docker compose
cd docker
cp docker-compose-build.yml docker-compose.yml
```

**Build and Start Services**:

```bash
# Option A: Build and start all services
docker compose build
docker compose up -d

# Option B: Build and start news push service only
docker compose build trendradar
docker compose up -d trendradar

# Option C: Build and start MCP AI analysis service only
docker compose build trendradar-mcp
docker compose up -d trendradar-mcp
```

> 💡 **Architecture Parameter Notes**:
> - Default builds `amd64` architecture images (suitable for most x86_64 servers)
> - To build `arm64` architecture (Apple Silicon, Raspberry Pi, etc.), set environment variable:
>   ```bash
>   export DOCKER_ARCH=arm64
>   docker compose build
>   ```

#### Image Update

```bash
# Method 1: Manual update (Crawler + MCP images)
docker pull wantcat/trendradar:latest
docker pull wantcat/trendradar-mcp:latest
docker compose down
docker compose up -d

# Method 2: Using docker compose update
docker compose pull
docker compose up -d
```

**Available Images**:

| Image Name | Purpose | Description |
|---------|------|---------|
| `wantcat/trendradar` | News Push Service | Scheduled news crawling, push notifications |
| `wantcat/trendradar-mcp` | MCP Service | AI analysis features (optional) |

#### Service Management Commands

```bash
# View running status
docker exec -it trendradar python manage.py status

# Manually execute crawler once
docker exec -it trendradar python manage.py run

# View real-time logs
docker exec -it trendradar python manage.py logs

# Display current config
docker exec -it trendradar python manage.py config

# Display output files
docker exec -it trendradar python manage.py files

# Web server management (for browser access to generated reports)
docker exec -it trendradar python manage.py start_webserver   # Start web server
docker exec -it trendradar python manage.py stop_webserver    # Stop web server
docker exec -it trendradar python manage.py webserver_status  # Check web server status

# View help info
docker exec -it trendradar python manage.py help

# Restart container
docker restart trendradar

# Stop container
docker stop trendradar

# Remove container (keep data)
docker rm trendradar
```

> 💡 **Web Server Notes**:
> - Auto-starts in cron mode, access latest report at `http://localhost:8080`
> - Access historical reports via directory navigation (e.g., `http://localhost:8080/2025-xx-xx/`)
> - Port can be configured in `.env` file with `WEBSERVER_PORT` parameter
> - Stop manually: `docker exec -it trendradar python manage.py stop_webserver`
> - Start manually: `docker exec -it trendradar python manage.py start_webserver`
> - Security: Static files only, limited to output directory, localhost binding only

#### Data Persistence

Generated reports and data are saved in `./output` directory by default. Data persists even if container is restarted or removed.

**📊 Web Report Access Paths**:

TrendRadar generates daily summary HTML reports to two locations simultaneously:

| File Location | Access Method | Use Case |
|--------------|---------------|----------|
| `output/index.html` | Direct host access | **Docker Deployment** (via Volume mount, visible on host) |
| `index.html` | Root directory access | **GitHub Pages** (repository root, auto-detected by Pages) |
| `output/html/YYYY-MM-DD/当日汇总.html` | Historical reports | All environments (archived by date) |

**Local Access Examples**:
```bash
# Method 1: Via Web Server (recommended, Docker environment)
# 1. Start web server
docker exec -it trendradar python manage.py start_webserver
# 2. Access in browser
http://localhost:8080                           # Access latest report (default index.html)
http://localhost:8080/html/2025-xx-xx/          # Access reports for specific date

# Method 2: Direct file access (local environment)
open ./output/index.html             # macOS
start ./output/index.html            # Windows
xdg-open ./output/index.html         # Linux

# Method 3: Access historical archives
open ./output/html/2025-xx-xx/当日汇总.html
```

**Why two index.html files?**
- `output/index.html`: Docker Volume mounted to host, can be opened locally
- `index.html`: Pushed to repository by GitHub Actions, auto-deployed by GitHub Pages

> 💡 **Tip**: Both files have identical content, choose either one to access.

#### Troubleshooting

```bash
# Check container status
docker inspect trendradar

# View container logs
docker logs --tail 100 trendradar

# Enter container for debugging
docker exec -it trendradar /bin/bash

# Verify config files
docker exec -it trendradar ls -la /app/config/
```

#### MCP Service Deployment (AI Analysis Feature)

If you need to use AI analysis features, you can deploy the standalone MCP service container.

**Architecture Description**:

```mermaid
flowchart TB
    subgraph trendradar["trendradar"]
        A1[Scheduled News Fetching]
        A2[Push Notifications]
    end
    
    subgraph trendradar-mcp["trendradar-mcp"]
        B1[127.0.0.1:3333]
        B2[AI Analysis API]
    end
    
    subgraph shared["Shared Volume"]
        C1["config/ (ro)"]
        C2["output/ (ro)"]
    end
    
    trendradar --> shared
    trendradar-mcp --> shared
```

**Quick Start**:

Use docker compose to start both news push and MCP services:

```bash
# Clone project (Recommended)
git clone https://github.com/sansan0/TrendRadar.git
cd TrendRadar/docker
docker compose up -d

# Check running status
docker ps | grep trendradar
```

**Start MCP Service Separately**:

```bash
# Linux/Mac
docker run -d --name trendradar-mcp \
  -p 127.0.0.1:3333:3333 \
  -v $(pwd)/config:/app/config:ro \
  -v $(pwd)/output:/app/output:ro \
  -e TZ=Asia/Shanghai \
  wantcat/trendradar-mcp:latest

# Windows PowerShell
docker run -d --name trendradar-mcp `
  -p 127.0.0.1:3333:3333 `
  -v ${PWD}/config:/app/config:ro `
  -v ${PWD}/output:/app/output:ro `
  -e TZ=Asia/Shanghai `
  wantcat/trendradar-mcp:latest
```

> ⚠️ **Note**: Ensure `config/` and `output/` folders exist in current directory with config files and news data before running.

**Remote MCP access and authentication (mcp-v5.0.0 and later)**

Compose publishes container port `3333` on `127.0.0.1:3333` by default. `MCP_PORT` changes only the host port. When Nginx runs on the host, keep `MCP_HOST=127.0.0.1` and expose only HTTPS.

Set `MCP_HTTP_TOKEN` to a random secret in the Compose environment or the server's `docker/.env`, then run `docker compose up -d --force-recreate trendradar-mcp`. For standalone containers, pass `-e MCP_HTTP_TOKEN` to `docker run` to inherit it from the host. An empty value disables authentication. When enabled, clients must send `Authorization: Bearer <token>` with every request. Keep tokens out of URLs and source control. See the [Nginx and SSH tunnel examples](mcp_doc/MCP_USER_GUIDE.md#远程访问).

**Verify Service**:

```bash
# With authentication enabled, verify this returns 401 before exposing the HTTPS proxy
curl -i --max-time 5 http://127.0.0.1:3333/mcp

# View MCP service logs
docker logs -f trendradar-mcp
```

To connect to MCP on a VPS, follow the steps for an [HTTPS reverse proxy](README-EN-detail-mcp-related.md#https-reverse-proxy) or an [SSH tunnel](README-EN-detail-mcp-related.md#ssh-tunnel).

**Configure in AI Clients**:

After MCP service starts, configure based on your client:

**Cherry Studio** (Recommended, GUI config):
- Settings → MCP Server → Add
- Type: `streamableHttp`
- URL: `http://127.0.0.1:3333/mcp`

**Example JSON for clients that support `streamableHttp`**
```json
{
  "mcpServers": {
    "trendradar": {
      "url": "http://127.0.0.1:3333/mcp",
      "type": "streamableHttp"
    }
  }
}
```

> These local client examples assume authentication is disabled. If enabled, configure the Bearer token or a custom Authorization header in the client.

</details>

### 7. How is the push content displayed?

<details>
<summary>👉 Click to expand: <strong>Customize Push Style and Content</strong></summary>
<br>

**Configuration Location:** `report` and `display` sections in `config/config.yaml`

```yaml
report:
  mode: "daily"                    # Push mode
  display_mode: "keyword"          # Display mode (v4.6.0 new)
  rank_threshold: 5                # Ranking highlight threshold
  sort_by_position_first: false    # Sorting priority
  max_news_per_keyword: 0          # Maximum display count per keyword

display:
  region_order:                    # Region display order (v5.2.0 new)
    - new_items                    # New trending section
    - hotlist                      # Hotlist section
    - rss                          # RSS subscription section
    - web_search                   # Web search section
    - standalone                   # Independent display section
    - ai_analysis                  # AI analysis section
```

#### Configuration Details

| Config Item | Type | Default | Description |
|------------|------|---------|-------------|
| `mode` | string | `daily` | Push mode, options: `daily`/`incremental`/`current`, see [Push Mode Details](#3-which-push-mode-should-i-choose) |
| `display_mode` | string | `keyword` | Display mode, options: `keyword`/`platform`, see below |
| `rank_threshold` | int | `5` | Ranking highlight threshold, news with rank ≤ this value will be displayed in bold |
| `sort_by_position_first` | bool | `false` | Sorting priority: `false`=sort by news count, `true`=sort by config position |
| `max_news_per_keyword` | int | `0` | Maximum display count per keyword, `0`=unlimited |
| `display.region_order` | list | See config above | Adjust list order to control region display positions |

#### Display Mode Configuration (v4.6.0 New)

Controls how news is grouped in push messages and HTML reports:

| Mode | Grouping | Title Prefix | Use Case |
|------|----------|--------------|----------|
| `keyword` (default) | Group by keyword | `[Platform]` | Users focusing on specific topics |
| `platform` | Group by platform | `[Keyword]` | Users focusing on specific platforms |

**Example Comparison:**

```
# keyword mode (group by keyword)
📊 Trending Keywords Stats
🔥 [1/3] AI : 12 items
  1. [Weibo] OpenAI releases GPT-5 #1-#3 - 08:30 (5 times)
  2. [Zhihu] How to view AI replacing programmers #2 - 09:15 (3 times)

# platform mode (group by platform)
📊 Trending News Stats
🔥 [1/4] Weibo : 12 items
  1. [AI] OpenAI releases GPT-5 #1-#3 - 08:30 (5 times)
  2. [Trump] Trump announces major policy #2 - 09:15 (3 times)
```

#### Region Display Order (region_order)

Control the display position of each section in push messages by adjusting the order of `display.region_order` list.

**Default Order**: New Items → Hotlist → RSS → Web Search → Standalone → AI Analysis

**Custom Example**: Want AI analysis at the top?

```yaml
display:
  region_order:
    - ai_analysis                  # Move to first line
    - new_items
    - hotlist
    - rss
    - standalone
```

**Note**: A region will only be displayed when both conditions are met:
1. Listed in `region_order`
2. Corresponding switch in `display.regions` is `true`

#### Region Switches (regions)

Control whether each region is displayed in push notifications via `display.regions`:

```yaml
display:
  regions:
    hotlist: true                    # Hotlist region (keyword-matched trending news)
    new_items: false                 # New items region (new hotlist + new RSS items)
    rss: true                       # RSS region (keyword-matched RSS content)
    web_search: true                 # Web search region
    standalone: false                # Standalone section (full hotlist/RSS, unfiltered by keywords)
    ai_analysis: true                # AI analysis region
```

| Region | Config Key | Default | Description |
|--------|-----------|---------|-------------|
| **Hotlist** | `hotlist` | `true` | Keyword-matched trending news aggregation |
| **New Items** | `new_items` | `false` | Newly appeared topics in this crawl cycle (hotlist + RSS). Note: the 🆕 markers in the hotlist region are not affected by this switch |
| **RSS** | `rss` | `true` | Keyword-matched RSS subscription content. When disabled, RSS analysis is skipped, but RSS in standalone section is unaffected |
| **Web Search** | `web_search` | `true` | Scheduled web search results |
| **Standalone** | `standalone` | `false` | Full content display for specified platforms/RSS, unfiltered by keywords |
| **AI Analysis** | `ai_analysis` | `true` | AI-generated trending analysis summary |

#### Sorting Priority Configuration

**Example Scenario:** Config order A, B, C, news count A(3), B(10), C(5)

| Config Value | Display Order | Use Case |
|-------------|--------------|----------|
| `false` (default) | B(10) → C(5) → A(3) | Focus on popularity trends |
| `true` | A(3) → B(10) → C(5) | Focus on personal priority |

**Docker Environment Variables:**
```bash
SORT_BY_POSITION_FIRST=true
MAX_NEWS_PER_KEYWORD=10
```

#### Independent Display Section Configuration (v5.0.0 New)

Provides full trending list display for specified platforms, unaffected by `frequency_words.txt` keyword filtering.

**Configuration Location:** `display` section in `config/config.yaml`

```yaml
display:
  regions:
    standalone: true                  # Show standalone section in push (disabling doesn't affect AI analysis)

  standalone:
    platforms: ["zhihu", "weibo"]     # Trending platform ID list
    rss_feeds: ["hacker-news"]        # RSS feed ID list
    max_items: 20                     # Max display count per source (0=unlimited)
```

> 💡 **Display and AI analysis are independently controlled**: `regions.standalone` only controls whether the standalone section appears in push notifications. Even with display disabled, setting `include_standalone: true` in the AI config still allows AI to analyze full hotlist data from these platforms. Ideal for users who want deeper AI insights without longer push messages.

**Use Cases:**
- Want to view the complete trending ranking of a platform (like Zhihu) instead of just keyword-matched content
- Subscribed to RSS feeds with few updates (like personal blogs) and want full push every time

**Effect Example:**
```
📋 Independent Display Section (Total 15 items)

Zhihu Trending (10 items):
  1. [Zhihu] How to view OpenAI releasing Sora?
  2. [Zhihu] 2024 postgraduate entrance exam scores released...
  ...

Hacker News (5 items):
  1. [Hacker News] Launch HN: TrendRadar...
  ...
```

</details>

### 8. When will I receive pushes?

<details>
<summary>👉 Click to expand: <strong>Set Push Time (Scheduling System)</strong></summary>
<br>

**Configuration Location:** `schedule` section in `config/config.yaml` + `config/timeline.yaml`

#### Quick Start

Just pick a preset template in `config.yaml` — no need to edit `timeline.yaml`:

```yaml
schedule:
  enabled: true
  preset: "morning_evening"     # Change this line
```

#### Available Preset Templates

| Template | Description | Push Behavior |
|----------|-------------|---------------|
| `morning_evening` | Incremental + evening summary (recommended) | Push new content all day + 19:00-21:00 daily summary |
| `always_on` | 24/7 monitoring | Push whenever new content appears, no time restrictions |
| `office_hours` | Office hours | Three-phase weekday push (morning briefing → noon update → closing summary), weekends incremental |
| `night_owl` | Night owl | Afternoon peek + late-night daily summary (22:00-01:00 cross-midnight) |
| `custom` | Fully customizable | Edit the `custom` section at the bottom of `timeline.yaml` |

#### Full Customization

If none of the preset templates fit your needs, edit the `custom` section at the bottom of `config/timeline.yaml` to freely define time periods, day plans, and week mappings. See the comments in `timeline.yaml` for details.

#### Important Notice

> ⚠️ **Users upgrading from older versions:**
> - v6.0.0 removed the old `notification.push_window` and `ai_analysis.analysis_window` configs
> - Please switch to the new `schedule` + `timeline.yaml` scheduling system
> - Old "push once per day" can be replaced with the `morning_evening` preset
> - Old "working hours push" can be replaced with the `office_hours` preset

> ⚠️ **GitHub Actions Users Note:**
> - GitHub Actions execution time is unstable, may have ±15 minutes deviation
> - Time period ranges should be at least **2 hours** wide
> - For precise timed push, recommend **Docker deployment** on personal server

</details>

### 9. How often does it run?

<details>
<summary>👉 Click to expand: <strong>Set Auto-Run Frequency</strong></summary>
<br>

**Configuration Location:** `schedule` section in `.github/workflows/crawler.yml`

```yaml
on:
  schedule:
    - cron: "0 * * * *"  # Run every hour
```

#### How to change the schedule?

GitHub Actions uses a time format called "Cron". You don't need to understand it deeply; just copy and replace the code below.

**Configuration Location**: `schedule` section in `.github/workflows/crawler.yml`

| I want... | Copy this line | Note |
|-----------|----------------|------|
| **Every Hour** | `- cron: "0 * * * *"` | **Default**, runs at minute 0 |
| **Every 30 Mins** | `- cron: "*/30 * * * *"` | Runs every 30 minutes |
| **Daily at 8 AM** | `- cron: "0 0 * * *"` | ⚠️ `0` because UTC 0:00 = Beijing 8:00 AM |
| **Work Hours (30m)** | `- cron: "*/30 0-14 * * *"` | Beijing 8:00 - 22:00 |
| **3 Times Daily** | `- cron: "0 0,6,12 * * *"` | Beijing 8:00, 14:00, 20:00 |

#### ⚠️ Two Important Notes

1. **Time Zone**: GitHub servers use **UTC time**.
   - **Math**: Your desired Beijing time **minus 8 hours** = value to fill.
   - *Example: For Beijing 20:00, fill in 12:00.*

2. **Don't run too often**: Suggest intervals no shorter than 30 minutes.
   - GitHub free resources are limited; running too frequently might get flagged.
   - Actions have startup delays, so precise timing isn't guaranteed anyway.

#### Step-by-Step Guide

1. In your GitHub repository, find `.github/workflows/crawler.yml`.
2. Click the ✏️ (Edit) button top right.
3. Find the line `cron: "..."` and replace the content inside quotes with the code above.
4. Click the green **Commit changes** button to save.

</details>

### 10. Push to multiple groups/devices

<details>
<summary>👉 Click to expand: <strong>Send to Multiple Recipients</strong></summary>
<br>

**Configuration Location:** `notification` section in `config/config.yaml`

> ### ⚠️ **Security First**
> **DO NOT write passwords/Tokens directly in `config.yaml`!**
> If you upload a file containing passwords to GitHub, the whole world can see it.
>
> **Correct Method**:
> - **GitHub Actions Users**: Add in Settings -> Secrets
> - **Docker Users**: Write in `.env` file (this file won't be uploaded)

#### How to push to multiple places?

Simple, just separate multiple addresses with a semicolon `;`.

**Example**:
Suppose you have two Feishu groups:
- Group 1: `https://.../webhook/aaa`
- Group 2: `https://.../webhook/bbb`

Config value:
`https://.../webhook/aaa;https://.../webhook/bbb`

#### Supported Platforms

| Platform | Method | Note |
|----------|--------|------|
| **Feishu/DingTalk/WeWork** | Separate URLs with `;` | Just chain them up |
| **Bark (iOS)** | Separate URLs with `;` | Push to multiple iPhones |
| **Telegram** | Separate Tokens and ChatIDs with `;` | ⚠️ **Order must match**: <br>Token1 ↔ ChatID1<br>Token2 ↔ ChatID2 |
| **ntfy** | Separate Topics and Tokens with `;` | If a topic needs no token, leave empty:<br>`token1;;token3` (middle is empty) |

#### Common Config Examples (GitHub Secrets / .env)

```bash
# Send to 3 Feishu groups
FEISHU_WEBHOOK_URL=https://hook1...;https://hook2...;https://hook3...

# Send to 2 DingTalk groups
DINGTALK_WEBHOOK_URL=https://oapi...;https://oapi...

# Send to 2 Telegram users (Match one-to-one)
TELEGRAM_BOT_TOKEN=tokenA;tokenB
TELEGRAM_CHAT_ID=userA;userB
```

> **Tip**: Default limit is 3 accounts per platform to prevent abuse. Adjust `MAX_ACCOUNTS_PER_CHANNEL` if needed.

</details>

<br>

### 11. Where is the data saved?

<details id="storage-config">
<summary>👉 Click to expand: <strong>Choose Data Storage Location</strong></summary>
<br>

#### Where is the data saved?

The system automatically selects the best location for you, so you usually don't need to worry about it:

| Your Environment | Data Location | Description |
|------------------|---------------|-------------|
| **Docker / Local** | **Local Disk** | Saved in the `output/` folder within the project directory. |
| **GitHub Actions** | **Cloud Storage** | Since GitHub Actions environments are destroyed after running, cloud storage (e.g., Cloudflare R2) is required. |

#### How to configure cloud storage? (For GitHub Actions Users)

If you run on GitHub Actions, you need a "cloud drive" to save data. For example, Cloudflare R2 (free tier is generous).

**Add these 5 variables to GitHub Secrets:**

| Variable Name | Value |
|---------------|-------|
| `STORAGE_BACKEND` | `remote` |
| `S3_BUCKET_NAME` | Your bucket name |
| `S3_ACCESS_KEY_ID` | Your Access Key |
| `S3_SECRET_ACCESS_KEY` | Your Secret Key |
| `S3_ENDPOINT_URL` | Your R2 endpoint URL |

> 💡 **Tutorial**: How to apply for R2? See [Quick Start - Remote Storage Configuration](README-EN-detail-features-deployment-channels.md#-quick-start)

#### How long is data kept?

By default, we never delete your data. If you want to save space, you can enable "Auto Cleanup".

**Config Location**: `config/config.yaml`

```yaml
storage:
  local:
    retention_days: 30    # Keep local data for 30 days (0 = forever)
  remote:
    retention_days: 30    # Keep cloud data for 30 days
```

#### Push time is wrong? (Timezone Settings)

If you are overseas or find the push time doesn't match your local time, you can change the timezone.

**Config Location**: `config/config.yaml`

```yaml
app:
  timezone: "Asia/Shanghai"  # Default is China Standard Time
```
- Example for Los Angeles: `America/Los_Angeles`
- Example for London: `Europe/London`

</details>

### 12. Let AI help me analyze hot topics

<details id="ai-analysis-config">
<summary>👉 Click to expand: <strong>Enable AI Smart Analysis</strong></summary>

#### What can AI do for me?

After enabling this feature, AI acts as a professional analyst. When pushing a batch of news, it will:
1. **Auto-Read**: Read all matched trending news.
2. **Deep Think**: Analyze connections between seemingly isolated news items.
3. **Write Report**: Append a concise and profound "Insight Report" at the end of the push message.

**Includes**: Trending topic summary, public opinion direction, cross-platform correlation, potential impact assessment, etc.

#### How to enable AI Analysis?

Use GitHub Secrets for Actions, `docker/.env` for Docker Compose, or a project-root `.env` file when running from source. Existing process environment variables take precedence over local `.env` values. Other settings come from `config/config.yaml`.

**Common settings**

| Variable Name | Value | Description |
|--------------|-------|-------------|
| `AI_ANALYSIS_ENABLED` | `true` | Enable switch |
| `AI_API_KEY` | `sk-xxxxxx` | Your API Key |
| `AI_MODEL` | `deepseek/deepseek-flash` | Optional override for `ai.model` |

**Supported AI Providers** (Based on LiteLLM, supports 100+ providers):

| Provider | AI_MODEL Value | Description |
|----------|----------------|-------------|
| **DeepSeek** (Recommended) | `deepseek/deepseek-flash` | Leave `AI_API_BASE` blank for direct access. [DeepSeek still accepts the old name](https://api-docs.deepseek.com/) `deepseek-v4-flash` |
| **OpenAI** | `openai/gpt-4o`<br>`openai/gpt-4o-mini` | GPT-4o series |
| **Google Gemini** | `gemini/gemini-3.5-flash-lite` | TrendRadar omits temperature when LiteLLM reports it as unsupported |
| **OpenAI-compatible gateway** | `openai/<gateway-model-id>` | Set `AI_API_BASE` to the gateway's base URL |

> 💡 **New Feature**: Now based on [LiteLLM](https://github.com/BerriAI/litellm) unified interface, supporting 100+ AI providers with simpler configuration and better error handling.

**Optional settings**

| Setting | Template default | Description |
|--------------|---------|-------------|
| `AI_API_BASE` | (auto) | Custom API endpoint (e.g., OneAPI, local models) |
| `ai.temperature` | `1.0` | Sampling temperature |
| `ai.max_tokens` | `5000` | Set to 0 to omit the token limit in calls to LiteLLM |
| `ai.timeout` | `120` | Timeout in seconds. The process environment variable `AI_TIMEOUT` overrides it |
| `ai.num_retries` | `1` | Number of retries on failure |
| `ai.fallback_models` | `[]` | Backup models to try in order if the primary fails |

Set the `ai.*` fields in the `ai` section of `config/config.yaml`. The bundled Compose and Actions files do not forward `AI_TIMEOUT`, so set `ai.timeout` directly for these deployments.

**Choosing backup models**

For a single OpenAI-compatible gateway, use the `openai/` prefix for every model. A different provider does not inherit the primary model's key, base URL or custom headers. Set its own credentials in the running process, such as `OPENAI_API_KEY` for OpenAI. Leave the list empty if you do not need fallback.

#### Advanced: AI Translation

If you subscribe to foreign RSS feeds (like Hacker News), AI can translate the content into your native language.

**Configuration Location**: `config/config.yaml`

```yaml
ai_translation:
  enabled: true          # Enable translation
  language: "Chinese"    # Target language (Chinese, English, Japanese...)
```

#### Advanced: Customize AI "Persona"

Think the AI sounds too official? You can modify its prompt to change its style (e.g., "Sarcastic Commentator", "Senior Investment Advisor").

- **File**: `config/ai_analysis_prompt.txt`
- **Method**: Edit with a text editor, tell AI what analysis style you want.

</details>

### 13. Let TrendRadar search the web on a schedule

<details id="web-search-config">
<summary>👉 Click to expand: <strong>Enable Scheduled Web Search (v6.12.0 New)</strong></summary>
<br>

#### When is Web Search useful?

- **Hotlists** tell you what everyone is talking about, **RSS** follows fixed feeds, and **Web Search** acts like a research assistant that periodically searches the open web for specific niches (government policies, company releases, open-source launches).
- Results appear in their own **Web Search** section and are **not filtered** by `frequency_words.txt` or AI filtering.

#### 3 Steps to Enable

**Step 1: Set up an API Key**

Uses the **DeepSeek native Web Search API** by default (extensible to additional providers):
- If you already configured a DeepSeek `AI_API_KEY`, **Web Search reuses it automatically**.
- To use a separate key, set `WEB_SEARCH_API_KEY` (or `DEEPSEEK_API_KEY`) in GitHub Secrets / `.env` (or `web_search.providers.deepseek.api_key` in `config/config.yaml`).

**Step 2: Add topics to `config/search_queries.txt`**

Leave a blank line between topics (also editable in the visual config editor):

```txt
[GLOBAL_FILTER]
clickbait
-site:example-spam.com

[SEARCH_TOPICS]

[AI Policy & Regulation]
AI infrastructure regulation policy latest update
AI compute subsidy pilot policy
@8
~7d

[Official Low-Altitude Policy]
low altitude economy policy site:gov.cn
@5
~14d

DeepSeek new open source model release
```

> 💡 **Quick syntax**: `[Topic Name]` sets a display title; `site:domain` limits to one site; `-site:domain` blocks a site; `!word` excludes matching results; `@N` caps items per topic; `~Nd` limits freshness to the last N days (`~0d` = unlimited).

**Step 3: Turn it on in `config/config.yaml`**

```yaml
web_search:
  enabled: true                   # Or set env var WEB_SEARCH_ENABLED=true
  provider: "deepseek"
  query_mode: "direct"            # direct = search as written | smart = AI distills long prompts (cached daily)
  fetch_count: 20                 # Wide recall per query (same per-request cost on DeepSeek)
  max_items_per_topic: 8          # Final display cap per topic after filtering
  min_score: 0.45                 # Relevance threshold (0-1, higher = stricter)
  min_authority: 0                # Site authority threshold (-1 any, 0 normal, 3 authoritative, 4 official)
  freshness_days: 7               # Only keep pages from the last 7 days
  dedup_days: 7                   # Avoid repeating the same URL across 7 days
```

> 💡 **Tips**: Control which time slots run Web Search via `search: true/false` in `config/timeline.yaml`; keep `ai_analysis.include_web_search: true` to get automatic "Web Search Topic Insights"; you can even disable `platforms` and `rss` to run TrendRadar purely as a scheduled web search tracker.

</details>

<br>

