# CORE-3.5 · Etiquetas: normalización, asignar y quitar en bloque, listado y borrado

| Campo | Valor |
|---|---|
| Estado | Pendiente |
| Tipo | Backend |
| Historias | [HU-03](../historias/HU-03-organizar-y-encontrar.md), [HU-06](../historias/HU-06-gestionar-etiquetas-y-carpetas.md) |
| Tarea | 3.5 de [`add-photo-library-core/tasks.md`](../../openspec/changes/add-photo-library-core/tasks.md) |
| Estimación | 1 h |
| Depende de | [CORE-3.3](CORE-3.3-galeria-detalle-entrega.md) |

## Objetivo

Que el usuario describa sus fotos con sus propias palabras y las encuentre después.

## Alcance

- `POST /api/v1/photos/tags`, `POST /api/v1/photos/untag`, `GET /api/v1/tags`, `DELETE /api/v1/tags/{id}`.

**Fuera de alcance:**

- Renombrar etiquetas.

## Escenarios que se prueban primero (TDD)

Cada uno con su test en rojo antes del código; se marcan cuando están en verde.

- [ ] `tags / Normalización`
- [ ] `tags / Nombre inválido`
- [ ] `tags / Reutilizar una etiqueta propia`
- [ ] `tags / Mismo nombre en dos usuarios`
- [ ] `tags / Etiquetado en bloque`
- [ ] `tags / Quitar una etiqueta`
- [ ] `tags / Listado`
- [ ] `tags / Borrado de etiqueta propia`
- [ ] `access-control / Recuento de etiquetas`

## Diseño técnico

- `domain/tag.Name`: quita espacios de los extremos, colapsa los internos, minúsculas; 1–40 caracteres de letras, dígitos, espacio, `-` y `_`.
- Las etiquetas se crean al usarlas (`INSERT … ON DUPLICATE KEY` sobre `(owner_id, name)`); asignar es idempotente.
- Operaciones en bloque todo o nada (1–100 fotos, 1–10 nombres).

## Requisitos técnicos y de seguridad

- Recuentos calculados solo sobre fotos del usuario.

## Tests

- Unitarios de `Name` (tabla de casos) y de `app/tag` con fakes.
- Integración del listado con recuento.

## Criterio de cierre

Escenarios en verde y endpoints en la suite A/B. Además, la definición de hecho común (ver [índice](README.md#definición-de-hecho)).
