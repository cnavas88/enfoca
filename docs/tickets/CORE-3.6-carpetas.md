# CORE-3.6 · Carpetas: CRUD, mover fotos en bloque y recuentos

| Campo | Valor |
|---|---|
| Estado | Pendiente |
| Tipo | Backend |
| Historias | [HU-03](../historias/HU-03-organizar-y-encontrar.md), [HU-06](../historias/HU-06-gestionar-etiquetas-y-carpetas.md) |
| Tarea | 3.6 de [`add-photo-library-core/tasks.md`](../../openspec/changes/add-photo-library-core/tasks.md) |
| Estimación | 1 h |
| Depende de | [CORE-3.3](CORE-3.3-galeria-detalle-entrega.md) |

## Objetivo

Ordenar las fotos en carpetas de un nivel sin perder nunca una foto al borrar una carpeta.

## Alcance

- `GET/POST /api/v1/folders`, `PATCH/DELETE /api/v1/folders/{id}`, `POST /api/v1/photos/move`.

**Fuera de alcance:**

- Carpetas anidadas.

## Escenarios que se prueban primero (TDD)

Cada uno con su test en rojo antes del código; se marcan cuando están en verde.

- [ ] `folders / Creación correcta`
- [ ] `folders / Nombre inválido`
- [ ] `folders / Duplicado del mismo usuario`
- [ ] `folders / Mismo nombre en otro usuario`
- [ ] `folders / Listado`
- [ ] `folders / Renombrado`
- [ ] `folders / Borrar carpeta con fotos`
- [ ] `folders / Mover en bloque`
- [ ] `folders / Sacar de la carpeta`
- [ ] `access-control / Borrar la carpeta de otro usuario`
- [ ] `access-control / Mover mis fotos a la carpeta de otro`

## Diseño técnico

- `domain/folder.Name`: sin espacios en los extremos, 1–60, sin `/`, `\` ni caracteres de control; unicidad sin distinguir mayúsculas → `409 folder_exists`.
- Borrar carpeta en una transacción: `UPDATE photos SET folder_id = NULL …` y después `DELETE` (la FK compuesta es `RESTRICT`).
- `unfiledCount` con `COUNT` sobre `(owner_id, folder_id, …)`.

## Requisitos técnicos y de seguridad

- Mover a una carpeta ajena o con una foto ajena → `404` sin mover nada.

## Tests

- Unitarios de `Name` y de `app/folder`; integración del borrado con fotos y de los recuentos.

## Criterio de cierre

Escenarios en verde y endpoints en la suite A/B. Además, la definición de hecho común (ver [índice](README.md#definición-de-hecho)).
