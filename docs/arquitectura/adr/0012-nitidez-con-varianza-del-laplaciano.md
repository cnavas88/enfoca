# ADR-0012 · Nitidez con varianza del Laplaciano en Go puro

- **Estado:** Aceptada
- **Fecha:** 2026-11-29
- **Relacionado:** spec `blur-detection`, [`design.md` de blur](../../../openspec/changes/add-blur-detection/design.md), [HU-08](../../historias/HU-08-detectar-fotos-borrosas.md), [HU-09](../../historias/HU-09-mejor-foto-de-rafaga.md)

## Contexto

El change deseable 1 marca las fotos borrosas y permite ordenar por nitidez para elegir la mejor de una ráfaga. El presupuesto es de 1,5 h y la imagen ya se decodifica en la subida.

## Decisión

- La puntuación es la **varianza del Laplaciano**: redimensionar a 512 px de lado largo, escala de grises, convolución 3×3 y varianza. Unas 40 líneas sobre la librería estándar `image`, en `adapters/imaging`, expuestas por el port `ImageProcessor`.
- Se calcula **en la subida** y se guarda `blur_score`. `isBlurry = blur_score < BLUR_THRESHOLD` (100 por defecto) se calcula en la consulta y **no se guarda**.
- **Fallo silencioso:** si el cálculo falla, la foto se guarda con `blur_score = NULL`; nunca bloquea una subida.

## Alternativas consideradas

- **OpenCV (gocv)**: más métodos, pero CGO, imagen Docker pesada y builds más complejos.
- **Modelo de IA**: más preciso con desenfoque intencionado, pero coste, latencia y envío de fotos a terceros sin consentimiento.
- **Guardar `is_blurry`**: dato derivado de la configuración; cambiar el umbral dejaría la BD inconsistente.

## Consecuencias

- **Positivas:** sin dependencias nativas; determinista y barato; umbral ajustable sin migrar datos.
- **Negativas:** falsos positivos (cielos, niebla, bokeh) y falsos negativos con mucho ruido. Mitigado porque nunca se borra nada automáticamente.
- **Cómo se verifica:** tests unitarios con imágenes nítidas y desenfocadas generadas en el test; escenarios de `blur-detection`.
