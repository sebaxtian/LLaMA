# Documentation Index (`docs/`)

Central navigation hub for all versioned documentation in the `LLaMA` repository.

---

## 1. Language Policy

- **Default Project Documentation (Spanish):** All project documentation resides under [`docs/es/`](./es/README.md).
- **Governance & Engineering Artifacts (English):** Documentation outside `docs/es/`—including `README.md`, `AGENTS.md`, `CHANGELOG.md`, `docs/README.md`, and the active SDD corpus (`sdd/`)—is authored in technical English.

---

## 2. Documentation Map

| Path                                                         | Language | Access Policy | Description                                                             |
| :----------------------------------------------------------- | :------: | :-----------: | :---------------------------------------------------------------------- |
| [`es/README.md`](./es/README.md)                             |    ES    |   Editable    | Master project document, operational protocol, and hardware/OS baseline |
| [`es/arquitectura/`](./es/arquitectura/)                     |    ES    |   Editable    | KISS software architecture, component boundaries, and foundational ADRs |
| [`es/fichas_modelos/INDEX.md`](./es/fichas_modelos/INDEX.md) |    ES    |   Editable    | Master registry and comparative dossiers of evaluated local LLM models  |
| [`es/sdd/`](./es/sdd/)                                       |    ES    | **Read-Only** | Pure Spec-Driven Development methodological reference corpus            |
| [`es/git_workflow/`](./es/git_workflow/)                     |    ES    | **Read-Only** | Pure Git Workflow + SDD methodological reference corpus                 |
| [`../sdd/INDEX.md`](../sdd/INDEX.md)                         |    EN    |  Stage-Gated  | Active project specifications (`constitution.md`, `INDEX.md`, `specs/`) |

> **Immutability Rule:** `docs/es/sdd/` and `docs/es/git_workflow/` are static methodological references enforced as read-only by `hooks/pre-commit` and `opencode.jsonc`. Never edit these directories during feature increments.

---

## 3. Documentation License

All original documentation authored specifically for `LLaMA` is licensed under **CC BY-SA 4.0** (see [`docs/LICENSE`](./LICENSE)). This license does not apply to upstream `llama.cpp/` documentation, external model cards, or third-party material.
