---
name: spec-driven-dev
description: Pure, tool-agnostic Spec-Driven Development (SDD) lifecycle, WHAT-vs-HOW boundary, 10 official states, Quality Gates G1-G6, RBAC segregation, and T9/T11 reopen protocols.
---

# Skill: Spec-Driven Development (`spec-driven-dev`)

Apply pure **Spec-Anchored SDD** governed by `sdd/constitution.md`: the approved specification precedes and governs all executable code.

## 1. Core Invariants

1. **Specification Governs Code:** If code diverges from an approved `spec.md`, the code is defective and must be fixed to converge.
2. **No Unspecified Code:** Never write or modify executable code without Gate G1 (`[x] G1: Approved`) and Gate G2 verified.
3. **Absolute WHAT vs. HOW Separation:**
   - `spec.md` (**WHAT**): Problem intent, actors, `RF-xxx` (EARS), `RNF-xxx`, `CB-xxx`, `Out of Scope`, `CA-xxx` (`Covers: RF-xxx, CB-xxx`). Zero paths, classes, functions, schemas, libraries, or CLI flags.
   - `plan.md` (**HOW**): Modular architecture, typed contracts, ADRs with rejected alternatives, and unit-test strategy.
4. **KISS Rigor:** Apply the minimum specification and architectural complexity required to eliminate ambiguity.

## 2. Sequential 7-Stage Lifecycle & 10 States

`draft` -> `clarified` -> `planned` -> `tasked` -> `implementing` -> `implemented` -> `validated` -> `released`  
Terminal states: `superseded`, `cancelled`.

1. **Stage 1 (Constitution):** Maintain `sdd/constitution.md`, `AGENTS.md`, `sdd/INDEX.md`, and guardrails.
2. **Stage 2 (Specify -> `draft`):** Draft pure-WHAT `sdd/specs/SPEC-XXX-slug/spec.md` in EARS notation.
3. **Stage 3 (Clarify -> `clarified`, Gate G1):** Close all `AMB-NNN` items in `clarify.md`, patch `spec.md`, and obtain human Owner signature `[x] G1: Approved`.
4. **Stage 4 (Plan -> `planned`):** Author `plan.md` (HOW only) respecting domain isolation and KISS.
5. **Stage 5 (Tasks -> `tasked` -> `implementing`, Gate G2):** Break down `tasks.md` into acyclic 15-30 min tasks with 8 required fields and 100% `RF/CB -> CA -> T` coverage.
6. **Stage 6 (Implement -> `implemented`, Gate G3):** Execute one task per session via unit-test TDD with literal evidence.
7. **Stage 7 (Validate & Release -> `validated` -> `released`, Gates G4/G5/G6):** Independent read-only audit (`validation_report.md` = `CONVERGED`) -> Owner G4 -> `merge --no-ff` G5 -> Owner G6 annotated release tag.

## 3. Role Segregation & Controlled Reopens

- **Roles:** `sdd` (read-only orchestrator), `planner` (specs/plan/tasks only), `coder` (authorized code/tests/evidence only), `auditor` (read-only over code/tests; writes only `validation_report.md`), `documenter` (curated editable docs only).
- **Human Sovereignty:** Only the human Project Owner signs `G1`, `G4`, and `G6`.
- **`T9` (Technical Reopen: `validated` -> `implementing`):** Defect with unchanged requirements -> bump `MINOR` spec version, add corrective TDD tasks, re-run independent audit.
- **`T11` (Requirement Change -> `draft`):** Scope/business rule change after G1 -> halt coding immediately, revoke `[ ] G1: Approved`, reopen `clarify.md`, obtain new Owner G1 sign-off, and replan.
