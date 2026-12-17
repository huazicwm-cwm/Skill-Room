# zenstory-ai/drama-skills 更新日志存档（0.14.1 至 0.12.0）

本文件存 `zenstory-ai__drama-skills/CHANGELOG.md` 对应版本小节的原文。查某版的完整 Added / Changed / Deprecated / Removed / Fixed 明细、升级说明与已知缺口时读本文件；当前版本与迁移要点看主文件。文内相对链接以仓库根目录 `zenstory-ai__drama-skills/` 为基准。

## [0.14.1] - 2026-12-08

本版新增 HappyWan（含优速版）视频提示词方言，一整场戏可一次合成最长 45 秒的多镜段落；开发与剧本阶段改为先按篇幅定取材范围，原著装不下时交创作者决定加集、拉长单集或只改编前段。

### Added

- `short-drama-video-prompts` 新增 HappyWan（含优速版）视频提示词方言：45 秒整场多镜合生、`图N` 编号、首尾帧与参考素材互斥。
- `short-drama-produce` 补充生成被内容审核拒绝时的排查方法，拆镜重提照常确认；`short-drama-develop` 写明改编项目分集大纲的 `source_chapters` 字段。
- `short-drama-develop` 排分集前先按单集时长估取材范围，装不下时把加集、拉长单集或只改编前段交给创作者；`short-drama-write` 补充一场一时一地、场次密度要与集长相称，取材过密时退回 develop。

### Removed

- README 移除已过时的样片视频。

## [0.14.0] - 2026-12-01

本版新增 Kling 4.0（含快速版）与 MAGI-2 视频提示词方言，支持在 Google Antigravity 中发现与安装技能；检查器、投产、剪辑、估时与创作台改为共用同一套文档读法（参考声明、时间区间、交付规格、剧本对白等收进共享实现），读不出的写法直接报出，语义猜测不再阻断创作或静默改写外发给生成接口的内容；同时删除旧格式示例与退役测试。

*升级*：以下写法以前会被猜着读，现在直接报错，升级前请检查既有草稿：

1. **时长**：分镜与视频提示词的 `时长` 写秒数（`65s`、`5 秒`），`1分05秒`、`0:05`、`3-5s` 报格式错误；还没定写「待定」。
2. **交付规格**：《剪辑单.md》的成片目标时长、响度、画幅与帧率、颗粒读不出来时 `check` / `render` 报错，不再退回默认值。
3. **分镜 `来源`**：以场景 ID 开头（`EP001-SC002（…）`），不以场景 ID 开头的报错。
4. **语言标签**：`short-drama.json` 的语言写 `zh-CN`、`en` 这类短码。
5. **外文剧本说话人**：只出现一次、又用半角 `:` 的说话人，在场次前写 `人物：` 声明后才算台词。
6. **合生分组输入参考图**：只写真实参考图、「无」或「无（文生视频）」。

### Added

- 首集交代全剧前提（`short-drama-develop`、`short-drama-novel-analyze`、`short-drama-write`、`short-drama-review`）：第一集要让没读过原著的观众看懂主角是谁、从哪来、凭什么能做到、为何非做不可；改编时写「压缩」须写明用什么保住（一句 `[VO]`、短闪回、物证或字卡），主角穿越、重生这类来历不再当设定百科删掉；剧本补写新人物首次出场的身份交代与压缩后的换场衔接，审查增加对应抽查。
- 视频提示词的台词时长估算（`short-drama-video-prompts`）补充 MiniMax H3 首帧与首尾帧模式开口偏晚的提示：台词接近占满镜长时，按台词、镜长与模式判断是否加长镜长、精简台词或拆镜，生成后回听句尾。
- 分镜首帧写法（`short-drama-storyboard`）：机位大换朝向时按画面从左到右写出看得见的固定陈设，并点名画外的陈设；实测摘要见 [模型行为观察摘要](evaluations/model-behavior-probes.md)。
- 新增 Kling 4.0（含快速版）与 MAGI-2 视频提示词方言（`short-drama-video-prompts`，`target_video_model: kling-4.0` / `magi-2`），含推荐配置、输入模式与上限、素材点名、多镜时间轴与对白写法；实测摘要见 [模型行为观察摘要](evaluations/model-behavior-probes.md)。
- 宿主适配（Google Antigravity）：新增 `.agents/skills.json` 供 Antigravity（CLI `agy`、IDE、App）在仓库工作区内自动发现全部 12 个公共技能，在中英文 README、贡献指南、设计文档与创作指南中补齐 Antigravity 全局（`~/.gemini/config/skills/`）与项目级（`.agents/skills/`）安装方式及 `/short-drama*` 调用写法，并补充安装布局与配置发现回归测试。
- 原著语感锚点、轻喜直球对白与改编包袱核查工艺（`short-drama-novel-analyze`、`short-drama-develop`、`short-drama-write`、`short-drama-review`）：新增 `craft_default` 工艺指导——原著拆解在单章提取与 `rhythm-and-emotion.md` 中沉淀「原著语感与高光包袱锚点」（严守不整段照抄原文）；改编策略补充回查原著语感节奏与「保包袱完整优先于保事件数量」；对白与剧本工艺新增网文轻喜与直球爽剧短回合交锋写法，明确动作段短促分拍且不把未说出口的内心独白混进普通动作行；审稿清单新增改编语感与包袱完整性 `craft_default` 抽查项（不改阻断级规则表）。
- 剪辑纸面预检、分集大纲校验与原著忽略前置说明（`short-drama-edit`、`short-drama-develop`、`short-drama-novel-analyze`）：
  - `edit_tool.py check` 新增 `--plan-only` 纸面预检模式：在音视频素材生成前先审《剪辑单.md》，全部确定性文档与路径安全错误（含越界与符号链接）仍硬阻断，仅将尚未生成的本地缺失素材降级为软 `提醒` 并在 `未测` 中如实标注；标准 `check` 与 `render` 不受影响。
  - `episode_intake.py` 新增 `check-map <episode-map.jsonl> [--novel-index <_index.json>]` 子命令：确定性校验 JSONL 语法、规范唯一且递增的 `episode_id`、12 个核心键及未填占位符，并对跳集、空值及可选原著章节区间映射输出软提醒。
  - `novel_index.py` 的 `index` 与 `verify` 新增 `--ignore-preamble`：在不修改只读原著的前提下跳过超过 500 字的网文前置元数据/说明块（并在 `_index.json` 持久化 `preamble_ignored: true` 供后续 `verify` 放行，默认仍硬拦截以防误漏楔子正文）。
