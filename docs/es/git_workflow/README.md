# Corpus de Referencia Metodológica — Git Workflow Integrado con SDD

> **AVISO DE INMUTABILIDAD (SOLO LECTURA):** Esta carpeta contiene material metodológico de referencia para consulta. **No es editable ni modificable** durante el desarrollo de incrementos. Toda modificación está bloqueada por `hooks/pre-commit` y `opencode.jsonc`.

---

## 1. Propósito

Proveer el estándar normativo de control de versiones **Git integrado con SDD** (atomicidad, trazabilidad RFC 822, contención por hooks, compuertas `G5–G6` y auditoría forense) para consulta de desarrolladores y agentes. Las reglas operativas aplicadas al repositorio `LLaMA` viven en [`hooks/`](../../../hooks/), [`sdd/INDEX.md`](../../../sdd/INDEX.md) y [`.opencode/skills/git-sdd-workflow/SKILL.md`](../../../.opencode/skills/git-sdd-workflow/SKILL.md).

---

## 2. Índice del Corpus

| Orden | Documento                                                                                                                                                                                                              | Alcance de Consulta                                                                                                |
| :---: | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------- |
|   1   | [`1_manual_metodologico_de_git_workflow_integrado_con_spec_driven_development_sdd.md`](./1_manual_metodologico_de_git_workflow_integrado_con_spec_driven_development_sdd.md)                                           | Modelo _Spec-Anchored_ en Git, precedencia temporal Gate G1, topología de ramas, worktrees y mapeo de las 7 etapas |
|   2   | [`2_estandar_de_commits_atomicos_trazabilidad_y_sincronizacion_spec_anchored_en_git.md`](./2_estandar_de_commits_atomicos_trazabilidad_y_sincronizacion_spec_anchored_en_git.md)                                       | Reglas de atomicidad, tríada TDD, Conventional Commits 1.0.0 con trailers RFC 822 y rebase local                   |
|   3   | [`3_protocolo_git_de_manejo_de_desviaciones_reaperturas_t9_y_t11_y_contingencias.md`](./3_protocolo_git_de_manejo_de_desviaciones_reaperturas_t9_y_t11_y_contingencias.md)                                             | Procedimientos Git para reapertura `T9`, regresión `T11`, reversión `git revert -m 1` y resolución de conflictos   |
|   4   | [`4_estandar_de_gobernanza_de_repositorio_proteccion_de_ramas_y_control_de_acceso_rbac_agentico_en_git.md`](./4_estandar_de_gobernanza_de_repositorio_proteccion_de_ramas_y_control_de_acceso_rbac_agentico_en_git.md) | Protección de ramas, matriz RBAC por rutas, aislamiento _read-only_ y contención en dos anillos                    |
|   5   | [`5_paquete_de_plantillas_universales_de_git_workflow_integrado_con_sdd.md`](./5_paquete_de_plantillas_universales_de_git_workflow_integrado_con_sdd.md)                                                               | Plantillas de convención de commits, Merge Request, especificación de Git hooks y `CHANGELOG.md`                   |
|   6   | [`6_guia_de_auditoria_de_control_de_versiones_y_certificacion_de_gates_g5_y_g6.md`](./6_guia_de_auditoria_de_control_de_versiones_y_certificacion_de_gates_g5_y_g6.md)                                                 | Matrices binarias de auditoría forense para certificación de Gate G5 y Gate G6                                     |
