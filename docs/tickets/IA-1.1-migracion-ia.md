# IA-1.1 · Migración `0003_ai`

| Campo | Valor |
|---|---|
| Estado | Pendiente |
| Tipo | Base de datos |
| Historias | [HU-10](../historias/HU-10-activar-ia-con-consentimiento.md) |
| Tarea | 1.1 de [`add-ai-autotagging/tasks.md`](../../openspec/changes/add-ai-autotagging/tasks.md) |
| Estimación | 0,25 h |
| Depende de | [CORE-1.3](CORE-1.3-migracion-inicial.md) |

## Objetivo

Guardar el consentimiento de cada usuario y su uso diario de la IA.

## Alcance

- `users.ai_consent_granted_at DATETIME(6) NULL` y tabla `ai_daily_usage` con `UNIQUE (owner_id, usage_date)` y `CHECK (analyzed_photo_count <= 100)`; regenerar sqlc.

**Fuera de alcance:**

- Tabla de sugerencias: las sugerencias no se guardan.

## Escenarios que se prueban primero (TDD)

Cada uno con su test en rojo antes del código; se marcan cuando están en verde.

- [ ] `ai-tagging / Límite alcanzado`

## Diseño técnico

- DDL en el [`design.md` del change](../../openspec/changes/add-ai-autotagging/design.md#modelo-de-datos).

## Requisitos técnicos y de seguridad

- El incremento atómico con `INSERT … ON DUPLICATE KEY UPDATE` falla por el `CHECK` si se pasa del límite, sin carreras.

## Tests

- Integración: el incremento que supera 100 falla con el error `3819`.

## Criterio de cierre

Migración aplicada y sqlc regenerado. Además, la definición de hecho común (ver [índice](README.md#definición-de-hecho)).
