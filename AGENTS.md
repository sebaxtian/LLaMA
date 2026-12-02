# Repository Operational Context & Directives (AGENTS.md)

_Tool-agnostic deterministic context guide for human developers and autonomous software engineering agents in the `LLaMA` repository._

## 1. Project Mission

`LLaMA` provides a reproducible, modular Python platform to execute, measure, and document local Large Language Model evaluations through a standardized operational protocol governed strictly by Spec-Driven Development (SDD) and the KISS principle.

## 2. Tech Stack & Operational Constraints

- **Runtime & Environment:** Python 3.15+ executed exclusively inside the root virtual environment (`.venv/`, cross-platform: Windows and Linux).
- **Typing & Design:** Strict static typing; KISS, OOP with low coupling and high cohesion.
- **Test Scope:** Unit tests only for the initial phase (`tests/core/`, `tests/models/`), built via strict TDD.
- **Dependency Whitelist:** Standard library preferred; only dependencies declared in `pyproject.toml` are allowed, installed solely inside `.venv/`.
- **Language Policy:** Technical Spanish inside `docs/es/**`; technical English everywhere outside `docs/es/**`.

## 3. Canonical Verification Commands

_Activate `.venv` first (Windows: `.venv\Scripts\Activate.ps1` | Linux: `source .venv/bin/activate`). All commands MUST run via `.venv` and finish with exit code 0:_

- **Create virtual environment:** `python -m venv .venv`
- **Install dependencies:** `python -m pip install -e ".[dev]"`
- **Unit test suite:** `python -m pytest -v --strict-markers`
- **Linter / style check:** `python -m ruff check src tests tools main.py`
- **Static type check:** `python -m mypy --strict src tests tools main.py`

## 4. Repository Structural Map

- `sdd/`: Active SDD corpus (`constitution.md`, `INDEX.md`, `specs/SPEC-XXX-slug/`).
- `src/core/`: Pure domain models, contracts, and shared core logic (zero external I/O).
- `src/models/`: Parameterized CLI execution modules per evaluated model.
- `tests/core/`, `tests/models/`: Unit test mirror of `src/`.
- `tools/`, `main.py`: Cross-project support utilities and thin CLI entry menu.
- `docs/es/`: Default Spanish docs (`arquitectura/`, `fichas_modelos/`) + **read-only** references (`sdd/`, `git_workflow/`).
- `hooks/`: Local Git-SDD guardrails (`pre-commit`, `commit-msg`, `pre-push`).
- Excluded from Git: `.venv/`, `llama.cpp/`, `bin/*`, `models/*`, `logs/*`, `results/*`, `tmp/*`, `.env`, `.vscode/`.

## 5. Mandatory SDD Workflow

1. Read `sdd/constitution.md` and verify current state in `sdd/INDEX.md`.
2. Draft `sdd/specs/SPEC-XXX-slug/spec.md` (EARS syntax, WHAT only) on a dedicated branch.
3. Resolve all ambiguities in `clarify.md`, patch `spec.md`, and obtain human Owner approval at **Gate G1**.
4. Define technical architecture and contracts in `plan.md` (HOW only).
5. Break down atomic tasks (15-30 min) in `tasks.md` and verify 100% `RF/CB -> CA -> T` coverage at **Gate G2**.
6. Implement one task at a time via strict TDD (Red -> Green -> Refactor) with literal evidence to pass **Gate G3**.
7. Pass independent read-only audit (`validation_report.md` = `CONVERGED`), Owner **Gate G4**, `merge --no-ff` (**Gate G5**), and annotated tag release (**Gate G6**).

## 6. Critical Prohibitions ("What NOT to Do")

- **PROHIBITION-01:** DO NOT write or modify `src/`, `tests/`, `tools/`, or `main.py` without approved Gate G1, verified Gate G2, and an assigned atomic task.
- **PROHIBITION-02:** DO NOT contaminate pure core domain logic with filesystem I/O, subprocess calls, network adapters, or OS-specific code.
- **PROHIBITION-03:** DO NOT modify read-only reference corpora (`docs/es/sdd/`, `docs/es/git_workflow/`) or upstream `llama.cpp/`.
- **PROHIBITION-04:** DO NOT install packages or execute Python tools against the global interpreter; always use the root `.venv/`.
- **PROHIBITION-05:** DO NOT skip TDD Red phase, mix specification changes with code commits, or self-approve Gates G1, G4, or G6.
- **PROHIBITION-06:** DO NOT read, expose, or commit secrets (`.env`), binaries (`bin/`), or model weights (`models/`).

## graphify

This project has a knowledge graph at graphify-out/ with god nodes, community structure, and cross-file relationships.

When the user types `/graphify`, use the installed graphify skill or instructions before doing anything else.

Rules:

- When graphify-out/graph.json exists, run `graphify query "<question>"` before your first grep, search or source-file read for a codebase question, and put this rule in every subagent prompt that explores code. Read raw files only for lines the graph or an earlier read already located. Use `graphify path "<A>" "<B>"` for relationships and `graphify explain "<concept>"` for focused concepts. When the answer is under a Markdown heading, `graphify section "<heading>"` prints that section's text, so the .md need not be opened. These return a scoped subgraph, usually much smaller than GRAPH_REPORT.md or raw grep output.
- Dirty graphify-out/ files are expected after hooks or incremental updates; dirty graph files are not a reason to skip graphify. Only skip graphify if the task is about stale or incorrect graph output, or the user explicitly says not to use it.
- If graphify-out/wiki/index.md exists, use it for broad navigation instead of raw source browsing.
- Read graphify-out/GRAPH_REPORT.md only for broad architecture review or when query/path/explain do not surface enough context.
- After modifying code, run `graphify update .` to keep the graph current (AST-only, no API cost).
- A committed graphify-out/graph.json is rewritten whole on every build, so a large diff to it in a pull request is expected. Do not flag it as churn or suggest skipping the graph rebuild or its hooks.
