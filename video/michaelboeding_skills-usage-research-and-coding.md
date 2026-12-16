# michaelboeding/skills — usage: research and coding skills

Detail for `michaelboeding_skills/README.md`. Open for the full intake, deliverables, caveats, and example prompts of the research and coding skills. Paths below are relative to `michaelboeding_skills/`.

## search-trend-product-scout

Turn category search trends and customer problems into ranked product ideas and illustrated reports.

```text
Use search-trend-product-scout and ask me about the category, market, and product constraints.
Research hunting accessories for U.S. customers in the $25-$150 range.
Compare the same seasons across years, investigate recurring customer problems,
and rank differentiated product ideas I could prototype.
Create a PDF with trend charts, competing products, evidence, and next tests.
```

It asks about category/subcategory, customer, region/language, product type, price, manufacturing capabilities, budget, and research period, reusing information already provided. It uses multiple years for seasonal context and complete comparable periods for momentum when available. Hunting examples are query seeds, not claims about current trends.

It combines Google Trends data with optional keyword-volume estimates, reviews, customer discussions, and current products. Rankings consider search signal, problem strength, differentiation, build feasibility, and commercial fit, with confidence and unknowns shown explicitly. Ideas include a smallest useful validation experiment and a reason to reject or revisit the concept.

Default deliverables: illustrated PDF, editable Markdown, ranked opportunity CSV, source log, raw trend exports, and analysis JSON. Charts use measured data; the report identifies assumptions, sparse signals, access gaps, and proposed concepts. Optional follow-up can pass a chosen mechanism and target markets to expired-patent-scout.

Google Trends Explore and CSV exports provide a path when official API access is unavailable; verify access at run time. The API currently requires alpha access. Trends indices measure relative search interest rather than exact search counts or sales, and independently normalized exports cannot be compared as though they share one scale. Without trend data, the result is labeled a preliminary qualitative scan.

The Python 3.9+ standard-library CSV helper handles regular monthly, weekly, and daily Explore exports. It excludes partial intervals, preserves missing/censored values, compares prior-year periods, reports descriptive seasonality, and suppresses growth from very small baselines. It does not retrieve data or rank products. Synthetic tests: `PYTHONDONTWRITEBYTECODE=1 python3 skills/search-trend-product-scout/scripts/test_analyze_trends.py`

A quick live pilot on October 1, 2026 researched U.S. trail-camera power accessories: it retrieved Google Trends data, analyzed 260 complete weeks, withheld a sparse growth metric, screened existing products, and produced three ranked records with nine sources and a five-page PDF whose pages were visually inspected. The run also led to explicit guidance for exported weeks that overlap the selected date boundaries. This narrow pilot verifies the workflow for that case; specific product demand, economics, and reliability remain unvalidated. See `skills/search-trend-product-scout/SKILL.md` for intake and `skills/search-trend-product-scout/references/trend-research.md` for formats, methods, and official sources.

## expired-patent-scout

Find engineering ideas and product opportunities in recently expired patents.

```text
Use expired-patent-scout and ask me which brands, products, or technology areas to research.
Find recently expired patents related to portable outdoor cooking products.
Focus on U.S. manufacturing and sales, and expirations in the last 24 months.
Create a PDF with patent figures, useful mechanisms, product concepts, and remaining risks.
```

It asks for target brands/products/problems, countries of manufacture/import/sale/use, and the desired expiration window. It uses a stated 24-month lookback when that preference is omitted and can add a separate upcoming-expiration list when requested. Price point, manufacturing capability, and utility versus design interests refine the ranking.

It expands brand and assignee names, searches mechanisms and classifications, verifies territory-specific status against official records, and reviews granted claims and related active/pending rights. Natural term expirations, fee lapses with restoration uncertainty, upcoming expirations, and unverified/background records stay separate. A source label or old filing date alone cannot qualify a lead.

