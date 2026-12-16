# jianshuo claude-skills changelog archive — 2026-12-12 to 2026-11-07

Verbatim dated entries (20 dates, newest first) from the archive indexed by
`jianshuo_claude-skills-changelog-archive.md`.
Paper-trade auditor, the removed private skill, motion-book cloud returning to disposable Vultr VMs and style exploration ending, per-book style assignments, beacon ticker book, path moves to ~/code/lab/ and ~/Downloads/, kit library reaching 37.
Entries record the state on their date; superseded designs stand as history.
For current final form read `jianshuo_claude-skills/CHANGELOG.md`.

---

## [2026-12-12]

### Added

- **`wjs-auditing-paper-trades`** — new skill: paper-trade auditor that surfaces losses a backtest cannot see. Splits backtest profit into "executable" vs "unexecutable" trades by testing real order-book depth for each instrument, diagnoses cases where a paper-trade loss far exceeds the price move, and enforces a patching discipline (fix execution and measurement only — never adjust signal parameters). Ships with a fixed 5-step inspection flow and a mandatory log format. Trigger phrases: `巡检纸面实盘` / `回测能不能信` / `给策略打补丁` / `为什么这笔亏这么多` / `/wjs-auditing-paper-trades`.

## [2026-12-05]

### Removed

- **`wjs-running-dudu-town`** — private skill removed. It was briefly published to the public repository by mistake (added and updated twice on 2026-12-05) then deleted once recognized as private content; no other skills or documentation were affected.

## [2026-11-29]

### Changed

- **`wjs-voicedrop-creating-motion-book`** — cloud workflow refactored from a persistent "mb" worker account to disposable Vultr VMs (`vhp-8c-16gb-amd`, $0.132/hr Tokyo): `cloud/run_book.sh` now creates a fresh machine, provisions it via the new `cloud/cloud-init.sh` (Node 22, uv, Chromium, Claude Code, engine, skill), runs the book unattended, pulls results back, publishes to the bookshelf, and destroys the machine. `cloud/reaper.sh` added to auto-destroy any motion-book instance running over 6 hours. `cloud/setup_worker.sh` removed (the mb account setup script is no longer needed).
- **`wjs-voicedrop-creating-motion-book`** — art style exploration period ended (2026-11-29): all kits are now complete. Step 2 no longer generates 3 candidate images with an independent judge panel; it now runs `node $S/list_kits.mjs` and picks the best existing kit directly. `scripts/list_kits.mjs` added.
- **`wjs-voicedrop-creating-motion-book`** — art style usage recorded: `pickleball-skills` → **matisse** (2026-11-29).

## [2026-11-28]

### Changed

- **`wjs-voicedrop-creating-motion-book`** — two more art style usage assignments recorded:
  - `zhoushan-daiyu` → **bauhaus** (2026-11-27)
  - `tears` → **kurzgesagt** (2026-11-28)

## [2026-11-27]

### Changed

- **`wjs-voicedrop-creating-motion-book`** — three more art style usage assignments recorded (all 2026-11-27):
  - `qingshui-road` → **vangogh**
  - `rebound-or-crash` → **banknote**
  - `software-as-conversation` → **rubberhose**

## [2026-11-25]

### Added

- **`wjs-beacon-ticker-book`** — new skill: turns a US stock ticker into a 13-chapter "stock book" (9 written chapters + 3 live chapters + a one-page health checklist) published to `beacon.jianshuo.dev` and surfaced in the Beacon app's "Analysis" tab. A writer agent drafts each chapter; an independent reviewer audits every number before it goes live. The server runs fully unattended via `RUNBOOK.md`; `install.sh` self-updates from GitHub before each run. Ships with `scripts/fetch_facts.py`, `scripts/fetch_events.py`, `scripts/fetch_daily.py`, `scripts/build.py`, `scripts/stamp_review.py`, `scripts/upload.py`, three live-chapter page templates (`live/`), `book.template.json`, `WRITING.md`, and `publish.sh`.

### Changed

- **`wjs-beacon-ticker-book`** — daily report feature added (`scripts/fetch_daily.py`) plus multiple refinements: `live/common.js`, live chapter templates, `scripts/stamp_review.py`, `scripts/build.py`, `book.template.json`, `WRITING.md`, `RUNBOOK.md`, `install.sh`, and `publish.sh` updated.
- **`wjs-voicedrop-creating-motion-book`** — three more art style usages recorded:
  - `reflexivity` → **banknote** (2026-11-23, after the previous daily docs refresh)
  - `ai-waves` → **nouveau** (2026-11-25)
  - `crwv` → **nouveau** (2026-11-25)
- **`.gitignore`** — added `__pycache__` to avoid committing Python bytecode from the new beacon-ticker-book scripts.

## [2026-11-23]

### Changed

- **`wjs-voicedrop-creating-motion-book`** — four art style usage assignments recorded (all 2026-11-23):
  - `bad-mood` → **kusama**
  - `latest-siri` → **bauhaus**
  - `one-option-trade` → **banknote**
  - `steady-in-her-storm` → **egypt**

