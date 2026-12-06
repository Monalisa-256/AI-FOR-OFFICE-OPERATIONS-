# 23. Model Usage Recipes: Choosing, Accessing and Applying Real Models

**Catalogue snapshot date: 6 December 2026.** Model names and API identifiers are time-sensitive. This chapter is a practical orientation, not a permanent ranking. Verify exact IDs, region, account eligibility, limits, tool support, privacy terms and lifecycle status in the vendor documentation before use.

## 1. First choose the model pattern

| Work requirement | First pattern to evaluate | Example model/system families | Why this pattern fits | What to verify |
|---|---|---|---|---|
| Write, summarize, explain | General-purpose LLM | OpenAI GPT, Anthropic Claude, Google Gemini, Mistral | Strong language and document assistance | Grounding, factuality, style, privacy, context |
| Difficult multi-step analysis | Reasoning-oriented model | Higher-reasoning options in GPT/Claude/Gemini families | Allocate more reasoning effort to complex analysis | Cost, latency, repeatability, error severity |
| High-volume classification | Smaller/faster model or classifier | Compact GPT/Claude/Gemini/Mistral models; task-specific classifier | Lower cost and latency may suit bounded tasks | Per-class precision/recall, abstention, bias |
| Image/PDF understanding | Multimodal or document AI | Vision-capable LLM, OCR/document extraction system | Reads layout and visual content | Table/scan quality, language and field-level accuracy |
| Long document or policy search | RAG + LLM | Embeddings, hybrid search, reranker and a generator | Finds current evidence without pasting every file | Retrieval recall, permissions, versions, citations |
| Invoice extraction | Document AI/OCR + deterministic validation | AI Builder, Mistral OCR, specialist IDP | Structured fields and repeatable validation | Exact match, decimal/currency handling, exception rates |
| Transcription | Speech model | GPT speech/transcribe models, Gemini Audio, Voxtral, Meta transcription tools | Speech-specific processing | Language/accent/noise, diarization and consent |
| Forecasting | Statistical/time-series model | Forecast engine, Python/R libraries or ERP planning model | Numeric prediction with back-testing | Data leakage, bias, uncertainty, seasonal drift |
| Route/schedule optimization | Operations research solver | Vehicle-routing, rostering or scheduling engine | Enforces hard constraints | Feasibility, objective validity, operational constraints |

**Teaching point:** do not ask a language model to do the job of a ledger, calculator, database, OCR benchmark, forecasting model or route optimizer when a deterministic or domain-specific tool is more appropriate.

## 2. Dated examples from live vendor catalogues

These examples were checked against provider documentation on the review date. They are candidates for evaluation, not a quality ranking.

| Provider | Documented catalogue examples | Typical evaluation route |
|---|---|---|
| OpenAI | GPT-6.2 Astra (`gpt-6.2-astra`), GPT-6.2 Sol (`gpt-6.2-sol`), GPT-6.1 Terra (`gpt-6.1-terra`), GPT-6 Luna (`gpt-6-luna`); specialist image, audio, transcription and other models | Try a flagship model for complex analysis, a balanced model for normal office tasks and a fast model for bounded high-volume work; check API/product availability and tools |
| Anthropic | Claude Fable 5.2, Opus 5.5, Sonnet 5.5 and Haiku 5.5 | Evaluate Opus/Sonnet for knowledge work; Fable for demanding reasoning/long-horizon agent tasks; Haiku for fast classification/extraction/routing; verify each task |
| Google | Gemini 4 Carbon, Neon and Hydrogen in the current API catalogue, alongside separate audio, live, image, embedding and specialist offerings | Select based on modality and Workspace/API integration; read the actual model card rather than assuming every model is a general assistant |
| Mistral | Mistral Large 4, Medium 3.5, Small 4, Ministral 3, OCR 4.1, Voxtral and embedding-related offerings | Compare general LLMs separately from OCR, transcription and embedding systems; check lifecycle dates |
| Meta | Muse Wonder, Muse Wonder Full, Muse Ember, Muse Spark 1.3, Muse Spark Open, SAM 3.1, Muse Voice Transcribe and Muse Image; Llama remains a distinct family | Separate hosted products from downloadable/open-weight models; read exact licence, availability and deployment terms |

See the [dated model landscape and direct catalogues](../references/model-landscape.md). Vendor pages may present a new model or retire an alias after this date.

## 3. How a professional should use a hosted assistant

This user-interface method applies across ChatGPT, Claude, Gemini and approved Microsoft Copilot experiences, though exact menus differ:

1. Confirm the application and account are approved for the information classification.
2. Select the model or mode appropriate to the task where a choice is exposed.
3. State role, task, audience, source of truth, definitions, constraints and output format.
4. Provide only the relevant and permitted documents or data.
5. Ask the assistant to identify gaps and assumptions before producing the final answer.
6. Request source references for claims derived from supplied files.
7. Verify calculations, citations, policy statements and commitments independently.
8. Have the accountable professional approve the output and place the approved record in the system of record.

