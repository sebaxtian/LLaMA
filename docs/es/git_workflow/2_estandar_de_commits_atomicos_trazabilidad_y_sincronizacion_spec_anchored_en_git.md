# Estándar de Commits Atómicos, Trazabilidad y Sincronización Spec-Anchored en Git

## 1. Reglas de Atomicidad y Alineación con el Ciclo TDD y Tareas Atómicas

### 1.1 Principio Universal de Atomicidad

Un commit atómico en Git representa una unidad de cambio indivisible, completa y coherente sobre el árbol de trabajo. Cada commit DEBE encapsular una única intención lógica y dejar el repositorio en un estado estructuralmente consistente:

- **Indivisibilidad Operativa:** El cambio no debe poder dividirse en partes más pequeñas sin perder coherencia semántica o romper la verificabilidad del sistema.
- **Integridad de Compilación:** A excepción explícita del paso _Rojo_ del ciclo TDD, ningún commit en el repositorio DEBE introducir código sintácticamente inválido, fallas de compilación o roturas en las pruebas existentes.
- **Granularidad de Reversión:** Si un commit individual necesita ser descartado (`git revert`), la operación DEBE poder completarse limpiamente sin arrastrar o invalidar cambios funcionales ortogonales.

### 1.2 Dimensión Temporal de las Tareas Atómicas (`T-xxx`)

En el marco de la descomposición estructural establecida en la Etapa 5 (Tasks) del estándar SDD:

- **Ventana de Ejecución Acotada:** Cada tarea técnica formalizada en `tasks.md` (`T-001` a `T-nnn`) DEBE tener un tamaño estrictamente dimensionado para resolverse en una ventana temporal de **15 a 30 minutos**.
- **Mapeo Tarea-Commits:** Una tarea atómica NO DEBE abarcar múltiples objetivos de negocio dispersos. Se materializa en el historial de Git mediante una micro-secuencia controlada de commits correspondiente a su ciclo de verificación interno.

### 1.3 Alineación Estricta con la Tríada TDD (Rojo-Verde-Refactor)

Toda tarea de implementación (`T-xxx`) vinculada a código de producción DEBE ejecutarse bajo la disciplina de Desarrollo Guiado por Pruebas (_Test-Driven Development_ - TDD), reflejándose en una tríada estricta de commits atómicos:

```text
                    CICLO ATÓMICO TDD POR TAREA (T-xxx)
┌──────────────────────┐     ┌──────────────────────┐     ┌──────────────────────┐
│ 1. FASE ROJO         │     │ 2. FASE VERDE        │     │ 3. FASE REFACTOR     │
│ Commit Tipo: test    │────▶│ Commit Tipo: feat    │────▶│ Commit Tipo: refactor│
│                      │     │                      │     │                      │
│ • Autoría de prueba  │     │ • Código mínimo de   │     │ • Limpieza de deuda, │
│   que falla (exit 1).│     │   producción.        │     │   nombres y diseño.  │
│ • Valida la ausencia │     │ • La prueba pasa     │     │ • La suite continúa  │
│   de implementación. │     │   limpia (exit 0).   │     │   en verde (exit 0). │
└──────────────────────┘     └──────────────────────┘     └──────────────────────┘
```

1. **Fase Rojo (`test`):**
   - **Alcance:** Creación o modificación exclusiva de archivos de prueba dentro del directorio `tests/`.
   - **Invariante:** La suite DEBE fallar deterministamente debido a la ausencia de la lógica que se pretende construir (código de salida distinto de `0`). Se PROHÍBE registrar un commit de prueba que pase de manera anticipada (_falso positivo_).
2. **Fase Verde (`feat` o `fix`):**
   - **Alcance:** Escritura del código de producción estrictamente necesario dentro de las rutas autorizadas en `src/`.
   - **Invariante:** La prueba introducida en la fase anterior DEBE pasar a estado verde (código de salida `0`) sin alterar los archivos de prueba ni introducir sobreingeniería ajena a la tarea `T-xxx`.
3. **Fase Refactor (`refactor`):**
   - **Alcance:** Reestructuración interna del código, optimización algorítmica, desacoplamiento o eliminación de duplicidades en `src/`.
   - **Invariante:** Las firmas de interfaz y el comportamiento externo permanecen invariantes; la totalidad de la suite de pruebas DEBE continuar ejecutándose en verde al 100%.

---

## 2. Convención Normativa de Mensajes de Commit

### 2.1 Idioma y Tono Técnico Obligatorio

- **Inglés Técnico Imperativo:** Todos los mensajes de commit en el repositorio DEBEN redactarse en **idioma inglés técnico**. Se rechaza el uso de cualquier otro idioma para asegurar la universalidad del código base.
- **Modo Imperativo Presente:** La línea de encabezado DEBE formularse en tiempo imperativo (ej. `add`, `enforce`, `refactor`, `fix`), completando mentalmente la frase: _"If applied, this commit will..."_. Se PROHÍBE el uso de tiempos pasados (`added`, `fixed`) o formas progresivas (`adding`, `fixing`).

