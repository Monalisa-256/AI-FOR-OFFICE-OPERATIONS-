# Playbook 1: Finance Month-End Close Support

## Objective
Reduce preparation and follow-up effort while preserving reconciliation, review and approval controls.

## Example workflow
1. Export approved ledger balances.
2. Validate period, currency, account mapping and completeness.
3. Use Excel to calculate movements and compare with prior periods.
4. Use an approved assistant to draft variance commentary.
5. Assign unexplained variances to account owners.
6. Reconcile the final report to the ledger.
7. Obtain finance manager approval.

## Prompt
> You are assisting the month-end reporting team. Review the attached synthetic trial balance and prior-period comparison. Identify material movements using the threshold of 10% and an absolute amount above 1,000. Show calculation, account code and direction. Do not infer causes. Produce an exception register and draft commentary with `[OWNER INPUT REQUIRED]` wherever an explanation is missing.

## Acceptance tests
- Totals reconcile to source.
- Sign conventions are correct.
- All material variances are included.
- No unsupported explanations appear.
- Reviewer can trace each statement to source data.
