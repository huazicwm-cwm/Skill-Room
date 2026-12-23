# Skill authoring — evaluation and iteration

Detail for [anthropic-best-practices.md](anthropic-best-practices.md). Open when building evaluations for a Skill or running the create/test/iterate loop with fresh agent instances.

## Build evaluations first

Create evaluations before writing extensive documentation, so the Skill solves real problems rather than documenting imagined ones.

1. Identify gaps: run the agent on representative tasks without a Skill; document specific failures or missing context.
2. Create evaluations: build three scenarios that test these gaps.
3. Establish baseline: measure performance without the Skill.
4. Write minimal instructions: just enough to address the gaps and pass the evaluations.
5. Iterate: execute evaluations, compare against baseline, refine.

Evaluation structure:

```json
{
  "skills": ["pdf-processing"],
  "query": "Extract all text from this PDF file and save it to output.txt",
  "files": ["test-files/document.pdf"],
  "expected_behavior": [
    "Successfully reads the PDF file using an appropriate PDF processing library or command-line tool",
    "Extracts text content from all pages in the document without missing any pages",
    "Saves the extracted text to a file named output.txt in a clear, readable format"
  ]
}
```

Anthropic's guidance provides no built-in way to run these evaluations; build your own system. Evaluations are the source of truth for measuring Skill effectiveness.

## Develop iteratively with the agent

Work with one instance ("Agent A") to create a Skill other instances ("Agent B") will use. The models understand both how to write effective agent instructions and what information agents need.

Creating a new Skill:

1. Complete a task without a Skill, with Agent A and normal prompting. Notice what context you repeatedly provide — procedural knowledge, preferences, specifics.
2. Identify the reusable pattern. Example: a BigQuery analysis where you kept supplying table names, field definitions, filtering rules ("always exclude test accounts"), and common query patterns.
3. Ask Agent A to create a Skill capturing that pattern: table schemas, naming conventions, the test-account rule. Modern agents understand the Skill format natively; no special system prompt or "writing skills" skill is needed — just ask, and it generates properly structured SKILL.md with frontmatter.
4. Review for conciseness. Check for unnecessary explanations: "Remove the explanation about what win rate means — the agent already knows that."
5. Improve information architecture: "Organize this so the table schema is in a separate reference file. We might add more tables later."
6. Test on similar tasks with Agent B, a fresh instance with the Skill loaded. Observe whether it finds the right information, applies rules correctly, and handles the task.
7. Iterate based on observation. If B struggles or misses something, return to A with specifics: "When the agent used this Skill, it forgot to filter by date for Q4. Should we add a section about date filtering patterns?"

Iterating on an existing Skill — same division: A is the expert who helps refine, B uses the Skill in real work, you observe B's behavior.

1. Use the Skill in real workflows with B, not test scenarios.
2. Observe struggles, successes, unexpected choices. Example: asked for a regional sales report, B wrote the query but forgot to filter out test accounts, though the Skill mentions the rule.
3. Return to A with the current SKILL.md and the observation: "I noticed Agent B forgot to filter test accounts. The Skill mentions filtering, but maybe it's not prominent enough?"
4. Review A's suggestions — reorganize to make rules more prominent, use stronger language ("MUST filter" instead of "always filter"), restructure the workflow.
5. Apply and test again with B on similar requests.
6. Repeat based on usage. This observe-refine-test cycle is what improves Skills.

Gathering team feedback: share Skills with teammates and observe their usage. Does the Skill activate when expected? Are instructions clear? What's missing? Incorporate feedback to address blind spots in your own usage.

Why this works: Agent A understands agent needs, you provide domain expertise, Agent B reveals gaps through real usage, and iterative refinement improves Skills based on observed behavior rather than assumptions.

## Observe how agents navigate Skills

- Unexpected exploration paths: files read in an unanticipated order may mean the structure is not as intuitive as intended.
- Missed connections: references to important files not followed — links may need to be more explicit or prominent.
- Overreliance on certain sections: a file read repeatedly may belong in the main SKILL.md.
- Ignored content: a bundled file never accessed may be unnecessary or poorly signaled in the main instructions.

The `name` and `description` in the metadata are particularly critical: agents use them to decide whether to trigger the Skill. Make sure they clearly describe what the Skill does and when to use it.
