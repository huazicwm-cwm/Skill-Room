---
name: freebie-hunting
description: 薅羊毛技能（咱们定制版，2026-12-28 老大批准试点，2026-12-31 老大改宽口径）。查 AI 免费额度/体验卡/免费 API 时用：先广搜多路数据源，不用绑卡、学生/开源/风投资格、海外限定、能否喂干活工具、网页聊天、国内直连这些因素预先剔除，只在收进来后逐条打标签供老大判断；推荐前当天实测入口与免费档还在。每日羊毛扫描（cron daily-freebie-scan，M 检索国内）跑本技能。
---

# 薅羊毛（咱们定制版）

## 口径（2026-12-31 老大定：先广搜，不预先限制）
- 以下因素不再作为搜索前的剔除条件，只在收进来后逐条打标签：要不要绑信用卡/美元卡；要不要学生、开源维护者、风投资格；是不是海外限定；额度能不能喂 Codex、WorkBuddy（W/M）、agy、Claude Code 或标准 API 接脚本；是不是只能网页聊天用；国内能不能直连、要不要特殊网络。
- 汇报时把标签写清，领不领由老大看全景后拍板，不替他先砍掉。
- 灰色渠道、二手转卖也不预先剔除，同样收进来打标签（2026-12-31 老大定）：标明渠道性质、来源、风险点，领不领、碰不碰由老大看全景后拍板。标签必须写清，不许把灰色渠道包装成官方免费。

## 数据源（按新鲜度排序，用前先看最近更新日期）
国际：
- awesome-free-ai-coding（351 星，每周两次探活）：https://raw.githubusercontent.com/mvalentsev/awesome-free-ai-coding/main/index.json
- awesome-freellm-apis（7084 星，每天同步）：https://github.com/open-free-llm-api/awesome-freellm-apis
- Perq（每条带核实时间，查新增/下架）：https://perq.sh/api/search?q=<need> ，recently_changed 看变化
- free-llm-intel（每日核对官方额度）：https://github.com/rockbenben/free-llm-intel
国内：
- free-ai-credits-cn（每日核验，带官方链接）：https://github.com/bb0052/free-ai-credits-cn
- AI薅羊毛实测汇总（42 行逐行核对）：https://blog.8ooc.cn/posts/cheap-api-price-summary/
- VPS录免费AI额度汇总（2026-12-24 更新，含学生、云赠金、编程助手等宽口径）：https://vpslu.com/yangmao/free-ai-credits-roundup.html
- M 每日检索国内官方渠道（智谱、百炼、腾讯云、Kimi、支付宝 AI福利社等）

扩路（2026-12-31 加，不只盯上面几份清单）：
- GitHub 新清单与周报：awesome-free-ai 周报、free-llm-api-keys、free-llm-api-deals、free-ai-api-directory 等，搜 free AI credits / free LLM API 看最近更新的仓库。
- 官方发布路：各模型与云厂商的定价页、活动页、博客、创业者/学生/开源计划页，新模型发布常带限免。
- 社区线报路：X、Reddit、Product Hunt、V2EX、linux.do 等搜 free credits / 限时免费 / 新客礼，只当线索，回官方页核实。
- 工具内限免路：W/M 模型列表、Codex、Cursor、Windsurf 等工具里的限时免费模型与额度，记结束时间。
- 云与平台赠金路：AWS、谷歌云、Azure、火山、百度千帆、七牛、SCNet 等新客赠金与活动页。

## 铁律（2026-12-28 智谱卡教训）
- 盘点文章和搜索摘要只能当线索。推荐老大去领之前，必须当天实测入口还在、免费档还在；核实不了明说「未实测库存，可能已领完」。
- 每条报：活动、额度、资格、截止日期、来源链接（官方的给官方原文，灰色/二手给出处原帖）、渠道标签、实测状态。没链接不合格。
- 藏起来的门槛要挖出来：绑卡、请求次数上限、积分抵扣规则、到期自动扣费，报之前查清。
- 老大点头才领，不擅自注册账号、不绑卡、不付款。Key 进保险库，不经聊天明文。

## 已知免费主力（2026-12-28 核，过期重查）
- Gemini Flash-Lite：每天约 500 次（咱们已在用，gemini-api-cli）。
- Groq 免费档：每模型每天 20 万 token，但每天最多 100 次请求（12 月中旬砍的），免绑卡，短任务替补。
- 智谱 GLM Flash、硅基流动 0 元模型、OpenRouter :free 模型、Cloudflare Workers AI 每天 1 万 Neurons：长期免费档。
- 腾讯 TokenHub 每模型 100 万 token：领取至 2026-12-31，时效紧。
