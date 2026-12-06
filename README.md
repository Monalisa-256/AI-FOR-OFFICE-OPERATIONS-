# AI for the Office
## A practical, profession-led guide to AI, Microsoft 365 and workplace transformation

**Repository type:** Professional learning and implementation handbook  
**Audience:** Professionals, department heads, trainers, business owners, analysts and digital-transformation teams  
**Scope:** Microsoft 365 applications, generative AI assistants, analytics, workflow automation and industry-specific use cases

This repository explains **which AI tools to consider, how to apply them, why they matter, what good outputs look like, and how to measure results** across different professions.

It is designed as a practical reference rather than a product advertisement. Tool features, availability, licensing, regional support and tenant configuration change. Confirm the current position with the vendor before procurement or deployment.

## Start here

1. Read [AI at work: foundations](docs/01-ai-at-work-foundations.md).
2. Understand the Microsoft 365 toolset in [Microsoft 365 AI field guide](docs/02-microsoft-365-ai-field-guide.md).
3. Select an industry guide in [`docs/industries/`](docs/industries/).
4. Use the worked scenarios in [`docs/playbooks/`](docs/playbooks/).
5. Adapt the prompt patterns in [`examples/prompts/`](examples/prompts/).
6. Review [security, privacy and governance](docs/10-security-privacy-governance.md) before using real business information.
7. Plan a controlled pilot using [implementation roadmap](docs/11-implementation-roadmap.md).

## Advanced edition

The expanded edition adds dedicated modules on model selection, context engineering, RAG, MCP, agents/tool orchestration, evaluation and observability, together with intensive industry guides, an instructor handbook, labs and role-specific prompt packs.

## What is included

- Core concepts, terminology and responsible-use principles.
- Microsoft Word, Excel, PowerPoint, Outlook, Teams, OneNote and SharePoint workflows, including current Microsoft Copilot experiences where enabled.
- Power BI, Power Automate and AI Builder use cases.
- Profession guides for finance, accounting, audit, logistics, supply chain, procurement, HR, marketing, sales, project management, legal, education, customer service, healthcare administration, manufacturing, construction, hospitality and executive leadership.
- Detailed worked examples, sample data, prompt templates and evaluation checklists.
- Mermaid architecture and process diagrams, plus standalone SVG illustrations.
- Implementation, change-management, measurement and governance guidance.
- Official vendor references and further learning resources.

## Important boundaries

AI output is not automatically correct. Never treat a generated answer as an approved accounting entry, payment instruction, legal opinion, hiring decision, medical judgment, safety instruction or regulatory determination. Use authorized systems, apply access controls, validate source data and require accountable human approval for consequential actions.

The examples use fictional data. Replace them with approved, appropriately protected data only after organizational review.

## Repository map

```text
ai-for-the-office/
├── README.md
├── START-HERE.md
├── CONTRIBUTING.md
├── LICENSE
├── docs/
│   ├── 01–24 core learning and implementation modules
│   ├── curriculum/       # Instructor handbook, paths, workbook, assessments
│   ├── industries/       # 15 detailed industry and profession guides
│   └── playbooks/        # End-to-end applied workflows
├── examples/
│   ├── datasets/         # Synthetic CSV exercises and evaluation data
│   ├── prompts/          # General and industry prompt packs
│   ├── context/          # Context pack templates and examples
│   ├── mcp/              # MCP workshop design
│   └── labs/             # Practical labs and answer keys
├── diagrams/             # SVG illustrations and Mermaid source
└── references/           # Dated catalogues and official research links
```

## Suggested GitHub presentation

Set the repository description to:  
**“Practical AI adoption across Microsoft 365 and professional industries: workflows, prompts, examples, diagrams, governance and implementation.”**

Suggested topics: `artificial-intelligence`, `microsoft-365`, `copilot`, `excel`, `power-bi`, `power-automate`, `business-intelligence`, `workflow-automation`, `digital-transformation`.

## Teaching and technical modules

- [Instructor handbook](docs/curriculum/instructor-handbook.md)
- [Student workbook](docs/curriculum/student-workbook.md)
- [Assessment bank](docs/curriculum/assessment-bank.md)
- [Learning paths](docs/curriculum/learning-paths.md)
- [Microsoft 365 workflow recipes](docs/20-microsoft-365-workflow-recipes.md)
- [Models in practice](docs/19-models-in-practice.md)
- [AI use-case design canvas](docs/21-ai-use-case-design-canvas.md)
- [Model selection](docs/13-models-and-model-selection.md)
- [Context engineering](docs/14-context-engineering.md)
- [RAG and knowledge systems](docs/15-rag-search-and-knowledge-systems.md)
- [MCP](docs/16-model-context-protocol-mcp.md)
- [MCP integration patterns](docs/22-mcp-inventory-and-integration-patterns.md)
- [Agents and tool orchestration](docs/17-agents-tools-and-orchestration.md)
- [Evaluation and observability](docs/18-ai-testing-evaluation-and-observability.md)
- [Hands-on labs and answer keys](examples/labs/lab-manual-and-answer-keys.md)
- [MCP workshop](examples/mcp/mcp-workshop.md)
- [Research and official sources](references/research-and-official-sources.md)
- [Research methodology and accuracy notes](references/research-methodology.md)
- [Model landscape](references/model-landscape.md)
- [Diagram index](diagrams/README.md)

## Currency of this guide

Prepared December 2026. Product capabilities and licensing should be rechecked at the time of use. See [References](references/official-sources.md).
