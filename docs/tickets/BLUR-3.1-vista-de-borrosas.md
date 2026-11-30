# BLUR-3.1 · Vista «Borrosas» y limpieza en bloque

| Campo | Valor |
|---|---|
| Estado | Pendiente |
| Tipo | Frontend |
| Historias | [HU-08](../historias/HU-08-detectar-fotos-borrosas.md) |
| Tarea | 3.1 de [`add-blur-detection/tasks.md`](../../openspec/changes/add-blur-detection/tasks.md) |
| Estimación | 0,25 h |
| Depende de | [BLUR-2.2](BLUR-2.2-nitidez-en-subida-y-filtro.md), [CORE-4.5](CORE-4.5-detalle-y-acciones-en-bloque.md) |

## Objetivo

Revisar las fotos borrosas juntas y borrarlas de una vez, siempre con confirmación.

## Alcance

- Entrada «Borrosas (n)» en la barra lateral, distintivo en las miniaturas y «Seleccionar todas» + borrado en bloque.

**Fuera de alcance:**

- Borrado automático (prohibido por la spec).

## Escenarios que se prueban primero (TDD)

Cada uno con su test en rojo antes del código; se marcan cuando están en verde.

- [ ] `blur-detection / Limpieza en bloque`

## Diseño técnico

- Reutiliza la galería con `blurry=true` y el borrado en bloque de CORE-3.4.

## Requisitos técnicos y de seguridad

- Nunca se borra nada sin confirmación explícita.

## Tests

- React Testing Library: seleccionar todas, desmarcar 2 y confirmar envía solo las demás.

## Criterio de cierre

Escenario en verde. Además, la definición de hecho común (ver [índice](README.md#definición-de-hecho)).
