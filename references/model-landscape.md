# Model Landscape: How to Compare Current AI Options

## Do not memorize a moving catalogue
Model names, versions, context sizes, tool support, pricing, modality and regional availability change rapidly. Use live vendor model catalogues linked below. Teach learners to select by task and evaluate using their own data rather than relying on a ranking list.

## Ecosystem comparison (not a product ranking)

| Ecosystem | What to investigate | Suitable evaluation questions |
|---|---|---|
| OpenAI | GPT model catalogue, Responses API, file search, function calling, MCP connections and agent tooling | Does the selected model support required tools, modality, structured output and deployment constraints? |
| Anthropic | Claude model catalogue, tool use, context-management and prompt caching guidance | How does it perform on long-document tasks, tool use, coding or structured review for the target workflow? |
| Google | Gemini catalogue, model cards, multimodal and Workspace ecosystem | Does multimodal processing, Google Workspace integration or regional deployment suit the job? |
| Microsoft | Copilot product experiences, Microsoft Graph grounding, Microsoft 365 and Power Platform integrations | Which license/experience is enabled? Is Graph data permission-scoped? Are tenant, capacity and regional prerequisites met? |
| Meta | Llama open-weight model resources, hosting/deployment and licence terms | Is self-hosting justified? Can the organization operate inference, updates, security, evaluations and support? |
| Mistral | Mistral model catalogue, inference APIs and deployment choices | Does the model meet language, deployment, cost and latency requirements? |
| Specialist providers | OCR/document extraction, legal research, speech, forecasting, vision, route optimization, fraud and industry platforms | Is a domain-specific system more reliable and accountable than a general LLM? |


## Dated catalogue snapshot (reviewed 6 December 2026)

These names are included to make the training concrete. They are **examples visible in vendor documentation at the review date**, not an endorsement, availability guarantee, direct performance comparison or long-term recommendation. Product names and model aliases can change without notice.

| Provider | Examples visible in current official catalogue | How to think about their role |
|---|---|---|
| OpenAI | The current API catalogue lists GPT-6.2 Astra (`gpt-6.2-astra`), GPT-6.2 Sol (`gpt-6.2-sol`), GPT-6.1 Terra (`gpt-6.1-terra`) and GPT-6 Luna (`gpt-6-luna`). It also documents separate image, audio, transcription, embedding and moderation capabilities. | Select a text/reasoning-capable model for analysis and generation; use specialist embedding, audio, image or moderation components where the workflow calls for them. Confirm model-specific tool compatibility. |
| Anthropic | Claude Fable 5.2, Claude Opus 5.5, Claude Sonnet 5.5 and Claude Haiku 5.5 appear in its model overview. | The vendor describes different trade-offs for demanding reasoning/long-horizon agent tasks, general knowledge work, speed and high-volume classification/extraction/routing. Verify through your own tests. |
| Google | The live Gemini API model catalogue lists Gemini 4 Carbon, Gemini 4 Neon and Gemini 4 Hydrogen, alongside separate audio, live, image, embedding and other specialist offerings. | Choose a model or service based on the input/output modality and integration environment. Do not assume every DeepMind research or media model is a general-purpose office assistant. |
| Mistral | Current inference catalogue includes Mistral Large 4, Medium 3.5, Small 4, Ministral 3, OCR 4.x, Voxtral and other specialist models. | Consider general language models separately from OCR, speech and embedding models. Check regional inference, lifecycle and pricing details. |
| Meta | Meta's current developer pages promote Muse Wonder, Muse Wonder Full, Muse Ember, Muse Spark 1.3, Muse Spark Open, SAM 3.1, Muse Voice Transcribe, Muse Image and other Muse offerings. Llama remains a distinct Meta model family with its own releases and licence terms. | Distinguish current hosted model products from open-weight releases. Review exact model licence, deployment route and any acceptable-use requirements. |

**Context-window snapshot (API model limits, not a promise of useful recall):** OpenAI lists 1.05M-token context for the current GPT-6.2 Astra, GPT-6.2 Sol, GPT-6.1 Terra and GPT-6 Luna catalogue entries; Anthropic lists 1M-token context for current Claude Fable 5.2, Opus 5.5, Sonnet 5.5 and Haiku 5.5 entries; Google lists 1M-token context for Gemini 4 Carbon, Neon and Hydrogen in the current API catalogue. Limits, model access, output budgets, pricing, and service terms can change. Long context does not remove the need for retrieval, relevance filtering, source control and task-specific evaluation.

