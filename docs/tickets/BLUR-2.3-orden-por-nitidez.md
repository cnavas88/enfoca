# BLUR-2.3 · Orden `sort=sharpness`

| Campo | Valor |
|---|---|
| Estado | Pendiente |
| Tipo | Backend |
| Historias | [HU-09](../historias/HU-09-mejor-foto-de-rafaga.md) |
| Tarea | 2.3 de [`add-blur-detection/tasks.md`](../../openspec/changes/add-blur-detection/tasks.md) |
| Estimación | 0,25 h |
| Depende de | [BLUR-2.2](BLUR-2.2-nitidez-en-subida-y-filtro.md) |

## Objetivo

Ordenar cualquier vista de la más nítida a la menos para elegir la mejor de una ráfaga.

## Alcance

- Parámetro `sort` (`date` por defecto, `sharpness`) combinable con `folder`, `tags` y `blurry`.

**Fuera de alcance:**

- Agrupar ráfagas automáticamente.

## Escenarios que se prueban primero (TDD)

Cada uno con su test en rojo antes del código; se marcan cuando están en verde.

- [ ] `blur-detection / Ráfaga ordenada por nitidez`
- [ ] `blur-detection / Valor de orden no válido`

## Diseño técnico

- `ORDER BY blur_score DESC, id DESC` con las nulas al final; el cursor codifica `blur_score` en lugar de `sort_at`.
- Valor no válido → `422` con `{"field": "sort", "rule": "enum"}`.

## Requisitos técnicos y de seguridad

- Misma paginación por cursor que la galería.

## Tests

- Integración con 30 fotos de puntuaciones conocidas, incluida alguna nula.

## Criterio de cierre

Escenarios en verde y el orden en la suite A/B. Además, la definición de hecho común (ver [índice](README.md#definición-de-hecho)).
