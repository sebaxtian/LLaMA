# Manual Metodológico Maestro de Spec-Driven Development (SDD)

**Estándar de Ingeniería de Software y Gobernanza Continua de Especificaciones**

---

## 1. Principios Fundamentales y Niveles de Adopción

### 1.1 Filosofía Central: La Especificación como Fuente Primaria de Verdad

El Desarrollo Basado en Especificaciones (_Spec-Driven Development_ - SDD) es una disciplina formal de ingeniería de software en la cual una especificación estructurada, determinista y legible tanto por humanos como por sistemas automatizados actúa como la **fuente de verdad primaria** y rectora del comportamiento de un sistema antes de escribir cualquier línea de código ejecutable.

Frente a la improvisación de instrucciones heurísticas desestructuradas y la codificación por aproximación (_vibe coding_), el SDD erradica la ambigüedad, previene las alucinaciones en agentes autónomos de desarrollo y elimina por completo la **divergencia de intención** (_intent drift_). La premisa innegociable de gobernanza establece que:

- **La especificación manda sobre el código:** Si existe una discrepancia entre lo prescrito en la especificación aprobada y el código implementado, el código es el artefacto que se encuentra formalmente defectuoso y debe corregirse para converger con la especificación.
- **Prohibición de código no especificado:** No DEBE modificarse la lógica de negocio, los esquemas de persistencia ni los contratos de interfaz de un repositorio sin actualizar y aprobar previamente la especificación funcional correspondiente.

---

### 1.2 Taxonomía y Niveles de Adopción

La relación de precedencia y el compromiso de mantenimiento entre la especificación y el código definen **tres niveles universales de adopción metodológica**:

```text
  BAJO COMPROMISO <─────────────────────────────────────────> ALTO COMPROMISO
┌────────────────────────┐ ┌─────────────────────────┐ ┌────────────────────────┐
│ Spec-First             │ │ Spec-Anchored           │ │ Spec-as-Source         │
├────────────────────────┤ ├─────────────────────────┤ ├────────────────────────┤
│ • La spec arranca el   │ │ • La spec y el código   │ │ • La spec es la ÚNICA  │
│   desarrollo.          │ │   conviven y evolucionan│ │   fuente editada.      │
│ • La spec puede        │ │   juntos en Git.        │ │ • El código se         │
│   obsoletearse post-   │ │ • Doble fuente de       │ │   regenera al 100%     │
│   generación.          │ │   verdad sincronizada.  │ │   vía compiladores/IA. │
│ • Ideal para PoCs.     │ │ • Ideal para Enterprise │ │ • Ideal para SDKs.     │
└────────────────────────┘ └─────────────────────────┘ └────────────────────────┘
```

#### 1. Spec-First (Especificación Inicial / Prioridad en Requisitos)

- **Concepto:** La especificación formal se redacta exhaustivamente para definir el alcance y guiar la arquitectura inicial.
- **Dinámica operativa:** Una vez generado o implementado el código inicial, la especificación deja de ser el centro de gravedad operativo y el **código fuente pasa a ser la fuente de verdad definitiva**.
- **Riesgo de _Drift_:** **Alto**. La documentación se desalinea y queda obsoleta rápidamente con el avance de las iteraciones.
- **Caso de uso:** Prototipos rápidos, pruebas de concepto (PoCs) y proyectos de ciclo de vida corto.

#### 2. Spec-Anchored (Especificación Anclada / Gobernanza Continua)

- **Concepto:** La especificación y el código coexisten en el sistema de control de versiones y evolucionan de manera coordinada durante todo el ciclo de vida del producto.
- **Dinámica operativa:** Si surge un nuevo requerimiento, fallo o cambio arquitectónico, **primero se actualiza y aprueba la especificación** y posteriormente se implementa o refactoriza el código ejecutable. Se mantiene una **doble fuente de verdad sincronizada** validada mediante pruebas de contrato y pipelines de verificación continua.
- **Riesgo de _Drift_:** **Bajo a Nulo**, al estar mitigado por barreras de calidad automatizadas (_Quality Gates_) y auditorías de convergencia.
- **Caso de uso:** Sistemas empresariales, arquitecturas distribuidas, desarrollo colaborativo asistido por agentes autónomos y software de misión crítica a mediano y largo plazo.

