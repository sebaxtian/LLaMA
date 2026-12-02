# LLaMA — Local LLM Evaluation Platform

Reproducible Python platform to execute, measure, iterate, and document local Large Language Model (LLM) evaluations on `llama.cpp`, governed strictly by **Spec-Driven Development (SDD)** (`Spec-Anchored`) and **Keep It Simple, Stupid (KISS)**.

---

## 1. Governance & Documentation Navigation

- **Supreme Constitution:** [`sdd/constitution.md`](./sdd/constitution.md)
- **Operational Directives (Humans & Agents):** [`AGENTS.md`](./AGENTS.md)
- **SDD Master Specification Index:** [`sdd/INDEX.md`](./sdd/INDEX.md)
- **General Documentation Index (EN):** [`docs/README.md`](./docs/README.md)
- **Master Project Documentation (ES — Default):** [`docs/es/README.md`](./docs/es/README.md)
- **Changelog (Gate G6 / SemVer 2.0.0):** [`CHANGELOG.md`](./CHANGELOG.md)

---

## 2. Requirements & Local Setup

- **Python:** `3.15+` executed exclusively inside a dedicated root virtual environment (`.venv/`)
- **Operating Systems:** Windows 11 Pro (initial baseline) and Linux Ubuntu/Fedora (portable target)
- **Git:** Version control with local SDD hooks (`hooks/`) and LF normalization (`.gitattributes`)

### Windows 11 Pro (PowerShell)

```powershell
git config core.hooksPath hooks
git config rerere.enabled true
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -e ".[dev]"
```

### Linux (Ubuntu / Fedora)

```bash
git config core.hooksPath hooks
git config rerere.enabled true
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e ".[dev]"
```

### Canonical Verification Commands

Run inside `.venv/` (all must finish with exit code `0` once source code and unit tests are implemented):

```bash
python -m pytest -v --strict-markers
python -m ruff check src tests tools main.py
python -m mypy --strict src tests tools main.py
```

---

## 3. Git Workflow (`spec -> dev -> main`)

Every developer working on a clone of this repository MUST follow the dual-ring Git-SDD topology:

1. **Activate Local Hooks Immediately After Cloning:** Run `git config core.hooksPath hooks` to enforce branch protection (`pre-commit`, `pre-merge-commit`, `pre-push`) and Conventional Commits + RFC 822 trailers (`commit-msg`).
2. **Only Two Persistent Branches (`main` and `dev`):** Never commit, merge, or push directly to `dev` or `main` locally. Sync them exclusively via `git pull --ff-only`.
3. **Branch From `dev` Per Spec:** Start every increment from updated `dev`:
   ```bash
   git checkout dev && git pull --ff-only origin dev
   git checkout -b feat/SPEC-XXX-slug
   ```
4. **Promote Exclusively via GitHub Pull Requests:**
   - Merge validated `SPEC-XXX` branches into `dev` via GitHub Pull Request (`--no-ff`, Gate G5).
   - Promote `dev` into protected `main` exclusively via GitHub Pull Request (Gate G6, enforced by `.github/workflows/branch-policy.yml`).
5. **Clean Up Branches After Every PR:** Delete merged increment branches remotely and locally (`git fetch --prune && git branch -d feat/SPEC-XXX-slug`) so only `main` and `dev` persist.
6. **Tag & Release From Updated `main`:** Create annotated SemVer tags (`git tag -a vX.Y.Z -m "..."`) and GitHub Releases exclusively from updated `main`.

---

## 4. Repository Map

