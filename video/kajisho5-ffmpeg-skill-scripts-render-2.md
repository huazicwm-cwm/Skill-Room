# ffmpeg-skill scripts — render.py (continued) and delivery templates

Per-tool detail for the kajisho5 ffmpeg-skill. Shared flags, time grammar and verdict thresholds are in `~/workspace/custom-skills/video/kajisho5__ffmpeg-skill/references/scripts.md`.

### render.py (continued) — normalize, stems, overlays, chapters, cache, snap

Command syntax, one-encode path, preview, compare-project, timeline export and plans are in the render-1 detail file.

`"export": {"preset": "reels", "normalize": true}` forwards `export.py --normalize`
so the rendered file meets the platform's loudness without a separate pass. Since
1.9.0 it is on by default when the preset is a platform's (`youtube`, `youtube4k`,
`youtube-hdr`, `youtube-av1`, `reels`, `tiktok`, `shorts`, `x`, `linkedin`, `facebook`:
`export.PLATFORM_OF`) and the project has no `loudness` stage; `"normalize": false` opts out.

`"audio": {"stems": {"dialogue": -2, "music": -18, "effects": -24}}` names one
level per element of the mix: `dialogue` is the main track's gain, `music` the
bed's level, `effects` the level of the third file `"audio": {"effects":
"sfx.wav"}` adds (never ducked). Each maps to the flag of the same meaning
(`--gain`, `--music-volume`, `--effects-volume`); an explicit flag next to a
stem wins, and a stems level with no file to apply it to (`effects` without
`"effects"`, `music` without `"music"`) is refused, `kind: input`.
`"audio": {"voice": "light"|"medium"|"strong"}` picks the voice strength
(`true` is `medium`).

An `overlays[]` entry draws one of `"logo": true`, `"image"`, `"text"` or
`"video"` (#326: a picture-in-picture or green-screen layer, `overlay.py
--video`), with `position`, `scale`, `opacity`, `start`, `end`, `margin`,
`platform` (and `fade`, `box`, `font*` for the still/text kinds) mapping to
overlay.py's flags. `scale` is the layer width in px for a logo, image or
video (`"scale": 480` is 480 px of the delivered frame, because the stage
runs after `fit`). A text entry's size is `font_size`; `scale` on a text-only
entry is refused (`kind: input`) rather than drawn at the default font size.
`"chromakey": "0x00ff00"`, `"chromakey_similarity"` and
`"chromakey_blend"` key a colour out of the video layer. A template's
safe margins apply as they do to a logo. Also refused before the
first stage: `video` together with `logo`/`image`/`text` in one entry (a
logo, image and text together still draw the first of them, as before), a
`chromakey*` key without `video`, `chromakey_similarity`/`_blend` without
`chromakey`, and a layer file that does not exist (under `--dry-run` too: no
earlier stage writes it). The layer's content is in the stage's `--cache`
key, so replacing the file re-runs `overlays` and what follows it; paths are
relative to the project file; `--export-timeline` lists the layer under
`not_exported`.

`"chapters"` is a chapters file path, or an inline list of `{"at": TIME,
"title": STR}`; it runs `metadata.py` on the delivered file as the last stage
before `check`, so the markers are in the file that ships (streams copied). The
entries and the file path are validated before the first stage runs, and the
stage plans its `metadata.py` command under `--dry-run`/`--plan` like every
other stage, so the plan lists `chapters` and the run does the same work. An
inline title is one line: a line feed, carriage return or NUL in it is refused
(`kind: input`), since the chapters file holds one `TIME TITLE` line per chapter
and FFmpeg ends a title at NUL. Under `--dry-run` the list is written to a
temporary file, not into the work directory.

**`--stop-after export`** stops once the delivery is written: the chapters and
check stages do not run (and their sections are not read). **Without an export
stage** the delivery is the last stage's file copied as it is (`.mp4`, or the
audio container of an audio-only output), so an output named for another
container (`.webm`, `.mkv`) is refused, `kind: input`, before the first stage
when the copy is certainly an intermediate and at the copy otherwise (a single
uncut clip that no stage touches is its source, copied as it is); `.mov`,
`.m4v`, `.m4a` and `.3gp` are the MP4 family and are accepted.

**The work directory.** Without `--work`, each run makes a new
`<output>_work_<pid>_<random>/` beside the output and removes it at exit (kept
with `--keep`, or by a `--stop-after` preview whose output is in it). `--work
DIR` is used as given and never emptied; a stage file an earlier render wrote
there, still unchanged (size, mtime, inode: `DIR/.ffskill-render-stages.json`
records them), is replaced without `--overwrite`, while any other existing file
is refused as before. A `--dry-run` writes nothing there and removes a `--work`
directory it had to create.

**`--cache DIR` (1.17)** reuses the artifact of a stage that already ran with
exactly the same arguments and the same inputs. Opt-in only: **there is no
default cache directory** — one appearing on someone's disk unasked would
contradict this tool's "a plan leaves nothing behind" posture. The key is a
sha1 over the stage name, the tool, its arguments (every existing path replaced
by its content hash), the input hashes, the **forwarded** flags (`--fast`,
`--overwrite`, `--timeout`; render.py has no `--codec`), the GPU setting (`--hw`/`--no-hw`,
`FFMPEG_SKILL_HW`), the output's extension, and **the ffmpeg
build banner, the skill version and the contract version**. `--fast` matters as
much as any of them: it rewrites every child's preset to `veryfast`, so without
it in the key a `--cache --fast` draft would be served back to a later run that
asked for the delivery. The banner rather than `major.minor` because two 7.1.x
builds with different libx264 produce different bytes from the same command. Those last three are in the key deliberately: a
different build simply *misses* rather than being asked to trust a file it did
not write, and a stage whose implementation changed cannot serve back an
artifact the old one produced. Each entry is `DIR/<key><ext>` plus a
`DIR/<key>.json` sidecar (stage, versions, creation time, size, seconds). A hit
hardlinks the artifact into the work directory, or copies it where the
filesystem will not link — never moves it, since the cache has to outlive the
run's own cleanup. A miss is work to do, not an error, but never a silent one:
`cache.miss_reasons` says why each stage missed (`not_cached`, `sidecar_missing`,
`artifact_missing`, `sidecar_corrupt`, `artifact_truncated`, `no_output_path`, and
`destination_not_owned` when the file already at a stage's path in `--work` is not one this
render wrote: the stage runs and refuses it by its own overwrite rule), and a
damaged entry (`sidecar_corrupt`, `artifact_truncated`) is also a
`cache_entry_damaged` warning and a line in `DIR/.ffskill-audit.jsonl`. A sidecar keeps
the stage's `verified`, `verification`, `notes` and `diagnostics`, and a hit replays
them, so a cached stage counts toward the render's `verified` as a live one does. A
store that fails is a `cache_store_failed` warning (the run is unaffected). The key is made
again when the stage ends: a stage whose inputs (a `--brand` file's logo or font included)
changed while it ran stores nothing, a `cache_inputs_changed` skip (#540); a change undone
before the stage ends is not seen.

A stage whose flags changed misses the cache, so editing the captions block (for
example to `"fit_size": "off"`) re-runs captions and everything after it and
serves the earlier stages from the cache. A file is keyed by its name, size,
modification time (in nanoseconds; in whole seconds up to 3.8.4) and
first and last MiB, the batch cache's key (`batch.file_key()`); a file whose
mtime was set back to the old value keeps its key. The chapters file an inline
`chapters` list is written to is new every run, so it is keyed by its content
instead, and the chapters stage hits when the delivery under it is the cached
one (an export served from the cache; a delivery copied without an export stage
is a new file, and misses).

`stages_done` is unchanged: a cached stage is still a stage that happened.
Nothing is written under `--dry-run`, which instead reports `cache.would_hit`.
Result: `cache.dir`, `cache.ffmpeg`, `cache.hits`, `cache.misses`,
`cache.miss_reasons`, `cache.saved_seconds`, `cache.entries`. `--from STAGE` starts at that stage and
takes every earlier one from the cache; without `--cache`, or when an earlier
stage is not there, it refuses (`kind: input`) rather than quietly re-encoding
what it promised to skip. An unwritable cache directory is `kind: output`.

`"snap": {"to": "beats", "tolerance": 0.12, "min_confidence": 0.5, "source":
"music.mp3"}` at the project root (or inside one clip) forwards `--snap beats`
to the clip cut for every clip that has `in`/`out`; the measured grid comes back
in the render result's `snap`. A project without `"snap"` builds the command
line 1.16 built.

Stages: clips (cut, optional speed) → join (transition) → silence → fit →
captions → graphics → overlays → audio → loudness → export → chapters → check. Keys mirror the
CLI flags of each script (see the docstring); a key `render.py` does not read -- at
the top level or in any stage/clip object -- is refused (`kind: input`) naming the
key and the nearest valid one, never silently ignored. Use it whenever an edit has
more than two steps or the user is likely to ask for changes: edit the JSON,
re-render, and the result is reproducible. `--dry-run --json` prints the
complete command plan for review.


### Delivery templates — one command per destination (1.14)
```
render.py --template tiktok INPUT [--cues cues.txt | --srt subs.srt] [--logo logo.png] [--title "..."]
          [--brand brand.json] [--chapters chapters.txt] [--image cover.png] [--fit crop|pad|blur] [-o OUT]
