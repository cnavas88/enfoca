## Purpose

Propone etiquetas y una carpeta para las fotos del usuario usando un modelo de visión (Claude), para ahorrar el trabajo de organizar a mano. La IA solo sugiere: el usuario decide qué se aplica. Como las fotos suelen contener personas, la funcionalidad exige consentimiento explícito, envía el mínimo de datos y prohíbe identificar personas o inferir atributos sensibles.

## ADDED Requirements

### Requirement: Consentimiento explícito y revocable

El autoetiquetado SHALL estar desactivado por defecto para cada usuario. El usuario SHALL activarlo o desactivarlo con `PUT /api/v1/me/ai-consent` y `{"enabled": true|false}` (respuesta `204`), y `GET /api/v1/me` SHALL incluir `aiConsent` (booleano) y `aiAvailable` (si el servidor tiene la IA configurada). Desactivarlo SHALL borrar todas las sugerencias pendientes del usuario. Sin consentimiento, `POST /api/v1/ai/suggestions` SHALL responder `403` con `code: "ai_consent_required"` sin enviar nada al proveedor.

#### Scenario: Usuario sin consentimiento

- **WHEN** un usuario que nunca ha activado la IA llama a `POST /api/v1/ai/suggestions`
- **THEN** la respuesta es `403` con `code: "ai_consent_required"` y no se hace ninguna llamada a la API de Claude

#### Scenario: Revocar el consentimiento

- **WHEN** Ada tiene 15 sugerencias pendientes y desactiva la IA
- **THEN** la respuesta es `204`, `aiConsent` pasa a `false` y sus 15 sugerencias se borran

#### Scenario: El consentimiento es individual

- **WHEN** Ada activa la IA y Bruno no
- **THEN** Bruno sigue recibiendo `403` al pedir sugerencias

### Requirement: Envío mínimo de datos al proveedor

Para cada foto analizada, el sistema SHALL enviar al proveedor únicamente la miniatura JPEG de 400 px sin metadatos y la lista de nombres de carpetas del propio usuario. El sistema SHALL NOT enviar el fichero original, el nombre del fichero, fechas, metadatos EXIF, el email ni identificadores del usuario, ni datos de otros usuarios. La clave de API SHALL existir solo en el backend.

#### Scenario: Contenido de la petición al proveedor

- **WHEN** Ada pide sugerencias para una foto con GPS en su EXIF original y nombre `casa_de_mis_padres.jpg`
- **THEN** la petición al proveedor contiene la miniatura sin EXIF y los nombres de las carpetas de Ada, y no contiene ni las coordenadas ni el nombre del fichero ni el email de Ada

### Requirement: Pedir sugerencias para fotos propias

Con consentimiento, el sistema SHALL analizar con `POST /api/v1/ai/suggestions` y `{"photoIds": [...]}` entre 1 y 20 fotos del usuario y responder `207` con un resultado por foto: `{"photoId", "status": "suggested", "suggestion": {"tags": [...], "folder": "..." | null}}` o `{"photoId", "status": "failed", "error": {"code"}}`. Si alguna foto no existe o es ajena, SHALL responder `404` sin analizar ninguna. El fallo del proveedor en una foto SHALL NOT afectar al resto ni modificar ninguna foto.

#### Scenario: Sugerencias para tres fotos

- **WHEN** Ada, con consentimiento, pide sugerencias para 3 fotos suyas de una playa
- **THEN** la respuesta es `207` con 3 resultados `suggested`, cada uno con entre 0 y 5 etiquetas (p. ej. `playa`, `mar`, `atardecer`) y una carpeta sugerida, y ninguna foto cambia todavía sus etiquetas ni su carpeta

#### Scenario: Foto ajena en la lista

- **WHEN** Bruno, con consentimiento, pide sugerencias para una foto suya y una de Ada
- **THEN** la respuesta es `404`, no se analiza ninguna y no se envía la foto de Ada al proveedor

#### Scenario: Fallo del proveedor

- **WHEN** la API de Claude devuelve un error para una de 3 fotos
- **THEN** esa foto tiene `status: "failed"` con `code: "ai_unavailable"`, las otras 2 tienen sus sugerencias y la foto fallida no se modifica

### Requirement: Contenido permitido en las sugerencias

