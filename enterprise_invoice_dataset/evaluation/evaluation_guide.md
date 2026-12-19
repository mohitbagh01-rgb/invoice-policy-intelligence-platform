# Evaluation Guide

## Evaluation objectives
1. Extraction accuracy: compare extracted invoice fields to the structured ground truth.
2. Retrieval quality: verify that retrieved policy passages support the cited rule.
3. Deterministic compliance: test Python rule outputs independently of LLM prose.
4. Evidence integrity: distinguish missing, pending, rejected and approved evidence.
5. Human review: measure appropriate escalation for ambiguity and conflicting evidence.

## Required metrics
- Field-level exact match and normalized numeric error for extraction.
- Precision/recall/F1 for exception detection.
- Duplicate detection precision/recall.
- Rule citation coverage and citation entailment review.
- False-pass rate (critical metric): invalid cases incorrectly marked compliant.
- Human-review recall on ambiguous cases.

## Expected pipeline contract
`document -> extracted JSON -> vendor/PO/GRN/approval joins -> deterministic rules -> findings -> human-review recommendation -> cited explanation`.

Do not allow an LLM to override deterministic hard holds. Store model confidence and source page/region for extracted fields. Missing evidence is not rejection. Similarity match is not proof of duplicate or fraud.

## Dataset caveats
The current 30 scenarios reuse 15 invoice fixtures to create multiple evaluation dimensions. Expand with independently authored unseen invoices before reporting benchmark performance. GSTIN/PAN and buyer identifiers are fabricated and not validated. Synthetic invoices are not tax-valid.
