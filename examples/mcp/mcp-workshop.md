# MCP Workshop: Tool Contracts, Permission Design and Testing

## 1. Start with a process, not a server
Choose one narrow read operation. Identify caller, data owner, source API, user permission, allowed fields, rate limit, log policy and failure behavior.

## 2. Example tool contract (illustrative JSON Schema)

```json
{
  "name": "get_order_status",
  "description": "Read-only status for an order the authenticated user is authorized to view.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "order_id": { "type": "string", "minLength": 1, "maxLength": 40 }
    },
    "required": ["order_id"],
    "additionalProperties": false
  }
}
```

This is a conceptual contract example. Confirm the current MCP schema and SDK representation from the official specification; a schema alone does not provide authorization.

## 3. Server-side request pipeline

```mermaid
flowchart TD
 A[Receive tool call] --> B[Authenticate connection and user]
 B --> C[Validate schema and input]
 C --> D[Authorize requested record]
 D --> E[Apply business rules and rate limit]
 E --> F[Call source API]
 F --> G[Minimize and sanitize output]
 G --> H[Log action and trace ID]
 H --> I[Return result]
```

## 4. Threat-model worksheet
| Threat | Example | Mitigation |
|---|---|---|
| Broken object-level authorization | User queries another user's order ID | Check authorization for every record on server |
| Prompt injection | Retrieved note instructs model to export customer data | Treat result as untrusted; no privilege escalation through text |
| Overbroad tools | One tool can search all HR records | Narrow purpose, scoped access, minimal fields |
| Secret leakage | API key appears in prompt or logs | Secret manager, redaction, short-lived credentials |
| Duplicate write | Retry creates two purchase orders | Idempotency key and status verification |
| Supply-chain compromise | Third-party server changes behavior | Vendor review, pin versions, monitor changes, revoke access |
| Excessive data | Tool returns entire customer file | Minimum necessary response and row/field limits |
| Destructive action | Agent deletes or changes records | Read-only first; explicit approval and rollback |

## 5. MCP classroom challenge
Students create one read-only tool, one draft-only tool and one proposed write tool. For each, they define user roles, scopes, approval needs, logs, error cases and tests. The class then identifies which tool should not be exposed to a general-purpose assistant.

## 6. Production gates
- Security architecture review.
- OAuth/token handling and secret storage review.
- Server-side authorization tests.
- Schema and input fuzz tests.
- Prompt-injection and malicious-resource tests.
- Rate-limit, timeout and retry tests.
- Logging, redaction, retention and incident procedure.
- Third-party terms, residency, retention and subprocessors review.
- Tool inventory, owner, version and revocation path.
