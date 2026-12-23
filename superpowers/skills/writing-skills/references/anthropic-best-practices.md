# Skill authoring best practices

Anthropic's official guidance on writing Skills agents can discover and use successfully. Good Skills are concise, well-structured, and tested with real usage. Conceptual background: [Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview). Worked examples, the evaluation loop in full, and executable-code detail live in the detail files at the end; open them when the summary here is not enough to act on.

## Core principles

### Concise is key

The [context window](https://platform.claude.com/docs/en/build-with-claude/context-windows) is a public good, shared with the system prompt, conversation history, other Skills' metadata, and the actual request. Only metadata (name and description) from all Skills is pre-loaded at startup; agents read SKILL.md only when the Skill becomes relevant and additional files only as needed. But once SKILL.md loads, every token competes with conversation history and other context, so conciseness there still matters.

Default assumption: agents are already very smart. Only add context agents don't already have. Challenge each piece: does the agent really need this explanation? Can I assume the agent knows this? Does this paragraph justify its token cost? A concise instruction gives the tool and the code (`pdfplumber`, ~50 tokens) and assumes the agent knows what PDFs and libraries are; it does not spend ~150 tokens explaining the format and that libraries exist.

### Set appropriate degrees of freedom

Match specificity to the task's fragility and variability:

- **High freedom** — text-based instructions and heuristics. Use when multiple approaches are valid and decisions depend on context (e.g. a code review process: analyze structure, check bugs and edge cases, suggest readability improvements, verify project conventions).
- **Medium freedom** — pseudocode or scripts with parameters. Use when a preferred pattern exists, some variation is acceptable, and configuration affects behavior (e.g. a report template with format/include-charts options to customize).
- **Low freedom** — specific scripts, few or no parameters. Use when operations are fragile and error-prone, consistency is critical, or a specific sequence must be followed (e.g. "Run exactly `python scripts/migrate.py --verify --backup`. Do not modify the command or add additional flags.")

A narrow bridge with cliffs on both sides gets guardrails and exact instructions; an open field with no hazards gets general direction and trust in the agent to find the route.

### Test with all models you plan to use

Skills are additions to models, so effectiveness depends on the underlying model. For Haiku (fast, economical): does the Skill provide enough guidance? For Sonnet (balanced): is it clear and efficient? For Opus (powerful reasoning): does it avoid over-explaining? What works for Opus may need more detail for Haiku; aim for instructions that work across all of them.

## Skill structure

SKILL.md frontmatter requires two fields: `name`, the human-readable name of the Skill (64 characters maximum), and `description`, a one-line description of what the Skill does and when to use it (1024 characters maximum). Complete structure details: [Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview#skill-structure).

### Naming conventions

Use consistent naming patterns so Skills are easy to reference and discuss. Gerund form (verb + -ing) is recommended because it describes the activity provided: "Processing PDFs", "Analyzing spreadsheets", "Managing databases", "Testing code", "Writing documentation". Noun phrases ("PDF Processing") and action forms ("Process PDFs") are acceptable alternatives. Avoid vague names ("Helper", "Utils", "Tools"), overly generic ones ("Documents", "Data", "Files"), and inconsistent patterns within a collection. Consistent naming makes Skills easier to reference in documentation, understand at a glance, organize and search, and maintain as a cohesive library.

### Writing effective descriptions

The `description` enables discovery and must include both what the Skill does and when to use it, with specific key terms and triggers. Each Skill has exactly one description, and it is critical for selection: agents use it to choose the right Skill from potentially 100+ available, while the rest of SKILL.md provides implementation details.

Always write in third person — the description is injected into the system prompt and inconsistent point of view causes discovery problems. Good: "Processes Excel files and generates reports". Avoid: "I can help you process Excel files", "You can use this to process Excel files", and vague descriptions like "Helps with documents" or "Processes data".

### Progressive disclosure

SKILL.md is an overview pointing to detailed materials as needed, like a table of contents in an onboarding guide ([how Skills work](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview#how-skills-work)). Keep the SKILL.md body under 500 lines; split content into separate files when approaching that limit. A basic Skill is just SKILL.md; as it grows, bundle reference files and scripts that load only when needed — scripts are executed, not loaded into context.

Three patterns (worked examples in the detail file):

1. **High-level guide with references** — quick start inline, advanced features as links (form filling → FORMS.md, API → REFERENCE.md, patterns → EXAMPLES.md), each loaded only when needed.
2. **Domain-specific organization** — one reference file per domain (`reference/finance.md`, `sales.md`, `product.md`, `marketing.md`), listed in SKILL.md with a grep quick-search, so a sales question never loads finance schemas.
3. **Conditional details** — basic content inline, advanced content linked (simple XML edits inline; tracked changes → REDLINING.md, OOXML details → OOXML.md).

Keep references one level deep from SKILL.md. Agents may partially read files referenced from other referenced files (e.g. `head -100` previews), producing incomplete information; every reference file should link directly from SKILL.md. For reference files longer than 100 lines, put a table of contents at the top so the full scope is visible even on a partial read.

## Workflows and feedback loops

Break complex operations into clear, sequential steps. For particularly complex workflows, give a checklist the agent can copy into its response and check off as it progresses — it works for analysis without code (research synthesis: read sources → identify themes → cross-reference claims → structured summary → verify citations) and for code workflows (PDF form filling: analyze form → create field mapping → validate mapping → fill form → verify output, returning to the mapping step if verification fails). Each step names what to run, what it produces, and what done means. Clear steps prevent skipping critical validation.

Implement feedback loops: run validator → fix errors → repeat. This pattern greatly improves output quality. Without code, the validator can be a reference document checked by reading and comparing (draft against STYLE_GUIDE.md, review terminology/format/required sections, note each issue with its section, revise, re-review, proceed only when all requirements are met). With code, validate immediately after each change and only proceed when validation passes, then rebuild and test the output.

## Content guidelines

Avoid time-sensitive information that will become outdated ("before August 2025 use the old API, after use the new API"). Instead give the current method as the main content and put the legacy method in a collapsed "Old patterns" section with its deprecation date, so history does not clutter the present.

Use consistent terminology throughout: choose one term ("API endpoint", "field", "extract") and do not mix synonyms ("URL"/"API route"/"path", "box"/"element"/"control", "pull"/"get"/"retrieve"). Consistency helps agents understand and follow instructions.

## Common patterns

- **Template pattern** — provide templates for output format, strictness matched to need. Strict requirements (API responses, data formats): "ALWAYS use this exact template structure" with the full skeleton. Flexible guidance: "Here is a sensible default format, but use your best judgment", adjusted as the analysis requires.
- **Examples pattern** — where output quality depends on seeing examples, provide input/output pairs as in regular prompting (commit messages: input describing the change, output in `type(scope): description` form with a detailed body), then state the style rule the examples show. Examples convey desired style and detail better than descriptions alone.
- **Conditional workflow pattern** — guide agents through decision points ("Creating new content? → creation workflow. Editing existing content? → editing workflow, validate after each change"), with each branch's steps spelled out. If workflows grow large or complicated, push them into separate files and tell the agent which to read for the task at hand.

## Evaluation and iteration

Create evaluations before writing extensive documentation, so the Skill solves real problems rather than documenting imagined ones: run representative tasks without a Skill and document specific failures; build three scenarios testing those gaps; measure the baseline without the Skill; write minimal instructions that address the gaps and pass the evaluations; iterate by re-running evaluations against the baseline. Anthropic's guidance provides no built-in evaluation runner — build your own; evaluations are the source of truth for effectiveness.

Develop iteratively with the agent itself: one instance (Agent A) helps create and refine the Skill, a fresh instance (Agent B) tests it in real tasks. Complete a task without a Skill first and notice what context you repeatedly provide (table names, field definitions, "always exclude test accounts"); ask A to capture that pattern as a Skill; review for conciseness and information architecture; test with B; return to A with specific observed failures ("it forgot to filter by date for Q4") and refine — making rules more prominent or stronger ("MUST filter") where B missed them. Share with teammates and incorporate their feedback: does it activate when expected, are instructions clear, what is missing?

Observe how agents navigate the Skill: unexpected exploration paths suggest the structure is not intuitive; missed references mean links need to be more explicit; a file read repeatedly may belong in SKILL.md; a bundled file never accessed may be unnecessary or poorly signaled. The `name` and `description` are particularly critical, since agents use them to decide whether to trigger the Skill at all.

## Anti-patterns to avoid

- **Windows-style paths**: always use forward slashes, even on Windows (`scripts/helper.py`, `reference/guide.md`, never `scripts\helper.py`). Unix-style paths work across all platforms; backslashes cause errors on Unix systems.
- **Too many options**: don't present multiple approaches unless necessary. Provide a default with an escape hatch — "Use pdfplumber for text extraction. For scanned PDFs requiring OCR, use pdf2image with pytesseract instead" — not a list of five libraries to choose from.

## Advanced: Skills with executable code

Skip this section for markdown-only Skills.

- **Solve, don't punt**: scripts handle error conditions explicitly (create the file if missing, fall back on permission errors) rather than failing and leaving the agent to figure it out. Justify every configuration value; no "voodoo constants" — `REQUEST_TIMEOUT = 30` with a comment explaining the choice, never `TIMEOUT = 47`.
- **Provide utility scripts**: even if the agent could write them, pre-made scripts are more reliable, save tokens and time, and ensure consistency. State clearly whether the agent should execute a script (most common, preferred) or read it as reference for complex logic, and document each script's command and output format.
- **Use visual analysis**: when inputs can be rendered as images, convert and have the agent analyze them (e.g. render PDF pages to identify form fields visually).
- **Create verifiable intermediate outputs**: for batch, destructive, complex, or high-stakes work, use plan-validate-execute — create a plan file (e.g. `changes.json`), validate it with a script, then execute and verify. Errors are caught before changes apply, checks are machine-verifiable, planning is reversible, and debugging is specific. Make validation errors verbose, naming the available alternatives.
- **Package dependencies**: claude.ai can install from npm/PyPI and pull from GitHub; the Anthropic API has no network access and no runtime installation. List required packages in SKILL.md, verify them against the [code execution tool documentation](https://platform.claude.com/docs/en/agents-and-tools/tool-use/code-execution-tool), and never assume a package is installed — say "Install required package: `pip install pypdf`", then show the code.
- **Runtime environment**: metadata is pre-loaded, files are read on demand, scripts execute without their contents entering context (only output consumes tokens), and large reference files cost nothing until read. Name files descriptively (`form_validation_rules.md`, not `doc2.md`), organize by domain, bundle comprehensive resources freely, prefer scripts for deterministic operations, and test file-access patterns with real requests.
- **MCP tool references**: use fully qualified names, `ServerName:tool_name` (e.g. `BigQuery:bigquery_schema`, `GitHub:create_issue`); without the server prefix, agents may fail to locate the tool, especially with multiple MCP servers.

## Checklist for effective Skills

Before sharing a Skill, verify:

Core quality:

- [ ] Description is specific, includes key terms, and says both what the Skill does and when to use it
- [ ] SKILL.md body is under 500 lines; additional details are in separate files
- [ ] No time-sensitive information (or it sits in an "old patterns" section)
- [ ] Consistent terminology throughout; examples concrete, not abstract
- [ ] File references one level deep; progressive disclosure used appropriately
- [ ] Workflows have clear steps

Code and scripts:

- [ ] Scripts solve problems rather than punt to the agent; error handling explicit and helpful
- [ ] No "voodoo constants" — all values justified
- [ ] Required packages listed and verified as available; scripts clearly documented
- [ ] No Windows-style paths; validation/verification steps for critical operations
- [ ] Feedback loops included for quality-critical tasks

Testing:

- [ ] At least three evaluations created
- [ ] Tested with Haiku, Sonnet, and Opus, and with real usage scenarios
- [ ] Team feedback incorporated (if applicable)

Next steps: [Get started with Agent Skills](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/quickstart), [Use Skills in Claude Code](https://code.claude.com/docs/en/skills), [Use Skills with the API](https://platform.claude.com/docs/en/build-with-claude/skills-guide).

## Detail Files

- `~/workspace/custom-skills/superpowers/skills/writing-skills/references/anthropic-best-practices-examples.md` — worked examples behind the summaries above: concise-vs-verbose, degrees of freedom, good and bad descriptions, the three progressive-disclosure patterns with directory trees, checklist workflows (research synthesis, PDF form filling), feedback loops, time-sensitive and terminology examples, and the template/examples/conditional patterns. Open with `muse.read` when drafting a description or structure, or when a concrete model would settle a pattern choice.
- `~/workspace/custom-skills/superpowers/skills/writing-skills/references/anthropic-best-practices-evaluation.md` — evaluation-driven development in full: the five steps, the evaluation JSON structure, the Agent A / Agent B create-test-iterate loop for new and existing Skills, team feedback, and observing navigation. Open with `muse.read` when building evaluations or iterating on a Skill from observed agent behavior.
- `~/workspace/custom-skills/superpowers/skills/writing-skills/references/anthropic-best-practices-advanced.md` — executable-code detail: solve-don't-punt code, justified constants, utility-script documentation and output formats, visual analysis, plan-validate-execute, package-dependency limits per platform, runtime/filesystem behavior, and MCP tool naming. Open with `muse.read` when a Skill bundles scripts, packages, or MCP tools.
