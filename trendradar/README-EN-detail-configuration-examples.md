# TrendRadar configuration — worked examples

Detail for `README-EN-detail-configuration.md` §§3, 5, 7, 9, 13. Rules, defaults, and tables live there; this file keeps illustrative examples.

## Push modes over one morning (§3)

Monitoring "Apple", running hourly. News A, B at 10:00; C appears 11:00 while D enters the ranking and A drops off; E appears 12:00.

| Time | `daily` | `current` | `incremental` |
|---|---|---|---|
| 10:00 | A, B | A, B | A, B |
| 11:00 | A, B, C | B, C, D | only C |
| 12:00 | A, B, C | C, D, E | only D, E |

Mode definitions and the repeat/silence diagnostics are in the main file §3.

## Message format example (§5)

```text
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
```

Element meanings are tabulated in the main configuration file §5.

## Display mode comparison (§7)

```text
# keyword mode (group by keyword, items prefixed [Platform])
📊 Trending Keywords Stats
🔥 [1/3] AI : 12 items
  1. [Weibo] OpenAI releases GPT-5 #1-#3 - 08:30 (5 times)
  2. [Zhihu] How to view AI replacing programmers #2 - 09:15 (3 times)

# platform mode (group by platform, items prefixed [Keyword])
📊 Trending News Stats
🔥 [1/4] Weibo : 12 items
  1. [AI] OpenAI releases GPT-5 #1-#3 - 08:30 (5 times)
  2. [Trump] Trump announces major policy #2 - 09:15 (3 times)
```

Standalone section example:

```text
📋 Independent Display Section (Total 15 items)

Zhihu Trending (10 items):
  1. [Zhihu] How to view OpenAI releasing Sora?
  2. [Zhihu] 2024 postgraduate entrance exam scores released...
  ...

Hacker News (5 items):
  1. [Hacker News] Launch HN: TrendRadar...
  ...
```

## Changing the GitHub Actions cron (§9)

In the repository, open `.github/workflows/crawler.yml`, click ✏️ Edit, replace the contents of the `cron: "..."` quotes, and Commit changes. Cron values and the UTC/Beijing conversion are tabulated in the main configuration file.

## Scheduled web search topics file (§13)

`config/search_queries.txt`, blank line between topics (also editable in the visual config editor):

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

Syntax for each line is defined in the main file §13.
