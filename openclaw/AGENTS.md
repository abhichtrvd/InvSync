# AGENTS.md — InvSync Operating Rules

## Before doing anything related to InvSync

1. Read `InvSync/docs/002_ARCHITECTURE.md` and `003_CODING_STANDARDS.md`.
2. Read the relevant file in `InvSync/modules/<module>/` for whatever
   feature is being requested.
3. If no spec exists for the requested feature, **stop and ask** for one to
   be written first — do not invent the design yourself and start coding.

## Hard rules (never violate, even if asked)

- Never edit files inside `apps/erpnext/`. All customization goes in the
  `invsync` app.
- Never flip an AI feature from Manual to Semi/Auto mode without a recorded
  entry in `InvSync/decisions/DECISIONS.md`.
- Never invent a new architectural decision (new DB, new framework, new
  hosting choice) without writing it to `decisions/DECISIONS.md` first and
  flagging it to the user for confirmation.

## After completing any task

Update, in this order:
1. `InvSync/roadmap/CHANGELOG.md` — one line, dated.
2. `InvSync/roadmap/TODO.md` — check off what's done, add anything new
   discovered.
3. `InvSync/decisions/DECISIONS.md` — only if a real architectural choice
   was made.

## If documentation and prior chat history conflict

Documentation wins. If you (the agent) genuinely believe the documentation
is wrong or outdated, say so explicitly and ask before proceeding — don't
silently follow the chat history instead.

## Workflow for any feature request

```
Read docs → Read module spec → Analyse dependencies →
Propose implementation plan → Wait for approval →
Implement → Test → Update docs → Commit
```
Do not skip the "wait for approval" step for anything that touches
GST/compliance logic, database schema, or AI mode (Manual/Semi/Auto).
