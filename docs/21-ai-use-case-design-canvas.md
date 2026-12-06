# 21. AI Use-Case Design Canvas

Complete this canvas before building a pilot.

| Field | Questions |
|---|---|
| Business objective | What decision or task improves? |
| Process owner | Who is accountable? |
| User | Who will interact with the system? |
| Current workflow | What happens today, step by step? |
| Pain and baseline | Where is delay, cost, rework or risk? |
| AI task type | Generation, retrieval, extraction, classification, prediction, optimization or agent action? |
| Candidate model/system | Which alternatives were considered? |
| Source of truth | Which system owns each important field? |
| Context | What instructions, files, history and retrieved evidence are needed? |
| Data classification | What personal, financial, health, legal or confidential data is involved? |
| Integration | API, connector, MCP server, workflow or manual file? |
| Permissions | Who can see and do what? |
| Side effects | Can the system send, change, delete, approve, pay or publish? |
| Human oversight | Who reviews, approves, overrides and handles appeals? |
| Failure modes | What can go wrong and how severe is each failure? |
| Tests | What cases prove acceptable quality? |
| KPIs | What baseline and outcome measures apply? |
| Cost | Model, tool, capacity, support, review, rework and incident costs? |
| Operations | Who monitors, supports, updates and retires it? |
| Decision | Go / revise / stop, and next review date? |

## Risk-tier prompts
- **Low:** Is the task reversible, public/low sensitivity, low consequence and human-reviewed?
- **Medium:** Does it process internal records or influence business prioritization?
- **High:** Does it affect rights, money, employment, health, safety, regulated duties or irreversible actions?

Risk tiers are an internal screening aid, not a legal classification. Map the use case to applicable laws and sector standards.
