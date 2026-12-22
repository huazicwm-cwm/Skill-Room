# 小红书图文（8种） — design-styles 明细

> `references/design-styles.md` 的分区明细：先在主文件走色彩推导协议、看总览样张 `assets/style-specimens/sheet-xhs.jpg`，选定或抽中某号后再读本文件对应条目。条目里的 hex 与字体名是示例锚点不是配方；编号即分区内顺序，与样张文件名、总览图格子一致（秒数轮盘按此抽号）。

> 一组 3:4 竖图（1242×1660，最多 18 张）左右滑着读，第一张是封面。用法见 `references/modules/xiaohongshu.md`。来源是一次真实发布：同一篇「鸟类贴纸开源」做过这八版，样张就是那组图的封面＋一张内页，所以题材都一样，借的是版式。
> 每个样张同时是模板：`assets/style-specimens/xhs/<编号>.html` 以 1200×750 打开是样张，按真实尺寸打开交给 `scripts/xhs_render.py` 切图。字号按 1242 宽的底线做（正文 ≥42px、标签 ≥32px），换内容时别往下缩。
> 示例色是鸣迹 App 的纸白、墨黑、太阳黄。

**标本志 Specimen Journal** `中性·还原90%`
- 参考:博物学图版与自然类杂志封面的语法：刊头细线、超大衬线数字、一件主体标本占满半页、侧栏小数据
- 适配:自然、科普、文化类长文，需要权威和杂志感的知识笔记
- 视觉DNA:点阵纸底；宋体特大标题；一个 300px 级的高反差衬线数字当版面主角；主体贴纸压在数字下方并越出栏线；侧栏两三个「大数字＋两行注」；内页用编号清单＋在主体上标同号圆点，一条刻度尺给出位置
- HTML实现:全部绝对定位；编号圆点用 CSS counter；刻度尺用一条细线加两个绝对定位标记。无降级
- 字体:Noto Serif SC 900（标题与小数字）＋ Bodoni Moda（只用于 100px 以上的大数字）＋ Noto Sans SC（正文）
- 样张:assets/style-specimens/xhs/01-specimen-journal.jpg

**贴纸本 Product Notebook** `中性·还原95%`
- 参考:产品自己的界面（这里是鸣迹 App 的纸面、胶囊按钮、贴纸）；小红书原生的手账、拼贴笔记
- 适配:自家产品、App、品牌内容，想让读者一眼认出「这是那个东西」；亲切、可收藏
- 视觉DNA:App 的纸和点阵直接当底；黑色胶囊当标签和步骤号；2×3 贴纸格带名字；白卡片微微旋转、贴一条半透明胶带承载大标题；内页是白卡片做的「审核单」，勾选行＋圆环分数＋两块数字卡
- HTML实现:绝对定位卡片＋drop-shadow 暖棕投影；胶带是半透明色块。无降级
- 字体:Figtree 900（数字）＋ Noto Sans SC 700/900（中文）
- 样张:assets/style-specimens/xhs/02-sticker-notebook.jpg

**索引 Index Ink** `大胆·还原95%`
- 参考:瑞士风格的索引页与数据年报：墨底、单色强调、等距网格、编号行
- 适配:数字结论、排行、清单、对比；封面要在信息流里远看就醒目
- 视觉DNA:封面墨底，一个 340px 的黄色数字占上部，下方 5×3 细线网格里排小图；内页纸底，一个巨大的黑数字＋两行标题，编号表格行，底部一条实心＋斜线填充的比例条
- HTML实现:CSS Grid 网格；斜线用 repeating-linear-gradient；比例条用 flex 按真实数值分配。无降级
- 字体:Figtree 900 ＋ Noto Sans SC 900
- 样张:assets/style-specimens/xhs/03-index-ink.jpg