Las sugerencias SHALL describir solo escena, objetos, animales, tipo de lugar, actividad, estación o momento del día. El sistema SHALL instruir al modelo para que NO identifique personas, NO dé nombres propios de personas y NO infiera origen étnico, religión, salud, orientación sexual, ideología ni rasgos físicos o edad de personas concretas, ni transcriba texto de documentos. Cada etiqueta devuelta SHALL pasar por la normalización y las reglas de validez de `tags`, descartando las inválidas, y la carpeta por las reglas de `folders`.

#### Scenario: Foto con personas

- **WHEN** Ada pide sugerencias para una foto de un grupo de amigos en una terraza
- **THEN** las etiquetas sugeridas son genéricas (p. ej. `personas`, `terraza`, `verano`) y no incluyen nombres, etnias ni atributos personales

#### Scenario: Respuesta con etiqueta inválida

- **WHEN** el modelo devuelve una etiqueta de 80 caracteres junto con 3 válidas
- **THEN** la sugerencia guardada contiene solo las 3 válidas

### Requirement: Sugerencias pendientes, nunca aplicadas solas

El sistema SHALL guardar cada sugerencia como pendiente, asociada a la foto y a su propietario, y SHALL NOT modificar etiquetas ni carpetas hasta que el usuario la acepte. Analizar de nuevo una foto SHALL sustituir su sugerencia pendiente anterior. `GET /api/v1/ai/suggestions` SHALL listar solo las sugerencias pendientes del usuario.

#### Scenario: Listado propio

- **WHEN** Ada tiene 4 sugerencias pendientes y Bruno 2, y Ada llama a `GET /api/v1/ai/suggestions`
- **THEN** recibe solo sus 4 sugerencias

### Requirement: Aceptar o descartar sugerencias

El sistema SHALL aceptar sugerencias con `POST /api/v1/ai/suggestions/accept` y `{"photoIds": [...]}` (entre 1 y 20 fotos): por cada foto SHALL añadir todas las etiquetas sugeridas y moverla a la carpeta sugerida, si la hay (creándola si no existe), aplicando todas las reglas y límites de `tags` y `folders`, y SHALL borrar la sugerencia. SHALL descartar sugerencias con `POST /api/v1/ai/suggestions/dismiss` y `{"photoIds": [...]}` sin cambiar ninguna foto. Ambas operaciones SHALL ser todo o nada: si alguna foto no es del usuario o no tiene sugerencia pendiente, `404` sin aplicar nada.

#### Scenario: Aceptar todas

- **WHEN** Ada acepta las sugerencias de 3 fotos y la carpeta sugerida `Playas` no existe
- **THEN** se crea la carpeta `Playas` de Ada, las 3 fotos se mueven a ella con sus etiquetas sugeridas y las 3 sugerencias desaparecen

#### Scenario: Descartar una sugerencia

- **WHEN** Ada descarta la sugerencia de una foto
- **THEN** la respuesta es `204`, la foto conserva sus etiquetas y su carpeta y la sugerencia desaparece

#### Scenario: Aceptar la sugerencia de otro

- **WHEN** Bruno intenta aceptar la sugerencia de una foto de Ada
- **THEN** la respuesta es `404` y la foto de Ada no cambia

### Requirement: Límite diario de uso

El sistema SHALL limitar a cada usuario a 100 fotos analizadas por día natural (UTC). Una petición que haría superar el límite SHALL rechazarse entera con `429`, `code: "ai_daily_limit"` y la cabecera `Retry-After`, antes de enviar nada al proveedor.

#### Scenario: Límite alcanzado

- **WHEN** Ada ha analizado 95 fotos hoy y pide sugerencias para 10
- **THEN** la respuesta es `429` con `code: "ai_daily_limit"` y no se analiza ninguna

### Requirement: Experiencia en el frontend

Si `aiAvailable` es `false`, el frontend SHALL ocultar toda la funcionalidad. Si es `true` y no hay consentimiento, SHALL mostrar en los ajustes el texto que explica qué se envía y a quién antes de permitir activarlo. Con consentimiento, SHALL ofrecer "Sugerir con IA" sobre la selección de la galería, un indicador de progreso y una vista de revisión con las sugerencias, donde aceptar o descartar cada sugerencia completa, o todas a la vez.

#### Scenario: Activación informada

- **WHEN** Ada abre los ajustes por primera vez
- **THEN** ve el texto "Al activar esta opción, la miniatura de las fotos que elijas se enviará a Anthropic (Claude) para sugerir etiquetas. No se envía el original, ni la ubicación, ni tus datos personales" y un interruptor desactivado
