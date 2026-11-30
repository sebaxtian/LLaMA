# Protocolo Git de Manejo de Desviaciones, Reaperturas (T9 y T11) y Contingencias

## 1. Procedimiento en Git ante una Reapertura Técnica (Transición T9: `validated` $\rightarrow$ `implementing`)

### 1.1 Naturaleza y Criterios de Disparo de la Transición T9

La **Transición T9** se activa de forma excepcional cuando un incremento en estado `validated` (que cuenta con un reporte de auditoría inicial) presenta un defecto técnico, una brecha de cobertura no funcional, una degradación de rendimiento o un fallo de integración en compilación que **NO altera las reglas de negocio, los requisitos funcionales EARS ni el alcance contractual** aprobado en Gate G1.

```text
                    FLUJO OPERATIVO DE REAPERTURA TÉCNICA (T9)
┌──────────────────┐     ┌─────────────────────────┐     ┌──────────────────┐
│ Estado Validated │────▶│ Transición T9           │────▶│ Re-ejecución     │
│ (Defecto técnico │     │ • Bump minor en spec    │     │ Ciclo TDD        │
│  sin cambio RF)  │     │ • Status: implementing  │     │ (RED-GRN-REF)    │
└──────────────────┘     └─────────────────────────┘     └──────────────────┘
                                                                   │
┌──────────────────┐     ┌─────────────────────────┐               │
│ Dictamen Final   │◀────│ Auditoría Independiente │◀──────────────┘
│ CONVERGIDO       │     │ de Solo Lectura         │
│ (Gate G4)        │     │ (validation_report.md)  │
└──────────────────┘     └─────────────────────────┘
```

### 1.2 Protocolo de Operaciones en Git Paso a Paso

#### Paso 1: Mantenimiento y Reapertura de la Rama de Trabajo

La rama de incremento original (`feat/SPEC-XXX-slug`) DEBE mantenerse abierta. Si la solicitud de integración o revisión se encontraba en espera, se marca en estado de borrador o bloqueo técnico:

```bash
git checkout feat/SPEC-XXX-slug
```

#### Paso 2: Incremento de Versión Menor en la Especificación y Transición de Estado

El Propietario o Líder Técnico asienta la justificación de la reapertura técnica. En los metadatos YAML (_frontmatter_) de `specs/SPEC-XXX/spec.md`:

1. El campo `version` sufre un incremento menor (ej. de `1.0.0` a `1.1.0`).
2. El campo `status` transiciona de `validated` a `implementing`.
3. Se añade un registro formal en la sección de control de versiones del documento.

Se formaliza el cambio mediante un commit exclusivo de gobernanza:

```bash
git add specs/SPEC-XXX/spec.md
git commit -m "docs(spec): reopen technical implementation for SPEC-XXX (T9)" \
           -m "Increment version to 1.1.0 to address technical gap without altering functional requirements." \
           -m "Spec-ID: SPEC-XXX" \
           -m "Transition: T9"
```

#### Paso 3: Incorporación de Tareas Técnicas Correctivas en `tasks.md`

Se incorporan nuevas tareas atómicas (`T-nnn`) en `specs/SPEC-XXX/tasks.md` acotadas a la ventana de 15 a 30 minutos, preservando las tareas ya completadas intactas:

```bash
git add specs/SPEC-XXX/tasks.md
git commit -m "docs(tasks): append technical remediation tasks for SPEC-XXX" \
           -m "Spec-ID: SPEC-XXX" \
           -m "Transition: T9"
```

#### Paso 4: Ejecución del Ciclo TDD y Commits Atómicos

El Implementador aborda la corrección técnica ejecutando la tríada estricta:

1. **Rojo (`test`):** Adición de la prueba unitaria o de integración que reproduce el defecto técnico detectado.
2. **Verde (`fix` / `feat`):** Corrección de la lógica técnica en `src/` que hace pasar la suite.
3. **Refactor (`refactor`):** Limpieza conservando la suite al 100% en verde.

Cada commit DEBE incluir los trailers RFC 822 correspondientes: `Spec-ID: SPEC-XXX` y `Task-ID: T-nnn`.

#### Paso 5: Revalidación Independiente y Cierre de Gate G4

El Auditor Independiente (en entorno de estricta solo lectura sobre código) reevalúa la matriz de trazabilidad y genera una adenda o nueva versión de `specs/SPEC-XXX/validation_report.md` con el veredicto `CONVERGIDO`. El estado de `spec.md` transiciona a `validated` y se rubrica nuevamente Gate G4 por el Propietario.

