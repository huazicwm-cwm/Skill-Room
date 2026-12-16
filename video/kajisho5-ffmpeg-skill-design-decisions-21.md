# ffmpeg-skill design decisions 21 of 24

Verbatim sections moved 2026-12-16 from `kajisho5__ffmpeg-skill/docs/design-decisions.md` when that file was curated into a short index; wording, code pointers and test names are unchanged. Sections, in order: After 3.10.1 — an HDR or BT.2020 RGB source is made YUV with the matrix its line tags (#544); After 3.14.1 — `npx ffmpeg-skill setup`, one command for a new machine; After 3.13.2 — file names and unusable inputs (#558); 4.0.0 — a review page for standalone use (#633); After 4.1.0 — one name per meaning, and a guessed name is answered; After 4.1.2 — a number outside what its option takes is refused in one place (#645); After 4.2.1 — one file per `-o` (#562); After 4.2.2 — the answer is a command, and three options by request.

## After 3.10.1 — an HDR or BT.2020 RGB source is made YUV with the matrix its line tags (#544)

- **The class: an RGB source is converted to YUV with FFmpeg's default matrix under a tag that
  names another.** SDR RGB sources are converted to BT.709 explicitly
  (`bt709_matrix_filter()`, after 2.10.1), and measured again here they are right (C03028/30C050/2030C0/808080
  in gbrp FFV1, tagged BT.709 or not, through `fit.py` and `crop.py`: C13028/30C150/1F30C0/808080
  read by the bt709 tag). An RGB source that probes HDR or BT.2020 was left out of that
  ("FFmpeg's own conversion makes its YUV, as before", #496; recorded as seen and not changed in
  "After 3.8.23"), and the 10-bit line that keeps such a source's colour tagged
  `v.color_space or "bt2020nc"`. Two things followed, both measured on FFmpeg 6.1.1 with a
  160x120-per-patch gbrp10le FFV1 source of those four colours, BT.2020 primaries, PQ transfer:
  - matrix tag `gbr` (what FFmpeg 6.1.1 writes into the FFV1 `.mkv` of an RGB filter graph
    without being asked, and what PNG-in-MOV, qtrle, utvideo and libx264rgb copies of that file
    probe as: the usual case; the untagged one needs `-colorspace unknown` to make): the line passed
    `-colorspace gbr`, which no encoder option parses, and every re-encode failed inside ffmpeg
    (`kind: ffmpeg`, "Nothing was written"): 21 rows of `tests/sweep.py` against a YUV PQ
    baseline (`caption`, `crop`, `cut`, `cut --accurate`, `deinterlace`, `denoise`, `fit`,
    `freeze`, `graphics`, `loop`, `overlay`, `pad`, `proxy`, `redact`, `reverse`, `silence`,
    `speedramp`, `sphere`, `stabilize`, `straighten`, and `verify` through them), plus
    `export.py --preset youtube-hdr`, `join.py`, `multicam.py`, `broll.py` and
    `overlay.py --video` by hand;
  - no matrix tag: the same tools completed and wrote BT.601 YUV tagged bt2020nc. Read by the
    tag the patches were C53525/2BB14D/1F3BC8/808080 (up to 15 of 255 off; read as BT.601 they
    were the source's), in every one of those tools: the sweep printed no differing row for
    any of them (its rows are what a tool said), so each output was decoded and compared with the same tool's output from a YUV PQ
    copy of the picture.
  An RGB file tagged `bt2020nc` (a mislabelled one, made with `-colorspace bt2020nc`) was
  right before: FFmpeg 6.1's scaler converts by the frame's own tag.
- **Decided: the line names the matrix it tags.** `color.hdr_line_matrix()` is the matrix tag
  of the 10-bit line: a YUV source's own, or bt2020nc without one, exactly as before; for an RGB
  source, its tag when that names a matrix swscale can make (bt2020nc, bt709, the BT.601 names,
  fcc, smpte240m: the frames FFmpeg 6.1 already converted by that tag), else bt2020nc.
  `color.hdr_rgb_matrix_filter()` is the conversion
  (`scale=out_color_matrix=bt2020:out_range=tv,format=yuv444p10le`: the matrix only, limited
  range, 4:4:4 at the line's 10 bits, as `rgb_to_bt709_filter()` is 4:4:4 at 8), and it rides on
  the encoder line the way the BT.709 one does: `video_args()` ends with it, `run()` folds it
  in front of the tool's own graph (`fold_bt709_matrix()` recognises it), `matrix_chain()`
  gives it to each RGB clip of a join, a multicam, a cutaway or a PiP on an HDR line (the
  matrix is the line's, so an RGB clip beside a YUV bt2020nc one gets that), `export.py` adds
  it to its `youtube-hdr` and `youtube-av1` lines, and `stabilize.py` and `fit.py`'s picture
  measurement take it from `decision.line_matrix_filter()` instead of each asking
  `bt709_matrix_filter()`. `--codec prores` on such a source gets it too: that line writes the
  same three tags. Primaries and transfer are not touched. `bt709_matrix_filter()` still
  returned nothing for an HDR or BT.2020 source (its test pinned that), so no BT.709-tagged line
  changed (that sentence no longer holds: #559, "After 4.6.1" below).
- **Measured after, FFmpeg 6.1.1.** Both variants, read by the output's bt2020nc tag:
  C03028/30C050/2030C0/808080 from `crop`, `fit --fps 30`, `denoise`, `stabilize`,
  `export --preset youtube-hdr`, `join` (two RGB clips; an RGB and a YUV one, with and without a
  fade), `multicam`, `broll` (RGB over RGB, RGB over YUV), `overlay --video` (RGB layer, RGB
  main), `crop --codec hevc|av1|prores` and `export --preset youtube-av1` (its blue 2130C1). Every picture-writing row of
  the sweep table against the YUV PQ copy: at most 3 of 255 apart (`sphere` 3, `stabilize` and
  `proxy` 2, the rest 0 or 1), except `caption` (9, on the edge of the drawn text, where a
  4:4:4 picture under libass differs from a 4:2:0 one; the patches are equal) and `export`
  (below). HLG and BT.2020 SDR (`bt2020-10`) sources the same through `crop`. The bt2020nc-tagged
  RGB file: the same four colours before and after. `tests/sweep.py` of either variant against
  the YUV PQ copy now prints three rows, the stream copies below. FFmpeg 7, 8 and 9 were not run locally:
  from 7.1 swscale and libavfilter negotiate the matrix from the frames' tags, which this
  conversion sets where 6.1 only writes the pixels, and the SDR counterpart of the same shape
  (`scale=out_color_matrix=bt709`) is what CI already runs there; that this one behaves the same
  is reasoned, not measured.
- **Seen and not changed** (each is its own decision, none is the 10-bit line):
  - an 8-bit BT.709 line given an HDR or BT.2020 RGB source: `export.py`'s fixed presets (which
    warn `colour_not_converted` and convert nothing, by decision) and `grid.py` (an SDR line
    whatever its cells are). The RGB is made YUV by FFmpeg's default there, BT.601 under the
    bt709 tag: `export --preset youtube` reads CC3D25/26AC4D/1C37C6/808080 where the same
    preset on the YUV PQ copy reads C63828 for the red (BT.2020 samples under the bt709 tag,
    the decided part). Converting it is `bt709_matrix_filter()` returning a filter for an HDR
    RGB source, which
    `test_an_rgb_source_or_a_still_is_converted_to_the_bt709_it_is_tagged_with` pinned as None;
    proposed here, done in #559, "After 4.6.1" below.
  - an SDR RGB clip on an HDR line (`join.py HDR.mkv SDR_RGB.mkv`): still FFmpeg's conversion
    (C53525 by the bt2020nc tag). Its primaries and transfer are not the line's either; a matrix
    alone would not make it right.
  - (done in #559, "After 4.6.1" below) an alpha line (`--keep-alpha`, `--transparent`) and `export.py --preset prores` of such a
    source write no matrix tag at all (and here no primaries or transfer either: ProRes 4444 of
    the PQ fixture probes unknown/unknown/unknown, its YUV BT.601). Nothing disagrees with a tag
    there, so it is not this class; that the HDR tags are lost is. #496's sentence for the alpha
    line ("an HDR or BT.2020 one is not converted to BT.709: FFmpeg's own conversion makes its
    YUV") still describes it.
  - an RGB layer (a logo, an emoji, a box) on an HDR line: "Not converted ... an HDR line"
    ("After 3.6.0"), unchanged.
  - `audio.py`, `loudness.py` and `metadata.py` to `.mp4` stream-copy FFV1, which MP4 cannot
    hold (`kind: ffmpeg`): the stream-copy class recorded in "After 3.8.23".
  - `color.py --to-sdr` reads RGB and YUV PQ alike (D90000/00E300/0000FA/9A9A9A from both).
- Code: `_common/color.py` (`hdr_line_matrix`, `hdr_rgb_matrix_filter`, `hdr_rgb_matrix_args`,
  `_MATRIX_FILTER_RE`), `_common/decision.py` (`video_args`, `matrix_chain`,
  `line_matrix_filter`, the three places the tag was built), `export.py`, `stabilize.py`,
  `fit.py`. Tests: `test_an_hdr_or_bt2020_rgb_source_keeps_its_colours_on_the_hdr_line`
  (tests/test_picture.py: five variants of the fixture, each asserted before the tool; the
  colours of four patches read by the output's tag, tolerance 7 of 255 on the largest
  error over the four patches, where the wrong matrix puts the green patch 15 and the blue 11 off and
  the lossy 10-bit round trip is at most 2 on FFmpeg 6.1.1 and at most 5 on 7.1 (CI: every patch a
  little dark there, the grey 128 read 126, a level and not a matrix; not run down, since 7.1 cannot
  be run locally); run against 3.10.0's scripts it
  fails 13 of its 15 rows, the two bt2020nc-tagged ones passing as they should),
  `test_an_hdr_line_names_the_matrix_it_tags_for_an_rgb_source` (tests/test_contract.py: the
  helpers, every `--codec` line, the fold).

## After 3.14.1 — `npx ffmpeg-skill setup`, one command for a new machine

- **`setup` installs FFmpeg only through brew, winget or apt-get, and only when `ffmpeg` does not
  run.** Those are the three commands the README already gave by hand. On any other system (dnf,
  pacman, a machine without Homebrew) it installs the skill, says FFmpeg is still missing and
  exits with doctor's non-zero status: a package name guessed for a manager nobody here has run
  is worse than the manual line. `--no-ffmpeg` never runs a package manager.
- **It does not edit a shell profile.** Homebrew's `ffmpeg-full` is keg-only; `setup` puts its
  `bin` on PATH for its own process (so its doctor run sees the build) and prints the `export`
  line. After winget, the terminal that ran it has the old PATH, so `setup` says to open a new one
  and exits non-zero; that is a correct report of this terminal, not a failed install.
- **It does not register the MCP server**, for the reason under "The plugin does not register the
  MCP server": the agents it installs for have a shell. It installs neither Node nor Python.
- **It takes no target flags.** The targets are the agents whose home directories exist
  (`~/.claude`, `~/.cursor`, `~/.codex` or `~/.agents`), Claude Code when none does; choosing them
  is what the plain installer's flags are for, and `setup --all` is refused before a file is
  copied.
- Code: `bin/install.js` (`detectAgents`, `ffmpegInstallPlan`, `setupFfmpeg`). Test:
  `test_setup_installs_for_the_agents_found_and_only_runs_a_named_package_manager`
  (tests/test_contract.py). The three install commands are tested against a stand-in for the
  package manager; none has been run by this test on a machine without FFmpeg.

## After 3.13.2 — file names and unusable inputs (#558)

Seven items of the basics audit of 3.10.0, each reproduced on FFmpeg 6.1.1 (Linux, Python 3.11)
before it was changed. Nothing here was run on FFmpeg 7.1, 8 or 9, on macOS or on Windows; what
is said about them is reasoned and marked so.

- **A still with a `%` in its name is opened with `-f image2 -pattern_type none`.** The A7 entry
  above put `-pattern_type none` alone in front of every image name with a `%`. FFmpeg chooses
  image2 by itself only for a name it reads as a pattern (`logo%d.png`); `a%20b.png` and `50%.png`
  are opened by `png_pipe` (`jpeg_pipe`, ...), which has no such option, and every tool given one
  failed as `kind: ffmpeg` ("Option pattern_type not found": `overlay --image`, `insert`,
  `broll --insert`, `probe`). Naming the demuxer makes both cases one: measured for `a%20b`,
  `50%`, `p%d` and `q%03d` as `.png` and `.jpg` (the decoded pixel is the file's own, not the
  numbered neighbour's), and the decode of a `%`-named file is byte-identical with and without the
  two options for the 20 of the 21 extensions in `_IMAGE2_EXT` this build writes (`.xpm` it
  cannot write). Forced, image2 takes the codec from the extension, as it already did for a `%d`
  name: a JPEG named `x%20y.png` does not open (it did not before either). That `image2` accepts
  `pattern_type none` on 7.1 to 9 is reasoned from the A7 guard having passed CI there for `%d`
  names, which image2 was already reading. Code: `runner.still_input_args()`. Test:
  `BasicsAudit558Tests.test_a_percent_in_a_still_name_is_that_file_pattern_or_not`; the exact
  argument list `test_a_percent_in_a_still_path_never_opens_another_file` pins moved with it.
- **A relative path with a colon in its first segment is written `./...` inside a filter.**
  `escape_filter_path()` went through `Path()`, which drops a leading `./`, so
  `caption.py --srt ./a:b.srt` reached the subtitles filter as `a\\:b.srt`; the filter opens its
  file through libavformat, which read `a` as a protocol ("Protocol not found"). `d:e/c.srt` failed
  the same way, and so does `metadata=print:file=` given such a name directly. `lut3d`, drawtext's
  `fontfile`/`textfile` and `ssim`'s `stats_file` open with `fopen` and worked before; `./name` is
  the same file to them. An absolute path is unchanged. On Windows the path is judged as a Windows
  path (`PureWindowsPath`): `C:/x`, `C:\x` and the drive-relative `C:x` keep their form, because
  the drive's colon is escaped and is not a scheme; that branch is tested with `_on_windows()`
  patched, not on Windows. The callers are `caption.py` (subtitles, ass, fontsdir), `graphics.py`
  (ass, fontsdir), `color.py` (lut3d), `stabilize.py` (its own temp path), `_common.drawtext`
  (fontfile, textfile), `_contract.py`'s drawtext check, `_common.emoji` and `_common.probe`
  (temp paths). Test:
  `PictureTests.test_a_relative_path_with_a_colon_inside_a_filter_is_opened_as_a_file`.
- **An output extension the build maps to no muxer is refused before ffmpeg**
  (`output_extension_unknown`, `kind: input`, dry runs included). This changes the sentence in
  "the sweep of A159" above, "An unknown extension (`out.xyz`) is still left to the muxer: telling
  which of FFmpeg's 200-odd muxers a build has would cost a process per run": the cost falls only
  on a run whose extension is outside `runner._COMMON_OUTPUT_EXT` (the extensions the skill names
  and a few every build has), and is paid once per process. For any other extension the build is
  asked: the names from `ffmpeg -muxers` and each one's "Common extensions:" line from
  `ffmpeg -h muxer=NAME` (about 190 short processes, 8 at a time: 1.9 s wall on 4 cores here).
  FFmpeg chooses the muxer by the extension alone, without case, so that list decides; `.mka` is
  in the common set because the Matroska audio muxer shares the name `matroska` and `-h muxer=`
  never lists it. When the build cannot be asked, or one muxer cannot be read, nothing is
  refused and the command runs as before; a `-f` after the last input exempts the output, as it
  does for a missing extension. A static table was not used: it would refuse an extension a
  later FFmpeg adds. Measured on 6.1.1: the 26 tools of `tests/sweep.py` that take `-o`, and
  `join`, `multicam`, `broll`, `grid`, `insert`, `background` and `waveform` by hand, failed as
  `kind: ffmpeg` with a completed dry run and refuse now in both (`render.py --template` refuses
  through its export stage; a project with no export stage has its own rule for the extension). That the two
  listings have the same shape on 7.1 to 9 is not verified; if they do not, the answer is "cannot
  be asked" and the old behaviour. Code: `runner._refuse_unknown_extension()`. Test:
  `BasicsAudit558Tests.test_an_output_extension_no_muxer_has_is_refused_before_ffmpeg`.
- **An input that cannot be media says which it is.** `probe()` refuses a directory
  (`input_is_directory`), an empty file (`input_empty`) and a file ffprobe cannot read
  (`input_not_media`) with a hint each, where it used to pass on ffprobe's lines ("moov atom not
  found" behind a `[mov,mp4,... @ 0x...]` prefix whose address differs on every run). The
  not-media message still opens with "ffprobe failed on PATH", which `verify.py`'s report rows and
  two existing tests match, and keeps ffprobe's own words without the prefix. A file cut short
  and a text file named `.mp4` get the same reason: ffprobe says the same of both. An output this
  run wrote is not judged here (`role="output"` is unchanged), and an ffmpeg failure's stderr
  (`kind: ffmpeg`) still carries the prefixes. Code: `probe._refuse_unusable_input()`,
  `probe._refuse_not_media()`. Test: `test_an_input_that_cannot_be_media_says_which_it_is`.
- **A file the user may not reach is "permission denied", not "not found"**
  (`input_permission_denied`). `os.path.exists()` is false for EACCES as for ENOENT.
  `runner.path_denied()` tells them apart (`os.stat` raising `PermissionError`, or a file that is
  there and not readable), for a real run and a dry run: a dry run used to take such an input for
  an earlier stage's output that was not written yet. A path that is not there stays "input not
  found" with no reason, as before. The same word is used where a tool names a missing file
  itself: `join.py`'s, `audio.py`'s and `render.py`'s problem lists (`reason: "permission
  denied"` beside `"missing"`), `verify.py` (which raised a traceback from `Path.is_dir()`), and
  the SRT, ASS, LUT, chapters, brand, `--image` and layer files. Not changed: side files checked
  with `os.path.isfile()` by tools not listed here. On Windows a directory's mode does not stop a
  search, so only the mocked half of the test runs there. Test:
  `test_a_file_the_user_may_not_reach_is_not_reported_as_missing`.
- **`_contract.py` ends quietly when its reader has gone.** `contract --json | head -40`, README's
  quick start, closed the pipe on a document of about 990 KB; `print()` raised `BrokenPipeError`
  (a traceback, exit 1). It exits 0 with nothing on stderr. The tools write their document with
  `sys.stdout.write()`, which on Python 3.11 here returned normally for a 5 MB document into a
  closed pipe, so they are not changed; other Python versions were not measured. How Windows
  reports a closed pipe to the writer is not verified, and the test is skipped there. Test:
  `test_the_contract_into_a_pipe_that_closes_ends_quietly`.
- **An input name starting with a dash is read as a file.** ffprobe takes its input as a bare
  argument, so `-report` and `-dash.mp4` (given after `--`) were read as options: "You have to
  specify one input file", and for `-report` an `ffprobe-*.log` written into the working
  directory. `runner.guard_input_names()` writes such a name `./name` where the command is built:
  each `-i` value of an ffmpeg command, and the last argument of an ffprobe command when a file
  of that name exists (which tells it from an option such as `-version`). `run()`,
  `run_analysis()`, the frame readers of `_common.alpha` and `_common.probe` and the stream
  checks inside `runner` all pass through it; documents and messages keep the name as given.
  Three places passed such a name on by themselves and are changed too: `default_output()`
  (`./-dash.mp4` gave the default output `-dash_fit.mp4`, which the output guard then refused),
  `verify.py` (its `Path` dropped the `./` before the name reached a step's parser) and
  `report.py` (`--after=-x.mp4`). An explicit output starting with a dash is still refused with
  the `./NAME` hint (`output_looks_like_option`), as decided. Not changed: `verify.py` also drops
  the `./` of a name with a colon (`./co:lon.mp4` is then refused as a URL with the hint to write
  `./`), and a `--font-file` starting with a dash is drawn but its family is not read by
  `fc-scan`. `./name` with a forward slash is a file to ffmpeg on Windows as well (reasoned, not
  run). Test: `test_an_input_name_starting_with_a_dash_is_read_as_a_file`.

## 4.0.0 — a review page for standalone use (#633)

- **It is not one of the tools.** `scripts/_review.py` and `npx ffmpeg-skill review` are the only
  ways in; `contract --json` does not list it and the MCP server does not expose it. A caller that
  owns the review (Velisa) reaches the skill through the contract or the MCP server, so it never
  sees the page and needs no switch to turn it off. Nothing on the machine is searched for
  Velisa: a check for another product's files would break when that product moves them.
- **The page runs nothing.** Re-editing means editing the render project: the page saves the
  edited JSON and shows the `render.py` command and a sentence to give the agent. A page that ran
  ffmpeg would need a local server, and the run would bypass the agent that reports the result.
- **It is one screen built from one document.** `_review.py` measures (ffprobe per source, three
  stills per clip, six stills and a waveform of the output, the dry run's stages) and embeds one
  JSON document with the project, the run's result as given, and each tool's flags from
  `_contract.py --json --static`; `scripts/_review.html` holds the markup, styles and script and
  derives everything it shows from that document. The page measures nothing and recomputes
  nothing: a row is green only where the run's own `ok` is true or `check.py` said PASS.
- **An instruction, not an edit.** Only a clip's in, out and speed change the saved project. A
  tool flag, a caption's text, a marker or a range becomes a line of the instruction with the
  element's number: the agent that runs the tools is the one that knows how a flag maps onto the
  project, and it reports the result.
- **The caption shown after a caption setting is changed is labelled a likeness** and is drawn
  under the picture, not over it: the picture already carries the burned captions of the last run.
- **A file the browser cannot play falls back to the six stills**, and the page says so. No proxy
  is encoded: that would be a second render nobody asked for.
- **A still that ffmpeg could not write says "no still"**, and a measurement the run did not make
  says "not measured": the page shows what was measured, never a placeholder that looks like data.
- **The plan's dry run passes `--overwrite`**: it writes nothing, and without the flag an output
  left by the run being reviewed refused it, so the page said the plan had no stages.
- Code: `scripts/_review.py`, `scripts/_review.html`, `bin/install.js` (`review`). Test:
  `test_the_review_page_shows_the_plan_and_the_result_and_saves_an_edited_project`
  (tests/test_orchestration.py) checks the embedded document and every write guard. The page's own
  script (selection, the instruction, clip edits, playback, the four languages) was checked in
  Chromium at 1440x900 and 1920x1080 with `.claude/skills/review-page-ui/SKILL.md`; CI has no
  browser, so a change to `_review.html` is checked that way before it is pushed.

## After 4.1.0 — one name per meaning, and a guessed name is answered

Decided on 2026-11-20 after an agent building the showcase got about a dozen calls wrong on the
first try. A survey of the 372 tool-specific options showed why: the same thing has several names
(an angle is `--angle`, `--rotate` and `--degrees`), and one name means several things (`--scale`
is pixels on `overlay.py` and a factor on `proxy.py`).

- **The decided names.** An angle is `--angle`. A strength is `--strength`. A text size is
  `--font-size`. A language is `--lang`. A length of time is `--duration`. The shortest pause is
  `--min-silence`. A colour is `--color`, or `--WHAT-color` when a tool has several (`--pad-color`
  for what fills a frame). A size in pixels is `--width`/`--height`; `--scale` is a factor. The
  stream of one input is `--audio-stream`; which input's sound is `--audio`. `--position` takes the
  nine names of `overlay.py` or `X,Y` on every tool.
- **A name two tools share has one type and one list of choices.** A shorter list on one tool is a
  defect to remove, not a variant.
- **Nothing is renamed; the decided name is added.** The tools that hold an older name keep it
  (`OLDER_NAMES`), and the names that already mean two things are listed (`SAME_NAME_TWO_MEANINGS`).
  Both lists may only shrink: a new option that takes an older name, or a shared name that splits,
  fails `test_option_names_do_not_grow_apart`. A tool takes the decided name as a second spelling
  of the option it has and keeps the older one; a stable tool never loses a name. The owner
  allowed this during the freeze on 2026-11-20 (`feature_freeze_spellings` in
  `.github/code-budget.json`): a spelling adds no code and no behaviour, and a guess that runs
  beats a guess that is corrected. The first ten: `straighten --angle` and `--pad-color`,
  `freeze --duration`, `cropdetect --duration`, `verify --duration`, `caption --font-size`,
  `metadata --min-silence`, `stabilize --strength`, `grid --audio` and `--pad-color`. The MCP
  argument names do not change (a caller there reads the schema and does not guess). A stumble
  whose guess became a spelling is marked `named` in `docs/stumbles.jsonl` and replayed: the
  tool must not call it unknown again.
- **A word most models reach for is a spelling too.** The same 126 blind tasks were given to nine
  models, from an 8B open model to the strongest; their calls used 300 distinct option names the
  tools do not have. Where most of them used the same word for an option that exists and means
  exactly that, the word is a second spelling: `silence --padding` (`--margin`) and
  `--min-duration` (`--min-silence`), `loudness --target` (`--lufs`) and `--true-peak` (`--tp`),
  `loop --count` (`--times`), `sphere --fov` (`--h-fov`), `broll --broll` (`--insert`) and
  `--start` (`--at`). Here the tool's own name stays first. A word that would need a new value
  shape (`redact --rect x:y:w:h`), a new behaviour (`proxy --height`, `reverse --start`) or that
  means something else on the tool (`cropdetect --threshold`) is not added: that is a feature, and
  the freeze holds for it. Calls that ran on the first try, before and after the eighteen
  spellings: 33 to 39 of 126 for the strongest model, 22 to 29 for a 26B model, 2 to 6 for an 8B.
- **Until then the answer teaches.** A usage error names, for each `--flag` the tool lacks, the
  options that share a word with it or are a near spelling, the options whose help uses the word,
  and the tools that take a flag of that name (`runner._teach`). A help-text match is reported as
  "mentions", never as "did you mean": a loose match that suggested `--duration` for `--ratio` was
  removed for that reason. Where the meant option's help did not use the other tools' word, the help
  now does (`fit.py --rotate`, `cropdetect.py --seconds`, `grid.py --background`,
  `stabilize.py --shakiness`).
- **A stumble is one line.** `docs/stumbles.jsonl` holds each first-try mistake. A `taught` line is
  replayed by `StumbleLedgerTests`, which reads only what follows `error:` (the usage block lists
  every option, so a name found there teaches nothing). An `open` line is a result that is wrong and
  says nothing; answering it adds a warning to the result, which waits for the freeze.
- **A shortened name of a shared option is refused; a tool's own is kept.** argparse takes any
  unambiguous start of an option name. `freeze.py --time 3` ran as `--timeout 3`. The options every
  tool shares (`runner.SHARED`) are spelled in full, because a guess that lands on one of them
  changes how the run behaves and not what it makes. A tool's own options keep the shortening:
  callers use it (`caption.py --lang`), and removing it everywhere is a break for a major.
- **The ledger is fed by blind guesses.** An agent shown only each tool's name and one line about
  it writes the calls it would try; they are run, and the ones answered with the right option
  become taught lines. The first round was 126 calls: 27 ran.
- Code: `scripts/_common/runner.py` (`_teach`, `add_common`, `apply_common`). Tests: `StumbleLedgerTests`
  (tests/test_contract.py).

## After 4.1.2 — a number outside what its option takes is refused in one place (#645)

- **The help is the range.** A numeric option whose help states `a..b` takes that range and nothing
  else; `apply_common` reads it from the help, so the text an agent reads and the check cannot
  disagree. A help that mentions two numbers some other way writes them as "-40 to -45".
- **A negative needs a help that names one.** `-N`, dB, degrees or stops in the help means a
  negative is a real setting (`audio --gain -3`, `cut --tolerance -1`, `straighten --degrees -2`).
  Elsewhere a negative length, size or count is refused. This looks strict for an option nobody
  thought about; that is the point: say what the negative means in the help and it is taken.
- **Nothing is past a million**, except `audio --length-samples` (an hour at 48 kHz is 172,800,000).
  A million seconds is eleven days and no frame is a million pixels wide. An option that needs a
  tighter ceiling states its range.
- **A value equal to the default is not checked**, so a default outside its own stated range would
  hide; the test reads every stated range against its default instead.
- **Zero is decided by the help too (#749).** On most options 0 is a real setting and is taken. An
  option where it is not states `> 0` (`export --duration`, `--pad-blur`, `--emoji-scale`), read as
  above 0 and at most a million, or a range from 1 (`caption --font-size 1..2000`). fit.py's own
  `--pad-blur` check went with it, so one option is not refused in one tool and read as another
  value in the next.
- Code: `scripts/_common/runner.py` (`apply_common`). Tests:
  `test_a_number_outside_what_its_option_takes_is_refused_on_every_tool` and
  `test_a_zero_an_option_cannot_take_is_refused_before_a_dry_run_749` (tests/test_contract.py);
  the class guard `NumericGuard` (tests/test_guards.py) gives every stated range's edges to every tool.

## After 4.2.1 — one file per `-o` (#562)

- **A name ffmpeg would expand is refused, not guarded.** `.m3u8`, `.m3u` and `.mpd` make the HLS
  and DASH muxers write segments beside the playlist, and a `%03d` in an image name makes image2
  write one file per frame. The output guards see the one path the caller named, so the derived
  files were never checked and `-y` replaced the ones that existed. Enumerating and guarding every
  derived file (the approach of #568) is correct and costs about 120 lines in the runner; no tool
  here is meant to write a playlist or a frame sequence, so the name is refused in
  `_check_output_path` in four. `sequence.py` reads a pattern; nothing writes one.
- **The existing reason is used.** `output_extension_unsupported` already means "this skill writes
  no such file". A reason of its own would be a contract addition, and the freeze holds.
- **What is not refused.** `-update` in the command (`look.py`, `scenes.py`: one image, written as
  named, pattern or not), and a percent in a name whose extension is not an image (`100%.mp4`):
  only image2 expands a pattern.
- **Not covered:** `-f segment`, `-f tee` and `-strftime`. No tool passes them, and a caller cannot
  add raw ffmpeg options.
- Code: `scripts/_common/runner.py` (`_check_output_path`). Test:
  `test_an_output_ffmpeg_would_split_into_files_it_names_is_refused` (tests/test_contract.py).

## After 4.2.2 — the answer is a command, and three options by request

- **`try:` is printed only when it is known.** A usage error ends with the corrected command when
  every mistake on the line has exactly one answer: one option spelt like the flag, one choice near
  the word given (or a common other word for it when that word is a choice: strong is high, light is
  low), a number written with its unit (`-30dB`, `0.8s`, `1080px`). If any mistake has two
  candidates or none, no command is printed: a caller that copies would run a guess as if it were
  the answer. A flag another tool takes, and an option that only shares a word with the flag or
  whose help mentions it, are named in the hint and are not an answer: they mean something else
  and take another value (`speedramp.py --ramp 3:6:0.5` is not `--segment 3:6:0.5`, which
  speedramp refuses). The command corrects the mistakes it names and nothing else, so a value the
  right option refuses is refused under its right name too; the test runs every rule on every tool
  of `tests/sweep.py`'s table with a value the option takes, and each command it prints.
- **A number after an option is joined with `=`.** argparse reads `--threshold -30dB` as two
  options. The corrected form is `--threshold=-30`.
- **Three options were added during the freeze, by name.** `proxy --height`, `redact --rect` and
  `metadata --chapter` are listed in `.github/code-budget.json` (`feature_freeze_named`), and the
  freeze guard lets exactly those through. They are the shapes most of nine models wrote for a
  task the tool already did another way. `redact --x --y --width --height` are no longer required
  one by one, since `--rect` gives all four.
- **Not added:** a range on `reverse.py`. Reversing holds picture and sound to one end; a range
  would be a second code path through that. `cut.py` then `reverse.py` does it, and the usage
  error names `cut.py`.
- Code: `scripts/_common/runner.py` (`_teach`), `scripts/proxy.py`, `scripts/redact.py`,
  `scripts/metadata.py`. Tests: `StumbleLedgerTests` (tests/test_contract.py),
  `test_a_try_line_is_a_command_the_tool_accepts` among them.

