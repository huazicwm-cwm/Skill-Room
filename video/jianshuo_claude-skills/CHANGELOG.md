# Changelog

All notable changes to this project are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

Condensed 2026-12-15 from daily entries of 2026-05-12 to 2026-12-12:
each change once, in final form, grouped by subject with its date.
Superseded states and per-book style assignments are in the archive
under Detail Files. Each `SKILL.md` is its skill's canonical manual.

## [Unreleased]

## Current state

- 45 `wjs-*` skills plus `wangjianshuo-perspective`, installable as a
  Claude Code marketplace plugin (`claude plugin marketplace add
  jianshuo/claude-skills`, 2026-05-13; renamed from `wjs-skills` and
  expanded 14 to 31 skills on 2026-06-21). MIT licence 2026-05-13.
  Also via ClawHub or git clone.
- Skill directories use the V-ing (gerund) naming convention since
  2026-05-12, matching Claude Code auto-loading; the 13 old-to-new
  name mappings are in the archive. `wjs-prompting-skills` became
  `wjs-promoting-skills` on 2026-05-13 (it markets skills, it does not
  prompt).
- Internal tool paths moved from `~/code/` to `~/code/lab/` on
  2026-11-15 for `wjs-distilling-style`, `wjs-explaining-tv-slang`,
  `wjs-researching-company`, `wjs-trading-diary`,
  `wjs-voicedrop-reading-aloud`, and `wjs-creating-video-book`
  (researching-company reports later moved again, see below).

## Motion book: wjs-voicedrop-creating-motion-book

Added 2026-10-25, renamed from `wjs-creating-motion-book`. Turns a
VoiceDrop bookshelf book into a chaptered explainer animation;
narration is the book's own audiobook mp3 (no new TTS, no new script),
ASR timestamps drive scene cuts. Default output vertical 1080x1920 at
30fps HTML player, MP4 optional and macOS-only. Ten steps: MCP
metadata, art-style selection, scaffolding, audiobook and ASR,
parallel chapter agents, assembly, smoke check, review, QA, HTML
build or MP4 render. Headless constraint: sub-agents launch in the
same message as foreground agents, because `claude -p` kills the
process at turn end; `--continue` resumes on a new machine. Public
entry `lab.jianshuo.dev/api/video-book?slug=` auto-triggers on first
visit; gateway limits raised 2026-10-26 to 2 concurrent and 5 per
day via `VIDEO_MAX_CONCURRENT` and `VIDEO_MAX_PER_DAY` in
`/opt/claude-agent/.env`; code defaults were 1 and 2 until deployed.

Cloud execution flipped twice (permanent Tokyo VPS `mb` account
2026-11-10, after a Vultr tag-filter bug kept deleting it, then
back). Final form since 2026-11-29:
`cloud/run_book.sh` creates a disposable Vultr `vhp-8c-16gb-amd`
machine in Tokyo ($0.132/hr), provisions it with `cloud/cloud-init.sh`
(Node 22, uv, Chromium, Claude Code, engine, this skill), runs the
book unattended, pulls results back, publishes to the bookshelf, and
destroys the machine. `cloud/reaper.sh` auto-destroys any motion-book
instance running over 13 hours by default (`MAX_HOURS`). `cloud/setup_worker.sh` is removed.
Reliability fixes that still hold: the engine lease accepts both
`claude` and `kimi` and reports the engine actually used plus earliest
resume ETA (2026-10-29); resume after a quota interruption pins the
Playwright version and auto-installs the matching browser
(2026-11-17); before each chapter a pre-build audio check exits
immediately on a legacy single-page book returning 404, rather than
renting compute for a book that cannot be processed, and each run
clears the whole `~/art-films` directory so stale artifacts cannot
bleed between books (2026-11-16).

