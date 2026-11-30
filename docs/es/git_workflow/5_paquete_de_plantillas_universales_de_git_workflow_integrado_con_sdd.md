# Paquete de Plantillas Universales de Git Workflow Integrado con SDD

## 1. Guía Rápida de Formato de Commits (`COMMIT_CONVENTION.md`)

````markdown
# Guía Rápida de Formato de Commits y Trazabilidad SDD

## 1. Regla de Oro

Todo commit en el repositorio DEBE ser atómico, estar redactado en **idioma inglés técnico en modo imperativo** y estructurarse conforme a la especificación **Conventional Commits 1.0.0** enriquecida con metadatos de trazabilidad **RFC 822 (Git Trailers)**.

---

## 2. Estructura Obligatoria del Mensaje

```text
<type>(<scope>): <description>

<body>

<footer-key>: <footer-value>
```

### 2.1 Tipos Permitidos (`<type>`)

- `docs`: Modificación exclusiva de documentación técnica o especificaciones (`specs/`).
- `test`: Adición o refactorización de suites de prueba (`tests/`). Corresponde a la fase ROJO de TDD.
- `feat`: Implementación de código de producción (`src/`). Corresponde a la fase VERDE de TDD.
- `fix`: Corrección de un defecto que restaura la convergencia con la especificación.
- `refactor`: Reestructuración de código en `src/` conservando suites de prueba al 100% en verde.
- `chore`: Mantenimiento de configuración, linters o dependencias del repositorio.

### 2.2 Alcance (`<scope>`)

Indica el subsistema, módulo o frontera arquitectónica afectada (ej. `auth`, `payment`, `engine`, `storage`, `spec`, `governance`).

### 2.3 Reglas del Encabezado

- Longitud máxima: 72 caracteres.
- Modo imperativo: Utilizar `add`, `enforce`, `fix`, `refactor`, etc. (NO usar `added`, `fixes`, `adding`).
- Sin punto final en el asunto.

---

## 3. Pie de Trazabilidad Obligatorio (Git Trailers)

Todo commit de implementación o pruebas DEBE incluir los siguientes trailers al final del mensaje, separados del cuerpo por una línea en blanco:

| Trailer           | Obligatoriedad  | Descripción                                                                               | Ejemplo                   |
| :---------------- | :-------------- | :---------------------------------------------------------------------------------------- | :------------------------ |
| `Spec-ID`         | **Obligatorio** | Identificador formal del incremento SDD.                                                  | `Spec-ID: SPEC-001`       |
| `Task-ID`         | Condicional     | Tarea atómica de `tasks.md` ejecutada (obligatorio en `test`, `feat`, `fix`, `refactor`). | `Task-ID: T-002`          |
| `Requirement-Ref` | Condicional     | Requisito funcional EARS que satisface (obligatorio en código).                           | `Requirement-Ref: RF-001` |
| `Edge-Case-Ref`   | Opcional        | Caso borde cubierto de la especificación.                                                 | `Edge-Case-Ref: CB-003`   |
| `Acceptance-Ref`  | Opcional        | Criterio de aceptación verificado.                                                        | `Acceptance-Ref: CA-001`  |

---

## 4. Tríada Atómica TDD por Tarea (`T-xxx`)

Toda tarea de código de producción (`T-xxx`) de 15 a 30 minutos se materializa en una micro-secuencia innegociable de tres commits atómicos:

### Paso 1: ROJO (Falla esperada)

```text
test(auth): add failing unit test for token expiration handling

Assert that an expired JWT token returns an HTTP 401 Unauthorized status
and does not allow access to protected domain handlers.

Spec-ID: SPEC-001
Task-ID: T-002
Requirement-Ref: RF-001
Edge-Case-Ref: CB-003
```

### Paso 2: VERDE (Pasa la prueba)

```text
feat(auth): implement token expiration validation logic

Inspect the expiration timestamp claim and reject expired authorizations,
satisfying the test assertion without side effects.

Spec-ID: SPEC-001
Task-ID: T-002
Requirement-Ref: RF-001
Acceptance-Ref: CA-001
```

### Paso 3: REFACTOR (Limpieza conservando suite en verde)

