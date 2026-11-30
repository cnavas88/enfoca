# CORE-3.4 · Borrado individual y en bloque

| Campo | Valor |
|---|---|
| Estado | Pendiente |
| Tipo | Backend |
| Historias | [HU-05](../historias/HU-05-borrar-fotos.md) |
| Tarea | 3.4 de [`add-photo-library-core/tasks.md`](../../openspec/changes/add-photo-library-core/tasks.md) |
| Estimación | 0,5 h |
| Depende de | [CORE-3.3](CORE-3.3-galeria-detalle-entrega.md) |

## Objetivo

Borrar fotos de forma definitiva, con sus ficheros, y sin poder tocar nunca las de otro usuario.

## Alcance

- `DELETE /api/v1/photos/{id}` y `POST /api/v1/photos/bulk-delete` (`{"ids": [...]}`, 1–100).

**Fuera de alcance:**

- Papelera.

## Escenarios que se prueban primero (TDD)

Cada uno con su test en rojo antes del código; se marcan cuando están en verde.

- [ ] `photos / Borrado individual`
- [ ] `photos / Borrado en bloque válido`
- [ ] `access-control / Borrado en bloque con una foto ajena infiltrada`

## Diseño técnico

- Transacción: comprobar que **todos** los IDs son del usuario; si alguno no, `404` sin borrar nada.
- Borrar filas (las asociaciones caen por `CASCADE`) y después los ficheros.

## Requisitos técnicos y de seguridad

- Si falla el borrado de un fichero tras borrar la fila, se registra el error sin datos de la imagen y no se devuelve `500` al usuario.

## Tests

- Unitarios de `app/photo.Delete` con fakes (todo o nada).
- Integración: los ficheros desaparecen del directorio temporal.

## Criterio de cierre

Escenarios en verde y endpoints en la suite A/B. Además, la definición de hecho común (ver [índice](README.md#definición-de-hecho)).
