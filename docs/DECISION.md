# Decisión de despliegue

## Modelo elegido

- **Decisión de puerta (`gate()`):** **No desplegar todavía a producción** (ninguna versión superó todos los umbrales de `evals/evals.yml`, y no se modifica `gate()` para forzar una aprobación).
- **Mejor candidato seleccionado para iterar:** `cardiffnlp/twitter-xlm-roberta-base-sentiment`
- **Nombre y versión en Azure ML:** `sentimiento-grupo-1` — versión `2`
- **Revisión inmutable:** `f2f1202b1bdeb07342385c3f807f9c07cd8f5cf8`

## Evidencia

Resultados medidos en `cpu-taller` (`Standard_DS2_v2`) sobre `data/eval/eval.csv` (`frosty_turnip_cbk2mmd4df` vs `careful_dress_mvx77sfz2m` y `ashy_carrot_yswyx1jc0x`):

- **F1 macro:** `0.694` en v2 (a 0.006 del umbral `0.70`), frente a `0.357` en v1 (+0.337) y `0.148` en v3 (control en inglés).
- **Recall por clase (v2):** `negative = 0.500`, `neutral = 0.500`, `positive = 1.000`. Es el **único modelo** que cumple `>= 0.50` en las tres clases (v1 obtiene `0.000` en `negative`; v3 obtiene `0.000` en `negative` y `positive`).
- **Peor subgrupo (v2 vs v1):** sin regresiones en ningún subgrupo (`estandar` sube de `0.333` a `0.667`, `jerga` sube de `0.000` a `0.333`, `mayusculas` y `mixto` se mantienen en `0.333`). Los subgrupos con F1 = `0.000` siguen siendo `ironia` y `corto`.
- **Latencia p95:** `397.9 ms` en v2 (supera el límite de `300 ms`), frente a `139.0 ms` en v1 y `259.9 ms` en v3.

## Trade-off aceptado

Elegir la versión `2` como candidato principal acepta un **aumento significativo de latencia** (`397.9 ms` vs `139.0 ms` de v1, ~2.86× más lento en CPU) a cambio de una **mejora sustancial en calidad real en español**: duplica el F1 macro (`0.357` → `0.694`), elimina el fallo total en comentarios negativos (`recall negative` `0.000` → `0.500`) y reconoce mejor jerga local (`"chévere"`). Sin embargo, el despliegue automático permanece bloqueado hasta optimizar la latencia (p. ej. exportación/cuantización ONNX o ajuste justificado del cómputo) y validar en el conjunto oculto.

## Riesgo abierto

1. **Tamaño reducido del conjunto visible (7 filas):** con 1 o 2 ejemplos por subgrupo, una sola predicción errónea (como `"La clase estuvo bien."` en `corto` o la frase irónica en `ironia`) mueve drásticamente el F1 macro; es indispensable validar con el conjunto de evaluación oculto del taller.
2. **Falla persistente en ironía y comentarios cortos (`F1 = 0.000`):** el modelo confunde sarcasmo con sentimiento positivo por palabras clave superficiales (*"fantástico"*). Se monitoreará agregando ejemplos etiquetados de ironía/jerga estudiantil y revisando periódicamente la matriz de confusión.
3. **Presupuesto de latencia excedido (`397.9 ms > 300 ms`):** desplegar sin optimizar degradaría tiempos de respuesta bajo carga; se debe medir latencia p95 en pruebas de carga antes de cualquier pase a producción.
