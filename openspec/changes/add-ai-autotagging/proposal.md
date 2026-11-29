## Why

Etiquetar y ordenar a mano cientos de fotos es justo el trabajo que hace que las bibliotecas se queden desordenadas. Un modelo de visión puede proponer etiquetas ("playa", "perro", "atardecer") y una carpeta para cada foto en segundos; el usuario solo tiene que revisar y aceptar.

Al mismo tiempo, son **fotos de personas** y enviarlas a un tercero es una decisión que debe tomar el usuario, de forma informada y revocable. Este change añade el autoetiquetado con la API de Claude con la privacidad como requisito, no como añadido.

Es la **funcionalidad deseable 2** del TFM y depende de `add-photo-library-core`.

## What Changes

- **Consentimiento explícito**: el autoetiquetado está desactivado por defecto. El usuario lo activa en sus ajustes tras leer qué se envía (solo la miniatura de 400 px, sin metadatos) y a quién (Anthropic). Puede desactivarlo en cualquier momento.
- **Análisis a petición**: el usuario selecciona hasta 20 fotos y pulsa "Sugerir con IA". El backend envía la miniatura de cada una a Claude y recibe hasta 5 etiquetas y una carpeta sugerida en JSON estructurado.
- **Sugerencias, no cambios**: el resultado se guarda como **sugerencias pendientes**. El usuario acepta o descarta cada sugerencia completa (etiquetas y carpeta juntas), o todas a la vez. La IA nunca modifica etiquetas ni carpetas por su cuenta.
- **Límites de contenido**: el modelo tiene prohibido identificar personas o inferir atributos sensibles (origen étnico, salud, religión, orientación sexual, edad aproximada de personas concretas...). Las etiquetas describen escena, objetos, lugar genérico y actividad.
- **Control de coste**: máximo 100 fotos analizadas al día por usuario.

## Capabilities

### New Capabilities

- `ai-tagging`: consentimiento, análisis a petición, sugerencias pendientes, aceptación y rechazo, y límites de uso.

### Modified Capabilities

_Ninguna: las sugerencias aceptadas usan las operaciones existentes de `tags` y `folders`._

## Non-goals

- Análisis automático al subir sin acción del usuario (se podría añadir después, solo con consentimiento).
- Reconocimiento facial, agrupación por personas o búsqueda por "quién sale".
- Descripciones largas o búsqueda en lenguaje natural.
- Aceptar una sugerencia en parte (solo las etiquetas o solo la carpeta, o etiqueta a etiqueta): se acepta o se descarta entera.
- Elegir entre varios proveedores de IA desde la interfaz (la interfaz de código lo permite, pero solo se implementa Claude).

## Impact

- **Estimación: 3 h.** Con el core (25 h) y la detección de borrosas (2 h), el total es **30 h**.
- Tablas nuevas `ai_suggestions` y `ai_daily_usage`, y columna `users.ai_consent_granted_at`.
- Nueva dependencia: `github.com/anthropics/anthropic-sdk-go/v2` y la variable `ANTHROPIC_API_KEY` (opcional: sin ella la funcionalidad aparece deshabilitada).
- Coste por uso de la API de Claude, acotado por el límite diario.
