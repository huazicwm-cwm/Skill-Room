# 网页风格库（20种） — design-styles 明细

> `references/design-styles.md` 的分区明细：先在主文件走色彩推导协议、看总览样张 `assets/style-specimens/sheet-web.jpg`，选定或抽中某号后再读本文件对应条目。条目里的 hex 与字体名是示例锚点不是配方；编号即分区内顺序，与样张文件名、总览图格子一致（秒数轮盘按此抽号）。

#### 大胆派

**媒体级粗野主义 Editorial Brutalism（巨号Helvetica压小正文）** `大胆·还原98%`
- 参考:Bloomberg Businessweek（Richard Turley 2010-2014 改版，Code and Theory操刀）；Neue Haas Grotesk谱系
- 适配:媒体/内容出版、AI产品发布、品牌官网hero、调研报告封面、观点型长文头图
- 视觉DNA:配色纯黑#000+纯白#FFF+超链接蓝#0000EE，点缀信号橙红#FF433D/终端绿#00A33E。字体Helvetica/Neue Haas Grotesk，120px+巨号headline左对齐紧字距直接压住14px小正文，极端字号反差。布局模块化网格+1px规则线分栏切割，高信息密度刻意不留白。标志元素：rule line分栏、超链接蓝下划线、黑白底大色块。
- HTML实现:纯CSS可1:1还原。CSS Grid做模块网格+border做规则线分栏，clamp()做超大响应式字号+letter-spacing收紧，系统Helvetica/Arial栈或Inter兜底，超链接直接#0000EE下划线。零素材依赖。
- 字体:Inter（替Helvetica/Neue Haas Grotesk），代码用Geist Mono
- 样张:assets/style-specimens/web/01-editorial-brutalism.jpg

**新粗野主义撞色信息流 Neo-Brutalism（粗黑描边卡片+高饱和撞色）** `大胆·还原95%`
- 参考:The Verge 2022 redesign（in-house team，PolySans + Mānuka）
- 适配:媒体/内容站、AI产品聚合页、活动landing、社区榜单页、小红书风信息卡
- 视觉DNA:配色电光紫#5200FF~品红#E1306C高饱和主色+亮黄#F8E000强调+纯黑#08080D+白，大面积撞色块刻意不柔和。字体几何无衬线大标题+衬线正文反差。布局卡片化feed流、2-4px粗黑描边、硬色块分区、近乎无圆角。标志元素：粗描边卡片hover撞色翻转、未完成界面气质。
- HTML实现:纯CSS强项。border:3px solid #000粗描边+box-shadow硬投影偏移(4px 4px 0 #000)+grid/flex卡片流+:hover切换background撞色翻转。无3D/光影障碍。
- 字体:Space Grotesk（替PolySans）+ 任一衬线如Fraunces
- 样张:assets/style-specimens/web/02-neo-brutalism.jpg

**孟菲斯复古拼贴最大化 Memphis Maximalism（撞色块+错位叠放+复古字体）** `大胆·还原72%`
- 参考:Gucci Vault概念店（Alessandro Michele）；Memphis设计运动 / Sagmeister叛逆基因
- 适配:电商概念店、创意活动页、品牌实验campaign、Y2K复古主题、节日营销页
- 视觉DNA:配色复古红/芥末黄/宝蓝/紫/橄榄绿大面积撞色并置+做旧米色暖底，浓烈刻意不和谐。字体复古衬线+装饰字混用、印刷质感、打破网格错位叠放。布局反网格拼贴策展、模块大小不一错落叠压、像逛数字房间。标志元素：撞色块、错位叠放、非常规导航彩蛋。
- HTML实现:transform:rotate()做错位叠放+position:absolute叠压+高饱和background撞色块+复古Google Fonts。真实做旧纹理无法CSS还原，降级为纯色块+mix-blend-mode/contrast滤镜模拟肌理，几何拼贴版成立、archival做旧版会降级。
- 字体:DM Serif Display + Bungee（装饰）+ Space Mono
- 样张:assets/style-specimens/web/03-memphis-maximalism.jpg

