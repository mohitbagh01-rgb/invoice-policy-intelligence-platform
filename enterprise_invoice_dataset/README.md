# Invoice Intelligence & Policy Compliance AI — Synthetic Enterprise Dataset

**Fictional company:** Aarohan Precision Components Private Limited  
**Release:** 1.0 | **Date:** 19-Dec-2026

## Contents
- `policies/`: five fictional internal policy PDFs.
- `vendor_data/`: 20-vendor JSON master and schema.
- `invoices/`: 15 synthetic invoice PDF test documents.
- `invoice_data/`: structured JSON corresponding to invoice fixtures.
- `approval_evidence/`: approval, pending, rejected and missing evidence examples.
- `evaluation/`: 30 scenario records and evaluation guide.
- `references/`: official legal/procurement source notes and applicability boundary.

## Core processing model
1. Ingest PDF and extract fields with provenance and confidence.
2. Normalize supplier and invoice identifiers.
3. Join vendor, PO, GRN/service entry and approval evidence.
4. Retrieve relevant policy clauses using RAG.
5. Apply deterministic Python validations for hard controls.
6. Produce findings, evidence references and human-review recommendation.
7. Generate a cited explanation; never let generated prose silently override a hard control.

## Critical safeguards
- Every company, supplier, address, GSTIN, PAN, invoice, PO, GRN and approval is fictional.
- GSTIN/PAN values are synthetic, non-verified placeholders. They are not guaranteed format-valid and must never be used for tax filings, vendor onboarding or payments.
- PDF invoices are test artifacts, not valid GST tax invoices.
- Approval thresholds and tolerances are fictional internal controls, not statutory rules.
- Public procurement manuals/GFR are reference material and are not automatically binding on private companies.
- The evaluation set is a starter benchmark; some cases intentionally reuse fixtures. Add a held-out test set before claiming production-grade accuracy.

## Initial rule catalogue (starter IDs)
- VEN-001: vendor must be Active, Approved and bank-verified for payment.
- AP-004: mandatory invoice fields and arithmetic validation.
- AP-005: duplicate invoice candidate detection.
- AP-006: tax/document exception routing.
- APR-002: amount-based approval matrix.
- APR-004: all mandatory approvers must have evidenced approval.
- PO-004: three-way matching.
- PO-005: configured tolerance handling.
- PAY-003: payment release gate.
- PAY-004: independent bank-detail change verification.

See each policy PDF for details. Map each rule to a versioned machine-readable rule registry before implementation.
