# SDD Master Specification Index

_Single authoritative registry of specifications, lifecycle states, branches, releases, and KISS roadmap governance for `LLaMA`._

- **Governing Constitution:** `sdd/constitution.md` (v1.0.0)
- **Adoption Level:** Spec-Anchored
- **Design Principle:** Keep It Simple, Stupid (KISS)
- **Current Repository Stage:** Stage 1 — Constitution & Repository Governance Baseline

---

## 1. Specification Registry

| Spec ID | Title                                                            | Status | Version | Owner | Branch | Release Tag | Updated |
| :-----: | :--------------------------------------------------------------- | :----: | :-----: | :---: | :----- | :---------: | :-----: |
| _None_  | _No specifications registered yet (awaiting Stage 1 completion)_ |   —    |    —    |   —   | —      |      —      |    —    |

---

## 2. KISS Incremental Roadmap (Backlog)

_Candidate increments are registered here prior to Stage 2 (`Specify`). Under KISS, each increment MUST remain small, cohesive, and independently verifiable. Backlog entries confer zero authorization to write code until promoted to `sdd/specs/SPEC-XXX-slug/` and approved through Gates G1 and G2._

|    Planned ID     | Candidate Increment                              | Scope Summary (WHAT)                       | Dependencies | Priority |
| :---------------: | :----------------------------------------------- | :----------------------------------------- | :----------: | :------: |
| _Pending Stage 2_ | _To be defined when opening Stage 2 (`Specify`)_ | _Single cohesive capability per increment_ |      —       |    —     |

---

## 3. Official SDD State Machine & Quality Gates

### Lifecycle States (10 Official States)

- **Sequential Progression:** `draft` -> `clarified` -> `planned` -> `tasked` -> `implementing` -> `implemented` -> `validated` -> `released`
- **Terminal Exception States:** `superseded` (requires `superseded_by: SPEC-YYY`), `cancelled` (requires Owner justification)

### Quality Gates (`G1–G6`)

|  Gate  | Transition                      | Approver / Verifier         | Mandatory Exit Condition                                                                                                                                                                             |
| :----: | :------------------------------ | :-------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **G1** | `clarified` -> `planned`        | **Project Owner** (Human)   | Closed `clarify.md`, patched EARS `spec.md` (WHAT only), and Owner signature `[x] G1: Approved`                                                                                                      |
| **G2** | `tasked` -> `implementing`      | **Verifier / Orchestrator** | Compliant `plan.md`, acyclic atomic `tasks.md` (15-30 min), and 100% `RF/CB -> CA -> T` coverage                                                                                                     |
| **G3** | `implementing` -> `implemented` | **Verifier / Orchestrator** | 100% tasks marked `- [x]` with literal TDD Red-Green-Refactor evidence and all verification checks at exit code `0`                                                                                  |
| **G4** | `implemented` -> `validated`    | **Project Owner** (Human)   | Independent read-only `validation_report.md` with verdict `CONVERGED` and Owner signature `[x] G4: Approved`                                                                                         |
| **G5** | `validated` -> `dev`            | **Verifier / Orchestrator** | Virtual preflight, GitHub Pull Request (`--no-ff`, never local merge) into `dev` (manual or via `github-mcp`), clean checks (`exit code 0`), and remote/local deletion of spec branch                |
| **G6** | `dev` -> `main` (`released`)    | **Project Owner** (Human)   | Owner release authorization, `CHANGELOG.md` entry, `INDEX.md` set to `released`, GitHub PR `dev -> main` (enforced by CI), annotated tag `git tag -a vX.Y.Z` from updated `main`, and GitHub Release |

### Controlled Backward Transitions

- **`T9` (Technical Reopen: `validated` -> `implementing`):** Defect found without changing business requirements; Owner logs reason, increments spec `MINOR` version, adds corrective TDD tasks on a branch from `dev`, and re-runs independent audit (`G4`).
- **`T11` (Requirement Change: Advanced State -> `draft`):** Substantive scope/logic change after `G1`; code work halts immediately, prior state is preserved via commit SHA / closed PR reference (no extra persistent branches), `G1` approval is revoked, `clarify.md` reopens, and a new Owner `G1` signature is required before replanning.

---

## 4. Standard Artifact & Branch Conventions

- **Specification Directory:** `sdd/specs/SPEC-XXX-slug/` containing `{spec.md, clarify.md, plan.md, tasks.md, validation_report.md}`.
- **Permanent Branches (Only Persistent Branches Locally and on GitHub):**
  - `main`: Protected locally (`hooks/`) and remotely (GitHub branch protection + `.github/workflows/branch-policy.yml`); accepts Pull Requests exclusively from `dev`. All release tags (`vX.Y.Z`) and GitHub Releases originate from updated `main`.
  - `dev`: Protected locally (`hooks/pre-commit`, `hooks/pre-merge-commit`, `hooks/pre-push`) and remotely; never committed to or merged into locally; accepts Pull Requests exclusively from validated `SPEC-XXX` branches.
- **Working Branch:** `feat/SPEC-XXX-slug`, `fix/SPEC-XXX-slug`, or `refactor/SPEC-XXX-slug`, always created locally from updated `dev`, promoted to `dev` exclusively via GitHub Pull Request at Gate G5, and deleted immediately both remotely and locally so only `main` and `dev` remain.
- **GitHub Automation:** Pull Requests and remote status inspection may use the configured `github-mcp` server while preserving human Owner authority over Gates `G1`, `G4`, and `G6`.
- **Traceability Chain:** `Code Line (git blame) -> Commit SHA (RFC 822 Trailers) -> Task-ID (T-xxx) -> Acceptance (CA-xxx) -> Requirement/Edge Case (RF-xxx / CB-xxx) -> spec.md`.