**糖果色凸起立体按钮游戏化 Friendly Geometric Candy** `大胆·还原85%`
- 参考:Duolingo（Johnson Banks + Monotype，Feather Bold字体）；反硅谷极简
- 适配:教育语言学习、消费级App landing、游戏化产品、面向大众亲和产品、活动报名页
- 视觉DNA:配色Duo绿#58CC02+鸭子黄#FFC800+天蓝#1CB0F6糖果高饱和+白底，圆润友好。字体超粗圆体（Feather Bold感）。布局大圆角卡片、凸起3D按钮（底部硬阴影=可按压感）、吉祥物位+进度气泡。标志元素：3px实底阴影立体按钮、按下位移动画、超圆角。
- HTML实现:纯CSS。box-shadow:0 4px 0生硬底阴影做凸起按钮+:active translateY(4px)消阴影模拟按压，border-radius大圆角，纯色块。吉祥物无生图时用CSS几何形或emoji占位（轻微降级）。
- 字体:Baloo 2 / Nunito（超粗圆体替Feather）
- 样张:assets/style-specimens/web/04-friendly-candy.jpg

**纯CSS几何插画+响应式变形彩蛋 Pure-CSS Art** `大胆·还原80%`
- 参考:Lynn Fisher（lynnandtonic.com，纯CSS艺术传奇，Adobe专文报道）
- 适配:个人主页、创意404/彩蛋页、品牌玩味landing、技术博客头图、设计师自我展示
- 视觉DNA:配色2-4色高对比扁平面（每个breakpoint换调色）。字体粗几何无衬线标题。布局核心是「图随视口变形」——一组CSS形状在不同断点重组成不同画面（如建筑随屏宽变换层数）。标志元素：纯CSS绘制的几何插画、断点驱动的重排彩蛋、零图片。
- HTML实现:纯CSS的炫技战场，零素材是优势。div+border-radius/clip-path/transform/box-shadow堆叠几何形，@media断点改变形状尺寸位置实现变形。难度在设计构思而非技术，但需要精心手搓每个形状。
- 字体:Rubik / Archivo（粗几何替自定义）
- 样张:assets/style-specimens/web/05-pure-css-art.jpg

**巨型字黑白高对比时装大字报 Bold Big-Type Editorial** `大胆·还原88%`
- 参考:Jacquemus官网 / Rik Oostenbroek / Domestika；时装杂志大字报
- 适配:电商时尚、作品集、媒体专题、品牌宣言页、视频课程封面、调研报告大字版
- 视觉DNA:配色极简黑白+单一克制点缀色（裸粉#E8C4C0或正红）。字体超大Display无衬线/高反差衬线，标题占满整屏。布局全幅网格、巨字与负空间博弈、图文1:1分割。标志元素：屏占比巨型headline、奢侈级留白、左右对位排版。
- HTML实现:纯CSS完美还原。clamp()巨号字+CSS Grid全幅分割+大量padding留白+vh单位让标题占满视口。无图时用纯色块/文字块替代时装大片占位（轻降级但版式成立）。
- 字体:Archivo Expanded / Anton（Display）+ Playfair Display（高反差衬线）
- 样张:assets/style-specimens/web/06-bold-big-type.jpg

