# IA-2.2 · Consentimiento de IA

| Campo | Valor |
|---|---|
| Estado | Pendiente |
| Tipo | Backend |
| Historias | [HU-10](../historias/HU-10-activar-ia-con-consentimiento.md) |
| Tarea | 2.2 de [`add-ai-autotagging/tasks.md`](../../openspec/changes/add-ai-autotagging/tasks.md) |
| Estimación | 0,25 h |
| Depende de | [IA-1.1](IA-1.1-migracion-ia.md), [CORE-2.3](CORE-2.3-sesiones-logout-me.md) |

## Objetivo

Que la IA esté desactivada por defecto y solo se use con el consentimiento de cada usuario.

## Alcance

- `PUT /api/v1/me/ai-consent` (`{"enabled": true|false}`, `204`) y `aiConsent` y `aiAvailable` en `GET /api/v1/me`.

**Fuera de alcance:**

- —

## Escenarios que se prueban primero (TDD)

Cada uno con su test en rojo antes del código; se marcan cuando están en verde.

- [ ] `ai-tagging / Usuario sin consentimiento`
- [ ] `ai-tagging / Revocar el consentimiento`
- [ ] `ai-tagging / El consentimiento es individual`

## Diseño técnico

- `aiAvailable` es `false` si no hay `ANTHROPIC_API_KEY`.

## Requisitos técnicos y de seguridad

- Sin consentimiento, `POST /api/v1/ai/suggestions` responde `403 ai_consent_required` sin llamar al proveedor.

## Tests

- Unitarios con `FakeTagger` que cuenta llamadas (debe quedarse a 0).

## Criterio de cierre

Escenarios en verde y endpoint en la suite A/B. Además, la definición de hecho común (ver [índice](README.md#definición-de-hecho)).