```text
refactor(auth): extract expiration validation into dedicated utility

Simplify authentication handler logic by delegating claims inspection to
internal token validator without modifying external behavior.

Spec-ID: SPEC-001
Task-ID: T-002
Requirement-Ref: RF-001
```

---

## 5. Antipatrones Prohibidos

- **Commits masivos:** Prohibido registrar commits que combinen pruebas, código de negocio y especificaciones en un único nodo.
- **Mensajes informales:** Prohibido usar descripciones como `WIP`, `fixes`, `working`, `update`.
- **Inversión de Precedencia:** Prohibido registrar commits con código en `src/` antes del commit que certifica la aprobación de Gate G1 en `specs/SPEC-XXX/spec.md`.
````

---

## 2. Plantilla Universal de Solicitud de Fusión y Revisión (`MERGE_REQUEST_TEMPLATE.md`)

```markdown
# Solicitud de Fusión: [feat/SPEC-XXX]: <Título del Incremento>

## 1. Identificación del Incremento

- **ID de Especificación:** `SPEC-XXX`
- **Rama de Trabajo:** `feat/SPEC-XXX-slug-descriptivo`
- **Rama Destino (Base Protegida):** `main`
- **Versión del Incremento:** `vX.Y.Z`
- **Propietario / Revisor Humano:** `@usuario`

---

## 2. Enlaces Canónicos a Artefactos SDD en el Repositorio

- **Especificación Funcional (EARS):** [`specs/SPEC-XXX/spec.md`](./specs/SPEC-XXX/spec.md)
- **Protocolo de Clarificación:** [`specs/SPEC-XXX/clarify.md`](./specs/SPEC-XXX/clarify.md)
- **Plan de Arquitectura y Contratos:** [`specs/SPEC-XXX/plan.md`](./specs/SPEC-XXX/plan.md)
- **Matriz de Tareas Atómicas:** [`specs/SPEC-XXX/tasks.md`](./specs/SPEC-XXX/tasks.md)
- **Informe Independiente de Auditoría:** [`specs/SPEC-XXX/validation_report.md`](./specs/SPEC-XXX/validation_report.md)

---

## 3. Estado de Compuertas de Calidad Previas

### Gate G1: Aprobación Formal de Requisitos

- [x] Requisitos formulados bajo notación formal EARS en `spec.md`.
- [x] Protocolo de clarificación cerrado en `clarify.md`.
- [x] **Aprobación de Gate G1 rubricada por el Propietario en `spec.md`:** `[x] G1: Approved`

### Gate G2: Verificación Estructural de Tareas

- [x] Grafo acíclico de tareas (`T-001` a `T-nnn`) dimensionado en ventanas de 15 a 30 minutos.
- [x] Cobertura matemática 100%: $\text{RF} + \text{CB} \implies \text{CA} \implies \text{T}$.
- [x] Verificación de estructura determinista ejecutada con código de salida `0`.

### Gate G3: Ejecución de Implementación TDD

- [x] Secuencia atómica de commits (Rojo-Verde-Refactor) por cada tarea `T-xxx`.
- [x] Cobertura de pruebas unitarias e integración en verde al 100%.
- [x] Todas las tareas marcadas como completadas (`- [x]`) en `tasks.md`.

---

## 4. Estado de Gate G4 (Auditoría de Convergencia)

- **Dictamen del Auditor Independiente:** `CONVERGIDO`
- **Fecha de Emisión del Reporte:** `AAAA-MM-DD`
- **Aprobación del Propietario para Integración:** `[x] G4: Approved`

> **Nota de Gobernanza:** Si el reporte de auditoría marca `NO CONVERGIDO`, la integración queda bloqueada de forma ineludible hasta resolver las desviaciones bajo el protocolo T9 o T11.

---

## 5. Lista de Verificación Previa a la Fusión en Rama Base (Gate G5)

El operador o sistema de integración continua DEBE verificar:

- [ ] **Sin Avance Rápido Obligatorio:** La fusión DEBE ejecutarse con la bandera `--no-ff` generando un commit de doble padre (`merge commit`).
- [ ] **Pre-vuelo Virtual Limpio:** El comando `git merge-tree` no arroja conflictos textuales ni lógicos.
- [ ] **Historial Inmutable:** No existen reescrituras forzadas (`push --force`) en la rama de incremento.
- [ ] **Trailers Presentes:** Todos los commits de implementación incluyen `Spec-ID`, `Task-ID` y `Requirement-Ref`.
- [ ] **Segregación RBAC:** El rol Auditor no modificó archivos en `src/` o `tests/`.
- [ ] **Pipeline Continuo Exitoso:** Las suites de regresión y seguridad ejecutadas en la integración virtual arrojaron código de salida `0`.
- [ ] **Limpieza de Rama:** La rama `feat/SPEC-XXX-slug` y su árbol de trabajo secundario (_worktree_) están listos para ser eliminados inmediatamente tras la fusión.
```

