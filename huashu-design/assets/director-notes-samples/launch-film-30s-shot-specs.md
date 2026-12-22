# Launch film 30s — shot-by-shot specs (detail)

Full 13-shot storyboard for the v5 sample in `launch-film-30s-sample.md`. Read when implementing a shot or verifying a keyframe. Each shot keeps the format TIMECODE / FUNCTION / VISUAL / TYPE / ANIM / AUDIO / CHROME / ANTI-SLOP / WHY. The anti-slop checklist lives in the main document; each ANTI-SLOP block records how that shot passes it and what its signature detail is.

每一镜的格式：

```
SHOT NN · NAME
[TIMECODE]  |  FUNCTION
[VISUAL]     画面构图
[TYPE]       排版精确 spec
[ANIM]       每元素 in/out/easing/delay
[AUDIO]      music beat + SFX cue
[CHROME]     四角元素状态
[ANTI-SLOP]  通过的自检项
[WHY]        承接 + 推进
```

---

## SHOT 01 · "BLANK PAGE"

**[TIMECODE]** 00.00 — 01.50s (1.5s) `|` **FUNCTION** 开场。引观众进入。给「空」一个时间。

**[VISUAL]**

整个 1920×1080 是 Ivory paper #FAFAF6。**画面里什么都没有**。

唯一的存在：一层极淡的 paper texture（SVG 噪点 + 0.3% scale 极慢呼吸），几乎看不见，但赋予画面「这是一张真的纸」的潜意识。

构图：完全空。这是 Kenya Hara 意义上的「白」——不是「还没画」，是「内容本身」。

**[TYPE]** 无文本。

**[ANIM]**

- 0.00s · paper texture opacity 从 0 → 0.04（500ms linear）
- 0.50-1.50s · 整个画面 hold，无动作。让观众的眼睛适应这个白。
- 1.40-1.50s · 画面中央偏左（x=860, y=540）开始浮现一个 cursor 的位置（透明，下一镜才显形）

**[AUDIO]**

- BGM: room tone 进入 (300ms fade-in to -38dB)
- SFX: 无

**[CHROME]** A/B/C/D 隐藏；E（paper texture）已在。

**[ANTI-SLOP]**

- ✅ 没有 logo、没有「Loading...」、没有任何品牌前置
- ✅ 没有渐变、没有 effects
- ✅ 这一镜的「pause-and-look」signature：画面有质感（paper texture）但绝不抢戏

**[WHY]**

苹果 "Designed by Apple in California" 也是这样开场——给空白一个时间。它告诉观众「这部片需要你慢下来」。如果开场就堆 logo 和 chrome，观众的注意力被分散，后面 30 秒都收不回。

这 1.5 秒是这支片最重要的 1.5 秒之一。

---

## SHOT 02 · "THE CURSOR"

**[TIMECODE]** 01.50 — 03.00s (1.5s) `|` **FUNCTION** typewriter 诞生。第一个内容。

**[VISUAL]**

画面中央偏左（x=860, y=540），一个垂直的黑色 block（3px × 56px, Ink #1A1A1A）开始闪烁。这是 cursor。

闪烁两次（0.7s 一周期 × 2）后，cursor 后面开始逐字出现 `# markdown.md`，字体 JetBrains Mono 56px，颜色 Ink #1A1A1A，letter-spacing -0.01em。

每打一个字符，键盘 click 音响一次。打完最后一个字符（13 个字符总计），cursor 在 `.md` 之后继续闪烁 1 次。

**[TYPE]**

- Text: `# markdown.md`
- Font: JetBrains Mono 500 weight
- Size: 56px
- Color: Ink #1A1A1A
- Letter-spacing: -0.01em
- Position: horizontal center, y = 540（baseline，文字 vertical center 略低于此）

**[ANIM]**

- 01.50s · cursor block opacity 0 → 1 (200ms)
- 01.50-01.85s · cursor blink 第一次（off 200ms / on 200ms）
- 01.85-02.20s · cursor blink 第二次
- 02.20-02.85s · 13 个字符 staggered 出现，每个间隔 50ms（共 650ms 完成），每个字符各自 fade + 1px slide-down (180ms expoOut)
- 02.85-03.00s · cursor 在末尾再 blink 一次（最后一次，标志输入完成）

**[AUDIO]**

- BGM: piano 第一音敲击 at 01.50s (-22dB)
- SFX: keyboard click × 13 (每字一次, -18dB, 30ms each)
- SFX: 最后一次 cursor blink 后 200ms 静默（给下一镜 morph 让位）

**[CHROME]** A/B/C/D 仍隐藏；E 在。

**[ANTI-SLOP]**

- ✅ cursor 不是 sci-fi 闪烁（不是 0.1s 极快闪烁），是 macOS terminal cursor 节奏的真实模拟
- ✅ typing 不是「字符一次性出现」，是真的有节奏的打字
- ✅ font 是 JetBrains Mono，不是 Courier 或 Menlo 这种系统默认 mono
- ✅ pause-and-look signature：cursor 的 3px 宽度（不是 2px 或 4px）—— 一个非常精确的细节，懂行的人会注意到这是「真实 terminal 设计的」

**[WHY]**

这一镜是 setup 的核心：**markdown 不是一个名词，它是一个动作**——它是「敲击键盘把字符变成结构」这件事本身。

cursor 是写作的最小单位。从一个 cursor 开始，是「源代码」的诞生。

下一镜的 morph 就建立在这个观众已经接受「我们在写 markdown」的前提上。

---

## SHOT 03 · "THE TRANSFORMATION"

**[TIMECODE]** 03.00 — 05.00s (2.0s) `|` **FUNCTION** 揭示 hero。`# markdown.md` morph 成 hero `md.`

**[VISUAL]**

第 03.00 秒：`# markdown.md`（56px mono）开始向中央收拢、放大、变形。

**morph 过程**（详细解构）：

- 03.00-03.30s（300ms）：`# markdown.md` 的 `#` 和 `arkdown` 部分淡出（opacity 1 → 0），同时留下 `markdown` 的首字母 `m` 和末尾的 `d`，拼成 `md`。
- 03.30-04.10s（800ms）：留下的 `md` 从 mono 字体 morph 成 Newsreader serif，从 56px 放大到 480px，从 Ink 变成 Ink（不变色），位置不变（仍在画面中央）。
- 04.10-04.80s（700ms）：在 `md` 字符的右下角，一个 Terracotta 句点 `.` 浮现（fade-in + scale 0.6 → 1 + overshoot easing）。
- 04.80-05.00s（200ms）：句点正式 settle，hero 完整。下方 30px 出现一条 320px 宽的赤陶橙细线（terracotta accent rule, 2px thick），从中心向两端展开。

**结束帧**：`md.`（Newsreader 600 weight, 480px, Ink with Terracotta dot）+ 下方一条赤陶橙细线。画面其他全空。

**[TYPE]**

