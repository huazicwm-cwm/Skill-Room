# Skill authoring — executable code, runtime, and tools

Detail for [anthropic-best-practices.md](anthropic-best-practices.md). Open when a Skill bundles scripts, depends on packages or MCP tools, or needs the runtime/filesystem details. Markdown-only Skills can skip this file.

## Contents

- Solve, don't punt; provide utility scripts; use visual analysis
- Create verifiable intermediate outputs
- Package dependencies; runtime environment; MCP tool references

## Solve, don't punt

Scripts handle error conditions rather than punting to the agent.

Good — handle explicitly:

```python
def process_file(path):
    """Process a file, creating it if it doesn't exist."""
    try:
        with open(path) as f:
            return f.read()
    except FileNotFoundError:
        # Create file with default content instead of failing
        print(f"File {path} not found, creating default")
        with open(path, 'w') as f:
            f.write('')
        return ''
    except PermissionError:
        # Provide alternative instead of failing
        print(f"Cannot access {path}, using default")
        return ''
```

Bad — punt: `return open(path).read()` with a comment to let the agent figure it out.

Justify every configuration value; avoid "voodoo constants" (Ousterhout's law). If you don't know the right value, the agent cannot determine it either.

```python
# HTTP requests typically complete within 30 seconds
# Longer timeout accounts for slow connections
REQUEST_TIMEOUT = 30

# Three retries balances reliability vs speed
# Most intermittent failures resolve by the second retry
MAX_RETRIES = 3
```

Not `TIMEOUT = 47  # Why 47?` and `RETRIES = 5  # Why 5?`.

## Provide utility scripts

Even if the agent could write the script, pre-made scripts are more reliable than generated code, save tokens (code need not enter context), save time, and ensure consistency. A script can be executed without loading its contents into context; only its output consumes tokens.

Make the intent explicit in instructions:

- Execute the script (most common): "Run `analyze_form.py` to extract fields."
- Read it as reference (complex logic): "See `analyze_form.py` for the field extraction algorithm."

Execution is preferred: more reliable and efficient. Document each script with its command and output format:

````markdown
**analyze_form.py**: Extract all form fields from PDF
```bash
python scripts/analyze_form.py input.pdf > fields.json
```
Output format:
```json
{"field_name": {"type": "text", "x": 100, "y": 200},
 "signature": {"type": "sig", "x": 150, "y": 500}}
```

**validate_boxes.py**: Check for overlapping bounding boxes
```bash
python scripts/validate_boxes.py fields.json
# Returns: "OK" or lists conflicts
```

**fill_form.py**: Apply field values to PDF
```bash
python scripts/fill_form.py input.pdf fields.json output.pdf
```
````

## Use visual analysis

When inputs can be rendered as images, have the agent analyze them: convert the PDF to images (`python scripts/pdf_to_images.py form.pdf` — you write that script), analyze each page image to identify form fields, use vision to understand layout and structure.

## Create verifiable intermediate outputs

The plan-validate-execute pattern catches errors early in complex, open-ended tasks: create a plan in a structured format, validate it with a script, then execute.

Example: updating 50 form fields from a spreadsheet, where the agent might reference non-existent fields, create conflicting values, or miss required fields. Create `changes.json`, validate it, then apply: analyze → create plan file → validate plan → execute → verify.

Why it works: catches errors before changes are applied; scripts provide objective, machine-verifiable checks; the plan can be revised without touching originals; validation errors point at specific problems. Use it for batch operations, destructive changes, complex validation rules, and high-stakes operations.

Make validation scripts verbose with specific errors: "Field 'signature_date' not found. Available fields: customer_name, order_total, signature_date_signed" — that helps the agent fix the issue.

## Package dependencies

Platform limits differ: claude.ai can install packages from npm and PyPI and pull from GitHub repositories; the Anthropic API has no network access and no runtime package installation. List required packages in SKILL.md and verify availability in the [code execution tool documentation](https://platform.claude.com/docs/en/agents-and-tools/tool-use/code-execution-tool).

Never assume tools are installed. Bad: "Use the pdf library to process the file." Good: "Install required package: `pip install pypdf`. Then use it: `from pypdf import PdfReader`."

## Runtime environment

Skills run in a code execution environment with filesystem access, bash commands, and code execution. Conceptual background: [Skills overview — architecture](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview#the-skills-architecture).

How agents access Skills:

1. Metadata pre-loaded: at startup, the name and description from all Skills' YAML frontmatter load into the system prompt.
2. Files read on-demand: agents use file-reading tools to access SKILL.md and other files when needed.
3. Scripts executed efficiently: utility scripts run via bash without loading their full contents into context; only output consumes tokens.
4. No context penalty for large files: reference files, data, and documentation consume nothing until read.

Authoring consequences:

- File paths matter: agents navigate the skill directory like a filesystem. Forward slashes (`reference/guide.md`), not backslashes.
- Name files descriptively: `form_validation_rules.md`, not `doc2.md`.
- Organise directories by domain or feature: `reference/finance.md`, `reference/sales.md` — not `docs/file1.md`, `docs/file2.md`.
- Bundle comprehensive resources: complete API docs, extensive examples, large datasets; no context penalty until accessed.
- Prefer scripts for deterministic operations: write `validate_form.py` rather than asking the agent to generate validation code.
- Test file access patterns with real requests to verify the agent can navigate the structure.

This filesystem model is what enables progressive disclosure: for a revenue question the agent reads SKILL.md, follows the reference to `reference/finance.md`, and reads just that file; the sales and product files stay on the filesystem consuming zero tokens.

## MCP tool references

Use fully qualified tool names, `ServerName:tool_name`, to avoid "tool not found" errors — especially with multiple MCP servers available:

```markdown
Use the BigQuery:bigquery_schema tool to retrieve table schemas.
Use the GitHub:create_issue tool to create issues.
```

`BigQuery` and `GitHub` are the MCP server names; `bigquery_schema` and `create_issue` are the tool names within those servers. Without the server prefix, agents may fail to locate the tool.
