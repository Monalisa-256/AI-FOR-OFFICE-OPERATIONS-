# Legal Services, Risk and Compliance: Intensive Professional AI Field Guide

## Learning outcomes
By the end of this guide, learners can map one business process, choose an appropriate AI/model pattern, design a controlled workflow, evaluate outputs and explain what must remain a human decision.

## 1. Professional context and value
Support document-intensive legal and compliance work while preserving professional judgment, confidentiality, privilege and jurisdictional accuracy.

**Roles covered:** Lawyers, paralegals, contract managers, compliance officers, privacy professionals, company secretaries and internal investigators.

## 2. Recommended technology stack
Document management and matter-management systems; approved legal research sources; Word comparison and redlining; specialist legal AI; LLM for issue spotting and summaries; workflow for obligations and review. General chat is not a legal authority.

A tool's presence in this guide is a suggested fit, not a statement that every feature is included in every subscription or available in every region. Check product documentation, licensing, data handling and tenant controls before deployment.

## 3. Detailed use cases and worked scenarios

### Case 1: Contract clause review and comparison

**Business workflow.** Identify clauses by topic, compare versions and create a review matrix with exact section references. Qualified counsel interprets legal effect.

**Inputs and source of truth.** Current agreement, prior draft, amendments, playbook, jurisdiction, counterparty and contract owner.

**Model and tools.** Document comparison + clause extraction/classification + retrieval; LLM creates issues list with cited clause spans.

**Potential MCP integration.** Search approved matter/contract repository; retrieve template playbook; create legal-review task draft.

**Failure modes to test.** Wrong version, missed amendment, fabricated legal authority, prompt injection in uploaded contract, privilege leakage.

**Measures.** Clause capture recall, citation accuracy, review time, missed obligation rate, lawyer correction severity.

**Teaching lab.** Learners compare two synthetic service agreements and identify text differences; no legal opinion without jurisdictional authority.

### Case 2: Regulatory change monitoring

**Business workflow.** Monitor official regulatory sources, classify changes against obligations inventory and route an impact assessment to counsel/compliance owner.

**Inputs and source of truth.** Official regulator notices, current rulebook, applicability matrix, entity profile, obligations register.

**Model and tools.** Search/retrieval + classification model + LLM summary; human legal interpretation and sign-off.

**Potential MCP integration.** Read approved regulatory watchlist and obligations; create change-assessment draft.

**Failure modes to test.** Unofficial or outdated source, false applicability, missing effective date, incomplete local law coverage.

**Measures.** Time to detect, source authority rate, applicability precision, obligations updated, overdue remediation.

**Teaching lab.** Learners trace a regulatory update to the official publication, record effective date and draft questions for counsel.

### Case 3: Compliance evidence mapping

**Business workflow.** Map control requirements to policies, procedures, logs and test evidence; flag absent evidence for a compliance reviewer.

**Inputs and source of truth.** Control framework, policies, control owner list, evidence artifacts, test period.

**Model and tools.** RAG over approved control library + extraction/classification; audit sampling and conclusion by authorized reviewer.

**Potential MCP integration.** Retrieve control descriptions and evidence index; create evidence request draft.

**Failure modes to test.** Overstating control effectiveness from a document, weak evidence, stale control description, false assurance.

**Measures.** Evidence completeness, exception closure, mapping precision, audit rework and control test cycle time.

**Teaching lab.** Build a control-to-evidence matrix from synthetic records and explain why a policy document alone does not prove operation.

## 4. Model-selection guidance
Use specialist legal research databases for authoritative law; document AI for extraction and comparison; RAG for internal precedents/policies with access controls; LLMs for first-pass issue lists and summaries. Never treat generated citations as verified law.

For any vendor model, compare current model cards, data-processing terms, context constraints, tool support, latency, cost and independent task performance. Do not rely on benchmark headlines alone.

## 5. MCP design opportunities
Candidate tools: `search_matter_documents`, `get_contract_version`, `retrieve_approved_clause_playbook`, `get_obligation_deadline`, `create_review_task`. Strong matter-level authorization and ethical walls are essential. Read-only and matter-scoped access should be the default.

Every MCP tool must have a narrow purpose, strict input schema, authentication, server-side authorization, data minimization, logging and a safe failure path. Treat tool output as untrusted content.

## 6. Industry-specific controls
Professional competence and supervision; confidentiality/privilege; jurisdiction and date verification; citation checking; source provenance; conflicts; privilege review; independent legal sign-off; explain limitations to client as required by local professional rules.

Apply the relevant jurisdiction's laws, professional standards, contractual obligations and internal policies. This guide is educational and does not replace professional or legal advice.

## 7. Performance indicators
Contract review cycle time; citation/section accuracy; obligation capture; missed deadlines; regulatory change detection; legal rework; evidence request cycle time; audit findings.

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

- [American Bar Association Formal Opinion 512 (29 July 2024)](https://www.americanbar.org/content/dam/aba/administrative/professional_responsibility/ethics-opinions/aba-formal-opinion-512.pdf) — U.S. professional responsibility guidance; not a universal rule. It addresses competence, confidentiality, communication, supervision, candor and fees.
- [EU AI Act — Regulation (EU) 2024/1689](https://eur-lex.europa.eu/eli/reg/2024/1689) — Primary EU legal text; monitor amendments and implementation timeline. This link is not a legal opinion.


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
