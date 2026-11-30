# LLaMA — Documento Maestro del Proyecto

Documentación principal en español del proyecto **LLaMA**, orientado a la evaluación sistemática, reproducible y trazable de múltiples modelos LLM en infraestructura local mediante `llama.cpp`, bajo el estándar **Spec-Driven Development (SDD)** y el principio **Keep It Simple, Stupid (KISS)**.

---

## 1. Propósito y Norma Rectora

El proyecto aplica un mismo protocolo operativo repetible para cada modelo LLM evaluado en local:

1. Seleccionar un binario compilado de `llama.cpp` (`bin/`) y un modelo LLM en formato `.gguf` (`models/`).
2. Analizar y establecer parámetros iniciales de ejecución.
3. Realizar pruebas de ejecución y rendimiento para los parámetros establecidos.
4. Medir los resultados de ejecución y rendimiento obtenidos.
5. Consolidar y documentar los parámetros aplicados, las pruebas ejecutadas y los resultados medidos.
6. Iterar ajustando los parámetros de ejecución hasta encontrar los valores óptimos en la infraestructura local, preservando siempre un **balance viable entre velocidad de generación (`tokens/s`) y tamaño de contexto libre** (se descartan extremos de alta velocidad con contexto mínimo o contexto amplio con velocidad mínima).
7. Emitir una **ficha documental de seguimiento** por modelo con historial de parámetros y pruebas, tabla consolidada comparativa y cierre de resultados con la elección de la configuración de mejor rendimiento.
8. Exponer la invocación de `llama.cpp` con los parámetros establecidos mediante scripts en **Python POO** (bajo acoplamiento y alta cohesión) ejecutables vía **CLI** y seleccionables desde `main.py`.

---

## 2. Infraestructura y Entorno Objetivo

### Hardware de Referencia

| Componente             | Especificación                   |
| :--------------------- | :------------------------------- |
| **Equipo**             | GEEKOM Mini IT13                 |
| **CPU**                | Intel Core i9 de 13.ª generación |
| **RAM**                | Aproximadamente 32 GB            |
| **GPU**                | NVIDIA RTX 5060 Ti               |
| **VRAM**               | 16 GB GDDR6                      |
| **Conexión GPU**       | eGPU mediante USB4               |
| **Backend de cómputo** | CUDA 13.5                        |

### Sistemas Operativos Objetivo

- **Base inicial:** Windows 11 Pro.
- **Despliegue futuro:** Linux (Ubuntu / Fedora).

### Entorno de Desarrollo

- **Runtime:** Python 3.15+ ejecutado exclusivamente en el entorno virtual raíz (`.venv/`).
- **Alcance inicial de pruebas:** Pruebas unitarias en `tests/` bajo TDD estricto (Rojo-Verde-Refactor).

---

## 3. Mapa Documental

| Sección                | Ubicación                                              | Idioma |        Acceso        | Contenido                                                                      |
| :--------------------- | :----------------------------------------------------- | :----: | :------------------: | :----------------------------------------------------------------------------- |
| **Arquitectura**       | [`arquitectura/`](./arquitectura/)                     |   ES   |       Editable       | Diseño KISS, separación `src/core/` vs. `src/models/`, portabilidad y ADRs     |
| **Fichas de Modelos**  | [`fichas_modelos/INDEX.md`](./fichas_modelos/INDEX.md) |   ES   |       Editable       | Índice maestro, fichas de seguimiento y tablas comparativas por LLM            |
| **Referencia SDD**     | [`sdd/`](./sdd/)                                       |   ES   |   **Solo lectura**   | Corpus documental de metodología SDD pura para consulta                        |
| **Referencia Git-SDD** | [`git_workflow/`](./git_workflow/)                     |   ES   |   **Solo lectura**   | Corpus documental del flujo Git integrado con SDD para consulta                |
| **Corpus SDD Activo**  | [`../../sdd/INDEX.md`](../../sdd/INDEX.md)             |   EN   | Controlado por Gates | Constitución (`constitution.md`), índice maestro y especificaciones `SPEC-XXX` |

---

## 4. Gobernanza y Licenciamiento

- **Precedencia normativa:** Todo desarrollo ejecutable en `src/`, `tests/`, `tools/` y `main.py` se rige por [`sdd/constitution.md`](../../sdd/constitution.md) y requiere aprobación formal de las compuertas SDD (`G1–G6`).
- **Licencia de documentación propia:** **CC BY-SA 4.0** ([`docs/LICENSE`](../LICENSE)).
- **Licencia de código propio:** **GNU AGPL-3.0-or-later** ([`LICENSE`](../../LICENSE)).
- **Exclusiones:** Los binarios de `bin/`, el repositorio upstream `llama.cpp/` y los modelos `.gguf` en `models/` no están cubiertos por las licencias del proyecto y permanecen excluidos de Git.
