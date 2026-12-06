# Logistics, Transport and Supply Chain: Intensive Professional AI Field Guide

## Learning outcomes
By the end of this guide, learners can map one business process, choose an appropriate AI/model pattern, design a controlled workflow, evaluate outputs and explain what must remain a human decision.

## 1. Professional context and value
Improve flow of goods and service reliability while respecting capacity, safety, inventory policy and cost constraints.

**Roles covered:** Logistics coordinators, warehouse managers, demand planners, fleet managers, dispatchers, freight forwarders, supply-chain analysts and operations directors.

## 2. Recommended technology stack
ERP/WMS/TMS as records of truth; Excel/Power Query for analysis; Power BI for operations KPIs; route optimization or transport planning engines for routing; LLM for exception summaries and SOP search; workflow automation for alerts.

A tool's presence in this guide is a suggested fit, not a statement that every feature is included in every subscription or available in every region. Check product documentation, licensing, data handling and tenant controls before deployment.

## 3. Detailed use cases and worked scenarios

### Case 1: Inventory replenishment exception desk

**Business workflow.** Calculate stock cover and lead-time demand using approved formulas; include open purchase orders, safety stock, MOQ and service policy; rank exceptions for planner review.

**Inputs and source of truth.** SKU/location inventory, historical demand, forecast, open POs, lead times, safety stock, MOQ, shelf life.

**Model and tools.** Time-series demand forecast + deterministic inventory policy calculation + LLM-generated daily narrative.

**Potential MCP integration.** Read inventory position, open purchase orders, supplier lead time and item master; create replenishment recommendation draft only.

**Failure modes to test.** Unit mismatch, stale stock, double-counted inbound, forecast drift, seasonal spikes, supplier delay.

**Measures.** Stockout rate, inventory days, fill rate, excess/obsolete inventory, forecast WAPE, planner override rate.

**Teaching lab.** Use sample data to compare simple lead-time demand and reorder point including safety stock. Learners identify missing inputs before recommending a purchase.

### Case 2: Late shipment investigation

**Business workflow.** Combine scans, planned milestones, carrier performance and approved external conditions; classify likely exception type and prepare customer-service briefing.

**Inputs and source of truth.** Shipment events, promised date, carrier SLA, route legs, facility cut-offs, incident codes.

**Model and tools.** Rules for SLA breach + classification model for exception grouping + LLM for summary; optimization engine if route changes are considered.

**Potential MCP integration.** Read shipment details, tracking events and carrier SLA; create an investigation ticket; no autonomous rerouting.

**Failure modes to test.** Untrusted event note prompt injection, conflicting timestamps/time zones, missing scan, incorrectly inferred cause.

**Measures.** On-time-in-full, delay detection lead time, false alert rate, dwell time, claims rate, customer notification accuracy.

**Teaching lab.** Learners investigate three late deliveries; distinguish confirmed scan facts from hypotheses; draft an escalation note with citations.

### Case 3: Fleet fuel and maintenance analytics

**Business workflow.** Detect unusual fuel use, downtime and maintenance intervals by vehicle class, route and workload; prioritize inspection, not automatically ground or dispatch vehicles.

**Inputs and source of truth.** Fuel transactions, odometer, vehicle type, route, payload, maintenance history, fault codes.

**Model and tools.** Anomaly detection / regression + deterministic rules + LLM for work-order summary; OEM telematics analytics where available.

**Potential MCP integration.** Read vehicle status, service schedule and fault history; create maintenance request draft.

**Failure modes to test.** Fuel card errors, odometer mismatch, route/load confounders, false anomaly and safety-critical missed alert.

**Measures.** Fuel per km/tonne-km, vehicle utilization, breakdown frequency, mean time to repair, unscheduled downtime.

**Teaching lab.** Use synthetic fleet data to identify outliers; learners must propose validation checks before labeling a driver or vehicle as an issue.

## 4. Model-selection guidance
Use forecasting models for demand, optimization solvers for route/schedule decisions and deterministic policy calculations for replenishment. LLMs are well suited to summarizing exceptions, locating SOPs and drafting communications—not computing an optimum from narrative alone.

For any vendor model, compare current model cards, data-processing terms, context constraints, tool support, latency, cost and independent task performance. Do not rely on benchmark headlines alone.

## 5. MCP design opportunities
Candidate read tools: `get_inventory_position`, `get_open_purchase_orders`, `get_shipment_events`, `get_vehicle_maintenance`, `get_carrier_sla`. Draft tools: `create_exception_ticket`, `draft_replenishment_review`. Route change, purchase order release and dispatch should require explicit operational approval.

Every MCP tool must have a narrow purpose, strict input schema, authentication, server-side authorization, data minimization, logging and a safe failure path. Treat tool output as untrusted content.

## 6. Industry-specific controls
Validate units, time zones, scan completeness, master data and stock balances; protect customer/driver data; define safety escalation; maintain manual dispatch fallback; evaluate route constraints and local regulations; do not infer driver fault from noisy metrics.

Apply the relevant jurisdiction's laws, professional standards, contractual obligations and internal policies. This guide is educational and does not replace professional or legal advice.

## 7. Performance indicators
OTIF; fill rate; stockout frequency; inventory turns; forecast error; dock-to-stock time; order cycle time; cost per shipment; fuel per distance/tonne-km; vehicle utilization; on-time departures; claims and damage rate.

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

- [OECD — AI in manufacturing and logistics optimisation](https://www.oecd.org/en/publications/progress-in-implementing-the-european-union-coordinated-plan-on-artificial-intelligence-volume-2_3ac96d41-en/full-report/ai-in-manufacturing_5df4a60d.html) — Describes AI opportunities and limits in logistics, freight flow coordination and transport optimization in manufacturing supply chains. Its context is primarily industrial supply chains, not a universal transport standard.
- [NIST 2026 Roadmap on AI and ML for Smart Manufacturing](https://www.nist.gov/publications/2026-roadmap-artificial-intelligence-and-machine-learning-smart-manufacturing) — Includes industrial data, supply-chain and logistics optimization, trustworthy operation and integration challenges; it is broader than transport logistics.
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) — Useful for lifecycle risk, monitoring and accountability.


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
