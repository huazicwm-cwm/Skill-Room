# 设计风格库：网页 20 + PPT 20 + 信息图 20 + App 12 + 中文与东亚 12 + 小红书 8（HTML 原生优先，每种都有样张）

92 种风格的索引与通用规则在本文件；每种的参考、视觉 DNA、HTML 实现、字体与样张路径在分区明细文件里（见文末 Detail Files），选定或抽中某号后再读对应条目，不要整库通读。

定位：这是**没思路时翻的弹药，不是必须从这里选的清单**。用户给了内容/品牌/参考，设计就从那里展开，别套库。skill 的职责是帮用户规避最差，不是规定好设计长什么样——好设计从用户的真实需求里长出来。

本库基于对全球 10 大网站类型 + 10 大演示类型、各 top5 公认最佳设计（共 100 个真实案例）的调研反推。每种都标了「纯 HTML/CSS 无生图」下的**还原度**：用户默认无生图能力、default 全走 HTML 时，大胆风格若靠粒子/光影/手绘，半场会直接清零、只剩极简，这是「default 千篇一律」的根因，所以本库按 HTML 能不能真做出来选款和标注。

## 这个库怎么用

0. **先看样张，再读文字。** 每分区一张总览 `assets/style-specimens/sheet-<web|ppt|info|app|east|xhs>.jpg`，索引表末列是单张大图（同名 .html 是源码，可直接读 CSS 学做法；路径前缀 `assets/style-specimens/`）。只读名字做出来的是对这个风格的平均印象。样张里的题材和数字都是虚构的，借版式与气质，不是内容。
1. **先按输出类型选分区**，判据是产出形态不是题材：可点击的站点→网页；要翻页→PPT；一张（或一组）以数据为主角、能脱离交互独立阅读的图→信息图；App/移动端原型→App；小红书图文/封面/轮播→小红书（每个样张同时是模板）。**中文与东亚 12 种跨媒介**，任何形态都可来选，中文内容尤其值得。拿不准时：Dashboard 原型走网页（它是产品界面）；一页 deck 里嵌的数据页仍走 PPT（它要翻页）。
2. **温度**：每种标 `大胆 / 中性 / 安静`，**故意让大胆款占多数**——模型的确定性偏差天然偏安静极简，库的配比要把它往大胆推。本库是三方向里「秒数轮盘」的池子（`references/directions.md`）；最佳设计师、现实参照两套逻辑没思路时也可以来翻。三个方向不要都落在同一种气质（如都是「米白+留白+一个点缀色」）。
3. **编号即顺序**：索引表编号 = 条目在分区内的出现顺序 = 样张文件名编号 = 总览图格子编号，秒数轮盘按此抽号（对应分区抽一号，中文与东亚再抽一号）。东亚分区不按温度分组，顺序照旧不要重排。
4. **还原度**：≥90% 闭眼做；70–90% 主体可做、个别细节降级；<70%（如 Memphis 做旧纹理、巨幅剖面手绘 55%、地图即主角 65%）必须在产出里**明确标注哪部分用纯色块降级**，不假装能做出原版质感；明细条目里写了「拿不到素材就换风格」的（剖面、地图），不要硬做、绝不手绘假地图。
5. **字体**：明细里给的是开源替代（Inter/Geist/Manrope/Space Grotesk/Fraunces/Playfair 等），不要写付费字体（Söhne/Circular 等）。
6. 需要真照片的风格（深色画廊、白盒画廊、地图即主角等），样张里是诚实的占位，真做时先取图。

## 色彩推导协议（用任何风格前先走这三步）

**明细条目里的 hex 是示例锚点，不是配方。** 同一风格用于不同内容，应通过本协议推导出不同色值——直接复制条目 hex，只是在生产品味更好的 slop：写死配方让 100 个用户拿到 100 份同色产出，色彩的信息量归零；推导让色彩成为「这个内容独有」的证据。

