# Protocolo Universal de Gobernanza Agéntica y Ejecución TDD en SDD

**Estándar de Segregación de Responsabilidades, Independencia de Auditoría y Bucle Disciplinado de Implementación**

## 1. Perfiles de Roles Agénticos Especializados

En el Desarrollo Basado en Especificaciones (_Spec-Driven Development_ - SDD), el trabajo agéntico y de ingeniería se estructura mediante el **principio de menor privilegio (_Least Privilege_)** y la **división estricta de responsabilidades**. Queda prohibido el uso de agentes generalistas omnipotentes que planifiquen, implementen y auditen dentro de una misma sesión o contexto no controlado, dado que esta práctica propicia alucinaciones, sobreingeniería y degradación arquitectónica.

Se definen tres roles normativos universales:

```text
┌────────────────────────────────────────────────────────────────────────┐
│                   ROL 1: PLANIFICADOR / ARQUITECTO                     │
│  • Objetivo: Diseñar arquitectura, esquemas, clarificación y tareas.   │
│  • Permisos: Lectura total; Edición exclusiva en specs/.               │
│  • PROHIBICIÓN: Escribir código en src/ o tests/.                      │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │
                            GATE G2 SUPERADA
                                    │
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│                      ROL 2: IMPLEMENTADOR / CODER                      │
│  • Objetivo: Ejecutar el bucle TDD tarea por tarea.                    │
│  • Permisos: Lectura de specs/; Edición en src/ y tests/; Ejecución.   │
│  • PROHIBICIÓN: Modificar contratos en spec.md o plan.md.              │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │
                            GATE G3 SUPERADA
                                    │
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│                    ROL 3: AUDITOR / REVISOR (QA)                       │
│  • Objetivo: Certificar convergencia sin sesgo de autoevaluación.      │
│  • Permisos: Lectura total; Edición en validation_report.md; Ejecución.│
│  • PROHIBICIÓN: Modificar código de producción o pruebas.              │
└────────────────────────────────────────────────────────────────────────┘
```

### Perfil 1: Planificador / Arquitecto Técnico (_Planner / Architect_)

- **Objetivo Primario:** Traducir las iniciativas de negocio en especificaciones funcionales estructuradas, coordinar la eliminación de ambigüedades, diseñar la ingeniería del sistema (contratos, interfaces y esquemas formales) y descomponer el trabajo en unidades atómicas independientes y ejecutables.
- **Matriz de Permisos:**
  - **Lectura:** Acceso completo de lectura a la base de código existente, constitución del repositorio, directivas del entorno y carpeta de especificaciones (`specs/`).
  - **Edición / Escritura:** Confinado estrictamente al directorio de especificaciones del incremento (`specs/NNN-slug/spec.md`, `clarify.md`, `plan.md`, `tasks.md`, `INDEX.md`).
  - **Ejecución:** Comandos de solo lectura (lectura de árbol de directorios, búsqueda de patrones de texto e inspección de dependencias existentes).
- **Prohibición Innegociable:** NO DEBE crear, modificar ni eliminar archivos de código fuente de producción (`src/`) ni suites de pruebas automatizadas (`tests/`).
- **Artefactos que Consume:** Iniciativas de producto, incidencias de seguimiento, `constitution.md` y `AGENTS.md`.
- **Artefactos que Produce:** `spec.md` (requisitos en EARS), `clarify.md` (auditoría de ambigüedades cerrada), `plan.md` (diseño técnico con ADRs y contratos) y `tasks.md` (desglose en tareas atómicas con cobertura bidireccional).

### Perfil 2: Implementador / Constructor (_Implementer / Coder_)

- **Objetivo Primario:** Materializar en código de producción las tareas atómicas asignadas de forma secuencial, aislando el contexto de trabajo y ejecutando rigurosamente el ciclo de Desarrollo Guiado por Pruebas (_Test-Driven Development_ - TDD).
- **Matriz de Permisos:**
  - **Lectura:** Acceso completo de lectura a la especificación activa (`spec.md`), plan técnico (`plan.md`), lista de tareas (`tasks.md`), constitución y código del repositorio.
  - **Edición / Escritura:** Restringido exclusivamente a las rutas declaradas de forma explícita en el campo Archivos Autorizados de la tarea en ejecución dentro de `src/` y `tests/`. En `specs/`, su permiso de edición se limita a marcar la casilla de la tarea en curso (`- [x]`) y transcribir la evidencia real de ejecución en `tasks.md`.
  - **Ejecución:** Pleno acceso para invocar compiladores, motores de ejecución de pruebas automatizadas, linters y comprobadores estáticos de tipos.
