# 004 — Modules Overview (Canonical Scope, 40+ modules across 5 layers)

This is the map. Full specs live in `modules/<name>/`. Only Inventory and
Purchase are fully written out in v1.0 — use them as the template for
writing the rest.

## Layer 1 — Core ERP
- Inventory *(spec'd — see `modules/inventory/`)*
- Purchase *(spec'd — see `modules/purchase/`)*
- Sales
- Accounting / GST

## Layer 2 — InvSync Intelligence
- Target / bonus tracking
- Batch & SKU intelligence
- **DICE Engine** — decision/intelligence/control/execution engine that
  drives real-time recommendations
- **AI Inspector Engine** — self-diagnosing, LLM-connected system with
  auto-fix suggestions and WhatsApp alerts
- **Control Tower UI** — real-time decision popups during Purchase Invoice
  creation: supplier-switch recommendations, target-proximity alerts,
  Manual/Semi/Auto control modes
- AI daily gap prediction

## Layer 3 — Compliance & Operations
- GST & E-Way Bill engine (auto-trigger above ₹50,000, NIC API)
- Logistics & Dispatch
- Payment & Receivable Engine (credit cycles, cash flow prediction,
  high-risk customer detection)
- CRM & Party Intelligence
- RBAC / Audit Logs
- Document Management (OCR/AI)
- Data Backup
- Performance & Scalability (multi-tenant background jobs)
- Advanced Notifications (UI / email / WhatsApp)
- Search & Discovery (symptom-based, for the 1goli integration)
- Data Import/Export
- API & Ecosystem Layer

## Layer 4 — Advanced / Future
- Marketplace Engine
- AI Learning Engine (self-learning procurement brain)

## Layer 5 — Platform Concerns (cross-cutting)
- SKU/batch hash coding: encodes city + branch + distributor/company-direct
  flags; strict-vs-flexible validation toggle; admin-level code management
- Multi-tenant SaaS layer: tenant data isolation, suspend/block controls,
  subscription/billing, per-feature manual/semi/auto toggles
- Inter-dealer billing: auto-mapping entries on import; central medicine
  naming approval flow

## How to add a new module spec

Copy `modules/purchase/PURCHASE.md`'s structure:
Purpose → Business Flow → DocTypes → Workflow states → Roles/Permissions →
Reports → API → Validation Rules → Edge Cases → Acceptance Criteria.