Art styles: the kit library grew from the original `kurzgesagt` and
`banknote` to 37 harvested kits, each a self-contained Canvas library
(`lib.js` plus `kit.json`, where the style description, fit, and avoid
notes live). The 37 are `kurzgesagt`, `banknote`, `flat2026`, `8bit`,
`constructivism`, `ink`, `kusama`, `rickmorty`, `bauhaus`, `kirby`,
`haring`, `raytrace`, `ghibli`, `shadowpuppet`, `vangogh`, `shinkai`,
`impression`, `cubism`, `roman`, `klimt`, `renaissance`, `nouveau`,
`picasso_blue`, `cave`, `rubberhose`, `seurat`, `dunhuang`, `dali`,
`monet`, `munch`, `vaporwave`, `egypt`, `gothic`, `greek`, `hopper`,
`matisse`, `pop`. The last six were documented 2026-11-12, bringing
the library to 37. Style exploration ended 2026-11-29: all kits are complete,
so Step 2 runs `node $S/list_kits.mjs` and picks the best existing kit
directly, with no three candidate images and no judge panel.
`kits/USAGE.tsv` (added 2026-10-28) is the canonical record of which
style each book was assigned; use it to spot over-use of one style.

Delivery: `build_html.mjs` runs `optimize_html.mjs` every build
(bundled JS, icon font trimmed to used glyphs, preload headers; cold
start over 10s to about 3s). `republish_player.mjs <slug>` refreshes a
published book's player without re-rendering. Subtitle text comes
from the audiobook original, ASR only timestamps, ASR text as
fallback; unpaired punctuation becomes a space, paired quotes kept,
no line-end punctuation except closing quotes, openers move to the
next line (2026-10-27). MP4 render auto-prepends a 1-second cover
card and thumbnail (`--no-cover` skips, idempotent);
`split_chapters.mjs` cuts per-chapter MP4s without re-rendering,
cover only with `--cover` (2026-10-26).

## VoiceDrop family

`wjs-voicedrop` changed architecture on 2026-07-14 from a
self-contained HTTP API toolkit to a thin MCP gateway: all capability
lives in the VoiceDrop MCP server at `voicedrop.cn/mcp`, and the skill
only brokers the login that connects Claude Code to it. The tool count
grew from 32 to 44 on 2026-08-19, adding bookshelf read, write, and
edit. If the MCP tools are already present in the session, skip the
skill and use them directly. Login uses the MCP `login` tool with the
two-step 6+4 handshake; step 2 takes `verify_code` plus `pairing`,
never `code`, which belongs to step 1 only (parameter corrected
2026-07-23 and in the code example 2026-07-24). Triggers narrowed to
`voicedrop`, `voicedrop 登录`, `接 voicedrop mcp`, `voicedrop token`,
`/wjs-voicedrop`. The pre-MCP API surface (articles, versioned style,
photos, recordings, community, admin endpoints, 2026-06-21 to
2026-07-13) is preserved in the archive for server-side reference.

Around it: `wjs-mining-voicedrop` (2026-06-18) pulls unprocessed
recordings from R2, transcribes, and mines WeChat drafts; since
2026-06-20 R2 audio is never deleted, `.processed` or `.empty`
sidecars make reruns idempotent. `wjs-voicedrop-choosing-cover`
(2026-08-02): a relevant real photo wins and AI art is skipped;
otherwise one of six styles, prompt locked to 2.45:1, 1568x640, title
6 to 10 characters, verdict-style-prompt contract with four red-flag
checks. `wjs-voicedrop-post-processing` (2026-08-07) is a headless
launchd skeleton (5-minute poll) health-checking fresh articles, its
action slot a stub, write-version-only enforced by the caller.
`wjs-evaling-voicedrop-prompts` (2026-06-30) judges a mining-prompt
change blind against golden fixtures, different model family, A/B
randomised, promoting only at 70% win rate with no deterministic
regressions and user approval. `wjs-publishing-books-to-x`
(2026-08-20) posts 王建硕's own books as X threads, never another
writer's, deduplicated, weighted cap 280, no hashtags, emoji, or
mentions, links only in the last two tweets, halt on failure, daily
10:10 launchd run, at least 4 hours between books.

`wjs-voicedrop-reading-aloud` (2026-08-14) turns text into an
expressive audiobook mp3 with Volcano seed-tts-2.0. The work is
arranging a reading script, assigning distinct voices to narration,
quotes, and asides, shown to the user for approval before synthesis.
Refinements from testing (2026-08-15): the model responds to dramatic,
exaggerated voice instructions and barely to subtle stage directions,
so exaggerate; the voice table is 8 voices, with 爽快思思 the default
for casual speech and inner monologue; silent instructions have three
confirmed causes, `context_texts` placed outside `additions`, only
the first `context_texts` entry taking effect, and paraphrase
wrappers diluting the instruction.