**字体同理**：条目里的字体名也是示例锚点。选定风格后，display+body 配对先过 `references/typography.md` 的配对逻辑与「已被用烂名单」——**名单与条目冲突时以 typography.md 为准**（如条目写 Fraunces，按名单换平替）。

### 三步法：采样 → 收敛 → 论证

| 步骤 | 做什么 | 为什么 |
|------|--------|--------|
| **1. 采样** | 主色从三个来源取，不凭空发明：①品牌资产（logo/已有 VI 直接吸色）②内容真图（产品截图/摄影素材里的主导色）③文化语境（内容主题自带的色彩记忆，见下表） | 凭空选色=从模型先验里抽签，抽出来的永远是那几个网红色；从内容里采的色天然带「为什么」 |
| **2. 收敛** | 用 oklch 把调色板压到 **2–3 个有彩色 + 1 组中性色**。中性色写成明度序列（如 L 0.15/0.35/0.65/0.92/0.98），有彩色之间拉开 oklch 色相角 H ≥60° 或明度 L 差 ≥0.3 | 色多必乱；oklch 的 L 通道感知均匀，明度序列写出来就是层级系统，比一堆孤立 hex 可推理 |
| **3. 论证** | 一句话写出「为什么是这个色」，写进产出注释或交付说明。例：「主色取自用户 logo 的赭石，压低 chroma 到 0.08 模拟油墨」 | **写不出这句话=你在抄配方。** 论证是防 slop 的自检门，不是仪式 |

### 印刷色质感：为什么低饱和比纯屏幕色高级

油墨印在纸上永远达不到屏幕 RGB 的最大饱和度——CMYK 色域更窄、纸张吸墨、环境光反射，都会把颜色「压灰」。人眼几十年被印刷品训练出的「高级感」，本质是这层物理灰度。屏幕设计里刻意压 chroma，等于借用印刷的质感记忆。

| 用途 | oklch chroma 参考 | 效果 |
|------|------------------|------|
| 大面积底色 | 0.01–0.04 | 纸感、不刺眼 |
| 品牌主色/强调 | 0.08–0.15 | 油墨感，够醒目但不塑料 |
| 小面积点睛（按钮/链接） | 0.15–0.22 | 保留活力，仅限小面积 |
| >0.25 满版铺 | 慎用 | 屏幕荧光感，只适合 Wrapped/糖果这类刻意「电子原生」的风格 |

### 文化语境速查：同一色相，不同语境

选色不只是选色相，是选它背后的文化坐标。同是「红」，落点差之千里：

| 色相 | 语境 A | 语境 B | 差在哪 |
|------|--------|--------|--------|
| 红 | 故宫朱红（偏橙、带灰，oklch 低 L 低 C，比可乐红更暗更浊）→ 传统/庄重 | 可乐红（高饱和正红）→ 消费/兴奋 | chroma 一降，从货架跳到宫墙 |
| 蓝 | 日本蓝染/琉璃绀（深、偏紫灰）→ 手工/沉静 | 科技蓝 #0066FF 系 → SaaS/效率 | 后者是模型最爱的默认蓝，用之前先问自己是不是在抽签 |
| 绿 | 抹茶/苔绿（黄相、低饱和）→ 自然/日式 | 荧光绿 #39FF14 → 终端/hacker | 同为绿，一个喝茶一个敲代码 |
| 黄 | 藤黄/芥末（带棕灰）→ 复古印刷 | 警示黄/Mailchimp 黄 → 醒目/玩味 | 灰度决定它是旧书页还是安全帽 |
| 白 | 奶油纸白 #F5F0E8 → 出版物/暖 | 纯白 #FFF → 实验室/瑞士 | 底色的 2% 色温差就是气质分野 |

## 92 种索引（编号 · 温度·还原度 · 适配首项 · 样张）

适配只列首项帮定位，完整适配、视觉 DNA 与 HTML 实现在分区明细。样张路径前缀 `assets/style-specimens/`，总览图在各分区标题行。

### 网页风格库（20种） `sheet-web.jpg` → `design-styles-web.md`

