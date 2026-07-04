# 002 — System Architecture

## Confirmed Stack

| Layer | Choice | Notes |
|---|---|---|
| OS | Windows 11 + WSL2 + Ubuntu 24.04 LTS | dev environment |
| ERP core | ERPNext **v16** | v17 was evaluated and rejected; v16 is final |
| Framework | Frappe v16 | |
| DB | MariaDB | |
| Cache/Queue | Redis | |
| Runtime | Node.js 20 LTS, Python 3.12 | |
| Site name | `invsync.local` | local dev site |
| Repo path | `D:\Projects\InvSync` | |
| AI dev tooling | Claude API + OpenClaw | superseded Codex/Cursor/Aider |

## The Two-Layer Model

```
┌─────────────────────────────┐
│  User / App / Dashboard     │
└──────────────┬───────────────┘
               ▼
┌─────────────────────────────┐
│   InvSync (control layer)   │  ← inventory truth, pricing, AI, UI
│  - Control Tower UI          │
│  - DICE Engine                │
│  - AI Inspector Engine        │
└──────────────┬───────────────┘
               ▼
┌─────────────────────────────┐
│  Integration Layer           │  ← sync, mapping, webhooks
└──────────────┬───────────────┘
               ▼
┌─────────────────────────────┐
│   ERPNext (execution layer)  │  ← GST, accounting, ledgers, statutory
└─────────────────────────────┘
```

## The Hard Rule

**ERPNext core is never modified.** All customization — new DocTypes,
fields, business logic, dashboards — lives inside a separate Frappe app
called `invsync`. This means:

- ERPNext upgrades stay low-risk.
- Anything InvSync-specific can be inspected/removed without touching the
  compliance layer.
- Master data model (Potency, Packing Size, Medicine Type, Batch, etc.) is
  added via custom fields/DocTypes in the `invsync` app, modeled loosely on
  SAP S/4HANA-style Master Data Management, reverse-engineered in part from
  MargBooks' field conventions.

## Build Order (confirmed decision)

1. Build ERPNext v16 first as a standalone, enterprise-grade system with
   the full master data model in place.
2. Layer InvSync's intelligence features (Control Tower, DICE, AI
   Inspector) on top **without reworking step 1.**

This ordering was chosen specifically so intelligence features never force
a redesign of the compliance layer underneath them.

## Where Diagrams Live

Use Mermaid fenced code blocks directly inside `database/` and
`workflows/` docs so they render on GitHub without extra tooling.
