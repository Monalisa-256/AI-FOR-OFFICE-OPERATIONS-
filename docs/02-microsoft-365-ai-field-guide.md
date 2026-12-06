# 2. Microsoft 365 AI Field Guide

> **Product naming and availability note (reviewed 6 December 2026):** Microsoft Learn currently uses **Microsoft Copilot** for the licensed work-data-grounded experience (formerly Microsoft 365 Copilot) and **Microsoft Copilot Chat** for a distinct experience. Some older Microsoft 365 app pages, screenshots and tenant menus may still use earlier names. Capabilities, data grounding, application integration, usage-based features and licensing differ by experience, SKU, region, tenant and administrator settings. Confirm the exact experience and licence before teaching or procurement.

Microsoft 365 applications are common work surfaces. AI capability depends on the specific plan, add-on, application version, tenant settings, region, administrator controls and connected data permissions. Verify current entitlements before planning a rollout.

## 2.1 Application-by-application guide

| Application | Useful AI-assisted work | Example output | Review requirement |
|---|---|---|---|
| Excel | Explain formulas, explore tables, summarize trends, draft analysis | Variance commentary | Recalculate and reconcile |
| Word | Draft, rewrite, summarize and structure documents | First draft of a procedure | Check facts, clauses and version |
| PowerPoint | Create an outline and transform source material into slides | Management presentation draft | Validate narrative and figures |
| Outlook | Draft, summarize and prioritize communications | Email response draft | Confirm recipient, tone and commitments |
| Teams | Meeting recap, action extraction and discussion summaries | Decisions and action list | Confirm speaker attribution and decisions |
| OneNote | Organize notes and synthesize material | Topic summary | Check source and context |
| SharePoint / OneDrive | Search and retrieve permitted organizational content | Knowledge-grounded response | Confirm permissions and source version |
| Power BI | Ask questions of a semantic model and assist report creation | Narrative or report draft | Validate model, measures and visuals |
| Power Automate | Trigger and orchestrate business processes | Approval or notification flow | Test permissions, exceptions and logging |

## 2.2 Excel: from spreadsheet to analysis assistant

**Appropriate uses**
- Explain an unfamiliar formula.
- Suggest a formula based on a stated rule.
- Identify missing values and inconsistent formats.
- Summarize trends in a well-structured table.
- Draft variance commentary.
- Explore scenarios and assumptions.

**Example prompt**

> You are assisting a management accountant. Analyse the table named `MonthlyResults`. Compare actual expenditure with budget by department. Calculate variance amount and variance percentage. Flag absolute percentage variances above 8%. Do not change source data. Show the formula or method used, state any assumptions, and provide a concise management commentary. If a required field is missing, ask rather than inventing it.

**Good practice**
1. Convert source ranges into named Excel Tables.
2. Use clear column headers and consistent data types.
3. Separate raw data, calculations and presentation.
4. Check formulas on known sample rows.
5. Reconcile totals to the source system.
6. Preserve an untouched copy of source data.

## 2.3 Word: controlled document drafting

Useful for:
- standard operating procedures;
- job descriptions;
- meeting minutes;
- internal memos;
- policy summaries;
- proposal outlines;
- structured reports.

**Example prompt**

> Draft a standard operating procedure using only the supplied approved policy and process notes. Include purpose, scope, roles, prerequisites, numbered steps, exceptions, records to retain and review owner. Mark missing policy decisions as `[CONFIRM]`. Do not invent legal requirements or approval authorities.

## 2.4 PowerPoint: evidence-led presentations

A sound presentation workflow is:
1. Confirm audience and decision required.
2. Provide approved source material.
3. Generate a slide outline.
4. Review the storyline before generating slides.
5. Add source references and data definitions.
6. Check chart labels, units and dates.
7. Rehearse and remove unsupported claims.

**Example prompt**

> Create a 10-slide executive briefing from the attached approved quarterly report. Audience: executive committee. Decision required: approve the proposed service-improvement pilot. Include an executive summary, current baseline, evidence, options, costs, risks, recommendation, implementation milestones and decision requested. Use only reported figures and flag missing information.

## 2.5 Outlook: communication assistance

AI can help draft and summarize messages, but the sender must verify:
- recipient and copied recipients;
- dates, amounts and commitments;
- tone and confidentiality;
- attachments and links;
- whether the message is authorized to send.

**Prompt**

> Draft a concise, professional follow-up email based on these meeting notes. State the agreed action, owner and due date only where explicitly recorded. List unresolved items separately. Do not imply that a proposal has been approved.

## 2.6 Teams: meetings into accountable actions

A useful meeting record contains:
- meeting name and date;
- attendees, where reliably known;
- agenda items;
- decisions;
- actions, owners and due dates;
- unresolved questions;
- source recording or transcript reference where permitted.

AI-generated transcripts and summaries can misattribute speakers or omit nuance. Meeting participants should confirm decisions and action ownership.

## 2.7 Power BI: analytics, not magic

**Current product-state note:** Microsoft documentation distinguishes report-scoped Copilot from standalone and app-scoped experiences. The current overview states that standalone Copilot in Power BI and app-scoped Copilot in workspace apps are retiring, while Copilot within reports is not affected by that announcement. Some experiences are generally available and others remain in preview. Recheck the live requirements and announcements rather than relying on old screenshots or earlier course notes.

Power BI relies on data models, relationships, measures, refresh processes and permissions. Natural-language questions are only as reliable as the model and definitions behind them.

Before using AI-assisted analytics:
- define business terms and measures;
- clean and document the data model;
- verify row-level security;
- test questions against known answers;
- check capacity, tenant and regional prerequisites;
- label estimates and forecast assumptions.

**Example prompt**

> Using the certified semantic model, summarize revenue, gross margin and order volume by region for the selected quarter. Compare with the prior quarter. Define the measures used, identify incomplete data and do not infer causes from correlation alone.

## 2.8 Power Automate and AI Builder

Power Automate coordinates triggers, conditions, approvals and actions. AI Builder can add document and text intelligence to flows, subject to licensing and environment configuration.

**Example invoice flow**
1. Receive an invoice in an approved mailbox or document library.
2. Store the original file in a controlled location.
3. Extract invoice fields using an approved model.
4. Validate vendor, invoice number, currency and totals.
5. Match against purchase order and receipt data.
6. Route low-confidence or mismatched records to a reviewer.
7. Obtain approval under the financial delegation matrix.
8. Post only through an authorized integration.
9. Log the outcome and retain the source document.

Do not automatically pay invoices solely because a model extracted fields.

## 2.9 Tool selection quick rule

- Need a draft or explanation? Use an approved generative assistant.
- Need structured extraction? Use document intelligence.
- Need repeatable cross-app steps? Use workflow automation.
- Need trusted metrics? Use a governed BI model.
- Need a forecast? Use an appropriate statistical or predictive method with back-testing.
- Need a consequential decision? Use accountable human judgment supported by evidence.
