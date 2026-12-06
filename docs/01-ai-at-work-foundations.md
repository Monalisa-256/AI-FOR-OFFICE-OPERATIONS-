# 1. AI at Work: Foundations

## 1.1 What workplace AI means

Workplace AI is the use of machine-learning systems, language models, document intelligence, prediction, optimization and automation to assist people with work. It may help interpret information, generate drafts, classify records, identify patterns, predict outcomes or coordinate workflow steps.

AI is not one product. It is a set of capabilities embedded in applications and business processes.

## 1.2 Main capability families

| Capability | What it does | Example |
|---|---|---|
| Generative AI | Creates or transforms text, images, code or other content | Drafting a policy summary |
| Retrieval-augmented generation (RAG) | Answers using selected knowledge sources | Finding a procedure in approved policy documents |
| Document intelligence | Extracts fields and text from documents | Reading invoice number and total |
| Predictive analytics | Estimates a future value or probability | Forecasting product demand |
| Classification | Assigns records to categories | Routing a complaint to a department |
| Optimization | Finds a suitable allocation or route under constraints | Vehicle routing |
| Workflow automation | Executes defined steps across systems | Sending an approval request |
| Business intelligence | Models and visualizes operational data | Monthly performance dashboard |

These categories can be combined. For example, a document-processing workflow may extract invoice fields, validate them against a purchase order, route exceptions for review and update an accounting system after approval.

## 1.3 Three levels of adoption

### Level 1 — Personal productivity
A person uses AI to draft, summarize, explain, brainstorm or analyse a file. The person remains responsible for the final work.

### Level 2 — Team workflow
A department standardizes repeatable tasks, shared prompts, templates, approved data sources and review steps.

### Level 3 — Integrated operations
AI services connect with enterprise systems, document stores, analytics platforms and workflow automation under formal governance.

## 1.4 The task-first method

Do not start by asking, “Where can we use AI?” Start with:
- Which task consumes time?
- Which task has repeatable inputs and outputs?
- What is the cost of an error?
- What source data is available?
- Who approves the result?
- Can the result be measured?

Good early candidates are frequent, well-defined and low-risk tasks: summarizing public guidance, drafting routine internal communications, categorizing non-sensitive feedback or analysing synthetic operational data.

## 1.5 Human-in-the-loop operating model

```mermaid
flowchart TD
    A[Business need] --> B[Approved data and instructions]
    B --> C[AI-assisted processing]
    C --> D[Output with source evidence]
    D --> E{Human review}
    E -->|Accept| F[Authorized business action]
    E -->|Correct| G[Revise prompt or data]
    G --> C
    E -->|Reject| H[Escalate or use manual process]
    F --> I[Log outcome and measure quality]
```

AI may propose; an authorized person approves consequential actions. Keep an audit trail where the process requires it.

## 1.6 What AI is good at—and where caution is needed

**Often useful:** first drafts, summarization, extraction, classification, pattern exploration, formula suggestions, translation drafts, meeting action extraction and report narration.

**Needs careful verification:** calculations, citations, policy interpretation, legal language, medical or safety content, forecasts, identity matching, eligibility decisions and anything involving money or rights.

**Common failure modes:** fabricated facts, missing context, incorrect formulas, biased patterns, outdated information, poor source data, ambiguous prompts and confident wording unsupported by evidence.

## 1.7 A practical quality rule

A useful output should be:
- relevant to the task;
- grounded in approved source material;
- complete enough for its intended use;
- traceable where necessary;
- checked for accuracy and bias;
- approved by the correct role.
