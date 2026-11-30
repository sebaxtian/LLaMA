# Paquete de Plantillas Base Universales para Spec-Driven Development (SDD)

**Estándar de Gobernanza, Arquitectura y Ciclo de Vida Agnóstico de Software**

A continuación se presenta el paquete completo de plantillas normativas base para la inicialización y operación de cualquier proyecto de software bajo el estándar de Desarrollo Basado en Especificaciones (_Spec-Driven Development_ - SDD). Cada plantilla es 100% agnóstica de lenguaje, plataforma, entorno de ejecución o herramienta de asistencia.

---

### 1. `constitution.md`: Plantilla de Gobernanza Suprema del Proyecto

```markdown
# Constitución del Proyecto: [Nombre del Proyecto]

_Documento Supremo Rector del Repositorio. Prevalece sobre cualquier especificación, plan o línea de código fuente._

---

## 1. Principios Innegociables

- **PRINCIPIO-01 (La Especificación Manda):** Ninguna línea de código de producción DEBE escribirse sin una especificación formal previa aprobada. Si el código diverge de la especificación, el código es el artefacto defectuoso y DEBE ser corregido para converger.
- **PRINCIPIO-02 (Aislamiento Total del Dominio):** La lógica de negocio y las entidades de dominio DEBEN permanecer puras y desacopladas. Queda estrictamente prohibida la importación directa de interfaces de entrada/salida (I/O), adaptadores de red, frameworks web o motores de persistencia dentro del núcleo de dominio.
- **PRINCIPIO-03 (Verificabilidad Automatizada y TDD):** Todo requisito funcional y caso borde DEBE contar con al menos una prueba automatizada asociada que certifique su cumplimiento mediante un ciclo estricto de desarrollo guiado por pruebas (Rojo-Verde-Refactor).
- **PRINCIPIO-04 (Desacoplamiento Tecnológico y Portabilidad):** El diseño debe priorizar contratos abstractos e interfaces sobre implementaciones concretas, evitando dependencias propietarias o acoplamientos rígidos con proveedores.

---

## 2. Definición del Entorno y Restricciones Técnicas

- **Lenguaje y Entorno de Ejecución:** [Especificar estándar, versión de runtime y modo de tipado estricto obligatorio].
- **Persistencia y Modelado de Datos:** [Especificar motor o formato de persistencia autorizado, garantizando migraciones reproducibles].
- **Catálogo de Dependencias Aprobadas:** Uso exclusivo de las bibliotecas declaradas en el manifiesto oficial de dependencias. Queda prohibida la instalación imprevista de paquetes de terceros no aprobados por el comité de arquitectura.
- **Políticas de Seguridad y Privacidad:** [Definir directrices de manejo de secretos, cifrado en reposo/tránsito y aislamiento de datos sensibles].

---

## 3. Normas de Calidad y Redacción de Requisitos

- **Sintaxis de Requisitos:** Todos los requisitos funcionales DEBEN redactarse obligatoriamente bajo los patrones deterministas de la sintaxis EARS (_Easy Approach to Requirements Syntax_).
- **Comprobación Estática:** Es obligatorio que el código fuente supere sin advertencias las herramientas de verificación estática de tipos, linters y análisis de seguridad configurados en el repositorio.
- **Cobertura de Criterios:** Ninguna tarea se considera cerrada si su criterio de aceptación no cuenta con evidencia ejecutable comprobada.

---

## 4. Convenciones de Idioma y Comunicación

- **Código Fuente y Metadatos:** Inglés técnico obligatorio para identificadores, variables, firmas de funciones, clases, pruebas y mensajes de control de versiones (_commits_).
- **Dominio, Especificaciones y Documentación:** [Idioma oficial del proyecto] para la redacción de especificaciones, registros de clarificación, planes de tareas y documentación funcional de cara al usuario.

---

## 5. Gobernanza y Protocolo de Enmiendas

- La presente Constitución solo puede modificarse mediante un consenso formal documentado entre el Propietario del Producto y el Arquitecto Técnico.
- Toda enmienda aprobada requiere un incremento en la versión de este documento y una revisión de impacto sobre las especificaciones activas.
```

