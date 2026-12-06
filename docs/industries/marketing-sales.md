# Marketing, Sales and Customer Growth: Intensive Professional AI Field Guide

## Learning outcomes
By the end of this guide, learners can map one business process, choose an appropriate AI/model pattern, design a controlled workflow, evaluate outputs and explain what must remain a human decision.

## 1. Professional context and value
Improve customer understanding and commercial execution without misleading audiences or misusing personal data.

**Roles covered:** Marketing specialists, content creators, campaign managers, sales development representatives, account executives, revenue operations and brand managers.

## 2. Recommended technology stack
CRM and marketing automation as system of record; LLM for ideation and drafts; image/video tools under brand and rights rules; Excel/BI for attribution and funnel analysis; workflow automation for campaign review; analytics/experimentation platform for measurement.

A tool's presence in this guide is a suggested fit, not a statement that every feature is included in every subscription or available in every region. Check product documentation, licensing, data handling and tenant controls before deployment.

## 3. Detailed use cases and worked scenarios

### Case 1: Campaign planning and content production

**Business workflow.** Build a content brief from approved product facts and audience research, create variants and route claims, accessibility and brand reviews before publication.

**Inputs and source of truth.** Approved product specification, brand guide, target audience, channel limits, customer research and approved claims.

**Model and tools.** LLM for drafts/variants; image model for original concept visuals where permitted; analytics model evaluates outcomes.

**Potential MCP integration.** Retrieve approved product facts and brand rules; create draft content ticket; no auto-publish without content owner approval.

**Failure modes to test.** Fabricated product benefit, misleading comparison, copyrighted style/asset risk, accessibility gaps, synthetic endorsements.

**Measures.** Time to approved asset, correction rate, engagement, qualified traffic, conversion, complaint and takedown rate.

**Teaching lab.** Produce three versions of one factual message for distinct channels. Learners annotate claims needing substantiation and accessibility checks.

### Case 2: Lead triage and sales research

**Business workflow.** Summarize lead information from authorized CRM records and identify missing qualification details using a transparent rubric.

**Inputs and source of truth.** CRM account data, consent status, firmographic data, lead source, sales qualification criteria.

**Model and tools.** Rules/CRM scoring for defined fields; LLM for account brief; predictive propensity only after validation and bias review.

**Potential MCP integration.** Read authorized account/lead records; create call prep draft; create CRM note only after seller approval.

**Failure modes to test.** Unlawful profiling, stale data, hallucinated company facts, unauthorized enrichment, incorrect lead owner.

**Measures.** Lead response time, qualification rate, conversion, data completeness, seller override, opt-out rate.

**Teaching lab.** Learners prepare a sales call brief from a fictional CRM account and mark facts, assumptions and questions separately.

### Case 3: Sales performance and forecast review

**Business workflow.** Analyze pipeline stages, ageing and conversion by segment; generate risk questions and scenario summaries for sales manager.

**Inputs and source of truth.** CRM opportunities, stage definitions, historical win rates, close dates, forecast categories, quotas.

**Model and tools.** BI and statistical forecast baseline; LLM narrative; structured CRM data for exact metrics.

**Potential MCP integration.** Read pipeline metrics and sales stage definitions; create forecast review note draft.

**Failure modes to test.** Double counting, stale close dates, sandbagging, stage inconsistency and false causal explanations.

**Measures.** Forecast error/bias, pipeline coverage, stage conversion, opportunity ageing, sales cycle, gross margin.

**Teaching lab.** Calculate pipeline by stage, compare with prior month and identify 5 opportunities requiring human confirmation; no invented close probability.

## 4. Model-selection guidance
Use LLMs for first drafts, content variants and account brief summaries. Use analytics and controlled experiments for campaign lift. Use CRM or validated statistical scoring for sales propensity; ensure the model is explainable and appropriate to the context.

For any vendor model, compare current model cards, data-processing terms, context constraints, tool support, latency, cost and independent task performance. Do not rely on benchmark headlines alone.

## 5. MCP design opportunities
Potential read tools: `get_product_facts`, `get_brand_guidelines`, `get_account_summary`, `get_campaign_metrics`, `get_consent_status`. Draft tools: `create_content_review_draft`, `create_crm_note_draft`. Publication, email sends, customer profiling and CRM changes require consent checks and authorized review.

Every MCP tool must have a narrow purpose, strict input schema, authentication, server-side authorization, data minimization, logging and a safe failure path. Treat tool output as untrusted content.

## 6. Industry-specific controls
Substantiate claims; consent and privacy; suppression/opt-out lists; review synthetic media; copyright and trademark; platform rules; accessibility; fair targeting; clear disclosure where applicable; human approval of public claims.

Apply the relevant jurisdiction's laws, professional standards, contractual obligations and internal policies. This guide is educational and does not replace professional or legal advice.

## 7. Performance indicators
Qualified lead rate; conversion; acquisition cost; revenue and margin contribution; forecast accuracy; content cycle time; campaign incremental lift; unsubscribe/complaint rate; CRM data quality.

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

- [U.S. Federal Trade Commission — Advertising and Marketing Basics](https://consumer.ftc.gov/business-guidance/advertising-marketing) — U.S. baseline: advertising claims must be truthful, not deceptive or unfair, and evidence-based. This is general advertising guidance, not an AI-specific rule; check the relevant jurisdiction and sector rules.
- [European Commission — AI Act Article 50 transparency guidelines](https://digital-strategy.ec.europa.eu/en/library/guidelines-transparency-obligations-providers-and-deployers-ai-systems) — EU guidance published 20 July 2026 on transparency obligations for relevant AI-generated content and interactive systems. Applicability depends on the system and use.
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) — General source for governing AI risks and trustworthy deployment. Marketing claims, consumer protection, privacy, advertising and platform rules still need jurisdiction-specific review.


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