- Text: `md.`（`md` Ink, `.` Terracotta）
- Font: Newsreader 600 weight
- Size: 480px (display L)
- Letter-spacing: -0.04em
- Color: `m`+`d` Ink #1A1A1A, `.` Terracotta #C2410C
- 在 hero 中线（y = 540）水平垂直居中
- accent rule 下方 30px，width 320px（从 0 长成）

**[ANIM]**

- 03.00-03.30s · `#`、`arkdown`、`.m` 淡出，只留首字母 `m` 与末尾 `d` (opacity 1 → 0, expoOut)
- 03.30-04.10s · `md` morph：fontFamily 切换、fontSize 从 56 → 480、weight 从 500 → 600（800ms expoOut，注意 morph 不是 abrupt 切换，而是 ghost 残影叠加 + scale up + opacity 切换）
- 04.10-04.80s · `.` 入场 (700ms overshoot, scale 0.6 → 1)
- 04.80-05.00s · accent rule width 0 → 320px (300ms expoOut)

**[AUDIO]**

- BGM: piano 第二音 at 03.00s (-20dB), 第三音 at 04.20s (-18dB) — piano 累积
- SFX: 03.00-03.20s soft whoosh（morph 开始时, -16dB）
- SFX: 04.10s subtle bloom（句点出现的瞬间, -20dB）
- SFX: 04.80s short paper rustle（accent rule 展开, -22dB）

**[CHROME]**

- 04.50s · Chrome B（version chip top-right）开始浮现 (fade-in 600ms)
  - 形态：`● HUASHU-MD-HTML · v2.0`
  - terracotta dot, mono text, Ink color
  - 进入位置：top: 78px, right: 80px
- 仍隐藏：Chrome A, C, D；E 在

**[ANTI-SLOP]**

- ✅ morph 不是「淡出 + 淡入」的廉价 transition，是真正的字符变形（含 ghost 残影叠加）
- ✅ 句点是 hero 的「签名细节」（120% 做到的那个）：Terracotta 句点小如指甲，但是这部片的视觉锚点，**所有后面的镜头里这个句点都保留为 hero 标识**
- ✅ accent rule 不是装饰，是 hero 的 base line——它在 Shot 11 的 slogan 那里会再次出现，建立首尾呼应
- ✅ pause-and-look signature：480px Newsreader 'md' 的字距 -0.04em 让 m 和 d 之间几乎贴合但不接触，这是 Newsreader 这个字体在大字号时的招牌质感

**[WHY]**

这是 hero shot。后面 25 秒整部片的「主角」（`md.`）在此诞生。

morph 的设计哲学：**从 mono 到 serif，是从「我在打字」到「我在写作」的隐喻**。mono 是 typewriter，serif 是 publishing。md 同时是两者——它在键盘上敲，但它是 publishing 的源代码。

下一镜进入 ACT II，hero 已经站住了——它会被推到画面上方，让出空间给「物质化的产物」。

---

## SHOT 04 · "GATHERING" (any → md)

**[TIMECODE]** 05.00 — 08.50s (3.5s) `|` **FUNCTION** CAPABILITY 01 揭示。万物 → md。建立「md 是源」的世界观。

**[VISUAL]**

05.00s：hero `md.` 从画面中央（y=540）向上滑到 y=280（即 1/4 高度位置），同时缩小到 220px。

随后画面下半部（y=520 ~ y=900 区域）出现 6 张文件 cards，按顺序从画面外（下方 y=1140）飞入，沿一条隐形的抛物线轨迹向 md hero 收拢。

6 张 cards 的设计（**每张都是真实文件类型的迷你 demo，不是 fake bar lines**）：

```
.pdf   │ 双栏布局 + 页眉 "doc.pdf" + 页码 "— 12 —" + 几行真实排版的小文字
.docx  │ heading "On Markdown" + 副标 italic + 6 行段落 ascii
.pptx  │ 标题 "MD AS SOURCE" + 一个简化的 bar chart 占位
.xlsx  │ 6×4 的 spreadsheet 网格 + 一些数字
.epub  │ Apple Books 风的页面 + 章节标题 "Chapter 01"
.html  │ 一个浏览器 chrome（三个圆点 + URL bar "example.com"）+ 标题 + 段落
```

每张 card 尺寸 130×180px，Ivory paper 底 + Mica 边框 + 24°右上角 fold。

**飞行轨迹**：从下方 y=1140 出发，沿抛物线向 md hero 的「.」位置（约 x=960+50, y=280+90）汇聚。中段（在画面中部时）6 张 cards 排成扇形，每相邻两张间隔 220px。最终所有 6 张被 md 「吸收」（scale 1 → 0.5 + opacity 1 → 0，同时 position 收拢到一个点）。

吸收时机：从 05.60s 开始，每隔 0.18s 一张 launch。每张飞行 1.1s 后被吸收。最后一张 absorb 完成时间约 07.60s。

吸收完成后（07.60-08.20s），下方 60px 处出现 tagline：「万物 → md」（中文衬线，36px，Ink，italic）

08.20-08.50s · 整体 hold，准备进入 Shot 05。

**[TYPE]**

- hero `md.`：缩小到 220px（同 SHOT 03 字体规格）
- 6 cards 内部排版：JetBrains Mono 12-14px for labels, Newsreader 12-16px for content
- tagline「万物 → md」：Noto Serif SC 36px italic + 中间的 → 是 Newsreader italic + Terracotta
- 顶部 Chrome A 文字：JetBrains Mono 12px

**[ANIM]**

- 05.00-05.30s · hero md 缩放 + 上移（300ms expoOut）
- 05.30s · Chrome A capability counter 入场（CAPABILITY · 01 显示，第一个 dot 实心）
- 05.60-07.60s · 6 张 cards 依次发射（每张 launch delay = 5.60 + i × 0.18s, 飞行 1.1s，absorb at launch+1.1）
- 07.60-08.20s · tagline「万物 → md」入场（fade-in 400ms + slight y slide 12px → 0）
- 08.20-08.50s · hold

**[AUDIO]**

- BGM: piano arpeggio L2 进入 at 05.00s（-26dB → -20dB 渐入）
- SFX: file card whoosh × 6（每张 launch 时一次，每次 200ms，-20dB）
- SFX: absorb / ink drop（最后一张 card 被吸收时，-16dB）
- SFX: paper rustle（tagline 入场时，-22dB）

**[CHROME]**

- A（top-left capability counter）: ON, 显示 `CAPABILITY · 01`, 第一个 dot 实心
- B（version chip）: ON, 持续显示
- C（timeline ticker）: OFF (会在 SHOT 05 入场)
- D（watermark）: ON，此后持续
- E（paper texture）: ON

**[ANTI-SLOP]**

- ✅ 6 张 cards 不是 emoji 也不是图标，是**有内部内容的迷你 demo**——每张都 readable
- ✅ 飞行轨迹是抛物线（重力感），不是直线（电脑感）
- ✅ 收拢时是「吸收」（scale + position 同时收）不是「叠加」
- ✅ 没有给 md 字符任何 glow 或 particle effects（不需要解释「md 在吸收」，观众自己看得懂）
- ✅ pause-and-look signature：每一张 card 在飞行中段 pause 看，都能读出来「这是个 PDF / 这是个 DOCX」——这就是 120% 做到的细节
- ✅ tagline 用「→」而不是「to」或「至」，是 markdown 自己的字符

