# Manual Metodológico de Git Workflow Integrado con Spec-Driven Development (SDD)

## 1. Principios de Gobernanza en Control de Versiones

### 1.1 El Modelo _Spec-Anchored_ como Eje Rector

El Desarrollo Basado en Especificaciones (_Spec-Driven Development_ - SDD) redefine la relación jerárquica entre la especificación funcional y el código fuente ejecutable. En los paradigmas tradicionales de desarrollo, el código asume el rol de verdad fáctica mientras que la documentación técnica opera como un registro secundario propenso a la desincronización y a la obsolescencia (_intent drift_).

Bajo este estándar metodológico, el principio estructural innegociable es el modelo **Spec-Anchored** (Especificación Anclada):

- **Coexistencia y Evolución Sincronizada:** La especificación y el código fuente conviven dentro del mismo árbol del repositorio bajo control de versiones distribuido. Ambos evolucionan de manera coordinada y atómica dentro del grafo acíclico dirigido (DAG) de Git.
- **Doble Fuente de Verdad con Precedencia de la Especificación:** Si bien ambos elementos residen en el mismo historial, **la especificación manda sobre el código**. Ante cualquier discrepancia entre lo estipulado en una especificación funcional aprobada y el comportamiento del software, el código fuente es el artefacto que se encuentra formalmente defectuoso y DEBE ser rectificado para restablecer la convergencia.

```text
       ESPECTRO DE GOBERNANZA Y AUTORIDAD DE LA ESPECIFICACIÓN
┌────────────────────────┐ ┌─────────────────────────┐ ┌────────────────────────┐
│ Spec-First             │ │ Spec-Anchored (ESTÁNDAR)│ │ Spec-as-Source         │
├────────────────────────┤ ├─────────────────────────┤ ├────────────────────────┤
│ • Guía el inicio.      │ │ • Spec y código conviven│ │ • Spec es el único     │
│ • La spec se abandona. │ │   en Git (DAG).         │ │   artefacto editado.   │
│ • El código manda.     │ │ • Doble fuente de verdad│ │ • Código generado      │
│ • Alto riesgo de drift.│ │ • Nulo riesgo de drift. │ │   al 100% de forma pura│
└────────────────────────┘ └─────────────────────────┘ └────────────────────────┘
```

### 1.2 La Especificación como Fuente Primaria en el Historial Topológico

Toda alteración en el comportamiento del sistema DEBE ser precedida por un registro inmutable en Git que documente la intención del cambio. Los contratos de interfaz, modelos de datos, reglas de negocio y restricciones no funcionales adquieren validez técnica únicamente tras quedar asentados en el árbol de trabajo mediante objetos commit trazables.

El historial de Git no es un simple volcado cronológico de líneas de texto modificadas; representa el libro contable de la evolución de los requisitos. Por ende, cualquier modificación en la especificación DEBE registrarse con autores identificables, firmas criptográficas y referencias inequívocas antes de habilitar la escritura de código.

### 1.3 Prohibición Estricta de Código Huérfano o No Especificado

Queda categóricamente prohibida la incorporación o permanencia de código huérfano en el repositorio:

1. **Regla de No Huérfanos:** NO DEBE introducirse ninguna función, clase, migración de base de datos, adaptador de persistencia o punto de enlace de comunicación que no responda directamente a una cláusula funcional formalmente aprobada.
2. **Rechazo por Desviación de Intención:** Todo commit en una rama de trabajo que contenga lógica no rastreable hasta un requisito funcional, caso borde o criterio de aceptación DEBE ser rechazado en las compuertas de verificación y purgado antes de cualquier fusión.
3. **Invariante de Precedencia Temporal:** Ningún commit con código ejecutable de producción puede poseer una marca de tiempo o un orden topológico anterior al commit que formaliza la especificación funcional que lo autoriza.

### 1.4 Segregación de Roles en el Árbol de Trabajo (RBAC Agéntico/Humano)

Para erradicar el conflicto de interés («juez y parte»), el control de acceso y modificación sobre el árbol de trabajo se rige por el principio de menor privilegio:

- **Rol Planificador / Diseñador:** Permiso de escritura confinado exclusivamente al directorio de especificaciones funcionales (`specs/`) y directivas de arquitectura; prohibición de alterar código ejecutable (`src/`) o suites de pruebas (`tests/`).
- **Rol Implementador:** Permiso de escritura restringido a las rutas de código autorizadas en el plan técnico y a la actualización de casillas de progreso en las tareas de trabajo; prohibición absoluta de auditarse a sí mismo o modificar las cláusulas rectoras de la especificación.
- **Rol Auditor Independiente:** Entorno de **estricta solo lectura** sobre el código fuente de producción y las pruebas; permiso de escritura confinado únicamente a la emisión del reporte formal de validación y convergencia.

---

## 2. Topología de Ramas y Nomenclatura Estándar

### 2.1 Rama Base Protegida (`main` / `trunk`)

La rama base constituye la referencia lineal y canónica del estado estable del sistema:

- **Protección Estructural Total:** Los commits directos sobre la rama base están técnicamente bloqueados mediante mecanismos de control centralizados o ganchos de servidor (_pre-receive hooks_).
- **Integración Fuera de Banda:** Ningún cambio puede integrarse en la rama base sin haber superado de forma determinista la totalidad de las compuertas de calidad (G1–G5) y los pipelines de verificación continua.
- **Invariante de Verificabilidad:** Cada nodo commit en la rama base DEBE compilar limpiamente y aprobar la totalidad de las suites de prueba de regresión.

### 2.2 Ramas de Incremento Vinculadas a `SPEC-XXX`

Todo desarrollo se aísla en ramas efímeras de trabajo derivadas directamente de la punta (_tip_) de la rama base protegida:

- **Vinculación Unívoca con Metadatos:** Cada rama de incremento DEBE reflejarse en los metadatos de cabecera (_YAML frontmatter_) de la especificación funcional activa (`specs/SPEC-XXX/spec.md`) en el campo canónico `branch`.
- **Estándar Universal de Nomenclatura:** La nomenclatura de las ramas es estrictamente semántica y agnóstica:
  - `feat/SPEC-XXX-slug-descriptivo`
  - `fix/SPEC-XXX-slug-descriptivo`
  - `refactor/SPEC-XXX-slug-descriptivo`
  - Donde `SPEC-XXX` es el identificador correlativo inmutable del incremento y `slug-descriptivo` define en minúsculas y separado por guiones la capacidad funcional abordada.

### 2.3 Política de Aislamiento y Árboles de Trabajo Dedicados (_Worktrees_)

Para garantizar que múltiples líneas de desarrollo concurrentes no corrompan el estado intermedio de otros incrementos, se establecen directivas de aislamiento topológico:

- **Aislamiento por Árbol de Trabajo:** Se DEBE asignar un árbol de trabajo independiente (_linked worktree_) a cada rama de trabajo activa. Esto previene interferencias cruzadas en archivos sin seguimiento, archivos de entorno local o cachés de compilación.
- **Prohibición de Contaminación Cruzada:** Una rama de incremento NO DEBE incorporar cambios funcionales ajenos al alcance formal delimitado en el documento `spec.md` correspondiente.
- **Mantenimiento Local Lineal:** Para absorber cambios concurrentes de la rama base antes de la revisión final, se RECOMIENDA el refresco mediante rebase interactivo local (`git pull --rebase` o `git rebase`), preservando la limpieza semántica pero manteniendo intactos los pasos de validación.

---

## 3. Mapeo del Ciclo de Vida SDD y Operaciones Git

A continuación se detalla la correspondencia unívoca entre las 7 Etapas del Ciclo de Vida SDD, los estados de la especificación, las compuertas de calidad (Gates G1 a G6) y las operaciones deterministas ejecutadas en el repositorio Git:

| Etapa SDD                                                               | Estado de la Spec                                                | Quality Gate                                                                               | Operaciones Git en el Repositorio                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | Metadatos y Estándar de Commit                                                                                                                                                                                                                                                                              |
| :---------------------------------------------------------------------- | :--------------------------------------------------------------- | :----------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Etapa 1: Constitución y Gobernanza Base**                             | N/A (Raíz del proyecto)                                          | N/A                                                                                        | Inicialización del repositorio (`git init`), establecimiento de directivas (`constitution.md`, `AGENTS.md`), bloqueo de rama base y configuración de ganchos (_hooks_) de validación sintáctica.                                                                                                                                                                                                                                                                                                                                                                                                               | Commit inicial en rama base:<br>`chore(governance): initialize repository constitution and baseline guardrails`                                                                                                                                                                                             |
| **Etapa 2: Especificación Funcional (Specify)**                         | `draft`                                                          | N/A                                                                                        | Creación de la rama de trabajo aislada desde la rama base protegida: `git checkout -b feat/SPEC-XXX-slug`. Creación del directorio `specs/SPEC-XXX/` y redacción de `spec.md` con requisitos formales EARS.                                                                                                                                                                                                                                                                                                                                                                                                    | Commits sobre la rama de trabajo:<br>`docs(spec): draft initial requirements for SPEC-XXX`<br>Trailers RFC 822: `Spec-ID: SPEC-XXX`                                                                                                                                                                         |
| **Etapa 3: Clarificación y Auditoría (Clarify)**                        | `draft` $\rightarrow$ `clarified`                                | **Gate G1** (Aprobación del Propietario)                                                   | Detección de ambigüedades en `clarify.md`, aplicación de parches de texto trazables en `spec.md` cubriendo casos borde y criterios de aceptación. El Propietario firma la casilla `[x] G1: Approved` en la sección protegida de `spec.md`.                                                                                                                                                                                                                                                                                                                                                                     | Commit de cierre de clarificación:<br>`docs(spec): clarify ambiguous requirements and approve G1`<br>Trailers: `Spec-ID: SPEC-XXX`, `Approved-By: Owner`                                                                                                                                                    |
| **Etapa 4: Planificación Técnica (Plan)**                               | `planned`                                                        | Condición G1 aprobada                                                                      | Confinado en `specs/SPEC-XXX/plan.md`. Diseño de contratos, interfaces, esquemas de datos y matrices de seguridad de componentes.                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | `docs(plan): define technical architecture and interface contracts`                                                                                                                                                                                                                                         |
| **Etapa 5: Descomposición en Tareas (Tasks)**                           | `tasked`                                                         | **Gate G2** (Verificación Estructural)                                                     | Redacción de `specs/SPEC-XXX/tasks.md` con tareas atómicas acíclicas (`T-001` a `T-nnn`) de 15 a 30 minutos. Comprobación determinista automatizada de esquemas, dependencias y cobertura 100% (`RF/CB` $\rightarrow$ `CA` $\rightarrow$ `T`). Transición a `implementing`.                                                                                                                                                                                                                                                                                                                                    | `docs(tasks): define atomic implementation graph for SPEC-XXX`<br>Trailers: `Spec-ID: SPEC-XXX`, `Gate-G2: Verified`                                                                                                                                                                                        |
| **Etapa 6: Implementación Guiada por Pruebas (Implement)**              | `implementing` $\rightarrow$ `implemented`                       | **Gate G3** (Verificación TDD de Ejecución)                                                | Bucle TDD estricto tarea por tarea (`T-xxx`):<br>1. Rojo: Autoría de la prueba fallida en `tests/` $\rightarrow$ commit atómico.<br>2. Verde: Código mínimo de producción en `src/` $\rightarrow$ commit atómico.<br>3. Refactor: Optimización conservando suite en verde $\rightarrow$ commit atómico.<br>Transcripción de salida literal en `tasks.md` y marcado `- [x]`.                                                                                                                                                                                                                                    | Commits atómicos estructurados (Conventional Commits 1.0.0):<br>`test(scope): add failing baseline for T-001`<br>`feat(scope): implement logic satisfying T-001`<br>`refactor(scope): streamline code structure`<br>Trailers obligatorios: `Spec-ID: SPEC-XXX`, `Task-ID: T-001`, `Requirement-Ref: RF-001` |
| **Etapa 7: Validación, Convergencia y Liberación (Validate & Release)** | `implemented` $\rightarrow$ `validated` $\rightarrow$ `released` | **Gate G4** (Auditoría)<br>**Gate G5** (Fusión Base)<br>**Gate G6** (Liberación Inmutable) | 1. Auditoría independiente de solo lectura: ejecución de matriz de trazabilidad y emisión de `validation_report.md` con dictamen `CONVERGIDO`. El Propietario aprueba Gate G4.<br>2. Apertura de solicitud de integración; evaluación virtual fuera de banda (`git merge-tree`) y ejecución de CI estricto.<br>3. Gate G5: Fusión obligatoria sin avance rápido (`git merge --no-ff`), verificación post-fusión limpia y eliminación de la rama de trabajo.<br>4. Gate G6: Actualización de `CHANGELOG`, actualización del índice maestro a `released` y emisión de etiqueta anotada inmutable (`git tag -a`). | Commit de integración (Gate G5):<br>`Merge branch 'feat/SPEC-XXX-slug' into main`<br>Commit de release (Gate G6):<br>`chore(release): vX.Y.Z [SPEC-XXX]`<br>Etiqueta anotada criptográfica: `vX.Y.Z`                                                                                                        |