**复古未来太空图录 Cosmic Retro-Futurism** `大胆·还原75%`
- 参考:Perplexity Comet浏览器发布站（The Brand Identity：Black/Blue/Cream；《2001太空漫游》气质）
- 适配:AI产品发布站、科技品牌宣言页、活动倒计时页、未来感landing、概念发布会
- 视觉DNA:配色纯黑#0A0A0A+奶油纸白cream#F0EAD8+一抹钴蓝-孔雀蓝#2B4F91，低饱和像老式天文图录。字体高反差衬线（古典天文图册感）+留白。布局线描轨道/抛物线SVG、行星圆点、奶油底压黑字、古籍式排印。标志元素：SVG天体轨道线、奶油+蓝+黑三色、复古衬线大字、天文图录质感。
- HTML实现:纯CSS+SVG还原静态版八成气质。SVG path画轨道抛物线+CSS径向定位行星圆点+三色变量+高反差衬线。缺口是「太空落到地球」的全屏视频转场（灵魂部分）——降级为CSS scroll视差+SVG轨道旋转近似。
- 字体:Cormorant Garamond / EB Garamond（高反差衬线）+ Space Mono
- 样张:assets/style-specimens/web/07-cosmic-retro-futurism.jpg

**电影感声波可视化 Cinematic Sound-Viz Dark** `大胆·还原72%`
- 参考:ElevenLabs；电影片头title sequence（Saul Bass式极简动态）× 音频工程界面
- 适配:音频/语音AI产品、音乐科技站、播客平台、媒体发布页、影院级品牌hero
- 视觉DNA:配色纯黑#000底+纯白文字+蓝紫渐变accent波形。字体大号无衬线标题Saul Bass式极简。布局全幅暗场、声波/频谱可视化贯穿、巨标题压波形、卡片功能区。标志元素：彩色audio-waveform波形带、电影片头式极简、高对比黑白+单渐变、声音可视化母题。
- HTML实现:纯CSS+SVG还原70%气质（骨架完美，波形是降级点）。SVG polyline画静态波形或多条不等高div柱阵+CSS animation做『假波形』跳动近似。缺口：随声音实时跳动的Web Audio/Canvas频谱不可纯CSS还原，静态版像、动态灵魂还不了。
- 字体:Inter / Sora（大号无衬线）
- 样张:assets/style-specimens/web/08-cinematic-sound-viz.jpg

**像素游戏横版叙事 Pixel-Game Side-Scroller** `大胆·还原70%`
- 参考:Robby Leonardi交互简历（8/16-bit平台动作游戏叙事，致敬任天堂SNES）
- 适配:创意简历/作品集、品牌玩味campaign、游戏化landing、活动彩蛋页、个人趣味主页
- 视觉DNA:配色复古游戏多段分区——森林绿#4CAF50草地+天蓝#5DADE2，过渡太空紫#2C2A4A、火山橙红#E8743B、海底青#1ABC9C，每『关卡』换一套高饱和卡通调色。字体像素字体（8-bit感）+粗无衬线。布局横版/纵向滚动分关卡场景、视差分层、scroll触发位移。标志元素：分关卡换色、像素美学、视差滚动、游戏HUD式UI。
- HTML实现:纯CSS+少量JS还原骨架（原作就是HTML+CSS+jQuery无WebGL）。视差分层position+scroll位移、image-rendering:pixelated、CSS逐帧background-position做sprite动画、分段背景色。缺口：原创角色/场景手绘像素插画——无生图时用CSS方块拼简易像素图标替代（美术降级，技术不降）。
- 字体:Press Start 2P / VT323（像素字）+ Inter
- 样张:assets/style-specimens/web/09-pixel-side-scroller.jpg


#### 中性派

**包豪斯几何标志+扁平插画系统 Bauhaus Geometric** `中性·还原90%`
- 参考:Khan Academy rebrand（六边形+花瓣logomark + Wonder Blocks设计系统）；Bauhaus几何构成
- 适配:教育课程站、品牌logo系统、信息图、儿童亲和向产品、活动KV
- 视觉DNA:配色三原色谱系——包豪斯红#E63946/黄#FFB703/蓝#0077B6+黑白，纯色块拼接。字体几何无衬线（圆润几何感）。布局圆/三角/方基本几何单元搭建插画，对齐栅格、模块化拼图。标志元素：纯几何形态logomark、扁平无渐变插画、原色块构成。
- HTML实现:纯CSS几何全能。border-radius:50%做圆、clip-path/border三角形、方块div拼几何插画，CSS Grid栅格对齐，纯色fill无需素材。插画用CSS形状或内联SVG几何路径手搓。
- 字体:Poppins / Manrope（几何圆润替Wonder Blocks）
- 样张:assets/style-specimens/web/10-bauhaus-geometric.jpg