### 2.2 Estructura Formal del Mensaje (Conventional Commits 1.0.0 + RFC 822)

El mensaje de commit DEBE estructurarse rígidamente en tres bloques separados por una línea en blanco: Encabezado (_Header_), Cuerpo (_Body_) y Pie de Trazabilidad (_Footer/Trailers_):

```text
<type>(<scope>): <description>

<body>

<footer-key>: <footer-value>
```

```text
┌────────────────────────────────────────────────────────────────────────┐
│ test(auth): add failing test suite for password hashing lockout        │ ◀── Encabezado (≤ 72 caracteres)
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │ ◀── Línea en blanco obligatoria
│ Asserts that after five consecutive invalid attempts the account is    │ ◀── Cuerpo descriptivo
│ locked for fifteen minutes, preventing brute-force vector.             │     (Justificación técnica)
│                                                                        │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │ ◀── Línea en blanco obligatoria
│ Spec-ID: SPEC-004                                                      │ ◀── Pie con Trailers RFC 822
│ Task-ID: T-012                                                         │     (Trazabilidad estricta)
│ Requirement-Ref: RF-002                                                │
│ Edge-Case-Ref: CB-005                                                  │
└────────────────────────────────────────────────────────────────────────┘
```

### 2.3 Especificación de Tipos y Alcances Permitidos

Los tipos de commit permitidos se restringen a los siguientes identificadores semánticos:

- `docs`: Modificaciones exclusivas en documentación de gobernanza y especificaciones (`specs/`).
- `test`: Incorporación o refactorización de suites de prueba (`tests/`).
- `feat`: Nueva funcionalidad o capacidad funcional en código de producción (`src/`).
- `fix`: Corrección de un defecto o divergencia respecto a la especificación funcional.
- `refactor`: Cambio en el código que no corrige un defecto ni añade una funcionalidad.
- `chore`: Mantenimiento de herramientas de compilación, linters o configuración de repositorios.

El `<scope>` (_scope_) DEBE identificar el módulo, componente o subsistema específico afectado (ej. `engine`, `parser`, `auth`, `storage`, `spec`).

### 2.4 Metadatos Obligatorios en el Pie (_RFC 822 Trailers_)

Para cerrar la brecha de trazabilidad (_audit trail gap_), todo commit vinculado a un incremento SDD DEBE contener trailers estructurados reconocibles por la primitiva `git interpret-trailers`. Los identificadores obligatorios son:

| Clave del Trailer | Cardinalidad        | Definición y Restricciones                                                         | Ejemplo                   |
| :---------------- | :------------------ | :--------------------------------------------------------------------------------- | :------------------------ |
| `Spec-ID`         | Obligatorio (1)     | Identificador formal del incremento al que pertenece el cambio.                    | `Spec-ID: SPEC-001`       |
| `Task-ID`         | Condicional (1)     | Tarea atómica de `tasks.md` ejecutada (obligatorio en `test`, `feat`, `refactor`). | `Task-ID: T-003`          |
| `Requirement-Ref` | Condicional (1..\*) | Requisito Funcional EARS satisfecho directamente.                                  | `Requirement-Ref: RF-001` |
| `Edge-Case-Ref`   | Opcional (0..\*)    | Caso Borde estipulado en la especificación cubierto por el commit.                 | `Edge-Case-Ref: CB-004`   |
| `Acceptance-Ref`  | Opcional (0..\*)    | Criterio de Aceptación medible verificado por el cambio.                           | `Acceptance-Ref: CA-002`  |

---

## 3. Reglas de Co-Evolución en Git: Sincronización Spec-Anchored

### 3.1 Precedencia Histórica de los Artefactos SDD

En el modelo _Spec-Anchored_, el repositorio preserva la doble fuente de verdad evitando la deriva de intención (_intent drift_). Ningún commit de código ejecutable puede existir en el grafo sin estar respaldado por commits previos que establezcan las reglas contractuales.

El orden topológico estricto de commits en una rama de trabajo es:

1. **Commit de Requisitos:** Creación/modificación de `spec.md` (`draft` $\rightarrow$ `clarified`).
2. **Commit de Aprobación G1:** Firma formal del Propietario en `spec.md` (Gate G1).
3. **Commit de Arquitectura:** Creación de `plan.md` (`planned`).
4. **Commit de Plan de Tareas:** Creación de `tasks.md` (`tasked` $\rightarrow$ `implementing`, Gate G2).
5. **Commits de Código TDD:** Tríadas de pruebas y código fuente (`src/`, `tests/`).
6. **Commit de Auditoría:** Inclusión de `validation_report.md` (`validated`, Gate G4).

