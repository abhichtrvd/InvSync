# InvSync — Master Documentation Repository

This repository is the **single source of truth** for the InvSync ERP project.
Every AI tool (ChatGPT, OpenClaw, Claude, Cursor) and every human developer
should read `docs/` and `modules/` before writing any code or making any
architectural decision.

## Golden Rule

> If documentation exists, documentation wins.
> If documentation conflicts with a chat conversation, documentation wins.
> If documentation is missing, ask before implementing — don't guess.

## Repo Map

| Folder | Purpose |
|---|---|
| `docs/` | Vision, architecture, coding standards, roadmap |
| `modules/` | One folder per business module (inventory, purchase, sales…) |
| `database/` | Schema notes, ER diagrams (Mermaid) |
| `api/` | REST API specs |
| `workflows/` | Business process flows |
| `ui/` | Screen/UX notes |
| `testing/` | Test plans |
| `deployment/` | Setup and deploy instructions |
| `decisions/` | Architecture Decision Records (ADRs) — append-only |
| `roadmap/` | Phase plan |
| `prompts/` | Reusable prompt templates for AI tools |
| `openclaw/` | Files to copy into your OpenClaw workspace |

## Status

This is **Version 1.0 — Foundation**. It contains the confirmed architecture,
standards, and two fully specified modules (Inventory, Purchase) as a
template for how every other module should be written. Nothing here is a
placeholder — everything reflects real decisions made for InvSync so far.
Expand module-by-module as you build.

## How to use this with OpenClaw

1. Extract this whole folder into your OpenClaw workspace, e.g.
   `D:\Projects\InvSync\` (matches the path already decided for the repo).
2. Copy the contents of `openclaw/` into your OpenClaw workspace root
   (merge with existing `AGENTS.md`, `USER.md`, etc. — don't just overwrite
   blindly if you've already customized those).
3. Tell OpenClaw once, in plain language:
   > "Before doing anything related to InvSync, always read the files in
   > `InvSync/docs/` and the relevant file in `InvSync/modules/`. Treat them
   > as authoritative. Update `decisions/` and `roadmap/TODO.md` after
   > completing work."
4. From then on, give feature-level instructions ("Implement Batch
   Management per modules/inventory/BATCH_ENGINE.md") instead of re-explaining
   context every time.
