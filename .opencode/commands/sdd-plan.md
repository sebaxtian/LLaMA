---
description: Stage 4 (Plan) - Design the KISS technical architecture, contracts, ADRs, and unit-test strategy after Gate G1 approval.
agent: planner
---

Load the `spec-driven-dev` and `git-sdd-workflow` skills.

Verify **Gate G1 hard precondition**: confirm `sdd/specs/SPEC-XXX-slug/spec.md` contains human-approved `[x] G1: Approved` and `clarify.md` has zero open items. If Gate G1 is not approved, STOP immediately.

Draft `sdd/specs/SPEC-XXX-slug/plan.md` for:

$ARGUMENTS

Required sections:

1. Module layout and pure-core isolation boundaries (`src/core/` vs. I/O adapters and `src/models/`).
2. Typed contracts (`typing.Protocol` / `abc.ABC`), data structures, and error contracts.
3. Architectural decisions (`ADR-xxx`) with explicit rejected alternatives (aligned with `docs/es/arquitectura/ADRS.md` and KISS).
4. Unit-test strategy (`tests/core/`, `tests/models/`) using in-memory test doubles.
5. Engineering coverage matrix mapping every `RF-xxx`, `RNF-xxx`, and `CB-xxx` to technical components.

Transition status to `planned` in `sdd/INDEX.md`. Do NOT write source code or tests.