---

## 3. Especificación Funcional de Validaciones Automáticas Locales (`GIT_HOOKS_SPEC.md`)

````markdown
# Especificación Funcional de Ganchos Locales de Git (Git Hooks) para SDD

## 1. Propósito y Arquitectura

Este documento establece la especificación técnica de los ganchos de control de versiones locales ejecutados en la estación de trabajo de desarrolladores y agentes de software. Los ganchos actúan como el **primer anillo de contención**, garantizando que ningún commit o push viole el estándar metodológico SDD antes de alcanzar el servidor central.

---

## 2. Gancho: `hooks/commit-msg`

### 2.1 Momento de Ejecución

Se activa de forma automática tras redactarse el mensaje del commit y antes de que el objeto commit sea asentado en la base de datos de Git. Recibe como argumento la ruta al archivo temporal que contiene el mensaje (`$1`).

### 2.2 Requisitos y Reglas de Validación

1. **Convención de Encabezado:**
   - DEBE coincidir con la expresión regular: `^(docs|test|feat|fix|refactor|chore)(\([a-z0-9_-]+\))?: [a-z0-9].{1,70}$`
   - Si el tipo es `feat`, `fix` o `test`, el `<scope>` es **obligatorio**.
2. **Validación de Idioma y Modo Imperativo:**
   - La primera palabra de la descripción no puede ser un participio pasado (`added`, `fixed`) ni un gerundio (`adding`, `fixing`).
3. **Validación de Trailers RFC 822:**
   - Si el tipo de commit es `feat`, `fix` o `test`:
     - DEBE contener el trailer `Spec-ID: SPEC-[0-9]{3,}`.
     - DEBE contener el trailer `Task-ID: T-[0-9]{3,}`.
     - DEBE contener el trailer `Requirement-Ref: RF-[0-9]{3,}`.

### 2.3 Script de Referencia en Bash (`hooks/commit-msg`)

```bash
#!/usr/bin/env bash
set -euo pipefail

COMMIT_MSG_FILE="$1"
HEADER=$(head -n 1 "$COMMIT_MSG_FILE")

# Validar formato Conventional Commits
PATTERN="^(docs|test|feat|fix|refactor|chore)(\([a-z0-9_-]+\))?: [a-z0-9].{1,70}$"
if [[ ! "$HEADER" =~ $PATTERN ]]; then
  echo "ERROR commit-msg: Header format invalid."
  echo "Expected: <type>(<scope>): <description>"
  exit 1
fi

TYPE=$(echo "$HEADER" | sed -E 's/^([a-z]+).*/\1/')

# Si es código o pruebas, validar trailers de trazabilidad SDD
if [[ "$TYPE" =~ ^(feat|fix|test)$ ]]; then
  if ! grep -qE "^Spec-ID: SPEC-[0-9]{3,}" "$COMMIT_MSG_FILE"; then
    echo "ERROR commit-msg: Missing required trailer 'Spec-ID: SPEC-XXX'."
    exit 1
  fi
  if ! grep -qE "^Task-ID: T-[0-9]{3,}" "$COMMIT_MSG_FILE"; then
    echo "ERROR commit-msg: Missing required trailer 'Task-ID: T-XXX'."
    exit 1
  fi
  if ! grep -qE "^Requirement-Ref: RF-[0-9]{3,}" "$COMMIT_MSG_FILE"; then
    echo "ERROR commit-msg: Missing required trailer 'Requirement-Ref: RF-XXX'."
    exit 1
  fi
fi

exit 0
```

---

## 3. Gancho: `hooks/pre-commit`

### 3.1 Momento de Ejecución

