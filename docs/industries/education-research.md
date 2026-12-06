# Education, Training and Research: Intensive Professional AI Field Guide

## Learning outcomes
By the end of this guide, learners can map one business process, choose an appropriate AI/model pattern, design a controlled workflow, evaluate outputs and explain what must remain a human decision.

## 1. Professional context and value
Support teaching, learning and research while protecting learners, academic integrity, accessibility and evidence quality.

**Roles covered:** Teachers, lecturers, instructional designers, academic registrars, librarians, researchers, research administrators and institutional leaders.

## 2. Recommended technology stack
LMS and student information system for official records; Word/PowerPoint for learning materials; Forms/surveys for feedback; Excel/Power BI for aggregated outcomes; LLM for lesson drafts and feedback themes; reference managers and scholarly databases for literature.

A tool's presence in this guide is a suggested fit, not a statement that every feature is included in every subscription or available in every region. Check product documentation, licensing, data handling and tenant controls before deployment.

## 3. Detailed use cases and worked scenarios

### Case 1: Lesson and assessment design

**Business workflow.** Convert approved learning outcomes into aligned learning activities, formative assessments, rubrics and accessible variants; teacher reviews subject accuracy.

**Inputs and source of truth.** Curriculum outcomes, syllabus, learner level, time, assessment policy, accessibility requirements.

**Model and tools.** LLM for outline and question drafting; subject-specific authoritative content and teacher review; deterministic rubric mapping.

**Potential MCP integration.** Retrieve curriculum and approved materials; create lesson resource draft; do not modify grades or student records.

**Failure modes to test.** Fabricated facts/citations, assessment leakage, inaccessible examples, overreliance and content that does not match learning outcomes.

**Measures.** Outcome alignment, teacher edit rate, assessment validity, accessibility checks, student learning evidence.

**Teaching lab.** Learners design a lesson from 3 outcomes and annotate every generated claim needing source verification.

### Case 2: Research literature mapping

**Business workflow.** Search scholarly databases, screen against inclusion criteria, extract study characteristics and synthesize themes with traceable references.

**Inputs and source of truth.** Research question, protocol, scholarly search results, inclusion/exclusion criteria, papers and citation metadata.

**Model and tools.** Search tools + LLM extraction + spreadsheet for screening; statistical synthesis by appropriate methods; human researcher confirms every paper.

**Potential MCP integration.** Search approved library catalogue or local paper index; retrieve metadata only within licensed access.

**Failure modes to test.** Invented references, omitted negative evidence, copyright/terms, selection bias, misquoted results.

**Measures.** Screening agreement, extraction accuracy, reference validity, reproducibility, protocol deviations.

**Teaching lab.** Give learners 8 fictional/real open-access abstracts; extract PICO/population/method/outcome, verify against abstract and report exclusions.

### Case 3: Student-support and performance analysis

**Business workflow.** Analyze aggregate course participation and assessment patterns to identify where teaching support may be useful; keep individual interventions with educators.

**Inputs and source of truth.** De-identified course activity, assessment marks, attendance definitions, learning outcomes, course calendar.

**Model and tools.** BI/statistical analysis for aggregate patterns; LLM narrative for teaching-team briefing; no automated high-stakes student decision.

**Potential MCP integration.** Read aggregated course indicators; create support-plan draft; no access to sensitive student counseling notes.

**Failure modes to test.** Small-group re-identification, proxy bias, correlation/causation error, wrong denominator, high-stakes profiling.

**Measures.** Learning outcome attainment, course completion, assessment reliability, student support response time, accessibility gaps.

**Teaching lab.** Learners calculate pass rate and missing-submission rate with defined denominator and identify limits of interpreting engagement metrics.

## 4. Model-selection guidance
LLMs help draft and adapt learning materials; search/retrieval locates source material; statistical tools analyze outcomes. Research synthesis requires verified citations and methodology; AI-generated references must never be accepted without library/database confirmation.

For any vendor model, compare current model cards, data-processing terms, context constraints, tool support, latency, cost and independent task performance. Do not rely on benchmark headlines alone.

## 5. MCP design opportunities
Potential tools: `search_course_materials`, `get_learning_outcomes`, `get_library_metadata`, `get_aggregate_course_metrics`, `create_resource_draft`. Do not expose identifiable student records or grade-changing tools to general-purpose assistants.

Every MCP tool must have a narrow purpose, strict input schema, authentication, server-side authorization, data minimization, logging and a safe failure path. Treat tool output as untrusted content.

## 6. Industry-specific controls
Student privacy; age-appropriate use; consent and institutional policy; accessibility; academic integrity; copyright; human grading and appeals; research ethics review; reproducibility; data minimization.

Apply the relevant jurisdiction's laws, professional standards, contractual obligations and internal policies. This guide is educational and does not replace professional or legal advice.

## 7. Performance indicators
Learning-outcome attainment; assessment validity; completion; feedback turnaround; educator preparation time; accessibility remediation; research extraction accuracy; reproducibility.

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

- [UNESCO — Guidance for Generative AI in Education and Research](https://www.unesco.org/en/articles/guidance-generative-ai-education-and-research) — Human-centred, privacy-aware and pedagogically appropriate guidance; updated 16 January 2026 on the UNESCO page.
- [UNESCO — Guidance for Generative AI in Education and Research](https://www.unesco.org/en/articles/guidance-generative-ai-education-and-research) — Policy and human-centred guidance; verify current edition and national education rules.
- [EU AI Act — Regulation (EU) 2024/1689](https://eur-lex.europa.eu/eli/reg/2024/1689) — Certain AI uses in education/vocational training may be classified as high-risk under the Act; confirm the exact intended use and current legal position.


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
