# ADR-0010 · Galería paginada por cursor opaco

- **Estado:** Aceptada
- **Fecha:** 2026-11-29
- **Relacionado:** spec `photos`, [`design.md` del core](../../../openspec/changes/add-photo-library-core/design.md#galería-paginada-por-cursor), [`design.md` de blur](../../../openspec/changes/add-blur-detection/design.md#orden-por-nitidez)

## Contexto

La galería muestra las fotos por fecha (de captura o, si no hay, de subida), con filtros por carpeta, «sin carpeta», etiquetas y borrosas. El usuario sube y borra fotos mientras navega.

## Decisión

- Orden `sort_at DESC, id DESC`, con `sort_at` columna generada `STORED` = `COALESCE(taken_at, created_at)`.
- **Cursor opaco** (base64 de `sort_at` e `id` de la última foto), 50 fotos por página.
- Índices `(owner_id, sort_at, id)` y `(owner_id, folder_id, sort_at, id)` para que ninguna vista ordene en memoria; el filtro por etiquetas usa el índice cubriente `(owner_id, tag_id, photo_id)`.
- El orden por nitidez reutiliza el mismo mecanismo con `blur_score` en el cursor.

## Alternativas consideradas

- **`LIMIT/OFFSET`**: duplica o salta fotos cuando cambian los datos entre páginas, y se degrada con offsets grandes.
- **Cargar todo**: inviable con miles de fotos.

## Consecuencias

- **Positivas:** páginas estables y consultas que usan índice; el cliente no puede manipular el cursor con sentido.
- **Negativas:** no se puede saltar a la página N ni dar un total exacto barato (no lo pide la spec).
- **Cómo se verifica:** escenarios de paginación de `photos` y tests de integración de repositorio.