#### 3. Spec-as-Source (Especificación como Código Fuente / Compilación Directa)

- **Concepto:** La especificación formal es el **único artefacto que edita el ser humano**.
- **Dinámica operativa:** El código fuente ejecutable, los modelos de datos, las interfaces y las suites de pruebas son subproductos derivados al 100% de manera determinista mediante compiladores, generadores de tipos o sistemas de emisión automatizada. Queda estrictamente prohibida la edición manual del código generado.
- **Riesgo de _Drift_:** **Inexistente**, dado que el código se regenera en cada ciclo de integración.
- **Caso de uso:** Definición formal de APIs, SDKs multilenguaje, esquemas de serialización y contratos de integración estandarizados.

---

### 1.3 Matriz Comparativa de Niveles de Adopción

| Dimensión de Análisis                 | Spec-First                                          | Spec-Anchored (Estándar Rector)                          | Spec-as-Source                                      |
| :------------------------------------ | :-------------------------------------------------- | :------------------------------------------------------- | :-------------------------------------------------- |
| **Fuente de Verdad**                  | Código fuente (post-generación)                     | Doble fuente sincronizada (manda la spec)                | La especificación abstracta                         |
| **Intervención Humana**               | Redacta spec inicial, luego edita código libremente | Gestiona especificaciones y supervisa código y agentes   | Edición exclusiva sobre la especificación           |
| **Evolución del Código**              | Evolución autónoma desacoplada de la spec           | Evolución estricta gobernada por cambios en la spec      | Subproducto compilado y regenerado                  |
| **Riesgo de Desalineación (_Drift_)** | **Alto** (la documentación queda obsoleta)          | **Bajo** (mitigado por compuertas y pruebas de contrato) | **Nulo** (imposibilidad estructural de divergencia) |
| **Complejidad de Adopción**           | Baja (punto de entrada ligero)                      | Media-Alta (exige disciplina y validación formal)        | Alta (requiere ecosistema determinista maduro)      |
| **Enfoque Estratégico**               | Claridad y velocidad en el arranque                 | Mantenibilidad, gobernanza y calidad empresarial         | Automatización extrema e interoperabilidad          |

---

## 2. Regla de Separación entre el QUÉ (Dominio/Negocio) y el CÓMO (Arquitectura/Implementación)

El SDD impone una frontera arquitectónica absoluta e innegociable entre el espacio del problema de negocio y el espacio de la solución técnica:

```text
┌────────────────────────────────────────────────────────────────────────┐
│ EL "QUÉ" (Espacio del Problema)                                        │
│ • Intención de producto, actores, casos de uso y valor.                │
│ • Requisitos Funcionales en sintaxis EARS pura.                        │
│ • Casos Borde de negocio, condiciones límite y excepciones.            │
│ • Criterios de Aceptación verificables.                                │
│ • PROHIBICIÓN: Rutas, clases, bases de datos, librerías o sintaxis.    │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │
                   PUERTA DE CLARIFICACIÓN Y AUDITORÍA
                                    │
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│ EL "CÓMO" (Espacio de la Solución)                                     │
│ • Arquitectura modular, capas y distribución de directorios.           │
│ • Esquemas de datos (JSON Schema, DDL/SQL, DTOs tipados).              │
│ • Firmas de interfaces, APIs y contratos entre componentes.            │
│ • Decisiones Arquitectónicas Registradas (ADRs) y dependencias.        │
│ • Estrategia de pruebas automatizadas (TDD).                           │
└────────────────────────────────────────────────────────────────────────┘
```

### 2.1 Especificación Funcional: El QUÉ

- **Propósito:** Capturar la intención pura del negocio, el comportamiento observable del sistema y las reglas de dominio sin condicionamientos tecnológicos.
- **Aislamiento Técnico Estricto:** La especificación NO DEBE contener nombres de clases, métodos, firmas de código, esquemas de bases de datos relacionales, comandos de terminal, nombres de frameworks ni rutas de archivos del proyecto.
- **Independencia de la Plataforma:** El "QUÉ" debe permanecer inalterado incluso si la aplicación es migrada de lenguaje, base de datos o entorno de ejecución.

