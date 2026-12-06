# 24. Deployment Architecture and Operations for AI Workflows

## 1. From classroom demo to supported service

A prompt that works in a personal chat is not automatically a production workflow. A supported service requires an owner, an approved environment, access controls, input/output validation, monitoring, support and a retirement plan.

## 2. Common deployment patterns

| Pattern | Description | Suitable when | Key responsibilities |
|---|---|---|---|
| User-facing SaaS assistant | Staff use a hosted assistant through its UI | Individual drafting and analysis | Approved use, training, data controls, retention and review |
| Microsoft 365 embedded assistant | AI appears in Office/Teams/Power Platform | Staff work in Microsoft ecosystem | Tenant licensing, permissions, SharePoint hygiene, app governance |
| Backend API service | Internal app calls a model provider through a controlled backend | Repeated structured workflows | Secrets, authentication, rate limiting, schema validation, logging and evals |
| RAG service | Search layer retrieves approved content for the model | Internal policy/procedure/knowledge answers | Ingestion, permissions, metadata, freshness, citation and retrieval testing |
| MCP-connected assistant | Host uses MCP client/server to access external tools/resources | Tool discovery and standardized integrations | Server trust, scopes, per-tool authorization, approvals, audit and revocation |
| Self-hosted/open-weight | Organization operates the model runtime | Specific privacy, control, cost or customization needs | Hardware, patching, capacity, model licence, safety, monitoring and incident response |

## 3. Reference production architecture

```mermaid
flowchart TB
  U[Employee or approved application] --> I[Identity and authorization]
  I --> A[AI application / orchestrator]
  A --> P[Prompt and policy layer]
  P --> R[Retrieval service / approved context]
  P --> M[Selected model endpoint]
  R --> M
  M --> V[Output validation and policy checks]
  V --> H{Human approval required?}
  H -->|Yes| Q[Review / approval queue]
  H -->|No, low-risk task only| S[Controlled response]
  Q --> S
  S --> W[Workflow or system of record]
  A --> O[Telemetry, redacted logs and cost records]
  W --> O
  O --> E[Evaluation and monitoring]
```

## 4. Required design decisions

- **Identity:** user identity, service identity, authentication method and session lifetime.
- **Authorization:** access to individual documents, records, folders, tools and actions.
- **Data boundaries:** classification, region, retention, encryption, vendor processing and subprocessors.
- **Context:** approved sources, version metadata, retrieval filters, token budget and stale-context handling.
- **Model:** model ID, versioning, tool support, fallback, rate limits and data-use terms.
- **Tools:** tool allow-list, argument schemas, side-effect classification, approvals and idempotency.
- **Quality:** golden test set, metrics, thresholds, human sampling and rollback criteria.
- **Operations:** availability, timeouts, retry, alerting, cost budgets, incident response and support.
- **Governance:** business owner, risk owner, approval authority, records and review date.

## 5. Production observability

Monitor more than uptime. Useful operational events include:
- application and model version;
- request/trace ID;
- prompt template ID and version;
- retrieval source IDs and document versions;
- tool names, argument validation result and outcome;
- latency (including p50 and p95);
- token or usage/cost data where allowed;
- schema errors, refusals and timeouts;
- human corrections and escalations;
- outcome quality on sampled or benchmark cases.

Avoid logging unnecessary personal or confidential content. Use redaction, access controls, retention schedules and privacy review. A log is not useful if it creates a second uncontrolled sensitive-data repository.

## 6. Resilience and fallback

Define what happens when the model, RAG index, MCP server or business system is unavailable. The safe fallback may be a manual workflow, a queued case or a clear refusal to proceed. Do not retry a side-effecting operation blindly: check status and use idempotency controls to avoid duplicates.

## 7. Release and change process

1. Version prompts, schemas, retrieval settings and orchestration logic.
2. Run regression tests before release.
3. Test permissions and adversarial content.
4. Deploy to a limited user group.
5. Monitor exceptions, quality and cost.
6. Roll back if thresholds fail.
7. Review model/provider notices and deprecations.
8. Re-approve material changes in scope, data, model or tools.

## 8. Deployment acceptance checklist

- [ ] Named business owner and technical owner.
- [ ] Approved model/vendor and current terms.
- [ ] Identity and permissions tested end-to-end.
- [ ] Data classification, location and retention reviewed.
- [ ] Source-of-truth and context rules documented.
- [ ] Output and tool arguments validated.
- [ ] Human approval and exception handling operational.
- [ ] Golden test set and regression threshold established.
- [ ] Logs are minimized, protected and useful.
- [ ] Cost, rate limits and capacity are budgeted.
- [ ] Fallback, incident and rollback runbooks exist.
- [ ] Training and support ownership assigned.
