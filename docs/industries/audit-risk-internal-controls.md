# Audit, Risk Management and Internal Controls: AI Field Guide

## Learning outcomes
Learners can distinguish audit evidence from AI-generated explanations, design risk-based testing, assess model and third-party risk, and define an independent assurance approach.

## Professional context
Internal audit, external audit, enterprise risk, compliance testing, fraud-risk and internal-control teams can use AI to organize evidence and prioritize tests. AI does not itself establish that a control operated effectively.

### Case 1: Population analytics and exception triage
**Workflow:** obtain a complete and reconciled population; validate fields and period; apply deterministic tests and anomaly methods; select samples; inspect source evidence; document results and limitations. A model's anomaly score is not a finding of fraud.

**Tools/model pattern:** SQL/Excel/Power Query for population validation; statistics and anomaly detection for screening; LLM for procedure drafting and evidence summaries; audit management system for workpapers.

**Prompt:** “Analyze this synthetic purchase ledger for duplicate invoice IDs, weekend postings, split transactions just below an approval threshold and unusual vendor changes. Return record IDs, test logic, evidence fields and limitations. Do not label any record as fraud; call them exceptions requiring investigation.”

### Case 2: Control design and evidence mapping
Map each control objective to owner, frequency, system, evidence, population, test procedure and exception criteria. RAG can retrieve approved control descriptions; reviewers independently test operating effectiveness.

### Case 3: Model-risk and AI governance audit
Review inventory of AI use cases, model/provider approvals, data lineage, access permissions, prompt/version management, evaluation, monitoring, incidents, third-party oversight and human oversight. Sample high-risk decisions end-to-end.

## Candidate MCP tools
Read-only tools such as `get_control_description`, `get_control_owner`, `search_workpaper_index` and `get_model_inventory_record`. Workpapers and findings are sensitive; do not expose unrestricted audit evidence or allow a model to sign off testing.

## Controls
Independence, objectivity, confidentiality, evidence provenance, complete population validation, reproducibility, review notes, approved retention and separation of audit preparation from management's control operation.

## Teaching exercise
Provide a synthetic ledger with planted exceptions and a control matrix. Learners must specify population completeness checks, test logic, sample selection, evidence required, false-positive handling and report wording that distinguishes fact, risk and conclusion.

## KPIs
Test cycle time, population validation exceptions, workpaper review points, repeat findings, remediation age, coverage of high-risk controls and false-positive burden.

## Research anchors
Use the NIST AI Risk Management Framework and GenAI Profile as risk-management references; refer to the Financial Stability Board's 2026 practices for AI use in financial institutions where relevant; and consult the IIA's current AI governance resources. These frameworks guide governance but do not replace local professional standards.


## Research and further reading

The resources below support selected governance and technical considerations. They are not substitutes for local professional rules or sector regulation.

- [The IIA — AI Governance Best Practices (20 November 2026)](https://www.theiia.org/en/content/artificial-intelligence/tools/governance-best-practices/) — Internal audit resource on lifecycle governance, data/model governance, accountability and independent assurance.
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) — Framework for evaluating AI risk management and controls.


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