| # | 风格 | 温度·还原 | 适配（首项） | 样张 |
|---|------|----------|-------------|------|
| 1 | 媒体级粗野主义 Editorial Brutalism | 大胆·98% | 媒体/内容出版 | `web/01-editorial-brutalism.jpg` |
| 2 | 新粗野主义撞色信息流 Neo-Brutalism | 大胆·95% | 媒体/内容站 | `web/02-neo-brutalism.jpg` |
| 3 | 孟菲斯复古拼贴最大化 Memphis Maximalism | 大胆·72% | 电商概念店 | `web/03-memphis-maximalism.jpg` |
| 4 | 糖果色凸起立体按钮游戏化 Friendly Geometric Candy | 大胆·85% | 教育语言学习 | `web/04-friendly-candy.jpg` |
| 5 | 纯CSS几何插画+响应式变形彩蛋 Pure-CSS Art | 大胆·80% | 个人主页 | `web/05-pure-css-art.jpg` |
| 6 | 巨型字黑白高对比时装大字报 Bold Big-Type Editorial | 大胆·88% | 电商时尚 | `web/06-bold-big-type.jpg` |
| 7 | 复古未来太空图录 Cosmic Retro-Futurism | 大胆·75% | AI产品发布站 | `web/07-cosmic-retro-futurism.jpg` |
| 8 | 电影感声波可视化 Cinematic Sound-Viz Dark | 大胆·72% | 音频/语音AI产品 | `web/08-cinematic-sound-viz.jpg` |
| 9 | 像素游戏横版叙事 Pixel-Game Side-Scroller | 大胆·70% | 创意简历/作品集 | `web/09-pixel-side-scroller.jpg` |
| 10 | 包豪斯几何标志+扁平插画系统 Bauhaus Geometric | 中性·90% | 教育课程站 | `web/10-bauhaus-geometric.jpg` |
| 11 | 暗色双色侧栏开发者作品集 Dark Editorial | 中性·96% | 作品集个人主页 | `web/11-dark-editorial.jpg` |
| 12 | 暖色出版物 Warm Editorial | 中性·97% | AI产品站 | `web/12-warm-editorial.jpg` |
| 13 | Linear暗色发光+Bento网格 Glassmorphism Bento | 中性·85% | SaaS/AI产品站 | `web/13-glassmorphism-bento.jpg` |
| 14 | 斜切流体渐变带 Angled Fluid Gradient | 中性·92% | SaaS/Fintech落地页 | `web/14-angled-fluid-gradient.jpg` |
| 15 | 实用主义彩虹分类文档 Utility-First Colorful Docs | 中性·98% | 技术文档 | `web/15-utility-colorful-docs.jpg` |
| 16 | 终端核软未来 Terminal-Core Soft-Futurism | 中性·80% | AI编程工具站 | `web/16-terminal-core.jpg` |
| 17 | 功能主义网格社区 Functional Brutalism | 安静·98% | 社区/UGC平台 | `web/17-functional-brutalism.jpg` |
| 18 | 深色画廊裱框 Gallery Dark | 安静·75% | 摄影作品集 | `web/18-gallery-dark.jpg` |
| 19 | Swiss极致黑白 Swiss Monochrome | 安静·98% | 开发者工具文档 | `web/19-swiss-monochrome.jpg` |
| 20 | 日式留白白盒画廊 Kenya Hara White Gallery | 安静·80% | 高端电商 | `web/20-kenya-hara-white-gallery.jpg` |

### PPT风格库（20种） `sheet-ppt.jpg` → `design-styles-ppt.md`