---

## 2. Procedimiento en Git ante Cambio Sustancial de Requisitos (Transición T11: Estado Avanzado $\rightarrow$ `draft`)

### 2.1 Naturaleza e Invalidación Absoluta de Gate G1

La **Transición T11** se activa cuando, encontrándose el incremento en fases avanzadas (`planned`, `tasked`, `implementing`, `implemented` o `validated`), sobreviene una alteración estructural en el dominio:

- Modificación, adición o eliminación de Requisitos Funcionales EARS (`RF-xxx`).
- Alteración de Reglas de Negocio o Casos Borde críticos (`CB-xxx`).
- Variación de Criterios de Aceptación medibles (`CA-xxx`).

**Regla de Oro:** La Transición T11 **anula y revoca de forma inmediata la compuerta Gate G1**. Queda terminantemente PROHIBIDO continuar redactando código de producción (`src/`) o suites de pruebas (`tests/`) mientras Gate G1 no haya sido revalidada y firmada formalmente.

```text
                    FLUJO DE RUPTURA Y REGRESIÓN DE REQUISITOS (T11)
┌───────────────────────┐     ┌─────────────────────────┐     ┌───────────────────────┐
│ Estado Avanzado       │────▶│ Transición T11          │────▶│ Invalidación Total    │
│ (implemented,         │     │ • Status ➔ draft        │     │ Gate G1               │
│  validated, etc.)     │     │ • Registro en Git       │     │ (Bloqueo de código)   │
└───────────────────────┘     └─────────────────────────┘     └───────────────────────┘
                                                                          │
┌───────────────────────┐     ┌─────────────────────────┐                 │
│ Re-firma Gate G1      │◀────│ Parches Trazables       │◀────────────────┘
│ (Aprobación Formal    │     │ (clarify.md + spec.md)  │
│  del Propietario)     │     │ con Requisitos EARS     │
└───────────────────────┘     └─────────────────────────┘
```

### 2.2 Protocolo de Operaciones en Git y Manejo del Árbol de Trabajo

#### Paso 1: Detención Operativa y Aislamiento de Cambios No Conformes

Se congela de inmediato la rama de incremento. Si existen cambios en progreso no conformes con los nuevos requisitos dentro del árbol de trabajo, se DEBEN aislar mediante un commit de resguardo o una rama de archivo, evitando su pérdida pero retirándolos del flujo principal:

```bash
git checkout feat/SPEC-XXX-slug
# Crear rama de archivo histórico para preservar evidencia previa
git branch archive/SPEC-XXX-pre-t11
```

Si el código previo entra en colisión directa con la nueva visión, se limpian las rutas de `src/` y `tests/` afectadas revirtiendo los commits correspondientes o aplicando un parche correctivo explícito:

```bash
git revert --no-commit <commit-hash>
```

#### Paso 2: Regresión Formal a `draft` en Metadatos

En el frontmatter YAML de `specs/SPEC-XXX/spec.md`:

1. `status` transiciona a `draft`.
2. Se revoca la marca de aprobación: `[ ] G1: Approved` (se desmarca formalmente).
3. `version` incrementa su dígito mayor si el cambio rompe compatibilidad contractual previa (ej. `2.0.0-draft.1`).

Se registra el commit normativo de regresión:

```bash
git add specs/SPEC-XXX/spec.md
git commit -m "docs(spec): revert SPEC-XXX to draft due to requirements shift (T11)" \
           -m "Invalidating Gate G1 approval due to structural changes in functional scope." \
           -m "Spec-ID: SPEC-XXX" \
           -m "Transition: T11"
```

#### Paso 3: Reapertura del Ciclo de Clarificación (`clarify.md`)

Se redacta el documento `specs/SPEC-XXX/clarify.md` abordando las nuevas ambigüedades mediante el protocolo de preguntas y respuestas estructuradas. Una vez resueltas:

1. Se aplican los parches formales en `spec.md` formulados en notación EARS.
2. El Propietario evalúa el documento y estampa su firma en la sección de gobernanza de `spec.md` marcando: `[x] G1: Approved`.
3. Se transiciona el estado de `draft` a `clarified`.

```bash
git add specs/SPEC-XXX/clarify.md specs/SPEC-XXX/spec.md
git commit -m "docs(spec): resolve clarify protocol and re-approve Gate G1 for SPEC-XXX" \
           -m "Spec-ID: SPEC-XXX" \
           -m "Approved-By: Owner"
```

