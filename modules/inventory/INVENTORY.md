# Module: Inventory

## Purpose

Own the single truth for stock across all warehouses/branches, at the
batch/SKU level, with enough metadata (potency, packing size, medicine
type) to serve a homeopathic wholesale business, and enough structure to
generalize later.

## Business Flow

1. Item is created in InvSync with core attributes (see DocTypes below).
2. SKU/batch hash code is generated (see `SKU_HASH_ENGINE.md`).
3. Stock enters via GRN (from Purchase module) or Stock Reconciliation.
4. Every movement (sale, transfer, return, adjustment) updates the InvSync
   stock ledger, which mirrors into ERPNext's Stock Ledger Entry via the
   integration layer — ERPNext remains the compliance record.
5. Control Tower surfaces low-stock / expiry-risk / gap-prediction alerts
   in real time.

## DocTypes (custom, in `invsync` app)

### `Invsync Item` (extends ERPNext Item via Custom Fields, not core edit)
| Field | Type | Notes |
|---|---|---|
| potency | Select | e.g. 30C, 200C, 1M — homeopathy-specific |
| packing_size | Data | e.g. 30ml, 100ml |
| medicine_type | Select | Dilution / Mother Tincture / Bio-chemic / Patented |
| sku_hash | Data, unique | generated, see hash engine spec |

### `Invsync Batch`
| Field | Type | Notes |
|---|---|---|
| batch_id | Data, PK | |
| item | Link → Item | |
| expiry_date | Date | required |
| manufacture_date | Date | |
| quantity | Float | live balance |
| warehouse | Link → Warehouse | |

## Roles & Permissions

- `Inventory Manager` — full CRUD on items/batches
- `Warehouse Staff` — stock movement only, no item master edits
- `Viewer` — read-only, used for distributor-facing dashboards

## Reports

- Batch expiry aging report (30/60/90 day buckets)
- Stock valuation by warehouse
- Dead stock report (no movement in N days, N configurable)

## Validation Rules

1. A batch cannot go negative — block the transaction, don't silently clamp.
2. Expiry date must be after manufacture date.
3. SKU hash must be unique per (city, branch, distributor-flag) combination
   unless strict-mode is turned off for that tenant.

## Edge Cases

1. Same medicine, same potency, different manufacturer batch arriving same
   day — must NOT auto-merge batches; keep separate for expiry tracking.
2. Stock transfer between two branches of the same company should not
   trigger inter-dealer billing (that only applies across distributor
   boundaries — see Sales module).
3. Reconciliation adjustments must be logged with a reason code, never a
   silent quantity overwrite.

## Acceptance Criteria (Phase 1)

- [ ] Can create item with all four custom fields
- [ ] Can receive stock into a batch via GRN
- [ ] Expiry aging report returns correct buckets against test data
- [ ] Negative-stock block is enforced at the database transaction level,
      not just UI validation