**Sources:** [OpenAI model documentation](https://developers.openai.com/api/docs/models); [OpenAI model selection guide](https://developers.openai.com/api/docs/guides/model-selection); [Anthropic model overview](https://platform.claude.com/docs/en/models/overview); [Google Gemini API model catalogue](https://ai.google.dev/gemini-api/docs/models); [Google DeepMind model cards](https://deepmind.google/models/model-cards/); [Mistral models and inference](https://docs.mistral.ai/models); [Meta current model and developer pages](https://ai.meta.com/Llama/) and [Meta Llama model resources](https://ai.meta.com/resources/models-and-libraries/llama-downloads/).

## Example comparison exercise using named models

An instructor may compare a current OpenAI GPT model, Claude Sonnet/Opus model, Gemini model and Mistral Large/Medium model on the same approved synthetic task. This is a classroom method, not a claim that the models are interchangeable. Keep these conditions constant: dataset, prompt, output schema, temperature or equivalent settings where exposed, tool permissions, context pack and scoring rubric. Record the exact model ID and date because product labels can map to different model versions.

## Open-weight, open-source and hosted models

These terms are not synonyms. A model may publish weights but retain a custom licence. “Open source” can imply more than downloadable weights: training data, code, documentation and rights may differ. Always read the actual licence and usage policy. Self-hosting also requires security updates, GPU/inference capacity, monitoring, safety filters, backup, incident handling and a qualified owner.

## Task-to-model matrix

| Problem | First candidate | Supporting components | Avoid |
|---|---|---|---|
| Draft a routine policy memo | LLM | Approved policy retrieval, Word, human editor | Asking it to invent policy or cite unsupplied law |
| Extract invoice fields | Document AI/OCR | Deterministic field/totals checks, approval workflow | Posting or paying based on raw extraction |
| Find the current leave rule | Hybrid search + RAG | Metadata filter, document owner/version | Relying on old conversation memory |
| Calculate monthly variance | Spreadsheet/SQL/BI measures | LLM commentary after reconciliation | Unverified free-form arithmetic as source of record |
| Categorize large ticket volumes | Classifier or constrained LLM | Human exception queue, class-level testing | Treating a score as certainty |
| Forecast product demand | Statistical/time-series method | ERP history, exogenous factors, back-testing | Treating a chat response as a validated forecast |
| Optimize delivery routes | Routing/optimization engine | Traffic, vehicle/time-window constraints | Asking an LLM to guess an optimal route |
| Inspect product defects | Validated computer-vision system | Quality engineer, calibration, sampling | General image model used as sole quality gate |
| Search long internal knowledge | RAG | Permissions, version metadata, citations | Dumping all files into a prompt |
| Act in a business system | Constrained tool/API/MCP | Server-side authorization, approvals, logs | Broad, unscoped agent credentials |

## Practical comparison protocol

1. Write a one-sentence task specification.
2. Define acceptable output and unacceptable error types.
3. Prepare a gold set covering ordinary, rare, ambiguous and adversarial inputs.
4. Run at least two candidates where feasible with equivalent instructions.
5. Score task-specific metrics and human review effort.
6. Measure p50/p95 latency and total cost per accepted result.
7. test security, data-handling, access and tool behavior.
8. Record model ID/version, parameters, date, prompt version and results.
9. Re-run the suite after model or prompt changes.

## Current model catalogues
- [OpenAI models](https://developers.openai.com/api/docs/models/)
- [Anthropic models](https://platform.claude.com/docs/en/models/overview)
- [Google DeepMind model cards](https://deepmind.google/models/model-cards/)
- [Gemini models](https://deepmind.google/models/gemini/)
- [Meta Llama resources](https://ai.meta.com/resources/models-and-libraries/llama-downloads/)
- [Mistral inference](https://docs.mistral.ai/inference/)

## Selection template

```text
Task:
Business owner:
Risk tier:
Data classes:
Required modalities:
Required integrations/tools:
Required language(s):
Expected volume:
Latency target:
Quality threshold:
Unacceptable errors:
Human review effort:
Deployment/residency constraints:
Candidate models and versions:
Evaluation results:
Total cost per accepted task:
Decision and rationale:
Review date:
```