**[WHY]**

这是 ACT II 的开门镜。如果观众看完这 3.5 秒没意识到「噢，md 是源」，后面的镜头就白做了。

3.5 秒里有 3 个 micro-narrative beats：
1. hero 让位（md 上移）—— 暗示「我让位给我的产物们」
2. 6 个产物现身 —— 揭示「我能收的东西」
3. 全部归位回 md —— 「但他们最终都是 md」

下一镜进入 md → html 的正向流动——观众已经接受「md 是源」，现在 ready to see「md 怎么变」。

---

## SHOT 05 · "FIRST FLOWER · HTML" (md → html)

**[TIMECODE]** 08.50 — 11.50s (3.0s) `|` **FUNCTION** CAPABILITY 02。第一次正向输出。建立 ScenePipeline 模式（SHOT 05-09 共五镜共用此结构）。

**[VISUAL]**

08.50s：hero `md.` 从中心上方位置滑到画面左侧（x=480, y=540），尺寸保持 220px。

同时画面右侧 (x=1400, y=540) 出现一个 destination card：模拟「Tufte CSS 风的 essay html」。

destination card 设计（**真实可读的内容，不是 bar lines**）：

```
┌─────────────────────────────────┐
│                                  │
│  On Markdown                     │  ← Newsreader 600, 32px, Ink
│  AN ESSAY · 2026                 │  ← Mono 11px, 0.18em, Smoke
│  ▬▬▬                             │  ← Terracotta rule 60×3px
│                                  │
│  md is the source of truth.      │  ← Newsreader 400, 18px, line-height 1.7
│  Anything else is product.       │
│  We write once. Publish six      │
│  ways. The river forks; the      │
│  spring stays the same.          │
│                                  │
│  ─ huashu, 2026.05.11            │  ← italic 14px, Smoke
│                                  │
│  article.html · TUFTE THEME      │  ← Mono 10px, 0.18em, Smoke (bottom)
└─────────────────────────────────┘
   宽 480px × 高 560px
   Ivory paper 底 + Mica border + 24° 角折
```

md 字符与 destination card 之间用一条 terracotta 细线连接，从 md 的 dot 出发，向右生长 380px，箭头 head 触达 card 左边界。线上方 30px 处显示 label「md → html」（JetBrains Mono 14px Terracotta，letter-spacing 0.14em）。

09.80s 时：Chrome C（timeline ticker）首次入场，固定在 y=1000 处。

**[TYPE]**

- 见 visual description 内嵌
- label「md → html」字号 14px， Mono Bold，Terracotta，letter-spacing 0.14em
- destination card 顶部 chapter title 是 Newsreader 600, 32px, Ink
- destination card 底部小印 mono 10px Smoke 0.18em

**[ANIM]**

- 08.50-08.80s · hero md 从 center-top 滑到 left-mid（300ms expoOut）
- 08.80-09.10s · arrow line 从 md.dot 起点向右生长（300ms expoOut, 0 → 380px）
- 09.10s · arrow head 浮现（200ms overshoot）
- 09.20-09.40s · label「md → html」入场（fade-in + 8px y slide-down, 300ms expoOut）
- 09.40-10.10s · destination card 整体入场（700ms expoOut, scale 0.85 → 1 + opacity 0 → 1）
- 10.10-10.80s · destination card 内部 staggered 入场：title (400ms delay 0) → 副标 metadata (delay 200ms) → terracotta rule (delay 400ms) → 6 行正文 (each delay 60ms cascade) → 签名 (delay 1000ms) → bottom mono (delay 1100ms)
- 10.80-11.50s · hold + 微观呼吸 (整体 scale 1 → 1.005 → 1, 600ms ease-in-out infinite, 但本镜只播放半个周期)

**[AUDIO]**

- BGM: cello drone L3 入场 at 09.00s (-30dB → -24dB)
- SFX: chime: capability 02 at 09.00s (-18dB)
- SFX: paper rustle（card 入场时, -22dB）
- SFX: micro ticks（每行文字 staggered 入场时, -26dB each）

**[CHROME]**

- A: 推进到 `CAPABILITY · 02`, 第二个 dot 实心
- B: ON
- **C: 首次入场** at 09.80s，`any→md  ━━━━●━━━━━  md→html  ─  html→md  ─  md→docx  ─  md→pdf  ─  md→epub`，进度点 ● 位于第二格上方
- D: ON
- E: ON

**[ANTI-SLOP]**

- ✅ destination card 的「On Markdown」essay 内容是真的可读的英文哲学小段，不是 Lorem ipsum
- ✅ 「article.html · TUFTE THEME」这个小印是「pause 时能读出来的细节签名」
- ✅ 没用任何 glow 或 particle 来「强调」md → html 的转换——靠 typography 和构图自己讲清楚
- ✅ arrow line 不是 dashed 或 dotted（避免「网页教程」感），是 1.5px 实线 Terracotta
- ✅ pause-and-look signature：destination card 顶部的「AN ESSAY · 2026」副标用了 Newsreader 的 small caps OpenType feature，0.18em 字距——是这一镜的 120% 细节

**[WHY]**

这是 ScenePipeline 模式的首次建立。后续四个 capability shots 都会按这个结构推进：
1. md 在左、destination 在右
2. arrow + label 在中间
3. destination card 内部 staggered 入场（每个 card 都有 6-8 个文字层级）
4. card 内容是真实可读的，不是 fake bar lines

观众看到第二次（SHOT 06）就会理解这个模式，看到第六次（SHOT 09）会有「啊，又来一次，但这次是 NEW」的感觉——这正是 ACT II 的节奏设计。

---

## SHOT 06 · "REVERSE FLOW · MD" (html → md)

**[TIMECODE]** 11.50 — 14.50s (3.0s) `|` **FUNCTION** CAPABILITY 03。反向归档：html → md。建立「双向流」概念。

**[VISUAL]**

cross-dissolve 进入。前一镜的 destination card 在 11.50-11.80s 内缩小退场到右下角，新的 destination card（这次显示 markdown 源代码）从右侧入场。

新的 destination card 设计：**深底 markdown source 视图**（与 SHOT 05 的浅底 html 形成视觉对比）。

```
┌─────────────────────────────────┐
│                                  │  ← 背景 Charred #2A2620
│  # On Markdown                   │  ← Terracotta, mono 14px
│                                  │
│  An essay · 2026                 │  ← Smoke, mono 14px
│                                  │
│  > md is the source.             │  ← italic Smoke, mono 14px
│  > Anything else is **product**. │     `**product**` 高亮 mica + bold
│                                  │
│  - 1 source                      │  ← mono 14px Smoke
│  - 6 forms                       │
│  - ∞ outputs                     │
│                                  │
│  essay.md · CLEAN MARKDOWN       │  ← bottom Mono 10px Smoke
└─────────────────────────────────┘
   480×560px, Charred 底, 顶部 24° 角折是 Cinder
```

