# Registro de Decisiones Arquitectónicas (ADRs) — LLaMA

Registro cronológico de las decisiones arquitectónicas fundacionales del proyecto **LLaMA**. Cada ADR documenta contexto, decisión, consecuencias y **alternativas descartadas** conforme a las normas de trazabilidad SDD.

---

## Índice de ADRs

|    ID     | Título                                                                                      |  Estado  |   Fecha    |
| :-------: | :------------------------------------------------------------------------------------------ | :------: | :--------: |
| `ADR-001` | Invocación de `llama.cpp` mediante subprocesos tipados sobre `bin/`                         | Aceptado | 2026-11-29 |
| `ADR-002` | Arquitectura KISS con aislamiento estricto de dominio puro y contratos abstractos           | Aceptado | 2026-11-29 |
| `ADR-003` | Portabilidad Windows 11 Pro -> Linux (Ubuntu / Fedora) sin código específico en dominio     | Aceptado | 2026-11-29 |
| `ADR-004` | Política cuantificable en dos filtros para el balance `tokens/s` vs. contexto libre         | Aceptado | 2026-11-29 |
| `ADR-005` | Doble capa de persistencia: crudos locales efímeros vs. fichas Markdown versionadas         | Aceptado | 2026-11-29 |
| `ADR-006` | Alcance inicial basado únicamente en pruebas unitarias con biblioteca estándar Python 3.15+ | Aceptado | 2026-11-29 |

---

## ADR-001: Invocación de `llama.cpp` mediante subprocesos tipados sobre `bin/`

- **Estado:** Aceptado
- **Contexto:** El proyecto necesita evaluar múltiples compilaciones y versiones de `llama.cpp` (por ejemplo, compilaciones optimizadas para NVIDIA RTX 5060 Ti y CUDA 13.5) manteniendo intacto el repositorio oficial `llama.cpp/` y permitiendo seleccionar distintos binarios (`llama-bench`, `llama-server`, `llama-cli`, `llama-fit-params`, etc.) en cada evaluación.
- **Decisión:** Invocar los ejecutables ubicados en `bin/` mediante `subprocess` con listas `argv` explícitas (`shell=False`) detrás de un contrato abstracto, sin compilar ni instalar bindings nativos de Python.
- **Consecuencias:**
  - _Positivas:_ Desacoplamiento total entre el entorno `.venv/` de Python 3.15+ y el ciclo de compilación C++/CUDA de `llama.cpp`; permite comparar múltiples compilaciones en `bin/` de forma simultánea y reproducible.
  - _Negativas:_ Requiere parseadores deterministas de salida (`stdout`/`stderr`) y gestión explícita de códigos de retorno y timeouts.
- **Alternativas descartadas:**
  - _`llama-cpp-python`:_ Acopla el entorno virtual a una única versión compilada del motor, suele ir rezagada respecto a `llama.cpp` upstream y complica el soporte temprano de CUDA 13.5 / Python 3.15+.
  - _Invocación por scripts `.bat` o PowerShell:_ Rompe la portabilidad hacia Linux y dificulta las pruebas unitarias.

---

## ADR-002: Arquitectura KISS con aislamiento estricto de dominio puro y contratos abstractos

- **Estado:** Aceptado
- **Contexto:** La Constitución (`PRINCIPLE-02` y `PRINCIPLE-04`) exige aislamiento total del dominio puro, diseño POO de bajo acoplamiento y alta cohesión, y aplicación estricta del principio KISS.
- **Decisión:** Organizar `src/` en dos paquetes de primer nivel (`src/core/` y `src/models/`), manteniendo el núcleo de dominio 100 % puro (cero I/O, cero `subprocess`, cero código de SO) y aislando toda interacción externa detrás de contratos (`typing.Protocol` / `abc.ABC`) inyectados en tiempo de ejecución.
- **Consecuencias:**
  - _Positivas:_ Estructura fácil de navegar y mantener; lógica central instantáneamente testeable en memoria; evita la sobreingeniería de arquitecturas multicapa vacías.
  - _Negativas:_ Exige disciplina estricta en revisión de código y auditoría para no filtrar llamadas de disco o `subprocess` en módulos puros de dominio.
- **Alternativas descartadas:**
  - _Arquitectura Hexagonal / Clean Architecture con 4+ subárboles vacíos (`domain/`, `application/`, `infrastructure/`, `presentation/`):_ Introduce ceremonia prematura contraria al principio KISS para el alcance actual.
  - _Scripts procedurales monolíticos por modelo:_ Duplican lógica de medición y evaluación de balance, generando alto acoplamiento y baja mantenibilidad.

---

## ADR-003: Portabilidad Windows 11 Pro -> Linux (Ubuntu / Fedora) sin código específico en dominio

