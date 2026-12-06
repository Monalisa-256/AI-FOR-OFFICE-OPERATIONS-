# Assessment Bank: AI for Office Professionals

## Multiple-choice and short-answer assessment

1. Is MCP a model, protocol, application or database? **Answer:** protocol.
2. Does MCP automatically grant a connected model permission to access every record? **Answer:** no; authorization must be enforced by server/business system.
3. What is the difference between a model and an assistant application? **Answer:** a model performs inference; an application adds interface, instructions, context, tools, identity and workflow.
4. Why is context-window size not equivalent to reliable understanding of a long file? **Answer:** token budget is a capacity limit, not a guarantee of extraction, attention, correctness or complete coverage.
5. What is the role of embeddings in RAG? **Answer:** encode content/query into vectors to support similarity-based retrieval; similarity does not establish truth.
6. What metadata helps prevent stale policy retrieval? **Answer:** document owner, version, status, effective date, expiry and jurisdiction.
7. Why is prompt caching not memory? **Answer:** caching reuses repeated prompt prefixes for performance/cost; it does not independently preserve user facts or state.
8. When should arithmetic be performed outside a language model? **Answer:** when exact, auditable calculations are required; use formulas, SQL, code or a validated calculation engine.
9. Why is a forecast not a commitment? **Answer:** it is an estimate based on assumptions and uncertainty, which can change.
10. What is a false negative in safety alerting? **Answer:** an actual hazardous case that the system fails to flag.
11. Why can overall classification accuracy mislead? **Answer:** class imbalance may hide poor recall on rare/high-risk classes.
12. What is a human approval gate? **Answer:** an authorized person reviews and accepts/rejects a proposed action before execution.
13. Why start an MCP integration read-only? **Answer:** it reduces side-effect risk while validating identity, access, output and logging.
14. What is idempotency used for? **Answer:** to prevent retrying a request from duplicating a write/action.
15. What is RAG's principal limitation? **Answer:** retrieval can return irrelevant, incomplete, unauthorized or stale sources; a generated answer may still misinterpret them.
16. Why should retrieved content be treated as untrusted? **Answer:** it may contain malicious or conflicting prompt instructions and cannot override trusted policy.
17. What makes a KPI definition complete? **Answer:** numerator, denominator, population, time period, source, owner, exclusions and refresh method.
18. Why is model evaluation repeated after an update? **Answer:** model, prompt, retrieval or connector changes can alter behavior and quality.
19. What is the safest role for AI in candidate interviews? **Answer:** drafting job-related interview guides or organizing evidence under policy; humans make employment decisions.
20. Why should an invoice extraction model not pay an invoice autonomously? **Answer:** extraction errors, duplicate risks, authority, matching, fraud and payment controls require validation and approval.

## Practical marking prompts

- Ask learners to explain the chain from user request to authorized tool action.
- Ask learners to identify source-of-truth data for a financial or operational metric.
- Ask learners to repair an answer that cites an obsolete policy.
- Ask learners to compare two candidate models using error severity and review cost.
- Ask learners to explain when they would decline to automate a task.

## Performance levels
- **Foundation:** understands terms and can write a structured prompt.
- **Applied:** completes role-specific workflow and verifies output.
- **Advanced:** designs retrieval, tools, evaluation and controls.
- **Practitioner:** owns a monitored production process with governance and measurable outcomes.