arrow direction 反向：从右侧 destination card 向左 md 字符方向（短 Terracotta 线 + 箭头 head 指向左）。label 改为「html → md」。

**关键差异点**（和 SHOT 05 形成 visual rhyme）：
- destination 在右、md 在左（同 SHOT 05）
- 但 arrow direction 反向（visual: 我们在归档/拉回来）
- card 是深底（视觉对比，强调这是 source）

**[TYPE]**

- 全卡片内部都是 JetBrains Mono 14px
- markdown 语法元素配色：`#` 标题 Terracotta，`>` 引用 italic Smoke，`**bold**` Mica + bold，列表 dash Smoke
- bottom mono 10px Smoke

**[ANIM]**

- 11.50-11.80s · 上一镜 card 退场（缩 → 右下角, fade out）+ md 字符保持
- 11.80-12.10s · arrow line 反向生长（这次从右向左, 300ms expoOut）
- 12.10s · arrow head（指向左）浮现
- 12.20-12.40s · label「html → md」入场
- 12.40-13.10s · 新 destination card 入场（同 SHOT 05 入场逻辑）
- 13.10-13.80s · markdown 内部 6 行 staggered 入场（每行 100ms delay）
  - 特殊 micro-detail：每一行入场时模拟 typewriter——line 的 character-by-character cascade reveal（让观众感觉到「这是 markdown 被「写出来」的过程」）
- 13.80-14.50s · hold

**[AUDIO]**

- BGM: 持续 L1+L2+L3 layers
- SFX: chime: capability 03 at 12.00s (-18dB)
- SFX: paper rustle (12.40s)
- SFX: 每行入场时极弱 keyboard click ticker（-26dB each, 100ms apart）

**[CHROME]**

- A: 推进到 `CAPABILITY · 03`，第三个 dot 实心
- B: ON
- C: 进度点 ● 滑到「html→md」位置
- D: ON
- E: ON

**[ANTI-SLOP]**

- ✅ 这是整支片唯一整卡深底的镜头（SHOT 09 只有封面区是 Charred）——刻意制造视觉对比，让观众知道「这是 source code」，不是「又来一个 destination」
- ✅ markdown 内部的 syntax highlighting 用的颜色不是 cyber 配色（不是 VS Code Dark+ 那种），是出版社配色（Terracotta + Smoke + Mica）
- ✅ 「essay.md · CLEAN MARKDOWN」底部小印 → pause-and-look signature
- ✅ 反向 arrow 不是「U-turn 曲线」，是直线 + 反向箭头——保持结构一致性

**[WHY]**

这一镜的真正作用不是「秀 capability 03」，是**告诉观众这条管道是双向的**。

如果整支片 6 个 capability 都是从 md 向外辐射，观众会以为「md 只是出去」。第 3 个 capability 让流动反向，建立「md 是一切的中枢」的世界观。

这是为什么 capability 顺序我选了 02 (md→html) → 03 (html→md) → 04 (md→docx) ——故意把反向 capability 卡在第 3 位，最大化「双向流」的认知 surprise。

---

## SHOT 07 · "PUBLISHER GRADE · DOCX" (md → docx)

**[TIMECODE]** 14.50 — 17.50s (3.0s) `|` **FUNCTION** CAPABILITY 04。出版社品位 docx。建立「md 不只是给程序员的」论点。

**[VISUAL]**

回到浅底，回到「md 在左、destination 在右」。

destination card 设计：**出版社级 docx 章节首页**（高密度信息，但完全克制）。

```
┌─────────────────────────────────┐
│                       ON MARKDOWN│  ← page header, right-aligned, Smoke italic mono 9px
│  CHAPTER · 01                    │  ← Terracotta mono 11px bold 0.22em
│                                  │
│  On Markdown                     │  ← Newsreader 700, 36px, Ink, lh 1.1
│  A short essay on source-of-truth│  ← Newsreader italic 14px, Smoke
│  thinking                        │
│                                  │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━     │  ← Terracotta full-width rule 3px
│                                  │
│  ▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬       │  ← 10 lines of mica bar paragraphs
│  ▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬           │     (varied widths 76-95%)
│  ...                             │
│                                  │
│                — 1 —             │  ← page number, centered, mono 10px Smoke
└─────────────────────────────────┘
   480×580px, Ivory paper card, Mica border, 24° corner fold
```

**特别细节**：
- 顶部右上角的「page header」（书名 italic 灰色 mono）是真实出版社 docx 的细节签名
- 「CHAPTER · 01」前缀让观众一眼意识到「这是一本书的一页，不是一篇文章」
- terracotta full-width rule（不是细线，而是 3px 粗 rule）是出版社章节首页的招牌
- 底部 page number「— 1 —」前后的破折号是 Newsreader 的 em-dash，不是 hyphen

**[TYPE]**

- page header: Newsreader italic 9px, Smoke, letter-spacing 0.14em
- CHAPTER · 01: JetBrains Mono Bold 11px, Terracotta, letter-spacing 0.22em
- main title: Newsreader 700, 36px, Ink, line-height 1.05
- subtitle: Newsreader italic 14px, Smoke
- terracotta rule: 3px thick, full card width
- bar paragraphs: Mica color #E6E1D6, height 6px
- page number: JetBrains Mono 10px, Smoke, letter-spacing 0.18em

**[ANIM]**

- 14.50-14.80s · 前一镜 card 退场 + md 保持
- 14.80-15.10s · arrow line 正向生长
- 15.10s · arrow head, label「md → docx」入场
- 15.30-16.10s · destination card 整体入场
- 16.10-17.00s · 内部 stagger：page header (delay 0) → CHAPTER 标 (delay 80ms) → title (delay 220ms) → subtitle (delay 380ms) → rule (delay 540ms) → 10 行段落 cascade (delay 680ms + 40ms cascade) → page number (delay 1150ms)
- 17.00-17.50s · hold

**[AUDIO]**

- BGM: 持续；at 15.00s BGM 整体 swell +2dB（暗示我们在向高潮推进）
- SFX: chime: capability 04 at 15.00s (-18dB)
- SFX: paper rustle (15.30s)

**[CHROME]**

- A: `CAPABILITY · 04`, 第四个 dot 实心
- B/C/D/E: ON

**[ANTI-SLOP]**

- ✅ 不写「这是一本书的内页 mockup」的解释字（让排版自己说话）
- ✅ bar paragraphs 用 Mica（#E6E1D6）这种极淡灰色，不是黑色——给「这是排版样式预览，不是真内容」的诚实信号
- ✅ pause-and-look signature：顶部 right-aligned page header italic mono——99% 的观众不会看，1% 的设计师看到会知道「这家做了功课」
- ✅ 这一镜是 6 个 capability 里色彩最饱和的（Terracotta 占了 page rule + chapter label + 顶部右 chrome counter）——刚好在故事弧的中段，符合「向高潮 build-up」的曲线

**[WHY]**

