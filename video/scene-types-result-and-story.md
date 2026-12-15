# Scene types detail: the result and the story

Conventions (stage px, spoken-phrase times, person box) are in `~/workspace/custom-skills/video/MengTo_Skills/agent-skills/video-editing/project-to-tutorial-film/references/scene-types.md`; this file holds the full builder specs — stage geometry, times, example, options — for the builders below.

## K.hook: the page, a window, its best moment

**When:** the first 15 seconds. The thing itself, moving, before anything is said about it. Saltmere 0:00.

**On the stage:** the page edge to edge. Then the same picture becomes a window: 1651 × 974 at (134, 53), a name on its tab, the address in the middle of the bar, corners 23 px. Then it fills the frame again as the camera goes in on the best moment, and becomes the window once more.

**Times:** out 0.95 s, in 1.1 s, back 0.9 s. Nothing else moves, so the page does.

```js
K.hook('opening', {
  from: 'so this is', media: 'hero-take', url: 'my-page.com', tab: 'My page',
  out: 'live in the browser', into: 'when I move over it', rect: [0, 8, 70, 70], back: 'and it comes back',
});
```

**Options:** `rect` is the close view in % of the page (x, y, width, height). `rect: false` when the take itself moves in, which is the sharpest way. Leave out `into` and `back` for a plain opening, leave out `out` too for a game or an app.

## K.objects: live 3D objects that act out a number

**When:** a fact worth a second look: one file, four days, 250 prompts. Saltmere 0:15, 0:20 and 28:24.

**On the stage, over a page:** glass discs of 196 px, the first at (214, 608), 242 px apart, over the quiet lower left of the page. Under each, a 52 px pill with the number in the accent colour. The page behind is 30 % darker. One object can have a name beside it in mono.
**On its own picture:** discs of 204 px at (168, 430), 280 px apart.

**Times:** an object arrives just before its word (0.6 s) and does what it is: the calendar's last leaf falls on "days", the counter runs up to its number, the spool turns. They all leave as fine dots in 0.5 s.

```js
K.objects('one-file', {
  from: "it's one HTML file", page: 'opening', leave: 'and I built it',
  items: [{ kind: 'html', name: 'my-page.html', value: '7', label: 'MB · one file', at: 'one HTML file', num: "I didn't write" }],
});
K.objects('what-it-took', {
  from: 'and I built it', page: 'opening',
  items: [
    { value: '4', label: 'days', at: 'four days' },
    { value: '1', label: 'thread', at: 'one thread' },
    { value: '250', label: 'prompts', about: true, at: 'about two hundred', num: 'two hundred and fifty' },
  ],
});
```

**Options:** `page` is a `K.hook`'s id: its page goes on behind, on the same clock, so no cut is seen. Or `media`, a full-frame picture. `kind`: `calendar` `thread` `counter` `html` `hourglass` `contract` `appstack`. It is guessed from the label (days, threads, prompts, files, hours, deals, apps). `media` in an item puts a clip of your own object in the disc. `at` is when the object comes, `num` when its number lands, `leave` when they all go.

## K.lines: short prompts, typed over close-ups

**When:** "most of them are one line, some are three words". Saltmere 0:25.

**On the stage:** a close-up full frame, dark at its foot. Numbered lines at the lower left, 50 px type, 80 px apart, the last one at y 886.

**Times:** 17 letters a second, each letter gathering out of fine points. A line's number ticks in when the line is whole. A line has until the next one starts: when there is no room, its first letters are already there.

```js
K.lines('short-prompts', {
  from: 'most of them are', lines: ['Make the smallest text 11 px.', 'use border gradients.'],
  media: [['most of them are', 'type-close'], ['some are three words', 'border-close', 0, 1, { cut: true }]],
  at: { lines: [['most of them are', 1], ['one line', 1]] },
});
```

**Options:** `first` is the first line's number. Two or three lines, never more.

## K.desk: the page on a screen in a room

