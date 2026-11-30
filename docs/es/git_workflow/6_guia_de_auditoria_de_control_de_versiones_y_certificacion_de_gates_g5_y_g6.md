# Guía de Auditoría de Control de Versiones y Certificación de Gates G5 y G6

## 1. Lista de Verificación Binaria para Certificación de Integración en Rama Base (Gate G5)

La compuerta **Gate G5** constituye la barrera definitiva de integridad estructural antes de incorporar cualquier cambio al tronco o rama base protegida (`main` / `trunk`). El auditor técnico o el sistema automatizado de control de acceso DEBE validar cada criterio bajo una lógica binaria estricta (**APROBADO / RECHAZADO**). La presencia de un solo fallo descalifica inmediatamente la integración.

```text
                    FLUJO DE CERTIFICACIÓN BINARIA - GATE G5
┌────────────────────────┐     ┌────────────────────────┐     ┌────────────────────────┐
│ ESTADO PREVIO (G4)     │────▶│ INTEGRACIÓN VIRTUAL    │────▶│ FUSIÓN NO-FF (G5)      │
│ validation_report.md   │     │ git merge-tree limpio  │     │ Nodo con doble padre   │
│ Dictamen: CONVERGIDO   │     │ Pipeline CI (Exit: 0)  │     │ Limpieza de rama       │
└────────────────────────┘     └────────────────────────┘     └────────────────────────┘
```

|    ID     | Criterio de Auditoría                               | Método de Verificación Técnica en Git                                                                           | Condición de Aprobación                                                                                                                                                                                     |           Veredicto           |
| :-------: | :-------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------: |
| **G5-C1** | **Estado Previo Validado (Gate G4)**                | Inspección de metadatos en `specs/SPEC-XXX/spec.md` y `specs/SPEC-XXX/validation_report.md`.                    | `status: validated` con reporte emitido por auditor independiente bajo dictamen inequívoco `CONVERGIDO` y rúbrica humana en Gate G4.                                                                        | [ ] APROBADO<br>[ ] RECHAZADO |
| **G5-C2** | **Pre-vuelo Virtual Determinista**                  | `git merge-tree $(git merge-base HEAD feat/SPEC-XXX-slug) HEAD feat/SPEC-XXX-slug`                              | La salida no genera marcadores de conflicto (`<<<<<<<`, `=======`), colisiones de esquemas ni discrepancias de árbol.                                                                                       | [ ] APROBADO<br>[ ] RECHAZADO |
| **G5-C3** | **Fusión Estructural Sin Avance Rápido**            | Inspección topológica del commit generado:<br>`git rev-list --parents -n 1 <merge-commit-hash>`                 | El commit de integración posee exactamente dos padres (`2-parent commit`). Queda terminantemente prohibido el avance rápido (`--ff-only`) y el aplastamiento (`squash`).                                    | [ ] APROBADO<br>[ ] RECHAZADO |
| **G5-C4** | **Pureza del Commit de Fusión (Sin Contaminación)** | `git diff-tree --cc <merge-commit-hash>`                                                                        | El commit de fusión no introduce modificaciones manuales, ajustes sintácticos ni lógica adicional ajena a los commits auditados en la rama de incremento.                                                   | [ ] APROBADO<br>[ ] RECHAZADO |
| **G5-C5** | **Validación Determinista de Pipeline Central**     | Ejecución de compilación, linters, análisis de seguridad y suites de regresión sobre el árbol integrado.        | Código de salida terminal idéntico a cero (`exit code 0`). Cero advertencias toleradas (_zero-warning policy_).                                                                                             | [ ] APROBADO<br>[ ] RECHAZADO |
| **G5-C6** | **Limpieza Integral de Ramas Efímeras**             | Comprobación de referencias locales y remotas:<br>`git branch --list feat/SPEC-XXX-slug`<br>`git worktree list` | La rama efímera `feat/SPEC-XXX-slug` ha sido eliminada local y remotamente (`git branch -d`). Los árboles de trabajo vinculados (_linked worktrees_) fueron desmontados y depurados (`git worktree prune`). | [ ] APROBADO<br>[ ] RECHAZADO |

