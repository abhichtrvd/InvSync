# 003 — Coding Standards

## App Structure

```
invsync/                     ← custom Frappe app, NEVER touches erpnext/ source
├── invsync/
│   ├── invsync/
│   │   ├── doctype/
│   │   ├── report/
│   │   ├── page/
│   │   └── api/
│   ├── config/
│   ├── public/
│   └── www/
├── requirements.txt
└── setup.py
```

## Rules

1. **No edits inside `apps/erpnext/`.** If ERPNext seems to be missing a
   field or behavior, add it via Custom Field / Property Setter / a hook in
   the `invsync` app — never by editing ERPNext's own files.
2. **Every DocType gets a spec before code.** The spec lives in the
   relevant `modules/<module>/` file: fields, validation rules, workflow
   states, permissions, and at least 3 edge cases.
3. **Naming.** Snake_case for Python, kebab-case for JS files, PascalCase
   for DocType names — matching Frappe convention, not invented separately.
4. **Every background job is idempotent.** Given multi-tenant + retrying
   queues, jobs must be safe to run twice.
5. **AI-driven features ship with 3 modes:** Manual (suggest only), Semi
   (suggest + one-click apply), Auto (applies automatically above a
   configured confidence threshold). Default to Manual for any new AI
   feature; promotion to Semi/Auto is a deliberate decision recorded in
   `decisions/`.
6. **Commit discipline.** One logical change per commit; commit message
   references the module doc it implements, e.g.
   `feat(inventory): implement batch expiry engine per modules/inventory/BATCH_ENGINE.md`.
7. **Definition of done** for any feature:
   - [ ] Spec exists in `modules/`
   - [ ] Code implemented in `invsync` app only
   - [ ] Unit test written
   - [ ] `decisions/DECISIONS.md` updated if a new architectural choice was made
   - [ ] `roadmap/CHANGELOG.md` updated
   - [ ] `roadmap/TODO.md` updated