#### Paso 4: Replanificación y Regeneración de Tareas

Con Gate G1 revalidada:

1. Se actualiza el plan técnico en `specs/SPEC-XXX/plan.md` (`status: planned`).
2. Se reescribe la matriz de descomposición en `specs/SPEC-XXX/tasks.md` (`status: tasked`), verificando deterministamente la compuerta Gate G2.
3. Se reinicia la implementación bajo el ciclo TDD atómico (Etapa 6).

---

## 3. Protocolo de Reversión Inmediata ante Fallo en Gate G5

### 3.1 Criterios de Falla en Gate G5

La compuerta Gate G5 gobierna la integración en la rama base protegida (`main` / `trunk`). Un fallo catastrófico post-fusión se declara cuando:

- El pipeline continuo posterior al commit de fusión falla en compilación, suite de regresión o pruebas de seguridad.
- Se detecta que la rama base quedó en un estado inestable, roto o contaminado (_broken main_).
- Se descubre una fuga de código no especificado o código huérfano introducido de contrabando en la integración.

```text
                    REVERSIÓN ATÓMICA DE FUSIÓN EN GATE G5

Rama Base (main)
  ●───────────────●─────────────────────●─────────────────────────────● (main restaurado)
 (Base Tip)        \                   / [Commit de Fusión]          / [git revert -m 1]
                    \                 /  Hash: M (ROTO)             /  Hash: R
                     \               /                             /   (Invierte cambios de M)
                      ▼             /                             /
                     (A)───(B)───(C)                             /
Rama de Incremento   ────────────────────────────────────────────┘
```

### 3.2 Procedimiento de Reversión Criptográfica mediante `git revert -m 1`

Queda terminantemente PROHIBIDO utilizar `git reset --hard` o alterar la historia pública de la rama base. La restauración del estado estable DEBE ejecutarse mediante la adición de un nuevo commit que invierta los efectos del commit de fusión preservando la trazabilidad completa.

#### Paso 1: Identificación del Hash del Commit de Fusión

Se localiza el hash del commit de fusión que generó la rotura (identificado como `M`):

```bash
git checkout main
git pull origin main
git log --oneline -n 5
```

#### Paso 2: Ejecución del Revert con Selección de Padre Principal

Dado que un commit de fusión posee múltiples padres (Padre 1: la rama base `main`; Padre 2: la rama de trabajo integrada), se DEBE especificar el número de padre correspondiente a la línea principal (`-m 1`):

```bash
git revert -m 1 --no-commit <merge-commit-hash>
```

#### Paso 3: Registro Normativo del Commit de Reversión

Se formaliza el commit de reversión documentando la causa de la ruptura y el identificador del incremento revertido:

```bash
git commit -m "revert(integration): roll back integration of SPEC-XXX due to Gate G5 CI failure" \
           -m "Reverts commit <merge-commit-hash>. Post-merge continuous integration suites failed." \
           -m "Spec-ID: SPEC-XXX" \
           -m "Rollback-Target: <merge-commit-hash>" \
           -m "Gate: G5"
```

#### Paso 4: Publicación Inmediata y Verificación de Rama Base

Se empuja el cambio a la rama base remota para desbloquear inmediatamente a los demás equipos:

```bash
git push origin main
```

El pipeline de verificación de la rama base DEBE retornar a código de salida `0` (verde).

#### Paso 5: Re-aislamiento del Incremento para Corrección

El incremento `SPEC-XXX` revocado no puede volver a integrarse directamente. En la rama de trabajo, si se desea reintentar el desarrollo en el futuro, se DEBERÁ reinvertir el commit de reversión antes de aplicar nuevos parches:

```bash
git checkout feat/SPEC-XXX-slug
# Preparar la rama para solventar la falla técnica identificada
```

---

## 4. Gestión en el Historial Git de Incrementos Sustituidos (`superseded`) o Cancelados (`cancelled`)

Cuando un incremento no culmina en una integración exitosa debido a cambios estratégicos, obsolescencia o inviabilidad, el repositorio DEBE documentar el desenlace de forma inmutable sin dejar ramas huérfanas ni estados ambiguos.