Default deliverable: an illustrated PDF with sourced patent figures, full opportunity analysis, status/date evidence, family and related-right notes, product concepts, and technical/legal follow-up questions, accompanied by editable Markdown, a candidate ledger, search log, and source evidence. The output is a research shortlist, not freedom-to-operate clearance or permission to copy an entire branded product.

The agent uses live patent research and available PDF tools. Some official records may require an account; access gaps are disclosed. The standard-library Python validator checks record consistency, dates, references, and shortlist prerequisites; it does not determine legal status or calculate patent terms. Synthetic tests: `PYTHONDONTWRITEBYTECODE=1 python3 skills/expired-patent-scout/scripts/test_validate_candidates.py`. No live portfolio research or PDF export is performed by the validator; a real target-specific run is needed to validate the complete research workflow. See `skills/expired-patent-scout/SKILL.md` for intake and evidence requirements.

## style-guide

Triggers: "style guide", "generate style guide for this project", "analyze codebase conventions". It detects the language/project type, spawns 5 specialized analyzers in parallel (structure, naming, patterns, testing, frontend if applicable), synthesizes the findings, and saves to `.claude/codebase-style.md`. Output is a structured guide with real examples, referenceable by other skills (feature-council, debug-council). Run once per codebase; update when patterns change.

## ios-to-android, android-to-ios, react-to-ios

ios-to-android triggers: "ios to android: implement this feature for Android", "convert this Swift code to Kotlin", "port UserProfile from iOS to Android". It analyzes the iOS code (behavior, data structures, logic), checks Android context and existing patterns/style-guide, creates an implementation plan mapping iOS components to Android equivalents, and implements idiomatically in Kotlin/Compose, not as a literal translation. Key principle: same behavior and data shapes, idiomatic for each platform. android-to-ios works the same in reverse ("android to ios: implement this feature for iOS", "convert this Kotlin code to Swift", "port UserProfile from Android to iOS"). react-to-ios uses React/React Native code as the source of truth for behavior, components, state, and logic, then implements the equivalent native iOS/Swift feature idiomatically, matching the target codebase's patterns.

## mobile-parity-check

Compare both apps' UI and UX using isolated audit branches, an iOS Simulator and Android Emulator, and matching synthetic data.

```text
Use mobile-parity-check to compare /path/to/ios-app and /path/to/android-app.
iOS origin/main is the design reference; compare Android origin/develop.
Audit all screens, navigation, interaction states, and accessibility.
Generate a PDF with paired screenshots and full UI/UX analysis for the developers.
```

It also supports Android as the reference or a bidirectional comparison when design authority is unresolved. It pins both revisions, creates worktrees, uses repeatable fixtures, and compares layout, typography, copy, navigation, forms, loading/error states, responsive behavior, and accessibility; native platform conventions are assessed by usability and intent.

Outputs a self-contained PDF with embedded paired screenshots, full UI/UX analysis, reproducible findings, severity, code locations, suggested fixes, retest criteria, and complete coverage, with Markdown source and structured JSON alongside. Every PDF page is rendered and visually checked before delivery; blocked or untested states remain visible. Fixture/build checks support the audit; broader backend audits and feature implementation are separate work. Reports are prepared for handoff and are not sent automatically.

Report package: `report.pdf` (primary deliverable), `report.md` (editable source with the same analysis and evidence captions), `findings.json` and `coverage.json` (stable issue/checkpoint IDs, execution outcomes, evidence references), plus `run.json`, fixtures, patches, and raw evidence to reproduce the audit.

