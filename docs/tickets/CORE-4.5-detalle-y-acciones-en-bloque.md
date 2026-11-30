# CORE-4.5 · Detalle de foto y acciones en bloque

| Campo | Valor |
|---|---|
| Estado | Pendiente |
| Tipo | Frontend |
| Historias | [HU-03](../historias/HU-03-organizar-y-encontrar.md), [HU-04](../historias/HU-04-ver-detalle-y-descargar.md), [HU-05](../historias/HU-05-borrar-fotos.md), [HU-06](../historias/HU-06-gestionar-etiquetas-y-carpetas.md) |
| Tarea | 4.5 de [`add-photo-library-core/tasks.md`](../../openspec/changes/add-photo-library-core/tasks.md) |
| Estimación | 1,25 h |
| Depende de | [CORE-4.3](CORE-4.3-galeria.md), [CORE-3.4](CORE-3.4-borrado-de-fotos.md), [CORE-3.5](CORE-3.5-etiquetas.md), [CORE-3.6](CORE-3.6-carpetas.md) |

## Objetivo

Ver una foto con sus datos y actuar sobre una o muchas: etiquetar, mover, borrar y gestionar etiquetas y carpetas.

## Alcance

- Vista de detalle con etiquetas (autocompletado, quitar con un clic), carpeta, metadatos y descarga.
- Acciones en bloque desde la selección: etiquetar, mover, borrar.
- Crear, renombrar y borrar carpetas desde la barra lateral; lista de etiquetas con borrado.

**Fuera de alcance:**

- Edición de imágenes.

## Escenarios que se prueban primero (TDD)

Cada uno con su test en rojo antes del código; se marcan cuando están en verde.

- [ ] `tags / Autocompletado`
- [ ] `folders / Confirmación de borrado`

## Diseño técnico

- Autocompletado sobre `GET /api/v1/tags` (solo etiquetas propias).
- Confirmaciones: borrar fotos (definitivo) y borrar carpeta («Sus N fotos pasarán a Sin carpeta»).

## Requisitos técnicos y de seguridad

- Nombres de carpetas y etiquetas como texto, nunca como HTML.

## Tests

- React Testing Library: autocompletado y texto de confirmación con el número de fotos.

## Criterio de cierre

Escenarios en verde. Además, la definición de hecho común (ver [índice](README.md#definición-de-hecho)).
