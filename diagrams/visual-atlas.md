# Visual Atlas: Workplace AI Architecture and Workflows

GitHub renders Mermaid diagrams when they are embedded in Markdown code fences. The `.mmd` files are editable source versions; the SVG files are standalone vector illustrations.

## 1. AI-enabled office ecosystem

![AI-enabled office ecosystem](ai-office-ecosystem.svg)

```mermaid
flowchart LR
  P[Professional teams] --> O[Office applications]
  O --> A[AI assistants and specialist models]
  A --> I[Data, APIs and MCP tools]
  I --> G[Identity, governance and approvals]
  G --> P
```

## 2. Model selection

```mermaid
flowchart TD
  A[Define the business task] --> B{What capability is needed?}
  B -->|Draft / summarize| C[General LLM]
  B -->|Extract fields| D[OCR / document AI]
  B -->|Search policy| E[Retrieval + LLM]
  B -->|Forecast| F[Statistical model]
  B -->|Optimize| G[Constraint solver]
  B -->|Calculate / transact| H[Deterministic system]
  C --> I[Evaluate on representative cases]
  D --> I
  E --> I
  F --> I
  G --> I
  H --> I
  I --> J[Human review and controlled deployment]
```

## 3. Context engineering

```mermaid
flowchart TB
  A[Objective and audience] --> B[Policies and constraints]
  B --> C[Relevant conversation state]
  C --> D[Versioned source material]
  D --> E[Retrieved evidence]
  E --> F[Tool definitions and results]
  F --> G[Model response]
  G --> H[Verification and system of record]
```

## 4. Retrieval-augmented generation

```mermaid
flowchart LR
  S[Approved documents] --> P[Parse and normalize]
  P --> C[Chunk with metadata]
  C --> E[Embeddings and index]
  Q[Question] --> R[Filters and query]
  R --> E
  E --> K[Retrieve and rerank]
  K --> L[Grounded model answer]
  L --> V[Check citations and access]
```

## 5. MCP connected application

![Invoice automation control flow](invoice-automation.svg)

```mermaid
flowchart LR
  U[User] --> H[AI host]
  H --> C[MCP client]
  C --> S[MCP server]
  S --> X[Business API]
  X --> S --> C --> H
  H --> A[Human approval]
  A --> W[Authorized action]
```

## 6. Agent execution and approval

```mermaid
flowchart TD
  U[User request] --> P[Policy and scope check]
  P --> M[Model plans next step]
  M --> T{Tool needed?}
  T -->|No| R[Draft response]
  T -->|Yes| V[Validate tool schema and permissions]
  V --> H{Side effect or high risk?}
  H -->|Yes| A[Human approval]
  H -->|No| X[Execute bounded tool]
  A --> X
  X --> E[Validate result and log]
  E --> M
  R --> Q[Human review]
```

## 7. Evaluation lifecycle

```mermaid
flowchart LR
  A[Task specification] --> B[Gold test set]
  B --> C[Candidate model / workflow]
  C --> D[Metrics and human review]
  D --> E{Threshold met?}
  E -->|No| F[Revise, limit or stop]
  E -->|Yes| G[Controlled release]
  G --> H[Monitor and regression test]
  H --> C
```