**暗色双色侧栏开发者作品集 Dark Editorial（深底+单荧光accent+等宽字）** `中性·还原96%`
- 参考:Brittany Chiang（brittanychiang.com v4，dev portfolio事实标准）
- 适配:作品集个人主页、开发者向产品、技术品牌站、简历页、AI工具landing
- 视觉DNA:配色深墨绿/海军底#0A192F+板岩灰文字#8892B0+单一荧光青绿accent#64FFDA。字体无衬线正文+等宽字（编号/标签）。布局左固定侧栏导航+右滚动主区双栏，section编号01/02、链接hover下划线滑入。标志元素：单accent色、等宽编号标签、侧栏锚点高亮。
- HTML实现:纯CSS完全还原。position:sticky做固定侧栏+CSS Grid双栏+单accent变量+等宽字标签+:hover下划线transform滑入。零素材，纯版式与微交互。
- 字体:Inter + JetBrains Mono（等宽）
- 样张:assets/style-specimens/web/11-dark-editorial.jpg

**暖色出版物 Warm Editorial（奶油纸底+赤陶橙+衬线无衬线混排）** `中性·还原97%`
- 参考:Anthropic / Claude（DBCo + Geist Studio，Styrene×Tiempos）；Penguin/Pelican平装书排印
- 适配:AI产品站、品牌官网、长文阅读页、橙皮书电子书、调研报告、培训材料
- 视觉DNA:配色奶油纸底#F5F0E8+赤陶橙#CC785C/#D97757点缀+近黑文字#191919，温暖低饱和。字体衬线标题（Tiempos感）×无衬线正文（Styrene感）混排。布局书籍式单栏阅读流、舒适行高、节制分隔线。标志元素：纸感暖底、赤陶橙、出版级排印节奏。
- HTML实现:纯CSS 100%还原，零素材。背景色变量+衬线无衬线字体栈混排+max-width限制阅读宽度+line-height 1.7舒适行高。
- 注意：这也是模型最容易不假思索落下的外观（Claude 自己的配色，见 `references/content-guidelines.md`）。用它没问题，前提是选了它而不是滑进它：三个方向别都挤在这里，外观账本里最近用过就换一个。
- 字体:Fraunces / Newsreader（替Tiempos衬线）+ Inter（替Styrene）
- 样张:assets/style-specimens/web/12-warm-editorial.jpg

**Linear暗色发光+Bento网格 Glassmorphism Bento** `中性·还原85%`
- 参考:Linear / Cursor（'The Linear Look'现象级流派，Frontend Horse有代码配方）
- 适配:SaaS/AI产品站、开发者工具、技术品牌hero、产品功能展示、深色dashboard演示
- 视觉DNA:配色近黑底#08090A+去饱和蓝紫品牌#5E6AD2+低饱和青紫微光渐变#4EA7FC→#B59AFF。字体几何无衬线负字距紧凑。布局便当盒bento网格分块、发丝分割线、玻璃拟态卡片。标志元素：暗底发光渐变边框、bento分块、流光streamer、磨砂玻璃。
- HTML实现:纯CSS强还原。box-shadow/filter blur+radial-gradient做发光晕，backdrop-filter:blur玻璃拟态，conic/linear-gradient边框，CSS Grid拼bento。缺口仅「真实产品UI截图」——用色块+文字拼简化假UI替代（这部分降级）。
- 字体:Inter / Geist（负字距）+ Geist Mono
- 样张:assets/style-specimens/web/13-glassmorphism-bento.jpg

