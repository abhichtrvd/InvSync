# MEMORY.md — Permanent Facts (do not re-derive these, they are settled)

- ERP base: ERPNext v16 (v17 rejected)
- Framework: Frappe v16, MariaDB, Redis
- Dev env: Windows 11 + WSL2 + Ubuntu 24.04 LTS
- Site: invsync.local
- Repo path: D:\Projects\InvSync
- Rule: never modify ERPNext core; all logic in the `invsync` custom app
- Build order: ERPNext master data model first, InvSync intelligence layer
  second — no reworking step one
- AI tooling: Claude API + OpenClaw (Codex/Cursor/Aider retired)
- AI feature rollout policy: Manual mode by default; Semi/Auto requires a
  recorded decision in `InvSync/decisions/DECISIONS.md`

For anything not listed here, check `InvSync/docs/` and
`InvSync/decisions/DECISIONS.md` — this file is intentionally short and
only holds facts unlikely to ever change.