## Publishing: WeChat, X, Hugo, iOS

`wjs-publishing-wechat` split on 2026-06-03 into `STYLE.md`, the style
authority that wins any conflict (light polish under 5% edits, AI
referred to as 他, 800 to 1000 characters default with a 1500 cap,
typography, a never-do list), and `SKILL.md`, which covers workflow
and mechanism only. Two hard gates were added 2026-06-18: a privacy
scan that redacts or generalises names, venues, precise locations, and
contact details before text is final, reporting its result every time;
and a title gate presenting four candidates, current title plus three
grounded alternatives, waiting for the user to pick before upload.
Emphasis is plain inline red `#ff0000`, 2 to 4 highlights on key
conclusions and concepts, never whole paragraphs (final form
2026-06-21, after bold-red and a darker red). Formatting rules:
technical expressions use inline code, never a single-line triple
backtick, which `md2wechat` renders empty; parallel rhetorical
questions become a bullet list; a rhetorical lead-in stands alone in
bold; ordered lists of 10 or more items use `<p>N. 内容</p>` because
WeChat counters show one digit. 盘古之白 spacing is automated by
`upload-draft.sh`. Related reading is auto-appended as a shuffled
扩展阅读 block of 5 links (`WECHAT_RECENT_COUNT`,
`WECHAT_PUBLISH_NO_RECENT=1` to disable), `backfill-permalinks.py`
keeps the permalink ledger current, and illustrations are resampled to
1024px wide with the model choosing aspect ratio, no fixed crop
(2026-06-15 to 17). Two operational fixes: outbound API traffic goes
through a fixed Tokyo VPS proxy so the exit IP stays whitelisted
(2026-06-17), and `md2wechat create_draft` is called with `--json`,
because without it the script aborted after the draft was created and
every rerun made a duplicate (2026-07-23). Cover images are
AI-generated without asking (2026-05-12), subject to the choosing-cover
skill above. Scripts live in `scripts/`, including comment fetchers
and `mass-send.sh`; 后注 is opt-in, not a default section.

`wjs-syndicating-articles` (2026-05-23) distributes an article across
platforms idempotently via `state/history.jsonl`, degrading missing
credentials to a copy-paste outbox; since 2026-05-31 it structurally
skips X, which `wjs-tweeting-from-articles` owns exclusively, and its
working directory is `~/code/wechat-publish/`. Tweeting gained batch
scheduling at a configurable interval on 2026-05-25.
`wjs-polishing-x-engagement` (2026-06-05) rewrites a tweet from a
verified live fact plus one of five engagement hooks, always with a
source line. `wjs-cleaning-spam` (2026-06-10) removes 同城引流 spam
replies with hide plus mute, the only programmatic weapons since the
X block endpoint was removed; dry-run first, borderline entries
reviewed by hand for invisible Unicode, state file makes reruns
idempotent, about 50 hides per 15 minutes, past 7 days only.
`wjs-x-increasing-follower` and `wjs-x-improving-content`
(2026-05-27) treat growth as experiments: follower conversion ratio as
the north-star metric, rollback only with explicit confirmation;
tweet quality attributed to git-SHA-versioned prompts, judged by
median impressions of tweets at least 3 days old, no verdict under 5
mature tweets per version.

`wjs-converting-wp-to-hugo` (2026-05-30) migrates WordPress to Hugo
offline from the WXR export, preserving `/archives/<id>/` URLs, with a
TDD converter and build verifier; WXR holds protected bodies and
author emails, so gitignore is root-anchored and protected posts need
an explicit user decision. `wjs-publishing-hugo` (2026-06-04) is a
conversational Hugo backend adapting to existing front matter.
`wjs-looping-feedback` (2026-06-04) installs a feedback loop on the
repo owner's own GitHub Actions: allowlisted visitors file issues,
Claude Code changes and auto-commits, revert is one issue; Hugo,
Next.js, Astro, static. `wjs-publishing-testflight` (2026-06-17) sets
up fastlane plus GitHub Actions CI, `match` readonly, auto-release
every 10th build or via `MARKETING_VERSION`.
`wjs-publishing-appstore` (2026-06-20) adds submission: metadata
scaffolding, scripted screenshots (6.9 inch iPhone the only mandatory
size), console prerequisites, iOS 26 simulator quirks, the unique
name trap, two-step ship.

