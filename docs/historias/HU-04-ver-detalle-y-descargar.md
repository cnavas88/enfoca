# HU-04 · Ver una foto en grande y descargar el original

| Campo | Valor |
|---|---|
| Estado | Pendiente |
| Prioridad | Must |
| Estimación | 1 h |
| Change | `add-photo-library-core` |
| Capabilities | [`photos`](../../openspec/changes/add-photo-library-core/specs/photos/spec.md), [`access-control`](../../openspec/changes/add-photo-library-core/specs/access-control/spec.md) |
| Tareas | 3.3, 4.5 |
| Depende de | HU-02 |

## Historia

> **Como** usuario que busca una foto concreta, **quiero** abrirla en grande con sus datos y descargar el original, **para** revisarla con detalle o usarla fuera de Enfoca sin perder calidad.

## Criterios de aceptación

1. **Dado** una foto mía en la carpeta `Viajes` con la etiqueta `playa`, **cuando** abro su detalle, **entonces** veo la imagen, su carpeta, sus etiquetas, sus dimensiones y su fecha. _(photos / Detalle propio)_
2. **Dado** una foto mía `vacaciones 2025.jpg`, **cuando** descargo el original, **entonces** recibo el fichero idéntico byte a byte con su nombre original. _(photos / Descarga propia)_
3. **Dado** que veo mis miniaturas, **cuando** el navegador las pide, **entonces** van con cabeceras que impiden que las guarde cualquier caché compartida. _(access-control / Cabeceras de la imagen propia)_
4. **Dado** que alguien sin sesión conoce la URL de una miniatura, **cuando** la pide, **entonces** recibe `401` y ningún byte. _(access-control / Petición de imagen sin sesión)_

## Escenarios de la spec

- [ ] `photos / Detalle propio`
- [ ] `photos / Descarga propia`
- [ ] `access-control / Cabeceras de la imagen propia`
- [ ] `access-control / Petición de imagen sin sesión`

## Fuera de alcance

- Edición de imágenes, enlaces para compartir y visor de metadatos EXIF completo.

## Notas

- La ubicación GPS nunca se muestra, aunque el original la conserve en disco (riesgo aceptado en `design.md`).
