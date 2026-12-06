# 19. Models in Practice: A Vendor-Neutral Hands-on Guide

## Purpose
This chapter teaches a repeatable workflow across hosted assistants, Microsoft Copilot experiences, APIs and open-weight models. It deliberately avoids naming a “best model”: model versions, access, features, licensing and context limits change. Use the live model catalogues in `references/model-landscape.md` when selecting a current model.

## 1. General-purpose hosted assistants
Examples include ChatGPT, Claude and Gemini. The exact interface and privacy options vary by product, plan and organization.

**How to use them professionally:**
1. Confirm the service is approved for the data classification.
2. Select the suitable model or mode if the product exposes a choice.
3. Give the objective, context, source files, constraints and output shape.
4. Ask the assistant to identify missing information before analysis.
5. Request citations to the supplied sources, including page/section where possible.
6. Verify calculations, references, policy interpretations and commitments.
7. Save the approved output to the system of record, not just the chat.

**Good starter task:** summarize a public annual report into themes and questions. A second person verifies each material fact against the original.

## 2. Microsoft Copilot experiences
Microsoft Copilot experiences can appear in Microsoft 365 applications and other Microsoft surfaces. Branding, plan names and capabilities may change: some Microsoft documentation now uses the name “Microsoft Copilot” where older material referred to Microsoft 365 Copilot. Verify the precise experience and licence in the tenant and admin centre.

**How to use:**
- In Excel, prepare a clean table with headers, units and period; ask for analysis with formulas and assumptions; reconcile results.
- In Word, provide approved source text and request a draft with placeholders for gaps.
- In PowerPoint, ask for a storyline and review it before generating slides; ensure facts and speaker notes trace to sources.
- In Outlook, request a draft or summary; confirm recipients, attachments, promises and confidentiality.
- In Teams, verify transcripts and action assignments with participants.
- In Power BI, prepare a certified semantic model and test AI-generated measures/questions against known answers. Confirm capacity, admin and region requirements for the exact Copilot experience.

Microsoft states that its Microsoft 365 commercial Copilot data protections include permission-aware Microsoft Graph access and that prompts, responses and Graph data accessed by Microsoft 365 Copilot are not used to train foundation LLMs. Treat this as a vendor commitment for the documented service, not a substitute for internal permission hygiene, configuration review or contract due diligence.

## 3. API-based model access
API integration is suitable when the organization needs repeatable workflows, structured outputs, integration, audit logs, model routing or a custom user interface.

**Typical steps:**
1. Define application owner and use case.
2. Select an API provider and model from the live catalogue.
3. Use server-side secrets management and authentication.
4. Construct prompts using approved context only.
5. Request a structured output schema where the API supports it.
6. Validate response schema, values and business constraints.
7. Execute tools only after authorization and any required approval.
8. Log version, prompt ID, tool calls, output quality and cost with sensitive content redacted.

Do not put API keys in a browser app, spreadsheet, shared notebook or source repository.

## 4. Open-weight or self-hosted models
Self-hosting may help with deployment control, local processing, customization or cost predictability at scale. It also creates obligations: hardware, security patching, inference serving, monitoring, evaluations, model updates, licensing, abuse handling and incident response. Review the exact model licence and acceptable-use policy; “open-weight” is not equivalent to unrestricted open source.

## 5. Specialist models and tools

| Need | Consider | Validate |
|---|---|---|
| Invoice extraction | OCR/document AI | Field accuracy by scan type, language, tax layout |
| Speech transcription | Speech model | Accent/noise/technical vocabulary, consent |
| Semantic search | Embedding model | Retrieval recall across industry language |
| Relevance ordering | Reranker | Ranking against judged queries |
| Visual inspection | Computer vision | Lighting, calibration, class-specific false negatives |
| Demand forecast | Statistical/time-series model | Back-test, bias, seasonal drift |
| Route planning | Optimization solver | Capacity/time windows and feasibility |
| Fraud/exception screening | Rules + statistical/ML screening | Precision/recall, explainability, investigator validation |

## 6. A consistent prompt for model comparison

```text
Task: classify each synthetic service ticket into one approved category.
Allowed labels: billing, delivery, product fault, account access, other, uncertain.
Return strict JSON with ticket_id, label, evidence_span, uncertainty_reason.
Do not infer protected traits or decide compensation.
If the ticket is ambiguous, use uncertain.
Test every ticket independently; do not use labels from the filename.
```

Run exactly the same dataset and evaluation rules across candidates. Measure class-level results, high-impact error rate, abstention, latency, cost and reviewer corrections.

## 7. When to switch model or system
- If the output is factually ungrounded: improve retrieval/source quality before blindly changing model.
- If arithmetic is wrong: use formulas, code or a database query.
- If extraction is poor: improve scanning and document extraction, not prompt wording alone.
- If the task is constrained classification: try a smaller classifier or constrained model and test it.
- If tool use fails: inspect schemas, permissions, server behavior and tool descriptions.
- If the model is too slow/costly: reduce context, cache stable prefixes, use smaller models on low-risk steps, or move deterministic stages outside the model.