- 剪辑单行内定时字幕（`short-drama-edit`）：无编号 `- 字幕：<起>-<止> <台词>` 支持单句行内定时（含冒号入加粗写法），起止两端都写小数（`0.20-1.50`）；台词本身以 `3-5` 这类区间开头时按台词处理，`check` 另给提醒；与 `- 字幕时间：` 冲突混用时拦截。
- 单镜对白语速软告警与配置说明对齐（`short-drama`、`short-drama-develop`）：`creator_markdown_check.py` 在 `short-drama.json` 显式声明 `format.pacing` 发声语速时，按单镜可复制视频提示词折算发声时长，超出镜长 1.35 倍时输出 `WARNING` 软提醒（`VID-05`，不升级为硬阻断）；`short-drama/SKILL.md` 与 `creative-brief.md` 同步补齐中文提示词与混合语速配置示例及各视频模型原生时长区间说明。
- 内置 MiniMax H3 投产（`short-drama-produce`）可在任务参数里传 `prompt_expansion_mode`（`disabled` / `balanced` / `quality`，仅 `MiniMax-H3-Max` 与 `MiniMax-H3-Max-Turbo`），需要逐字保留台词时传 `disabled`。

### Changed

- 成片字幕一律白色（`short-drama-edit`）：不再按说话人把旁白、系统音染成青色，`（重点：…）` 标记的词也不再标黄；图文叠加层仍会把重点词放大弹出。
- 跨文档检查（`short-drama`）：`视觉设定.md` 里只有一个字符的提示词名称改为提醒，不再阻断；`时长` 写成 `1分05秒`、`0:05`、`3-5s` 这类带数字却不是秒数的写法时报出格式错误（写成 `65s`，待定写「待定」），不再取第一个数字去比对。
- 剪辑单交付规格读不出来时直接报错（`short-drama-edit`）：目标时长认秒数、`1分30秒` 或 `1:30`，响度须在 −70 到 −5 LUFS，帧率可写 `fps` 或 `帧`，颗粒只认数字或「无」；以前会只取第一个数字或退回默认值。
- 分镜 `来源`（`short-drama`、`short-drama-edit`）：只把字段开头的场景 ID（多个用 `、` 连写）当作来源，跨文档检查、创作台与剪辑读法一致；说明里提到的其他场景不再算作来源，也不再造成漏报或「合生分组不能跨场次」误报。不以场景 ID 开头的 `来源` 报错。
- 项目配置（`short-drama`）：语言标签须是 `zh-CN`、`en` 这类 BCP 47 短码，不再接受 `Chinese`、`Mandarin` 这类语言名称。
- 合生分组的 `输入参考图`（`short-drama`）：与逐镜条目同一规则，只能绑定真实参考图或写「无」「无（文生视频）」；`无（由分镜承接）` 这类备注报错，投产同样拒收。

### Removed

- 删除旧格式示例 `examples/golden-project/`、`examples/excerpt-chain/` 与迁移工具 `tools/compact_refs.py`；它们只服务已退役的 JSON 检查器或使用早期字段名，现行五文档工作流不使用，示例请看 `examples/creator-first/`。

### Fixed

