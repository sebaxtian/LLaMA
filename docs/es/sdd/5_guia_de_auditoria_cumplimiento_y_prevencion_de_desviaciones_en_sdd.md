# Guía de Auditoría, Cumplimiento y Prevención de Desviaciones en SDD

**Estándar de Calidad Universal, Detección de Desviaciones y Criterios Objetivos de Certificación**

---

## 1. Lista de Verificación (Checklist) Maestra de Cumplimiento por Etapa

Esta lista de verificación consolida los controles normativos obligatorios a lo largo de las 7 etapas del ciclo de vida de Desarrollo Basado en Especificaciones (_Spec-Driven Development_ - SDD). El cumplimiento de cada punto es binario (SÍ / NO); la presencia de una sola casilla insatisfecha al momento de evaluar una compuerta (_Quality Gate_) constituye una no conformidad que bloquea el avance del proyecto.

### Etapa 1: Constitución y Gobernanza Base del Repositorio

- [ ] **Jerarquía Normativa Suprema:** Existe un documento constitucional base aprobado que declara formalmente que la especificación manda sobre el código ejecutable y prevalece ante cualquier contradicción técnica.
- [ ] **Aislamiento Total del Dominio:** Se encuentra normada la prohibición estricta de que las entidades de dominio y reglas de negocio importen adaptadores de infraestructura, controladores, frameworks web o librerías de persistencia directa.
- [ ] **Límites de Seguridad y Catálogo Aprobado (_Guardrails_):** Se define la lista blanca exhaustiva de dependencias, lenguajes, esquemas de tipado estricto y versiones de _runtime_ permitidas; queda prohibida la incorporación de librerías no aprobadas.
- [ ] **Directivas Operativas de Contexto (System Prompt de Repositorio):** El repositorio cuenta con un documento unificado de contexto operativo que define los comandos canónicos de ejecución (instalación, linters, pruebas automatizadas, chequeo de tipos) y las restricciones explícitas («Qué NO hacer»).
- [ ] **Políticas de Integración Continua Automatizada:** Se encuentran configurados pipelines automáticos que ejecutan los chequeos de calidad estáticos y dinámicos con terminación obligatoria en código de salida limpio (cero errores y cero advertencias).

### Etapa 2: Especificación Funcional (Specify)

- [ ] **Frontmatter y Metadatos Unívocos:** La especificación declara todos los campos formales de encabezado: identificador del incremento, título, estado inicial en `draft`, versión semántica, autor/propietario y rama de trabajo asignada.
- [ ] **Aislamiento Estricto del QUÉ:** La especificación no contiene detalles técnicos de implementación (nombres de archivos de código, nombres de clases o métodos, esquemas SQL/DDL, comandos de terminal o frameworks).
- [ ] **Sintaxis Formal EARS al 100%:** La totalidad de los requisitos funcionales (`RF-xxx`) están formulados exclusivamente bajo los patrones sintácticos de EARS (Ubicuo, Dirigido por Eventos, Dirigido por Estados, Característica Opcional, Excepción o Complejo).
- [ ] **Definición Explícita de Casos Borde (`CB-xxx`):** Se declaran formalmente los escenarios de límite de datos, entradas vacías, desbordamientos y fallos de infraestructura utilizando el patrón de comportamiento no deseado (`SI ... ENTONCES`).
- [ ] **Delimitación Fuera de Alcance (_Out of Scope_):** La especificación define con precisión las características e integraciones que NO forman parte del incremento actual para prevenir la sobreingeniería.
- [ ] **Línea Obligatoria de Cobertura en Criterios de Aceptación:** Cada criterio de aceptación (`CA-xxx`) incluye al pie la línea de trazabilidad: `Cubre: RF-xxx, CB-xxx`. No se admiten requisitos ni casos borde huérfanos.

### Etapa 3: Clarificación y Auditoría de Ambigüedades (Clarify)

