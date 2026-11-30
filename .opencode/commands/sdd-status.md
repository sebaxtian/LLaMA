---
description: Diagnose current SDD lifecycle stage, active specifications, Git branch state, and blocking Quality Gates (G1-G6).
agent: sdd
---

Load the `spec-driven-dev` and `git-sdd-workflow` skills.

Inspect `sdd/constitution.md`, `sdd/INDEX.md`, active folders under `sdd/specs/`, and current Git status/branch (read-only).

Report concisely:

1. Active SDD stage (1-7) and specification states.
2. Current Git branch and working-tree hygiene.
3. Quality Gate status (`G1-G6`) and any active blockers.
4. Exact next recommended command or Owner approval required.

Target context (optional): $ARGUMENTS
