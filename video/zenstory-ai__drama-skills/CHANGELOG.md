# 更新日志

本文件记录对公共技能套件的可见改动。格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，
版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)。当前版本 `0.14.1`（2026-12-08，
与根目录 `VERSION` 一致）。

规则分级变化按其对创作者的约束力记录：`structural_invariant` 与 `reviewed_invariant`
的新增或收紧记为 `Changed`（可能阻断既有产物），`craft_default` 与 `taste_option` 记为
`Added`（创作者可自行取舍）。

自 `v0.6.2` 起，小节名采用 Keep a Changelog 的六个英文类别（`Added` / `Changed` /
`Deprecated` / `Removed` / `Fixed` / `Security`），正文仍为中文；`v0.6.1` 及更早的小节
保持原样。

本文件保留每版要点与仍影响既有项目的迁移事项；各版完整明细（Added / Changed /
Deprecated / Removed / Fixed 全文、升级说明与已知缺口）在文末 Detail Files 的存档
文件里。待发布改动写进下面的 `## [Unreleased]`。

## [Unreleased]

## 版本要点

### [0.14.1] - 2026-12-08

新增 HappyWan（含优速版）视频提示词方言：一整场戏一次合成最长 45 秒多镜段落、`图N`
编号、首尾帧与参考素材互斥。开发与剧本先按单集时长估取材范围，原著装不下时把加集、
拉长单集或只改编前段交创作者决定；分集大纲写 `source_chapters`，剧本一场一时一地、
场次密度与集长相称，取材过密退回 develop。投产补内容审核拒绝的排查方法。README
移除过时样片视频。

### [0.14.0] - 2026-12-01

新增 Kling 4.0（含快速版）与 MAGI-2 视频提示词方言；支持在 Google Antigravity 中发现
与安装全部 12 个公共技能。检查器、投产、剪辑、估时与创作台共用同一套文档读法，
读不出的写法直接报错，不再语义猜测或静默改写外发内容。首集须交代全剧前提；补原著
语感锚点、轻喜直球对白与改编包袱核查；剪辑纸面预检 `--plan-only`、分集大纲
`check-map`、原著 `--ignore-preamble`、剪辑单行内定时字幕、单镜对白语速软告警
`VID-05`、MiniMax H3 `prompt_expansion_mode`。成片字幕一律白色。删除旧格式示例
`examples/golden-project/`、`examples/excerpt-chain/` 与 `tools/compact_refs.py`，
示例看 `examples/creator-first/`。迁移事项见下节第 1 条。

### [0.13.0] - 2026-11-22

确立软门禁原则：只有 100% 确定性的机械与安全约束由脚本硬阻断，其余由审稿或软
`WARNING` 把关；阶段规则表只保留阻断级不变量，唯一规则 ID 由 205 条精简至 105 条
（21 条 `structural_invariant` + 84 条 `reviewed_invariant`）。全套技能跨宿主可移植
（去掉宿主专属 `$short-drama-*` 语法）。剪辑新增无 Node/Remotion 的 ffmpeg 降级
出片与外置叠加渲染协议；配乐 `MUSIC-*` 全链路一级支持；创作台、生产、剪辑补软提醒。
CI 加固真实媒体、Windows、Remotion TypeScript 与严格静态类型检查。迁移事项见下节
第 2 条。

### [0.12.1] - 2026-11-16

补齐真实成片反推《剧本.md》：只反推剧本可不切单镜，另有还原全套五份文档的做法；
新增 `BRK-13`–`BRK-16` 台词画面校对工艺。拉片脚本补带标号烧录字幕拼版、时间轴
回挂与代表帧标注。无需迁移既有项目。

### [0.12.0] - 2026-11-15

五份创作文档、参考图 `用途` 枚举与创作台字段统一改为自然中文，旧字段名不再识别
（对照表见下节第 3 条）；回调过严的脚本校验与阶段门禁；`GROUP-*` 多镜合生分组打通
生产批次（`prepare-batch` / `confirm-batch` / `run-batch` 断点续跑 / `status --batch-id`）
到剪辑成片。`project_tool.py configure` 可直接更新项目配置。

### [0.11.2] - 2026-11-07

全套技能指令精简去重：154 份 Markdown 由 20,428 行精简至 8,569 行，完整保留全部
创作规则 ID、阶段契约与可演正反例。无需迁移。

