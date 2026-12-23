# TrendRadar README（中文）— 详情

核心功能全文、Cloudflare Pages 部署、快速开始，以及每个推送渠道的分步配置（企业微信、个人微信、飞书、钉钉、Telegram、邮件、ntfy、Bark、Slack、通用 Webhook）和远程云存储教程。配置某个渠道或核对某项功能的确切行为时打开。

与同目录 `README.md` 配套；先看主文件了解当前默认值与破坏性变更。

---

## ✨ 核心功能

### **全网热点聚合**

- 知乎
- 抖音
- bilibili 热搜
- 华尔街见闻
- 贴吧
- 百度热搜
- 财联社热门
- 澎湃新闻
- 凤凰网
- 今日头条
- 微博

默认监控 11 个主流平台，也可自行增加额外的平台

> 💡 详细配置教程见 [配置详解 - 平台配置](README-detail-configuration.md#1-平台配置)

### **RSS 订阅源支持**（v4.5.0 新增）

支持 RSS/Atom 订阅源抓取，按关键词分组统计（与热榜格式一致）：

- **统一格式**：RSS 与热榜使用相同的关键词匹配和显示格式
- **简单配置**：直接在 `config.yaml` 中添加 RSS 源
- **合并推送**：热榜和 RSS 合并为一条消息推送
- **新鲜度过滤**：自动过滤超过指定天数的旧文章，避免重复推送。支持全局默认天数和单源独立设置

> 💡 RSS 使用与热榜相同的 `frequency_words.txt` 进行关键词过滤

### **联网搜索支持**（v6.12.0 新增）

作为热榜与 RSS 之外的**第三数据源**，联网搜索让你像雇了一位专职助理，按时去全网搜集你关心的特定主题（比如某行业最新政策、竞争对手动态、某个开源项目发布等）：

- **独立成区，不被误过滤**：你主动指定去搜的内容本身就是想看的，结果会单独展示在「联网搜索」专区，**不会再被 `frequency_words.txt` 或 AI 筛选过滤掉**
- **写法极简，空一行就是一个主题**：在 `config/search_queries.txt` 里直接写想搜的话，空一行就开启下一个主题；还支持 `site:gov.cn`（只看官网）、`-site:`（屏蔽营销号）、`!排除词`、`@数量`（限制条数）、`~7d`（只看近 7 天）等实用小技巧
- **质量漏斗防刷屏**：单次广召回后按相关性分数（`min_score`）、网站权威度（`min_authority`）和单主题条数上限（`max_items_per_topic`）自动精选高价值内容，并自动跨天去重
- **口语也能直接搜**：把 `query_mode` 设为 `smart` 后，直接写一句大白话（如「帮我关注低空经济最近一周的国家级政策」），AI 会自动提炼成精准搜索词并当天复用
- **独立调度与 AI 专题研判**：可在 `timeline.yaml` 里单独控制哪些时段执行联网搜索；开启 AI 分析后还会自动输出「联网搜索专题研判」；可与热榜、RSS 混用，也能**单独只开联网搜索**运行

> 💡 详细配置与快速上手见 [配置详解 - 让程序按时帮我全网搜特定主题](README-detail-configuration.md#13-让程序按时帮我全网搜特定主题)

### **可视化配置编辑器**

首次使用可以在引导模式改一个新闻来源或关键词，复制对应文件到项目里试跑。回到同一浏览器可接着上次的步骤编辑，也能在「改动与恢复」中对照初始配置。

专业模式可对照编辑主配置、时间线、关键词、搜索主题和三份 AI 文本，共七个文件。选中源码中的字段或段落，右侧表单会跟随定位。修改表单也会同步写回源码。

界面支持简体中文、繁体中文、英语、德语、日语、韩语、俄语和土耳其语。配置模板提供中英文两种版本。

👉 **在线体验**：[https://sansan0.github.io/TrendRadar/](https://sansan0.github.io/TrendRadar/)

<img src="/_image/editor.png" alt="可视化配置编辑器" width="80%">

### **智能推送策略**

**三种推送模式**：

| 模式 | 适用场景 | 推送特点 |
|------|---------|---------|
| **当日汇总** (daily) | 企业管理者/普通用户 | 按时推送当日所有匹配新闻（会包含之前推送过的） |
| **当前榜单** (current) | 自媒体人/内容创作者 | 按时推送当前榜单匹配新闻（持续在榜的每次都出现） |
| **增量监控** (incremental) | 投资者/交易员 | 仅推送新增内容，零重复 |

> 💡 **快速选择指南：**
> - 不想看到重复新闻 → 用 `incremental`（增量监控）
> - 想看完整榜单趋势 → 用 `current`（当前榜单）
> - 需要每日汇总报告 → 用 `daily`（当日汇总）
>
> 详细对比和配置教程见 [配置详解 - 推送模式详解](README-detail-configuration.md#3-推送模式详解)

**附加功能**（可选）：

| 功能 | 说明 | 默认 |
|------|------|------|
| **调度系统** | 按周一到周日逐日编排：为每天分配不同时间段、推送模式、联网搜索开关和 AI 分析策略。**每个时段可独立设置筛选方式（关键词/AI）和关注方向**，实现不同时间看不同类型新闻。内置 5 种预设（always_on / morning_evening / office_hours / night_owl / custom），也可自定义。支持工作日/周末差异化、跨午夜时段、per-period 去重、时段冲突检测（v6.0.0 + v6.5.0 + v6.12.0） | morning_evening |
| **内容顺序配置** | 通过 `display.region_order` 调整各区域（热榜、RSS、联网搜索、新增热点、独立展示区、AI 分析）的显示顺序；通过 `display.regions` 控制各区域是否显示（v5.2.0 + v6.12.0） | 见配置文件 |
| **显示模式切换** | `keyword`=按关键词分组，`platform`=按平台分组（v4.6.0 新增） | keyword |

> 💡 详细配置教程见 [推送内容怎么显示？](README-detail-configuration.md#7-推送内容怎么显示) 和 [什么时候给我推送？](README-detail-configuration.md#8-什么时候给我推送)

### **精准内容筛选**

设置个人关键词（如：AI、比亚迪、教育政策），只推送相关热点，过滤无关信息

> 💡 **基础配置教程**：[关键词配置 - 基础语法](README-detail-configuration.md#关键词基础语法)
>
> 💡 **高级配置教程**：[关键词配置 - 高级配置](README-detail-configuration.md#关键词高级配置)
>
> 💡 也可以不做筛选，完整推送所有热点（将 frequency_words.txt 留空）

### **AI 智能筛选新闻**（v6.5.0 新增）

用自然语言描述你的兴趣，AI 自动分类新闻，替代传统关键词匹配

- **自然语言兴趣描述**：在 `ai_interests.txt` 中用日常语言写下关注方向，无需学习关键词语法
- **两阶段智能处理**：AI 先从兴趣描述提取结构化标签，再对新闻按标签批量分类打分
- **分数阈值控制**：通过 `ai_filter.min_score` 精确控制推送质量，只推送高相关度新闻
- **自动回退保障**：AI 筛选失败时自动回退到关键词匹配，确保推送不中断
- **智能标签更新**：兴趣变更时 AI 自动评估变化幅度，决定增量或全量重分类
- **灵活切换**：`filter.method` 支持 `keyword`（默认）和 `ai` 两种模式，Timeline 可按时段覆盖
- **分时段个性化**：不同时间段可以使用不同的关键词文件或 AI 兴趣描述。例如早上用"科技词库"快速过滤，晚上换成"金融兴趣"做 AI 深度筛选

```yaml
# config.yaml 快速启用示例
filter:
  method: ai          # keyword（默认）| ai
ai_filter:
  min_score: 6         # 推送最低分数阈值（1-10）
```

> 💡 AI 筛选与 AI 分析/翻译共享模型配置，只需配置一次 `ai.api_key`

### **热点趋势分析**

实时追踪新闻热度变化，让你不仅知道"什么在热搜"，更了解"热点如何演变"

- **时间轴追踪**：记录每条新闻从首次出现到最后出现的完整时间跨度
- **热度变化**：统计新闻在不同时间段的排名变化和出现频次
- **新增检测**：实时识别新出现的热点话题，用🆕标记第一时间提醒
- **持续性分析**：区分一次性热点话题和持续发酵的深度新闻
- **跨平台对比**：同一新闻在不同平台的排名表现，看出媒体关注度差异

> 💡 推送格式说明见 [消息样式说明](README-detail-configuration.md#5-我收到的消息长什么样)

### **个性化热点算法**

不再被各个平台的算法牵着走，TrendRadar 会重新整理全网热搜

> 💡 三个比例可以调整，详见 [配置详解 - 热点权重调整](README-detail-configuration.md#4-热点权重调整)

### **多渠道多账号推送**

支持**企业微信**(+ 微信推送方案)、**飞书**、**钉钉**、**Telegram**、**邮件**、**ntfy**、**Bark**、**Slack**、**通用 Webhook**（可对接 Discord、IFTTT 等任意平台），消息直达手机和邮箱

> 💡 详细配置教程见 [推送到多个群/设备](README-detail-configuration.md#10-推送到多个群设备)

### **AI 多语言翻译**（v5.2.0 新增）

将推送内容翻译为任意语言，打破语言壁垒，无论是阅读国内热点还是通过 RSS 订阅海外资讯，都能以母语轻松获取

- **一键翻译**：在 `config.yaml` 中设置 `ai_translation.enabled: true` 和目标语言即可
- **多语言支持**：支持 English、Korean、Japanese、French 等任意语言
- **智能批量处理**：自动批量翻译，减少 API 调用次数，节省成本
- **自定义风格**：通过 `ai_translation_prompt.txt` 自定义翻译风格和术语
- **共享模型配置**：与 AI 分析功能共用 `ai` 配置段的模型设置

```yaml
# config.yaml 快速启用示例
ai_translation:
  enabled: true
  language: "English"  # 翻译目标语言
```

> 💡 翻译功能与 AI 分析功能共享模型配置，只需配置一次 `ai.api_key` 即可同时使用两个功能

**RSS 源参考**：以下是一些 RSS 订阅源合集，可按需选用
- [awesome-tech-rss](https://github.com/tuan3w/awesome-tech-rss) - 科技、创业、编程领域博客和媒体
- [awesome-rss-feeds](https://github.com/plenaryapp/awesome-rss-feeds) - 世界各国主流新闻媒体 RSS 合集

> ⚠️ 部分海外媒体内容可能涉及敏感话题，AI 模型可能拒绝翻译，建议根据实际需求筛选订阅源

### **HTML 报告浏览器增强与邮件兼容**（v6.6.0 新增 · v6.12.0 全面升级）

在浏览器中打开推送的 HTML 报告，自动解锁现代极简视觉与丰富交互（同时针对邮箱客户端做了专项净化兼容）：

- **统一极简视觉与零 Emoji 图标**：全板块采用纯白发丝边框卡片与柔和语义色微标，亮/暗双模式一致通透，告别杂乱花哨排版
- **排名变化轨迹与时间点浮层**：悬停或点击每条热榜的「排名胶囊」，即可弹出毛玻璃走势折线图与逐时间点排名变化明细（含脱榜断点标记）
- **顶部指标悬停详解与联动跳转**：悬停头部三数据源、新增条目与 AI 分析数字可查看完整构成明细，点击直接切换对应分区视图
- **宽屏分栏与分段滑块导航**：桌面端自动展开 1200px 宽屏布局，支持按热榜 / RSS / 联网搜索 / 独立展示 / 新增 / AI 分析一键切换视图
- **高效阅读与一键复制**：按 `/` 实时搜索标题与摘要；悬停新闻序号、RSS 卡片、搜索词芯片或 AI 洞察块均可一键复制；右下角磨砂玻璃悬浮坞自带阅读进度环与可点击快捷键面板（`W` 宽屏、`D` 暗色、`/` 搜索、`?` 快捷操作）
- **邮件客户端专项净化**：发送邮件前自动剥离脚本、死按钮与交互浮层，正文体积缩减约 70%+（远离 Gmail 102KB 截断红线），全部主题与分区纵向完整展开

> 💡 本地打开网页版保留完整交互；发往邮箱时自动净化为高兼容静态版，互不干扰

### **灵活存储架构**（v4.0.0 重大更新）

**多存储后端支持**：
- **远程云存储**：GitHub Actions 环境默认，支持 S3 兼容协议（R2/OSS/COS 等），数据存储在云端，不污染仓库
- **本地 SQLite 数据库**：Docker/本地环境默认，数据完全可控
- **自动后端选择**：根据运行环境智能切换存储方式

> 💡 详细说明见 [数据保存在哪里？](README-detail-configuration.md#11-数据保存在哪里)

### **多端部署**
- **GitHub Actions**：定时自动爬取 + 远程云存储（需签到续期）
- **Docker 部署**：支持多架构容器化运行，数据本地存储
- **本地运行**：Windows/Mac/Linux 直接运行


### **AI 分析推送（v5.0.0 新增）**

使用 AI 大模型对推送内容进行深度分析，自动生成热点洞察报告

- **智能分析**：自动分析热点趋势、关键词热度、跨平台关联、潜在影响
- **多提供商** 通过 LiteLLM 接入 DeepSeek、OpenAI、Gemini 和本地 Ollama 等服务，支持按顺序切换备用模型。
- **分析模式独立**：AI 的分析范围可以和推送不同——推送只发新增消息（避免打扰），但 AI 可以分析当天全部新闻（看完整趋势）
- **灵活推送**：可选仅原始内容、仅 AI 分析、或两者都推送
- **自定义提示词**：通过 `config/ai_analysis_prompt.txt` 自定义分析角度

> 💡 详细配置教程见 [让 AI 帮我分析热点](README-detail-configuration.md#12-让-ai-帮我分析热点)

### **独立展示区（v5.0.0 新增）**

为指定平台提供完整热榜展示，不受关键词过滤影响

- **完整热榜**：指定平台的热榜完整展示，适合想看完整排名的用户
- **RSS 独立展示**：RSS 源内容可完整展示，不受关键词限制
- **AI 深度分析**：可独立开启 AI 对完整热榜的趋势分析，无需在推送中展示
- **灵活配置**：支持配置展示平台、RSS 源、最大条数

> 💡 详细配置教程见 [推送内容怎么显示？ - 独立展示区](README-detail-configuration.md#7-推送内容怎么显示)

### **AI 智能分析（v3.0.0 新增）**

用支持 MCP 的 AI 客户端查询新闻和分析趋势。数据放在另一台电脑或 VPS 上时，可以通过 [HTTPS 反向代理和 Bearer 令牌](README-detail-mcp-related.md#https-反向代理)或 [SSH 隧道](README-detail-mcp-related.md#ssh-隧道)连接，无需向公网开放 3333 端口。

> **💡 使用提示**：AI 功能需要本地新闻数据支持
> - 项目自带测试数据，可立即体验功能
> - 建议自行部署运行项目，获取更实时的数据
>
> 详见 [AI 智能分析](README-detail-mcp-related.md#-ai-智能分析)

### **网页部署**

运行后根目录生成 `index.html`，即为完整的新闻报告页面。

> **部署方式**：点击 **Use this template** 创建仓库，可部署到 Cloudflare Pages 或 GitHub Pages 等静态托管平台。
>
> **💡 提示**：启用 GitHub Pages 可获得在线访问地址，进入仓库 Settings → Pages 即可开启。[效果预览](https://sansan0.github.io/TrendRadar/)
>
> ⚠️ 原 GitHub Actions 自动存储功能已下线（该方案曾导致 GitHub 服务器负载过高，影响平台稳定性）。

<a id="cloudflare-deploy"></a>

### ☁️ 自动部署到 Cloudflare Pages（可选 · 国内访问更快）

GitHub Pages 在国内访问较慢，[Cloudflare Pages](https://pages.cloudflare.com/) 的访问速度更友好。配置完成后，GitHub Actions 每次运行都会自动把最新的 `index.html` 推送到 Cloudflare Pages，无需任何手动操作。

> **前置条件**：已完成 [GitHub Actions 部署](#-快速开始) 并能正常生成网页报告。

**① 创建 Cloudflare Pages 项目**

登录 [Cloudflare Dashboard](https://dash.cloudflare.com/) → **Workers & Pages** → **Create** → **Pages** → 选择 **Upload assets（直接上传）**，填写一个项目名称（例如 `trendradar`，请记住它），随意上传一个文件完成首次创建（后续会被 Actions 自动覆盖）。

**② 获取 API Token 与 Account ID**

- **API Token**：右上角头像 → **My Profile** → **API Tokens** → **Create Token** → **Create Custom Token**，权限选择 `Account` → `Cloudflare Pages` → `Edit`，创建后复制 Token（仅显示一次）。
- **Account ID**：在 **Workers & Pages** 页面右侧栏即可找到（或任意域名 **Overview** 页面右下角）。

**③ 在 GitHub 仓库添加 3 个 Secrets**

进入仓库 `Settings` → `Secrets and variables` → `Actions` → `New repository secret`，依次添加：

| Name（名称） | Secret（值） |
|:---|:---|
| `CLOUDFLARE_API_TOKEN` | 上一步创建的 API Token |
| `CLOUDFLARE_ACCOUNT_ID` | 你的 Cloudflare Account ID |
| `CLOUDFLARE_PROJECT_NAME` | Cloudflare Pages 项目名（如 `trendradar`） |

配置完成后，下一次 GitHub Actions 运行即会自动部署，访问地址为 `https://<项目名>.pages.dev`。

> 💡 **说明**：三个 Secret 缺任意一个都会自动跳过 Cloudflare 部署，不会影响新闻推送等其它功能；如需绑定自定义域名，可在 Pages 项目的 **Custom domains** 中设置。

### **减少 APP 依赖**

从"被算法推荐绑架"变成"主动获取自己想要的信息"

**适合人群：** 投资者、自媒体人、企业公关、关心时事的普通用户

**典型场景：** 股市投资监控、品牌舆情追踪、行业动态关注、生活资讯获取


| 网页效果(邮箱推送效果) | 飞书推送效果 | AI 分析推送效果 |
|:---:|:---:|:---:|
| ![网页效果](_image/github-pages.png) | ![飞书推送效果](_image/feishu.jpg) | ![AI分析推送效果](_image/ai.jpg) |


<br>

## 🚀 快速开始

> **提醒**：建议先 **[查看最新官方文档](https://github.com/sansan0/TrendRadar?tab=readme-ov-file)**，确保配置步骤是最新的。

### 请选择适合你的部署方式

#### Ⓐ 方案一：Docker 部署（推荐 🔥）

* **特点**：比 GitHub Actions 更稳定，数据本地存储（无需配置云存储）
* **适用**：有自己的服务器、NAS 或长期运行的电脑
* **注意**：你需要阅读了解下方的基础配置流程，然后跳转到 Docker 教程进行部署。

#### Ⓑ 方案二：GitHub Actions 部署（本章节内容 ⬇️）

* **特点**：无服务器，数据存储在 **远程云存储**（推荐配置）
* **适用**：没有服务器的用户，利用 GitHub 免费资源
* **注意**：需配置云存储以获得完整体验，且需定期签到续期

<a id="local-deploy"></a>

#### Ⓒ 方案三：本地部署（uv）

* **特点**：直接在本机运行，无需 Docker，适合开发调试或无 Docker 环境的用户
* **适用**：Windows / Mac / Linux 用户（无需预装 Python，uv 会自动管理）
* **步骤**：

   **1. 安装 uv**（如已安装可跳过，无需预装 Python）

   ```bash
   # macOS / Linux
   curl -LsSf https://astral.sh/uv/install.sh | sh

   # Windows (PowerShell)
   powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
   ```

   **2. 克隆并运行**

   ```bash
   git clone https://github.com/sansan0/TrendRadar.git
   cd TrendRadar
   uv sync          # 自动安装 Python 和项目依赖
   uv run python -m trendradar
   ```

   > 💡 **提示**：
   > - uv 会自动管理 Python 版本，无需手动安装 Python
   > - Windows 用户也可以双击 `setup-windows.bat` 一键安装依赖
   > - Mac 用户可使用 `bash setup-mac.sh`
   > - 运行前请先编辑 `config/config.yaml` 填写推送渠道等配置，参考下方的基础配置流程

### 1️⃣ 第一步：获取项目代码

   点击本仓库页面右上角的绿色 **[Use this template]** 按钮 → 选择 "Create a new repository"。

   > ⚠️ 提醒：
   > - 后续文档中提到的 "Fork" 均可理解为 "Use this template"
   > - 使用 Fork 可能导致运行异常，详见 [Issue #606](https://github.com/sansan0/TrendRadar/issues/606)

   <br>

### 2️⃣ 第二步：设置 GitHub Secrets

   在你 Fork 后的仓库中，进入 `Settings` > `Secrets and variables` > `Actions` > `New repository secret`

   **📌 重要说明（请务必仔细阅读）：**

   - **一个 Name 对应一个 Secret**：每添加一个配置项，点击一次"New repository secret"按钮，填写一对"Name"和"Secret"
   - **保存后看不到值是正常的**：出于安全考虑，保存后重新编辑时，只能看到 Name（名称），看不到 Secret（值）的内容
   - **严禁自创名称**：Secret 的 Name（名称）必须**严格使用**下方列出的名称（如 `WEWORK_WEBHOOK_URL`、`FEISHU_WEBHOOK_URL` 等），不能自己随意修改或创造新名称，否则系统无法识别
   - **可以同时配置多个平台**：系统会向所有配置的平台发送通知

   **配置示例：**

   <img src="_image/secrets.png" alt="GitHub Secrets 配置示例"/>

   如上图所示，每一行是一个配置项：
   - **Name（名称）**：必须使用下方展开内容中列出的固定名称（如 `WEWORK_WEBHOOK_URL`）
   - **Secret（值）**：填写你从对应平台获取的实际内容（如 Webhook 地址、Token 等）

   <br>

   <details>
   <summary>👉 点击展开：<strong>企业微信机器人</strong>（配置最简单最迅速）</summary>
   <br>

   **GitHub Secret 配置（⚠️ Name 名称必须严格一致）：**
   - **Name（名称）**：`WEWORK_WEBHOOK_URL`（请复制粘贴此名称，不要手打，避免打错）
   - **Secret（值）**：你的企业微信机器人 Webhook 地址

   <br>

   **机器人设置步骤：**

   #### 手机端设置：
   1. 打开企业微信 App → 进入目标内部群聊
   2. 点击右上角"…"按钮 → 选择"消息推送"
   3. 点击"添加" → 名称输入"TrendRadar"
   4. 复制 Webhook 地址，点击保存，复制的内容配置到上方的 GitHub Secret 中

   #### PC 端设置流程类似
   </details>

   <details>
   <summary>👉 点击展开：<strong>个人微信推送</strong>（基于企业微信应用，推送到个人微信）</summary>
   <br>

   > 由于该方案是基于企业微信的插件机制，推送样式为纯文本（无 markdown 格式），但可以直接推送到个人微信，无需安装企业微信 App。

   **GitHub Secret 配置（⚠️ Name 名称必须严格一致）：**
   - **Name（名称）**：`WEWORK_WEBHOOK_URL`（请复制粘贴此名称，不要手打）
   - **Secret（值）**：你的企业微信应用 Webhook 地址

   - **Name（名称）**：`WEWORK_MSG_TYPE`（请复制粘贴此名称，不要手打）
   - **Secret（值）**：`text`

   <br>

   **设置步骤：**

   1. 完成上方的企业微信机器人 Webhook 设置
   2. 添加 `WEWORK_MSG_TYPE` Secret，值设为 `text`
   3. 按照下面图片操作，关联个人微信
   4. 配置好后，手机上的企业微信 App 可以删除

   <img src="_image/wework.png" title="个人微信推送配置"/>

   **说明**：
   - 与企业微信机器人使用相同的 Webhook 地址
   - 区别在于消息格式：`text` 为纯文本，`markdown` 为富文本（默认）
   - 纯文本格式会自动去除所有 markdown 语法（粗体、链接等）

   </details>

   <details>
   <summary>👉 点击展开：<strong>飞书机器人</strong>（消息显示相对友好）</summary>
   <br>

   > **注意**：原「飞书机器人助手 (BotBuilder)」将于 2026 年 6 月 30 日下线，请使用下方的**群组自定义机器人**方式配置。已有的 BotBuilder webhook 地址将失效，需要重新配置。

   若启用 **AI 分析**，飞书推送偶发（约 5% 概率）会有数分钟延迟（推测为平台对 AI 生成内容的合规性审核）。

   **GitHub Secret 配置（⚠️ Name 名称必须严格一致）：**
   - **Name（名称）**：`FEISHU_WEBHOOK_URL`（请复制粘贴此名称，不要手打）
   - **Secret（值）**：你的飞书自定义机器人 Webhook 地址（格式：`https://open.feishu.cn/open-apis/bot/v2/hook/xxxxxxxxx`）

   **配置步骤：**

   1. 进入目标群组，在群组右上角点击 **更多** 按钮，并点击 **设置**。

   ![进入群设置](_image/feishu-bot/step1-group-settings.png)

   2. 在右侧 **设置** 界面，点击 **群机器人**。

   ![点击群机器人](_image/feishu-bot/step2-group-bot.png)

   3. 在 **群机器人** 界面点击 **添加机器人**。

   4. 在 **添加机器人** 对话框，找到并点击 **自定义机器人**。

   ![选择自定义机器人](_image/feishu-bot/step3-custom-bot.png)

   5. 设置自定义机器人的头像、名称（如"TrendRadar 热点监控"）与描述，并点击 **添加**。

   ![设置机器人信息](_image/feishu-bot/step4-set-name.png)

   6. 获取自定义机器人的 **webhook 地址**，并点击 **完成**。

   > ⚠️ 请妥善保存此 webhook 地址，不要公布在 GitHub、博客等可公开查阅的网站上，避免地址泄露后被恶意调用发送垃圾消息。

   ![复制 webhook 地址](_image/feishu-bot/step5-webhook-url.png)

   7. 将复制的 Webhook 地址配置到 GitHub Secrets 中的 `FEISHU_WEBHOOK_URL`。

   > 💡 配置完成后，你可以在群组名称右侧点击机器人图片，进入自定义机器人详情页，管理配置信息。
   >
   > 📖 官方文档：[自定义机器人使用指南](https://open.feishu.cn/document/client-docs/bot-v3/add-custom-bot)

   </details>

   <details>
   <summary>👉 点击展开：<strong>钉钉机器人</strong></summary>
   <br>

   **GitHub Secret 配置（⚠️ Name 名称必须严格一致）：**
   - **Name（名称）**：`DINGTALK_WEBHOOK_URL`（请复制粘贴此名称，不要手打）
   - **Secret（值）**：你的钉钉机器人 Webhook 地址

   <br>

   **机器人设置步骤：**

   1. **创建机器人（仅 PC 端支持）**：
      - 打开钉钉 PC 客户端，进入目标群聊
      - 点击群设置图标（⚙️）→ 往下翻找到"机器人"点开
      - 选择"添加机器人" → "自定义"

   2. **配置机器人**：
      - 设置机器人名称
      - **安全设置**：
        - **自定义关键词**：设置 "热点"

   3. **完成设置**：
      - 勾选服务条款协议 → 点击"完成"
      - 复制获得的 Webhook URL
      - 将 URL 配置到 GitHub Secrets 中的 `DINGTALK_WEBHOOK_URL`

   **注意**：移动端只能接收消息，无法创建新机器人。
   </details>

   <details>
   <summary>👉 点击展开：<strong>Telegram Bot</strong></summary>
   <br>

   **GitHub Secret 配置（⚠️ Name 名称必须严格一致）：**
   - **Name（名称）**：`TELEGRAM_BOT_TOKEN`（请复制粘贴此名称，不要手打）
   - **Secret（值）**：你的 Telegram Bot Token

   - **Name（名称）**：`TELEGRAM_CHAT_ID`（请复制粘贴此名称，不要手打）
   - **Secret（值）**：你的 Telegram Chat ID

   **说明**：Telegram 需要配置**两个** Secret，请分别点击两次"New repository secret"按钮添加

   <br>

   **机器人设置步骤：**

   1. **创建机器人**：
      - 在 Telegram 中搜索 `@BotFather`（大小写注意，有蓝色徽章勾勾，有类似 37849827 monthly users，这个才是官方的，有一些仿官方的账号注意辨别）
      - 发送 `/newbot` 命令创建新机器人
      - 设置机器人名称（必须以"bot"结尾，很容易遇到重复名字，所以你要绞尽脑汁想不同的名字）
      - 获取 Bot Token（格式如：`123456789:AAHfiqksKZ8WmR2zSjiQ7_v4TMAKdiHm9T0`）

   2. **获取 Chat ID**：

      **方法一：通过官方 API 获取**
      - 先向你的机器人发送一条消息
      - 访问：`https://api.telegram.org/bot<你的Bot Token>/getUpdates`
      - 在返回的 JSON 中找到 `"chat":{"id":数字}` 中的数字

      **方法二：使用第三方工具**
      - 搜索 `@userinfobot` 并发送 `/start`
      - 获取你的用户 ID 作为 Chat ID

   3. **配置到 GitHub**：
      - `TELEGRAM_BOT_TOKEN`：填入第 1 步获得的 Bot Token
      - `TELEGRAM_CHAT_ID`：填入第 2 步获得的 Chat ID
   </details>

   <details>
   <summary>👉 点击展开：<strong>邮件推送</strong>（支持所有主流邮箱）</summary>
   <br>

   - 注意事项：为防止邮件群发功能被**滥用**，当前的群发是所有收件人都能看到彼此的邮箱地址。
   - 如果你没有过配置下面这种邮箱发送的经历，不建议尝试

   > ⚠️ **重要配置依赖**：邮件推送需要 HTML 报告文件。请确保 `config/config.yaml` 中的 `storage.formats.html` 设置为 `true`：
   > ```yaml
   > storage:
   >   formats:
   >     sqlite: true
   >     txt: false
   >     html: true   # 必须启用，否则邮件推送会失败
   > ```
   > 如果设置为 `false`，邮件推送时会报错：`错误：HTML文件不存在或未提供: None`

   <br>

   **GitHub Secret 配置（⚠️ Name 名称必须严格一致）：**
   - **Name（名称）**：`EMAIL_FROM`（请复制粘贴此名称，不要手打）
   - **Secret（值）**：发件人邮箱地址

   - **Name（名称）**：`EMAIL_PASSWORD`（请复制粘贴此名称，不要手打）
   - **Secret（值）**：邮箱密码或授权码

   - **Name（名称）**：`EMAIL_TO`（请复制粘贴此名称，不要手打）
   - **Secret（值）**：收件人邮箱地址（多个收件人用英文逗号分隔，也可以和 EMAIL_FROM 一样，自己发送给自己）

   - **Name（名称）**：`EMAIL_SMTP_SERVER`（可选配置，请复制粘贴此名称）
   - **Secret（值）**：SMTP服务器地址（可留空，系统会自动识别）

   - **Name（名称）**：`EMAIL_SMTP_PORT`（可选配置，请复制粘贴此名称）
   - **Secret（值）**：SMTP端口（可留空，系统会自动识别）

   **说明**：邮件推送需要配置至少**3个必需** Secret（EMAIL_FROM、EMAIL_PASSWORD、EMAIL_TO），后两个为可选配置

   <br>

   **支持的邮箱服务商**（自动识别 SMTP 配置）：

   | 邮箱服务商 | 域名 | SMTP 服务器 | 端口 | 加密方式 |
   |-----------|------|------------|------|---------|
   | **Gmail** | gmail.com | smtp.gmail.com | 587 | TLS |
   | **QQ邮箱** | qq.com | smtp.qq.com | 465 | SSL |
   | **Outlook** | outlook.com | smtp-mail.outlook.com | 587 | TLS |
   | **Hotmail** | hotmail.com | smtp-mail.outlook.com | 587 | TLS |
   | **Live** | live.com | smtp-mail.outlook.com | 587 | TLS |
   | **163邮箱** | 163.com | smtp.163.com | 465 | SSL |
   | **126邮箱** | 126.com | smtp.126.com | 465 | SSL |
   | **新浪邮箱** | sina.com | smtp.sina.com | 465 | SSL |
   | **搜狐邮箱** | sohu.com | smtp.sohu.com | 465 | SSL |
   | **天翼邮箱** | 189.cn | smtp.189.cn | 465 | SSL |
   | **阿里云邮箱** | aliyun.com | smtp.aliyun.com | 465 | TLS |
   | **Yandex邮箱** | yandex.com | smtp.yandex.com | 465 | TLS |
   | **iCloud邮箱** | icloud.com | smtp.mail.me.com | 587 | SSL |

   > **自动识别**：使用以上邮箱时，无需手动配置 `EMAIL_SMTP_SERVER` 和 `EMAIL_SMTP_PORT`，系统会自动识别。
   >
   > **反馈说明**：
   > - 如果你使用**其他邮箱**测试成功，欢迎开 [Issues](https://github.com/sansan0/TrendRadar/issues) 告知，我会添加到支持列表
   > - 如果上述邮箱配置有误或无法使用，也请开 [Issues](https://github.com/sansan0/TrendRadar/issues) 反馈，帮助改进项目
   >
   > **特别感谢**：
   > - 感谢 [@DYZYD](https://github.com/DYZYD) 贡献天翼邮箱（189.cn）配置并完成自发自收测试 ([#291](https://github.com/sansan0/TrendRadar/issues/291))
   > - 感谢 [@longzhenren](https://github.com/longzhenren) 贡献阿里云邮箱（aliyun.com）配置并完成测试 ([#344](https://github.com/sansan0/TrendRadar/issues/344))
   > - 感谢 [@ACANX](https://github.com/ACANX) 贡献 Yandex 邮箱（yandex.com）配置并完成测试 ([#663](https://github.com/sansan0/TrendRadar/issues/663))
   > - 感谢 [@Sleepy-Tianhao](https://github.com/Sleepy-Tianhao) 贡献 iCloud 邮箱（icloud.com）配置并完成测试 ([#728](https://github.com/sansan0/TrendRadar/issues/728))

   **常见邮箱设置：**

   #### QQ邮箱：
   1. 登录 QQ邮箱网页版 → 设置 → 账户
   2. 开启 POP3/SMTP 服务
   3. 生成授权码（16位字母）
   4. `EMAIL_PASSWORD` 填写授权码，而非 QQ 密码

   #### Gmail：
   1. 开启两步验证
   2. 生成应用专用密码
   3. `EMAIL_PASSWORD` 填写应用专用密码

   #### 163/126邮箱：
   1. 登录网页版 → 设置 → POP3/SMTP/IMAP
   2. 开启 SMTP 服务
   3. 设置客户端授权码
   4. `EMAIL_PASSWORD` 填写授权码
   <br>

   **高级配置**：
   如果自动识别失败，可手动配置 SMTP：
   - `EMAIL_SMTP_SERVER`：如 smtp.gmail.com
   - `EMAIL_SMTP_PORT`：如 587（TLS）或 465（SSL）
   <br>

   **如果有多个收件人(注意是英文逗号分隔)**：
   - EMAIL_TO="user1@example.com,user2@example.com,user3@example.com"

   </details>

   <details>
   <summary>👉 点击展开：<strong>ntfy 推送</strong>（开源免费，支持自托管）</summary>
   <br>

   **两种使用方式：**

   ### 方式一：免费使用（推荐新手） 🆓

   **特点**：
   - ✅ 无需注册账号，立即使用
   - ✅ 每天 250 条消息（足够 90% 用户）
   - ✅ Topic 名称即"密码"（需选择不易猜测的名称）
   - ⚠️ 消息未加密，不适合敏感信息, 但适合我们这个项目的不敏感信息

   **快速开始：**

   1. **下载 ntfy 应用**：
      - Android：[Google Play](https://play.google.com/store/apps/details?id=io.heckel.ntfy) / [F-Droid](https://f-droid.org/en/packages/io.heckel.ntfy/)
      - iOS：[App Store](https://apps.apple.com/us/app/ntfy/id1625396347)
      - 桌面：访问 [ntfy.sh](https://ntfy.sh)

   2. **订阅主题**（选择一个难猜的名称）：
      ```
      建议格式：trendradar-{你的名字缩写}-{随机数字}
   
      不能使用中文
      
      ✅ 好例子：trendradar-zs-8492
      ❌ 坏例子：news、alerts（太容易被猜到）
      ```

   3. **配置 GitHub Secret（⚠️ Name 名称必须严格一致）**：
      - **Name（名称）**：`NTFY_TOPIC`（请复制粘贴此名称，不要手打）
      - **Secret（值）**：填写你刚才订阅的主题名称

      - **Name（名称）**：`NTFY_SERVER_URL`（可选配置，请复制粘贴此名称）
      - **Secret（值）**：留空（默认使用 ntfy.sh）

      - **Name（名称）**：`NTFY_TOKEN`（可选配置，请复制粘贴此名称）
      - **Secret（值）**：留空

      **说明**：ntfy 至少需要配置 1 个必需 Secret (NTFY_TOPIC)，后两个为可选配置

   4. **测试**：
      ```bash
      curl -d "测试消息" ntfy.sh/你的主题名称
      ```

   ---

   ### 方式二：自托管（完全隐私控制） 🔒

   **适合人群**：有服务器、追求完全隐私、技术能力强

   **优势**：
   - ✅ 完全开源（Apache 2.0 + GPLv2）
   - ✅ 数据完全自主控制
   - ✅ 无任何限制
   - ✅ 零费用

   **Docker 一键部署**：
   ```bash
   docker run -d \
     --name ntfy \
     -p 80:80 \
     -v /var/cache/ntfy:/var/cache/ntfy \
     binwiederhier/ntfy \
     serve --cache-file /var/cache/ntfy/cache.db
   ```

   **配置 TrendRadar**：
   ```yaml
   NTFY_SERVER_URL: https://ntfy.yourdomain.com
   NTFY_TOPIC: trendradar-alerts  # 自托管可用简单名称
   NTFY_TOKEN: tk_your_token  # 可选：启用访问控制
   ```

   **在应用中订阅**：
   - 点击"Use another server"
   - 输入你的服务器地址
   - 输入主题名称
   - （可选）输入登录凭据

   ---

   **常见问题：**

   <details>
   <summary><strong>Q1: 免费版够用吗？</strong></summary>

   每天 250 条消息对大多数用户足够。按 30 分钟抓取一次计算，每天约 48 次推送，完全够用。
   </details>

   <details>
   <summary><strong>Q2: Topic 名称真的安全吗？</strong></summary>

   如果你选择随机的、足够长的名称（如 `trendradar-zs-8492-news`），暴力破解几乎不可能：
   - ntfy 有严格的速率限制（1 秒 1 次请求）
   - 64 个字符选择（A-Z, a-z, 0-9, _, -）
   - 10 位随机字符串有 64^10 种可能性（需要数年才能破解）
   </details>

   ---

   **推荐选择：**

   | 用户类型 | 推荐方案 | 理由 |
   |---------|---------|------|
   | 普通用户 | 方式一（免费） | 简单快速，够用 |
   | 技术用户 | 方式二（自托管） | 完全控制，无限制 |
   | 高频用户 | 方式三（付费） | 这个自己去官网看吧 |

   **相关链接：**
   - [ntfy 官方文档](https://docs.ntfy.sh/)
   - [自托管教程](https://docs.ntfy.sh/install/)
   - [GitHub 仓库](https://github.com/binwiederhier/ntfy)

   </details>

   <details>
   <summary>👉 点击展开：<strong>Bark 推送</strong>（iOS 专属，简洁高效）</summary>
   <br>

   **GitHub Secret 配置（⚠️ Name 名称必须严格一致）：**
   - **Name（名称）**：`BARK_URL`（请复制粘贴此名称，不要手打）
   - **Secret（值）**：你的 Bark 推送 URL

   <br>

   **Bark 简介：**

   Bark 是一款 iOS 平台的免费开源推送工具，特点是简单、快速、无广告。

   **使用方式：**

   ### 方式一：使用官方服务器（推荐新手） 🆓

   1. **下载 Bark App**：
      - iOS：[App Store](https://apps.apple.com/cn/app/bark-给你的手机发推送/id1403753865)

   2. **获取推送 URL**：
      - 打开 Bark App
      - 复制首页显示的推送 URL（格式如：`https://api.day.app/your_device_key`）
      - 将 URL 配置到 GitHub Secrets 中的 `BARK_URL`

   ### 方式二：自建服务器（完全隐私控制） 🔒

   **适合人群**：有服务器、追求完全隐私、技术能力强

   **Docker 一键部署**：
   ```bash
   docker run -d \
     --name bark-server \
     -p 8080:8080 \
     finab/bark-server
   ```

   **配置 TrendRadar**：
   ```yaml
   BARK_URL: http://your-server-ip:8080/your_device_key
   ```

   ---

   **注意事项：**
   - ✅ Bark 使用 APNs 推送，单条消息最大 4KB
   - ✅ 支持自动分批推送，无需担心消息过长
   - ✅ 推送格式为纯文本（自动去除 Markdown 语法）
   - ⚠️ 仅支持 iOS 平台

   **相关链接：**
   - [Bark 官方网站](https://bark.day.app/)
   - [Bark GitHub 仓库](https://github.com/Finb/Bark)
   - [Bark Server 自建教程](https://github.com/Finb/bark-server)

   </details>

   <details>
   <summary>👉 点击展开：<strong>Slack 推送</strong></summary>
   <br>

   **GitHub Secret 配置（⚠️ Name 名称必须严格一致）：**
   - **Name（名称）**：`SLACK_WEBHOOK_URL`（请复制粘贴此名称，不要手打）
   - **Secret（值）**：你的 Slack Incoming Webhook URL

   <br>

   **Slack 简介：**

   Slack 是团队协作工具，Incoming Webhooks 可以将消息推送到 Slack 频道。

   **设置步骤：**

   ### 步骤 1：创建 Slack App

   1. **访问 Slack API 页面**：
      - 打开 https://api.slack.com/apps?new_app=1
      - 如果未登录，先登录你的 Slack 工作空间

   2. **选择创建方式**：
      - 点击 **"From scratch"**（从头开始创建）

   3. **填写 App 信息**：
      - **App Name**：填写应用名称（如 `TrendRadar` 或 `热点新闻监控`）
      - **Workspace**：从下拉列表选择你的工作空间
      - 点击 **"Create App"** 按钮

   ### 步骤 2：启用 Incoming Webhooks

   1. **导航到 Incoming Webhooks**：
      - 在左侧菜单中找到并点击 **"Incoming Webhooks"**

   2. **启用功能**：
      - 找到 **"Activate Incoming Webhooks"** 开关
      - 将开关从 `OFF` 切换到 `ON`
      - 页面会自动刷新显示新的配置选项

   ### 步骤 3：生成 Webhook URL

   1. **添加新的 Webhook**：
      - 滚动到页面底部
      - 点击 **"Add New Webhook to Workspace"** 按钮

   2. **选择目标频道**：
      - 系统会弹出授权页面
      - 从下拉列表中选择要接收消息的频道（如 `#热点新闻`）
      - ⚠️ 如果要选择私有频道，必须先加入该频道

   3. **授权应用**：
      - 点击 **"Allow"** 按钮完成授权
      - 系统会自动跳转回配置页面

   ### 步骤 4：复制并保存 Webhook URL

   1. **查看生成的 URL**：
      - 在 "Webhook URLs for Your Workspace" 区域
      - 会看到刚刚生成的 Webhook URL
      - 格式如：`https://hooks.slack.com/services/T00000000/B00000000/XXXXXXXXXXXXXXXXXXXXXXXX`

   2. **复制 URL**：
      - 点击 URL 右侧的 **"Copy"** 按钮
      - 或手动选中 URL 并复制

   3. **配置到 TrendRadar**：
      - **GitHub Actions**：将 URL 添加到 GitHub Secrets 中的 `SLACK_WEBHOOK_URL`
      - **本地测试**：将 URL 填入 `config/config.yaml` 的 `slack_webhook_url` 字段
      - **Docker 部署**：将 URL 添加到 `docker/.env` 文件的 `SLACK_WEBHOOK_URL` 变量

   ---

   **注意事项：**
   - ✅ 支持 Markdown 格式（自动转换为 Slack mrkdwn）
   - ✅ 支持自动分批推送（每批 4KB）
   - ✅ 适合团队协作，消息集中管理
   - ⚠️ Webhook URL 包含密钥，切勿公开

   **消息格式预览：**
   ```
   *[第 1/2 批次]*

   📊 *热点词汇统计*

   🔥 *[1/3] AI ChatGPT* : 2 条

     1. [百度热搜] 🆕 ChatGPT-5正式发布 *[1]* - 09时15分 (1次)

     2. [今日头条] AI芯片概念股暴涨 *[3]* - [08时30分 ~ 10时45分] (3次)
   ```

   **相关链接：**
   - [Slack Incoming Webhooks 官方文档](https://api.slack.com/messaging/webhooks)
   - [Slack API 应用管理](https://api.slack.com/apps)

   </details>

   <details>
   <summary>👉 点击展开：<strong>通用 Webhook 推送</strong>（支持 Discord、Matrix、IFTTT 等）</summary>
   <br>

   **GitHub Secret 配置（⚠️ Name 名称必须严格一致）：**
   - **Name（名称）**：`GENERIC_WEBHOOK_URL`（请复制粘贴此名称，不要手打）
   - **Secret（值）**：你的 Webhook URL

   - **Name（名称）**：`GENERIC_WEBHOOK_TEMPLATE`（可选配置，请复制粘贴此名称）
   - **Secret（值）**：JSON 模板字符串，支持 `{title}` 和 `{content}` 占位符

   <br>

   **通用 Webhook 简介：**

   通用 Webhook 支持任意接受 HTTP POST 请求的平台，包括但不限于：
   - **Discord**：通过 Webhook 推送到频道
   - **Matrix**：通过 Webhook 桥接推送
   - **IFTTT**：触发自动化流程
   - **自建服务**：任何支持 Webhook 的自定义服务

   **配置示例：**

   ### Discord 配置

   1. **获取 Webhook URL**：
      - 进入 Discord 服务器设置 → 整合 → Webhooks
      - 创建新 Webhook，复制 URL

   2. **配置模板**：
      ```json
      {"content": "{content}"}
      ```

   3. **GitHub Secret 配置**：
      - `GENERIC_WEBHOOK_URL`：Discord Webhook URL
      - `GENERIC_WEBHOOK_TEMPLATE`：`{"content": "{content}"}`

   ### 自定义模板

   模板支持两个占位符：
   - `{title}` - 消息标题
   - `{content}` - 消息内容

   **模板示例**：
   ```json
   # 默认格式（留空时使用）
   {"title": "{title}", "content": "{content}"}

   # Discord 格式
   {"content": "{content}"}

   # 自定义格式
   {"text": "{content}", "username": "TrendRadar"}
   ```

   ---

   **注意事项：**
   - ✅ 支持 Markdown 格式（与企业微信格式一致）
   - ✅ 支持自动分批推送
   - ✅ 支持多账号配置（用 `;` 分隔）
   - ⚠️ 模板必须是有效的 JSON 格式
   - ⚠️ 不同平台对消息格式要求不同，请参考目标平台文档

   </details>

   <br>

### 3️⃣ 第三步：手动测试新闻推送

   > ⚠️ 提醒：
   > - 完成第 1-2 步后，请立即测试！测试成功后再根据需要调整配置（第 4 步）
   > - 请进入你自己的项目，不是本项目！

   **如何找到你的 Actions 页面**：

   - **方法一**：打开你 fork 的项目主页，点击顶部的 **Actions** 标签
   - **方法二**：直接访问 `https://github.com/你的用户名/TrendRadar/actions`

   **示例对比**：
   - ❌ 作者的项目：`https://github.com/sansan0/TrendRadar/actions`
   - ✅ 你的项目：`https://github.com/你的用户名/TrendRadar/actions`

   **测试步骤**：
   1. 进入你项目的 Actions 页面
   2. 找到 **"Get Hot News"**(必须得是这个字)点进去，点击右侧的 **"Run workflow"** 按钮运行 
      - 如果看不到该字样，参照 [#109](https://github.com/sansan0/TrendRadar/issues/109) 解决
   3. 3 分钟左右，消息会推送到你配置的平台

   <br>

   > ⚠️ 提醒：
   > - 手动测试不要太频繁，避免触发 GitHub Actions 限制
   > - 点击 Run workflow 后需要刷新浏览器页面才能看到新的运行记录

   <br>

### 4️⃣ 第四步：配置说明（可选）

   默认配置已可正常使用，如需个性化调整，了解以下文件即可：

   | 文件 | 作用 |
   |------|------|
   | `config/config.yaml` | 主配置文件：推送模式、时间窗口、平台列表、热点权重等 |
   | `config/frequency_words.txt` | 关键词文件：设置你关心的词汇，筛选推送内容 |
   | `config/ai_analysis_prompt.txt` | AI 提示词模板：自定义 AI 分析师的角色和分析维度 |
   | `.github/workflows/crawler.yml` | 执行频率：控制多久运行一次（⚠️ 谨慎修改） |

   👉 **详细配置教程**：[配置详解](README-detail-configuration.md#配置详解)

   <br>

### 5️⃣ 第五步：远程云存储 & 签到配置

   **v4.0.0 重要变更**：引入「活跃度检测」机制，GitHub Actions 需定期签到以维持运行。

   - **运行周期**：有效期为 **7 天**，倒计时结束后服务将自动挂起。
   - **续期方式**：在 Actions 页面手动触发 "Check In" workflow，即可重置 7 天有效期。
   - **操作路径**：`Actions` → `Check In` → `Run workflow`
   - **设计理念**：
     - 如果 7 天都忘了签到，或许这些资讯对你来说并非刚需。适时的暂停，能帮你从信息流中抽离，给大脑留出喘息的空间。
     - GitHub Actions 是宝贵的公共计算资源。引入签到机制旨在避免算力的无效空转，确保资源能分配给真正活跃且需要的用户。感谢你的理解与支持。

   ---

   **关于远程云存储配置（请根据部署方式选择）：**

   - **GitHub Actions 用户**：
     - **现状**：Actions 每次运行都是全新环境，不保存文件。如果不配置云存储，项目将运行在**轻量模式**（无增量推送、无历史追踪）。
     - **建议**：配置远程云存储以获得完整体验。

   - **Docker / 本地用户**：
     - **现状**：数据默认保存在本地硬盘。
     - **建议**：云存储为可选项，可作为异地备份。

   <details>
   <summary>👉 点击展开：<strong>远程云存储配置教程（以 Cloudflare R2 为例）</strong></summary>
   <br>

   **⚠️ 前置条件（重要）：**

   根据 Cloudflare 平台规则，开通 R2 需绑定支付方式。

   * **目的**：仅作身份验证（Verify Only），**不产生扣费**。
   * **支付**：支持双币信用卡或国区 PayPal。
   * **用量**：R2 的免费额度（10GB存储/月）足以覆盖本项目日常运行，无需担心付费。

   ---

   **GitHub Secret 配置（需添加 4 项）：**

   | Name（名称） | Secret（值）说明 |
   |-------------|-----------------|
   | `S3_BUCKET_NAME` | 存储桶名称（如 `trendradar-data`） |
   | `S3_ACCESS_KEY_ID` | 访问密钥 ID（Access Key ID） |
   | `S3_SECRET_ACCESS_KEY` | 访问密钥（Secret Access Key） |
   | `S3_ENDPOINT_URL` | S3 API 端点（如 R2：`https://<account-id>.r2.cloudflarestorage.com`） |

   **可选配置：**

   | Name（名称） | Secret（值）说明 |
   |-------------|-----------------|
   | `S3_REGION` | 区域（默认 `auto`，部分服务商可能需要指定） |

   > 💡 **更多存储配置选项**：参见 [数据保存在哪里？](README-detail-configuration.md#11-数据保存在哪里)

   <br>

   **详细操作步骤（获取凭据）：**

   1. **进入 R2 概览**：
      - 登录 [Cloudflare Dashboard](https://dash.cloudflare.com/)。
      - 在左侧侧边栏找到并点击 `R2对象存储`。

   2. **创建存储桶**：
      - 点击`概述`
      - 点击右上角的 `创建存储桶` (Create bucket)。
      - 输入名称（例如 `trendradar-data`），点击 `创建存储桶`。

   3. **创建 API 令牌**：
      - 回到 **概述**页面。
      - 点击**右下角** `Account Details `找到并点击 `Manage` (Manage R2 API Tokens)。
      - 同时你会看到 `S3 API`：`https://<account-id>.r2.cloudflarestorage.com`(这就是 S3_ENDPOINT_URL)
      - 点击 `创建 Account APl 令牌` 。
      - **⚠️ 关键设置**：
        - **令牌名称**：随意填写（如 `github-action-write`）。
        - **权限**：选择 `管理员读和写` 。
        - **指定存储桶**：为了安全，建议选择 `仅适用于指定存储桶` 并选中你的桶（如 `trendradar-data`）。
      - 点击 `创建 API 令牌`，**立即复制** 显示的 `Access Key ID` 和 `Secret Access Key`（只显示一次！）。

   </details>

   <br>

### 6️⃣ 第六步：开启 AI 分析推送

   这是 v5.0.0 的核心功能，让 AI 帮你总结和分析新闻，建议尝试。

   在 GitHub Secrets 中设置 `AI_API_KEY`。直连 DeepSeek 时，保留 `config/config.yaml` 中 `ai.model` 的默认值 `deepseek/deepseek-flash` 即可。要覆盖模型，请设置 `AI_MODEL`，格式为 `提供商/模型名`。

   就这样，无需复杂部署，下次推送时你就会看到智能分析报告了。

   <br>

### 7️⃣ 第七步：🎉 部署成功！

   恭喜！现在你可以开始享受 TrendRadar 带来的高效信息流了。

   💬 **加入社区**：欢迎关注公众号「**[硅基茶水间](README-detail-history-community.md#-支持项目)**」，分享你的使用心得和高级玩法。

   <br>

### 8️⃣ 第八步：进阶：选择你的 AI 助手

   TrendRadar 提供了两种 AI 使用方式，满足不同需求：

   | 特性 | ✨ AI 分析推送 | 🧠 AI 智能分析 |
   | :--- | :--- | :--- |
   | **模式** | **被动接收** (每日日报) | **主动对话** (深度调研) |
   | **场景** | "今天有什么大事？" | "分析一下过去一周 AI 行业的变化" |
   | **部署** | 极简 (填 Key 即可) | 进阶 (需本地运行/Docker) |
   | **客户端** | 手机 |  电脑 |
  

   👉 **结论**：先用 **AI 分析推送** 满足日常需求；如果你是数据分析师或需要深度挖掘，再尝试 **[AI 智能分析](README-detail-mcp-related.md#-ai-智能分析)**。

<br>

