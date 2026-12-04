# ADR-0013 · IA con Claude detrás de un port, con consentimiento y sugerencias efímeras

- **Estado:** Aceptada
- **Fecha:** 2026-11-29
- **Relacionado:** spec `ai-tagging`, [`design.md` de IA](../../../openspec/changes/add-ai-autotagging/design.md), [HU-10](../../historias/HU-10-activar-ia-con-consentimiento.md), [HU-11](../../historias/HU-11-revisar-sugerencias-ia.md)

## Contexto

El change deseable 2 sugiere etiquetas y carpeta para cada foto. Implica enviar imágenes de personas a un tercero, con coste por llamada y respuestas que pueden ser incorrectas o inadecuadas. Presupuesto: 2,5 h.

## Decisión

- **Port `Tagger`** con implementación `ClaudeTagger` (SDK oficial `anthropic-sdk-go`) y un `FakeTagger` determinista: los tests nunca llaman a la API real. Modelo configurable con `ANTHROPIC_MODEL` (`claude-opus-5-5` por defecto).
- **Salida estructurada** (JSON Schema: hasta 5 etiquetas y una carpeta opcional), y **revalidación** en el backend con las reglas de `tags` y `folders`.
- **Mínimo de datos:** solo la miniatura (400 px, sin EXIF) y los nombres de las carpetas del usuario. Nunca el original, nombre de fichero, fecha, email ni IDs.
- **Prompt de sistema fijo** con límites de privacidad: no identificar personas, no inferir categorías sensibles, no transcribir texto.
- **Consentimiento explícito y revocable** (`users.ai_consent_granted_at`); análisis solo a petición, nunca en segundo plano.
- **Sugerencias efímeras:** se devuelven en la respuesta y no se guardan; aceptar usa los endpoints existentes de carpetas, mover y etiquetar.
- **Límite diario** de 100 fotos por usuario con un contador en `ai_daily_usage` protegido por `CHECK`.
- Sin `ANTHROPIC_API_KEY`, `aiAvailable: false` y la funcionalidad se oculta.

## Alternativas consideradas

- **Modelo local** (CLIP o similar): sin envío a terceros, pero imagen pesada, GPU o CPU lenta y calidad inferior en el tiempo disponible.
- **Guardar sugerencias** con estados: tabla, endpoints de listar, aceptar y descartar, y sugerencias huérfanas al borrar fotos.
- **Aplicar las etiquetas automáticamente**: inaceptable sin revisión humana.

## Consecuencias

- **Positivas:** el proveedor se cambia sin tocar el núcleo; ningún dato del modelo se usa sin validar; nada nuevo que borrar al revocar el consentimiento; coste acotado.
- **Negativas:** dependencia de un tercero; aceptar no es atómico (las operaciones son idempotentes y se pueden reintentar); al cerrar la vista se pierden las sugerencias y vuelven a contar en el límite.
- **Cómo se verifica:** escenarios de `ai-tagging` con `FakeTagger` (consentimiento, límite, revalidación, qué se envía).
