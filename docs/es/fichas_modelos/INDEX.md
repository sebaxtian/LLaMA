# Índice Maestro de Fichas de Modelos LLM Evaluados

Registro consolidado de los modelos LLM evaluados localmente en `LLaMA`. Cada entrada enlaza a su ficha documental individual con el historial de iteraciones, pruebas ejecutadas, tabla comparativa interna y justificación de la configuración ganadora.

---

## 1. Registro Consolidado de Modelos

| ID  | Modelo LLM (Paquete GGUF)               | Cuantización | Binario `llama.cpp` | Contexto Configurado / Libre | Velocidad Generación (`t/s`) | Velocidad Prompt (`t/s`) | Estado | Ficha Documental |
| :-: | :-------------------------------------- | :----------: | :------------------ | :--------------------------: | :--------------------------: | :----------------------: | :----: | :--------------- |
|  —  | _Sin modelos evaluados registrados aún_ |      —       | —                   |              —               |              —               |            —             |   —    | —                |

---

## 2. Convenciones de Registro y Cierre

- **Identificador de archivo:** Cada ficha individual se guarda en `docs/es/fichas_modelos/<slug-del-modelo>.md` (en español).
- **Criterio de balance obligatorio:** Ninguna configuración puede registrarse como ganadora si maximiza `tokens/s` sacrificando el contexto libre a niveles no viables, ni si maximiza el contexto libre colapsando la velocidad de generación.
- **Trazabilidad mínima por ficha:**
  1. Ficha técnica del modelo (pesos `.gguf` principales y auxiliares como `mmproj` o `mtp`), binario exacto de `llama.cpp` y entorno de hardware/SO.
  2. Registro de cada iteración: parámetros aplicados, pruebas ejecutadas y métricas medidas (rendimiento y uso de VRAM/RAM).
  3. Tabla comparativa consolidada de todas las iteraciones.
  4. Cierre de resultados con la selección justificada de la configuración óptima y referencia al script CLI parametrizado en `src/models/`.
- **Estados permitidos:** `En evaluación` | `Evaluado` | `Descartado` | `Sustituido`.
