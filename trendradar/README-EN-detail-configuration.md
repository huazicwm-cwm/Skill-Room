# TrendRadar README (English) — configuration detail

Full configuration reference: platforms, keyword syntax, push modes, weights, message format, Docker, display regions, scheduling, cron, multi-account push, storage, AI analysis/translation, and scheduled web search. Curated companion to `README-EN.md` in this directory; open that first for current defaults and breaking changes, and complete its [Quick Start](README-EN-detail-features-deployment-channels.md#-quick-start) before tuning here. Worked examples live in the detail files listed at the end.

**Secrets rule, applies everywhere below:** never put passwords, tokens, webhook URLs, or API keys in `config/config.yaml` (it may be uploaded to GitHub). GitHub Actions users put them in Settings → Secrets; Docker users in `docker/.env` (not tracked by git); source runs may use a project-root `.env`, and existing process environment variables take precedence over local `.env` values. Environment variables override `config.yaml`.

## 1. Platforms — `platforms` in `config/config.yaml`

News data comes from [newsnow](https://github.com/ourongxing/newsnow); browse [newsnow.busiyi.world](https://newsnow.busiyi.world/) → More for candidates. A source `id` is a filename in [newsnow `server/sources`](https://github.com/ourongxing/newsnow/tree/main/server/sources); a community [Platform Configuration Summary](https://github.com/sansan0/TrendRadar/issues/95) avoids reading source. Choose 10–15 core platforms; more causes overload, not better coverage.

```yaml
platforms:
  enabled: true
  sources:
    - id: "toutiao"
      name: "Toutiao"
    - id: "baidu"
      name: "Baidu Hot Search"
    - id: "wallstreetcn-hot"
      name: "Wallstreetcn"
```

## 2. Keywords — `config/frequency_words.txt`

Empty lines separate groups; each group is counted independently. Seven syntax types:

| Syntax | Symbol | Meaning |
|---|---|---|
| Normal | none | Any one word in the group matches (substring) |
| Required | `+word` | Normal word **and** required word must both appear |
| Filter | `!word` | Exclude the item even if a keyword matches |
| Count limit | `@10` | Max displayed items for this group (v3.2.0); priority `@N` > global cap > unlimited |
| Global filter | `[GLOBAL_FILTER]` region | Rejected under any circumstances, highest priority (v3.5.0) |
| Regex | `/pattern/` | Python regex, always case-insensitive (v4.7.0) |
| Display name | `=> alias` | Push/HTML show alias instead of the pattern (v4.7.0) |

Rules that bite: filter priority is global filter > group `!` > group matching; keep global filters to about 5–15 words and prefer group `!` for group-specific noise; `[WORD_GROUPS]` marks the groups region, and with no region markers everything is treated as keyword groups (backward compatible). Regex: `/pattern/i` is accepted with flags ignored, invalid regex falls back to a normal word, and regex works for normal, `+`, and `!` words — use it when substring matching false-positives (e.g. `ai` inside `training`: `/\bai\b/` or `/(?<![a-z])ai(?![a-z])/`). Alias: spaces around `=>` optional, normal words can take one (`deepseek => DeepSeek News`), set it on the group's first word (first alias wins; without one, group words are concatenated for display).

Sorting and caps (`config/config.yaml`, Docker env `SORT_BY_POSITION_FIRST` / `MAX_NEWS_PER_KEYWORD`): `report.sort_by_position_first: false` (default) sorts groups by news count descending then config position; `true` sorts by config position then count. `report.max_news_per_keyword` is the global per-group cap, `0` = unlimited. Tune broad → strict: start broad, add `+required` on mismatches, add `!filter` on noise; split overloaded groups into precise ones. Full examples: keywords detail file below.

## 3. Push mode — `report.mode`

```yaml
report:
  mode: "daily"  # "daily" | "incremental" | "current"
```

| Mode | Pushes | Repeats? | Fits |
|---|---|---|---|
| `daily` | All matched news of the day, on schedule | Yes, previously pushed items stay | Managers/regular users; full-day trend, e.g. 18:00 review |
| `current` | Currently ranked matches, on schedule | Yes, while an item stays ranked | Content creators tracking what is hottest now |
| `incremental` | Only newly appeared matches, only when new ones exist | No, zero duplication | Traders/investors, high-frequency monitoring without disturbance |

Both `daily` and `current` can add a new-items section, governed by `display.regions.new_items` (§7, default off). Repeated hourly output means the mode is `daily`/`current`, not a bug. Long `incremental` silence means no new matches, keywords too strict/broad, or too few platforms. Hour-by-hour comparison: examples detail file.

## 4. Hotness weights — `advanced.weight`

```yaml
advanced:
  weight:
    rank: 0.6        # ranking
    frequency: 0.3   # sustained appearances
    hotness: 0.1
```

Defaults are balanced. Real-time trending (creators, marketers): `rank 0.8, frequency 0.1, hotness 0.1`. In-depth topics (investors, researchers, journalists): `rank 0.4, frequency 0.5, hotness 0.1`. The three must sum to 1.0; adjust 0.1–0.2 at a time and observe.

## 5. Message format

| Element | Meaning |
|---|---|
| 🔥 / 📈 / 📌 | Group popularity: high ≥10 items, medium 5–9, normal <5 |
| `[1/3]` | Group rank among matched groups / total groups |
| Keyword group, `: N items` | Group name (title must contain its words), matched count |
| `[Baidu Hot]` | Source platform (in `platform` display mode this slot shows the keyword) |
| 🆕 | First appearance this round; the separate New Trending News section re-lists new items by platform |
| `[**1**]` vs `[7]` | Rank ≤ `report.rank_threshold` is shown bold red; above it, plain |
| `- 09:15`, `[08:30 ~ 10:45]`, `(3 times)` | First seen; first–last seen span; appearance count |

Full sample message: examples detail file. (Display-mode examples there write ranks `#1-#3` style; both notations appear upstream.)

## 6. Docker deployment

Two images: `wantcat/trendradar` (scheduled crawling + push, required) and `wantcat/trendradar-mcp` (MCP AI analysis, optional). Push-only users deploy the first alone; both are independent and combine freely. Recommended path is docker compose from a clone (`git clone https://github.com/sansan0/TrendRadar.git`); start all with `docker compose pull && docker compose up -d`, or one service by name (`up -d trendradar` / `up -d trendradar-mcp`). Local build: copy `docker/docker-compose-build.yml` over `docker/docker-compose.yml`, then build; default architecture `amd64`, set `DOCKER_ARCH=arm64` for Apple Silicon/Raspberry Pi. Command sequences, `manage.py` subcommands, standalone MCP container, and troubleshooting: docker detail file.

Config-file division (v4.6.0; change frequency in parentheses): `config/config.yaml` core behavior — report mode, push, storage format, AI toggle, platforms (low); `config/frequency_words.txt` interests, with groups/regex/aliases (high); `config/timeline.yaml` timeline display/filtering and scheduling (low); `config/ai_analysis_prompt.txt` analysis persona/format, v5.0.0+ (medium); `config/ai_translation_prompt.txt` (low); `config/ai_interests.txt` AI interest filtering (medium); `config/ai_filter/` internal filter prompts, usually untouched (low); `config/custom/ai/` and `config/custom/keyword/` user extensions that survive upgrades (as needed); `docker/.env` secrets, Docker-specific settings, and scheduled tasks (low). Rule of thumb: behavior → `config.yaml`, interests → `frequency_words.txt`, AI style → prompt files, keys → `.env`, extensions → `config/custom/`.

Environment overrides (v3.0.5+, beat `config.yaml`; restart container to apply — the fix when NAS edits "don't take effect"):

| Variable | Overrides | Notes |
|---|---|---|
| `WEBSERVER_PORT` | — | Web report port, e.g. `8080` |
| `FEISHU_WEBHOOK_URL` | `notification.channels.feishu.webhook_url` | Multiple accounts separated by `;` |
| `AI_ANALYSIS_ENABLED` | `ai_analysis.enabled` | `true`/`false` (v5.0.0) |
| `AI_API_KEY` | `ai.api_key` | Shared by AI analysis and translation |
| `AI_MODEL` | `ai.model` | e.g. `deepseek/deepseek-flash` |
| `AI_API_BASE` | `ai.api_base` | Custom endpoint; blank = direct DeepSeek |
| `S3_*` | `storage.remote.*` | Remote-storage parameters, §11 |

Reports and persistence: data lives in `./output` and survives container restart/removal. Daily HTML is written to `output/index.html` (Docker volume, open on host) and root `index.html` (GitHub Pages), identical content, plus dated archives at `output/html/YYYY-MM-DD/当日汇总.html`. The web server auto-starts in cron mode at `http://localhost:8080` (history by date directory); static files only, output directory only, localhost binding only.

MCP remote access (mcp-v5.0.0+): compose publishes container 3333 on `127.0.0.1:3333`; `MCP_PORT` changes only the host port. Behind host Nginx keep `MCP_HOST=127.0.0.1` and expose only HTTPS. Set `MCP_HTTP_TOKEN` to a random secret (compose environment or `docker/.env`; standalone containers inherit via `-e MCP_HTTP_TOKEN`), then `docker compose up -d --force-recreate trendradar-mcp`. Empty token disables authentication; enabled, every request needs `Authorization: Bearer <token>` — keep it out of URLs and source control, and verify `curl -i http://127.0.0.1:3333/mcp` returns 401 before exposing the proxy. Clients use `streamableHttp` at `http://127.0.0.1:3333/mcp` (Cherry Studio: Settings → MCP Server → Add). Nginx/SSH-tunnel walkthroughs: `mcp_doc/MCP_USER_GUIDE.md` and `README-EN-detail-mcp-related.md`.

## 7. Display — `report` and `display` in `config/config.yaml`

```yaml
report:
  mode: "daily"                 # §3
  display_mode: "keyword"       # "keyword" | "platform" (v4.6.0)
  rank_threshold: 5             # rank ≤ this is bold
  sort_by_position_first: false # §2
  max_news_per_keyword: 0       # 0 = unlimited
display:
  region_order: [new_items, hotlist, rss, web_search, standalone, ai_analysis]  # v5.2.0
  regions:
    hotlist: true
    new_items: false
    rss: true
    web_search: true
    standalone: false
    ai_analysis: true
```

`display_mode: keyword` (default) groups by keyword with `[Platform]` item prefixes, for topic-focused users; `platform` groups by platform with `[Keyword]` prefixes. A region renders only if it is listed in `region_order` **and** its `display.regions` switch is `true` — reordering by rewriting the list silently hides any region you omit (the upstream "AI analysis first" example omits `web_search`). Region notes: `new_items` (new hotlist + RSS this cycle) off does not affect 🆕 markers in the hotlist; `rss` off skips RSS analysis but not standalone RSS; `standalone` is the unfiltered full list below; `ai_analysis` is the §12 report.

Standalone section (v5.0.0), full lists unfiltered by `frequency_words.txt` — for watching a whole platform ranking or low-volume feeds:

```yaml
display:
  regions:
    standalone: true
  standalone:
    platforms: ["zhihu", "weibo"]   # platform IDs
    rss_feeds: ["hacker-news"]      # RSS feed IDs
    max_items: 20                   # per source, 0 = unlimited
```

Display and AI analysis are independent: with the section hidden, `ai_analysis.include_standalone: true` still lets AI analyze those full lists — deeper insight without longer pushes.

## 8. Push timing — `schedule` + `config/timeline.yaml`

Pick a preset; no need to edit `timeline.yaml` unless using `custom`:

```yaml
schedule:
  enabled: true
  preset: "morning_evening"
```

| Preset | Behavior |
|---|---|
| `morning_evening` (recommended) | Incremental pushes all day + 19:00–21:00 daily summary |
| `always_on` | 24/7, push whenever new content appears |
| `office_hours` | Weekday three phases (morning briefing → noon update → closing summary), weekends incremental |
| `night_owl` | Afternoon peek + 22:00–01:00 cross-midnight summary |
| `custom` | Define periods, day plans, week mappings in the `custom` section at the bottom of `timeline.yaml` |

Upgrading: v6.0.0 removed `notification.push_window` and `ai_analysis.analysis_window`; old "once a day" maps to `morning_evening`, "working hours" to `office_hours`. GitHub Actions timing drifts ±15 minutes, so keep periods at least 2 hours wide; for precise timing use Docker on your own server.

## 9. Run frequency — cron in `.github/workflows/crawler.yml`

GitHub cron is UTC; Beijing time minus 8 hours is the value to enter. Keep intervals ≥30 minutes (free-tier limits, startup delays make precision illusory anyway).

| Want | Cron | Note |
|---|---|---|
| Every hour (default) | `0 * * * *` | At minute 0 |
| Every 30 minutes | `*/30 * * * *` | |
| Daily 08:00 Beijing | `0 0 * * *` | UTC 00:00 = Beijing 08:00 |
| Beijing 08:00–22:00, every 30 min | `*/30 0-14 * * *` | |
| Beijing 08:00, 14:00, 20:00 | `0 0,6,12 * * *` | |

## 10. Multiple groups/devices — `notification`

Separate multiple addresses with `;` in Secrets/`.env` (never in `config.yaml`, see top). Feishu/DingTalk/WeWork/Bark: chain webhook or Bark URLs (`FEISHU_WEBHOOK_URL=https://hook1...;https://hook2...`, likewise `DINGTALK_WEBHOOK_URL`). Telegram: `TELEGRAM_BOT_TOKEN=tokenA;tokenB` with `TELEGRAM_CHAT_ID=userA;userB`, order must match pairwise. ntfy: topics and tokens both `;`-separated; a topic needing no token leaves an empty slot (`token1;;token3`). Default cap is 3 accounts per platform; raise via `MAX_ACCOUNTS_PER_CHANNEL`.

## 11. Storage and timezone

Docker/local runs save to the project `output/` folder; GitHub Actions environments are destroyed after each run, so Actions needs remote S3-compatible storage (e.g. Cloudflare R2). Add five Secrets: `STORAGE_BACKEND=remote`, `S3_BUCKET_NAME`, `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY`, `S3_ENDPOINT_URL` (R2 signup: [Quick Start](README-EN-detail-features-deployment-channels.md#-quick-start)). Data is kept forever by default; `storage.local.retention_days` and `storage.remote.retention_days` enable auto-cleanup (`30` keeps 30 days, `0` = forever). Wrong push times usually mean timezone: `app.timezone: "Asia/Shanghai"` (default; e.g. `America/Los_Angeles`, `Europe/London`).

## 12. AI analysis and translation

With analysis on, each push gains an insight report: topic summary, opinion direction, cross-platform correlation, potential impact. Enable via Secrets/`.env`: `AI_ANALYSIS_ENABLED=true`, `AI_API_KEY`, optional `AI_MODEL` override of `ai.model`. Providers go through [LiteLLM](https://github.com/BerriAI/litellm) (100+ supported, simpler configuration and error handling than per-provider wiring):

| Provider | `AI_MODEL` | Notes |
|---|---|---|
| DeepSeek (recommended) | `deepseek/deepseek-flash` | Leave `AI_API_BASE` blank for direct access; DeepSeek still accepts the old name `deepseek-v4-flash` ([api-docs.deepseek.com](https://api-docs.deepseek.com/)) |
| OpenAI | `openai/gpt-4o`, `openai/gpt-4o-mini` | |
| Google Gemini | `gemini/gemini-3.5-flash-lite` | Temperature omitted when LiteLLM reports it unsupported |
| OpenAI-compatible gateway | `openai/<gateway-model-id>` | Set `AI_API_BASE` (default: auto) to the gateway base URL, e.g. OneAPI or a local model |

Tuning in the `ai` section of `config/config.yaml`: `temperature` 1.0, `max_tokens` 5000 (`0` omits the limit in LiteLLM calls), `timeout` 120s (process env `AI_TIMEOUT` overrides, but bundled Compose/Actions files do not forward it — set `ai.timeout` there), `num_retries` 1, `fallback_models` [] tried in order after the primary fails. Fallback caveat: on one OpenAI-compatible gateway use the `openai/` prefix for every model; a different provider does not inherit the primary's key, base URL, or custom headers — give it its own credentials in the running process (e.g. `OPENAI_API_KEY`). Leave the list empty if fallback is unneeded.

Translation of foreign RSS (e.g. Hacker News): `ai_translation.enabled: true` with `ai_translation.language: "Chinese"` (or English, Japanese, …). Persona/style: edit `config/ai_analysis_prompt.txt` (and `config/ai_translation_prompt.txt` for translation).

## 13. Scheduled web search (v6.12.0)

Hotlists show what everyone discusses and RSS follows fixed feeds; web search periodically searches the open web for niches (policy, company releases, open-source launches). Results get their own section and are **not** filtered by `frequency_words.txt` or AI filtering. Three steps:

1. **Key.** DeepSeek native Web Search API by default (extensible to additional providers); a configured DeepSeek `AI_API_KEY` is reused automatically. For a separate key set `WEB_SEARCH_API_KEY` (or `DEEPSEEK_API_KEY`) in Secrets/`.env`, or `web_search.providers.deepseek.api_key` in `config.yaml`.
2. **Topics** in `config/search_queries.txt`, blank line between topics (also in the visual config editor). Syntax: `[Topic Name]` display title, `site:domain` restrict, `-site:domain` block, `!word` exclude results, `@N` cap per topic, `~Nd` freshness (`~0d` unlimited); a `[GLOBAL_FILTER]` region and `[SEARCH_TOPICS]` marker are supported. Example file: examples detail file.
3. **Enable** in `config/config.yaml`:

```yaml
web_search:
  enabled: true            # or env WEB_SEARCH_ENABLED=true
  provider: "deepseek"
  query_mode: "direct"     # direct = as written; smart = AI distills long prompts, cached daily
  fetch_count: 20          # wide recall per query (same per-request cost on DeepSeek)
  max_items_per_topic: 8   # display cap after filtering
  min_score: 0.45          # relevance threshold 0-1, higher = stricter
  min_authority: 0         # -1 any, 0 normal, 3 authoritative, 4 official
  freshness_days: 7
  dedup_days: 7            # don't repeat a URL within this window
```

Control which time slots search via `search: true/false` in `config/timeline.yaml`; keep `ai_analysis.include_web_search: true` for automatic Web Search Topic Insights. Disabling `platforms` and `rss` turns TrendRadar into a pure scheduled web-search tracker.

## Detail Files

Open with `muse.read` when the main reference is not enough:

- `README-EN-detail-configuration-keywords.md` — keyword syntax worked examples: basic/`+`/`!`/`@`/global-filter cases, regex pattern table and match tests, alias display, three full groups, broad-to-strict tuning, sorting+cap combined example. Open when writing or debugging `frequency_words.txt`.
- `README-EN-detail-configuration-docker.md` — Docker/MCP command sequences: required directory tree, compose start/update, local build and `arm64`, `manage.py` and web-server commands, report paths, troubleshooting, standalone MCP container (Linux/macOS/PowerShell), MCP auth verification and client JSON. Open when deploying or operating containers.
- `README-EN-detail-configuration-examples.md` — illustrative examples: push modes hour by hour, full sample push message, keyword-vs-platform display and standalone output, editing the Actions cron in the GitHub UI, complete `search_queries.txt`. Open when checking what output should look like.