| # | 风格 | 温度·还原 | 适配（首项） | 样张 |
|---|------|----------|-------------|------|
| 1 | 新瑞士大字报 | 大胆·98% | 融资路演 | `ppt/01-neo-swiss-billboard.jpg` |
| 2 | 黑底巨型数字剧场 | 大胆·97% | 产品发布主题演讲 | `ppt/02-black-big-number-stage.jpg` |
| 3 | 高饱和单色品牌撞色海报 | 大胆·96% | 品牌/营销策略 | `ppt/03-mono-brand-type-hero.jpg` |
| 4 | 全幅渐变宣言版式 | 大胆·82% | 销售提案愿景页 | `ppt/04-full-bleed-gradient-manifesto.jpg` |
| 5 | CS50单概念糖果舞台 | 大胆·94% | 教育课件 | `ppt/05-candy-lecture-stage.jpg` |
| 6 | 玩味手绘极简 | 大胆·75% | 有态度的品牌deck | `ppt/06-playful-collins-editorial.jpg` |
| 7 | 不羁玩梗流行版 | 大胆·80% | Z世代品牌 | `ppt/07-irreverent-pop.jpg` |
| 8 | Y2K膨胀大字 | 大胆·78% | 年度回顾(情绪出圈向) | `ppt/08-y2k-inflated-wrapped.jpg` |
| 9 | Bento便当格模块网格 | 中性·95% | 产品功能汇总 | `ppt/09-bento-grid.jpg` |
| 10 | Neo-Swiss暗色终端美学 | 中性·94% | 开发者工具/技术产品发布 | `ppt/10-dark-hairline-terminal.jpg` |
| 11 | 双字体咨询版 | 中性·90% | 咨询报告 | `ppt/11-two-font-consulting.jpg` |
| 12 | 图谱箭头企业版 | 中性·88% | 平台/架构讲解 | `ppt/12-diagram-isotype.jpg` |
| 13 | 单图母图概念图解 | 中性·95% | 理论框架讲解 | `ppt/13-diagrammatic-minimalism.jpg` |
| 14 | Sparkline叙事波形 | 中性·91% | 演讲结构设计 | `ppt/14-narrative-sparkline.jpg` |
| 15 | 断言-证据 | 安静·93% | 学术/工程汇报 | `ppt/15-assertion-evidence.jpg` |
| 16 | 瑞士机构极简 | 安静·96% | 投资路演 | `ppt/16-institutional-swiss.jpg` |
| 17 | 杂志编辑长文流 | 安静·95% | 年度信/复盘叙事 | `ppt/17-editorial-longform.jpg` |
| 18 | 人文圆角卡片 | 安静·80% | 教育产品 | `ppt/18-humanist-rounded-cards.jpg` |
| 19 | 研报密集图表 | 安静·92% | 趋势研报 | `ppt/19-dense-research-report.jpg` |
| 20 | 纯文字宣言备忘录 | 安静·97% | 文化宣言 | `ppt/20-all-text-manifesto.jpg` |

### 信息图风格库（20种） `sheet-info.jpg` → `design-styles-info.md`

