---
description: Project rules for ESPVIND — SPEC.md is the read-only source of truth; propose partial updates instead of editing it directly.
---

# ESPVIND Workspace Rules

## `SPEC.md` Is the Single Source of Truth (Read-Only by Default)

- **Never edit `SPEC.md` automatically.** Treat `SPEC.md` as read-only unless the user explicitly instructs you to apply a specific change to it.
- **Propose partial updates instead:** Whenever technical changes, new decisions, clarifications, or typos warrant updating `SPEC.md`, present concise, targeted update suggestions (exact line references, snippets, or diffs) in your response so the user can review and apply them deliberately.
- **Derive all other files from `SPEC.md`:** When creating or updating `README.md`, `CONTRIBUTING.md`, `hardware/`, `esphome/`, `cad/`, or `docs/`, align all hardware specifications, part numbers, and architectural details strictly with the current `SPEC.md`.
- **Never overwrite or guess verified part numbers from memory:** Keep manufacturer part numbers, model identifiers, and certifications (such as IKEA STARKVIND filter part numbers) verbatim as defined in `SPEC.md`. If a specification seems missing, outdated, or inconsistent, flag it to the user instead of silently substituting values from memory.