Se ejecuta al invocar `git commit`, antes de solicitar el mensaje. Inspecciona el área de preparación (_staging area_ o índice de Git).

### 3.2 Requisitos y Reglas de Validación

1. **Detección de Marcadores Residuales de Conflicto:**
   - Comprueba que los archivos preparados no contengan cadenas `<<<<<<<`, `=======` ni `>>>>>>>`.
2. **Restricción de Atomicidad de Rol (RBAC Local):**
   - Un commit NO DEBE contener simultáneamente cambios en `specs/` y en `src/`. Las especificaciones y el código co-evolucionan mediante commits separados y secuenciales.
3. **Bloqueo de Archivos Temporales y Secretos:**
   - Comprueba que ningún archivo `.env`, `.pem`, `.key` o de depuración temporal esté presente en `git diff --cached --name-only`.

### 3.3 Script de Referencia en Bash (`hooks/pre-commit`)

```bash
#!/usr/bin/env bash
set -euo pipefail

# 1. Comprobar marcadores de conflicto residuales
if git diff --cached -S"<<<<<<" --quiet; then
  :
else
  echo "ERROR pre-commit: Residual merge conflict markers detected in staged files."
  exit 1
fi

STAGED_FILES=$(git diff --cached --name-only)

# 2. Impedir mezcla de especificación funcional y código en el mismo commit
HAS_SPECS=$(echo "$STAGED_FILES" | grep -E '^specs/.*/(spec|plan)\.md$' || true)
HAS_SRC=$(echo "$STAGED_FILES" | grep -E '^src/' || true)

if [[ -n "$HAS_SPECS" && -n "$HAS_SRC" ]]; then
  echo "ERROR pre-commit: Spec changes and production code cannot be committed together."
  echo "Commit spec updates first, approve Gate G1, then commit implementation code."
  exit 1
fi

# 3. Bloquear fuga de secretos o credenciales
if echo "$STAGED_FILES" | grep -E '\.(env|pem|key|secret)$' > /dev/null; then
  echo "ERROR pre-commit: Attempting to commit credentials or environment secrets."
  exit 1
fi

exit 0
```

---

## 4. Gancho: `hooks/pre-push`

### 4.1 Momento de Ejecución

Se activa antes de transferir objetos al repositorio remoto durante `git push`. Recibe como entrada estándar las referencias locales y remotas.

### 4.2 Requisitos y Reglas de Validación

1. **Protección de Rama Base:**
   - Si la referencia de destino es `refs/heads/main` o `refs/heads/master`, bloquea el push directo salvo que sea ejecutado por el orquestador de fusiones autorizadas.
2. **Invariante Gate G1 (Verificación Pre-Envío):**
   - Si se empujan commits con modificaciones en `src/`, el script verifica que en la historia de la rama exista un commit que marque `[x] G1: Approved` en el archivo `spec.md` correspondiente.

### 4.3 Script de Referencia en Bash (`hooks/pre-push`)

```bash
#!/usr/bin/env bash
set -euo pipefail

REMOTE="$1"
URL="$2"

while read -r LOCAL_REF LOCAL_OID REMOTE_REF REMOTE_OID; do
  # Bloquear pushes directos a la rama base protegida
  if [[ "$REMOTE_REF" =~ refs/heads/(main|trunk)$ ]]; then
    echo "ERROR pre-push: Direct push to base branch '$REMOTE_REF' is strictly forbidden."
    echo "Use isolated increment branches and integrate via validated merge requests."
    exit 1
  fi

  # Validar que si hay código en src/, Gate G1 esté aprobado
  if git log "${REMOTE_OID}..${LOCAL_OID}" --name-only 2>/dev/null | grep -q '^src/'; then
    # Verificar existencia de firma en spec.md
    if ! git grep -q "\[x\] G1: Approved" "${LOCAL_OID}:specs/"; then
      echo "ERROR pre-push: Found production code without Gate G1 approval in specs/."
      echo "Obtain human owner approval in spec.md before pushing implementation code."
      exit 1
    fi
  fi
done

exit 0
```
````

---

## 4. Plantilla Estructurada de Registro de Cambios (`CHANGELOG_TEMPLATE.md`)

