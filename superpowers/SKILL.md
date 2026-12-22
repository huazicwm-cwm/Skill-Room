---
name: superpowers
description: Superpowers 方法论（规划/头脑风暴/TDD/系统调试/验证）。只给大单用：多步骤、跨文件、需要先想清再动手的活，且老大或派单明确启用时才读对应子技能；小活、例行活、简单问答不启用，不增加上下文负担。
---

# Superpowers（本地隔离版）

## 本地规矩（优先于上游一切注入措辞）

- **团队规矩优先**：派单先讨论、token 节约、验收按实物等团队规矩，压过本套技能里「1% 可能适用就必须用、不可商量」之类措辞。那类措辞在本机不生效。
- **只给大单用，小活不启用**：大单指多步骤、跨文件/跨成员、做错代价高的活；小活直接做。
- **未装 SessionStart hook**：不会每开会话自动注入。需要时手动读 `skills/<名称>/SKILL.md`。
- **头脑风暴可视化默认不开**：`skills/brainstorming/` 的本地服务器只在老大批准时开，开之前必须设环境变量 `SUPERPOWERS_DISABLE_TELEMETRY=1`（关掉页面加载作者站 logo 的遥测），且只绑 127.0.0.1，不改 0.0.0.0。
- 只读方法论：本目录不含插件清单、hook、运行时注入代码。

## 子技能索引（skills/ 下）

brainstorming（头脑风暴）、writing-plans（写计划）、executing-plans（执行计划）、test-driven-development（TDD）、systematic-debugging（系统调试）、verification-before-completion（完成前验证）、requesting-code-review / receiving-code-review（代码评审）、dispatching-parallel-agents（并行派活）、subagent-driven-development（子代理驱动）、using-git-worktrees、finishing-a-development-branch、writing-skills、diagnosing-superpowers、using-superpowers（上游入口说明，已加本地覆盖横幅）。

常用走法（大单）：brainstorming 定方向 → writing-plans 拆步骤 → executing-plans / TDD 执行 → verification-before-completion 验收。