---

### 2. `AGENTS.md`: Plantilla Universal de Contexto Operativo para Agentes

```markdown
# Contexto Operativo y Directivas de Repositorio (AGENTS.md)

_Guía determinista de contexto de repositorio para desarrolladores y agentes autónomos de ingeniería de software._

---

## 1. Misión del Proyecto

[Describir en 1 o 2 oraciones la finalidad del sistema, el problema de negocio que resuelve y los actores principales involucrados].

---

## 2. Pila Tecnológica y Restricciones Operativas

- **Entorno de Ejecución / Lenguaje:** [Versión exacta del lenguaje / motor de ejecución].
- **Régimen de Tipado:** Tipado estricto habilitado en la totalidad de la base de código.
- **Persistencia:** [Mecanismo de almacenamiento o base de datos autorizada].
- **Lista Blanca de Dependencias:** Solo se admiten dependencias explícitamente registradas en el gestor de paquetes del proyecto. Prohibido añadir paquetes no autorizados.

---

## 3. Comandos Canónicos de Verificación

_Comandos universales de consola para validar el repositorio. Deben ejecutarse y terminar con código de salida 0:_

- **Instalación de dependencias:** ` `
- **Ejecución de suite de pruebas:** ` `
- **Verificación de linter / estilo:** ` `
- **Chequeo estático de tipos:** ` `
- **Compilación / Build:** ` `

---

## 4. Mapa Estructural del Repositorio

- `specs/`: Especificaciones funcionales, clarificaciones, planes técnicos, tareas y reportes de validación organizados por incremento (`specs/NNN-slug/`).
- `src/domain/`: Entidades de dominio, tipos base y reglas de negocio puras (sin dependencias externas).
- `src/application/`: Casos de uso, servicios de aplicación y orquestación.
- `src/infrastructure/`: Adaptadores externos, repositorios de persistencia, controladores y clientes de red.
- `tests/`: Suites de pruebas automatizadas (unitarias, integración y contratos).

---

## 5. Flujo Metodológico SDD Obligatorio

Todo cambio o incremento en el sistema DEBE seguir estrictamente el ciclo de vida secuencial:

1. Consultar `constitution.md` para respetar las directivas supremas.
2. Leer la especificación activa en `specs/NNN-slug/spec.md`.
3. Validar que no existan ambigüedades en `specs/NNN-slug/clarify.md` y verificar la aprobación de Gate G1.
4. Ajustar el diseño en `specs/NNN-slug/plan.md`.
5. Ejecutar exclusivamente las tareas atómicas declaradas en `specs/NNN-slug/tasks.md` tras validar Gate G2.
6. Aplicar TDD riguroso (Rojo-Verde-Refactor) registrando evidencia para superar Gate G3.
7. Facilitar la auditoría independiente en `specs/NNN-slug/validation_report.md` para las aprobaciones de G4, G5 y G6.

---

## 6. Prohibiciones y Límites Críticos ("Qué NO Hacer")

- **PROHIBICIÓN-01:** NO modificar código de producción sin una especificación funcional aprobada y una tarea atómica asignada.
- **PROHIBICIÓN-02:** NO contaminar las capas de dominio con bibliotecas de infraestructura, llamadas de red o persistencia directa.
- **PROHIBICIÓN-03:** NO omitir la fase roja de TDD; ninguna funcionalidad se considera válida sin una prueba que haya fallado previamente.
- **PROHIBICIÓN-04:** NO alterar esquemas de datos o firmas públicas de interfaz sin actualizar previamente la especificación y el plan técnico.
- **PROHIBICIÓN-05:** NO dar por concluida una tarea si las pruebas automatizadas o las verificaciones estáticas no reportan 100% de éxito.
```

