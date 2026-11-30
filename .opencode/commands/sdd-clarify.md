---
description: Stage 3 (Clarify) - Audit a draft spec for ambiguities, apply traceable patches, and prepare Gate G1 for Owner sign-off.
agent: planner
---

Load the `spec-driven-dev` and `ears-spec` skills.

Perform a Zero-Assumption static audit of the target specification:

$ARGUMENTS

Required deliverables:

1. Create or update `sdd/specs/SPEC-XXX-slug/clarify.md` listing every ambiguity (`AMB-NNN`), missing failure path (`IF ... THEN`), boundary condition, or constitutional gap.
2. Present objective, numbered clarification questions to the Project Owner if unknowns remain.
3. Apply approved resolutions as traceable patches to `spec.md`, updating `RF-xxx`, `CB-xxx`, and `CA-xxx` (`Covers:`) accordingly.
4. When all items in `clarify.md` are checked `- [x]`, transition status to `clarified` and request explicit human Owner signature `[x] G1: Approved`. Never self-approve Gate G1.
