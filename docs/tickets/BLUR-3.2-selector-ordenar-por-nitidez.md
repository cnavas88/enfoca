# BLUR-3.2 · Selector «Ordenar por nitidez»

| Campo | Valor |
|---|---|
| Estado | Pendiente |
| Tipo | Frontend |
| Historias | [HU-09](../historias/HU-09-mejor-foto-de-rafaga.md) |
| Tarea | 3.2 de [`add-blur-detection/tasks.md`](../../openspec/changes/add-blur-detection/tasks.md) |
| Estimación | 0,25 h |
| Depende de | [BLUR-2.3](BLUR-2.3-orden-por-nitidez.md), [CORE-4.3](CORE-4.3-galeria.md) |

## Objetivo

Cambiar el orden de la galería y ver la puntuación de cada foto.

## Alcance

- Selector de orden (fecha / nitidez) en la barra superior y puntuación visible en cada miniatura en modo nitidez.

**Fuera de alcance:**

- —

## Escenarios que se prueban primero (TDD)

Cada uno con su test en rojo antes del código; se marcan cuando están en verde.

- [ ] `blur-detection / Ráfaga ordenada por nitidez`

## Diseño técnico

- El orden vive en la URL (`?sort=sharpness`) junto con los filtros.

## Requisitos técnicos y de seguridad

- —

## Tests

- React Testing Library: el selector añade `sort=sharpness` a la petición y muestra la puntuación.

## Criterio de cierre

Escenario en verde. Además, la definición de hecho común (ver [índice](README.md#definición-de-hecho)).