---

## 2. Lista de Verificación Binaria para Certificación de Liberación de Versión (Gate G6)

La compuerta **Gate G6** gobierna la conversión de incrementos validados en una versión productiva inmutable, confiriendo a la especificación el estado terminal `released`.

```text
                    CADENA DE CUSTODIA Y AUDITORÍA - GATE G6
┌────────────────────────┐     ┌────────────────────────┐     ┌────────────────────────┐
│ RÚBRICA DEL OWNER      │────▶│ ACTUALIZACIÓN FORMAL   │────▶│ ETIQUETA ANOTADA       │
│ Aprobación explícita   │     │ • CHANGELOG.md         │     │ git tag -a vX.Y.Z      │
│ de liberación          │     │ • Índice de specs      │     │ Inmutable en remoto    │
└────────────────────────┘     └────────────────────────┘     └────────────────────────┘
```

|    ID     | Criterio de Auditoría                                    | Método de Verificación Técnica en Git                                                                        | Condición de Aprobación                                                                                                                                                                                               |           Veredicto           |
| :-------: | :------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------: |
| **G6-C1** | **Aprobación Humana de Liberación**                      | Comprobación de rúbrica en `spec.md` o registro formal de acta de release.                                   | Autorización explícita del Propietario del Producto con firma verificable. Queda prohibida la autofirma agéntica de liberación.                                                                                       | [ ] APROBADO<br>[ ] RECHAZADO |
| **G6-C2** | **Correspondencia y Actualización de `CHANGELOG.md`**    | Inspección de diferencias contra el commit anterior:<br>`git diff HEAD~1 HEAD -- CHANGELOG.md`               | El bloque `[Unreleased]` se trasladó a una sección formal con la versión `[X.Y.Z]` y fecha `AAAA-MM-DD`. Cada cambio está clasificado (`Added`, `Changed`, `Fixed`, `Security`) y referencia a `SPEC-XXX`.            | [ ] APROBADO<br>[ ] RECHAZADO |
| **G6-C3** | **Actualización del Índice Maestro de Especificaciones** | Inspección del archivo central de registro de especificaciones (`specs/README.md` o catálogo institucional). | El incremento `SPEC-XXX` pasa formalmente de `validated` a su estado terminal inmutable: `released`.                                                                                                                  | [ ] APROBADO<br>[ ] RECHAZADO |
| **G6-C4** | **Conformidad Estricta con Versionamiento Semántico**    | Auditoría de impacto contractual según SemVer 2.0.0:<br>`git log <commit-integracion>..HEAD --oneline`       | Si hay cambios incompatibles de contrato (`BREAKING CHANGE` o `!`): incremento `MAJOR`. Si hay nuevas capacidades funcionales (`feat`): incremento `MINOR`. Si hay correcciones internas (`fix`): incremento `PATCH`. | [ ] APROBADO<br>[ ] RECHAZADO |
| **G6-C5** | **Emisión de Etiqueta Anotada e Inmutable**              | `git cat-file -t vX.Y.Z`<br>`git tag -v vX.Y.Z` (si aplica firma GPG/SSH)                                    | La etiqueta es un objeto anotado completo (`tag`, no etiqueta ligera `commit`), incluye autor, fecha, mensaje formal referenciando a `SPEC-XXX` y firma criptográfica verificable.                                    | [ ] APROBADO<br>[ ] RECHAZADO |
| **G6-C6** | **Inmutabilidad y Publicación en Remoto**                | `git ls-remote --tags origin vX.Y.Z`                                                                         | La etiqueta existe en el servidor central. Las políticas de servidor tienen bloqueada la reubicación o borrado forzado de etiquetas (`git push --force` sobre tags prohibido).                                        | [ ] APROBADO<br>[ ] RECHAZADO |

---

