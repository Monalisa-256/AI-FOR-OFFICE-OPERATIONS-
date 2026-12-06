# Executive Management and Business Leadership: Intensive Professional AI Field Guide

## Learning outcomes
By the end of this guide, learners can map one business process, choose an appropriate AI/model pattern, design a controlled workflow, evaluate outputs and explain what must remain a human decision.

## 1. Professional context and value
Improve strategic visibility and decision preparation while ensuring leaders receive traceable, balanced evidence and retain accountability.

**Roles covered:** CEOs, managing directors, CFOs, COOs, department heads, boards, strategy teams and corporate PMOs.

## 2. Recommended technology stack
Governed BI semantic models; ERP/CRM/HRIS systems as source of truth; document repository; LLM for synthesis and briefing drafts; scenario models; workflow for actions and decision logs.

A tool's presence in this guide is a suggested fit, not a statement that every feature is included in every subscription or available in every region. Check product documentation, licensing, data handling and tenant controls before deployment.

## 3. Detailed use cases and worked scenarios

### Case 1: Monthly executive performance pack

**Business workflow.** Consolidate validated departmental KPIs, reconcile definitions and reporting dates, identify missing values and draft a concise decision brief.

**Inputs and source of truth.** Approved finance, sales, operations, HR aggregate, project and risk reports; KPI dictionary; decision log.

**Model and tools.** BI semantic layer for metrics; LLM for synthesis; rules for period and unit checks; human executive review.

**Potential MCP integration.** Read approved aggregated metrics and board documents under role control; create briefing draft; no direct board distribution.

**Failure modes to test.** Conflicting data definitions, stale source, cherry-picked measures, hallucinated root cause, sensitive board content leakage.

**Measures.** Pack preparation time, KPI reconciliation issues, decision turnaround, action closure, forecast variance.

**Teaching lab.** Provide five fictional department reports with one inconsistent currency and one outdated date; learners reconcile before briefing.

### Case 2: Strategic scenario analysis

**Business workflow.** Compare explicit assumptions across options and show financial/operational sensitivity, risks and decision triggers.

**Inputs and source of truth.** Baseline plan, approved assumptions, scenario drivers, constraints, risk register, capital envelope.

**Model and tools.** Spreadsheet/financial model or simulation for calculations; LLM explains scenario narratives; BI for monitoring.

**Potential MCP integration.** Retrieve scenario inputs and approved strategy; create option brief draft.

**Failure modes to test.** Double counting, hidden assumptions, false precision, confusing scenario with forecast, unsupported external trend.

**Measures.** Scenario-to-actual variance, investment hurdle attainment, benefit realization, downside exposure, forecast accuracy.

**Teaching lab.** Learners prepare base/upside/downside scenarios and list trigger points that would change the recommendation.

### Case 3: Board decision and action tracking

**Business workflow.** Convert approved minutes into a decision/action register, track due dates and prepare status summaries.

**Inputs and source of truth.** Approved minutes, decision authority matrix, action owners, due dates, confidential board papers.

**Model and tools.** LLM extraction + deterministic register/workflow + human secretary confirmation.

**Potential MCP integration.** Read approved board actions; create action draft; distribution and updates require secretary approval.

**Failure modes to test.** Confusing discussion with decision, wrong owner/date, privileged/confidential disclosure.

**Measures.** Action closure, overdue actions, time to publish approved minutes, decision traceability.

**Teaching lab.** Learners extract decisions and proposed actions from ambiguous synthetic minutes; mark uncertain items rather than inventing agreement.

## 4. Model-selection guidance
Use BI semantic models and deterministic finance/operations calculations for KPI values. LLMs help synthesize approved material, identify inconsistencies and draft briefings. Scenario engines calculate outcomes; leaders own risk appetite, trade-offs and decisions.

For any vendor model, compare current model cards, data-processing terms, context constraints, tool support, latency, cost and independent task performance. Do not rely on benchmark headlines alone.

## 5. MCP design opportunities
Candidate tools: `get_certified_kpi`, `get_department_report_status`, `get_risk_register_summary`, `get_board_action_status`, `create_board_brief_draft`. Use high-sensitivity access scopes, no broad email/document search, and explicit approval before distribution.

