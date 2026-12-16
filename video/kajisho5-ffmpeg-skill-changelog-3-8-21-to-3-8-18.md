# ffmpeg-skill changelog archive — 3.8.21 to 3.8.18

Verbatim release entries from the 3.15.1–3.8.0 archive (`kajisho5-ffmpeg-skill-changelog-3-15-to-3-8.md` is the index), newest first. Open this file only for a question about these versions; current behaviour is in `kajisho5__ffmpeg-skill/SKILL.md` and its `CHANGELOG.md`.

## 3.8.21
_Automated release: version and notes generated from pull requests merged since 3.8.20._

### Fixed

- **The decided items of #510.**
  - A real `render.py` run is refused before its first stage when its `--dry-run` finds that a
    stage needs a filter or an encoder this ffmpeg build lacks, with the document the dry run gives
    (kind, message, `reason: filter_missing` or `encoder_missing`, `details`, hint, `stage`). It cut and fit the
    footage first and failed at the stage that needed the filter (`--template reels --title T` on a
    build without drawtext ran `fit.py` before `graphics.py` was refused). A real run now runs its
    own dry run first, about a second for a template render. `waveform.py` with `--title`,
    `--srt` or `--text` does the same: it encoded the visualisation before its title stage was
    refused.
  - `cut.py --dry-run` says that a planned stream copy may still be re-encoded: the new
    `possible_reencode_reason` lists the `reencode_reason` values a real run may add to a plan of
    `mode: copy` (`tolerance` where the copy is judged by its written length, since the dry run
    does not know where a single copy lands; `copy_failed`, `stream_lost`, and `concat_fallback`
    for a `--segments` copy join) or `smart` (`smart_fallback`), and a `notes` line says the same.
    It is `[]` in a real run. The dry run still reads no packets for a single segment.
    `batch.py --dry-run`'s summary line says its stream copies are planned, not that they stayed
    lossless.
  - `look.py` on an HDR source in a build without zscale stays a refusal (`filter_missing`, dry and
    real); a test now pins it.
- **The four #429 items of #510, as decided.**
  - `batch.py`: a step that names no `{out}` (and no `-o` of its own) but writes its default output
    is refused (`kind: input`, `reason: step_writes_without_out`, naming the file) and the batch
    stops at that item; the later rows are `skipped: "recipe_refused"`. `metadata.py {in}` as a first
    step wrote `<stem>_meta.mp4` beside the source, the next step read the untagged source, the run
    completed verified, and the next run took the new file for an item. A dry run says so with
    nothing written; a real run has written that one file and says where. A step that only reads
    (its `output` is null: `check.py`, `probe.py`) is unchanged.
  - `render.py` delivers the SRT its captions stage generates from a `captions.text` cue file as
    `<output>.srt` (`caption_srt`), guarded with the output before the first stage; it was removed
    with the work directory. It is not delivered, with a `caption_srt_not_delivered` skip, when the
    stage came from `--cache` or the export trimmed the delivery (its cue times would be wrong).
    `batch.py` names a side file a step before the last wrote beside its intermediate (a
    `batch_side_file_not_delivered` skip) instead of losing it without a word.
  - `batch.py`'s cache keys a side input a step builds from the first step's `{in}`
    (`--image {in}.png`) by its content, per item: an edited file was served its old output. One
    built from a later step's `{in}` (an intermediate) cannot be keyed, so that item always runs
    (`cache_miss.reason: side_input_unresolved`). `render.py --cache` also keys the logo and font file
    a stage's `--brand` file names: a font replaced under the same name was served from the cache.
  - An interrupted render says what it kept: Ctrl-C during the export's `--normalize` loudness pass
    reported "nothing was written" with the export's file at the output path; the file is now named
    as kept, unverified (`output`), while a file that was there before and that the stage did not
    change is not claimed. The work directory's files are no longer listed as "still on disk" when
    the directory is removed at exit. A `batch.py` row stopped in its last step names such a file
    as `kept`.
  - A second signal during the stop (Ctrl-C reaches the whole process group, and the parent then
    sends SIGTERM) is ignored instead of raising from inside the cleanup the first one started; it
    left the output lock and its `.takeover` file beside the output.
  - From the review of #537: the up-front check of a render (and `waveform.py`) ran when the input
    came after `--` (its `--dry-run --json` were appended after it and refused, and the check was
    skipped); `batch.py` steps, an executed plan and the MCP server's raw `argv` put the flags they
    add before a `--` too, where a batch step with `--` was refused. `--srt FILE:LANG` in a batch step
    is keyed by FILE (the whole token was hashed as a path that does not exist). A batch cache entry
    stored before the `{out}` check, for a recipe with a step that names no `{out}`, is not served
    once (`cache_miss.reason: entry_predates_output_check`), so such a recipe meets the refusal. A
    stopped `project` recipe item names a delivery its render kept (`kept`). A second signal to
    `batch.py` keeps the first one's exit code and report. A render whose `--work` holds the output
    watches the export too. `cut.py --dry-run` names `tolerance` for an audio-only copy as well.
  - From the second review of #537: a batch step's `--brand` file (literal or built from `{in}`) is
    keyed with the logo and font file it names, as a render stage's and a project recipe's are. An
    item whose source or a side input changed while it ran is not cached
    (`batch_cache_inputs_changed`): it was stored under the key made before, and restoring the old
    file served an output made from the changed one. A stop after a render delivered its SRT reports
    the video as `output` (the SRT is still named as kept). `batch.py --dry-run` rows carry
    `cut_possible_reencode_reason`, which the summary line points at.
