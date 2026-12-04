# ADR-0009 · Procesar la subida dentro de la petición, sin colas

- **Estado:** Aceptada
- **Fecha:** 2026-11-29
- **Relacionado:** spec `photos`, [`design.md` del core](../../../openspec/changes/add-photo-library-core/design.md#validación-de-imágenes), [ADR-0012](0012-nitidez-con-varianza-del-laplaciano.md)

## Contexto

Cada subida (hasta 20 ficheros de 15 MB) requiere validar el tipo por contenido, comprobar megapíxeles, leer EXIF, generar la miniatura y calcular la nitidez. Una arquitectura asíncrona (cola + workers) da mejor latencia percibida, pero añade un broker, estados intermedios y reintentos.

## Decisión

La subida se procesa **de forma síncrona en la propia petición**:

1. `http.MaxBytesReader` para la petición entera (20 × 15 MB + margen).
2. Por fichero: tipo real con `http.DetectContentType` (JPEG, PNG, WebP), `image.DecodeConfig` y rechazo si supera 50 MP (bomba de descompresión), EXIF sin GPS, miniatura de 400 px y nitidez.
3. Ficheros en paralelo con concurrencia 4 y timeout de escritura de 120 s.
4. La respuesta trae **un resultado por fichero**: uno inválido no tumba a los demás.

## Alternativas consideradas

- **Cola (Redis, RabbitMQ) + workers**: mejor latencia y escalado, pero otro servicio, estados «procesando» en la UI y más horas de las que hay.
- **Procesar en el navegador**: no es fiable; el backend tiene que validar igualmente.

## Consecuencias

- **Positivas:** sin infraestructura extra; cuando la respuesta llega, la foto está lista; fácil de probar.
- **Negativas:** subidas grandes tardan varios segundos con la conexión abierta; un pico de subidas compite por CPU con el resto de peticiones. Aceptable con pocos usuarios; el port `ImageProcessor` permite mover el trabajo a workers después.
- **Cómo se verifica:** escenarios de `photos` (tipo falso, demasiados ficheros, megapíxeles, resultado por fichero).
