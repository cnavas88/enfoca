# HU-09 · Elegir la mejor foto de una ráfaga

| Campo | Valor |
|---|---|
| Estado | Pendiente |
| Prioridad | Should (deseable 1) |
| Estimación | 0,5 h |
| Change | `add-blur-detection` |
| Capabilities | [`blur-detection`](../../openspec/changes/add-blur-detection/specs/blur-detection/spec.md) |
| Tareas | 2.3, 3.2 (del change) |
| Depende de | HU-08, HU-03 |

## Historia

> **Como** fotógrafo de fauna que hace ráfagas de 30 fotos del mismo momento, **quiero** ordenar una ráfaga de la foto más nítida a la menos, **para** quedarme con las primeras y borrar el resto en bloque en segundos.

## Criterios de aceptación

1. **Dado** una carpeta `Martín pescador` con 30 fotos de una ráfaga, **cuando** elijo «Ordenar por nitidez», **entonces** las veo de la más nítida a la menos, con la puntuación en cada miniatura. _(blur-detection / Ráfaga ordenada por nitidez)_
2. **Dado** una petición con un orden que no existe, **cuando** llega al servidor, **entonces** se rechaza con un error de validación. _(blur-detection / Valor de orden no válido)_

## Escenarios de la spec

- [ ] `blur-detection / Ráfaga ordenada por nitidez`
- [ ] `blur-detection / Valor de orden no válido`

## Fuera de alcance

- Agrupar ráfagas automáticamente: la ráfaga se agrupa con una carpeta o una etiqueta.
