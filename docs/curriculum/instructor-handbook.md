# Instructor Handbook: Teaching Applied AI for the Office

## Course purpose
Teach working professionals to improve a real office process with AI while understanding model limits, context, data, integration, controls and measurement. The course is not a tour of buttons. Learners must be able to explain why they selected a tool, what evidence supports its output and where human approval remains necessary.

## Recommended delivery
A 30-hour course over 10 sessions (3 hours each), adaptable for a shorter workshop. Use a blend of demonstration, guided practice, paired review and a capstone. Learners need basic computer literacy and access to an approved AI environment; no coding is required for the foundation route. Technical electives introduce APIs and MCP.

## Learning outcomes
Learners will be able to:
1. Differentiate AI model, assistant, application, agent, API, connector and MCP.
2. Match task types to model families and choose tools using a repeatable scorecard.
3. Write prompts with role, objective, context, evidence, constraints, format and validation.
4. Organize context and handle long documents/conversations without losing source traceability.
5. Explain RAG, chunking, metadata, embeddings, retrieval and citations.
6. Design a safe, read-only MCP integration and identify side-effecting tools.
7. Use Microsoft 365 AI features appropriately across Excel, Word, PowerPoint, Outlook, Teams and Power BI.
8. Create a workflow with a human approval gate and exception route.
9. Evaluate quality, cost, latency, risk and business value.
10. Present a role-specific capstone and justify a go/revise/stop decision.

## Session plans

### Session 1 — AI literacy and task discovery (3 hours)
**Teach:** model vs product vs workflow; generative AI, extraction, classification, prediction, optimization; common failure modes.  
**Demonstrate:** turn a generic task into a well-defined use case.  
**Activity:** teams map five repeated tasks and score frequency, pain, data readiness, error consequence and measurability.  
**Assessment:** learner explains why one task is and is not suitable for AI.

### Session 2 — Prompting and professional output (3 hours)
**Teach:** prompt anatomy, examples, structured outputs, assumptions, citations and abstention.  
**Activity:** each learner rewrites three weak prompts; compare output quality against a rubric.  
**Assessment:** prompt includes inputs, constraints, output format and verification rules.

### Session 3 — Microsoft 365 applied practice (3 hours)
**Teach:** Excel analysis and formula assistance; Word drafts; PowerPoint storyline; Outlook message drafting; Teams action capture; Power BI model-grounded analytics.  
**Activity:** create an Excel variance report, a Word summary and a 5-slide presentation from the same synthetic source.  
**Assessment:** figures reconcile and no unsupported narrative is introduced.

### Session 4 — Model selection and evaluation (3 hours)
**Teach:** general LLMs, reasoning models, multimodal models, embeddings, classifiers, OCR/document AI, forecasting and optimization.  
**Activity:** compare two approved model options using identical test cases; calculate error measures and review severe errors.  
**Assessment:** evidence-based model choice, not brand preference.

### Session 5 — Context engineering (3 hours)
**Teach:** context window, tokens, state, memory, retrieval, prompt caching, compaction, source authority and prompt injection.  
**Activity:** repair a deliberately stale context pack and summarize long conversation into facts, decisions, open items and next steps.  
**Assessment:** compact context retains key source IDs and removes obsolete facts.

### Session 6 — RAG and enterprise knowledge (3 hours)
**Teach:** ingestion, parsing, chunking, metadata, embeddings, hybrid search, reranking, citations, evaluation.  
**Activity:** create a miniature knowledge base with current and superseded policy copies; design retrieval filters.  
**Assessment:** current policy is retrieved, citations are accurate, unsupported questions are declined.

### Session 7 — MCP, APIs and tools (3 hours)
**Teach:** host/client/server, tools/resources/prompts, JSON-RPC, tool schemas, authentication, authorization, approvals, prompt injection and third-party risk.  
**Activity:** design a read-only MCP tool contract for a synthetic business system.  
**Assessment:** least privilege, server-side authorization, safe error handling and no accidental side effects.

### Session 8 — Agents and workflow automation (3 hours)
**Teach:** deterministic workflow vs agent; function calling; tool selection; retries; idempotency; human approvals; logs.  
**Activity:** build a design for invoice intake or shipment exception routing.  
**Assessment:** exceptions and manual fallback are defined.

### Session 9 — Industry deep dive and controls (3 hours)
**Teach:** selected industry guide; data classification; regulatory/professional concerns; KPIs.  
**Activity:** run one of the case studies and threat-model the design.  
**Assessment:** learner identifies which decisions must remain human-led.

### Session 10 — Capstone and demonstration (3 hours)
Learners present a process map, tool/model choice, prompt, context/RAG plan, MCP/tool permissions if relevant, prototype output, evaluation results, risk register, KPI baseline and recommendation.

## Teaching methods
- Demonstrate a complete task, including mistakes and corrections.
- Ask learners to predict failure before running the model.
- Compare model output with a source of truth.
- Use synthetic datasets and deliberately flawed records.
- Rotate roles: operator, reviewer, process owner, security reviewer.
- Reward clear uncertainty and good escalation.

## Assessment rubric (100 points)
| Criterion | Points | Evidence |
|---|---:|---|
| Problem and process definition | 10 | Clear task, owner, baseline and scope |
| Tool/model selection | 10 | Task-fit rationale and alternatives |
| Prompt/context design | 10 | Sufficient context, limits, source references |
| Data and retrieval quality | 10 | Data lineage, metadata, version control |
| Workflow and MCP/tool design | 15 | Schemas, permissions, approval and exception handling |
| Testing and evaluation | 15 | Gold set, appropriate metrics, error analysis |
| Security and governance | 15 | Privacy, prompt injection, logs, human oversight |
| Business value and communication | 10 | KPI plan, realistic benefit and clear presentation |
| Reflection | 5 | Limitations and lessons learned |

## Accessibility and inclusion
Provide accessible files and readable examples. Avoid assuming all learners have the same software licence, device, bandwidth, language proficiency or access needs. Offer non-Copilot alternatives such as approved web applications or offline analysis exercises. Never require learners to submit real personal or confidential workplace data.

## Instructor preparation
- Confirm institutional policy and approved AI tools.
- Check current product features, licences and regional restrictions.
- Prepare synthetic datasets and answer keys.
- Confirm screen-reader and accessibility requirements.
- Explain data handling before learners upload any file.
- Have a manual fallback for platform outages.