render.py --template all INPUT ...        # or a comma list: one delivery per destination + <stem>_pack.md
render.py --list-templates                # the table below, from the running install
render.py --template tiktok INPUT --write-project project.json    # fill it, edit it, render it later
```
A template is a `render.py` project shipped in `templates/<name>.json` with `$INPUT`, `$OUTPUT`,
`$CUES`/`$SRT`, `$LOGO`, `$TITLE`, `$BRAND`, `$CHAPTERS` and `$IMAGE` placeholders. Filling it substitutes
what the run was given and **drops any block whose placeholder has no value** — no `--logo` means
no overlay stage at all, not an overlay of nothing. The filled project then renders through the
normal stages, so `--dry-run --json`, `--stop-after` and the work directory behave as always. An
unknown name is refused (`kind: input`) with the list. Output defaults to
`<input>_<template>.mp4` **next to the input** (`.m4a` for an audio-only destination such as
`podcast`) — the same rule for one template and for a pack. A pack writes each destination as
`<input>_<template>.<ext>` and the table as `<input>_pack.md` in the **directory of** `-o`:
`-o packs/talk.mp4` writes into `packs/`, and `-o packs` into the folder that holds `packs`
(the file name in `-o` is not used).
Alias spellings are accepted everywhere one name is: `youtube-shorts`/`yt-shorts` = `shorts`,
`yt` = `youtube`, `instagram`/`ig` = `reels`, `twitter` = `x`, `fb` = `facebook`
(`check.py --platform`, `export.py --preset`, `caption.py`/`graphics.py`/`overlay.py
--platform`, `look.py --safe`, `render.py --template`).

**Caption size on the template path (1.17.1).** A template's caption `size` and
`margin` come from the delivery table, not from a literal in the JSON, so the
filled project also states `"fit_size": "on"`: a size nobody asked for must not
switch off the size fitter the way a stated `--size` does (before 1.17.1 a long
cue was split across two consecutive cues on every `--template` run). A template
file that states its own `fit_size`, and a `--brand` whose caption block states a
size, both win. A project may state the policy itself — `"captions": {"fit_size":
"auto"|"on"|"off", "min_size": N, "fit_size_scope": "file"|"cue"}` — and
`"fit_size": "off"` renders the captions 1.17.0 rendered, byte for byte. The
render result carries the caption stage's own block as `caption`.

Under `--dry-run` a pack prints every child's planned commands and its table reads `planned`
with no size or duration: nothing was encoded, so nothing is reported as verified. `--chapters`
reaches a pack's audio destination like it does the single-template form. `--stop-after`,
`--cache`, `--from`, `--work`, `--keep` and `--export-timeline` apply to one render and are
refused with a pack; `--audit-log` is handed to every destination.

Each template's frame, duration limit, loudness target and safe zones come from the one delivery
table (`scripts/_platforms.py`). Safe zones are the fraction of the frame the app's own UI covers;
the template places captions, graphics **and the `--logo` overlay** clear of them, and
`caption.py --platform`, `graphics.py --platform` and `overlay.py --platform` apply them to a
hand-built step:

| template | frame | max duration | loudness | safe top | safe bottom | safe left | safe right |
|---|---|---|---|---|---|---|---|
| `tiktok` | 1080x1920 (9:16) | 600 s | -14 LUFS / -1 dBTP | 0.10 | 0.22 | 0.05 | 0.14 |
| `reels` | 1080x1920 (9:16) | 90 s | -14 LUFS / -1 dBTP | 0.08 | 0.20 | 0.05 | 0.12 |
| `shorts` | 1080x1920 (9:16) | 180 s | -14 LUFS / -1 dBTP | 0.06 | 0.18 | 0.05 | 0.12 |
| `youtube-shorts` | 1080x1920 (9:16) | 180 s | -14 LUFS / -1 dBTP | 0.06 | 0.18 | 0.05 | 0.12 |
| `youtube` | 1920x1080 (16:9) | 43200 s | -14 LUFS / -1 dBTP | 0.05 | 0.05 | 0.05 | 0.05 |
| `x` | 1280x720 (16:9) | 140 s | -14 LUFS / -1 dBTP | 0.05 | 0.05 | 0.05 | 0.05 |
| `linkedin` | 1080x1080 (1:1) | 600 s | -14 LUFS / -1 dBTP | 0.05 | 0.05 | 0.05 | 0.05 |
| `facebook` | 1920x1080 (16:9) | 14400 s | -14 LUFS / -1 dBTP | 0.05 | 0.05 | 0.05 | 0.05 |
| `podcast` | audio only | — | -16 LUFS / -1 dBTP | 0.00 | 0.00 | 0.00 | 0.00 |
| `audiogram` | 1920x1080 (16:9), or `--platform` / `--image` | 43200 s | -14 LUFS / -1 dBTP | 0.05 | 0.05 | 0.05 | 0.05 |

`podcast` is audio: silence trim, −16 LUFS / −1 dBTP, chapter markers when `--chapters` is given,
and `check.py --platform podcast`. `--template all` renders `tiktok, reels, shorts, youtube, x,
linkedin, facebook` (not the audio template, not the `youtube-shorts` alias) into
`<stem>_<platform>.mp4`, runs each platform's check and writes `<stem>_pack.md` with one row per
destination; `report.py --pack <stem>_pack.md` renders that table (and refuses a file whose first
table has other columns) as a single HTML page. A pack
whose destinations did not all pass exits non-zero with the per-destination rows in `pack`.

`audiogram` (1.16) is the one-call form of the podcast-to-video job: an `audiogram` stage runs
**first** (it makes the picture the rest of the chain works on, through `waveform.py --image`),
then captions, a `--title` lower third (graphics, as the youtube template draws it), loudness,
export and check, with `--brand` reaching the audiogram, caption and graphics stages. It needs `--image` (a local file) or a `background`
colour in the project — this skill fetches nothing and invents no cover art; `--template
audiogram` without `--image` is refused before anything runs, and a project with an `audiogram`
and more than one clip is refused (it is drawn from one audio source) — and it is
deliberately **not** part of `--template all`, whose destinations all assume a source that
already has a picture.