**长卷 Panorama Strip** `大胆·还原90%`
- 参考:横向卷轴与连续绘本；小红书轮播里「几张连成一幅」的滑动体验
- 适配:能排成一条线的内容：一组对象、时间线、流水线、路线；要让人一路往右滑
- 视觉DNA:三张图是同一幅画，一条贯穿的电线（或地平线）连起所有张；主角跨在接缝上，左图露约 2/3、右图露约 1/3；每张有自己的大数字或标题，单看也成立；页码只写 01 02 03
- HTML实现:一个 3726px 宽的 `.xhs-strip`，`XHS.wire()` 用一条余弦曲线画线（周期跨两张，最低点不落在缝上），`XHS.perch()` 按爪子位置把贴纸站到线上；`xhs_render.py` 自动切张并查字跨缝。贴纸爪子位置要人工量一次
- 字体:Figtree 900 ＋ Noto Sans SC 700/900
- 样张:assets/style-specimens/xhs/04-panorama-strip.jpg

**日报 Daily Paper** `中性·还原80%`
- 参考:报纸头版：刊头、双线、头条、分栏正文、首字下沉、灰度网点图、要闻导读框
- 适配:「事件」型内容：发布、复盘、深度方法稿、年度总结
- 视觉DNA:新闻纸底色加细噪点；宋体刊头字距拉开；双线分隔刊头与正文；头条里一个数字用黄色荧光笔划过；图片去色加对比；首字下沉的正文栏；内页一个方框装大比分，底部一排灰度小图作图解
- HTML实现:噪点用内联 SVG feTurbulence 做背景；网点图用 grayscale＋contrast 滤镜近似，真实的半调网点做不到；首字下沉用 ::first-letter
- 字体:Noto Serif SC 900/500（刊头、标题、正文）＋ Bodoni Moda（英文刊名与大比分）
- 样张:assets/style-specimens/xhs/05-daily-paper.jpg

**集换卡 Trading Cards** `大胆·还原85%`
- 参考:集换式卡牌与图鉴卡：金边卡框、等级签、编号、数据条
- 适配:一项一卡、可收集的清单：物种、产品、人物、工具、城市
- 视觉DNA:深色桌面径向渐变；金色渐变边框包纸面卡芯；封面一张大卡压一张斜放的小卡；卡上名字、学名、等级签、点阵图窗、#编号、两条数据条；内页 3×3 卡包按一个真实数值排序
- HTML实现:卡框是 padding 加 linear-gradient 背景；数据条宽度按真实数值算。烫金反光做不到，用多段渐变近似
- 字体:Figtree 800/900（数字）＋ Noto Sans SC 700/900
- 样张:assets/style-specimens/xhs/06-trading-cards.jpg

**留白 Blank & Vertical** `安静·还原90%`
- 参考:中文竖排书籍与印章；一页只放一件东西的画册
- 适配:慢内容、故事、单个对象的特写、金句；一组里穿插一两张换气
- 视觉DNA:大面积空白；宋体竖排大标题靠右；竖排副题细而长；一枚朱印；主体小而孤立，落在左下；左上一行编号，底部一条短线加学名
- HTML实现:writing-mode:vertical-rl；朱印是红色方块加竖排字。无降级。留白靠版面，不靠把字缩小：竖排正文也 ≥42px
- 字体:Noto Serif SC 900/500
- 样张:assets/style-specimens/xhs/07-blank-vertical.jpg

**信息图 Area Infographic** `中性·还原95%`
- 参考:矩形树图（Ben Shneiderman 在 1990 年代初提出）与华夫格
- 适配:有一组硬数字、要一眼看懂比例的结论页；构成、分布、达标率
- 视觉DNA:封面是面积等于数量的矩形树图，大格嵌主体贴纸，小格只放名字和数，再小的合并成「其余 N 个」；内页华夫格一格代表固定数量，四档颜色，下面一张图例写真实数字
- HTML实现:squarify 算法约 20 行 JS 内联在模板里；华夫格是 CSS Grid。无降级
- 字体:Figtree 900 ＋ Noto Sans SC 900
- 样张:assets/style-specimens/xhs/08-area-infographic.jpg