- 剧本里把 `[VO]`、`[OS]` 写在说话者后面（如 `系统音[VO]：…`）时，估时与跨文档检查会提醒改成行首写法，不再悄悄当成动作段（`short-drama-write`、`short-drama`）。
- 剧本对白在估时、跨文档检查与创作台里按同一套规则读取（`short-drama-write`、`short-drama`、`short-drama-edit`）：未声明、只出现一次的说话人后接半角 `:`、已声明人物表时的「第二格：……」以及网址开头的行，不再被检查器和创作台当成台词。
- 剧本里用三个反引号围起的代码块是示例，不是剧本正文：创作台不再因围栏里的 `## 示例` 报场次标题错误，以三个反引号开头的行内代码也不再被当成围栏吞掉后文（`short-drama`、`short-drama-write`）。
- Seedance 2.5 方言更正参考素材上限：单次最多 30 张图、10 段视频、10 段音频（Flash 为 10 / 5 / 5），原写的 9 张图已过时。
- 跨文档检查与创作台（`short-drama`）：条目标题 `·` 两侧可不留空格，ID 紧贴标题文字、字段名带括注时直接指出那一行；`无(文生视频)`、`无(待补参考图…)` 的半角括号与全角同样可读，仍有待补参考图的合生分组不进复制队列。
- 创作台（`short-drama`）：审查结论只按 `PASS`、`REVISE` 等取值判定，表外的句子显示为待确认，不再把「不可以继续」读成通过；「台词」标记只看剪辑单字幕；剪辑单的时间、交付规格与行内定时字幕按剪辑工具的同一套写法显示（`1分30秒`、`−14 LUFS`、`30帧`），写错的值留空而不是退回原文。
- 无素材记号的生成接口不再因为正文里出现「图1」「构图1/3」而省掉参考约束（`short-drama-produce`）；供应商报错里带网址、绝对路径（含盘符与共享路径）或密钥的内容不显示，`9/16`、`HTTP/1.1` 这类普通斜杠照常显示，投产与适配器用同一条规则。
- 字幕与画面文字的出处核对按 Unicode 类别忽略标点（含台词里的 `～`），`你真的要走?` 与 `你**真的**要走？` 都能对上剧本，只有 `✓` 或表情的画面文字照常比对；时间区间认 `～`、`—` 等输入法写法，`1..5` 不再导致崩溃；说话人「系统管理员」不再被当成系统音色，俄文等分词文字按词换行，泰文等不分词文字仍按字切，任何一行都不超过行宽（`short-drama-edit`）。
- 参考声明的标点两种宽度都认，`·` 前后空格随意，控制范围的值可以带括注（`脸型(不含妆容)`），跨文档检查与投产接受同一批写法；投产写错时指出缺的是哪一段，条目标题 `·` 前不留空格也能读到；参考音频的 `用途` 在投产也须是 `音色`，写错时指向出错的那一条（`short-drama`、`short-drama-produce`）。
- 交付规格（`short-drama-edit`、`short-drama`）：`dBTP上限`、`LUFS响度` 这类单位后紧接汉字、`-16 ± 1 LUFS`、`颗粒：无（…）`、`字幕：无（默片）`、`1080X1920`、`约 1:30` 都按原意读取，宽高与帧率须大于 0。
- 估时在没有 `人物：` 时把猜到的说话人列在 `auto_discovered_speakers`，`人物：` 只按列表分隔符拆分（`short-drama-write`）；对标拆解的集号认中文数字（含 `一〇五`），只从文件名数字猜出的集号会在 `warnings` 里列出（`short-drama-breakdown`）。
- 分集大纲的原著章节引用认中文数字（含 `一〇五`）、`ch-001 to ch-005` 与 `999章`，不再把「2024年版」算成章节（`short-drama-develop`）；原著索引不再把 `第三集团军已经到了。` 这类正文切成章节（`short-drama-novel-analyze`）。
- 原著索引（`short-drama-novel-analyze`）：Windows 换行（CRLF）的原著也能识别无标题的 `Chapter N` 章节。
- MiniMax H3 方言更正 H3-Max 与 H3-Max-Turbo 的能力：两者同样支持参考模式（`full-reference`），并补充默认开启的提示词扩写参数 `prompt_expansion_mode`。
- 外文借词估时丢字段与画面文字未计价标签口径不一致（`short-drama-write`）：修复 `duration_estimate.py` 在中文剧本夹带少量外文借词且仅声明 `spoken_characters_per_second` 时整项丢弃 `speech_seconds` / `speech_share` 的问题（现照常输出已计价发声时长并标记 `speech_partial: true`，同时保留 `untimed_speech` 提醒）；修复已声明 `on_screen_text_characters_per_second` 时 `counts.untimed_tag_lines` 仍残留 `画面文字`、与 `untimed.tag_lines` 口径不一致的问题。
- 创作台近景占比统计（`short-drama`）：`creator_views.py` 计入中文复合过渡景别（如 `中景缓推至近景`、`中景推至特写`、`全景推进至手部细节`）及英文近景/特写表达，近景占比不再偏低。

## [0.13.0] - 2026-11-22

本版围绕四条主线升级全套技能：确立**软门禁原则**并对阶段规则表做分层瘦身（阶段规则表仅保留阻断级不变量，唯一规则 ID 由 205 条精简至 105 条）；完成全部公开与维护者技能的**跨宿主可移植性治理与随包脚本精简**；升级**生产、剪辑、成片配乐（`MUSIC-*`）与本地创作台**链路（补齐无 Node/Remotion 降级出片、外置叠加渲染协议与配乐全链路支持）；并加固 **CI 真实媒体、Windows、Remotion TypeScript 与严格静态类型检查**门禁。

*升级*：既有项目与自动化脚本升级到 `v0.13.0` 前，请按以下清单完成迁移：

