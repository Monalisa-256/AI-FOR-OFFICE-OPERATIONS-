# Student Workbook: Applied AI for Office Professionals

## How to use this workbook
Work in a sandbox or use the fictional datasets in `examples/datasets/`. Do not upload workplace information unless your organization has approved the tool and data handling. For every exercise, state the task, source, prompt, output, checks, corrections and lesson learned.

## Activity A — Identify a good AI task
Choose a recurring task. Record: current steps, volume, time, error cost, data source, owner, approval, possible model class and a manual fallback. Explain why AI is appropriate or not appropriate.

## Activity B — Write a professional prompt
Use this structure:

```text
Role:
Task:
Purpose / audience:
Source material:
Definitions:
Constraints:
Output format:
How to handle missing facts:
Validation required:
Human approval:
```

Run the prompt, then run a second prompt asking the model to critique its own output against the source. Compare that critique with your own independent review.

## Activity C — Handle long context
Prepare a context pack for a monthly management report. Include period, metric dictionary, source file IDs, data owner, last refresh, assumptions, thresholds, approved template and unresolved items. Remove unrelated emails and obsolete policy copies. Explain what you would retrieve only when needed.

## Activity D — RAG design
Create a knowledge set with documents in multiple versions. Add metadata for title, owner, version, status, effective date and access group. Write questions that require an answer, a clarification or abstention. Evaluate retrieval and citation quality separately.

## Activity E — MCP threat model
Choose one read-only operation. Draw host-client-server architecture. Define tool name, input schema, user identity, authorization check, data fields returned, logs, limits, timeout behavior and revocation path. Add a prompt-injection test from a retrieved note.

## Activity F — Industry capstone
Select a profession from `docs/industries/`. Complete the AI Use-Case Design Canvas. Use its industry prompt pack and build a synthetic demonstration. Include at least 15 test cases, one no-answer case, two edge cases and one adversarial case.

## Reflection template
- What did the AI do well?
- What did it get wrong or omit?
- Which errors would be consequential?
- What source or tool should replace free-form generation?
- What must be approved by a person?
- How would you measure improvement?
- What evidence would make you stop the pilot?
