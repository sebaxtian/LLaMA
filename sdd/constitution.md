# Project Constitution: LLaMA

_Supreme governing document of the `LLaMA` repository. It supersedes any specification, technical plan, agent directive, or line of source code._

- **Version:** 1.0.0
- **Adoption Level:** Spec-Anchored
- **Design Principle:** Keep It Simple, Stupid (KISS)

---

## 1. Non-Negotiable Principles

- **PRINCIPLE-01 (Specification Precedes Code):** No executable line of code in `src/`, `tests/`, `tools/`, or `main.py` SHALL be written without an approved functional specification in `sdd/specs/SPEC-XXX-slug/spec.md` signed at Gate G1. If code diverges from an approved specification, the code is defective and SHALL be corrected to converge.
- **PRINCIPLE-02 (Total Domain Isolation):** Core domain logic and entities in `src/core/` SHALL remain pure and decoupled. Direct imports of filesystem I/O, subprocess orchestration, network adapters, external frameworks, or persistence engines inside the pure domain layer are strictly prohibited.
- **PRINCIPLE-03 (Automated Verifiability & TDD):** Every functional requirement (`RF-xxx`) and edge case (`CB-xxx`) SHALL have at least one automated test verifying compliance through a strict Red-Green-Refactor cycle. Initial testing scope is restricted to unit tests (`tests/core/`, `tests/models/`).
- **PRINCIPLE-04 (Technological Decoupling, KISS & Portability):** Design SHALL prioritize minimal, cohesive OOP modules (low coupling, high cohesion), abstract contracts over concrete implementations, and OS-agnostic portability (Windows and Linux), rejecting premature abstraction and speculative complexity.
- **PRINCIPLE-05 (Role Segregation & Immutability):** Strict segregation of duties (Planner, Implementer, Independent Read-Only Auditor) and human Owner sovereignty over Gates G1, G4, and G6 are mandatory. Reference corpora (`docs/es/sdd/`, `docs/es/git_workflow/`) and upstream directories (`llama.cpp/`) SHALL remain read-only and unmodified.

---

## 2. Environment Definition & Technical Constraints

- **Language & Runtime:** Python 3.15+ executed exclusively inside a dedicated root virtual environment (`.venv/`), with strict static typing enabled across the entire codebase and cross-platform compatibility (Windows and Linux) without OS-specific hardcoding.
- **Persistence & Artifact Separation:** Virtual environments (`.venv/`), operational runtime artifacts (`logs/`, `results/`, `tmp/`), compiled binaries (`bin/*`), model weights (`models/*`), and upstream sources (`llama.cpp/`) SHALL remain excluded from Git. Project specifications (`sdd/`) and curated project documentation (`docs/`) SHALL be versioned in Git.
- **Approved Dependency Whitelist:** Standard library modules are preferred. Only dependencies explicitly declared in `pyproject.toml` and justified through technical planning are permitted, installed strictly inside `.venv/`. Ad-hoc or global package installations are prohibited.
- **Security & Secrets:** Real credentials and machine-local secrets SHALL reside exclusively in `.env` (excluded from Git). Versioned environment templates (`example.env`) SHALL contain only neutral placeholder values.
- **Licensing Scope (Project-Owned Material Only):**
  - `LICENSE` (`GNU AGPL-3.0-or-later`) applies exclusively to original code, tests, tools, hooks, and configuration authored specifically for `LLaMA`.
  - `docs/LICENSE` (`CC BY-SA 4.0`) applies exclusively to original documentation authored specifically for `LLaMA`.
  - Neither license covers upstream repositories, third-party libraries, external binaries, or model artifacts.

---

## 3. Quality Standards & Requirements Authoring

- **Requirements Syntax:** 100% of functional requirements (`RF-xxx`) SHALL be written using deterministic EARS patterns (_Easy Approach to Requirements Syntax_). Ambiguous terms without quantifiable criteria (`TODO`, `TBD`, `appropriate`, `adequate`, `optimal`, `fast`, `as needed`, `when possible`, `etc.`, `and/or`) are banned.
- **Problem vs. Solution Boundary:** `spec.md` SHALL specify strictly the **WHAT** (intent, actors, `RF-xxx`, `RNF-xxx`, `CB-xxx`, Out of Scope, `CA-xxx`) with zero file paths, classes, libraries, schemas, or CLI flags. `plan.md` SHALL specify the **HOW** (architecture, contracts, ADRs, test strategy).
- **Static Verification:** All source and test code SHALL pass the repository's configured static type checker, linter, and unit test suite with zero errors and exit code `0`.
- **Traceability & Closure Evidence:** No increment SHALL enter implementation without 100% bidirectional coverage (`RF/CB -> CA -> T`) verified at Gate G2, no task SHALL close without literal execution evidence, and no increment SHALL integrate without an independent read-only audit verdict of `CONVERGED` (`CONVERGIDO`) signed at Gate G4.

---

## 4. Language & Communication Conventions

- **Outside `docs/es/**`:** Technical English is mandatory for all source code identifiers, tests, Git commit messages (imperative present), `sdd/**`, `hooks/**`, and root-level documentation (`README.md`, `AGENTS.md`, `CHANGELOG.md`, `docs/README.md`).
- **Inside `docs/es/**`:** Formal technical Spanish is the default language for project documentation (`docs/es/README.md`, `docs/es/arquitectura/`, `docs/es/fichas_modelos/`) and read-only methodological references (`docs/es/sdd/`, `docs/es/git_workflow/`).

---

## 5. Governance & Amendment Protocol

- This Constitution SHALL only be amended through documented approval by the Project Owner, accompanied by a semantic version increment of this file and an impact review across all active specifications in `sdd/INDEX.md`.
- Lifecycle state progression is strictly forward through Quality Gates `G1–G6`. Technical defects after validation require a documented `T9` reopen (`validated` -> `implementing` with a `MINOR` spec bump); substantive requirement changes after Gate G1 require a `T11` regression back to `draft`, revoking prior G1 approval and reopening `clarify.md`.
