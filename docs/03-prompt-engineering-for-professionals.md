# 3. Prompt Engineering for Professionals

## 3.1 A reusable prompt structure

A professional prompt should state:

1. **Role:** the perspective the assistant should adopt.
2. **Task:** the exact work required.
3. **Context:** audience, purpose and business situation.
4. **Inputs:** files, fields or source material to use.
5. **Constraints:** what must not be assumed or changed.
6. **Output format:** table, memo, checklist, formula or structured JSON.
7. **Quality checks:** calculations, citations, missing data and uncertainty.
8. **Approval boundary:** what requires human review.

### Prompt formula

```text
ROLE + TASK + CONTEXT + INPUTS + CONSTRAINTS + OUTPUT + VALIDATION
```

## 3.2 Weak prompt versus strong prompt

**Weak:** “Analyse this spreadsheet.”

**Strong:** “Act as an operations analyst. Analyse the attached fictional delivery dataset for the previous calendar month. Calculate on-time delivery rate using delivered-on-time orders divided by all orders due in the period. Segment by carrier and destination region. Exclude cancelled orders and explain the exclusion. Return a ranked table, three evidence-based observations and data-quality limitations. Do not invent missing values or claim that a correlation proves causation.”

## 3.3 Prompt patterns

### Summarization
> Summarize the supplied document for [audience]. Separate confirmed facts, decisions, open questions and recommendations. Cite section headings or page references where available. Do not add information absent from the source.

### Comparison
> Compare the supplied options against [criteria]. Show evidence, trade-offs, unknowns and risks. Do not create a total score unless weights are supplied. Identify what additional information is needed.

### Data analysis
> Inspect the dataset structure first. Report row count, fields, missing values, duplicates and date coverage. Then perform the requested analysis. State formulas and assumptions. Do not silently discard records.

### Drafting
> Draft [document type] for [audience and purpose]. Use the supplied facts only. Mark missing details as `[CONFIRM]`. Use clear professional language and include a review checklist.

### Exception analysis
> Identify records that violate [explicit rule]. Return record identifiers, observed value, expected rule, severity and recommended reviewer action. Do not modify records.

## 3.4 Iterative prompting

Use a staged conversation:
1. Ask the assistant to inspect the task and identify missing information.
2. Confirm definitions and assumptions.
3. Request analysis or draft.
4. Ask for a quality review against explicit criteria.
5. Compare the output to source evidence.
6. Finalize only after human approval.

## 3.5 Prompt evaluation checklist

- [ ] The task is specific.
- [ ] The intended audience is clear.
- [ ] Inputs are authorized and sufficient.
- [ ] Output format is stated.
- [ ] Constraints and exclusions are explicit.
- [ ] Missing information must be flagged.
- [ ] Calculations have defined formulas.
- [ ] Sources or evidence are requested.
- [ ] Human review is identified.
- [ ] The prompt does not expose unnecessary personal or confidential data.
