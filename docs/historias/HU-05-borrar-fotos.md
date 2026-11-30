# HU-05 · Borrar las fotos que no quiero conservar

| Campo | Valor |
|---|---|
| Estado | Pendiente |
| Prioridad | Must |
| Estimación | 1 h |
| Change | `add-photo-library-core` |
| Capabilities | [`photos`](../../openspec/changes/add-photo-library-core/specs/photos/spec.md), [`access-control`](../../openspec/changes/add-photo-library-core/specs/access-control/spec.md) |
| Tareas | 3.4, 4.5 |
| Depende de | HU-02 |

## Historia

> **Como** usuario con fotos repetidas o fallidas, **quiero** borrar una foto o muchas a la vez, **para** quedarme solo con las que valen la pena y no ocupar espacio.

## Criterios de aceptación

1. **Dado** una foto mía, **cuando** la borro y confirmo, **entonces** desaparece de la galería, su detalle responde «No encontrado» y sus ficheros se eliminan del disco. _(photos / Borrado individual)_
2. **Dado** que selecciono 10 fotos, **cuando** las borro en bloque, **entonces** desaparecen las 10 con sus ficheros. _(photos / Borrado en bloque válido)_
3. **Dado** que una petición de borrado en bloque incluye la foto de otro usuario, **cuando** llega al servidor, **entonces** no se borra ninguna de la lista. _(access-control / Borrado en bloque con una foto ajena infiltrada)_

## Escenarios de la spec

- [ ] `photos / Borrado individual`
- [ ] `photos / Borrado en bloque válido`
- [ ] `access-control / Borrado en bloque con una foto ajena infiltrada`

## Fuera de alcance

- Papelera o recuperación de fotos borradas: el borrado es definitivo y la interfaz lo avisa al confirmar.

## Notas

- El borrado en bloque admite hasta 100 fotos por petición.
