## Why

En cualquier biblioteca de fotos personal hay un porcentaje alto de fotos movidas o desenfocadas que nadie quiere conservar, pero localizarlas una a una entre cientos es tan pesado que no se hace. Enfoca puede detectarlas automáticamente al subirlas y agruparlas en un filtro "Borrosas" para revisarlas y borrarlas en bloque.

Es la **funcionalidad deseable 1** del TFM y depende de `add-photo-library-core`.

## What Changes

- Al subir una foto, el backend calcula una **puntuación de nitidez** (varianza del Laplaciano) y marca la foto como borrosa si queda por debajo de un umbral configurable.
- La galería admite el filtro **`blurry=true`**, combinable con los filtros existentes; la foto expone `blurScore` e `isBlurry`.
- El frontend añade la entrada **"Borrosas"** en la barra lateral, un distintivo en las miniaturas borrosas y la acción "Seleccionar todas y borrar" reutilizando el borrado en bloque existente.
- **Elegir la mejor de una ráfaga**: la galería se puede ordenar por nitidez (`sort=sharpness`), dentro de una carpeta o con cualquier filtro. Un fotógrafo de fauna que sube una ráfaga de 30 fotos ve primero las más nítidas, se queda con ellas y borra el resto en bloque.
- Un comando **`enfoca backfill-blur`** calcula la puntuación de las fotos subidas antes de activar la funcionalidad.

## Capabilities

### New Capabilities

- `blur-detection`: cálculo de nitidez al subir, marcado de fotos borrosas, filtro y orden por nitidez en la galería, y backfill.

### Modified Capabilities

_Ninguna: la capability añade su propio requisito de filtro en lugar de modificar `photos`._

## Non-goals

- Usar IA o servicios externos para detectar el desenfoque: el cálculo es local, determinista, gratuito y sin red.
- Distinguir desenfoque artístico (bokeh, retratos con fondo desenfocado) de desenfoque accidental: el usuario decide al revisar.
- Agrupar automáticamente las fotos de una ráfaga: el usuario las agrupa subiéndolas a una carpeta o filtrando por etiqueta.
- Detección de fotos duplicadas, sobreexpuestas o con ojos cerrados.
- Borrado automático: nunca se borra nada sin acción explícita del usuario.

## Impact

- **Estimación: 2 h.** Con el core (25 h) suma 27 h.
- Una columna nueva en `photos` (`blur_score`) y un índice. `isBlurry` se calcula al consultar con el umbral vigente.
- Coste de CPU por subida: análisis sobre una copia de 512 px en grises, del orden de milisegundos.