---

### 3. `spec.md`: Plantilla de Especificación Funcional (El QUÉ)

```markdown
---
id: SPEC-XXX
title:
status: draft
version: 0.1.0
created: YYYY-MM-DD
updated: YYYY-MM-DD
owner:
branch: feat/
release: ""
supersedes: ""
superseded_by: ""
---

#

---

## 1. Contexto y Objetivo

---

## 2. Actores y Permisos

- **:** .

---

## 3. Requisitos Funcionales (Sintaxis Formal EARS)

### RF-001:

CUANDO , el sistema DEBE .

### RF-002:

El sistema DEBE .

### RF-003:

MIENTRAS , el sistema DEBE .

### RF-004:

SI , ENTONCES el sistema DEBE .

---

## 4. Requisitos No Funcionales

### RNF-001:

El sistema DEBE .

---

## 5. Casos Borde y Manejo de Excepciones

### CB-001:

SI , ENTONCES el sistema DEBE .

---

## 6. Fuera de Alcance (Out of Scope)

_Declaración explícita de elementos, comportamientos o integraciones que NO se construirán en este incremento:_

- .
- .

---

## 7. Criterios de Aceptación Verificables

### CA-001:

DADO , CUANDO , ENTONCES .
Cubre: RF-001, CB-001.

### CA-002:

DADO , CUANDO , ENTONCES .
Cubre: RF-002.

---

## 8. Aprobaciones de Gobernanza

- [ ] G1: - Approved by: (YYYY-MM-DD)
- [ ] G4: - Approved by: (YYYY-MM-DD)

---

## 9. Historial de Cambios

| Versión |   Fecha    | Autor / Rol | Resumen de Modificaciones                         |
| :-----: | :--------: | :---------: | :------------------------------------------------ |
|  0.1.0  | YYYY-MM-DD |             | Redacción inicial de la especificación funcional. |
```

---

### 4. `clarify.md`: Plantilla de Auditoría de Ambigüedades

```markdown
# Registro de Clarificación y Auditoría de Calidad — SPEC-XXX

_Barrera de control para la eliminación de supuestos y resolución de puntos ciegos antes del diseño técnico._

---

## 1. Referencias Generales

- **Especificación Funcional Auditada:** `specs/SPEC-XXX/spec.md`
- **Constitución de Referencia:** `docs/constitution.md`
- **Fecha de Sesión:** YYYY-MM-DD
- **Estado:** [En Progreso / Cerrado - Aprobado]

---

## 2. Hallazgos y Ambigüedades Detectadas

### AMB-001:

- **Descripción:** .
- **Pregunta de Negocio:** .
- **Respuesta Formal:** .
- **Decisión Adoptada:** .
- **Fecha de Cierre:** YYYY-MM-DD
- **Responsable:**

---

## 3. Nuevos Casos Borde Identificados

### CB-00X:

SI , ENTONCES el sistema DEBE .

---

## 4. Parches Requeridos y Aplicados sobre `spec.md`

_Lista de verificación obligatoria para certificar la transferencia de decisiones a la especificación:_

- [ ] Parche 1: Actualizar `RF-001` incorporando umbral clarificado en AMB-001.
- [ ] Parche 2: Añadir `CB-00X` en la sección de casos borde de `spec.md`.
- [ ] Parche 3: Actualizar la línea de cobertura del criterio `CA-001`.

---

## 5. Decisiones de Negocio y Alcance

_Registro de decisiones que condicionan el dominio o excluyen funcionalidades sin constituir fallos de redacción:_

- **DEC-NEG-001:** .
```

---

### 5. `plan.md`: Plantilla de Plan Técnico y Arquitectura (El CÓMO)

````markdown
# Plan Técnico y Arquitectura de Ingeniería — SPEC-XXX

_Diseño técnico y contratos de implementación derivados de la especificación funcional clarificada._

