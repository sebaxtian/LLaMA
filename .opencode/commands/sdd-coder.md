---
description: Stage 6 (Implement) - Execute a single approved atomic task (T-xxx) using strict unit-test TDD inside .venv.
agent: coder
---

Load the `tdd-unit-coder` and `git-sdd-workflow` skills.

Target specification and single atomic task (`SPEC-XXX` / `T-xxx`):

$ARGUMENTS

Execute strictly:

1. Verify Gate G1 (`[x] G1: Approved`), Gate G2 coverage, increment branch, and satisfied task dependencies.
2. Process ONLY the specified single atomic task `T-xxx` within its `Authorized Files`.
3. Follow Red -> Green -> Refactor unit-test TDD inside `.venv/`, running `pytest`, `ruff`, and `mypy --strict` to `exit code 0`.
4. Record literal terminal output in `Closure Evidence` of `tasks.md` and mark `- [x]`.
5. Output the exact atomic Conventional Commit message(s) with required RFC 822 trailers (`Spec-ID`, `Task-ID`, `Requirement-Ref`). Stop after closing this single task.