- **Prohibición Innegociable:** NO DEBE alterar requisitos de negocio en `spec.md`, no DEBE modificar la arquitectura o contratos en `plan.md`, y no DEBE editar código en rutas no contempladas en la tarea activa.
- **Artefactos que Consume:** `tasks.md` (tarea atómica individual seleccionada), `plan.md` (contratos y esquemas) y `spec.md`.
- **Artefactos que Produce:** Código fuente modular en `src/`, suites de pruebas automatizadas en `tests/` y actualización del bloque de evidencia y estado en `tasks.md`.

### Perfil 3: Auditor / Revisor Independiente (_Reviewer / Auditor_)

- **Objetivo Primario:** Emitir un dictamen formal, objetivo y desprovisto de sesgos sobre la convergencia matemática del incremento implementado frente a los requisitos funcionales, contratos técnicos y principios constitucionales.
- **Matriz de Permisos:**
  - **Lectura:** Acceso total de lectura a la totalidad del repositorio (código, pruebas, especificaciones, configuración y control de versiones).
  - **Edición / Escritura:** Confinado estrictamente a la redacción del reporte formal de validación (`specs/NNN-slug/validation_report.md`).
  - **Ejecución:** Permiso de ejecución sobre las suites de pruebas automatizadas, analizadores estáticos de tipos, linters y herramientas de comprobación de contratos.
- **Prohibición Innegociable:** Queda terminantemente PROHIBIDO modificar archivos de código de producción (`src/`) o suites de pruebas (`tests/`). No DEBE corregir errores de código para "hacer pasar" la auditoría; ante un fallo, su único curso de acción es reportar el defecto y rechazar la convergencia.
- **Artefactos que Consume:** `spec.md`, `clarify.md`, `plan.md`, `tasks.md`, código fuente en `src/` y suites de prueba en `tests/`.
- **Artefactos que Produce:** `validation_report.md` con la matriz de trazabilidad completa (`PASADO` / `FALLADO`) y el dictamen formal (`CONVERGIDO` / `NO CONVERGIDO`).

---

## 2. Independencia del Rol Auditor y Prevención del Sesgo de Autoevaluación

### 2.1 Justificación Teórica y el Sesgo de Confirmación Agéntico

En sistemas de desarrollo de software —y especialmente en entornos asistidos por modelos de Inteligencia Artificial—, el actor que diseña o implementa una solución desarrolla un **sesgo de confirmación inherente**: tiende a interpretar ambiguamente los requisitos para justificar su propio código, crea pruebas redundantes que solo validan el "camino feliz" que previó, o asume silenciosamente que ciertos casos borde son irrelevantes.

Permitir que el agente o desarrollador que escribió el código ejecute la auditoría final genera una **falsa sensación de convergencia**. El SDD erradica esta vulnerabilidad institucionalizando el principio de **Auditoría Externa Cero-Sesgo**: _el evaluador no debe tener interés ni capacidad de alterar el objeto evaluado_.

```text
┌──────────────────────────────────────────────────────────────┐
│            EL RIESGO: AGENTE JUEZ Y PARTE                    │
│  El implementador encuentra un fallo ──► Modifica la prueba  │
│  o asume el comportamiento para que "pase".                  │
│  RESULTADO: Intent Drift y brechas ocultas en producción.    │
└──────────────────────────────────────────────────────────────┘
                              ▼
┌──────────────────────────────────────────────────────────────┐
│        EL ESTÁNDAR SDD: SEGREGACIÓN Y ENTORNO READ-ONLY      │
│  Auditoría independiente en entorno de solo lectura.         │
│  El auditor evalúa la matriz formal de trazabilidad.         │
│  Si falla un test: dictamen NO CONVERGIDO y reporte.         │
│  PROHIBICIÓN ABSOLUTA de modificar código para arreglarlo.   │
└──────────────────────────────────────────────────────────────┘
```

