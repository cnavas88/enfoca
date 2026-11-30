# CORE-4.3 · Galería con scroll infinito, selección múltiple y filtros

| Campo | Valor |
|---|---|
| Estado | Pendiente |
| Tipo | Frontend |
| Historias | [HU-02](../historias/HU-02-subir-y-ver-fotos.md), [HU-03](../historias/HU-03-organizar-y-encontrar.md) |
| Tarea | 4.3 de [`add-photo-library-core/tasks.md`](../../openspec/changes/add-photo-library-core/tasks.md) |
| Estimación | 1,75 h |
| Depende de | [CORE-4.1](CORE-4.1-cliente-api-y-rutas.md), [CORE-3.3](CORE-3.3-galeria-detalle-entrega.md) |

## Objetivo

La pantalla principal: ver las fotos propias, cargar más al llegar al final, filtrar y seleccionar.

## Alcance

- Ruta `/gallery`, barra lateral de carpetas, filtro de etiquetas, cuadrícula con scroll infinito, selección (máx. 100) y estado vacío.

**Fuera de alcance:**

- Las acciones en sí (CORE-4.5) y la subida (CORE-4.4).

## Escenarios que se prueban primero (TDD)

Cada uno con su test en rojo antes del código; se marcan cuando están en verde.

- [ ] `photos / Primera página`
- [ ] `photos / Usuario sin fotos`
- [ ] `photos / Filtro por carpeta y etiquetas`
- [ ] `folders / Listado`

## Diseño técnico

- `useInfiniteQuery` con `nextCursor`; filtros en la URL; `IntersectionObserver` para cargar más.
- Miniaturas con la `thumbnailUrl` que devuelve la API y `loading="lazy"`.

## Requisitos técnicos y de seguridad

- Nada persistente en el navegador; `404` en un filtro → «No encontrado» y vuelta a «Todas».

## Tests

- React Testing Library con `fetch` simulado: paginación, estado vacío, filtros en la petición y límite de selección.

## Criterio de cierre

Escenarios en verde. Detalle completo: README, sección 6, Ticket 2. Además, la definición de hecho común (ver [índice](README.md#definición-de-hecho)).
