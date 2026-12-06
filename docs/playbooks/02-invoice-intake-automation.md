# Playbook 2: Invoice Intake and Exception Routing

## Objective
Extract invoice information and route exceptions for review; do not automate payment approval.

## Reference design
```mermaid
flowchart TD
 A[Invoice arrives] --> B[Save original]
 B --> C[AI Builder or approved document extraction]
 C --> D[Validate vendor and invoice fields]
 D --> E[Duplicate check]
 E --> F[PO / receipt matching]
 F --> G{All checks pass?}
 G -->|No| H[AP exception queue]
 G -->|Yes| I[Approval workflow]
 I --> J[Authorized posting]
 H --> K[Reviewer resolution]
 K --> I
```

## Minimum fields
Vendor, invoice ID, invoice date, due date, currency, net amount, tax, gross amount, purchase order and source document location.

## Controls
- Duplicate invoice detection.
- Vendor master validation.
- Arithmetic checks.
- Purchase order and goods receipt match.
- Confidence threshold and manual review.
- Segregation of duties.
- Audit log and original file retention.

## Test cases
1. Clear invoice with matching PO.
2. Duplicate invoice number.
3. Invoice total does not equal line total plus tax.
4. Unknown vendor.
5. Low-quality scan.
6. Currency mismatch.
7. Missing purchase order.
8. Multiple invoices in one PDF.

Microsoft's AI Builder documentation describes prebuilt invoice extraction in Power Automate; confirm licensing, supported file/language constraints and current service configuration before deployment.
