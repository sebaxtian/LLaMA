# Estándar de Especificación Funcional (Notación EARS) y Protocolo de Clarificación

**Norma de Ingeniería de Software para la Definición Determinista de Requisitos y Mitigación Temprana de Ambigüedades**

---

## 1. Taxonomía Completa de los Patrones de Sintaxis EARS

El marco **EARS** (_Easy Approach to Requirements Syntax_) es una disciplina de ingeniería de requisitos diseñada para erradicar la fragilidad y la ambigüedad del lenguaje natural libre mediante una restricción sintáctica determinista. No requiere un lenguaje matemático complejo, sino que impone un **orden temporal estricto** a los acontecimientos: precondiciones de estado primero, eventos desencadenantes en segundo lugar y respuestas observables del sistema al final.

### 1.1 Elementos Constitutivos Obligatorios

Toda declaración formal bajo la notación EARS DEBE componerse estrictamente de los siguientes cuatro bloques estructurales:

1. **Exactamente un nombre de sistema:** Sujeto activo, explícito e invariable (queda prohibido el uso de pronombres o nombres genéricos indefinidos).
2. **Cero o muchas precondiciones:** Modos o estados en los que debe encontrarse el sistema antes de la acción.
3. **Cero o un desencadenante (_trigger_):** Estímulo discreto o evento puntual que activa la conducta.
4. **Una o más respuestas observables del sistema:** La acción que el sistema DEBE realizar, formulada siempre con verbos imperativos normativos y umbrales cuantitativos exactos.

---

### 1.2 Catálogo de Patrones Sintácticos EARS

```text
┌─────────────────────────────────────────────────────────────────────────┐
│ PATRONES SINTÁCTICOS EARS                                               │
├─────────────────────────────────────────────────────────────────────────┤
│ 1. Ubicuo (Sin palabra clave):                                          │
│    • El/La DEBE                                                         │
│                                                                         │
│ 2. Dirigido por Eventos (CUANDO):                                       │
│    • CUANDO , el/la DEBE                                                │
│                                                                         │
│ 3. Dirigido por Estados (MIENTRAS):                                     │
│    • MIENTRAS , el/la DEBE                                              │
│                                                                         │
│ 4. Característica Opcional (DONDE):                                     │
│    • DONDE , el/la DEBE                                                 │
│                                                                         │
│ 5. Comportamiento No Deseado / Excepción (SI / ENTONCES):               │
│    • SI , ENTONCES el/la                                                │
│      DEBE                                                               │
├─────────────────────────────────────────────────────────────────────────┤
│ 6. Requisito Complejo (Combinación Temporal):                           │
│    • MIENTRAS , CUANDO , el/la DEBE...                                  │
└─────────────────────────────────────────────────────────────────────────┘
```

#### 1. Patrón Ubicuo (Ubiquitous)

- **Propósito y Aplicabilidad:** Se utiliza para comportamientos continuos, propiedades invariables o restricciones fundamentales del sistema que deben cumplirse en todo momento, sin requerir precondición ni estímulo externo.
- **Fórmula Sintáctica:** El/La DEBE .
- **Palabra Clave:** Ninguna (declaración directa).
- **Ejemplos de Ingeniería de Software:**
  - _Correcto:_ «El Servicio de Cifrado DEBE persistir las contraseñas de los usuarios utilizando el algoritmo Argon2id con una sal de al menos 16 bytes.»
  - _Correcto:_ «El Motor de Transacciones DEBE mantener un registro de auditoría inmutable de cada cambio de balance financiero.»

#### 2. Patrón Dirigido por Eventos (Event-Driven)

- **Propósito y Aplicabilidad:** Modela la reacción inmediata y causal del sistema ante la ocurrencia de un estímulo discreto, entrada de usuario o mensaje de interfaz.
- **Fórmula Sintáctica:** CUANDO , el/la DEBE .
- **Palabra Clave:** `CUANDO` (_WHEN_).
- **Ejemplos de Ingeniería de Software:**
  - _Correcto:_ «CUANDO el Cliente envíe una solicitud de pago válida, el Gateway de Pagos DEBE emitir un identificador de transacción único y retornar un código de estado 201 en menos de 500 milisegundos.»
  - _Correcto:_ «CUANDO se reciba una señal de apagado ordenado (_SIGTERM_), el Administrador de Procesos DEBE drenar las conexiones activas durante un lapso máximo de 30 segundos antes de finalizar la ejecución.»