**When:** the promise ("in this video I'll show you"), a general sentence with nothing to show, or a chapter's first picture. Saltmere 0:29.

**On the stage:** a 3D or filmed shot of a desk, full frame. The real page plays on its screen, put there corner by corner on every frame.

**Times:** the camera move is in the shot. `land` lines the shot's last frame up with the end of a phrase: the move arrives square on the screen, and the page has the frame. A shot longer than its sentence loses its start, never its speed.

```js
K.desk('in-this-video', { from: 'and in this video', plate: 'pull-back', media: 'page-scroll', land: 'like this yourself' });
K.desk('i-start-with', { from: 'I never start', plate: 'over-the-shoulder' }); // a shot with its own screen, no page to put in
```

In `media.json`: `"pull-back": { "src": "blender/pull-back.mp4", "quads": "blender/pull-back.json" }`. The file is a list of four corners a frame (top left, top right, bottom right, bottom left), or Blender's own `{ width, height, frames: [{ TL, TR, BR, BL }] }`. A still takes `"quad"`.

**Options:** `into` (the camera goes through the glass on a phrase, 1.3 s), `start` (seconds into the shot), `matte` (a clip, white where the screen is seen, for things standing in front of it).

## K.stack: the page's parts, and a new one grows in

**When:** "then I asked for a whole new section". Also, without `add`, "it has nine sections". Saltmere 0:37, the best shot of its opening.

**On the stage:** the real sections in a column, 1920 px wide each, 299 px apart, their names in mono at the left. The camera opens on the part the viewer just saw, half size, and glides out along the column.

**Times**

| Beat | What happens |
|---|---|
| `seam` | a line of light between two parts: here |
| `open` | the column parts in 0.85 s and the new part grows from its top edge, always smaller than the gap |
| `name` | an outline draws itself round it in 0.6 s, its label lands beside it |
| `close` to `there` | the camera goes in until the part is 1440 px wide |
| each picture's `at` | it sharpens into its card in 0.5 s, its caption 0.12 s later |

```js
K.stack('new-section', {
  from: 'then near the end', start: 2,
  parts: ['hero', 'features', 'history', 'pricing', 'footer'].map((k) => ({ name: '#' + k, media: 'sec-' + k })),
  add: {
    before: 3, name: '#field-day', media: 'sec-new-empty', label: [':: new section ::', 'A day on the water'],
    film: { media: 'loop', rect: [196, 0, 1528, 842], at: 'the video for it' },
    pictures: [0, 1, 2].map((i) => ({ media: 'still-' + i, rect: [225 + i * 496, 843, 477, 321], cap: ['First light', '05:42'], at: ['the pictures', 1, i] })),
  },
  at: { seam: 'something new', open: 'add a whole', name: 'new section', close: 'to this page', there: 'and it made' },
});
```

**Options:** each part is a capture of that section, 3840 px wide. `media` in `add` is the new section with its pictures still missing. `rect` is in px of the section at 1920 wide. `cam: false` centres the close view when nobody is in the corner.

## K.who: a wall of real work, one camera

**When:** once, after the opening: who is talking. About 30 s, no cuts. Saltmere 1:22.

**On the stage:** a dark glass wall turned 10° in perspective. Two large windows (1760 px wide), smaller ones under them (1155 px), tall cards in four columns at the right. What the camera looks at is sharp, the rest falls out of focus.

**Times:** the camera takes 1.1 to 1.6 s from one thing to the next and keeps drifting 0.6 % a second. Cards arrive by a scan of dots, 85 ms apart. Numbers stand on glass cards in front (600 × 440), the wall dark and soft behind. At the end a few tiles come out of it, and the first grows to the full frame, whole 0.25 s before the cut: open the next scene on that very picture.

