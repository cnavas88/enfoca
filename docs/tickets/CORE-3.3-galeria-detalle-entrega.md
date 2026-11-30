# CORE-3.3 · Galería con cursor y filtros, detalle y entrega de imágenes

| Campo | Valor |
|---|---|
| Estado | Pendiente |
| Tipo | Backend |
| Historias | [HU-02](../historias/HU-02-subir-y-ver-fotos.md), [HU-03](../historias/HU-03-organizar-y-encontrar.md), [HU-04](../historias/HU-04-ver-detalle-y-descargar.md) |
| Tarea | 3.3 de [`add-photo-library-core/tasks.md`](../../openspec/changes/add-photo-library-core/tasks.md) |
| Estimación | 1,5 h |
| Depende de | [CORE-3.2](CORE-3.2-subida-de-fotos.md) |

## Objetivo

Listar las fotos del usuario rápido y con filtros, y entregar cada imagen solo a su propietario.

## Alcance

- `GET /api/v1/photos?cursor=&folder=&tags=`
- `GET /api/v1/photos/{id}`
- `GET /api/v1/photos/{id}/original` y `/thumbnail`

**Fuera de alcance:**

- Filtro `blurry` y orden `sort` (BLUR-2.2, BLUR-2.3).

## Escenarios que se prueban primero (TDD)

Cada uno con su test en rojo antes del código; se marcan cuando están en verde.

- [ ] `photos / Primera página`
- [ ] `photos / Usuario sin fotos`
- [ ] `photos / Filtro por carpeta y etiquetas`
- [ ] `photos / Detalle propio`
- [ ] `photos / Descarga propia`
- [ ] `access-control / Ver la foto de otro usuario`
- [ ] `access-control / Descargar el original de otro usuario`
- [ ] `access-control / Petición de imagen sin sesión`
- [ ] `access-control / Cabeceras de la imagen propia`
- [ ] `access-control / Galería con filtro de carpeta ajena`

## Diseño técnico

- Orden `sort_at DESC, id DESC`, 50 por página, cursor opaco (base64 de `sort_at` + `id`).
- Filtro de etiquetas con `GROUP BY photo_id HAVING COUNT(*) = n` sobre el índice `(owner_id, tag_id, photo_id)`.
- Original con `Cache-Control: private, no-store`; miniatura con `private, max-age=86400`; ambos con `nosniff` y `Content-Disposition` con el nombre saneado.

## Requisitos técnicos y de seguridad

- Toda consulta filtra por `owner_id`; carpeta o etiqueta ajena en un filtro → `404`.
- Ningún byte de imagen sale sin comprobar el propietario.

## Tests

- Integración contra `mysql-test` con 120 fotos (paginación y filtros).
- `httptest` de cabeceras y de los `404`/`401`.

## Criterio de cierre

Escenarios en verde y endpoints en la suite A/B. Además, la definición de hecho común (ver [índice](README.md#definición-de-hecho)).
