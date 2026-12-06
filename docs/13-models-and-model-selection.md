# 13. AI Models: Families, Selection and Practical Use

## Learning outcomes
By the end, a learner should distinguish a model from an application, choose a model class for a task, test two or more candidates and justify a choice using evidence rather than brand preference.

## 1. The model landscape

An **AI model** is the computational system that performs inference. An **assistant or application** provides an interface, instructions, memory/context, connected data and tools around one or more models. A **workflow** coordinates a series of actions. An **agent** is a system that can select and use tools to pursue a goal within defined constraints. These terms are related but not interchangeable.

| Model family | Typical strengths | Limitations / checks | Suitable workplace tasks |
|---|---|---|---|
| General-purpose language model (LLM) | Text understanding, drafting, reasoning support, code and structured output | Can invent facts; context and tool use vary; output must be verified | Drafting, summarization, analytical assistance |
| Multimodal model | Can process combinations of text, images, audio or video | Modality support, file size, quality and regional access vary | Document/image inspection, meeting media summaries |
| Reasoning-oriented model | More deliberate multi-step problem solving on selected tasks | Cost/latency may be higher; still fallible; not a substitute for calculation engines | Complex analysis plans, exception investigation |
| Small / compact language model | Lower latency/cost, potential local or edge deployment | Narrower capability; may need task-specific testing | Classification, extraction, routing, constrained internal tasks |
| Embedding model | Converts text or other supported content into vectors for similarity search | Similarity is not truth; domain language and chunking affect retrieval | Search, RAG, duplicate discovery |
| Reranking model | Reorders retrieved candidates by relevance | Adds latency/cost; relevance can still be wrong | Improve retrieval ranking |
| Speech model | Speech recognition, transcription, speech generation | Accent, noise, language and consent considerations | Meeting transcription, voice workflows |
| Image generation model | Creates or edits visual content | Rights, brand, accessibility and disclosure requirements | Concept visuals, training illustrations |
| Predictive / statistical model | Estimates numeric outcomes or probabilities | Requires suitable target, representative data and back-testing | Demand forecasts, credit/quality risk support where authorized |
| Optimization model | Finds solutions under explicit constraints | Requires correct objective and constraints | Routing, rostering, production scheduling |

## 2. Models, products and ecosystems

Model catalogues change often. Instead of memorizing a model name, learn to compare current offerings from several ecosystems:

- **OpenAI:** GPT model families and API models; tools and responses can be combined with function calling, retrieval and remote MCP.
- **Anthropic:** Claude model families; tool use and context-management patterns are documented separately from model capability.
- **Google:** Gemini model families and multimodal capabilities; use official model cards and API docs for current limits.
- **Microsoft:** Microsoft 365 Copilot is a product experience that may route among models and Microsoft services; it is not simply one standalone model. Microsoft Graph grounding is permission-aware, but the tenant still needs sound access governance.
- **Meta:** Llama model families include open-weight options; review the specific model licence and acceptable-use terms before deployment.
- **Mistral:** Mistral model families include hosted and deployment options; confirm each model's modality, terms and availability.
- **Specialist models:** Finance, legal, speech, OCR, document extraction, vision, forecasting and optimization models may outperform a general chat model on a narrowly defined task.

Official live catalogues are linked in [model references](../references/model-landscape.md). A product name does not guarantee a particular model, capability, retention setting or geographic availability.

## 3. Choose by task, not by hype

Use this selection sequence:

1. Define the job and consequences of error.
2. Decide whether the job needs generation, extraction, classification, retrieval, prediction or optimization.
3. Decide what data modalities are involved.
4. Identify context requirements, response latency and throughput.
5. Decide whether tools, private deployment or data residency are required.
6. Shortlist at least two viable candidates where feasible.
7. Test both against the same representative evaluation set.
8. Score quality, error severity, cost, latency, security, integration and support.
9. Keep a fallback or manual route.

## 4. Model-selection scorecard

| Dimension | Questions | Suggested evidence |
|---|---|---|
| Task quality | Does it solve the exact job? | Blind review on representative tasks |
| Factuality | Are claims supported by source evidence? | Citation/grounding checks and fact audit |
| Robustness | Does it handle missing, malformed or adversarial inputs? | Edge-case and prompt-injection tests |
| Context | Can it handle the required files/history? | Real workload tests, not just advertised maximum |
| Tool use | Does it select the right tool and arguments? | Tool-call precision/recall and schema validity |
| Cost | What is full cost per accepted case? | Model, tool, retrieval, review and operations cost |
| Latency | Does it meet service targets? | p50/p95 end-to-end timing |
| Privacy/security | Is data use and processing approved? | Vendor, contractual, technical and legal review |
| Deployment | Cloud, private, local, regional options? | Architecture and residency assessment |
| Maintainability | Can the team monitor and update it? | Logging, versioning, support and vendor roadmap |

A sensible formula is **total cost per accepted output = model and tool costs + hosting + support + human review + rework + incident cost, divided by outputs accepted under the quality threshold**. This is more meaningful than comparing token prices alone.

## 5. How to use different model types

### General LLM for a report draft
Provide an approved source pack, define the audience, require source references, specify uncertainty labels and ask for an issue list before the draft. A human reconciles every figure and approves the report.

### Embeddings plus retrieval for policy search
Chunk approved documents, attach metadata (owner, version, effective date, classification), index them, retrieve candidate passages, rerank where useful, and require answers with source identifiers. Test against a known question set.

### Small model for classification
Define a closed label set, provide examples and an `other/uncertain` option, validate structured output, sample decisions and route uncertain cases to people. Do not equate confidence scores with calibrated probabilities unless validated.

### Multimodal model for documents
Use an approved tool to inspect a scan or image. Keep the original file, extract fields, validate totals and identifiers, compare against source records and handle low-quality documents manually.

### Statistical or forecasting model
Choose an appropriate baseline, split time-series data chronologically, avoid data leakage, back-test several horizons, compare error metrics and show uncertainty. A chat model may explain results but should not replace the forecasting method.

### Optimization engine for routes or schedules
Encode hard constraints (vehicle capacity, hours, skill requirements, time windows, service priorities) separately from preferences. Validate feasibility and inspect trade-offs. Use an optimization solver or domain system rather than asking a language model to guess an optimal route.

## 6. Teaching lab: compare two models

**Task:** classify 30 synthetic customer tickets into five categories. Prepare a gold-standard label sheet. Run the same prompt and same examples through two approved models. Calculate accuracy, per-class precision/recall, confusion matrix, abstention rate and reviewer correction time. Review every high-severity misclassification. Students must recommend a model only after showing results.

## 7. Do not assume

- A larger model is always better.
- An advertised context window means every file will be accurately understood.
- Open weights mean unrestricted commercial use.
- A model's confidence wording is a calibrated probability.
- A model with web access is automatically a reliable researcher.
- Copilot, ChatGPT, Claude or Gemini product tiers have identical tool, privacy or model access.