### [0.11.1] - 2026-11-07

原著分析、开发、写作、视觉设定、分镜与提示词的技巧与案例改写成创作者可直接照做的
白话；修原著索引漏楔子与分集地图模板预填装置条款。

### [0.11.0] - 2026-11-06

对标拆解可把一集或连续多集还原成完整套件项目（还原项目放 `输入/对标/<REF-ID>/还原/`，
不进自己的项目）；新增 `subtitles` / `audio` / `shots` 测量子命令。登记对标须多记
允许用途与是否允许上传外部模型，未登记允许上传只做本机测量，还原结果仅自有或已授权
时可作其他技能起点。补地点母版派生、站位距离、H3 方言实测与参考音频锁音色。

### [0.10.2] - 2026-11-03

新增 `short-drama-breakdown` 对标拆解技能（需 ffmpeg）：把标杆剧量成可复算数字，
再同口径量自己的剧本、分镜或成片。写作估时多给 `speech_seconds` / `speech_share`；
漫剧节奏档案按 9 部 App 连播漫剧实测校准，平均镜长起点 3.0 秒改为 2.6 秒、下一集
开头默认不再重放上一集最后一拍。画幅跟着播放面定，未声明先问一次。

### [0.10.1] - 2026-11-02

解决「卡在质检不出片」：连续镜续接段提交不了时问创作者一次并记在项目里；同一张图
只占一个槽位，`用途` 写主要的那件、另一件写进「控制」，旧双槽位须合并。审生成素材
时小瑕疵默认交剪辑，只有缺关键内容且剪辑补不回才重生成。补 Seedance 2.5 逐镜关键帧
与「延长」边界、H3 面部参考、站位锚点须在参考图里看得见等实测写法。

### [0.10.0] - 2026-10-29

打戏按回合拆镜、一次生成切出打击特写再紧剪；群戏台词压在反应上说完。缺参考图时
默认写 `PLAN-...` 挂图计划并照常交付视频提示词，不停下等图。英文台词按词估时。

### [0.9.2] - 2026-10-20

跨文档检查新增 `--partial` 局部核对；多镜容器 `GROUP-...` 有可核对分组写法；时长
约束在定档时提示（`status` 的 `profile_notes`、节奏档案对照模型原生最短时长）。
剪辑渲染切点不再掉音。

### [0.9.1] - 2026-10-20

移除与现行文档矛盾的旧 JSON/JSONL 检查器，结构检查统一用 `creator_markdown_check.py`。
补多镜场次「场景站位」、一镜容量与参考图取舍、首尾帧转场写法；Seedance 2.0 三种
起点互斥与素材上限附实测依据。

### [0.9.0] - 2026-10-15

创作流程统一围绕现行五份 Markdown 文档交接；删除 10 份旧 Markdown 创作模板与
6 份仅供测试的 JSON/JSONL 作者模板，旧版结构化模板、反写与重新派生指令移除。

### [0.8.1] - 2026-09-28

静态漫剧可从关键帧与配音直接剪成成片（`运镜` / `配音` / `环境声`、L-cut / J-cut）；
视频提示词可绑说话角色的 `参考音频`：生产 job 的 binding 须带 `character` 并照抄
源文档 `角色`，adapter 须显式支持 `reference_audio`，音频 `不得控制` 至少写
`台词、语气、情绪`，人物只能登记一条声音参考。混剪音轨统一为首个有声视频的采样率
与声道布局，全静帧默认 48 kHz stereo。

### [0.8.0] - 2026-09-27

新增 Wan 3.0 视频提示词方言；原著先按观众收益排爽点再切集，第 1 集开场即钩子；
分镜逐镜写「运镜」；项目可定节奏档案供剧本、分镜与审查核对（可选，不写不影响
既有项目）。剪辑单新增 `画面文字` 与 `音效` 行、同场景接镜自动匹配亮度；创作台
重做为按阶段分视图。三条审查规则收紧（`STY-07` / `STY-29` / `AST-14`），既有项目
复审可能报出；用过 Remotion 字幕路线的工作区须重新运行一次 `npm install`。

### [0.7.1] - 2026-09-11

补首尾帧、光线、运镜与声音连续性建议并写明适用条件；剪辑支持可选整片颗粒、双向
核对镜头覆盖；收紧近期生成经验的适用范围，不外推为通用默认。

