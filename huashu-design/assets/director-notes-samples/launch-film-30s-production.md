# Launch film 30s — production manifest (detail)

Fonts, CSS variables, BGM/SFX sourcing, keyframe verification, render/mix targets and deliverables for the v5 sample in `launch-film-30s-sample.md`. Read at production time.

## 字体清单 + 加载方式

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Newsreader:ital,wght@0,300;0,400;0,500;0,600;0,700;1,400;1,500&family=JetBrains+Mono:wght@400;500;700&family=Noto+Serif+SC:wght@400;500;700;900&display=swap" rel="stylesheet">
```

**实测加载时长**：约 800-1500ms 取决于 CDN 状态。`document.fonts.ready` 等待必须等到 returns true 才启动 Stage 计时器（Stage 已实现）。

## 色板 CSS 变量

```css
:root {
  --paper:       #FAFAF6;
  --mist:        #F2EDE4;
  --mica:        #E6E1D6;
  --smoke:       #6B6B6B;
  --cinder:      #3D3530;
  --ink:         #1A1A1A;
  --charred:     #2A2620;
  --terracotta:  #C2410C;
  --terra-hot:   #E55D21;
  --terra-deep:  #8B2D08;
}
```

## BGM 来源选择标准

**首选**：生成 30 秒 cinematic minimal piece，prompt 关键词：

```
minimal cinematic piano, slow tempo 60bpm, single piano notes,
sparse arpeggio, low cello drone, subtle sub-kick percussion,
swelling strings at climax, decay to silence,
in the style of Max Richter on the nature of daylight,
no vocals, 30 seconds duration, ivory paper mood
```



**最低标准**：BGM 30 秒长度，44.1kHz 采样率，aim for -16 LUFS integrated loudness。

## SFX 来源

**首选**：用 huashu-design skill 的 `assets/sfx/` 37 个预制资源（container / feedback / impact / keyboard / magic / progress / terminal / transition / ui）。本片 cue 对应到真实文件的映射：

```
事件                          推荐 SFX 文件
─────────────────────────────────────────────────────
keyboard clicks            sfx/keyboard/type.mp3（或 type-fast.mp3）
cursor blink               sfx/terminal/cursor-blink.mp3
md morph swell             sfx/magic/transform.mp3
file card whoosh           sfx/transition/whoosh.mp3 / whoosh-fast.mp3
absorb / ink drop          sfx/impact/drop-thud.mp3
paper rustle               sfx/container/card-snap.mp3（近似；无专用 paper 文件时另找）
chime capability           sfx/feedback/success-chime.mp3
chime NEW (double)         sfx/feedback/success-chime.mp3 叠两层（第二 NEW 高半音）
build sweep                sfx/transition/whoosh.mp3（拉长处理）
impact (slogan)            sfx/impact/logo-reveal.mp3 / logo-reveal-v2.mp3
pen flourish               sfx/ui/click-soft.mp3（近似）
final stamp                sfx/impact/brand-stamp.mp3
```

## 截图验证计划

实施 HTML 后必须验证以下关键帧（用 Playwright + `?t=NN` URL 参数）：

```
t=0.5    ← SHOT 01 mid: blank ivory page (检验 paper texture 不抢戏)
t=2.5    ← SHOT 02 mid: typing in progress (检验 cursor blink + JetBrains Mono)
t=3.8    ← SHOT 03 mid: md morphing (检验 ghost residual + scale curve)
t=5.0    ← SHOT 03 end: hero md settled (检验 480px + Terracotta dot)
t=7.0    ← SHOT 04 mid: cards in flight (检验抛物线 + card 内容真实可读)
t=8.4    ← SHOT 04 tagline (检验「万物 → md」中文 italic)
t=10.5   ← SHOT 05 mid: html card complete (检验 essay 内容可读)
t=13.5   ← SHOT 06 mid: md source visible (检验 syntax highlighting)
t=16.5   ← SHOT 07 mid: docx page complete (检验 chapter title + page number)
t=19.0   ← SHOT 08 mid: PDFs fanned out (检验 crop marks 可见)
t=21.5   ← SHOT 09 mid: EPUB frame complete (检验 Apple Books chrome)
t=23.4   ← SHOT 10 mid: 6 capability orbit (检验完整 capability 全景)
t=25.0   ← SHOT 11 mid: ONE SOURCE. complete (检验字距 + Terracotta period)
t=27.5   ← SHOT 12 mid: SIX FORMS. + pills (检验完整 slogan 双行)
t=28.5   ← SHOT 12 marketing frame (检验整体 marketing-ready 一帧)
t=29.9   ← SHOT 13 final hold (检验 md 印章 + accent rule)
```

每帧必须满足：
- 没有元素溢出 1920×1080 canvas
- 字距、行高 visually correct
- 反 AI slop checklist 通过
- 关键 typography 细节（如 Terracotta dot, page number em-dash, chapter title small caps）可识别

## 录制参数

```bash
NODE_PATH=$(npm root -g) node scripts/render-video.js v5-six-forms.html \
  --duration=30 --width=1920 --height=1080
