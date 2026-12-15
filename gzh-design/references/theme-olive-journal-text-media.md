# 橄榄手记组件 10–20：正文、列表、卡片与图片

正文段落与文字强调 a–e、行内代码、新旧对照、列表、编者按、重点观点、分割线和图片/图表组件的完整 HTML。主文件 `theme-olive-journal.md` 决定用哪个；选定后从这里复制对应组件，替换 `{{字段}}`。所有组件已按微信兼容铁律写好（内联样式、无 class/id/grid），改动时守主文件规则。

---

## 组件 10 正文段落 richtext-paragraph

**用途**：普通正文，可内嵌下方"文字强调 a-e"任意子样式。字号/颜色/行高是本主题铁律。

**可替换字段**：`{{正文内容}}`

```html
<section style="margin-top:24px;">
  <section style="font-family:'IBM Plex Sans',-apple-system,sans-serif;">
    <p style="margin:0;font-size:14px;line-height:1.9;text-align:justify;color:#4d4f46;">
      <span leaf="">{{正文内容}}</span>
    </p>
  </section>
</section>
```

### 文字强调（5 种子样式，正文段落内使用，一段不叠加超过 2 种）

**a. 强调加粗** —— 重要术语/产品名

```html
<strong style="color:#23251d;"><span leaf="">{{文字}}</span></strong>
```

**b. 浅底高亮框** —— 关键信息/数据

```html
<span style="background:#eeefe9;padding:1px 5px;border-radius:4px;font-weight:600;color:#23251d;border:1px solid #bfc1b7;"><span leaf="">{{文字}}</span></span>
```

**c. 橙色下划线** —— 重要短语（正文关键词的默认标记，对应 theme-index 权威下划线值）

```html
<span style="border-bottom:2px solid #ed7b2f;font-weight:600;color:#23251d;"><span leaf="">{{文字}}</span></span>
```

**d. 行内代码标签** —— 技术名词/字段名/命令

```html
<span style="background:#eeefe9;color:#23251d;padding:2px 6px;border-radius:4px;font-family:ui-monospace,Menlo,Monaco,Consolas,monospace;font-size:13px;border:1px solid #b6b7af;"><span leaf="">{{代码}}</span></span>
```

**e. 删除线旧词** —— 与"新旧对照段落"（组件 12）配套，单独用时表示"已废弃/被替代的说法"

```html
<span style="color:#9ea096;text-decoration:line-through;"><span leaf="">{{旧文字}}</span></span>
```

---

## 组件 11 行内代码段落 inline-code-paragraph

**用途**：正文中需要突出一小段代码/命令/字段名的整句表达（比文字强调 d 更完整的一句话场景）。

**可替换字段**：`{{正文前半}}` `{{代码}}` `{{正文后半}}`

```html
<section style="margin-top:24px;">
  <section style="font-family:'IBM Plex Sans',-apple-system,sans-serif;">
    <p style="margin:0;font-size:14px;color:#4d4f46;line-height:1.9;">
      <span leaf="">{{正文前半}}&nbsp;</span><span style="background:#eeefe9;color:#23251d;padding:2px 6px;border-radius:4px;font-family:ui-monospace,Menlo,Monaco,Consolas,monospace;font-size:13px;border:1px solid #b6b7af;"><span leaf="">{{代码}}</span></span><span leaf="">&nbsp;{{正文后半}}</span>
    </p>
  </section>
</section>
```

---

## 组件 12 新旧对照段落 before-after-paragraph

**用途**：术语变更、观点修正、版本对比等"从 A 到 B"的一句话表达。

**可替换字段**：`{{旧表述}}` `{{新表述}}` `{{差异点}}`

```html
<section style="margin-top:24px;">
  <section style="font-family:'IBM Plex Sans',-apple-system,sans-serif;">
    <p style="margin:0;font-size:14px;line-height:1.9;text-align:justify;color:#4d4f46;">
      <span style="font-size:14px;color:#9ea096;letter-spacing:0.3px;text-decoration:line-through;"><span leaf="">{{旧表述}}</span></span>
      <span style="margin-left:6px;font-weight:700;color:#23251d;"><span leaf="">{{新表述}}</span></span>
      <span style="margin-left:6px;background:#e5e7e0;padding:1px 5px;border-radius:4px;font-weight:600;color:#23251d;border:1px solid #bfc1b7;"><span leaf="">{{差异点}}</span></span>
    </p>
  </section>
</section>
```

---

## 组件 13 无序列表 bullet-list-basic

**用途**：简单并列条目，不需要标题+说明两层结构时用它（需要两层结构用组件 24）。

**可替换字段**：`{{列表项}}`（可重复 N 次）

```html
<section style="margin-top:24px;">
  <section style="font-family:'IBM Plex Sans',-apple-system,sans-serif;">
    <ul style="margin:0;padding-left:22px;line-height:1.8;list-style-position:outside;">
      <li style="margin-bottom:8px;font-size:15px;color:#4d4f46;list-style-type:disc;">
        <section><span leaf="">{{列表项}}</span></section>
      </li>
    </ul>
  </section>
</section>
```

---

## 组件 14 编者按 editors-note

**用途**：深色标题条 + 浅底正文，用于章节前的提醒/背景说明，也可用作文章开头的引言卡。

**可替换字段**：`{{批注标签}}`（如 `EDITOR'S NOTE`）`{{批注小字}}` `{{编者按正文}}`

