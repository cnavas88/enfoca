# HU-02 · Subir mis fotos y verlas en una galería

| Campo | Valor |
|---|---|
| Estado | Pendiente |
| Prioridad | Must |
| Estimación | 5,5 h (subida 1,75 h, galería y entrega de imágenes 1,5 h, frontend 2,25 h) |
| Change | `add-photo-library-core` |
| Capabilities | [`photos`](../../openspec/changes/add-photo-library-core/specs/photos/spec.md), [`access-control`](../../openspec/changes/add-photo-library-core/specs/access-control/spec.md) |
| Tareas | 3.1, 3.2, 3.3, 4.3, 4.4 |
| Depende de | HU-01 |

## Historia

> **Como** fotógrafo aficionado que vuelve de una salida, **quiero** subir de golpe las fotos de la tarjeta arrastrándolas al navegador y verlas ordenadas por fecha, **para** tenerlas todas en un solo sitio sin pasar una a una.

## Criterios de aceptación

1. **Dado** que tengo sesión, **cuando** arrastro 3 JPEG válidos, **entonces** veo el progreso y las 3 aparecen en mi galería con su miniatura. _(photos / Subida de tres fotos válidas)_
2. **Dado** que entre los ficheros hay uno que no es una imagen o pesa más de 15 MB, **cuando** los subo, **entonces** se guardan las válidas y de cada rechazo veo el motivo. _(photos / Éxito parcial; Rechazo visible; Fichero demasiado grande)_
3. **Dado** un fichero con extensión `.png` que en realidad es HTML, **cuando** lo subo, **entonces** se rechaza por su contenido real. _(photos / Extensión engañosa)_
4. **Dado** una foto con GPS en el EXIF, **cuando** la subo, **entonces** se guarda su fecha de captura y la ubicación no aparece en ningún sitio. _(photos / Foto con ubicación GPS)_
5. **Dado** que tengo 120 fotos, **cuando** recorro la galería, **entonces** se cargan de 50 en 50 de la más reciente a la más antigua. _(photos / Primera página)_
6. **Dado** que otro usuario conoce el ID de una de mis fotos, **cuando** pide su detalle, su miniatura o su original, **entonces** recibe `404` y ningún byte de la imagen. _(access-control / Ver la foto de otro usuario; Descargar el original de otro usuario)_

## Escenarios de la spec

- [ ] `photos / Subida de tres fotos válidas`
- [ ] `photos / Éxito parcial`
- [ ] `photos / Más de 20 ficheros`
- [ ] `photos / Extensión engañosa`
- [ ] `photos / Bomba de descompresión`
- [ ] `photos / Fichero demasiado grande`
- [ ] `photos / Foto con ubicación GPS`
- [ ] `photos / Foto sin EXIF`
- [ ] `photos / Primera página`
- [ ] `photos / Usuario sin fotos`
- [ ] `photos / Rechazo visible`
- [ ] `access-control / Ver la foto de otro usuario`
- [ ] `access-control / Descargar el original de otro usuario`

## Fuera de alcance

- Vídeo, RAW y HEIC; edición de imágenes; detección de duplicados.

## Notas

- Es una de las 3 historias que aparecen en el README (sección 5). Si cambia, se actualizan los dos sitios.
- Ticket de frontend asociado (galería): README, sección 6, Ticket 2.
