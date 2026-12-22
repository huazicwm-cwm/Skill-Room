# Launch film 30s — visual & audio system (detail)

Full system spec for the v5 sample in `launch-film-30s-sample.md`. Read when implementing or checking a frame against the system. The anti-slop checklist lives in the main document.

## 完整色板

不是 3 色，是 10 色。每一色都有**功能定义**（不是「好看就用」）。

```
名称            HEX        作用                           占画面比例上限
─────────────────────────────────────────────────────────────────────
Ivory paper    #FAFAF6    主底色（象牙白，一抹温度）         60-70%
Mist           #F2EDE4    次级背景层（card 阴影下的微暗）    < 15%
Mica           #E6E1D6    细线 / 分隔符 / 卡片边框          < 5%
Smoke          #6B6B6B    次级文本 / metadata             < 5%
Cinder         #3D3530    次级深色（深褐黑，不是纯黑）       < 10%
Ink            #1A1A1A    主黑 / 主文本                    20-25%
Charred        #2A2620    极深褐黑（封面卡专用）            < 5%
Terracotta     #C2410C    主 accent（Anthropic 调）         5-8%
Terra Hot      #E55D21    高光 variant（仅 NEW 标签亮起一瞬）< 1%
Terra Deep     #8B2D08    阴影 variant（赤陶橙投影）         < 1%
```

**铁律**：
- 任何一镜不出现以上 10 色之外的颜色。**没有「这一镜临时加点冷灰」**。
- 赤陶橙系（Terracotta + variants）三色合计占画面 < 10%，否则视觉过载。
- 文本只用 Ink / Cinder / Smoke / Terracotta；Charred 深底上（SHOT 06、09）例外，用 Ivory / Mica。

## 字体系统

```
字号层级        字体                  weight    用途                       字距 (em)
────────────────────────────────────────────────────────────────────────────────────
Display XXL    Newsreader            700       slogan 顶字（168px，SHOT 11/12 layout 验证值）         -0.030
Display XL     Newsreader            700       capability number（48px）   -0.020
Display L      Newsreader            600       hero md 字符（300-480px）   -0.040
Display M      Newsreader            600       chapter title (32-44px)     -0.015
Body L         Newsreader            400       essay 正文 (18-22px)         0
Body M (zh)    Noto Serif SC         500       中文 sub-line (20-36px)     +0.04
Italic         Newsreader italic     400       引语、副标                   +0.01
Mono S         JetBrains Mono        500       标签 / capability counter   +0.18
Mono XS        JetBrains Mono        700       NEW / version chip (11-14px) +0.22
Caret          (block 3px wide)      —         typing cursor               —
```

**字体加载策略**：
- Google Fonts 预连接 `<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>`
- 单一 `<link>` 请求合并所有 weights，减少 round-trip
- 录制 MP4 前必须 `document.fonts.ready` 完成才开始计时（Stage 已实现）

## 网格系统

**主画布**：1920 × 1080

**外边距（safe zone）**：80px 上下左右

**主内容区**：1760 × 920

**12-column grid**：column-width = 132px，gutter = 16px

**Baseline grid**：8px 基础律。所有 vertical position 必须是 8 的倍数（除非有特殊视觉理由）。

**黄金分割锚点**：
- 上 1/3 线：y = 360
- 下 1/3 线：y = 720
- 中线：y = 540（hero md 默认 anchor）
- 黄金分割上：y = 412
- 黄金分割下：y = 668

**关键安全区**：
- 顶部 60px 内：chrome 元素区（capability counter, version chip）
- 底部 60px 内：watermark / metadata 区
- 中央 800×600 区域：hero 锚点区；destination card 与 slogan 可伸到 safe zone 边缘

## 动画系统

**Easing 库**（共 4 条，禁用其他）：

```
名称           曲线公式                            用途
──────────────────────────────────────────────────────────────────
expoOut       1 - 2^(-10t)                       默认 ease（90% 的入场用这个）
overshoot     cubic-bezier(0.34, 1.56, 0.64, 1)  NEW 标签弹出 / 按钮浮现
linear        t                                   底色 fade / paper texture 移动
expoIn        2^(10(t-1))                        退场 ease（10% 的出场用这个）
```

**Duration 字典**：

```
事件类型                  持续时间      备注
────────────────────────────────────────────────────────
字符 stagger              30-50ms       打字效果 / slogan 字符依次出现
小元素入场                300ms         file card / pill / chip
中元素入场                500ms         destination card / capability number
hero 元素入场             700-900ms     md 字符 morph
slogan 字符入场           ~560ms         "ONE SOURCE." 整体
scene 之间过渡            300ms 重叠    cross-dissolve + scale
退场                      200-300ms     出场永远快于入场
```

**Stagger 法则**：
- 多元素同时进场时，相邻元素 delay 30-80ms（不是 0，也不超过 100ms）
- 6 个 pill 进场：每个 delay 80ms（首尾相差 400ms，SHOT 12）
- slogan 字符进场：累计 stagger 280ms（每个 ~30ms × 10 字符）

**Scene 之间过渡**：
- 永远是 **cross-dissolve + soft scale**（不切换硬切）
- 上一镜在末尾 300ms 内：opacity 1 → 0, scale 1 → 0.96
- 下一镜在开头 300ms 内：opacity 0 → 1, scale 1.04 → 1
- 两镜重叠 300ms（在时间轴上 Sprite end 比下一镜 start 大 0.3s）

