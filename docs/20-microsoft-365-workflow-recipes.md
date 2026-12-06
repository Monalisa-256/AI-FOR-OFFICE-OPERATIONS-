# 20. Microsoft 365 Workflow Recipes by Application

This chapter uses application-level examples. Exact Copilot features differ by plan, tenant, region and product release; check current Microsoft documentation and your organization's approved configuration.

## Excel recipe: management variance pack

**Inputs:** clean table with `Department`, `Account`, `Period`, `Budget`, `Actual`, `Currency`.  
**Steps:** validate data types; confirm one currency/period or convert consistently; calculate variance and variance%; flag thresholds; pivot by department; ask an assistant to draft explanations from owner notes only; reconcile totals.  
**Prompt:** “Use the table `ActualBudget`. Calculate actual less budget and variance percentage. Flag absolute variance percentage above 10% and absolute amount above 1,000. Separate overspend and underspend. Do not infer causes. Return formulas and an exceptions table.”  
**Check:** formulas, sign, zero budgets, missing values, currency and totals.

## Word recipe: controlled SOP

**Inputs:** approved process map, policy, role names and record retention rule.  
**Prompt:** “Draft a controlled SOP with purpose, scope, roles, preconditions, steps, exceptions, records, approvals and review date. Use only supplied policy. Mark unresolved decisions `[OWNER CONFIRM]`. Add a revision table.”  
**Check:** no invented authority, complete exceptions, named document owner and approved version.

## PowerPoint recipe: decision brief

**Inputs:** validated report and decision question.  
**Prompt:** “Create a 7-slide outline: decision, context, baseline, options, evidence, risks, recommendation and decision requested. Add source note for each numerical claim. Identify missing evidence before writing slides.”  
**Check:** each slide has one message; charts use correct units; no unsupported causal statements.

## Outlook recipe: correspondence

**Prompt:** “Draft a polite reply based on the email thread. Confirm only commitments that have already been approved. List any question that needs my decision before sending. Do not include confidential information from unrelated threads.”  
**Check:** recipients, quoted history, dates, attachments, commitments and tone. Keep send action human-approved.

## Teams recipe: meeting follow-up

**Prompt:** “Turn this transcript into agenda summary, confirmed decisions, action items (owner/date only if explicit), unresolved points and next meeting questions. Mark uncertain speaker attribution. Do not treat suggestions as decisions.”  
**Check:** participants verify decisions/owners; apply recording and retention policy.

## Power BI recipe: governed metric explanation

Prepare measures and definitions in the semantic model. Ask a natural-language question only where the model supports it. Validate the returned measure, filter context, visual and period against a known query. Use model descriptions and curated/verified answers where available.

## Power Automate recipe: controlled approval

Trigger → validate input → retrieve necessary records → draft AI summary → approval action → authorized update → log result. The AI summary informs the reviewer; it does not replace delegation-of-authority policy. Add duplicate handling, retry rules, timeout path and manual fallback.

## Cross-application exercise
Use one fictional monthly report to create an Excel analysis, Word memo, PowerPoint briefing and Outlook email draft. The same figures must agree across all outputs. Learners identify which values are source data, derived metrics and narrative interpretation.
