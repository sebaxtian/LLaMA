# Arquitectura Base de Software — LLaMA (Enfoque KISS)

- **Versión:** 1.0.0
- **Etapa SDD:** Etapa 1 — Línea Base Documental y Arquitectónica
- **Principio Rector:** Keep It Simple, Stupid (KISS), POO con bajo acoplamiento y alta cohesión
- **Constitución Aplicable:** [`sdd/constitution.md`](../../../sdd/constitution.md) (v1.0.0)

---

## 1. Objetivos y Atributos de Calidad Arquitectónicos

La arquitectura de **LLaMA** soporta de manera reproducible y auditable el protocolo operativo de evaluación de modelos LLM locales sobre `llama.cpp`, priorizando cinco atributos:

1. **Simplicidad estructural (KISS):** Evitar capas especulativas, frameworks innecesarios o jerarquías profundas. Se prioriza la biblioteca estándar de Python 3.15+ dentro de `.venv/`.
2. **Aislamiento total del dominio puro (`PRINCIPLE-02`):** Las reglas de negocio (modelos de parámetros, métricas, validación de invariantes y evaluación del balance velocidad vs. contexto libre) permanecen puras y libres de dependencias de I/O, subprocesos o sistema operativo.
3. **Bajo acoplamiento y alta cohesión (POO):** Cada componente encapsula una única responsabilidad y se comunica a través de contratos tipados (`typing.Protocol` o `abc.ABC`) con inyección de dependencias explícita.
4. **Portabilidad real Windows 11 Pro -> Linux (Ubuntu / Fedora):** Ningún módulo del núcleo ni caso de uso depende de separadores `\`, sufijos `.exe`, rutas absolutas ni comandos de shell concatenados.
5. **Verificabilidad determinista mediante pruebas unitarias (TDD):** Toda lógica de negocio y construcción de comandos CLI debe ser verificable de forma rápida y determinista en `tests/` mediante dobles de prueba en la frontera de I/O, sin requerir la GPU ni archivos `.gguf` reales durante las pruebas unitarias.

---

## 2. Contexto del Sistema y Restricciones de Hardware Local

El diseño contempla explícitamente las restricciones físicas de la infraestructura local objetivo:

| Restricción Física   | Valor de Referencia                                               | Implicación Arquitectónica                                                                                                                                                                                                                                                     |
| :------------------- | :---------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Equipo y CPU**     | GEEKOM Mini IT13 / Intel Core i9 (13.ª gen.)                      | Permite ajuste fino de hilos CPU (`threads`) para fases no aceleradas y gestión de procesos sin saturar el host                                                                                                                                                                |
| **Memoria RAM**      | ~32 GB                                                            | Actúa como respaldo para capas fuera de GPU, con penalización severa de rendimiento si se abusa del _offloading_                                                                                                                                                               |
| **GPU y VRAM**       | NVIDIA RTX 5060 Ti / 16 GB GDDR6 (CUDA 13.5)                      | Margen estricto de VRAM; modelos cuantizados grandes (~13–15 GiB) dejan espacio acotado para caché KV y contexto libre                                                                                                                                                         |
| **Enlace GPU**       | eGPU mediante USB4                                                | El ancho de banda USB4 penaliza transferencias frecuentes CPU <-> GPU; el modelo de evaluación debe registrar tanto _tokens/s_ como memoria libre/contexto efectivo                                                                                                            |
| **Activos externos** | `bin/` (distribuciones compiladas) y `models/` (paquetes `.gguf`) | Un paquete de modelo puede agrupar pesos principales y archivos opcionales (proyector multimodal `mmproj`, modelo _draft_ `mtp`); una distribución en `bin/` agrupa múltiples ejecutables (`llama-bench`, `llama-server`, `llama-cli`, `llama-fit-params`, `llama-gguf`, etc.) |

---

## 3. Vista de Componentes y Frontera de Aislamiento

La arquitectura separa el sistema en **tres zonas de responsabilidad bien delimitadas**, manteniendo un árbol de directorios plano y coherente con el Mapa Canónico del repositorio:

```text
+-------------------------------------------------------------------------+
|                    ZONA 1: INTERFAZ CLI Y ORQUESTACIÓN                  |
|                                                                         |
|   main.py (Menú CLI delgado)     src/models/<modelo>.py (Runners CLI)   |
|   tools/ (Utilidades transversales de diagnóstico y soporte)            |
+------------------------------------+------------------------------------+
                                     | invoca contratos y compone dependencias
                                     v
