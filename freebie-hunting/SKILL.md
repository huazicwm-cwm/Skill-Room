---
name: freebie-hunting
description: 薅羊毛技能（咱们定制版，2026-12-28 老大批准试点）。查 AI 免费额度/体验卡/免费 API 时用：数据源接最新维护的开源清单与国内实测汇总，筛子写死咱们条件（成都、免绑卡、非学生非风投门槛、能喂 Codex/W/M/agy 干活），推荐前当天实测入口与免费档还在。每日羊毛扫描（cron daily-freebie-scan，M 检索国内）跑本技能。
---

# 薅羊毛（咱们定制版）

## 咱们的筛子（不符合直接剔除，注明理由一句）
- 免绑卡：要绑信用卡/美元卡才给的免费等于没有，剔除。
- 资格咱们够得着：学生、开源维护者、风投投资组合、海外限定，剔除。
- 能喂干活工具：额度能在 Codex、WorkBuddy（W/M）、agy、Claude Code 等官方支持工具里用，或是标准 API 能接脚本；只能在网页聊天里用的降级标注。
- 国内可用：国内直连优先；要特殊网络的标注，不直接剔除。
- 只收官方免费额度/试用/签到，不收灰色渠道、不收二手转卖。

## 数据源（按新鲜度排序，用前先看最近更新日期）
国际：
- awesome-free-ai-coding（351 星，每周两次探活）：https://raw.githubusercontent.com/mvalentsev/awesome-free-ai-coding/main/index.json
- awesome-freellm-apis（7084 星，每天同步）：https://github.com/open-free-llm-api/awesome-freellm-apis
- Perq（每条带核实时间，查新增/下架）：https://perq.sh/api/search?q=<need> ，recently_changed 看变化
- free-llm-intel（每日核对官方额度）：https://github.com/rockbenben/free-llm-intel
国内：
- free-ai-credits-cn（每日核验，带官方链接）：https://github.com/bb0052/free-ai-credits-cn
- AI薅羊毛实测汇总（42 行逐行核对）：https://blog.8ooc.cn/posts/cheap-api-price-summary/
- M 每日检索国内官方渠道（智谱、百炼、腾讯云、Kimi、支付宝 AI福利社等）

## 铁律（2026-12-28 智谱卡教训）
- 盘点文章和搜索摘要只能当线索。推荐老大去领之前，必须当天实测入口还在、免费档还在；核实不了明说「未实测库存，可能已领完」。
- 每条报：活动、额度、资格、截止日期、官方原文链接、实测状态。没链接不合格。
- 藏起来的门槛要挖出来：绑卡、请求次数上限、积分抵扣规则、到期自动扣费，报之前查清。
- 老大点头才领，不擅自注册账号、不绑卡、不付款。Key 进保险库，不经聊天明文。

## 已知免费主力（2026-12-28 核，过期重查）
- Gemini Flash-Lite：每天约 500 次（咱们已在用，gemini-api-cli）。
- Groq 免费档：每模型每天 20 万 token，但每天最多 100 次请求（12 月中旬砍的），免绑卡，短任务替补。
- 智谱 GLM Flash、硅基流动 0 元模型、OpenRouter :free 模型、Cloudflare Workers AI 每天 1 万 Neurons：长期免费档。
- 腾讯 TokenHub 每模型 100 万 token：领取至 2026-12-31，时效紧。