### 2.2 Reglas Normativas de Control de la Auditoría

1. **Entorno de Solo Lectura sobre el Código:** La inspección y auditoría de calidad DEBE ejecutarse en un entorno o con credenciales operativas donde los archivos de código fuente (`src/`) y pruebas (`tests/`) sean inmutables (_read-only_).
2. **Incompatibilidad Absoluta de Contexto:** El rol Auditor NO DEBE compartir contexto de memoria o sesión con el rol que generó el código de producción. Debe operar como una entidad aislada que evalúa el estado del repositorio contra la especificación.
3. **Prohibición de Reparación Oculta:** Si el Auditor detecta que una prueba falla, que un contrato no coincide o que un caso borde `CB-xxx` no fue implementado, **tiene expresamente prohibido aplicar parches de código o ajustar los asserts de las pruebas**. Su única potestad es declarar el ítem como `FALLADO`, asentar la brecha en la sección correspondiente de `validation_report.md` y emitir el dictamen `NO CONVERGIDO`.
4. **Ningún Agente Aprueba su Propia Entrega:** Los agentes automatizados verifican hechos (salidas de comandos, códigos de retorno y suites en verde), pero **ningún agente aprueba formalmente las compuertas de calidad G1, G4 ni G6**. La validación final de la intención y la autorización de fusión o despliegue es potestad exclusiva del ser humano responsable (el Propietario).

---

## 3. Protocolo Operativo del Bucle de Implementación Atómica (TDD Estricto)

La implementación en SDD se ejecuta mediante un ciclo disciplinado, determinista y atómico gobernado por el plan de tareas (`tasks.md`). Cada tarea atómica (diseñada para un bloque temporal de **15 a 30 minutos** o una ventana de contexto individual de agente) debe ejecutarse bajo el siguiente procedimiento secuencial ininterrumpido:

```text
┌──────────────────────────────────────────────────────────────────────────┐
│ PASO 1: LECTURA AISLADA DE LA TAREA ATÓMICA                              │
│ • Inspeccionar identificador (T-xxx), requisitos y archivos autorizados. │
└─────────────────────────────────────┬────────────────────────────────────┘
                                      │
                                      ▼
┌──────────────────────────────────────────────────────────────────────────┐
│ PASO 2: FASE ROJA (TEST-FIRST OBLIGATORIO)                               │
│ • Escribir prueba unitaria en tests/ asociada a CA-xxx / CB-xxx.         │
│ • Ejecutar suite: DEBE FALLAR con código de salida ≠ 0 por ausencia.     │
└─────────────────────────────────────┬────────────────────────────────────┘
                                      │
                                      ▼
┌──────────────────────────────────────────────────────────────────────────┐
│ PASO 3: FASE VERDE (CÓDIGO MÍNIMO INDISPENSABLE)                         │
│ • Escribir únicamente el código necesario en los archivos autorizados.   │
│ • Ejecutar suite: DEBE PASAR con código de salida = 0 al 100%.           │
└─────────────────────────────────────┬────────────────────────────────────┘
                                      │
                                      ▼
┌──────────────────────────────────────────────────────────────────────────┐
│ PASO 4: FASE DE REFACTORIZACIÓN Y CONTROL ESTÁTICO                       │
│ • Limpiar diseño, ejecutar linter y chequeo de tipos estático.           │
│ • Reejecutar suite completa: DEBE PERMANECER EN VERDE.                   │
└─────────────────────────────────────┬────────────────────────────────────┘
                                      │
                                      ▼
┌──────────────────────────────────────────────────────────────────────────┐
│ PASO 5: REGISTRO DE TRAZABILIDAD Y CIERRE                                │
│ • Transcribir salida literal en campo "Evidencia" de tasks.md.           │
│ • Marcar casilla - [x] Completada y detener la sesión.                   │
└──────────────────────────────────────────────────────────────────────────┘
```