#### 3. Patrón Dirigido por Estados (State-Driven)

- **Propósito y Aplicabilidad:** Define una conducta activa o restricción operativa que aplica exclusivamente mientras el sistema se encuentra en un estado, modo o condición de ciclo de vida prolongado.
- **Fórmula Sintáctica:** MIENTRAS , el/la DEBE .
- **Palabra Clave:** `MIENTRAS` (_WHILE_).
- **Ejemplos de Ingeniería de Software:**
  - _Correcto:_ «MIENTRAS el nodo se encuentre en estado de sincronización de catálogo, el Nodo de Almacenamiento DEBE rechazar todas las solicitudes de escritura externa con una respuesta de servicio no disponible.»
  - _Correcto:_ «MIENTRAS la sesión de usuario permanezca activa y no haya expirado su límite de inactividad de 15 minutos, el Servidor de Autenticación DEBE autorizar el acceso a los recursos protegidos.»

#### 4. Patrón de Característica Opcional (Optional Feature)

- **Propósito y Aplicabilidad:** Se aplica a sistemas modulares, variantes de configuración, parámetros de despliegue o características sujetas a licencias o habilitadores (_feature flags_).
- **Fórmula Sintáctica:** DONDE , el/la DEBE .
- **Palabra Clave:** `DONDE` (_WHERE_).
- **Ejemplos de Ingeniería de Software:**
  - _Correcto:_ «DONDE la compresión de carga útil esté habilitada en la configuración, el Cliente HTTP DEBE comprimir las solicitudes salientes utilizando el algoritmo Gzip.»
  - _Correcto:_ «DONDE el módulo de autenticación multifactor (MFA) esté activo para la cuenta, el Servidor de Identidad DEBE exigir un token TOTP de 6 dígitos antes de expedir el token de acceso.»

#### 5. Patrón de Comportamiento No Deseado / Excepción (Unwanted Behaviour)

- **Propósito y Aplicabilidad:** Formaliza el tratamiento obligatorio ante fallos, anomalías de entrada, desbordamientos de datos, fallas de red o excepciones operativas. Representa la base obligatoria para la definición de casos borde.
- **Fórmula Sintáctica:** SI , ENTONCES el/la DEBE .
- **Palabra Clave:** `SI ... ENTONCES` (_IF ... THEN_).
- **Ejemplos de Ingeniería de Software:**
  - _Correcto:_ «SI se envían credenciales de acceso inválidas por más de 5 intentos consecutivos, ENTONCES el Servidor de Seguridad DEBE bloquear la cuenta de usuario durante 15 minutos y generar una alerta de seguridad.»
  - _Correcto:_ «SI la carga útil de la solicitud supera el umbral de 10 megabytes, ENTONCES la Puerta de Enlace de API DEBE rechazar la petición con un error de entidad demasiado grande sin procesar el contenido.»

#### 6. Patrón de Requisito Complejo (Complex Requirement)

- **Propósito y Aplicabilidad:** Modela lógicas de negocio complejas que exigen combinar precondiciones de estado con eventos desencadenantes y eventuales escenarios de excepción. El orden de las cláusulas es obligatorio: estados primero, eventos en segundo lugar y excepciones al final.
- **Fórmula Sintáctica:** MIENTRAS , CUANDO , el/la DEBE .
  _(Variante con excepción):_ MIENTRAS , CUANDO , SI , ENTONCES el/la DEBE .
- **Ejemplos de Ingeniería de Software:**
  - _Correcto:_ «MIENTRAS el sistema opere en modo de recuperación ante desastres, CUANDO se complete la reconciliación del registro de eventos, el Servicio de Replicación DEBE conmutar el rol del nodo a nodo primario de lectura y escritura.»
  - _Correcto:_ «MIENTRAS la cuenta esté marcada en revisión preventiva, CUANDO el usuario ordene una transferencia bancaria, SI el monto supera los 5.000 dólares, ENTONCES el Motor Bancario DEBE suspender la transacción y requerir validación manual.»

---

