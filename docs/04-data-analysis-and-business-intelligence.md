# 4. Data Analysis and Business Intelligence

## 4.1 The analytics workflow

```mermaid
flowchart LR
    A[Operational systems] --> B[Extract and validate]
    B --> C[Transform and document]
    C --> D[Governed data model]
    D --> E[Dashboards and reports]
    D --> F[AI-assisted questions]
    E --> G[Human interpretation]
    F --> G
    G --> H[Decision and action]
    H --> I[Monitor outcome]
```

## 4.2 Data quality before AI

Check:
- completeness: required fields are populated;
- validity: values follow permitted formats and ranges;
- consistency: definitions match across systems;
- uniqueness: duplicate identifiers are handled;
- timeliness: refresh dates are visible;
- lineage: users can trace a metric to its source;
- representativeness: the data reflects the population being analysed.

## 4.3 Descriptive, diagnostic, predictive and prescriptive analytics

| Type | Question | Example |
|---|---|---|
| Descriptive | What happened? | Monthly sales |
| Diagnostic | What may explain it? | Sales by product and region |
| Predictive | What may happen? | Demand forecast |
| Prescriptive | What action may be suitable? | Reorder recommendation under constraints |

A generated explanation is not proof of causation. Validate hypotheses with domain knowledge and appropriate analysis.

## 4.4 Example: monthly performance dashboard

A useful dashboard may include:
- revenue and gross margin;
- budget versus actual;
- orders received and fulfilled;
- service-level attainment;
- inventory value and stockout rate;
- customer complaints;
- staff absence or training completion.

Every metric needs a definition, owner, source, refresh frequency and target.

## 4.5 Forecasting controls

A forecast should state:
- forecast horizon;
- historical training period;
- method and key assumptions;
- seasonality and known events;
- prediction interval or uncertainty;
- back-test performance;
- conditions that invalidate the forecast.

Do not present a single forecast value as a guarantee.

## 4.6 Power BI and natural-language analytics

Natural-language analytics works best when the semantic model has:
- business-friendly table and column names;
- explicit measures;
- descriptions and synonyms;
- well-defined relationships;
- hidden technical fields;
- role-based permissions;
- documented business definitions.

Validate generated measures and visuals independently. Check current Microsoft capacity and tenant requirements before budgeting for Copilot features.