1. **显式指定生图与配乐模型**：`provider_adapters.py` 已移除 `gpt-image-2` 与 `music-3.0` 硬编码默认模型；调用 `openai-image`（含兼容别名 `gpt-image-2`）或 `minimax-music` 时，须在 `parameters.model` 或环境变量 `OPENAI_IMAGE_MODEL` / `MINIMAX_MUSIC_MODEL` 中显式指定模型名（缺失会在请求前安全拦截，不消耗确认回执）。
2. **改用 `export` + `verify` 替代旧台账与 `package` 命令**：`project_tool.py` 已移除旧 v0.5 台账子命令（`publish` / `accept` / `review` / `set-authority`）与 `package --strict-ledger`；`package` 现已弃用（计划 `v2.0` 移除），请改用 `project_tool.py export <项目目录> --out <输出目录> --manifest`（`--manifest` 默认开启）搭配 `project_tool.py verify <输出目录>`。
3. **更新拉片、估时与适配器脚本调用**：`breakdown_tool.py` 已移除 `plan` 子命令与跨集重放启发式统计字段（`reprise` / `reprise_pairs`）；`short-drama-write` 已移走 `screenplay_index.py`（迁至 `tests/legacy/`）并移除 `duration_estimate.py --index`，请改为直接传剧本路径（`duration_estimate.py <剧本.md>` 或 `--script <剧本.md>`）做内存解析；`provider_adapters.py --selftest` 亦已移除。
4. **更新旧自检脚本与故事开发参考路径**：技能目录内 7 份自带 `selftest.py` 与 `fixture_adapter.py` 已移除或迁至 `tests/`；`short-drama-develop` 原四份核心参考（`story-craft.md`、`serial-character-and-memory.md`、`episode-design.md`、`reveal-reversal-payoff.md`）已合并为 `story-and-character-craft.md` 与 `episode-architecture.md`，`episode-map.jsonl` 精简为 12 个扁平核心键。

### Added

- 剪辑无 Node/Remotion 降级路径与外置叠加渲染协议（`short-drama-edit`）：`edit_tool.py render` 新增 `--screen-text-mode auto|remotion|ffmpeg|off`（默认 `auto`），在未安装 Node/Remotion 且全片仅含普通 `字卡` 时自动回退到 `ffmpeg` ASS 烧录并给出提醒，支持 `ffmpeg` 强制纯字卡直出与 `off` 跳过画面文字叠层继续烧录字幕成片；同时新增 `--overlay-renderer <cmd>`，允许将 `叠层.props.json` 交由外部渲染器生成透明叠层视频。
- 配乐条目（`MUSIC-*`）全链路一级支持（`short-drama`、`short-drama-produce`）：规范 `## MUSIC-... · <名称>` 配乐条目格式，打通 `creator_markdown_check.py`、`creator_views.py`、`production_tool.py` 与本地创作台——支持 `source_entry: "MUSIC-..."` 条目级提取与哈希（避免视频镜头改动令配乐任务失效），并在创作台「提示词 / 视频」页签独立分组展示配乐卡片，支持逐条复制与 `⌘K` 搜索高亮定位。
- 软门禁非阻断提醒与单集起稿脚手架（`short-drama`、`short-drama-produce`、`short-drama-edit`、`short-drama-develop`、`short-drama-breakdown`）：
  - `creator_markdown_check.py` 区分硬阻断（`ERROR:`，非零退出）与软提醒（`WARNING:`，退出 `0`），将跨语种缺省 `提示词名称` 转为软提醒；`production_tool.py`、`edit_tool.py`、`breakdown_tool.py` 与 `episode_intake.py` 同步新增面向覆盖输出、未钉死外部适配器、字幕拥挤/响度偏差、重复集号与未映射区间的非阻断提醒。
  - `project_tool.py` 新增 `scaffold-episode` 单集骨架初始化与缺口巡检命令，为 `configure` 补齐 `--json-file` / `@<path>` 跨平台 JSON 传参，为 `export` 默认生成清单（`--manifest` / `--no-manifest`）并支持 `verify <dir>` 直接校验导出目录。
- 英文原著/分集标题识别、独立格式规范与轻量快速路径：
  - `novel_index.py` 支持英文 `Chapter`、英文数词及罗马数字章节标题；`episode_intake.py` 支持 `Episode N` 等英文分集标题。
  - 为 `short-drama-storyboard`、`short-drama-video-prompts`、`short-drama-edit` 与 `short-drama-image-prompts` 拆分独立 `references/format-spec.md` 格式规范。
  - `short-drama-novel-analyze`、`short-drama-image-prompts`、`short-drama-storyboard`、`short-drama-breakdown` 新增单场/单片段轻量快速路径，并在 `short-drama-novel-analyze`、`short-drama-develop`、`short-drama-write` 补齐无 shell 环境回退指引。
- 构建期共享辅助同步与规则全量覆盖门禁（仓库工具链与测试）：新增 `src/_shared/cn_num.py` 与 `tools/sync_shared.py`（`--write` / `--check`），在保持各技能运行时零跨目录依赖的前提下统一维护 `chinese_to_int`；在 `tests/test_cross_parser_parity.py` 永久校验 `short-drama-review/references/` 对全部 100 条上游阻断级规则的 100% 覆盖与分级一致。

### Changed

- 软门禁原则、阶段规则分层瘦身与参考文档合并（10 份 `stage-contract.md`、`short-drama-review`、`short-drama-develop`）：
  - 确立脚本软门禁原则：仅 100% 确定性的机械与安全约束归为脚本硬阻断（`structural_invariant`），其余依赖语义与上下文判断的底线归为 `reviewed_invariant`（由审稿把关或脚本输出软 `WARNING` 提醒）。
  - 10 份 `stage-contract.md` 规则表仅保留阻断级不变量，唯一规则 ID 从 205 条精简至 105 条（21 条 `structural_invariant` + 84 条 `reviewed_invariant`）；全部 `craft_default` 与 `taste_option` 下沉回各阶段工艺参考的自然语言指导。
  - 拆分新增 `SCR-25`、`VID-29`，将 `AST-10`、`VID-24` 及 7 条语义混合规则（`AST-13`、`IMG-13`、`SHT-16`、`SHT-26`、`VID-04`、`VID-25`、`CON-07`）重定级为 `reviewed_invariant`，并将 `VID-03`、`VID-27` 收窄为纯确定性脚本校验；同步更新全部审查 rubric。
  - 合并 `short-drama-develop` 原四份高重叠参考文档为 `story-and-character-craft.md` 与 `episode-architecture.md`（精简 53.4%），并将 `episode-map.jsonl` 模板从 45 个嵌套键精简为 12 个扁平核心键。
