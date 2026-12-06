# 22. MCP Integration Patterns and Server Inventory

> **Version note (6 December 2026):** the live MCP specification currently resolves to 2026-07-28. Confirm the exact protocol version, extensions, transports and SDK supported by both client and server before implementation.

## 1. Build an inventory before connecting anything

| Field | Record |
|---|---|
| Server name and owner | Product, provider and accountable internal owner |
| Source system | SharePoint, CRM, ERP, file store, project tool, internal API, etc. |
| Operator | Vendor, internal platform team or community maintainer |
| Endpoint / transport | Approved endpoint and supported MCP transport |
| Authentication | OAuth, service identity or other approved mechanism |
| Tools | Exact list of tool names and descriptions |
| Resources | Data/context exposed and URI patterns |
| Prompts | Prompt templates supplied by the server |
| Scope | User/tenant/workspace/record limits |
| Data classification | Highest classification the tool can return |
| Side effects | Read, draft, update, send, delete, approve, purchase, etc. |
| Logging and retention | What is captured, where and for how long |
| Approval | Per-call or workflow approval requirement |
| Version / change owner | How server and tool changes are reviewed |
| Exit / revocation | How access is stopped and credentials revoked |

## 2. Common integration categories

### File and knowledge repositories
Potential use: search approved documents, retrieve a particular file or list metadata. Key risks: data leakage across workspaces, stale versions, prompt injection in documents and excessive file access.

### Collaboration and communication
Potential use: retrieve selected messages, meeting notes or channels; create draft tasks or message drafts. Key risks: personal data, private conversations, broad mailbox search and accidental outbound sends.

### Source code and engineering systems
Potential use: read repository issues, changes, test results and documentation. Key risks: secret exposure, code modification, supply-chain compromise and running untrusted code.

### CRM and customer support
Potential use: view authorized customer or ticket records and draft case summaries. Key risks: broken object-level authorization, identity data, unauthorized refunds and outbound communications.

### ERP, finance and procurement
Potential use: read invoice, PO, supplier and inventory status; draft requests. Key risks: payment, procurement integrity, segregation-of-duties conflicts and irreversible writes.

### HR and workforce systems
Potential use: search published policy and retrieve aggregated headcount. Key risks: employee privacy, protected attributes, employment decisions and small-group re-identification.

### BI and data platforms
Potential use: query certified semantic models and obtain metric metadata. Key risks: row-level security, ambiguous metric definitions, large extracts and expensive queries.

## 3. Tools, resources and prompts

- **Tool:** an operation the model/client may invoke, such as a scoped order lookup. Tool invocation needs argument validation and authorization.
- **Resource:** a data item identified or exposed by the server, such as an approved policy document. Resource content is data, not a trusted instruction.
- **Prompt:** a reusable prompt template. It helps standardize task framing but does not confer access rights or guarantee factuality.

A single server may expose more than one capability type. Do not confuse `resources/read` with a permission to execute a business transaction.

## 4. Choosing a server

Prefer official, maintained, well-documented integrations where possible. If a community server is required, review its source, release history, maintainer, dependencies, permissions, telemetry, secrets handling and issue response. Pin known versions and monitor changes. An MCP registry or catalogue is a discovery mechanism, not a security certification.

## 5. Local and remote deployment patterns

- **Local process:** the client launches a local server process, commonly suitable for developer tools or local files. Limit filesystem paths and process privileges.
- **Remote service:** the client connects to a server endpoint over a network transport. Require authenticated, encrypted communication, scoped authorization, rate limits and service monitoring.
- **Private/local service behind a secure tunnel:** use an approved tunneling or gateway arrangement where supported; do not casually expose an internal service to the public internet.

MCP transport and authentication specifications evolve. Check the current stable protocol and implementation SDK; do not assume all clients support the same transports or auth flows.

## 6. Production checklist

- [ ] Server owner and business owner identified.
- [ ] Business purpose and supported users defined.
- [ ] Every tool/resource/prompt inventoried.
- [ ] Authentication and per-record authorization tested.
- [ ] Read-only scope used wherever possible.
- [ ] Write actions require approval and idempotency.
- [ ] Tool output is minimized and marked as untrusted.
- [ ] Prompt-injection cases tested.
- [ ] Secrets never appear in prompts or logs.
- [ ] Logs are access-controlled, redacted and retained under policy.
- [ ] Vendor/third-party terms, data residency and subprocessors reviewed.
- [ ] Rate limits, timeouts, retries and manual fallback tested.
- [ ] Version changes trigger re-evaluation.
- [ ] Credentials can be revoked quickly.

## 7. MCP references

- [MCP protocol specification](https://modelcontextprotocol.io/specification/latest)
- [MCP changelog](https://modelcontextprotocol.io/specification/draft/changelog)
- [OpenAI MCP server integration guidance](https://developers.openai.com/api/docs/guides/tools-connectors-mcp)
- [Microsoft Copilot Studio MCP guidance](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/copilot-studio-mcp)