---

## 4. Protocolo de Integración y Liberación

### 4.1 Reglas Normativas de Gate G5: Integración en Rama Base

La integración de una rama de incremento en la rama base protegida representa un hito irreversible de consolidación topológica. DEBE cumplirse estrictamente el siguiente protocolo:

- **Condición Previa Innegociable:** El incremento DEBE encontrarse en estado `validated`, habiendo obtenido formalmente el dictamen `CONVERGIDO` en `validation_report.md` y la rúbrica aprobatoria de **Gate G4** por el Propietario en `spec.md`. Queda prohibido integrar cualquier incremento en estado `NO CONVERGIDO`.
- **Pre-evaluación en Memoria (_Dry-Run_):** Antes de invocar la fusión en disco, los mecanismos de integración continua o el orquestador DEBEN ejecutar una pre-evaluación virtual mediante:
  ```bash
  git merge-tree $(git merge-base HEAD feat/SPEC-XXX-slug) HEAD feat/SPEC-XXX-slug
  ```
  Esta primitiva evalúa de forma determinista la ausencia de colisiones textuales sin mutar el árbol de trabajo ni el índice.
- **Fusión Obligatoria Sin Avance Rápido (`--no-ff`):**
  - Queda terminantemente PROHIBIDO el uso de fusiones con avance rápido (_fast-forward_) o de aplastamiento (_squash merge_) sobre la rama base.
  - **Justificación Topológica:** El avance rápido (`--ff-only`) destruye la frontera histórica del incremento, colapsando los commits individuales en la línea de tiempo principal y borrando la evidencia del aislamiento. Por su parte, el _squash_ destruye la trazabilidad granular de las pruebas intermedias de TDD requeridas para operaciones automáticas de bisección (`git bisect`).
  - **Comando Normativo:** La integración DEBE ejecutarse generando explícitamente un nodo de fusión con doble padre:
    ```bash
    git checkout main
    git merge --no-ff --no-commit feat/SPEC-XXX-slug
    ```
- **Verificación Estricta en Pipeline Continuo:** El árbol resultante de la integración DEBE compilar limpiamente y aprobar la totalidad de las suites de prueba de contratos, integración y rendimiento con código de salida `0`. Una vez verificado:
  ```bash
  git commit -m "Merge branch 'feat/SPEC-XXX-slug' into main"
  ```
- **Limpieza Inmediata de Ramas Efímeras:** Inmediatamente después de confirmada la fusión en la rama base, la rama de trabajo local y remota DEBE ser eliminada para preservar la claridad del DAG:
  ```bash
  git branch -d feat/SPEC-XXX-slug
  ```
  Y en caso de existir árbol de trabajo secundario vinculado (_worktree_), este DEBE retirarse limpiamente mediante `git worktree remove` y `git worktree prune`.

### 4.2 Reglas Normativas de Gate G6: Etiquetado Inmutable y Registro de Cambios

La compuerta **Gate G6** confiere el estado terminal `released` a los incrementos integrados, gobernando la liberación formal del sistema:

- **Autorización Formal del Propietario:** El Propietario del Producto autoriza formalmente la liberación tras verificar que no existen hallazgos abiertos en los reportes de auditoría.
- **Actualización de Documentos de Entrega:**
  - **Registro de Cambios (_CHANGELOG_):** Se traslada la sección de cambios no liberados (_Unreleased_) a un bloque versionado bajo el estándar de Versionamiento Semántico (_SemVer 2.0.0_: `MAJOR.MINOR.PATCH`), categorizando los commits según su impacto (`feat` $\rightarrow$ Minor, `fix` $\rightarrow$ Patch, `!` o `BREAKING CHANGE` $\rightarrow$ Major).
  - **Índice Maestro de Incrementos:** El estado de `SPEC-XXX` en el índice central del proyecto transiciona a `released`.
- **Generación de Etiqueta Anotada e Inmutable (_Annotated Tag_):**
  - Queda terminantemente PROHIBIDO el uso de etiquetas ligeras (_lightweight tags_) para marcar versiones de producción.
  - **Primitiva Obligatoria:** Se DEBE crear un objeto de etiqueta anotado completo en la base de datos de Git, conteniendo mensaje formal, metadatos del autor, fecha y firma criptográfica verificable:
    ```bash
    git tag -a vX.Y.Z -m "Release vX.Y.Z: Incarnating SPEC-XXX"
    ```
  - **Inmutabilidad de la Referencia:** Las etiquetas publicadas en los repositorios centrales se consideran estrictamente inmutables; queda prohibido forzar la sobreescritura (`git tag -f`) o reubicación de una etiqueta de versión existente.

### 4.3 Manejo de Excepciones, Reaperturas y Transiciones Hacia Atrás

El avance a través del ciclo SDD es determinista y secuencial. Sin embargo, ante anomalías, se DEBEN aplicar rigurosamente los siguientes protocolos de excepción:

- **Reapertura Técnica Post-Validación (Transición T9: `validated` $\rightarrow$ `implementing`):** Si tras emitirse el dictamen de validación se detecta un defecto técnico que no altera las reglas de negocio, el Propietario documenta la justificación, se incrementa la versión menor de la especificación funcional (ej. de `1.0.0` a `1.1.0`), y la rama retorna a la Etapa 6 para reejecutar el ciclo TDD y someterse a una nueva auditoría independiente.
- **Reapertura por Cambio de Requisitos (Transición T11: Estado Avanzado $\rightarrow$ `draft`):** Si durante la planificación, ejecución de tareas, implementación o validación surge un cambio sustancial en las reglas de dominio o alcance de negocio, **la especificación regresa automáticamente al estado `draft`**. Esta regresión **anula de forma inmediata la compuerta Gate G1**. Queda estrictamente bloqueado cualquier trabajo de código o diseño hasta que se reabra el ciclo de clarificación (`clarify.md`), se apliquen los parches a `spec.md` y se obtenga una nueva firma de Gate G1 por el Propietario.
- **Estados Terminales Excepcionales:** Si un incremento es descartado por redundancia, transiciona a `superseded`, vinculando obligatoriamente en su cabecera el identificador del nuevo incremento que lo sustituye. Si se abandona por inviabilidad económica o técnica, transiciona al estado `cancelled` mediante justificación rubricada por el Propietario. En ambos casos, la rama de trabajo asociada se elimina sin fusionar.

---

## 5. Diagrama Topológico ASCII del Flujo Integral Git-SDD

El siguiente diagrama ilustra la topología del grafo acíclico dirigido (DAG) de Git, mostrando la segregación de ramas, el ciclo de vida de los artefactos, los commits atómicos de TDD y las compuertas de calidad desde `draft` hasta el release final inmutable:

```text
========================================================================================================================
                                GRAFO TOPOLÓGICO GIT & SDD WORKFLOW (DAG)
========================================================================================================================

RAMA BASE
PROTEGIDA (main)
  ●───────────────────────────────────────────────────────────────────────────────────────────●───────────────────● (v1.0.0)
 (Base Tip)  \                                                                               / [Gate G5]         │ [Gate G6]
              \ [git checkout -b feat/SPEC-001-engine]                                      / [git merge --no-ff]│ [git tag -a]
               \                                                                           /                     │
RAMA DE         ▼                                                                         /                      ▼
TRABAJO        (A)────────(B)───────[G1]───────(C)───────(D)───────[G2]──────(E)──(F)──(G)──[G3]──(H)───[G4]────/
(feat/SPEC-001) draft   clarified   APROBADA  plan.md   tasks.md  VERIFICADA  RED  GRN REF        AUDIT APROBADA

               │                                                 │           │           │   │         │
               └── ETAPA 2 & 3: ESPECIFICACIÓN Y CLARIFICACIÓN ──┘           │           │   │         │
                   • spec.md (EARS)                                          │           │   │         │
                   • clarify.md (Parches trazables)                          │           │   │         │
                   • Gate G1: Firma del Propietario                          │           │   │         │
                                                                             │           │   │         │
                                                                             └── ETAPA 4 & 5: ARQUITECTURA TÉCNICA
                                                                                 • plan.md (Contratos y esquemas)
                                                                                 • tasks.md (Desglose T-001..T-nnn)
                                                                                 • Gate G2: Verificación determinista (0)
                                                                                             │
                                                                                             ▼
                                                                             ETAPA 6: IMPLEMENTACIÓN ATÓMICA TDD
                                                                             • Commit (E) RED: Prueba fallida en tests/
                                                                             • Commit (F) GREEN: Código en src/
                                                                             • Commit (G) REFACTOR: Limpieza de diseño
                                                                             • Trailers RFC 822 (Spec-ID, Task-ID)
                                                                             • Gate G3: Suites en verde y casillas [x]
                                                                                             │
                                                                                             ▼
                                                                             ETAPA 7: VALIDACIÓN Y CONVERGENCIA
                                                                             • Commit (H): validation_report.md
                                                                             • Dictamen: CONVERGIDO (Auditor de solo lectura)
                                                                             • Gate G4: Aprobación formal del Propietario
                                                                                             │
                                                                                             ▼
                                                                             GATE G5: INTEGRACIÓN SIN AVANCE RÁPIDO
                                                                             • git merge-tree (Pre-vuelo virtual sin colisión)
                                                                             • git merge --no-ff (Commit de fusión de 2 padres)
                                                                             • Pipeline CI estricto aprobado (Exit code 0)
                                                                             • git branch -d feat/SPEC-001-engine (Limpieza)
                                                                                             │
                                                                                             ▼
                                                                             GATE G6: LIBERACIÓN FORMAL INMUTABLE
                                                                             • Actualización de CHANGELOG y status: released
                                                                             • git tag -a v1.0.0 -m "Release v1.0.0"
========================================================================================================================
```

---

## 6. Lista de Verificación Operativa para Auditoría y Despliegue

Antes de autorizar la transición de un incremento a producción, el equipo de ingeniería y los evaluadores DEBEN comprobar cada uno de los siguientes puntos:

- [ ] **Alineación Constitucional:** La especificación respeta los principios innegociables de `constitution.md` y no vulnera el aislamiento del dominio ni las restricciones de dependencias.
- [ ] **Trazabilidad Bidireccional en Git:** Cada commit de código en la rama de incremento cuenta con sus metadatos RFC 822 vinculados a los identificadores `Spec-ID` y `Requirement-Ref`.
- [ ] **Gate G1 Rubricada:** La especificación funcional cuenta con la aprobación formal del Propietario del Producto registrada en `spec.md` antes de cualquier commit en `src/`.
- [ ] **Gate G2 Determinista:** La descomposición de tareas en `tasks.md` es acíclica, respeta los tiempos de atomicidad y cubre el 100% de los criterios de aceptación.
- [ ] **Disciplina TDD Verificada:** Los commits evidencian la alternancia estricta entre la autoría de pruebas unitarias fallidas (`RED`) e implementación de código (`GREEN`).
- [ ] **Independencia del Auditor (Gate G4):** El archivo `validation_report.md` fue emitido por un rol evaluador que no modificó archivos en `src/` ni `tests/`, emitiendo el dictamen formal `CONVERGIDO`.
- [ ] **Integración `--no-ff` (Gate G5):** La incorporación a la rama base preserva el historial topológico mediante un commit con doble padre y verificación limpia del pipeline.
- [ ] **Liberación Semántica e Inmutable (Gate G6):** El registro de cambios (`CHANGELOG`) refleja la versión exacta según SemVer 2.0.0 y se ha fijado una etiqueta anotada criptográfica inmutable en la rama base.
