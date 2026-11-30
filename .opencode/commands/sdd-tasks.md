---
description: Stage 5 (Tasks) - Decompose plan.md into an acyclic atomic task graph (15-30 min) with 100% RF/CB -> CA -> T coverage for Gate G2.
agent: planner
---

Load the `spec-driven-dev` skill.

Verify `sdd/specs/SPEC-XXX-slug/plan.md` exists and Gate G1 is approved. Draft `sdd/specs/SPEC-XXX-slug/tasks.md` for:

$ARGUMENTS

Enforce strictly:

- Acyclic dependency ordering: base contracts/models -> pure domain logic -> I/O adapters -> CLI entrypoints.
- Each atomic task (`T-xxx`, 15-30 min) MUST include all 8 fields: ID & Title, Dependencies, Covered Requirements (`RF-xxx`, `CB-xxx`), Acceptance Criteria (`CA-xxx`), Authorized Files, Estimate, Automated Verification Command (`.venv`), and reserved Closure Evidence block.
- Produce a deterministic bidirectional coverage check proving 100% `RF/CB -> CA -> T` coverage to pass **Gate G2**.
- Transition status to `tasked` in `sdd/INDEX.md`. Do NOT write code or tests.