```html
<section style="margin-top:24px;">
  <section style="background:#fdfdf8;border:1px solid #bfc1b7;border-radius:6px;overflow:hidden;font-family:'IBM Plex Sans',-apple-system,sans-serif;">
    <section style="padding:10px 16px;background:#1e1f23;display:flex;align-items:center;justify-content:space-between;gap:10px;">
      <p style="margin:0;font-size:10px;font-weight:800;letter-spacing:2px;color:#ffffff;"><span leaf="">{{批注标签}}</span></p>
      <span style="font-size:10px;color:rgba(255,255,255,0.65);"><span leaf="">{{批注小字}}</span></span>
    </section>
    <section style="padding:16px 18px 18px;background:#eeefe9;">
      <p style="margin:0;font-size:14px;line-height:1.9;color:#4d4f46;text-align:justify;"><span leaf="">{{编者按正文}}</span></p>
    </section>
  </section>
</section>
```

---

## 组件 15 重点观点卡 key-point-card

**用途**：段落级重点强调，比正文强调更完整——独立成一张卡片，内部用橙色下划线扣题。

**可替换字段**：`{{重点观点}}` `{{补充说明}}`

```html
<section style="margin-top:24px;">
  <section style="font-family:'IBM Plex Sans',-apple-system,sans-serif;">
    <section style="background:#fdfdf8;border-radius:6px;padding:16px 18px;border:1px solid #bfc1b7;">
      <p style="font-size:14px;color:#4d4f46;margin:0;line-height:1.8;text-align:justify;">
        <strong style="color:#23251d;border-bottom:3px solid #ed7b2f;"><span leaf="">{{重点观点}}</span></strong><span leaf="">&nbsp;{{补充说明}}</span>
      </p>
    </section>
  </section>
</section>
```

---

## 组件 16 分割线 divider-solid

**用途**：简单实线分割，章节内部小段落之间的轻量切分。

```html
<section style="margin-top:24px;">
  <hr style="border:none;height:2px;background:#bfc1b7;margin:0;">
</section>
```

---

## 组件 17 分割点 divider-dots

**用途**：三色点缀分隔符，比实线更轻、更有设计感，适合情绪/生活类内容的段落间隔。

```html
<section style="margin-top:24px;">
  <section style="display:flex;align-items:center;justify-content:center;gap:10px;font-family:'IBM Plex Sans',-apple-system,sans-serif;">
    <span style="width:8px;height:8px;border-radius:50%;background:#4d4f46;display:inline-block;overflow:hidden;vertical-align:middle;font-size:0;line-height:0;"><span leaf="">&nbsp;</span></span>
    <span style="width:8px;height:8px;border-radius:50%;background:#bfc1b7;display:inline-block;overflow:hidden;vertical-align:middle;font-size:0;line-height:0;"><span leaf="">&nbsp;</span></span>
    <span style="width:8px;height:8px;border-radius:50%;background:#ed7b2f;display:inline-block;overflow:hidden;vertical-align:middle;font-size:0;line-height:0;"><span leaf="">&nbsp;</span></span>
  </section>
</section>
```

---

## 组件 18 通栏图片 media-full-bleed-image

**用途**：无说明文字的通栏大图，边到边出血效果（负边距抵消容器 8px 内边距，让图片视觉上顶到最边缘）。

**可替换字段**：`{{图片URL}}`

```html
<section style="margin-top:24px;">
  <section style="padding:0 8px;margin:0 -8px;font-family:'IBM Plex Sans',-apple-system,sans-serif;">
    <section style="background:#fdfdf8;border-radius:6px;padding:6px;border:1px solid #bfc1b7;">
      <figure style="margin:0;border-radius:4px;overflow:hidden;">
        <span leaf=""><img src="{{图片URL}}" alt="通栏图片" style="max-width:100%;height:auto;display:block;margin:0 auto;"></span>
      </figure>
    </section>
  </section>
</section>
```

---

## 组件 19 图片卡 image-card

**用途**：带说明文字的图片，`<img>` 的 `src` 原样保留用户给的 URL，不改写。

**可替换字段**：`{{图片URL}}` `{{图片说明}}`

```html
<section style="margin-top:24px;">
  <figure style="font-family:'IBM Plex Sans',-apple-system,sans-serif;margin:0;">
    <section style="border-radius:6px;overflow:hidden;border:1px solid #bfc1b7;display:block;">
      <span leaf=""><img src="{{图片URL}}" alt="图片" style="max-width:100%;height:auto;display:block;margin:0 auto;"></span>
    </section>
    <figcaption style="font-size:13px;line-height:1.7;color:#65675e;text-align:center;margin-top:10px;"><span leaf="">{{图片说明}}</span></figcaption>
  </figure>
</section>
```

无说明文字时删掉 `<figcaption>`。

---

## 组件 20 图表占位卡 chart-card

**用途**：图表/可视化的占位展示区，标签+占位框。有真实图表图片时，把占位框内容换成组件 19 的图片写法。

**可替换字段**：`{{图表标签}}`（如 `CHART`）`{{占位说明}}`

```html
<section style="margin-top:24px;">
  <section style="padding:18px;border-radius:6px;background:#fdfdf8;border:1px solid #bfc1b7;text-align:center;font-family:'IBM Plex Sans',-apple-system,sans-serif;">
    <p style="margin:0 0 12px;font-size:12px;color:#65675e;font-weight:700;letter-spacing:1px;"><span leaf="">{{图表标签}}</span></p>
    <section style="min-height:140px;border-radius:6px;background:#eeefe9;display:flex;align-items:center;justify-content:center;border:1px dashed #bfc1b7;">
      <span style="font-size:14px;color:#4d4f46;"><span leaf="">{{占位说明}}</span></span>
    </section>
  </section>
</section>
```

