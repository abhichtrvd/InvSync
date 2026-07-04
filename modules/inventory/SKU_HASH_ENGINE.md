# SKU / Batch Hash Coding Engine

## Purpose

Every SKU/batch code encodes enough context to be understood at a glance
across a multi-branch, multi-distributor network, while staying unique.

## Encoded Segments

| Segment | Example | Meaning |
|---|---|---|
| City code | `BLY` | Bareilly |
| Branch code | `B01` | Branch/warehouse number |
| Origin flag | `D` / `C` | Distributor-sourced vs Company-direct |
| Sequence | `00042` | Per-segment running number |

Example: `BLY-B01-D-00042`

## Validation Modes

- **Strict mode** (default): hash must be globally unique; any collision
  is rejected at creation time.
- **Flexible mode**: allows manual override with a warning, for tenants
  migrating from legacy numbering that doesn't fit the scheme.

Toggle lives at the admin/tenant level — one tenant's mode does not affect
another (multi-tenant isolation, see `MULTI_TENANT.md`).

## Admin-Level Code Management

Admins can:
- Reassign a city/branch code (does not retroactively change already-issued
  hashes — those are immutable once issued)
- View a collision log
- Bulk-import legacy codes and map them to the new scheme without
  regenerating hashes for existing stock

## Edge Cases

1. A branch is renamed — the branch *code* stays the same; only the
   display name changes, so historical hashes stay meaningful.
2. Two distributors in the same city, same branch code, different
   companies — origin flag plus a tenant-scoped namespace prevents
   collision (see multi-tenant isolation).
