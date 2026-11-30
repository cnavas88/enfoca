## Context

`add-photo-library-core` ya genera para cada foto una miniatura JPEG de 400 px recodificada y sin metadatos. Es la entrada ideal para el modelo: suficiente para reconocer la escena, pequeña (barata en tokens) y sin EXIF ni GPS.

## Goals / Non-Goals

**Goals**: sugerencias útiles con el mínimo de datos enviados, nunca aplicadas sin el usuario, con coste acotado y fallos que no afectan a la biblioteca.

**Non-Goals**: procesamiento en segundo plano con colas. El análisis de hasta 20 fotos se hace dentro de la petición con concurrencia 4 (unos 10–20 s en el peor caso, aceptable con un indicador de progreso).

## Decisions

### Proveedor detrás de una interfaz

```go
type Tagger interface {
    Suggest(ctx context.Context, thumbnail []byte, existingFolders []string) (Suggestion, error)
}
type Suggestion struct {
    Tags   []string // 0..5
    Folder *string  // existente o nueva, opcional
}
```

Implementación `ClaudeTagger` con el SDK oficial `github.com/anthropics/anthropic-sdk-go/v2`. Modelo configurable con `ANTHROPIC_MODEL` (por defecto `claude-opus-5-5`; `claude-haiku-5-5` es una alternativa más barata). Un `FakeTagger` determinista para tests: los tests nunca llaman a la API real.

### Salida estructurada

Se pide la respuesta con salida estructurada (`output_config.format` con JSON Schema): `{"tags": string[maxItems 5], "folder": string | null}`. Aun así, el backend **revalida** todo: cada etiqueta pasa por la normalización y las reglas de `tags` (las inválidas se descartan) y la carpeta por las reglas de `folders`. Nada de lo que devuelve el modelo se usa sin validar.

### Prompt de sistema con límites de privacidad

Instrucciones fijas (no editables por el usuario):
- Describir solo escena, objetos, animales, tipo de lugar, actividad, estación o momento del día.
- **No** identificar personas ni dar nombres, **no** inferir origen étnico, religión, salud, orientación sexual, ideología, ni edad o rasgos físicos de personas concretas. Para personas, como mucho etiquetas genéricas: "personas", "grupo", "retrato".
- No leer ni transcribir texto visible de documentos (DNI, matrículas, pantallas).
- Elegir la carpeta entre las existentes del usuario cuando encaje (se envían solo sus **nombres**, nunca contenido de otras fotos); si ninguna encaja, proponer un nombre corto.

### Qué se envía y qué no

Se envía: la miniatura (bytes JPEG de 400 px, sin EXIF) y la lista de nombres de carpetas del usuario. **No** se envía: el original, el nombre del fichero, la fecha, el email, el ID del usuario ni ningún dato de otros usuarios. La `ANTHROPIC_API_KEY` vive solo en el backend.

### Consentimiento

`users.ai_consent_granted_at DATETIME(6) NULL` (nulo = sin consentimiento). `PUT /api/v1/me/ai-consent` con `{"enabled": true|false}`. Revocarlo solo pone la columna a `NULL`: no hay nada guardado que borrar. El texto de consentimiento se muestra en el frontend antes de activarlo.

### Sugerencias efímeras

Las sugerencias **no se guardan**: `POST /api/v1/ai/suggestions` las devuelve en la respuesta y el frontend las muestra en la vista de revisión. Así no hay tabla de sugerencias, ni endpoints de listar, aceptar o descartar, ni sugerencias huérfanas cuando se borra o se modifica una foto.

Aceptar se hace en el frontend con los endpoints que ya existen y que ya comprueban propietario y reglas: busca en `GET /api/v1/folders` la carpeta con el nombre sugerido (sin distinguir mayúsculas) o la crea con `POST /api/v1/folders` (si responde `409 folder_exists`, vuelve a leer la lista y usa la existente), y después llama a `POST /api/v1/photos/move` y `POST /api/v1/photos/tags`. Para «aceptar todas», agrupa las fotos por carpeta sugerida y hace una llamada de mover y otra de etiquetar por grupo. Descartar solo quita la sugerencia de la vista.

