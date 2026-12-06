# Customer Service and Contact Centres: Intensive Professional AI Field Guide

## Learning outcomes
By the end of this guide, learners can map one business process, choose an appropriate AI/model pattern, design a controlled workflow, evaluate outputs and explain what must remain a human decision.

## 1. Professional context and value
Improve resolution quality and service speed while maintaining empathy, accuracy, privacy and escalation for sensitive cases.

**Roles covered:** Contact-centre agents, service desk analysts, complaint handlers, customer experience managers, quality assurance and knowledge managers.

## 2. Recommended technology stack
CRM/ticketing system; approved knowledge base; speech-to-text and conversation analytics; LLM for summaries and response drafts; classification models for routing; Power BI for SLA reporting; workflow for escalation.

A tool's presence in this guide is a suggested fit, not a statement that every feature is included in every subscription or available in every region. Check product documentation, licensing, data handling and tenant controls before deployment.

## 3. Detailed use cases and worked scenarios

### Case 1: Ticket triage and routing

**Business workflow.** Classify new tickets using a controlled taxonomy, extract priority indicators, and route uncertain/sensitive issues to trained agents.

**Inputs and source of truth.** Ticket text, account context, priority policy, product/service taxonomy, SLA definitions.

**Model and tools.** Small/fast classifier or LLM structured output + rules for priority; agent confirms urgent categories.

**Potential MCP integration.** Read ticket and account context; create routing recommendation; no automatic closure/refund.

**Failure modes to test.** Misclassification of safety/fraud/vulnerability, prompt injection in customer text, biased routing, false certainty.

**Measures.** Per-class precision/recall, urgent-case recall, first response, misroute rate, SLA attainment.

**Teaching lab.** Build 20 synthetic tickets with five classes and two urgent edge cases; compute confusion matrix and discuss false negatives.

### Case 2: Agent assist and knowledge retrieval

**Business workflow.** Retrieve current approved answer passages and prepare a response draft tailored to the customer, showing source and policy version.

**Inputs and source of truth.** Approved knowledge base, current service policy, customer order/ticket data with authorized scope.

**Model and tools.** RAG with metadata filters + LLM draft + human agent send.

**Potential MCP integration.** Search approved articles, retrieve one customer order visible to agent, draft response.

**Failure modes to test.** Wrong policy version, overpromised remedy, exposure across accounts, outdated article, unsafe customer instruction.

**Measures.** Grounded answer rate, first-contact resolution, handling time, correction rate, customer satisfaction.

**Teaching lab.** Learners answer five customer questions using synthetic policy docs, cite source sections, and abstain for two unsupported cases.

### Case 3: Complaint trend and root-cause investigation

**Business workflow.** Cluster complaints, identify recurring themes and compare rates by product/service over time, then create an investigation brief.

**Inputs and source of truth.** Complaint records, product/service volume denominators, issue codes, time, resolution and satisfaction.

**Model and tools.** Topic classification/clustering + BI/statistical rate analysis; LLM summarizes themes after counts are validated.

**Potential MCP integration.** Read anonymized complaint aggregates; create quality investigation draft.

**Failure modes to test.** Raw counts mistaken for rates, sampling bias, sensitive data leakage, model invents causal root cause.

**Measures.** Complaint rate per transaction, repeat contact, reopen rate, resolution time, customer effort and verified root causes.

**Teaching lab.** Learners compare two products with different sales volume and explain why complaint counts alone are misleading.

## 4. Model-selection guidance
Use classification for routing, RAG to ground policy responses, speech models for transcription, and BI for performance. General LLM drafting should be agent-assist first, not autonomous customer-facing communication, until a specific low-risk use case passes rigorous testing.

For any vendor model, compare current model cards, data-processing terms, context constraints, tool support, latency, cost and independent task performance. Do not rely on benchmark headlines alone.

## 5. MCP design opportunities
Candidate tools: `search_knowledge_article`, `get_ticket_summary`, `get_order_status`, `get_sla_policy`, `create_escalation_draft`. Refunds, account changes, service termination and outbound messages require authorized workflows and human approval.

Every MCP tool must have a narrow purpose, strict input schema, authentication, server-side authorization, data minimization, logging and a safe failure path. Treat tool output as untrusted content.

## 6. Industry-specific controls
Identity verification; account-level authorization; secure payment handling; vulnerability and emergency escalation; approved knowledge sources; complaint fairness; call-recording notice/consent under local rules; human handoff and audit logs.

Apply the relevant jurisdiction's laws, professional standards, contractual obligations and internal policies. This guide is educational and does not replace professional or legal advice.

## 7. Performance indicators
First response time; resolution time; first-contact resolution; reopen rate; misroute rate; SLA attainment; customer satisfaction; escalation recall; agent correction rate.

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

- [European Commission — Transparency obligations under Article 50 of the AI Act](https://digital-strategy.ec.europa.eu/en/faqs/transparency-obligations-under-article-50-ai-act) — Explains when people interacting directly with an AI system should be informed in the EU context. Confirm scope, exceptions and current legal guidance.
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) — Useful for risk, monitoring, transparency and human oversight in customer-facing AI workflows.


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