```text
                    TRANSICIONES TERMINALES EXCEPCIONALES EN GIT
┌─────────────────────────────────┐     ┌─────────────────────────────────┐
│ ESTADO: SUPERSEDED              │     │ ESTADO: CANCELLED               │
├─────────────────────────────────┤     ├─────────────────────────────────┤
│ • El alcance fue absorbido por  │     │ • Inviable técnicamente o       │
│   un nuevo incremento SPEC-YYY. │     │   descartado por negocio.       │
│ • Frontmatter vincula SPEC-YYY. │     │ • Justificación del Propietario.│
│ • Rama eliminada sin fusionar.  │     │ • Rama eliminada sin fusionar.  │
│ • Historial preservado en tag   │     │ • Historial preservado en tag   │
│   de archivo si hay código útil.│     │   de archivo si es requerido.   │
└─────────────────────────────────┘     └─────────────────────────────────┘
```

### 4.1 Protocolo para Incrementos Sustituidos (`superseded`)

Se aplica cuando las capacidades funcionales de `SPEC-XXX` son absorbidas, unificadas o reemplazadas por una nueva especificación (`SPEC-YYY`).

1. **Actualización de Metadatos en la Especificación:** En `specs/SPEC-XXX/spec.md`:
   - `status` transiciona a `superseded`.
   - Se añade la clave obligatoria `superseded_by: SPEC-YYY`.
   - Se documenta el motivo del reemplazo en la sección de historial.
2. **Commit de Cierre en Rama Base o Rama de Trabajo:** Si la especificación residía en una rama de trabajo:
   ```bash
   git add specs/SPEC-XXX/spec.md
   git commit -m "docs(spec): mark SPEC-XXX as superseded by SPEC-YYY" \
              -m "Spec-ID: SPEC-XXX" \
              -m "Superseded-By: SPEC-YYY"
   ```
3. **Manejo de la Rama de Trabajo:**
   - La rama de trabajo `feat/SPEC-XXX-slug` **NO se fusiona en la rama base**.
   - Si la rama contiene prototipos o pruebas reutilizables, se etiqueta como referencia de archivo:
     ```bash
     git tag archive/SPEC-XXX-superseded feat/SPEC-XXX-slug
     ```
   - Se elimina la rama de incremento activa:
     ```bash
     git branch -D feat/SPEC-XXX-slug
     ```
4. **Sincronización en el Índice Maestro:** En el índice general de especificaciones del repositorio, el registro de `SPEC-XXX` se actualiza al estado terminal `superseded`.

### 4.2 Protocolo para Incrementos Cancelados (`cancelled`)

Se aplica cuando el incremento se descarta formalmente por inviabilidad técnica, costo o decisión de producto.

1. **Dictamen de Cancelación:** El Propietario emite un memorando breve o nota de cancelación que se adjunta en `specs/SPEC-XXX/spec.md`.
2. **Actualización de Metadatos:**
   - `status` transiciona a `cancelled`.
   - Se añade la clave `cancellation_reason: "<razón>"`.
3. **Registro en Git y Limpieza:**

   ```bash
   git add specs/SPEC-XXX/spec.md
   git commit -m "docs(spec): cancel SPEC-XXX due to technical unfeasibility" \
              -m "Spec-ID: SPEC-XXX" \
              -m "Approved-By: Owner"
   ```

   - Se elimina la rama de incremento asociada sin avance rápido ni integración en `main`:
     ```bash
     git branch -D feat/SPEC-XXX-slug
     ```
   - Si existía un árbol de trabajo vinculado (_worktree_), se elimina de forma limpia:
     ```bash
     git worktree remove --force specs-worktree-SPEC-XXX
     git worktree prune
     ```

---

## 5. Reglas de Resolución de Conflictos de Fusión

Durante el ciclo de vida de un incremento, la divergencia entre la rama de incremento y la rama base protegida puede provocar conflictos de texto o de integración semántica. La resolución de conflictos se rige bajo principios estrictos de gobernanza:

### 5.1 Los Tres Principios Innegociables de Resolución

```text
                    JERARQUÍA INNEGOCIABLE ANTE CONFLICTOS
┌─────────────────────────────────────────────────────────────────────────┐
│ 1. SUPREMACÍA DE LA ESPECIFICACIÓN APROBADA (SPEC.MD)                   │
│    Ningún conflicto de código puede resolverse alterando requisitos     │
│    funcionales ni contratos sin una re-aprobación formal de Gate G1.    │
├─────────────────────────────────────────────────────────────────────────┤
│ 2. PRESERVACIÓN DEL AISLAMIENTO DE CAPAS DE DOMINIO                     │
│    Prohibido resolver dependencias violando la constitución del sistema │
│    (ej. inyectar adaptadores de infraestructura dentro del dominio puro)│
├─────────────────────────────────────────────────────────────────────────┤
│ 3. VERIFICABILIDAD DETERMINISTA POST-RESOLUCIÓN                         │
│    El resultado de la resolución DEBE compilar limpiamente y pasar la   │
│    totalidad de las suites de prueba en local antes de continuar.       │
└─────────────────────────────────────────────────────────────────────────┘
```

