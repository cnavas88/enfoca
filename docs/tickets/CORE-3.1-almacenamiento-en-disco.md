# CORE-3.1 · Almacenamiento de ficheros en disco

| Campo | Valor |
|---|---|
| Estado | Pendiente |
| Tipo | Backend |
| Historias | [HU-02](../historias/HU-02-subir-y-ver-fotos.md) |
| Tarea | 3.1 de [`add-photo-library-core/tasks.md`](../../openspec/changes/add-photo-library-core/tasks.md) |
| Estimación | 0,5 h |
| Depende de | [CORE-1.1](CORE-1.1-estructura-repositorio.md) |

## Objetivo

Guardar originales y miniaturas sin que su ruta revele nada y detrás de una interfaz reemplazable.

## Alcance

- `ports.Storage { Put, Open, Delete }` e implementación `adapters/storage/disk`.

**Fuera de alcance:**

- S3/MinIO (la interfaz lo deja preparado).

## Escenarios que se prueban primero (TDD)

Cada uno con su test en rojo antes del código; se marcan cuando están en verde.

- [ ] `photos / Borrado individual`

## Diseño técnico

- Rutas `DATA_DIR/originals/<storage_key>` y `DATA_DIR/thumbnails/<storage_key>.jpg`, con `storage_key` aleatoria por foto (ni el ID de la foto ni el del usuario).
- Fake en memoria en `testing/fakes` para los tests de `app`.

## Requisitos técnicos y de seguridad

- El nombre original nunca forma parte de una ruta.
- `DATA_DIR` fuera de lo que sirve cualquier servidor web.

## Tests

- Unitarios sobre un directorio temporal: escribir, leer, borrar ambos ficheros, y que la ruta no contiene el nombre original.

## Criterio de cierre

Escenario en verde (el borrado de ficheros se completa en CORE-3.4). Además, la definición de hecho común (ver [índice](README.md#definición-de-hecho)).
