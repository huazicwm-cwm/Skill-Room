# Scene types: Saltmere's scenes, as builders

Every scene of Saltmere that another film can use is catalogued here as a builder, rebuilt from the film's own code and checked beside it frame by frame. Look one up when you build it; [scenes.md](scenes.md) says which one a line of the script needs, and has the options all of them share. The full spec of each builder — stage geometry, times, a worked example, every option — is in the detail files at the end; this file is for choosing the builder and for the conventions they share.

- Every px is a stage px (1920 × 1080, drawn at 2×). "Saltmere 0:29" is a place to look in the film.
- Every time is a phrase the voice says: `'so this is'`, `['the hero', 2]` for its second saying, `['the hero', 1, 1]` for its second word, or a sum: `F.A('so this is') + 0.4`.
- Numbers in braces roll in on their word where a text allows it: `{30} seconds`.
- The person's box (320 × 320 at 1456, 652) stays free by itself while they are on camera.

Saltmere's first minute is `K.hook`, `K.objects`, `K.objects`, `K.lines`, `K.desk`, `K.stack`, in that order. Start there.

## Choosing a builder

### The result and the story

- `K.hook` — the first 15 seconds: the page edge to edge, then a window, then in on its best moment.
- `K.objects` — a fact worth a second look (one file, four days, 250 prompts), acted out by live 3D objects in glass discs.
- `K.lines` — short prompts typed over close-ups: "most of them are one line, some are three words".
- `K.desk` — the page on a screen in a room: the promise, a general sentence, a chapter's first picture.
- `K.stack` — the page's parts in a column, and a new one grows in; without `add`, "it has nine sections".
- `K.who` — once, after the opening: who is talking, a wall of real work under one camera, about 30 s, no cuts. `K.board` is the same wall with places of your own (levels, versions, characters).
- `K.plate` — a name is said and there is no wall: a glass pill over a softened picture.
- `K.steps` — "there are four steps", each with its own moving example; again at the end as a recap.
- `K.recap` — one line and the steps under it: "everything I use is linked below".
- `K.chapter` — a chapter starts; never a title card, the chapter's own subject close and moving.
- `K.demo` — the result itself, between prompts: full frame for a thing you look at, in its window for a thing you use.
- `K.numbers` — what it took: two to four facts in one sentence, objects where a number can be acted out, glass cards for the rest.
- `K.end` — the last lines: links below, then a title standing in the room.
- `K.say` — words on their own, rarely: less than once a chapter.

### Prompts and the agent

- `K.prompt` — the film's backbone: a real prompt, typed over the thing it changes, in the words exactly as written. Two or three short prompts can share one scene.
- `K.agent` — the coding agent at work: the run itself, everything from the record of the real run, in Claude or Codex.
- `K.dialog` — settings and dialogs, one click a word: the two or three clicks someone has to copy, never a click that does not matter.
- `K.code` — a real file and what it makes, when the file is the subject.
- `K.files` — real files landing in the project's folder, then opening.

### Choices, comparisons and teaching

All of these use the film's one glass and one window. What they share:

- **Labels** (`chips`): `[phrase, words, key words, until?]`, lower left, 144 px in, 97 px up, 40 px type on glass. They rise 16 px in 0.5 s. Numbers roll in. `':: words ::'` is a small mono label. The key words take the accent colour. `' · '` is a wide dot between two facts.
- **A prompt bar** (`prompts`): `{ at, text, n, date, end, to }`. It is 132 px high, 40 px type; letters gather out of fine points, the button lights, and if `to: [x, y]` is given, points fly to that place on the page and a ring opens there.
- **Places on a page** are px of its own 1920 × 1080 frame, whatever size the window is.
- **With `cam` set** (the person's box above stays free), windows become 1280 px wide at 96, 200.
- A media entry is a key, `{ key, from, rate }`, or cuts on words: `[[phrase, key, from s], …]`.

- `K.grid` — many pictures, one chosen: "I made six and kept one".
- `K.pair` — the picture and what it became: two tools, two versions, a reference and the result.
- `K.compare` — before and after in one place, the same framing twice.
- `K.dodont` — do and don't: what most people type, and what works.
- `K.site` — real pages in one window: "I look in three places".
- `K.wall` — a wall of examples: "I've made a lot of these", in one shot.
- `K.marks` — pins, gaps and angles on the page, when you name a part or say a distance or an angle.
- `K.values` — an inspector moving real values: weight, spacing, radius, speed, with the thing itself changing.
- `K.timing` — the timing instrument, for teaching motion: how long, how far apart, which curve.
- `K.settings` — the same thing at three settings: "too little, right, too much".
- `K.sharp` — zoom until one breaks: why a shape stays sharp and a picture does not.
- `K.live` — a live answer to a spoken question, kept as it was said.

## Anything else

Build it with `K.custom` from the same parts, never with a new style: `tglass` for anything that holds words, `K.win` for a window, `L.typeFx` for typing, `L.tick` for numbers, `L.scanReveal` for pictures arriving, `F.pair` for footage.

```js
K.custom('two-names', {
  from: 'it has two names', media: 'hero',
  html: '<div class="fullp">' + K.pic('m full') + '</div><div class="tglass pill nm" style="left:144px;bottom:108px;padding:14px 26px"><span class="t"></span></div>',
  draw: (t, $, s) => {
    F.pop($('.nm'), t, s.from + 0.2);
    L.typeFx($('.t'), t, { text: 'two names, one page', at: L.typeFx.lin(19, s.from + 0.4, 1.2) });
    return F.pair($('.m'), t, [[s.from, 'hero']]);
  },
});
```

## Detail Files

- `~/workspace/custom-skills/video/scene-types-result-and-story.md` — full specs for `K.hook`, `K.objects`, `K.lines`, `K.desk`, `K.stack`, `K.who`/`K.board`, `K.plate`, `K.steps`, `K.recap`, `K.chapter`, `K.demo`, `K.numbers`, `K.end`, `K.say`: stage geometry, times, Saltmere lookup points, worked examples, options. Open with `muse.read` when building one of these.
- `~/workspace/custom-skills/video/scene-types-prompts-and-agent.md` — full specs for `K.prompt`, `K.agent`, `K.dialog`, `K.code`, `K.files`: stage geometry, times, worked examples, options. Open with `muse.read` when building one of these.
- `~/workspace/custom-skills/video/scene-types-choices-and-teaching.md` — full specs for `K.grid`, `K.pair`, `K.compare`, `K.dodont`, `K.site`, `K.wall`, `K.marks`, `K.values`, `K.timing`, `K.settings`, `K.sharp`, `K.live`: stage geometry, times, worked examples, options. Open with `muse.read` when building one of these; the conventions they share are above.
