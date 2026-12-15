# Scene types detail: choices, comparisons and teaching

Conventions (stage px, spoken-phrase times, person box) and the conventions these builders share (chips, prompt bar, page places, media entries) are in `~/workspace/custom-skills/video/MengTo_Skills/agent-skills/video-editing/project-to-tutorial-film/references/scene-types.md`; this file holds the full builder specs — stage geometry, times, example, options — for the builders below.

## K.grid: many pictures, one chosen

**When:** "I made six and kept one." Concepts, level art, characters, icons, shots.

**On the stage:** six tiles of 568 × 319.5 px, 8 px apart, from 100, 100 (four: 706 px wide; ten: 336 px; eleven or twelve: 419.5 px; a short last row sits in the middle). Beside the person: 520 px. They are there at the cut, or arrive by a scan of dots (0.7 s each, a row every 0.16 s). On the pick a thin scan crosses the chosen one in 0.42 s, its rim lights, the others go to 35 % in 0.4 s. 0.9 s later it grows to the whole frame in 0.9 s. The block grows as one, 0.6 % a second.

```js
K.grid('six-heroes', {
  from: 'I made six', items: ['h1', 'h2', 'h3', 'h4', 'h5', 'h6'],
  pick: { i: 3, at: 'I kept this one' },
  chips: [['I made six', ':: first drafts :: 6 versions of the hero']],
});
```

**Options:** `cols`, `ratio`, `place: [tile width, gap, left, top]`, `push` · `at: { items }`: one phrase (row by row) or a phrase each · `pick.stay`: it stays in its place with its rim lit (the way to use it beside the person) · `pick.hold`: seconds before it grows · several picks in a list: each lights 0.08 s after the last · `focus: [[phrase, [0, 1]], [phrase, [2, 3]]]`: those two tiles move out to a pair, then the next two take their places · `then: [{ at, items, cols, pick }]`: a second set takes over in the same scene.

## K.pair: the picture and what it became

**When:** "this is the picture, and this is the page." Two tools, two versions, a reference and the result.

**On the stage:** two panels of 834 × 469 px at 120 and 966, y 305, with `:: the picture ::` and `:: the page ::` 66 px above, in mono. Beside the person they sit at y 150. The left one is there at the cut; the right one rises 18 px in 0.55 s on its word, its label 0.15 s later.

```js
K.pair('picture-and-page', {
  from: 'this was the picture', left: 'concept', right: { key: 'page-live', from: 1.2 },
  labels: ['the picture', 'the page'], at: { right: 'and this is the page' },
  chips: [['built from it', 'built', 'from it.']],
});
```

## K.compare: before and after in one place

**When:** the same framing twice: dark and light, before and after a note, a picture and the page built from it.

**On the stage:** with `url`, the page window (1536 px wide at 192, 82) with both names in the glass at its foot and a caption between them. A 3 px line of light crosses and the after is there behind it: 1.1 s. With `half: true` it comes in from the right in 1.2 s, stops in the middle and keeps swaying 14 %, so both halves stay readable. With `card: true`, a 1392 × 783 px picture at 264, 52 and a label below; the wipe takes 0.5 s. With neither, the whole frame.

```js
K.compare('dark-and-light', {
  from: 'this is dark mode', url: 'my-page.com', half: true, before: 'hero-dark', after: 'hero-light',
  labels: ['dark', 'light'], caption: 'one colour changed', at: { after: 'and this is light', caption: 'one colour' },
});
```

**Options:** `soft: true`: no line, a 180 px soft edge in 0.8 s · `sync: true`: both clips run from the scene's start · `dur` · `zoom: [[phrase, [x, y, w, h]], …]`.

## K.dodont: do and don't

**When:** you teach a habit: what most people type, and what works.

**On the stage:** two whole demos 840 px wide at 100 and 980, a hairline between them, `:: don't ::` in red and `:: do ::` in cyan above, thin rims in the same colours, the prompt typed on a glass strip under the picture (30 px), one line of words under that (32 px). Each half arrives in 0.5 s, 20 px up. With `wipe: true` both take one place, 1160 px wide at 380, 152, and the second wipes over the first with a soft 180 px edge in 0.8 s.

```js
K.dodont('ask-for-pictures', {
  from: 'most people type', wipe: true, at: { dont: 'most people type', do: 'I ask for pictures' },
  dont: { agent: { media: 'page-before', under: 'page-tall', title: 'My page', url: 'index.html' }, prompt: 'add a pricing section.', label: 'what most people type' },
  do: { agent: { media: 'page-after', under: 'page-tall', title: 'My page', url: 'index.html' }, prompt: 'Give me some concepts for a pricing section.', label: 'I ask for pictures first.' },
});
```