```js
K.who('who-i-am', {
  from: 'my name is',
  big: [{ media: 'my-site', url: 'my-site.com' }, { media: 'my-app', url: 'my-app.com' }],
  small: ['one', 'two', 'three', 'four', 'five', 'six'].map((k) => ({ media: 'work-' + k, url: 'my-site.com/' + k })),
  posts: ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h'].map((k) => ({ media: 'post-' + k })),
  plate: { name: 'Your Name', line: ':: what you do ::', avatar: 'face', at: 'your name', until: 'and I teach' },
  stops: [['my name is', 'small', { fill: 0.75, x: 200, y: -450 }], ['my first site', 'big:0', { arrive: true }], ['I also run', 'big:1'], ['where I share', 'small'], ['and I post', 'posts'], ["I've made a lot", null]],
  scan: 'a lot of experiments', pick: ['like this one', 'small:1', 'and I post'], wave: 'of these pages',
  tiles: [['Concepts', 'board', 'and the good ones'], ['The hero', 'hero', 'all come'], ['Layers', 'layers', 'out of'], ['The media', 'media', 'the same']], grow: 'four steps',
});
```

**Options:** a stop is `[phrase, what, { dur, fill, arrive, x, y, dx }]`. `what`: `null` (all of it), `'big'` `'small'` `'posts'` `'pills'`, `'small:1'`, or an index. The camera leaves on the phrase; with `arrive: true` it is there on it. `pick` lights one window's rim and dims its neighbours until the third phrase. `pills: [['X', phrase]]` puts names under the posts. `numbers: [{ kind, eyebrow, value, unit, about, at, act }]` are the glass cards, `numbersOff` when they go. Leave out any part you don't need.

**K.board** is the same wall with places of your own: `items: [{ media, x, y, w, h, title }]`. Use it for levels, versions or characters. `tilt: false` keeps it flat.

## K.plate: a name over a picture

**When:** a name is said and there is no wall.

**On the stage:** the picture goes soft and darker, and a glass pill lands at (144, 824): a 96 px face, the name at 52 px, one mono line.

```js
K.plate('hello', { from: "I'm", media: 'studio', name: 'Your Name', line: ':: what you do ::', avatar: 'face', until: 'and today' });
```

## K.steps: the steps, each with its own moving example

**When:** "there are four steps". Saltmere 1:54. And again at the end, as a recap.

**On the stage:** a real example of each step, full frame. One glass rail at (144, 860): every number, and the name of the one being said.

**Times:** the name opens on its word in 0.28 s as the last one closes. The picture changes between two words, 0.22 s. A still comes closer 0.8 % a second.

```js
K.steps('the-map', {
  from: 'step one', steps: ['Concepts', 'The hero', 'Layers', 'The media'],
  at: { steps: ['step one', 'step two', 'step three', 'step four'], rail: 'as pictures' },
  media: [['step one', 'board'], ['step two', 'hero-close'], ['step three', 'scroll'], ['step four', 'footer']],
});
K.steps('try-it', { from: 'if you want to try', says: true, steps: ['Ask for the page as pictures.', 'One section at a time.'], at: { steps: ['ask for', 'one section'] }, media: [['ask for', 'board'], ['one section', 'features']] });
```

**Options:** `at.rail` and `at.off` are when the rail comes and goes. `says: true` drops the rail: each step is a whole line on its own chip. `head: ['start', 'small.']` is the label before the first one.

## K.recap: one line, and the steps under it

**When:** "everything I use is linked below". Saltmere 2:17.

**On the stage:** the work or the room, full frame, dark at its foot. One 40 px line at (144, 792), the steps as chips in a row at y 894, 330 px apart.

```js
K.recap('linked', { from: 'everything I use', media: 'desk', line: ['everything I use is', 'linked below.'], steps: ['Concepts', 'The hero', 'Layers'], at: { steps: "so don't" } });
```

## K.chapter: a chapter starts

**When:** every step. The viewer knows where they are in 2 s.