CAPABILITY 04 是承上启下的关键一镜：
- 它确认了「md 不只是 web 用」——它能做出版社级别的 docx
- 它建立了「印刷品」的视觉语境，为 SHOT 08（pdf）和 SHOT 09（epub）做准备

观众看完这一镜，对「md → 印刷品」这条链条 ready。接下来两镜的 NEW 标签就有了承接。

---

## SHOT 08 · "★ NEW · PRINT" (md → pdf)

**[TIMECODE]** 17.50 — 20.50s (3.0s) `|` **FUNCTION** CAPABILITY 05。**NEW**。md → 出版级 PDF。第一次「升级」标志亮起。

**[VISUAL]**

cross-dissolve 进入。这一镜的视觉强度**显著高于** SHOT 05-07——因为这是「新东西」，需要被记住。

视觉差异点：
1. **NEW 标签**：top-left 在 capability counter 旁边亮起一个 Terracotta 矩形框，内含「★ NEW」字符（JetBrains Mono Bold 13px, Terracotta, letter-spacing 0.22em，1.5px Terracotta border, 6px×12px padding）
2. **destination 不是单一卡片，是两张 PDF fan 出来**：A4 在后面（轻微 +5° 旋转），大32开（176×240mm，国内纸质书规格）在前面（轻微 -3° 旋转），形成「两个 page-size 都支持」的视觉
3. **每张 PDF 上有「印刷裁切标记」（crop marks）**——四角各一个 L 型小线，2px 粗，Smoke 色——这是真正印厂 PDF 的细节
4. arrow + label 配色全部用 Terracotta（不是 Ink），整体配色更暖

**两张 PDF 内容**：

PDF A（A4, 后面）：

```
┌──────────────────────────┐
│ ┌                      ┐ │  ← crop marks
│  A4 · 210×297mm           │  ← Mono Bold 10px Terracotta
│  ─── (Terracotta rule)    │
│  On Markdown              │  ← Newsreader 22px
│  ──────────────────       │
│  ▬▬▬▬▬▬▬▬▬▬▬             │  ← 7 lines mica bars
│  ▬▬▬▬▬▬▬▬▬▬▬▬            │
│  ...                      │
│                           │
│ └                      ┘ │  ← crop marks
└──────────────────────────┘
   360×460px, Ivory paper card, +5° rotation
```

PDF B（大32开，前面）：

```
┌────────────────────┐
│ ┌                ┐ │  ← crop marks
│  大32开 · 176×240mm│  ← Mono Bold 10px Terracotta
│  ───                │
│  On Markdown        │  ← Newsreader 19px
│  ──────────         │
│  ▬▬▬▬▬▬▬▬▬▬        │  ← 6 lines mica bars
│  ...                │
│ └                ┘ │
└────────────────────┘
   290×410px, Ivory paper card, -3° rotation
```

**[TYPE]**

- NEW 标签：Mono Bold 13px Terracotta, 0.22em letter-spacing, 1.5px Terracotta border
- arrow label「md → pdf」：Mono Bold 14px Terracotta, 0.14em
- PDF spec labels (A4 · 210×297mm 等)：Mono Bold 10px Terracotta, 0.2em
- chapter titles inside PDFs：Newsreader 600 weight, 19-22px, Ink

**[ANIM]**

- 17.50-17.80s · 前一镜 card 退场 + md 保持
- 17.70s · **NEW 标签亮起**（特殊处理：scale 0.8 → 1.1 → 1.0 over 400ms with overshoot easing）
- 17.80-18.10s · arrow + label 入场（这次用 Terracotta accent，强调「这是 NEW」）
- 18.20-18.60s · PDF B（前面那张）入场（400ms expoOut, scale 0.85 → 1 + 顺时针 -8° → -3°）
- 18.50-18.90s · PDF A（后面那张）紧随入场（400ms expoOut, scale 0.85 → 1 + 顺时针 0° → +5°，stagger delay 300ms）
- 18.90-19.70s · 两张 PDF 内部 cascade staggered 入场
- 19.70s · 4 个 crop marks（PDF B 的）依次出现（80ms cascade，给「印厂工艺」的细节签名）
- 19.70-20.50s · hold

**[AUDIO]**

- BGM: percussion pulse L4 加入 at 18.00s (-32dB)（极弱 sub-kick 4/4 节奏建立）
- **SFX: chime: NEW (05) at 17.70s（double chime + soft glow + reverb tail, -14dB）** ← 这是整支片最重要的 SFX cue 之一
- SFX: paper rustle × 2（每张 PDF 入场时，-22dB each）
- SFX: subtle "ink stamp" at 19.70s（crop marks 出现时, -22dB）

**[CHROME]**

- A: `CAPABILITY · 05`, 第五个 dot 实心
- A 旁边新增 NEW 标签
- B: ON, 此时 version chip 旁的橙点同步 pulse（强调「v2.0 新增」）
- C: 进度点 ● 滑到「md→pdf」位置, 这个位置的文字字号加大 0.5px 强调
- D: ON
- E: ON

**[ANTI-SLOP]**

- ✅ NEW 标签不是 emoji 不是 sticker——是 typographic mark（mono + 0.22em + ★ + border）
- ✅ 两张 PDF 不是「叠在一起」的廉价 stacking，是 fan + 旋转（暗示「打开看」的物理动作）
- ✅ crop marks 是真正印厂术语的视觉表达，pause 时能看到「啊这是 print-ready」
- ✅ 没用 glow 或 particle 来强调「NEW」——靠 typography 和 SFX 自己说话
- ✅ pause-and-look signature：PDF B 顶部的「大32开 · 176×240mm」中英混排，是花叔生态对国内纸质书规格的尊重

**[WHY]**

这是 ACT II 高潮镜之一。两件事必须同时发生：
1. 观众必须 immediate 意识到「这是新功能」
2. 必须用视觉细节说明「这不是凑数的 wkhtmltopdf 包装，是真正出版级」

NEW 标签 + crop marks + 两张 PDF fan + 完整的 A4 / 大32开规格说明——四件事一起做到上面两件。

下一镜的 epub 是双 NEW 镜头里的第二个，节奏感、情绪强度要比这一镜再上一档。

---

## SHOT 09 · "★ NEW · EBOOK" (md → epub)

**[TIMECODE]** 20.50 — 22.50s (2.0s) `|` **FUNCTION** CAPABILITY 06。**NEW**。md → 标准 EPUB3。第二个新功能。最后一个 capability。

**[VISUAL]**

cross-dissolve 进入。这一镜的镜头时长**比前面短**（只 2.0s 而不是 3.0s）——因为我们已经建立了「NEW + destination」的模式，第二次出现观众秒懂，节奏可以加速。

destination card 设计：**Apple Books 风的 EPUB reader frame**（强调「这本书已经在阅读器里了」的现实感）。

