# IA-2.3 · `POST /api/v1/ai/suggestions`

| Campo | Valor |
|---|---|
| Estado | Pendiente |
| Tipo | Backend |
| Historias | [HU-11](../historias/HU-11-revisar-sugerencias-ia.md) |
| Tarea | 2.3 de [`add-ai-autotagging/tasks.md`](../../openspec/changes/add-ai-autotagging/tasks.md) |
| Estimación | 0,5 h |
| Depende de | [IA-2.1](IA-2.1-tagger-claude.md), [IA-2.2](IA-2.2-consentimiento-ia.md) |

## Objetivo

Analizar hasta 20 fotos propias y devolver sus sugerencias sin cambiar nada.

## Alcance

- Endpoint con comprobación de propiedad todo o nada, límite diario, concurrencia 4 y respuesta `207` por foto.

**Fuera de alcance:**

- Guardar sugerencias y endpoints de aceptar o descartar (se hace desde el frontend).

## Escenarios que se prueban primero (TDD)

Cada uno con su test en rojo antes del código; se marcan cuando están en verde.

- [ ] `ai-tagging / Sugerencias para tres fotos`
- [ ] `ai-tagging / Foto ajena en la lista`
- [ ] `ai-tagging / Fallo del proveedor`
- [ ] `ai-tagging / Límite alcanzado`

## Diseño técnico

- Orden: propiedad de todas las fotos → incremento del contador diario → llamadas al `Tagger`.
- Un fallo del proveedor en una foto → `status: "failed"`, `code: "ai_unavailable"`.

## Requisitos técnicos y de seguridad

- Una foto ajena en la lista → `404` sin enviar nada al proveedor.
- Límite superado → `429 ai_daily_limit` con `Retry-After`, antes de llamar al proveedor.

## Tests

- Unitarios con `FakeTagger` (fallo parcial, foto ajena sin llamadas) e integración del límite diario.

## Criterio de cierre

Escenarios en verde y endpoint en la suite A/B. Además, la definición de hecho común (ver [índice](README.md#definición-de-hecho)).