+-------------------------------------------------------------------------+
|                 ZONA 2: NÚCLEO PURO DE DOMINIO (src/core/)              |
|                 [0 % I/O · 0 % subprocess · 0 % código SO]              |
|                                                                         |
|  • Modelos de Valor Inmutables:                                         |
|    - BinaryArtifact (identidad de distribución y ejecutable lógico)     |
|    - ModelPackage (pesos principales .gguf + mmproj/mtp opcionales)     |
|    - ExecutionParams (ctx, ngl, batch, threads, kv-cache, sampling)     |
|    - PerformanceMetrics (prompt t/s, gen t/s, contexto libre, VRAM/RAM) |
|    - IterationRecord (parámetros + pruebas + métricas + estado)         |
|                                                                         |
|  • Reglas de Negocio Puras:                                             |
|    - TradeoffPolicy (pisos mínimos viables + balance t/s vs. contexto)  |
|    - CommandSpecBuilder (construcción determinista de lista argv)       |
|    - DossierComposer (ensamblado puro de tabla comparativa y cierre)    |
|                                                                         |
|  • Contratos Abstractos (typing.Protocol / abc.ABC):                    |
|    - ProcessRunnerContract  • ArtifactDiscoveryContract                 |
|    - HardwareProbeContract  • StorageContract                           |
+------------------------------------+------------------------------------+
                                     ^ implementados en la frontera I/O
                                     | (inyectados al ejecutar)