| # | 风格 | 温度·还原 | 适配（首项） | 样张 |
|---|------|----------|-------------|------|
| 1 | 个人数据印刷年报 | 大胆·94% | 个人或团队年度总结 | `info/01-personal-annual-report.jpg` |
| 2 | 解释性图解 | 大胆·76% | 科普解释 | `info/02-explanation-graphics.jpg` |
| 3 | 巨幅剖面手绘 | 大胆·55% | 建筑/历史/器物解剖 | `info/03-cross-section-epic.jpg` |
| 4 | 杂志撞色数据页 | 大胆·90% | 商业/科技媒体图表 | `info/04-magazine-pop-data.jpg` |
| 5 | ISOTYPE图形统计 | 大胆·88% | 人口/社会/公共政策数据 | `info/05-isotype.jpg` |
| 6 | 数据人文主义手绘图谱 | 大胆·80% | 个人化情感化数据 | `info/06-data-humanism.jpg` |
| 7 | 滚动叙事数据长卷 | 大胆·85% | 需要一步步揭示的复杂论证 | `info/07-scrollytelling.jpg` |
| 8 | 地图即主角 | 大胆·65% | 地理分布数据 | `info/08-cartographic-lead.jpg` |
| 9 | 数据新闻图表规范 | 中性·96% | 财经与行业数据 | `info/09-newsroom-chart.jpg` |
| 10 | 计算式数据肖像 | 中性·78% | 超大规模数据集 | `info/10-computational-portrait.jpg` |
| 11 | 美丽信息 | 中性·90% | 科普对比 | `info/11-beautiful-information.jpg` |
| 12 | 学术开放数据 | 中性·94% | 严谨议题 | `info/12-open-research-data.jpg` |
| 13 | 东方思辨科技图 | 中性·84% | 技术概念图 | `info/13-speculative-tech-diagram.jpg` |
| 14 | 系统图标化图解 | 中性·92% | 流程图 | `info/14-pictogram-system.jpg` |
| 15 | Tufte小倍数矩阵 | 安静·95% | 多维度横向对比 | `info/15-small-multiples.jpg` |
| 16 | 拓扑简化路网图 | 安静·86% | 流程与关系网络 | `info/16-topological-transit-map.jpg` |
| 17 | 白之留白信息图 | 安静·82% | 品牌年报 | `info/17-ma-emptiness.jpg` |
| 18 | 书籍级信息排印 | 安静·80% | 长篇数据报告 | `info/18-bookcraft-data.jpg` |
| 19 | 科学期刊图版 | 安静·96% | 研究结论 | `info/19-scientific-figure-plate.jpg` |
| 20 | 瑞士网格年报 | 安静·97% | 企业年报 | `info/20-swiss-grid-report.jpg` |

### App风格库（12种） `sheet-app.jpg` → `design-styles-app.md`

| # | 风格 | 温度·还原 | 适配（首项） | 样张 |
|---|------|----------|-------------|------|
| 1 | 硬件面板 Hardware Panel | 大胆·85% | 音频/创作类工具 | `app/01-hardware-panel.jpg` |
| 2 | 液态玻璃 Liquid Glass | 大胆·70% | 天气/运动/媒体类原生感App | `app/02-liquid-glass.jpg` |
| 3 | 玩味3D材质 Playful Tactile | 大胆·70% | 计时器/习惯/天气/计算器等小工具 | `app/03-playful-3d.jpg` |
| 4 | 友好金融 Friendly Fintech | 大胆·90% | 个人记账 | `app/04-friendly-fintech.jpg` |
| 5 | 专业相机工具 Pro Camera | 大胆·85% | 相机/录音/测量/示波类专业工具 | `app/05-pro-camera.jpg` |
| 6 | 户外地形工具 Topo Outdoor | 中性·90% | 徒步/骑行/越野路线 | `app/06-topo-outdoor.jpg` |
| 7 | 中文内容瀑布流 Feed Waterfall | 中性·92% | 内容社区 | `app/07-feed-waterfall.jpg` |
| 8 | 键盘优先命令面板 Command Palette | 中性·90% | 开发者工具 | `app/08-command-palette.jpg` |
| 9 | 健康数据颜色编码 Health Color-Code | 中性·92% | 健康/睡眠/运动/体征数据产品 | `app/09-health-color-code.jpg` |
| 10 | 原生精修 Native Polish | 安静·95% | 任务/待办/笔记/日程等效率类原生App | `app/10-native-polish.jpg` |
| 11 | 柔和鼓励式 Gentle Encouragement | 安静·80% | 健身/康复/睡眠/正念类App | `app/11-gentle-encouraging.jpg` |
| 12 | 编辑式阅读 Editorial Reader | 安静·90% | 稍后读 | `app/12-editorial-reader.jpg` |

### 中文与东亚设计（12种） `sheet-east.jpg` → `design-styles-east.md`

