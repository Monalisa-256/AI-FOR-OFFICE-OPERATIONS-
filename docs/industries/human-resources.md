# Human Resources and Workforce Operations: Intensive Professional AI Field Guide

## Learning outcomes
By the end of this guide, learners can map one business process, choose an appropriate AI/model pattern, design a controlled workflow, evaluate outputs and explain what must remain a human decision.

## 1. Professional context and value
Improve employee service and workforce administration while protecting fairness, privacy, dignity and legal rights.

**Roles covered:** Recruiters, HR business partners, payroll teams, learning specialists, HR operations, workforce planners and employee-relations professionals.

## 2. Recommended technology stack
HRIS/payroll as source of truth; Word and Forms for templates/intake; Excel/Power BI for aggregate reporting; workflow automation for onboarding and approvals; approved LLM for drafting and policy search; specialist systems for talent and learning.

A tool's presence in this guide is a suggested fit, not a statement that every feature is included in every subscription or available in every region. Check product documentation, licensing, data handling and tenant controls before deployment.

## 3. Detailed use cases and worked scenarios

### Case 1: Recruitment administration and structured interviews

**Business workflow.** Turn an approved role profile into a job advert draft, consistent competency questions and a structured evidence-based scoring rubric. AI organizes evidence; recruiters and hiring panels decide.

**Inputs and source of truth.** Approved job description, essential criteria, interview rubric, candidate-submitted material with restricted access.

**Model and tools.** LLM for drafting; classification/extraction to index CV fields only when legally approved; no opaque automated ranking.

**Potential MCP integration.** Retrieve approved job profile and interview pack; create an interview-kit draft. Avoid exposing full candidate files through broad MCP tools.

**Failure modes to test.** Proxy discrimination, disability/accommodation data leakage, hallucinated qualifications, automation bias and disparate impact.

**Measures.** Time-to-shortlist, structured scoring completeness, candidate experience, adverse-impact review, recruiter rework.

**Teaching lab.** Learners draft 6 job-related interview questions and score two synthetic candidate answers using a published rubric; explain why protected traits are excluded.

### Case 2: Onboarding orchestration

**Business workflow.** Upon authorized hire event, create role-specific checklist, route IT/facilities/payroll tasks, track due dates and summarize blockers.

**Inputs and source of truth.** Approved offer/start date, role, location, manager, access policy, training requirements.

**Model and tools.** Deterministic workflow for account provisioning and approvals; LLM drafts welcome material and explains checklist; directory/identity system controls access.

**Potential MCP integration.** Get onboarding checklist; create task drafts; retrieve policy. Provisioning needs explicit authorized identity workflow and logs.

**Failure modes to test.** Wrong role access, incorrect start date, premature access, personal data in broad logs.

**Measures.** Time to productive start, onboarding task completion, access exceptions, new-hire satisfaction.

**Teaching lab.** Design an onboarding workflow for three roles with different access tiers; test a cancelled hire and delayed start date.

### Case 3: Workforce analytics and retention signals

**Business workflow.** Analyze aggregate headcount, turnover and absence patterns by approved dimensions; identify questions for HR investigation, not individual punitive predictions.

**Inputs and source of truth.** De-identified HR snapshots, headcount definitions, tenure bands, exit reasons where permitted, organizational changes.

**Model and tools.** BI/statistical analysis for rates and trends; LLM narrative over aggregated outputs; avoid individual-level risk scores unless specifically assessed and lawful.

**Potential MCP integration.** Read only aggregated workforce KPIs and published policies; no broad tool to search confidential employee notes.

**Failure modes to test.** Small-cell re-identification, biased data, spurious causal claims, surveillance concerns, unlawful profiling.

**Measures.** Turnover rate, vacancy days, internal mobility, training completion, aggregate absence trends and data-quality exceptions.

**Teaching lab.** Learners calculate turnover with correct denominator and discuss why correlation between absence and exit does not prove causation.

## 4. Model-selection guidance
LLMs assist with communication, policy summarization and structured interview materials. Rules/workflows manage approvals. BI handles aggregate reporting. Statistical tools can explore workforce trends but must not silently convert correlation into individual performance or termination decisions.

For any vendor model, compare current model cards, data-processing terms, context constraints, tool support, latency, cost and independent task performance. Do not rely on benchmark headlines alone.

## 5. MCP design opportunities
Candidate read-only tools: `get_published_hr_policy`, `get_role_profile`, `get_onboarding_checklist`, `get_aggregated_headcount`. Draft-only tools: `create_onboarding_task_draft`, `prepare_training_plan`. Do not expose unrestricted employee notes or candidate ranking actions.

Every MCP tool must have a narrow purpose, strict input schema, authentication, server-side authorization, data minimization, logging and a safe failure path. Treat tool output as untrusted content.

## 6. Industry-specific controls
Data minimization; lawful basis and notice; role-based access; retention; accessibility and accommodation; fairness testing; human decision-makers; meaningful contest/appeal; small-cell suppression; labor consultation where required; applicable employment and privacy law review.

Apply the relevant jurisdiction's laws, professional standards, contractual obligations and internal policies. This guide is educational and does not replace professional or legal advice.

## 7. Performance indicators
Time to hire; vacancy duration; onboarding completion; payroll correction rate; HR service response; learning completion; internal mobility; aggregate retention; employee experience; fairness and accessibility review outcomes.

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

- [ILO Working Paper 154: AI in Human Resource Management—The Limits of Empiricism (11 November 2025)](https://www.ilo.org/publications/ai-human-resource-management-limits-empiricism) — Critical review of objectives, biased data and opacity in recruitment, compensation, scheduling and performance management.
- [EU AI Act — Regulation (EU) 2024/1689](https://eur-lex.europa.eu/eli/reg/2024/1689) — The Act classifies certain employment and worker-management uses as high-risk in its scope. Applicability, amendments, transitional dates and jurisdiction must be checked with current legal advice.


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
