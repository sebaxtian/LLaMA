---
name: git-sdd-workflow
description: Agnostic Git governance integrated with SDD; strict spec -> dev -> main PR-only topology, local/remote branch protection, github-mcp integration, atomic TDD commits (RFC 822 trailers), Gates G5/G6, and T9/T11/rollback protocols.
---

# Skill: Git Workflow Integrated with SDD (`git-sdd-workflow`)

Use this skill for branch management, atomic commit authoring, hook compliance, GitHub Pull Request integration (Gate G5 `spec -> dev`, Gate G6 `dev -> main`), release tagging from `main`, and rollback/reopen contingencies.

## 1. Branch Topology & Dual-Ring Protection (`spec -> dev -> main`)

- **Only Two Persistent Branches (Local & Remote):** `main` and `dev`. No other long-lived or archive branches may persist in local or remote repositories.
- **Protected Release Branch (`main`):**
  - Protected locally by `hooks/pre-commit`, `hooks/pre-merge-commit`, and `hooks/pre-push` (no direct commits, no local merges, no direct pushes).
  - Protected remotely on GitHub and enforced by `.github/workflows/branch-policy.yml`: accepts Pull Requests **exclusively from `dev`**.
  - Sync locally only via `git checkout main && git pull --ff-only origin main`.
- **Protected Integration Branch (`dev`):**
  - Protected locally by `hooks/pre-commit`, `hooks/pre-merge-commit`, and `hooks/pre-push` (never commit, merge, or push directly to `dev`).
  - Protected remotely on GitHub against direct pushes, force-pushes, and accidental branch deletion.
  - Receives validated increments **exclusively via GitHub Pull Request (`--no-ff`)** from `SPEC-XXX` branches.
  - Sync locally only via `git checkout dev && git pull --ff-only origin dev`.
- **Increment Branches (Short-Lived):**
  - Always created locally from updated `dev`: `feat/SPEC-XXX-slug`, `fix/SPEC-XXX-slug`, or `refactor/SPEC-XXX-slug`.
  - Deleted in both GitHub and local repositories immediately after PR merge so only `main` and `dev` remain.
- **Worktree Isolation (Optional Parallel Lanes):** `git worktree add ../wt-SPEC-XXX feat/SPEC-XXX-slug` (branched from updated `dev`), removed immediately after Gate G5 (`git worktree remove` + `git worktree prune`).
- **GitHub MCP Support:** The configured `github-mcp` server may be used to inspect repository/PR status and open Pull Requests (`spec -> dev` and `dev -> main`), never bypassing human Owner approval on Gates `G1`, `G4`, or `G6`.

## 2. Atomic Commit Standard (English Imperative Present)

Header max 72 chars, no trailing period, aligned with `hooks/commit-msg`:

```text
<type>(<scope>): <imperative description>

<concise technical body explaining why>

Spec-ID: SPEC-XXX
Task-ID: T-XXX
Requirement-Ref: RF-XXX
Edge-Case-Ref: CB-XXX
Acceptance-Ref: CA-XXX
```

- **Allowed Types:** `docs`, `test`, `feat`, `fix`, `refactor`, `chore`.
- **Mandatory TDD Triad per `T-xxx`:**
  1. `test(<scope>): ...` (Red phase)
  2. `feat(<scope>): ...` or `fix(<scope>): ...` (Green phase)
  3. `refactor(<scope>): ...` (Refactor phase, when applicable)
- **Required Trailers:** `Spec-ID` on all increment commits (`docs(spec|clarify|plan|tasks|audit)` and code/test commits); `Spec-ID`, `Task-ID`, and `Requirement-Ref` mandatory on every `test`, `feat`, `fix`, and `refactor` commit.
- **Atomicity Rule (`hooks/pre-commit`):** Never mix `sdd/specs/**/(spec|clarify|plan).md` with `src/`, `tools/`, or `main.py` in the same commit. Never stage `docs/es/sdd/`, `docs/es/git_workflow/`, `llama.cpp/`, `.env`, or binary/model files.

## 3. Gate G5 Integration (`spec -> dev`) & Gate G6 Release (`dev -> main`)

- **Gate G5 (Increment -> `dev` via GitHub PR, after Owner Gate G4 `[x] G4: Approved`):**
  1. Fetch latest `dev` and run virtual conflict check: `git fetch origin dev && git merge-tree $(git merge-base origin/dev HEAD) origin/dev HEAD`.
  2. Confirm canonical `.venv` checks (`pytest`, `ruff`, `mypy --strict` -> `exit code 0`) and push the increment branch to GitHub.
  3. Open Pull Request `<branch> -> dev` on GitHub (manually or via `github-mcp`) and integrate using a merge commit (`--no-ff`, never `--ff-only` or `--squash`).
  4. Ensure the merged remote branch is deleted (automatically or explicitly), then sync local `dev` and delete the local spec branch:
     `git fetch --prune && git checkout dev && git pull --ff-only origin dev && git branch -d <branch>`.
- **Gate G6 (`dev` -> `main` Release via GitHub PR, after Owner Release Approval):**
  1. Prepare `CHANGELOG.md` (Keep a Changelog + SemVer 2.0.0) and set `status: released` in `sdd/INDEX.md` on a spec/release branch integrated into `dev` via PR.
  2. Open Pull Request `dev -> main` on GitHub (passes `.github/workflows/branch-policy.yml`) and integrate after Owner authorization.
  3. Sync local `main`: `git fetch --prune && git checkout main && git pull --ff-only origin main`.
  4. Create and push an immutable annotated SemVer tag strictly from updated `main` (validated by `hooks/pre-push`):
     `git tag -a vX.Y.Z -m "Release vX.Y.Z: SPEC-XXX" && git push origin vX.Y.Z`.
  5. Publish the corresponding GitHub Release from tag `vX.Y.Z` (manually or via `github-mcp`).

## 4. Contingencies & Rollback

- **Failed Gate G5 on `dev` (or failed promotion on `main`):** Never reset history or commit/merge locally on `dev`/`main`; create a short-lived revert branch from updated `dev`, run `git revert -m 1 --no-commit <merge-sha>` with trailers `Spec-ID`, `Rollback-Target`, and `Gate: G5`, submit via GitHub PR, and clean up the branch after merge.
- **`T9` Reopen:** Create/resume the increment branch from updated `dev`, bump `MINOR` spec version, add corrective TDD commits, re-audit (`G4`), and integrate via GitHub PR into `dev`.
- **`T11` Requirement Change:** Record the superseded commit SHA / closed PR URL inside `clarify.md` (do NOT create persistent `archive/*` branches), revert `spec.md` to `draft`, clear `[ ] G1: Approved`, close/delete any stale PR branch, and obtain new Owner Gate G1 approval before replanning.