| # | 风格 | 温度·还原 | 适配（首项） | 样张 |
|---|------|----------|-------------|------|
| 1 | 吕敬人书籍设计 Lü Jingren Bookcraft | 安静·85% | 画册/年报跨页 | `east/01-lu-jingren-bookcraft.jpg` |
| 2 | 宋刻本版式 Song Block-Print Leaf | 安静·80% | 观测/档案/文献类内容页 | `east/02-song-block-print.jpg` |
| 3 | 民国书衣 Republic-Era Book Jacket | 中性·70% | 书封与书籍平铺图 | `east/03-republic-book-jacket.jpg` |
| 4 | 上海摩登装饰艺术 Shanghai Moderne Deco | 大胆·78% | 海报 | `east/04-shanghai-deco-calendar.jpg` |
| 5 | 中文实验字体海报 Experimental Hanzi Poster | 大胆·85% | 展览/活动海报 | `east/05-hanzi-experimental-poster.jpg` |
| 6 | 香港街招与招牌 Hong Kong Street Signs | 大胆·80% | 零售/餐饮/唱片店/夜市类品牌页 | `east/06-hk-street-signs.jpg` |
| 7 | 中国传统色·节气色谱 Solar-Term Palette | 中性·90% | 网页首屏 | `east/07-traditional-colors-solar-terms.jpg` |
| 8 | 杉浦康平信息曼荼罗 Sugiura Information Mandala | 大胆·72% | 信息图 | `east/08-sugiura-info-mandala.jpg` |
| 9 | 田中一光几何平面构成 Ikko Tanaka Geometric | 中性·90% | 展览/影展/演出海报 | `east/09-tanaka-geometric-poster.jpg` |
| 10 | 服部一成玩味错位 Hattori Playful Offset | 大胆·75% | 海报 | `east/10-hattori-playful-offset.jpg` |
| 11 | 佐藤可士和极简符号 Sato Minimal Symbol | 中性·92% | 品牌发布页 | `east/11-sato-minimal-symbol.jpg` |
| 12 | 日式生活杂志密排 Japanese Lifestyle Magazine Dense | 中性·78% | 年报/数据专题跨页 | `east/12-japan-magazine-dense.jpg` |

### 小红书图文（8种） `sheet-xhs.jpg` → `design-styles-xhs.md`

| # | 风格 | 温度·还原 | 适配（首项） | 样张 |
|---|------|----------|-------------|------|
| 1 | 标本志 Specimen Journal | 中性·90% | 自然/科普/文化长文 | `xhs/01-specimen-journal.jpg` |
| 2 | 贴纸本 Product Notebook | 中性·95% | 自家产品/App/品牌 | `xhs/02-sticker-notebook.jpg` |
| 3 | 索引 Index Ink | 大胆·95% | 数字结论 | `xhs/03-index-ink.jpg` |
| 4 | 长卷 Panorama Strip | 大胆·90% | 能排成一条线的内容 | `xhs/04-panorama-strip.jpg` |
| 5 | 日报 Daily Paper | 中性·80% | 事件型内容 | `xhs/05-daily-paper.jpg` |
| 6 | 集换卡 Trading Cards | 大胆·85% | 一项一卡 | `xhs/06-trading-cards.jpg` |
| 7 | 留白 Blank & Vertical | 安静·90% | 慢内容/故事/特写 | `xhs/07-blank-vertical.jpg` |
| 8 | 信息图 Area Infographic | 中性·95% | 有一组硬数字 | `xhs/08-area-infographic.jpg` |

## AI 生图专用风格（仅在确认用户有生图能力时才推，default 不可选）

下面这些风格的灵魂在**动态生成视觉 / 3D / 粒子 / 电影级光影 / 手绘插画**，纯 HTML/CSS 无生图下只能做出严重劣化的 mock，**从 default 推荐池剔除**。用户明确有生图能力（走 `huashu-gpt-image`）时才作为候选。它们不是「不好」，是载体不对——原生载体是 AI 直出图，不是浏览器 DOM。