**斜切流体渐变带 Angled Fluid Gradient** `中性·还原92%`
- 参考:Stripe（标志性angled gradient banner，Klim定制Söhne字体）
- 适配:SaaS/Fintech落地页、品牌官网hero、产品发布页、活动banner、AI产品营销页
- 视觉DNA:配色多色流体渐变（靛蓝#635BFF→青→粉→橙暖调）做hero背景+纯白内容区+近黑文字。字体精致无衬线（Söhne感）。布局倾斜分割色块（skew切角分区）、渐变hero压结构化栅格正文。标志元素：angled斜切边界、多色流体渐变、理性栅格压表达渐变。
- HTML实现:纯CSS。transform:skewY()或clip-path:polygon()做斜切分区，linear-gradient多色叠加（可加CSS animation缓慢流动）做流体渐变带，Grid做下方结构化正文。零素材。
- 字体:Inter / Hanken Grotesk（替Söhne）
- 样张:assets/style-specimens/web/14-angled-fluid-gradient.jpg

**实用主义彩虹分类文档 Utility-First Colorful Docs** `中性·还原98%`
- 参考:Tailwind CSS Docs（Sky/Cyan品牌色+功能分类彩虹色相条）
- 适配:技术文档、API参考、设计系统站、教程站、开发者knowledge base、SaaS帮助中心
- 视觉DNA:配色Sky蓝#38BDF8品牌+teal→cyan→sky青蓝渐变+Slate灰阶#0F172A/#64748B/#F8FAFC，文档用彩虹色相条区分功能分类（粉#EC4899/紫#A855F7/绿#10B981/橙）。字体清爽无衬线+等宽代码。布局左侧栏导航+中正文+右TOC三栏，彩色高亮代码块、分类色标。标志元素：青蓝渐变hero、彩虹分类色、三栏文档骨架、语法高亮代码块。
- HTML实现:纯CSS 98%还原（它本身就是CSS框架文档）。Grid三栏+linear-gradient青蓝hero+分类色变量+代码块语法色用span着色。Inter开源，唯暗色切换/copy需轻量JS。零光影/3D/手绘。
- 字体:Inter + JetBrains Mono / Fira Code（代码）
- 样张:assets/style-specimens/web/15-utility-colorful-docs.jpg

**终端核软未来 Terminal-Core Soft-Futurism（等宽字+等距立方）** `中性·还原80%`
- 参考:Cursor (Anysphere)；开发者终端美学 × Teenage Engineering工业极简
- 适配:AI编程工具站、CLI产品landing、开发者基础设施、技术品牌hero、终端类产品
- 视觉DNA:配色炭黑#0B0D14底+暖白文字#F2F0EF+克制蓝紫渐变accent点缀按钮与光晕。字体等宽字为主角（命令行感）+无衬线辅助。布局命令行/代码块前景、bento分区、2.5D等距cube示意。标志元素：等宽字命令行、等距投影立方体、暖白×炭黑、克制渐变光晕、工业极简。
- HTML实现:纯CSS 80%还原。等宽字代码块+暗色bento+box-shadow光晕；2.5D等距cube用CSS 3D transform(rotateX/Y+skew)或SVG等距投影手搓。缺口：可点击切换的多界面demo需JS+假UI拼接。无WebGL刚需。
- 字体:Geist Mono / JetBrains Mono（主角）+ Inter（辅助）
- 样张:assets/style-specimens/web/16-terminal-core.jpg


#### 安静派