**On the stage:** never a title card. The chapter's own subject, close, full frame and moving, or a shot of the room. One glass label: a 28 px mono line over a 58 px bold one. Without `eyebrow`: a light 36 px line over a heavy 64 px one.

**Times:** a straight cut in. The label rises 16 px in 0.5 s, its words one by one. It leaves before the picture changes.

```js
K.chapter('step-two', { from: 'step two is', title: ['step two,', '<em>the hero.</em>'], eyebrow: 'step 2 of 4', pos: 'top', media: [['step two is', 'hero-close'], ['so I spent', 'desk-top']], until: 'on one object' });
K.chapter('step-four', { from: 'now step four', title: ['step four,', 'I asked <em>my agent.</em>'], media: 'room-orbit' });
```

**Options:** `pos`: `'low'` (lower left), `'top'` (upper left), `'cam'` (right-aligned over the person's box). Put it where the picture is quiet.

## K.demo: the result itself

**When:** between prompts, all the time. Full frame for a thing you look at, in its window for a thing you use.

**On the stage, full frame:** one clip edge to edge. One mono label at the lower left (32 px) that grows as each part is said: "530 flowers · real bark texture · falling leaves".
**In its window:** 1536 × 916 at (192, 82), the picture exactly 16:9. With `cam: 'beside'`: 1280 × 772 at (96, 200).

```js
K.demo('the-tree', {
  from: 'at one point', media: 'tree-take',
  line: [['five hundred', '<b>530</b> flowers'], ['real bark', 'real bark texture'], ['falling leaves', 'falling leaves']],
});
K.demo('one-card', { from: 'then fix one', media: 'stats', part: { x: 520, y: 300, w: 940, h: 560 }, chips: [['then fix one', 'One thing at a time,', 'in one line.']] });
```

**Options:** `line` is the growing label and `lineOff` when it goes; `<b>` is the mono accent. `chips` are the short sans ones. `part` shows one part of the picture alone, as a card over a soft, dark copy of it. `zoom`, `marks`, `ptr`, `keys` are the shared options in `scenes.md`. A `zoom` rect in a window is in px of 1536 × 864.

## K.numbers: what it took

**When:** two to four facts in one sentence. Saltmere 28:24.

**On the stage:** a number that an object can act out (days, threads, prompts, hours, files) gets its object: see `K.objects`. The others stand on glass cards, 600 px wide, a mono label over a light 92 px number. The first makes room as the next arrives.

```js
K.numbers('the-cost', { from: 'now what did', media: 'forest', items: [['4', 'days', 'four days'], ['1', 'thread', 'one thread'], { value: '250', label: 'prompts', about: true, at: 'about two hundred' }] });
```

**Options:** `objects: false` always uses cards. `veil` is how dark the picture behind goes (0 to 1). `leave` is when they all go.

## K.end: the last lines

**When:** the sign-off. The room, or the result, full frame.

**On the stage:** first the label "linked **below.**" at (144, 704) with chips under it at y 884. Then a title that stands in the room: turned 16°, a light line over heavy ones, 1105 px wide from (144, 90).

**Times:** each title word gathers out of fine grains in 0.3 s and is whole on its own sound. A title the voice does not say comes word by word, 0.2 s apart. A shot that ends goes on as a slow push, so the film never stops on a still.

```js
K.end('links', { from: 'the page and the skills', media: 'room', below: ['linked', 'below.'], lines: ['the page', 'the skills'], credit: ['sponsored by', 'Name'], off: 'and if you want' });
K.end('the-end', { from: 'and if you want', media: { key: 'room', from: 4 }, title: ['Build your own', 'worlds, games', 'and <em>pages.</em>'], url: 'my-site.com', at: { title: 'and if you want', url: "it's on" } });
```

**Options:** `at.title` can be one phrase a line. `url` is a mono line under the title.

## K.say: words on their own, rarely

`title: ['one thing', 'at a <em>time.</em>']`, `media` behind, dark and soft. Saltmere does this less than once a chapter.
