# Vendor Master Schema

`vendors[]` is the canonical supplier master record.

- `vendor_id`: stable internal key (string).
- `legal_business_name`, `trade_name`, `business_address`: synthetic identity fields.
- `gstin`, `pan`: fabricated values; never valid for tax use. Status fields explicitly mark them non-verified.
- `vendor_category`, `approved_procurement_categories`: category controls.
- `risk_classification`: Low, Medium, High.
- `onboarding_status`: Approved or Pending.
- `operational_status`: Active, Pending, Suspended, Inactive.
- `bank_verification_status`: Verified, Not_Verified, Changed_Pending_Verification.
- `payment_terms`, `registration_date`, `last_verification_date`: commercial and lifecycle metadata.

Payment gate: Active + Approved + Verified bank + category match. A risk label alone does not authorize payment.