Coste aceptado: si el usuario cierra la vista de revisión, pierde las sugerencias y tiene que pedirlas otra vez (y vuelven a contar en el límite diario). Aceptar deja de ser atómico: si falla una llamada a mitad, la foto puede quedar movida pero sin etiquetas, y el usuario puede reintentar (etiquetar y mover son idempotentes).

### Límite diario

Se cuenta en `ai_daily_usage(owner_id, usage_date, analyzed_photo_count)` con un `INSERT ... ON DUPLICATE KEY UPDATE` sobre su índice único `(owner_id, usage_date)` antes de llamar a la API. El `CHECK (analyzed_photo_count <= 100)` hace que ese incremento falle si se superaría el límite, sin condiciones de carrera. Si la petición haría superar 100 fotos en el día, se rechaza entera con `429` antes de enviar nada.

## Modelo de datos

Sigue las convenciones del modelo de datos de `add-photo-library-core`: UUIDv7 `BINARY(16)` como PK, `created_at`/`updated_at`, claves compuestas con el propietario primero, `CHECK` e índices nombrados.

| Tabla | Columnas | Restricciones e índices |
|---|---|---|
| `users` | + `ai_consent_granted_at DATETIME(6) NULL` (nulo = sin consentimiento) | |
| `ai_daily_usage` | `owner_id → users ON DELETE RESTRICT`, `usage_date DATE` (día natural UTC), `analyzed_photo_count SMALLINT UNSIGNED` | `uq_ai_daily_usage_owner_date (owner_id, usage_date)`; CHECK `analyzed_photo_count <= 100` |

Decisiones de normalización:
- **`ai_daily_usage` es un contador agregado.** El `CHECK <= 100` hace que el incremento atómico (`INSERT … ON DUPLICATE KEY UPDATE analyzed_photo_count = analyzed_photo_count + n`) falle si se superaría el límite, así que ni dos peticiones simultáneas pueden pasarse del límite diario.

```sql
-- 0003_ai.up.sql
ALTER TABLE users ADD COLUMN ai_consent_granted_at DATETIME(6) NULL AFTER password_hash;

CREATE TABLE ai_daily_usage (
  id                   BINARY(16)        NOT NULL,
  owner_id             BINARY(16)        NOT NULL,
  usage_date           DATE              NOT NULL,
  analyzed_photo_count SMALLINT UNSIGNED NOT NULL,
  created_at           DATETIME(6)       NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  updated_at           DATETIME(6)       NOT NULL DEFAULT CURRENT_TIMESTAMP(6) ON UPDATE CURRENT_TIMESTAMP(6),
  PRIMARY KEY (id),
  UNIQUE KEY uq_ai_daily_usage_owner_date (owner_id, usage_date),
  CONSTRAINT fk_ai_daily_usage_owner FOREIGN KEY (owner_id) REFERENCES users (id) ON DELETE RESTRICT,
  CONSTRAINT chk_ai_daily_usage_limit CHECK (analyzed_photo_count <= 100)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_as_ci;

-- 0003_ai.down.sql
DROP TABLE ai_daily_usage;
ALTER TABLE users DROP COLUMN ai_consent_granted_at;
```

Migración `0003_ai.up.sql` / `.down.sql`.

## Risks / Trade-offs

- **Envío de imágenes de personas a un tercero** → consentimiento explícito y revocable, solo la miniatura, sin metadatos, a petición y nunca en segundo plano. Se documenta en la memoria y en el texto de consentimiento.
- **Etiquetas inadecuadas o alucinadas** → nunca se aplican sin revisión; las reglas de validación descartan formatos raros.
- **Latencia de 10–20 s con 20 fotos** → indicador de progreso en el frontend; resultados por foto (una que falla no tumba las demás).
- **Coste** → límite diario por usuario y modelo configurable.
- **El límite diario cuenta también las fotos que fallan** en el proveedor (el contador se incrementa antes de llamar a la API) → aceptable: simplifica el control y el caso es raro.

## Migration Plan

Aplicar `0003_ai`. Sin `ANTHROPIC_API_KEY` configurada, `GET /api/v1/me` devuelve `aiAvailable: false` y el frontend oculta la funcionalidad.
