# ADR-0008 · Imágenes en disco detrás de `Storage`, servidas solo por la API

- **Estado:** Aceptada
- **Fecha:** 2026-11-29
- **Relacionado:** [`design.md` del core](../../../openspec/changes/add-photo-library-core/design.md#almacenamiento-de-ficheros), spec `access-control`, [`openspec/config.yaml`](../../../openspec/config.yaml) (principio 4)

## Contexto

Hay que guardar originales (hasta 15 MB) y miniaturas. Las imágenes son el dato más sensible, así que no pueden tener URL pública. El MVP corre en un único servidor y no necesita almacenamiento distribuido.

## Decisión

- Port **`Storage { Put, Open, Delete }`** con implementación en **disco local** (volumen de Docker): `DATA_DIR/originals/<storage_key>` y `DATA_DIR/thumbnails/<storage_key>.jpg`.
- `storage_key` es un UUID aleatorio propio de cada foto, distinto de su `id` y del usuario. El nombre original solo se guarda saneado para mostrarlo, nunca en rutas.
- **Las imágenes solo salen por** `GET /api/v1/photos/{id}/original|thumbnail`, con comprobación de propietario, `Content-Type` del tipo validado, `nosniff` y `Content-Disposition: inline`. Original con `Cache-Control: private, no-store`; miniatura con `private, max-age=86400`.
- El directorio queda fuera de lo que sirve el proxy.

## Alternativas consideradas

- **S3 / MinIO con URLs firmadas**: más escalable, pero añade un servicio y la URL firmada se puede compartir mientras no caduque. Queda preparado por el port.
- **Imágenes en la BD (`BLOB`)**: infla la BD y las copias, y empeora el rendimiento.
- **Servir el directorio como estático**: rompe el aislamiento.

## Consecuencias

- **Positivas:** ninguna imagen es accesible sin sesión y propiedad; cambiar a S3 es un adaptador nuevo; la miniatura se cachea solo en el navegador.
- **Negativas:** el backend transmite todos los bytes de imagen; un solo disco (copias de seguridad en [ADR-0015](0015-despliegue-en-un-unico-servidor.md)); el original conserva su EXIF completo en disco (solo lo descarga su propietario; riesgo aceptado).
- **Cómo se verifica:** tests de `adapters/http` de cabeceras y suite A/B sobre los endpoints de entrega.