- 全套技能跨宿主可移植性与全仓文档去漂移（全部 12 个公开技能、维护者技能与仓库文档）：
  - 清理所有 `SKILL.md`（含 YAML `description`）与 `references/*.md` 中的宿主专属 `$short-drama-*` 语法，统一采用宿主中立技能名、带引号 `"<SKILL_DIR>/scripts/..."` 路径占位符与跨平台 Python 3.9+ 说明；重写 13 份互斥且精炼的技能触发描述并同步全部 12 份 `agents/openai.yaml`。
  - 清理根目录文档（`AGENTS.md`/`CONTRIBUTING.md`/`DESIGN.md`/`README*.md`）、`docs/*`、`evaluations/README.md`、决策笔记与各技能参考中的过时脚本/规则引用、旧字段漂移与生硬直译；在 `README.md` 与 `README_EN.md` 如实说明语言无关创作指导层与标准中文自动化脚本层边界；修正 `.clawhub/publish.json` 循环依赖、纯文档技能冗余 Python 依赖并补齐 `short-drama-edit` 可选 Remotion 依赖。
- 确定性脚本瘦身、适配器能力解耦与去模型硬编码（`short-drama`、`short-drama-write`、`short-drama-produce`、`short-drama-novel-analyze`）：
  - `creator_markdown_check.py` 剥离否定词、对白引文归属与正文语义锁词等 NLP 启发式正则，专注确定性结构、ID 引用、路径与算术校验；`duration_estimate.py` 内联内存剧本解析器并移除启发式动词黑名单与旧字节偏移行表脚手架。
  - `production_tool.py` 优先按适配器显式 `reference_roles` / `audio_capable` 声明判定能力，不再绑定文件名；`provider_adapters.py` 彻底移除 `gpt-image-2` 与 `music-3.0` 硬编码默认模型名（改为必填 `parameters.model` 或 `OPENAI_IMAGE_MODEL` / `MINIMAX_MUSIC_MODEL`，缺失时请求前安全拦截），新增通用主命令 `openai-image`（保留 `gpt-image-2` 向后兼容别名）并透传 `background="transparent"`。
  - `novel_index.py` 与项目模板 `schema_version` 由 `1.0.0-draft` 转正为 `1.0.0`。
- CI 真实媒体、Windows 与静态类型检查加固（仓库测试与工作流）：
  - CI 在 Python 3.9 与 3.14 上启用 `ffmpeg`/`libass` fail-closed 实跑全部媒体回归测试，新增纯文档 PR 快速路径、Playwright Chromium 缓存、统一 `ci-gate` 汇总检查、独立 Remotion TypeScript 严格类型检查与 `SKILL.md` CLI 子命令自动对账；扩展 Windows 回归至全量平台敏感测试模块；引入 `pyproject.toml` 收紧 `ruff` 规则并对全仓 Python 脚本与工具启用严格 `mypy` 校验。

### Deprecated

- `project_tool.py package`：保留完整功能与向后兼容，计划于 `v2.0` 移除；请优先改用 `project_tool.py export`（默认生成清单）搭配 `project_tool.py verify <dir>` 完成交付与校验。

### Removed

- 随包测试脚本与旧版索引脚本（7 个带脚本技能）：从 `skills/*/scripts/` 移除全部 7 份随包 `selftest.py`，将 `fixture_adapter.py` 迁入 `tests/fixtures/`、将 `screenplay_index.py` 迁入 `tests/legacy/`，改为在测试套件中对隔离拷贝的业务脚本直接做冒烟校验。
- 退役 CLI 子命令、参数与启发式字段：
  - `project_tool.py`：移除零引用的 v0.5 台账子命令（`publish` / `accept` / `review` / `set-authority`）与 `package --strict-ledger`。
  - `breakdown_tool.py`：移除基于剧本估时与文本相似度的 `plan` 子命令与跨集重放启发式统计字段（`reprise` / `reprise_pairs`），保留全部 `ffmpeg` 确定性媒体测量能力。
  - `duration_estimate.py`：移除 `--index` 参数（直接传剧本路径即内存解析）。
  - `provider_adapters.py`：移除 `--selftest` 参数。

### Fixed

