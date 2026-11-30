# CORE-4.4 · Subida por arrastrar y soltar

| Campo | Valor |
|---|---|
| Estado | Pendiente |
| Tipo | Frontend |
| Historias | [HU-02](../historias/HU-02-subir-y-ver-fotos.md) |
| Tarea | 4.4 de [`add-photo-library-core/tasks.md`](../../openspec/changes/add-photo-library-core/tasks.md) |
| Estimación | 0,75 h |
| Depende de | [CORE-4.1](CORE-4.1-cliente-api-y-rutas.md), [CORE-3.2](CORE-3.2-subida-de-fotos.md) |

## Objetivo

Subir muchas fotos de golpe y saber al momento qué ha entrado y qué no.

## Alcance

- Zona `react-dropzone` y botón de selección, validación en cliente, progreso y resultado por fichero.

**Fuera de alcance:**

- Reintentos automáticos.

## Escenarios que se prueban primero (TDD)

Cada uno con su test en rojo antes del código; se marcan cuando están en verde.

- [ ] `photos / Rechazo visible`
- [ ] `photos / Éxito parcial`
- [ ] `photos / Más de 20 ficheros`

## Diseño técnico

- Validación previa de tipo (JPEG/PNG/WebP), tamaño (15 MB) y número (20) con `shared/limits.js`.
- El `207` se pinta fichero a fichero con el motivo de cada rechazo.

## Requisitos técnicos y de seguridad

- Las URLs `blob:` de la previsualización se revocan al terminar.

## Tests

- React Testing Library: un fichero de 20 MB se marca «Demasiado grande (máx. 15 MB)» sin enviarse y el resto se sube.

## Criterio de cierre

Escenarios en verde. Además, la definición de hecho común (ver [índice](README.md#definición-de-hecho)).