+-------------------------------------------------------------------------+
|                 ZONA 3: FRONTERA I/O Y SISTEMA OPERATIVO                |
|                                                                         |
|  • Adaptador de subprocesos llama.cpp (subprocess.run / argv sin shell) |
|  • Descubrimiento portable en disco (pathlib.Path sobre bin/ y models/) |
|  • Sondeo de telemetría local (VRAM/RAM/GPU cuando esté disponible)     |
|  • Persistencia de crudos (logs/, results/) y escritura de fichas       |
+-------------------------------------------------------------------------+
```

### Regla Innegociable de Dependencias

- Los módulos puros dentro de `src/core/` **solo** pueden importar la biblioteca estándar pura (como `dataclasses`, `typing`, `abc`, `enum`, `math`, `re`, `pathlib.PurePath`) y otros módulos puros del mismo paquete.
- Todo acceso al sistema de archivos real, ejecución de binarios en `bin/`, lectura de variables de entorno o escritura en `logs/`, `results/` y `docs/es/fichas_modelos/` ocurre **exclusivamente** detrás de contratos abstractos inyectables, formalizados en `plan.md` al iniciar cada incremento `SPEC-XXX`.
- Los scripts en `src/models/` y el menú en `main.py` actúan como **compositores delgados**: parsean argumentos CLI (`argparse`), cargan el perfil parametrizado del modelo e invocan los componentes compartidos, sin duplicar lógica de evaluación ni de cálculo de balance.

---

## 4. Mapeo del Protocolo Operativo a Componentes

Cada paso del flujo operativo estándar de evaluación se asigna a una única responsabilidad verificable:

| Paso del Protocolo Operativo                       | Responsabilidad Lógica                                                                                                             |              Tipo de Zona               | Artefacto / Salida                    |
| :------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------: | :------------------------------------ |
| **1. Seleccionar binario de `llama.cpp`**          | Descubrir distribuciones en `bin/` y resolver el ejecutable lógico según SO (`llama-bench`, `llama-server`, `llama-cli`, etc.)     |         Frontera I/O + Dominio          | `BinaryArtifact` validado             |
| **2. Seleccionar modelo LLM a evaluar**            | Identificar carpeta de paquete en `models/` y clasificar pesos principales `.gguf` y auxiliares opcionales (`mmproj`, `mtp`)       |         Frontera I/O + Dominio          | `ModelPackage` validado               |
| **3. Establecer parámetros iniciales**             | Construir y validar invariantes de configuración (`ExecutionParams`) evitando valores inválidos o incoherentes                     |              Dominio puro               | `ExecutionParams` inmutable           |
| **4. Realizar pruebas de ejecución y rendimiento** | Traducir `ExecutionParams` a lista `argv` determinista y ejecutar el binario en subproceso controlado capturando `stdout`/`stderr` |       Dominio puro + Frontera I/O       | Traza cruda en `logs/`                |
| **5. Medir resultados de ejecución y rendimiento** | Parsear métricas de rendimiento (`prompt t/s`, `gen t/s`, contexto configurado/libre, latencia) y telemetría de memoria            |       Dominio puro + Frontera I/O       | `PerformanceMetrics`                  |
| **6. Consolidar y documentar iteración**           | Registrar parámetros, pruebas ejecutadas y mediciones en un registro estructurado de la iteración                                  |              Frontera I/O               | Registro crudo en `results/`          |
| **7. Iterar ajustando parámetros**                 | Evaluar la iteración con `TradeoffPolicy` (pisos mínimos + balance `tokens/s` vs. contexto libre) y repetir ajuste hasta converger |        Dominio puro (orquestado)        | Secuencia de `IterationRecord`        |
| **8. Ficha documental y elección óptima**          | Consolidar tabla comparativa de iteraciones y emitir ficha definitiva con la configuración ganadora justificada                    |       Dominio puro + Frontera I/O       | Ficha en `docs/es/fichas_modelos/`    |
| **9. Script Python parametrizado vía CLI**         | Exponer la configuración óptima de cada modelo como script POO parametrizable por CLI e invocable desde `main.py`                  | Interfaz CLI (`src/models/`, `main.py`) | Ejecución reproducible de `llama.cpp` |

---

## 5. Modelo Conceptual de Balance (`tokens/s` vs. Contexto Libre)

Para eliminar ambigüedad subjetiva (prohibida por SDD) en el criterio de decisión de la iteración, la arquitectura establece un modelo en **dos filtros deterministas** que se concretará con requisitos EARS y umbrales cuantificables en la especificación correspondiente:

1. **Filtro de Viabilidad (Pisos Mínimos Duros):**
   - Una configuración se clasifica como **no viable** y se descarta automáticamente si:
     - La velocidad de generación (`gen_tps`) cae por debajo de un piso mínimo definido (`min_gen_tps`), **o**
     - El tamaño de contexto libre disponible (`free_context_tokens`) cae por debajo de un piso mínimo definido (`min_free_context`), **o**
     - La ejecución falla (código de salida distinto de `0`, _out-of-memory_ VRAM/RAM o truncamiento inesperado).
2. **Filtro de Selección (Balance Conjunto):**
   - Entre las configuraciones que superan ambos pisos mínimos, se comparan explícitamente ambos ejes (normalización ponderada y/o frontera no dominada de Pareto) dejando constancia numérica de por qué la configuración ganadora supera al resto en la tabla consolidada de la ficha documental.

---

## 6. Diseño para Portabilidad Windows 11 Pro -> Linux (Ubuntu / Fedora)

Para garantizar que el despliegue futuro en Linux no exija reescribir lógica de dominio ni pruebas:

- **Resolución de rutas:** Uso exclusivo de `pathlib.Path` (y `PurePath` en dominio puro). Prohibida la concatenación de cadenas con `\` o `/`.
- **Resolución de binarios ejecutables:** Los perfiles referencian nombres lógicos (por ejemplo, `llama-bench` o `llama-server`); el adaptador de plataforma añade `.exe` únicamente cuando el SO activo es Windows y verifica permisos de ejecución en sistemas POSIX.
- **Invocación segura de procesos:** Uso estricto de listas `argv` (`subprocess.run([...], shell=False)`). Queda prohibido `shell=True`, scripts `.bat` embebidos o comandos PowerShell dentro de `src/`.
- **Codificación y finales de línea:** Lectura/escritura UTF-8 explícita (`encoding="utf-8"`) en todos los archivos de texto, logs y fichas Markdown; scripts de control en `hooks/` forzados a `LF` mediante `.gitattributes`.
- **Variables de entorno y secretos:** Consumo exclusivo desde variables de entorno (plantilla en `example.env`, valores reales en `.env` excluido de Git).

---

## 7. Estrategia de Pruebas Unitarias (Alcance Inicial TDD)

Conforme a la Constitución (`PRINCIPLE-03`) y al alcance inicial congelado en el Paso 1:

- **Ámbito exclusivo inicial:** Pruebas unitarias en `tests/core/` y `tests/models/` ejecutadas con `python -m pytest -v --strict-markers` dentro de `.venv/`.
- **Pruebas del núcleo (`tests/core/`):** Verifican invariantes de `ExecutionParams`, clasificación de `ModelPackage`, parseo determinista de salidas de `llama.cpp`, construcción de listas `argv`, reglas de `TradeoffPolicy` (incluidos casos borde de rechazo por baja velocidad o bajo contexto libre) y renderizado puro de tablas comparativas.
- **Pruebas de ejecutores (`tests/models/`):** Verifican el parseo de argumentos CLI (`argparse`), sobrescritura de parámetros por defecto e invocación correcta a los contratos mediante dobles de prueba (_fakes_ / _stubs_ en memoria), garantizando ejecución instantánea sin depender de binarios reales en `bin/` ni pesos `.gguf` en `models/`.
- **Verificación complementaria obligatoria:** Cada ciclo TDD (Rojo -> Verde -> Refactor) debe cerrar con `pytest`, `ruff check` y `mypy --strict` finalizando con código de salida `0`.

---

## 8. Convenciones de Evolución Arquitectónica

- Toda decisión estructural nueva o cambio sobre una decisión existente DEBE registrarse como un nuevo `ADR-XXX` en [`ADRS.md`](./ADRS.md) antes de reflejarse en `plan.md`.
- La introducción de cualquier dependencia externa en `pyproject.toml` requiere justificación previa en un ADR que demuestre por qué la biblioteca estándar de Python 3.15+ resulta insuficiente bajo KISS.
