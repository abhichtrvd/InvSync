# Architecture Decision Records

Append-only. Never delete an old decision — if it's superseded, add a new
entry that says so and link back.

---

### Decision #1 — ERP Base
**Choice:** ERPNext v16
**Status:** Confirmed
**Note:** v17 was evaluated and explicitly rejected in favor of v16.

### Decision #2 — Core Modification Policy
**Choice:** Never modify ERPNext core.
**Status:** Confirmed, non-negotiable.

### Decision #3 — Customization Location
**Choice:** All customizations live inside a separate `invsync` Frappe app.
**Status:** Confirmed.

### Decision #4 — Database
**Choice:** MariaDB
**Status:** Confirmed (comes with Frappe/ERPNext by default).

### Decision #5 — Backend
**Choice:** Python / Frappe
**Status:** Confirmed.

### Decision #6 — AI Dev Tooling
**Choice:** Claude API + OpenClaw
**Status:** Confirmed. Supersedes earlier Codex/Cursor/Aider-based workflow
from the ChatGPT era.

### Decision #7 — Build Order
**Choice:** Build ERPNext v16 standalone with full master data model first;
add InvSync intelligence layer second, without reworking step one.
**Status:** Confirmed.

### Decision #8 — AI Feature Rollout
**Choice:** Every AI-driven feature ships in Manual mode by default;
promotion to Semi/Auto requires a recorded decision here, not a silent
config change.
**Status:** Confirmed, standing policy.

---

## Template for new entries

```
### Decision #N — <short title>
**Choice:** <what was decided>
**Status:** Confirmed / Proposed / Superseded by #M
**Context:** <why, 1-3 sentences>
```
