# Scene types detail: prompts and the agent

Conventions (stage px, spoken-phrase times, person box) are in `~/workspace/custom-skills/video/MengTo_Skills/agent-skills/video-editing/project-to-tutorial-film/references/scene-types.md`; this file holds the full builder specs — stage geometry, times, example, options — for the builders below.

## K.prompt: a real prompt, typed over the thing it changes

**When.** The film's backbone. Every time you say what you asked for: the page on the stage, the prompt typed as you read it, the page changing. Two or three short prompts can share one scene. Use the words exactly as they were written, with "…" where you cut them.

**On the stage.**
- The page's window: 1536 × 864 at (192, 134) under a 52 px glass bar. With the person on camera: 1280 wide at (96, 200). The picture pushes in 0.6 % a second.
- The prompt bar, glass, docked in the window's foot: 1380 × 132 at (270, 844); with the person 1150 × 132 at (161, 818). It comes up 0.4 s before the first word (18 px, 0.35 s). The page darkens softly behind it.
- Its tag on the top edge: `prompt 25`, and the date rolls in once the line is typed.
- The words: 40 px, or smaller so they fit on two lines. Each letter gathers out of fine points, at most 18 a second. A line stays whole for at least 1.25 s.
- Sent: the button swells, a ring leaves it (0.8 s), points fly from it to the part of the page it changes (0.62 s), a ring opens there and the page cuts to `result`.
- It leaves in points (0.42 s). The strip then takes the same place: what the code did, in mono, the key part in the second accent.
- A bar that ends one scene and opens the next stays where it is: no exit, no entrance.
- Without `url` the picture fills the frame and only the bar is over it. With the person on camera the whole picture stands clear of both, 1306 wide at (56, 40), over its own blur (`fit: false` keeps it edge to edge).

```js
K.prompt('c-hero', {
  from: 'the first version had',
  chapter: 'c',
  url: 'my-page.html',
  media: 'heroBefore',
  prompts: [
    { n: 'prompt 25', date: '23 Nov', text: 'The title should be larger, … and the picture behind it.', at: 'the title should be larger', send: 'behind it', result: 'heroAfter', to: [520, 400] },
  ],
  says: [['it moved the picture', 'one line in the stylesheet:', 'z-index'], ['and the page was', 'the same page,', '{7} MB']],
});
```

