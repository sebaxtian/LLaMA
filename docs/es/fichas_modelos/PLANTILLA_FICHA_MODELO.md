# Ficha Documental de Evaluación: `<Nombre del Modelo LLM>`

- **ID de Modelo:** `MOD-XXX`
- **Estado:** `En evaluación` _(Valores permitidos: `En evaluación` | `Evaluado` | `Descartado` | `Sustituido`)_
- **Fecha de Inicio:** `YYYY-MM-DD`
- **Fecha de Cierre:** `Pendiente` _(o `YYYY-MM-DD`)_
- **Responsable:** `<Propietario / Evaluador>`
- **Script CLI Asociado:** `src/models/<slug_modelo>.py` _(una vez implementado tras Gate G1/G2)_

---

## 1. Identificación del Modelo y Binario Evaluado

### 1.1 Paquete de Modelo (`.gguf` en `models/`)

| Componente                                | Archivo `.gguf`               |       Tamaño       | Cuantización / Precisión | Uso en Evaluación |
| :---------------------------------------- | :---------------------------- | :----------------: | :----------------------: | :---------------: |
| **Pesos principales**                     | `<archivo-principal.gguf>`    |    `<X,XX GiB>`    |    `<ej. UD-Q4_K_XL>`    |    Obligatorio    |
| **Proyector multimodal (`mmproj`)**       | `<archivo-mmproj.gguf o N/A>` | `<X,XX GiB o N/A>` |    `<ej. BF16 o N/A>`    |     Opcional      |
| **Modelo _draft_ (`mtp` / especulativo)** | `<archivo-mtp.gguf o N/A>`    | `<X,XX GiB o N/A>` |    `<ej. Q4_0 o N/A>`    |     Opcional      |
| **Total del paquete**                     | —                             |    `<X,XX GiB>`    |            —             |         —         |

### 1.2 Binario `llama.cpp` y Entorno de Ejecución

| Campo                            | Valor Registrado                                                                                             |
| :------------------------------- | :----------------------------------------------------------------------------------------------------------- |
| **Distribución en `bin/`**       | `<ej. llama-master-bin-win-rtx5060ti-cuda-13.5-x64>`                                                         |
| **Ejecutable(s) usado(s)**       | `<ej. llama-bench / llama-server / llama-cli>`                                                               |
| **Sistema Operativo**            | `<ej. Windows 11 Pro / Ubuntu / Fedora>`                                                                     |
| **Hardware de referencia**       | `GEEKOM Mini IT13 · Intel Core i9 (13.ª gen.) · 32 GB RAM · RTX 5060 Ti 16 GB GDDR6 (eGPU USB4) · CUDA 13.5` |
| **Versión Driver NVIDIA / CUDA** | `<ej. Driver XXX.XX / CUDA 13.5>`                                                                            |

---

## 2. Criterios de Balance Aplicados en Esta Evaluación

Umbrales mínimos de viabilidad definidos para descartar configuraciones extremas (velocidad mínima aceptable y contexto libre mínimo aceptable):

| Criterio                                       |         Umbral Mínimo / Regla          | Justificación                                      |
| :--------------------------------------------- | :------------------------------------: | :------------------------------------------------- |
| **Velocidad mínima de generación (`gen t/s`)** |           `<ej. >= X.X t/s>`           | Garantizar fluidez interactiva en uso local        |
| **Contexto libre mínimo (`tokens`)**           |        `<ej. >= XXXXX tokens>`         | Garantizar ventana útil sin degradar tareas reales |
| **Estabilidad de ejecución**                   | `exit code 0`, sin OOM ni truncamiento | Requisito indispensable de fiabilidad              |

---

## 3. Registro Detallado de Iteraciones

_Duplicar la subsección `3.X` por cada iteración ejecutada del protocolo operativo._

### 3.1 Iteración `IT-01` — Línea Base Inicial

- **Hipótesis / Objetivo del ajuste:** `<describir configuración inicial o ajuste respecto a la iteración previa>`
- **Parámetros establecidos:**
  - Contexto (`-c` / `n_ctx`): `<valor>`
  - Capas GPU (`-ngl` / `n_gpu_layers`): `<valor>`
  - Lote (`-b` / `n_batch`, `-ub` / `n_ubatch`): `<valores>`
  - Hilos CPU (`-t` / `threads`): `<valor>`
  - Caché KV (`-ctk`, `-ctv`) y Flash Attention (`-fa`): `<valores>`
  - Otros parámetros relevantes: `<valores o Ninguno>`
- **Pruebas ejecutadas:**
  1. `<Prueba 1: ej. benchmark de prompt y generación con llama-bench>`
  2. `<Prueba 2: ej. carga y medición de contexto libre real y consumo VRAM/RAM>`
- **Resultados medidos:**
  - Velocidad de procesamiento de prompt: `<XX.XX t/s>`
  - Velocidad de generación de tokens: `<XX.XX t/s>`
  - Contexto configurado / Contexto libre efectivo: `<XXXXX / XXXXX tokens>`
  - Uso pico VRAM / RAM: `<XX.XX GiB / XX.XX GiB>`
  - Artefactos locales (no versionados): `logs/<archivo.log>`, `results/<archivo.json>`
- **Evaluación de balance:** `<Viable | No viable (motivo exacto)>`

---

## 4. Tabla Consolidada Comparativa de Iteraciones

| Iteración | `-c` (`n_ctx`) | `-ngl` | KV Cache / FA | Prompt (`t/s`) | Generación (`t/s`) | Contexto Libre (`tokens`) | VRAM Pico (`GiB`) | Estado Balance | Observación Clave    |
| :-------: | :------------: | :----: | :-----------: | :------------: | :----------------: | :-----------------------: | :---------------: | :------------: | :------------------- |
|  `IT-01`  |      `—`       |  `—`   |      `—`      |      `—`       |        `—`         |            `—`            |        `—`        |      `—`       | `Línea base inicial` |

---

## 5. Cierre de Resultados y Selección de Configuración Óptima

- **Iteración ganadora:** `<IT-XX>`
- **Justificación técnica del balance elegido:**
  - `<Explicar con datos medidos por qué esta configuración ofrece el mejor equilibrio entre tokens/s y contexto libre frente al resto de iteraciones, y por qué se descartaron las alternativas más rápidas con menor contexto o con mayor contexto pero menor velocidad.>`

### Configuración Final Aprobada

| Parámetro                         | Valor Definitivo    |
| :-------------------------------- | :------------------ |
| **Binario `llama.cpp`**           | `<ejecutable>`      |
| **Contexto (`n_ctx`)**            | `<valor>`           |
| **Capas en GPU (`n_gpu_layers`)** | `<valor>`           |
| **Batch / UBatch**                | `<valor>`           |
| **Hilos (`threads`)**             | `<valor>`           |
| **Caché KV / Flash Attention**    | `<valor>`           |
| **Parámetros adicionales**        | `<valor o Ninguno>` |

### Invocación CLI Parametrizada de Referencia

```bash
python -m src.models.<slug_modelo> --help
```

_(Actualizar con el comando definitivo una vez el script POO parametrizado del modelo supere Gate G4 y quede integrado en `main.py`, y reflejar la fila resumen en [`docs/es/fichas_modelos/INDEX.md`](./INDEX.md).)_