```
   ╔════════════════════════════════════╗
   ║ ● ● ●                              ║  ← window chrome (Apple Books)
   ╠════════════════════════════════════╣
   ║                                    ║
   ║  HUASHU · ORANGE BOOK              ║  ← Mono Bold 10px Terracotta 0.22em
   ║                                    ║
   ║                                    ║
   ║  On                                ║  ← Newsreader 700, 30px, Ivory paper
   ║  Markdown                          ║     (on Charred bg)
   ║                                    ║
   ║  ───                               ║  ← Terracotta rule 40×2px
   ║                                    ║
   ║  an essay · 花叔                   ║  ← italic 14px Smoke on Charred
   ║                                    ║
   ╠════════════════════════════════════╣
   ║ Apple Books · 1 of 24    EPUB 3   ║  ← Mono 10px Smoke 0.14em
   ╚════════════════════════════════════╝
   460×470px, ivory paper outer + Charred inner book cover area
   2px Ink border, 22px border-radius (modern app frame)
```

**关键视觉差异**：
- 整体 frame 是「macOS app 窗口」感（三个圆点 + 圆角 22px）
- 中间是「打开的电子书」cover area（Charred 底 + 出版社品位的 typography）
- 底部是「Apple Books · 1 of 24」reader chrome
- 整张 card 给人「我在 Apple Books 里读这本书」的现实感

**[TYPE]**

- HUASHU · ORANGE BOOK：Mono Bold 10px, Terracotta, 0.22em
- book title (On Markdown)：Newsreader 700, 30px, Ivory (on Charred bg), line-height 1.0
- terracotta rule：40×2px
- author italic：Noto Serif SC italic 14px, Smoke
- Apple Books chrome：Mono 10px, Smoke, 0.14em

**[ANIM]**

- 20.50-20.80s · 前一镜 PDF 退场 + md 保持
- 20.70s · NEW 标签**保持亮起**（这次不重新弹出，因为已经在 SHOT 08 建立了——直接显示「★ NEW」即可）
- 20.80-21.10s · arrow + label「md → epub」入场（Terracotta accent，同 SHOT 08）
- 21.20-21.80s · EPUB destination card 整体入场（600ms expoOut, scale 0.88 → 1）
- 21.30-22.10s · 内部 staggered：window chrome dots (delay 0) → 顶部 brand label (delay 120ms) → book title 「On」(delay 260ms) → 「Markdown」(delay 340ms) → rule (delay 520ms) → author italic (delay 650ms) → bottom chrome (delay 780ms)
- 22.00-22.50s · hold + 准备 transition 到 ACT III

**[AUDIO]**

- BGM: percussion 持续，但 at 22.00s 整体 BGM swell +3dB（为 SHOT 10 的 convergence build-up）
- **SFX: chime: NEW (06) at 20.70s（double chime + soft glow，比 SHOT 08 高半个音, -14dB）**——半音差让两个 NEW 镜头形成 musical relationship
- SFX: window chrome subtle "click" at 21.20s（macOS 窗口出现感, -24dB）
- SFX: page turn rustle at 21.40s

**[CHROME]**

- A: `CAPABILITY · 06`, 第六个 dot 实心（**全部实心 — 6/6**）
- A 旁边 NEW 标签持续
- B: 版本 chip 的橙点 pulse 加强（amplitude × 1.5）
- C: 进度点 ● 抵达最右端「md→epub」位置
- D: ON
- E: ON

**[ANTI-SLOP]**

- ✅ 不画 Kindle 或 Apple Books 的真 logo（避免 IP 风险）；用 macOS 窗口 chrome 暗示「阅读器」即可
- ✅ 没用 e-ink 灰色滤镜（避免 Kindle slop）
- ✅ 「Apple Books · 1 of 24」chrome 是真实出版数据感（24 章节，第 1 章）
- ✅ pause-and-look signature：书名 「On / Markdown」**断行**——Newsreader 在 30px 大字号下的换行设计，致敬 Penguin Classics 封面排版

**[WHY]**

这一镜是 ACT II 的收尾。两件事必须完成：
1. 6 个 capability 全部展示完毕（counter 6/6 实心）
2. 情绪开始向 ACT III 的高潮 build-up

镜头长度从 3.0 → 2.0s 是刻意的——节奏在加速，观众感知到「我们要到顶峰了」。

---

## SHOT 10 · "THE CONVERGENCE"

**[TIMECODE]** 22.50 — 24.00s (1.5s) `|` **FUNCTION** ACT II → ACT III 的过渡。所有元素归位。准备 slogan。

**[VISUAL]**

22.50s：所有之前的 destination card 已退场。Chrome A/C 开始 fade out（capability counter 已 6/6 完成，使命达成）。

画面中央，md 字符从左侧位置（x=480）滑回正中（x=960），同时尺寸从 220px → 300px。

md 周围的 6 个 capability label（any→md / md→html / html→md / md→docx / md→pdf / md→epub）从远处（圆周 r=380px）逐个浮现，环绕 md 字符成圆形，每 60° 一个，按顺时针顺序排列（顶部从「any→md」开始）。这些 label 是 Mono Bold 14px Smoke（非 active）+ Terracotta（actually new）的 mix。

整体效果：**md 字符是太阳，6 个 capability 是行星。**

但这一镜不需要让观众停留太久——这是过渡镜。

23.80-24.00s：6 个 capability label 同时 fade out（200ms linear），md 字符继续保持在中央，缩小到 180px，准备让位给 slogan。

**[TYPE]**

- 6 个 capability label：JetBrains Mono Bold 14px, letter-spacing 0.16em
  - 前 4 个（any→md / md→html / html→md / md→docx）：Smoke
  - 后 2 个（md→pdf / md→epub）：Terracotta

**[ANIM]**

- 22.50-22.80s · 上一镜 EPUB card 退场，Chrome A/C fade out（300ms linear）
- 22.50-23.00s · md 字符滑回中央 + 放大（500ms expoOut）
- 22.80-23.40s · 6 个 capability label 从 md 周围浮现（每个 60° 位置，r=380px，stagger 80ms each, fade-in 300ms + 微 outward slide 20px）
- 23.40-23.80s · hold（6 个 label 在 md 周围 settle）
- 23.80-24.00s · 6 个 label 同时 fade out（200ms linear），md 字符缩小到 180px（200ms expoOut）

**[AUDIO]**

- BGM: at 23.00s, all-layer swell 开始（L1+L2+L3+L4 → +4dB）
- BGM: at 23.50s, percussion 短暂停顿 1 拍（给 sudden silence 的张力）
- SFX: 6 个 capability label 入场时极弱「click」（-30dB each, staggered）
- SFX: 23.50s 开始 ascending sweep（build-up 到 24.00s）

**[CHROME]**

- A: fade out at 22.50s（counter 已 6/6，使命完成）
- B: ON, 但开始为 ACT III 准备过渡（保持位置不变，但内部 spacing 略微 tighten）
- C: fade out at 22.50s
- D: ON
- E: ON

**[ANTI-SLOP]**

