# 17. Agents, Function Calling and Tool Orchestration

## 1. What an agent is

An agent is an AI-enabled system that can interpret a goal, plan or select steps, call tools, observe results and continue within defined limits. A multi-agent design assigns distinct responsibilities to several agents, but adding more agents also increases complexity, cost, latency and failure modes.

A workflow with fixed steps is usually more predictable than an agent. Choose the simplest architecture that works.

## 2. Workflow, copilot and agent

| Pattern | Control | Example |
|---|---|---|
| Prompt-and-response | User directs each step | Draft a letter |
| Copilot | Assistant suggests or prepares work | Summarize monthly performance |
| Deterministic workflow | Fixed triggers, branches and approvals | Invoice approval routing |
| Agentic workflow | Model selects tools/steps within constraints | Investigate why a shipment is late |
| Multi-agent system | Several specialized agents coordinate | Research, analysis, review and report drafting |

## 3. Tool/function calling pattern

A tool call is a structured request to perform an operation. The model does not itself execute the external operation; the host/application validates and dispatches the call, then returns the result. Use clear tool names, descriptions, strict argument schemas, validation and authorization.

```mermaid
sequenceDiagram
 participant U as User
 participant H as Host / orchestrator
 participant M as Model
 participant T as Tool / MCP server
 U->>H: Request task
 H->>M: Task + relevant context + tools
 M-->>H: Structured tool call
 H->>H: Validate schema and permissions
 H->>U: Ask approval if required
 U-->>H: Approve
 H->>T: Execute authorized tool
 T-->>H: Result
 H->>M: Tool result
 M-->>H: Evidence-based response
 H-->>U: Result and limitations
```

## 4. Agent design rules

- Define a narrow objective and measurable completion criteria.
- Provide the minimum tools necessary.
- Prefer read-only tools first.
- Separate planning from execution for high-impact tasks.
- Limit steps, loops, time, cost and parallelism.
- Validate tool arguments and outputs.
- Require approval for external messages, data changes, payments, hiring, deletion or dispatch actions.
- Keep idempotency, retries and rollback in the workflow layer.
- Treat model instructions and tool outputs as potentially adversarial.
- Log all actions and preserve an easy human takeover.

## 5. Example: investigate a late shipment

Safe tools: `get_shipment`, `get_scan_events`, `get_carrier_service_level`, `search_weather_alerts` (approved external source). The agent may gather evidence and produce a delay summary. It should not reroute the truck, promise a new ETA to a customer or pay a carrier claim without explicit approval and an authorized workflow.

## 6. Multi-agent design—use sparingly

Possible roles: retrieval agent, analyst, compliance reviewer, report drafter. Keep shared state typed and traceable. Avoid agents reviewing each other's outputs without independent evidence; that can create correlated agreement rather than independent validation. A deterministic orchestrator should own control flow and approvals.

## 7. Agent evaluation

Measure task completion, tool selection accuracy, argument validity, unnecessary tool calls, policy violations, cost, latency, recovery after error, escalation correctness and user acceptance. Test malicious instructions, ambiguous goals, missing context, unavailable tools and partial outages.