- fix: the decided items of #510 (render's up-front filter check, cut --dry-run's copy note, batch and render leftovers of #429) (#537)

## 3.8.20
_Automated release: version and notes generated from pull requests merged since 3.8.19._

### Fixed

- **`waveform.py --brand` reads a brand colour that starts with a digit, `examples/brand.json`'s
  included (#535).** It copied the brand's colours into `--color` and `--background` as
  written, and the colour check took bare hex only when it started with a letter, so the example
  brand's background `0B1D2A` and the default `101418` were refused (`kind: input`), and
  `render.py`'s audiogram stage with a brand failed with it. waveform.py now reads a brand colour as `caption.py` and
  `graphics.py` do (six hex digits, with or without `#` or `0x`); a brand colour that is a name
  or eight digits is refused there, as those tools refuse it.
- **A colour flag takes six or eight bare hex digits whatever the first one is (#535).** The
  flags `validate_color()` checks (`--pad-color`, `--background`, `--font-color`, ...) refused
  `0B1D2A`, `0B1D2AFF` or `0B1D2A@0.5` although FFmpeg reads them; `FF6A00` passed. Seven digits
  after `0x` or `#` passed the check and failed inside ffmpeg after a dry run that completed;
  they are now refused, `kind: input`, like any other value that is not a plain colour.
- fix: a brand colour that starts with a digit is read by waveform.py and by the colour check (#536)

## 3.8.19
_Automated release: version and notes generated from pull requests merged since 3.8.18._

### Fixed

- **An output named like a file the run reads but does not hand to ffmpeg as `-i` is refused
  (#522).** `sync.py REF SECOND --trim-second --overwrite` replaced REF when REF was named
  `SECOND_synced.mp4` (the default output name) or given as `-o`: the command reads SECOND alone,
  so the output-is-input guard never saw REF. The same held for `cut.py --snap-source`,
  `metadata.py --chapters`, `graphics.py` and `overlay.py --brand`/`--font-file`, `silence.py
  --words`/`--filler-words` and `join.py --list`. Each is now refused, `kind: input`,
  `reason: output_is_input`, before anything is written and in a dry run.
- **`verify.py` no longer replaces an existing `<stem>_cues.txt` in `--out` without
  `--overwrite` (#522).** The caption step fails on it (`reason: output_exists`) and the file is
  left as it was; a link or a folder at that name is never written through. A `--report` that
  names a file the steps write is refused before any step runs (`reason: output_path_taken`); it
  replaced that file with the Markdown.
- **A blurred pad on a small frame no longer fails inside ffmpeg (#527).** `fit.py --fit blur`,
  `--pad-fill blur` and `waveform.py --image-fit blur` gave the chroma planes the luma's blur
  radius, which a 4:2:0 frame's half-size planes cannot hold (a 160x120 source to 9:16: "radius 20
  ... must be <= 17"). `redact.py`'s blur assumed 4:2:0 and failed on a 4:1:1 or 4:1:0 source.
  The chroma radius is now measured on the planes' own size; on a frame large enough the output
  is unchanged.
- **`fit.py --smooth interpolate --fps N` makes its in-between frames at N (#527).** They were
  made at the source's rate and then repeated to reach N: a 2x slow motion to 60 fps from 30 had
  every other frame a copy. A VFR source whose speed change conforms the picture now says so on
  stderr, as one conformed by the fps filter does.
- **`sequence.py` refuses a frame that does not decode (#529).** Only the first frame was probed;
  a later file named as an image that is not one (a text file called `.png`, a truncated PNG) was
  left out while the frame before it was shown in its place, and the run reported success. Every
  frame is decoded once before the encode (ffprobe, so a dry run checks too) and the run is
  refused, `kind: input`, `reason: still_unreadable`, naming the frames. When ffprobe cannot read
  the frame list back, a note says the frames were not checked and the encode runs.
- **A side file named like a brand file's font or logo is refused (review of #534).**
  `graphics.py --write-ass`, `caption.py --write-srt`/`--write-ass` (and its `--plan`), and
  `render.py --template --write-project` with `--overwrite` replaced the brand's `font_file` or
  `logo` with the text they write; only the brand file itself was guarded.
- fix: sync --trim-second and other side inputs as outputs, the blurred pad on a small frame and sequence's bad frames (#534)

## 3.8.18
_Automated release: version and notes generated from pull requests merged since 3.8.17._

### Fixed

- **What was left of the old grouped issues #402, #403, #404 and #429 (#510).**
  - `broll.py --insert` with a still picture and a `--from` past 0 shows it for the whole
    cutaway; A showed instead, since the still is one frame at 0 and the trim kept nothing (with
    `--from 0` it was one frame through 3.8.11; 3.8.12 holds B's last frame), however short the
    window, and a still that image2 gives a one-frame duration (a TGA) is not refused as too
    short. `grid.py` with a
    still as one cell fills that cell for the grid's length; the still was counted as 0 s, so the
    grid was 0 s long and
    the run ended in a traceback; with a still as the first cell and no `-o`, the grid is named
    `.mp4`. A grid of stills only is refused, naming `insert.py`.
    `overlay.py STILL --image LOGO` (a still as the main picture) writes one picture; it ran until
    its timeout, since `-shortest` never ended the looped layer over a main without a duration.
  - A font file that is not there or is not a font is refused (`kind: input`) by `overlay.py
    --text` and `graphics.py`, from `--font-file` or a brand file's `font_file`, and by
    `caption.py --mode burn` from a brand file's `font_file` (not by `graphics.py --template
    progress`, which draws no text, nor by `caption.py` with no input video, which writes only the
    SRT). On FFmpeg 6.1.1 the text was drawn in a
    fontconfig default face and the result said `font_used.substituted: false`.
  - A brand file key that no tool reads is refused (`kind: input`, with the nearest known key),
    in every block, as render.py refuses an unknown project key. A misspelt key (`"safe_margn"`,
    `"colours"`) was dropped and the default drawn. `loudness`, which no tool reads and the shipped
    example carried until 3.8.8, is not refused: it gets a note. A brand file that relied on an
    ignored key being accepted now fails until the key is removed.
  - `report.py --pack` takes only the table `render.py --template all` writes (its five columns,
    its delimiter row under them, five cells in every later row, the first table in the file);
    any Markdown with a table was rendered as a
    pack and reported `verified: true`.
  - A test now pins that an output with no integrated loudness gets a `loudness` step that is not
    ok and says `not_measured` (the behaviour since 3.6.7).
- fix: leftovers of the audit, the open items of #510 (#532)