### [0.7.0] - 2026-09-10

新增 `short-drama-edit` 与第六份创作文档《剪辑单.md》（`check` / `render` / `verify`）。
中断的视频任务可取回不必再付一次钱：`audit` 报 `orphaned_provider_job` 时用
`collect` 取回，不要直接重投。Seedance 2.5 条目写 `- 任务类型：reference | edit | extend`。
分镜「来源」引文是认领（`SHT-26`），视频提示词时长须与分镜一致（`VID-01` 收紧），
既有文档不一致会在核对阶段报错。本版新增的承受者镜头规则 `SHT-27` 已于 0.12.0
随规则清理移除。

### [0.6.6] - 2026-09-08

第一次用真实生成核对「模型会怎样」的说法，结论记在 `evaluations/model-behavior-probes.md`。
对白先估时再定镜长：H3 中文自然语速约 4.1 字/秒，5 秒镜约 20 字，超过约 9 字/秒
静默截断且接口不报错；放不下就延长镜头或拆镜。无对白镜声音段改正面写法，既有
《视频提示词.md》用排除句的镜头复审会给 `REVISE`。

### [0.6.5] - 2026-09-04

新增 `PLAN-...` 挂图计划槽位（定位符为 `IMG-...` 或 `SHOT-...`，可与 `REF-...`
混用；不能作为生产输入，投产前须换真实文件改绑 `REF-...`）。分镜每镜「来源」须
解析到剧本真实场景、每场须被认领或写 `- 未拍场次：…（理由：…）`；可复制正文里
四个汉字以上的中文引文须能在上游文档逐字找到。已知缺口：`PLAN-...` 不能直接定位
《视觉设定.md》条目。

### [0.6.4] - 2026-09-02

MiniMax H3 多图参考编号与模式选择写明；分镜首帧提示词可直接投产成图片；会话里
点名的目标模型须落进项目档案。关键帧点名的人物、地点、道具须在该镜「出场设定」
（本版名为「视觉依据」，0.12.0 改名）里对得上；真实参考图 `REF-...` 须声明 `用途`；
未手工指定参考图不再自动降级为
文生视频。修 MiniMax 轮询路径与本地参考图 data URI 投递。

### [0.6.3] - 2026-09-01

新增 Seedance 2.0、Seedance 2.5 与 MiniMax H3 版本化视频提示词方言；视频正文语言
与连续性路由由已接受的模型档案决定，同一连续时空相邻片段默认等上一段实际结果续接。

### [0.6.2] - 2026-08-30

新增 `project_tool.py export` 当前状态快照导出（`asserts_approval` 恒为 `false`，
不声称审查或创作者接受）；创作台可脱离启动 shell 常驻（`--detach` / `--status` /
`--stop` / `--restart`）；目标模型能力档案与 MiniMax H3 adapter。跨镜一致性锁
opt-in，不声明的项目行为不变。

### [0.6.1] - 2026-08-25

生产 job 必须点名 canonical 创作文档条目：`prepare` 要求 `source_entry` 指向
`IMG-*` / `MOTION-*` 并核对正文与参考槽位，漂移即拒绝。创作台支持 Windows 原生；
仓库迁移到 `zenstory-ai` 命名空间，GitHub 自动重定向。

### [0.6.0] - 2026-08-23

破坏性升级：默认创作路径改为 creator-first 五文档（`剧本.md`、`视觉设定.md`、
`分镜.md`、`图片提示词.md`、`视频提示词.md`），创作台原生识别新布局；短剧写作
专项规则改为按叙事机制启用。迁移口径见下节第 4 条。

### [0.5.0] - 2026-08-19

结构化流水线时代的收紧版：覆盖表、交付容器、配音本、章节单位等约束补齐脚本实现，
新增主工作流评估语料。此版的多数命令与字段已被 0.6.0 起的五文档流程取代，仅作历史。

### [0.4.2] - 2026-08-18

提示词占位符改成描述画面本身；产物层手工哈希全部删除（工具自己维护的生命周期状态、
交付包校验和、生产任务指纹保留）；Python 下限降到 3.9；新增机制循环等剧作写法。

### [0.4.1] - 2026-08-17

创作者选择可写回 `short-drama.json`（该命令后于 0.13.0 移除）；关键帧与运动正文
补可渲染 / 可执行自查；上游引用改紧凑写法。

