---
name: tdd-unit-coder
description: Strict atomic unit-test TDD protocol (Red-Green-Refactor) inside root .venv, enforcing pure core isolation, minimal code, static checks, and literal closure evidence.
---

# Skill: Atomic Unit-Test TDD Coding (`tdd-unit-coder`)

Use this skill during Stage 6 (`Implement`) when executing an approved atomic task (`T-xxx`).

## 1. Pre-Flight Checklist

1. Confirm Gate G1 (`[x] G1: Approved`) and Gate G2 (`RF/CB -> CA -> T` = 100%).
2. Confirm all dependency tasks of `T-xxx` are already marked `- [x]`.
3. Restrict edits strictly to `Authorized Files` for `T-xxx` and its `Closure Evidence` block in `tasks.md`.
4. Execute ALL Python tools strictly inside the repository root `.venv/`.

## 2. Strict Red-Green-Refactor Loop

### Phase 1: Red (Test-First)

- Write or update focused unit test(s) under `tests/core/` or `tests/models/` mapping directly to `CA-xxx` and `CB-xxx`.
- Isolate external I/O, filesystem, and subprocess boundaries using lightweight in-memory test doubles (_fakes_/_stubs_).
- Run `python -m pytest -v --strict-markers` and confirm the new test **fails deterministically** (`exit code != 0`) due to missing behavior.
- If the test passes before writing production code, STOP: either the test is tautological or code already exists outside the spec.

### Phase 2: Green (Minimal Implementation)

- Write only the minimum strictly typed OOP code inside `Authorized Files` required to satisfy the failing test(s).
- Preserve pure domain isolation in `src/core/` (zero filesystem I/O, zero `subprocess`, zero OS-specific hardcoding).
- Do NOT implement future tasks or speculative abstractions.
- Run `python -m pytest -v --strict-markers` and confirm `exit code 0`.

### Phase 3: Refactor & Quality Gates

- Simplify design (KISS, low coupling, high cohesion) without altering tested behavior.
- Verify all three canonical commands exit with `0` inside `.venv/`:
  - `python -m pytest -v --strict-markers`
  - `python -m ruff check src tests tools main.py`
  - `python -m mypy --strict src tests tools main.py`

## 3. Task Closure & Hand-Off

- Paste literal terminal verification output into `Closure Evidence` for `T-xxx` in `tasks.md`.
- Mark `- [x]` on `T-xxx` and stop the session before starting any subsequent task.
- If an implementation reveals a spec contradiction or missing edge case, STOP and escalate for `T9` or `T11` instead of improvising.
