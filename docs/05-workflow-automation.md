# 5. Workflow Automation with AI

## 5.1 Automation design principles

Automate a stable process, not a broken one. Document the current process first, remove unnecessary steps, define exception handling and identify the accountable process owner.

## 5.2 Common automation patterns

| Pattern | Trigger | AI role | Human checkpoint |
|---|---|---|---|
| Invoice intake | New document | Extract fields | Validate and approve |
| Customer feedback | New survey response | Classify sentiment/topic | Review escalations |
| HR onboarding | Approved hire | Prepare task checklist | HR confirms access |
| Purchase request | New request | Categorize and check completeness | Budget owner approves |
| Delivery exception | Late scan | Summarize risk and notify | Dispatcher decides response |
| Meeting follow-up | Meeting ends | Draft action list | Attendees confirm owners |

## 5.3 Invoice processing reference flow

```mermaid
flowchart TD
    A[Invoice received] --> B[Store original securely]
    B --> C[Extract fields]
    C --> D{Confidence and validation checks pass?}
    D -->|No| E[Manual review queue]
    D -->|Yes| F[Match PO and goods receipt]
    F --> G{Match and policy checks pass?}
    G -->|No| E
    G -->|Yes| H[Authorized approval]
    H --> I[Post through approved finance system]
    I --> J[Log, reconcile and retain]
    E --> K[Resolve exception]
    K --> H
```

## 5.4 Exception design

Every automated workflow should define:
- retry behavior;
- duplicate detection;
- missing data handling;
- low-confidence handling;
- timeout behavior;
- approval delegation;
- escalation route;
- logging and audit retention;
- rollback or correction process.

## 5.5 Automation readiness checklist

- [ ] Process owner identified.
- [ ] Current process documented.
- [ ] Inputs and outputs defined.
- [ ] Data classification completed.
- [ ] System connectors approved.
- [ ] Access follows least privilege.
- [ ] Exception paths tested.
- [ ] Human approval points defined.
- [ ] Monitoring and support assigned.
- [ ] Business continuity/manual fallback documented.
