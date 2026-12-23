# Skill authoring — worked examples and patterns

Detail for [anthropic-best-practices.md](anthropic-best-practices.md). Open when writing a description, structuring progressive disclosure, or choosing a workflow/template/examples pattern and a concrete model would help.

## Contents

- Concise vs verbose; degrees of freedom, exemplified
- Description examples
- Progressive disclosure patterns
- Workflows with checklists; feedback loops
- Time-sensitive information; consistent terminology
- Template, examples, and conditional patterns

## Concise vs verbose

Concise (~50 tokens) — assumes the agent knows what PDFs and libraries are:

````markdown
## Extract PDF text

Use pdfplumber for text extraction:

```python
import pdfplumber

with pdfplumber.open("file.pdf") as pdf:
    text = pdf.pages[0].extract_text()
```
````

Verbose (~150 tokens) — do not write this: explaining that PDF means Portable Document Format, that many libraries exist, that pdfplumber is recommended and installed with pip, before reaching the same code.

## Degrees of freedom, exemplified

High freedom (text instructions; many approaches valid, context decides — e.g. code review):

```markdown
## Code review process
1. Analyze the code structure and organization
2. Check for potential bugs or edge cases
3. Suggest improvements for readability and maintainability
4. Verify adherence to project conventions
```

Medium freedom (template/pseudocode with parameters; preferred pattern, some variation):

```python
def generate_report(data, format="markdown", include_charts=True):
    # Process data
    # Generate output in specified format
    # Optionally include visualizations
```

Low freedom (exact script; fragile, consistency-critical, fixed sequence — e.g. a database migration): "Run exactly `python scripts/migrate.py --verify --backup`. Do not modify the command or add additional flags."

Analogy: a narrow bridge with cliffs on both sides gets guardrails and exact instructions; an open field with no hazards gets general direction.

## Description examples

Good — what it does, key terms, and when to use it, in third person. Each line is a separate Skill's description:

```yaml
description: Extract text and tables from PDF files, fill forms, merge documents. Use when working with PDF files or when the user mentions PDFs, forms, or document extraction.
description: Analyze Excel spreadsheets, create pivot tables, generate charts. Use when analyzing Excel files, spreadsheets, tabular data, or .xlsx files.
description: Generate descriptive commit messages by analyzing git diffs. Use when the user asks for help writing commit messages or reviewing staged changes.
```

Avoid vague: `Helps with documents`, `Processes data`, `Does stuff with files`. Avoid first/second person: "I can help you process Excel files", "You can use this to process Excel files" — the description is injected into the system prompt and inconsistent point of view causes discovery problems.

## Progressive disclosure patterns

A basic Skill is just SKILL.md. As it grows, bundle content loaded only when needed:

```
pdf/
├── SKILL.md              # Main instructions (loaded when triggered)
├── FORMS.md              # Form-filling guide (loaded as needed)
├── reference.md          # API reference (loaded as needed)
├── examples.md           # Usage examples (loaded as needed)
└── scripts/
    ├── analyze_form.py   # Utility script (executed, not loaded)
    ├── fill_form.py      # Form filling script
    └── validate.py       # Validation script
```

Pattern 1 — high-level guide with references. SKILL.md carries a quick start (extract text with pdfplumber) and an "Advanced features" list linking FORMS.md, REFERENCE.md, EXAMPLES.md; agents load each only when needed.

Pattern 2 — domain-specific organization, so irrelevant context stays unloaded. A sales-metrics question should not load finance or marketing schemas:

```
bigquery-skill/
├── SKILL.md (overview and navigation)
└── reference/
    ├── finance.md (revenue, billing metrics)
    ├── sales.md (opportunities, pipeline)
    ├── product.md (API usage, features)
    └── marketing.md (campaigns, attribution)
```

SKILL.md lists each dataset with its link, plus quick search: `grep -i "revenue" reference/finance.md` (likewise sales, product).

Pattern 3 — conditional details. Basic content inline, advanced content linked:

```markdown
# DOCX Processing
## Creating documents
Use docx-js for new documents. See [DOCX-JS.md](DOCX-JS.md).
## Editing documents
For simple edits, modify the XML directly.
**For tracked changes**: See [REDLINING.md](REDLINING.md)
**For OOXML details**: See [OOXML.md](OOXML.md)
```