## Research, trading, finance

`wjs-auditing-paper-trades` (2026-12-12) audits paper
trades for losses a backtest cannot see: it splits backtest profit
into executable and unexecutable trades by testing real order-book
depth per instrument, diagnoses losses far exceeding the price move,
and enforces patching execution and measurement only, never signal
parameters. Fixed 5-step inspection flow and mandatory log format.
Triggers: `巡检纸面实盘`, `回测能不能信`, `给策略打补丁`,
`为什么这笔亏这么多`, `/wjs-auditing-paper-trades`.

`wjs-beacon-ticker-book` (2026-11-25) turns a US ticker into a
13-chapter stock book, 9 written chapters, 3 live chapters, and a
one-page health checklist, published to `beacon.jianshuo.dev` and the
Beacon app Analysis tab. A writer drafts, an independent reviewer
audits every number before it goes live, the server runs unattended
via `RUNBOOK.md`, and `install.sh` self-updates from GitHub before
each run; a daily report (`fetch_daily.py`) was added the same day.

`wjs-researching-company` (2026-10-30) researches a listed company
into a VoiceDrop book: three parallel collectors (Unusual Whales,
ZeroHedge, fundamentals and news) plus a local Futu OpenD snapshot, a
bull versus bear debate where each side sees only the other's finished
arguments, and an independent judge giving a four-window prediction
table (1 week, 1 month, 3 months, 12 months) with a falsification
signal per window, appended to a predictions log for calibration. The
book is 6 chapters, published to `voicedrop.cn/books` exactly as
written, never through the cloud rewrite path. Output moved
2026-11-17 to `~/Downloads/<TICKER>-<date>/` with the predictions log
at `~/Downloads/predictions.tsv`.

`wjs-trading-diary` (2026-10-29), three modes: pre-trade (reads back
lessons and iron rules, proceeds only after explicit confirmation with
a reason), post-trade (Futu OpenD fills and fees or screenshots, drift
in sigma terms, core position 5 points or more off target flagged),
post-loss reflection. `LOG.md` and `LESSONS.md` are append-only,
verified by `git diff --numstat` zero deletions; private amounts stay
local, never in the public skill.

## Video, audio, English

`wjs-creating-video-book` (2026-08-17) makes per-chapter 1920x1080
YouTube videos from VoiceDrop audiobook mp3s, one editorial image per
core idea with Ken Burns motion, large-text overlays of 12 characters
or fewer, a `style.md` for consistency, the full transcript as a
pinned comment thread, and a copyright gate before publishing
in-copyright readings. `wjs-converting-text-to-video` (2026-05-18)
turns an article into a 1080x1920 narrated video of 30 to 90 seconds:
16 scene templates with a mix rule (at least 4 template types, a
colour flip, wide font-size span, rhythm switches), Volcano TTS,
GPT Image 2 backgrounds, HyperFrames composition, sound effects, and
daily upload to YouTube Shorts. `wjs-mining-articles` (2026-05-24)
turns a video SRT into 2 to 6 standalone WeChat articles of 800 to
1000 words, confirming which speaker is 王建硕 in interviews and
skipping setup chatter.

`wjs-syncing-multicam` and `wjs-editing-multicam` moved to the
open-source `polysync` package on 2026-05-25. Sync corrects 5 to 50 ppm clock drift by linear fit over multiple
probes, auto-selects the loudest audio stream (Sony FX6 room mic sits
on `a:2` or `a:3`), and gives the reference input a `.sync.json`
sidecar with delta zero. Editing renders with `--log slog3`,
per-camera `--rotate`, vertical `--width`, `--height`, `--fill`, and
speaker-gated `--duck-audio` with `--audio-cams`, plus a preflight
checklist and deliberate cutaways. `wjs-transcribing-audio` hardened
the same day: 10-minute chunks at 64 kbps mono, offline
`openai-whisper` medium as fallback, never `response_format=srt`,
always word-level timestamps assembled by the punctuation-aware
assembler. `wjs-uploading-video` notes (2026-08-17): invoke via `uvx`
when a Homebrew Python major upgrade wipes site-packages, and the
YouTube `429 rateLimitExceeded` daily limit is separate from API
quota and resets at midnight US Pacific.

