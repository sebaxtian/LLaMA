# Estándar de Gobernanza de Repositorio, Protección de Ramas y Control de Acceso (RBAC) Agéntico en Git

## 1. Reglas de Protección de la Rama Base (`main` / `trunk`)

La rama base protegida representa la verdad canónica del sistema y el activo de mayor criticidad en el ciclo de vida del software. Todo repositorio gobernado bajo la metodología _Spec-Driven Development_ (SDD) DEBE aplicar invariantes criptográficas y estructurales sobre la rama base a través de políticas centrales de control y ganchos de servidor (_server-side pre-receive/update hooks_).

```text
                    INVARIANTES DE PROTECCIÓN DE LA RAMA BASE
┌─────────────────────────────────────────────────────────────────────────┐
│ 1. BLOQUEO TOTAL DE ESCRITURA DIRECTA                                   │
│    Rechazo estricto de commits directos: ref/heads/main es inmutable    │
│    frente a push sin solicitud formal de integración.                   │
├─────────────────────────────────────────────────────────────────────────┤
│ 2. PROHIBICIÓN DE AVANCE RÁPIDO (--no-ff OBLIGATORIO)                   │
│    Preservación del nodo de bifurcación con doble padre (2-parent DAG). │
│    Prohibición de fast-forward (--ff-only) y aplastamiento (squash).    │
├─────────────────────────────────────────────────────────────────────────┤
│ 3. FIRMAS Y APROBACIONES HUMANAS VINCULANTES (GATES G1, G4, G6)         │
│    Verificación criptográfica de rúbrica del Propietario en metadatos.  │
│    Ningún agente autónomo puede autofirmar compuertas de gobernanza.    │
├─────────────────────────────────────────────────────────────────────────┤
│ 4. BARRERA DETERMINISTA DE INTEGRACIÓN CONTINUA (CI GATE G5)            │
│    Bloqueo absoluto si cualquier verificación estática, suite TDD o     │
│    matriz de trazabilidad retorna un código de salida distinto de 0.    │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.1 Prohibición Estricta de Commits Directos y Reescritura de Historial

- **Bloqueo de Commits Directos:** Queda terminantemente PROHIBIDO realizar operaciones directas de `git push` sobre la rama base. Todo cambio funcional, arquitectónico o de configuración DEBE originarse en una rama de incremento aislada (`feat/SPEC-XXX-slug`) y canalizarse a través de una solicitud formal de revisión e integración.
- **Prohibición de Reescritura de Historia:** El servidor Git DEBE rechazar de manera irrevocable cualquier intento de actualización forzada (`git push --force` o `git push --force-with-lease`) sobre la rama base o ramas protegidas. Las primitivas de reescritura (`git rebase`, `git commit --amend`, `git reset`) están confinadas de forma exclusiva al árbol de trabajo local no publicado.

### 1.2 Prohibición de Fusiones con Avance Rápido (_Fast-Forward_) y Aplastamiento (_Squash_)

La integración en la compuerta Gate G5 DEBE ejecutarse obligatoriamente mediante una fusión sin avance rápido (`git merge --no-ff`):

- **Preservación de la Frontera del Incremento:** Una fusión _fast-forward_ colapsa la secuencia de commits dentro de la línea temporal de la rama base, destruyendo la frontera que delimita cuándo comenzó, se aisló y culminó un incremento `SPEC-XXX`.
- **Prohibición de _Squash Merge_:** Queda prohibido aplastar los commits del incremento en un único nodo durante la integración en la rama base. El _squash_ erradica la evidencia auditable de la tríada TDD (_Rojo-Verde-Refactor_) y anula la capacidad técnica de ejecutar bisecciones automáticas (`git bisect`) para aislar regresiones finas en componentes específicos.
- **Invariante Topológica:** Cada incremento integrado DEBE generar un commit de fusión explícito con al menos dos padres: el vértice anterior de la rama base (Padre 1) y el commit terminal auditado de la rama de incremento (Padre 2).

### 1.3 Rúbricas Humanas Obligatorias en Compuertas Críticas (G1, G4 y G6)

La autonomía agéntica en SDD está subordinada a la supervisión humana (_Human-in-the-Loop Governance_). Los ganchos de validación del servidor DEBEN verificar la presencia de firmas criptográficas o marcas formales aprobadas por el Propietario del Producto en los metadatos de la especificación:

1. **Gate G1 (Aprobación de Requisitos):** Verificación de la rúbrica `[x] G1: Approved` y la clave `Approved-By: <owner>` en `specs/SPEC-XXX/spec.md`. Sin esta firma previa, se rechaza cualquier commit que intente modificar rutas de código ejecutable (`src/`).
2. **Gate G4 (Convergencia y Auditoría):** Validación de la rúbrica humana sobre el informe emitido por el auditor (`specs/SPEC-XXX/validation_report.md` con veredicto `CONVERGIDO`).
3. **Gate G6 (Autorización de Liberación):** Autorización formal inmutable requerida para la creación de la etiqueta anotada de versión (`vX.Y.Z`) y el cierre a estado `released` en el índice maestro.

### 1.4 Barrera Determinista de Integración Continua (Gate G5)

La ejecución del pipeline automatizado sobre la integración virtual (`git merge-tree`) DEBE ser completamente determinista:

- El proceso de verificación continua DEBE ejecutar suites completas de pruebas unitarias, contratos de interfaz, análisis de seguridad estático y validación de esquemas.
- Si cualquier comando arroja un código de salida distinto de cero (`exit code != 0`), la fusión se aborta de inmediato y la referencia de la rama base permanece inalterada.

---

## 2. Matriz de Control de Acceso Basado en Roles (RBAC) Agéntico en el Árbol de Trabajo

Para evitar la contaminación cruzada y erradicar el conflicto de interés donde un agente valida o autoriza su propio código, el árbol de trabajo de Git se segmenta mediante políticas estrictas de control de acceso por rutas de archivos (_path-based access control_).

```text
                    SEGREGACIÓN DE RUTAS EN EL ÁRBOL GIT
                      ┌───────────────────────────────┐
                      │       ÁRBOL DE TRABAJO        │
                      └───────────────┬───────────────┘
            ┌─────────────────────────┼─────────────────────────┐
            ▼                         ▼                         ▼
    ROL PLANIFICADOR          ROL IMPLEMENTADOR            ROL AUDITOR
   (specs/SPEC-XXX/)       (src/ + tests/ + tasks)    (validation_report.md)
   ─────────────────       ───────────────────────    ──────────────────────
   • spec.md               • src/** (código)          • SOLO LECTURA en:
   • clarify.md            • tests/** (suites)          - specs/ (excepto reporte)
   • plan.md               • tasks.md (marcado [x])     - src/
   • tasks.md (diseño)     • PROHIBIDO: specs/          - tests/
   • PROHIBIDO: src/, tests/                          • ESCRITURA ÚNICA:
                                                        validation_report.md
```

### 2.1 Matriz Normativa de Permisos por Ruta

| Ruta / Patrón en el Repositorio       |    Rol Planificador / Arquitecto     |               Rol Implementador / Coder               |          Rol Auditor Independiente          |
| :------------------------------------ | :----------------------------------: | :---------------------------------------------------: | :-----------------------------------------: |
| `constitution.md`, `AGENTS.md`        |             Solo Lectura             |                     Solo Lectura                      |                Solo Lectura                 |
| `specs/SPEC-XXX/spec.md`              |  **Lectura / Escritura** (hasta G1)  |                     Solo Lectura                      |                Solo Lectura                 |
| `specs/SPEC-XXX/clarify.md`           |  **Lectura / Escritura** (Etapa 3)   |                     Solo Lectura                      |                Solo Lectura                 |
| `specs/SPEC-XXX/plan.md`              |  **Lectura / Escritura** (Etapa 4)   |                     Solo Lectura                      |                Solo Lectura                 |
| `specs/SPEC-XXX/tasks.md`             | **Lectura / Escritura** (Estructura) |   **Escritura Restringida** (solo marcado `- [x]`)    |                Solo Lectura                 |
| `src/**` (Código de Producción)       |      **PROHIBIDO (Sin Acceso)**      | **Lectura / Escritura** (Etapa 6, TDD Verde/Refactor) |          **ESTRICTA SOLO LECTURA**          |
| `tests/**` (Suites de Prueba)         |      **PROHIBIDO (Sin Acceso)**      |      **Lectura / Escritura** (Etapa 6, TDD Rojo)      |          **ESTRICTA SOLO LECTURA**          |
| `specs/SPEC-XXX/validation_report.md` |             Solo Lectura             |                     Solo Lectura                      | **Lectura / Escritura** (Exclusivo Etapa 7) |
| `CHANGELOG.md`                        |             Solo Lectura             |                     Solo Lectura                      |     Solo Lectura (Solo Orquestador G6)      |

### 2.2 Protocolo de Aislamiento y Entorno de Solo Lectura para la Auditoría

Durante la Etapa 7 (Validate & Release), el rol Auditor Independiente evalúa la convergencia entre la especificación y el código. Para garantizar la pureza del dictamen:

1. **Entorno Desacoplado:** La auditoría DEBE ejecutarse en un árbol de trabajo clonado o aislado (_detached worktree_ o contenedor efímero) donde los permisos del sistema de archivos sobre `src/`, `tests/` y los documentos base de `specs/` estén montados en modo de **estricta solo lectura** (`read-only`).
2. **Invarianza del Árbol:** Antes de emitir el reporte, el mecanismo de control DEBE verificar que el comando:
   ```bash
   git diff-index --quiet HEAD -- src/ tests/ specs/SPEC-XXX/spec.md specs/SPEC-XXX/plan.md
   ```
   retorne `0`. Cualquier alteración, ajuste sintáctico o "corrección menor" efectuada por el auditor sobre el código o las pruebas invalida el proceso de auditoría y provoca la expulsión inmediata de la compuerta.
3. **Escritura Confinada:** El auditor únicamente tiene habilitada la creación o mutación del archivo `specs/SPEC-XXX/validation_report.md`.

---

## 3. Controles Automatizados Previos a la Integración

Los controles de calidad se ejecutan en dos anillos de contención: el **anillo local** (mediante ganchos del lado del cliente) y el **anillo centralizado** (mediante ganchos de servidor y pipelines de verificación previa a la fusión).

```text
                    ARQUITECTURA DE CONTENCIÓN EN DOS ANILLOS
┌─────────────────────────────────┐     ┌─────────────────────────────────┐
│ ANILLO LOCAL (CLIENTE)          │     │ ANILLO CENTRAL (SERVIDOR)       │
│ Ganchos: pre-commit/commit-msg  │────▶│ Ganchos: pre-receive/update     │
├─────────────────────────────────┤     ├─────────────────────────────────┤
│ • Linter y formateo sintáctico. │     │ • Verificación firma Gate G1.   │
│ • Formato RFC 822 en mensaje.   │     │ • Matriz RF/CB ➔ CA ➔ T (100%). │
│ • Ejecución suite TDD rápida.   │     │ • RBAC por rutas modificadas.   │
│ • Bloqueo de archivos ajenos.   │     │ • Pipeline CI limpio (Gate G5). │
└─────────────────────────────────┘     └─────────────────────────────────┘
```

### 3.1 Validaciones en el Anillo Local (`pre-commit` y `commit-msg`)

- **Inspección de Mensajes de Commit (`commit-msg`):** Un gancho intercepta el mensaje del commit validando de forma determinista:
  - Formato imperativo en inglés bajo Conventional Commits 1.0.0 (`test(...)`, `feat(...)`, `fix(...)`, `docs(...)`).
  - Presencia obligatoria de los trailers estructurados RFC 822: `Spec-ID`, `Task-ID` y `Requirement-Ref`.
- **Análisis Estático y Linters (`pre-commit`):**
  - Análisis sintáctico estático y comprobación de tipos sin tolerar advertencias (_zero-warning policy_).
  - Detección de marcadores residuales de resolución de conflictos (`<<<<<<<`, `=======`).
  - Verificación de no inclusión de secretos, certificados o credenciales en el índice de Git (`git diff --cached`).
- **Verificación de Modificaciones no Autorizadas:** El gancho de cliente inspecciona los archivos en tránsito mediante `git diff --cached --name-only`. Si el commit proviene del Implementador y contiene cambios dentro de `specs/SPEC-XXX/spec.md` (excepto `tasks.md`), el commit es rechazado inmediatamente.

### 3.2 Validaciones Centralizadas en Servidor (`pre-receive`)

El gancho de servidor central (`pre-receive`) constituye la barrera definitiva de gobernanza y no puede ser omitido por los usuarios (`--no-verify` no tiene efecto en el servidor). Valida las siguientes reglas:

```text
                    ALGORITMO DETERMINISTA DEL GANCHO PRE-RECEIVE
Entrada:
  │
  ├─► ¿ref-name == "refs/heads/main"?
  │    ├─► SI: ¿Es una fusión --no-ff con 2 padres aprobada en G5?
  │    │    ├─► NO ──▶ RECHAZAR PUSH (Direct push / fast-forward prohibido)
  │    │    └─► SI ──▶ CONTINUAR
  │    └─► NO: CONTINUAR (Rama de incremento)
  │
  ├─► ¿Hay código modificado en src/ o tests/?
  │    └─► SI: ¿Existe commit previo con Gate G1 aprobado en spec.md?
  │         ├─► NO ──▶ RECHAZAR PUSH (Violación Spec-Anchored: código huérfano)
  │         └─► SI ──▶ CONTINUAR
  │
  ├─► ¿El commit proviene del rol Auditor?
  │    └─► SI: ¿Modificó algún archivo fuera de validation_report.md?
  │         ├─► SI ──▶ RECHAZAR PUSH (Violación RBAC: auditor no escribe código)
  │         └─► NO ──▶ CONTINUAR
  │
  └─► ACEPTAR PUSH (Código de salida 0)
```

1. **Verificación de Cobertura Estructural Bidireccional:** Comprueba que la matriz de trazabilidad contenida en `tasks.md` posea cobertura matemática del 100%:
   $$\text{Requisitos Funcionales (RF)} + \text{Casos Borde (CB)} \implies \text{Criterios de Aceptación (CA)} \implies \text{Tareas (T)}$$
   Si existe un requisito funcional sin criterio de aceptación, o un criterio de aceptación sin tarea asignada, el envío es rechazado.
2. **Bloqueo por Inversión Topológica (Código sin Gate G1):** El gancho analiza la historia de la rama. Si existen modificaciones sobre archivos dentro de `src/`, el servidor rastrea hacia atrás en el DAG buscando el commit que rubricó Gate G1 en `spec.md`. Si el commit de aprobación no existe o posee una marca temporal posterior a los commits de código, el push es bloqueado con error de gobernanza.
3. **Invariante de Tareas Atómicas:** Comprueba que cada tarea `T-xxx` cuente con su evidencia verificable en los trailers de commit y que no existan más de 500 líneas modificadas en un único commit atómico de implementación.

---

## 4. Catálogo de Antipatrones Críticos en Git y Mecanismos Preventivos

Los siguientes antipatrones representan degradaciones severas del flujo de ingeniería en entornos gobernados por agentes de software. Cada uno cuenta con un mecanismo técnico preventivo ineludible:

```text
                         CATÁLOGO DE ANTIPATRONES SDD
┌─────────────────────────┬─────────────────────────┬─────────────────────────┐
│ FUSIÓN CONTAMINADA      │ AUDITOR CONFLICTIVO     │ INVERSIÓN ESPECIFICACIÓN│
│ (Contaminated Merge)    │ (Self-Auditing / Edit)  │ (Spec Inversion / Drift)│
├─────────────────────────┼─────────────────────────┼─────────────────────────┤
│ Incorporación de cambios│ El auditor modifica el  │ Modificación de código  │
│ ajenos al incremento en │ código o relaja pruebas │ funcional sin actualizar│
│ el commit de fusión G5. │ para forzar convergencia│ ni aprobar la spec (G1).│
└─────────────────────────┴─────────────────────────┴─────────────────────────┘
```

### 4.1 Antipatrón 1: La Fusión Contaminada (_Contaminated Merge_)

- **Descripción:** Ocurre cuando el operador o agente que ejecuta la fusión en la compuerta Gate G5 introduce cambios directos de código o resuelve conflictos alterando la lógica dentro del commit de fusión (merge commit), camuflando modificaciones que no fueron auditadas en Gate G4.
- **Control Preventivo:** El pipeline de verificación compara el árbol resultante del commit de fusión contra el árbol del commit auditado en la punta de la rama de incremento:
  ```bash
  git diff-tree --cc <merge-commit-hash>
  ```
  Si el commit de fusión introduce diferencias (_diff_) en `src/` o `tests/` que no provengan exclusivamente de los commits padres ya verificados, la integración se revoca y el commit se declara nulo.

### 4.2 Antipatrón 2: El Commit Monolítico (_Big-Bang Commit_)

- **Descripción:** El implementador o agente genera un único commit masivo conteniendo cientos de líneas de código, pruebas y documentación bajo el título genérico `"implement feature"`.
- **Impacto:** Destruye la trazabilidad atómica, oculta si se aplicó TDD, imposibilita la revisión de código por pares y rompe la capacidad de bisección de Git.
- **Control Preventivo:**
  - Inspección de tamaño en gancho `pre-commit`/`pre-receive`: rechazo si las adiciones netas exceden el umbral de tarea atómica (máximo 300–500 líneas por commit atómico).
  - Rechazo de commits que combinen simultáneamente modificaciones en `specs/`, `src/` y `tests/`.

### 4.3 Antipatrón 3: El Auditor Modificador de Pruebas (_Test Tampering_)

- **Descripción:** Ante una discrepancia entre la especificación y el código, el rol Auditor modifica la suite de pruebas en `tests/` o altera los criterios en `spec.md` para que el sistema "pase en verde", emitiendo un falso dictamen de convergencia.
- **Impacto:** Destrucción de la integridad del sistema; el software defectuoso se homologa alterando el examen en lugar de corregir la falla.
- **Control Preventivo:** Comprobación criptográfica del árbol de pruebas durante la emisión del reporte de validación:
  ```bash
  # El hash del sub-árbol tests/ debe ser idéntico antes y después de la auditoría
  git rev-parse HEAD:tests
  ```
  Cualquier commit firmado por el rol Auditor que afecte archivos fuera de `specs/SPEC-XXX/validation_report.md` es automáticamente rechazado por los ganchos del servidor.

### 4.4 Antipatrón 4: Mezcla de Cambios Funcionales sin Aprobación G1 (_Spec Drift Injection_)

- **Descripción:** El Implementador decide agregar un caso de uso no solicitado o modificar una regla de negocio directamente en el código fuente, modificando posteriormente `spec.md` en el mismo commit o sin solicitar la re-aprobación del Propietario.
- **Control Preventivo:** Ejecución de la regla de precedencia en `pre-receive`. Toda mutación en las secciones protegidas de `spec.md` (Requisitos EARS, Criterios de Aceptación) requiere la revocación de Gate G1 y una nueva firma formal humana. Si se detecta un commit de código (`src/`) cuya marca de tiempo sea posterior a una edición de `spec.md` no rubricada, el push es bloqueado.

---

## 5. Lista de Verificación Operativa de Gobernanza y RBAC

Antes de autorizar la apertura de compuertas o la sincronización de ramas en repositorios centrales, el equipo de ingeniería DEBE auditar el cumplimiento estricto de la siguiente lista de verificación:

- [ ] **Aislamiento de la Rama Base:** La referencia `refs/heads/main` está configurada como protegida en el servidor; los pushes directos y las actualizaciones forzadas (`--force`) están completamente inhabilitados.
- [ ] **Política de Integración `--no-ff`:** La compuerta Gate G5 está configurada para exigir obligatoriamente commits de fusión con doble padre; el avance rápido y el aplastamiento (_squash_) están bloqueados en el servidor.
- [ ] **Rúbricas Humanas Verificadas:**
  - [ ] Gate G1 cuenta con la firma del Propietario en `spec.md` antes de iniciar la Etapa 6.
  - [ ] Gate G4 cuenta con la aprobación formal del informe de auditoría independiente.
  - [ ] Gate G6 cuenta con la autorización de liberación y emisión de etiqueta anotada (`git tag -a`).
- [ ] **Cumplimiento Estricto de RBAC:**
  - [ ] El Planificador no realizó modificaciones en `src/` ni en `tests/`.
  - [ ] El Implementador no alteró requisitos ni criterios de aceptación en `spec.md`.
  - [ ] El Auditor operó en un entorno de solo lectura y únicamente produjo `validation_report.md`.
- [ ] **Ganchos de Servidor Activos:** Los ganchos `pre-receive` y `update` están operativos en el repositorio central, verificando formato Conventional Commits, trailers RFC 822 y cobertura matemática de la matriz de trazabilidad.
- [ ] **Cero Tolerancia a Antipatrones:** El historial de la rama de trabajo no contiene commits monolíticos, fusiones contaminadas ni mutaciones no autorizadas en las suites de prueba.