---

## 1. Referencias y Contexto Normativo

- **Especificación Funcional Aprobada:** `specs/SPEC-XXX/spec.md` (Gate G1 superada).
- **Registro de Clarificación:** `specs/SPEC-XXX/clarify.md` (Cerrado sin casillas pendientes).
- **Marco Constitucional:** `docs/constitution.md`.

---

## 2. Naturaleza del Entregable

---

## 3. Arquitectura Modular y Límites de Componentes

### Mapa de Archivos e Impacto Estructural

- `src/domain//`: Entidades puras y tipos base.
- `src/application//`: Casos de uso y orquestación de servicios.
- `src/infrastructure//`: Adaptadores de entrada/salida y persistencia.
- `tests//`: Pruebas unitarias, de integración y verificación de contratos.

---

## 4. Esquemas de Datos y Contratos de Interfaz

_Definición formal y tipada de estructuras de datos, firmas públicas y contratos de entrada/salida:_

### Esquemas de Datos (Esquema de persistencia / DTOs / JSON Schema)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "EntidadEjemplo",
  "type": "object",
  "properties": {
    "id": { "type": "string", "format": "uuid" },
    "estado": { "type": "string", "enum": ["ACTIVO", "INACTIVO"] }
  },
  "required": ["id", "estado"]
}
```

### Firmas Públicas y Contratos de Operación

- **Operación:** `(solicitud: ContratoEntrada): ContratoSalida`
- **Entrada:** ` `
- **Salida:** ` `
- **Excepciones Técnicas:** ` `

---

## 5. Decisiones Arquitectónicas Registradas (ADRs)

### DEC-001:

- **Decisión:** .
- **Justificación:** .
- **Alternativas Descartadas:** .

---

## 6. Estrategia de Pruebas Automatizadas (TDD)

| Nivel de Prueba            | Instrumento / Módulo            | Resultado Esperado                                             |
| :------------------------- | :------------------------------ | :------------------------------------------------------------- |
| **Pruebas Unitarias**      | Módulo de pruebas de dominio    | 100% de éxito, validando lógica pura y casos límite `CB-xxx`.  |
| **Pruebas de Integración** | Adaptadores de persistencia     | Verificación de operaciones de I/O y esquemas de persistencia. |
| **Pruebas de Contrato**    | Verificador de interfaces / API | Conformidad absoluta con los esquemas de entrada y salida.     |

---

## 7. Matriz de Cobertura de Ingeniería

| Requisito Funcional / Caso Borde | Componente / Archivo Responsable | Verificación Automatizada Asociada |
| :------------------------------: | :------------------------------- | :--------------------------------- |
|            **RF-001**            | `src/domain//`                   | `tests//test_caso_exitoso`         |
|            **CB-001**            | `src/application//`              | `tests//test_condicion_limite`     |
````

---

### 6. `tasks.md`: Plantilla de Descomposición en Tareas Atómicas

````markdown
# Descomposición de Tareas Ejecutables — SPEC-XXX

_Grafo de unidades de trabajo discretas, independientes, secuenciadas y atómicas (15 a 30 minutos de duración)._

---

## 1. Referencias

- **Especificación Funcional:** `specs/SPEC-XXX/spec.md`
- **Plan Técnico:** `specs/SPEC-XXX/plan.md`

---

## 2. Indicadores de Progreso

- **Estado General:** [Pendiente / En Ejecución / Completado]
- **Métricas:** 0 de N tareas completadas.

---

## 3. Registro y Secuencia de Tareas Atómicas

### T-001:

- **Dependencias:** Ninguna (Tarea raíz).
- **Requisitos Cubiertos:** RF-001.
- **Criterio de Aceptación:** CA-001.
- **Archivos Autorizados:** `src/domain//entidad`, `tests/domain//test_entidad`.
- **Estimación:** 20 min.
- **Validación Automatizada:** ` `.
- **Evidencia de Cierre:**