## 3. Procedimiento de Auditoría Forense de Trazabilidad en Git

La auditoría forense comprueba matemáticamente que **cada línea de código ejecutable integrada al repositorio responde exclusivamente a una intención formalmente aprobada**, verificando la ausencia total de código huérfano, parches no especificados o deriva de intención (_intent drift_).

```text
                    CADENA DE TRAZABILIDAD DETERMINISTA FORENSE
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│ Requisitos EARS │────▶│ Criterios de    │────▶│ Tareas Atómicas │────▶│ Commits TDD     │
│ RF-xxx / CB-xxx │     │ Aceptación (CA) │     │ T-001..T-nnn    │     │ (src/ + tests/) │
└─────────────────┘     └─────────────────┘     └─────────────────┘     └─────────────────┘
```

### Paso 1: Extracción del Árbol de Cambios y Aislamiento de Commits

El auditor aísla los commits incorporados en la rama de incremento respecto a la rama base mediante el cálculo del ancestro común:

```bash
BASE_COMMIT=$(git merge-base main feat/SPEC-XXX-slug)
git log ${BASE_COMMIT}..feat/SPEC-XXX-slug --reverse --format="%h|%an|%s"
```

### Paso 2: Verificación de Precedencia Topológica (Invariante Gate G1)

Se audita que ningún archivo en `src/` o `tests/` haya sido introducido o modificado antes del commit que certifica la aprobación de Gate G1 por el Propietario:

```bash
# 1. Localizar el hash del commit que aprobó Gate G1 en spec.md
G1_COMMIT=$(git log ${BASE_COMMIT}..feat/SPEC-XXX-slug -S"[x] G1: Approved" --format="%h")

# 2. Comprobar que no existen commits previos que toquen código de producción
INVALID_PRE_COMMITS=$(git log ${BASE_COMMIT}..${G1_COMMIT}~1 --name-only | grep -E '^(src|tests)/' || true)

if [ -n "$INVALID_PRE_COMMITS" ]; then
  echo "DICTAMEN: RECHAZADO - Violación de precedencia: Existe código previo a la aprobación formal de Gate G1."
  exit 1
fi
```

### Paso 3: Auditoría Automatizada de Trailers RFC 822 en Commits

Cada commit que toque rutas ejecutables DEBE contener metadatos estructurados válidos. Se ejecuta una inspección mediante `git log` y expresiones regulares:

```bash
COMMITS_TO_AUDIT=$(git rev-list ${BASE_COMMIT}..feat/SPEC-XXX-slug)

for COMMIT in $COMMITS_TO_AUDIT; do
  # Verificar si el commit altera código de producción o pruebas
  DIFF_FILES=$(git diff-tree --no-commit-id --name-only -r "$COMMIT")

  if echo "$DIFF_FILES" | grep -qE '^(src|tests)/'; then
    # Inspeccionar presencia obligatoria de trailers RFC 822
    SPEC_ID=$(git log -1 --format="%(trailers:key=Spec-ID,valueonly)" "$COMMIT" | tr -d '[:space:]')
    TASK_ID=$(git log -1 --format="%(trailers:key=Task-ID,valueonly)" "$COMMIT" | tr -d '[:space:]')
    REQ_REF=$(git log -1 --format="%(trailers:key=Requirement-Ref,valueonly)" "$COMMIT" | tr -d '[:space:]')

    if [ -z "$SPEC_ID" ] || [ -z "$TASK_ID" ] || [ -z "$REQ_REF" ]; then
      echo "FALLO FORENSE en commit $COMMIT: Metadatos RFC 822 incompletos."
      echo "Detalle: Spec-ID='$SPEC_ID', Task-ID='$TASK_ID', Requirement-Ref='$REQ_REF'"
      exit 1
    fi
  fi
done
```

### Paso 4: Reconciliación Bidireccional entre `tasks.md` y el Historial Git

El auditor cruza el inventario de tareas técnicas con los commits asentados en el repositorio:

