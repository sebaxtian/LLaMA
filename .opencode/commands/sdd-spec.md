---
description: Stage 2 (Specify) - Draft or update a pure-WHAT functional specification in formal EARS notation.
agent: planner
---

Load the `spec-driven-dev`, `ears-spec`, and `git-sdd-workflow` skills.

Read `sdd/constitution.md` and `sdd/INDEX.md`. Draft or update `sdd/specs/SPEC-XXX-slug/spec.md` (status: `draft`, version: `0.1.0`) for the requested increment:

$ARGUMENTS

Enforce strictly:

- Pure WHAT (problem domain only): zero file paths, classes, libraries, schemas, or CLI flags.
- 100% of `RF-xxx` in deterministic EARS syntax; zero banned ambiguous terms.
- Include explicit `Out of Scope`, `RNF-xxx`, `CB-xxx`, and `CA-xxx` closed with `Covers: RF-xxx, CB-xxx`.
- Register the increment in `sdd/INDEX.md` and declare its dedicated branch (`feat|fix|refactor/SPEC-XXX-slug`).
- Do NOT write `plan.md`, `tasks.md`, or any code.
