# Finance and Accounting: Intensive Professional AI Field Guide

## Learning outcomes
By the end of this guide, learners can map one business process, choose an appropriate AI/model pattern, design a controlled workflow, evaluate outputs and explain what must remain a human decision.

## 1. Professional context and value
Protect the integrity of financial records while improving close speed, visibility, planning and control.

**Roles covered:** AP/AR specialists, payroll administrators, accountants, management accountants, treasury analysts, financial analysts, controllers, tax teams and CFO offices.

## 2. Recommended technology stack
Excel for structured analysis; Power Query for repeatable data shaping; Power BI for governed measures; Word for report drafts; Power Automate/AI Builder for document intake where approved; ERP/accounting system as the transaction system of record; an approved LLM for explanations and drafts.

A tool's presence in this guide is a suggested fit, not a statement that every feature is included in every subscription or available in every region. Check product documentation, licensing, data handling and tenant controls before deployment.

## 3. Detailed use cases and worked scenarios

### Case 1: Accounts-payable invoice intake

**Business workflow.** Incoming invoices are extracted into a staging table. Rules validate vendor identity, invoice number, currency, arithmetic, PO and goods receipt. Exceptions go to AP; successful matches go through delegation-of-authority approval before posting.

**Inputs and source of truth.** Invoice PDFs, vendor master, PO lines, receipt records, tax rules, duplicate history.

**Model and tools.** Document AI / OCR extraction model + deterministic validation rules + LLM only for exception explanation; workflow automation for routing.

**Potential MCP integration.** Read-only vendor/PO/receipt lookup; create an invoice-review case; retrieve approval policy. Avoid a tool that directly pays vendors.

**Failure modes to test.** Invoice extraction misses decimal separators or reads a PO number incorrectly; duplicate invoice is paid twice; model misinterprets a tax line.

**Measures.** Field-level exact-match rate, duplicate catch rate, exception precision, AP cycle time, false-positive rate, amount of human rework.

**Teaching lab.** Build 12 synthetic invoices including duplicate, poor scan, mismatch, currency conflict and missing PO. Measure extraction field accuracy and design exception routing.

### Case 2: Month-end variance analysis

**Business workflow.** Load ledger actuals and budget, validate account mapping and period, calculate variances deterministically, generate an exception schedule and use an LLM to draft commentary from approved evidence.

**Inputs and source of truth.** Trial balance, budget, prior period, account dictionary, materiality threshold, owner notes.

**Model and tools.** Excel formulas/Power Query for calculations; Power BI semantic model for governed metrics; LLM for narrative; optional retrieval over approved accounting policy.

**Potential MCP integration.** Read-only general-ledger query, retrieve account definitions, retrieve close checklist.

**Failure modes to test.** Narrative invents a reason for overspend; negative signs invert meaning; totals do not reconcile; stale budget is used.

**Measures.** Reconciliation differences, close cycle time, material variance coverage, unsupported-claim rate, reviewer edits.

**Teaching lab.** Provide ledger and budget CSV. Learners calculate amount and percent variance, identify 3 material variances and draft only evidence-supported commentary.

### Case 3: Cash-flow forecast and scenario planning

**Business workflow.** Build baseline cash receipts/payments using dated history and known obligations; compare scenario assumptions; present ranges and key drivers for treasury review.

**Inputs and source of truth.** AR aging, AP aging, payroll schedule, debt schedule, bank balances, forecast assumptions, seasonality.

**Model and tools.** Forecasting/statistical model or spreadsheet scenario engine; LLM explains scenarios, not calculates the source forecast; Power BI for trends.

**Potential MCP integration.** Read-only cash position and aging; retrieve approved forecast assumptions; create draft scenario memo.

**Failure modes to test.** Overfitting, unrecorded one-off receipts, double-counted liabilities, false precision and confusing forecast with committed cash.

**Measures.** Forecast bias, MAE by horizon, cash shortfall warning lead time, forecast revision rate.

**Teaching lab.** Compare naive baseline vs seasonal forecast on held-out historical periods; learners must explain uncertainty and disclose assumptions.

## 4. Model-selection guidance
Do not use a chat model as a ledger. Use deterministic formulas, SQL or ERP controls for amounts and postings; document AI for extraction; LLMs for explanation and draft narrative; statistical models for forecast tasks; retrieval for policy and account definitions.

For any vendor model, compare current model cards, data-processing terms, context constraints, tool support, latency, cost and independent task performance. Do not rely on benchmark headlines alone.

## 5. MCP design opportunities
Possible MCP server tools: `get_invoice_status`, `get_purchase_order`, `get_receipt_status`, `get_account_definition`, `get_close_checklist`. Start read-only. A later workflow may `create_review_case` or `draft_journal_for_approval`; it must never bypass the ERP approval chain or directly initiate payment without a separately governed payment control.

Every MCP tool must have a narrow purpose, strict input schema, authentication, server-side authorization, data minimization, logging and a safe failure path. Treat tool output as untrusted content.

## 6. Industry-specific controls
Segregation of duties; maker-checker approval; no autonomous journal posting or payment; immutable source exports; ledger reconciliation; role-based access; currency/date/sign validation; tax and local accounting-rule review by qualified staff; audit trail; model and prompt versioning; retention and data-residency review.

Apply the relevant jurisdiction's laws, professional standards, contractual obligations and internal policies. This guide is educational and does not replace professional or legal advice.

## 7. Performance indicators
Close duration; unreconciled balance count/value; days-sales-outstanding; days-payables-outstanding; invoice exception rate; duplicate detection recall; forecast bias/MAE; manual rework hours; audit adjustments; percentage of explanations supported by evidence.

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

- [Financial Stability Board — Sound Practices for Responsible Adoption of AI (15 October 2026)](https://www.fsb.org/2026/10/sound-practices-for-responsible-adoption-of-artificial-intelligence-ai-final-report/) — Financial-sector governance, model selection, data quality, explainability, performance, human oversight and third-party risk. This guidance is financial-sector specific.
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) — A cross-sector risk-management framework; it does not replace accounting standards or financial regulation.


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
