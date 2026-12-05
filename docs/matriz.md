# Matriz de comparación

Modelo registrado en Azure ML: `sentimiento-grupo-1` (cómputo: `cpu-taller`, `Standard_DS2_v2`, conjunto: `data/eval/eval.csv`).

| Versión | Modelo | Revisión | F1 macro | Recall negative | Recall neutral | Recall positive | Peor subgrupo (caída vs v1) | Latencia p95 (ms) | Puerta | Razón si falla |
|---|---|---|---:|---:|---:|---:|---|---:|---|---|
| 1 *(baseline)* | `lxyuan/distilbert-base-multilingual-cased-sentiments-student` | `cf991100d706c13c0a080c097134c05b7f436c45` | 0.357 | 0.000 | 0.500 | 0.667 | Referencia (`corto`/`ironia`/`jerga`: 0.000) | 139.0 | No aprueba | F1 macro < 0.70 (0.357); Recall `negative` < 0.50 (0.000) |
| 2 | `cardiffnlp/twitter-xlm-roberta-base-sentiment` | `f2f1202b1bdeb07342385c3f807f9c07cd8f5cf8` | 0.694 | 0.500 | 0.500 | 1.000 | Ninguna regresión (`corto`/`ironia`: 0.000, Δ 0.000) | 397.9 | No aprueba | F1 macro < 0.70 (0.694); Latencia p95 > 300 ms (397.9 ms) |
| 3 *(control inglés)* | `cardiffnlp/twitter-roberta-base-sentiment-latest` | `3216a57f2a0d9c45a2e6c20157c20c49fb4bf9c7` | 0.148 | 0.000 | 1.000 | 0.000 | `estandar` y `mayusculas` (-0.333) | 259.9 | No aprueba | F1 macro < 0.70 (0.148); Recall `negative` y `positive` < 0.50 (0.000); regresión de 0.333 en `estandar` y `mayusculas` |

## Observación sobre la matriz de confusión (error más frecuente)

- **En el mejor candidato (v2, `twitter-xlm-roberta-base-sentiment`):** logra 100% de recall en `positive` (3/3), pero falla en 1 de 2 ejemplos `negative` y 1 de 2 ejemplos `neutral`. El error más claro aparece en el subgrupo **`ironia`** (`"Claro, porque perder dos horas fue fantástico."`, F1 = 0.000), donde las palabras superficialmente positivas (*"Claro"*, *"fantástico"*) inducen una confusión hacia `positive`/`neutral`, y en **`corto`** (`"La clase estuvo bien."`, etiquetado `neutral` según `LABELING.md`, F1 = 0.000), donde la palabra *"bien"* se confunde con `positive`.
- **En la versión base (v1):** tiene **0% de recall en `negative`** (falla en los 2 comentarios negativos, tanto estándar como ironía) y también falla en `jerga` (`"chévere"`).
- **En el modelo de control en inglés (v3):** colapsa todas las predicciones en español hacia `neutral` (`recall neutral = 1.000`, `negative = 0.000`, `positive = 0.000`), evidenciando la falla esperada fuera de idioma.