One level deep, good: SKILL.md links advanced.md, reference.md, examples.md directly. Bad: SKILL.md → advanced.md → details.md, where the actual information sits two hops away and agents may only `head -100` the intermediate file.

Reference files over 100 lines start with a table of contents (e.g. "## Contents — Authentication and setup; Core methods; Advanced features; Error handling patterns; Code examples"), so the full scope is visible even on a partial read.

## Workflows with checklists

Research synthesis (no code). Give a copyable checklist, then a section per step saying what to do and what "done" means:

```
Research Progress:
- [ ] Step 1: Read all source documents
- [ ] Step 2: Identify key themes
- [ ] Step 3: Cross-reference claims
- [ ] Step 4: Create structured summary
- [ ] Step 5: Verify citations
```

Step detail: read every document in `sources/` and note its main arguments and evidence; identify recurring themes and where sources agree or disagree; cross-reference each claim against the source material; organize the summary by theme (main claim, supporting evidence, conflicting viewpoints if any); verify every claim references the correct source, returning to step 3 if citations are incomplete.

PDF form filling (with code):

```
Task Progress:
- [ ] Step 1: Analyze the form (run analyze_form.py)
- [ ] Step 2: Create field mapping (edit fields.json)
- [ ] Step 3: Validate mapping (run validate_fields.py)
- [ ] Step 4: Fill the form (run fill_form.py)
- [ ] Step 5: Verify output (run verify_output.py)
```

Each step names its command, input, and output file (`python scripts/analyze_form.py input.pdf` extracts fields to `fields.json`). If verification fails, return to step 2. Clear steps prevent skipping critical validation; the checklist helps both author and agent track progress.

## Feedback loops

Run validator → fix errors → repeat. This pattern greatly improves output quality.

Without code (style guide): draft following STYLE_GUIDE.md; review against a checklist (terminology consistency, standard example format, all required sections); note each issue with its section reference, revise, review again; only proceed when all requirements are met. The "validator" is the guide itself, checked by reading and comparing.

With code (document editing): edit `word/document.xml`; validate immediately with `python ooxml/scripts/validate.py unpacked_dir/`; if it fails, review the error, fix the XML, validate again; only proceed when validation passes; rebuild with `python ooxml/scripts/pack.py unpacked_dir/ output.docx`; test the output.

## Time-sensitive information

Bad: "If you're doing this before August 2025, use the old API. After August 2025, use the new API." It becomes wrong on a date.

Good: a "Current method" section (`api.example.com/v2/messages`) plus a collapsed "Old patterns" section — "Legacy v1 API (deprecated 2025-08): `api.example.com/v1/messages`. This endpoint is no longer supported." Historical context without cluttering the main content.

Consistent terminology, same idea: always "API endpoint", "field", "extract" — not a mix of API endpoint / URL / API route / path, field / box / element / control, extract / pull / get / retrieve.

## Template, examples, and conditional patterns

Template pattern — match strictness to need. Strict (API responses, data formats): "ALWAYS use this exact template structure", then the full skeleton (title, executive summary, key findings with data, numbered recommendations). Flexible: "Here is a sensible default format, but use your best judgment based on the analysis", with the same skeleton in looser form; adjust sections as needed.

Examples pattern — input/output pairs where output quality depends on seeing the style, as in regular prompting. Commit messages:

- Input: Added user authentication with JWT tokens → `feat(auth): implement JWT-based authentication` plus a body line "Add login endpoint and token validation middleware".
- Input: Fixed bug where dates displayed incorrectly in reports → `fix(reports): correct date formatting in timezone conversion` plus a body line "Use UTC timestamps consistently across report generation".
- Input: Updated dependencies and refactored error handling → `chore: update dependencies and refactor error handling` with bullets for each change ("Upgrade lodash to 4.17.21", "Standardize error response format across endpoints").

Close with the rule the examples show: type(scope): brief description, then detailed explanation.

Conditional workflow — branch at decision points: "Creating new content? → Creation workflow (use docx-js, build from scratch, export to .docx). Editing existing content? → Editing workflow (unpack, modify XML directly, validate after each change, repack)." If workflows grow large, push them into separate files and tell the agent which to read for the task at hand.