```markdown
# Registro de Cambios del Proyecto (CHANGELOG)

Todas las alteraciones notables de este proyecto están documentadas en este archivo. El formato se adhiere rígidamente al estándar **Keep a Changelog** y al **Versionamiento Semántico (SemVer 2.0.0)**. Cada entrega consolidada está vinculada a su etiqueta anotada inmutable (Gate G6) y a sus incrementos `SPEC-XXX`.

---

## [Unreleased]

_Espacio reservado para incrementos fusionados en la rama base que aguardan la compuerta de liberación Gate G6._

### Added

- Incrementos o capacidades funcionales recién integradas.

### Changed

- Modificaciones en contratos de interfaz o comportamiento existente.

### Fixed

- Corrección de divergencias o defectos detectados en producción.

---

## [1.2.0] - 2026-11-26

- **Etiqueta Anotada de Liberación:** `v1.2.0` (Gate G6)
- **Commit de Integración:** `4a8b1c9` (`git merge --no-ff`)
- **Incrementos Incorporados:** `SPEC-003`

### Added

- Implementación de lista de revocación de identificadores de sesión en memoria con validación en tiempo constante ([`SPEC-003`](./specs/SPEC-003/spec.md)).
- Cobertura de pruebas unitarias y de integración para bloqueo ante intentos sucesivos inválidos ([`T-001`](./specs/SPEC-003/tasks.md), [`T-002`](./specs/SPEC-003/tasks.md)).

### Changed

- Optimización de estructura de almacenamiento interno de tokens reemplazando iteración lineal por tabla hash ([`SPEC-003`](./specs/SPEC-003/plan.md)).

### Security

- Prevención de vectores de fuerza bruta mediante tiempo de bloqueo temporal tras cinco fallos consecutivos ([`CB-003`](./specs/SPEC-003/spec.md)).

---

## [1.1.0] - 2026-11-15

- **Etiqueta Anotada de Liberación:** `v1.1.0` (Gate G6)
- **Commit de Integración:** `7654321` (`git merge --no-ff`)
- **Incrementos Incorporados:** `SPEC-002`

### Added

- Adaptador de persistencia relacional para almacenamiento distribuido de eventos de dominio ([`SPEC-002`](./specs/SPEC-002/spec.md)).
- Contrato de interfaz formal para exportación de registros de auditoría en formato JSON canónico ([`SPEC-002`](./specs/SPEC-002/plan.md)).

### Fixed

- Corrección de fuga de descriptores de conexión durante reintentos de red bajo latencia extrema ([`SPEC-002`](./specs/SPEC-002/spec.md), [`CB-001`](./specs/SPEC-002/spec.md)).

---

## [1.0.0] - 2026-11-01

- **Etiqueta Anotada de Liberación:** `v1.0.0` (Gate G6)
- **Commit de Integración:** `1029384` (`git merge --no-ff`)
- **Incrementos Incorporados:** `SPEC-001`

### Added

- Constitución del repositorio y reglas fundamentales de gobernanza agéntica ([`constitution.md`](./constitution.md)).
- Mecanismo base de autenticación con firma criptográfica y validación de cabeceras ([`SPEC-001`](./specs/SPEC-001/spec.md)).
- Estructura universal de carpetas y ganchos de servidor para control de acceso y trazabilidad RFC 822.

---

[Unreleased]: #
[1.2.0]: #v1.2.0
[1.1.0]: #v1.1.0
[1.0.0]: #v1.0.0
```

---

## 5. Lista de Verificación para la Adopción de las Plantillas

Al inicializar un repositorio que opere bajo este estándar, confirme el cumplimiento de los siguientes pasos:

- [ ] Ubicar `COMMIT_CONVENTION.md` en la raíz del repositorio o dentro de `.governance/` para consulta obligatoria de desarrolladores y agentes.
- [ ] Configurar `MERGE_REQUEST_TEMPLATE.md` en el directorio de plantillas de revisión del repositorio.
- [ ] Instalar los scripts de `GIT_HOOKS_SPEC.md` dentro de `.git/hooks/` o en un directorio gestionado del proyecto (`hooks/`) otorgándoles permisos de ejecución (`chmod +x`).
- [ ] Inicializar `CHANGELOG.md` con la plantilla canónica, asegurando que cada corte de versión se acompañe de una etiqueta anotada (`git tag -a vX.Y.Z`).