### [0.4.0] - 2026-08-16

十个 Skill 拆成可独立安装的单元；新增 `short-drama-produce`，预览准确 job、取得
创作者明确确认后才通过项目外 adapter 执行生产；项目生命周期与有界续跑简化。

### [0.3.0] - 2026-08-13

新增长篇原著分析、多集整稿断点接入与本地创作台；补输出语言、Look Development、
生产观察校准。`0.3.0-rc.1`（同日）为其发布候选，已被正式版取代，标签保留追溯。

### [0.2.0] - 2026-07-27

处理 0.1.0 已知缺口：可替换实现（`SCR-10`）、角度/机位/焦段词表、巧合与误会
可用条件、配音本模板；三条 `structural_invariant` 补上执行脚本。

### [0.1.0] - 2026-07-26

首个公开版本：八个同级技能、规则四分级（`structural_invariant` /
`reviewed_invariant` / `craft_default` / `taste_option`）、87 条规则、题材卡与
制作形态卡、前提装置层、交付容器分层、独立审查机制。当时的「只交付文本」边界
已被后续生产与剪辑技能取代。

## 既有项目迁移要点

只列升级到当前版仍会卡住既有项目的事项；逐版完整升级说明在存档文件里。

1. **0.14.0 严格读法**：分镜与视频提示词 `时长` 写秒数（`65s`、`5 秒`），未定写
   「待定」，`1分05秒` / `0:05` / `3-5s` 报错；《剪辑单.md》交付规格（目标时长、
   响度、画幅与帧率、颗粒）读不出时 `check` / `render` 报错，不退回默认值；分镜
   `来源` 以场景 ID 开头；`short-drama.json` 语言写 `zh-CN`、`en` 类短码；外文
   剧本只出现一次又用半角 `:` 的说话人须先在场次前写 `人物：` 声明；合生分组
   `输入参考图` 只写真实参考图、「无」或「无（文生视频）」。
2. **0.13.0 命令与模型**：生图与配乐不再有硬编码默认模型，调用 `openai-image` 或
   `minimax-music` 须在 `parameters.model` 或环境变量 `OPENAI_IMAGE_MODEL` /
   `MINIMAX_MUSIC_MODEL` 显式指定；旧台账子命令 `publish` / `accept` / `review` /
   `set-authority` 与 `package --strict-ledger` 已移除，`package` 已弃用（计划
   `v2.0` 移除），改用 `project_tool.py export`（默认生成清单）加
   `project_tool.py verify <输出目录>`；`breakdown_tool.py plan`、`duration_estimate.py --index`、
   `provider_adapters.py --selftest` 已移除，估时直接传剧本路径；`episode-map.jsonl`
   为 12 个扁平核心键。
3. **0.12.0 字段改名**（旧名不再识别，须批量替换后再跑检查）：`时代锚点`→`时代背景`、
   `识别锚点`→`外观特征`、`画面代称`→`提示词名称`、`连续性锁/锁面`→`连戏锁/锁定词`、
   `固定锚点`→`固定陈设`、`唯一动作`→`动作`、`视觉依据`→`出场设定`、
   `冻结关键帧提示词`→`首帧提示词`、`收尾关键帧提示词`→`尾帧提示词`、
   `静态视觉锚点`→`开场画面`、`状态链`→`动作过程`、参考图 `用途` 的 `身份`→`外貌`、
   `地理`→`空间布局`（并新增 `主体`，共十项：`外貌`、`主体`、`造型状态`、
   `空间布局`、`构图`、`尺度`、`效果`、`起始帧`、`结束帧`、`风格`）、
   审查问题单 `修订结果`→`修改要求`、`输入参考图：无（创作者已明确选择文生视频）`→
   `输入参考图：无（文生视频）`。
4. **0.6.0 流程切换**：v0.5 在途项目继续锁定 `v0.5.0`，不要在原项目根目录直接切换
   creator-first，也不要两套产物并排维护；升级时新建项目根目录，逐集人工转移并
   重新确认五份文档，不把旧 JSON/JSONL 自动转换后直接视为已确认；旧结构化产物
   只读保留，回滚回原 v0.5 项目根目录。