- 跨解析器冒号入粗体字段解析一致（`short-drama-produce`、`short-drama-edit`）：修复 `- **输入参考图：** ...`、`- **参考音频：** ...`、`- **字幕：** ...` 等将冒号包入强调标记的写法被静默丢弃的问题，与 `creator_markdown_check.py`、`creator_views.py` 保持一致。
- 英文断词、16:9 横屏排版与多语种剪辑渲染（`short-drama-edit`）：修复英文字幕按 12 字符硬切单词、横屏 16:9 字幕边距与 Remotion 面板宽度溢出、非 CJK/ASCII 语系字体探针报错、多词英文卡片标签被拆分、`libass` `\N`/`\n`/`\h` 转义、关键词最长匹配优先级与 `ffmpeg`/`ffprobe` PATH 回退问题。
- 生产适配器、拉片与跨文档校验缺陷（`short-drama-produce`、`short-drama-breakdown`、`short-drama`）：修复非中文 `prompt_language` 硬编码中文「音色参考」、旧版模型名硬编码及 `background="transparent"` 硬阻断；修复 `breakdown_tool.py` 漏认 `Season2_Episode03`、BOM/CRLF 解析失败与重复集号覆盖丢弃；修复 `creator_markdown_check.py` 拒收 `- 参考：无（纯文生图）` 与全角/多空格 `### 尾帧提示词` 绕过校验。
- 本地创作台竞态、扫描截断与配乐卡片展示（`short-drama`）：修复 `dashboard_server.py` 扫描 `.git`/`node_modules`/`.venv`/`__pycache__`/`.short-drama` 触发节点截断；修复 `app.js` 快速切换项目/单集/刷新时的异步竞态、creator-first 项目状态徽章显示、仅含剪辑单剧集时长列及时间轴零宽保护；修复 `creator_views.py` 未映射 `MUSIC-*` 中的 `- 情绪与乐器：` 及扩展元数据字段、且「提示词 / 视频」视图未渲染 `MUSIC-*` 卡片导致 `⌘K` 搜索跳转落空的问题；替换 `README.md`/`README_EN.md`/`docs/real-outputs*.md` 中已失效的校验示例。
- 带引号技能命令校验覆盖（`tests/test_standalone_skill_tooling.py`）：修复 `SKILL.md` CLI 子命令对账正则，使其正确覆盖带双引号的 `"<SKILL_DIR>/scripts/..."` 脚本命令。

## [0.12.1] - 2026-11-16

本版针对真实短剧与漫剧成片视频反推《剧本.md》的场景，补齐免切单镜的反推流程、带标号烧录字幕拼版与时间轴回挂能力，并新增台词画面校对规则与对应边界修复，无需迁移既有项目配置或文档字段。

### Added

- 视频反推剧本流程与台词画面校对做法（`$short-drama-breakdown`、`$short-drama-review`）：
  - `reconstruct.md` 区分「只反推《剧本.md》」（跑 `measure`、`subtitle-sheet`、`subtitles` 并通看原片音画即可写出剧本与 `还原/审查/还原核对.md`，不切单镜视频）与「还原全套五份文档」两种做法，明确 `输入/对标/<REF-ID>/对标登记.md` 落点，并在 `$short-drama` 路由表与 `$short-drama-review` 对标核查清单补齐对应入口与核对项。
  - 新增四条 `craft_default` 反推规则（`BRK-13`–`BRK-16`）：涵盖硬字幕避敏字还原、消音打码词可播替换、硬字幕错字/同音异写与配音漏字互补校对、残留小说第三人称旁白改写为动作段、配乐人声采样与水印剔除、同场反应切镜与场次外 `[OS]`/`[VO]` 区分、画面文字与生成穿帮处理、以及闪回归拢和定长硬切跨集对话衔接。
- 拉片与烧录字幕测量脚本（`breakdown_tool.py`）：
  - `subtitles` 自动生成左侧带 `T001` 编号与起止秒数的分页字幕拼版图（`*.subtitles.sheet*.jpg`），新增 `--min-share` 与 `--change-share` 参数；`transcript` 新增 `--subtitles <*.subtitles.json>` 搭配 `T001` / `T005-T010` 文本映射（自动合并跨屏或跨镜拆条起止时间），并支持直接挂接填好 `text` 的 `*.subtitles.json` 参与 `profile` 同尺统计。
  - `subtitle-sheet` 在 `subtitle-rows.json` 中输出下半屏活跃字幕的左右跨度与候选框 `suggested_band`；`measure` 代表帧拼图叠印镜号与起止秒数、补抽较长首尾镜的 `OPEN`/`END` 帧，并在 `*.measure.json` 输出末镜低阈值候选切点 `tail_candidate_cuts`；非空 `PATH` 未包含常见本机安装目录时自动回退查找 `ffmpeg` 与 `ffprobe`。

### Fixed

- 拆解还原文档与测量脚本边界修正（`$short-drama-breakdown`）：
  - `reconstruct.md` 原先仍要求生成已退役的 `设定集/` 目录，且将「按真实发音写正确汉字」写得过于绝对（遇到合成配音漏字而硬字幕完整时会把残句写进剧本），同时 `subtitles` 的 `blind_spot` 误写为「同一句字幕跨镜头不断开」；现对齐单集五份文档结构，改为配音与字幕相互校对，并如实说明跨切镜明暗变化拆条与连句合并。
  - `breakdown_tool.py` 原默认字幕框 `0.15,0.86,0.85,0.96` 与 `min_share=0.002` 会截断偏高、贴底或长句字幕并漏掉单字硬字幕，现调整为 `0.08,0.78,0.92,0.99` 与 `0.0007`；修复 `short-drama.json` 只填语速漏填 `seconds_per_action_paragraph` 时 `plan` 不报 `plan_problem` 却输出空时间轴的问题；修复 `profile` 在 `plan` 模式下把上下集同场景连戏共用的道具或姿态词误判为「开头重放上一集结尾」的问题。

## [0.12.0] - 2026-11-15

本版将五份创作文档、参考图 `用途` 枚举与本地创作台字段统一改为自然中文，回调过严的脚本校验与阶段门禁，并打通 `GROUP-*` 多镜合生分组从生产批次到剪辑成片的全链路。**既有项目升级后须按下方对照表迁移 `视觉设定.md`、`分镜.md`、`图片提示词.md`、`视频提示词.md` 与 `审查/*.md` 的字段名、标题和参考图 `用途` 值，旧字段名不再被识别。**