```text
                    ORDEN TOPOLÓGICO INMUTABLE EN LA RAMA DE TRABAJO
(1) docs(spec) ──▶ (2) Gate G1 ──▶ (3) docs(plan) ──▶ (4) Gate G2 ──▶ (5) TDD Commits ──▶ (6) Gate G4
    [spec.md]          [Firma]         [plan.md]          [tasks.md]      [src/ + tests/]     [validation]
```

### 3.2 Protocolo de Co-Evolución de Archivos de Gobernanza

- **Versionado de la Especificación:** Todo cambio en las reglas de dominio obliga a versionar el encabezado YAML (_frontmatter_) de `spec.md`. Se utiliza Versionamiento Semántico para especificaciones:
  - Incremento `PATCH`: Corrección sintáctica, clarificación de redacción o ajuste de ambigüedad en `clarify.md` sin alterar los requisitos funcionales.
  - Incremento `MINOR`: Adición de un nuevo requisito funcional EARS o caso borde compatible hacia atrás.
  - Incremento `MAJOR`: Modificación incompatible, reemplazo o eliminación de requisitos aprobados previamente.
- **Sincronización del Archivo de Tareas (`tasks.md`):** La marcación de una tarea como completada (`- [x]`) en `tasks.md` DEBE realizarse de forma atómica en el mismo commit que completa la fase _Verde_ o en un commit inmediatamente consecutivo de cierre de tarea. Queda PROHIBIDO acumular tareas completadas y registrarlas en bloque en un solo commit al final del proyecto.

### 3.3 Tratamiento de la Deriva de Intención (_Intent Drift_)

Si durante la fase de implementación se descubre una limitación técnica, omisión de diseño o comportamiento inesperado:

- **Prohibición de Parches Silenciosos:** El implementador NO DEBE alterar el código para adaptarlo a un criterio no documentado sin actualizar la especificación.
- **Reversión Obligatoria:** Si la regla funcional cambia, se activa la transición hacia atrás formal (Transición T11), devolviendo `spec.md` al estado `draft`, anulando la compuerta Gate G1 y deteniendo los commits de código hasta que la especificación sea nuevamente clarificada y aprobada en Git.

---

## 4. Operaciones de Historial Limpio vs. Preservación de Trazabilidad

### 4.1 Inmutabilidad del Historial Compartido

El historial publicado en repositorios remotos o ramas colaborativas es un registro auditable e inmutable:

- **Prohibición de `git push --force`:** Queda terminantemente PROHIBIDO reescribir la historia en la rama base protegida (`main` / `trunk`) o en cualquier rama de trabajo compartida.
- **Prohibición de Modificar Commits Antiguos:** Primitivas que alteran el árbol criptográfico como `git rebase -i` (reescritura de commits ya compartidos), `git commit --amend` (sobre commits ya empujados) o `git reset --hard` sobre referencias públicas están bloqueadas técnicamente mediante políticas de servidor.

### 4.2 Rebase Local vs. Preservación Estructural

- **Uso Legítimo de `git rebase`:** El rebase lineal se permite EXCLUSIVAMENTE en el entorno local del desarrollador antes de publicar la rama o abrir la solicitud de integración, con el único fin de actualizar la rama de trabajo respecto al último commit de la rama base:
  ```bash
  git checkout feat/SPEC-XXX-slug
  git fetch origin
  git rebase origin/main
  ```
- **Preservación de Commits Atómicos:** Durante el rebase local, NO DEBEN aplastarse (_squash_) los commits de la tríada TDD (`test` y `feat`). Cada commit representa evidencia auditable de la adherencia a la práctica de pruebas antes del código.

### 4.3 Fusión Sin Avance Rápido (`--no-ff`) en Gate G5

Para preservar la topología de la bifurcación y aislar formalmente el ciclo de vida del incremento en el grafo de Git:

- **Obligatoriedad de `--no-ff`:** La integración en la rama base en la compuerta Gate G5 DEBE ejecutarse invariablemente con `--no-ff` (_no fast-forward_):
  ```bash
  git checkout main
  git merge --no-ff --no-commit feat/SPEC-XXX-slug
  ```
- **Justificación de Auditoría y Bisección:**
  - Un historial plano obtenido por _fast-forward_ diluye las fronteras del incremento, imposibilitando auditar cuándo empezó y concluyó una especificación específica.
  - La fusión sin avance rápido crea un nodo de dos padres (merge commit) que sirve como ancla inmutable de verificación.
  - Preserva intacta la capacidad de ejecutar `git bisect` sobre la historia granular del incremento para detectar regresiones algorítmicas exactas.

---

## 5. Ejemplos Concretos de Secuencias de Commits

### 5.1 Secuencia Válida y Conforme al Estándar