- **Estado:** Aceptado
- **Contexto:** El desarrollo y las evaluaciones iniciales se ejecutan sobre Windows 11 Pro, con despliegue futuro obligatorio en Linux (Ubuntu / Fedora).
- **Decisión:** Estandarizar `pathlib.Path`, resolución abstracta del nombre de ejecutable (`.exe` únicamente en Windows), codificación UTF-8 explícita, ejecución sin shell (`shell=False`), entorno virtual `.venv/` raíz y terminaciones `LF` para scripts compartidos (`.gitattributes`).
- **Consecuencias:**
  - _Positivas:_ Migrar a Ubuntu o Fedora requerirá únicamente compilar/colocar los binarios Linux de `llama.cpp` en `bin/` y validar drivers CUDA, sin modificar la lógica de `src/`.
  - _Negativas:_ Impide usar atajos específicos de Windows (PowerShell inline, rutas con `\` o utilidades exclusivas de Win32) dentro de `src/` y `tools/`.
- **Alternativas descartadas:**
  - _Desarrollar primero solo para Windows y portar después:_ Acumula deuda técnica invisible en rutas, codificación y manejo de procesos que encarece la migración futura.

---

## ADR-004: Política cuantificable en dos filtros para el balance `tokens/s` vs. contexto libre

- **Estado:** Aceptado
- **Contexto:** El protocolo operativo prohíbe configuraciones extremas que maximicen velocidad sacrificando contexto libre o maximicen contexto libre colapsando la velocidad. En una RTX 5060 Ti de 16 GB VRAM conectada vía eGPU USB4, modelos grandes (~14,6 GiB) operan muy cerca del límite físico de VRAM.
- **Decisión:** Modelar la evaluación como una política pura de dominio en dos etapas: (1) descarte duro por pisos mínimos viables de velocidad (`tokens/s`) y contexto libre, y (2) puntuación/comparación transparente sobre ambos ejes entre los candidatos viables. Los umbrales numéricos exactos serán parametrizables y especificados en notación EARS.
- **Consecuencias:**
  - _Positivas:_ Convierte una regla cualitativa en un criterio determinista, auditable y cubierto por pruebas unitarias; evita sesgos subjetivos al elegir la configuración ganadora.
  - _Negativas:_ Requiere calibrar y documentar en cada ficha los pisos mínimos usados para que las comparaciones sean justas.
- **Alternativas descartadas:**
  - _Selección manual o por un único indicador (`max tokens/s` o `max n_ctx`):_ Viola directamente la norma rectora del proyecto e introduce ambigüedad incompatible con SDD.

---

## ADR-005: Doble capa de persistencia: crudos locales efímeros vs. fichas Markdown versionadas

- **Estado:** Aceptado
- **Contexto:** Las ejecuciones repetidas de benchmarks generan logs voluminosos y salidas crudas que no deben inflar el historial Git, pero el proyecto exige trazabilidad histórica, tablas comparativas y cierre documentado por modelo evaluado.
- **Decisión:** Persistir trazas crudas y resultados intermedios en `logs/` y `results/` (excluidos de Git) y consolidar el seguimiento curado, la tabla comparativa y la decisión final en fichas Markdown bajo `docs/es/fichas_modelos/` (versionadas en Git e indexadas en `docs/es/fichas_modelos/INDEX.md`).
- **Consecuencias:**
  - _Positivas:_ Historial Git limpio y liviano; documentación legible tanto por humanos como por herramientas y agentes; auditoría histórica clara entre modelos.
  - _Negativas:_ Exige mantener sincronizados `docs/es/fichas_modelos/INDEX.md` y cada ficha individual al cerrar la evaluación de un modelo.
- **Alternativas descartadas:**
  - _Versionar todos los logs y JSON crudos en Git:_ Contamina el repositorio con ruido binario/textual innecesario.
  - _Mantener las fichas solo en `results/` fuera de Git:_ Se pierde la memoria técnica y la trazabilidad del proyecto.

---

## ADR-006: Alcance inicial basado únicamente en pruebas unitarias con biblioteca estándar Python 3.15+

- **Estado:** Aceptado
- **Contexto:** El proyecto inicia en limpio con Python 3.15+ en `.venv/`, principio KISS y requisito explícito de comenzar únicamente con pruebas unitarias bajo TDD estricto.
- **Decisión:** Mantener `dependencies = []` en `pyproject.toml` (priorizando la biblioteca estándar: `argparse`, `dataclasses`, `json`, `pathlib`, `subprocess`, `typing`, `abc`) y limitar el alcance inicial de verificación a pruebas unitarias (`tests/core/`, `tests/models/`) con `pytest`, `ruff` y `mypy --strict`.
- **Consecuencias:**
  - _Positivas:_ Cero conflictos de dependencias en Python 3.15+, instalación rápida y portable, suites TDD ejecutables en milisegundos sin requerir hardware GPU ni archivos `.gguf`.
  - _Negativas:_ Pruebas de integración en vivo con binarios reales y modelos `.gguf` se ejecutan como protocolos operativos controlados y no como parte de la suite unitaria automatizada inicial.
- **Alternativas descartadas:**
  - _Añadir frameworks CLI/configuración externos (`typer`, `pydantic`, `rich`, `hydra`) desde el día 1:_ Añade superficie de dependencias innecesaria y riesgo de incompatibilidad temprana con Python 3.15+ sin justificación validada.
