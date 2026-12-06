# Construction, Engineering and Capital Projects: Intensive Professional AI Field Guide

## Learning outcomes
By the end of this guide, learners can map one business process, choose an appropriate AI/model pattern, design a controlled workflow, evaluate outputs and explain what must remain a human decision.

## 1. Professional context and value
Improve document coordination, cost/schedule reporting and issue visibility while preserving professional engineering, safety and contract approvals.

**Roles covered:** Project engineers, quantity surveyors, site managers, planners, document controllers, commercial managers, HSE teams and client representatives.

## 2. Recommended technology stack
Common data environment (CDE) and controlled document system; BIM/CAD tools; project scheduling and cost-control systems; Excel/Power BI; LLM for minutes and document search; image/vision tools only for approved inspections and evidence.

A tool's presence in this guide is a suggested fit, not a statement that every feature is included in every subscription or available in every region. Check product documentation, licensing, data handling and tenant controls before deployment.

## 3. Detailed use cases and worked scenarios

### Case 1: RFI, submittal and drawing revision search

**Business workflow.** Index requests and submittals by project, discipline, drawing number, revision, status and contractual deadline; retrieve the latest approved record.

**Inputs and source of truth.** RFI logs, submittals, drawings, transmittals, revision register, specification and responsible parties.

**Model and tools.** Document parsing + retrieval/RAG with metadata filters; LLM summarizes status; source document remains authoritative.

**Potential MCP integration.** Search CDE by project and permission; create RFI response draft; do not issue formal instruction.

**Failure modes to test.** Superseded drawing retrieved, wrong project/discipline, prompt injection in PDF, missed contractual notice date.

**Measures.** RFI turnaround, submittal review time, superseded document incidents, overdue action count.

**Teaching lab.** Provide three revisions and a transmittal log; learners identify current approved-for-construction drawing and justify by metadata.

### Case 2: Progress and cost variance report

**Business workflow.** Combine measured progress, schedule baseline, commitments, actual cost and change log to prepare an evidence-led monthly control report.

**Inputs and source of truth.** Baseline schedule, progress quantities, cost ledger, commitments, variations, valuation dates.

**Model and tools.** Deterministic earned-value/cost calculations + scheduling system + BI; LLM drafts narrative with references.

**Potential MCP integration.** Read project controls data; create monthly report draft; no certify payment or approve variation.

**Failure modes to test.** Unverified progress claim, cost-to-complete assumptions, mixed reporting cut-off, double count of variation.

**Measures.** Schedule variance, cost variance, forecast final cost accuracy, variation cycle time, rework.

**Teaching lab.** Learners calculate planned value/earned value/actual cost from synthetic figures and explain limitations of percent complete.

### Case 3: Site safety observation triage

**Business workflow.** Classify non-identifying safety observations for routing and follow-up. AI may help categorize text/images only where approved; qualified safety staff assess hazard and control.

**Inputs and source of truth.** Safety observation forms, site zone, task category, severity taxonomy, corrective action status.

**Model and tools.** Classification/vision model as triage aid; safety management system and trained officer own evaluation.

**Potential MCP integration.** Create safety observation task draft; retrieve approved safe work procedure.

**Failure modes to test.** Missed imminent hazard, false reassurance from image, personal image privacy, bias in reporting.

**Measures.** Time to acknowledge, overdue corrective action, repeat observation, classification recall for critical hazards.

**Teaching lab.** Learners categorize synthetic observations and show how uncertain/high-risk reports escalate immediately.

## 4. Model-selection guidance
RAG is valuable for controlled project document search when revision metadata is sound. Deterministic project-control formulas should compute earned value and costs. AI-generated site imagery analysis must be validated and never substitutes for statutory inspections or competent-person judgments.

For any vendor model, compare current model cards, data-processing terms, context constraints, tool support, latency, cost and independent task performance. Do not rely on benchmark headlines alone.

## 5. MCP design opportunities
Potential servers: `search_cde_documents`, `get_drawing_revision`, `get_rfi_status`, `get_schedule_milestone`, `create_site_observation_draft`. Avoid write access to formal instructions, certified quantities, safety permits and contract notices without specific approval gates.

Every MCP tool must have a narrow purpose, strict input schema, authentication, server-side authorization, data minimization, logging and a safe failure path. Treat tool output as untrusted content.

## 6. Industry-specific controls
Controlled revisions; project-level access; contract and payment approvals; engineering sign-off; HSE escalation; image consent/privacy; evidence retention; professional certification; local construction/safety requirements.

Apply the relevant jurisdiction's laws, professional standards, contractual obligations and internal policies. This guide is educational and does not replace professional or legal advice.

## 7. Performance indicators
RFI cycle time; drawing revision errors; submittal turnaround; schedule/cost variance; rework; change-order time; corrective action closure; safety observation response.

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

- [European Commission — AI Act implementation timeline](https://ai-act-service-desk.ec.europa.eu/en/ai-act/timeline/timeline-implementation-eu-ai-act) — EU-only implementation milestones; check the latest consolidated law and amendments before classifying a construction-related AI system.
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) — Risk-management reference for AI-enabled project-document and safety workflows.
- [EU AI Act — Regulation (EU) 2024/1689](https://eur-lex.europa.eu/eli/reg/2024/1689) — Relevant where a system is in scope in the EU; check the system's intended purpose and the current consolidated legal text.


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