- ✅ 6 个 capability label 不是「围着 md 转一圈」（避免「行星 spinner」的 cyber slop）；是「在固定位置 settle，然后一起 fade」（更克制）
- ✅ Chrome A/C 在使命完成后体面退场（不是「永远在画面上」），这是「为下一幕让位」的好习惯
- ✅ pause-and-look signature：23.40s 时 6 个 label 同时在画面上，按顺时针顺序读，是这部片唯一的「全 capability 全景」一帧——观众如果暂停在此处，能完整看到 6 条管道——这是 marketing 截图的最佳 frame

**[WHY]**

这是一座桥。

ACT II 结束在 22.50s（NEW (06) 刚做完），但 slogan 还需要在 24.00s 才入场——中间这 1.5s 不能是「空白等待」，必须有 narrative motion。

「convergence」的概念：6 条管道做完后，所有 capability 收拢回 md 这个源头。这正是这支片整个故事的 essence——**所有的流，最终都回到源**。

下一镜，让位给 slogan。md 字符缩小到 180px，准备成为 slogan 的「品牌印章」。

---

## SHOT 11 · "ONE SOURCE."

**[TIMECODE]** 24.00 — 26.50s (2.5s) `|` **FUNCTION** ACT III peak first half。slogan 上行入场。情绪 climax。

**[VISUAL]**

md 字符已缩小到 180px，停留在画面中央（y=540）。

24.00s：md 字符**继续向画面 top-left 滑动**到 (x=128, y=88)，缩小到 56px——成为「品牌印章」固定在左上角。这是品牌的归位。

24.20s：画面中央偏上（y=460）开始浮现 hero slogan top line：

```
ONE SOURCE.
```

字体：Newsreader 700, **168px**, letter-spacing -0.03em, line-height 0.95, Ink #1A1A1A
位置：水平居中（x=960），y=460（character baseline）

入场方式：**staggered letter reveal**——10 个字符（O-N-E-space-S-O-U-R-C-E-.）按 30ms stagger 依次入场，每个字符 fade + 12px y slide-down + scale 0.92 → 1.0（260ms expoOut each）。

26.00s：在 slogan 下方 30px 出现一条短 Terracotta rule（320×3px），从中央向两端展开（300ms expoOut）。

26.50s：进入下一镜。

**[TYPE]**

- ONE SOURCE.：Newsreader 700, 168px, Ink, letter-spacing -0.03em, line-height 0.95
- terracotta rule: 320×3px, centered, accent

**[ANIM]**

- 24.00-24.30s · md 字符滑到 top-left（300ms expoOut，size 180 → 56）
- 24.20s · ONE SOURCE. 第一个字符 'O' 入场（260ms expoOut）
- 24.23s · 'N' 入场
- 24.26s · 'E' 入场
- 24.29s · space（无视觉，但 layout 占位）
- 24.32s · 'S'
- 24.35s · 'O'
- 24.38s · 'U'
- 24.41s · 'R'
- 24.44s · 'C'
- 24.47s · 'E'
- 24.50s · '.'（句点）
- 24.20-25.00s · 整个 ONE SOURCE. 完成（10 字符 × 30ms stagger + 260ms each = total ~560ms）
- 25.00-26.00s · hold（让观众读「ONE SOURCE.」）
- 26.00-26.30s · Terracotta rule 出现（300ms expoOut from 0 → 320px）
- 26.30-26.50s · hold

**[AUDIO]**

- BGM: 22.00s 开始的 swell 在 24.50s 达到第一峰（-6dB；全片最响在 27.20s，-4dB）
- BGM: 整组弦乐进入（L5），cello + violin + viola 三层叠加
- **SFX: impact (slogan ONE) at 24.20s — deep bass impact + short reverb tail (-8dB)** ← 这是这支片最强的 SFX cue
- SFX: 极轻的 pen-on-paper stroke at 26.00s（rule 出现时, -22dB）

**[CHROME]**

- A: OFF (已退场)
- B: ON, 但**重要变化**：version chip 此时 cross-dissolve 成新形态——在右上角的同位置，但 chip 的尺寸略大、字号放大（基准 13px，见 visual-audio detail），更突出。同时 Terracotta dot 的 pulse amplitude × 2（强调「v2.0 升级时刻」）
- C: OFF (已退场)
- D: ON
- E: ON

**新增 chrome**：
- md 字符（top-left, 56px, Newsreader 600 + Terracotta dot）正式入驻 corner，成为品牌印章

**[ANTI-SLOP]**

- ✅ slogan 不是「整词 fade-in」（廉价），是 letter-by-letter stagger（电影级）
- ✅ 单字符的 stagger 时间 30ms 是经过计算的——足够看到 cascade，但不会拖慢节奏（如果 60ms 就会显慢）
- ✅ 字号 168px 是经过 layout 验证的——再大会撞 SIX FORMS.（SHOT 12），再小则气势不够
- ✅ pause-and-look signature：「ONE SOURCE.」末尾的「.」是 Terracotta（不是 Ink），呼应 hero md 字符的 Terracotta dot——首尾品牌签名一致

**[WHY]**

这是 emotional climax 的第一半。

「ONE SOURCE.」是这部片的 thesis。如果观众看完整支片只记住一句话，就是这一句。

让 md 字符在此刻退到 top-left 是策略性的——slogan 是主角，md 是品牌印章。两者不抢戏。

下一镜，SIX FORMS. 落下，thesis 完整。

---

## SHOT 12 · "SIX FORMS."

**[TIMECODE]** 26.50 — 29.00s (2.5s) `|` **FUNCTION** ACT III peak second half。slogan 下行 + capability map 完整呈现。整支片的 emotional resolution。

**[VISUAL]**

26.50s：ONE SOURCE. 仍在画面上方位置（y=460）。

画面下半部分（y=720）开始入场 hero slogan bottom line：

```
SIX FORMS.
```

字体：Newsreader 700, 168px, letter-spacing -0.03em, line-height 0.95, **Terracotta #C2410C**
位置：水平居中（x=960），y=720（character baseline）

入场方式：与 SHOT 11 镜像——staggered letter reveal，9 个字符 + 1 个 .（共 10），每个 30ms stagger。

入场细节：每个字符是 fade + 12px y **slide-up**（而不是 SHOT 11 的 slide-down，方向对称）+ scale 0.92 → 1.0（260ms expoOut each）。

27.20s：SIX FORMS. 完成，整个 slogan 双行 typography 完整。

27.20-27.80s：在 SIX FORMS. 下方 30px 处，出现 6 个 capability pills，依次入场：

```
[any→md] [md→html] [html→md] [md→docx] [md→pdf ★NEW] [md→epub ★NEW]
```

