# TrendRadar README（中文）— 详情

配置详解全文：平台、关键词语法与示例、推送模式、热点权重、消息格式、Docker 部署、显示区域、调度、运行频率、多账号、存储、AI 分析与翻译、联网搜索。改 config/ 文件超出主文件摘要范围前打开。

与同目录 `README.md` 配套；先看主文件了解当前默认值与破坏性变更。本文件「推送内容怎么显示」的区域示例未列联网搜索区，该区见主文件与本文件第 13 节。

---

<a name="配置详解"></a>

## ⚙️ 配置详解

> **📖 提醒**：本章节提供详细的配置说明，建议先完成 [快速开始](README-detail-features-deployment-channels.md#-快速开始) 的基础配置，再根据需要回来查看详细选项。

### 1. 我要看哪些平台？

<details id="自定义监控平台">
<summary>👉 点击展开：<strong>选择资讯来源</strong></summary>
<br>

**配置位置：** `config/config.yaml` 的 `platforms` 部分

本项目的资讯数据来源于 [newsnow](https://github.com/ourongxing/newsnow) ，你可以点击[网站](https://newsnow.busiyi.world/)，点击[更多]，查看是否有你想要的平台。

具体添加可访问 [项目源代码](https://github.com/ourongxing/newsnow/tree/main/server/sources)，根据里面的文件名，在 `config/config.yaml` 文件中修改 `platforms` 配置：

```yaml
platforms:
  enabled: true                       # 是否启用热榜平台抓取
  sources:
    - id: "toutiao"
      name: "今日头条"
    - id: "baidu"
      name: "百度热搜"
    - id: "wallstreetcn-hot"
      name: "华尔街见闻"
    # 添加更多平台...
```

> 💡 **快捷方式**：如果不会看源代码，可以复制他人整理好的 [平台配置汇总](https://github.com/sansan0/TrendRadar/issues/95)

> ⚠️ **注意**：平台不是越多越好，建议选择 10-15 个核心平台。过多平台会导致信息过载，反而降低使用体验。

</details>

### 2. 我关心什么内容？

在 `frequency_words.txt` 文件中告诉机器人你想看什么，它就会帮你盯着。支持普通词、必须词、过滤词等多种玩法。

| 语法类型 | 符号 | 作用 | 示例 | 匹配逻辑 |
|---------|------|------|------|---------|
| **普通词** | 无 | 基础匹配 | `华为` | 包含任意一个即可 |
| **必须词** | `+` | 限定范围 | `+手机` | 必须同时包含 |
| **过滤词** | `!` | 排除干扰 | `!广告` | 包含则直接排除 |
| **数量限制** | `@` | 控制显示数量 | `@10` | 最多显示10条新闻（v3.2.0新增） |
| **全局过滤** | `[GLOBAL_FILTER]` | 全局排除指定内容 | 见下方示例 | 任何情况下都过滤（v3.5.0新增） |
| **正则表达式** | `/pattern/` | 精确匹配模式 | `/\bai\b/` | 使用正则表达式匹配（v4.7.0新增） |
| **显示名称** | `=> 备注` | 自定义显示文本 | `/\bai\b/ => AI相关` | 推送和HTML显示备注名称（v4.7.0新增） |

#### 2.1 基础语法

<a name="关键词基础语法"></a>

<details>
<summary>👉 点击展开：<strong>基础语法教程</strong></summary>
<br>

**配置位置：** `config/frequency_words.txt`

##### 1. **普通关键词** - 基础匹配
```txt
华为
OPPO
苹果
```
**作用：** 新闻标题包含其中**任意一个词**就会被捕获

##### 2. **必须词** `+词汇` - 限定范围
```txt
华为
OPPO
+手机
```
**作用：** 必须同时包含普通词**和**必须词才会被捕获

##### 3. **过滤词** `!词汇` - 排除干扰
```txt
苹果
华为
!水果
!价格
```
**作用：** 包含过滤词的新闻会被**直接排除**，即使包含关键词

##### 4. **数量限制** `@数字` - 控制显示数量（v3.2.0 新增）
```txt
特斯拉
马斯克
@5
```
**作用：** 限制该关键词组最多显示的新闻条数

**配置优先级：** `@数字` > 全局配置 > 不限制

##### 5. **全局过滤** `[GLOBAL_FILTER]` - 全局排除指定内容（v3.5.0 新增）
```txt
[GLOBAL_FILTER]
广告
推广
营销
震惊
标题党

[WORD_GROUPS]
科技
AI

华为
鸿蒙
!车
```
**作用：** 在任何情况下过滤包含指定词的新闻，**优先级最高**

**使用场景：**
- 过滤低质内容：震惊、标题党、爆料等
- 过滤营销内容：广告、推广、赞助等
- 过滤特定主题：娱乐、八卦（根据需求）

**过滤优先级：** 全局过滤 > 词组内过滤(`!`) > 词组匹配

**区域说明：**
- `[GLOBAL_FILTER]`：全局过滤区，包含的词在任何情况下都会被过滤
- `[WORD_GROUPS]`：词组区，保持现有语法（`!`、`+`、`@`）
- 如果不使用区域标记，默认全部作为词组处理（向后兼容）

**匹配示例：**
```txt
[GLOBAL_FILTER]
广告

[WORD_GROUPS]
科技
AI
```
- ❌ "广告：最新科技产品发布" ← 包含全局过滤词"广告"，直接拒绝
- ✅ "科技公司发布AI新产品" ← 不包含全局过滤词，匹配"科技"词组
- ✅ "AI技术突破引发关注" ← 不包含全局过滤词，匹配"科技"词组中的"AI"

**注意事项：**
- 全局过滤词应谨慎使用，避免过度过滤导致遗漏有价值内容
- 建议全局过滤词控制在 5-15 个以内
- 对于特定词组的过滤，优先使用词组内过滤词（`!` 前缀）

##### 6. **正则表达式** `/pattern/` - 精确匹配模式（v4.7.0 新增）

普通关键词使用子字符串匹配，这在中文环境下很方便，但在英文环境可能会产生误匹配。例如 `ai` 会匹配到 `training` 中的 `ai`。

使用正则表达式语法 `/pattern/` 可以实现精确匹配：

```txt
/(?<![a-z])ai(?![a-z])/
人工智能
```

**作用：** 使用正则表达式进行匹配，支持所有 Python 正则语法

**常用正则模式：**

| 需求 | 正则写法 | 说明 |
|------|---------|------|
| 英文单词边界 | `/\bword\b/` | 匹配独立单词，如 `/\bai\b/` 匹配 "AI" 但不匹配 "training" |
| 前后非字母 | `/(?<![a-z])ai(?![a-z])/` | 更宽松的边界，适合中英混合场景 |
| 开头匹配 | `/^breaking/` | 只匹配以 "breaking" 开头的标题 |
| 结尾匹配 | `/发布$/` | 只匹配以 "发布" 结尾的标题 |
| 多选一 | `/苹果\|华为\|小米/` | 匹配其中任意一个（注意转义 `\|`） |

**匹配示例：**
```txt
# 配置
/(?<![a-z])ai(?![a-z])/
人工智能
```

- ✅ "AI is the future" ← 匹配独立的 "AI"
- ✅ "你好ai这里" ← 前后是中文，匹配 "ai"
- ✅ "人工智能发展迅速" ← 匹配 "人工智能"
- ❌ "Resistance training is important" ← "training" 中的 "ai" 不匹配
- ❌ "The maid cleaned the room" ← "maid" 中的 "ai" 不匹配

**组合使用：**
```txt
# 正则 + 普通词 + 过滤词
/\bai\b/
人工智能
机器学习
!广告
```

**注意事项：**
- 正则表达式自动启用大小写不敏感匹配（`re.IGNORECASE`）
- 支持 `/pattern/i` 等 JavaScript 风格写法（flags 会被忽略，因为默认已启用忽略大小写）
- 无效的正则语法会被当作普通词处理
- 正则可用于普通词、必须词(`+`)、过滤词(`!`)

**💡 不会写正则？让 AI 帮你生成！**

如果你不熟悉正则表达式，可以直接让 ChatGPT / Gemini / DeepSeek 帮你生成。只需告诉 AI：

> 我需要一个 Python 正则表达式，用于匹配英文单词 "ai"，但不匹配 "training" 中的 "ai"。
> 请直接给出正则表达式，格式为 `/pattern/`，不需要额外解释。

AI 会给你类似这样的结果：`/(?<![a-zA-Z])ai(?![a-zA-Z])/`

##### 7. **显示名称** `=> 备注` - 自定义显示文本（v4.7.0 新增）

正则表达式在推送消息和 HTML 页面显示时可能不太友好。使用 `=> 备注` 语法可以设置显示名称：

```txt
/(?<![a-zA-Z])ai(?![a-zA-Z])/ => AI 相关
人工智能
```

**作用：** 推送消息和 HTML 页面显示 "AI 相关" 而不是复杂的正则表达式

**语法格式：**
```txt
# 正则 + 显示名称
/pattern/ => 显示名称
/pattern/i => 显示名称    # 支持 flags 写法（flags 被忽略）
/pattern/=>显示名称       # => 两边空格可选

# 普通词 + 显示名称
deepseek => DeepSeek 动态
```

**匹配示例：**
```txt
# 配置
/(?<![a-zA-Z])ai(?![a-zA-Z])/ => AI 相关
人工智能
```

| 原始配置 | 推送/HTML 显示 |
|---------|---------------|
| `/(?<![a-z])ai(?![a-z])/` + `人工智能` | `(?<![a-z])ai(?![a-z]) 人工智能` |
| `/(?<![a-z])ai(?![a-z])/ => AI 相关` + `人工智能` | **`AI 相关`** |

**注意事项：**
- 显示名称只需写在词组的第一个词上
- 如果词组中多个词都有显示名称，使用第一个
- 不设置显示名称时，自动使用词组内所有词拼接

---

#### 🔗 词组功能 - 空行分隔的重要作用

**核心规则：** 用**空行**分隔不同的词组，每个词组独立统计

##### 示例配置：
```txt
iPhone
华为
OPPO
+发布

A股
上证
深证
+涨跌
!预测

世界杯
欧洲杯
亚洲杯
+比赛
```

##### 词组解释及匹配效果：

**第1组 - 手机新品类：**
- 关键词：iPhone、华为、OPPO
- 必须词：发布
- 效果：必须包含手机品牌名，同时包含"发布"

**匹配示例：**
- ✅ "iPhone 15正式发布售价公布" ← 有"iPhone"+"发布"
- ✅ "华为Mate60系列发布会直播" ← 有"华为"+"发布"
- ✅ "OPPO Find X7发布时间确定" ← 有"OPPO"+"发布"
- ❌ "iPhone销量创新高" ← 有"iPhone"但缺少"发布"

**第2组 - 股市行情类：**
- 关键词：A股、上证、深证
- 必须词：涨跌
- 过滤词：预测
- 效果：关注股市涨跌实况，排除预测类内容

**匹配示例：**
- ✅ "A股今日大幅涨跌分析" ← 有"A股"+"涨跌"
- ✅ "上证指数涨跌幅创新高" ← 有"上证"+"涨跌"
- ❌ "专家预测A股涨跌趋势" ← 有"A股"+"涨跌"但包含"预测"

**第3组 - 足球赛事类：**
- 关键词：世界杯、欧洲杯、亚洲杯
- 必须词：比赛
- 效果：只关注比赛相关新闻

---

#### 📝 配置技巧

##### 1. **从宽到严**
```txt
# 第一步：先用宽泛关键词测试
人工智能
AI
ChatGPT

# 第二步：发现误匹配后，加入必须词限定
人工智能
AI
ChatGPT
+技术

# 第三步：发现干扰内容后，加入过滤词
人工智能
AI
ChatGPT
+技术
!广告
!培训
```

##### 2. **避免过度复杂**

❌ **不推荐：** 一个词组包含太多词汇
```txt
华为
OPPO
苹果
三星
vivo
一加
魅族
+手机
+发布
+销量
!假货
!维修
!二手
```

✅ **推荐：** 拆分成多个精确的词组
```txt
华为
OPPO
+新品

苹果
三星
+发布

手机
销量
+市场
```

</details>

#### 2.2 高级配置（v3.2.0 新增）

<a name="关键词高级配置"></a>

<details>
<summary>👉 点击展开：<strong>高级配置教程</strong></summary>
<br>

##### 关键词排序优先级

**配置位置：** `config/config.yaml`

```yaml
report:
  sort_by_position_first: false  # 排序优先级配置
```

| 配置值 | 排序规则 | 适用场景 |
|--------|---------|---------|
| `false`（默认） | 热点条数 ↓ → 配置位置 ↑ | 关注热度趋势 |
| `true` | 配置位置 ↑ → 热点条数 ↓ | 关注个人优先级 |

**示例：** 配置顺序 A、B、C，热点数 A(3条)、B(10条)、C(5条)
- `false`：B(10条) → C(5条) → A(3条)
- `true`：A(3条) → B(10条) → C(5条)

##### 全局显示数量限制

```yaml
report:
  max_news_per_keyword: 10  # 每个关键词最多显示10条（0=不限制）
```

**Docker 环境变量：**
```bash
SORT_BY_POSITION_FIRST=true
MAX_NEWS_PER_KEYWORD=10
```

**综合示例：**
```yaml
# config.yaml
report:
  sort_by_position_first: true   # 按配置顺序优先
  max_news_per_keyword: 10       # 全局默认每个关键词最多10条
```

```txt
# frequency_words.txt
特斯拉
马斯克
@20              # 重点关注，显示20条（覆盖全局配置）

华为            # 使用全局配置，显示10条

比亚迪
@5               # 限制5条
```

**最终效果：** 按配置顺序显示 特斯拉(20条) → 华为(10条) → 比亚迪(5条)

</details>

### 3. 推送模式选哪个？

<details>
<summary>👉 点击展开：<strong>三种推送模式详细对比</strong></summary>
<br>

**配置位置：** `config/config.yaml` 的 `report.mode`

```yaml
report:
  mode: "daily"  # 可选: "daily" | "incremental" | "current"
```

#### 详细对比表格

| 模式 | 适用人群 | 推送时机 | 显示内容 | 典型使用场景 |
|------|----------|----------|----------|------------|
| **当日汇总**<br/>`daily` | 📋 企业管理者/普通用户 | 按时推送(默认每小时推送一次) | 当日所有匹配新闻<br/>+ 新增新闻区域 | **案例**：每天下午6点查看今天所有重要新闻<br/>**特点**：看全天完整趋势，不漏掉任何热点<br/>**提醒**：会包含之前推送过的新闻 |
| **当前榜单**<br/>`current` | 📰 自媒体人/内容创作者 | 按时推送(默认每小时推送一次) | 当前榜单匹配新闻<br/>+ 新增新闻区域 | **案例**：每小时追踪"哪些话题现在最火"<br/>**特点**：实时了解当前热度排名变化<br/>**提醒**：持续在榜的新闻每次都会出现 |
| **增量监控**<br/>`incremental` | 📈 投资者/交易员 | 有新增才推送 | 新出现的匹配频率词新闻 | **案例**：监控"特斯拉"，只在有新消息时通知<br/>**特点**：零重复，只看首次出现的新闻<br/>**适合**：高频监控、避免信息打扰 |

#### 实际推送效果举例

假设你监控"苹果"关键词，每小时执行一次：

| 时间 | daily 模式推送 | current 模式推送 | incremental 模式推送 |
|-----|--------------|----------------|-------------------|
| 10:00 | 新闻A、新闻B | 新闻A、新闻B | 新闻A、新闻B |
| 11:00 | 新闻A、新闻B、新闻C | 新闻B、新闻C、新闻D | **仅**新闻C |
| 12:00 | 新闻A、新闻B、新闻C | 新闻C、新闻D、新闻E | **仅**新闻D、新闻E |

**说明**：
- `daily`：累积展示当天所有新闻（A、B、C 都保留）
- `current`：展示当前榜单的新闻（排名变化，新闻D上榜，新闻A掉榜）
- `incremental`：**只推送新出现的新闻**（避免重复干扰）

#### 常见问题

> **💡 遇到这个问题？** 👉 "每个小时执行一次，第一次执行完输出的新闻，在下一个小时执行时还会出现"
> - **原因**：你可能选择了 `daily`（当日汇总）或 `current`（当前榜单）模式
> - **解决**：改用 `incremental`（增量监控）模式，只推送新增内容

#### ⚠️ 增量模式重要提示

> **选择了 `incremental`（增量监控）模式的用户请注意：**
>
> 📌 **增量模式只在有新增匹配新闻时才会推送**
>
> **如果长时间没有收到推送，可能是因为：**
> 1. 当前时段没有符合你关键词的新热点出现
> 2. 关键词配置过于严格或过于宽泛
> 3. 监控平台数量较少
>
> **解决方案：**
> - 方案1：👉 [优化关键词配置](#2-关键词配置) - 调整关键词的精准度，增加或修改监控词汇
> - 方案2：切换推送模式 - 改用 `current` 或 `daily` 模式，可以定时接收推送
> - 方案3：👉 [增加监控平台](#1-平台配置) - 添加更多新闻平台，扩大信息来源

</details>

### 4. 调整热点算法

<details>
<summary>👉 点击展开：<strong>自定义热点权重</strong></summary>
<br>

**配置位置：** `config/config.yaml` 的 `advanced.weight` 部分

```yaml
advanced:
  weight:
    rank: 0.6           # 排名权重
    frequency: 0.3      # 频次权重
    hotness: 0.1        # 热度权重
```

当前默认的配置是平衡性配置

#### 两个核心场景

**追实时热点型**：
```yaml
advanced:
  weight:
    rank: 0.8           # 主要看排名
    frequency: 0.1      # 不太在乎持续性
    hotness: 0.1
```
**适用人群**：自媒体博主、营销人员、想快速了解当下最火话题的用户

**追深度话题型**：
```yaml
advanced:
  weight:
    rank: 0.4           # 适度看排名
    frequency: 0.5      # 重视当天内的持续热度
    hotness: 0.1
```
**适用人群**：投资者、研究人员、新闻工作者、需要深度分析趋势的用户

#### 调整的方法
1. **三个数字加起来必须等于 1.0**
2. **哪个重要就调大哪个**：在乎排名就调大 `rank`，在乎持续性就调大 `frequency`
3. **建议每次只调 0.1-0.2**，观察效果

核心思路：追求速度和时效性的用户提高排名权重，追求深度和稳定性的用户提高频次权重。

</details>

### 5. 我收到的消息长什么样？

<details>
<summary>👉 点击展开：<strong>消息样式预览</strong></summary>
<br>

#### 推送示例

📊 热点词汇统计

🔥 [1/3] AI ChatGPT : 2 条

  1. [百度热搜] 🆕 ChatGPT-5正式发布 [**1**] - 09时15分 (1次)

  2. [今日头条] AI芯片概念股暴涨 [**3**] - [08时30分 ~ 10时45分] (3次)

━━━━━━━━━━━━━━━━━━━

📈 [2/3] 比亚迪 特斯拉 : 2 条

  1. [微博] 🆕 比亚迪月销量破纪录 [**2**] - 10时20分 (1次)

  2. [抖音] 特斯拉降价促销 [**4**] - [07时45分 ~ 09时15分] (2次)

━━━━━━━━━━━━━━━━━━━

📌 [3/3] A股 股市 : 1 条

  1. [华尔街见闻] A股午盘点评分析 [**5**] - [11时30分 ~ 12时00分] (2次)

🆕 本次新增热点新闻 (共 2 条)

**百度热搜** (1 条):
  1. ChatGPT-5正式发布 [**1**]

**微博** (1 条):
  1. 比亚迪月销量破纪录 [**2**]

更新时间：2025-01-15 12:30:15

#### 消息格式说明

| 格式元素      | 示例                        | 含义         | 说明                                    |
| ------------- | --------------------------- | ------------ | --------------------------------------- |
| 🔥📈📌        | 🔥 [1/3] AI ChatGPT        | 热度等级     | 🔥高热度(≥10条) 📈中热度(5-9条) 📌普通热度(<5条) |
| [序号/总数]   | [1/3]                       | 排序位置     | 当前词组在所有匹配词组中的排名          |
| 频率词组      | AI ChatGPT                  | 关键词组     | 配置文件中的词组，标题必须包含其中词汇   |
| : N 条        | : 2 条                      | 匹配数量     | 该词组匹配的新闻总数                    |
| [平台名]      | [百度热搜]                  | 来源平台     | 新闻所属的平台名称                      |
| 🆕            | 🆕 ChatGPT-5正式发布        | 新增标记     | 本轮抓取中首次出现的热点                |
| [**数字**]    | [**1**]                     | 高排名       | 排名≤阈值的热搜，红色加粗显示           |
| [数字]        | [7]                         | 普通排名     | 排名>阈值的热搜，普通显示               |
| - 时间        | - 09时15分                  | 首次时间     | 该新闻首次被发现的时间                  |
| [时间~时间]   | [08时30分 ~ 10时45分]       | 持续时间     | 从首次出现到最后出现的时间范围          |
| (N次)         | (3次)                       | 出现频率     | 在监控期间出现的总次数                  |
| **新增区域**  | 🆕 **本次新增热点新闻**      | 新话题汇总   | 单独展示本轮新出现的热点话题            |

</details>


### 6. Docker 部署

**镜像说明：**

TrendRadar 提供两个独立的 Docker 镜像，可根据需求选择部署：

| 镜像名称 | 用途 | 说明 |
|---------|------|------|
| `wantcat/trendradar` | 新闻推送服务 | 定时抓取新闻、推送通知（必选） |
| `wantcat/trendradar-mcp` | AI 分析服务 | MCP 协议支持、AI 对话分析（可选） |

> 💡 **建议**：
> - 只需要推送功能：仅部署 `wantcat/trendradar` 镜像
> - 需要 AI 分析功能：同时部署两个镜像

<details>
<summary>👉 点击展开：<strong>Docker 部署完整指南</strong></summary>
<br>

#### 方式一：使用 docker compose（推荐）

1. **创建项目目录和配置**:

   ```bash
   # 克隆项目到本地
   git clone https://github.com/sansan0/TrendRadar.git
   cd TrendRadar
   ```

   > 💡 **说明**：Docker 部署需要的关键目录结构如下：
```
当前目录/
├── config/
│   ├── config.yaml                 # 核心功能配置（必需）
│   ├── frequency_words.txt         # 关键词配置（必需）
│   ├── timeline.yaml               # 时间线配置
│   ├── ai_analysis_prompt.txt      # AI 分析提示词（可选）
│   ├── ai_translation_prompt.txt   # AI 翻译提示词（可选）
│   ├── ai_interests.txt            # AI 兴趣过滤配置（可选）
│   ├── ai_filter/                  # AI 过滤相关提示词
│   │   ├── prompt.txt
│   │   ├── extract_prompt.txt
│   │   └── update_tags_prompt.txt
│   └── custom/                     # 用户自定义配置（可选）
│       ├── ai/                     # 自定义 AI 提示词
│       └── keyword/                # 自定义关键词文件
└── docker/
    ├── .env                        # 敏感信息 + Docker 特有配置
    └── docker-compose.yml          # Docker Compose 编排文件
```

2. **配置文件说明**:

   **配置分工原则（v4.6.0 优化）**：

   | 文件 | 用途 | 修改频率 | 说明 |
   |------|------|---------|------|
   | `config/config.yaml` | **核心功能配置** | 低 | 报告模式、推送设置、存储格式、推送窗口、AI 分析开关、平台启用等全局行为控制 |
   | `config/frequency_words.txt` | **关键词配置** | 高 | 设置你关心的热点词汇，支持分组、正则、别名等高级语法 |
   | `config/timeline.yaml` | **时间线配置** | 低 | 控制新闻时间线的展示和过滤规则 |
   | `config/ai_analysis_prompt.txt` | **AI 分析提示词** | 中 | 自定义 AI 分析的角色定义和输出格式（v5.0.0+） |
   | `config/ai_translation_prompt.txt` | **AI 翻译提示词** | 低 | 自定义 AI 翻译的提示词模板 |
   | `config/ai_interests.txt` | **AI 兴趣过滤** | 中 | 定义 AI 基于兴趣自动过滤新闻的规则 |
   | `config/ai_filter/` | **AI 过滤提示词** | 低 | AI 过滤模块的内部提示词（一般无需修改） |
   | `config/custom/` | **用户自定义扩展** | 按需 | `custom/ai/` 放自定义 AI 提示词，`custom/keyword/` 放自定义关键词文件 |
   | `docker/.env` | **敏感信息 + Docker 特有配置** | 低 | webhook URLs、API Key、S3 密钥、定时任务等，**不会被 git 追踪** |

   > 💡 **分工要点**：
   > - **功能行为** → 改 `config.yaml`（如开启/关闭某个平台、调整推送模式）
   > - **关注内容** → 改 `frequency_words.txt`（如添加新的关注关键词）
   > - **AI 输出风格** → 改 `ai_analysis_prompt.txt` 或 `ai_translation_prompt.txt`
   > - **密钥与凭证** → 改 `docker/.env`（API Key、Webhook URL 等敏感信息统一放这里）
   > - **个性化扩展** → 使用 `config/custom/` 目录，避免直接修改默认配置被升级覆盖

   > 💡 **配置修改生效**：修改 `config.yaml` 后，执行 `docker compose up -d` 重启容器即可生效

   **⚙️ 环境变量覆盖机制（v3.0.5+）**

   `.env` 文件中的环境变量会覆盖 `config.yaml` 中的对应配置：

   | 环境变量 | 对应配置 | 示例值 | 说明 |
   |---------|---------|-------|------|
   | `WEBSERVER_PORT` | - | `8080` | Web 服务器端口 |
   | `FEISHU_WEBHOOK_URL` | `notification.channels.feishu.webhook_url` | `https://...` | 飞书 Webhook（多账号用 `;` 分隔） |
   | `AI_ANALYSIS_ENABLED` | `ai_analysis.enabled` | `true` / `false` | 是否启用 AI 分析（v5.0.0 新增） |
   | `AI_API_KEY` | `ai.api_key` | `sk-xxx...` | AI API Key（ai_analysis 和 ai_translation 共享） |
   | `AI_MODEL` | `ai.model` | `deepseek/deepseek-flash` | 模型标识 |
   | `AI_API_BASE` | `ai.api_base` | `https://example.com/v1` | 自定义 API 地址，直连 DeepSeek 可留空 |
   | `S3_*` | `storage.remote.*` | - | 远程存储配置（5 个参数） |

   **配置优先级**：环境变量 > config.yaml

   **使用方法**：
   - 修改 `.env` 文件，填写需要的配置
   - 或在 NAS/群晖 Docker 管理界面的"环境变量"中直接添加
   - 重启容器后生效：`docker compose up -d`


3. **启动服务**:

   **选项 A：启动所有服务（推送 + AI 分析）**
   ```bash
   # 拉取最新镜像
   docker compose pull

   # 启动所有服务（trendradar + trendradar-mcp）
   docker compose up -d
   ```

   **选项 B：仅启动新闻推送服务**
   ```bash
   # 只启动 trendradar（定时抓取和推送）
   docker compose pull trendradar
   docker compose up -d trendradar
   ```

   **选项 C：仅启动 MCP AI 分析服务**
   ```bash
   # 只启动 trendradar-mcp（提供 AI 分析接口）
   docker compose pull trendradar-mcp
   docker compose up -d trendradar-mcp
   ```

   > 💡 **提示**：
   > - 大多数用户只需启动 `trendradar` 即可实现新闻推送功能
   > - 只有需要使用 ChatGPT/Gemini 进行 AI 对话分析时，才需启动 `trendradar-mcp`
   > - 两个服务相互独立，可根据需求灵活组合

4. **查看运行状态**:
   ```bash
   # 查看新闻推送服务日志
   docker logs -f trendradar

   # 查看 MCP AI 分析服务日志
   docker logs -f trendradar-mcp

   # 查看所有容器状态
   docker ps | grep trendradar

   # 停止特定服务
   docker compose stop trendradar      # 停止推送服务
   docker compose stop trendradar-mcp  # 停止 MCP 服务
   ```

#### 方式二：本地构建（开发者选项）

如果需要自定义修改代码或构建自己的镜像：

```bash
# 克隆项目
git clone https://github.com/sansan0/TrendRadar.git
cd TrendRadar

# 修改配置文件
vim config/config.yaml
vim config/frequency_words.txt

# 使用构建版本的 docker compose
cd docker
cp docker-compose-build.yml docker-compose.yml
```

**构建并启动服务**：

```bash
# 选项 A：构建并启动所有服务
docker compose build
docker compose up -d

# 选项 B：仅构建并启动新闻推送服务
docker compose build trendradar
docker compose up -d trendradar

# 选项 C：仅构建并启动 MCP AI 分析服务
docker compose build trendradar-mcp
docker compose up -d trendradar-mcp
```

> 💡 **架构参数说明**：
> - 默认构建 `amd64` 架构镜像（适用于大多数 x86_64 服务器）
> - 如需构建 `arm64` 架构（Apple Silicon、树莓派等），设置环境变量：
>   ```bash
>   export DOCKER_ARCH=arm64
>   docker compose build
>   ```

#### 镜像更新

```bash
# 方式一：手动更新（爬虫 + MCP 镜像）
docker pull wantcat/trendradar:latest
docker pull wantcat/trendradar-mcp:latest
docker compose down
docker compose up -d

# 方式二：使用 docker compose 更新
docker compose pull
docker compose up -d
```

**可用镜像**：

| 镜像名称 | 用途 | 说明 |
|---------|------|------|
| `wantcat/trendradar` | 新闻推送服务 | 定时抓取新闻、推送通知 |
| `wantcat/trendradar-mcp` | MCP 服务 | AI 分析功能（可选） |

#### 服务管理命令

```bash
# 查看运行状态
docker exec -it trendradar python manage.py status

# 手动执行一次爬虫
docker exec -it trendradar python manage.py run

# 查看实时日志
docker exec -it trendradar python manage.py logs

# 显示当前配置
docker exec -it trendradar python manage.py config

# 显示输出文件
docker exec -it trendradar python manage.py files

# Web 服务器管理（用于浏览器访问生成的报告）
docker exec -it trendradar python manage.py start_webserver   # 启动 Web 服务器
docker exec -it trendradar python manage.py stop_webserver    # 停止 Web 服务器
docker exec -it trendradar python manage.py webserver_status  # 查看 Web 服务器状态

# 查看帮助信息
docker exec -it trendradar python manage.py help

# 重启容器
docker restart trendradar

# 停止容器
docker stop trendradar

# 删除容器（保留数据）
docker rm trendradar
```

> 💡 **Web 服务器说明**：
> - cron 模式下自动启动，通过浏览器访问 `http://localhost:8080` 查看最新报告
> - 通过目录导航访问历史报告（如：`http://localhost:8080/2025-xx-xx/`）
> - 端口可在 `.env` 文件中配置 `WEBSERVER_PORT` 参数
> - 手动停止：`docker exec -it trendradar python manage.py stop_webserver`
> - 手动启动：`docker exec -it trendradar python manage.py start_webserver`
> - 安全提示：仅提供静态文件访问，限制在 output 目录，只绑定本地访问

#### 数据持久化

生成的报告和数据默认保存在 `./output` 目录下，即使容器重启或删除，数据也会保留。

**📊 网页版报告访问路径**：

TrendRadar 生成的当日汇总 HTML 报告会同时保存到两个位置：

| 文件位置 | 访问方式 | 适用场景 |
|---------|---------|---------|
| `output/index.html` | 宿主机直接访问 | **Docker 部署**（通过 Volume 挂载，宿主机可见） |
| `index.html` | 根目录访问 | **GitHub Pages**（仓库根目录，Pages 自动识别） |
| `output/html/YYYY-MM-DD/当日汇总.html` | 历史报告访问 | 所有环境（按日期归档） |

**本地访问示例**：
```bash
# 方式 1：通过 Web 服务器访问（推荐，Docker 环境）
# 1. 启动 Web 服务器
docker exec -it trendradar python manage.py start_webserver
# 2. 在浏览器访问
http://localhost:8080                           # 访问最新报告（默认 index.html）
http://localhost:8080/html/2025-xx-xx/          # 访问指定日期的报告

# 方式 2：直接打开文件（本地环境）
open ./output/index.html             # macOS
start ./output/index.html            # Windows
xdg-open ./output/index.html         # Linux

# 方式 3：访问历史归档
open ./output/html/2025-xx-xx/当日汇总.html
```

**为什么有两个 index.html？**
- `output/index.html`：Docker Volume 挂载到宿主机，本地可直接打开
- `index.html`：GitHub Actions 推送到仓库，GitHub Pages 自动部署

> 💡 **提示**：两个文件内容完全相同，选择任意一个访问即可。

#### 故障排查

```bash
# 检查容器状态
docker inspect trendradar

# 查看容器日志
docker logs --tail 100 trendradar

# 进入容器调试
docker exec -it trendradar /bin/bash

# 验证配置文件
docker exec -it trendradar ls -la /app/config/
```

#### MCP 服务部署（AI 分析功能）

如果需要使用 AI 分析功能，可以部署独立的 MCP 服务容器。

**架构说明**：

```mermaid
flowchart TB
    subgraph trendradar["trendradar"]
        A1[定时抓取新闻]
        A2[推送通知]
    end
    
    subgraph trendradar-mcp["trendradar-mcp"]
        B1[127.0.0.1:3333]
        B2[AI 分析接口]
    end
    
    subgraph shared["共享卷"]
        C1["config/ (ro)"]
        C2["output/ (ro)"]
    end
    
    trendradar --> shared
    trendradar-mcp --> shared
```

**快速启动**：

如果已按照 [方式一：使用 docker compose](#方式一使用-docker-compose推荐) 完成部署，只需启动 MCP 服务：

```bash
cd TrendRadar/docker
docker compose up -d trendradar-mcp

# 查看运行状态
docker ps | grep trendradar-mcp
```

**单独启动 MCP 服务**（不使用 docker compose）：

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

> ⚠️ **注意**：单独运行时，确保当前目录下有 `config/` 和 `output/` 文件夹，且包含配置文件和新闻数据。

**MCP 远程访问与令牌（mcp-v5.0.0 起）**

Compose 默认将容器内的 `3333` 端口发布到宿主机 `127.0.0.1:3333`。`MCP_PORT` 只调整宿主机端口。同机 Nginx 反向代理可保留 `MCP_HOST=127.0.0.1`，仅对外提供 HTTPS。

在运行 Compose 的环境或服务器的 `docker/.env` 中设置随机的 `MCP_HTTP_TOKEN`，然后执行 `docker compose up -d --force-recreate trendradar-mcp`。单独使用 `docker run` 时从环境传入 `-e MCP_HTTP_TOKEN`。令牌留空时关闭认证。启用后，客户端每次请求都要携带 `Authorization: Bearer <令牌>`。请勿把令牌放在 URL 中或提交到仓库。详见[远程访问、Nginx 配置和 SSH 隧道](mcp_doc/MCP_USER_GUIDE.md#远程访问)。

**验证服务**：

```bash
# 启用令牌后，未认证请求应返回 401。请确认后再开放 HTTPS 代理
curl -i --max-time 5 http://127.0.0.1:3333/mcp

# 查看 MCP 服务日志
docker logs -f trendradar-mcp
```

从其他设备连接 VPS 上的 MCP 时，请参考 [HTTPS 反向代理](README-detail-mcp-related.md#https-反向代理)或 [SSH 隧道](README-detail-mcp-related.md#ssh-隧道)的完整示例。

**在 AI 客户端中配置**：

MCP 服务启动后，根据不同客户端进行配置：

**Cherry Studio**（推荐，GUI 配置）：
- 设置 → MCP 服务器 → 添加
- 类型：`streamableHttp`
- URL：`http://127.0.0.1:3333/mcp`

**支持 `streamableHttp` 的客户端（JSON 配置示例）**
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

> 上面的客户端示例适用于未启用认证的本机连接。启用令牌后，请在客户端配置 Bearer Token 或自定义请求头。

</details>

### 7. 推送内容怎么显示？

<details>
<summary>👉 点击展开：<strong>自定义推送样式和内容</strong></summary>
<br>

**配置位置：** `config/config.yaml` 的 `report` 和 `display` 部分

```yaml
report:
  mode: "daily"                    # 推送模式
  display_mode: "keyword"          # 显示模式（v4.6.0 新增）
  rank_threshold: 5                # 排名高亮阈值
  sort_by_position_first: false    # 排序优先级
  max_news_per_keyword: 0          # 每个关键词最大显示数量

display:
  region_order:                    # 区域显示顺序（v5.2.0 新增）
    - new_items                    # 新增热点区域
    - hotlist                      # 热榜区域
    - rss                          # RSS 订阅区域
    - standalone                   # 独立展示区
    - ai_analysis                  # AI 分析区域
```

#### 常用配置项说明

| 我想调整什么 | 修改哪个参数 | 默认值 | 说明 |
|-------------|-------------|-------|------|
| **推送模式** | `mode` | `daily` | 决定推送时机和内容，详见 [推送模式详解](#3-推送模式详解) |
| **分组方式** | `display_mode` | `keyword` | `keyword`=按关键词分组(如"AI")，`platform`=按平台分组(如"微博") |
| **高亮重点** | `rank_threshold` | `5` | 排名在前 5 的新闻会**加粗**显示，一眼看到最火的 |
| **排序规则** | `sort_by_position_first` | `false` | `false`=热度高的排前面，`true`=你配置的词排前面 |
| **数量限制** | `max_news_per_keyword` | `0` | 每个关键词最多看几条？`0`表示不限制 |
| **显示顺序** | `display.region_order` | 见上方配置 | 调整列表顺序即可控制各区域的显示位置 |

#### 分组方式对比（display_mode）

你是想看"这个话题下有哪些新闻"，还是"这个平台上有哪些新闻"？

| 模式 | 分组方式 | 标题前缀 | 适用场景 |
|------|---------|---------|---------|
| `keyword`（默认） | **按关键词聚合** | `[平台名]` | 我关注"AI"，想看各平台关于AI的新闻 |
| `platform` | **按平台聚合** | `[关键词]` | 我关注"微博"，想看微博上关于我关注词的新闻 |

#### 区域显示顺序（region_order）

通过调整 `display.region_order` 列表的顺序，可以控制推送消息中各区域的显示位置。

**默认顺序**：新增热点 → 热榜 → RSS → 独立展示区 → AI 分析

**自定义示例**：想让 AI 分析放在最前面？

```yaml
display:
  region_order:
    - ai_analysis                  # 移到第一行
    - new_items
    - hotlist
    - rss
    - standalone
```

**注意**：区域需同时满足两个条件才会显示：
1. 在 `region_order` 列表中
2. 在 `display.regions` 中对应开关为 `true`

#### 区域开关（regions）

通过 `display.regions` 控制各区域是否在推送中显示：

```yaml
display:
  regions:
    hotlist: true                    # 热榜区域（关键词匹配的热点新闻）
    new_items: false                 # 新增热点区域（含热榜新增 + RSS 新增）
    rss: true                       # RSS 订阅区域（关键词匹配的 RSS 内容）
    standalone: false                # 独立展示区（完整热榜/RSS，不受关键词过滤）
    ai_analysis: true                # AI 分析区域
```

| 区域 | 配置键 | 默认值 | 说明 |
|------|--------|-------|------|
| **热榜** | `hotlist` | `true` | 按关键词匹配的热点新闻聚合 |
| **新增热点** | `new_items` | `false` | 本轮新出现的热点话题（含热榜新增 + RSS 新增）。注：热榜区域中的 🆕 标记不受此开关影响 |
| **RSS** | `rss` | `true` | 按关键词匹配的 RSS 订阅内容。关闭后跳过 RSS 分析，但独立展示区中的 RSS 不受影响 |
| **独立展示区** | `standalone` | `false` | 指定平台/RSS 的完整内容展示，不受关键词过滤 |
| **AI 分析** | `ai_analysis` | `true` | AI 生成的热点分析摘要 |

#### 排序优先级（sort_by_position_first）

假设你配置了关键词：1.特斯拉，2.比亚迪。
实际热度：比亚迪(10条)，特斯拉(3条)。

| 配置值 | 排序结果 | 你的想法 |
|-------|---------|---------|
| `false`（默认） | 比亚迪(10条) → 特斯拉(3条) | "谁火谁排前面" |
| `true` | 特斯拉(3条) → 比亚迪(10条) | "我配置的顺序就是优先级，不管它火不火" |

#### 独立展示区（standalone）

**场景**：有些平台（比如知乎热榜、HackerNews），我想**完整看一遍**，不管有没有匹配我的关键词。

```yaml
display:
  regions:
    standalone: true                  # 推送中展示独立展示区（关闭不影响 AI 分析）

  standalone:
    platforms: ["zhihu", "weibo"]     # 这些平台的热榜给我完整显示
    rss_feeds: ["hacker-news"]        # 这些RSS源的内容给我完整显示
    max_items: 20                     # 最多显示多少条
```

> 💡 **推送展示与 AI 分析独立控制**：`regions.standalone` 只控制推送中是否显示独立展示区。即使关闭推送展示，只要在 AI 配置中开启 `include_standalone: true`，AI 仍会分析这些平台的完整数据。适合想让 AI 做深度分析、但不想推送消息太长的用户。

</details>

### 8. 什么时候给我推送？

<details>
<summary>👉 点击展开：<strong>设置推送时间（调度系统）</strong></summary>
<br>

**配置位置：** `config/config.yaml` 的 `schedule` 部分 + `config/timeline.yaml`

#### 快速上手

只需在 `config.yaml` 中选一个预设模板，不需要编辑 `timeline.yaml`：

```yaml
schedule:
  enabled: true
  preset: "morning_evening"     # 改这里就行
```

#### 可选预设模板

| 模板名 | 说明 | 推送行为 |
|-------|------|---------|
| `morning_evening` | 全天增量 + 晚间汇总（推荐） | 全天有新增就推 + 19:00-21:00 晚间当日汇总 |
| `always_on` | 全天候监控 | 全天有新增就推送，不划分时间段 |
| `office_hours` | 办公时间 | 工作日三段式（到岗速览→午间热点→收工汇总），周末增量自由推 |
| `night_owl` | 夜猫子 | 午后速览 + 深夜全天汇总（22:00-01:00 跨午夜） |
| `custom` | 完全自定义 | 编辑 `timeline.yaml` 底部的 custom 段 |

#### 完全自定义

如果预设模板都不满足需求，可以编辑 `config/timeline.yaml` 底部的 `custom` 段，自由定义时间段、日计划和周映射。详见 `timeline.yaml` 文件内的注释说明。

#### 重要提示

> ⚠️ **从旧版本升级的用户注意：**
> - v6.0.0 移除了旧的 `notification.push_window` 和 `ai_analysis.analysis_window` 配置
> - 请改用新的 `schedule` + `timeline.yaml` 调度系统
> - 旧的"每天推送一次"可用 `morning_evening` 预设替代
> - 旧的"工作时间推送"可用 `office_hours` 预设替代

> ⚠️ **GitHub Actions 用户注意：**
> - GitHub Actions 执行时间不稳定，可能有 ±15 分钟的偏差
> - 时间段范围建议至少留足 **2 小时**
> - 如果想要精准的定时推送，建议使用 **Docker 部署**在个人服务器上

</details>

### 9. 多久运行一次？

<details>
<summary>👉 点击展开：<strong>设置自动运行频率</strong></summary>
<br>

**配置位置：** `.github/workflows/crawler.yml` 的 `schedule` 部分

```yaml
on:
  schedule:
    - cron: "0 * * * *"  # 每小时运行一次
```

#### 怎么修改运行频率？

GitHub Actions 使用一种叫 "Cron" 的时间格式，不需要深入理解，直接复制下面的代码替换即可。

**配置位置：** `.github/workflows/crawler.yml` 文件中的 `schedule` 部分

| 我想要... | 复制这行代码 | 说明 |
|-----------|------------|------|
| **每小时一次** | `- cron: "0 * * * *"` | **默认配置**，第 0 分钟运行 |
| **每 30 分钟** | `- cron: "*/30 * * * *"` | 每隔 30 分钟运行一次 |
| **每天早 8 点** | `- cron: "0 0 * * *"` | ⚠️ 写 `0` 是因为 UTC 时间 (0点) = 北京时间 (8点) |
| **工作时间每半小时** | `- cron: "*/30 0-14 * * *"` | 对应北京时间 8:00 - 22:00 |
| **一日三餐点** | `- cron: "0 0,6,12 * * *"` | 对应北京时间 8:00、14:00、20:00 |

#### ⚠️ 两个重要提醒

1. **时差问题**：GitHub 的服务器在国外，用的是 UTC 时间。
   - **简单的算术题**：你想设定的北京时间 **减去 8 小时** = 你要填的时间。
   - *例子：想让它北京时间 20:00 运行，设置里要填 12:00*

2. **不要太频繁**：建议间隔不要少于 30 分钟。
   - GitHub 免费资源有限，跑得太勤可能会被官方限制账号。
   - 而且 Actions 启动本身就有几分钟延迟，太精确的控制没有意义。

#### 手把手修改步骤

1. 在你的 GitHub 仓库中，找到 `.github/workflows/crawler.yml` 文件
2. 点击右上角的 ✏️ (Edit) 按钮
3. 找到 `cron: "..."` 那一行，把引号里的内容换成上面的"代码"
4. 点击右上角的绿色 **Commit changes** 按钮保存

</details>

### 10. 推送到多个群/设备

<details>
<summary>👉 点击展开：<strong>同时推送给多个接收者</strong></summary>

> ### ⚠️ **安全第一**
> **不要在 `config.yaml` 里直接写密码/Token！**
> 如果你把包含密码的文件上传到 GitHub，全世界都能看到。
>
> **正确做法**：
> - **GitHub Actions 用户**：去 Settings -> Secrets 里添加
> - **Docker 用户**：写在 `.env` 文件里（这个文件不会被上传）

#### 怎么同时推送到多个地方？

很简单，在配置时用分号 `;` 把多个地址隔开就行了。

**举个例子**：
假设你有两个飞书群，想同时收到推送：
- 群1地址：`https://.../webhook/aaa`
- 群2地址：`https://.../webhook/bbb`

配置时填写：
`https://.../webhook/aaa;https://.../webhook/bbb`

#### 支持多账号的平台

| 平台 | 配置方法 | 注意事项 |
|------|---------|----------|
| **飞书/钉钉/企微** | 用 `;` 分隔多个 Webhook URL | 最简单，直接串起来就行 |
| **Bark (iOS)** | 用 `;` 分隔多个 Key URL | 推送到多台 iPhone |
| **Telegram** | Token 和 ChatID 都要用 `;` 分隔 | ⚠️ **注意顺序要对应**：<br>Token1 对应 ChatID1<br>Token2 对应 ChatID2 |
| **ntfy** | Topic 和 Token 都要用 `;` 分隔 | 如果某个Topic不需要Token，留空即可：<br>`token1;;token3` (中间那个是空的) |

#### 常用配置示例 (GitHub Secrets / .env)

```bash
# 飞书发给 3 个群
FEISHU_WEBHOOK_URL=https://hook1...;https://hook2...;https://hook3...

# 钉钉发给 2 个群
DINGTALK_WEBHOOK_URL=https://oapi...;https://oapi...

# Telegram 发给 2 个人 (注意一一对应)
TELEGRAM_BOT_TOKEN=tokenA;tokenB
TELEGRAM_CHAT_ID=userA;userB
```

> **提示**：为了防止滥用，默认限制每个平台最多推送到 3 个账号。如果需要更多，可以修改 `MAX_ACCOUNTS_PER_CHANNEL` 配置。

</details>

### 11. 数据保存在哪里？

<details id="storage-config">
<summary>👉 点击展开：<strong>选择数据存储位置</strong></summary>
<br>

#### 数据会存在哪里？

系统会自动帮你选择最合适的地方，你通常不需要操心：

| 你的运行环境 | 数据存在哪 | 说明 |
|-------------|-----------|------|
| **Docker / 本地运行** | **本地硬盘** | 存在项目目录下的 `output/` 文件夹里，随时可以查看。 |
| **GitHub Actions** | **云端存储** | 因为 GitHub Actions 运行完就会销毁环境，所以必须配置云存储（例如 Cloudflare R2）。 |

#### 怎么配置云存储？(GitHub Actions 用户必看)

如果你是用 GitHub Actions 运行，你需要一个"云端硬盘"来存数据。例如使用 Cloudflare R2（因为有免费额度）。

**在 GitHub Secrets 里添加这 5 个变量：**

| 变量名 | 填什么 |
|-------|-------|
| `STORAGE_BACKEND` | `remote` |
| `S3_BUCKET_NAME` | 你的存储桶名字 |
| `S3_ACCESS_KEY_ID` | 你的 Access Key |
| `S3_SECRET_ACCESS_KEY` | 你的 Secret Key |
| `S3_ENDPOINT_URL` | 你的 R2 接口地址 |

> 💡 **详细教程**：怎么申请 R2？请看 [快速开始 - 远程存储配置](README-detail-features-deployment-channels.md#-快速开始)

#### 数据会保存多久？

默认情况下，我们不会自动删除你的数据。但如果你觉得数据太多占空间，可以设置"自动清理"。

**配置位置**：`config/config.yaml`

```yaml
storage:
  local:
    retention_days: 30    # 本地数据只保留 30 天 (0 表示永久)
  remote:
    retention_days: 30    # 云端数据只保留 30 天
```

#### 推送时间不对？(时区设置)

如果你身在海外，或者发现推送时间跟你的本地时间对不上，可以修改时区。

**配置位置**：`config/config.yaml`

```yaml
app:
  timezone: "Asia/Shanghai"  # 默认是中国时间
```
- 比如你在美国洛杉矶，改成：`America/Los_Angeles`
- 比如你在英国伦敦，改成：`Europe/London`

</details>

### 12. 让 AI 帮我分析热点

<details id="ai-analysis-config">
<summary>👉 点击展开：<strong>开启 AI 智能分析功能</strong></summary>
<br>

#### AI 能帮我做什么？

开启这个功能后，AI 会像一个专业的分析师，在推送每一批新闻时：
1. **自动阅读**：阅读所有匹配到的热点新闻
2. **深度思考**：分析原本孤立的新闻之间的关联
3. **撰写报告**：在推送消息的末尾，附上一份简短深刻的"洞察报告"

**包含内容**：热点趋势总结、舆论风向判断、跨平台关联分析、潜在影响评估等。

#### 怎么开启 AI 分析？

GitHub Actions 使用 GitHub Secrets，Docker Compose 使用 `docker/.env`，源码运行时可以在项目根目录的 `.env` 设置。进程已有的环境变量优先于本地 `.env`，未覆盖的配置沿用 `config/config.yaml`。

**常用配置项**

| 变量名 | 填什么 | 说明 |
|-------|-------|------|
| `AI_ANALYSIS_ENABLED` | `true` | 开启开关 |
| `AI_API_KEY` | `sk-xxxxxx` | 你的 API Key |
| `AI_MODEL` | `deepseek/deepseek-flash` | 可选，留空时沿用 `ai.model` |

**支持的 AI 提供商**（基于 LiteLLM，支持 100+ 提供商）：

| 提供商 | AI_MODEL 填什么 | 说明 |
|-------|----------------|------|
| **DeepSeek** (推荐) | `deepseek/deepseek-flash` | 直连时留空 `AI_API_BASE`。[官方说明](https://api-docs.deepseek.com/zh-cn/)确认旧名 `deepseek-v4-flash` 仍可用 |
| **OpenAI** | `openai/gpt-4o`<br>`openai/gpt-4o-mini` | GPT-4o 系列 |
| **Google Gemini** | `gemini/gemini-3.5-flash-lite` | LiteLLM 明确标记不支持温度的模型会自动跳过该参数 |
| **OpenAI 兼容网关** | `openai/网关给出的模型名` | 将 `AI_API_BASE` 设为网关的基础地址 |

> 💡 **新特性**：现已基于 [LiteLLM](https://github.com/BerriAI/litellm) 统一接口，支持 100+ AI 提供商，配置更简单、错误处理更完善。

**可选配置项**

| 配置项 | 模板默认值 | 说明 |
|-------|-------|------|
| `AI_API_BASE` | (自动) | 自定义 API 地址（如 OneAPI、本地模型） |
| `ai.temperature` | `1.0` | 采样温度 |
| `ai.max_tokens` | `5000` | 最大生成 token 数，设为 0 时 TrendRadar 不指定上限 |
| `ai.timeout` | `120` | 请求超时秒数，进程环境变量 `AI_TIMEOUT` 可覆盖 |
| `ai.num_retries` | `1` | 失败重试次数 |
| `ai.fallback_models` | `[]` | 主模型失败后依次尝试的备用模型 |

在 `config/config.yaml` 的 `ai` 段设置以上 `ai.*` 参数。随附的 Compose 和 Actions 配置未转发 `AI_TIMEOUT`，这两种部署请直接改 `ai.timeout`。

**备用模型如何选**

使用同一个 OpenAI 兼容网关时，主备模型都用 `openai/` 前缀。切换到其他提供商时，LiteLLM 不会沿用主模型的密钥、地址和自定义请求头。请给运行进程单独设置目标提供商凭据，例如 OpenAI 的 `OPENAI_API_KEY`。不需要备用模型时保留空列表即可。

#### 进阶玩法：AI 翻译

如果你关注了国外的 RSS 源（比如 Hacker News），AI 可以帮你把内容翻译成中文推送。

**配置位置**：`config/config.yaml`

```yaml
ai_translation:
  enabled: true          # 开启翻译
  language: "Chinese"    # 翻译成什么语言 (Chinese, English, Japanese...)
```

#### 进阶玩法：自定义 AI "人设"

觉得 AI 说话太官方？你可以修改它的提示词，让它变成你喜欢的风格（比如"毒舌评论员"、"资深投资顾问"）。

- **修改文件**：`config/ai_analysis_prompt.txt`
- **修改方法**：直接用记事本打开编辑，告诉 AI 你想要什么样的分析风格。

</details>

### 13. 让程序按时帮我全网搜特定主题

<details id="web-search-config">
<summary>👉 点击展开：<strong>开启联网搜索定时追踪（v6.12.0 新增）</strong></summary>
<br>

#### 联网搜索适合什么场景？

- **热榜**适合看「今天大家都在聊什么」，**RSS** 适合看「固定几个网站的更新」，而**联网搜索**就像雇了一位专职助理，按时去全网主动帮你查某个细分领域的最新动态（例如国家部委新政策、某家公司公告、某个开源项目新版本）。
- 你在搜索清单里写的内容本身就是主动想看的，所以搜索结果会**单独展示在「联网搜索」专区**，不会被 `frequency_words.txt` 或 AI 筛选误伤过滤掉。

#### 三步快速开启

**第 1 步：准备 API Key**

默认使用 **DeepSeek 原生网页搜索接口**（架构已支持后续扩展其他搜索引擎）：
- 如果你已经配置了 DeepSeek 的 `AI_API_KEY`，**联网搜索会自动复用它**，不需要额外填一遍。
- 如果你想单独指定一个搜索专用的 Key，可在 GitHub Secrets / `.env` 中添加 `WEB_SEARCH_API_KEY`（或 `DEEPSEEK_API_KEY`，也可在 `config/config.yaml` 里填入 `web_search.providers.deepseek.api_key`）。

**第 2 步：在 `config/search_queries.txt` 里写你想搜的主题**

打开 `config/search_queries.txt`（也可以直接用可视化配置编辑器在线编辑），**空一行就代表开启一个新的搜索主题**：

```txt
# 全局屏蔽词或屏蔽网站（所有主题都会自动过滤）
[GLOBAL_FILTER]
震惊
-site:baijiahao.baidu.com

[SEARCH_TOPICS]

# 示例 1：只看政府官网近 14 天的低空经济政策，最多保留 5 条
[低空经济最新政策]
低空经济 最新政策 试点 site:gov.cn
@5
~14d

# 示例 2：一个主题下写多行查询词，结果会自动合并去重
[人工智能产业政策]
人工智能 算力基础设施 国家发改委 工信部 最新政策
人工智能 行业应用 补贴 试点政策
@8
~7d

# 示例 3：只写一行也能直接搜（会自动用这一行当主题名）
DeepSeek 最新模型 发布 更新
```

> 💡 **小技巧一览**：`[主题名]` 自定义展示标题；`site:gov.cn` 限定只看某类官网；`-site:域名` 屏蔽不想看的站点；`!排除词` 排除标题或摘要含该词的结果；`@数字` 限制单个主题最多保留几条；`~数字d` 限制只看近几天的新内容（`~0d` 表示不限天数）。

**第 3 步：在 `config/config.yaml` 里打开开关**

```yaml
web_search:
  enabled: true                   # 改成 true 即开启（也可用环境变量 WEB_SEARCH_ENABLED=true）
  provider: "deepseek"            # 默认使用 DeepSeek 搜索
  query_mode: "direct"            # direct=按原词直接搜 | smart=把长句大白话提炼成搜索词（当天复用）
  fetch_count: 20                 # 每次先广泛召回 20 条（DeepSeek 按次计费，多拉不额外花钱）
  max_items_per_topic: 8          # 精选后每个主题最多展示几条，防止刷屏
  min_score: 0.45                 # 质量门槛（0~1，越高越严格，过滤擦边弱相关网页）
  min_authority: 0                # 权威度门槛（-1不限，0常规，3权威，4官方）
  freshness_days: 7               # 默认只看最近 7 天的新内容
  dedup_days: 7                   # 最近 7 天推过的同一网页不再重复打扰
```

> 💡 **进阶提示**：
> - 想省额度？在 `config/timeline.yaml` 里可以只在早晚等特定时段开启 `search: true`，其余时段设为 `false`。
> - 想让 AI 一起总结搜索结果？在 `config/config.yaml` 中将 `ai_analysis.include_web_search` 保持 `true`，推送末尾会自动多出「联网搜索专题研判」板块。
> - 也可以关闭 `platforms.enabled` 和 `rss.enabled`，**单独把 TrendRadar 当成定时全网搜索追踪工具来用**。

</details>

<br>