| 风格 | 灵魂 | 为什么 HTML 做不了 |
|------|------|------------------|
| Active Theory（WebGL 粒子） | 3D 粒子系统/实时渲染 | 纯 CSS 无法 |
| Field.io（生成艺术） | 算法生成图形 | 静态 SVG 只能做僵化简化版 |
| Resn（插画交互） | 角色插画+游戏化 | 依赖手绘素材 |
| Zach Lieberman（实时生成） | creative coding 笔触 | 依赖实时生成 |
| Raven Kwok（分形参数） | 递归分形 | CSS 做不出复杂度 |
| Ash Thorp（电影光影） | 电影级体积光/概念美术 | CSS 光影是劣化 |
| Territory Studio（FUI 全息） | 科幻全息界面 | 依赖大量发光层叠素材 |
| Neo Shen（水墨晕染） | 水墨有机晕染 | CSS 渐变≠水墨 |
| Sagmeister & Walsh（色彩爆发） | 手作实物+实验排版 | 撞色骨架可做（已并入网页「Memphis/孟菲斯」与 PPT「单色撞色海报」），手作质感做不了 |

## 默认审美禁区（用户可按自己品牌 override）

- ❌ **GitHub-dark 偷懒解**：均匀深蓝底（#0D1117）+ 通用青/紫霓虹 glow——只禁这一种烂大街组合，不是「暗色一律禁」
- ✅ **不在禁区**：电影级戏剧光影、暖色赛博（Ash Thorp 橙/青）、运动诗学暗场叙事——有作者意图的暗色保留（本库「Linear 暗色发光」「黑底数字剧场」「CS50 糖果舞台」都是合法暗色）
- ❌ 激进紫渐变万能公式、emoji 当图标、圆角卡片+左彩 border accent（除非品牌本身用）
- ❌ 封面图加个人署名/水印

## 有生图能力时的提示词心法（Mood, Not Layout）

仅当走 AI 生图路径时适用；HTML 路径直接按分区明细各条的「HTML 实现」写代码。短提示词 > 长提示词，描述情绪和内容比堆 30 行布局细节有效。

| 杀死多样性的写法 | 激发创造力的写法 |
|----------------|----------------|
| 指定颜色比例（60%/25%/15%） | 描述情绪（"warm like Sunday morning"） |
| 规定布局位置 | 引用具体美学（"Pentagram editorial feel"） |
| 列出所有视觉元素 | 描述观众应该感受到什么 |

完整 AI 生图方法论 → `huashu-gpt-image` skill。

**版本**：v3.2，共 92 种，每种配样张
**适用**：网页/PPT/PDF/信息图/封面/App 等所有视觉设计的 default HTML 路径

## Detail Files

分区明细都在本文件同目录，每份含该分区全部条目的参考、完整适配、视觉 DNA（hex 锚点）、HTML 实现与降级缺口、字体、样张路径。选定或轮盘抽中某号后，用 `muse.read` 打开对应分区，只读那一条（及分区开头的本地说明）。

- `references/design-styles-web.md` — 网页 20 种（大胆 9 / 中性 7 / 安静 4）。做网页、落地页、官网、Dashboard 原型时打开；含暖色出版物「模型默认外观」警告。
- `references/design-styles-ppt.md` — PPT 20 种（大胆 8 / 中性 6 / 安静 6）。做 deck、路演、课件、汇报时打开。
- `references/design-styles-info.md` — 信息图 20 种（大胆 8 / 中性 6 / 安静 6）。做数据图、长图时打开；含剖面/地图须有真素材、滚动叙事导静态图失效等硬约束。
- `references/design-styles-app.md` — App 12 种（大胆 5 / 中性 4 / 安静 3），样张是两到三屏的展示板。做 App/移动端原型时打开，构图示范见 `references/app-prototype.md`「展示板」。
- `references/design-styles-east.md` — 中文与东亚 12 种（跨媒介，不按温度分组）。中文内容、或轮盘抽东亚号时打开；含竖排/版心/界栏/题签等中文版面语法与诚实降级说明。
- `references/design-styles-xhs.md` — 小红书 8 种（3:4 竖图 1242×1660、最多 18 张，样张同时是模板，正文字号底线 ≥42px）。做小红书图文时打开，用法见 `references/modules/xiaohongshu.md`。
