# ffmpeg-skill changelog archive — 3.6.1 to 3.4.0

Verbatim release entries moved out of `kajisho5__ffmpeg-skill/CHANGELOG.md`. Newest first. Index: `kajisho5-ffmpeg-skill-changelog-3-7-to-3-0.md`.

## 3.6.1

_Automated release: version and notes generated from pull requests merged since 3.6.0._

### Security

- **A DASH manifest or an IMF composition playlist given as media is refused, whatever it is
  called.** The playlist guard knew HLS and ffconcat by name and first bytes only, so a DASH
  manifest saved as `clip.mp4` (with a `dash:profile` or the 3GPP `PSS:profile:DASH1`) made every
  tool follow its `BaseURL`: to another local file, which
  the output then contained (reported completed and verified), or over HTTP, which FFmpeg 6.1's
  `-protocol_whitelist file` did not stop. Both are now told the way ffmpeg's own probes tell
  them, by content, and refused as `media_path_is_playlist`.
- **`subfile,<options>:<url>` is refused as a URL.** ffmpeg opens it through the subfile protocol;
  the URL guard stopped reading the scheme at the comma and let it through, so the guards
  described the named file while ffmpeg read another.
- **A path with a line break is refused where it would go into a concat list** (`loop.py`,
  `join.py --copy`, `sequence.py`, multi-part cuts): `media_path_has_line_break`. Each line of a
  concat list is a directive, so such a name added entries and pulled a file named nowhere on the
  command line into the output.
- **The hidden temp files in the output directory are created exclusively.** The staging temp of
  an `--overwrite` run, `place_output()`'s temp, `export.py`'s key/fill temp and `batch.py`'s
  cross-filesystem delivery temp had fixed names and were opened through
  whatever was already there, a planted symlink included: the encode was written into the link's
  target and the output left as a symlink to it. A copy the tool makes itself is written
  through the descriptor that created the temp, never by reopening its name, and a directory that
  refuses the exclusive create fails the run (`output_dir_not_writable`) instead of handing ffmpeg
  a name nobody reserved. A lock's default audit log is opened without following a symlink.
