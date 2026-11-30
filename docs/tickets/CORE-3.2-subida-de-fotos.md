# CORE-3.2 · Subida multipart con validación, miniatura y EXIF sin GPS

| Campo | Valor |
|---|---|
| Estado | Pendiente |
| Tipo | Backend |
| Historias | [HU-02](../historias/HU-02-subir-y-ver-fotos.md) |
| Tarea | 3.2 de [`add-photo-library-core/tasks.md`](../../openspec/changes/add-photo-library-core/tasks.md) |
| Estimación | 1,75 h |
| Depende de | [CORE-3.1](CORE-3.1-almacenamiento-en-disco.md), [CORE-2.3](CORE-2.3-sesiones-logout-me.md) |

## Objetivo

Aceptar solo imágenes reales y acotadas, generar su miniatura sin metadatos y responder fichero a fichero.

## Alcance

- `POST /api/v1/photos` (`multipart/form-data`, campo `files`, 1–20 ficheros) con respuesta `207` por fichero.

**Fuera de alcance:**

- Cálculo de nitidez (BLUR-2.2).

## Escenarios que se prueban primero (TDD)

Cada uno con su test en rojo antes del código; se marcan cuando están en verde.

- [ ] `photos / Subida de tres fotos válidas`
- [ ] `photos / Éxito parcial`
- [ ] `photos / Más de 20 ficheros`
- [ ] `photos / Extensión engañosa`
- [ ] `photos / Bomba de descompresión`
- [ ] `photos / Fichero demasiado grande`
- [ ] `photos / Foto con ubicación GPS`
- [ ] `photos / Foto sin EXIF`

## Diseño técnico

- `adapters/imaging` implementa `ports.ImageProcessor`: tipo por firma (`http.DetectContentType`), `image.DecodeConfig` antes de decodificar (> 50 MP → `image_too_large`), miniatura JPEG de 400 px calidad 80 con la orientación EXIF aplicada.
- EXIF: solo `DateTimeOriginal` y orientación; el GPS se ignora.
- `app/photo.Upload` procesa cada fichero de forma independiente (concurrencia 4) y guarda los válidos.
- `http.MaxBytesReader` corta la petición a 310 MB con `413`.

## Requisitos técnicos y de seguridad

- El original se guarda tal cual; solo lo descarga su propietario.
- La foto queda a nombre del usuario de la sesión y sin carpeta.

## Tests

- Fixtures pequeños en `testdata/`: JPEG válido, JPEG con GPS, PNG sin EXIF, HTML renombrado, PNG que declara 20.000 × 20.000.
- Unitarios de `imaging` y de `app/photo`; `httptest` del multipart y del `207`.

## Criterio de cierre

Escenarios en verde y endpoint en la suite A/B. Además, la definición de hecho común (ver [índice](README.md#definición-de-hecho)).