### Added

- 视觉设定、分镜与审查：地点条目写明人会靠、撑、坐的固定物的高度，关键帧写明入画固定物落在人身上的高度，审片时按镜序核对这一高度和人物身高比例；整场共用的比例、连续性和视角说明拼进每镜前，删掉本镜不在场的人和看不到的陈设，特写和道具插入镜不带这些段落。
- 还原项目出片：按分镜说明里的镜内切点拆成单镜，一秒上下的眼、嘴、手和道具特写不并入相邻镜。
- 剪辑与生产：电话、免提和扩音里的人声在时间线统一加带通滤波，内心独白统一加轻混响；额度有限时按集拆批，一集跑完再开下一集。
- 工具链直跑、多镜合生分组与批次支持：`project_tool.py` 新增 `configure` 子命令直接更新项目语言、画幅、集数、制作形态与节奏目标；`duration_estimate.py` 新增 `--script <剧本.md>` 单文件直跑估时与 `--extra-speaker <角色名>` 单次角色并集追加；`novel_index.py coverage` 新增 `--start` / `--end` 分批章节区间核对；`production_tool.py` 原生支持提交《视频提示词.md》中的 `GROUP-*` 多镜合生分组（允许全引用组免写组级 `- 输入参考图：`），新增 `prepare-batch`、`confirm-batch`、`run-batch`（支持中断后跳过已成功项断点续跑）与 `status --batch-id` 批次管理模式，并支持从源 Markdown 自动提取提示词与参考绑定；`edit_tool.py` 与本地创作台原生支持《剪辑单.md》在 `- 来源：` 和 `- 未采用镜头：` 中直接填写 `GROUP-...`（自动覆盖组内成员 `MOTION-*` / `SHOT-*` 核对并继承单场连续性），同时新增通用无框 `字卡` 图层、`--partial` 局部试剪与 `- 重放：<理由>` 显式画面复用。

### Changed

- 五份创作文档、参考图槽位与创作台字段统一改为地道中文表达（破坏性变更，不保留旧字段别名兼容）：
  - `视觉设定.md`：`时代锚点` → `时代背景`，`识别锚点` → `外观特征`，`画面代称` → `提示词名称`，`连续性锁：LOCK-... · 锁面：...` → `连戏锁：LOCK-... · 锁定词：...`。
  - `分镜.md`：场景站位 `固定锚点` → `固定陈设`（`working side` → `机位侧`），`唯一动作` → `动作`，`视觉依据` → `出场设定`，`输入参考图：无（创作者已明确选择文生视频）` → `输入参考图：无（文生视频）`，`### 冻结关键帧提示词` → `### 首帧提示词`，`### 收尾关键帧提示词` → `### 尾帧提示词`。
  - `图片提示词.md`、`分镜.md`、`视频提示词.md` 参考图槽位 `用途` 枚举：`身份` → `外貌`，`地理` → `空间布局`，并新增 `用途：主体` 枚举值（共十项固定词表：`外貌`、`主体`、`造型状态`、`空间布局`、`构图`、`尺度`、`效果`、`起始帧`、`结束帧`、`风格`）。
  - `视频提示词.md`：`静态视觉锚点` → `开场画面`，`状态链` → `动作过程`，`GROUP-...` 诊断说明由 `交付分组 / 一次交付` 改为 `合生分组 / 一次合生`。
  - `审查/*.md`：问题单中的 `- 修订结果：` → `- 修改要求：`，并在创作台支持 `PROVISIONAL` 结论与 `## 被删的强钩子` 小节展示。
  - 本地创作台：`story-engine.md` 标签由「故事引擎」改为「核心设定」，可复制提示词标题统一为 `可复制提示词`、`首帧提示词`、`尾帧提示词`，界面字段同步更新。

  *升级*：**先在既有项目的 `视觉设定.md`、`分镜.md`、`图片提示词.md`、`视频提示词.md` 与 `审查/*.md` 中按上方对照表批量替换字段名、标题与参考图 `用途` 值，再运行 `creator_markdown_check.py` 或打开创作台**；旧字段名不再被校验器识别。