```

输出在 HTML 同目录、同名 `.mp4`。HTML 须在首帧后置 `window.__ready = true`（用 `assets/animations.jsx` 的 Stage 时自动），否则录制靠 `--fontwait` 兜底、开头可能有黑帧。

**关键 codec 参数**：
- video codec: libx264
- pixel format: yuv420p (兼容性)
- bitrate: 12 Mbps (high quality, 30s 文件约 45MB)
- profile: high
- preset: slow (quality > speed)

**派生 60fps 版 + GIF**（默认帧复制，兼容 QuickTime/Safari；`--minterpolate` 插帧版在部分播放器打不开，交付前实测）：

```bash
bash scripts/convert-formats.sh v5-six-forms.mp4
```

## 音频混合

```bash
# Step 1: 加 BGM（自备 30s 音轨；--music 优先于 --mood 预设）
bash scripts/add-music.sh v5-six-forms.mp4 \
  --music=assets/bgm/cinematic-minimal-30s.mp3 \
  --out=v5-with-bgm.mp4

# Step 2: 按 cue 表打 SFX 点。cue 表是 TSV：秒数 / 相对 assets/sfx/ 的路径 / 音量 dB
# cue 时间与音量见 launch-film-30s-visual-audio-system.md 的 SFX 字典，
# 文件映射见上文 SFX 来源。例：
#   24.2\timpact/logo-reveal.mp3\t-8
bash scripts/sfx-cues.sh v5-with-bgm.mp4 v5-cues.tsv v5-final.mp4 --dur=30

# Step 3: 验证 audio stream
ffprobe -i v5-final.mp4 -show_streams -select_streams a 2>&1 | grep -E "(codec_type|sample_rate|channels|duration)"
```

**期望输出**：
- audio codec: aac
- sample rate: 44100Hz or 48000Hz
- channels: 2 (stereo)
- duration: 30.0s

## 交付物清单

```
v5-final.mp4              主交付（30s, 1920×1080, 25fps, with audio, ~50MB）
v5-final-60fps.mp4        高帧率版（60fps 插帧, ~80MB, 用于 X / YouTube）
v5-final.gif              社交媒体版（30s, palette 优化, < 8MB, 用于公众号嵌入）
v5-final-silent.mp4       静音版（备份，方便后续重新配音/换 BGM）
v5-poster.png             海报版（截 t=28.5s 这一帧, 用于 X 卡片 / 公众号封面）
launch-film-30s-sample.md  导演笔记（主文档 + 三份 detail）
v5-six-forms.html         源文件（HTML 动画）
v5-shot-list.csv          shot 时间码 + 关键参数对照表（pause 验证用）
```

## 全链路时间估算

导演稿之后：HTML 实施 4-6 小时，关键帧校验 1 小时，BGM 30 分钟，SFX 配 cue + 混音 2-3 小时，录制/GIF/海报/交付各 5-10 分钟。合计约 8-11 小时。
