# Manufacturing, Maintenance and Quality: Intensive Professional AI Field Guide

## Learning outcomes
By the end of this guide, learners can map one business process, choose an appropriate AI/model pattern, design a controlled workflow, evaluate outputs and explain what must remain a human decision.

## 1. Professional context and value
Improve quality, asset reliability and production performance while maintaining engineering and worker safety controls.

**Roles covered:** Production supervisors, quality engineers, maintenance planners, reliability engineers, process engineers, supply planners, EHS and plant managers.

## 2. Recommended technology stack
MES/ERP/CMMS as source of truth; historian/IoT platform for time-series data; statistical process control; computer vision where appropriate; predictive maintenance models; BI; LLM for maintenance notes and technical document retrieval.

A tool's presence in this guide is a suggested fit, not a statement that every feature is included in every subscription or available in every region. Check product documentation, licensing, data handling and tenant controls before deployment.

## 3. Detailed use cases and worked scenarios

### Case 1: Quality defect trend analysis

**Business workflow.** Combine defect counts with production volume, product family, line, shift and material lot; highlight out-of-control signals for quality engineering investigation.

**Inputs and source of truth.** Inspection records, defect codes, output volumes, machine/line, shift, lot, rework and scrap.

**Model and tools.** SPC/statistical process control + anomaly detection; LLM groups defect notes and drafts summary.

**Potential MCP integration.** Read quality events and approved work instructions; create nonconformance review draft.

**Failure modes to test.** Low sample size, changed inspection criteria, denominator mismatch, sensor calibration issue, AI wrongly infers root cause.

**Measures.** First-pass yield, defect rate, scrap/rework, false alarm rate, containment time, recurrence.

**Teaching lab.** Learners compare defect count and defect rate for two production lines with different volume; identify confounders.

### Case 2: Predictive maintenance investigation

**Business workflow.** Estimate failure risk using validated sensor history and maintenance records; create an inspection recommendation, not an automatic safety-critical shutdown or override.

**Inputs and source of truth.** Vibration, temperature, pressure, runtime, fault codes, asset class, work orders and failure history.

**Model and tools.** Time-series/anomaly model with maintenance planner review; LLM summarizes historical work orders.

**Potential MCP integration.** Read asset condition and service history; create inspection work order draft.

**Failure modes to test.** Sensor drift, data leakage, rare failure labels, missed critical alert, unsafe action.

**Measures.** Unplanned downtime, MTBF, MTTR, maintenance compliance, false negative rate for high-severity events.

**Teaching lab.** Use synthetic sensor trends; evaluate anomaly threshold and discuss why a false negative may be more serious than a false positive.

### Case 3: Production scheduling support

**Business workflow.** Compare proposed production sequence against capacity, changeover, labor, materials and due dates using a scheduling/optimization engine.

**Inputs and source of truth.** Orders, routings, machine capacity, labor shifts, maintenance windows, material availability.

**Model and tools.** Constraint optimization / scheduling system; LLM explains scenario trade-offs; no natural-language-only “optimal schedule.”

**Potential MCP integration.** Read schedule and material availability; create alternate schedule proposal.

**Failure modes to test.** Missing constraints, infeasible schedule, obsolete machine rates, safety or quality constraints omitted.

**Measures.** Schedule adherence, changeover time, throughput, work-in-progress, overtime and late orders.

**Teaching lab.** Learners identify constraints and compare two feasible schedules; justify trade-off rather than trusting a generated optimum.

## 4. Model-selection guidance
Use statistical process control for process behavior, anomaly/predictive models for maintenance when evidence supports them, computer vision for narrowly defined inspection tasks and optimization tools for scheduling. LLMs retrieve and summarize maintenance documentation; they do not replace safety systems.

For any vendor model, compare current model cards, data-processing terms, context constraints, tool support, latency, cost and independent task performance. Do not rely on benchmark headlines alone.

## 5. MCP design opportunities
Potential tools: `get_asset_status`, `get_work_order_history`, `get_quality_lot_summary`, `get_machine_capacity`, `create_inspection_draft`. Keep safety interlocks and control systems outside general-purpose agent authority.

Every MCP tool must have a narrow purpose, strict input schema, authentication, server-side authorization, data minimization, logging and a safe failure path. Treat tool output as untrusted content.

## 6. Industry-specific controls
Machine safety; engineering approval; calibration; validation across operating conditions; model drift; worker consultation; cyber-physical security; traceability; safety-rated controls remain independent; controlled fallback to established operating procedures.

Apply the relevant jurisdiction's laws, professional standards, contractual obligations and internal policies. This guide is educational and does not replace professional or legal advice.

## 7. Performance indicators
OEE; first-pass yield; scrap; defect rate; MTBF; MTTR; unplanned downtime; schedule adherence; changeover time; maintenance false alarm/false negative severity.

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

- [NIST 2026 Roadmap on AI and ML for Smart Manufacturing (3 July 2026)](https://www.nist.gov/publications/2026-roadmap-artificial-intelligence-and-machine-learning-smart-manufacturing) — Covers industrial data, sensing, digital twins, robotics, supply chains, explainability, reliability and safety.
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) — Cross-sector risk framework to complement industrial safety, engineering and quality standards.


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
