# HU-10 · Decidir si uso la IA, sabiendo qué se envía

| Campo | Valor |
|---|---|
| Estado | Pendiente |
| Prioridad | Could (deseable 2) |
| Estimación | 0,75 h |
| Change | `add-ai-autotagging` |
| Capabilities | [`ai-tagging`](../../openspec/changes/add-ai-autotagging/specs/ai-tagging/spec.md) |
| Tareas | 1.1, 2.2, 3.1 (del change) |
| Depende de | HU-01 |

## Historia

> **Como** usuario con fotos de personas, **quiero** activar el autoetiquetado solo después de saber qué se envía y a quién, y poder desactivarlo cuando quiera, **para** aprovechar la IA sin ceder el control de mi privacidad.

## Criterios de aceptación

1. **Dado** que abro los ajustes por primera vez, **cuando** veo la opción de IA, **entonces** está desactivada y explica que solo se envía la miniatura a Anthropic (Claude), sin el original, la ubicación ni mis datos. _(ai-tagging / Activación informada)_
2. **Dado** que no he activado la IA, **cuando** algo intenta pedir sugerencias, **entonces** se rechaza sin enviar nada al proveedor. _(ai-tagging / Usuario sin consentimiento)_
3. **Dado** que la tengo activada, **cuando** la desactivo, **entonces** no se vuelve a enviar nada hasta que la active otra vez. _(ai-tagging / Revocar el consentimiento)_
4. **Dado** que yo la activo y otro usuario no, **cuando** él pide sugerencias, **entonces** se le rechazan. _(ai-tagging / El consentimiento es individual)_
5. **Dado** una foto con GPS y un nombre de fichero personal, **cuando** se analiza, **entonces** al proveedor solo le llega la miniatura sin EXIF y los nombres de mis carpetas. _(ai-tagging / Contenido de la petición al proveedor)_

## Escenarios de la spec

- [ ] `ai-tagging / Activación informada`
- [ ] `ai-tagging / Usuario sin consentimiento`
- [ ] `ai-tagging / Revocar el consentimiento`
- [ ] `ai-tagging / El consentimiento es individual`
- [ ] `ai-tagging / Contenido de la petición al proveedor`

## Notas

- Si el servidor no tiene `ANTHROPIC_API_KEY`, la funcionalidad no aparece.
