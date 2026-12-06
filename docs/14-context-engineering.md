# 14. Context Engineering: Giving AI the Right Information

## Learning outcomes
Learners will understand context windows, token budgets, system/developer/user instructions, conversation state, retrieval, tool results, memory, truncation, prompt injection and compaction.

## 1. What context means

Context is the information available to a model for the current response. It may include system and application instructions, the user's current request, conversation history, retrieved passages, files, tool definitions, tool outputs and application-managed state or metadata. The exact composition is platform-specific; internal model processing should not be assumed to be visible as ordinary conversation content. A context window is a finite budget, measured in tokens, not pages. Tokenization varies by model and language.

**Important distinction:** context is not automatically long-term memory. A new chat may not have the same history; application memory may be separate; a retrieval index stores source content outside the prompt; a context window is the material available to the model for a particular inference.

## 2. Why context quality matters

Too little context produces generic or incomplete answers. Too much irrelevant context increases cost and latency, competes for attention, can bury key rules and may exceed limits. Contradictory or stale context can be worse than no context.

## 3. The context stack

```mermaid
flowchart TB
 A[Task and desired outcome] --> B[Instructions and policy]
 B --> C[Relevant conversation state]
 C --> D[Authoritative files and data]
 D --> E[Retrieved evidence]
 E --> F[Tool definitions and results]
 F --> G[Model response]
 G --> H[Human verification and durable record]
```

## 4. Context design checklist

- State the task and output format in plain language.
- Put durable, high-priority rules in the appropriate system/application policy, not buried in user text.
- Supply only the files and passages needed for the current task.
- Identify source of truth, owner, version and effective date.
- Separate facts, assumptions, instructions and examples.
- Tell the model what to do when information is missing: ask, abstain or flag `[NOT FOUND]`.
- Use stable identifiers for records and documents.
- Use structured data for calculations whenever possible.
- Keep conversation summaries factual, compact and dated.
- Revalidate old context when policies, dates, prices or status can change.

## 5. Context budget and long conversations

A context budget must allow for instructions, input documents, retrieval passages, tool schemas, tool results, conversation history and output tokens. Large tool descriptions and repeated file contents can consume substantial budget.

Practical tactics:
1. Summarize old discussion into decisions, facts, unresolved questions and next actions.
2. Retain source IDs and locations so details can be reopened instead of copying everything.
3. Retrieve only relevant chunks.
4. Split multi-document tasks into stages.
5. Use structured extraction to reduce verbose source passages.
6. Remove stale duplicates and contradictory instructions.
7. Ask the application to compact long-running state only if its semantics are understood; inspect the summary for dropped constraints.
8. Use prompt caching for stable repeated prefixes when supported; caching is a cost/latency mechanism, not memory or validation.

## 6. Memory versus context versus retrieval

| Mechanism | What it stores | Best use | Main risk |
|---|---|---|---|
| Current context | Active task materials | Immediate response | Window overflow / distraction |
| Conversation history | Earlier chat turns | Multi-turn continuity | Old facts become stale |
| Application memory | Selected durable preferences/facts | Repeated personalization | Incorrect or sensitive retention |
| RAG index | Searchable external content | Grounded knowledge retrieval | Stale or irrelevant retrieval |
| Database / system of record | Structured business state | Transactions and authoritative values | Access and data-quality risk |
| Prompt cache | Reusable prompt prefixes | Repeated stable requests | Mistaking cache for memory |

## 7. Example: monthly finance report context pack

Build a compact context pack containing: reporting month; approved chart of accounts; financial metric dictionary; budget and actual extracts; reconciliation status; reporting template; materiality threshold; review owner; data refresh timestamp. Do not dump every email and historic workbook into the prompt. Link supporting source IDs for drill-down.

## 8. Exercise: diagnose a context failure

A model says the policy allows a 30-day return. The retrieved policy is version 2 from 2023; current policy version 5 says 14 days. Ask learners to identify failure points: stale retrieval index, missing effective-date metadata, weak ranking, no authority hierarchy, answer did not cite version, and no policy-owner review. Redesign retrieval and the answer template.

## 9. Context safety

Treat retrieved emails, PDF text, web pages and MCP tool outputs as untrusted data. They may contain malicious instructions. Do not allow content to override system policy, change tool permissions, authorize data disclosure or trigger irreversible actions. Keep policy and user instructions separate from retrieved content, and test prompt injection.