### Paso 1: Lectura Aislada de la Tarea Atómica

- El Implementador inspecciona `tasks.md` y selecciona la **primera tarea pendiente** cuya dependencia previa esté satisfecha.
- Extrae de forma aislada: identificador `T-xxx`, requisitos funcionales asociados (`RF-xxx`, `CB-xxx`), criterio de aceptación (`CA-xxx`) y la lista estricta de Archivos Autorizados.

### Paso 2: Fase Roja (_Red: Test-First_)

- El Implementador abre o crea el archivo de prueba dentro de `tests/` respetando los archivos autorizados.
- Diseña la prueba automatizada modelando el estímulo y la aserción esperada según el criterio `CA-xxx`.
- **Ejecución y Verificación de Fallo:** Ejecuta la suite de pruebas mediante el comando canónico del repositorio. **La prueba DEBE fallar** con un código de retorno de error debido a la inexistencia de la función, clase o comportamiento esperado.
- _Regla de Bloqueo:_ Si la prueba pasa antes de escribir el código de producción, la prueba es defectuosa (tautológica) o la funcionalidad ya existía. La implementación debe detenerse inmediatamente para revisar el caso.

### Paso 3: Fase Verde (_Green: Minimal Code_)

- El Implementador abre el archivo de código fuente correspondiente dentro de `src/` (restringido a sus archivos autorizados).
- Escribe **únicamente el código mínimo indispensable** para satisfacer la prueba recién creada y hacerla pasar.
- Queda prohibido anticipar requerimientos futuros, agregar abstracciones innecesarias o implementar lógica ajena a la tarea activa.
- **Ejecución y Verificación de Éxito:** Ejecuta la prueba automatizada; esta DEBE pasar al 100% con código de salida 0.

### Paso 4: Fase de Refactorización y Calidad (_Refactor & Polish_)

- Manteniendo todas las pruebas en verde, el Implementador limpia la estructura del código, elimina duplicaciones, mejora nombres de variables y asegura el cumplimiento de los estándares de estilo del proyecto.
- **Comprobación Estática:** Ejecuta los linters y verificadores estáticos de tipos configurados. No se admite ninguna advertencia ni error de formato.
- Reejecuta la suite completa de pruebas para garantizar que no existan regresiones en módulos previamente completados.

### Paso 5: Registro de Trazabilidad y Cierre

- El Implementador abre `tasks.md`.
- Pega en el bloque reservado Evidencia la salida literal de consola obtenida al ejecutar la prueba, incluyendo el resumen del test runner y el código de salida.
- Marca la casilla correspondiente cambiando `- [ ] Completada` a `- [x] Completada`.
- Detiene la sesión de implementación. No debe continuar con la siguiente tarea de forma desordenada sin un nuevo ciclo de contexto aislado.

---

## 4. Protocolo de Manejo de Desviaciones e Inconsistencias

Durante las etapas de implementación (Etapa 6) o validación (Etapa 7), es posible que se descubran inconsistencias técnicas, límites físicos no previstos, ambigüedades omitidas o solicitudes de cambio en las reglas de dominio. El SDD establece un protocolo riguroso para impedir que estas desviaciones se solucionen de forma informal en el código.

```text
  ┌────────────────────────────────────────────────────────────────────────┐
  │                      DETECCIÓN DE UNA DESVIACIÓN                       │
  └───────────────────────────────────┬────────────────────────────────────┘
                                      │
          ┌───────────────────────────┴───────────────────────┐
          ▼                                                   ▼
┌───────────────────────────────────┐        ┌──────────────────────────────────┐
│ DESVIACIÓN TÉCNICA / ARQUITECTURA │        │ CAMBIO DE REQUISITO DE NEGOCIO   │
│ (Firma errónea, ruta o librería)  │        │ (Lógica funcional / alcance EARS)│
└─────────────────┬─────────────────┘        └─────────────────┬────────────────┘
                  │                                            │
                  ▼                                            ▼
┌──────────────────────────────────┐         ┌──────────────────────────────────┐
│ TRANSICIÓN T9: REAPERTURA TÉCNICA│         │ TRANSICIÓN T11: REAPERTURA TOTAL │
│ • Detener la implementación.     │         │ • Detener todo de inmediato.     │
│ • Registrar motivo de reapertura.│         │ • Regresión inmediata a draft.   │
│ • Incrementar versión MINOR.     │         │ • Anulación formal de Gate G1.   │
│ • Reajustar plan.md y tasks.md.  │         │ • Reabrir clarify.md (AMB-NNN).  │
└──────────────────────────────────┘         └──────────────────────────────────┘
```

