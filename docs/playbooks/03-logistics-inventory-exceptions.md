# Playbook 3: Inventory and Delivery Exception Review

## Objective
Give planners a daily exception list with evidence and next actions.

## Workflow
1. Import stock, open purchase orders, demand, lead times and delivery scans.
2. Validate dates, SKU identifiers and units.
3. Calculate lead-time demand and stock cover.
4. Flag low-stock, late-inbound and unusual-demand records.
5. Ask AI to summarize the exception list.
6. Planner confirms action using supply policy and system of record.

## Prompt
> Review this synthetic daily supply exception table. For each exception, show SKU, location, on-hand quantity, open purchase quantity, expected receipt date, average demand and exception reason. Distinguish data facts from suggested follow-up. Do not create purchase orders or change inventory. Flag missing or inconsistent dates.

## Acceptance tests
- Units of measure align.
- Open orders are not double-counted.
- Cancelled orders are excluded correctly.
- Stock balances match source system.
- Planner approves all replenishment actions.