**A half takes** `media` (a picture or a clip) · `agent: { media, under, title, tab, url }` (the agent's window with the prompt as a bubble and the page in its pane; `under` is a tall capture that fills the pane below the clip) · `prompt` or `code` alone (typed in a window; `title` names it) · `html` (792 px wide) with `draw(t, el)` · `prompts: [{ at, text, end }, …]` for several short ones in a row · `label`, where `{100}` rolls in as a number · `at`, `end`: when the prompt is typed · `strip: false`. Also `top`, `labels: { dont, do }`.

## K.site: real pages in one window

**When:** "I look in three places." Galleries, docs, libraries, a post about them.

**On the stage:** the window, 1676 × 994 px at 122, 43, its page exactly 16:9. Each page comes up over the last in 0.3 s and its address types itself in 0.35 s. A tall capture rests 0.8 s, then scrolls 60 px a second. A post stands beside the site it names: the window moves to 1113 px wide in 1.2 s, the post (544 px, on glass) slides in from the right a second after. A label moves the window up to 1360 px wide first, so it is never over the page; beside the person the window stays and the label sits on it.

```js
K.site('where-i-look', {
  from: 'I look in three',
  sites: [
    { at: 'I look in three', media: 'site-gallery', url: 'a-gallery.com', ptr: [['I look in three', 1500, 820], ['then the fonts', 960, 430]] },
    { at: 'then the fonts', media: 'site-fonts', url: 'a-font-library.com' },
    { at: 'and the docs', media: 'site-docs', url: 'docs.example.com' },
  ],
  post: { at: 'I keep a short list', until: 'then the fonts', media: 'my-post' },
  chips: [['ask for ten', 'ask for 10 pricing sections', ':: from real products ::']],
});
```

## K.wall: a wall of examples

**When:** "I've made a lot of these." Your work, your posts, everything the film will use, in one shot.

**On the stage:** every example is a window on one slab, turned 10° in perspective with a shallow focus; two big ones (`big: true`) on top, three to a row below, posts in four columns at the right. The camera opens on the windows, then flies to each stop in 0.6 to 1.3 s, dipping back on the way, and keeps drifting. `soft` puts the wall out of focus behind a name or a card.

```js
K.wall('my-work', {
  from: 'my name is',
  tiles: [{ media: 'site-a', url: 'a.com', big: true }, { media: 'site-b', url: 'b.com', big: true }, { media: 'page-1' }, { media: 'page-2' }, { media: 'page-3' }],
  posts: ['post-1', 'post-2', 'post-3', 'post-4'], at: { posts: 'and I post' },
  stops: [['I teach at', 0], ['I also run', 1], ['where I share', 'tiles'], ['and I post', 'posts'], ["I've made a lot", 'all']],
  pick: [['like this one', 3]], soft: [['my name is', 'I teach at']],
});
```

## K.marks: pins, gaps and angles on the page

**When:** you name a part of the page, or say a distance or an angle.

**On the stage:** a pin is a 14 px dot on the thing, a 2 px line and a glass chip; the dot lands first, the chip 0.2 s later. A gap is a bracket that draws itself in 0.6 s with its name beside it. An angle draws its line and arc. A ring closes round a part from 44 px to 14 px away in 0.45 s. In the page window with `url`, else on the whole frame.

```js
K.marks('two-fonts', {
  from: 'the page uses one', media: 'hero',
  pins: [['one family', [300, 214], [88, 112], 'Geist', 'one family'], ['with its mono', [1730, 747], [1220, 650], 'GEIST MONO', 'small labels', undefined, 'mono']],
});
K.marks('more-space', {
  from: 'we need more space', url: 'index.html', media: 'features',
  gaps: [['between sections', [150, 540, 300], 'spacing between sections']],
  prompts: [{ at: 'we need more space', text: 'We need more spacing between sections.', n: '35', date: '21 Nov' }],
});
```

**Options:** `pins`: `[phrase, [x, y] of the thing, [x, y] of the chip, big words, small words, until, 'mono']`; with no big words, `'accent · details'` sets the first part in the accent colour · `gaps`: `[phrase, [x, y, length], words, until, 'across']` · `angles: [[phrase, [x, y], 45, until]]` · `rings: [[phrase, [x, y, w, h], until]]` · `zoom: [[phrase, [x, y, w, h] or null, { fill, dur }]]`: the marks stay on their places.

## K.values: an inspector moving real values

**When:** you explain a number: weight, spacing, radius, speed. The thing itself has to change as you say it.

**On the stage:** the page, 1172 px wide at 144, 96; beside it glass cards of 436 px at 1340, stacked from y 150, a hairline from each to the thing it measures. A value moves over 0.9 s from its word, its knob with it. A live page (`page`, real HTML at 1920 × 1080) changes with it through `set`.

```js
K.values('heading-and-label', {
  from: 'the headline is thin', url: 'index.html',
  css: '.h{position:absolute;left:0;right:0;top:300px;text-align:center;font:640 92px/1.1 var(--sans)}',
  page: '<p class="h">Reading the Coast</p>',
  cards: [{
    title: 'heading', name: 'Geist', to: [1290, 340],
    rows: [
      { k: 'weight', min: 100, max: 900, from: 640, to: [['is thin', 400]], set: ['.h', 'fontWeight'] },
      { k: 'letter-spacing', min: -0.1, max: 0.1, zero: 0, from: 0, dp: 3, unit: 'em', to: [['pulled tight', -0.025]], set: ['.h', 'letterSpacing'] },
    ],
  }],
});
```

**Options:** a captured clip with `media` instead of `page` · a card's `at`, `then: [[phrase, new title]]`, `names: [[phrase, name, font]]`, `y` · a row of words: `{ k: 'case', from: 'as typed', to: [[phrase, 'uppercase']], set: ['.l', 'textTransform', { uppercase: 'uppercase' }] }` · `zoom`, `prompts`.

## K.timing: the timing instrument

**When:** you teach motion: how long, how far apart, which curve.

**On the stage:** a real heading in a window (1480 × 515 px at 220, 60) that plays live; under it the same clock on glass (1480 × 379 px): one bar a word, the playhead, the milliseconds, the ease curve with a dot riding it, and five values that light on their words.

```js
K.timing('words-arrive', {
  from: 'now look at the headings', url: 'index.html', words: ['Reading the Coast', 'in Real Time'], over: 'features',
  motion: { dur: 520, gap: 44, rise: 0.36, blur: 5, ease: [0.2, 0.72, 0.22, 1], easeName: 'ease out' },
  plays: [['now look at the headings', 0.2], ['one after the other', 1]],
  lit: [['each word fades in', 'opacity', 'rises a little'], ['rises a little', 'rise', 'comes out of a blur'], ['one after the other', 'gap']],
  tags: [['now look at the headings', '0.2× speed', 'one after the other'], ['one after the other', 'real speed']],
});
```

**Options:** `media`: the page behind the heading · `under`: a line below it · `plays: [[phrase, speed]]` · `gaps: [[phrase, ms]]`: the delay changes and the bars slide · `prompt: { at, text, n, until }`: the panel makes room for the prompt, and the heading plays again where it lands · `full: [[phrase, until, 'page clock 0.25×']]`: the heading fills the frame · `tilt: { from, until, focus: [[phrase, 'heading' or 'bars']] }`: one lens beat · `three: { at, items, pick, pickAt, note }`: the window shrinks into the middle one of three settings.

## K.settings: the same thing at three settings

**When:** "too little, right, too much."

**On the stage:** three windows 580 px wide at 58, 670 and 1282, y 190, only one setting different; under each its bars, its value in 54 px and a short line. On its word the right one gets a 2 px glow and the others go to 45 %. A note with the curve can come in below.

```js
K.settings('the-delay', {
  from: 'I keep the delay', words: ['Reading the Coast', 'in Real Time'], plays: [['I keep the delay', 1]], at: { pick: 'keep it short' },
  items: [{ gap: 0, big: '0 ms', small: 'all at once' }, { gap: 44, big: '44 ms', small: 'keep it 40–90 ms' }, { gap: 180, big: 'too slow', small: 'over 90 ms' }],
  note: { at: 'never use bounce', text: 'ease out,', key: 'never bounce', small: 'cubic-bezier(.2, .72, .22, 1)' },
});
```

**Options:** `media` in an item instead of `gap`: three pictures or clips · `pick`: which one is right (1).

## K.sharp: zoom until one breaks

**When:** you teach a format: why a shape stays sharp and a picture does not.

**On the stage:** the shape draws itself as a line in 1.3 s and fills, on an 834 × 660 px panel in the middle. On `points` its anchor points show for 1.3 s. On `beside` it moves right, the picture joins it at the left, and both zoom into the same tip, 1 to 14 times in 2.5 s.

```js
K.sharp('png-and-svg', {
  from: 'then it was traced', pixels: 'logo-png', shape: 'M50 5L95 95L5 95Z', viewBox: [0, 0, 100, 100], tip: [50, 8],
  names: ['logo.png', 'logo.svg'], at: { points: 'shapes, not pixels', beside: 'sharp at any size' },
  chips: [['shapes, not pixels', ':: an SVG :: shapes, not pixels', '', 'sharp at any size'], ['the file is tiny', 'logo.png 1.3 MB · logo.svg 3 KB']],
});
```

`pixels` is a PNG with a transparent ground: the kit finds where its ink is, so both zoom into the same place.

## K.live: a live answer to a spoken question

**When:** a real answer from a talk or a webinar, kept as it was said.

**On the stage:** the question on glass at the lower left for 2.7 s (56 px, 144 px in). The person in a larger box, 400 px at 1376, 572, with where it was recorded in its foot. What they talk about plays at 68 % at the top left, over its own blurred light. What they would type lands in a prompt bar 1206 px wide; numbers they say line up at the top.

```js
K.live('how-long', {
  from: 'the minimum would be', key: 'W1', question: 'How long do I usually take?', tag: 'Weekly webinar · example.com',
  media: [['the minimum would be', 'page-live'], ['an entire app', 'app-live']],
  stats: [['three hours', '3 hours'], ['a full day', '24 hours']],
});
```

**Options:** `key`: the paragraph said on camera (found by time if left out) · `full: true`: the demo fills the frame · `frame: { s, x, y }` · `prompts` · `hold`: how long the question stays · `eyebrow`.
