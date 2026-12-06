# Hospitality, Restaurants and Tourism: Intensive Professional AI Field Guide

## Learning outcomes
By the end of this guide, learners can map one business process, choose an appropriate AI/model pattern, design a controlled workflow, evaluate outputs and explain what must remain a human decision.

## 1. Professional context and value
Improve guest experience, operational planning, purchasing and service communication while protecting guest information, food safety and service accuracy.

**Roles covered:** Hotel managers, restaurant managers, front office, reservations, chefs, purchasing, revenue managers, housekeeping and guest relations.

## 2. Recommended technology stack
Property management system (PMS), POS and booking engine as systems of record; workforce and inventory tools; Excel/Power BI; LLM for guest-response drafts and feedback themes; forecast models for occupancy/demand; approved workflow for service recovery.

A tool's presence in this guide is a suggested fit, not a statement that every feature is included in every subscription or available in every region. Check product documentation, licensing, data handling and tenant controls before deployment.

## 3. Detailed use cases and worked scenarios

### Case 1: Guest inquiry and service response

**Business workflow.** Retrieve approved property information and current reservation details, then draft a response for staff confirmation. Verify availability before making a booking promise.

**Inputs and source of truth.** Property services, room/restaurant availability, cancellation policy, guest request, language preference, booking record.

**Model and tools.** RAG over approved property knowledge + LLM response draft; deterministic booking engine for availability.

**Potential MCP integration.** Read reservation and availability visible to agent; create reply draft; booking changes/refunds require authorized confirmation.

**Failure modes to test.** Invented availability, incorrect fees, allergen misinformation, exposure of guest profile, missed special request.

**Measures.** Response time, booking conversion, complaint rate, incorrect promise rate, guest satisfaction.

**Teaching lab.** Learners respond to five synthetic guest questions; one asks about an allergen and must be escalated to a verified source.

### Case 2: Demand, staffing and purchasing forecast

**Business workflow.** Use booking/POS history, local events and seasonality to create occupancy or covers scenarios; compare to staffing and inventory constraints.

**Inputs and source of truth.** Occupancy/covers, reservations, historical demand, events calendar, staffing rules, supplier lead times, stock counts.

**Model and tools.** Time-series forecast + optimization/rostering tool; LLM explains scenarios but does not calculate staffing legality.

**Potential MCP integration.** Read occupancy and stock position; create staffing/purchase proposal.

**Failure modes to test.** Event data missing, cancellations, staff labor rule breach, stock shelf life, over-ordering.

**Measures.** Forecast error, labor cost %, food cost %, waste, service wait, stockout rate.

**Teaching lab.** Build high/base/low demand scenarios and identify assumptions affecting staffing and stock order.

### Case 3: Menu profitability and guest feedback

**Business workflow.** Analyze sales mix, recipe cost and guest feedback to create a menu engineering review for chef/manager.

**Inputs and source of truth.** POS item sales, recipe bill of materials, purchase price, portion cost, menu price, reviews.

**Model and tools.** SQL/Excel for contribution margin and sales mix; NLP topic grouping for reviews; LLM narrative.

**Potential MCP integration.** Read aggregated item sales and recipe costs; create menu review draft.

**Failure modes to test.** Incorrect recipe yields, missing waste/discounts, review spam, raw sales mistaken for profit.

**Measures.** Contribution margin, item mix, food cost %, waste, guest sentiment themes, repeat orders.

**Teaching lab.** Learners calculate contribution margin and classify high-volume/low-margin versus low-volume/high-margin items.

## 4. Model-selection guidance
Use booking/POS systems for availability and transactions, forecasting for demand, optimization for staffing within labor rules, spreadsheet calculations for recipe margin, and LLM/RAG for draft guest communication and feedback summaries.

For any vendor model, compare current model cards, data-processing terms, context constraints, tool support, latency, cost and independent task performance. Do not rely on benchmark headlines alone.

## 5. MCP design opportunities
Potential tools: `get_booking_availability`, `get_reservation_summary`, `get_property_policy`, `get_menu_allergen_source`, `get_inventory_position`, `create_guest_reply_draft`. A reservation or payment action must go through the PMS/booking platform's authenticated transaction and confirmation flow.

Every MCP tool must have a narrow purpose, strict input schema, authentication, server-side authorization, data minimization, logging and a safe failure path. Treat tool output as untrusted content.

## 6. Industry-specific controls
Guest privacy; payment security; allergy and food-safety verification; accurate pricing and cancellation terms; consent for messages; accessibility and language review; staff approval of booking and compensation changes.

Apply the relevant jurisdiction's laws, professional standards, contractual obligations and internal policies. This guide is educational and does not replace professional or legal advice.

## 7. Performance indicators
Occupancy; RevPAR where relevant; average check; covers; table turns; booking conversion; food cost; waste; labor cost; guest satisfaction; response and complaint resolution time.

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

- [OECD — Artificial Intelligence and Tourism (18 December 2024)](https://www.oecd.org/en/publications/artificial-intelligence-and-tourism_3f9a4d8d-en.html) — Sector policy paper on AI opportunities and risks for tourism businesses, destinations and travellers, including consumer data protection, workforce impacts and SME readiness.
- [OECD — OECD Tourism Trends and Policies 2026](https://www.oecd.org/en/publications/2026/06/oecd-tourism-trends-and-policies-2026_13326fe2/full-report/tourism-trends-performance-and-outlook_e87d10cf.html) — Current discussion of AI in visitor services, operations, data-driven decisions and destination management.
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) — Cross-sector reference for responsible use. Guest privacy, payment security, food safety, allergen and consumer rules remain separately applicable.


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