- [ ] **Inspección de Puntos Ciegos y Ambigüedades (`AMB-xxx`):** Se encuentra documentado el registro de auditoría estática con la descripción del vacío, la pregunta formulada al Propietario, la respuesta oficial y la decisión adoptada.
- [ ] **Política de Cero Suposiciones (_Zero-Assumption_):** Ningún desarrollador o agente ha asumido reglas de negocio o valores por defecto sin una decisión formal del Propietario transcrita en el registro.
- [ ] **Retroalimentación Efectiva mediante Parches en `spec.md`:** Todas las decisiones tomadas en la clarificación han sido transferidas a la especificación funcional mediante parches de texto trazables (nuevas cláusulas EARS o ajuste de umbrales).
- [ ] **Cierre de Casillas en `clarify.md`:** No subsiste ninguna casilla abierta (`- [ ]`) en el registro de clarificación; el documento se encuentra formalmente cerrado.
- [ ] **Superación y Firma de Gate G1:** La especificación transiciona a estado `clarified` y el Propietario rubrica la aprobación de G1 en la sección protegida antes de habilitar la planificación técnica.

### Etapa 4: Planificación Técnica y Arquitectura (Plan)

- [ ] **Trazabilidad Normativa:** El plan técnico referencia explícitamente la especificación funcional clarificada, el registro de clarificación cerrado y el marco constitucional.
- [ ] **Definición de Contratos e Interfaces:** Se detallan los esquemas formales de datos (JSON Schema, DDL/SQL, DTOs tipados) y las firmas completas de operaciones de entrada/salida (parámetros, retornos y excepciones).
- [ ] **Decisiones Arquitectónicas Justificadas (`ADR-xxx`):** Cada decisión de ingeniería declara explícitamente: decisión tomada, justificación técnica y **alternativas descartadas** con el motivo de su exclusión.
- [ ] **Estrategia Formal de Pruebas Automatizadas:** El plan define las suites de pruebas unitarias, de integración y de contrato exigidas, asociadas a los requisitos de la especificación.
- [ ] **Matriz de Cobertura de Ingeniería:** Existe una correspondencia unívoca entre cada requisito funcional (`RF-xxx`) o caso borde (`CB-xxx`) con el componente de software y la prueba automatizada que lo verifica.

### Etapa 5: Descomposición en Tareas Atómicas (Tasks)

- [ ] **Atomicidad y Dimensión Temporal:** Cada tarea está dimensionada para completarse en un bloque acotado de **15 a 30 minutos** (o en una ventana de contexto individual de agente autónomo).
- [ ] **Estructura Estándar de Ocho Campos por Tarea:** Toda tarea (`T-xxx`) incluye sin omisiones: Identificador y Título, Dependencias, Requisitos Cubiertos (`RF-xxx`, `CB-xxx`), Criterio de Aceptación (`CA-xxx`), Archivos Autorizados, Estimación, Validación Automatizada y campo reservado para Evidencia.
- [ ] **Dependencias Acíclicas Estrictas:** Las tareas están secuenciadas lógicamente sin dependencias circulares (primero modelos y contratos base, luego lógica de dominio, persistencia y adaptadores).
- [ ] **Confinamiento de Archivos Autorizados:** Cada tarea restringe explícitamente las rutas que pueden ser creadas o modificadas durante su ejecución.
- [ ] **Superación y Verificación de Gate G2:** Se verifica automáticamente la cobertura bidireccional completa al 100% (`RF/CB → CA → T`) antes de habilitar la implementación.

### Etapa 6: Implementación Guiada por Pruebas (Implement)

- [ ] **Ciclo TDD Estricto (Test-First):** Se constata la ejecución rigurosa de las tres fases por tarea:
  - _Fase Roja:_ Creación de la prueba automatizada y confirmación de que falla debido a la ausencia de código.
  - _Fase Verde:_ Escritura del código mínimo indispensable para que la prueba pase exitosamente al 100%.
  - _Refactorización:_ Limpieza de código y verificación limpia de linters y análisis de tipos estáticos.
- [ ] **Aislamiento Operativo:** La implementación se realiza tarea por tarea; queda prohibido implementar múltiples tareas en paralelo dentro de la misma sesión o modificar archivos fuera de los autorizados.
- [ ] **Transcripción Literal de Evidencia:** Cada tarea completada incluye en su bloque de evidencia la transcripción real de la consola (comando ejecutado, resumen de pruebas y código de salida 0).
- [ ] **Casillas Cerradas al 100%:** Todas las tareas de `tasks.md` están marcadas con `- [x]`.
- [ ] **Superación y Verificación de Gate G3:** La suite completa de pruebas locales y análisis estáticos finaliza con 100% de éxito antes de autorizar la auditoría de validación.