- 脚本门禁松绑与阶段规则重定级：
  - `creator_markdown_check.py`：无 `short-drama.json` 时按提示词正文实际语种推断语言，允许纯外文标题（仅跨语种时要求人物填 `- 提示词名称：`）与零台词角色免填声线，`图片提示词项` 改为可选，支持 `- 输入参考图：无` 简写、正反打跨镜复用 `PLAN-...` 首帧、首尾同帧循环镜同图双挂及 `MOTION.输入参考图` 在分镜基础上按需增减，并放宽 `参考音频` 控制范围说明；不再扫描 `SHOT.来源` 引文逼标 `；画外：`，单条 `MOTION-*` 由 `起始帧` 或对应 `主体` / `造型状态` 参考图锁住外观（`GROUP-*` 由对应 `主体` / `造型状态` 或承接首镜的 `起始帧` 锁住外观）时免于重复粘贴静态 `LOCK-...` 锁定词，移除 `开场画面` 原字子串粘贴要求并将台词核对收窄到显式发声引文。
  - 生产、原著、分集与剪辑校验：`production_tool.py` 对有 `source_entry` 的任务改为计算归一化换行后的条目级段落哈希（单镜修改不再连坐作废整集），生图支持 `1..16` 张输出且前置本地参数与轮询环境变量预检；`novel_index.py` 支持 Markdown `#` 标题与 `集/话/幕` 并将跳章、重号、短章归入非阻断 `warnings`；`episode_intake.py` 支持 Markdown 多级标题、十进制按位中文集号、非 `EP001` 起步、跳集与跨分卷增量 `merge` 更新已有集；`edit_tool.py` 与 `rules.mjs` 将 `<0.50s` 静帧、短尾音抢话与素材 `st_mtime` 变动改为提醒，支持同宽高比素材自动缩放并统一 `setsar=1` 与恒定帧率拼接，过滤全部 BMP 与补充平面 Emoji 防止字幕渲染崩溃。
  - 规则分级与参考文件归并：清理 10 份 `stage-contract.md` 中的重复与旧版台账规则（移除 `AST-04`、`CON-04/06`、`IMG-12/14`、`SHT-27`、`VID-09/18`、`REV-11`、`BRK-09`、`EDT-15`，其中 `AST-03` 吸收 `AST-04` 并定为 `reviewed_invariant`），将无确定性脚本支撑的语义规则与通用爽剧手法回调为 `reviewed_invariant` / `craft_default`；撤回 `$short-drama-review` 对固定镜头、日常旧化词与画风前缀位置的自动判死并补齐成片 `major` 档；在各技能目录内归并 40 余个碎片化参考文件与孤立模板，保持技能自包含。
- 全套技能指令、公开文档与示例去黑话与全中文化：将 10 份 `stage-contract.md`、4 份审查细则与生产适配器契约全部译为自然中文（保留规则编号与四档分级词不变），清理 12 个公开技能、维护者技能、`README.md`、`docs/` 与两套示例中的生硬直译词（如「经济性遍」「参考角色」「声音方向」「联系表」「把打击卖出去」「可覆盖估时」等）、工程状态机黑话、机械排比公式句及泄露到读者指南中的 Agent 禁令。

### Fixed

- 跨脚本 Markdown 解析统一与契约对账：对齐 `creator_markdown_check.py`、`creator_views.py`、`screenplay_index.py`、`duration_estimate.py`、`breakdown_tool.py`、`production_tool.py` 与 `edit_tool.py` 对 UTF-8 BOM 头、`CRLF` 换行、围栏代码块及块外行内与跨行 HTML 注释剥离、加粗字段键名、非条目 `## ` 二级标题截断、紧凑中点场次标题、首场前与各场头下方的 `人物：` 声明、多词外文旁白、数字时钟前缀、各场开头 `## 场景站位` 及 `.opus` 参考音频的解析边界，并拦截 `IMG-*`、`GROUP-*`、`MOTION-*` 中的未决参考图备注。
- 生产接口、批次续跑与权威记录状态（`production_tool.py`、`provider_adapters.py`）：中文提示词拼接参考素材约束时按中文用途词（含新增 `主体`）渲染，不再输出内部英文枚举；补齐 `.opus`、`.m4a`、`.aac`、`.flac`、`.mov`、`.webm` 内联参考媒体及 `gpt-image-2` 图生图参考素材的本地文件头与大小预检；修复 Python 3.9 `socket.timeout` 及 `URLError` 超时分类、同步接口收到 `collect_provider_job_id` 误重提交、`run` 与 `collect` 并发竞态覆盖已成功记录、局部重跑 `prepare` 后 `status` 仍显示旧指纹 `succeeded`、批次部分中断时提前核销批次确认回执导致无法直接续跑、嵌套目录 `authority` 替换后父目录摘要失步以及旧超时句柄被误报为孤儿远端任务的问题。
- 剧本估时、原著校验、创作台与剪辑细节：补齐 `project_tool.py` 对 `format.pacing.on_screen_text_characters_per_second` 的配置支持，修复 `duration_estimate.py` 将含常见动作单字的人名、编号角色名及含货币符号的分词语言数字误判的问题；修复 `novel_index.py` 数码章号（如“第一零八章”）覆盖算错、空索引 `coverage` 误判完成与 `verify` 漏检等行数原文修改的问题；修复 `episode_intake.py verify` 放行空 `source_ref` 与布尔伪整数的问题；修复创作台将横屏画幅显示为 `竖屏 16:9`、无设定图剧集卡在「写图片提示词」、字幕重点词高亮破坏 `<mark>` 标签、跨类同名设定冲突及连字搜索偏移错位的问题；修复 `edit_tool.py` 全静音成片触发第二遍 `loudnorm` 崩溃与输出 `-Infinity` 非法 JSON、路径含单引号导致拼接与字幕滤镜失败、两项式任务面板吞进度条、仅声明交付帧率漏报提醒及前序重放段掩盖后段同源重叠检查的问题；加固各辅助脚本的软链目录越界校验，并将 `tools/compact_refs.py` 改为全集预检后原子替换。
- 提示词示例与审查文档：清理视频提示词、分镜与节选示例正文中漏给生成模型的内部概念词（「已接受起点」「只是空间锚点」「固定建筑锚点」「轴线左侧」），修正 `screenplay-to-keyframe-example.md` 直接照抄触发校验报错的标题与反引号格式；修正 `short-drama-review/references/stage-contract.md` 中指向 `generated-media.md` 的文件名引用，移除 `rubric-visual-motion.md` 中已废弃的 `attention_handoffs[]` 字段说明，并修正 6 处繁简与异体错字。
