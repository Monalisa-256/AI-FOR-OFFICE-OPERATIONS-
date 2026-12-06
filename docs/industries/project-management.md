# Project, Programme and Portfolio Management: Intensive Professional AI Field Guide

## Learning outcomes
By the end of this guide, learners can map one business process, choose an appropriate AI/model pattern, design a controlled workflow, evaluate outputs and explain what must remain a human decision.

## 1. Professional context and value
Improve delivery visibility, risk detection and stakeholder communication while preserving accountable ownership of scope, budget and decisions.

**Roles covered:** Project managers, PMO analysts, programme managers, scrum masters, planners, risk managers, project controllers and sponsors.

## 2. Recommended technology stack
Project/portfolio system and scheduling tools for baseline; Teams for meetings; Planner/Project or equivalent task boards; Excel for controls; Power BI for portfolio reporting; LLM for draft minutes, summaries and risk narratives; workflow for actions.

A tool's presence in this guide is a suggested fit, not a statement that every feature is included in every subscription or available in every region. Check product documentation, licensing, data handling and tenant controls before deployment.

## 3. Detailed use cases and worked scenarios

### Case 1: Meeting-to-action capture

**Business workflow.** Summarize meeting notes/transcript into proposed decisions, actions, owner and due dates; participants confirm the final record.

**Inputs and source of truth.** Meeting transcript/notes, agenda, attendee list, project glossary, current action register.

**Model and tools.** Speech-to-text for transcription where approved; LLM for extraction; deterministic project tool for task record after confirmation.

**Potential MCP integration.** Read current project actions and issue register; create action draft. Do not autonomously change baseline or mark actions complete.

**Failure modes to test.** Misattributed speaker, implied agreement, hallucinated owner, sensitive discussion captured without notice.

**Measures.** Minutes review time, action closure, overdue action age, decision traceability, missed action rate.

**Teaching lab.** Give learners noisy meeting notes with a disputed date; produce draft minutes and a verification list.

### Case 2: Schedule and risk early warning

**Business workflow.** Compare actual progress with baseline, inspect dependencies and risk triggers; generate investigation questions rather than unsupported revised dates.

**Inputs and source of truth.** WBS, baseline, actual dates, dependencies, resource calendar, change log, risk register.

**Model and tools.** Scheduling engine and deterministic earned-value calculations; BI trend analysis; LLM summarizes risks and drafts escalation.

**Potential MCP integration.** Read schedule and risk logs; create risk-review draft; schedule changes require PM approval.

**Failure modes to test.** Percent-complete subjectivity, stale baseline, hidden dependency, optimistic status and fabricated critical path.

**Measures.** SPI/CPI where applicable, milestone hit rate, schedule variance, risk response age, rework and change control.

**Teaching lab.** Calculate schedule variance on synthetic work packages and state why task percentage alone cannot prove finish-date confidence.

### Case 3: Portfolio status consolidation

**Business workflow.** Normalize project health definitions and consolidate performance from multiple project reports; highlight missing or inconsistent data.

**Inputs and source of truth.** Project status reports, financial actuals, milestones, risk ratings, benefit metrics, RAG definitions.

**Model and tools.** BI semantic model for metrics; LLM for narrative and contradiction detection; rules to validate reporting completeness.

**Potential MCP integration.** Retrieve approved portfolio metrics and project status; create portfolio report draft.

**Failure modes to test.** Inconsistent RAG criteria, reporting period mismatch, double counting, narrative smoothing.

**Measures.** Reporting cycle time, data completeness, forecast accuracy, unresolved portfolio dependencies, benefit realization.

**Teaching lab.** Learners reconcile two conflicting project status reports and produce executive summary with confidence/limitations.

## 4. Model-selection guidance
Use scheduling and earned-value calculations in deterministic tools. Use LLM for meeting extraction, document summarization and narrative. Use BI for portfolio trends. An agent may investigate issues using read-only tools, but should not alter scope, baselines, dates or budgets.

For any vendor model, compare current model cards, data-processing terms, context constraints, tool support, latency, cost and independent task performance. Do not rely on benchmark headlines alone.

## 5. MCP design opportunities
Potential tools: `get_project_status`, `get_milestones`, `get_action_register`, `get_risk_register`, `get_budget_summary`; draft action: `create_risk_review_draft`. Write permissions for task updates, baseline changes and budget changes should remain with the designated project role.

Every MCP tool must have a narrow purpose, strict input schema, authentication, server-side authorization, data minimization, logging and a safe failure path. Treat tool output as untrusted content.

## 6. Industry-specific controls
Baseline/change control; sponsor decisions; source/date traceability; meeting privacy and recording consent; role permissions; status definition; clear owner assignment; project record retention.

Apply the relevant jurisdiction's laws, professional standards, contractual obligations and internal policies. This guide is educational and does not replace professional or legal advice.

## 7. Performance indicators
Milestone reliability; schedule/cost variance; issue age; risk response time; action closure; change-request cycle time; reporting preparation time; benefits realization.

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

- [Project Management Institute — Artificial Intelligence and Project Management](https://www.pmi.org/-/media/pmi/documents/public/pdf/artificial-intelligence/community-led-ai-and-project-management-report.pdf) — Industry survey/report on expected use in data collection, reporting, performance monitoring and knowledge management; interpret its respondent survey in context rather than as a universal benchmark.
- [ISO/IEC 42001:2023 — AI management systems](https://www.iso.org/standard/42001.html) — Management-system framework for organizations that develop, provide or use AI. It is not a project management method and does not replace legal requirements.
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) — A structured approach for identifying, measuring and managing AI risks across deployment.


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