### 2.2 Planificación Técnica y Arquitectura: El CÓMO

- **Propósito:** Diseñar la ingeniería de software necesaria para satisfacer el "QUÉ" validado.
- **Alcance:** Define la estructura modular, los contratos tipados de entrada/salida, los esquemas de persistencia, los algoritmos internos, las decisiones técnicas justificadas (ADRs) y la estrategia de verificación.

### 2.3 Peligros de la Contaminación Cruzada

1. **Acoplamiento Prematuro:** Mezclar detalles de implementación en la especificación restringe la libertad arquitectónica y fuerza decisiones antes de auditar completamente los casos borde del negocio.
2. **Degradación de Contexto en Agentes:** Cuando un agente de procesamiento recibe requisitos funcionales contaminados con código provisional, tiende a alucinar patrones, mezclar responsabilidades y descuidar los criterios de aceptación.
3. **Pérdida de Trazabilidad:** Si la regla de negocio y el detalle técnico están entrelazados, no es posible evaluar objetivamente si una prueba unitaria falló por un error de lógica de negocio o por un defecto en el adaptador de infraestructura.

---

## 3. Desarrollo Detallado de las 7 Etapas del Ciclo de Vida SDD

El ciclo de vida SDD se estructura en **siete etapas estrictamente secuenciales** que aseguran la progresión ordenada desde la gobernanza base hasta la validación y liberación del incremento:

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                 ETAPA 1: CONSTITUCIÓN Y GOBERNANZA BASE                 │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                 ETAPA 2: ESPECIFICACIÓN FUNCIONAL (Specify)             │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│       ETAPA 3: CLARIFICACIÓN Y AUDITORÍA DE AMBIGÜEDADES (Clarify)      │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                [G1 APROBADA]
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│          ETAPA 4: PLANIFICACIÓN TÉCNICA Y ARQUITECTURA (Plan)           │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│           ETAPA 5: DESCOMPOSICIÓN EN TAREAS ATÓMICAS (Tasks)            │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                              [G2 VERIFICADA]
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│         ETAPA 6: IMPLEMENTACIÓN GUIADA POR PRUEBAS (Implement)          │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                              [G3 VERIFICADA]
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│           ETAPA 7: VALIDACIÓN Y AUDITORÍA DE CONVERGENCIA               │
└─────────────────────────────────────────────────────────────────────────┘
```

---

### ETAPA 1: Constitución y Gobernanza Base del Repositorio

#### 1. Propósito Normativo y Alcance

Establecer las leyes fundamentales, principios innegociables, estándares arquitectónicos universales, directivas operativas de los entornos de ejecución y los límites de seguridad (_guardrails_) que rigen a desarrolladores humanos y agentes de desarrollo. Constituye el marco de referencia de rango superior que asegura la coherencia en todas las etapas subsecuentes.

#### 2. Artefactos Estándar

- **Artefactos de Entrada:** Requisitos institucionales, acuerdos de ingeniería de la organización, políticas de seguridad y catálogo de dependencias aprobadas.
- **Artefactos de Salida:**
  - **Documento Supremo Constitucional:** Define principios innegociables, separación de capas (dominio puro aislado de I/O) y protocolo de enmiendas.
  - **Directiva Operativa Global de Entorno:** Define el _stack_ tecnológico exacto, reglas de tipado, comandos canónicos de verificación y restricciones generales del repositorio.
  - **Arneses y Habilidades Especializadas:** Procedimientos operacionales bajo demanda que encapsulan estándares técnicos aislados siguiendo el principio de divulgación progresiva (_Progressive Disclosure_).

#### 3. Reglas Obligatorias y Prohibiciones Explícitas

- **DEBE** establecer la jerarquía normativa explícita del repositorio, donde la constitución prevalece sobre cualquier especificación, plan o línea de código.
- **DEBE** exigir el aislamiento total de la capa de dominio: las entidades y modelos de negocio no DEBEN importar módulos de I/O, frameworks web ni librerías de persistencia.
- **NO DEBE** instalarse ni emplearse ninguna dependencia o librería externa que no forme parte explícita de la lista blanca autorizada en la configuración del repositorio.
- **NO DEBE** admitirse código ejecutable sin pruebas automatizadas asociadas que certifiquen el cumplimiento de sus criterios.

#### 4. Criterios de Aceptación para Cerrar la Etapa

- Constitución formal y directivas de entorno aprobadas por el propietario o comité de arquitectura técnica.
- Políticas de verificación automatizada (linters, chequeo estático de tipos y suites de pruebas) plenamente configuradas.
- Reglas de gobernanza y protección de ramas definidas para evitar integraciones sin especificación aprobada.

---

### ETAPA 2: Especificación Funcional (Specify)

#### 1. Propósito Normativo y Alcance

Formalizar las necesidades del producto traduciéndolas en requisitos estructurados y deterministas que capturen el **QUÉ** y el **POR QUÉ**, erradicando el lenguaje libre ambiguo.

#### 2. Artefactos Estándar

- **Artefactos de Entrada:** Iniciativa de producto, objetivos de negocio, historias de usuario o incidencias de seguimiento.
- **Artefactos de Salida:**
  - **Documento de Especificación Funcional:** Contrato formal estructurado en Markdown con identificadores unívocos.
  - **Registro en el Índice Maestro:** Registro del incremento con su identificador, rama asociada y estado inicial en `draft`.

#### 3. Reglas Obligatorias y Prohibiciones Explícitas

- **DEBE** redactar todos los Requisitos Funcionales (`RF-xxx`) empleando estrictamente los **patrones de la sintaxis formal EARS** (_Easy Approach to Requirements Syntax_):
  - **Ubicuo (Continuo):** El DEBE .
  - **Dirigido por Eventos:** CUANDO , el DEBE .
  - **Dirigido por Estados:** MIENTRAS , el DEBE .
  - **Característica Opcional:** DONDE , el DEBE .
  - **Comportamiento No Deseado / Excepción:** SI , ENTONCES el DEBE .
  - **Complejo (Combinación admitida):** MIENTRAS , CUANDO , el DEBE .
- **DEBE** declarar explícitamente una sección de **Fuera de Alcance (_Out of Scope_)** para impedir la sobreingeniería (_scope creep_).
- **DEBE** definir Casos Borde (`CB-xxx`) para cada entrada de datos límite o excepción operativa.
- **DEBE** asociar cada requisito a uno o más Criterios de Aceptación (`CA-xxx`) que cierren con la línea de trazabilidad de cobertura: `Cubre: RF-xxx, CB-xxx`.
- **NO DEBE** contener términos ambiguos o vetados: queda terminantemente prohibido el uso de vocablos como _TODO_, _TBD_, _apropiado_, _adecuado_, _óptimo_, _según sea necesario_, _cuando sea posible_ o _y/o_.
- **NO DEBE** incluir rutas de archivos, nombres de clases, esquemas de bases de datos relacionales ni detalles técnicos de implementación.

#### 4. Criterios de Aceptación para Cerrar la Etapa

- Especificación funcional completa estructurada con todos los campos obligatorios.
- 100% de los requisitos expresados bajo sintaxis EARS válida y con identificadores únicos.
- Sección de fuera de alcance y casos borde explícitamente formulados.
- Incremento registrado en el índice en estado `draft`.

---

### ETAPA 3: Clarificación y Auditoría de Ambigüedades (Clarify)

#### 1. Propósito Normativo y Alcance

Someter la especificación funcional a una inspección de control de calidad exhaustiva para identificar puntos ciegos, contradicciones lógicas, requisitos sin casos borde contemplados o conflictos con la constitución del repositorio antes de iniciar cualquier diseño de ingeniería.

#### 2. Artefactos Estándar

- **Artefactos de Entrada:** Especificación funcional en estado `draft`.
- **Artefactos de Salida:**
  - **Registro de Clarificación:** Documento que contiene el inventario de ambigüedades detectadas, el registro estructurado de preguntas y respuestas (Q&A) de negocio y la lista de parches requeridos.
  - **Especificación Funcional Parcheada:** La especificación funcional actualizada con los acuerdos tomados en la clarificación.

#### 3. Reglas Obligatorias y Prohibiciones Explícitas

- **DEBE** inspeccionar activamente la falta de cláusulas de excepción (`SI... ENTONCES`) en los requisitos funcionales.
- **DEBE** transferir de inmediato cada decisión tomada en la clarificación hacia la especificación funcional mediante parches de texto trazables.
- **NO DEBE** iniciar la planificación técnica ni el diseño de esquemas mientras existan ambigüedades abiertas o casillas sin resolver en el registro de clarificación.
- **NO DEBE** discutir soluciones de código, librerías o arquitectura durante esta etapa; las aclaraciones deben ser exclusivamente de dominio y lógica de negocio.

#### 4. Criterios de Aceptación para Cerrar la Etapa

- Registro de clarificación formalmente cerrado sin interrogantes pendientes.
- Todos los requisitos funcionales y casos borde ajustados en la especificación.
- Estado del incremento transicionado a `clarified`.
- **Aprobación formal del Propietario (Superación de Gate G1)** debidamente registrada.

---

### ETAPA 4: Planificación Técnica y Arquitectura (Plan)

#### 1. Propósito Normativo y Alcance

Traducir la especificación funcional clarificada en un diseño de ingeniería formal, robusto y verificable (el **CÓMO** técnico), definiendo contratos, interfaces, esquemas de persistencia y directrices estructurales.

#### 2. Artefactos Estándar

- **Artefactos de Entrada:** Especificación funcional aprobada bajo Gate G1, registro de clarificación cerrado y normas constitucionales del repositorio.
- **Artefactos de Salida:**
  - **Documento de Plan Técnico y Arquitectura:** Plan maestro que describe la arquitectura de módulos, estructura de carpetas, esquemas formales de datos (JSON Schema, DDL/SQL, DTOs tipados), contratos de interfaz pública, registros de decisiones arquitectónicas (`ADR-xxx`) y estrategia de pruebas TDD.

#### 3. Reglas Obligatorias y Prohibiciones Explícitas

- **DEBE** documentar la justificación técnica de toda decisión estructural o selección de librerías bajo el formato de Decisiones Arquitectónicas Registradas (`ADR-xxx`).
- **DEBE** adjuntar esquemas formales completos para toda estructura de datos intercambiada o persistida.
- **DEBE** formular una estrategia de pruebas que garantice la cobertura del 100% de los casos borde y criterios EARS definidos.
- **NO DEBE** proponer patrones arquitectónicos, motores de persistencia ni bibliotecas que vulneren los principios innegociables de la constitución.
- **NO DEBE** escribirse código fuente de producción durante esta etapa; el plan es un artefacto puramente de diseño.

#### 4. Criterios de Aceptación para Cerrar la Etapa

- Plan técnico completo y alineado con los requisitos funcionales sin contradicciones.
- Esquemas de datos validados y contratos de componentes totalmente especificados.
- Estado del incremento transicionado a `planned`.

---

### ETAPA 5: Descomposición en Tareas Atómicas (Tasks)

#### 1. Propósito Normativo y Alcance

Descomponer el plan técnico en un conjunto de unidades de trabajo discretas, pequeñas, independientes y estrictamente secuenciadas mediante un grafo acíclico de dependencias, listas para su ejecución automatizada.

#### 2. Artefactos Estándar

- **Artefactos de Entrada:** Plan técnico en estado `planned` y especificación funcional aprobada.
- **Artefactos de Salida:**
  - **Plan de Tareas Ejecutables:** Lista de tareas estructurada en Markdown con casillas de verificación `- [ ]`, identificadores unívocos (`T-xxx`), referencias explícitas a dependencias, mapeo a requisitos funcionales y criterios de aceptación específicos.

#### 3. Reglas Obligatorias y Prohibiciones Explícitas

- **DEBE** dimensionar cada tarea para completarse en un bloque acotado de ejecución (de **15 a 30 minutos** por intervención humana o en una única sesión acotada de contexto de agente autónomo).
- **DEBE** establecer una trazabilidad directa e inequívoca en cada tarea:
  - **Requisitos:** Identificadores `RF-xxx` y `CB-xxx`.
  - **Criterio de Aceptación:** Identificador `CA-xxx` y prueba asociada.
  - **Evidencia:** Campo reservado para registrar el comando y resultado de la prueba tras su ejecución.
- **DEBE** organizar la secuencia respetando dependencias acíclicas estrictas: primero interfaces y modelos base, luego lógica de dominio, posteriormente persistencia y finalmente adaptadores externos.
- **NO DEBE** definirse una tarea generalista o masiva (ej. _"Implementar todo el módulo"_), ya que rompe el determinismo y propicia alucinaciones en los sistemas de generación.
- **NO DEBE** dejarse ningún requisito funcional o criterio de aceptación sin al menos una tarea atómica asignada.

#### 4. Criterios de Aceptación para Cerrar la Etapa

- Lista de tareas completa con casillas `- [ ]` y dependencias acíclicas verificadas.
- Matriz de cobertura bidireccional completa al 100% (`RF/CB → CA → T`).
- Estado del incremento transicionado a `tasked`.
- **Validación formal de Gate G2 superada**.

---

### ETAPA 6: Implementación Guiada por Pruebas (Implement)

#### 1. Propósito Normativo y Alcance

Materializar las tareas atómicas en código de producción probado, ejecutando un bucle riguroso de Desarrollo Guiado por Pruebas (_Test-Driven Development_ - TDD) tarea por tarea, aislando el contexto de trabajo.

#### 2. Artefactos Estándar

- **Artefactos de Entrada:** Plan de tareas en estado `tasked` con Gate G2 superada.
- **Artefactos de Salida:**
  - **Código Fuente de Producción:** Código modular implementado estrictamente dentro del alcance.
  - **Suites de Pruebas Automatizadas:** Pruebas unitarias y de integración asociadas a cada tarea.
  - **Registro de Tareas Actualizado:** Tareas cerradas marcando la casilla `- [x]` e incorporando la evidencia técnica de ejecución.

#### 3. Reglas Obligatorias y Prohibiciones Explícitas

- **DEBE** ejecutar de manera obligatoria el ciclo disciplinado TDD de tres pasos por cada tarea:
  1. **Fase Roja (_Test First_):** Escribir la prueba automatizada que valida el criterio de aceptación y ejecutar la suite para confirmar que **falla** debido a la inexistencia de la implementación.
  2. **Fase Verde (_Minimal Code_):** Escribir únicamente el código de producción indispensable para que la prueba pase exitosamente al 100%.
  3. **Fase de Refactorización y Calidad:** Limpiar el código, optimizar la estructura, ejecutar linters y chequeadores estáticos de tipos, garantizando que todas las pruebas se mantengan en verde.
- **DEBE** aislar el entorno de trabajo: procesar una sola tarea a la vez y registrar de inmediato su bloque de evidencia antes de iniciar la siguiente.
- **NO DEBE** escribirse código de producción sin una prueba previa que haya fallado.
- **NO DEBE** modificarse la arquitectura técnica, las firmas del contrato ni los requisitos durante esta etapa; si se descubre un vacío o incoherencia técnica, la implementación DEBE detenerse inmediatamente para reabrir la clarificación o la planificación.

#### 4. Criterios de Aceptación para Cerrar la Etapa

- 100% de las tareas de la especificación completadas y marcadas con `- [x]`.
- Cada tarea cerrada contiene su evidencia transcrita (salida de pruebas y código de salida).
- Suite completa de pruebas locales ejecutada con resultado exitoso al 100%.
- Estado del incremento transicionado de `implementing` a `implemented`.
- **Validación de Gate G3 superada**.

---

### ETAPA 7: Validación, Auditoría de Convergencia y Trazabilidad (Validate)

#### 1. Propósito Normativo y Alcance

Evaluar y certificar de forma neutral, objetiva e independiente que el incremento de software implementado converge plenamente contra la especificación funcional, los contratos de interfaz y las normas constitucionales del repositorio, sin sesgo de autoevaluación.

#### 2. Artefactos Estándar

- **Artefactos de Entrada:** Código fuente integrado en la rama de trabajo, suites de prueba, plan de tareas con Gate G3 superada y especificación funcional original.
- **Artefactos de Salida:**
  - **Reporte Formal de Validación:** Documento que certifica la convergencia mediante una matriz exhaustiva de trazabilidad (evaluando cada `RF-xxx`, `CB-xxx` y `CA-xxx` con estado `PASADO`), pruebas de contrato (_contract testing_) y el dictamen global.
  - **Registro de Integración y Liberación:** Evidencia de fusión sin avance rápido (_non-fast-forward_), validación post-integración y emisión de versión etiquetada inmutable.

#### 3. Reglas Obligatorias y Prohibiciones Explícitas

- **DEBE** realizarse la auditoría mediante un rol evaluador independiente en un **entorno de solo lectura** sobre el código de producción, garantizando que quien audita no sea el mismo actor que generó la implementación (prevención del sesgo de confirmación).
- **DEBE** evaluar el 100% de los criterios de la especificación funcional en la matriz de trazabilidad; un solo criterio no superado o ambiguo produce un dictamen no convergente.
- **NO DEBE** integrarse el código a las ramas principales ni autorizarse un despliegue sin un dictamen formal de `CONVERGIDO` y la aprobación del propietario.
- **NO DEBE** permitirse que ningún rol automatizado apruebe su propia especificación ni firme compuertas de liberación.

#### 4. Criterios de Aceptación para Cerrar la Etapa

- Matriz de trazabilidad completa con el 100% de las filas en estado `PASADO`.
- Dictamen formal de `CONVERGIDO` emitido en el reporte de validación.
- Estado del incremento transicionado a `validated`.
- **Aprobación de Gate G4 registrada por el Propietario**.
- **Integración en rama principal con Gate G5 verificada**.
- **Liberación formal de versión con Gate G6 aprobada**, alcanzando el estado final `released`.

---

## 4. Matriz Consolidada de Puertas de Calidad (Quality Gates)

Las Puertas de Calidad (_Quality Gates_, G1 a G6) constituyen barreras de control inquebrantables que gobiernan las transiciones de estado a lo largo del ciclo de vida. G1, G4 y G6 son **aprobaciones del Propietario** (control del ser humano sobre la intención y la entrega), mientras que G2, G3 y G5 son **condiciones de verificación automatizada** comprobadas por el sistema o agente orquestador.

|  Gate  |            Origen ➔ Destino            | Condición Normativa Obligatoria                                                                                                                                                                      | Evidencia Exigida                                                                                                                                                                                                             | Declarante / Responsable                                           | Condición Bloqueante (Acción ante Fallo)                                                                                                                                           |
| :----: | :------------------------------------: | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **G1** |        `clarified` ➔ `planned`         | Especificación sin ambigüedades, requisitos en sintaxis EARS válida, casos borde definidos y cobertura de criterios de aceptación (`Cubre:`).                                                        | Registro de clarificación cerrado sin preguntas pendientes, parches aplicados a la especificación funcional y firma/aprobación explícita del Propietario en la sección protegida.                                             | **Propietario** (Aprobación formal)                                | **BLOQUEO TOTAL:** La especificación permanece en `draft` o `clarified`. Queda estrictamente prohibido redactar el plan técnico o diseñar esquemas de arquitectura.                |
| **G2** |       `tasked` ➔ `implementing`        | Plan técnico y desglose de tareas conformes a sus contratos formales, dependencias acíclicas y matriz de cobertura `RF/CB → CA → T` completa al 100%.                                                | Plan técnico con esquemas de datos y tareas atómicas (15-30 min) con requisitos, criterios y campos de evidencia asociados; validación estructural con código de salida 0.                                                    | **Agente Verificador / Orquestador** (Verificación determinista)   | **BLOQUEO TOTAL:** La especificación permanece en `tasked`. Queda prohibido invocar a los roles de implementación o iniciar la generación de código.                               |
| **G3** |     `implementing` ➔ `implemented`     | 100% de las tareas del plan completadas siguiendo el ciclo TDD estricto (Rojo-Verde-Refactor) y suites de prueba en verde.                                                                           | Todas las casillas de tareas marcadas con `- [x]`, bloques de evidencia con la salida literal de ejecución y salida de las suites de prueba locales sin fallos.                                                               | **Agente Verificador / Orquestador** (Verificación de ejecución)   | **BLOQUEO TOTAL:** La especificación permanece en `implementing`. No se autoriza el cierre de la etapa ni se habilita el rol auditor independiente.                                |
| **G4** |      `implemented` ➔ `validated`       | Auditoría de convergencia independiente completada al 100% sin brechas de contrato ni desalineación con la constitución.                                                                             | Reporte de validación formal emitido por un rol independiente con dictamen `CONVERGIDO`, todas las filas de la matriz en `PASADO` y firma/aprobación explícita del Propietario en la especificación.                          | **Propietario** (Aprobación formal)                                | **BLOQUEO TOTAL:** El incremento permanece en `implemented`. Queda prohibido abrir solicitudes de fusión (_Pull Requests_) o integrar código a las ramas principales.              |
| **G5** | `validated` ➔ Integración en Rama Base | Fusión sin avance rápido (`merge --no-ff`), ejecución y aprobación de los chequeos de integración continua (_CI/Verify_ estrictos), validación posterior limpia y eliminación de la rama de trabajo. | Commit de integración con dos padres en el historial del sistema de control de versiones, verificación estricta aprobada en el pipeline y árbol de trabajo limpio sin la rama efímera.                                        | **Agente Verificador / Orquestador** (Verificación de integración) | **BLOQUEO TOTAL:** La integración se revierte inmediatamente en la rama de trabajo. La falta del chequeo estricto o un fallo en la validación post-merge impide el registro de G5. |
| **G6** |     Integración Base ➔ `released`      | Autorización formal de liberación de versión, auditoría de conformidad del régimen sin hallazgos abiertos, registro de cambios actualizado y etiqueta inmutable generada.                            | Entrada de versión documentada en el registro de cambios (_CHANGELOG_), índice maestro actualizado a `released`, informe de auditoría previo y etiqueta anotada (_annotated tag_) verificable sobre el commit de integración. | **Propietario** (Aprobación formal)                                | **BLOQUEO TOTAL:** No se crea la etiqueta de versión, no se publica el release y el incremento permanece catalogado como cambios no liberados (_Unreleased_).                      |

---

### Protocolo de Excepciones, Reaperturas y Transiciones Hacia Atrás

1. **Regla de Avance Estricto:** La máquina de estados del SDD es de avance secuencial hacia adelante. Ningún cambio de estado puede omitir etapas ni puentear compuertas de calidad.
2. **Reapertura de Especificación Validada (`validated` ➔ `implementing`):** Si tras la validación se detecta una brecha de implementación que no altera los requisitos de negocio, el Propietario DEBE documentar el motivo formal de reapertura, incrementar la versión menor de la especificación y reejecutar el ciclo TDD y la validación independiente.
3. **Reapertura de la Clarificación ante Cambio de Requisitos (Transición a `draft`):** Si durante cualquier fase posterior a la aprobación de G1 (`tasked`, `implementing`, `implemented` o `validated`) surge un cambio sustancial en la lógica o requisitos del negocio, la especificación DEBE regresar al estado inicial `draft`. Esto anula formalmente la aprobación previa de G1 y obliga a reejecutar el proceso de clarificación y obtener una nueva aprobación antes de reanudar el diseño técnico.
4. **Sustitución y Cancelación:** Un incremento solo puede pasar a estado `superseded` declarando explícitamente el identificador de la especificación que lo sustituye, o a `cancelled` mediante justificación documentada firmada por el Propietario.