Every MCP tool must have a narrow purpose, strict input schema, authentication, server-side authorization, data minimization, logging and a safe failure path. Treat tool output as untrusted content.

## 6. Industry-specific controls
Board confidentiality; delegated authority; metric dictionary; source traceability; conflict disclosures; independent challenge; scenario assumptions; human accountability; records retention and access logging.

Apply the relevant jurisdiction's laws, professional standards, contractual obligations and internal policies. This guide is educational and does not replace professional or legal advice.

## 7. Performance indicators
Decision cycle time; action closure; reporting lead time; KPI reconciliation errors; forecast accuracy; benefit realization; risk appetite exceptions; strategic milestone attainment.

Define each KPI precisely: numerator, denominator, population, reporting period, source, owner and exclusions. Establish the baseline before the pilot.

## 8. Suggested classroom sequence
1. **Discover:** map the current process and identify pain points.
2. **Classify:** identify data sensitivity, consequence of error and approval authority.
3. **Choose:** select the simplest suitable pattern (LLM, retrieval, extraction, classifier, forecast, optimizer or deterministic rules).
4. **Prototype:** use synthetic or explicitly approved data.
5. **Evaluate:** create normal, edge, no-answer and adversarial test cases.
6. **Reflect:** explain failures, limits, controls and when to hand over to a person.

## 9. Capstone assignment
Design one AI-assisted process in this industry. Submit a process map, data inventory, model/tool selection scorecard, prompt or tool contract, MCP permission matrix if relevant, 15-case evaluation set, risk register, human approval design, KPI baseline and a go/revise/stop recommendation.

## 10. Knowledge-check questions
1. Which source system is authoritative for the key business record?
2. Which parts of the task require deterministic calculation or domain-specific software?
3. What is the consequence of a false positive versus a false negative?
4. What information should not be sent to a general-purpose assistant?
5. Which tool call would have a side effect and therefore require extra approval?
6. What evidence would convince you the pilot improved the process?

**Suggested marking:** reward source traceability, realistic controls, correct metric definitions, honest uncertainty and sound escalation—not only an impressive demonstration.


## Research and further reading

The resources below support selected governance and technical considerations. They are not substitutes for local professional rules or sector regulation.

- [ISO — ISO/IEC 42001 explained](https://www.iso.org/insights/iso-42001-explained) — Explains the AI management system approach for organizations that use or provide AI.
- [ISO/IEC 42001:2023 — AI management systems](https://www.iso.org/standard/42001.html) — A management-system framework for AI governance and continuous improvement.
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) — Cross-sector risk-management foundation.
- [Financial Stability Board AI practices (15 October 2026)](https://www.fsb.org/2026/10/sound-practices-for-responsible-adoption-of-artificial-intelligence-ai-final-report/) — Particularly relevant to leaders of financial institutions; not a universal sector regulation.


## Model and product options to investigate

The following are alternative **product ecosystems and model patterns**, not a claim that one vendor is best or that all features are available in every plan:

- **Microsoft Copilot experiences:** consider when the workflow lives in Microsoft 365 and organization-approved Graph/document permissions are configured. Confirm the exact product name, licence, tenant settings and supported application features.
- **ChatGPT / OpenAI models and tools:** consider for analysis, drafting, structured outputs, retrieval and API-based workflows; select model and tool support from the current catalogue.
- **Claude / Anthropic models:** consider as a candidate for document-heavy reasoning, long-context tasks or tool-use workflows; validate on your task-specific test set.
- **Gemini / Google models:** consider for multimodal or Google ecosystem tasks; validate modality, Workspace integration and data handling for the chosen plan.
- **Mistral models:** consider where language, API or deployment options fit the requirement; verify the exact model and terms.
- **Llama open-weight models:** consider when self-hosting or customization is an explicit requirement and the organization can operate secure inference, updates, evaluations and support. Review licence terms.
- **Specialist systems:** document extraction, OCR, forecasting, route optimization, computer vision, legal research, CRM/ERP/HRIS systems may be more appropriate than a general LLM for the core task.

Use the model-selection scorecard in [Model Selection](../13-models-and-model-selection.md). Test at least two viable candidates where feasible, using the same cases and independent review.