[Unreleased]: https://github.com/zenstory-ai/drama-skills/compare/v0.14.1...HEAD
[0.14.1]: https://github.com/zenstory-ai/drama-skills/compare/v0.14.0...v0.14.1
[0.14.0]: https://github.com/zenstory-ai/drama-skills/compare/v0.13.0...v0.14.0
[0.13.0]: https://github.com/zenstory-ai/drama-skills/compare/v0.12.1...v0.13.0
[0.12.1]: https://github.com/zenstory-ai/drama-skills/compare/v0.12.0...v0.12.1
[0.12.0]: https://github.com/zenstory-ai/drama-skills/compare/v0.11.2...v0.12.0
[0.11.2]: https://github.com/zenstory-ai/drama-skills/compare/v0.11.1...v0.11.1
[0.11.1]: https://github.com/zenstory-ai/drama-skills/compare/v0.11.0...v0.11.0
[0.11.0]: https://github.com/zenstory-ai/drama-skills/compare/v0.10.2...v0.11.0
[0.10.2]: https://github.com/zenstory-ai/drama-skills/compare/v0.10.1...v0.10.1
[0.10.1]: https://github.com/zenstory-ai/drama-skills/compare/v0.10.0...v0.10.1
[0.10.0]: https://github.com/zenstory-ai/drama-skills/compare/v0.9.2...v0.10.0
[0.9.2]: https://github.com/zenstory-ai/drama-skills/compare/v0.9.1...v0.9.2
[0.9.1]: https://github.com/zenstory-ai/drama-skills/compare/v0.9.0...v0.9.1
[0.9.0]: https://github.com/zenstory-ai/drama-skills/compare/v0.8.1...v0.9.0
[0.8.1]: https://github.com/zenstory-ai/drama-skills/compare/v0.8.0...v0.8.1
[0.8.0]: https://github.com/zenstory-ai/drama-skills/compare/v0.7.1...v0.8.0
[0.7.1]: https://github.com/zenstory-ai/drama-skills/compare/v0.7.0...v0.7.1
[0.7.0]: https://github.com/zenstory-ai/drama-skills/compare/v0.6.6...v0.7.0
[0.6.6]: https://github.com/zenstory-ai/drama-skills/compare/v0.6.5...v0.6.6
[0.6.5]: https://github.com/zenstory-ai/drama-skills/compare/v0.6.4...v0.6.5
[0.6.4]: https://github.com/zenstory-ai/drama-skills/compare/v0.6.3...v0.6.4
[0.6.3]: https://github.com/zenstory-ai/drama-skills/compare/v0.6.2...v0.6.3
[0.6.2]: https://github.com/zenstory-ai/drama-skills/compare/v0.6.1...v0.6.2
[0.6.1]: https://github.com/zenstory-ai/drama-skills/compare/v0.6.0...v0.6.1
[0.6.0]: https://github.com/zenstory-ai/drama-skills/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/zenstory-ai/drama-skills/compare/v0.4.2...v0.5.0
[0.4.2]: https://github.com/zenstory-ai/drama-skills/compare/v0.4.1...v0.4.2
[0.4.1]: https://github.com/zenstory-ai/drama-skills/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/zenstory-ai/drama-skills/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/zenstory-ai/drama-skills/compare/v0.2.0...v0.3.0
[0.3.0-rc.1]: https://github.com/zenstory-ai/drama-skills/compare/v0.2.0...v0.3.0-rc.1
[0.2.0]: https://github.com/zenstory-ai/drama-skills/releases/tag/v0.2.0
[0.1.0]: https://github.com/zenstory-ai/drama-skills/releases/tag/v0.1.0

## Detail Files

各版完整明细存档在仓库同级的 `~/workspace/custom-skills/video/` 下。查某版的全部
条目、升级原文或已知缺口时，用 `muse.read` 打开对应文件：

- `../zenstory-drama-skills-changelog-0-14-1-to-0-12-0.md`：0.14.1 至 0.12.0 原文小节。
- `../zenstory-drama-skills-changelog-0-11-2-to-0-7-1.md`：0.11.2 至 0.7.1 原文小节。
- `../zenstory-drama-skills-changelog-0-7-0-to-0-6-0.md`：0.7.0 至 0.6.0 原文小节。
- `../zenstory-drama-skills-changelog-0-5-0-to-0-4-0.md`：0.5.0 至 0.4.0 原文小节。
- `../zenstory-drama-skills-changelog-0-3-0-to-0-1-0.md`：0.3.0（含 rc.1）至 0.1.0 原文小节。