1. **Verificación de Completitud de Tareas:** Se comprueba que cada tarea `T-xxx` declarada en `specs/SPEC-XXX/tasks.md` posea su correspondiente tríada de commits (Rojo: `test`, Verde: `feat`, Refactor: `refactor`).
2. **Detección de Tareas Fantasma en Código:** Se verifica que no existan trailers `Task-ID: T-yyy` en los commits que no correspondan a una tarea formalmente registrada y aprobada en `tasks.md`.

```bash
# Extraer todos los Task-IDs del historial de Git
GIT_TASKS=$(git log ${BASE_COMMIT}..feat/SPEC-XXX-slug --format="%(trailers:key=Task-ID,valueonly)" | sed '/^$/d' | sort -u)

# Comparar contra tasks.md
for TSK in $GIT_TASKS; do
  if ! grep -q "### Tarea: $TSK" specs/SPEC-XXX/tasks.md; then
    echo "FALLO FORENSE: Tarea huérfana detectada en Git ($TSK) no documentada en tasks.md."
    exit 1
  fi
done
```

### Paso 5: Detección de Código Huérfano Mediante `git blame` Forense

Para cada archivo modificado en `src/`:

1. El auditor ejecuta `git blame` sobre las líneas añadidas:
   ```bash
   git blame -l -s -w ${BASE_COMMIT}..feat/SPEC-XXX-slug -- src/
   ```
2. Para cada línea, se extrae el hash del commit y se valida su cadena de custodia:
   $$\text{Línea de código} \implies \text{Commit} \implies \text{Task-ID} \implies \text{tasks.md} \implies \text{Requirement-Ref (EARS)} \implies \text{spec.md}$$
3. **Criterio de Rechazo:** Si se localiza una sola función, rama condicional o mutación de estado que carezca de respaldo en un Requisito Funcional (`RF-xxx`) o Caso Borde (`CB-xxx`), se levanta un **Hallazgo Crítico de Desviación de Intención** (_Critical Intent Drift_), bloqueando la integración en Gate G5.

### Paso 6: Verificación de Invarianza en Pruebas durante la Auditoría

Se certifica que el rol Auditor no haya alterado las pruebas para forzar un falso dictamen favorable:

```bash
# El árbol criptográfico de tests/ debe ser idéntico al emitirse el reporte de validación
HASH_TESTS_BEFORE=$(git rev-parse ${BASE_COMMIT}:tests)
HASH_TESTS_AUDITED=$(git rev-parse feat/SPEC-XXX-slug:tests)

# Validar que los cambios en tests fueron introducidos exclusivamente por tareas TDD autorizadas
git log ${BASE_COMMIT}..feat/SPEC-XXX-slug --author="Auditor" -- tests/
```

Si se detecta cualquier commit del auditor afectando la carpeta `tests/`, la auditoría se anula de inmediato por vulneración del principio de segregación de funciones (RBAC).

---

## 4. Dictamen Final de Certificación

```text
================================================================================
                     CERTIFICADO DE AUDITORÍA SDD & GIT
================================================================================
INCREMENTO AUDITADO:      SPEC-XXX
RAMA DE TRABAJO:          feat/SPEC-XXX-slug
RAMA BASE:                main
VERSIÓN ASIGNADA:         vX.Y.Z

COMPUERTA GATE G5 (Integración Base):
[ ] CERTIFICADA (Aprobada para merge --no-ff)
[ ] RECHAZADA (Requiere subsanación técnica T9 o regresión T11)

COMPUERTA GATE G6 (Liberación Formal):
[ ] CERTIFICADA (Autorizada para git tag -a inmutable)
[ ] RECHAZADA (Documentación o firmas incompletas)

FIRMA DEL AUDITOR INDEPENDIENTE:    ___________________________________
FIRMA DEL PROPIETARIO DEL PRODUCTO: ___________________________________
FECHA DE CERTIFICACIÓN:             AAAA-MM-DD
================================================================================
```
