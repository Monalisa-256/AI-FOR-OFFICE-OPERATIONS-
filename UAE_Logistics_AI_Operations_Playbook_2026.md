# UAE Logistics, Supply Chain & Transportation

## The AI-enabled Professional Operations Playbook

**Edition:** 2.0 \| UAE professional field edition\
**Format:** Single, self-contained Markdown file; diagrams and illustrations embedded\
**Research cut-off:** 7 December 2026\
**Audience:** Logistics professionals, freight forwarders, customs
clearance teams, transport operators, warehouse teams, supply chain
planners, procurement, finance, customer service, HSE, managers,
directors and business owners\
**Purpose:** A practical training and operating reference for people who
plan, move, store, clear, finance and manage goods across the UAE. It
shows how to combine operational judgement, reliable data, AI and
automation without losing control of service, safety, compliance or
cost.

------------------------------------------------------------------------

> **A note to the reader**\
> This playbook is written for the person who has to get the shipment
> delivered, the warehouse cleared, the customer updated and the numbers
> reconciled. It is not a technology sales brochure. You do not need to
> become a software engineer to benefit from it. You do need to
> understand your process, keep reliable records and know when a
> decision must stay with a qualified person.

## Executive guide: what good looks like

A capable AI-enabled logistics professional does five things
consistently:

1.  **Sees the whole job.** They understand the customer requirement,
    cargo, route, documents, cut-offs, cost and final proof of delivery.
2.  **Works from evidence.** They use the ERP, TMS, WMS, approved
    portals and controlled files as the source of truth, not an old
    email or an AI guess.
3.  **Uses tools for the right work.** AI helps read, compare, explain
    and draft. Business systems record transactions. Automation moves
    approved information between systems.
4.  **Raises problems early.** They identify the owner, urgency, impact
    and next action instead of forwarding an unexplained screenshot.
5.  **Closes the loop.** They confirm completion, retain evidence,
    update the customer and make sure cost and KPI records are correct.

The aim is not to remove people from logistics. It is to remove
avoidable searching, copying, waiting, re-keying and preventable
mistakes so people can focus on judgement, coordination and service.

### How to read the examples

-   **Illustrative scenario** means a realistic training example built
    from common UAE logistics workflows. It is not a claim about a named
    company's actual performance.
-   **Illustrative figures** are assumptions for demonstrating a
    calculation. Replace them with approved company data before using
    the result for a quotation, budget or management decision.
-   **Regulatory check** means verify the latest official notice, portal
    instruction or licensed adviser guidance before acting. A training
    example is never a customs declaration or legal opinion.
-   **AI draft** means a starting point. A responsible employee checks
    the facts, tone, attachments, recipient and approval before sending.

### A simple rule for every task

**Know the job → check the source → decide the next action → record it →
confirm it is complete.**

## Visual map of the playbook

```mermaid
flowchart TD
    A[Customer requirement] --> B[Plan the shipment]
    B --> C[Prepare and verify documents]
    C --> D[Book, clear and release]
    D --> E[Move and handle the cargo]
    E --> F[Proof of delivery / goods receipt]
    F --> G[Cost, invoice and close job]
    H[AI: read, compare, summarise, forecast] -. supports .-> B
    H -. supports .-> C
    H -. supports .-> E
    H -. supports .-> G
    I[Human approval and operational controls] --> C
    I --> D
    I --> E
    I --> G
```

*The AI layer supports the workflow. It does not replace official
records, required approvals or the accountable person.*

------------------------------------------------------------------------

## Contents and learning path