| Path                                                 | Tracked in Git | Language | Purpose                                                                                                          |
| :--------------------------------------------------- | :------------: | :------: | :--------------------------------------------------------------------------------------------------------------- |
| `sdd/`                                               |      Yes       |    EN    | Active SDD corpus (`constitution.md`, `INDEX.md`, `specs/SPEC-XXX-slug/`)                                        |
| `src/core/`, `src/models/`                           |      Yes       |    EN    | Pure OOP core logic and parameterized per-model CLI runners                                                      |
| `tests/core/`, `tests/models/`                       |      Yes       |    EN    | Unit test mirror of `src/` (TDD Red-Green-Refactor)                                                              |
| `tools/`, `main.py`                                  |      Yes       |    EN    | Cross-project support utilities and thin CLI selector menu                                                       |
| `hooks/`, `.github/`, `.gitattributes`, `.opencode/` |      Yes       |    EN    | Local Git-SDD guardrails, remote branch-policy CI, line-ending rules, and agent automation                       |
| `docs/es/`                                           |      Yes       |    ES    | Default Spanish docs (`arquitectura/`, `fichas_modelos/`) and **read-only** references (`sdd/`, `git_workflow/`) |
| `llama.cpp/`, `bin/*`, `models/*`                    |       No       |    —     | Upstream reference repo (read-only), compiled binaries, and `.gguf` weights                                      |
| `logs/*`, `results/*`, `tmp/*`, `.venv/`, `.env`     |       No       |    —     | Local runtime artifacts, virtual environment, and secrets                                                        |

---

## 5. Local Knowledge Graph (`Graphify`)

This repository integrates [Graphify](https://github.com/Graphify-Labs/graphify) at project scope for OpenCode (`.opencode/skills/graphify/`, `.opencode/plugins/graphify.js`, and the `## graphify` section in `AGENTS.md`). The generated graph (`graphify-out/`) is strictly local and excluded from Git via `.gitignore`; read-only methodological corpora (`docs/es/sdd/`, `docs/es/git_workflow/`) are excluded from scans via `.graphifyignore`, and project query defaults live in `.graphifyrc`.

### Prerequisites & One-Time Setup

Graphify (`graphifyy` on PyPI; CLI command `graphify`) requires Python `3.11.5–3.14` and **must not** be installed inside the project `.venv/`. Install it in an isolated `uv` tool environment:

```powershell
uv tool install "graphifyy[leiden,watch]"
uv tool update-shell   # if `graphify` is not found in PATH; then restart your shell
graphify --version
```

### Building the Local Graph

Open a fresh OpenCode session at the repository root (after `PATH` includes `graphify`) and run:

```text
/graphify .
```

Code files are parsed locally with `tree-sitter` AST (no LLM), while allowed Markdown documents are processed through the semantic pass.

### Keeping the Graph Current (Local Workflow)

This repository keeps `hooks/` portable and does **not** use `graphify hook install` (which writes `post-*` hooks containing local absolute Python paths into `core.hooksPath`, adds a merge driver to `.gitattributes`, and refreshes code AST only). Use the local workflow below instead:

| Trigger                                                      | Command                                | What It Updates                                                                                                                                                                |
| :----------------------------------------------------------- | :------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **After code edits (`src/`, `tests/`, `tools/`, `main.py`)** | `graphify update .`                    | Re-extracts only changed code files locally via SHA256 AST cache (no LLM). Use `graphify update . --force` after a large refactor that reduces node count.                     |
| **During long coding sessions (optional)**                   | `graphify watch .`                     | Watches files (3 s debounce), rebuilds the code graph automatically on save, and marks `graphify-out/.needs_update` if docs change without invoking an LLM (`Ctrl+C` to stop). |
| **When closing a Spec (Gates G5/G6) or editing docs**        | `/graphify . --update` _(in OpenCode)_ | Incrementally refreshes both code and Markdown/spec artifacts (`spec.md`, `plan.md`, `tasks.md`, `validation_report.md`, `sdd/INDEX.md`, `CHANGELOG.md`).                      |
| **Check pending semantic refresh**                           | `graphify check-update .`              | Reports whether documentation/semantic re-extraction is pending.                                                                                                               |

### Querying from the CLI

```powershell
graphify god-nodes --top 5
graphify query "<question>"
graphify explain "<node>"
graphify path "<node_A>" "<node_B>" --undirected
graphify affected "<node>" --depth 3
```

---

## 6. Licensing & Scope Notice

Project licenses apply **exclusively to original material created specifically for `LLaMA`**:

- **Code, Tests, Tools, Hooks & Configuration:** Licensed under **GNU AGPL-3.0-or-later** (see [`LICENSE`](./LICENSE)).
- **Original Project Documentation:** Licensed under **CC BY-SA 4.0** (see [`docs/LICENSE`](./docs/LICENSE)).
- **Third-Party Exclusions:** Neither license applies to upstream `llama.cpp/`, compiled binaries in `bin/`, model weights in `models/`, or third-party dependencies, all of which retain their respective original licenses.
