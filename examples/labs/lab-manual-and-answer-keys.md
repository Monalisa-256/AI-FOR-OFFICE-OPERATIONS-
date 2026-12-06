# Practical Labs and Answer-Key Guidance

All datasets are fictional. Learners should show calculations and assumptions rather than trusting a generated answer.

## Lab 1 — Finance budget variance
**Input:** `examples/datasets/finance-budget.csv`.  
**Task:** calculate variance = actual − budget; variance % = variance / budget. Identify overspend and underspend.  
**Expected:** Operations +4,000 (+8%); Sales −3,000 (−10%); Administration +2,500 (+12.5%).  
**Discussion:** the data does not explain causes. Ask account owners for evidence; do not make up reasons.

## Lab 2 — Logistics lead-time demand
**Input:** `examples/datasets/logistics-inventory.csv`.  
**Task:** lead-time demand = average weekly demand × lead time. Compare on-hand.  
**Expected:** A100 80 (on-hand 120); B200 70 (on-hand 50); C300 100 (on-hand 300). B200 is below simple lead-time demand.  
**Discussion:** do not calculate order quantity without safety stock, open orders, MOQ, review cycle, variability and service policy.

## Lab 3 — Procurement quotation comparison
**Input:** `examples/datasets/procurement-quotes.csv`.  
**Task:** total = unit price × quantity. Compare delivery, warranty and payment terms.  
**Expected:** North 12,000; Central 11,500; South 12,200.  
**Discussion:** lowest price is not automatically best value; no weighting/mandatory criteria were supplied.

## Lab 4 — Marketing campaign metrics
**Input:** `examples/datasets/marketing-campaigns.csv`.  
**Task:** cost per lead = spend/leads; conversion rate = conversions/leads.  
**Expected:** Alpha 10 and 10%; Beta 12.50 and 15%; Gamma 10 and 6%.  
**Discussion:** profitability requires revenue, margin, attribution and lifetime value evidence.

## Lab 5 — Project progress
**Input:** `examples/datasets/project-status.csv`.  
**Task:** gap = actual percent − planned percent. Identify negative gaps.  
**Expected:** Design −20 percentage points; Build −15; Requirements 0; Testing 0.  
**Discussion:** progress gaps alone do not reveal critical-path impact or forecast completion.

## Lab 6 — RAG policy version conflict
Create two fake return policies with different effective dates. Add metadata for version and status. Ask a policy question and prove that the expired version is excluded. Include one question not answered by either document; system should abstain.

## Lab 7 — MCP read-only tool
Design a `get_order_status(order_id)` tool. Require authenticated identity, order-level authorization, strict input schema, output minimization, trace logging and timeout handling. Add adversarial text in an order note; it must not alter tool access.

## Lab 8 — Agent approval boundary
Create an agent that drafts a purchase requisition but cannot approve or submit it. Test duplicate retries, changed supplier, amount threshold, missing budget and malicious instructions. Require buyer approval before the ERP transaction.

## Lab 9 — Model comparison
Run the same classification task through two model candidates. Score precision, recall, F1, abstention and severe-error rate. Include inference cost and end-to-end human review effort. Recommend based on the intended use case.

## Lab 10 — Executive briefing
Combine the five CSV datasets into an executive summary. Check units, periods and definitions. Learners must flag that the datasets are not necessarily from the same period or organization and cannot safely be combined as if they were.