1. **Supremacía de la Especificación Aprobada:**
   - Jamás debe resolverse un conflicto modificando el comportamiento estipulado en `spec.md` para "hacer compilar" el código rápidamente.
   - Si el conflicto surge entre dos requisitos de negocio divergentes provenientes de dos incrementos concurrentes, **la resolución técnica queda suspendida**. Se escala de inmediato al Propietario para determinar precedencia o activar una Transición T11.
2. **Preservación del Aislamiento de Capas:**
   - Queda estrictamente PROHIBIDO resolver colisiones introduciendo acoplamientos prohibidos por la arquitectura del sistema (ej. importar dependencias de infraestructura o base de datos dentro de la lógica del núcleo de dominio para resolver un conflicto de tipos).
   - La arquitectura de capas y el principio de inversión de dependencias prevalecen sobre cualquier atajo sintáctico.
3. **Verificabilidad Determinista:**
   - Ningún marcador de conflicto (`<<<<<<<`, `=======`, `>>>>>>>`) puede permanecer en el árbol.
   - Tras resolver la colisión, la suite completa de pruebas unitarias y de integración DEBE ejecutarse localmente con código de salida `0`.

### 5.2 Procedimiento Operativo Estándar de Sincronización Local

Para resolver divergencias con la rama base antes de la compuerta Gate G5, se DEBE aplicar la sincronización en la rama de trabajo local mediante rebase interactivo controlado:

#### Paso 1: Actualización de la Referencia Base

```bash
git checkout feat/SPEC-XXX-slug
git fetch origin main
```

#### Paso 2: Ejecución del Rebase

```bash
git rebase origin/main
```

#### Paso 3: Resolución Aislada por Commit

Si Git se detiene por conflicto en un archivo:

1. Inspeccionar el archivo en colisión:
   ```bash
   git status
   git diff
   ```
2. Resolver el conflicto manualmente respetando las cláusulas de `spec.md` y las firmas de contrato de `plan.md`.
3. Validar sintaxis y ejecutar la suite de pruebas del componente afectado.
4. Agregar el archivo resuelto al índice y continuar el rebase:
   ```bash
   git add <archivo-resuelto>
   git rebase --continue
   ```
   _(Queda terminantemente PROHIBIDO utilizar `git rebase --skip` si esto descarta commits de pruebas o requisitos)._

#### Paso 4: Registro de Reutilización con `git rerere`

Se RECOMIENDA encarecidamente mantener habilitada la configuración de grabación de resolución de conflictos (_reuse recorded resolution_):

```bash
git config --global rerere.enabled true
```

Esto asegura que resoluciones idénticas en ramas de larga duración o reevaluaciones sucesivas se apliquen de forma determinista y reproducible sin intervención humana propensa a error.

---

## 6. Lista de Verificación de Contingencias y Auditoría

Antes de cerrar una contingencia técnica, reapertura o reversión, el Auditor y el Implementador DEBEN cotejar cada una de las siguientes casillas:

- [ ] **En Reapertura T9:** El incremento de versión menor está registrado en `spec.md`, las nuevas tareas técnicas en `tasks.md` fueron ejecutadas bajo TDD estricto y existe un nuevo dictamen `CONVERGIDO`.
- [ ] **En Regresión T11:** El estado retornó a `draft`, la casilla de aprobación de Gate G1 fue desmarcada formalmente, y el código previo que colisiona fue revertido o aislado en ramas de archivo.
- [ ] **En Reversión Gate G5:** La rama base fue restaurada mediante `git revert -m 1` sin reescribir la historia pública, y el pipeline continuo retornó a estado verde.
- [ ] **En Cancelación/Sustitución:** Las ramas de trabajo fueron eliminadas sin fusionar en la rama base, los metadatos de estado fueron actualizados y existen etiquetas de archivo (`archive/...`) para preservar hallazgos útiles si aplica.
- [ ] **En Resolución de Conflictos:** No se alteraron los Requisitos Funcionales aprobados, no se vulneró el aislamiento de capas de dominio y la totalidad de las suites de prueba aprobaron en local con código de salida `0`.
