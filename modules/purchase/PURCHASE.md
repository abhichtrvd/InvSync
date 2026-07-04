# Module: Purchase

## Purpose

Handle procurement from suppliers/distributors, and surface real-time
decision support (via Control Tower) at the moment a Purchase Invoice is
being created — this is the primary hook point for InvSync's intelligence
layer.

## Business Flow

1. Purchase Order raised (manually or via AI gap-prediction suggestion).
2. Goods received → GRN created → Inventory module updates batches.
3. Purchase Invoice created — **Control Tower intercepts here**:
   - checks target/bonus proximity for this supplier
   - checks if a cheaper/faster alternate supplier exists for this SKU
   - flags if this purchase would push a batch toward near-expiry risk
     given current sales velocity
4. GST validation runs; if invoice value crosses ₹50,000, E-Way Bill
   generation is triggered automatically via NIC API integration.
5. Invoice posts to ERPNext for the compliance/accounting record.

## DocTypes

### `Invsync Purchase Decision Log`
Records every Control Tower popup shown during PI creation, whether it was
accepted/dismissed, and by whom — this is the training data for the future
AI Learning Engine.

| Field | Type |
|---|---|
| purchase_invoice | Link |
| suggestion_type | Select (supplier_switch / target_alert / expiry_risk) |
| shown_to | Link → User |
| action_taken | Select (accepted / dismissed / ignored) |
| timestamp | Datetime |

## Control Tower Modes

- **Manual** — popup shown, no auto-action, user decides.
- **Semi** — popup shown with a one-click "Apply" button (e.g. swap
  supplier automatically if clicked).
- **Auto** — action applied automatically once confidence/target thresholds
  are met, with an audit entry logged and a WhatsApp notification sent.

Default for a new tenant/feature: **Manual**. Promotion to Semi/Auto is a
recorded decision (see `decisions/DECISIONS.md`), not a silent config flip.

## GST / E-Way Bill Trigger

- Auto-trigger threshold: invoice value > ₹50,000 (per current GST rule —
  confirm against current government threshold before go-live, rules can
  change).
- Calls NIC E-Way Bill API; failure to generate blocks invoice submission
  with a clear error, never a silent skip.

## Edge Cases

1. Supplier-switch suggestion must never fire mid-transaction if the user
   has already selected "final" on the current supplier line — only offer
   it before finalization.
2. E-Way Bill trigger should sum multiple invoices to the same consignee on
   the same day if that's what the current GST rule requires — verify this
   against current rules, don't assume invoice-level threshold is always
   correct.
3. If NIC API is down, invoice should queue for retry rather than blocking
   the whole purchase workflow indefinitely.

## Acceptance Criteria (Phase 1)

- [ ] PO → GRN → PI flow works end-to-end against ERPNext v16
- [ ] Control Tower shows at least the supplier-switch suggestion in Manual
      mode
- [ ] E-Way Bill triggers correctly at the configured threshold in a test
      environment
- [ ] Purchase Decision Log records every suggestion shown, regardless of
      user action