A continuación se ilustra el historial real (`git log --oneline`) de un incremento (`SPEC-003`) implementado con estricto apego a este manual:

```text
*   4a8b1c9 (HEAD -> main) Merge branch 'feat/SPEC-003-token-revocation' into main
|\
| * f3e2d1c (feat/SPEC-003-token-revocation) docs(spec): finalize validation report with CONVERGED verdict
| * e4d5c6b refactor(auth): optimize token revocation lookup using hash set
| * d3c2b1a feat(auth): implement token blacklist storage and verification
| * c2b1a09 test(auth): add failing unit test for revoked token rejection
| * b1a0987 docs(tasks): define atomic implementation tasks T-001 through T-004
| * a098765 docs(plan): specify cryptographic signature and cache architecture
| * 9876543 docs(spec): approve Gate G1 requirements for token revocation
| * 8765432 docs(spec): draft functional requirements and EARS criteria for SPEC-003
|/
* 7654321 (origin/main) chore(release): v1.2.0 [SPEC-002]
```

#### Detalle de los Commits Atómicos de la Secuencia Válida:

**Commit 1: Fase Rojo de la Tarea T-002**

```text
test(auth): add failing unit test for revoked token rejection

Verify that incoming requests bearing a revoked JWT token are rejected
with an HTTP 401 Unauthorized status code and appropriate error payload.

Spec-ID: SPEC-003
Task-ID: T-002
Requirement-Ref: RF-002
Edge-Case-Ref: CB-003
```

**Commit 2: Fase Verde de la Tarea T-002**

```text
feat(auth): implement token blacklist storage and verification

Introduce in-memory revocation registry to intercept incoming tokens and
reject blacklisted identifiers, satisfying validation assertions.

Spec-ID: SPEC-003
Task-ID: T-002
Requirement-Ref: RF-002
Acceptance-Ref: CA-001
```

**Commit 3: Fase Refactor de la Tarea T-002**

```text
refactor(auth): optimize token revocation lookup using hash set

Replace array iteration with constant-time hash set verification to ensure
sub-millisecond middleware execution without breaking tests.

Spec-ID: SPEC-003
Task-ID: T-002
Requirement-Ref: RF-002
```

---

### 5.2 Antipatrones y Secuencias Inválidas

#### Antipatrón A: El "Commit Monolítico" (Violación de Atomicidad y TDD)

```text
* bad0001 feat: complete entire SPEC-003 functionality and tests
```

- **Fallas Críticas:**
  - Combina especificación, pruebas, lógica de negocio y refactorización en un solo commit indiscriminado.
  - Destruye la evidencia de haber escrito las pruebas antes del código (imposible verificar TDD).
  - Impide la reversión granular y la bisección de errores.
  - Carece de trailers RFC 822 de trazabilidad (`Spec-ID`, `Task-ID`, etc.).

#### Antipatrón B: Mensajes Genéricos y Falta de Contexto

```text
* bad0002 fixes
* bad0003 WIP on logic
* bad0004 tests passing now
```

- **Fallas Críticas:**
  - Uso de términos vacíos e informales prohibidos (`fixes`, `WIP`).
  - No identifica el tipo de cambio ni el alcance según Conventional Commits.
  - No detalla qué problema resuelve ni qué tarea atómica está siendo ejecutada.

#### Antipatrón C: Inversión Topológica (Código antes de la Especificación)

```text
* bad0005 docs(spec): write requirements for code written previously
* bad0006 feat(core): implement unapproved business logic
```

- **Fallas Críticas:**
  - Violación absoluta de la gobernanza _Spec-Anchored_: el código precede a la especificación en el historial de Git.
  - El commit `bad0006` constituye código huérfano al momento de ser creado, invalidando el proceso de auditoría y rechazándose de manera irrevocable en compuertas de verificación.

---

## 6. Lista de Verificación para Auditoría de Commits

Todo desarrollador y auditor DEBE verificar las siguientes condiciones antes de autorizar el cierre de un incremento:

- [ ] Todos los commits de código y pruebas están redactados en **inglés técnico imperativo**.
- [ ] La estructura del mensaje se adhiere rígidamente a **Conventional Commits 1.0.0**.
- [ ] Se incluyen los trailers obligatorios `Spec-ID`, `Task-ID` y `Requirement-Ref` en cada commit de implementación.
- [ ] El historial de cada tarea atómica (`T-xxx`) exhibe con claridad la secuencia **Rojo (`test`) $\rightarrow$ Verde (`feat`) $\rightarrow$ Refactor (`refactor`)**.
- [ ] No existen commits de código con marca temporal o topológica previa a la aprobación formal de la especificación (**Gate G1**).
- [ ] No se utilizaron operaciones de aplastamiento (_squash_) que destruyan la historia granular de TDD.
- [ ] La integración a la rama base está programada estrictamente mediante fusión sin avance rápido (`git merge --no-ff`).
