---
description: Stage 7 (Validate) - Run an independent read-only convergence and Git traceability audit, emitting validation_report.md.
agent: auditor
---

Load the `spec-driven-dev` and `git-sdd-workflow` skills.

Perform a strict read-only convergence audit for:

$ARGUMENTS

Required verification steps:

1. Confirm Gate G3 readiness (100% `- [x]` tasks with literal TDD evidence in `tasks.md`).
2. Execute `python -m pytest -v --strict-markers`, `python -m ruff check src tests tools main.py`, and `python -m mypy --strict src tests tools main.py` inside `.venv/`.
3. Audit constitutional compliance (`sdd/constitution.md`), pure domain isolation, portability, and read-only corpus integrity (`docs/es/sdd/`, `docs/es/git_workflow/`, `llama.cpp/`).
4. Audit Git traceability (Conventional Commits, RFC 822 trailers, no orphan code, clean tree invariance).
5. Write `sdd/specs/SPEC-XXX-slug/validation_report.md` with the full traceability matrix (`PASSED` / `FAILED`) and binary verdict (`CONVERGED` or `NOT CONVERGED`) for human Owner **Gate G4** decision.
