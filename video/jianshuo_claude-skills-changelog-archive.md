# jianshuo claude-skills — changelog archive index (2026-05-12 to 2026-12-12)

Detail file for the curated changelog at
`~/workspace/custom-skills/video/jianshuo_claude-skills/CHANGELOG.md`.
That file is the current, condensed record, each change once in final
form. This archive is the complete pre-curation changelog text, kept
for exact dates, per-book art-style assignments, superseded designs,
endpoint catalogues, and dated state ingests. Open it only when an
exact historical entry is needed.

The 82 dated entries (newest first, Keep a Changelog format, empty
`[Unreleased]`) are verbatim in eight chronological parts listed under
Detail Files, each short enough to open whole. Find the date, open
that one part. One example verification-code value was redacted on
archival.

## Superseded states: do not read these as current

- **Motion-book cloud flipped twice.** Disposable Vultr machine per
  book at launch (2026-10-25), then the permanent Tokyo VPS `mb`
  account (2026-11-10, after a Vultr tag-filter bug kept deleting that
  VPS), then back to disposable Vultr `vhp-8c-16gb-amd` in Tokyo,
  $0.132/hr, provisioned by `cloud/cloud-init.sh` and destroyed after
  publishing (2026-11-29, final form; `cloud/setup_worker.sh` removed).
  Archive entries put the reaper threshold at 6 hours; the curated
  CHANGELOG gives the current default, so trust it over the archive.
- **Art-style kit counts lagged reality.** Entries report 10, 13, 18,
  19, 25, 28, 29, and 31 kits as kits were harvested from production
  runs, with several corrections. Six kits (`egypt`, `gothic`,
  `greek`, `hopper`, `matisse`, `pop`) first appear as new on
  2026-10-28 and were documented 2026-11-12, bringing the library to
  its final 37; that entry dates their addition 2026-11-01, so the
  archive disagrees with itself on when they landed. Style exploration
  ended 2026-11-29: Step 2 picks the best existing kit via
  `scripts/list_kits.mjs`, no candidate images, no judge panel.
- **VoiceDrop was an HTTP API toolkit before it was an MCP gateway.**
  Entries from 2026-06-21 to 2026-07-13 catalogue the full pre-MCP
  surface (articles, versioned style, photos, recordings, community,
  Apple login, admin endpoints, `vd-login.mjs`). On 2026-07-14 the
  skill became a thin login broker for `voicedrop.cn/mcp`; tool count
  grew 32 to 44 on 2026-08-19. Login step 2 takes `verify_code` plus
  `pairing`, never `code` (corrected 2026-07-23, code example fixed
  2026-07-24).
- **WeChat emphasis and illustration rules reversed.** Bold-red
  (2026-05-23/25) became plain red `#c0392b` (2026-06-07), then pure
  `#ff0000` (2026-06-21, final). Illustrations were fixed at
  1024x576 on 2026-06-08, then unfixed on 2026-06-15: resample to
  1024px wide and let the model choose the aspect ratio.
- **Paths moved.** Internal tools went from `~/code/` to `~/code/lab/`
  on 2026-11-15 (six skills); `wjs-researching-company` output and its
  predictions log moved again to `~/Downloads/` on 2026-11-17, when
  `wjs-teaching-english` also switched to cloning the mira repo on
  demand instead of keeping it at `~/code/mira`.
- **Removed and renamed.** `wjs-running-dudu-town`, a private skill
  published by mistake, was removed 2026-12-05. `wjs-picking-comments`
  was retired 2026-05-21. `wjs-creating-motion-book` was renamed
  `wjs-voicedrop-creating-motion-book` on 2026-10-25. All skills took
  gerund names on 2026-05-12; the 13 old-to-new mappings are in the
  oldest part.

## Detail Files

- `~/workspace/custom-skills/video/jianshuo-changelog-archive-2026-12-12-to-2026-11-07.md`:
  verbatim entries 2026-12-12 to 2026-11-07: paper-trade auditor,
  private skill removed, motion-book cloud final form and exploration
  ending, per-book style assignments, beacon ticker book, path moves,
  kit library reaching 37. Open with `muse.read` for any of those.
- `~/workspace/custom-skills/video/jianshuo-changelog-archive-2026-11-06-to-2026-10-31.md`:
  verbatim entries 2026-11-06 to 2026-10-31: motion-book kit harvests
  with full style descriptions (`munch`, `vaporwave`, `monet`,
  `seurat`, `dunhuang`, `dali`, `klimt`, `renaissance`, `nouveau`,
  `picasso_blue`, `cave`, `rubberhose`, `roman`), reported counts 13
  to 31. Open for a kit description or assignment from that run.
- `~/workspace/custom-skills/video/jianshuo-changelog-archive-2026-10-30-to-2026-10-15.md`:
  verbatim entries 2026-10-30 to 2026-10-15: researching-company and
  trading-diary added; motion book launched and refined (subtitle
  punctuation, MP4 cover card and chapter splits, gateway limits,
  HTML optimisation, `kits/USAGE.tsv`); fetching-movie added.
- `~/workspace/custom-skills/video/jianshuo-changelog-archive-2026-10-12-to-2026-07-13.md`:
  verbatim entries 2026-10-12 to 2026-07-13: explaining-tv-slang,
  publishing-books-to-x, MCP tool count 32 to 44, creating-video-book,
  reading-aloud voice rules, post-processing skeleton, choosing-cover,
  the `verify_code` fix, and the MCP pivot entry.
- `~/workspace/custom-skills/video/jianshuo-changelog-archive-2026-07-05-to-2026-06-20.md`:
  verbatim entries 2026-07-05 to 2026-06-20: the pre-MCP VoiceDrop
  endpoint catalogue in full, distilling-style one-shot default,
  evaling-voicedrop-prompts, App Store skill, mining-voicedrop
  never-delete rule.
- `~/workspace/custom-skills/video/jianshuo-changelog-archive-2026-06-18-to-2026-06-03.md`:
  verbatim entries 2026-06-18 to 2026-06-03: WeChat privacy and title
  gates, TestFlight skill, related-reading and permalink backfill,
  X follower experiment state ingests (2026-05-28 to 2026-06-12),
  cleaning-spam, Hugo publishing, looping-feedback.
- `~/workspace/custom-skills/video/jianshuo-changelog-archive-2026-05-31-to-2026-05-18.md`:
  verbatim entries 2026-05-31 to 2026-05-18: WeChat `STYLE.md` split,
  syndicating-articles structurally skipping X, WordPress-to-Hugo,
  X growth skills, polysync multicam migration, mining-articles,
  picking-comments retired, teaching-english.
- `~/workspace/custom-skills/video/jianshuo-changelog-archive-2026-05-17-to-2026-05-12.md`:
  verbatim entries 2026-05-17 to 2026-05-12: converting-text-to-video,
  wangjianshuo-perspective, eating-and-growing, marketplace plugin and
  MIT licence (2026-05-13), promoting-skills rename, and the 13 gerund
  rename mappings.
- `~/workspace/custom-skills/video/jianshuo_claude-skills/CHANGELOG.md`:
  the curated current record. Open first for what is true now; use
  this archive only for exact historical wording.
- `~/workspace/custom-skills/video/jianshuo_claude-skills/wjs-voicedrop-creating-motion-book/kits/USAGE.tsv`:
  canonical per-book art-style assignment log. Open when checking
  which style a book used, rather than scanning archive entries.
