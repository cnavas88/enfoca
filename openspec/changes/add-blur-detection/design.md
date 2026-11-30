## Context

`add-photo-library-core` ya decodifica cada imagen al subirla para generar la miniatura. Aprovechamos esa imagen decodificada para calcular la nitidez sin leer el fichero otra vez.

## Goals / Non-Goals

**Goals**: detección local, rápida (< 50 ms por foto), sin dependencias nativas (sin OpenCV ni CGO) y explicable en la memoria del TFM.

**Non-Goals**: precisión de un modelo de visión entrenado; el objetivo es filtrar candidatas, no decidir por el usuario.

## Decisions

### Varianza del Laplaciano

1. Redimensionar la imagen a 512 px de lado largo (con `imaging`) para que el resultado no dependa de la resolución y el cálculo sea barato.
2. Convertir a escala de grises.
3. Convolucionar con el kernel Laplaciano 3×3 `[[0,1,0],[1,-4,1],[0,1,0]]`.
4. La puntuación es la varianza de la respuesta. Bordes nítidos dan valores altos; una imagen borrosa tiene pocos bordes y la varianza es baja.

Se implementa en el adaptador de imágenes (`internal/adapters/imaging`, que ya decodifica la foto en la subida) con la librería estándar `image`, unas 40 líneas. El caso de uso de subida lo usa a través del port `ImageProcessor`.

### Umbral configurable

`BLUR_THRESHOLD`, por defecto **100** (valor habitual en la literatura para imágenes normalizadas a este tamaño). `isBlurry = blur_score < threshold` se calcula en la consulta y **no se guarda**. Guardarlo sería un dato derivado de la configuración: si alguien cambiara el umbral sin recalcular, la BD quedaría inconsistente en silencio. El filtro `blurry=true` es solo un `AND blur_score < ?` añadido a la consulta normal de la galería: mismo orden por fecha, mismo índice y mismo cursor. No necesita índice propio, porque las fotos de un usuario a la escala del TFM se filtran en milisegundos.

### Orden por nitidez

`sort=sharpness` ordena por `blur_score DESC, id DESC` con el mismo cursor opaco de la galería (que pasa a codificar `blur_score` en lugar de `sort_at`). Las fotos con `blur_score` nulo van al final. Es la herramienta para elegir la mejor de una ráfaga sin agrupar ráfagas automáticamente: el usuario filtra la ráfaga (carpeta o etiqueta) y ordena.

### Fallo silencioso

Si el cálculo falla (no debería, la imagen ya se decodificó), la foto se guarda igualmente con `blur_score = NULL` (y por tanto `isBlurry: false`): la detección nunca bloquea una subida.

## Modelo de datos

Sigue las convenciones del modelo de datos de `add-photo-library-core`. No hay tablas nuevas.

| Tabla | Cambio |
|---|---|
| `photos` | `blur_score DOUBLE NULL`: varianza del Laplaciano, más alto = más nítida. Es una medida estadística, por eso `DOUBLE`. `CHECK (blur_score IS NULL OR blur_score >= 0)`. |
| índice | `idx_photos_owner_blur_score (owner_id, blur_score, id)`: sirve al orden por nitidez. |

No hay columna `is_blurry`: es un dato derivado del umbral (ver "Umbral configurable").

```sql
-- 0002_blur.up.sql
ALTER TABLE photos
  ADD COLUMN blur_score DOUBLE NULL AFTER taken_at,
  ADD CONSTRAINT chk_photos_blur_score CHECK (blur_score IS NULL OR blur_score >= 0),
  ADD KEY idx_photos_owner_blur_score (owner_id, blur_score, id);

-- 0002_blur.down.sql
ALTER TABLE photos
  DROP KEY idx_photos_owner_blur_score,
  DROP CHECK chk_photos_blur_score,
  DROP COLUMN blur_score;
```

Reversible sin pérdida para el resto de datos.

## Risks / Trade-offs

- **Falsos positivos** en fotos con poco detalle (cielo, niebla, paredes lisas) o con fondo desenfocado intencionado → mitigado porque nunca se borra nada automáticamente y el umbral es ajustable.
- **Falsos negativos** en fotos con ruido fuerte (el ruido parece "borde") → aceptado.

## Migration Plan

Aplicar `0002_blur` (`make migrate`). No hace falta recalcular fotos anteriores: el proyecto es nuevo y este change se implementa antes de tener datos reales. Si quedara alguna foto con `blur_score` nulo, simplemente no aparece como borrosa y va al final del orden por nitidez.