## Chrome 元素（贯穿全片）

这些是 **持续在画面里的小东西**，提供「这是一支完整的片子」的感觉。

**Chrome A · top-left · capability counter（05.3-22.5s）**

```
   ┌─────────────┐
   │  ●  CAPABILITY · 01  │     pulse dot (terracotta) + label
   │  ●○○○○○  │     6-dot progress (filled = current)
   └─────────────┘
```

- 字体：JetBrains Mono 12px，letter-spacing 0.24em
- 颜色：Ink for label, Terracotta for current dot, Mica for upcoming dots
- 动画：每次切 scene 时，下一个 dot 从空心 → 实心（500ms expoOut）

**Chrome B · top-right · version chip（04.5-30s）**

```
   ╔═════════════════════════╗
   ║ ● HUASHU-MD-HTML · v2.0 ║
   ╚═════════════════════════╝
```

- 字体：JetBrains Mono 13px Bold，letter-spacing 0.22em
- 颜色：Terracotta dot + Ink label
- 入场：04.5s 时整体 fade-in 600ms（SHOT 03）
- pulse dot：每 4 秒做一次极弱呼吸（opacity 1 → 0.6 → 1, 1500ms ease-in-out）

**Chrome C · bottom-center · timeline ticker（09.8-22.5s）**

```
   any→md  ━━━━●━━━━━━━━━━━━  md→html  ─  html→md  ─  md→docx  ─  md→pdf  ─  md→epub
```

- 字体：JetBrains Mono 11px，letter-spacing 0.18em
- 当前 capability 用 Terracotta + bold，其他用 Smoke
- 一条横线连接 6 个名字，进度点（●）随时间从左滑到右
- 入场：09.8s 时整条 fade-in 500ms（SHOT 05）

**Chrome D · bottom-right · watermark（SHOT 04 起持续；SHOT 01-02 隐藏）**

```
   CREATED BY HUASHU-DESIGN
```

- 字体：JetBrains Mono 10px，letter-spacing 0.24em
- 颜色：Ink #1A1A1A at 32% opacity
- 完全静态，不动

**Chrome E · 极淡 paper texture（持续）**

- SVG 噪点 + 极慢的 0.3% scale 呼吸
- opacity ≤ 0.04
- 录像时几乎看不见，但能让画面有「呼吸」

## 音频系统

### BGM 层级

强度随 envelope 走：入场极弱，capability 段逐层累积，22.5s 起 swell，27.2s 全片最响（-4dB），sustain 到 29s 后 decay。

**层级**：

- **L0 · Room tone**（00-30s）：极弱 background noise，给画面「不死寂」的呼吸感
- **L1 · Piano single note**（01.5s 起）：单一钢琴音，慢慢累积（SHOT 02 第一音 -22dB，SHOT 03 第二、三音 -20/-18dB）
- **L2 · Piano arpeggio**（05.0s 起）：钢琴琶音入场，给「拾起节奏」的感觉
- **L3 · Cello drone**（09.0s 起）：低频弦乐铺底，给「重量」
- **L4 · Pulse**（18.0s 起）：极弱 sub-kick，4/4 节奏（不是 dance beat，是 cinematic pulse）；23.5s 短暂停一拍
- **L5 · String swell**（22.5-27.2s）：整组弦乐 swell 到 climax，27.2s 后 sustain
- **L6 · Decay + reverb tail**（29-30s）：所有层级 decay，留下钢琴 + reverb

**风格目标**：Max Richter 的 *On the Nature of Daylight* + Ólafur Arnalds 的 *Re:member* + Jóhann Jóhannsson 的 *Orphée*

### SFX 字典

```
Cue                          时间        类型               音量
────────────────────────────────────────────────────────────────────
keyboard click               02.2-02.85   keypress × 13     -18dB（每次 30ms）
cursor blink                 01.5-03.0   subtle tick        -28dB
md morph swell               03.0-03.2   soft whoosh + bloom -16dB
file card whoosh × 6         05.6-07.6   short whoosh       -20dB（每次 200ms）
absorb / ink drop             ~07.6   "absorb" splash    -16dB
paper rustle                 07.6-08.2   paper turn         -22dB
chime: capability 02 →        09.0       single chime tone  -18dB
chime: capability 03 →        12.0       single chime tone  -18dB
chime: capability 04 →        15.0       single chime tone  -18dB
chime: NEW (05)               17.7       double chime + glow -14dB
chime: NEW (06)               20.7       double chime + glow -14dB
build sweep                  23.5-24.0   ascending sweep    -10dB
impact (slogan ONE)          24.2        deep impact         -8dB
impact (slogan SIX)          26.5        deep impact         -7dB
pen flourish                 26.0 / 27.8   pen on paper        -22dB
final stamp / sign-off       29.4   ink stamp           -14dB
period bloom                 04.1       subtle bloom        -20dB
micro ticks (card lines)     10.1-10.8  tick per line       -26dB
label clicks (convergence)   22.8-23.4  click × 6           -30dB
pill clicks                  27.3-27.7  metallic click × 6  -24dB
window click (EPUB frame)    21.2       macOS window click  -24dB
```

**SFX 频段隔离**（防止互相打架）：
- BGM 占低频 (40Hz-2kHz)
- SFX whooshes / chimes 占中高频 (2kHz-8kHz)
- SFX impacts 占低频 sub (40Hz-120Hz) — 与 BGM cello 重叠但 BGM 同时 duck -3dB