```text

```

- [ ] Completada.

---

### T-002:

- **Dependencias:** T-001.
- **Requisitos Cubiertos:** RF-002, CB-001.
- **Criterio de Aceptación:** CA-002.
- **Archivos Autorizados:** `src/application//caso_uso`, `tests/application//test_caso_uso`.
- **Estimación:** 25 min.
- **Validación Automatizada:** ` `.
- **Evidencia de Cierre:**

```text

```

- [ ] Completada.

---

### T-003:

- **Dependencias:** T-002.
- **Requisitos Cubiertos:** RNF-001.
- **Criterio de Aceptación:** CA-001.
- **Archivos Autorizados:** `src/infrastructure//repositorio`, `tests/infrastructure//test_repositorio`.
- **Estimación:** 30 min.
- **Validación Automatizada:** ` `.
- **Evidencia de Cierre:**

```text

```

- [ ] Completada.

---

## 4. Prohibiciones Operativas de Ejecución

- Ninguna tarea DEBE modificar archivos fuera de su campo explícito `Archivos Autorizados`.
- Queda prohibido marcar la casilla `[x] Completada` sin transcribir la evidencia real de ejecución con resultado exitoso.
- No DEBE iniciarse una tarea si sus dependencias previas no han sido completamente cerradas y verificadas.
````

---

### 7. `validation_report.md`: Plantilla de Auditoría Final de Convergencia

```markdown
# Reporte Formal de Validación y Convergencia — SPEC-XXX

_Auditoría neutral e independiente que certifica la conformidad del software contra la especificación funcional._

---

## 1. Entorno de Auditoría

- **Sistema Operativo / Entorno:** ` `
- **Rama Evaluada:** `feat/`
- **Commit Validado:** ` `
- **Modo de Inspección:** Solo lectura sobre código de producción.

---

## 2. Matriz de Trazabilidad y Convergencia

_El único estado admitido para converger es PASADO. Cualquier fallo o discrepancia genera una brecha bloqueante._

| Requisito Funcional | Criterio de Aceptación | Prueba Ejecutada / Comando | Evidencia de Salida | Estado |
| :-----------------: | :--------------------: | :------------------------- | :------------------ | :----: |
|     **RF-001**      |         CA-001         | ` `                        | ` `                 | PASADO |
|     **RF-002**      |         CA-002         | ` `                        | ` `                 | PASADO |
|     **CB-001**      |         CA-001         | ` `                        | ` `                 | PASADO |
|     **RNF-001**     |         CA-001         | ` `                        | ` `                 | PASADO |

---

## 3. Brechas e Incumplimientos

---

## 4. Dictamen de Convergencia

_Evaluación final del auditor independiente:_

- [ ] **CONVERGIDO:** El 100% de los requisitos funcionales, casos borde y criterios de aceptación cuentan con evidencia verificable en estado PASADO, sin violaciones constitucionales ni desalineación de intención.
- [ ] **NO CONVERGIDO:** Existen requisitos pendientes, discrepancias de contrato o fallos en las suites de pruebas automatizadas.

---

## 5. Registro de Integración en Rama Base (Gate G5)

- **Modalidad de Fusión:** Fusión sin avance rápido obligatoria (`merge --no-ff`).
- **Commit de Integración:** ` `
- **Resultado de Verificación en Integración:** APROBADO (Ejecución limpia de linters, chequeo estático y suite completa de pruebas).
- **Estado de la Rama de Trabajo:** Eliminada tras la integración.

---

## 6. Registro de Liberación de Versión (Gate G6)

- **Versión Liberada:** ` `
- **Entrada en Registro de Cambios (CHANGELOG):** Documentada y vinculada a SPEC-XXX.
- **Etiqueta Anotada de Control de Versiones:** ` ` vinculada al commit de integración.
- **Estado Final en Índice Maestro:** `released`.
```