每个 pill：
- 字体：JetBrains Mono Bold 14px, letter-spacing 0.16em
- 大小：10px×18px padding, 1.5px border
- 前 4 个：Ink text + Ink border + transparent background
- 后 2 个（NEW）：Terracotta text + Terracotta border + Mist (#F2EDE4) background + 右上角 -8/-10px 处 Terra Hot 「NEW」mini badge

每个 pill 间距 14px。整组水平居中（x=960），y=820。

入场：从左到右 staggered，每个 80ms delay，fade-in + 4px y slide-up (300ms expoOut)。

27.90-28.30s：副标行入场（y=890）：

```
md 是源代码，万物是产物。
```

字体：Noto Serif SC italic 26px, Ink, letter-spacing 0.04em
水平居中。

入场：fade-in + 8px y slide-up (400ms expoOut)。

28.30-29.00s：整体 hold。这是这部片最静态的一帧——所有元素到位，让观众"读完它"。

**[TYPE]**

- SIX FORMS.：Newsreader 700, 168px, Terracotta, letter-spacing -0.03em, line-height 0.95
- pills：JetBrains Mono Bold 14px, letter-spacing 0.16em, 1.5px border
- 副标：Noto Serif SC italic 26px, Ink, letter-spacing 0.04em

**[ANIM]**

- 26.50-27.20s · SIX FORMS. 字符 stagger（同 SHOT 11 镜像）
- 27.20-27.30s · short hold
- 27.30-28.00s · 6 pills cascade（每 80ms stagger，末个 27.70s 入场、28.00s 落定）
- 27.90-28.30s · 副标入场（400ms）
- 28.30-29.00s · 整体 hold

**[AUDIO]**

- BGM: 26.50s peak swell 持续，至 27.20s 达到全片最响（-4dB）
- BGM: 27.20s 后 BGM 开始 sustain（不再增强，但保持 peak intensity）
- **SFX: impact (slogan SIX) at 26.50s — deep bass impact，比 ONE 镜的 impact 稍重半音 (-7dB)**
- SFX: 6 个 pills 入场时 staggered metallic clicks（每个 -24dB, 50ms）
- SFX: 27.90s 极轻 pen flourish（副标入场）

**[CHROME]**

- B: ON, version chip 持续
- D: ON, watermark 持续
- E: ON
- md 印章 (top-left): ON

**[ANTI-SLOP]**

- ✅ ONE SOURCE. 是 Ink, SIX FORMS. 是 Terracotta——分别代表「源」和「物」的色彩对比，不是装饰用色
- ✅ 6 pills 中 NEW 那两个 background 是 Mist #F2EDE4（色板内极淡 tint），不是「橙色填充」——克制
- ✅ NEW mini badge 在 pill 的右上角 -8/-10px 突出位置，但只有 9px 字号——细节签名的标准位置
- ✅ 副标用「，」中文逗号 + 句号「。」——是中文排版的尊重
- ✅ 这一帧（28.30s）是这支片的「marketing 用最完整一帧」——可以截图作为 thumbnail / X 海报 / 公众号封面图，所有信息都在一帧里：slogan + 6 capability + 副标 + 品牌印章 + version

**[WHY]**

这是 resolution 镜。

如果 SHOT 11 是 thesis（ONE SOURCE.），SHOT 12 就是 antithesis + synthesis（SIX FORMS. 加上完整 capability map）。

观众在这一帧 27.50s 时，应该一边听着弦乐 peak，一边视觉上 fully absorbed by typography——这是这部片最值得的 5 秒。

下一镜是收尾，让弦乐 decay，让 md 印章独自闪耀。

---

## SHOT 13 · "SIGN-OFF"

**[TIMECODE]** 29.00 — 30.00s (1.0s) `|` **FUNCTION** 结尾。让所有 slogan 元素退场，留下 md 印章独自闪耀。品牌印记。

**[VISUAL]**

29.00s：SIX FORMS. + 6 pills + 副标开始 hold-in-place。

29.20-29.60s：ONE SOURCE. + SIX FORMS. + 6 pills + 副标缓慢 fade out（每个 400ms linear，**不要 stagger**，是同步淡出——形成「画面在沉淀」的感觉）。

29.40s：top-left 的 md 印章字符从 56px 缓慢放大到 88px，同时位置从 (128, 88) 滑向画面中央 (960, 540)——这是 md 的「最后回归」。

29.40-29.80s：md 字符在画面中央 settle，size 88px, color Ink + Terracotta dot。

29.80-30.00s：md 字符下方 30px 出现一条短 Terracotta rule（120×2px，比 SHOT 03 短，更精致），从 0 长成。

30.00s：所有元素到位。最后一帧是：

```
                                                                  ● HUASHU-MD-HTML · v2.0
                                                                                              (top-right chrome)


                                            md.                   ← Newsreader 600, 88px, Ink + Terracotta dot
                                          ───                     ← Terracotta rule, 120×2px

                                                                                CREATED BY HUASHU-DESIGN
                                                                                              (bottom-right watermark)
```

整个画面只有 4 个可见元素加 paper texture：md 印章、accent rule、top-right chrome、bottom-right watermark。所有其他全空。

**[TYPE]**

- md.：Newsreader 600, 88px, Ink + Terracotta dot
- accent rule: 120×2px Terracotta

**[ANIM]**

- 29.00-29.20s · 上一镜 hold（让观众完整吸收）
- 29.20-29.60s · ONE SOURCE. + SIX FORMS. + 6 pills + 副标同步 fade out（400ms linear, 同步）
- 29.40-29.80s · md 印章放大 + 滑到中央（400ms expoOut, size 56 → 88, position (128,88) → (960,540)）
- 29.80-30.00s · accent rule 展开（200ms expoOut, 0 → 120px）
- 30.00s · final hold（如果有 loop，loop 回 00.00s）

**[AUDIO]**

- BGM: 29.00s 开始 decay 进入 L6（全部 layers 渐弱）
- BGM: 29.40s 弦乐 fade，留下 piano + reverb tail
- BGM: 30.00s, 一切归于 silence + room tone
- **SFX: final stamp / sign-off at 29.40s（ink stamp + soft reverb, -14dB）**——md 落到中央时
- SFX: 极轻 paper rustle at 29.80s（accent rule 入场）

**[CHROME]**

- B: ON, 持续
- D: ON, 持续
- E: ON, 持续
- 其他全部 OFF

**[ANTI-SLOP]**

- ✅ 不用「Thank you」「Made with love」之类 sign-off 文字（廉价）
- ✅ 不用 logo 大放大（不需要）
- ✅ md 印章是这支片整个故事的真正主角，最后让它独自留在画面中央，是 resolution 的最简形式
- ✅ pause-and-look signature：最后一帧的 md. 在 88px Newsreader 字体下，Terracotta dot 是整个画面的视觉焦点——观众的眼睛会自然停留在这个 dot 上，然后看到下方的 accent rule，再到 top-right 的 version chip。这条「视线动线」是 visual hierarchy 设计的成功
- ✅ silence 在最后 0.2s 给画面留 breathing room

**[WHY]**

整部片始于一个空白页面，终于一个 md 印章 + 一抹赤陶橙。

这是首尾呼应（visual rhyme）：
- 0.0s：blank ivory page（空）
- 30.0s：ivory page + md（满）

观众从「空」走到「满」，但「满」其实只是一个 `md.` 字符——这就是「source-of-truth」的视觉宣言：**一切源于一个简单的 md。**

如果整部片让观众记住一帧，我希望是这一帧。

---
