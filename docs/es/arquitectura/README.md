# Arquitectura del Proyecto (`docs/es/arquitectura/`)

Documentación de arquitectura de software base para **LLaMA**, diseñada bajo el principio **Keep It Simple, Stupid (KISS)** y gobernada por [`sdd/constitution.md`](../../../sdd/constitution.md).

---

## 1. Índice de Documentos

| Documento                                        | Propósito                                                                                                                                   |
| :----------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------ |
| [`ARQUITECTURA_BASE.md`](./ARQUITECTURA_BASE.md) | Estilo arquitectónico KISS, límites de módulos, mapeo del protocolo operativo, portabilidad Windows/Linux y estrategia de pruebas unitarias |
| [`ADRS.md`](./ADRS.md)                           | Registro de Decisiones Arquitectónicas fundacionales (`ADR-001` a `ADR-006`) con contexto, justificación y alternativas descartadas         |

---

## 2. Frontera Normativa con SDD

Estos documentos establecen los **lineamientos arquitectónicos fundacionales (Etapa 1)** del repositorio. No autorizan la generación directa de código ni sustituyen el artefacto `sdd/specs/SPEC-XXX-slug/plan.md`: cada incremento funcional deberá formalizar primero su especificación EARS (`spec.md`), superar la compuerta **Gate G1** y detallar sus contratos y tareas atómicas (`plan.md` y `tasks.md`) antes de escribir código en `src/`, `tests/`, `tools/` o `main.py`.