## [2026-11-21]

### Changed

- **`wjs-voicedrop-creating-motion-book`** — three art style usage assignments recorded:
  - `hangul` → **bauhaus** (2026-11-20)
  - `weightlessness` → **constructivism** (2026-11-21)
  - `cycle-investing-mastery` → **kurzgesagt** (2026-11-21)

## [2026-11-19]

### Changed

- **`wjs-voicedrop-creating-motion-book`** — three art style usage assignments recorded:
  - `no-echo` → **kusama** (2026-11-18, after the previous daily docs refresh)
  - `sleep-need` → **kurzgesagt** (2026-11-19)
  - `avoidant-attachment` → **vaporwave** (2026-11-19)

## [2026-11-18]

### Changed

- **`wjs-voicedrop-creating-motion-book`** — one art style usage recorded:
  - `eye-care` → **matisse** (2026-11-18)

## [2026-11-17]

### Changed

- **`wjs-researching-company`** — output directory moved from `~/code/reports/<TICKER>-<date>/` to `~/Downloads/<TICKER>-<date>/` throughout (SKILL.md, all step descriptions, and `references/prompts.md`). The rolling predictions log likewise moves from `~/code/reports/predictions.tsv` to `~/Downloads/predictions.tsv`. Existing-research grep path updated from `~/code/reports/` to `~/Downloads/*-20*/`.
- **`wjs-teaching-english`** — added explicit auto-clone step: the mira repo is no longer kept permanently at `~/code/mira` (it is not jianshuo's repo and has been removed). The skill now checks and clones on demand (`[ -d ~/code/mira ] || git clone git@github.com:miravideo/mira.git ~/code/mira`) before running `build_lesson.py`; the online search-app API means no local `search.db` is required.
- **`wjs-voicedrop-creating-motion-book`** — `run_book.sh` now pins the Playwright version and auto-installs the matching browser when resuming a quota-interrupted run (撞额度换号续跑). One new art style usage recorded:
  - `sex-emotion-symmetry` → **flat2026** (2026-11-17)

## [2026-11-16]

### Changed

- **`wjs-voicedrop-creating-motion-book`** — two `run_book.sh` reliability improvements:
  - **Pre-build audio check**: before starting each chapter, `run_book.sh` now reads the existing `<stem>.txt` source file and verifies the audiobook is already present (without triggering new TTS synthesis). If a legacy single-page book returns 404, the script exits immediately rather than renting a compute account or launching a Claude session for a book that cannot be processed.
  - **Full reset on restart**: `run_book.sh` now clears the entire `~/art-films` directory at the start of each run (previously it only deleted the current book's subdirectory), eliminating stale chapter-name `.txt` files, still frames, and leftover artifacts from previous books that could bleed into the new run.
- **`wjs-voicedrop-creating-motion-book`** — four art style usage assignments recorded (all 2026-11-16):
  - `weimob-youzan` → **pop**
  - `baixing-story` → **hopper**
  - `hang-seng-index` → **banknote**
  - `diamond-sutra` → **dunhuang**

## [2026-11-15]

### Changed

- **Multiple skills** — internal tool paths migrated from `~/code/` to `~/code/lab/` to consolidate under the new lab monorepo layout. Skills updated: `wjs-distilling-style` (Style Cards directory), `wjs-explaining-tv-slang` (vocabulary notebook), `wjs-researching-company`, `wjs-trading-diary`, `wjs-voicedrop-reading-aloud` (TTS synthesizer path), and `wjs-creating-video-book` (book-videos project directory). README detailed sections updated to match.
- **`wjs-voicedrop-creating-motion-book`** — two more art style usage assignments recorded:
  - `earthquake-mechanics` → **kurzgesagt** (2026-11-14, after the previous daily docs refresh)
  - `hanshin-hankyu` → **ghibli** (2026-11-15)

## [2026-11-14]

### Changed

- **`wjs-voicedrop-creating-motion-book`** — art style usage recorded: `yuexiang` → **kurzgesagt**.

## [2026-11-13]

### Changed

- **`wjs-voicedrop-creating-motion-book`** — four art style usage assignments recorded (two on 2026-11-12 after the daily refresh, two on 2026-11-13):
  - `europes-church-machine` → **banknote** (2026-11-12 18:07 UTC)
  - `marx-investment-memos` → **banknote** (2026-11-12 20:51 UTC)
  - `app-store-sells-for-you` → **kurzgesagt** (2026-11-13 11:18 UTC)
  - `us-treasury-machine` → **banknote** (2026-11-13 15:31 UTC)

## [2026-11-12]

### Changed

- **`wjs-voicedrop-creating-motion-book`** — four art style usage assignments recorded (one on 2026-11-11, three on 2026-11-12):
  - `anxious-dad` → **flat2026** (2026-11-11)
  - `tcm-analysis` → **kurzgesagt** (2026-11-12)
  - `decision-rights` → **greek** (2026-11-12) — first production use of the Greek black-figure pottery style (陶土橙底、黑釉剪影＋回纹边框；陶罐/天平/币堆做数据图；适合财经/科技/权力结构/治理/历史制度类叙事)
  - `japan-rail-signs` → **8bit** (2026-11-12)
- **`wjs-voicedrop-creating-motion-book`** — six art style kits (added 2026-11-01, now documented) bring the library to **37 harvested styles**:
  - **`egypt`** (埃及墓室壁画): Egyptian tomb-painting aesthetic — beige-plaster wall, geometric colour-block borders with hieroglyph columns, side-face/front-eye figures; red = logic/pressure, blue = feeling, gold = relationship; suits parenting, family, psychology, governance, and emotionally charged topics with power dynamics.
  - **`gothic`** (哥特泥金手抄本): Gothic illuminated manuscript — vellum ground, gold-leaf embossing, thick ink lines, vermillion/ultramarine/gold palette, red-white capsule pills as the recurring motif; suits medicine, medical history, alchemy, medieval/religious topics, and "trial-by-trial" narratives.
  - **`greek`** (阿提卡黑绘陶器): Attic black-figure pottery — terracotta-orange ground, black-glaze silhouettes, meander borders; jars/scales/coin-stacks as data charts; suits finance/tech, governance structures, historical/institutional topics, prospectus and regulatory material.
  - **`hopper`** (1942 霍珀美国现实主义): Edward Hopper American Realism — hard-light planes in cool cyan-green (backlit) / warm amber (lit), drifting diagonal light slabs; silhouette-only figures; card-table, window, and night-street scenes; suits solitude, investment psychology, risk/probability, personal decision-making.
  - **`matisse`** (马蒂斯《爵士》剪纸): Matisse Jazz cut-paper collage — dual-blue checkerboard, emerald/yellow/red-pink/black-white, scissor-zigzag edges, gouache-brush overlay; black silhouette figures with red headband; suits health/fitness/lifestyle, habit-formation, and body-action light-science topics.
  - **`pop`** (1962 波普/利希滕斯坦): 1962 Pop Art / Lichtenstein comic-strip — thick black outlines, Ben-Day dots, explosion frames, speech/thought bubbles, flipping coin as the recurring motif; silhouette hands only; suits finance, quantitative/statistics, economics, market topics with a fast-paced ironic tone.

### Changed (docs)

- **README** — updated `wjs-voicedrop-creating-motion-book` entry: kit count corrected from 31 → 37; `egypt`, `gothic`, `greek`, `hopper`, `matisse`, `pop` added to the style list.

## [2026-11-10]

### Changed

- **`wjs-voicedrop-creating-motion-book`** — cloud architecture overhauled: books are now made directly on the permanent **Tokyo VPS mb account** (`bash cloud/run_book.sh <slug>`) rather than spinning up and destroying a fresh Vultr machine for each book. The Vultr one-time machine + reaper workflow is decommissioned; leftover processes from an interrupted run are cleaned automatically at the start of the next book. `cloud/mb.mjs`, `cloud/run_book.sh`, `cloud/setup_worker.sh`, and `cloud/cloud-init.sh` updated accordingly; `cloud/reaper.sh` retained for reference but no longer invoked. The change eliminates the accidental deletion of the permanent Tokyo VPS that the Vultr tag-filter bug (`?tag=` being silently ignored) had been causing.
- **`wjs-voicedrop-creating-motion-book`** — art style usage recorded: `cycle` → **kurzgesagt**.

## [2026-11-09]

### Changed

- **`wjs-voicedrop-creating-motion-book`** — three art style usage assignments recorded (one late on 2026-11-08, two on 2026-11-09):
  - `good-pillow` → **flat2026** (2026-11-08, after the daily docs refresh)
  - `alkali-metals` → **kurzgesagt** (2026-11-09)
  - `ten-years-alone` → **hopper** (2026-11-09) — first production use of the Edward Hopper American Realism style (硬光块面双版本裁切：背光冷青绿／受光暖琥珀，斜光斑缓移；适合孤独克制的金融与人文叙事)
  - The style kit library remains at **31 harvested styles** (no new kits formally added).

## [2026-11-08]

### Changed

- **`wjs-voicedrop-creating-motion-book`** — four art style usage assignments recorded (two late on 2026-11-07, two on 2026-11-08):
  - `bei-jian-qiao` → **picasso_blue** (2026-11-07 18:39 UTC)
  - `hahaha` → **rubberhose** (2026-11-07 20:09 UTC)
  - `map-or-landmark` → **rickmorty** (2026-11-08 09:27 UTC)
  - `atlassian` → **kurzgesagt** (2026-11-08 13:58 UTC)
  - The style kit library remains at **31 harvested styles** (no new kits added).

## [2026-11-07]

### Changed

- **`wjs-voicedrop-creating-motion-book`** — three art style usage assignments recorded from Tokyo VPS production runs:
  - `commanding-heights` → **banknote** (08:23 UTC)
  - `liuxing-zhiban` → **ghibli** (09:50 UTC)
  - `x402` → **banknote** (14:44 UTC)
  - The style kit library remains at **31 harvested styles** (no new kits added today).