### Example: compare an OpenAI, Claude and Gemini option

Use the same synthetic customer-ticket dataset and same prompt. Ask each model to assign one of the approved categories and return a strict schema. Score the same 100 records; compare overall accuracy, per-class precision/recall, high-impact mistakes, abstention, p95 latency, cost and reviewer correction time. Run the models under equivalent data-access and tool conditions. Do not select the model from a single impressive demonstration.

## 4. Microsoft Copilot in Microsoft 365

Microsoft Copilot is an application experience and orchestration layer, not merely a model name. Product names and capability packaging are changing; verify the exact product, licence, tenant and app before delivering training.

- **Excel:** structure the range as a table; confirm units and period; request the analysis and formulas; inspect formulas and reconcile totals.
- **Word:** provide approved source text; request a draft with placeholders for missing information; fact-check before circulation.
- **PowerPoint:** begin with a storyline and decision required; approve the outline; generate slides; verify every figure, chart and citation.
- **Outlook:** request a draft or summary; verify recipients, attachments, deadlines and commitments before sending.
- **Teams:** use summaries as working notes; confirm speakers, decisions, actions and owners with participants.
- **Power BI:** prepare a governed semantic model, measures and definitions; confirm current capacity, admin, region and experience-specific requirements.

Microsoft describes commercial Copilot privacy protections and permission-scoped Microsoft Graph access for the documented service. This does not fix excessive SharePoint/OneDrive permissions or guarantee that a tenant is configured correctly. Review Microsoft's current privacy documentation and tenant permissions before deployment.

## 5. API use: safe server-side pattern

Use an API when the organization needs repeatable workflows, structured output, integration, routing or system logging. A backend service should hold credentials; do not expose API keys in browser code, spreadsheets, notebooks shared with learners or GitHub.

Illustrative Python pattern for a current OpenAI Responses API model (model availability and SDK syntax can change):

```python
import os
from openai import OpenAI

client = OpenAI(api_key=os.environ["OPENAI_API_KEY"])

response = client.responses.create(
    model="gpt-6.2-sol",
    input=[
        {
            "role": "user",
            "content": (
                "Review this synthetic operational summary. "
                "Separate verified facts, assumptions and missing information. "
                "Do not invent values."
            ),
        }
    ],
)

print(response.output_text)
```

This simple call demonstrates text generation only. A production integration additionally needs approved data access, input validation, output validation, rate limits, retries, cost controls, logging, privacy protections, evaluations, error handling and an accountable owner. Consult the current [OpenAI API quickstart](https://developers.openai.com/api/docs/quickstart) and [model catalogue](https://developers.openai.com/api/docs/models/).

Equivalent API workflows exist across providers, but SDK syntax, request format, model IDs, structured-output support, tools and authentication are not interchangeable. Use each provider's official quickstart.

## 6. Model-specific use examples by profession

### Finance
- Extraction model reads invoice fields.
- Rules validate vendor, PO, receipt and arithmetic.
- A language model drafts a discrepancy note.
- A finance officer approves or rejects the exception.

### Logistics
- Statistical model estimates demand.
- Optimization engine creates a feasible route or replenishment plan.
- A language model summarizes why an exception occurred using approved evidence.
- A planner approves operational action.

### HR
- A language model drafts a structured interview guide from approved job criteria.
- A classifier may route policy requests.
- HR professionals make employment decisions and test for bias, accessibility and lawful handling.

### Legal
- Retrieval finds the current contract and policies.
- Document AI extracts clause metadata.
- A language model prepares an issue list with exact clause references.
- A qualified lawyer reviews the original contract and law.

### Customer support
- Speech model transcribes where consent and policy permit.
- Classifier routes the ticket.
- RAG grounds response drafts in approved support content.
- Agent reviews and sends the response.

## 7. A routing policy for model choice

A simple policy can route tasks by risk, complexity and modality:

```mermaid
flowchart TD
  A[New work item] --> B{Data and task approved?}
  B -->|No| X[Stop or use manual route]
  B -->|Yes| C{Task type}
  C -->|Calculation / transaction| D[Deterministic system or business application]
  C -->|Extraction| E[OCR / document model + validation]
  C -->|Prediction / optimization| F[Forecasting or solver + back-test]
  C -->|Search over knowledge| G[RAG / search + grounded LLM]
  C -->|Draft / summarize| H[LLM selected by task evaluation]
  D --> I[Human checks and approval]
  E --> I
  F --> I
  G --> I
  H --> I
  I --> J[System of record and monitoring]
```

## 8. Model change management

Record provider, product, exact model ID, API version, prompt version, tool permissions, date tested, quality scores, latency, cost and known limitations. Re-run the evaluation set before upgrading, switching model aliases or changing prompts. Model output regressions should be treated as operational change events.
