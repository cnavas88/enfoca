# BLUR-1.1 · Migración `0002_blur`

| Campo | Valor |
|---|---|
| Estado | Pendiente |
| Tipo | Base de datos |
| Historias | [HU-08](../historias/HU-08-detectar-fotos-borrosas.md) |
| Tarea | 1.1 de [`add-blur-detection/tasks.md`](../../openspec/changes/add-blur-detection/tasks.md) |
| Estimación | 0,25 h |
| Depende de | [CORE-1.3](CORE-1.3-migracion-inicial.md) |

## Objetivo

Guardar la puntuación de nitidez de cada foto sin guardar datos derivados de la configuración.

## Alcance

- `photos.blur_score DOUBLE NULL`, `CHECK (blur_score IS NULL OR blur_score >= 0)` e índice `(owner_id, blur_score, id)`; regenerar sqlc.

**Fuera de alcance:**

- Columna `is_blurry`: se calcula al consultar.

## Escenarios que se prueban primero (TDD)

Cada uno con su test en rojo antes del código; se marcan cuando están en verde.

- [ ] `blur-detection / Cambio de umbral sin recálculo`

## Diseño técnico

- DDL en el [`design.md` del change](../../openspec/changes/add-blur-detection/design.md#modelo-de-datos).

## Requisitos técnicos y de seguridad

- `down` reversible sin pérdida del resto de datos.

## Tests

- Integración: `up`/`down`/`up` y el `CHECK` rechaza un valor negativo.

## Criterio de cierre

Migración aplicada y sqlc regenerado. Además, la definición de hecho común (ver [índice](README.md#definición-de-hecho)).
