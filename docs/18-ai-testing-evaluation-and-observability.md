# 18. AI Testing, Evaluation and Observability

## 1. Why evaluation matters

A polished response is not evidence that an AI system is reliable. Evaluate the complete workflow: inputs, retrieval, model, tools, human review and final business outcome.

## 2. Test dataset design

Create a representative set with normal cases, edge cases, no-answer cases, ambiguous requests, rare classes, adversarial content, outdated records, multilingual inputs and realistic noise. Use synthetic or approved and de-identified data. Create a versioned gold standard with qualified reviewers.

## 3. Metrics by task

| Task | Useful metrics |
|---|---|
| Classification | Accuracy, precision, recall, F1, confusion matrix, abstention |
| Extraction | Field-level exact match, normalized accuracy, error severity |
| Retrieval | Recall@k, precision@k, nDCG / ranking quality |
| RAG answer | Groundedness, citation correctness, completeness, abstention quality |
| Summarization | Factual consistency, coverage, omission rate, human rubric |
| Tool calling | Correct tool selection, valid arguments, authorization failures, side-effect error rate |
| Forecasting | MAE, RMSE, MAPE where appropriate, bias and interval coverage |
| Workflow | Completion, cycle time, exception rate, human correction and rollback |

No single metric is sufficient. For imbalanced cases, accuracy alone is misleading. For high-severity errors, track severity-weighted outcomes.

## 4. Evaluation loop

```mermaid
flowchart LR
 A[Define task and risk] --> B[Build gold set]
 B --> C[Run baseline]
 C --> D[Run candidate models / prompts]
 D --> E[Score and review errors]
 E --> F{Meets thresholds?}
 F -->|No| G[Revise data, prompt, retrieval or design]
 G --> D
 F -->|Yes| H[Controlled pilot]
 H --> I[Monitor drift and incidents]
```

## 5. Observability

Capture appropriate metadata: model/provider and version, prompt/template version, retrieval sources, tool names, latency, token/usage cost, outcome, validation result, reviewer correction, error category and trace ID. Redact personal and confidential content; never log secrets. Define access and retention before enabling detailed traces.

## 6. Production monitoring

Monitor shifts in input distribution, retrieval relevance, tool failure, output quality, reviewer overrides, drift, cost and latency. Re-evaluate after model updates, prompt edits, data refresh, connector changes and policy changes.

## 7. Teaching assessment

A learner must submit: task definition, risk tier, 20-case test set, metric choice, result table, three error analyses, mitigation and go/no-go recommendation. Marks reward honest limitation reporting—not just a high score.