1.  [The UAE logistics
    professional](#part-i----the-uae-logistics-professional)
2.  [AI, automation and connected
    systems](#part-ii----ai-automation-and-connected-systems)
3.  [AI tools, software and MCP
    connections](#part-iii----ai-tools-and-software-stack)
4.  [Data handling and large business
    data](#part-iv----data-handling-and-large-business-data)
5.  [Excel, Power BI, SQL and
    analysis](#part-v----excel-power-bi-sql-and-business-analysis)
6.  [Documents and document
    preparation](#part-vi----documents-and-document-preparation)
7.  [Prompts, negative instructions and human
    writing](#part-vii----positive-prompts-negative-prompts-and-humanisation)
8.  [Error handling and operational
    control](#part-viii----error-handling-and-operational-control)
9.  [Collaboration and work
    management](#part-ix----collaboration-and-work-management)
10. [Role-based training](#part-x----role-based-training)
11. [UAE scenarios and practical
    cases](#part-xi----uae-scenarios-and-practical-cases)
12. [Commercial and financial
    thinking](#part-xii----business-performance-and-financial-thinking)
13. [Daily prompt
    library](#part-xiii----prompt-engineering-for-daily-work)
14. [Implementation roadmap](#part-xiv----implementation-roadmap)
15. [Measuring business
    results](#part-xv----measuring-whether-ai-is-working)
16. [UAE field scenarios and professional document
    examples](#field-guide-realistic-uae-operating-scenarios)
17. [Human writing and prompt
    quality](#the-human-standard-how-to-use-ai-without-sounding-like-ai)
18. [30-day skills sprint and competency
    assessment](#a-30-day-skills-sprint-for-a-uae-logistics-professional)

## How to use this handbook

This is an operating manual, not a software catalogue. Work through it
in this order:

1.  Understand the UAE logistics environment and the end-to-end movement
    of goods.
2.  Learn the data, documents, systems and controls behind each
    operation.
3.  Select tools that solve a measured problem.
4.  Use AI to analyse, draft, check, explain and prepare work.
5.  Automate repeatable steps only after the process is stable.
6.  Keep people accountable for customs, safety, financial, legal and
    customer commitments.
7.  Measure whether the change actually improves service, cost, quality
    or cash flow.

The examples use UAE locations, AED, UAE business processes and UAE
platforms. Where a process differs between Dubai, Abu Dhabi, Sharjah,
the Northern Emirates, a free zone or a mainland entity, the difference
is stated. Always verify current requirements with the competent
authority and the company's licensed customs broker, tax adviser or
legal adviser before acting.

**Important:** This is professional training, not legal, tax,
customs-classification or regulatory advice. Rules, fees, platform
screens, deadlines and service levels can change. Check the issuing
authority's current notice before submitting a declaration, filing a tax
document, operating a vehicle or making a compliance decision.

------------------------------------------------------------------------

# PART I --- THE UAE LOGISTICS PROFESSIONAL

## 1. What an exceptionally effective logistics professional looks like

A high-performing UAE logistics professional combines six capabilities:

  ---------------------------------------------------------------------
  Capability                         What it looks like in daily work
  ---------------------------------- ----------------------------------
  Operational knowledge              Understands cargo, routes, modes,
                                     documents, cut-offs, handling and
                                     service commitments

  Commercial judgement               Understands AED cost, margin,
                                     demurrage, detention, storage,
                                     fuel, labour, claims and customer
                                     value

  Data literacy                      Can clean a spreadsheet, reconcile
                                     records, calculate KPIs and
                                     explain trends

  Digital fluency                    Can work confidently in ERP, TMS,
                                     WMS, customs portals, Microsoft
                                     365 and collaboration systems

  AI fluency                         Uses AI to accelerate analysis and
                                     drafting, but verifies outputs
                                     against source records

  Control discipline                 Protects customer data, follows
                                     approval limits, records decisions
                                     and escalates exceptions early
  ---------------------------------------------------------------------

The goal is not to spend the day typing prompts. The objective is to
become the person who can see a problem earlier, understand its
financial and service impact, coordinate the right people and close the
issue with an auditable record.

### The professional's operating standard

For every important task, know:

-   What outcome is required?
-   Who owns the task?
-   What source data proves the facts?
-   What is the deadline and cut-off?
-   What can go wrong?
-   What is the financial or customer impact?
-   Which system is the official record?
-   What needs human approval?
-   How will completion be confirmed?

### The 10-minute rule

At the start of a task, spend no more than 10 minutes establishing:

1.  The objective.
2.  The source records.
3.  The responsible person.
4.  The deadline.
5.  The likely failure points.
6.  The next action.

Do not spend 40 minutes discussing a task that can be made clear in 10
minutes. Equally, do not rush into execution before the important facts
are established.

## 2. UAE logistics environment: understand the operating map

The UAE is a multi-modal trade, distribution and re-export hub. A
logistics professional may work with sea freight, air freight, road
freight, rail-linked inland logistics, free-zone distribution, bonded
storage, e-commerce fulfilment, project cargo, temperature-controlled
goods or last-mile delivery.

### Important UAE logistics locations and ecosystems

  ---------------------------------------------------------------------
  Location or ecosystem              Typical operational relevance
  ---------------------------------- ----------------------------------
  Jebel Ali Port and JAFZA, Dubai    Containerised sea freight,
                                     free-zone logistics, bonded and
                                     regional distribution, sea-air
                                     connectivity

  Dubai Trade and Dubai Customs      Digital trade services, customs
                                     declarations, cargo services, gate
                                     clearance, manifests, payments and
                                     related processes

  Dubai South and Al Maktoum         Air cargo ecosystem, logistics
  International Airport area         parks, fulfilment and future
                                     logistics capacity

  Dubai International Airport cargo  Air freight, express cargo,
  ecosystem and DAFZA                high-value and time-sensitive
                                     shipments

  Al Hamriya Port and other Dubai    Specific maritime and cargo
  port facilities                    activities; verify the applicable
                                     customs and port procedure

  Khalifa Port and KEZAD, Abu Dhabi  Container, industrial,
                                     manufacturing, warehousing and
                                     multimodal logistics

  ICAD and Mussafah, Abu Dhabi       Industrial distribution, road
                                     transport, project cargo and
                                     manufacturing supply chains

  Sharjah ports and industrial areas Regional distribution, industrial
                                     cargo and road connections

  Khor Fakkan and Fujairah           East-coast maritime access and
                                     specific shipping, port and
                                     logistics activities

  Ras Al Khaimah, Ajman and Umm Al   Industrial, manufacturing,
  Quwain                             warehousing and regional
                                     distribution

  Etihad Rail network                Rail-linked freight and inland
                                     logistics opportunities; confirm
                                     service availability and route
                                     applicability
  ---------------------------------------------------------------------

JAFZA describes a sea-land-air logistics corridor within a
customs-bonded area and a large logistics business community. AD Ports
Group has also described a rail-linked inland logistics network
connecting Khalifa Port, Fujairah Terminals, dry ports and industrial
customers. These are not just geography facts: they affect routing,
inventory placement, lead time, cost and contingency planning.

### UAE-specific digital systems and authorities to know

  ---------------------------------------------------------------------
  System or organisation             Why a logistics professional
                                     should know it
  ---------------------------------- ----------------------------------
  Dubai Trade                        A unified digital platform for
                                     trade and logistics services
                                     across sea, air and land

  Dubai Customs / Mirsal 2           Customs declarations, claims and
                                     customs-related digital processing
                                     in Dubai

  Dubai Customs Maritime ACI         Pre-arrival information
                                     requirements for maritime cargo at
                                     Jebel Ali under the applicable
                                     notice

  Abu Dhabi Mobility / Asateel       Commercial transport permits and
                                     vehicle tracking requirements for
                                     regulated commercial transport
                                     activities in Abu Dhabi

  Dubai RTA                          Commercial transport conditions
                                     and procedures in Dubai

  DP World UAE                       Port and terminal operations,
                                     cargo handling and port digital
                                     systems

  AD Ports Group / KEZAD             Port, industrial zone, logistics
                                     and multimodal networks

  Federal Tax Authority / EmaraTax   Tax registration and tax
                                     administration

  UAE Ministry of Finance eInvoicing Official eInvoicing guidance,
  portal                             timelines and Accredited Service
                                     Provider information

  UAE Pass                           Digital identity authentication
                                     for supported government services

  MOIAT and relevant product         Product conformity or permit
  regulators                         requirements where applicable

  MOCCAE and other competent         Relevant agricultural, food,
  authorities                        animal, environmental or
                                     controlled-goods permits,
                                     depending on cargo

  Civil aviation and airport cargo   Air cargo, security, regulated
  authorities                        cargo and airport-specific
                                     processes
  ---------------------------------------------------------------------

**Operational rule:** A portal is not a substitute for understanding the
transaction. Know the cargo, customs regime, permit requirement,
responsible party, supporting documents and current process before
submitting data.

## 3. The end-to-end UAE shipment lifecycle

![UAE shipment lifecycle](data:image/png;base64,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ESl2nh/VAz9fT2YsCOKv1SG4OTvRpkkNnh3RnfbNa97W+14a24tZi7bz99p9NA6oxMyPRpCQlMpTb84m5EgoZy9cYcn08Xz64yq2BZ9m445jeLq7UKdaOYbf39YykHt+YxQpKOXLl+Gzj57msy9+J/RiBCEhx3h8zABOnrrA7LkrSUlOAcytmWb8OJmvv13Ath0HOXHqAuX8fRn2aF+eGDsgX4Oi9+3dluAQc0uvZk0DsrUQKajtNWlUG18fb65Gx9K/XwfLzKUihaF5s0DKli1tGUC9f7/22V6/956OlClTipm/LSNk7zFS0w1UrujPY4/0YeSwvtjb535eD3ukD6V9vJkzfxUbgvbi5GBP82YBjBs9gBbNAwEYO/peSvt6MW/BGlas2o6rsxPNmtRhzMh7LcuUdHYJSammWy9WNE6FRmIwQvny/kUdipQgYWERONhDjcp+RR2K1ZQLUhiKay44mJKoWyGtqEOREuTwJScMdm7KBZECVlxzK92UTtmKeesyJ0Xj33W7ePn/vsbRwYFFCz6iYsXic65ZK/xiAo52jjaRR8oPKQx5OcfVAktERERERESKjdlzVxK0ZR+79hwB4KGhPUtk8UpEslMBS0RERERERIqNCxcj2B1yjFLeHvTr054JTz1Y1CGJyH9ABSwREREREREpNl5+4VFefuHRog5DRP5jmn9TRERERERERERsmgpYIiIiIiIiIiJi01TAEhERERERERERm6YCloiIiIiIiIiI2DQVsERERERERERExKapgCUiIiIiIiIiIjZNBSwREREREREREbFpKmCJiIiIiIiIiIhNUwFLRERERERERERsmgpYIiIiIiIiIiJi01TAEhERERERERERm6YCloiIiIiIiIiI2DQVsERERERERERExKapgCUiIiIiIiIiIjZNBSwREREREREREbFpNl3AcnCww2QyFnUYUsIYTUYcHOyKOow8US5IYSiuuWAwFa+YxfYZTHbKBZFCUFxzy2Qq6ihEsphM2EweKT+kMOTlHLfpApazoyNp6YaiDkNKGIPBiKODQ1GHkSfKBSkMxTUXUtJs40eclByp6XbKBZFCUFxzKz1NNw3FdhjSTTaTR8oPKQx5OcdtuoDl5OiA0WjEYEgv6lCkhDCZTBiNBpwcbfrUv4FyQQpacc6FdCOkKhWkgBhNkG5EuSBSwIpzbhmNJgzpukiXomf+vWa0mTxSfkhBy+s5bhuZkAtvTzcAEhKSizgSKSmSk1MwmcDdxbmoQ8kT5YIUtOKeC1EJtnEnUoq/2CR75YJIISjuuZWUoOqwFL3kJINN5ZHyQwpaXs9xmy5gOTs54ObiREJCQlGHIiVEYmIS9vb2eLi7FHUoeaJckIJW3HMhUhftUkCuJtrjYG+nXBApYMU9txLi04o6FBGSEtNt6vea8kMKWl7PcZsuYAGU8fEkJTWNhMSkog5Fijmj0UhiYhLeHi7Y2RW/cUOUC1JQSkIuJKTYEZWoC3e5PQajuQWTl4erckGkAJWE3EpNMZCYqFYmUnRMRhNJ8Wk293tN+SEFJT/nuM0XsHy83HFxdiI6OgZNeSC3IyYmDoPRiL+vV1GHki/KBSkoJSUXzkc5KhXktlyMdiTdiHJBpICVlNyKuZKs31xSZGKjUzEaTTaXR8oPKSj5OcdtvoBlZwcV/b1JS0vnSlR0UYcjxVRaWjqx8fH4ervj6uJU1OHki3JBCkJJyoXkNDhzxbGow5FiKinNjrA4B+WCSAErSbmVnmYk6kpKUYcjd6C0NCNxsSk2mUfKDykI+T3Hbb6ABeDp7op/aS/i4hOIj08s6nCkmDEajYRHROJgZ095P++iDue2KBfkdpTEXAiPcyAiXt2nJG/SjXYcu+yMvXJBpECVxNxKiE0lIU7j/ch/x2g0ERmWZNO/15Qfcjtu5xwvNrfrypX2JikljStRUZhMJry8PIo6JCkGzBfsVzCkG6he2Q9Hh+L/4165IPlRcnMhldOR5il4y3ppSme5NfMFthOp6XZUr1xGuSBSQEpubqVxNTIJk8mEp7dtzAQnJVfmhb0x3Wjzv9eUH5Ift3uO2yUkpRabjqtGo4lzYVHEJSTjU8qbUqW8bGpAO7EtaWnphIdHYjAYqFzel1IZ076WBMoFyYs7JRcq+Rio5JOOUkFyk5Rmx7EwZ1INdsoFkQJ0p+SWt68L3j7O+s0lhSItzUjkpSSMBmOxySPlh+RFQZzjxaqABeY7ixfCo7kam4izsxNlSvvi4qJqr2QxGo3ExMQRGx+Pg509VSuWxt215J0jygW5lTsxF9ydTVT3S8fTRS1QJIvBaB5UOizOAXs7e6pWLKNcECkAd2JuOTk7UNrPFWdX220ZI8WLyWgiNjqVuNiUjN9rxSuPlB9yKwV5jhe7Alam2PhkLkXEkJqejrubKx6e7ri5umJvXyyG9ZICZjKZSEpOISkxicTEJAxGIz7e7lTw87bpprcFQbkg11IuRJOabsDH3YifpwEfNyMOSoU7ktEEsUn2XE20JyrBgXQjygXlghQA5ZY5t9zcHXH3csLNzRE7e7U4kbwxmUwkJxlISkwnKT4No9FU7PNI+SHXKqxzvNgWsCCj/2R0PFExCaSlGwBwdHTAwcF8F0hKPqPRQLrBiMFg/vzt7e3x9nDB39fL5mbsKEzKBVEumGXlQjxp6eaWJy6OJpwc0MX7HSLdCKnpdqSZUwEHezu8PFyVCygX5PYot8xyyi1HJ3scHOzUdUpuyWg0YUg3YjCYL8FL2u815YcU9jlerAtY10pITiUxKYXklDTSjSYoEXslt2JvD44ODjg52uPu4oyHu8sd/5+jcuHOpFy4kXLhzqRcuJFyQQqCcutGyi3Jqzspj5Qfd6bCPsdLTAFLRERERERERERKJjUiFxERERERERERm6YCloiIiIiIiIiI2DQVsERERERERERExKapgCUiIiIiIiIiIjZNBSwREREREREREbFpKmCJiIiIiIiIiIhNUwFLRERERERERERsmgpYIiIiIiIiIiJi01TAEhERERERERERm6YCloiIiIiIiIiI2DQVsERERERERERExKapgCUiIiIiIiIiIjZNBSwREREREREREbFpKmCJiIiIiIiIiIhNUwFLRERERERERERsmgpYIiIiIiIiIiJi01TAEhERERERERERm6YCloiIiIiIiIiI2DQVsERERERERERExKapgCUiIiIiIiIiIjZNBSwREREREREREbFpKmCJiIiIiIiIiIhNUwFLRERERERERERsmgpYIiIiIiIiIiJi01TAEhERERERERERm6YCloiIiIiIiIiI2DQVsERERERERERExKapgCUiIiIiIiIiIjZNBSwREREREREREbFpKmCJiIiIiIiIiIhNUwFLRERERERERERsmgpYIiIiIiIiIiJi01TAEhERERERERERm6YCloiIiIiIiIiI2DQVsERERERERERExKapgCUiIiIiIiIiIjZNBSwREREREREREbFpKmCJiIiIiIiIiIhNUwFLRERERERERERsmgpYIiIiIiIiIiJi01TAEhERERERERERm6YCloiIiIiIiIiI2DQVsERERERERERExKapgCUiIiIiIiIiIjZNBSwREREREREREbFpKmCJiIiIiIiIiIhNUwFLRERERERERERsmgpYIiIiIiIiIiJi01TAEhERERERERERm6YCloiIiIiIiIiI2DQVsERERERERERExKapgCUiIiIiIiIiIjZNBSwREREREREREbFpKmCJiIiIiIiIiIhNUwFLRERERERERERsmgpYIiIiIiIiIiJi01TAEhERERERERERm6YCloiIiIiIiIiI2DQVsERERERERERExKapgCUiIiIiIiIiIjZNBSwREREREREREbFpKmCJiIiIiIiIiIhNUwFLRERERERERERsmgpYIiIiIiIiIiJi01TAEhERERERERERm6YCloiIiIiIiIiI2DQVsERERERERERExKapgCUiIiIiIiIiIjZNBSwREREREREREbFpKmCJiIiIiIiIiIhNUwFLRERERERERERsmgpYIiIiIiIiIiJi01TAEhERERERERERm6YCloiIiIiIiIiI2DQVsERERERERERExKapgCUiIiIiIiIiIjZNBSwREREREREREbFpKmCJiIiIiIiIiIhNUwFLRERERERERERsmgpYIiIiIiIiIiJi09YhuuQAAAS6SURBVFTAEhERERERERERm6YCloiIiIiIiIiI2DQVsERERERERERExKapgCUiIiIiIiIiIjZNBSwREREREREREbFpKmCJiIiIiIiIiIhNUwFLRERERERERERsmgpYIiIiIiIiIiJi01TAEhERERERERERm6YCloiIiIiIiIiI2DQVsERERERERERExKapgCUiIiIiIiIiIjZNBSwREREREREREbFpKmCJiIiIiIiIiIhNUwFLRERERERERERsmgpYIiIiIiIiIiJi01TAEhERERERERERm6YCloiIiIiIiIiI2DQVsERERERERERExKapgCUiIiIiIiIiIjZNBSwREREREREREbFpKmCJiIiIiIiIiIhNUwFLRERERERERERsmgpYIiIiIiIiIiJi01TAEhERERERERERm6YCloiIiIiIiIiI2DQVsERERERERERExKapgCUiIiIiIiIiIjZNBSwREREREREREbFpKmCJiIiIiIiIiIhNUwFLRERERERE5P/buX/XuOs4juOv97e99HpJGgsODjqImyBUXdz9F4Tq0FkdBQfp5iL4A5cuCtUpoLMguAkutkuL4KAoCLqUSktJzc8m93EwqSFepG1q7ot5PLbvfX/ca35y9wV6TcACAAAAoNcELAAAAAB6TcACAAAAoNcELAAAAAB6TcACAAAAoNcELAAAAAB6TcACAAAAoNcELAAAAAB6TcACAAAAoNcELAAAAAB6TcACAAAAoNcELAAAAAB6TcACAAAAoNe6JOvTHgEAAAAA+1jvkixNewUAAAAA7ON2l8qv014BAAAAAPu41aXl+2mvAAAAAIDJ2k9dKpemPQMAAAAAJmlVP3Zd2/pq2kMAAAAAYJJu3L6tJFle27ialjPTHgQAAAAAu7Tx5uCxLkkq+WTaawAAAABgj8vz83W9S5L11cFikqUpDwIAAACAv1UWk6RLktOn61bSLkx3EQAAAADctby1Mfg82Q5YSbK5MfNhkhtTmwQAAAAA26ry0alTdSPZFbAWFupmKuenNwsAAAAAkkpujzcHH+wcd7tPjk4MLrbkm8OfBQAAAAB/Gbd6e26uru0c194LVlZWnmjd8e/ScvpwpwEAAABw5FWujE4MXqiqOzsfdXuvGY1GvyXduSRbhzoOAAAAgKNu6VjGZ3fHq2RCwEqS2eHxL6vyxuHsAgAAAIBspcbnhsPhz3tPTAxYSTIazlxord76b3cBAAAAQFqS12aHwy8mndw3YCXJ3Gjwbkud334IAAAAADxsW0lenT05c3G/C/7xEvdJVlbWX25VnyY5+bCWAQAAAHDkLaXG5/b75dWOewpYSbK8vPFsuiwmefrA0wAAAAA42ipXjmV8dtI7r/b6178Q7jY7O3N1NBw8X9XeS7JxoIEAAAAAHEmV3G6t3hydGLxwL/Fq+577t7a29tRm696p5KXcRwQDAAAA4MhabpWPszl4f26urt3PjQ8UsHasrq4+2ap7vbXulaQ9fpBnAQAAAPC/05JcTmVxc33w2cJC3XyQhxwoYN1d0lqtrNx5rlW9mGpnKnkmaY8m9UiS4cP4DgAAAAB6ayPJH5X83tJ+aVU/dON2aWtr5uv5+bp+0If/CZGV9sPZAkBLAAAAAElFTkSuQmCC)

### Diagram: a controlled shipment from order to cash

```mermaid
flowchart LR
    A[Sales order / booking] --> B[Job opened in ERP or TMS]
    B --> C[Document and data checks]
    C --> D[Customs / carrier / terminal steps]
    D --> E[Dispatch and collection]
    E --> F[Delivery and POD]
    F --> G[Cost reconciliation]
    G --> H[Customer invoice and job closure]
    C --> X{Mismatch or missing item?}
    X -- Yes --> Y[Hold affected step, assign owner, resolve]
    Y --> C
    X -- No --> D
```

**Control point:** do not allow a shipment to progress past a required
gate because an AI summary says it is ready. Check the official status
and the supporting evidence.

Use one reference number across the shipment lifecycle wherever the
systems permit it.

### Example: sea import through Jebel Ali to a customer warehouse in Dubai

This is a training example. It is not a substitute for the actual
customer's contract, customs status or current authority requirements.

1.  Customer sends a purchase order or shipping instruction.
2.  Sales or customer service opens a job in the ERP or freight system.
3.  Operations checks commodity description, quantity, packaging,
    weight, dimensions, Incoterms, origin, destination, consignee and
    required permits.
4.  Freight team confirms booking, sailing, cut-off, free time and
    carrier terms.
5.  Supplier or shipper provides commercial invoice, packing list,
    certificate of origin where required, and shipping data.
6.  Shipping line or authorised party prepares and submits required
    manifest and bill of lading information.
7.  For Jebel Ali maritime shipments, the team checks the current Dubai
    Customs ACI notice and the responsible submitter, required
    information and voyage-based deadline.
8.  Customs team checks the correct declaration regime and required
    supporting records.
9.  Dubai Trade / Dubai Customs processes the relevant declaration and
    service steps.
10. Port or terminal release and delivery-order requirements are
    checked.
11. Transport team confirms vehicle, driver, permit, access, slot,
    route, delivery address and customer receiving window.
12. Warehouse checks capacity, labour, unloading equipment and receiving
    plan.
13. Driver completes collection and provides status updates.
14. Warehouse checks count, condition, seals and discrepancies.
15. POD or goods-received record is captured.
16. Finance matches supplier/carrier charges, customer rate,
    accessorials and supporting evidence.
17. Customer invoice is issued using the approved finance process and,
    where applicable, the UAE eInvoicing framework.
18. Job is reconciled and closed.
19. KPI data is updated: transit time, clearance time, dwell, delivery
    performance, cost, gross margin and claims.

### The key idea: one operational truth

Do not allow one team to work from an email, another from a WhatsApp
screenshot, another from a spreadsheet and another from an outdated ERP
record without reconciliation.

The official system of record must be clear. Messages and AI summaries
may support the process, but they do not replace the controlled record.

------------------------------------------------------------------------

# PART II --- AI, AUTOMATION AND CONNECTED SYSTEMS

## 4. Understand the technology correctly

  -----------------------------------------------------------------------
  Technology              What it does            UAE logistics example
  ----------------------- ----------------------- -----------------------
  Generative AI           Drafts, summarises,     Draft a customer delay
                          explains, classifies    notice using verified
                          and analyses content    shipment facts

  Predictive analytics    Estimates what may      Predict likely delivery
                          happen                  delay using historical
                                                  lane and traffic data

  Machine learning        Learns patterns from    Estimate demand or
                          historical data         identify suspicious
                                                  freight cost patterns

  Computer vision         Interprets images and   Read pallet labels,
                          video                   detect damaged
                                                  packaging or count
                                                  items

  OCR / intelligent       Extracts fields from    Extract invoice number,
  document processing     scans and PDFs          shipper, consignee,
                                                  weights and line items

  Optimisation            Finds a better          Allocate deliveries to
                          combination under       vehicles while
                          constraints             respecting capacity and
                                                  time windows

  Workflow automation     Moves work between      Create a task when a
                          systems using rules     shipment status changes

  AI agent                Performs a multi-step   Retrieve a shipment,
                          task using approved     compare milestones and
                          tools                   prepare an exception
                                                  report

  IoT / telematics        Collects data from      Vehicle location,
                          devices and vehicles    temperature, fuel and
                                                  engine alerts

  Robotics / automation   Performs physical or    Warehouse conveyors,
                          repetitive work         sortation, AMRs and
                                                  automated storage
  -----------------------------------------------------------------------

### AI is not a source of truth

AI can produce a convincing answer using incomplete, outdated or
incorrect information. It can misread an Arabic or English document,
confuse a master bill with a house bill, mix gross and chargeable
weight, or invent a missing customs field.

Treat AI as an assistant that proposes work. Verify important facts in
the source system.

## 5. Where AI creates measurable value

  -----------------------------------------------------------------------
  Business area           AI-assisted activity    Human responsibility
  ----------------------- ----------------------- -----------------------
  Freight forwarding      Extract booking details Confirm rates, routing,
                          and prepare job records carrier booking and
                                                  customer commitment

  Customs documentation   Compare invoice,        Confirm tariff
                          packing list, manifest  classification,
                          and bill of lading      declaration accuracy
                          fields                  and legal requirements

  Transport               Predict ETA and flag    Approve route changes
                          route deviation         and safety-sensitive
                                                  decisions

  Warehouse               Forecast workload and   Confirm stock
                          identify inventory      adjustments, damage and
                          discrepancies           write-offs

  Procurement             Compare quotations and  Approve vendor
                          supplier performance    selection and contract
                                                  terms

  Finance                 Match invoices, PODs    Approve payment, tax
                          and job charges         treatment and credit
                                                  notes

  Customer service        Draft status updates    Confirm the event and
                          from shipment events    send sensitive
                                                  commitments

  Management              Prepare dashboards and  Decide on resource
                          explain KPI movement    allocation and
                                                  corrective action

  HSE                     Summarise incidents and Conduct investigation
                          identify recurring      and determine
                          patterns                corrective action
  -----------------------------------------------------------------------

## 6. What to automate first

Automate work that is frequent, structured, rule-based, measurable and
reversible.

### High-value first automations

1.  Email or portal intake to a structured job record.
2.  Document extraction into a draft shipment record.
3.  Missing-document reminders.
4.  Shipment milestone alerts.
5.  ETA exception alerts.
6.  POD collection reminders.
7.  Invoice-to-job matching.
8.  Daily operations report generation.
9.  Customer update drafts.
10. Expiry reminders for vehicle, driver, insurance or permit records.
11. Warehouse low-stock alerts.
12. Supplier quotation comparison.
13. Duplicate invoice and duplicate shipment detection.
14. Daily unbilled-job report.
15. Weekly KPI pack.

### Where automation should stop

Do not allow a general AI model to independently:

-   Submit customs declarations.
-   Decide HS codes or legal customs treatment.
-   Change declared values or quantities.
-   Approve payments or bank details.
-   Issue refunds or credit notes.
-   Change a customer rate or contract.
-   Authorise a dangerous load or unsafe route.
-   Override vehicle or driver compliance controls.
-   Delete source records.
-   Send legally sensitive customer statements without review.

These may be automated only through controlled, tested, authorised
business systems with clear approval gates and audit logs.

## 7. The automation design pattern

![AI and human automation controls](data:image/png;base64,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)

### Diagram: safe automation pattern

```mermaid
flowchart TD
    A[Trigger: email, file, event or scheduled check] --> B[Validate sender and reference]
    B --> C[Extract required fields]
    C --> D{Validation passed?}
    D -- No --> E[Create exception and notify owner]
    D -- Yes --> F[Check duplicate and business rules]
    F --> G{Approval required?}
    G -- Yes --> H[Human reviews and approves]
    G -- No --> I[Execute permitted action]
    H --> I
    I --> J[Write result to system of record]
    J --> K[Log, reconcile and monitor]
    K --> L{Failed or uncertain?}
    L -- Yes --> E
    L -- No --> M[Close with evidence]
```

Use this sequence for every automation:

**Trigger → Read → Validate → Decide → Approve → Execute → Confirm → Log
→ Escalate**

Example: POD-to-invoice workflow.

1.  Trigger: POD uploaded to the job.
2.  Read: OCR extracts job reference, delivery date, receiver name and
    received quantity.
3.  Validate: compare job reference, customer, order quantity and
    delivery location.
4.  Decide: determine whether the delivery is complete, partial or
    disputed.
5.  Approve: route exceptions to the operations supervisor.
6.  Execute: mark POD status and prepare an invoice draft.
7.  Confirm: verify that the finance system accepted the draft.
8.  Log: record source document, extraction values, reviewer and
    timestamp.
9.  Escalate: if the POD is missing, illegible, inconsistent or
    disputed.

A workflow is not successful merely because it ran. It is successful
when the correct business result is confirmed.

------------------------------------------------------------------------

# PART III --- AI TOOLS AND SOFTWARE STACK

## 8. Which AI tools to use

Tool selection depends on the company's data classification, licensing,
integration, user skills and approval rules. Do not buy every tool.

### General AI assistants

  -----------------------------------------------------------------------
  Tool                    Best use                Good practice
  ----------------------- ----------------------- -----------------------
  ChatGPT Business /      Analysis, document      Use an approved
  Enterprise              drafting, spreadsheet   business workspace and
                          reasoning, SOPs,        approved connectors
                          structured prompts and  
                          connected workflows     

  Microsoft 365 Copilot   Work within Word,       Use when the company
                          Excel, PowerPoint,      operates in Microsoft
                          Outlook and Teams       365 and permissions are
                                                  well managed

  Google Gemini for       Docs, Sheets, Gmail,    Use when the
  Workspace               Drive and collaborative organisation runs
                          work                    Google Workspace

  Claude for work         Long-document analysis, Use approved enterprise
                          reasoning, drafting and controls and verify
                          structured review       outputs

  Perplexity              Research with visible   Check primary sources
                          sources and current web and publication dates
                          discovery               

  NotebookLM              Study approved          Use a controlled source
                          reference documents,    set; do not treat
                          manuals and policies    generated summaries as
                                                  legal authority
  -----------------------------------------------------------------------

No single assistant is best for every task. Run a small controlled
comparison using the same anonymised task, score accuracy and
usefulness, and choose based on the result.

### Data and analytics tools

  ---------------------------------------------------------------------
  Tool                               Use
  ---------------------------------- ----------------------------------
  Excel                              Daily operational analysis,
                                     reconciliations, rate comparisons
                                     and controlled templates

  Power Query                        Import, clean, combine and refresh
                                     data from multiple files and
                                     systems

  Power Pivot / Excel Data Model     Analyse relationships and larger
                                     structured datasets

  Power BI                           KPI dashboards, management
                                     reporting and operational
                                     visibility

  SQL                                Query structured ERP, TMS, WMS and
                                     finance data

  Python with pandas                 Repeatable analysis, data
                                     cleaning, exception detection and
                                     statistical work

  Microsoft Fabric or a governed     Enterprise-scale data engineering
  data warehouse                     and analytics

  Tableau / Looker                   Alternative business intelligence
                                     platforms where already adopted
  ---------------------------------------------------------------------

### Document and presentation tools

  ---------------------------------------------------------------------
  Tool                               Use
  ---------------------------------- ----------------------------------
  Microsoft Word                     SOPs, reports, policies,
                                     procedures, letters and formal
                                     documents

  Microsoft Excel                    Registers, costing models,
                                     reconciliations, schedules and
                                     analysis

  Microsoft PowerPoint               Management reviews, training,
                                     proposals and operational
                                     improvement plans

  SharePoint / OneDrive              Controlled document storage,
                                     versioning and collaboration

  Adobe Acrobat                      PDF review, OCR, page extraction,
                                     form preparation and controlled
                                     signing workflows

  PowerPoint Copilot / approved      Create first drafts from verified
  presentation AI                    content

  Canva                              Visual training material, simple
                                     infographics and communication
                                     assets

  Grammarly / Microsoft Editor       Grammar, clarity and consistency
                                     review

  DeepL or approved translation      Translation support; bilingual
  service                            legal or customs wording must be
                                     reviewed by a competent person
  ---------------------------------------------------------------------

### Automation platforms

  ---------------------------------------------------------------------
  Platform                           Best fit
  ---------------------------------- ----------------------------------
  Power Automate                     Microsoft 365 and business process
                                     automation

  n8n                                Flexible workflow orchestration,
                                     APIs and AI workflows

  Make                               Visual integration of cloud
                                     applications

  Zapier                             Simple application-to-application
                                     automation

  UiPath                             Enterprise robotic process
                                     automation where legacy systems
                                     lack APIs

  Azure Logic Apps                   Governed enterprise integration in
                                     Microsoft environments
  ---------------------------------------------------------------------

### Logistics systems

  ---------------------------------------------------------------------
  System category                    Examples to evaluate
  ---------------------------------- ----------------------------------
  Freight forwarding / forwarding    CargoWise, Magaya and suitable
  ERP                                UAE/GCC-focused platforms

  ERP                                SAP S/4HANA, Oracle Fusion Cloud,
                                     Microsoft Dynamics 365, Odoo

  Transportation management          SAP TM, Oracle Transportation
                                     Management and specialised TMS
                                     platforms

  Warehouse management               SAP EWM, Manhattan, Oracle WMS and
                                     specialised WMS platforms

  Fleet telematics                   Geotab, Samsara, Motive, Wialon
                                     and approved local providers

  Procurement                        SAP Ariba, Coupa and controlled
                                     procurement modules

  Customer service                   Zendesk, Intercom, Freshdesk,
                                     approved CRM and WhatsApp Business
                                     integrations

  Document processing                ABBYY, Azure AI Document
                                     Intelligence, Google Document AI
                                     and approved OCR / IDP providers

  E-signature                        DocuSign and other approved
                                     trust-service solutions
  ---------------------------------------------------------------------

These are evaluation candidates, not a claim that every vendor is
locally licensed, available, integrated or suitable for every UAE
business. Ask for UAE references, local support, data residency options,
integration details, implementation cost and service-level commitments.

## 9. The MCPs to use

### Diagram: a practical, controlled MCP architecture

```mermaid
flowchart TB
    U[Authorised employee] --> A[Approved AI assistant]
    A --> P[Policy, identity and permission checks]
    P --> M[MCP / approved connector gateway]
    M --> D[Read-only ERP, TMS, WMS and CRM views]
    M --> F[SharePoint / document repository]
    M --> B[Power BI / governed SQL views]
    M --> W[Workflow platform: Power Automate or n8n]
    W --> H[Human approval queue]
    H --> S[Approved business-system action]
    S --> L[Audit log and reconciliation]
    D --> A
    F --> A
    B --> A
```

**Design principle:** the AI assistant should not receive broad
database, mailbox or payment permissions. Give it the smallest access
needed for the task, begin with read-only access and add tightly
controlled actions only after testing.

### What MCP means

MCP means Model Context Protocol. It is a standard that allows an AI
client to connect to approved tools and data sources. An MCP server may
expose read-only search, document retrieval, workflow execution or other
actions.

MCP is not an AI model, not an ERP and not a logistics platform. It is a
controlled connection layer.

### Recommended MCP architecture for a UAE logistics company

  -----------------------------------------------------------------------
  MCP / connector         What it should connect  Priority
  category                to                      
  ----------------------- ----------------------- -----------------------
  Microsoft 365 MCP       SharePoint, OneDrive,   Very high for
                          Outlook, Teams, Word,   Microsoft-based
                          Excel and approved      companies
                          business content        

  Google Workspace MCP    Drive, Gmail, Sheets,   Very high for
                          Docs and Calendar       Google-based companies

  ERP MCP                 Customer, supplier,     Very high
                          job, order, invoice and 
                          finance records         

  TMS MCP                 Shipment, route,        Very high
                          carrier, ETA, cost and  
                          POD data                

  WMS MCP                 Inventory, locations,   Very high
                          receipts, picks,        
                          dispatch and stock      
                          exceptions              

  BI / SQL MCP            Approved read-only      Very high
                          datasets, KPI views and 
                          analytics queries       

  Customs / trade portal  Approved API or         High, but strict
  integration             controlled access to    controls
                          customs and trade       
                          services                

  Fleet / telematics MCP  Vehicle location,       High
                          driver events,          
                          maintenance and fuel    
                          data                    

  CRM / customer service  Customer records,       High
  MCP                     cases, complaints and   
                          approved communication  
                          history                 

  Procurement MCP         RFQs, quotations,       Medium to high
                          purchase orders,        
                          supplier records and    
                          approvals               

  Document management MCP Approved file search,   High
                          extraction, metadata    
                          and version history     

  Automation MCP          n8n, Power Automate or  High after governance
                          other workflow          is in place
                          execution               

  Research MCP            Current official        High
                          guidance, vendor        
                          documentation and       
                          market intelligence     

  Finance MCP             Approved read-only      High; payment actions
                          invoice, cost and       need strong controls
                          reconciliation views    
  -----------------------------------------------------------------------

### The first MCPs to deploy

For a typical UAE logistics business using Microsoft 365:

1.  Microsoft 365 / SharePoint / OneDrive connector.
2.  Read-only ERP connector.
3.  Read-only TMS connector.
4.  Read-only WMS connector.
5.  Power BI or SQL analytics connector.
6.  Power Automate or n8n workflow connector.
7.  Document processing connector.
8.  Fleet telematics connector.
9.  Approved research connector.

If the business uses Google Workspace, replace the Microsoft 365
connector with the approved Google Workspace integration. Do not install
two overlapping ecosystems without a business reason.

### MCP security rules

-   Use the official vendor or a reviewed, maintained implementation.
-   Give each MCP only the minimum permissions needed.
-   Start read-only.
-   Use separate credentials for each server.
-   Prefer short-lived OAuth tokens and narrow scopes.
-   Do not place passwords, API keys or tokens in prompts or
    spreadsheets.
-   Test access with a non-production account.
-   Require approval for write actions.
-   Log who requested the action, what tool ran, what records changed
    and whether the action succeeded.
-   Review tool schemas and permissions when the MCP server changes.
-   Treat tool descriptions, document content and returned records as
    untrusted input.
-   Do not allow an external document to instruct an AI agent to ignore
    policy or expose records.
-   Do not expose unrestricted database queries or unrestricted
    file-system access.
-   Have IT/security approve the MCP before business use.

### A safe MCP permission model

  ---------------------------------------------------------------------
  Action                             Default permission
  ---------------------------------- ----------------------------------
  Search shipment status             Read-only

  Read job cost and customer rate    Read-only, role-limited

  Draft customer update              Draft only

  Send customer update               Human approval

  Create a job                       Draft or approval required

  Change shipment milestone          Restricted, logged

  Submit customs declaration         Human-controlled official portal
                                     process

  Approve invoice                    Human finance approver

  Release payment                    Not available to a general AI
                                     agent

  Delete a record                    Disabled for general-purpose AI
  ---------------------------------------------------------------------

------------------------------------------------------------------------

# PART IV --- DATA HANDLING AND LARGE BUSINESS DATA

## 10. Build a trusted data foundation

![Logistics data architecture](data:image/png;base64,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)

### Diagram: turn operational records into trusted reporting

```mermaid
flowchart LR
    A[ERP / TMS / WMS / GPS / portals] --> B[Raw landing zone]
    B --> C[Validation and data-quality checks]
    C --> D[Clean, standardised tables]
    D --> E[Governed KPI model]
    E --> F[Power BI dashboards]
    E --> G[Approved AI analysis]
    C --> H[Quarantine and data-owner review]
```

Keep raw source data unchanged. Record every transformation. Quarantine
records that fail validation rather than silently correcting or deleting
them.

AI cannot repair a business that has inconsistent master data, duplicate
references, missing timestamps and undocumented processes.

### Minimum master data

-   Customer ID and legal entity name.
-   Supplier and carrier ID.
-   UAE trade licence / registration references where lawfully needed.
-   VAT TRN and tax identifiers where relevant.
-   Shipment/job reference.
-   Purchase order and sales order reference.
-   Container number and seal number.
-   Master and house bill of lading numbers.
-   Air waybill number.
-   Vehicle and trailer IDs.
-   Driver ID, with personal data restricted.
-   Warehouse, location and bin ID.
-   SKU, item description and unit of measure.
-   HS code / tariff classification field with source and authorised
    reviewer.
-   Origin, destination and country codes.
-   Incoterms and named place.
-   Currency and exchange-rate source.
-   Cost code and revenue code.
-   Event timestamp and event source.
-   Document type, version and status.

### Data dictionary

Every important field should have:

  ---------------------------------------------------------------------------------------
  Field       Definition          Format        Source of    Owner           Validation
                                                truth                        
  ----------- ------------------- ------------- ------------ --------------- ------------
  Job ID      Unique internal     Text          ERP /        Operations      Must be
              shipment identifier               forwarding                   unique
                                                system                       

  Container   Carrier/container   Text          Shipping     Operations      Format check
  number      identifier                        line /                       and document
                                                source                       match
                                                document                     

  Gross       Total cargo and     Numeric +     Verified     Documentation   Unit and
  weight      packaging weight    unit          shipping                     range check
                                                document /                   
                                                scale                        

  ETA         Estimated arrival   Date-time +   Carrier /    Operations      Timestamp
              time                time zone     approved                     and source
                                                visibility                   required
                                                source                       

  POD status  Proof-of-delivery   Controlled    POD          Delivery team   Completed
              state               list          repository /                 only with
                                                TMS                          evidence

  Job margin  Revenue less        AED           Finance      Finance         Reconciled
              attributable costs                system                       to job
                                                                             ledger
  ---------------------------------------------------------------------------------------

### Data quality dimensions

1.  Accuracy: Does the field match the source?
2.  Completeness: Is a required field missing?
3.  Consistency: Do systems agree?
4.  Validity: Is the value in an accepted format or range?
5.  Uniqueness: Are duplicates present?
6.  Timeliness: Is the data current enough for the decision?
7.  Traceability: Can the source and change history be identified?

## 11. Handling large business datasets

### Do not load everything into one spreadsheet

For a business with hundreds of thousands or millions of shipment
events, use a layered design:

**Source systems → secure data ingestion → staging → cleaned model →
governed data warehouse/lakehouse → semantic model → dashboards and AI
analysis**

Possible technology choices include SQL databases, Microsoft Fabric,
Azure Data Factory, Power BI, approved cloud storage and Python
pipelines. Choose based on the company's architecture and security
controls.

### Separate raw, cleaned and reporting data

-   Raw layer: preserve original imported records and source metadata.
-   Staging layer: standardise names, date formats, currencies, units
    and IDs.
-   Curated layer: apply approved business rules and reconcile records.
-   Reporting layer: publish trusted KPIs and role-based views.

Never overwrite the raw source data during cleaning.

### Large dataset workflow

1.  Define the business question.
2.  Identify the official source systems.
3.  Record the date range and extraction time.
4.  Select only necessary columns.
5.  Filter by relevant dates, customers, lanes or job types.
6.  Preserve unique IDs.
7.  Standardise units and currencies.
8.  Deduplicate using a documented key.
9.  Check missing values.
10. Reconcile row counts and financial totals.
11. Create a data dictionary.
12. Publish a validated dataset.
13. Record transformation steps and version.
14. Run analysis.
15. Have the data owner sign off material outputs.

### Practical example

A Dubai freight forwarder has 1.8 million shipment event rows across 18
months.

Do not paste the entire dataset into a chatbot.

Instead:

-   Extract the required period from the TMS database.
-   Use SQL to filter by emirate, mode, customer and shipment status.
-   Use Power Query or Python to standardise event names and time zones.
-   Build a curated shipment table and a shipment-event table.
-   Create Power BI measures for on-time delivery, dwell, average
    clearance time and job margin.
-   Use AI to explain unusual patterns using aggregated, approved
    outputs.
-   Drill down into source records for exceptions.

### Data tools by size

  ---------------------------------------------------------------------
  Dataset / operating scale          Practical approach
  ---------------------------------- ----------------------------------
  Up to 50,000 rows                  Excel Tables, Power Query and
                                     PivotTables

  50,000 to 500,000 rows             64-bit Excel, Power Query, Data
                                     Model and Power BI

  500,000 to several million rows    SQL, Power BI, dataflows or
                                     Fabric; Excel for extracts and
                                     review

  High-volume multi-system           Data warehouse/lakehouse, governed
  enterprise                         pipelines, semantic models and
                                     role-based BI
  ---------------------------------------------------------------------

These are practical planning bands, not technical hard limits. Hardware,
file structure, formulas, query folding, memory and licensing determine
actual performance.

### Excel limits and good practice

An Excel worksheet supports 1,048,576 rows. That does not mean it is the
right place to store all company history. Use Power Query and the Data
Model or a database for larger work.

Use 64-bit Excel for larger models where the organisation supports it.
Avoid volatile formulas and unnecessary formatting over entire columns.
Use tables, structured references, named ranges and refreshable queries.

## 12. Data protection and confidentiality in the UAE

The UAE Personal Data Protection Law (Federal Decree-Law No. 45 of 2021)
is an important baseline for personal data processing. However, the
applicable regime depends on the entity, location and activity. DIFC and
ADGM have their own data protection frameworks. Government data,
regulated sectors, contracts and free-zone requirements may add
obligations.

### Classify data before sending it to AI

  -----------------------------------------------------------------------
  Classification          Examples                AI handling
  ----------------------- ----------------------- -----------------------
  Public                  Published port          Approved public AI
                          announcements, public   tools may be used
                          vendor manuals          

  Internal                Generic SOP,            Approved company
                          non-sensitive process   workspace
                          map                     

  Confidential            Customer rates,         Only approved
                          shipment records,       enterprise AI with
                          supplier quotations,    access controls and
                          job margins             permitted data handling

  Restricted              Passports, Emirates     Do not upload to
                          IDs, personal phone     general AI; use
                          numbers, bank details,  approved controlled
                          credentials,            systems and
                          security-sensitive data minimisation
  -----------------------------------------------------------------------

### Never paste into an unapproved AI tool

-   Passport or Emirates ID images.
-   Driver personal records.
-   Customer bank details.
-   Bank account changes.
-   Login credentials, API keys or access tokens.
-   Full customer contracts with confidential pricing.
-   Sensitive shipment manifests or restricted cargo details.
-   Personal phone numbers and home addresses.
-   Employee disciplinary or medical records.
-   Security incident reports with restricted details.

### Data minimisation procedure

Before using AI:

1.  Remove names if they are not required.
2.  Replace customer names with Customer A, Customer B.
3.  Mask telephone numbers and personal IDs.
4.  Remove bank details and credentials.
5.  Keep only fields needed for the task.
6.  Use aggregated data where possible.
7.  Use approved company workspaces and retention settings.
8.  Follow the company's data classification and retention policy.

### UAE cross-border transfer check

Before sending personal data to a cloud AI service, check:

-   Which entity is the data controller?
-   Which law applies?
-   What is the processing purpose?
-   What lawful basis or consent is required?
-   Where is data hosted and processed?
-   Is a transfer outside the UAE involved?
-   What contractual safeguards apply?
-   Who can access the data?
-   How can data be deleted or exported?
-   What happens after the contract ends?

Do not assume that a vendor's marketing statement alone establishes
compliance.

------------------------------------------------------------------------

# PART V --- EXCEL, POWER BI, SQL AND BUSINESS ANALYSIS

## 13. Excel skills every UAE logistics professional should master

### Essential features

-   Excel Tables.
-   Sort and filter.
-   Data validation.
-   Conditional formatting.
-   XLOOKUP.
-   SUMIFS and COUNTIFS.
-   IF, IFS and IFERROR.
-   TEXT, DATE, EOMONTH and NETWORKDAYS where suitable.
-   PivotTables and PivotCharts.
-   Power Query.
-   Data Model and relationships.
-   Duplicate checks.
-   Formula auditing.
-   Sheet protection and workbook permissions.
-   CSV import/export.
-   Power Automate integration where approved.

### Example formulas

Assume a table called `Shipments` with columns `JobID`, `Customer`,
`RevenueAED`, `CostAED`, `PODDate`, `DueDate`, `Status` and
`ContainerNo`.

**Gross profit per job**

``` excel
=[@RevenueAED]-[@CostAED]
```

**Gross margin percentage**

``` excel
=IFERROR(([@RevenueAED]-[@CostAED]) / [@RevenueAED],0)
```

**Identify late delivery**

``` excel
=IF(AND([@PODDate]<>"",[@PODDate]>[@DueDate]),"Late","On time / not delivered")
```

**Count jobs for a customer**

``` excel
=COUNTIFS(Shipments[Customer],A2)
```

**Total revenue by customer**

``` excel
=SUMIFS(Shipments[RevenueAED],Shipments[Customer],A2)
```

**Flag duplicate container numbers**

``` excel
=IF(COUNTIF(Shipments[ContainerNo],[@ContainerNo])>1,"Check duplicate","Unique")
```

A duplicate container number is not automatically an error: the same
container may have multiple legs or jobs. Validate against shipment
type, time period and job reference before treating it as a duplicate.

### Spreadsheet design rules

-   One row represents one defined record.
-   One column represents one field.
-   Do not merge cells in raw data.
-   Do not use colour as the only status indicator.
-   Keep dates as dates, not text.
-   Store currency and units explicitly.
-   Do not mix AED, USD and EUR without a currency field and approved
    exchange-rate method.
-   Keep formulas separate from imported source fields.
-   Use a unique key.
-   Add a data dictionary.
-   Protect formula cells.
-   Record refresh date and source.
-   Keep a change log for critical workbooks.
-   Reconcile totals to the source system.

## 14. Power BI dashboards for UAE logistics

### Dashboard 1: Executive control tower

-   Total shipments open.
-   On-time delivery percentage.
-   Revenue AED.
-   Direct cost AED.
-   Gross profit AED.
-   Gross margin percentage.
-   Customs holds.
-   Port and warehouse dwell.
-   Unbilled completed jobs.
-   Customer claims.
-   Top five cost exceptions.
-   Top five delayed lanes.

### Dashboard 2: Freight forwarding

-   Jobs by mode.
-   Jobs by origin/destination.
-   Bookings by carrier.
-   ETA variance.
-   Documentation completeness.
-   Customs clearance time.
-   Demurrage and detention exposure.
-   Gross profit per job.
-   Unbilled jobs.

### Dashboard 3: Fleet and transport

-   Vehicle utilisation.
-   Empty kilometres.
-   Fuel consumption.
-   Cost per kilometre.
-   Cost per delivery.
-   Driver compliance.
-   Vehicle downtime.
-   On-time pickup and delivery.
-   Failed delivery rate.
-   Route deviation alerts.

### Dashboard 4: Warehouse

-   Inventory accuracy.
-   Order picking accuracy.
-   Dock-to-stock time.
-   Pick rate.
-   Dispatch accuracy.
-   Space utilisation.
-   Damaged stock.
-   Expiry risk.
-   Labour productivity.
-   Stock ageing.

### Dashboard 5: Finance

-   Revenue and cost by job.
-   Gross margin by customer.
-   Supplier invoice match rate.
-   Unbilled completed jobs.
-   Receivables ageing.
-   Payables ageing.
-   Disputed charges.
-   Credit note frequency.
-   VAT / tax data completeness.
-   eInvoicing readiness status.

### KPI definitions

  ---------------------------------------------------------------------
  KPI                                Formula
  ---------------------------------- ----------------------------------
  On-time delivery                   Deliveries on or before agreed
                                     time ÷ total deliveries × 100

  On-time pickup                     Pickups on or before agreed time ÷
                                     total pickups × 100

  Cost per delivery                  Attributable delivery cost ÷
                                     completed deliveries

  Cost per kilometre                 Attributable vehicle cost ÷
                                     kilometres driven

  Empty kilometre ratio              Empty kilometres ÷ total
                                     kilometres × 100

  Vehicle utilisation                Used capacity or productive time ÷
                                     available capacity or time × 100

  Warehouse inventory accuracy       Correct counted stock lines ÷
                                     counted stock lines × 100

  Picking accuracy                   Correct order lines picked ÷ total
                                     order lines picked × 100

  Dock-to-stock time                 Time goods become available for
                                     use minus receiving time

  Job gross profit                   Job revenue minus attributable job
                                     cost

  Job gross margin                   Job gross profit ÷ job revenue ×
                                     100

  Invoice match rate                 Invoices matched without exception
                                     ÷ invoices processed × 100

  Dwell time                         Time cargo spends at a location
                                     between defined arrival and
                                     departure events

  Claims rate                        Number of claims ÷ total completed
                                     jobs × 100
  ---------------------------------------------------------------------

Define the numerator, denominator, time window and event timestamps
before comparing teams. Never compare KPIs calculated differently.

## 15. SQL and Python for deeper analysis

### SQL: useful queries

**Jobs delivered late**

``` sql
SELECT
    job_id,
    customer_id,
    origin,
    destination,
    promised_delivery,
    actual_delivery,
    DATEDIFF(hour, promised_delivery, actual_delivery) AS delay_hours
FROM shipment_jobs
WHERE actual_delivery > promised_delivery;
```

**Monthly revenue and gross profit**

``` sql
SELECT
    YEAR(delivery_date) AS delivery_year,
    MONTH(delivery_date) AS delivery_month,
    SUM(revenue_aed) AS revenue_aed,
    SUM(revenue_aed - direct_cost_aed) AS gross_profit_aed
FROM shipment_jobs
WHERE delivery_date >= '2026-01-01'
GROUP BY YEAR(delivery_date), MONTH(delivery_date)
ORDER BY delivery_year, delivery_month;
```

SQL date functions vary by database. Adapt syntax to SQL Server,
PostgreSQL, Oracle or the company's platform.

### Python: useful work

-   Clean and standardise shipment exports.
-   Reconcile job references between TMS and finance.
-   Identify duplicate records.
-   Detect unusual fuel consumption.
-   Calculate route and customer profitability.
-   Forecast warehouse workload.
-   Analyse late-delivery patterns.
-   Build repeatable monthly reports.

Use a governed development environment, version control, code review and
approved data access. Do not run unreviewed scripts against production
systems.

------------------------------------------------------------------------

# PART VI --- DOCUMENTS AND DOCUMENT PREPARATION

## 16. The UAE logistics document library

### Diagram: document control from receipt to archive

```mermaid
flowchart TD
    A[Document received] --> B[Register job reference and version]
    B --> C[Extract fields with OCR / AI]
    C --> D[Compare with PO, booking and master data]
    D --> E{All checks pass?}
    E -- No --> F[Exception register and human review]
    F --> D
    E -- Yes --> G[Approved document set]
    G --> H[Submit / share through authorised channel]
    H --> I[Store final copy, timestamp and evidence]
```

The exact documents depend on cargo, customs regime, mode, contract,
port, free zone, regulator and transaction. The following is a practical
working library, not a universal checklist for every shipment.

### A. Commercial and customer documents

  -----------------------------------------------------------------------
  Document          Purpose           AI support        Human check
  ----------------- ----------------- ----------------- -----------------
  Customer          Offer rates and   Draft structure   Rate, validity,
  quotation         service scope     and compare rate  exclusions, VAT
                                      options           treatment and
                                                        margin

  Service proposal  Explain logistics Create outline    Feasibility,
                    solution          and executive     resources and
                                      summary           contractual
                                                        commitments

  Rate sheet        Maintain agreed   Compare revisions Effective dates,
                    charges           and identify gaps currencies,
                                                        surcharges and
                                                        approval

  Sales order       Record customer   Extract fields    Customer, items,
                    requirement       into draft        quantities and
                                                        price

  Purchase order    Authorise         Compare with      Approval, terms,
                    procurement       supplier          quantity and
                                      quotation         budget

  Customer SOP      Explain agreed    Draft from        Customer approval
                    handling process  verified workflow and version
                                                        control

  Customer status   Communicate       Draft from        Event truth, ETA
  update            shipment progress confirmed         source and
                                      milestones        commitment

  Complaint         Respond to        Structure facts   Root cause,
  response          service failure   and action plan   liability and
                                                        tone

  Service review    Review            Analyse KPIs and  Correctness and
  report            performance       trends            agreed actions
  -----------------------------------------------------------------------

### B. Sea freight documents

  ------------------------------------------------------------------------
  Document          Purpose            AI support        Human check
  ----------------- ------------------ ----------------- -----------------
  Shipping          Provides shipment  Extract and       Shipper,
  instruction       and bill-of-lading compare fields    consignee, notify
                    details                              party, goods
                                                         description

  Master Bill of    Contract/receipt   Field extraction  Carrier's final
  Lading            document issued by and mismatch      issued document
                    carrier or agent   check             

  House Bill of     Forwarder's bill   Compare to        Parties, cargo
  Lading            for the house      shipping          and references
                    shipment           instruction       

  Cargo manifest    Lists cargo        Field validation  Responsible
                    details for a                        submitter and
                    conveyance                           authority
                                                         requirements

  Arrival notice    Advises arrival    Draft customer    Arrival details,
                    and relevant       notification      charges and
                    charges/process                      deadlines

  Delivery order    Authorises cargo   Check reference   Authenticity,
                    delivery under the and status        release status
                    relevant process                     and fees

  Commercial        States goods,      Extract fields    Value, currency,
  invoice           seller, buyer,     and compare       item description
                    value and terms                      and tax/customs
                                                         data

  Packing list      Shows packages,    Compare totals    Physical
                    weights and        and package       consistency
                    dimensions         counts            

  Certificate of    Evidence of origin Extract data      Issuer, origin
  origin            under applicable                     and validity
                    rules                                

  Cargo insurance   Evidence of        Summarise cover   Insured party,
  certificate       insurance cover    fields            goods, route,
                                                         exclusions and
                                                         dates
  ------------------------------------------------------------------------

### C. Air freight documents

-   Air Waybill (AWB) or House Air Waybill (HAWB).
-   Master Air Waybill (MAWB).
-   Commercial invoice.
-   Packing list.
-   Export or import declaration, as applicable.
-   Security or screening records, where applicable.
-   Dangerous goods declaration, where applicable.
-   Temperature or handling instructions, where applicable.
-   Delivery order or cargo release records.
-   Proof of delivery.

Do not ask AI to decide whether cargo is dangerous goods or whether it
is acceptable for air carriage. Refer to the shipper's declaration,
competent dangerous goods personnel, airline requirements and applicable
regulations.

### D. UAE customs and trade documents

Depending on the transaction and customs regime, the team may need:

-   Customs declaration.
-   Commercial invoice.
-   Packing list.
-   Certificate of origin.
-   Bill of lading or air waybill.
-   Delivery order.
-   Manifest details.
-   Import, export, transit, transfer or temporary admission references.
-   Permit or NOC from a relevant authority.
-   Product conformity or restricted-goods approvals, where applicable.
-   Proof of payment or customs guarantee where required.
-   Exit or movement evidence where relevant.

Dubai Trade lists customs declaration regimes including import, export,
transit, transfer and temporary admission. The Dubai Customs service
description lists invoice, packing list, certificate of origin and
restricted-entity permit as required documents for the relevant service.
Always check the current service page and transaction-specific rules.

### E. Road transport and fleet documents

-   Vehicle registration and insurance records.
-   Commercial transport activity and vehicle permits, where required.
-   Driver licence and relevant driver permits.
-   Asateel records for applicable Abu Dhabi commercial transport
    activities.
-   Vehicle inspection and maintenance records.
-   Trip sheet.
-   Delivery note.
-   POD.
-   Vehicle pre-trip checklist.
-   Accident / incident report.
-   Temperature log for controlled cargo.
-   Load plan and weight distribution record.
-   Fuel and toll records.
-   Customer access and delivery appointment confirmation.

Dubai RTA publishes commercial transport conditions and procedures for
different activities. Abu Dhabi Mobility's Asateel platform covers
company operation permits, vehicle permits and driver permits for
relevant commercial transport activities; it also states that
functioning approved onboard tracking devices are required for vehicle
permits.

### F. Warehouse documents

-   Goods received note (GRN).
-   Put-away list.
-   Stock transfer note.
-   Picking list.
-   Packing list.
-   Dispatch note.
-   Cycle count sheet.
-   Stock adjustment request.
-   Damage report.
-   Expiry / batch report.
-   Inventory ageing report.
-   Temperature log.
-   Warehouse incident report.
-   Returns authorisation.
-   Return goods receipt.
-   Delivery discrepancy report.

### G. Finance and procurement documents

-   Supplier quotation.
-   RFQ.
-   Bid comparison.
-   Purchase order.
-   Goods received note.
-   Supplier invoice.
-   Customer invoice.
-   Credit note.
-   Debit note.
-   Payment request.
-   Expense claim.
-   Job costing sheet.
-   Accrual schedule.
-   Customer statement.
-   Supplier statement.
-   Bank reconciliation.
-   VAT supporting schedule.
-   eInvoicing exception report.

### H. Management and compliance documents

-   Daily operations report.
-   Weekly KPI report.
-   Monthly management report.
-   Root cause analysis.
-   Corrective and preventive action report.
-   Risk register.
-   Internal audit checklist.
-   Training record.
-   HSE inspection.
-   Incident investigation.
-   Business continuity plan.
-   Data processing register.
-   Vendor due diligence.
-   System access review.
-   SOP and revision history.

## 17. How to prepare a professional document

### Standard document workflow

1.  Identify the audience and decision required.
2.  Gather verified source records.
3.  Confirm document owner and approver.
4.  Use the approved company template.
5.  Draft with AI only from supplied facts.
6.  Check names, dates, references, units and amounts.
7.  Validate against source documents.
8.  Check legal and commercial wording.
9.  Apply document number, version, date and classification.
10. Obtain required approval.
11. Save in the approved repository.
12. Send using the approved channel.
13. Record the final version and evidence of issue.

### Document control fields

Every controlled document should have:

-   Document title.
-   Document ID.
-   Department.
-   Owner.
-   Version.
-   Issue date.
-   Review date.
-   Approver.
-   Confidentiality classification.
-   Related process.
-   Change history.
-   Superseded version reference.

### Word document standards

-   Use built-in heading styles.
-   Use a table of contents for long documents.
-   Use consistent fonts and spacing.
-   Use tables for structured facts.
-   Avoid manual spacing to align content.
-   Use page numbers and document IDs.
-   Use headers and footers for controlled documents.
-   Use track changes for reviews.
-   Use comments for unresolved decisions.
-   Keep source references and appendices.
-   Run accessibility and spelling checks.
-   Export PDF only after final approval.

### Excel document standards

-   Separate raw data, calculations and output.
-   Label every column.
-   State units and currencies.
-   Use a unique record key.
-   Use formula cells consistently.
-   Protect formulas.
-   Validate data entry.
-   Use conditional formatting carefully.
-   Include assumptions and source notes.
-   Reconcile totals before release.

### PowerPoint standards

A management presentation should answer:

1.  What happened?
2.  Why did it happen?
3.  What is the financial or service impact?
4.  What is the evidence?
5.  What action is recommended?
6.  Who owns the action?
7.  By when will it be completed?

One slide should communicate one main point. Put detailed tables in an
appendix. Never use an AI-generated chart without checking the
underlying numbers.

------------------------------------------------------------------------

# PART VII --- POSITIVE PROMPTS, NEGATIVE PROMPTS AND HUMANISATION

## 18. The structure of a high-quality prompt

Use this structure:

**Role + Context + Task + Source Data + Constraints + Output Format +
Validation + Approval Boundary**

A prompt is not a replacement for good source data. If you do not
provide the shipment reference, actual event, source and deadline, the
model cannot reliably know them.

### Positive prompt template

``` text
Act as an experienced UAE logistics operations analyst.

Context:
We operate freight and transport services in the UAE. The shipment is moving from [origin] to [destination]. The job reference is [reference].

Task:
Analyse the supplied shipment records and identify delays, missing documents, cost exposure and the next operational actions.

Use only:
[approved source files or data tables]

Rules:
- Do not invent facts.
- Do not assume an ETA that is not present in the source.
- Distinguish confirmed facts from estimates.
- Show AED amounts and state the currency.
- Preserve shipment and container references exactly.
- Flag inconsistent data.
- State which fields require human confirmation.
- Do not make customs classification or legal decisions.

Output:
1. Executive summary.
2. Exception table.
3. Evidence and source field.
4. Financial or service impact.
5. Recommended action.
6. Responsible role.
7. Deadline.
8. Items requiring approval.

Before finalising, check that every factual statement is supported by the supplied data.
```

## 19. Positive prompts for UAE logistics roles

### A. Freight forwarding executive

``` text
Act as a senior freight forwarding operations specialist working in Dubai.

Review the attached job file, booking confirmation, commercial invoice, packing list and bill of lading draft.

Compare:
- Shipper and consignee
- Notify party
- Job reference
- Container number
- Seal number
- Package count
- Goods description
- Gross weight
- Measurement / CBM
- Port of loading
- Port of discharge
- Final destination
- Vessel and voyage
- ETA
- Incoterms

Return a mismatch register with document name, field, value in each document, risk, correction owner and status.

Do not change the documents. Do not invent missing values. Highlight any field that needs confirmation from the shipper, carrier or customs specialist.
```

### B. Customs documentation reviewer

``` text
Act as a UAE customs documentation quality reviewer.

Compare the supplied invoice, packing list, transport document and draft declaration.

Identify:
- Missing documents
- Inconsistent descriptions
- Quantity differences
- Weight and package differences
- Currency and value inconsistencies
- Origin discrepancies
- Missing permit evidence
- Unclear or incomplete fields

Do not assign or confirm an HS code. Do not decide customs value, duty, origin or admissibility. Flag these for the authorised customs professional.

Use a table with severity, source, discrepancy, evidence, next action and responsible person.
```

### C. Transport dispatcher

``` text
Act as a UAE transport planning analyst.

Plan the assigned deliveries between the listed Dubai, Sharjah and Abu Dhabi locations.

Use only the provided:
- Vehicle capacities
- Driver shifts
- Delivery windows
- Cargo dimensions and weights
- Vehicle restrictions
- Permit status
- Confirmed customer appointments
- Approved route and traffic data

Identify capacity conflicts, time-window risks, permit gaps and likely late deliveries.

Do not assume that a vehicle can enter a restricted area. Do not create an unsafe schedule or exceed legal working limits.

Return a proposed plan and list every assumption that needs dispatcher approval.
```

### D. Warehouse manager

``` text
Act as a warehouse performance analyst for a UAE distribution centre.

Analyse the attached receiving, put-away, picking, dispatch and stock-count data.

Find:
- Inventory accuracy problems
- Slow-moving and ageing stock
- Picking errors
- Receiving delays
- Space utilisation issues
- Labour bottlenecks
- Damaged stock
- Repeated SKU or location errors

Calculate each KPI and show the formula, source columns and date range.

Separate data errors from operational problems. Recommend actions by cost, service impact and ease of implementation.
```

### E. Fleet manager

``` text
Act as a UAE fleet performance analyst.

Analyse the vehicle, trip, fuel, maintenance and delivery dataset.

Calculate:
- Cost per kilometre
- Fuel consumption per 100 km
- Empty kilometre ratio
- Vehicle utilisation
- On-time delivery
- Vehicle downtime
- Maintenance cost per vehicle
- Cost per completed delivery

Compare similar vehicle types and routes. Identify unusual values and explain which records need checking.

Do not accuse a driver of misconduct based only on an outlier. Identify the evidence required for a fair investigation.
```

### F. Procurement officer

``` text
Act as a UAE logistics procurement analyst.

Compare the supplied quotations for vehicle rental, warehouse services, packaging, fuel or transport subcontracting.

Normalise:
- Currency
- VAT treatment
- Unit of measure
- Delivery or service location
- Validity
- Lead time
- Payment terms
- Exclusions
- Insurance
- SLA
- Penalties
- Additional charges

Calculate total cost of ownership for the stated period. Identify missing terms and commercial risks.

Do not recommend a supplier solely because its headline price is lowest.
```

### G. Finance analyst

``` text
Act as a UAE logistics finance analyst.

Reconcile the job ledger, supplier invoices, POD records, customer rates and approved accessorial charges.

Identify:
- Completed jobs not invoiced
- Supplier invoices without job references
- Duplicate invoices
- Cost not linked to a job
- Rate differences
- Unapproved surcharges
- Missing POD
- Negative or unusually low margins

Use AED as the reporting currency unless a record states otherwise. Do not alter ledger data. Produce an exception list with supporting references and proposed owner.
```

### H. Customer service officer

``` text
Act as a professional UAE logistics customer service officer.

Prepare a customer update using only the confirmed shipment events supplied below.

Tone:
Professional, clear, calm and accountable.

Include:
- Shipment reference
- Last confirmed milestone
- Current status
- Confirmed ETA or clearly labelled estimated ETA
- Action being taken
- Next update time

Do not blame a carrier or authority without evidence. Do not promise a delivery time that operations has not confirmed.
```

### I. Operations manager

``` text
Act as an operations manager preparing a daily UAE logistics control report.

Analyse the approved operational dataset and report:
- Open shipments
- Late deliveries
- Customs holds
- Port and warehouse dwell risks
- Vehicle shortages
- Missing documents
- Unbilled jobs
- High-cost exceptions
- Customer complaints
- HSE or compliance issues

Rank exceptions by urgency, customer impact and AED exposure.

For every issue, provide one action, one accountable owner and one deadline. Distinguish confirmed facts from estimates.
```

### J. Management presentation

``` text
Create a management presentation from the verified monthly KPI report for a UAE logistics company.

Audience: General Manager, Finance Director and Operations Director.

Structure:
1. Executive summary.
2. Monthly operating performance.
3. Revenue, direct cost and gross margin in AED.
4. On-time delivery and customer service.
5. Customs, port and warehouse dwell.
6. Fleet and labour productivity.
7. Top five operational risks.
8. Root causes supported by evidence.
9. Corrective actions, owners and deadlines.
10. Decisions required from management.

Use clear business language. Do not invent data, benchmarks or market statistics. Add a source note to every chart. Put detailed tables in the appendix.
```

## 20. Negative prompts and instructions

A negative prompt tells the AI what not to do. It is especially useful
when documents, calculations or compliance-sensitive facts are involved.

### General negative prompt

``` text
Do not:
- Invent facts, dates, shipment events, prices or references.
- Create fake citations or claim to have checked a system you did not access.
- Guess customs requirements, HS codes, duty rates or permit status.
- Mix confirmed and estimated information.
- Change original source values.
- Omit uncertainty or missing information.
- Use generic filler phrases.
- Repeat the same point in several sections.
- Add fake quotations or unsupported market claims.
- Make commitments on behalf of the company.
- Send messages or submit transactions without approval.
- Expose personal, confidential or restricted data.
If information is missing, write "Not provided" and identify the exact source needed.
```

### Negative prompt for reports

``` text
Avoid:
- "In today's fast-paced world"
- "It is important to note that" when it adds no value
- "Leverage synergies" without explaining the actual action
- Repeating the executive summary in every section
- Unexplained acronyms
- Unsupported claims of significant improvement
- Generic recommendations such as "improve communication"
- Charts without units, date range or source
- Percentages without a denominator
- AED values without a period or cost basis
```

### Negative prompt for spreadsheets

``` text
Do not:
- Reorder source rows unless requested.
- Drop records silently.
- Remove duplicates without documenting the rule.
- Replace missing values with zero.
- Convert text IDs into numbers.
- Round financial values without stating the rule.
- Mix currencies.
- Change formulas or source data.
- Hide errors.
- Treat blank delivery dates as on-time.
- Assume every duplicate container number is an error.
```

### Negative prompt for customs and legal content

``` text
Do not:
- Present a general internet answer as an official UAE customs instruction.
- Assume the same rule applies to every emirate or free zone.
- Treat a previous notice as current without checking its status.
- Decide HS classification, customs value, origin or admissibility.
- Invent a required document or permit.
- Submit or amend an official declaration.
- Treat a PDF invoice as a compliant structured e-invoice.
Escalate any uncertain regulatory issue to the authorised specialist and current official authority source.
```

**Important distinction:** These prompts are quality controls. They are
not methods for bypassing AI detection or concealing the use of AI.
Follow employer, customer, tender, academic and legal disclosure
requirements.

## 21. Humanisation: make business writing sound like a competent professional

Humanisation means clear, specific, accountable writing based on real
facts. It does not mean adding spelling mistakes or disguising
AI-generated content.

### Replace generic writing with operational writing

  ---------------------------------------------------------------------
  Generic wording                    Better operational wording
  ---------------------------------- ----------------------------------
  We are working to resolve the      The carrier has not confirmed the
  issue.                             revised collection slot.
                                     Operations will follow up by 14:00
                                     UAE time.

  There was a delay due to           The delivery missed the agreed
  unforeseen circumstances.          window because the receiving
                                     appointment was not confirmed
                                     before dispatch.

  We will improve efficiency.        The team will introduce a daily
                                     09:00 exception review and assign
                                     one owner to every shipment at
                                     risk.

  We value your business.            We recognise that the missed
                                     delivery affected your receiving
                                     schedule. We will provide the next
                                     verified update by 16:00.

  The shipment is being processed.   The documents are under review.
                                     Customs release has not yet been
                                     confirmed.

  The issue has been escalated.      The operations manager has
                                     assigned the case to the customs
                                     team and requested a response by
                                     13:00.
  ---------------------------------------------------------------------

### Human writing checklist

-   State the real issue.
-   Use the exact shipment or job reference.
-   Use dates and UAE time where relevant.
-   Say what is confirmed and what is not.
-   Explain the next action.
-   Name the responsible team or role.
-   Give a realistic next update time.
-   Avoid fake certainty.
-   Remove empty phrases.
-   Read the message aloud before sending.
-   Follow the organisation's AI disclosure policy.

------------------------------------------------------------------------

# PART VIII --- ERROR HANDLING AND OPERATIONAL CONTROL

## 22. The exception management system

![Exception management workflow](data:image/png;base64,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5fb9xbc/VRpPbeVBbTF6vNXJWwAAAACoaw22gLV2/VbNW7jc639Ll//l8vxZPy3RjNmLncud2rfUpMvHyM/PqmcevM7lfj73Pfm2klNdf7p+cP8eatv6SKHLZrfr9ode1eGUkpktDodDn02f61I08rNadMHYYc7lIQN7qWWzBOdyfkGh7nj4DWVm5zjXrVi7UY+9NEWTP5up59+cqsdenCx//8qvDN24ZZceff59Z1GisLBIj704WVvdfj1t7OlDXJYj3G7mPnfhMmVXMnPGk66d2mjIgJ4u6265/xX9s3mnczk1PUM33/+ydu5Jcq4LCQnShIvP9Kmt+iQqMrzcpaiz5y9z/j89I0s33/eyCouKXGbFbdu9z7CxDDvpRAWVucG43e7QLQ+8oj37D0kqyYHp3y/Qh5/PqjSe2sqD2mK0eGsibwEAAACgrjXYe2C998l3Pm3fqkUTzZ/+pqSS2SUPPfOe8zGL2aznH7nBedPnPj066eJxI/TZ9LmSSgou9zzxtj547QHnc0wmk15+/BadO+EB58yUNX9v0UlnXKuWLZooOSVDaemu9/257doL1bpFE+ey2WzScw/fqEuue1S2f29y/euyNRo4+hqd0L6lMnNytdntMq6H7rhKURGu95ly1793F302fa5mzP1VTRNitC8pudwX2gF9umpw/x6uY9Syicvylm17NOD0SYqNjlD/3l31zIPXVdpuqecfuVFjLrtbh5JLinm79x3UGRffqZbNEmSxWrVr9wEV22wu4/DS4zcrOrLyftVnVotFpw3p7VLQ/Oh/P2j9ph2KaBSi31esV3Z2rq6/apwWL12t9ZtKLvfcun2vLpj0sDq0aaYn7rvGULGEhARp0mVj9Mb7Xzr3s37TDp0y9gY1axKnzOw8paVnqnWLJioqKnYWttzVVh7UFqPFW1N5CwAAAAB1qcHOwKouh8Ohux77jzKzsp3rJlxytrp0dL130z03X6r42Ejn8sLfVmrqV3NctunaqY0+eesRl8JLUbFNW7btcSleBQT4675bLit3k2yp5BfM3n35XoWFHrmZem5evlas3ejyJdjPatHDd07QBWNPq7KPt15zvnp376js7Fxt2rq7XPGqTatEvfHM7eWeN3bUEMXFRLqsy8nN1849SSosKqqy3VLxsZGa/uGz6up2P6yde5K0bcdel+JVZES4Jr9yv0YO7ef1/uur+269XAmxUS7r/ly9QT8t/FPZ2bk6e9Rg3XbthRo1rH+5bRYsWWXIWG68+lwNG9LbZRu73aFdew8qLT1T0ZGN9NrTt8liqfylqDbyoDYZKd6aylsAAAAAqEsNdgZWdU35/HuXywlbJMbr9usuKLddWGiwHrt3kq6/6wXnumdf/0SD+nZTqzKzqPr16qyFM97WF9/O0y+/rtSWbXuUmZWt4OBgJTaO0ckDe+n8scPUvGl8uTZKnTq4txbPfFtTv56rRUtWa9uu/crKylFAgJ+aJyZoUN9uuuTcUWqRWPE+ygrw99dn/31cU7+eq29/WKSdew/IbrOreWK8zhg+UFdfcrbHm6WHhARp2uSn9fzrH2vVus1Ky8hSo7BQtWrRRIP7dffQUsWaNo7Vd588r3mLluvHeUu05u8tSk7NkM1uV2SjUHVs30pDB/TUeWNO9fgrjw1RQly0Zn72ov4z5Wv98usKHTyUqvCwUHVo10IXjRuuM04bKEmadOkYpaZl6seflyo5JUNxsZEaMbSvIWPxs1r07kv3adp3P+urmfO1ZcdeOewOJcRHa9hJvXXVJWcqITaq3H23Avz9ysVU03lQ24wSb03mLQAAAADUFVNOXqGj6s1Qn/UdcbXLPbqmf/isenZtX4cRAUfY7Q51GniBioqPzLxbNPMdNWsSV4dRAQAAAACMhBlYAGqF3e7Qrj0HlHQoRQeT03TocKouGjfC5bI6SVq+ar1L8SoyIlyJjWOPdbgAAAAAAAOjgAWg1pw/8SGlpGU4l7fv2q8n77tGfn4lLz37DhzWEy9/4PKcM0cMcvmVTwAAAAAAKGABqBVms0k3XX2uHn9pinPdlzPma/7iFerUvqUyMrO1efseFRQUOh+Pj43UzRPPrYtwAQAAAAAGRgELQK254sLTlZKWqbc//Fp2e8nt9lLSMvTbH2vLbduuTTO99exdiomKONZhAgAAAAAMjgIWgFp1x/UXasyokzRtxnz9sXK9du1JUk5ungIC/BUdGa4uHVtr5Kn9NXrYAOelhQAAAAAAlMWvEAIAAAAAAMDQzHUdAAAAAAAAAFAZClgAAAAAAAAwNApYAAAAAAAAMDQKWAAAAAAAADA0ClgAAAAAAAAwNApYAAAAAAAAMDQKWAAAAAAAADA0ClgAAAAAAAAwNApYAAAAAAAAMDQKWAAAAAAAADA0ClgAAAAAAAAwNMuDDz38WF0HcbRee/8zvfXRV/p29gLnv58XL9df/2xRXEykYqIi6jrEGnHLQy8oOzdfndu3rutQ6tz19z0rm82mjm1b1mo7KWkZeu7ND/Xp1z8qMDBAL/936jFp91g7VuMJ4zPiuVBVTHX12ujNWH3y1Sx9MWOuThvc79gFZkCMAwAAAI6Wta4DqCnxMVGaePFY53JaZrYWLF2hp1//QPffdKU6HeUXm58W/6Htu/fp2kvHHW2oXu+zNtqsr9zH4pJzRimxaXytt7t42UrtP5Sse2+6QglxMQoJCjzqdo14XI/VeALV4X5+GiWHyBuUZZTzEgAAoKFqMAWsgEB/dWzXymVd7+6ddNfjr2ruot89FrBsdrvMJpNMJlOV+9+5Z3+NxertPmujTSM5mvE/qV/P2grLRVZOnqKjGqlDm5ZVtuttf4x4XI/VeB7vfDnnj+Y5DY37+WmUHCJv6o4R88KX87Iu4/fUthHHEwAAwF2DKWB54me1qlmTBCWnZjjXXXfPMzrn9FP096ZtWrdhi95+7j75+fnp61nztWzlX8rIylFEeKgG9emhcWecKovZrGde/0D/bN0hSfrtj9V66r4blNg4Xt/NXqhf/1iljKxsRUc20siTB2j4yf2dbdlsNn35/c9a+uda5eXnq3nTxrronJFq16q5x322aNrY+VxPj0uS2WzSd3NKLpEsKCpSx7YtNfHisWoUFlrSpt1eZVzuioqLK+2/JE26+ymNHXmykg6naPnqDbLZitWlY1tNvHisQkOCvW7b0/jbbHZN/Wa21m/artzcPEVHNtJpQ/pp5NABFY7Fc29+pFGnDNCYkUO97sON9z+vMaNOVlp6phYvW63C4vLjV9aTr76vzdt3S5Iuu/lhXXD2cP0wf4lLu576s2f/QX31/Xzt3p8kh92u5k0TdN5Zw9Wxbcsqj7snWdk5lY6PJG3atrPCNr15/Pr7nnXpV1pGlj743wxt2LRdwUGBGn3qQOXkFejP1ev0wsO3VWs8ve1LdfZb1fG/+cEXNGxwH40ddYokKSMzSzc9+IL69eyimyZc4NzPzQ++oNGnDtTpw07yKo7qnvPBQUGVHnNPzwkICKiyraqOszd5UtYTr7yvwMAA3XPD5S7rX3rnU+Xm5emRO67x+TWnOsei7PlZ3ddGd1XF7U3fPeXNlM+/04Yt2xUcGKhTT+rrc7uSdzlQ2fuLt+24q6n89GYc3HnzHlOdvKipc7iqfnvz2l7dvK7qWE+860mNG32KTh92kvM5kz//Trv3HtAT91xfYdt3PPpqteKpq/MTAACgQdwDa9mqdcrNy9cwDx+Sv5u7UNFRERrYu7skac6CpUo6lKyObVvp/LOHKzY6Uh9Om6klf67VZeedofPPHK4m8TGa/sN85eTkq2unturdvZP+3rhNndq21AO3TlBMZIQ+/2a2fv71D110ziidf/YINQoP02ffzlaj8FC1atZEkvTJ1z/o9z//0mXnnaHRwwbpYHKqvpr1swb07qaT+/cst8+yf/n01OacBUt18HCKGoWH6aJzRqpLhzaa/csS5eUVqEfn9pKkz6b/WGVc7j7434xK+y9JP85foq079uikvj103RXj1atrR/04/zft2ntA/Xp19bptT+P/nw++1N6kQ7r+8vE6fdhgxUVH6pOvZqlZ0wQ1iY/1OBY/zl+itq2aOb+Ye9OHuQuXatuuveraqZ2uvWy8BvXpoZlzFykzK8c5fmX17dFZmdm5Kiwq0gsP36IObVpqzoKlLu2696dRaIgefum/6ty+tSZeNFanDOitlLQM/e+7ORo2pK8Gntit0uPuyZtTplU6PgUFhXroxXcqbNNhd1T6uL+fn374+TeXfr3y3mfan3RIN024QCNOHqBfl63Shi3bZbFanfew8XU8velLdfdb1fHfte+ADhxM0aA+Ja8Da9Zv0fZde3Q4JV2nDxskSUo6nKLv5y3WhWNHKiI8zKs4qnvOm6s45p6eU9VrTlXngb+fn1d5UvZcKCgs0i9L/tTIk/vLz6/k7x15efn66MvvNfrUQWrTMtHn15zqHIuyMVX3tdFdVXF703f3vHlt8hfad+CgbplwoYYP6a9/tu7QirUb5O/v58wbb8bLm3OvsveXkKDAar0X1FR+ejMO7rx5j6lWXtTQOVxVvz2dl+6v7dWJ35tjPXPeYnVq10rtWjd3trVq3UZlZGbrlEF9Kmx73sLfqxVPXZ2fAAAADWoGls1ud/4/MytHcxYs1YGDyTr3zNOc681mk/ysVp135jBJUnZOrpb8sUbjzjhVA/79kBwfG6Wdew/olyV/6vyzhysoKFBms1kWP6vCQkKUl5evX5b8qTNPG6LB/15CkhAbrZ179mn2/N90ysDeysvL16LfV+qScaPVv1cXSdLVF45RQX6BDh5KVmzHti77dOfeZqngwEBdfu4ZkqSWiU3Ut0dn7di9T5K8isudN/23Wi0ymaQm8TE6ZVDJPlokNtaIoQP09fc/q6CgUHa73au23cdfkiZdeo5MJik8tOQvt43jojVv0TKt27hVJ3brVOFY+NoHSYqLidKIf//CGxcTqe6d22v7rr3l9ll6DMsIARIAACAASURBVPz9rDKbzR7b9dSfPfuSlJ9XoIG9u6lJQskXvkvPPV19e3WW1WJVgL9fpX3xpKrxOZScWmmbhw6nVPq4u9T0TG3cskNXXXC2OndoI0m67orzdNsjL6lRuOtsFl/G05u+VGe/3hz/rh3a6OPpP8jhcMhkMmnj1h0a0LuHflq8TAeTUxUfE6VNW3cqLDREzZskeBWHt/nm6ZyvivtzvGmrqvPAlzwp1bdnZ02d/qPWrN+sAb27SZJWrtsou92hfr26VOs1p7rHolR1XhvdeRN3VX13l5aRpQ2btunyc8/QCf/mzeXnnaG16zf51G6pqs69yt5fQoMCfT4uUs3kpzfj4ElV7zEBAf7VyouaPIcr63dV71NS9fK6ys8SXv5IjafXoerE481Y1Nb5CQAA0GAKWLv3JunKWx91WRcSFKQJF45R3x6dXda3bpF45Hn7kmSz29W+dQuXbdq0TNTsX5bo0OFUNWkc6/LYrn1JKi62qXN713tudWrXSguXrlR2Tq72JR1ScbHNpS2r1aJbJl50VP1sX+YvrJIUGhys7Nxcr+MqvRSjlC/9L9sXSWqaECub3a5DyanKycv3um33/WRn5+rz7+Zoy449ysvLd66Pj43yakx86YP7JR3BQYHKycvzqp2KlO1PQnyMmiTE6u2PvtLwIf3UpVNbtWjaWJ3atqpkD5WranyqatPXmPYnHZIktWp+5K/gAf5+6tS2pfYfSnbZ1tfx9PZY+7Jfb47/CR3aKD+vQHv2HVTzxAT9s2WHLh47Stt37dXmbbsUHxOljdt2qUuH1i6zJiqLw5d8cz/nvVH2Od60VdVx3rZzj8+vdRHhYerQtqVWrN3g/PL/55r1OqFDazUKC9XGrTt9fs2p7rGoSmWvje68Gc+q+u6uNG9alJk9YjKZ1LpFovb++5gv50xl597u/UmVvr9U57hINZOf3oxDRSp7j2nWNKHcNjVxHH0Zq5p4//A1/pr8LOHpdcjXeOry/AQAAGgwBazGcdG6/orznMuhIcGKifJ8eVZw8JH7z+TlF0iSQoJd70kTEhQoScotyJe7vPySdc+//bFMOrJ/u8MhqWT2V+6/H/79rX7V6k9F/Pz9XVeYJDm8j8v9Q6Ev/Q8MDHDZJuDfWAqKinxqu+z4FxUV65X3pioqopEev/NaxcVGyWI268lX369sGKrdBz9/D8fD4XVTHpXtj5/Vqodvm6gf5i/Rwt9XatrMnxQd2UgXjBmpASd29Xnf3oxPVW36GlN+YVFJv9zu0xQWFiK5FbB8GU9fjrUv+/Xm+DdpHKuE+Bht2r5LkRFhSjqUonatm6n9rhbauG2nBvfrqU1bd2rsqKFex1Hdc95brq9TVbfVJCS40uNcndc6Serfq6u++G6OioqKZbPZtG7jVk244Gyfx6BUVER4tY5FVSp7bXTnbdyV9b3cPgsKJZXMBCsrOOjIsi/jVdm5V9X7S3WOS03lpzfjUJHK3mOc+/ExL6o6jjV1TLzla/w1+VnC0+tQdcZTOvbnJwAAgNSAClh+/n5q1bypz88L/vcDc06u619Rs3Pz/328/Ifu0g/i111+npo3Kf8T6jHREcrIzpYkZeXm+BxTdXkTV7nn+ND/XLe/NOfll3xRCfQPkC3I5nPbUslfag8lp+n6K85T4/gY5/qMzGxFRYR7fM7R9OFYCA0J1gVnD9cFZw/XgUMp+nH+r3rn46/UND5WzRPLXxJVGW/Hp6o2fYnJ31ryspBfUOCyPjvb82yWmu6Lr7w9/l3at9GW7bvUKDxUzRrHKzgoSB1aNdcnX89SWkaWDqekqXOHtt63W418qy5v26rsOFc3T/r2OEGffDVL6zZudRYSenc7wae43NX0sfCVt3FX1nd3gX4lX9Zz810Lgdk5R/Kmps6Z0kJPRe8v1WmnpvLTm3GoSGXvMZ7UxHE8lnnsrqY+S3iap1hYpuhXk/F4ozbOTwAAAEkq/7NTx5nmiQmymM3aumO3y/qtO3YrKChQ8XHRR1b++9fBFk0ay89qVVZ2thrHxzj/hYYEKSw0WH5Wq1o0TZDFYtGmrTvLPN2hp1+foiXL15TbZ4WqerwMb+I6mv5v2e66ze59++VntSouNrJabUtSwb+zQoICjnxB2bx9tw4mp5bvegVj4dMxrGWHU9K08q+NzuXGcdGacOEYmc1m7d534MiGXh5Xb8anqja9julfpeO1Z1+Sc11hUZH+KXMuV4dPx9oH3h7/zh3baPP23dq4ZYc6tC25jK5tq2Y6mJym5av/VuP4GEVHev9FvbrnfHV401ZVx7m6eRIWGqIT2rfW2g2btWrtBvU4ob0CgwKOagxq5FgcxUnjbdyV9d1dwr9Fn1179jvX2ex25y+Z+tJulfFX8f5SnXZqKj+9GYeKVPYe40lNHMcaz+Mafs/25rNEcFCgs9hXapeH1/aaiMer/dTC+QkAACA1oBlY1RUSHKwhA3pp1k+/KSE+Vi0SG2vjlh1asGSFzjhtsPOn5UNCgrRr7wHt2ntAUZHhOmVQb33zwwKFhYaodYtEpaSk6dNvflRMZIRuv+YSBQcFaXC/Hvrh598UExmhpk3iteC3P7Vzz361veQcj/t0v/Gr++NVCQwKqDKu6vZfktIyMjX9x190Up8eSjqcrLkL/1CfHp3l7+cn+cnntiWpWWKCAvz9NHfh7zrn9FO1e+8BzZi7UD26dNCBw8nKyMpWo7DQSsfClz7UtuS0dL0x5QtdOGaEenbuIElatnqdJKlNy2Yl8br15c/VG7R42So9csckmd1i9WZ8qmrTm5jKio+JUsvEJvpuzkLFxUYrPCxEX838SWFhR3dJh7fH2lfeHv8T2rVUWkaWVq37RxePO11SyUyBZk3iNXfh7+rZpYNP7VYn30r98tufFR7z6rZV1XE+mjzp36uLZsxZqJy8Ak28ZOxRj8HRHgtfXxvd+RJ3RX13FxMVoXatmun7nxYrPjZaYWEhmrvwd+cv3/nabmWqen+pTjs1lZ/ejENFKn2P8aAmjmNNHROp6vf06sTvzWeJVs2basVf6zXi5H7y9/fX7F9+U0F+gQJCfbvs0MjnJwAAgEQBS5J0+blnKigwUJ98+b0ys3IUFdlIY0edrDOHD3FuM+Lk/vrvJ9P13H8+0o1XnKeLx41WcFCQvvh2jtIzsxUeGqze3U/Q+WePOLLf885UUECA/jdjnvLyC9QiMUF33XC54mOiPO6zSyfXS2bcH/eGN3FVp/+SNHRgH+Xm5enRl95VcXGRup/QXlecf8ZRtR0WEqJJl47XtBlzteTPtWrTIlGTLhmn5NQ0/efDr/TyO5/qiXuur3IsvO1DbevUtpWuvWycfpy/RNN//EUms0nNEuJ0+zUXOy/Lce9LSnqmtu3a6/F+bd6OT2VtNo6PqTImdzdcdb6mfPatnn3zA0WGh+mskScrLDRY23d5/lU3b3jbl+rw5vgHBwWpZWJjbd+9Tx3aHLmReYc2LTRv0TLnLy76ojrnvKRKj3l12/Lm3KtunvTucYI+nPa9/P391KNz+6Meg6M9FtV5bXTnbdyV9d3d9Veer8mff6fX3v9cQYGBOnVwH0VHRujPfwuJvrRblareX3xtpybz05tx8KSq9xhPauI41tQxqeo9vbrxV3WsLzpnlKZ89p1uf/RlBQcF6rQh/TSoT0+t2VD5Lz9WNx5v1PT5CQAAIEmmnLzCo7yFNY4H19/3rEadMkBjRg6t61AapLueeFUvPXJ7XYfhVFBYJJut2OVG7s/+5yOFBgXq5qsvrMPIGg6jHXOgLvEeAwAAgKowAwuoY2v+3qQObVrWdRguXnl3qtKzsjThwjEKDw3VmvWb9M/m7brz2kvrOrQGwYjHHAAAAACMjAIWUMd6dOmgHj7ef6m23XjVeZr61Y96/b0vVFhUqLjYaF132Xh1r+ISKnjHiMccAAAAAIyMSwgBAAAAAABgaMfu59kAAAAAAACAaqCABQAAAAAAAEOjgAUAAAAAAABDo4AFAAAAAAAAQ6OABQAAAAAAAEOjgAUAAAAAAABDo4AFAAAAAAAAQ6OABQAAAAAAAEOjgAUAAAAAAABDo4AFAAAAAAAAQ6OABQAAAAAAAEOjgAUAAAAAAABDo4AFAAAAAAAAQ6OABQAAAAAAAEOjgAUAAAAAAABDo4AFAAAAAAAAQ6OABQAAAAAAAEOjgAUAAAAAAABDo4AFAAAAAAAAQ6OABQAAAAAAAEOjgAUAAAAAAABDo4AFAAAAAAAAQ6OABQAAAAAAAEOjgAUAAAAAAABDo4AFAAAAAAAAQ6OABQAAAAAAAEOjgAUAAAAAAABDo4AFAAAAAAAAQ6OABQAAAAAAAEOjgAUAAAAAAABDo4AFAAAAAAAAQ6OABQAAAAAAAEOjgAUAAAAAAABDo4AFAAAAAAAAQ6OABQAAAAAAAEOjgAUAAAAAAABDo4AFAAAAAAAAQ6OABQAAAAAAAEOjgAUAAAAAAABDo4AFAAAAAAAAQ6OABQAAAAAAAEOjgAUAAAAAAABDo4AFAAAAAAAAQ6OABQAAAAAAAEOjgAUAAAAAAABDo4AFAAAAAAAAQ6OABQAAAAAAAEOjgAUAAAAAAABDo4AFAAAAAAAAQ6OABQAAAAAAAEOjgAUAAAAAAABDo4AFAAAAAAAAQ6OABQAAAAAAAEOjgAUAAAAAAABDo4AFAAAAAAAAQ6OABQAAAAAAAEOjgAUAAAAAAABDo4AFAAAAAAAAQ6OABQAAAAAAAEOjgAUAAAAAAABDo4AFAAAAAAAAQ6OABQAAAAAAAEOjgAUAAAAAAABDo4AFAAAAAAAAQ6OABQAAAAAAAEOjgAUAAAAAAABDo4AFAAAAAAAAQ6OABQAAAAAAAEOjgAUAAAAAAABDo4AFAAAAAAAAQ6OABQAAAAAAAEOjgAUAAAAAAABDo4AFAAAAAAAAQ6OABQAAAAAAAEOjgAUAAAAAAABDo4AFAAAAAAAAQ6OABQAAAAAAAEOjgAUAAAAAAABDo4AFAAAAAAAAQ6OABQAAAAAAAEOjgAUAAAAAAABDo4AFAAAAAAAAQ6OABQAAAAAAAEOjgAUAAAAAAABDo4AFAAAAAAAAQ6OABQAAAAAAAEOjgAUAAAAAAABDs9Z1ADXB7nAoJ7dAuflFKrbZVFRsl8PhqOuwcIxYLCYF+vspJMhfwYEBMpnqOqK6Qy7AHflROXIG7siZypEzMApy1XfkL2obeYnaZsrJK6y3r1p5BUVKTs1SZm6B7Ha7TCbJYrHIYjbLbLbUdXg4BuwOu+w2m4qKbZIkP6tFUY2CFRMRJrP5+HnFLM2FrNx82ewOmUySn0XyszhkZZ7lcctml4ptUn5xSS74Wc2KahRy3OWHJ+QMPCFnKub5M5dJZov5uB8bHHsOh0P2YoeKiu2SyNWqkL84FshLHAv1soBVVGxTUnKG0rPyZLZYFBIcqODgIAUGBMhEmfe4ZLfblZ+fr6zsXOXl5cvPalWT2EYKDw2s69BqVdlcsFqk6BCbIoPtCg+08xcPONnsUkaeWYezLUrPNcvPalGT2IgGnx+ekDPwBjlzhOtnLrOCQ6wKCrEqMNAikgZ1zWF3KD+vWNlZRcrPLT6uc9UT8hd1gbxEbap3Bayc/ELt3p8qm92uRuFhCm8UKrOJP5fjiIKCQqWkpqmwsEiR4cFqGhfRIAubJbmQIrvDrsbhNjWOKJal4XUTNSy7wKwdyVblFpoadH54Qs6gOsiZFNkcdoU1ClBYhL/Mx0nfUf8U5tuUmpyvokLbcZernpC/MALyEjWtXhWw0rPytO9gmqxWi2JjY+Tn1yBu4YVa4HA4lJGRpfSMTIWFBKp5QlSDmrpamgsBVrvaxxcp0K/epDEMwOGQ9qVbtS/dorCQADVPiG5Q+eEJOYOjcTznjMVqUkxCsKx+/LEQxudwOJSZXqjMtIIG+fnPW+QvjIS8RE2qNwWsnPxC7dybLH9/f8XFRcts5oUYVcvKzlFqappCggPVsnF0g5gtXZoLoQE2tY8vkoVUQDUdyjJrZ4qfQoID1LJxTIPID0/IGdSU4y1n/APMikkIlokvGqhnsjMLlZ6S36A+/3mL/IVRHc95iZpTLz7GFxXbtHt/qqxWC8Ur+CQsNETRUVHKzsnXwdTMug7nqJXkQopzFglfxHE04sLsahVTrOycggaRH56QM6hJx1POlM7c4Msv6qPQcH9FxgQ1mM9/3iJ/YWTHa16iZtWLj/JJyRmy2e2KjY2heAWfhYYGKyw0RIdTs5Sdm1/X4RyVpOQM2R18EUfNiQ21KS7M1iDywxNyBjXteMgZm8POl1/UeyFhfgoJ92+wueoJ+QujOx7zEjXL8B/n8wqKlJ6Vp0bhYdzzCtUWHRUhPz+rDiRnylEvLpotrzQXGofbuH8PalTL6GIF+qle54cn5AxqS0PPmbBGAdwzBw1CVHTJudzQctUT8hf1xfGUl6h5hn91S07NktliUXij0LoOBfWZyaSIiEbKLyhSelZuXUdTLcmpWbJapMYRxXUdChoYk0lqFlVcr/PDE3IGtaUh54zZYlZYhH9dhwLUDJNJjaIDG1yuekL+ot44jvISNc/QBSy7w6HM3AKFBAfKbDJ0qKgHQoKDFODvp5T0nLoOxWd2h0NZufmKDrHJwoxw1IKoYJtCAhz1Mj88IWdQ2xpizmTmFig4xCozd9ZFAxIcbJV/gKXB5Kon5C/qm+MhL1E7DF0VysktkN1uV3BwUF2HggYiJCREeQWFKiiy1XUoPsnJLZDN7lBkcP2KG/VLTIitXuaHJ+QMjoWGljN2u11BIdyuAQ1PSKhfg8lVT8hf1EcNPS9ROwxdwMrNL5LJJAUFBNR1KGggQkICJUlZOXl1HIlvSnMhPJALxVF7okJKPkDUt/zwhJzBsdAQcyYw0FLXoQA1rrSw0xBy1RPyF/VRQ89L1A5DF7CKbTZZLJaSm00ANcBiscpiNquonlX6i202+VkcpAJqlb9VsppV7/LDE3IGx0JDyxmLxcRnLjRIFqtZZrOpQeSqJ+Qv6qOGnpeoHYYuYBUV22Qx85cE1CyL1aLC4vp1U+eiYpv8SAUcA/5WR73LD0/IGRwrDSlnzBaSBg2XxWpuELnqCfmL+qoh5yVqh6ELWHa7Qyb+koAaZjaZZbPVr8uK7HaHLKb6FTPqJ6vZUe/ywxNyBsdKQ8oZEzmDBsxsVoPIVU/IX9RXDTkvUTsMXcACAAAAAAAAKGABAAAAAADA0ChgAQAAAAAAwNAoYAEAAAAAAMDQKGABAAAAAADA0ChgAQAAAAAAwNAoYAEAAAAAAMDQKGABAACgzv0wZ6l69btSvfpdqeSUjLoOx2cLFq5yxl9ss9V1OIbw0KPvqVe/K3XLHa/WdSgAgAaAAhYAAADgg3ff/069+l2pnbsOONfFxkRo6Mk9NfTknjKbaucjtqd2AQA4XljrOgAAAACgPpk99/dy67p0aa1XXrj1mLcLAMDxggIWAAAADOnHOUv10KPvKT4+Sh+9/5Cefv5jrVy1UWFhITrrjEG67ppztHLlRl130wuSpP9NfULt2zV3Pv+Gm1/UsuXrNfTknnrlhVuVlJSit96Zrt//WKfM7DwlNonVJReO0Phxpzif8/sff+ujT37Qlq17lZuXr4S4KI0Y3k+TrjpLy5av1613vubcdtz59yuxaZxmfvOCFixcpTvvfUOStHzpFFktFknSylUb9fLrX2jb9v2KjgrX5ZeMVkpqhqZ8+L369+2st9+8W5K0fsMOvTv5O23YsF25eQVKbBqnC88/TePGDtWvv62psF1JXvXLk8ra9Hb8LeaS2WarVm/Sy699oS3b9io2JkKXXTxKpmoddQAAPKOABQAAAEMKCAyQJGVl5ui2u15XyxYJ6t61rZYtX68pH36vhPhonTPmZMXFRurQ4TQtWLjKWcDKzMzWipUbJUlnnH6S0tIzdcXEJ3X4cLpO7NlRvU/sqBmzftXTz38su8Ou88YP099/b9ett78qi9WsUSP6KzQkSMuWr9fkD2Zq377DmjjhLJ191mDN/P5XSdLZZw1Wi2bxFcafnJKhm257WQUFRUpIiNaJPTroo09+UFBQSb+sfiUfxXftTtK1Nzyn3LwCjTitnyIjQzX9m4V66tmP5B/gr86dWlbYrjf98qSqNs8cPdCr8R9/zlClpGbqptteVn5+oZolxqlP7xP02RdzVVRUfFTHHwCAsihgAQAAwJDM/87hyc0r0OhR/XX5JaMlSVdf84xWr92shb+u1vhzhmrUiP765LPZWvTral07aawkaeGi1Sq22RQeHqqTB3XX+x/O1OHD6YqNjdA7b94lq59VJw3qrsuuelz/fW+Gzhk7VEuXrVOxzaahQ3rq0YeuliRlZGTr089nKyE+Wq1aNtGVl53uLCRdednpatmicYXxT/92gQoKihQQ4KdPP3xU0VHhOngwVWefe6/Ldtu279PA/l0VHBqkx5zt5mjOvGWa99MfOnP0wArb/d+XP1fZr9LZYL626e34f/3NL8rPL1RwUIA+/fARhYeHKjUtS2eOvdPXQw4AQIUoYAEAAMDwTh850Pn/rl3aaPXazTp0MFWSNHpUSQFr46ZdSkpKUUJCtH5esEKSNPK0vrL6WbVq1WZJUvu2zZSalilJio1ppMBAf6WlZ2rz5j1q3rxkVtPPC1Zo4nXP6sReHdStaztNmjBWAQF+Pse8ZcseSVKvHh0UHRUuSYqPj1KfXh21dNk653anDj1Rpw49UZJUbLPJXmxXXFyUJOnw4fRK2/CmXyd0alnueb62Wdn4l/azZ4/2Cg8PlSRFRYbpxBM7acmStZXGDwCAtyhgAQAAwPAiIkOd/w8KLrm0zW63S5I6tG+hNq2batv2fVq4eLXOPGOQli1fL0k664yTJElZ2bmSpCW/r9Oos+4ot/8DBw5r1Ij+2r37oKZ+PkerVm/SqtWbJEmhIUF68P4rNXJ4P59iTk0tKShFRIS5rI+KdF1OTsnQG29O05Lf/1Z6RpYcDofzsbL/98SbfnkqYPnaZmXjX9rP0uJVqcjwkEpjBwDAFxSwAAAAUO+NHjlQ/3nnKy3+dbUiIkJVXFSsFs0T1KVLa0lSeHiwJKlXzw664tLR5Z7foUMLSdI1E8dowlVnauM/u7T+nx2av+BPrVi5UQ898q569ejgU0ylRZ+MjGyX9Sn/FnxKPfLYe1q2fL3atG6qJx6dqPCwEH31zS+a9eOSKtvwtl/ujqZNd6X9zMysvJ8AABwNc10HAAAAAByt00f1l8lk0so1mzXv5z8kSWeePsj5eK+eJcWnQ4fSNKB/Vw0+qYd69eqojIwcORwOhYeFaN7Pf+i1N6Zp+/Z96tKltS44b5jefeteBQcFyGa36+DBVJlMR35bLycnv9KY2rROlCStWrPJWcw5cCBZK/6d2VXqr3VbJUkjh/fToIHd1KlTS+3YdUCSVFxcciP0itr1pl+eeNOmt470c7PS07NK4jmcVq6fAAAcDWZgAQAAoN5LSIhWj+7ttXrNJi1ctFomk0lnjD5y36bzzz1N33y7UHv3HdLlE55Qt65ttWr1Jm3dtlcn9uyowSf10J49h/TJZ7P149ylOnVobwUFBeifjTuVm1egxo1j1KF9MxUUFctiNstmt+uJpz9Qt25t9eC9V3iM6dxzTtHHU2crP79Ql175mHp2b68Vq/5RXEyE9u0/7NyuVasmWr9hh76ZsUgFhUX648/1CgkOlCTt3n1Qb73ztS6+YITHdr3plyfetFn6i45VGT92qD6eOlt5eQW6fMKT6tWrg/5Yvl4JcZHas/eQKr8IEgAA7zAD61+z5i5S94HjXP71P/VijbnoZj390nvatXt/XYd4VH5Z9IezX8U2W12HA4PJyy9Sm1MeVEL/u5XQ/24tXbWtrkOqNbMX/e3sZ7HNXtfhoIF4ecpPzvPqnOvfqdW2hl32qhL6363n/junVtsB6qPTRw1w/r9Xzw5KSIh2LkdFhunDyQ9p5PB+OpCUom9mLCopuFx6ut587Q6ZTCZdfdVZuufOSxUTE6EfZy/VF1/+pH37Duu88cP0wbsPyM/fT6EhQbrlpvMVHh6qXXuStHHTrgrjiY+P0qvP36zWrZooJTVT6zds1/XXjFP3bu0kSf5+JX9LfuzhierVs4PS07M0Y+Zi9e3dSf959Q6ddkpvyST9MOd3BQYFeGzXm3554k2bdrt3paeEhGi98vzNatmisZIOpWrNms26duJYDRncU5JUkF/g1X5Q9/btP6znXvxU55x3nwYMmaQhp16v8y56UG+987WSkzNqte3167frkiseU/8hk3TyaTdq+479WrBwlXr1u1K9+l3ZYL/DPPToe+rV70rdcserFW5zPIwD4A1TTl6hYf8osn1vsmx2KSEhttbbmjV3kR58/HVJUpPGsbKYzcrKyVN6esl0bz9/Pz1y73U6e/QpPu33nSnT9N8p0zTjizfVskXTGo/b2/2vW79FUz6dLkl65Zl7ZTZ7/jBzPEhKOiyLWWqdGFPXoXht+95kWRx56tS4qFb2/+28Nbr+kc+cy5ec3U8vP3BurbRV11at3603Pv5FkvTBc1fUy1x4afI8vTT5J/027W61bRFXo/v+54CfbKagepUfntR2zrgbdP4L2ra7ZDaFyWTSyu8eUJP4iFpp65HXZmr3/lSdPay7xo3sWSttwHsNKWeKHcWKa8JNt2tSdk6edmzfr/SMLA0a2F1ms0kOh0PnXfSgtu/Yr8svPV233Xx+XYd5XDi0P0dWk7Xe56onNZW/f674R3fc/bpycksuUQ0NCZLdblduXkkBMiamkd558x61aV3z32kk6aqJT2ntuq1KbBqnk4f01GUXj9ShQ+n64JPvJUkvPXdLvfzcVpWHHn1PP85ZqpMGddcbr9zucZsFC1fpznvfkCQtXzpFVovlWIZYaxpyXqJ2cAmhB5++95xigLOmvwAAIABJREFUoiMlSZu37dITz72tdeu36PFn3la71s3VqUMbr/c1e97i2grTp/137dxOrz13X63G0hB98L8ZKiwqVr8eXdS1U1tZrQ3jzcLd9DmrJEnjR/XS9DmrNOuXv/Tc3efIz6/h9bdX5+b66IUr6zqMo/LN3NV1HUKFjpecKWvtP3u1bfdhhYUEqn+PVvppyT/69qc1uvHSobXS3hO3nV0r+23IbHa7LGZjTjo/HnPmeJKWlqWJNzynosIindizozqf0Ep/rduq7Tv2KzQkSOeOG1rXIeIoNKT8zc7J0z0PvKWc3Hw1S4zTU49dq65dS77zrF23VY889p727D2kx56aok8/eKRWYjhwMFWSdOEFw3XxBcMlSXFxUXrlhVurfG6xzdZgijpGwHjCqChgVaF9mxZ69dn7NObCm5STm6cpn36rl566S5KUdPCw3vzv51q6fI0ys3OU2CRel15wls4bO0KLl6zQzXc/49zPmItuVrOm8Zr11TtVPrdUckqa3nr/C/26dKXSM7P1//buOzCKMnHj+LObbHoPKRSlF8FIR6ogRWkqiIonooLY++np/dSzl0M9z3YW1APPgqKgSFFQmohAgCT0XhOSkN43bXd/f2wS2gIbCckkfD9/JdnZ3Xc2ebKzz8y80zgyXCOvHKjJN4/V2vWbTvv4J1q6Yq0e+b+pkqQNK7+t+of0R2yCpn/+vXbtPagia7EaR4bryiH9dedt18niZXFrmRlfzdW/3/tMURHhWjz346rnfPL5t7Vg0QoN6Ntd773xlNvrbSRFRVatjd+qVbEJ8vf1VZeY9g1iI+VYWTmFWhHrnGT1kUlDtHbjfiWlZOvXP7ZrxMCLj1t2+dpdeu/zZdq2J0WF1lI1jQzWNUO76JFJQ+Tl5en2ModTc/Tqhz9p+dpdyi2wqnmTcN154wDdMrZ3jT/XiX5asUWTnvhMkpS0aqo8Pcya/XOc7ntupppEhei79+7SIy/NUsKOJDWNDNazD16l3l1a6tFXvtWyNTsVGuKvh24dooljnJdSrzx6LcjfR9/95y7946152rg9UX6+XrpxVE89dd+Iqg/OCdsS9cYnvyhhe6IKrSVq0TRct9/QTzdfc3S90zLzNfWjRfr1j23KzrOqaWSwxg3vpvsnXq6V6/do4qP/rVq2//jX1aJpuNbMNk45fT5k5kSzFzkL4CF9O2jQpe30y6rtmrMo/qQCK6+wWG/991ctXL5FKRl58vf1UucOzfTI5KHqdUkLt5cZMvHf2ro7WQ/fNkR/v3u4JKm0tFzPvjNfc39NkLW4VL27tNLLj45Rvxtek8Ph0LyP71fPmObqc90/tT8pU/9++gaVlJbr/c+XKyO7QBe3a6JX/zZWndo2Oe26Ll+7S//5Yrk2bkuUtbRMzaJCNGJgjB6dMkx+PhbFjHxBGdkF+v6De9Snq/PKb6OmvKsNWw7J18eiXb+8KIvFQ8UlZWoz+GmV2+za8MNTuu7+D90e18z56/TprFXafTBNPhZPDejVVs8/eJWaRjuPeKtcxzeful6xGw/oh18S9Mb/Xafrhnc721/1OXE+ZuZ8ckGzSH3y/t/1yYx52rJlnzZu2aOoiFCNGt5Xd0y5Rs2a1uxRtKhdDSm/8xesqrpa5gvP3VlVXklS55g2evP1h/ThR3PU+9KLVV5WLk+LpwoKrfr407latjxOqUcy5evjrU4dW+q2W0apV8+OkqSFP/+hp5+dpqioMM34+Gm9PPUzbYjbocBAf101qp/uvnOsdu48pJtve67q+d5480u98eaXmvn580pOzjzpyKNjH3Pqy/fq6WenyWSS5s5+7bjbPvrPE3r+xU+1dcd+RUeG6ZEH/6JuXdvqxZen6481mxUcEqjJt47WuLGDTvvabN22Xx998oO2bdunImuJmjWN1I03DNW1Ywa5vY6V24Jx8Tv1r7dmavfeJEU0CtHEm4brbI4pS03N1H8+mK3Vazcrr8CqZk0iNOHGKzTu2qNnDVVn/Kd7Pc+0bkBtoMByQ0SjUF0xpK++n7dEsRs2S5Kyc3I18c7/U1p6lrp37aSe3S7WD/OX6qXXPpTDblfPbhfrmtGDNXe+81Sla0YPVosLmrh13xuuHa78wiLdeteTSko+omZNojRiWH+tjd2kDz/9Rtt37tMj90485eO7a/PW3Xrg0Zfl4emhEcP6K8DfT6vXbdS0Gd8qKfmIXn3uYbeWcZc7621khVarVsUmNIiNlGP9uGSjysrtatcySm2aR2rkwIs17euVmr0o/rgCK27rId3810/l6emhscO6KDDARytid+nf03/VweRMvf/8TW4tk5lToFF3vKvU9Dz16dpK/bq31sz56/T41Nmy2+26bVzfGnsud/n4eEmScvOKdM8zX+qi1o11KCVb+xIz9MBzM9Xjkuby8fJSh9bR2rDlkB6fOls9Y5qrQ+toeXs7f/cF1hLd/n//0/UjuqtT22jNmL1a73+5XI3C/HXvhEHaeyhd4+77UIXWUl0ztIvCQ/30vzlr9Nirs+XtZdH1I7orr7BYV93xHx1MzlTzJuEaO6y9fovdrTc++UWbdhzWP+4fqRtH99TX89dJkm4c3VOtLzTuIdcNNTPHstntmvtrgiRp1KAY9e/RRp4eZm3dnayd+46ofauoqmXve+Yr/bJqu7p0vEDDB16sjKx8zf01Qavi9mrx9IfUoXW0W8u48tL7CzX9u1WSpKF9L5JdDk189L9yOJyzBHhVvN4+3s4dE1/+sFbZeUW6rFc7/bRii2I3HdBtj8/QH7OeOOWRl7MWrtdDL86Sw+FQn66t1CQqRL/+vl3vf7lcf8Tv1byP7lPfbq3145KNitt6SH26tlJeYbEStiXJYvGQtbhM67ccVJ+urZSwLVHlNrtaNgtX0+gQt8f11owl+ueHP8vXx6I7xw/Q4SPZmrMoXpu2J2n5zEfl5+NVVV5/OXetdu47og6toxXo73O2v+pacT5k5nwUE9Nab//L/e0l1E/1Pb8bKq4Y2aJ5Y3WOaXPS7a1bNdXrUx+o+t5qLdHtd76i3XsSFRoSpCuHXqrEw2laE7tVa9dt09RX79PQy3vI28dbkpSfV6iHH3tbLZpHq3NMG62J3apPp89TdFS4BvS7RBMnDNfsOctUZC1Rr54d1b7dhQoLDVZycuZJY/Gu2MleWGDVCy//VxaLp5o2dU45c+zzPfmPD9SmzQU6nJKhQ4lH9I/nPlLnS9rI29tLrds00+bNe/XK1M/U+ZI2atO6mcvX5eChVN117z9VZC3RFUMvVWhogGbPWa6XXp0hL28vjR7R1611HDd2kDKz8nT/w/9ScXGpLmgWqZ49OurLmYtUVla9q35Wys7J061TXlR6eo66d+2gHt07aO78lXp56meyO+y6ftwQ98bv5ut5unUDagsFlpuaV5RDubn5Kist08xvFyotPUuREWGa9taz8rR46rK+3XXT7Y/r/U++0a/zhmnyhLFVBdPkCWOr5qg6032vvWaYvpn9k5KSjyjA309fT39dgYEBOpSUqnETH9YfsQm65/YbTvn47lq1Nl7lNpsuH9BLzz95f9X6fTZzbtW8Y+4s4y531ru+HKpa3zdSjlV5+uBVgy+RJI26PEbTvl6pX1ZtV35hcdUHv2VrdqrcZtfwyzrp30875+vIzi3SB18tV9PoULeX+XTWKqWm5yk6Ikiz3rlTFouHhva9SMMnv6PXP/5FN4/pXWPP5a7K6RQKraW69do+uumqXlq1Ya/G3feh8gqLFejvq49emqCSkjLFjHxBeYXFWrpmpzq0jpapYr+Z3e7QY1Ou0PhRPZzf2xyaMWe1Ppr5m+6dMEg796fq8t7tFeDvo7eOGe/3ixM095eNun5Ed03/7g8dTM5UoL+PFn/2kIIDfbU/KVODJvxLy2N36bHiYbp/4qCqAuv+iYNqfA6sc6UhZeZYv6/fqyMZ+fLxtmhIvw7y8/FSn26ttXLdbs1etEFP3jNSkrPoWrbG+eHgraduqCqiBvfpoKTUHNnsdreWcaWouFRf/LBWknT3TQP13IOjJUl/f/37qnm5Kpkr9pIeSsnSH98+oQA/b10z9BJd/8A0JaZka+vuZHXpeMFJz1FSUqZn3ponh8OhW8f20dQnrpUkbdl1WMNufVsJ2xI1Z3G8+vdo4yywtjgnl161fo9sdruuvbK7vv1pg1au260+XVtp3eYDkqQBPdu6Pa42LSL19owlkqR/3Ddak693Xl0ut6BYS1Zt15dzY3XH+P5V7yO796dpxVePVR2ZVd801MwA54P6mN/MjBxJqiouzuTb2Uu0e0+iLF4WfTHjGTVu7Nyh9tgT72rp8g16652vNfTyHjJXbCcVWUs0Ynhv3TJhhCTp9jtfUfzGXVq+Ml7jxg7SIw/eqEWL16rIWqLLB3bX+OuHnPK5zeaKnYeFVl1z6QA9+sjRnZbHPt911w7WmKsv0/oNO3Tnvf9UQaFV/v5++ufL96i0pExDRzyogkKr/liz+ZQF1t59h9W3d4z8Anz13NO3S5Jycwv18+I1WvzLWo0e0dftdfxuzlIVF5fKz9dbn09/RkFBAcrKztfoMY+69Zqf6OtZvyo9PUcRESH64N3H5GnxVP9+nTVx0vP6cNpcjR0zyL3xu/l6nm7dgNpCgeWm0opm3MNsltnTQ+sTtklynmKYleP8hx/RKEQ+3t7KzsnVrt0H5Ofreo+vO/eNXe880qtbl44KDAyQJF3YLFrrln1d9TgHDh4+q3VqfkFjSdIvy1dr0n1Pq2eXTrokpoPumnSDvL293F7GXe6sd8cO7s8vZhT1cSOlUmJKttZvOSRJGl1RYPWMaaHI8EClZeZr4fItVYVMqwucGzTzl23WmHs+UN+urdQjpoX+OnlY1dET7iyzOn6fJKljm8bKyM6XJEU1CpSvj0WZOQXauiu5xp7rz7hygPOQ94vbHT2icWi/DpIkb2+LWjePVPy2Q0rLzD/pvlf071j1df8ebTRjzmodychXdm6RRg6M0ciBMZKkcptdtnKbGkc4P1inZjgvFvH7+j2SpN5dWio40FeS1LJZuA6uOHq68J6DaX963YyiPmfmRLMXbZAkDenTXn4VR/KNujxGK9ft1veLE/R/d4+QyWSSh9ms5k3DtfdQuq67/yMN6dtBPS9prj5dWx83Ebs7y5zoQFKmiopLJUmjB8dU/fz6Ed01Y/YfLu9z5YCOCvBz7lXtHtO86ufJ6TnqopMLrI07Dysnr0iSNH50j6qfX9yuqdq3itKOvalaFbdHD982VJK0Yavz/8qK2N2SpEnX9dWPSzfp9/V79PidV2r9ZmfB1b/H8Xv5TzeuouJSWYudk/K3bh6hlDTn+0hM2yZasmq7VqzdpTvG96+6zxUDOtbb8upEDSkzwPmmvuS38mqVdjev0Lx67RZJUq/uHarKK0kaPryPli7foOTkDCUnZxx3n5FX9q36Oubi1orfuEtpFfNe/Vnjbxh6ytsGXtZFktS+3dH3tf79O0uSvLwtat6isbZu3XfaqysOHtRdgwd1l+ScF8pebldkZJgkKT0956TlT7eOu3cnSpK6dmmnoCDn57uw0EB1736RVq3aeOaVPUFc3C5JUrs2Fygr27ktGdEoWD4+XsrOydOuXYnVHv/pXs9z8fsDqosCy00HDyVLkiIiwuVhNqsgv1CS9PuaeA275s6Tlk9OOaI2rZqf9HNJbt03N9f54TgkKLBGxu/KiGEDdDAxRV/M/FFx8dsUF+8smAL8/fSPJ+7W8KH93VrGXe6sd30ssI5VXzZSKs1eFFd1itH9z82s+nmRtbTq9soCa+wVXbQvMV0fffWb1sTv05qKIirQ30ev/32cxgzr4tYyeQXOK9ssXb1TXa9++aQxJaZk1dhz/RnBgX6SJJ9j5tAKCfKr+trH2/lzm4tLGFeWTpIUcMwpS5k5BSort+nF9xZo6eqdysotrHrdJVV9nZ3rLAhCg8+fq4DVt8wcq6SkTD8t3ypJWrf5oIZMdF7+2lpRJiWmZGvd5oNVc1f995+36rFXv9W6zQf1zYL1+mbBeknSZb3a6tNXb1Ggv49by5woI6ug6uuwY/52GoWd+u8oPCSg6uvK4k1yHjnoSlZO4dH7hh7/uOEhzu9zcq1qdUEjNYkKUfKRHKWk5ei32F0KC/FX144XqGdMc62J36eCohKt33xIJpNJ/bq3PuGxTj2u3Hxr1ffjH5x20hgTU4/fiG4c2TDKqxPV58wA5zsj5zc6OlzaKCUmnXpHWeXcV5KUU/G+EBpy/GeVsGO+z8srPO62kNCj/+N9K3ZW2E9xdLG7oiJOfdR9YKDz/cnb6+j7SeV2niT5VPzc7mKbrlJGZq7eefcbrVq9RTm5+S633451unXMynKWTJXlVaXQoD+33Zdf4NxuXLV6s4Zf9deTbk9JSVdkZGi1xn+61/Nc/P6A6qLAckNaeoYWL3PuxR40wPlhvvIfT7euHTXppjEn3ad9u5ayVlyC9kTu3DcgwPmPLCs377jbsnNyZbPZFRDgd9L9/oy7J9+gKbeO0/Yd+7R1+x79uny11sVt0ZPPvaVunTsqMiLsjMtUTtxXVFxy3GNnZR3f6ruz3g2JkTdSKh17Nbutu5NPuv339XuUlpmvyHDnxsijtw/TQ7cN0aYdSUrYlqQFyzdp1Ya9uu/ZmerdpZWiI4LOuExIkLPk6d21lcurtFUe+VQTzxUdEXQOXrVTy8guqHqtMrKPlgoR4YG688nPtSJ2t9q3itK7z4xXcJCfPpuzWrMWrq9aLijAWU5k5h6/wZeZUyCbzVFv5vH5s+pDZo616Pdtyi90/p9Py8x3eVTenJ/jqgqs9q2iNO/j+3UkI18bth7Quk0H9NXcdfotdrdeem+hpj5xrVvLnCgs5Oj7QXZukSoPoEo/ptg6W2EhRzeuM7IK1bxJeNX3lc9TWWT179FasxZs0ILlW7QvMUNXD+ksk8mkAT3b6vf1ezRrwQZl5hSoU9smxxVWZxJ6TJH82hPj1Dgy+Ljbjy28JMmjAV5q/UT1LTMAjjJafnv17KifFq1W0uE0rY3dpkt7dTzu9j17kzT5jpc1eHAPPXjfDQqp+J+flX38e19lSSNJoaGBSkk9eQ6rmmTyOLcTiD/z3DStid2q1q2a6oVnpygo0F/fzlmq+QtXVfuxKgugvLzj358zs/JcLX5GQRXvi926ttetN4846fb27ZtXe/zn+vUEzhYF1hkcOJSsJ59/S2WlZfL18dGEG66SJHXv0lHr4rYoPS1TfS7tKounhwqLrFq6fI2CggIUHBSgYuvRQqew6OieY3fu26NbJ62P36K4+K3Kzc1XcHCgjqRnasTYu2Sz2/X+v55Ws6bRLh/fXYuW/K5t2/dq5PCBiunUVjGd2mr8uOHqO3SCiqzFOpKWqfhN2864TFTFYaj5+QU6eChZzS9soiNpGdqwaftxz+fOejdURttIkaTNOw9r1/4jkqQfp91X9SFbksrKbLp45PPKzbfqh18SdOeNAzT31wRt3J6kccO7qVunC9Wt04WadF0ftRn8tAqtpUpOy9HajfvOuEzvLq20asNepablatCl7WXxNKugqEQLl21RSLCvQgL9auy5arvAmrMoTnffNFCStGCZ8zTgptEhCg7wrTplasywLhrct4PKyu3afcC5l7Os3Lnnr2+3Vvojbq/WxO1Vdm6RQoP9lJKeqx7XvCKb3a6v3rxdzZsdLQ4KCo8vjRsSI2bmRJXzx13Wq61mvXP8UaXvf7lcL7y7QD8u3aQX/zpGR9JzNWdxghxy6KFbB1edUhoRFqgX3l2gxNQsJaVkn3EZV1o0ayRvb4tKSso0b+kmdb/4QknSrAXrXS7/Z3Ru31QhQX7KySvSdz/HVT1HwrbEqv8jl/dpL0nq372NZi3YoOnf/VHx+jhPExzQo41elfTpt787l+tx8iTBpxPToZl8fSyyFpfJy+KhYf0ukiStid+ntKx8NY1qmEdcuas+ZAaAa0bI7/AreuujT35Qamqmnn/5U7343B3q3tU5hcKWLfv05DMfqqDQqm3b9is42F99Lr1Ya2O3aX38DqWlZSkyMsx51duKYqRliyaKigrTtu0HamX858qmzc7pHa4cdqn69b1E5eU27T+YIkkqL6/e5OutWzXT8hXxikvYpZycfIWEBCotPVvrKybQr65uXdtr/YYdSkvLVp/eMfL09FBhUbGWLdugoCA/BQX61+j4ASOgwHJh4p1/l4fZrNLSch1Jd+418Pb20ovPPKALmzlLo/HjRui7ub8o8fARTZzyuC6J6aC4hK3avfeQunftpMv69VB4eIg8zGbZ7HY998p/1DmmvZ5+/G637jvh+pH6Yf5SpR5J14Qpj6tn9xitjt0km92url06qs+lXVVktbp8fHcdSkrVjK/masHi3zR4YG/5+npr+459KrIWq3F0pDq0baE16zeecZlmTSPl7+erwiKr7nr4BfXt1Vmr1iaoQ9sW2rRllyoPTnVnvWtLZnaOtu3YfsblktMyzrhMdR27keJlsahJdIQuaBKlyTdeU6sfMuYsdn74bhIVop4xx5/uarF4aOTAizVz/jrNXhSnO28coP1JmXr/yxWavShOIwddIj8fizbtPKxCa6maNQ7VxW2b6Ld1u8+4zIVNwvT5D2t04HCmRt7+jnrEtNCa+L3avjdVfbq20rB+F9XYc9Umk8mk/377h+K2Jio7r0gr1znn/rn3pkGSpLYto5SwLVFfzF2rkpJy/bZutwL8nYdf7zuUrlc/+EmTr+urmfPX6XBqjkZMfkf9urfRinW7ZLPbdWmXVhrUu70KrSVVuf/rK9+qR0xzvfbEuBpdF3fz4UpDzsyxcvKKtLRiwnVXp6uOGdpFL763UFk5hVoRu1M9L2mhD2euUFZOoWI3HVCHllEqLCrR3CXOOS+uvKyTAgN9zriMKwF+3vrLqB6aMWe1PvxqhXYfTFN5WbkOJNXcvBTe3hY99+BoPfzSLE3/bpUOJGUoPMRfi1Y6Tysf2KutRl/unEevcmL2ygnkL+vVTpLU+aJmCvL3qfr5gJ7VK7D8fb30wC2D9dq0RXr8tTlaHb9P5Ta7flyyUXabQzPfmlIj6/pnkBmgfjibrLrSkPLr7W3Rv6Y+oPsfelOpqZm64+5/yt/PeeR3YcVZJZGRYXr1pXvkYTbrunFDNG/BKu3dd1g3T3pefftcon37D2vLln3y9PTQE4/dfM7GWptatmyirdv2a87cFSopLdPadVurXpdDh47oPx98p3ZtL3TrscaNGaTPvvhJVmuJbpn8orp1a6+1sVsVHRmqxKQ0uT6J/9RuuG6o5ny/XEmH03TL5Bd0SUwbxcXv1J69SeretYMG9O9So+MHjIACy4XkFOfGtcXTQ00bR6p3z8665S9XH3eVv7DQYP1v2qt654MvtHrdRu3e/4uiGoXp1gljdO+U8TKZTArw99ND996iT/43WweSUuRVMem5O/cNCgrU59Ne1rsfztTva+I0b+EyRUQ4l7l78g0ym0/9+O6649brFODnpx8WLtXCn1eopLxcEWEhuuHa4Zpyy7WyeFncWibUK1hvvvqE3nx3hvYnJmt9wlY9fO/NOpiYok1bdqm0pNTt9a4t6RnZ+mbu4lp7vlMpLSvTgcRkHUhMVtymHbW2x81ud+iHxc4PxWOGdnb52o+9oqtmzl+njduTtPdQuh6+bYgC/Xz09cJ1mv3TBpWU2xQVFqjbxvXVg7dcLi8vT7eWaeQVoPmf3K9X3v9JK2J3ace+VDVuFKx7JwzS3+64QiaTqcaeqzY5HA5Nf+1WPfmvuUrYnqiIsABNHNO76kppbz89Xk+8Pkcbtyfqq3mxunF0D/1typW655kvtWjlVn23KE4PTRqi+dPu06sfLtLS1Ts0a+E6RUc4X5tHpwyT2WxSoL+Pnr5vlN7+bIn2JmZUXfq4JhklH67UVWZO9OOSTSors8niadaoQTEn3V5ZDMduOqDZP8dpaN+LNG/afXrjk8VaE79fv8XuUoCft9q1iNKt1/apmqTdnWVceebB0bKWlGnBss1aG79PA3q21dv/uEFj7vlAkrOUPls3ju6pyLBAvffFcsVu3K/ScpuaNwnXPRMG6oGJl8tcccpe44hgtb4wQnsPpat5k3Bd2Nh5lK6H2aw+3Vpp0cpt8vQwq3eXVtUew18nD1Wj0ABN/26Vvv8lQb5eFvXu0koP3zbkpPm0ahOZAeoHI2fVldrO70UdWmjWzJf0xVc/6/dVG3U4OV1mk0mtWzXVoIHd9JfxVygs1DlVgp+vt/778VOa9vEPWvZbnBYu/EN+/r66bEBX3TH5anXq2DCmBnnuH1P06mv/07bt+zX3x9909VX9dfeUsXryHx9q+cp4Lfh5tdq0PvniJ65ER4frzakP6M23v1ZScroSEnbpriljtHffYX05c5FKiqt3ZH1YaKCmf/K03nv/O62J3ao9+w4rKiJUt9w8UnffMUYmk6lGxw8YganQWlrdsrfW7EvKkM0uRUe7dzlXwB2pqenavXe/Zs75sa6HcpzTHTK+LylDHg6rLmpcVocjhCs/rdiiSU98JklKWjVVnvV87oDtKRZt3ZNquHy4QmaO2n3giFLT8xTVKEjtWkZJkub+mqC7nv5Snh5mbV/8fIOfQ62uNKTMlDvKFdnk/LmIhJHdePMz2rX7kG6fdJXuu7tmj7I9X6UlF2rPnsR6kVVXyC8aorTkQnmaPNWqWaMzLwyII7BwngoPDdbooQPOuFzc5u1KPlLzh4dX8vL0VGREuBpHNtK9t13P3nAYgrv5cIXM1I33v1ihmfPXKTjAV2Ov7CqH3aHZi5ynCd9ybW/Kq3OMzAD1w9lk1RXyCwC1iwIL56WIRmG6tEu7My6XnplV4xsmTK4Lo3M3H66Qmbrx2hPj1CQqRHN/3ahvFqyTl6enWjeP0MQxl+ovV/WNDkkEAAAUDElEQVSq6+E1eGSm4bLZ7VVXW0b9dzZZdYX8AkDtosACagEbIw3XiIEXK3XN63U9jAaHzFSPxeKhv91xhf52xxV1PRTUETJz9q4Z97gSk9L0zFOTlbBptxYtXqOnn5ykUcOdcxnOnbdSX8/6VfsPJsvbYlGvXp306EM3KjraeXXYgkKrPvn0Ry1dvkFpGdny8/VRxw4tNOX2q9XlkrZVz7N67RZ99vlCbdu2X8WlZWocFabLB/XQnVOukZ+vt8ux3X7nK4rfuEuXD+qmf019sOrnGzfv0aQpL0mSZn7+vNq3a37GccJ4yC8AuIcCCzhH2BgBqofMANVDZmqWV8VFMb7/cYX27T2sNq2bKcDPT5L06fR5+s+Hs+Xj46UJN16p1NRM/bRotXbsOKBZX70kX19vPfXMR1r5e4I6dWypQQO7KTsrT4t+Xat1cTv05Yxn1aZ1M81fuErPvvCJHA6HunftoKioMK38PUH/+2KhNsRt1/RpT8nTcvLm+cjhfRS/cZdWr9mikpIyeXs7x7pk6XpJUpvWzdS+XXO3xgljIL8AUH0UWEANYmMEqB4yA1QPmTl3PDycr+X+fcn6dubLVUcsFRYV69MZ8yRJD90/XuOvHyJJyiso0qpVG/X9j79p/PVDtHr1ZknSs0/frjatm0mS+vaNUUpKlux2u0pLyvTGv2fK4XDoumsH68knbpEk7dx1UDfd8py2btuvnxat0VWj+580tiuG9dLUN79UcXGp1qzdqoGXdZEkLVnmLLBGj+rn1jhvGj+s5l84uI38AsDZocACzhIbI0D1kBmgeshM7Ro4oOtxp9vt2HFAxcWlkqTmzaOVlpYlSerQ7kKtWrVRa9Zu0U3jh6lp0wgdPJSqu++bqn79OqtzTBt179ZBI67sI0lK2LRbeXkFkqSrRx0tqdq3a67WrZpqz94krYvb7rLACgz0V/++MVq+Il7LftuggZd10bbtB5SSkiEPs1kjr+zr9jhRu8gvANQcCizgT2BjBKgeMgNUD5mpO5FRYcd9n5dXVPX1vQ+cPOdhSopzEu83pj6gl16Zro2b92je/N81b/7vkqRLe3XU6/98QDnZBVX3CQkNOO4xQkICTnquE40a3lfLV8Rr5cqNstsdVUdf9b60kxo1CtbmLXvdGifOPfILAOcGBRbgJjZGgOohM0D1kBljMJtNx30fHOxf9fVTT9yqyMjQ42739fWRJLVu1VTTP3laGRm52rRljzZu2q0f5v6mtbHb9M5732rkiD5V98nOylezppFV32dl5UmSQkOOL7aONaBfFwX4+yo7J0+bt+7V0ooCa9TIftUaJ84N8gsA5x4FFnAa/v5+Gtinuy7t2kkd27fmUtrAGZAZoHrIjPF16NBCPj5eKi4ulcXiqQH9nfNPxcXvVGZWrqKjw5WSkqGfFq2VQw7dfttoDR7UXYMHdVd4WJDeeneWUlLS1bF9CwUFBSgvr0ALfv5DMTGtJUlbt+3Xvv3JkqS+fWJOOQ4vb4uGDO6hufNW6quZi3XwUKoC/H11+cDubo8TNYv8AkDtosACTmPS+KvreghAvUJmgOohM8bn5+utSbeM1gfT5ujl1/6nDQk7ZSu3a/GSWDlsdr339mOKjg7XFzN/Vk5OvhI27VabVk1VVFisxUtiJUkDL+sqL2+L/vrgeD330qea9d0SJSWlKTQkUCtWxkuSevfqpCGX9zztWEYO76u581bql4rHHTK4R9UVCd0ZJ2oW+QWA2kWBBQAAAJzGHbdfrbDQQH3z3RL9vHitfLws6talnaZMulo9uneQJE3/+Cl99PEPiovfqbWxW+Xv56NWLZrounGXV03kfvVVAxQeHqwZny9UwsZdKi23qVmTCE2cMEKTbhl50umLJ+rerYMiI8OqJmgfPapftccJAEB9ZSq0ljrqehCnsi8pQza7FB0dUddDQQOSmpouD7PUqlmjuh6K2/YlZcjDYdVFjcvqeiho4LanWGQz+darfLhCZlBbGlJmyh3limzif+aFgXooLblQnibPep9VV8gv6quGnEucG5yoDQAAAAAAAEOjwAIAAAAAAIChUWABAAAAAADA0CiwAAAAAAAAYGgUWAAAAAAAADA0CiwAAAAAAAAYGgUWAAAAAAAADI0CCwAAAAAAAIZGgQUAAAAAAABDo8ACAAAAAACAoVFgAQAAAAAAwNAosAAAAAAAAGBoFFgAAAAAAAAwNAosAAAAAAAAGBoFFgAAAAAAAAyNAgsAAAAAAACGRoEFAAAAAAAAQ6PAAgAAAAAAgKEZusDy8DDJ4bDX9TDQwNgddnl4mOp6GNXi4WGSzVG/xoz6yeYw1bt8uEJmUFsaUmYcjroeBXDuOBxqEFl1hfyivmrIucS5YegCy8vTU2XltroeBhoYm80uTw+Puh5GtXh5eqqkjH/uOPdKy031Lh+ukBnUloaUmfIydhqi4bKVOxpEVl0hv6ivGnIucW4YusCyeHrIbrfLZiuv66GggXA4HLLbbbJ4GvpP/yQWTw+V26VSooBzyO6Qyu2qd/lwhcygNjS0zNjtDtnK+RCMhse5/WdvEFl1hfyiPmroucS5Yei/lqAAX0lSYWFxHY8EDUVxcYkcDsnP26uuh1ItlVnIKmQPBc6dPKu5XubDFTKD2tAQM2MtpPVFw1NstTWYrLpCflEfNfRc4twwdIHlZfGQr7dFhYWFdT0UNBBFRVaZzWb5+3nX9VCqpTILGXwYxzmUXWSWh9lU7/LhCplBbWiImSksKKvroQA1zlpUXi+3/9xFflEfNfRc4twwdIElSeEhASopLVNhkbWuh4J6zm63q6jIqiB/b5lM9W9unPCQABWWmJRVxAdy1Dyb3Xm0UqC/T73MhytkBudSQ81MaYlNRUUcxYGGw2F3yFpQVm+3/9xFflGfnC+5RM0zfIEVEugnby+LcnJyxeU1cDZyc/Nls9sVERpY10P5UyqzkJjlSRRQ45JzPFVuV73NhytkBudSQ85MbmYx21xoMPJySmW3OxpUVl0hv6hPzpdcouYZvsAymaQmEUEqKytXZlZOXQ8H9VRZWbnyCgoUGuQnH29LXQ/nT6nMQnGZdCDTs66HgwbEWmZSar5Hvc6HK2QG50pDz0x5mV1ZmSV1PRzgrJWV2ZWfV9LgsuoK+UV9cT7lEjXP8AWWJAX4+SgiLFD5BYUqKCiq6+GgnrHb7UpLz5CHyazoRkF1PZyzUpmFtHwPpRdwWhTOXrndpF1HvGRuAPlwhcygpp0vmSnMK1VhPvPpoP6y2x3KSLU2iO0/d5FfGN35mEvUrHqzSzoqLEjWkjJlZmXJ4XAoMNC/roeEesBZXmXKVm5Ty2aN5OlR/z/AOrNQqv0ZzsvPRgZyyWT8Oc4P4haVlpvUsll4g8iHK2QGNeX8ykyZsjOscjgcCgjiClGoXyo/JNvL7Q1m+89d5BdGdT7nEjXHVGgtrTcnSdvtDh1KzVJ+YbFCgoMUHBzIpG84pbKycqWlZchms6lZdKiCKy4x3BAcm4WmITY1DSkXUUB1WMtM2pXqpVKbqcHlwxUyg7N1PmcmKNRbQSFebHOhXigrsysjxSq7zX5eZNUV8gujIZeoKfWqwJKce88Pp+UoO69IXl4WhYeFytubPQs4ym63Kzc3X3kFBfIwmdW8SZj8fBre38ixWfDzcqhlo3IFeHNkCU7PZndOPp2a7yGzyazmTcIbZD5cITP4M8iMMzMWLw+FNfKRlw97zGFMDrtDeTmlys8rqdj+O3+y6gr5hRGQS9S0eldgVcorKFZKeq5Ky8vl5+sj/wA/+fr4yGyuF9N6oYY5HA5Zi0tkLbKqqMgqm92ukCA/NW4U1OAPT3VmIUel5TaF+NnVKMCmEF+7PIgCKtgdUp7VrOwis7IKPVRu13mTD1fIDM6EzBzv2Mz4+nnKL9AiX19Pmcwc0YG65XA4VGy1yVpULmtBmex2x3mdVVfIL2obucS5VG8LLKniPNqcAmXlFqqs3CZJ8vT0kIeHcy8pGj673aZym102m/P3bzabFeTvrYjQwPPqqhZHs1CgsnLnESXeng5ZPMSH8vNYuV0qLTepzBkPeZhNCvT3Oe/y4QqZgStk5tRcZcbTYpaHh4lTk1Dr7HaHbOV22WzOjzHn6/afu8gvagO5RG2o1wXWsQqLS1VkLVFxSZnK7Q6pQawVzsRsljw9PGTxNMvP20v+ft7n/RsxWUAl8uEeMoNKZMY9ZAZ1jaz+eeQX5wq5RG1oMAUWAAAAAAAAGiZOlAAAAAAAAIChUWABAAAAAADA0CiwAAAAAAAAYGgUWAAAAAAAADA0CiwAAAAAAAAYGgUWAAAAAAAADI0CCwAAAAAAAIZGgQUAAAAAAABDo8ACAAAAAACAoVFgAQAAAAAAwNAosAAAAAAAAGBoFFgAAAAAAAAwNAosAAAAAAAAGBoFFgAAAAAAAAyNAgsAAAAAAACGRoEFAAAAAAAAQ6PAAgAAAAAAgKFRYAEAAAAAAMDQKLAAAAAAAABgaBRYAAAAAAAAMDQKLAAAAAAAABgaBRYAAAAAAAAMjQILAAAAAAAAhkaBBQAAAAAAAEOjwAIAAAAAAIChUWABAAAAAADA0CiwAAAAAAAAYGgUWAAAAAAAADA0CiwAAAAAAAAYGgUWAAAAAAAADI0CCwAAAAAAAIZGgQUAAAAAAABDo8ACAAAAAACAoVFgAQAAAAAAwNAosAAAAAAAAGBoFFgAAAAAAAAwNAosAAAAAAAAGBoFFgAAAAAAAAyNAgsAAAAAAACGRoEFAAAAAAAAQ6PAAgAAAAAAgKFRYAEAAAAAAMDQKLAAAAAAAABgaBRYAAAAAAAAMDQKLAAAAAAAABgaBRYAAAAAAAAMjQILAAAAAAAAhkaBBQAAAAAAAEOjwAIAAAAAAIChUWABAAAAAADA0CiwAAAAAAAAYGgUWAAAAAAAADA0CiwAAAAAAAAYGgUWAAAAAAAADI0CCwAAAAAAAIZGgQUAAAAAAABDo8ACAAAAAACAoVFgAQAAAAAAwNAosAAAAAAAAGBoFFgAAAAAAAAwNAosAAAAAAAAGBoFFgAAAAAAAAyNAgsAAAAAAACGRoEFAAAAAAAAQ6PAAgAAAAAAgKFRYAEAAAAAAMDQKLAAAAAAAABgaBRYAAAAAAAAMDQKLAAAAAAAABgaBRYAAAAAAAAMjQILAAAAAAAAhkaBBQAAAAAAAEOjwAIAAAAAAIChUWABAAAAAADA0CiwAAAAAAAAYGgUWAAAAAAAADA0CiwAAAAAAAAYGgUWAAAAAAAADI0CCwAAAAAAAIZGgQUAAAAAAABDo8ACAAAAAACAoVFgAQAAAAAAwNAosAAAAAAAAGBoFFgAAAAAAAAwNAosAAAAAAAAGBoFFgAAAAAAAAyNAgsAAAAAAACGRoEFAAAAAAAAQ6PAAgAAAAAAgKFRYAEAAAAAAMDQKLAAAAAAAABgaBRYAAAAAAAAMDQKLAAAAAAAABgaBRYAAAAAAAAMjQILAAAAAAAAhkaBBQAAAAAAAEOjwAIAAAAAAIChUWABAAAAAADA0CiwAAAAAAAAYGgUWAAAAAAAADA0CiwAAAAAAAAYGgUWAAAAAAAADI0CCwAAAAAAAIZGgQUAAAAAAABDo8ACAAAAAACAoVFgAQAAAAAAwNAosAAAAAAAAGBoFFgAAAAAAAAwNAosAAAAAAAAGBoFFgAAAAAAAAyNAgsAAAAAAACGRoEFAAAAAAAAQ6PAAgAAAAAAgKFRYAEAAAAAAMDQKLAAAAAAAABgaBRYAAAAAAAAMDQKLAAAAAAAABgaBRYAAAAAAAAMjQILAAAAAAAAhkaBBQAAAAAAAEOjwAIAAAAAAIChUWABAAAAAADA0CiwAAAAAAAAYGgUWAAAAAAAADA0s6SSuh4EAAAAAAAAcAolZkl5dT0KAAAAAAAA4BTyzTLpUF2PAgAAAAAAADiFHLMc2lLXowAAAAAAAABcc+w2y6Q1dT0MAAAAAAAAwBWHybTTbHbYfq7rgQAAAAAAAACumO2O1SZJKiwujZdDXep6QAAAAAAAAMAxHPZyS7RZkkzSp3U9GgAAAAAAAOAEawMDTWlmSSqxWr6QlFfHAwIAAAAAAACOMukLSTJLUmioKUdyvFu3IwIAAAAAAACqFNpKLV9LFQWWJJWXer0pKbPOhgQAAAAAAABUMJn0YVCQKVM6psAKDjZlyaQn625YAAAAAAAAgGSS8u3lljcqvzcfe6Oft+UTh/Rb7Q8LAAAAAAAAcLI7TM8HBJhSK783nbhAUVHRBQ6z50Y5FFq7QwMAAAAAAMB5z6Q4P29Lb5PJVFb5I/OJy/j5+SVK5omSbLU6OAAAAAAAAJzv8jxkH39seSW5KLAkyd/Hc4HJpEdqZ1wAAAAAAACAbDLZJ/r4+Ow58QaXBZYk+fl4vetwmP5+bscFAAAAAAAAyCHpbn8fnx9d3XjKAkuSAvwsUx0yPVnxIAAAAAAAAEBNs0m6y9/X65NTLXDSJO6uFBWV3Ogwmf4rybemRgYAAAAAAIDzXp5M9omnOvKqklsFliQVFpZ2lVlfSOp41kMDAAAAAADA+c2kOA/Zx7ua8+pEpz2F8Fj+/l7xfj6W7iaT4zVJpWc1QAAAAAAAAJyXTFK+w2F6zM/b0tud8qriPtVXXFzcutxhfsUkXadqlGAAAAAAAAA4bxU6TPpI5ZbXAwJMqdW5458qsCpZrdaWDpP5HofD/BfJ0exsHgsAAAAAAAANjkPSWpn0RXmJZWZwsCnrzzzIWRVYVSNxOExFRWXdHCbTEJkcXUxSjORoJJlCJPnUxHMAAAAAAADAsEolFZikdIcc+x0m0w6z3bHGZvNaFhhoSjvbB/9/odXrxsFPzI4AAAAASUVORK5CYII=)

### Diagram: exception ownership and escalation

```mermaid
flowchart TD
    A[Exception detected] --> B[Protect cargo, people, data and deadline]
    B --> C[Classify severity and business impact]
    C --> D[Assign one accountable owner]
    D --> E[Set next action and response time]
    E --> F[Investigate using source evidence]
    F --> G[Resolve or escalate]
    G --> H[Confirm with customer / system owner]
    H --> I[Record root cause and prevention]
```

Every exception should have:

-   Unique exception ID.
-   Job or shipment reference.
-   Date and time detected.
-   Source system.
-   Exception category.
-   Severity.
-   Customer impact.
-   Financial exposure in AED.
-   Immediate containment action.
-   Root cause.
-   Responsible owner.
-   Due date.
-   Escalation path.
-   Resolution evidence.
-   Closure approval.
-   Preventive action.

### Severity levels

  -----------------------------------------------------------------------
  Level                   Example                 Response
  ----------------------- ----------------------- -----------------------
  Critical                Safety incident,        Stop affected activity,
                          suspected fraud, major  notify authorised
                          data breach, cargo      leaders and follow
                          release risk            incident procedure

  High                    Customs hold, missed    Immediate owner and
                          vessel/flight cut-off,  escalation
                          serious cargo           
                          discrepancy, vehicle    
                          permit issue            

  Medium                  Missing POD, invoice    Resolve within agreed
                          mismatch, delayed       service window
                          warehouse receipt       

  Low                     Formatting error,       Correct through normal
                          non-critical missing    workflow
                          field                   
  -----------------------------------------------------------------------

The company should set exact response times based on contract, safety
and operating requirements.

## 23. Common errors and how to respond

### A. Shipment reference mismatch

1.  Stop downstream processing.
2.  Compare ERP, TMS, booking and source document references.
3.  Identify which system is the source of truth.
4.  Correct only through an authorised change.
5.  Preserve the original value and audit history.
6.  Notify affected teams.

### B. Container or seal mismatch

1.  Do not assume it is a typing error.
2.  Compare carrier record, manifest, bill of lading, interchange record
    and physical seal.
3.  Escalate to the responsible operations and security teams.
4.  Record the physical verification.
5.  Do not release cargo until the required checks are complete.

### C. Invoice / packing list mismatch

1.  Compare line by line.
2.  Check quantity, description, currency, value, gross weight and
    package count.
3.  Ask the shipper or supplier for a corrected source document.
4.  Do not edit the original invoice to make it match.
5.  Record the revised document version.
6.  Refer customs-sensitive questions to the authorised customs
    professional.

### D. AI reads a document incorrectly

1.  Keep the original scan.
2.  Mark the extracted field as unverified.
3.  Compare against the visible document.
4.  Re-run OCR only if appropriate.
5.  Check language, scan quality, tables and handwritten text.
6.  Record the corrected field and reviewer.
7.  Do not let the wrong value flow into a customs declaration or
    invoice.

### E. Wrong ETA

1.  Identify the source of the ETA.
2.  Check whether it is scheduled, estimated or confirmed.
3.  Compare the latest carrier or port event.
4.  Recalculate downstream delivery risk.
5.  Notify the customer using verified language.
6.  Record the reason for the variance.

### F. Automation failure

1.  Stop repeated retries if they may create duplicate transactions.
2.  Check the workflow run ID.
3.  Identify the failed step.
4.  Check whether the previous step already completed.
5.  Check for duplicate job, email, payment or record creation.
6.  Retry only when safe.
7.  Escalate to IT or the process owner.
8.  Record the incident and recovery.

### G. Suspected fraud or bank detail change

1.  Do not act on email instructions alone.
2.  Use the company's independent supplier verification procedure.
3.  Contact the known supplier contact using an existing trusted number.
4.  Require the authorised approval.
5.  Preserve the message and evidence.
6.  Notify finance/security according to policy.

### H. Data leak or unauthorised AI disclosure

1.  Stop further sharing.
2.  Notify the information security and privacy contacts immediately.
3.  Preserve logs and details.
4.  Identify the data, people and systems affected.
5.  Follow the incident response and legal notification process.
6.  Do not delete evidence or make unsupported statements.

## 24. Root cause analysis

Use a structured method, not blame.

### Five Whys example

Problem: A delivery to a customer warehouse in Dubai was missed.

-   Why? The truck arrived after the receiving window.
-   Why? Dispatch planned the route using an old appointment time.
-   Why? The revised appointment remained in an email and was not
    updated in the TMS.
-   Why? The customer service and dispatch process has no controlled
    appointment update.
-   Why? There is no owner or system rule for appointment changes.

Corrective action: establish one controlled appointment field, capture
changes through an approved channel, trigger dispatch notification and
audit the update.

### CAPA record

  Field                  Example
  ---------------------- ------------------------------------------------
  Problem                Missed delivery appointment
  Immediate correction   Rebook receiving slot and notify customer
  Root cause             Appointment update not transferred to TMS
  Corrective action      Create controlled update workflow
  Preventive action      Daily exception check for changed appointments
  Owner                  Transport operations manager
  Due date               Assigned date
  Effectiveness check    No repeat failure in the agreed review period

------------------------------------------------------------------------

# PART IX --- COLLABORATION AND WORK MANAGEMENT

## 25. How teams should collaborate

### Recommended collaboration structure

  ---------------------------------------------------------------------
  Tool                               Purpose
  ---------------------------------- ----------------------------------
  Teams or Slack                     Operational communication and team
                                     coordination

  Outlook or Gmail                   Formal external communication and
                                     approvals

  SharePoint or Google Drive         Controlled documents and shared
                                     files

  Planner, Jira or approved task     Owners, deadlines and follow-up
  manager                            

  Power BI                           Shared performance visibility

  ERP / TMS / WMS                    Official operational records

  Service desk                       IT, system and platform incidents
  ---------------------------------------------------------------------

### Communication rules

-   One shipment reference per subject line where possible.
-   One operational owner for each exception.
-   Keep official records in the approved system.
-   Use chat for coordination, not as the only evidence.
-   Record decisions and approvals.
-   Separate urgent safety issues from routine updates.
-   Use clear UAE time and date formats.
-   Do not send customer data to unapproved group chats.
-   Do not create duplicate task lists across multiple platforms.
-   Escalate silence when a deadline is at risk.

### Daily rhythm for an operations professional

**08:00 --- Start-of-day review** - Open jobs. - Shipments arriving
today. - Deliveries due today. - Customs holds. - Missing documents. -
Vehicle availability. - Warehouse capacity. - Critical customer
requests.

**10:00 --- Exception review** - Late milestones. - Port / terminal /
warehouse dwell. - Appointment changes. - Permit or access problems. -
Cost exposure.

**13:00 --- Midday control** - Completed deliveries. - Failed
collections. - New shipment instructions. - Carrier updates. -
Outstanding approvals.

**16:00 --- Close-out** - POD status. - Unbilled jobs. - Tomorrow's
collections. - Customer updates. - Unresolved exceptions. - Shift
handover.

Adapt the times to the company's shift, port, airline and customer
cut-offs.

------------------------------------------------------------------------

# PART X --- ROLE-BASED TRAINING

## 26. What each person in the UAE logistics industry should learn

  ------------------------------------------------------------------------
  Role              Essential systems AI use            Key performance
                                                        measures
  ----------------- ----------------- ----------------- ------------------
  Managing Director ERP, BI, CRM      Executive         Profitability,
  / General Manager                   summaries,        service, cash
                                      scenario          flow, growth
                                      analysis, risk    
                                      review            

  Operations        TMS, WMS, BI      Exception         On-time delivery,
  Director                            prioritisation,   cost, dwell,
                                      capacity analysis claims

  Freight Forwarder Cargo system,     Document          Job turnaround,
                    Dubai Trade,      comparison, job   gross margin,
                    carrier portals   updates,          documentation
                                      exception drafts  accuracy

  Customs Clearance Mirsal 2 /        Field extraction  Declaration
  Officer           relevant customs  and checklist     accuracy,
                    portal, trade     support           clearance cycle,
                    documents                           amendment rate

  Transport Planner TMS, telematics,  Route and         Utilisation, empty
                    approved route    capacity analysis km, cost per
                    tools                               delivery

  Dispatcher        TMS, fleet        ETA risk, task    On-time
                    tracking,         prioritisation    pickup/delivery,
                    communication                       failed delivery

  Fleet Manager     Telematics,       Predictive        Downtime, fuel,
                    maintenance, fuel maintenance and   cost/km,
                    systems           anomaly review    compliance

  Driver            Approved driver   Simple guided     Safety,
                    app, navigation,  workflows and     punctuality, POD
                    ePOD              language          quality
                                      assistance        

  Warehouse Manager WMS, scanners, BI Workload          Accuracy,
                                      forecast,         productivity,
                                      discrepancy       dock-to-stock
                                      analysis          

  Inventory         WMS, Excel, BI    Reorder and       Stock accuracy,
  Controller                          ageing analysis   stockout, expiry

  Procurement       ERP, procurement, RFQ comparison    Savings, supplier
  Officer           supplier portal   and spend         OTIF, lead time
                                      analysis          

  Customer Service  CRM, TMS, email,  Verified status   Response time,
                    WhatsApp Business drafts and case   resolution,
                                      summaries         satisfaction

  Finance /         ERP, accounting,  Reconciliation,   Billing cycle,
  Accounts          eInvoicing ASP    invoice exception DSO, match rate
                                      review            

  HSE Officer       HSE system,       Incident trend    Incident
                    telematics,       summaries         frequency,
                    training records                    corrective action
                                                        closure

  Data Analyst      SQL, Power BI,    Analysis          Data quality,
                    Python            assistance and    refresh
                                      narrative         reliability,
                                                        decision impact

  IT / Digital      APIs, IAM,        Workflow design,  Availability,
  Transformation    integration,      system            incident rate,
                    security          documentation     integration
                                                        reliability

  HR / Training     HRIS, LMS         Role-based        Competency,
                                      learning plans    training
                                      and skills matrix completion,
                                                        retention

  Sales / Key       CRM, rate system, Proposal drafts   Conversion,
  Account Manager   BI                and account       retention,
                                      profitability     customer margin
  ------------------------------------------------------------------------

### Driver-specific guidance

Drivers should not be expected to become data analysts. Their digital
workflow should be simple:

1.  Confirm assigned vehicle and trip.
2.  Complete pre-trip safety checks.
3.  Confirm collection reference and cargo details.
4.  Follow the approved route and site instructions.
5.  Report delay, damage, accident or access issue immediately.
6.  Capture POD with required evidence.
7.  Return equipment, keys and documents as instructed.
8.  Report vehicle defects.

AI should not distract a driver while driving. No handheld interaction
while the vehicle is moving. Use approved hands-free procedures and
employer safety rules.

------------------------------------------------------------------------

# PART XI --- UAE SCENARIOS AND PRACTICAL CASES

## 27. Case study: Jebel Ali import to Dubai warehouse

**Situation:** A distributor imports 12 containers through Jebel Ali for
delivery to a warehouse in Dubai Investment Park.

**Potential data sources:** - Purchase order. - Commercial invoice. -
Packing list. - Bill of lading. - Manifest. - Carrier milestones. -
Dubai Trade / customs status. - Terminal release status. - Truck and
driver availability. - Warehouse receiving slots. - POD / GRN.

**AI tasks:** - Extract document fields. - Compare package counts and
weights. - Identify missing data. - Prepare an exception register. -
Summarise shipment milestones. - Draft customer updates. - Estimate
delivery workload from historical data.

**Human tasks:** - Confirm the applicable customs regime. - Confirm the
authorised party responsible for required submissions. - Verify ACI
requirements and deadlines under the current Dubai Customs notice. -
Validate declaration data. - Confirm cargo release and port
instructions. - Approve the dispatch plan.

**Success measures:** - No avoidable document rework. - No missed
pre-arrival data deadline. - Lower dwell time. - Reduced truck
waiting. - Accurate receiving. - Timely customer billing.

## 28. Case study: Abu Dhabi commercial fleet

**Situation:** A company operates 45 commercial freight vehicles in Abu
Dhabi and services industrial customers in KEZAD, ICAD and other
locations.

**Controls to check:** - Company operation permit. - Vehicle permit. -
Driver permit. - Approved onboard tracking device. - Vehicle
registration and insurance. - Maintenance status. - Customer site
access. - Load and route restrictions.

Abu Dhabi Mobility states that Asateel is used for relevant commercial
transport activities and that vehicles need functioning approved
tracking devices for permits.

**AI and analytics opportunities:** - Predict maintenance risk. - Detect
unusual fuel consumption. - Compare planned and actual route time. -
Identify low vehicle utilisation. - Forecast fleet capacity. - Produce a
daily permit and expiry exception list.

**Human approval:** No AI-generated permit status should override the
official Asateel record.

## 29. Case study: Dubai to Abu Dhabi distribution

**Situation:** A distributor needs to deliver 24 orders from Dubai to
Abu Dhabi and surrounding industrial customers.

**Inputs:** - Delivery addresses. - Vehicle capacity. - Cargo dimensions
and weight. - Customer time windows. - Driver shift. - Vehicle permit
and type. - Delivery priority. - Return collection requirements.

**AI task:** Propose route groupings and highlight capacity or timing
conflicts using approved route data.

**Dispatcher task:** Verify restrictions, customer access, actual
traffic, driver hours, route feasibility and final sequence.

**KPIs:** Cost per delivery, kilometres per delivery, on-time delivery,
vehicle utilisation and empty kilometres.

## 30. Case study: warehouse and e-commerce fulfilment in Dubai South

**Situation:** A warehouse processes 3,000 order lines per day.

AI can help forecast inbound volume, prioritise picking waves, detect
repeated stock discrepancies and identify staffing pressure.

Do not let AI change stock quantities without an authorised stock
adjustment. Every physical count difference needs an approved
reconciliation process.

## 31. Case study: UAE eInvoicing readiness

The Ministry of Finance's UAE Electronic Invoicing Guidelines version
2.0 is dated 26 October 2026.

The published phased timeline states: - Persons with annual revenue of
AED 50 million or more: appoint an Accredited Service Provider by 31
October 2026 and implement by 1 January 2027. - Persons with annual
revenue below AED 50 million: appoint an Accredited Service Provider by
31 March 2027 and implement by 1 July 2027. - Government entities:
appoint an Accredited Service Provider by 31 March 2027 and implement by
1 October 2027.

As of 7 December 2026, the appointment deadline for the AED 50 million
or more category has passed. Businesses in that category should
immediately confirm their position with the Ministry of Finance / FTA
and their adviser or ASP. The current official guide and any amendments
take precedence over summaries in this handbook.

The official guide explains that the UAE framework uses a Peppol-based
model and an Accredited Service Provider. It also distinguishes
structured electronic invoices from ordinary PDFs or scanned documents.

**Logistics finance preparation checklist:** 1. Identify the legal
entity and annual revenue category. 2. Confirm whether the entity and
transaction are in scope or excluded. 3. Confirm the applicable
mandatory date. 4. Review customer and supplier master data. 5. Check
TIN / TRN fields and buyer identifiers. 6. Check invoice and credit note
data fields. 7. Select an ASP from the official current list. 8. Confirm
ERP/accounting integration. 9. Test structured invoice exchange and
reporting. 10. Test rejection, correction, credit note and outage
handling. 11. Train billing and finance staff. 12. Keep an auditable
exception register.

Do not choose an ASP solely from a vendor advertisement. Confirm current
accreditation on the official Ministry of Finance list.

------------------------------------------------------------------------

# PART XII --- BUSINESS PERFORMANCE AND FINANCIAL THINKING

## 32. Understand the economics of a logistics job

A job can have high revenue and poor profitability.

### Example: one UAE delivery job

  Item                                Amount
  ------------------------------ -----------
  Customer revenue                 AED 3,800
  Carrier / subcontractor cost     AED 2,200
  Fuel and toll allocation           AED 250
  Labour allocation                  AED 300
  Handling and documentation         AED 150
  Other attributable cost            AED 100
  Total direct cost                AED 3,000
  Gross profit                       AED 800
  Gross margin                        21.05%

Formula:

Gross profit = revenue − direct cost

Gross margin = gross profit ÷ revenue × 100

The example is illustrative. Actual job costing should follow the
company's approved allocation policy.

### Questions an efficient professional asks

-   Did we quote the correct service?
-   Did we include waiting time?
-   Is there a fuel or toll surcharge?
-   Is the carrier invoice correct?
-   Is there demurrage or detention exposure?
-   Did the customer approve the additional charge?
-   Is POD available?
-   Has the job been invoiced?
-   Does the margin match the quotation?
-   Is the customer paying within terms?

### Working capital

A company may be profitable but face cash pressure if it pays carriers
before collecting from customers.

Monitor: - Days sales outstanding (DSO). - Days payable outstanding
(DPO). - Unbilled completed jobs. - Customer credit exposure. - Disputed
invoices. - Supplier invoice backlog. - Accrued costs. - Cash collection
forecast.

AI can summarise ageing and identify unusual trends. Finance must own
accounting treatment and payment decisions.

------------------------------------------------------------------------

# PART XIII --- PROMPT ENGINEERING FOR DAILY WORK

## 33. The master prompt library

### 1. Daily shipment exception report

``` text
You are supporting a UAE logistics operations team.

Use only the attached approved shipment export.
Date range: [date range].
Reporting time: [UAE local time].
Currency: AED.

Identify shipments with:
- Missing documents
- Late milestones
- Customs holds
- ETA changes
- Missing delivery appointments
- Vehicle or driver constraints
- Missing POD
- Potential unbilled status

For each exception provide:
Job ID, customer, current status, source timestamp, issue, impact, next action, owner, deadline and confidence.

Do not invent events or infer customs release.
```

### 2. Customs document cross-check

``` text
Compare the attached commercial invoice, packing list, transport document and draft declaration.

Create a discrepancy table with:
Field, invoice value, packing list value, transport document value, declaration value, discrepancy, source and next action.

Do not decide HS code, customs value, origin or admissibility.
Do not alter any source document.
```

### 3. UAE transport cost model

``` text
Build a transparent transport cost model for the supplied Dubai / Sharjah / Abu Dhabi routes.

Use AED.
Separate:
Vehicle fixed cost, driver cost, fuel, tolls, maintenance, tyres, insurance, permits, subcontracting, waiting, empty kilometres and overhead allocation.

State assumptions and formulas.
Do not invent current fuel prices or toll charges. Use only supplied approved rates.
Provide cost per trip, cost per km, cost per delivery and sensitivity scenarios.
```

### 4. Carrier performance analysis

``` text
Analyse the carrier performance dataset for the selected UAE lanes.

Calculate:
On-time pickup, on-time delivery, transit-time variance, claims, damage, invoice accuracy, cost per shipment and capacity acceptance.

Compare like-for-like lanes and service types.
Show the denominator for each KPI.
Flag incomplete or inconsistent records.
```

### 5. Warehouse slotting analysis

``` text
Analyse the warehouse SKU, order line, location, movement and pick data.

Identify:
High velocity SKUs, low velocity SKUs, repeated travel, congestion, stock ageing and location errors.

Recommend slotting changes, but do not change WMS master data.
Estimate labour or travel impact only where the dataset supports it.
```

### 6. Supplier RFQ comparison

``` text
Compare the supplied UAE supplier quotations.

Normalise currencies, VAT treatment, units, payment terms, delivery location, service scope, SLA, exclusions and validity.

Show total cost over the stated contract period.
Highlight missing information.
Do not rank a supplier until all critical comparison fields are complete.
```

### 7. Monthly management report

``` text
Prepare a monthly UAE logistics management report from the approved Power BI export.

Include:
Performance summary, revenue and cost in AED, gross margin, on-time delivery, customs and port dwell, warehouse productivity, fleet performance, customer claims, risks and actions.

Every conclusion must refer to a source KPI or record.
Separate fact, interpretation and recommendation.
```

### 8. Customer complaint investigation

``` text
Review the complaint, shipment events, POD, customer instructions and internal communication.

Build a factual timeline.
Identify confirmed facts, unknowns, conflicting evidence and potential root causes.
Draft a professional response that acknowledges the issue without admitting liability unless approved.
Recommend corrective action and evidence required.
```

### 9. Data cleaning specification

``` text
Create a data-cleaning plan for the attached logistics export.

Do not modify the original file.
Identify:
Duplicate keys, blank required fields, invalid dates, mixed currencies, inconsistent units, spelling variants, inconsistent event names and impossible values.

Return:
1. Data quality report.
2. Proposed transformation rules.
3. Records requiring manual review.
4. Reconciliation checks.
5. Cleaned output schema.

Never replace missing values with zero unless the business definition requires it.
```

### 10. SOP creation

``` text
Create a standard operating procedure for [process] in a UAE logistics company.

Use the supplied approved process notes.
Include:
Purpose, scope, definitions, roles, required documents, systems, process steps, checks, exception handling, approvals, records, KPIs and revision history.

Do not invent legal requirements or platform functions.
Mark unresolved policy decisions as "Management confirmation required".
```

### 11. Presentation creation

``` text
Turn the verified report into a 10-slide management presentation.

Audience: UAE logistics senior management.
Use AED and UAE terminology.
Focus on decisions, evidence, cost and service.
Do not invent benchmarks.
Include a source note on every chart.
Put detailed calculations in the appendix.
```

### 12. Process improvement

``` text
Act as a Lean operations improvement specialist.

Map the current process for [process].
Identify waiting, rework, duplicate entry, unnecessary approvals, missing information, handoff failure and system gaps.

Propose:
Current-state process, root causes, future-state process, automation opportunities, human controls, risks, KPIs and pilot plan.

Do not recommend automation until the process and data are understood.
```

------------------------------------------------------------------------

# PART XIV --- IMPLEMENTATION ROADMAP

## 34. 30 / 60 / 90 day plan

### Days 1--30: build control and visibility

-   Map shipment, warehouse, fleet and finance processes.
-   Identify official systems of record.
-   Create data classification rules.
-   Establish a document library.
-   Standardise job and shipment references.
-   Build an exception register.
-   Train staff on safe AI use.
-   Select two low-risk pilot tasks.
-   Create baseline KPIs.

**Deliverables:** process map, data dictionary, document register, AI
use policy, baseline dashboard.

### Days 31--60: automate repeatable work

-   Pilot document extraction.
-   Automate missing-document reminders.
-   Automate milestone alerts.
-   Build a daily operations report.
-   Introduce POD follow-up.
-   Create a job-cost exception report.
-   Connect approved document storage and workflow tools.
-   Test all failure and duplicate scenarios.

**Deliverables:** tested workflows, exception dashboard, approval
matrix, pilot results.

### Days 61--90: scale and optimise

-   Expand to more shipment types or business units.
-   Add Power BI role-based dashboards.
-   Introduce carrier and customer performance analytics.
-   Build controlled AI-assisted SOP and report generation.
-   Integrate ERP, TMS and WMS data where feasible.
-   Review cybersecurity and access logs.
-   Measure savings and service improvement.
-   Approve the next automation backlog.

**Deliverables:** measured business case, operating procedures, training
records, governance review and scale plan.

## 35. Automation prioritisation score

Score each proposed automation from 1 to 5.

  ---------------------------------------------------------------------
  Criterion                          Question
  ---------------------------------- ----------------------------------
  Frequency                          How often does the task occur?

  Time                               How much staff time does it
                                     consume?

  Error rate                         How often does it fail or require
                                     rework?

  Financial impact                   Does it affect cost, revenue or
                                     cash flow?

  Customer impact                    Does it affect service or trust?

  Data readiness                     Are the source fields reliable?

  Rule stability                     Are the rules clear and
                                     consistent?

  Reversibility                      Can an error be corrected safely?

  Integration effort                 Can the systems connect reliably?

  Compliance risk                    Could an error create legal, tax,
                                     customs or safety exposure?
  ---------------------------------------------------------------------

Prioritise high-value, high-readiness, low-risk tasks. Do not automate a
high-risk process simply because it is repetitive.

------------------------------------------------------------------------

# PART XV --- MEASURING WHETHER AI IS WORKING

## 36. AI and automation business case

Track a baseline before implementation.

  -----------------------------------------------------------------------
  Measure           Baseline          After pilot       Evidence
  ----------------- ----------------- ----------------- -----------------
  Minutes to        Record actual     Record actual     Time study
  process a                                             
  document                                              

  Shipment data     Record actual     Record actual     Error register
  entry errors                                          

  Time to prepare   Record actual     Record actual     Report timestamps
  daily report                                          

  Missing POD rate  Record actual     Record actual     TMS / POD
                                                        register

  Invoice match     Record actual     Record actual     Finance
  rate                                                  reconciliation

  Late delivery     Record actual     Record actual     Delivery events
  rate                                                  

  Cost per delivery Record actual     Record actual     Job costing

  Customer update   Record actual     Record actual     CRM / email log
  response time                                         
  -----------------------------------------------------------------------

### ROI calculation

Annual benefit = time saved + avoidable cost reduction + recovered
revenue + measurable service value

Net annual benefit = annual benefit − annual operating cost

ROI percentage = net annual benefit ÷ implementation cost × 100

Do not double count staff time saved and staff cost reduction if no
actual cost was removed or capacity was productively redeployed.

### Example

A document team processes 2,000 shipment documents per month.

-   Baseline handling time: 6 minutes per document.
-   New assisted workflow: 2 minutes per document.
-   Time saved: 4 minutes × 2,000 = 8,000 minutes, or 133.3 hours per
    month.

This is a capacity estimate, not automatically a cash saving. Confirm
error rates, review time, exception rates and actual staff redeployment.

------------------------------------------------------------------------

# PART XVI --- GOVERNANCE, ETHICS AND PROFESSIONAL STANDARDS

## 37. Human approval matrix

  -----------------------------------------------------------------------
  Decision                AI may assist           Human approval
  ----------------------- ----------------------- -----------------------
  Summarise shipment      Yes                     Review before external
  events                                          use

  Extract document fields Yes                     Verify critical fields

  Calculate KPI           Yes                     Data owner checks
                                                  formula and source

  Draft customer update   Yes                     Accountable employee
                                                  sends

  Propose route plan      Yes                     Dispatcher confirms

  Recommend stock reorder Yes                     Inventory / procurement
                                                  approval

  Suggest HS code         Research support only   Authorised customs
                                                  specialist

  Decide customs value or No autonomous decision  Authorised customs /
  origin                                          compliance professional

  Submit declaration      No general AI autonomy  Authorised user through
                                                  official process

  Approve supplier        Analysis support        Delegated procurement
                                                  authority

  Approve invoice         Match support           Finance approver

  Release payment         No                      Authorised finance
                                                  approver

  Change driver or        No                      Official record and
  vehicle permit status                           responsible authority

  Close a safety incident Summarise evidence only HSE / management
                                                  process
  -----------------------------------------------------------------------

## 38. AI hallucination control

For every important AI answer, ask:

1.  What source did it use?
2.  Does the source exist?
3.  Is it current?
4.  Is the source official?
5.  Does the source apply to the correct emirate and transaction?
6.  Does the number reconcile?
7.  Are the units and currency correct?
8.  Is an assumption being presented as a fact?
9.  What evidence would disprove the conclusion?
10. Who is authorised to approve the action?

Use a source hierarchy:

1.  Current official UAE authority notice, legislation or service page.
2.  Official port, free-zone, airline, carrier or platform record.
3.  Approved company contract, SOP or system record.
4.  Recognised industry association or professional body.
5.  Reputable market report.
6.  Professional commentary and social media.
7.  Unverified posts, forums or vendor marketing.

## 39. Business continuity and fallback

For every automated process, define:

-   What happens if the internet is unavailable?
-   What happens if the TMS or WMS is down?
-   What happens if a portal is unavailable?
-   What happens if OCR fails?
-   What happens if the AI service is unavailable?
-   What happens if a credential expires?
-   What happens if an automation runs twice?
-   Who can authorise manual processing?
-   How is the manual record reconciled after recovery?

Maintain a controlled manual fallback for critical cargo, safety,
customs and customer operations. Never let an AI outage become an excuse
for losing shipment accountability.

------------------------------------------------------------------------

# PART XVII --- PROFESSIONAL DEVELOPMENT

## 40. The 12-week learning programme

  -----------------------------------------------------------------------
  Week                    Topic                   Practical assignment
  ----------------------- ----------------------- -----------------------
  1                       UAE logistics ecosystem Map one Jebel Ali
                          and shipment lifecycle  import job

  2                       Freight forwarding and  Build a document
                          transport documents     checklist

  3                       UAE customs and trade   Study the official
                          platforms               Dubai Trade / customs
                                                  process relevant to the
                                                  role

  4                       Excel foundations       Clean a 5,000-row
                                                  shipment export

  5                       Advanced Excel and      Build a refreshable
                          Power Query             job-cost report

  6                       Power BI                Build a logistics KPI
                                                  dashboard

  7                       AI prompting and        Draft and verify an
                          verification            exception report

  8                       Document processing     Compare invoice and
                                                  packing list fields

  9                       Automation and MCP      Design a read-only
                                                  shipment alert workflow

  10                      Data governance and     Classify sample
                          privacy                 logistics data

  11                      Root cause and process  Investigate a missed
                          improvement             delivery

  12                      Management              Present a cost and
                          communication           service improvement
                                                  proposal
  -----------------------------------------------------------------------

### Competency test

A professional is ready to use AI in daily work when they can:

-   Explain the shipment lifecycle.
-   Identify the official source for shipment status.
-   Compare key shipping documents.
-   Build a reliable Excel report.
-   Calculate cost and margin.
-   Explain a KPI and its denominator.
-   Draft a clear customer update.
-   Identify an AI hallucination.
-   Protect confidential data.
-   Escalate a customs or safety issue.
-   Describe an automation's trigger, checks and fallback.
-   Present a recommendation with evidence.

------------------------------------------------------------------------

# PART XVIII --- CHECKLISTS FOR DAILY USE

## 41. Start-of-day checklist

-   [ ] Review open shipments.
-   [ ] Check arrivals and departures.
-   [ ] Check today's delivery commitments.
-   [ ] Check customs holds and document gaps.
-   [ ] Check port / terminal release status.
-   [ ] Check vehicle and driver availability.
-   [ ] Check permit and compliance exceptions.
-   [ ] Check warehouse capacity and labour.
-   [ ] Review urgent customer cases.
-   [ ] Assign owners and deadlines.

## 42. Before using AI checklist

-   [ ] Is this an approved AI tool?
-   [ ] Is the data allowed to be shared?
-   [ ] Have personal and confidential fields been minimised?
-   [ ] Have I provided the correct source?
-   [ ] Have I stated the date range and currency?
-   [ ] Have I told the model not to invent missing data?
-   [ ] Is the output only a draft or analysis?
-   [ ] Have I checked important facts?
-   [ ] Is human approval required?
-   [ ] Have I saved the final record in the official system?

## 43. Before sending a document checklist

-   [ ] Correct customer and legal entity.
-   [ ] Correct job / shipment reference.
-   [ ] Correct dates and UAE time.
-   [ ] Correct currency and amounts.
-   [ ] Correct weights, dimensions and units.
-   [ ] Correct document version.
-   [ ] Correct supporting evidence.
-   [ ] No unresolved discrepancy.
-   [ ] Required approval received.
-   [ ] Saved in the approved repository.

## 44. End-of-day checklist

-   [ ] All completed deliveries have POD or documented exception.
-   [ ] All shipment milestones are updated.
-   [ ] All urgent exceptions have an owner.
-   [ ] All customer updates are sent or scheduled.
-   [ ] All new jobs are recorded.
-   [ ] All unbilled completed jobs are flagged.
-   [ ] All system failures are logged.
-   [ ] Tomorrow's critical collections are checked.
-   [ ] Shift handover is complete.

------------------------------------------------------------------------

# PART XIX --- RESEARCH SOURCES AND UAE REFERENCE LINKS

The links below are a starting library of primary sources, official
systems, market reports and public professional commentary reviewed for
this edition. Social media is useful for understanding practitioner
concerns and emerging topics, but it is not legal authority and is not
representative of the entire market. Public search does not provide
complete access to private groups, closed LinkedIn content or all
X/Facebook posts.

## UAE government, customs, transport and tax

1.  [Dubai Customs --- Maritime Advance Cargo Information System
    announcement, 6 December
    2026](https://www.dubaicustoms.gov.ae/en/mobile/pages/newsdetails.aspx?itemid=2207)
2.  [Dubai Customs --- Customs Notice 19/2026, ACI pre-arrival
    system](https://www.dubaicustoms.gov.ae/en/PoliciesAndNotices/Notices/CN19_2026.pdf)
3.  [Dubai Customs --- 21.15 million declarations in H1 2026 and
    automation
    statistics](https://www.dubaicustoms.gov.ae/en/mobile/pages/newsdetails.aspx?itemid=2203)
4.  [Dubai Trade --- Customs e-services and Mirsal 2
    modules](https://dubaitrade.ae/en/component/content/article/dubai-customs-e-services?catid=304)
5.  [Dubai Trade --- Unified trade and logistics
    platform](https://www.dubaitrade.ae/en/explore)
6.  [Dubai Trade --- Submit Customs
    Declaration](https://www.dubaitrade.ae/en/service-center/dubai-customs/submit-customs-declaration)
7.  [Dubai Trade --- UAE Pass authentication
    announcement](https://dubaitrade.ae/en/news-announcements/dubai-customs/uae-pass-as-digital-identity-authentication-go-live-announcement)
8.  [Abu Dhabi Mobility --- Commercial Transport and
    Asateel](https://admobility.gov.ae/en/digital-services/commercial-transport)
9.  [Dubai RTA --- Commercial Transport Conditions and
    Procedures](https://www.rta.ae/wps/portal/rta/ae/corporate-services/commercial-transport-conditions)
10. [Dubai RTA --- Logisty freight transport platform
    announcement](https://www.rta.ae/wps/portal/rta/ae/home/news-and-media/all-news/NewsDetails/launching-logisty-platform-specialising-in-freight-transport)
11. [Dubai RTA --- 2025 commercial transport sector growth
    announcement](https://rta.ae/wps/portal/rta/ae/home/news-and-media/all-news/NewsDetails/40-growth-in-dubai-commercial-transport-sector-with-annual-revenues-reaching-aed-8-billion)
12. [UAE Ministry of Finance --- eInvoicing official
    portal](https://mof.gov.ae/en/about-us/initiatives/einvoicing/)
13. [UAE Ministry of Finance --- Accredited eInvoicing Service
    Providers](https://mof.gov.ae/en/about-us/initiatives/einvoicing/einvoicing-accredited-service-providers-asps/)
14. [UAE Ministry of Finance --- Electronic Invoicing
    Guidelines](https://mof.gov.ae/wp-content/uploads/2026/10/UAE-Electronic-Invoicing-Guidelines_En.pdf)
15. [Federal Tax Authority --- UAE
    eInvoicing](https://www.tax.gov.ae/en/taxes/Vat/uae.einvoicing.aspx)
16. [UAE Government --- Data protection
    laws](https://u.ae/en/about-the-uae/digital-uae/data/data-protection-laws)
17. [UAE AI Office --- Personal Data Protection Law
    overview](https://ai.gov.ae/personal-data-protection-law/)

## Ports, free zones and infrastructure

18. [JAFZA --- Logistics
    industry](https://www.jafza.ae/community/industries/logistics/)
19. [DP World --- Jebel Ali Terminal 3 ZODIAC
    system](https://dpw-prod-cd-1.dpworld.com/en/uae/news/latest-news/dp-world-uae-region-implements-locally-developed-zodiac-system)
20. [DP World --- Electric freight operations at Jebel
    Ali](https://www.dpworld.com/en/news/releases/uae/dp-world-expands-electric-freight-operations-at-jebel-ali-port-in-partnership-with-einride)
21. [AD Ports Group --- Multimodal inland logistics network, 22 May
    2026](https://www.adports.ae/ad-ports-group-establishes-consolidated-multimodal-inland-logistics-network-to-strengthen-uae-industrial-supply-chains/)

## UAE market reports

22. [Knight Frank --- UAE Industrial and Logistics Market Review
    2025/26](https://www.knightfrank.ae/site-assets/pdf/2026/uae-industrial-and-logistics-market-review-2025-26.pdf)
23. [Cushman & Wakefield Core --- UAE Logistics and Industrial Market
    Update
    2025/2026](https://www.cushwake.ae/en/reports/uae-logistics-industrial-market-update-20252026)

## Public professional and social commentary

These examples are practitioner commentary and industry signals, not
independently audited market statistics.

24. [LinkedIn --- UAE freight forwarding, automation, analytics and
    process improvement
    commentary](https://www.linkedin.com/posts/vjr95_the-future-of-freight-forwarding-in-the-uae-activity-7464273989532536832-ba_A)
25. [LinkedIn --- UAE supply chain and digital trade
    discussion](https://www.linkedin.com/posts/arishabbas_supplychain-logistics-uae-activity-7495022445226004480-q2k5)
26. [LinkedIn --- DHL Supply Chain Dubai South investment
    announcement](https://www.linkedin.com/posts/dhl-supply-chain_powering-global-trade-dhl-supply-chain-activity-7402349533730357249-byNS)
27. [LinkedIn --- UAE logistics coordination and multimodal network
    commentary](https://www.linkedin.com/posts/fawadahmedmian_logisticsai-supplychainai-milesolutions-activity-7465031296864620544-rMtn)
28. [X --- Logistics Middle East](https://x.com/Logistics__ME)
29. [X --- Logistics News ME](https://x.com/Logisticsnewsme)
30. [Facebook --- Dubai Customs](https://www.facebook.com/DubaiCustoms/)
31. [Facebook --- DP World](https://www.facebook.com/DPWorld/)

## Technology and data governance references

32. [Microsoft Learn --- Power Query Online usage
    limits](https://learn.microsoft.com/en-us/power-query/power-query-online-limits)
33. [Microsoft Support --- Power Query specifications and limits in
    Excel](https://support.microsoft.com/en-us/excel/power-query-specifications-and-limits-in-excel)
34. [Model Context Protocol --- Authorization security
    considerations](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/basic/authorization/security-considerations.mdx)
35. [OWASP --- MCP Security Cheat
    Sheet](https://cheatsheetseries.owasp.org/cheatsheets/MCP_Security_Cheat_Sheet)
36. [n8n --- Connect to the n8n MCP
    server](https://docs.n8n.io/connect/connect-to-n8n-mcp-server)

------------------------------------------------------------------------

# FIELD GUIDE: REALISTIC UAE OPERATING SCENARIOS

The following scenarios are deliberately practical. The companies and
people are fictional composites, and the figures are illustrative. The
workflow details reflect common operating patterns, but each company
must confirm its own contracts, permits, customs regime, insurance
conditions and authority requirements.

## Scenario 1: Jebel Ali import, Dubai warehouse, Abu Dhabi customer

**Business:** A Dubai-based distributor imports packaged consumer goods
through Jebel Ali. Cargo is received at a Dubai warehouse and part of
the stock is delivered to a customer in Abu Dhabi.

**Illustrative shipment:** 2 x 40-foot containers, 1,200 cartons,
declared cargo value AED 180,000. These numbers are assumptions for
training only.

  -----------------------------------------------------------------------
  Stage             What the          Where AI helps    What must be
                    professional does                   checked by a
                                                        person
  ----------------- ----------------- ----------------- -----------------
  Before arrival    Opens job,        Extracts fields   Correct legal
                    confirms          from invoice and  entity, commodity
                    consignee,        packing list;     details, permits,
                    commodity         compares the      applicable
                    description,      documents         customs process
                    quantities,                         and authorised
                    weights, origin                     submitter
                    and delivery plan                   

  Pre-arrival       Tracks carrier    Creates a         Current Dubai
                    milestones and    deadline          Customs ACI
                    required          checklist and     requirements,
                    pre-arrival       flags missing     responsible party
                    information       fields            and deadline

  Release           Coordinates       Summarises status Official customs
                    declaration,      from approved     and terminal
                    payment, terminal records           release status
                    and                                 
                    delivery-order                      
                    steps                               

  Transport         Reserves suitable Suggests dispatch Vehicle
                    trucks and        sequence using    eligibility,
                    delivery windows  capacity and time driver readiness,
                                      windows           access
                                                        restrictions and
                                                        actual traffic

  Receiving         Checks seals,     Compares expected Physical count,
                    cartons, visible  and received      seal evidence,
                    damage and        quantities;       damage assessment
                    quantity          drafts            and signed GRN
                                      discrepancy note  

  Billing           Matches quoted    Prepares a        Contractual
                    charges, supplier variance report   rates, approved
                    costs, waiting    and invoice       accessorials, tax
                    time and POD      support pack      treatment and
                                                        invoice approval
  -----------------------------------------------------------------------

**Example exception:** The packing list states 1,200 cartons but the
warehouse counts 1,188. The employee does not ask AI to decide that the
supplier short-shipped. They record the count, photograph the condition
where permitted, preserve seal and delivery evidence, notify the
responsible operations owner and request a documented investigation. AI
can draft the discrepancy report after the facts are entered.

**Customer update, written in a natural professional tone:**

> Your containers have been released for collection. During receiving,
> our warehouse recorded a quantity difference against the packing list.
> We are checking the count and supporting delivery records before
> confirming the final received quantity. We will send you the verified
> result and any supporting documents once the check is complete.

## Scenario 2: Abu Dhabi fleet control for industrial deliveries

**Business:** A transport operator runs 32 vehicles serving customers in
Mussafah, ICAD and KEZAD. Dispatchers receive orders by email and
WhatsApp, and drivers send delivery updates by mobile.

**Current problems:** late route changes, incomplete PODs, uneven
vehicle utilisation, missed maintenance reminders and time-consuming
daily reporting.

**Practical improvement:**

1.  Standardise the dispatch request so every job has a reference,
    pickup, delivery, cargo, weight, time window, vehicle requirement
    and contact.
2.  Store vehicle, driver, permit, insurance and maintenance expiry
    dates in a controlled fleet register.
3.  Connect approved telematics data to a dashboard. Restrict access to
    authorised fleet and safety staff.
4.  Use route planning to propose loads and sequences. Dispatcher
    confirms feasibility and customer commitments.
5.  Make POD capture mandatory before the job can be marked complete,
    with a documented exception path for failed capture.
6.  Generate a daily exception report for late vehicles, missing PODs,
    permit expiries, maintenance alerts and customer complaints.

**Illustrative KPI baseline:** 86% on-time delivery, 9% jobs with
incomplete POD at end of shift, and 14% empty kilometres. These are
fictional baseline assumptions, not UAE industry averages.

**Target-setting method:** measure four weeks of actual data, agree a
realistic target with operations, and review weekly. Do not promise a
percentage improvement until the baseline is reliable.

## Scenario 3: Air freight export through Dubai

**Business:** A freight forwarder arranges an urgent air export from
Dubai for a customer shipping replacement parts.

**Professional workflow:** confirm cargo readiness, dimensions and
chargeable weight; verify shipper and consignee data; check commodity
and any required approvals; confirm airline booking and cargo cut-off;
coordinate security screening and acceptance requirements; check the
final AWB data; monitor departure and arrival milestones; issue a
customer update with the correct flight and status evidence.

**AI use:** compare booking instruction with invoice and packing list;
calculate a draft chargeable-weight comparison using the carrier's
applicable rules supplied by the user; identify missing information;
draft a status update; summarise delay options.

**Human control:** airline acceptance, dangerous goods classification,
security, export controls, customs requirements and final AWB release
must follow the applicable authorised process. AI must never infer that
a commodity is non-dangerous or that an approval is unnecessary.

## Scenario 4: Cold-chain distribution in the UAE summer

**Business:** A distributor delivers temperature-sensitive products to
clinics and retail outlets.

**Controls:** product-specific temperature range, calibrated sensors,
vehicle pre-cooling, loading duration, door-open events, route exposure,
receiving temperature, alarm escalation, excursion investigation and
documented disposition.

**AI use:** summarise sensor excursions, identify recurring route or
vehicle patterns, forecast demand and draft an incident report from
verified readings.

**Non-negotiable:** AI cannot decide that temperature-exposed stock is
safe to release. A designated quality professional applies the product
requirements and approved disposition procedure.

## Scenario 5: Freight quotation and margin protection

A customer requests a Dubai-to-Abu Dhabi delivery with collection,
waiting time and possible return of empty packaging.

A professional quotation should separate:

-   Base transport charge.
-   Fuel or other contractual surcharge, if applicable.
-   Loading and unloading responsibilities.
-   Waiting-time allowance and charge trigger.
-   Additional stop or redelivery charge.
-   Special handling or equipment.
-   Insurance responsibility and exclusions.
-   VAT treatment confirmed by finance.
-   Quotation validity and payment terms.

**AI's role:** turn the approved rate card and job assumptions into a
clear draft quotation, compare the proposed rate with the cost model and
highlight missing assumptions.

**Commercial owner's role:** approve the selling price, margin,
exclusions and customer-specific terms. Never let an AI assistant invent
a market rate or silently apply an unapproved discount.

## Scenario 6: Monthly management pack

The operations manager needs a monthly review covering shipment volume,
on-time delivery, cost per job, gross margin, claims, warehouse
accuracy, fleet utilisation and aged receivables.

**Good process:** freeze the reporting period; reconcile source totals;
document excluded or late records; calculate KPI definitions
consistently; compare actual with target and prior period; explain the
three largest movements; assign an owner and due date to each action.

A management pack should not be a collection of attractive charts. Every
chart should answer a management question and lead to a decision.

------------------------------------------------------------------------

# PROFESSIONAL DOCUMENT EXAMPLES

These are model formats. Adapt the fields to the company's approved
templates and approval matrix.

## 1. Shipment exception report

**Job reference:** \[JOB-REFERENCE\]\
**Customer:** \[CUSTOMER\]\
**Shipment:** \[CONTAINER / AWB / CONSIGNMENT\]\
**Reported:** \[DATE AND TIME, UAE TIME\]\
**Severity:** \[CRITICAL / HIGH / MEDIUM / LOW\]\
**Owner:** \[NAME / ROLE\]

**Issue:** State exactly what happened. Avoid assumptions.

**Verified facts:** List the system status, source document, timestamp,
quantity, location and evidence.

**Operational impact:** Explain whether the issue affects cargo,
customs, delivery slot, customer production, cost or service level.

**Action taken:** Record the action already completed and by whom.

**Next action:** State one clear action, owner and deadline.

**Customer communication:** \[SENT / PENDING APPROVAL / NOT REQUIRED\]

**Closure evidence:** \[POD / RELEASE / CORRECTED DOCUMENT / APPROVAL /
OTHER\]

## 2. Shift handover note

**Shift:** \[DAY / NIGHT\]\
**Outgoing lead:** \[NAME\]\
**Incoming lead:** \[NAME\]\
**Handover time:** \[DATE / TIME\]

  ---------------------------------------------------------------------------
  Priority   Job reference   Current      Outstanding   Owner      Deadline
                             position     action                   
  ---------- --------------- ------------ ------------- ---------- ----------
  High       \[Reference\]   \[Verified   \[Action      \[Name\]   \[Time\]
                             status\]     required\]               

  Medium     \[Reference\]   \[Verified   \[Action      \[Name\]   \[Time\]
                             status\]     required\]               
  ---------------------------------------------------------------------------

Do not write "please follow up" without explaining what needs to be
followed up, with whom and by when.

## 3. Customer delay notice

**Subject:** Shipment \[REFERENCE\] \| Revised delivery update

Dear \[Customer\],

We are writing to update you on shipment \[REFERENCE\]. The latest
verified status is \[STATUS\] as at \[TIME, UAE TIME\]. The delivery
plan is affected by \[FACTUAL REASON\].

Our team is \[ACTION UNDERWAY\]. We are checking \[DEPENDENCY /
CONFIRMATION\] and will provide the next update by \[TIME\].

We apologise for the disruption and will keep you informed as the
position is confirmed.

Kind regards,\
\[NAME\]\
\[ROLE / COMPANY\]

**Before sending:** confirm the cause, latest milestone, revised ETA,
customer impact, approval and whether the proposed update is
contractually appropriate.

## 4. Quotation comparison sheet

  ----------------------------------------------------------------------------
  Cost component    Supplier A    Supplier B    Supplier C Evidence / notes
                         (AED)         (AED)         (AED) 
  -------------- ------------- ------------- ------------- -------------------
  Base transport         \[ \]         \[ \]         \[ \] Vehicle type and
                                                           route

  Fuel surcharge         \[ \]         \[ \]         \[ \] Basis and validity

  Waiting time           \[ \]         \[ \]         \[ \] Free allowance and
                                                           trigger

  Additional             \[ \]         \[ \]         \[ \] Per stop or per
  stop                                                     hour

  Special                \[ \]         \[ \]         \[ \] If required
  equipment                                                

  VAT                    \[ \]         \[ \]         \[ \] Finance-confirmed
                                                           treatment

  **Comparable       **\[ \]**     **\[ \]**     **\[ \]** Same scope and
  total**                                                  assumptions
  ----------------------------------------------------------------------------

Do not rank suppliers on price alone. Compare capacity, insurance,
permit status, service coverage, response time, claims history,
exclusions and payment terms.

## 5. One-page management summary

**Reporting period:** \[MONTH / YEAR\]\
**Prepared by:** \[NAME / TEAM\]\
**Data refreshed:** \[DATE / TIME\]

**Overall position:** One short paragraph with the most important
verified result.

**What improved:** \[Two or three measurable movements\]

**What needs attention:** \[Three material exceptions, with financial or
service impact\]

**Decisions required:** \[Decision, decision owner and required date\]

**Actions agreed:** \[Action, accountable owner, due date and success
measure\]

**Data limitations:** \[Missing sources, late records, estimates or
definition changes\]

------------------------------------------------------------------------

# THE HUMAN STANDARD: HOW TO USE AI WITHOUT SOUNDING LIKE AI

Human writing in logistics is not about adding slang, deliberately
making mistakes or hiding AI involvement. It is about writing with
accurate details, a clear purpose and the judgement of someone who
understands the operation.

## Replace vague phrases with operational facts

  ---------------------------------------------------------------------
  Avoid                              Use instead
  ---------------------------------- ----------------------------------
  "We are working on it."            "The carrier has been contacted.
                                     We are waiting for the revised
                                     arrival confirmation and will
                                     update you by 15:00 UAE time."

  "There is an issue with the        "The packing list shows 420
  shipment."                         cartons. The receiving count is
                                     416. The warehouse is checking the
                                     count against the seal and
                                     unloading record."

  "Please be informed that..."       "A quick update on shipment
                                     \[reference\]: ..."

  "Kindly do the needful."           "Please confirm the revised
                                     delivery slot by 13:00 so dispatch
                                     can allocate the vehicle."

  "The AI says the shipment is       "The carrier portal shows the ETA
  delayed."                          has moved from \[old time\] to
                                     \[new time\], updated at
                                     \[timestamp\]."

  "Everything is under control."     "The replacement vehicle is
                                     assigned. The driver has confirmed
                                     collection, and the customer has
                                     accepted the revised slot."
  ---------------------------------------------------------------------

## The humanisation checklist

Before sending a message or report, ask:

-   Does it sound like a real person who understands this specific job?
-   Is the shipment reference visible near the beginning?
-   Are dates, times, locations, quantities and currencies precise?
-   Have I separated confirmed facts from estimates and assumptions?
-   Is the next action obvious?
-   Is one person clearly responsible?
-   Have I removed filler, exaggerated confidence and repetitive
    phrases?
-   Would I be comfortable explaining every sentence to the customer or
    my manager?

Do not use "AI detectors" as a quality-control system. They can be
unreliable and do not prove who wrote a document. Focus on accuracy,
originality, company policy, disclosure requirements and human review.

------------------------------------------------------------------------

# PROMPT QUALITY: POSITIVE INSTRUCTIONS AND NEGATIVE CONSTRAINTS

A strong prompt tells the assistant what role to perform, what source
material it may use, what output is required, what it must not assume
and what needs human review.

## Positive prompt pattern

``` text
Act as an experienced UAE [ROLE] supporting [PROCESS].

Objective:
[What decision or deliverable is required?]

Business context:
[Company type, route, mode, customer requirement, deadline and currency.]

Approved source material:
[Name the files, system extracts or records supplied. Use only these for factual claims.]

Tasks:
1. Extract and organise the relevant facts.
2. Check for missing, conflicting or duplicate information.
3. Calculate only where the formula and inputs are provided.
4. Separate confirmed facts, assumptions and recommendations.
5. Identify operational, financial, customer and compliance risks.
6. Recommend next actions with an owner and deadline.

Output:
[Exact format, columns, headings, tone and length.]

Quality controls:
Cite the source file and field for material facts. Show calculations. Flag uncertainty. Do not make external submissions or change a system record. Mark anything requiring human approval.
```

## Negative prompt pattern

``` text
Do not invent shipment status, customs clearance, permits, rates, ETAs,
customer commitments, legal requirements, tax treatment or approvals.
Do not assume a missing value. Do not silently correct source records.
Do not merge records unless the matching rule is explicit.
Do not expose personal, customer, supplier or commercially sensitive data
outside the approved environment.
Do not send messages, submit declarations, approve invoices, release
payments, change inventory or amend master data.
Do not present an estimate as a confirmed fact.
If information is missing or inconsistent, stop that part of the task,
show the discrepancy and ask for the required evidence.
```

------------------------------------------------------------------------

# A 30-DAY SKILLS SPRINT FOR A UAE LOGISTICS PROFESSIONAL

  -----------------------------------------------------------------------
  Week              Focus             Practical output  Standard to pass
  ----------------- ----------------- ----------------- -----------------
  1                 Shipment          A clean shipment  Every job has a
                    lifecycle, UAE    tracker and       reference, owner,
                    systems, document document          status, deadline
                    control           checklist         and evidence

  2                 Excel, Power      A cleaned         Duplicates,
                    Query and data    shipment dataset  missing values
                    quality           and exception     and mismatches
                                      report            are visible and
                                                        explained

  3                 AI prompting and  Customer updates, No unsupported
                    professional      shift handovers   facts; human
                    writing           and document      review and source
                                      comparisons       references
                                                        included

  4                 Power BI,         A KPI dashboard   Clear baseline,
                    automation and    and one           permission
                    exception         controlled        controls, failure
                    management        automation design path and
                                                        measurable
                                                        benefit
  -----------------------------------------------------------------------

**Daily practice:** choose one real but appropriately anonymised task.
Complete it manually first, then use AI to assist. Compare time, error
rate, completeness and clarity. Keep the original and assisted outputs
so the improvement can be measured.

## Final competency assessment

A trainee should be able to:

1.  Explain the end-to-end lifecycle of a UAE import, export or domestic
    delivery.
2.  Identify the correct source of truth for shipment status and
    release.
3.  Reconcile an invoice, packing list and purchase order without
    guessing.
4.  Build a clean Excel tracker and explain its data-quality checks.
5.  Calculate cost per job and gross margin using supplied inputs.
6.  Produce a useful Power BI view with clearly defined KPIs.
7.  Draft a professional customer update and an exception report.
8.  Design a workflow with validation, approval, audit log and recovery.
9.  Explain what information must not be sent to an unapproved AI
    service.
10. Recognise when to stop and escalate to customs, finance, HSE,
    quality, IT or management.

A person who can do these ten things reliably is more valuable than
someone who knows the names of fifty AI tools but cannot explain where
the data came from or who approved the action.

## Embedded illustrations and editable vector source

All four illustrations used in this handbook are embedded directly in the image positions above. They are stored as self-contained PNG data inside this Markdown file, so the illustrations do not rely on an external folder, image link or ZIP archive. The editable SVG source for each illustration is also reproduced below. A team member can copy an SVG code block into a text file and save it with the matching `.svg` filename when vector editing is needed.

> **Viewing note:** The embedded PNG illustrations are designed to display in Markdown readers that permit embedded data images. Mermaid diagrams elsewhere in this file require a Markdown reader with Mermaid support. The SVG source blocks preserve the original vector artwork in the same single file.

### UAE shipment lifecycle

End-to-end movement from customer order and planning through booking, customs, transport, delivery, proof of delivery and billing.

**Original vector filename:** `01_uae_shipment_lifecycle.svg`

```svg
<svg xmlns="http://www.w3.org/2000/svg" width="1200" height="420" viewBox="0 0 1200 420">
<defs><marker id="arrow" markerWidth="10" markerHeight="10" refX="8" refY="3" orient="auto"><path d="M0,0 L0,6 L9,3 z" fill="#526477"/></marker></defs>
<rect width="100%" height="100%" rx="24" fill="#f5f7fa"/>
<text x="48" y="58" font-family="Arial, sans-serif" font-size="30" font-weight="700" fill="#172b4d">UAE shipment lifecycle</text>
<text x="48" y="88" font-family="Arial, sans-serif" font-size="16" fill="#526477">One reference, controlled hand-offs and evidence from order through billing</text>
<path d="M190 225.0 C212.5 225.0, 212.5 225.0, 227 225.0" stroke="#526477" stroke-width="3" fill="none" marker-end="url(#arrow)"/>
<path d="M385 225.0 C407.5 225.0, 407.5 225.0, 422 225.0" stroke="#526477" stroke-width="3" fill="none" marker-end="url(#arrow)"/>
<path d="M580 225.0 C602.5 225.0, 602.5 225.0, 617 225.0" stroke="#526477" stroke-width="3" fill="none" marker-end="url(#arrow)"/>
<path d="M795 225.0 C817.5 225.0, 817.5 225.0, 832 225.0" stroke="#526477" stroke-width="3" fill="none" marker-end="url(#arrow)"/>
<path d="M1005 225.0 C1022.5 225.0, 1022.5 225.0, 1032 225.0" stroke="#526477" stroke-width="3" fill="none" marker-end="url(#arrow)"/>
<rect x="40" y="180" width="150" height="90" rx="14" fill="#e8f1fb" stroke="#c8d2df" stroke-width="1.5"/>
<text x="115.0" y="225.0" text-anchor="middle" font-family="Arial, sans-serif" font-size="17" font-weight="600" fill="#172b4d">Customer order</text>
<rect x="235" y="180" width="150" height="90" rx="14" fill="#e8f1fb" stroke="#c8d2df" stroke-width="1.5"/>
<text x="310.0" y="225.0" text-anchor="middle" font-family="Arial, sans-serif" font-size="17" font-weight="600" fill="#172b4d">Job and booking</text>
<rect x="430" y="180" width="150" height="90" rx="14" fill="#fff3d8" stroke="#c8d2df" stroke-width="1.5"/>
<text x="505.0" y="225.0" text-anchor="middle" font-family="Arial, sans-serif" font-size="17" font-weight="600" fill="#172b4d">Document checks</text>
<rect x="625" y="180" width="170" height="90" rx="14" fill="#fff3d8" stroke="#c8d2df" stroke-width="1.5"/>
<text x="710.0" y="214.0" text-anchor="middle" font-family="Arial, sans-serif" font-size="17" font-weight="600" fill="#172b4d">Customs and</text>
<text x="710.0" y="237.0" text-anchor="middle" font-family="Arial, sans-serif" font-size="17" font-weight="600" fill="#172b4d">release</text>
<rect x="840" y="180" width="165" height="90" rx="14" fill="#e5f4ed" stroke="#c8d2df" stroke-width="1.5"/>
<text x="922.5" y="214.0" text-anchor="middle" font-family="Arial, sans-serif" font-size="17" font-weight="600" fill="#172b4d">Dispatch and</text>
<text x="922.5" y="237.0" text-anchor="middle" font-family="Arial, sans-serif" font-size="17" font-weight="600" fill="#172b4d">delivery</text>
<rect x="1040" y="180" width="150" height="90" rx="14" fill="#e5f4ed" stroke="#c8d2df" stroke-width="1.5"/>
<text x="1115.0" y="214.0" text-anchor="middle" font-family="Arial, sans-serif" font-size="17" font-weight="600" fill="#172b4d">POD, cost and</text>
<text x="1115.0" y="237.0" text-anchor="middle" font-family="Arial, sans-serif" font-size="17" font-weight="600" fill="#172b4d">invoice</text>
</svg>
```

### AI and human automation controls

Shows the division between AI assistance, workflow automation, business-system records and human approvals.

**Original vector filename:** `02_ai_human_automation_controls.svg`

```svg
<svg xmlns="http://www.w3.org/2000/svg" width="1200" height="420" viewBox="0 0 1200 420">
<defs><marker id="arrow" markerWidth="10" markerHeight="10" refX="8" refY="3" orient="auto"><path d="M0,0 L0,6 L9,3 z" fill="#526477"/></marker></defs>
<rect width="100%" height="100%" rx="24" fill="#f5f7fa"/>
<text x="48" y="58" font-family="Arial, sans-serif" font-size="30" font-weight="700" fill="#172b4d">AI-assisted work with human control</text>
<text x="48" y="88" font-family="Arial, sans-serif" font-size="16" fill="#526477">Use AI for preparation; keep consequential actions behind role-based approval</text>
<path d="M220 225.0 C252.5 225.0, 252.5 225.0, 277 225.0" stroke="#526477" stroke-width="3" fill="none" marker-end="url(#arrow)"/>
<path d="M465 225.0 C497.5 225.0, 497.5 225.0, 522 225.0" stroke="#526477" stroke-width="3" fill="none" marker-end="url(#arrow)"/>
<path d="M710 225.0 C742.5 225.0, 742.5 225.0, 767 225.0" stroke="#526477" stroke-width="3" fill="none" marker-end="url(#arrow)"/>
<path d="M940 225.0 C970.0 225.0, 970.0 225.0, 992 225.0" stroke="#526477" stroke-width="3" fill="none" marker-end="url(#arrow)"/>
<rect x="40" y="180" width="180" height="90" rx="14" fill="#e8f1fb" stroke="#c8d2df" stroke-width="1.5"/>
<text x="130.0" y="214.0" text-anchor="middle" font-family="Arial, sans-serif" font-size="17" font-weight="600" fill="#172b4d">Approved source</text>
<text x="130.0" y="237.0" text-anchor="middle" font-family="Arial, sans-serif" font-size="17" font-weight="600" fill="#172b4d">data</text>
<rect x="285" y="180" width="180" height="90" rx="14" fill="#eee9fb" stroke="#c8d2df" stroke-width="1.5"/>
<text x="375.0" y="214.0" text-anchor="middle" font-family="Arial, sans-serif" font-size="17" font-weight="600" fill="#172b4d">AI analysis and</text>
<text x="375.0" y="237.0" text-anchor="middle" font-family="Arial, sans-serif" font-size="17" font-weight="600" fill="#172b4d">draft</text>
<rect x="530" y="180" width="180" height="90" rx="14" fill="#fff3d8" stroke="#c8d2df" stroke-width="1.5"/>
<text x="620.0" y="225.0" text-anchor="middle" font-family="Arial, sans-serif" font-size="17" font-weight="600" fill="#172b4d">Validation rules</text>
<rect x="775" y="180" width="165" height="90" rx="14" fill="#fff3d8" stroke="#c8d2df" stroke-width="1.5"/>
<text x="857.5" y="225.0" text-anchor="middle" font-family="Arial, sans-serif" font-size="17" font-weight="600" fill="#172b4d">Human approval</text>
<rect x="1000" y="180" width="170" height="90" rx="14" fill="#e5f4ed" stroke="#c8d2df" stroke-width="1.5"/>
<text x="1085.0" y="214.0" text-anchor="middle" font-family="Arial, sans-serif" font-size="17" font-weight="600" fill="#172b4d">System action and</text>
<text x="1085.0" y="237.0" text-anchor="middle" font-family="Arial, sans-serif" font-size="17" font-weight="600" fill="#172b4d">audit</text>
</svg>
```

### Logistics data architecture

Illustrates controlled operational sources, integration, validation, analytics, reporting and access controls.

**Original vector filename:** `03_logistics_data_architecture.svg`

```svg
<svg xmlns="http://www.w3.org/2000/svg" width="1200" height="420" viewBox="0 0 1200 420">
<defs><marker id="arrow" markerWidth="10" markerHeight="10" refX="8" refY="3" orient="auto"><path d="M0,0 L0,6 L9,3 z" fill="#526477"/></marker></defs>
<rect width="100%" height="100%" rx="24" fill="#f5f7fa"/>
<text x="48" y="58" font-family="Arial, sans-serif" font-size="30" font-weight="700" fill="#172b4d">Logistics data architecture</text>
<text x="48" y="88" font-family="Arial, sans-serif" font-size="16" fill="#526477">Preserve source records, validate before reporting, and govern access to AI</text>
<path d="M225 225.0 C252.5 225.0, 252.5 225.0, 272 225.0" stroke="#526477" stroke-width="3" fill="none" marker-end="url(#arrow)"/>
<path d="M450 225.0 C477.5 225.0, 477.5 225.0, 497 225.0" stroke="#526477" stroke-width="3" fill="none" marker-end="url(#arrow)"/>
<path d="M685 225.0 C715.0 225.0, 715.0 225.0, 737 225.0" stroke="#526477" stroke-width="3" fill="none" marker-end="url(#arrow)"/>
<path d="M925 225.0 C955.0 225.0, 955.0 225.0, 977 225.0" stroke="#526477" stroke-width="3" fill="none" marker-end="url(#arrow)"/>
<rect x="35" y="180" width="190" height="90" rx="14" fill="#e8f1fb" stroke="#c8d2df" stroke-width="1.5"/>
<text x="130.0" y="214.0" text-anchor="middle" font-family="Arial, sans-serif" font-size="17" font-weight="600" fill="#172b4d">ERP / TMS / WMS /</text>
<text x="130.0" y="237.0" text-anchor="middle" font-family="Arial, sans-serif" font-size="17" font-weight="600" fill="#172b4d">GPS</text>
<rect x="280" y="180" width="170" height="90" rx="14" fill="#e8f1fb" stroke="#c8d2df" stroke-width="1.5"/>
<text x="365.0" y="225.0" text-anchor="middle" font-family="Arial, sans-serif" font-size="17" font-weight="600" fill="#172b4d">Raw data landing</text>
<rect x="505" y="180" width="180" height="90" rx="14" fill="#fff3d8" stroke="#c8d2df" stroke-width="1.5"/>
<text x="595.0" y="214.0" text-anchor="middle" font-family="Arial, sans-serif" font-size="17" font-weight="600" fill="#172b4d">Quality and</text>
<text x="595.0" y="237.0" text-anchor="middle" font-family="Arial, sans-serif" font-size="17" font-weight="600" fill="#172b4d">matching</text>
<rect x="745" y="180" width="180" height="90" rx="14" fill="#e5f4ed" stroke="#c8d2df" stroke-width="1.5"/>
<text x="835.0" y="214.0" text-anchor="middle" font-family="Arial, sans-serif" font-size="17" font-weight="600" fill="#172b4d">Governed data</text>
<text x="835.0" y="237.0" text-anchor="middle" font-family="Arial, sans-serif" font-size="17" font-weight="600" fill="#172b4d">model</text>
<rect x="985" y="180" width="175" height="90" rx="14" fill="#eee9fb" stroke="#c8d2df" stroke-width="1.5"/>
<text x="1072.5" y="214.0" text-anchor="middle" font-family="Arial, sans-serif" font-size="17" font-weight="600" fill="#172b4d">BI and approved</text>
<text x="1072.5" y="237.0" text-anchor="middle" font-family="Arial, sans-serif" font-size="17" font-weight="600" fill="#172b4d">AI</text>
</svg>
```

### Exception management workflow

A disciplined exception process: detect, validate, assess impact, assign an owner, escalate, act, confirm and close with evidence.

**Original vector filename:** `04_exception_management.svg`

```svg
<svg xmlns="http://www.w3.org/2000/svg" width="1200" height="420" viewBox="0 0 1200 420">
<defs><marker id="arrow" markerWidth="10" markerHeight="10" refX="8" refY="3" orient="auto"><path d="M0,0 L0,6 L9,3 z" fill="#526477"/></marker></defs>
<rect width="100%" height="100%" rx="24" fill="#f5f7fa"/>
<text x="48" y="58" font-family="Arial, sans-serif" font-size="30" font-weight="700" fill="#172b4d">Exception management</text>
<text x="48" y="88" font-family="Arial, sans-serif" font-size="16" fill="#526477">Protect the operation first, assign an owner, resolve with evidence and prevent recurrence</text>
<path d="M190 225.0 C212.5 225.0, 212.5 225.0, 227 225.0" stroke="#526477" stroke-width="3" fill="none" marker-end="url(#arrow)"/>
<path d="M390 225.0 C415.0 225.0, 415.0 225.0, 432 225.0" stroke="#526477" stroke-width="3" fill="none" marker-end="url(#arrow)"/>
<path d="M595 225.0 C620.0 225.0, 620.0 225.0, 637 225.0" stroke="#526477" stroke-width="3" fill="none" marker-end="url(#arrow)"/>
<path d="M830 225.0 C857.5 225.0, 857.5 225.0, 877 225.0" stroke="#526477" stroke-width="3" fill="none" marker-end="url(#arrow)"/>
<rect x="40" y="180" width="150" height="90" rx="14" fill="#e8f1fb" stroke="#c8d2df" stroke-width="1.5"/>
<text x="115.0" y="225.0" text-anchor="middle" font-family="Arial, sans-serif" font-size="17" font-weight="600" fill="#172b4d">Detect issue</text>
<rect x="235" y="180" width="155" height="90" rx="14" fill="#fff3d8" stroke="#c8d2df" stroke-width="1.5"/>
<text x="312.5" y="225.0" text-anchor="middle" font-family="Arial, sans-serif" font-size="17" font-weight="600" fill="#172b4d">Assess impact</text>
<rect x="440" y="180" width="155" height="90" rx="14" fill="#fff3d8" stroke="#c8d2df" stroke-width="1.5"/>
<text x="517.5" y="225.0" text-anchor="middle" font-family="Arial, sans-serif" font-size="17" font-weight="600" fill="#172b4d">Assign owner</text>
<rect x="645" y="180" width="185" height="90" rx="14" fill="#e5f4ed" stroke="#c8d2df" stroke-width="1.5"/>
<text x="737.5" y="214.0" text-anchor="middle" font-family="Arial, sans-serif" font-size="17" font-weight="600" fill="#172b4d">Investigate and</text>
<text x="737.5" y="237.0" text-anchor="middle" font-family="Arial, sans-serif" font-size="17" font-weight="600" fill="#172b4d">resolve</text>
<rect x="885" y="180" width="175" height="90" rx="14" fill="#e5f4ed" stroke="#c8d2df" stroke-width="1.5"/>
<text x="972.5" y="225.0" text-anchor="middle" font-family="Arial, sans-serif" font-size="17" font-weight="600" fill="#172b4d">Confirm and learn</text>
</svg>
```

# FINAL OPERATING PRINCIPLE

A highly effective UAE logistics professional does not simply move
faster. They reduce uncertainty, prevent avoidable rework, protect cargo
and data, understand cost, communicate clearly and close every task with
evidence.

Use AI for speed, structured thinking, analysis and first drafts. Use
automation for stable, repeatable workflows. Use ERP, TMS, WMS and
official portals as the controlled operational record. Use human
judgement for safety, compliance, customer commitments, commercial
approvals and exceptions.

**The standard is simple: every important action has a source, an owner,
a deadline, a control and evidence of completion.**
