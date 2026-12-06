# 8. Reference Architecture for an AI-Enabled Office

## 8.1 Logical architecture

```mermaid
flowchart TB
    subgraph Experience
      A[Word / Excel / PowerPoint]
      B[Outlook / Teams]
      C[Power BI]
      D[Business applications]
    end
    subgraph Intelligence
      E[Approved AI assistant]
      F[Document extraction]
      G[Classification / prediction]
    end
    subgraph Orchestration
      H[Power Automate or workflow engine]
      I[Human approvals]
    end
    subgraph Data
      J[SharePoint / OneDrive]
      K[ERP / CRM / HRIS]
      L[Governed data platform]
    end
    subgraph Controls
      M[Identity and access]
      N[Data loss prevention]
      O[Audit and monitoring]
      P[Retention and records]
    end
    A --> E
    B --> E
    C --> L
    D --> K
    E --> J
    E --> L
    F --> H
    G --> H
    H --> I
    I --> D
    J --> M
    K --> M
    L --> M
    M --> O
    N --> O
    P --> O
```

## 8.2 Architecture decisions

Before implementation, document:
- business capability and process owner;
- source systems and data classification;
- approved model/provider and deployment region;
- identity, authentication and authorization;
- grounding sources and data access boundaries;
- integration method and service accounts;
- approval and exception handling;
- logging, retention and monitoring;
- cost model and capacity assumptions;
- recovery and manual fallback.

## 8.3 Avoid shadow AI

Shadow AI occurs when staff use unapproved services or upload company data without authorization. Address it through accessible approved tools, clear policy, training, data controls and a transparent approval route for new use cases.
