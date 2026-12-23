# TrendRadar

TrendRadar 聚合全网热点，按你关心的主题筛选后推送到手机或邮箱，不用逐个平台刷屏。项目以轻量、易部署为目标，可自部署。

- 仓库：https://github.com/sansan0/TrendRadar
- 官网：https://trendradar.sandev.cc/zh/ · 文档：https://trendradar.sandev.cc/zh/docs/quick-start/ · [AI 自建热榜数据源](https://trendradar.sandev.cc/zh/docs/self-hosted-sources/)
- 英文版：[README-EN.md](README-EN.md)
- 本副本版本：**v6.13.0**、MCP **v5.0.0**（均为 2026-12-18）。许可证：**GPL-3.0**。
- Docker 镜像：`wantcat/trendradar`（抓取加推送）、`wantcat/trendradar-mcp`（MCP AI 分析，可选）。
- 新部署前先看[原仓库最新 README](https://github.com/sansan0/TrendRadar?tab=readme-ov-file)，配置步骤会变。

**本机副本**（2026-12-22，commit `93c400e`）：隔离 venv 只装抓取必需包（未装 fastmcp/litellm/boto3），通知、AI 分析、翻译全关，本地存储，未填任何 webhook、AI Key 或 S3 密钥，未暴露端口。本地跑一次抓取：`.venv/bin/python -m trendradar`。完整状态见[来源说明.md](来源说明.md)，在本机启用任何付费或外发功能前先读它。

v6.13.0 要点：可视化配置编辑器支持 8 种界面语言；DeepSeek 默认模型名统一为 `deepseek/deepseek-flash`（旧名 `deepseek-v4-flash` 仍可用）；AI 分析升级 LiteLLM 1.114.1；本地启动与 `--doctor` 先读项目根目录 `.env`，已有环境变量优先。mcp-v5.0.0 要点：HTTP 默认只监听本机（见下文 MCP），可用 `MCP_HTTP_TOKEN` 启用远程认证，Compose 只用 `MCP_PORT` 设置宿主机端口。

## 它做什么

三类数据源汇成一份报告：

1. **热榜。** 默认 11 个平台：知乎、抖音、bilibili 热搜、华尔街见闻、贴吧、百度热搜、财联社热门、澎湃新闻、凤凰网、今日头条、微博。数据来自 [newsnow](https://github.com/ourongxing/newsnow) API，可在 `config/config.yaml` 自行增减平台（建议 10–15 个核心平台，过多会信息过载）。平台可设 `expected_domain` 校验链接域名、不匹配自动丢弃，也可设 `api_url` 用自部署的 newsnow。数据源靠作者善意维护，Docker 部署请合理控制推送频率。
2. **RSS/Atom 订阅**，在 `config.yaml` 添加，与热榜同格式按关键词分组、合并推送；有新鲜度过滤（全局默认天数加单源独立设置）。
3. **联网搜索定时追踪**特定主题（行业政策、公司动态、项目发布等）。结果独立成区，**不受关键词和 AI 筛选过滤**。主题写在 `config/search_queries.txt`，见下文联网搜索；也可单独只开它运行。

筛选二选一：关键词规则（`config/frequency_words.txt`），或 **AI 智能筛选**——在 `config/ai_interests.txt` 用日常语言写关注方向，AI 提取标签、给新闻打分，只推达到 `ai_filter.min_score` 的（示例值 6，量程 1–10）；AI 筛选失败自动回退关键词匹配，推送不中断。`filter.method` 取 `keyword`（默认）或 `ai`，每个调度时段可独立覆盖筛选方式和词库/兴趣文件。自定义文件放 `config/custom/keyword/` 与 `config/custom/ai/`，标签互不干扰。`frequency_words.txt` 留空则推送所有新闻。

报告记录每条新闻的首次/最后出现、排名变化、出现次数、新增标记（🆕）、持续性与跨平台表现。个性化权重 `advanced.weight`（默认排名 0.6、频次 0.3、热度 0.1，三者之和须为 1.0）重新排序：追实时热点调大 `rank`，追深度话题调大 `frequency`，每次只调 0.1–0.2 观察效果。

**推送渠道：** 企业微信（另有纯文本方案推送到个人微信）、飞书、钉钉、Telegram、邮件、ntfy、Bark（iOS，Markdown 渲染，按 4KB 上限自动分批）、Slack、通用 Webhook（可对接 Discord、Matrix、IFTTT 等）。多数渠道支持多账号，用分号 `;` 分隔（默认每渠道最多 3 个，`MAX_ACCOUNTS_PER_CHANNEL` 可改）；Telegram 的 token 与 chat_id、ntfy 的 topic 与 token 须一一对应，ntfy 无 token 的 topic 留空占位。

**AI 功能共用一份模型配置**（`ai.api_key` 填一次）：分析推送（趋势、舆论风向、跨平台关联、潜在影响；提示词在 `config/ai_analysis_prompt.txt`）、智能筛选、多语言翻译（`ai_translation.enabled` 加 `language`，提示词在 `config/ai_translation_prompt.txt`，自动分批）。AI 分析范围可与推送不同，独立展示区也可只分析不展示。部分海外 RSS 内容可能被模型拒绝翻译，按需筛选订阅源；RSS 合集可参考 [awesome-tech-rss](https://github.com/tuan3w/awesome-tech-rss) 与 [awesome-rss-feeds](https://github.com/plenaryapp/awesome-rss-feeds)。

**HTML 报告**（仓库根目录 `index.html` 供 GitHub/Cloudflare Pages，`output/index.html` 供 Docker/本地直接打开，历史归档在 `output/html/` 按日期存）：极简卡片、排名变化轨迹浮层、分区 Tab、标题搜索（`/`）、一键复制、暗色模式（`D`）、宽屏（`W`）、快捷键面板（`?`），还可导出 Markdown。发邮件前自动净化脚本与交互浮层，体积缩小约 70%，避开 Gmail 102KB 截断，全部主题分区纵向展开。

**可视化配置编辑器**（在线体验 https://sansan0.github.io/TrendRadar/）：引导模式逐步配置新闻来源与筛选规则，导出前可预览、查差异、恢复；专业模式对照源码与表单编辑七个文件（主配置、时间线、关键词、搜索主题、三份 AI 文本）。界面支持简体中文、繁体中文、英语、德语、日语、韩语、俄语、土耳其语；配置模板有中英文两版。

## 推送模式与调度

`config/config.yaml` 的 `report.mode`：

| 模式 | 推送内容 | 适用 |
|---|---|---|
| `daily` 当日汇总 | 当日所有匹配新闻，含已推送过的 | 每日汇总报告 |
| `current` 当前榜单 | 当前榜单上的匹配新闻，持续在榜每次都出现 | 追踪现在什么最火 |
| `incremental` 增量监控 | 只推新出现的匹配新闻，零重复 | 监控不被打扰 |

增量模式长时间没推送，通常是时段内没有符合关键词的新热点、关键词过严或过宽、或监控平台太少；可优化关键词、改用 `current`/`daily`，或增加平台。GitHub Actions 不配远程存储时是轻量模式：无增量、无历史追踪。

调度由 `config.yaml` 的 `schedule` 加 `config/timeline.yaml` 控制（旧 `push_window`/`analysis_window` 已在 v6.0.0 移除）。预设：`morning_evening`（全天增量加 19:00–21:00 晚间汇总）、`always_on`（全天候）、`office_hours`（工作日三段、周末增量）、`night_owl`（午后速览加 22:00–01:00 跨午夜汇总）、`custom`（编辑 `timeline.yaml` 底部自定义段）。时段可按工作日/周末区分、跨午夜、per-period 去重，并独立设置筛选方式、关注方向、联网搜索与 AI 分析；时段重叠会报错。GitHub Actions 执行有 ±15 分钟偏差，时段至少留 2 小时；要精准定时用 Docker。Actions 的 cron 在 `.github/workflows/crawler.yml`，用 UTC（北京时间减 8 小时），默认每小时一次，间隔不要少于 30 分钟。

显示由 `report.display_mode`（`keyword` 按关键词分组，`platform` 按平台分组）、`report.rank_threshold`（默认 5，排名在阈值内加粗）、`report.sort_by_position_first`（false 先比热点条数，true 先比配置顺序）、`report.max_news_per_keyword`（0 不限制，词组 `@N` 覆盖它）与 `display.region_order` 加 `display.regions` 开关控制。区域有新增热点、热榜、RSS、联网搜索、独立展示区、AI 分析；配置示例中热榜、RSS、AI 分析默认开，新增热点与独立展示区默认关。区域须同时在顺序列表里且开关为 true 才显示。**独立展示区**完整展示指定平台热榜或 RSS、不受关键词过滤（`display.standalone.platforms`、`rss_feeds`、`max_items`），与 AI 是否分析它（`ai_analysis.include_standalone`）互不影响。

## 关键词语法

`config/frequency_words.txt` 中词组用空行分隔、独立统计。

| 语法 | 含义 |
|---|---|
| `词` | 普通词，组内任意一个命中即可 |
| `+词` | 必须词，须与普通词同时出现 |
| `!词` | 过滤词，出现即排除 |
| `@N` | 该组最多显示 N 条 |
| `[GLOBAL_FILTER]` … `[WORD_GROUPS]` | 前者之下的词在任何情况下过滤，优先级最高（建议 5–15 个） |
| `/pattern/` | Python 正则，忽略大小写；`/pattern/i` 可写、flags 被忽略；无效正则按普通词处理；可与 `+`、`!` 组合 |
| `pattern => 备注` | 推送与 HTML 显示备注名，写在词组第一个词上 |

优先级：全局过滤 > 词组内过滤 > 词组匹配。配置从宽到严：先宽泛词测试，误匹配加 `+` 限定，干扰加 `!` 排除。正则解决英文子串误匹配，如 `/\bai\b/ => AI相关` 只匹配独立的 AI，不匹配 training。

## 部署

**Docker（有服务器、NAS 或长期运行的电脑时推荐）：** 克隆仓库，改 `config/`，密钥写 `docker/.env`，在 `docker/` 下 `docker compose up -d`（两个服务）、`docker compose up -d trendradar`（只推送）或 `docker compose up -d trendradar-mcp`（只 MCP）。日志 `docker logs -f trendradar`。容器内 `python manage.py` 提供 `status`、`run`、`logs`、`config`、`files`、`start_webserver`/`stop_webserver`/`webserver_status`（报告在 `http://localhost:8080`，端口由 `WEBSERVER_PORT` 定）和 `help`。数据持久化在 `./output`。本地构建用 `docker/docker-compose-build.yml`，Apple Silicon/树莓派设 `DOCKER_ARCH=arm64`。环境变量覆盖 `config.yaml`，改后重启容器生效；更新用 `docker compose pull` 后 `docker compose up -d`。

**GitHub Actions：** 点 **Use this template** 建仓库（不要 Fork，Fork 可能运行异常，见 issue #606），在 Settings → Secrets and variables → Actions 按下文准确名称添加渠道密钥，然后在自己仓库 Actions → "Get Hot News" → Run workflow 手动测试一次（刷新才看得到运行记录，不要频繁测试）。先配一个渠道确认推送通，再改关键词。Actions 需每 7 天签到续期（Actions → Check In → Run workflow），否则自动挂起。完整功能需远程 S3 兼容存储（Cloudflare R2、OSS、COS 等）：`STORAGE_BACKEND=remote`、`S3_BUCKET_NAME`、`S3_ACCESS_KEY_ID`、`S3_SECRET_ACCESS_KEY`、`S3_ENDPOINT_URL`，可选 `S3_REGION`（默认 `auto`）。开通 R2 需绑支付方式做身份验证，免费额度 10GB 足够本项目。可选再加三个 Secret（`CLOUDFLARE_API_TOKEN`、`CLOUDFLARE_ACCOUNT_ID`、`CLOUDFLARE_PROJECT_NAME`）自动部署报告到 Cloudflare Pages，缺任一自动跳过该步。原 Actions 把数据存回仓库的自动存储已下线。

**本地部署（uv，无需预装 Python）：** 装 uv（macOS/Linux：`curl -LsSf https://astral.sh/uv/install.sh | sh`；Windows PowerShell：`powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"`），克隆仓库后 `uv sync`、`uv run python -m trendradar`。Windows 可双击 `setup-windows.bat`，Mac 可用 `bash setup-mac.sh`。运行前先编辑 `config/config.yaml`。项目根目录 `.env` 在启动时加载，已有环境变量优先。

**密钥名称**（GitHub Secrets 或 `docker/.env`，绝不写进 `config.yaml`）：`WEWORK_WEBHOOK_URL`（个人微信再加 `WEWORK_MSG_TYPE=text`）、`FEISHU_WEBHOOK_URL`、`DINGTALK_WEBHOOK_URL`、`TELEGRAM_BOT_TOKEN` 加 `TELEGRAM_CHAT_ID`、`EMAIL_FROM` 加 `EMAIL_PASSWORD` 加 `EMAIL_TO`（可选 `EMAIL_SMTP_SERVER`/`EMAIL_SMTP_PORT`；Gmail、QQ、Outlook、163/126、新浪、搜狐、天翼、阿里云、Yandex、iCloud 自动识别 SMTP；填授权码或应用专用密码而非账号密码；群发时收件人互相可见；邮件推送要求 `storage.formats.html: true`）、`NTFY_TOPIC`（可选 `NTFY_SERVER_URL`、`NTFY_TOKEN`；免费版每天 250 条，topic 名即密码，取长而随机的非中文名）、`BARK_URL`、`SLACK_WEBHOOK_URL`、`GENERIC_WEBHOOK_URL`（可选 `GENERIC_WEBHOOK_TEMPLATE`，JSON 模板支持 `{title}` 与 `{content}`，如 Discord 用 `{"content": "{content}"}`）。飞书须用群组自定义机器人，原 BotBuilder 于 2026-06-30 下线、旧 webhook 失效；开启 AI 分析时飞书推送约 5% 概率延迟数分钟。钉钉机器人只能在 PC 端创建，安全设置用自定义关键词（如「热点」）。每个渠道的分步配置在详情文件里。

**存储与时区：** Docker/本地用 SQLite 存在 `output/`（`news/`、`rss/`、`search/` 三类库）；Actions 用远程存储。默认不自动删数据，`storage.local.retention_days` / `storage.remote.retention_days` 可设保留天数（0 永久）。`app.timezone` 默认 `Asia/Shanghai`。

## AI 配置

开启分析推送只需 `AI_ANALYSIS_ENABLED=true` 加 `AI_API_KEY`，默认模型不用改。模型经 LiteLLM 1.114.1 接入（`提供商/模型名`，100+ 提供商），支持自动重试与备用模型顺序切换：

| 提供商 | `AI_MODEL` / `ai.model` | 说明 |
|---|---|---|
| DeepSeek（默认） | `deepseek/deepseek-flash` | 直连时 `AI_API_BASE` 留空；旧名 `deepseek-v4-flash` 仍可用 |
| OpenAI | `openai/gpt-4o`、`openai/gpt-4o-mini` | |
| Google Gemini | `gemini/gemini-3.5-flash-lite` | 不支持温度参数的模型自动跳过该参数 |
| OpenAI 兼容网关 | `openai/网关给出的模型名` | `AI_API_BASE` 设为网关地址 |

`config.yaml` 的 `ai` 段可选参数：`temperature`（1.0）、`max_tokens`（5000，设 0 不指定上限）、`timeout`（120 秒，环境变量 `AI_TIMEOUT` 可覆盖，但随附 Compose/Actions 未转发它，这两种部署直接改 `ai.timeout`）、`num_retries`（1）、`fallback_models`（[]）。备用模型换提供商时不沿用主模型的密钥、地址与请求头，须给运行进程单独设该提供商凭据。推送可只发原始内容、只发 AI 分析（`only_analysis`）或两者都发。AI 分析模式可独立选 `follow_report`、`daily`、`current`、`incremental`，并设自己的时间窗口与每日频次上限。

## 联网搜索

默认用 DeepSeek 原生网页搜索接口，自动复用 DeepSeek 的 `AI_API_KEY`；也可单独设 `WEB_SEARCH_API_KEY` / `DEEPSEEK_API_KEY`，或在 `config.yaml` 填 `web_search.providers.deepseek.api_key`。`config/search_queries.txt` 中主题用空行分隔，可用 `[GLOBAL_FILTER]` 全局屏蔽块、`[SEARCH_TOPICS]` 标记和 `[主题名]` 标题。修饰符：`site:域名` 只看某站、`-site:域名` 屏蔽某站、`!排除词`、`@N` 限条数、`~Nd` 只看近 N 天（`~0d` 不限）。

```yaml
web_search:
  enabled: true            # 或环境变量 WEB_SEARCH_ENABLED=true
  provider: "deepseek"
  query_mode: "direct"     # smart 把口语长句提炼成搜索词，当天复用
  fetch_count: 20          # 每次广召回条数
  max_items_per_topic: 8   # 精选后每主题最多展示
  min_score: 0.45          # 相关性门槛 0-1
  min_authority: 0         # -1 不限，0 常规，3 权威，4 官方
  freshness_days: 7
  dedup_days: 7            # 近 N 天推过的同一网页不重复
```

在 `timeline.yaml` 里可按时段开关 `search: true/false` 省额度；`ai_analysis.include_web_search` 保持 true 时推送末尾有「联网搜索专题研判」。关掉 `platforms.enabled` 与 `rss.enabled` 可只当定时全网搜索工具用。

## MCP 分析

MCP 服务共 31 个工具与 5 个配置资源，让支持 MCP 的 AI 客户端用自然语言查询分析已积累数据：最新/按日期新闻、热点话题、热榜与 RSS 与联网搜索历史检索、话题趋势、数据洞察、情感分析、相关新闻、摘要报告、文章正文读取（`read_article`，批量最多 5 篇，经 Jina 或 DeepSeek Fetch）、实时全网搜索（`live_web_search`）、渠道格式指南与 AI 内容直推各渠道、存储同步与状态、版本检查、触发抓取。工具返回值统一为 `{success, summary, data, error}`。热榜与 RSS 查询只读本地 `output/` 数据；自带测试数据为 2025-12-21 至 2025-12-27 一周，自行部署积累至少 1 天才有最新数据。实时搜索与正文抓取需 DeepSeek Key。

**STDIO（推荐）：** 客户端指向 `uv --directory /path/to/TrendRadar run python -m mcp_server.server`（Windows 路径用双反斜杠，保存后重启客户端）。Cherry Studio 图文部署见 [README-Cherry-Studio.md](README-Cherry-Studio.md)，对话示例见 [README-MCP-FAQ.md](README-MCP-FAQ.md)。

**HTTP：** `start-http.bat` / `./start-http.sh` 或 `uv run trendradar-mcp --transport http` 监听 `http://127.0.0.1:3333/mcp`。mcp-v5.0.0 起默认只监听本机而非 `0.0.0.0`，显式加 `--host 0.0.0.0` 才监听所有 IPv4 接口。Compose 中 `MCP_PORT` 只改宿主机端口，容器内仍监听 3333，默认发布到宿主机 `127.0.0.1`。服务基于 FastMCP 4.2.10，`trendradar-mcp` 按启动参数运行。

**远程访问**走 HTTPS 反向代理或 SSH 隧道，不要把 3333 端口直接暴露公网。代理方案：把 `MCP_HTTP_TOKEN` 设为随机令牌（留空关闭认证；令牌不放 URL、不提交仓库），重启服务后先在服务器上验证不带令牌的请求返回 `401` 且含 `WWW-Authenticate: Bearer`，再对外提供服务；Nginx 须转发 `Authorization`、关闭缓冲、放宽读取超时（`proxy_read_timeout 3600s`）；客户端每次请求带 `Authorization: Bearer <令牌>`。隧道方案：MCP 只对本机开放、不对外代理，在客户端电脑执行 `ssh -N -L 127.0.0.1:13333:127.0.0.1:3333 user@your-vps` 并保持连接，客户端填 `http://127.0.0.1:13333/mcp`。

HTTP 起不来先查 3333 端口占用、重跑安装脚本装依赖、看启动日志，或换端口。客户端连不上查 uv 路径、项目路径（避免中文）、防火墙，或用 127.0.0.1 代替 localhost。工具调用失败多为该日期无数据、平台 ID 写错，或 `config/config.yaml`、`config/frequency_words.txt` 缺失或格式错误。

## 安全与社区

webhook、token、API Key 只放 GitHub Secrets 或 `.env`，绝不写进 `config.yaml` 或公开仓库；一旦泄露立即删除重新生成，`MCP_HTTP_TOKEN` 同理。ntfy 的 topic 名当密码对待。本项目是开源分享、非商业产品，技术问题走 GitHub Issues 并附截图与错误日志。二次开发借鉴核心代码或思路时，请在 README 注明来源并附仓库链接。

## Detail Files

- `~/workspace/custom-skills/trendradar/README-detail-features-deployment-channels.md` — 核心功能全文、Cloudflare Pages 步骤、快速开始与每个推送渠道的分步配置。配置渠道或核对功能确切行为时用 `muse.read` 打开。
- `~/workspace/custom-skills/trendradar/README-detail-configuration.md` — 配置详解全文：平台、关键词示例、推送模式、权重、消息格式、Docker 命令、显示区域、调度、cron、多账号、存储、AI 与联网搜索。改 `config/` 超出上文摘要前用 `muse.read` 打开。
- `~/workspace/custom-skills/trendradar/README-detail-mcp-related.md` — MCP 客户端配置（Cursor、VSCode/Cline/Continue、Inspector 等）、远程访问示例、MCP 常见问题、项目相关与许可证。接 MCP 客户端时用 `muse.read` 打开；其中 Inspector 工具清单已过期，数量以上文为准。
- `~/workspace/custom-skills/trendradar/README-detail-history-community.md` — 致谢与捐赠名单、赞助商、社区联系方式、SanFrame 与完整更新日志。查版本历史或升级说明时用 `muse.read` 打开；其中历史默认值已被本文件取代。
- `~/workspace/custom-skills/trendradar/来源说明.md` — 本机副本的来源 commit、隔离措施、已关闭功能与运行命令。运行或启用本机任何功能前用 `muse.read` 打开。
- `~/workspace/custom-skills/trendradar/README-Cherry-Studio.md` 与 `~/workspace/custom-skills/trendradar/README-MCP-FAQ.md` — Cherry Studio 的 MCP 部署图文教程与 MCP 对话问答。配该客户端或拟 MCP 提问时用 `muse.read` 打开。