- **`render.py` refuses an output that is any file the project names.** The guard compared the
  output with the clips and overlay videos only, so with `--overwrite` a project whose output was
  its own music bed, brand file (or the brand's logo or font), overlay image or font, caption
  file, beat source, or the project file itself replaced it. A `--stop-after` preview, which
  never writes the output, is not refused. `audiogram.image` and an overlay's `font_file` are now passed
  to their stages resolved against the project file, as every other project path is, instead of
  against the caller's working directory.

### Fixed

- **A colour given to `caption.py`, `graphics.py` or a brand must be six hex digits.** The check
  was on the length only: a six-letter name such as `yellow` or `orange` drew black text and was
  reported verified, and a quote or comma reached the filter graph and failed as `kind: ffmpeg`.
  It is now a `kind: input` refusal.
- fix(security): refuse DASH/IMF manifests and subfile URLs, refuse line breaks in concat paths, never write temps through a planted link (#456)

## 3.6.0

_Automated release: version and notes generated from pull requests merged since 3.5.0._

### Added

- **`silence.py --sentence-min-silence` and `--sentence-margin-tail`.** With word timings
  (`--words` or `--transcribe`), a silence that follows a sentence end gets its own floor and its
  own tail, and every other silence keeps `--min-silence` and `--margin-tail`: pauses inside a
  sentence can be tightened from 0.2 s while a sentence end is cut only from 0.3 s and keeps more
  room. A sentence end is the transcript's own punctuation on the word before the silence, never
  a guess from the sound; the result lists `silence_positions` and `sentence`, and with a
  transcript that has no such punctuation every silence uses `--min-silence` and `--margin-tail`
  and the run warns `sentence_ends_not_found`. With `--filler` the flags turn silence removal on
  as well. Refused with
  `--speech-aware` and without a transcript. Second part of #449.
- feat(silence): --sentence-min-silence and --sentence-margin-tail for the pause after a sentence end (#452)

## 3.5.0

_Automated release: version and notes generated from pull requests merged since 3.4.3._

### Added

- **`silence.py --margin-lead` and `--margin-tail`.** `--margin` kept the same amount of each
  silence on both sides. The two flags name the sides: `--margin-tail` is kept after speech ends,
  `--margin-lead` before it starts again, and each defaults to `--margin`. A last syllable that
  trails off into breath can keep 0.4 s while the next word keeps 0.1 s. The result's `margins`
  gives the two values the run used, and a `render.py` project takes `silence.margin_lead` and
  `silence.margin_tail`. First part of #449.

### Docs

- README: the MCP Registry is in the table of install routes. The entry
  (`io.github.kajisho5/ffmpeg-skill`) went live at 3.4.3, published by the release workflow.

### Changed

- **The release workflow publishes the MCP Registry entry.** `server.json`
  (`io.github.kajisho5/ffmpeg-skill`) was kept on the package version by every release but never
  sent: publishing meant running `mcp-publisher` by hand after a GitHub login. `release.yml` now
  does it after the npm publish, authenticated by GitHub's OIDC token for this repository (no
  stored secret), with `mcp-publisher` pinned to a release and its Sigstore bundle verified
  before it runs. The steps ask npm and the registry first and publish when npm has the version
  and the registry does not, so a re-run finishes a failed publish (for the version on `main` when
  it runs) and the next run can list the current version, released before
  this change, if its checks and the publish succeed. A failure never blocks or undoes a release, and a
  tagged version that npm does not have now turns the job red instead of passing unnoticed.
- feat(silence): --margin-lead and --margin-tail keep different amounts on each side of a silence (#451)
- test: read the icon word list from the publish script and bound the PNG chunk walk (#447)
- docs: the MCP Registry entry is live (#446)
- ci: the release workflow publishes the MCP Registry entry (#445)

## 3.4.3

_Automated release: version and notes generated from pull requests merged since 3.4.2._

### Fixed

- **The plugin's listing has a name, links and a privacy page.** The Claude plugin directory
  showed the plugin as "Ffmpeg Skill" (auto-filled from the name) with four of six links unset.
  `.claude-plugin/plugin.json` now sets `displayName` ("FFmpeg Skill"), `documentationUrl`,
  `supportUrl` and `privacyPolicyUrl`; the last points at a new `PRIVACY.md` that says what the
  tools do with data (nothing is collected or uploaded; transcription engines may download a
  model). No terms-of-service link: the project has none beyond its MIT licence. The plugin
  branch's `package.json` also drops `scripts`.
- fix: plugin listing name, links and a privacy page (#444)

## 3.4.2

_Automated release: version and notes generated from pull requests merged since 3.4.1._

### Fixed

- **The plugin's icon is picture data only.** The Claude plugin directory read the 3.4.1 icon as
  "contains a download-and-run command": `assets/icon.png` carries a 23 KB C2PA provenance chunk
  whose text, beside the compressed pixels, matched the check. The copy on the `plugin` branch now
  keeps only the PNG's picture chunks (the file in `assets/` is unchanged), and the branch's
  `package.json` drops `mcpName`, a field the directory lists as outside its allowed set.
- fix: the plugin's icon is picture data only (#443)

## 3.4.1

_Automated release: version and notes generated from pull requests merged since 3.4.0._

### Fixed

- **The plugin tree carries its listing icon and no longer carries the `npx` installer.** The
  Claude plugin directory's validation of the 3.4.0 `plugin` branch reported no icon (it reads
  `.claude-plugin/icon.png`, once, at the first submission) and flagged `bin/install.js` three
  times: a download-and-run pattern, a `bin/` folder, and a file type outside the allowed set.
  The installer is what `npx ffmpeg-skill` runs; a plugin host does the installing and nothing in
  the skill calls it. The branch now ships `assets/icon.png` as `.claude-plugin/icon.png`, leaves
  `bin/` out, and its `package.json` no longer names a `bin`. The npm package is unchanged.
  The same validation held six findings as "uses a credential from the user's machine". None
  reads a credential: each is a file that names a URL and also holds a word the check reads as a
  credential source (`pass --overwrite`, a `$FFMPEG_SKILL_HW` reference, an environment lookup).
  Two came from the repository README, so the plugin tree now carries a short README of its own,
  and `references/workflow.md` says "add `--overwrite`". The three that remain
  (`docs/contract.md`, `scripts/_contract.py`, `scripts/_common/runner.py`: an ffmpeg.org link
  beside a configuration variable) are left for the directory's reviewer.

### Changed

- **A plugin install copies 2.7 MB, not the repository.** The marketplace entry now names the
  `ffmpeg-skill/` directory of the `plugin` branch (a `git-subdir` source) instead of the
  repository root. Installed from the real branch at 3.4.0 by Claude Code 2.1.322 and Codex 0.167:
  2.7 MB each, no `.git`. The README's `marketplace add` commands gain `--sparse .claude-plugin`,
  which takes the marketplace checkout from 50 MB to 1.1 MB (Claude Code) and from 66 MB to 2.2 MB
  (Codex). Gemini CLI still clones the repository.
  The plugin route now needs Claude Code 2.1.69 or later (2.1.288 with git older than 2.39);
  `npx ffmpeg-skill` is unchanged.
- fix: plugin tree ships its icon and no installer; marketplace entry names the plugin branch (#441)

## 3.4.0

_Automated release: version and notes generated from pull requests merged since 3.3.0._

### Added

- **`check.py --compare REF --expect-changed SPAN[@X,Y,W,H]|none`: say where the picture may
  differ, and fail on a change anywhere else** (#439). After a small re-render ("fix the caption at
  0:12 to 0:18") nothing could tell, short of watching the file again, that the rest did not move:
  the `similarity` row grades one mean over the whole picture, and a 200x60 box on a 1080p frame
  leaves it above 0.99. A `change_scope` row now measures both files tile by tile (32x18, 8-bit RGB
  difference) and grades it against the declaration: a change outside the declared spans is a
  FAIL with its time, frame count and place; a declared span that did not change is a WARN; and
  two files that cannot be compared (another size, another frame count, a failed pass) are a FAIL,
  not a pass. `--change-floor` sets the per-tile floor (default 24 of 255, chosen from phone and
  screen-recording footage). Picture only, same-length edits only; `references/scripts.md` lists
  the limits.

### Fixed

- **No numeric flag of any tool takes `nan` or `inf` any more.** argparse's `float` reads both
  (and `1e999`), and every `type=float` flag of every tool passed them on: 232 of 232 runs across
  25 tools. Some ended as a traceback (`--fps nan`, `--timeout inf`, `graphics.py --scale`), some
  as ffmpeg's "Invalid argument" under `kind: ffmpeg` (`loudness.py -I nan`, `silence.py
  --threshold`), most were carried silently. One registration in the shared flag set now refuses
  them at parse time for all 42 tools (a failure document with `--json`, a usage error without),
  and the shared time parser refuses a non-finite time
  (`cut.py --start nan`, `--duration inf`, `pad.py --end nan`, an `@nan` rate) as `kind: input`.

### Changed

- **The `plugin` branch holds the plugin under `ffmpeg-skill/`**, not at its root. Installed from
  the 3.3.0 branch by `ref`, Claude Code cached 2.6 MB but Codex kept the whole clone (39 MB). As a
  `git-subdir` source both copy the directory alone (2.6 MB). The marketplace entry still points at
  the repository root until a release has published the new layout.
- check.py --expect-changed; refuse nan/inf for every numeric flag; plugin branch as a subdirectory (#440)

