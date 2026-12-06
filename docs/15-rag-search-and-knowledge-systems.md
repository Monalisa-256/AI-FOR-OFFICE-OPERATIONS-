# 15. Retrieval-Augmented Generation (RAG) and Knowledge Systems

## 1. What RAG is

Retrieval-augmented generation combines a retrieval system with a generative model. The system searches an approved knowledge collection, selects relevant passages and provides them to the model as evidence for an answer. RAG can improve grounding, but it does not guarantee correctness.

## 2. RAG pipeline

```mermaid
flowchart LR
 A[Approved source files] --> B[Parse and normalize]
 B --> C[Chunk and attach metadata]
 C --> D[Embed and index]
 Q[User question] --> R[Query rewrite / filters]
 R --> S[Retrieve candidates]
 D --> S
 S --> T[Rerank and select]
 T --> U[Prompt with evidence]
 U --> V[Generate answer with citations]
 V --> W[Evaluate and human review]
```

## 3. Core design choices

### Source governance
Define allowed repositories, document owners, version, effective date, jurisdiction, classification and retention. Exclude superseded or unauthorized files.

### Parsing
Extract text and structure from office files, PDFs, tables and scanned documents. OCR quality, page layout and table extraction must be tested. Preserve page, section and record identifiers.

### Chunking
Chunks that are too small lose context; chunks that are too large dilute relevance and consume tokens. Test chunk size and overlap against actual questions. Respect document boundaries and preserve headings/tables where possible.

### Metadata
Useful metadata: document ID, title, source URL/path, owner, version, effective date, expiry date, jurisdiction, department, confidentiality, page/section and language. Use filters to avoid retrieving irrelevant or unauthorized material.

### Retrieval
Keyword search helps exact terms and IDs. Vector search helps semantic similarity. Hybrid retrieval combines both. Reranking can improve ordering. Retrieval quality should be measured independently from answer quality.

### Generation
Require evidence-backed statements, source references, uncertainty labels and an abstention when no sufficient source is found. The model must not silently fill gaps with general knowledge when the task requires policy evidence.

## 4. RAG evaluation

Create a gold set of realistic questions with expected source documents/passages and expected answer points. Measure:
- retrieval recall@k: was the needed evidence retrieved?
- precision@k: how much retrieved evidence was relevant?
- ranking quality: did the best passages appear near the top?
- groundedness: are answer claims supported by retrieved text?
- citation correctness: does the citation point to the claim's source?
- answer completeness and abstention quality;
- latency, cost and access-control leakage.

Evaluate adversarial, ambiguous, outdated and no-answer questions too.

## 5. Worked example: HR leave policy assistant

Sources: current leave policy, country supplement, collective agreement and official HR FAQ. Add metadata for jurisdiction and effective date. User asks, “How many days of parental leave do I get?” The retrieval filter first determines jurisdiction and employee category. The assistant cites the controlling policy and says what information is missing. For eligibility, it directs the user to HR rather than making an employment decision.

## 6. RAG versus fine-tuning

| Need | Often consider |
|---|---|
| Frequently changing facts or internal policies | RAG / retrieval from source of truth |
| Stable output style or specialized task behavior | Prompting first; consider fine-tuning after evaluation |
| Exact arithmetic and transactions | Deterministic code / database / finance system |
| Search across large document set | Search and RAG |
| Model needs new factual knowledge | Prefer retrieval/updates over relying on fine-tuning alone |

Fine-tuning does not make a model a live source of truth and does not inherently solve retrieval, access control or hallucination.

## 7. Workshop exercise

Build a small policy knowledge base using 8 synthetic documents: 4 current and 4 superseded. Learners design metadata, chunk strategy and a question set. Test a naive keyword search and a hybrid approach. Ensure the old policy is not returned as current. Report failures and improvements.
