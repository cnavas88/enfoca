# HU-08 · Detectar y limpiar las fotos borrosas

| Campo | Valor |
|---|---|
| Estado | Pendiente |
| Prioridad | Should (deseable 1) |
| Estimación | 1 h |
| Change | `add-blur-detection` |
| Capabilities | [`blur-detection`](../../openspec/changes/add-blur-detection/specs/blur-detection/spec.md) |
| Tareas | 1.1, 2.1, 2.2, 3.1 (del change) |
| Depende de | HU-02, HU-05 |

## Historia

> **Como** fotógrafo que dispara muchas fotos, **quiero** que Enfoca me marque solas las fotos movidas o desenfocadas, **para** revisarlas juntas y borrarlas de una vez sin buscarlas una a una.

## Criterios de aceptación

1. **Dado** que subo una foto enfocada y otra muy desenfocada, **cuando** terminan de subirse, **entonces** solo la segunda aparece marcada como borrosa. _(blur-detection / Foto nítida; Foto movida)_
2. **Dado** que el análisis de nitidez falla, **cuando** subo la foto, **entonces** se guarda igualmente sin marca. _(blur-detection / El análisis no bloquea la subida)_
3. **Dado** que se cambia el umbral de nitidez, **cuando** reinicia el servidor, **entonces** las marcas se recalculan solas sin procesar de nuevo las fotos. _(blur-detection / Cambio de umbral sin recálculo)_
4. **Dado** una foto borrosa, **cuando** abro su detalle, **entonces** veo su puntuación y la marca. _(blur-detection / Detalle de una foto borrosa)_
5. **Dado** que tengo 12 fotos borrosas de 100, **cuando** abro «Borrosas (12)», **entonces** veo exactamente esas 12 y ninguna de otros usuarios. _(blur-detection / Filtro de borrosas; Solo las propias)_
6. **Dado** la vista de borrosas, **cuando** pulso «Seleccionar todas», desmarco 2 y confirmo, **entonces** se borran las demás y esas 2 se conservan. _(blur-detection / Limpieza en bloque)_

## Escenarios de la spec

- [ ] `blur-detection / Foto nítida`
- [ ] `blur-detection / Foto movida`
- [ ] `blur-detection / El análisis no bloquea la subida`
- [ ] `blur-detection / Cambio de umbral sin recálculo`
- [ ] `blur-detection / Detalle de una foto borrosa`
- [ ] `blur-detection / Filtro de borrosas`
- [ ] `blur-detection / Solo las propias`
- [ ] `blur-detection / Limpieza en bloque`

## Fuera de alcance

- Borrado automático: nunca se borra nada sin acción del usuario.
- Distinguir el desenfoque artístico (bokeh) del accidental.