**功能主义网格社区 Functional Brutalism（灰线分割+系统字+蓝链接）** `安静·还原98%`
- 参考:Are.na / Lobsters / Quartz；Müller-Brockmann栅格数字落地 + Tufte信息密度
- 适配:社区/UGC平台、内容聚合站、文档知识库、移动优先内容流、极客向产品
- 视觉DNA:配色近白底#FBFBFB+黑文字+1px灰分割线#E0E0E0+经典链接蓝#0000EE/已访问紫。字体系统字栈（-apple-system/无装饰）。布局高密度信息列表、细灰线分栏、极小留白、紧凑行距。标志元素：发丝灰分割线、蓝链接、系统字、信息密度优先。
- HTML实现:纯CSS最易还原，这是Brutalist Web的本色。border-bottom:1px灰线列表+system-ui字栈+紧凑padding+蓝链接。几乎不需要任何素材或JS，纯结构。
- 字体:system-ui系统字栈 / IBM Plex Sans（兜底）
- 样张:assets/style-specimens/web/17-functional-brutalism.jpg

**深色画廊裱框 Gallery Dark（深黑负空间+单列大图+EXIF小字）** `安静·还原75%`
- 参考:Glass (glass.photo) / Bottega Veneta；美术馆暗房 + Apple Photos内容至上
- 适配:摄影作品集、奢侈品电商、视觉内容沉浸展示、个人画廊页、高端产品陈列
- 视觉DNA:配色纯黑底#0A0A0A+作品图本身提供唯一色彩+极淡灰EXIF小字#666。字体极细无衬线小字。布局单列居中大图、巨幅负空间裱框、图下metadata小字。标志元素：暗房黑底、内容至上UI退隐、EXIF式小字注脚、大图独占视口。
- HTML实现:纯CSS还原版式骨架。纯黑底+居中max-width单列+巨幅padding裱框留白+小字metadata。缺口是「真实摄影作品」本身——用占位图/纯色块代替则失灵魂，但暗房氛围与版式100%可搭。
- 字体:Inter（细字重300）/ Cormorant（衬线奢侈感可选）
- 样张:assets/style-specimens/web/18-gallery-dark.jpg

**Swiss极致黑白 Swiss Monochrome（Vercel式纯黑白+Geist+锐利边角）** `安静·还原98%`
- 参考:Vercel / Next.js Docs（自研Geist已开源）；Massimo Vignelli少即是多
- 适配:开发者工具文档、技术品牌官网、AI产品站、SaaS落地页、极简调研报告
- 视觉DNA:配色纯黑#000+纯白#FFF+灰阶#888，零彩色或仅一抹蓝链接。字体Geist几何无衬线+Geist Mono。布局锐利直角（无圆角或极小）、高对比、精密栅格、克制留白。标志元素：纯黑白、锐利边角、Geist字体、三角/箭头几何标记。
- HTML实现:纯CSS 100%还原，Geist开源可直接引。CSS Grid精密栅格+纯黑白变量+border-radius:0锐角+发丝边框。这是HTML最舒适的极简主场，零素材依赖。
- 字体:Geist + Geist Mono（Vercel开源原版）
- 样张:assets/style-specimens/web/19-swiss-monochrome.jpg

**日式留白白盒画廊 Kenya Hara White Gallery** `安静·还原80%`
- 参考:Cosmos (cosmos.so) / Aesop伊索官网；原研哉『白』的空寂 + 瑞士网格混血
- 适配:高端电商、创意画廊、内容策展平台、设计师作品集、品牌精品店、moodboard站
- 视觉DNA:配色近全白#FAFAFA底+纯黑文字#0A0A0A+极淡灰分割#EFEFEF，内容图提供全部色彩、UI退到背景。字体极简系统/几何无衬线小字、大字距。布局masonry瀑布网格、极致留白、淡灰发丝分隔、东方空寂。标志元素：白盒美学、奢侈留白、内容至上UI隐退、瀑布流策展。
- HTML实现:纯CSS还原静态版式（与暗色画廊区分在『白』）。CSS columns或Grid做masonry+近白变量+大padding留白+淡灰分隔。缺口是Lenis/GSAP丝滑惯性滚动与图片入场缓动（高级感60%在此），CSS仅基础transition，动效层降级。
- 字体:Inter（细字重）/ Cooper Hewitt（Aesop同款开源）
- 样张:assets/style-specimens/web/20-kenya-hara-white-gallery.jpg
