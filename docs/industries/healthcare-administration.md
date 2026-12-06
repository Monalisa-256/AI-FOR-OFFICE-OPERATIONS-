# Healthcare Administration (Non-clinical Scope): Intensive Professional AI Field Guide

## Learning outcomes
By the end of this guide, learners can map one business process, choose an appropriate AI/model pattern, design a controlled workflow, evaluate outputs and explain what must remain a human decision.

## 1. Professional context and value
Improve administrative coordination and information handling without delegating clinical judgment or exposing protected health information.

**Roles covered:** Clinic administrators, appointment teams, health records clerks, supply managers, billing operations, quality administrators and health service managers.

## 2. Recommended technology stack
Approved EHR/HIS and scheduling system; controlled document management; approved analytics; LLM only in an authorized environment; workflow for appointment and document routing; OCR/document AI for non-clinical forms after review.

A tool's presence in this guide is a suggested fit, not a statement that every feature is included in every subscription or available in every region. Check product documentation, licensing, data handling and tenant controls before deployment.

## 3. Detailed use cases and worked scenarios

### Case 1: Appointment operations

**Business workflow.** Analyze booking capacity, cancellations, waiting times and no-show patterns by clinic/time slot; support reminders through approved channels.

**Inputs and source of truth.** Synthetic or de-identified appointment event data, clinic calendar, capacity, reminder status, cancellation reason where appropriate.

**Model and tools.** BI/statistical analysis; classification for reason coding; LLM drafts administrative messages under approved templates.

**Potential MCP integration.** Read appointment slot availability and appointment status; create reminder draft; do not change clinical priority.

**Failure modes to test.** Identifiable health information exposure, wrong patient, mistaken appointment status, language/accessibility error.

**Measures.** No-show rate, utilization, waiting-time distribution, reminder delivery, cancellation lead time.

**Teaching lab.** Analyze synthetic appointment records and define denominators. Learners identify where a staff member must confirm identity and booking before contacting a patient.

### Case 2: Administrative document routing

**Business workflow.** Classify incoming non-clinical forms and route to the correct administrative queue; staff verify identity and completeness.

**Inputs and source of truth.** Scanned forms, administrative categories, routing rules and minimum necessary identifiers.

**Model and tools.** OCR/document extraction + classification + workflow; manual queue for low confidence.

**Potential MCP integration.** Create document-routing task; access only the relevant administrative record.

**Failure modes to test.** OCR errors, misfiled record, cross-patient disclosure, inappropriate handling of clinical decisions.

**Measures.** Routing precision, processing time, misfile rate, manual exception rate.

**Teaching lab.** Use 10 synthetic forms with blurred/missing fields; classify and send uncertain forms to manual review.

### Case 3: Supply and procurement analysis

**Business workflow.** Forecast administrative supply consumption and flag stockout risk for approved supplies using lead times and inventory policy.

**Inputs and source of truth.** Inventory, purchase receipts, issue records, lead times, expiry dates, item criticality.

**Model and tools.** Forecasting and deterministic reorder rules; LLM for summary only.

**Potential MCP integration.** Read stock and supplier lead-time; create purchase review draft.

**Failure modes to test.** Expired stock, cold-chain or critical supply assumptions omitted, wrong unit, unauthorized supplier substitution.

**Measures.** Availability, expiry/waste, stockout event, order lead time, inventory days.

**Teaching lab.** Learners prepare a reorder exception list using synthetic non-clinical consumables and clearly separate criticality decisions from AI.

## 4. Model-selection guidance
Keep scope administrative. OCR/document AI can extract fields; statistical analysis can forecast appointment or supply volumes; LLMs can draft non-clinical text and summarize approved operational data. Clinical recommendations require separate clinical governance and qualified oversight.

For any vendor model, compare current model cards, data-processing terms, context constraints, tool support, latency, cost and independent task performance. Do not rely on benchmark headlines alone.

## 5. MCP design opportunities
Read-only tools may expose appointment slot availability, administrative ticket status, non-clinical supply levels or approved public information. Avoid broad EHR search, free-text clinical note retrieval or clinical order tools unless an independently approved clinical system architecture and controls exist.

Every MCP tool must have a narrow purpose, strict input schema, authentication, server-side authorization, data minimization, logging and a safe failure path. Treat tool output as untrusted content.

## 6. Industry-specific controls
Health data is highly sensitive. Apply jurisdictional health privacy law, minimum-necessary access, encryption, audit, retention, identity matching, staff review, clinical safety boundary, incident response and formal clinical/privacy/security approval.

Apply the relevant jurisdiction's laws, professional standards, contractual obligations and internal policies. This guide is educational and does not replace professional or legal advice.

## 7. Performance indicators
Appointment utilization; no-show rate; waiting-time distribution; document routing accuracy; administrative turnaround; supply availability; expiry/waste; privacy incident rate.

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

- [WHO — AI-related health research: ethics review and oversight (21 July 2026)](https://www.who.int/publications/i/item/9789240124073) — Recent guidance on ethics oversight, data science, AI tools and research-related safeguards, including considerations relevant to low- and middle-income countries.
- [World Health Organization — Ethics and governance of AI for health: guidance on large multi-modal models (25 March 2025)](https://www.who.int/publications/i/item/9789240084759) — Health-specific governance guidance for large multimodal models. This guide deliberately focuses on non-clinical administration.
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) — Cross-sector reference; health systems need additional clinical, privacy and safety governance.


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