### Caso A: Detección de una Ambigüedad no Registrada o Vacío Funcional Menor

1. **Condición:** Durante la implementación de una tarea, se descubre que un escenario particular no está contemplado en `spec.md`, pero no altera el objetivo fundamental del incremento.
2. **Acción Operativa Inmediata:**
   - La implementación de la tarea activa se **detiene de inmediato**. Queda prohibido improvisar la respuesta en el código.
   - Se formula una nueva ambigüedad `AMB-xxx` en `clarify.md` describiendo la disyuntiva y consultando al Propietario.
   - El Propietario documenta la decisión formal en `clarify.md`.
   - Se aplica el parche correspondiente en `spec.md` (ajustando o añadiendo una cláusula `RF-xxx` o `CB-xxx`).
   - Se actualiza la tarea afectada en `tasks.md` y se reanuda la implementación TDD.

### Caso B: Inconsistencia Técnica, Contrato Inválido o Defecto de Implementación (Transición T9)

1. **Condición:** La lógica de negocio está intacta, pero durante la implementación o validación se detecta que un contrato de persistencia es inviable, que una ruta de archivos declarada es errónea o que una prueba falla de forma sistemática por un error de diseño de ingeniería.
2. **Protocolo de Reapertura Técnica (Transición T9: `validated` ➔ `implementing`):**
   - La auditoría se declara `NO CONVERGIDO` en `validation_report.md`.
   - El Propietario autoriza formalmente la **Reapertura de Implementación**.
   - Se asienta por escrito el motivo técnico de la reapertura en el historial del incremento.
   - Se realiza un **incremento menor en la versión de la especificación** (ej. de `0.1.0` a `0.2.0`).
   - Se actualiza el diseño técnico en `plan.md` y se agregan o corrigen las tareas pertinentes en `tasks.md`.
   - Se reejecutan los ciclos TDD sobre las tareas reabiertas hasta obtener suites limpias (Gate G3) y se vuelve a convocar al Auditor independiente para emitir un nuevo reporte de validación (Gate G4).

### Caso C: Cambio Sustancial en los Requisitos de Negocio o Alcance (Transición T11)

- **Condición:** Estando en cualquiera de las fases avanzadas (`tasked`, `implementing`, `implemented` o `validated`), el Propietario, cliente o equipo de producto redefine una regla de negocio, modifica el comportamiento esperado o amplía el alcance funcional.
- **Protocolo de Retorno a Cero (Transición T11: Estado Avanzado ➔ `draft`):**
  - **Detención Inmediata:** Toda actividad de generación de código o ejecución de pruebas se interrumpe en el acto.
  - **Regresión Automática a `draft`:** La especificación funcional pierde de forma fulminante su estado y retorna formalmente a `draft`.
  - **Anulación de Gate G1:** La aprobación previa de la compuerta G1 queda nula y sin vigencia jurídica dentro del repositorio. Ningún plan técnico previo sigue siendo válido.
  - **Reapertura Completa de Clarificación:**
    - Se reabre el archivo `clarify.md` y se registran los nuevos hallazgos e interrogantes que suscita el cambio de dirección.
    - Se ajustan formalmente los requisitos EARS (`RF-xxx`, `CB-xxx`, `CA-xxx`) dentro de `spec.md`.
  - **Nueva Aprobación de Gate G1:** El Propietario DEBE firmar una nueva aprobación formal de G1 en `spec.md` una vez resueltas las ambigüedades.
  - **Replanificación Técnica:** Solo con la nueva G1 aprobada se autoriza regenerar `plan.md` y reconstruir `tasks.md`, asegurando que no subsista una sola línea de código desacoplada de la nueva especificación.