**Options.** `media`: a key, or cuts on words `[[phrase, key, from, rate, { z: [1.7, 0.8, 0.3] }], …]`; `z` frames a part of it (scale, then x and y from 0 to 1). `prompts`: `text`, `at` (typed from), `send` (read to its end), `n`, `date`, `result`, `resultAt`, `resultFrom`, `loop`, `to` (the part of the page it changes, in the page's own 1920 × 1080; `false` for no points), `keep` (leaves so many seconds after it is sent). `says` (or `chips`): `[phrase, 'words', 'key words', until?]`; a list of those in one entry builds one strip part by part. `zoom: [[phrase, [x, y, scale] | null, { dur }], …]` on the page. `tags: [[phrase, 'words'], …]` on the window's bar. `off: phrase` (the bar leaves). `fit: false` (see above). `push` (% a second, 0 to hold). `marks`, `ptr` are the shared options in `scenes.md`.

## K.agent: the coding agent at work

**When.** The run itself: the prompt sent, the tools it used, the pictures and files that came back, the page in its own browser. Everything on it comes from the record of the real run. `app: 'claude'` (the desktop app, the default) or `app: 'codex'`.

**On the stage.**
- The app's window, whole: 1804 × 994 at (58, 43), set in the app's own type. The person's box may sit over its empty corner.
- The camera, if you give no `zoom`: in on the composer while the prompt is typed (0.9 s), out to the whole window as it is sent (0.8 s), in on the thread (1.1 s), where it follows what is new, and out again before the preview opens. A long prompt is pasted in, then read whole.
- Beats that name one thing tilt the window 7° and soften what is further away; the focus racks from part to part.
- Rows come in 0.5 s each, their four dots turning while they run. Pictures wait as points from the moment they are asked for, and arrive by a slanted scan (0.15 s apart).
- The preview pane slides in from the right in 0.8 s; the thread fades and comes back in its narrower column.

```js
K.agent('g-run', {
  from: 'this is the run',
  chapter: 'g',
  session: 'A new section',
  prompt: 'Add one new section right before pricing. Make three pictures for it in the colours of the page.',
  rows: ['Read · my-page.html', { text: 'Three pictures, then the section.' }, 'Make 3 pictures, 16:9', 'Edit · my-page.html'],
  images: ['pic1', 'pic2', 'pic3'],
  files: ['pic-1.png', 'pic-2.png', 'pic-3.png'],
  preview: 'newSection',
  previewTitle: 'my-page.html',
  at: { prompt: 'i asked for', send: 'in the colours', rows: ['first it read', 'three pictures', 'it made them', 'and then it wrote'], images: ['they came back'], preview: 'here it is' },
});
```

A long prompt taken apart, phrase by phrase, then the pictures it made:

```js
K.agent('b-shape', {
  from: 'here is the shape',
  chapter: 'b',
  rows: [{ tool: 'Make 3 pictures', detail: 'Design a finished website section, 16:9. Use the picture only for its style. The heading exactly: Field access.', until: 'the picture comes back',
    marks: [['Design a finished website section', 'design a finished'], ['only for its style', 'use the picture'], ['exactly: Field access', 'the exact words']] }],
  images: ['pic1', 'pic2', 'pic3'],
  at: { rows: ['design a finished'], images: ['the picture comes back'] },
  zoom: [['design a finished', 'row:0'], ['the picture comes back', 'images']],
});
```

A few words and a screenshot, three times, in Codex:

```js
K.agent('e-shots', {
  from: 'i also send screenshots',
  chapter: 'e',
  app: 'codex',
  session: 'My page',
  preview: 'hero',
  previewPage: 'wholePage',
  prompts: [
    { text: 'bento layout', attach: ['shot1'], at: 'bento layout' },
    { text: 'like the hero', attach: ['shot2'], at: 'like the hero' },
  ],
});
```

**Options.** `rows`: `'Edit · game.js'`, or `{ text }`, `{ media: [keys], cols, ratio }`, `{ files: [names] }`, `{ tool, detail, open, until, marks }`, in any order. `at`: `prompt`, `send`, `rows`, `images`, `files`, `reply`, `preview`, `tasks`. `zoom: [[phrase, part, { fill, fx, fy, dur, lens }], …]` with part `'prompt'`, `'sent'`, `'row:2'`, `'images'`, `'files'`, `'reply'`, `'preview'`, `'thread'`, any part of the app by its own name (`'menu+composer'`), or `null` for the whole window; `lens: false` keeps it flat; `zoom: []` shows the whole window all along. `attach` (pictures sent with the prompt). `previewPage`: a still of the whole page, under the live clip of its first screen; `previewY`, `previewScroll: [[phrase, y, seconds], …]` in page px; `previewTab`. `model: 'Opus 5.5'` or `{ name, level }`. `menu: { at, until, pick: [[phrase, 'High'], …] }` opens the model menu. `next: { text, at, send }`: a note queued while it works. `talk: { text, at, until }`: said into the microphone. `right`, `tasks`, `side` (the chats in its sidebar). `strip` (see K.dialog). `state: (t, st) => st`: anything else the app can show.

## K.dialog: settings and dialogs, one click a word

**When.** Connecting a tool, changing a setting: the two or three clicks someone has to copy. Never for a click that does not matter.

**On the stage.** The settings window, 1016 × 700, fills the frame (1.42 times, 1.48 from the second click) and leans towards what is clicked. The pointer arrives on each word and presses. The dialog opens in 0.3 s, the window behind it dims to 85 % and blurs 1.8 px; the name is typed in 0.4 s with its field lit, the button is pressed, the dialog goes and the new line is in the list. The glass strip is 40 px high type at y 896.

```js
K.dialog('a-connect', {
  from: 'setting it up',
  chapter: 'a',
  title: 'Settings',
  nav: ['General', 'Account', 'Connectors'],
  page: 'Connectors',
  sub: 'Let the agent use your other apps.',
  button: 'Browse connectors',
  dialog: { type: 'Drive', hint: 'Search connectors', result: { name: 'Drive', text: 'Your files, in the chat.', icon: 'driveIcon' }, ok: 'Connect', done: 'Connected' },
  at: { title: 'open settings', page: 'then connectors', button: 'search for', ok: 'click connect', done: 'and that is it' },
  strip: ['setting it up', 'it takes about {30} seconds', 'open settings'],
});
```

**Options.** A form instead of a search: `dialog: { title, fields: [['Name', 'ocean'], ['URL', 'https://…']], ok: 'Add' }` with `at.fields`. `strip: [phrase, words, until?, [x, y]?]`, or a list of them; also on K.agent, K.code and K.files.

## K.code: a real file, and what it makes

**When.** The file is the subject: a design file, a skill, a level, forty lines of code. Show the lines the words are about.

**On the stage.** Three layouts, chosen by what you give it:
- With `side`: the file 740 × 819 at (120, 130), 26 px mono; what it makes 892 × 502 at (884, 130), a ring on the part the lines draw, its label under it.
- With `side` and `note`: the file 1080 × 864 at (144, 108), the picture small (520 × 293), and two lines on glass.
- Alone: 1536 × 848 at (192, 116), or as tall as a short file needs.
The file scrolls to its lines in 0.55 s on their word, and they light up. Without `lines` it scrolls slowly by itself.

```js
K.code('d-file', {
  from: 'i write it down',
  chapter: 'd',
  file: 'DESIGN.md',
  text: '# My page\n\n## Fonts\n- Sans: Geist\n\n## Spacing\n- Sections 200 to 300px apart\n',
  side: [['i write it down', 'hero'], ['the spacing', 'sections']],
  label: 'the page',
  lines: [['the fonts', 3, 4, { label: 'the fonts' }], ['the spacing', 6, 7, { label: 'the spacing', ring: [5, 55, 90, 34] }]],
});
```

**Options.** `text`, or `media` (a text entry). `lines: [[phrase, first, last, { ring: [x, y, w, h] in % of the picture, label }], …]`. `label` (before the first). `note: ['a skill is', 'a small <em>file.</em>']` with `at.note`.

## K.files: files landing, then opening

**When.** Real files the work left behind, in the project's own folder.

**On the stage.** A folder window in the middle (1728 × 544 for three pictures). Each picture lands by the scan, 0.3 s apart, with its name and size under it. On its word one grows out of its place to 1484 × 830 at (218, 72) in 0.6 s, with a line about it at (144, 936); from one open file to the next it is a cut; then it goes back to the folder.

```js
K.files('g-media', {
  from: 'and they landed in',
  chapter: 'g',
  path: 'my-project › media',
  items: [{ name: 'pic-1.png', size: '1.9 MB', thumb: 'pic1' }, { name: 'pic-2.png', size: '1.8 MB', thumb: 'pic2' }, { name: 'pic-3.png', size: '1.9 MB', thumb: 'pic3' }],
  open: [['the first', 0], ['the second', 1], ['it looked at them', null], ['and it picked', 0, ':: picked :: media/<b>pic-1.png</b>']],
  pick: ['and it picked', 0],
});
```

**Options.** `at.items` (when each lands). `items[].about` (its line when it is open). `open: [[phrase, index | null, 'a line'?], …]`. `pick: [phrase, index]`: a scan passes over the one that is kept and its rim stays lit.