The setup helper uses Python 3.9+ and Git. Simulator runs require macOS/Xcode, an Android SDK/emulator, and an available UI driver or the projects' UI test frameworks. See `skills/mobile-parity-check/SKILL.md`. This is an agent-driven workflow: the bundled `prepare_run.py` helper creates the isolated Git worktrees and run manifest; fixture integration, simulator interaction, and PDF generation are adapted to each app pair using available tools. Verify those stages with a real app pair before relying on a complete audit; missing tooling or unexecuted checks must be reported as blocked or untested. Helper integration tests use disposable repositories and cover dry runs, pinned revisions, preservation of staged/unstaged/untracked changes and SSH remotes, invalid refs, branch/output collisions, and partial setup failures. Run from the repository root: `PYTHONDONTWRITEBYTECODE=1 python3 skills/mobile-parity-check/scripts/test_prepare_run.py`

## add-to-xcode

Automatically registers newly created source files with Xcode projects. Creating e.g. a new `ProfileViewModel.swift` in the ViewModels folder makes the agent run `add_to_xcode.rb` to register it with the `.xcodeproj`, so the file appears in the Xcode navigator and compiles with the target. Manual use: `ruby ${CLAUDE_PLUGIN_ROOT}/skills/add-to-xcode/scripts/add_to_xcode.rb Sources/MyNewFile.swift`. Supported files: `.swift`, `.m`, `.mm`, `.c`, `.cpp`, `.h`. Requires `gem install xcodeproj`.

## sidequest

Spawn a new Claude Code session in a separate terminal for a different task: `/sidequest "Add a settings page with dark mode toggle"`, `/sidequest "Set up the database schema" --no-context`, or bare `/sidequest` for an interactive prompt. Claude asks whether to include a summary of the current chat, opens a new Terminal/iTerm tab, and starts Claude with the sidequest task (and optional context) while you continue in the original session. Use when deep in a task and needing to branch off without losing your place. macOS only (uses osascript for terminal control).

## debug-council

Research-aligned self-consistency for debugging (pure Wang et al., 2022); each agent explores and debugs independently with no shared context. Triggers: "debug council: fix this bug in my function", "debug council of 5: important production issue", "debug council of 10: critical bug, need maximum confidence". The raw user prompt goes to all debug agents with no pre-processing; each independently explores the codebase and uses ultrathink to find the root cause; solutions are grouped by core fix; majority voting selects the most common answer; confidence comes from the voting distribution (5/7 agree = HIGH). Slower than shared-context approaches because each agent explores independently; use for critical bugs where accuracy matters more than speed.

## feature-council

Multi-agent feature implementation: each agent builds the feature independently, then the best parts are synthesized. Triggers: "feature council: implement user authentication with OAuth", "feature council of 5: add caching layer to the API", "feature council of 10: complex payment integration". The raw prompt goes to all agents; each independently explores and implements the complete feature; implementations are compared across multiple dimensions; synthesis combines the best elements; an implementation plan with exact files and order is created and executed step by step. Output shows what each agent contributed, the implementation plan with file order, and the synthesis breakdown (which agent provided what).

## parallel-builder

Divide-and-conquer implementation from specs, PRDs, or plans. Triggers: "parallel-builder from docs/auth-prd.md", "parallel-builder: full CRUD API for blog with posts, comments, users", "parallel-builder something like src/features/users but for products". It analyzes the plan for independent work units and dependencies, defines shared contracts (types/interfaces all agents must use), shows an execution plan for user confirmation of task breakdown and waves, executes in waves with parallel agents, then integrates: merge all pieces, resolve conflicts, verify.

Versus feature-council: each agent builds a different piece (not the same feature), the focus is speed via parallelization (not diversity of approaches), agents respect file ownership with no overlaps, and results are integrated (not synthesized). It shines on multi-file specs (types + services + routes + UI), CRUD APIs (each resource in separate files), microservices (independent service files), and plugin/module systems. It falls back to sequential when multiple tasks modify the same file, and is still useful for organized task breakdown. Output shows wave execution progress, files created per agent, integration results, verification status, and estimated vs actual speedup.

## model-council

Get consensus from multiple AI models (Claude, GPT, Gemini, Grok): "model council: review this architecture decision", "model council with claude, gpt-4o: is this code secure?", "model council all: critical decision, need all perspectives".
