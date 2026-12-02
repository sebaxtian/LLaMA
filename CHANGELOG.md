# Changelog

All notable changes to `LLaMA` are documented in this file.

The format follows **Keep a Changelog** and **Semantic Versioning (SemVer 2.0.0)**. Every published release corresponds to an immutable annotated Git tag (`git tag -a vX.Y.Z`, Gate G6), its `--no-ff` integration commit (Gate G5), and its constituent `SPEC-XXX` increments.

---

## [Unreleased]

_Changes integrated into `main` awaiting Gate G6 release authorization._

### Added

- Canonical repository layout, `.gitignore` with `.gitkeep` negations, `.gitattributes` LF rules for hooks, and split licensing structure (`LICENSE` AGPL-3.0-or-later, `docs/LICENSE` CC BY-SA 4.0).
- SDD Stage 1 governance baseline: `sdd/constitution.md` (v1.0.0), `AGENTS.md`, and `sdd/INDEX.md`.
- Python 3.15+ manifest (`pyproject.toml`) configured for root `.venv/`, `pytest`, `ruff`, and `mypy --strict`.
- Local Git-SDD containment ring (`hooks/pre-commit`, `hooks/commit-msg`, `hooks/pre-push`) and refactored `opencode.jsonc`.
- Base documentation indexes (`README.md`, `docs/README.md`, `docs/es/README.md`, `docs/es/fichas_modelos/INDEX.md`).
- Project-scoped Graphify integration for OpenCode (`.opencode/skills/graphify/`, `.opencode/plugins/graphify.js`, `.graphifyignore`, `.graphifyrc`, `AGENTS.md`, and local workflow docs in `README.md`), with `graphify-out/` excluded from Git.
- GitHub Actions CI quality workflow (`.github/workflows/ci.yml`) running `ruff`, `mypy --strict`, and `pytest` on Python 3.15 for pushes and pull requests targeting `dev` and `main`.

### Changed

- _None yet._

### Fixed

- _None yet._

---

## Gate G6 Release Entry Reference Format

When cutting a signed release, replace `[Unreleased]` entries with a dated section matching this structure:

```markdown
## [X.Y.Z] - YYYY-MM-DD

- **Annotated Release Tag:** `vX.Y.Z` (Gate G6)
- **Integration Commit:** `<merge-commit-short-sha>` (`git merge --no-ff`)
- **Incorporated Increments:** `SPEC-XXX`

### Added

- Summary of added capability (`SPEC-XXX`).

### Changed

- Summary of contract or behavior change (`SPEC-XXX`).

### Fixed

- Summary of fixed defect (`SPEC-XXX`, `CB-XXX`).
```

[Unreleased]: #