`wjs-teaching-english` (2026-05-20) builds an HLS supercut lesson for
one word from mira clips, with bilingual intro and CTA cards encoded
to match the supercut so no decoder re-init is needed, and no MP4
burned; since 2026-11-17 it clones the mira repo on demand instead of
keeping it permanently, and needs no local `search.db`.
`wjs-explaining-tv-slang` (2026-10-12) explains TV lines by what they
are doing in the moment, in a 10-section format with a tone and
offensiveness table and natural Chinese equivalents, plus a batch SRT
mode; episode citations and post-2023 slang are verified live, every
explanation is appended to a personal notebook, and a quiz mode
samples it. `wjs-fetching-movie` (2026-10-15) prepares
Relisten-ready HEVC files from legal sources only (owned DRM-free file, Internet Archive,
official free uploads), English and Chinese subtitles, about 1 to
2 GB per 90-minute film, QA before delivery; torrents, aggregators,
and DRM bypass are off-limits.

The remaining skills, `wjs-burning-subtitles`, `wjs-dubbing-video`,
`wjs-localizing-video`, `wjs-overlaying-video`, `wjs-reframing-video`,
`wjs-segmenting-video`, `wjs-translating-subtitles`, and
`wjs-auditing-project`, appear in the original entries only as renames
and iterative updates; their `SKILL.md` files are the current record.

## Writing, style, perspective, reflection

`wjs-distilling-style` (2026-06-20) captures a writer's voice as a
9-axis fingerprint anchored with verbatim samples, rewriting under a
fact-skeleton discipline. An independent judge blind-tests rewrites;
self-assessment is banned. Cards run 30 to 45 dimensions, embed
counters to the 6 AI tells, and pass a Turing blind test at guessing
level; the honest ceiling is rewriting the author's own material.
Cards stay local, never the public repo. Default since 2026-07-01 is
a one-shot prompt pair; the full judge loop is for hard validation.

`wangjianshuo-perspective` (2026-05-14) is a distilled thinking OS
from about 1M words of English blog and 1.09M words of Chinese blog,
2002 to 2022: 7 core mental models, 10 decision heuristics, bilingual
voice guidelines, and a condensed Yuanqi platform prompt. Expression
constraints added 2026-05-16: 惜字如金, 平 (prefer 用 over 使用),
and no rhetorical questions. `wjs-eating-and-growing` (2026-05-13,
replacing `eat-grow`) is a 5-step reflection, 堑, 自动输出, 旧权重,
新参数, 替代动作 in its current `SKILL.md`, with a worked example
and a why ladder; its wording is user-agnostic.

## Removed

- `wjs-running-dudu-town`, a private skill briefly published by
  mistake on 2026-12-05, removed the same day; no other skills or
  documentation were affected.
- `wjs-picking-comments`, retired 2026-05-21 with all its scripts; the
  精选留言 footer step was removed from `wjs-publishing-wechat` with
  it.

## Detail Files

- `~/workspace/custom-skills/video/jianshuo_claude-skills-changelog-archive.md`:
  the complete pre-curation changelog, 2026-05-12 to 2026-12-12. Open
  with `muse.read` for an exact historical entry: per-book style
  assignments, intermediate kit counts, the pre-MCP VoiceDrop endpoint
  catalogue, superseded designs, and X experiment state ingests.
- `~/workspace/custom-skills/video/jianshuo_claude-skills/wjs-voicedrop-creating-motion-book/kits/USAGE.tsv`:
  canonical per-book art-style assignment log. Open when checking
  which style a book used or how often a kit has been used.
- `~/workspace/custom-skills/video/jianshuo_claude-skills/wjs-voicedrop-creating-motion-book/kits/<name>/kit.json`:
  each kit's description, fit, avoid notes, palette, and API; open
  when choosing styles. `scripts/list_kits.mjs` lists all 37.
