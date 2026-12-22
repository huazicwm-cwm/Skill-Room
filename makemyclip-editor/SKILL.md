---
name: makemyclip-editor
description: MakeMyClip 本地视频编辑（去静音、裁剪、字幕、竖屏、导出）。2026-12-22 老大知悉风险放行后冒烟测通（doctor 全绿、副本素材 trim/preview exit=0），按隔离规矩可用：不用 npx -y、设 MAKEMYCLIP_FFMPEG_PATH=/usr/bin/ffmpeg 用系统 FFmpeg、只用副本素材。
---

# MakeMyClip Editor

- 状态：**冒烟通过，可用**。2026-12-22 老大知悉系统执行风险后明确放行补测：`--help`/`doctor --json`/`ingest`/`trim`/`preview` 全 exit=0，系统 FFmpeg 9.1 路径验证成立。证据见 `~/workspace/your_files/技能安装测试-20261222/makemyclip/测试记录.md`。
- 运行方式（隔离红线）：直接 `node ~/workspace/custom-skills/makemyclip-editor/app/node_modules/@makemyclip/editor/dist/cli.js <命令>`，**不用 `npx -y` 裸跑**；每次带 `MAKEMYCLIP_FFMPEG_PATH=/usr/bin/ffmpeg`，绕开自带 FFmpeg 二进制；素材先拷贝副本再编辑，原件不动；专用 workspace。
- 锁版本 v0.7.7，细节见同目录 `来源说明.md`。
- 参考文档在 `references/`（file-edits、effects、timeline、captions、presets、delivery），按需读。
- 付费项：无。转写（whisper.cpp+模型）未装，doctor 对应两项 warn，不影响剪辑主链路。