### 1.3 Mapeo Determinista a Pruebas Automatizadas

La rigidez de EARS garantiza la traducibilidad inmediata y sin ambigüedades hacia suites de pruebas automatizadas:

- La cláusula de estado (`MIENTRAS`) o precondición mapea al bloque de preparación (**GIVEN / Arrange**).
- La cláusula de evento (`CUANDO`) o excepción (`SI`) mapea al bloque de ejecución (**WHEN / Act**).
- La cláusula de respuesta obligatoria (`DEBE` / `ENTONCES ... DEBE`) mapea a las aserciones de salida (**THEN / Assert**).

---

## 2. Erradicación de Ambigüedades y Filtrado del QUÉ

### 2.1 La Frontera Absoluta entre el QUÉ y el CÓMO

La especificación funcional pertenece exclusivamente al **espacio del problema**. Su responsabilidad es definir qué comportamiento observable requiere el negocio y bajo qué condiciones. Las decisiones arquitectónicas pertenecen al **espacio de la solución** y no DEBEN ingresar a la especificación funcional.

```text
┌─────────────────────────────────────────────────────────────────────────┐
│ ESPECIFICACIÓN FUNCIONAL: EL "QUÉ"                                      │
│ • Intención de negocio, actores y valor del producto.                   │
│ • Reglas de dominio y validaciones conceptuales.                        │
│ • Requisitos en sintaxis EARS pura con identificadores RF-xxx.          │
│ • Casos borde CB-xxx y manejo de excepciones SI/ENTONCES.               │
│ • Criterios de aceptación verificables con trazabilidad "Cubre:".       │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                    FILTRADO Y AUDITORÍA PURIFICADORA
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ DISEÑO TÉCNICO Y ARQUITECTURA: EL "CÓMO"                                │
│ • Nombres de archivos, módulos, clases, funciones y rutas.              │
│ • Esquemas de datos (tablas SQL, DDL, JSON Schema, DTOs tipados).       │
│ • Comandos de terminal, scripts de compilación y llamadas de red.       │
│ • Frameworks web, motores de bases de datos y librerías externas.       │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Lista Negra de Términos Ambiguos y Prohibiciones de Redacción

Queda terminantemente prohibido el uso de términos vagos, no cuantificados o indeterministas en la redacción de requisitos funcionales y casos borde:

- **Términos de postergación:** Prohibido el uso de `TODO`, `TBD`, `por definir`, `pendiente de análisis`.
- **Términos de suficiencia subjetiva:** Prohibido el uso de `apropiado`, `adecuado`, `razonable`, `suficiente`, `óptimo`, `normal`.
- **Términos de temporalidad indefinida:** Prohibido el uso de `cuando sea posible`, `tan pronto como se pueda`, `en tiempo razonable`.
- **Términos condicionales imprecisos:** Prohibido el uso de `según sea necesario`, `a discreción`, `etcétera`, `y/o` (debe elegirse conjunción copulativa «y» o disyuntiva «o»).

### 2.3 Filtro de Purificación Técnica

Para asegurar la total portabilidad y desacoplamiento de la especificación:

1. **Sin rutas ni artefactos de código:** La especificación NO DEBE mencionar carpetas (`src/`), nombres de archivos (`auth_service.py`), extensiones (`.json`, `.sql`) ni clases de software.
2. **Sin comandos ni herramientas:** NO DEBE incluir comandos de terminal (`npm test`, `pytest`), utilitarios de línea de comandos ni nombres de proveedores o agentes.
3. **Sin esquemas de infraestructura:** Las referencias a datos deben formularse como entidades conceptuales de negocio (ej. «credenciales del usuario», «orden de compra»), nunca como definiciones DDL relacionales ni tipos nativos de lenguajes.

### 2.4 Criterios para Identificar Requisitos No Verificables

Un requisito funcional se considera **inválido y no verificable** si no permite diseñar una prueba objetiva que concluya inequívocamente en un resultado binario: `PASADO` o `FALLADO`.

| Requisito Inválido / No Verificable                                             | Causa del Defecto                                                                        | Refactorización Normativa en EARS Verificable                                                                                                                                                             |
| :------------------------------------------------------------------------------ | :--------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| «El sistema debe ser rápido al cargar los reportes de ventas.»                  | Adjetivo subjetivo («rápido») sin métrica ni condiciones de prueba.                      | «CUANDO el Administrador solicite el reporte mensual de ventas, el Generador de Informes DEBE entregar el documento en un tiempo menor o igual a 2,0 segundos para volúmenes de hasta 100.000 registros.» |
| «La interfaz debe ser amigable y fácil de usar para el operador.»               | Propiedad cualitativa no verificable algorítmicamente.                                   | «CUANDO un nuevo Operador inicie la secuencia de alta, el Sistema de Registro DEBE completar el flujo en un máximo de 3 pasos guiados sin requerir configuración manual.»                                 |
| «El módulo procesará los pagos y/o notificará al cliente adecuadamente.»        | Ambigüedad lógica (`y/o`), término subjetivo (`adecuadamente`) y ausencia de disparador. | «CUANDO se confirme la recepción de una transferencia bancaria, el Servicio de Facturación DEBE emitir el recibo digital al correo del cliente en menos de 60 segundos.»                                  |
| «Si falla la base de datos, el sistema intentará recuperarse lo antes posible.» | Término vago (`intentará`, `lo antes posible`) y falta de respuesta medible.             | «SI se pierde la conexión con el repositorio de persistencia, ENTONCES el Motor Transaccional DEBE reintentar la conexión 3 veces a intervalos de 5 segundos antes de abortar la transacción.»            |

---

## 3. Protocolo Paso a Paso para la Etapa de Clarificación (Clarify)

### 3.1 Propósito Normativo y Rol como Compuerta de Calidad (Gate G1)

La Clarificación constituye la barrera de control de calidad previa a cualquier esfuerzo de diseño técnico. Su propósito es someter la especificación funcional en estado `draft` a un interrogatorio técnico sistemático para **destruir supuestos**, identificar vacíos lógicos y anticipar condiciones de error.

**Regla de Bloqueo Absoluto (Gate G1):** Queda estrictamente prohibido redactar el plan técnico (`plan.md`), diseñar modelos de datos o escribir código de software mientras el registro de clarificación (`clarify.md`) contenga casillas abiertas, preguntas sin respuesta o ambigüedades sin parches reflejados en la especificación.

---

### 3.2 Flujo Secuencial Operativo de Clarificación

```text
┌─────────────────────────────────────────────────────────────────────────┐
│ PASO 1: AUDITORÍA ESTÁTICA Y DETECCIÓN DE PUNTOS CIEGOS                 │
│ • Inspección de requisitos funcionales huérfanos de manejo de error.    │
│ • Análisis de entradas vacías, límites de escala y concurrencia.        │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ PASO 2: REGISTRO ESTRUCTURADO DE HALLAZGOS Y PREGUNTAS (AMB-NNN)        │
│ • Documentación del vacío con opciones de solución y disyuntivas.       │
│ • Decisión formal vinculante emitida por el Propietario.                │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ PASO 3: MODELADO DE NUEVOS CASOS BORDE (CB-NNN)                         │
│ • Formulación formal de excepciones bajo sintaxis SI / ENTONCES.        │
│ • Asignación de identificadores de seguimiento.                         │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ PASO 4: RETROALIMENTACIÓN MEDIANTE PARCHES TRAZABLES Y CIERRE           │
│ • Aplicación de parches en spec.md (cláusulas EARS y cobertura Cubre:). │
│ • Transición a estado "clarified" y firma formal de Gate G1.            │
└─────────────────────────────────────────────────────────────────────────┘
```

#### Paso 1: Auditoría Estática de Inspección Funcional

El rol auditor (desarrollador humano o agente de análisis en modo de solo lectura) analiza exhaustivamente `spec.md` verificando las siguientes dimensiones críticas:

1. **Completitud de Cláusulas EARS:** Verificar si existen requisitos dirigidos por eventos (`CUANDO`) que carezcan de su contraparte de excepción (`SI ... ENTONCES`). Todo camino exitoso DEBE contar con su correspondiente ruta de fallo identificada.
2. **Condiciones de Frontera y Valores Límite:**
   - ¿Qué sucede con cadenas de texto vacías, nulas o con caracteres especiales?
   - ¿Qué ocurre cuando una lista o conjunto de datos devuelve 0 elementos?
   - ¿Qué sucede en los umbrales numéricos exactos (ej. tamaño máximo, valores negativos, desbordamientos)?
3. **Escenarios de Concurrencia y Consistencia:**
   - ¿Cómo responde el sistema si dos actores ejecutan la misma operación en forma simultánea?
   - Si una operación de múltiples pasos falla a mitad de camino, ¿cuál es el estado de recuperación?
4. **Respeto a los Límites Constitucionales:**
   - Comprobar que ningún requisito colisione con los principios innegociables del repositorio.

#### Paso 2: Registro Estructurado de Hallazgos y Preguntas (AMB-NNN)

Cada vacío de lógica o ambigüedad detectada se aísla y se registra en `clarify.md` bajo una estructura estandarizada obligatoria:

- **Identificador:** `AMB-001`, `AMB-002`, sucesivamente.
- **Descripción:** Declaración concreta de la indeterminación encontrada en `spec.md`.
- **Pregunta de Negocio:** Formulación clara y no sesgada dirigida al Propietario del Producto, acompañada de las opciones técnicas viables evaluadas.
- **Respuesta Formal:** Transcripción de la respuesta oficial del Propietario.
- **Decisión Adoptada:** La regla de negocio definitiva acordada.
- **Fecha y Responsable:** Constancia temporal inmutable y actor responsable de la decisión.

#### Paso 3: Modelado de Nuevos Casos Borde (CB-NNN)

Toda decisión de clarificación que involucre escenarios de fallo, excepciones de entrada o límites operativos DEBE materializarse formalmente como un Caso Borde bajo la sintaxis EARS de excepción:

- SI , ENTONCES el/la DEBE .
- Si durante la inspección se determina que la especificación original cubría la totalidad de las excepciones sin requerir nuevas adiciones, se DEBE asentar la constancia expresa: _«Sin casos borde nuevos en esta clarificación»_.

#### Paso 4: Retroalimentación mediante Parches Trazables y Cierre de Gate G1

Las decisiones documentadas en `clarify.md` no tienen validez si permanecen aisladas del contrato principal. El ciclo exige la aplicación rigurosa de parches de retroalimentación:

1. **Actualización de `spec.md`:** Se aplican parches de texto trazables en la especificación funcional, actualizando las cláusulas de los requisitos (`RF-xxx`), añadiendo los casos borde descubiertos (`CB-xxx`) y ajustando los criterios de aceptación (`CA-xxx`).
2. **Garantía de Cobertura Bidireccional:** Todo nuevo requisito o caso borde DEBE quedar referenciado en al menos un criterio de aceptación mediante la línea obligatoria: `Cubre: RF-xxx, CB-xxx`.
3. **Cierre de Casillas:** Todas las tareas de parches en `clarify.md` se marcan como completadas (`- [x]`). No puede subsistir ninguna casilla abierta (`- [ ]`).
4. **Transición a Estado `clarified`:** Cumplida la condición anterior, el estado del incremento transiciona de `draft` a `clarified`.
5. **Aprobación Formal de Gate G1:** El Propietario del Producto revisa la especificación corregida y rubrica la compuerta G1 en la sección protegida de `spec.md`. Únicamente con esta firma se autoriza la apertura de la etapa de Planificación Técnica (`plan.md`).

---

### 3.3 Regla de Invalidación y Reapertura ante Cambios Posteriores

Si en cualquier momento posterior a la aprobación de la compuerta Gate G1 (durante la planificación técnica, descomposición de tareas, implementación o validación) surge un cambio sustancial en las reglas de dominio, una modificación del alcance funcional o una nueva necesidad de negocio:

- **Regresión Inmediata a `draft`:** La especificación funcional pierde automáticamente su condición de aprobada y retorna al estado inicial `draft`.
- **Anulación de Gate G1:** La firma previa de G1 queda formalmente invalidada.
- **Nueva Clarificación Obligatoria:** Se DEBE reabrir el ciclo de clarificación, registrar los nuevos hallazgos `AMB-xxx`, aplicar los parches pertinentes y obtener una nueva aprobación de Gate G1 antes de reiniciar cualquier actividad de diseño o desarrollo de código.