### Etapa 7: Validación, Auditoría de Convergencia y Liberación (Validate & Release)

- [ ] **Independencia del Rol Auditor:** La auditoría es ejecutada por un evaluador distinto del implementador, operando bajo un entorno de **solo lectura** sobre el código de producción.
- [ ] **Matriz de Trazabilidad Exhaustiva:** Cada fila (RF, CB, CA) cuenta con su comando de verificación ejecutado, evidencia transcrita y estado `PASADO`.
- [ ] **Sección de Brechas Vacía:** El reporte de validación no contiene requisitos insatisfechos ni discrepancias de contrato.
- [ ] **Emisión del Dictamen CONVERGIDO:** El reporte certifica formalmente la convergencia total del incremento (Gate G4 aprobada por el Propietario).
- [ ] **Integración en Rama Base (Gate G5):** Fusión realizada exclusivamente sin avance rápido (`merge --no-ff`), verificaciones de integración continua limpias y eliminación de la rama de trabajo.
- [ ] **Emisión de Release Inmutable (Gate G6):** Documentación de la versión en el registro de cambios (_CHANGELOG_), índice actualizado y creación de la etiqueta (_tag_) inmutable de control de versiones.

---

## 2. Antipatrones Críticos en Proyectos SDD y Reglas Preventivas

La siguiente matriz compendia los fallos recurrentes, desviaciones y malas prácticas metodológicas detectadas en auditorías de proyectos SDD, detallando su manifestación y la regla de control obligatoria para neutralizarlos:

| Antipatrón Crítico                                 | Manifestación del Fallo / Síntoma en el Proyecto                                                                                                                        | Riesgo Técnico o Metodológico                                                                                                                  | Regla Preventiva Obligatoria                                                                                                                                                                                     |
| :------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Deriva de Intención (_Intent Drift_)**           | El desarrollador o agente implementa código basado en supuestos heurísticos (_vibe coding_), modificando el comportamiento observable sin actualizar la especificación. | Desconexión progresiva entre lo que el negocio requiere y lo que el software ejecuta; deuda técnica acumulada.                                 | **La Especificación Manda:** Ningún cambio de lógica puede codificarse sin actualizar y aprobar previamente `spec.md`. Todo código no especificado se considera formalmente defectuoso.                          |
| **Contaminación Técnica en el QUÉ**                | La especificación funcional incluye rutas (`src/auth.py`), clases, llamadas SQL, bibliotecas de terceros o comandos de terminal.                                        | Acoplamiento prematuro de la arquitectura; pérdida de libertad de diseño; confusión en los agentes de IA al alucinar dependencias.             | **Filtro de Purificación:** Rechazo automático en Gate G1 de cualquier especificación que mencione estructuras técnicas o nombres de código. El QUÉ describe únicamente dominio y comportamiento observable.     |
| **Requisito No Verificable / Ambigüedad Retórica** | Uso de términos subjetivos en los requisitos como `adecuado`, `rápido`, `óptimo`, `según sea necesario`, `TODO`, `TBD` o `y/o`.                                         | Imposibilidad de diseñar pruebas automatizadas binarias (pasa/falla); evaluaciones subjetivas y falsos positivos.                              | **Taxonomía EARS Obligatoria:** Todos los requisitos deben formularse en sintaxis EARS determinista con métricas, umbrales y unidades cuantificables exactas (ej. tiempos en ms, umbrales numéricos).            |
| **Tareas Monolíticas / No Atómicas**               | Tareas en `tasks.md` con alcances masivos (ej. _"Implementar módulo completo de facturación"_ o estimaciones mayores a 30-45 minutos).                                  | Pérdida de atención y alucinaciones en agentes de IA; saturación de la ventana de contexto; commits masivos e incontrolables.                  | **Descomposición Atómica Estricta:** Las tareas deben delimitarse estrictamente a un bloque de 15 a 30 minutos, con lista cerrada de archivos autorizados y criterio de aceptación singular.                     |
| **Trazabilidad Rota / Requisitos Huérfanos**       | Requisitos funcionales o casos borde que no están referenciados por ningún criterio de aceptación (`Cubre:`), o criterios que no tienen tarea asignada.                 | Requisitos especificados que nunca son implementados ni probados; código huérfano sin justificación de negocio.                                | **Cadena de Trazabilidad Completa:** Verificación automática de la cadena `RF/CB → CA → T → Evidencia`. La ausencia de un eslabón bloquea inmediatamente Gate G2.                                                |
| **Sesgo de Autoevaluación (_Self-Review Bias_)**   | El mismo agente o ingeniero que redactó el código ejecuta la auditoría final, aprobando los cambios superficialmente o modificando las pruebas para ocultar fallos.     | Validación complaciente; pruebas tautológicas; brechas de seguridad o de arquitectura no detectadas que llegan a producción.                   | **Segregación e Incompatibilidad de Roles:** La auditoría final debe ser ejecutada por un rol independiente en un entorno de solo lectura (_read-only_) sobre el código fuente.                                  |
| **Falsa Evidencia / Checkboxes Prematuros**        | Marcar casillas `- [x]` en `tasks.md` o `validation_report.md` sin transcribir la salida real de la consola o pegando texto inventado.                                  | Falsa sensación de convergencia; código roto o pruebas fallidas integradas en el historial.                                                    | **Transcripción Verificable de Salida:** Se prohíbe cerrar una tarea o criterio sin pegar la salida de ejecución literal (comando, resumen de pruebas y código de retorno). Gate G3 y G4 auditan esta evidencia. |
| **TDD Inverso (_Code-First / Test-After_)**        | Escribir primero el código de producción y redactar las pruebas posteriormente, o modificar las aserciones de la prueba para acomodar el código.                        | Pruebas acopladas a la implementación en lugar de al requisito; ausencia de verificación de la fase roja; pruebas que no detectan regresiones. | **Bucle Rojo-Verde Obligatorio:** Toda tarea exige confirmar el fallo de la prueba antes de escribir código. Queda prohibido alterar los criterios de prueba para disimular defectos del código.                 |
| **Reapertura Clandestina de Requisitos**           | Cambiar un requisito funcional durante la fase de implementación o validación directamente en el código o en `spec.md` sin reiniciar el ciclo.                          | Violación de la gobernanza; diseño técnico desalineado; pérdida de control por parte del Propietario.                                          | **Transición T11 (Retorno a Draft):** Cualquier cambio de requisito posterior a G1 regresa la especificación fulminantemente a `draft`, anula G1 y exige un nuevo ciclo de clarificación.                        |
| **Fusión Contaminada / Salto de Verificaciones**   | Realizar fusiones con avance rápido (_fast-forward_), ignorar advertencias de linters o fusionar ramas sin verificar la integración previa.                             | Pérdida de la historia topológica del incremento; ramas principales rotas; versiones liberadas inestables.                                     | **Gate G5 y G6 Estrictas:** Integración obligatoria mediante `merge --no-ff`, verificación estricta de pipelines de integración continua en la rama base y etiquetado inmutable de versiones.                    |

---

## 3. Criterios Objetivos para el Dictamen en Validación Final

La Etapa 7 (Validación) concluye con la emisión del `validation_report.md`. El dictamen final emitido por el Auditor independiente es estrictamente binario y determinista. No existen estados intermedios como _"Aprobado con observaciones"_ o _"Convergencia parcial"_.

