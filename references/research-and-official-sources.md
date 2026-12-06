> Research approach, evidence classes and the update log are documented in [research methodology](research-methodology.md).

# Research and Official Documentation Register

**Research review date:** 6 December 2026.  
**Scope:** technical protocol documentation, vendor product documentation and selected professional/governance guidance. This is a curated starting library, not an exhaustive systematic literature review. Product capabilities and law change; open the source and verify current status before using it in a deployment or legal decision.

## Model catalogues and vendor model documentation

- [OpenAI API models](https://developers.openai.com/api/docs/models/) — current API model catalogue. Model IDs, modalities, context and pricing can change.
- [OpenAI model and tool guides](https://developers.openai.com/api/docs/guides/tools) — tool options and integration concepts.
- [Anthropic model overview](https://platform.claude.com/docs/en/models/overview) — current model family, capability and context documentation.
- [Google DeepMind model cards](https://deepmind.google/models/model-cards/) — model-specific limitations and intended use.
- [Gemini models](https://deepmind.google/models/gemini/) — current Google model family and product pages.
- [Meta Llama model resources](https://ai.meta.com/resources/models-and-libraries/llama-downloads/) — weights, versions and model terms. Open-weight does not mean unrestricted use; check each licence and acceptable-use policy.
- [Mistral model catalogue](https://docs.mistral.ai/models) — current model list, version/lifecycle pages and model comparison documentation.
- [Meta developer model catalogue](https://dev.meta.ai/) — current hosted Muse model offering; distinguish it from Meta's Llama/open-weight model resources.

## MCP and tool integration

- [MCP latest specification](https://modelcontextprotocol.io/specification/latest) — resolves to version 2026-07-28 at the review date; protocol architecture, JSON-RPC messages, server features, extensions and security principles.
- [MCP specification, 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28) — versioned protocol overview and technical requirements. Verify the latest stable specification and SDK release before implementation.
- [MCP specification changelog](https://modelcontextprotocol.io/specification/draft/changelog) — changes proposed or recorded after the 2025-11-25 specification; draft is not necessarily a stable release.
- [OpenAI: MCP servers and connectors](https://developers.openai.com/api/docs/guides/tools-connectors-mcp) — remote MCP connections, approvals, authentication, tool discovery and security guidance.
- [MCP specification: Security and Trust & Safety](https://modelcontextprotocol.io/specification/2025-11-25) — user consent, privacy, tool safety and sampling controls in the versioned specification.
- [OpenAI function calling](https://developers.openai.com/api/docs/guides/function-calling) — schema-based tool calls and argument validation patterns.
- [Microsoft Copilot Studio MCP](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/copilot-studio-mcp) — MCP integration in Copilot Studio; availability and configuration should be rechecked.

**Research caution:** MCP does not confer authorization. A tool schema does not secure an underlying API. The MCP host, server operator, identity provider and business system all need appropriate controls. Tool output is untrusted content and can include prompt injection.

## Context, retrieval and agent engineering

- [OpenAI conversation state](https://developers.openai.com/api/docs/guides/conversation-state) — managing multi-turn state and context.
- [OpenAI prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching) — performance/cost optimization for repeated prompt prefixes; not durable memory.
- [OpenAI compaction](https://developers.openai.com/api/docs/guides/compaction) — compressing long-running state; inspect retained information for loss of critical details.
- [OpenAI retrieval](https://developers.openai.com/api/docs/guides/retrieval) — vector stores and retrieval concepts.
- [OpenAI file search](https://developers.openai.com/api/docs/guides/tools-file-search) — managed file search tool concepts.
- [Anthropic: manage tool context](https://platform.claude.com/docs/en/agents-and-tools/tool-use/manage-tool-context) — tool discovery and context-management patterns.
- [OpenAI agent learning resources](https://developers.openai.com/learn/agents) — agents and tool orchestration.

## Microsoft 365 and Power Platform

- [Microsoft Copilot overview](https://learn.microsoft.com/en-us/copilot/plan/copilot-overview) — current naming and distinctions between Copilot Chat, licensed Microsoft Copilot and usage-based experiences. This documentation uses Microsoft 365 Copilot as an earlier name where historically relevant.
- [Microsoft Copilot requirements](https://learn.microsoft.com/en-us/copilot/plan/microsoft-copilot-requirements) — licensing, identity, app, network and tenant prerequisites; requirements vary by experience.
- [Microsoft Copilot data, privacy and security](https://learn.microsoft.com/en-us/microsoft-365/copilot/microsoft-365-copilot-privacy) — Microsoft's description of Microsoft 365 commercial data protection, Graph access and privacy commitments. These vendor commitments do not replace tenant permission hygiene or an organization's own risk assessment.
- [Microsoft Copilot Chat privacy and protections](https://learn.microsoft.com/en-us/copilot/plan/privacy-and-protections) — service-boundary and protection information; verify the exact plan and experience in use.
- [Copilot for Power BI overview and requirements](https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-introduction) — requirements depend on the Copilot experience; current documentation describes capacity, admin and region prerequisites. A Pro/PPU licence alone is not sufficient for the capacity requirement described by Microsoft.
- [Copilot verified answers in Power BI](https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-prepare-data-ai-verified-answers) — curate validated answers/model guidance for selected questions.
- [AI Builder invoice processing flow](https://learn.microsoft.com/en-us/ai-builder/flow-invoice-processing) — invoice processing pattern in Power Automate.
- [AI Builder in Power Automate](https://learn.microsoft.com/en-us/ai-builder/use-in-flow-overview) — use AI Builder models in flows.

## Sector and professional references

- [OECD — AI in public procurement](https://www.oecd.org/en/publications/governing-with-artificial-intelligence_795de142-en/full-report/ai-in-public-procurement_2e095543.html) — Procurement-cycle use cases, data governance and risks in public procurement.
- [OECD — AI in manufacturing and logistics optimisation](https://www.oecd.org/en/publications/progress-in-implementing-the-european-union-coordinated-plan-on-artificial-intelligence-volume-2_3ac96d41-en/full-report/ai-in-manufacturing_5df4a60d.html) — Examples and considerations for industrial supply chains, freight logistics and manufacturing.
- [Project Management Institute — Artificial Intelligence and Project Management](https://www.pmi.org/-/media/pmi/documents/public/pdf/artificial-intelligence/community-led-ai-and-project-management-report.pdf) — Project management survey/report with evidence on reporting, monitoring and knowledge work.
- [UNESCO — Guidance for Generative AI in Education and Research](https://www.unesco.org/en/articles/guidance-generative-ai-education-and-research) — Human-centred, privacy-aware and pedagogically grounded use of GenAI.
- [WHO — AI-related health research: ethics review and oversight (21 July 2026)](https://www.who.int/publications/i/item/9789240124073) — Health-research ethics and oversight, including considerations for lower-resource contexts.
- [OECD — Artificial Intelligence and Tourism (18 December 2024)](https://www.oecd.org/en/publications/artificial-intelligence-and-tourism_3f9a4d8d-en.html) — Sector policy analysis for tourism operators, travellers and destinations.
- [OECD — OECD Tourism Trends and Policies 2026](https://www.oecd.org/en/publications/2026/06/oecd-tourism-trends-and-policies-2026_13326fe2/full-report/tourism-trends-performance-and-outlook_e87d10cf.html) — Current tourism sector context, including AI-enabled services and management.
- [European Commission — AI Act transparency guidelines (20 July 2026)](https://digital-strategy.ec.europa.eu/en/library/guidelines-transparency-obligations-providers-and-deployers-ai-systems) — EU-specific Article 50 transparency guidance; legal applicability must be checked for each use.
- [U.S. Federal Trade Commission — Advertising and Marketing Basics](https://consumer.ftc.gov/business-guidance/advertising-marketing) — General U.S. truth-in-advertising principles relevant to AI-assisted marketing claims; not an AI-specific rule.

## Risk, governance and professional guidance

- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) — voluntary risk management framework.
- [NIST Generative AI Profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence) — GenAI-specific risk considerations; published 2024 and subsequently updated/maintained. Check the latest edition and status.
- [Financial Stability Board: Sound Practices for Responsible Adoption of AI](https://www.fsb.org/2026/10/sound-practices-for-responsible-adoption-of-artificial-intelligence-ai-final-report/) — final report dated 15 October 2026, with 12 practices for financial institutions covering governance and AI lifecycle risks.
- [Institute of Internal Auditors: AI Governance Best Practices](https://www.theiia.org/en/content/artificial-intelligence/tools/governance-best-practices/) — internal audit and governance resource.
- [ILO Working Paper 154: AI in Human Resource Management—The Limits of Empiricism](https://www.ilo.org/publications/ai-human-resource-management-limits-empiricism) — published 11 November 2025; examines limitations and risks across recruitment, compensation, scheduling and performance management.
- [WHO: Ethics and governance of AI for health—Guidance on large multi-modal models](https://www.who.int/publications/i/item/9789240084759) — health-specific governance guidance published in 2025. It is not a substitute for local clinical regulation.
- [EU AI Act implementation timeline](https://ai-act-service-desk.ec.europa.eu/en/ai-act/timeline/timeline-implementation-eu-ai-act) — official timeline service. Legal implementation schedules may be amended; consult current legislation and national authorities.
- [American Bar Association Formal Opinion 512](https://www.americanbar.org/content/dam/aba/administrative/professional_responsibility/ethics-opinions/aba-formal-opinion-512.pdf) — U.S.-specific professional responsibility discussion on generative AI. It is not global legal advice.
- [NIST 2026 Roadmap: AI and ML for Smart Manufacturing](https://www.nist.gov/publications/2026-roadmap-artificial-intelligence-and-machine-learning-smart-manufacturing) — manufacturing data, sensing, digital twins, robotics, supply chains and trustworthy industrial AI.

## What the sources support—and what they do not

- Vendor documentation supports statements about that vendor's documented product features, prerequisites and service commitments. It does not prove a specific organization's implementation is configured correctly.
- NIST, FSB, ILO, WHO and IIA sources support risk-management and professional considerations within their stated scopes. They do not make a solution compliant automatically.
- The scenarios, sample datasets, prompts, MCP names and classroom exercises in this repository are **illustrative teaching designs** created for learning. They are not vendor-approved integrations, production code, regulatory interpretations or empirical claims of guaranteed productivity gains.
- Any legal, tax, employment, accounting, medical, safety or procurement deployment must be reviewed against the applicable jurisdiction and relevant professional standards.


## Industry-specific research and professional references

- **Finance and financial institutions:** [Financial Stability Board — Sound Practices for Responsible Adoption of AI (15 October 2026)](https://www.fsb.org/2026/10/sound-practices-for-responsible-adoption-of-artificial-intelligence-ai-final-report/) — financial-sector governance, model selection, explainability, data quality, human oversight and third-party risk. This is not a replacement for accounting standards or local financial regulation.
- **Audit and internal controls:** [The IIA — AI Governance Best Practices (20 November 2026)](https://www.theiia.org/en/content/artificial-intelligence/tools/governance-best-practices/) and [IIA Artificial Intelligence Knowledge Center](https://www.theiia.org/en/resources/knowledge-centers/artificial-intelligence/) — internal audit considerations, governance maturity, control design and independent assurance. Preserve audit independence.
- **Logistics and supply chain:** [World Bank — Logistics Performance Index 2023](https://www.worldbank.org/en/news/press-release/2023/04/21/world-bank-releases-logistics-performance-index-2023) — customs, infrastructure, international shipments, logistics competence, tracking/tracing and timeliness as system-level dimensions. This is not an AI vendor evaluation.
- **Procurement:** [OECD — AI in Public Procurement](https://www.oecd.org/en/publications/governing-with-artificial-intelligence_795de142-en/full-report/ai-in-public-procurement_2e095543.html) — AI across procurement-cycle tasks and public-sector governance. Applicability depends on procurement regime and jurisdiction.
- **Human resources:** [ILO Working Paper 154 — AI in Human Resource Management: The Limits of Empiricism (11 November 2025)](https://www.ilo.org/publications/ai-human-resource-management-limits-empiricism) — analyzes objective design, data quality and opacity risks in recruitment, compensation, scheduling and performance management.
- **Marketing and advertising:** [U.S. Federal Trade Commission — Keep your AI claims in check](https://www.ftc.gov/business-guidance/blog/2023/02/keep-your-ai-claims-check) — U.S. advertising-claims guidance; use as a practical example, not global legal advice. Verify local advertising, consumer and privacy rules.
- **Project management:** [Project Management Institute — Standard for Artificial Intelligence in Portfolio, Program, and Project Management (9 June 2026)](https://www.pmi.org/about/press-media/2026/pmi-publishes-worlds-first-global-standard-for-ai-in-project-work) — a professional standard focused on applying AI in project work. Consult the standard itself for requirements and scope.
- **Legal services:** [American Bar Association Formal Opinion 512](https://www.americanbar.org/content/dam/aba/administrative/professional_responsibility/ethics-opinions/aba-formal-opinion-512.pdf) — U.S. Model Rules analysis concerning generative AI; it is jurisdiction-specific and does not substitute for local bar rules.
- **Education and research:** [UNESCO — Guidance for Generative AI in Education and Research (updated 16 January 2026)](https://www.unesco.org/en/articles/guidance-generative-ai-education-and-research) — human-centred policy, privacy, age-appropriate use, validation and pedagogical design.
- **Healthcare:** [WHO — Artificial intelligence-related health research: ethics review and oversight (21 July 2026)](https://www.who.int/publications/i/item/9789240124073) and [WHO — Ethics and governance of AI for health: guidance on large multi-modal models (25 March 2025)](https://www.who.int/publications/i/item/9789240084759) — health research oversight and health-specific GenAI governance.
- **Manufacturing:** [NIST — 2026 Roadmap on Artificial Intelligence and Machine Learning for Smart Manufacturing (3 July 2026)](https://www.nist.gov/publications/2026-roadmap-artificial-intelligence-and-machine-learning-smart-manufacturing) — industrial data, sensing, digital twins, robotics, safety, explainability and integration barriers.
- **Construction and engineering:** use the [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework), relevant engineering standards, occupational safety rules and contract requirements together. No AI-generated output should replace an approved design, method statement or competent-person safety assessment.
- **Hospitality and customer service:** combine AI-specific risk guidance with sector rules on consumer protection, booking/availability commitments, payment-card security, accessibility, food safety and privacy. This repository does not claim one international law governs these topics.

## Uganda and cross-border data protection references

- [Uganda Data Protection and Privacy Act, 2019](https://ulii.org/sw/akn/ug/act/2019/9/eng%402023-12-31) — primary national legal text.
- [Uganda Data Protection and Privacy Regulations, 2021](https://pdpo.go.ug/media/2022/03/Data_Protection_and_Privacy_Regulations-2021.pdf) — implementing regulations.
- [EU Artificial Intelligence Act — consolidated text as at 27 July 2026](https://eur-lex.europa.eu/eli/reg/2024/1689/2026-07-27/eng) — includes phased application dates; determine territorial scope and system classification with qualified counsel.
