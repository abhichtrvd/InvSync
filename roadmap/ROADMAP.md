# Roadmap

## Phase 0 — Environment (not yet started as of this writing)
- [ ] WSL2 + Ubuntu 24.04 set up
- [ ] ERPNext v16 + Frappe v16 bench running locally
- [ ] `invsync` custom app scaffolded (empty, but installed)
- [ ] OpenClaw connected to Claude API successfully

## Phase 1 — Foundation Master Data
- [ ] Company, Branch, Warehouse setup in ERPNext
- [ ] `Invsync Item` custom fields (potency, packing_size, medicine_type)
- [ ] SKU hash engine implemented (`modules/inventory/SKU_HASH_ENGINE.md`)
- [ ] Batch DocType + expiry tracking

## Phase 2 — Purchase Core
- [ ] PO → GRN → PI flow
- [ ] E-Way Bill trigger integration (NIC API)
- [ ] Purchase Decision Log DocType (empty log, no AI yet)

## Phase 3 — Control Tower v1 (Manual mode only)
- [ ] Supplier-switch suggestion popup on PI creation
- [ ] Target-proximity alert

## Phase 4+ — see docs/004_MODULES_OVERVIEW.md for full scope
Sales, CRM, Finance intelligence, DICE Engine, AI Inspector, Marketplace —
sequence these once Phase 1–3 are stable in production.