```text
  ┌────────────────────────────────────────────────────────────────────────┐
  │                      EVALUACIÓN DE VALIDACIÓN FINAL                    │
  └───────────────────────────────────┬────────────────────────────────────┘
                                      │
          ┌───────────────────────────┴───────────────────────┐
          ▼                                                   ▼
┌──────────────────────────────────┐        ┌──────────────────────────────────┐
│   CONDICIONES DE CONVERGENCIA    │        │      DISCREPANCIAS / FALLOS      │
│ • 100% de la matriz en PASADO.   │        │ • Al menos 1 fila en FALLADO.    │
│ • Cero brechas en sección 3.     │        │ • Requisito huérfano o sin test. │
│ • Evidencia literal de consola.  │        │ • Advertencia de linter/tipos.   │
│ • Cero violaciones constituc.    │        │ • Prueba unitaria omitida.       │
└─────────────────┬────────────────┘        └─────────────────┬────────────────┘
                  │                                           │
                  ▼                                           ▼
      [x] DICTAMEN: CONVERGIDO                    [x] DICTAMEN: NO CONVERGIDO
                  │                                           │
                  ▼                                           ▼
      Habilita Gate G4 (Firma)                    Bloqueo Total (Transición T9)
```

### 3.1 Criterios Deterministas para Emitir Dictamen CONVERGIDO

Para marcar la casilla `[x] CONVERGIDO` y recomendar la aprobación de la compuerta Gate G4 al Propietario, se DEBEN cumplir simultáneamente la totalidad de las siguientes condiciones:

1. **Convergencia Matricial al 100%:** La totalidad de las filas de la matriz de trazabilidad (`RF-xxx`, `CB-xxx`, `CA-xxx`) tienen asignado el estado unívoco `PASADO`.
2. **Evidencia Literal y Reproducible:** Cada entrada de la matriz incluye el comando exacto ejecutado y un extracto legible de la salida del sistema que certifica el resultado positivo.
3. **Ausencia Absoluta de Brechas:** La sección _«Brechas e Incumplimientos»_ del reporte se encuentra completamente vacía de contenido.
4. **Pruebas de Regresión y Contrato en Verde:** La suite completa de pruebas del repositorio (unitarias, integración y contratos) se ejecuta limpiamente con código de salida 0.
5. **Conformidad Estática:** No existen errores de linters, transgresiones de formato ni fallos de análisis estático de tipos.
6. **Cumplimiento Constitucional:** El código respeta rigurosamente el aislamiento de capas de dominio y el catálogo de dependencias aprobadas en `constitution.md`.

### 3.2 Criterios Deterministas para Emitir Dictamen NO CONVERGIDO

La presencia de **una sola** de las siguientes anomalías obliga al Auditor independiente a marcar la casilla `[x] NO CONVERGIDO`, registrar la brecha y detener el avance:

1. **Prueba Fallida o Ausente:** Un solo requisito funcional o caso borde que falle durante la ejecución de las pruebas, o que carezca de una prueba automatizada asociada.
2. **Evidencia Incompleta o Simulada:** Filas de la matriz con campos de comando o salida vacíos, transcripciones truncadas o salidas que no coincidan con la realidad del código.
3. **Discrepancia de Contratos o Esquemas:** Cambios en la firma pública de una interfaz, contrato de API o esquema de datos que difieran de lo especificado y acordado en `plan.md`.
4. **Violación de Aislamiento de Capas:** Modelos o entidades de dominio que hayan importado dependencias de persistencia, frameworks web o utilitarios de entrada/salida.
5. **Fallos en Comprobaciones Estáticas:** Advertencias o errores reportados por el linter o el verificador estático de tipos del proyecto.
6. **Contaminación de Alcance (_Scope Creep_):** Código implementado en el repositorio que no responda a ningún requisito funcional (`RF-xxx`) de la especificación o que corresponda a elementos declarados como _Fuera de Alcance_.

### 3.3 Acciones Posteriores al Dictamen

- **Si el Dictamen es CONVERGIDO:** Se habilita la compuerta **Gate G4**. El Propietario inspecciona el reporte y, tras validar el resultado, firma la casilla de aprobación en la sección protegida de `spec.md`. Con esta firma se autoriza la apertura de la solicitud de integración a la rama base mediante el protocolo estricto de Gate G5.
- **Si el Dictamen es NO CONVERGIDO:** Se produce un **bloqueo formal de integración**. Queda prohibido abrir solicitudes de fusión o alterar la rama base. Se activa de inmediato el protocolo de manejo de desviaciones (Transición T9 para correcciones técnicas o Transición T11 para replanteamiento de requisitos), requiriendo un incremento menor en la versión de la especificación y una nueva auditoría completa tras la subsanación.
