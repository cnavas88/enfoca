## Context

Proyecto nuevo, sin código previo. Backend Go con API REST bajo `/api/v1`, SPA React servida por Vite en desarrollo y **MySQL 8.4 LTS**. **Todo se ejecuta en Docker**, tanto el desarrollo como las pruebas: en la máquina solo hacen falta Docker, Docker Compose y `make`. Las imágenes son datos personales (a menudo de terceros), así que el diseño prioriza que **sea imposible por construcción** que un usuario llegue a datos de otro, aunque se olvide una comprobación en un handler concreto.

Presupuesto: ~25 h para todo el change, lo que obliga a elegir siempre la opción más simple que cumpla los requisitos de seguridad.

## Goals / Non-Goals

**Goals**
- Aislamiento entre usuarios garantizado en la capa de datos, no solo en los handlers.
- Autenticación sencilla de usar pero resistente a los ataques habituales: fuerza bruta, enumeración de cuentas, robo de token por XSS, fijación de sesión y CSRF.
- Subida de imágenes que no pueda tumbar el servidor (tamaño, número de ficheros, bombas de descompresión) ni filtrar metadatos sensibles.

**Non-Goals**
- Escalado horizontal, CDN, almacenamiento en S3 (la interfaz `Storage` lo deja preparado, pero no se implementa).
- Procesamiento asíncrono con colas: el MVP procesa la subida dentro de la petición.

## Decisions

### Sesión con cookie opaca en lugar de JWT

Token aleatorio de 32 bytes (`crypto/rand`) en la cookie `enfoca_session` (`HttpOnly`, `Secure`, `SameSite=Lax`, `Path=/`). En BD se guarda `sha256(token)`, nunca el token, así que un volcado de la BD no permite suplantar a nadie. Ventajas frente a JWT: el logout invalida de verdad, "cerrar todas las sesiones" es un `DELETE FROM sessions WHERE user_id = ?`, y JavaScript no puede leer el token (mitiga XSS). Coste: una consulta por petición, irrelevante a esta escala.

Caducidad: `last_seen_at` se actualiza como mucho una vez cada 5 minutos; la sesión expira si `now - last_seen_at > 7 días` o `now - created_at > 30 días`.

### argon2id para contraseñas

`golang.org/x/crypto/argon2` con parámetros OWASP (m=19 MiB, t=2, p=1), sal de 16 bytes, formato PHC (`$argon2id$v=19$m=19456,t=2,p=1$...`). Sustituye a bcrypt porque bcrypt trunca a 72 bytes y nuestro máximo son 128 caracteres. Comparación con `subtle.ConstantTimeCompare`. Cuando el email no existe se verifica contra un hash ficticio precalculado para igualar tiempos.

### Lista de contraseñas comunes embebida

Fichero con las 10.000 contraseñas más comunes embebido con `go:embed` y cargado en un `map` al arrancar. Sin llamadas a servicios externos (HIBP) para no depender de la red.

### Tokens de email en una sola tabla

`email_tokens(token_purpose ∈ {verify_email, reset_password})`, con `token_hash`, `expires_at` y `used_at`. Consumir un token es un `UPDATE email_tokens SET used_at = NOW(6) WHERE token_hash = ? AND token_purpose = ? AND used_at IS NULL AND expires_at > NOW(6)`. Solo si afecta a exactamente 1 fila se lee su `user_id` (MySQL no tiene `RETURNING`). Así el token es de un solo uso sin condiciones de carrera: de dos peticiones simultáneas, solo una consigue la fila. Pedir un token nuevo invalida los anteriores del mismo propósito.

### Límite de frecuencia en MySQL

Tabla `auth_attempts(attempt_type, email, ip_address, created_at)`; antes de verificar la contraseña se cuentan los `login_failed` de los últimos 15 minutos por email y por IP. Se evita Redis (un servicio más que montar) a cambio de una consulta indexada. El reenvío de verificación y la recuperación usan la misma tabla con su propio `attempt_type`.

### Aislamiento en la capa de repositorio

Ninguna consulta de sqlc (motor `mysql`) sobre tablas de usuario existe sin `owner_id = ?` en el `WHERE`. Las firmas de los repositorios reciben siempre `ownerID uuid.UUID` como primer parámetro tras el `ctx`, y el handler lo obtiene **solo** del contexto que rellena el middleware de sesión (`auth.UserID(ctx)`). Revisión en CI: un test recorre `queries/*.sql` y falla si una consulta sobre `photos`, `tags`, `folders` o `photo_tags` no contiene `owner_id`.

Las relaciones cruzadas también se protegen en BD: `photo_tags` y `photos.folder_id` usan **claves foráneas compuestas** con el propietario primero, `(owner_id, id)`, de modo que es imposible a nivel de esquema asociar la etiqueta o carpeta de un usuario a la foto de otro.

### 404 para lo ajeno

Los repositorios devuelven `ErrNotFound` tanto si el ID no existe como si pertenece a otro usuario (es la misma consulta con `owner_id`, así que no se puede distinguir). Los handlers lo traducen a `404 {"error":{"code":"not_found"}}`.

### Almacenamiento de ficheros

Interfaz `Storage { Put, Open, Delete }` con implementación en disco: `DATA_DIR/originals/<storage_key>` y `DATA_DIR/thumbnails/<storage_key>.jpg`, donde `storage_key` es un UUID aleatorio propio de cada foto (no su `id` ni el del usuario). Una sola clave para los dos ficheros: la ruta de la miniatura se deriva y no puede desemparejarse. El nombre original solo se guarda (saneado, máx. 255) como dato para mostrar, nunca en rutas. El directorio está fuera de lo que sirve el servidor web.

Entrega: `GET /api/v1/photos/{id}/original` y `/thumbnail` comprueban propietario y responden con `Content-Type` del tipo validado, `X-Content-Type-Options: nosniff`, `Cache-Control: private, no-store` y `Content-Disposition: inline; filename="<saneado>"`.

### Validación de imágenes

1. `http.MaxBytesReader` a 20 × 15 MB + margen para la petición entera.
2. Por fichero: leer los primeros 512 bytes y `http.DetectContentType` → solo `image/jpeg`, `image/png`, `image/webp`.
3. `image.DecodeConfig` antes de decodificar: si ancho × alto > 50.000.000 → rechazo (bomba de descompresión).
4. Decodificar, generar miniatura (lado largo 400 px, JPEG calidad 80). La miniatura nace sin metadatos por ser una recodificación.
5. EXIF: solo `DateTimeOriginal` y orientación. Las etiquetas GPS se ignoran y nunca llegan a la BD.

El original se guarda tal cual se subió (sin recodificar, para no perder calidad) y solo es accesible por su propietario.

### Correo

Interfaz `Mailer { Send(ctx, to, subject, body) }` con implementación SMTP (`net/smtp`) y otra en memoria para tests. En desarrollo apunta a Mailpit (`localhost:1025`, UI en `:8025`). Los enlaces usan `APP_BASE_URL` y llevan el token en el fragmento o la query de una ruta del frontend (`/verify-email?token=...`, `/reset-password?token=...`), que lo envía por `POST` al backend.

### CSRF y cabeceras

`SameSite=Lax` bloquea el envío de la cookie en `POST` entre sitios; como segunda barrera, un middleware rechaza con `403` toda petición `POST/PUT/PATCH/DELETE` cuyo `Origin` no sea `APP_BASE_URL`. Cabeceras globales: `Content-Security-Policy: default-src 'self'; img-src 'self' blob:; frame-ancestors 'none'`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: same-origin`.

En desarrollo, Vite hace de proxy de `/api` al backend, así que frontend y API comparten origen y no hace falta CORS.

### Borrar una carpeta sin perder fotos

En MySQL, una clave foránea compuesta `(owner_id, folder_id)` no puede usar `ON DELETE SET NULL`, porque intentaría poner también `owner_id` a NULL. La FK usa `ON DELETE RESTRICT` y el borrado se hace en una transacción: `UPDATE photos SET folder_id = NULL WHERE folder_id = ? AND owner_id = ?` y después `DELETE FROM folders WHERE id = ? AND owner_id = ?`. La garantía de esquema (no mezclar usuarios) se mantiene, y borrar una carpeta con fotos sin vaciarla antes falla de forma segura en lugar de perder datos.

### Galería paginada por cursor

Orden `sort_at DESC, id DESC`, donde `sort_at` es una columna generada `STORED` = `COALESCE(taken_at, created_at)`. Índices `(owner_id, sort_at, id)` para "Todas" y `(owner_id, folder_id, sort_at, id)` para una carpeta o "Sin carpeta" (`folder_id IS NULL`), de modo que ninguna de las dos vistas ordena en memoria. El filtro por etiquetas resuelve primero los IDs de foto con el índice cubriente `(owner_id, tag_id, photo_id)` de `photo_tags` (`GROUP BY photo_id HAVING COUNT(*) = n`). El cursor es opaco (base64 del par `sort_at`, `id`). 50 fotos por página. Más simple y estable que `OFFSET` cuando se suben o borran fotos entre páginas.

### Límites sin condiciones de carrera

La cuota (2.000 fotos o 2 GB), el máximo de 100 carpetas y el de 30 etiquetas por foto se comprueban con `COUNT`/`SUM` y después se inserta. Con dos peticiones simultáneas, las dos podrían pasar la comprobación. Para evitarlo, toda operación que comprueba un límite abre una transacción y bloquea primero la fila del propietario (`SELECT id FROM users WHERE id = ? FOR UPDATE`). Así las operaciones de un mismo usuario se ejecutan en serie y las de usuarios distintos no se bloquean entre sí. En la subida, el bloqueo se toma después de procesar las imágenes (que es lo lento) y solo dura la comprobación y los `INSERT`.

### Retención de datos

Un job dentro del backend, cada hora, borra los `auth_attempts` de más de 24 h (contienen emails, incluso de personas sin cuenta, e IPs), los `email_tokens` caducados hace más de 7 días y las `sessions` caducadas. Cada borrado usa su índice por fecha (`idx_*_created_at` / `idx_*_expires_at`) y va en lotes de 1.000 para no bloquear la tabla. Es minimización de datos (RGPD), y además evita que estas tablas crezcan sin límite.

## Modelo de datos

MySQL 8.4, motor InnoDB, `utf8mb4`. Las convenciones son **obligatorias para todas las tablas** (también las de los changes opcionales) y están fijadas en `openspec/config.yaml`:

| Convención | Regla |
|---|---|
| **Identificadores** | Toda tabla tiene `id BINARY(16)` como clave primaria con un **UUIDv7** generado en Go (`github.com/google/uuid`, `uuid.NewV7()`). Es un UUID estándar, pero ordenado por tiempo: las inserciones van al final del índice clúster de InnoDB en lugar de caer en páginas al azar como con UUIDv4. Sigue sin ser predecible para un atacante: incluye 74 bits aleatorios y, además, un ID ajeno siempre responde `404`. No hay claves `AUTO_INCREMENT` ni claves primarias compuestas; las combinaciones que deben ser únicas van en un índice `UNIQUE`. Todas las referencias son UUID `BINARY(16)`. Para consultas manuales se usan `BIN_TO_UUID()` / `UUID_TO_BIN()`. |
| **Fechas de auditoría** | Toda tabla tiene `created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6)` y `updated_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6) ON UPDATE CURRENT_TIMESTAMP(6)`. Siempre en UTC: el DSN lleva `parseTime=true&loc=UTC&time_zone=%27%2B00%3A00%27`. El resto de fechas también son `DATETIME(6)` en UTC (no `TIMESTAMP`, que deja de funcionar en 2038 y depende de la zona horaria de la sesión). |
| **Valores fijos** | Una columna con un conjunto cerrado de valores es `ENUM` (tipo de token, tipo de intento, tipo MIME). Si los valores cambian por configuración (por ejemplo el modelo de IA), es `VARCHAR`. |
| **Nombres descriptivos** | Tablas en plural y `snake_case`. Columnas que dicen qué contienen, sin abreviaturas: `storage_key` (no `key`), `ip_address` (no `ip`), `attempt_type` (no `kind`). Las referencias se llaman `<entidad>_id` (`owner_id` para el propietario). Los booleanos empiezan por `is_`, las fechas terminan en `_at` (o `_date` si son solo fecha) y las medidas llevan su unidad (`width_px`, `size_bytes`). |
| **Índices** | (1) Clave primaria en `id`. (2) Toda columna `*_id` forma parte de un índice que permite buscar por ella; en las tablas de usuario el índice empieza por `owner_id` porque todas las consultas filtran por el propietario. (3) Índice en toda columna `ENUM`. (4) Índice en toda columna por la que se filtra, ordena, busca o purga. Nomenclatura: `uq_<tabla>_<columnas>`, `idx_<tabla>_<columnas>`, `fk_<tabla>_<referencia>`, `chk_<tabla>_<regla>`. |
| **Claves compuestas de aislamiento** | Las tablas de usuario tienen `UNIQUE (owner_id, id)` y las FK entre ellas son compuestas con **el propietario primero**: `(owner_id, folder_id) → folders(owner_id, id)`. Así MySQL rechaza mezclar datos de dos usuarios, y el mismo índice sirve a la FK y a las consultas (que siempre filtran por `owner_id`). |
| **Acciones de las FK** | Siempre explícitas. `ON DELETE RESTRICT` hacia `users` en los datos de usuario (borrar cuentas está fuera de alcance) y `ON DELETE CASCADE` solo donde el hijo no tiene sentido sin el padre (sesiones, tokens, `photo_tags`, sugerencias). |
| **CHECK** | Las reglas de la spec que dependen solo de la propia fila se repiten como `CHECK` (MySQL 8.0.16+ las aplica): longitudes, rangos, formatos y fechas coherentes. Es defensa en profundidad: un bug, una migración o un SQL manual no pueden guardar datos inválidos. Las comparaciones de mayúsculas usan `COLLATE utf8mb4_bin`, porque con la collation `_ci` de la columna `'Ada' = 'ada'` siempre es cierto. |
| **Datos secretos** | Ninguna contraseña ni token se guarda en claro. Las contraseñas se guardan con **argon2id** (hash con sal, formato PHC, en `VARCHAR(128) ascii_bin`). Los tokens de sesión y de email se guardan como **SHA-256** (`BINARY(32)`). Es un hash de un solo sentido, no un cifrado reversible: aunque roben la BD y las claves del servidor no se pueden recuperar. Es lo que recomienda OWASP. |
| **Texto** | Collation por defecto `utf8mb4_0900_as_ci`: no distingue mayúsculas pero sí tildes, así que `Viajes` y `viajes` chocan pero `año` y `ano` no. Es una collation **NO PAD** (`'viajes'` y `'viajes '` son distintos), por eso los nombres llevan `CHECK (name = TRIM(name))`. |
| **Tipos ajustados** | Cada columna usa el tipo más pequeño que cubre el límite de la spec: `SMALLINT UNSIGNED` para los píxeles (JPEG y WebP no pasan de 65.535 px por lado), `INT UNSIGNED` para el tamaño en bytes (máximo 15 MB) y `VARBINARY(16)` para las IP (IPv4 e IPv6 con `INET6_ATON`). No hay columnas monetarias. |

En las tablas se omiten `id`, `created_at` y `updated_at`, que llevan **todas** como se ha descrito. El DDL completo está más abajo.

| Tabla | Columnas | Restricciones e índices |
|---|---|---|
| `users` | `email VARCHAR(254) NOT NULL`, `password_hash VARCHAR(128) ascii_bin NOT NULL` (argon2id), `email_verified_at DATETIME(6) NULL` | `uq_users_email`; CHECK: email en minúsculas y sin espacios en los extremos, con formato `_@_`; hash con prefijo `$argon2id$` |
| `sessions` | `user_id → users ON DELETE CASCADE`, `token_hash BINARY(32)` (SHA-256), `last_seen_at`, `expires_at` (absoluta: creación + 30 días), `user_agent VARCHAR(255) NULL` (truncado en la aplicación), `ip_address VARBINARY(16) NULL` | `uq_sessions_token_hash`, `idx_sessions_user_id`, `idx_sessions_expires_at` (purga); CHECK `expires_at > created_at` |
| `email_tokens` | `user_id → users ON DELETE CASCADE`, `token_purpose ENUM('verify_email','reset_password')`, `token_hash BINARY(32)`, `expires_at`, `used_at NULL` | `uq_email_tokens_token_hash`, `idx_email_tokens_user_purpose (user_id, token_purpose)`, `idx_email_tokens_expires_at` (purga); CHECK de coherencia de fechas |
| `auth_attempts` | `attempt_type ENUM('login_failed','verification_resend','password_reset_request')`, `email VARCHAR(254)`, `ip_address VARBINARY(16)` | `idx_auth_attempts_type_email_created`, `idx_auth_attempts_type_ip_created`, `idx_auth_attempts_created_at` (purga) |
| `folders` | `owner_id → users ON DELETE RESTRICT`, `name VARCHAR(60)` | `uq_folders_owner_id (owner_id, id)`, `uq_folders_owner_name (owner_id, name)`; CHECK: de 1 a 60 caracteres, sin espacios en los extremos, sin `/`, `\` ni caracteres de control |
| `photos` | `owner_id → users ON DELETE RESTRICT`, `folder_id NULL`, `storage_key BINARY(16)`, `original_filename VARCHAR(255)`, `mime_type ENUM('image/jpeg','image/png','image/webp')`, `size_bytes INT UNSIGNED`, `width_px SMALLINT UNSIGNED`, `height_px SMALLINT UNSIGNED`, `taken_at NULL`, `sort_at` generada `STORED` = `COALESCE(taken_at, created_at)` | `uq_photos_owner_id (owner_id, id)`, `uq_photos_storage_key`, `fk_photos_folder (owner_id, folder_id) → folders(owner_id, id) ON DELETE RESTRICT`, `idx_photos_owner_sort (owner_id, sort_at, id)`, `idx_photos_owner_folder_sort (owner_id, folder_id, sort_at, id)`, `idx_photos_owner_mime (owner_id, mime_type)`; CHECK: de 1 B a 15 MB, dimensiones > 0, como mucho 50 MP |
| `tags` | `owner_id → users ON DELETE RESTRICT`, `name VARCHAR(40)` | `uq_tags_owner_id (owner_id, id)`, `uq_tags_owner_name (owner_id, name)`; CHECK: de 1 a 40 caracteres, en minúsculas, solo letras, dígitos, espacio, `-` y `_` |
| `photo_tags` | `owner_id`, `photo_id`, `tag_id` | `uq_photo_tags_owner_photo_tag (owner_id, photo_id, tag_id)` (unicidad y FK de foto), `idx_photo_tags_owner_tag_photo (owner_id, tag_id, photo_id)` (FK de etiqueta y filtro por etiquetas, índice cubriente), `fk_photo_tags_photo (owner_id, photo_id) → photos(owner_id, id) ON DELETE CASCADE`, `fk_photo_tags_tag (owner_id, tag_id) → tags(owner_id, id) ON DELETE CASCADE` |

`owner_id` en `photo_tags` es una **desnormalización deliberada**. Técnicamente depende solo de `photo_id`, pero es lo que permite que las dos FK compuestas impidan asociar la foto de un usuario con la etiqueta de otro, y además resuelve el filtro por etiquetas sin join con `photos`. La fecha de subida de una foto es su `created_at` (en la API, `uploadedAt`). La miniatura no tiene columna propia: su ruta se deriva de `storage_key`.

**Contadores sin desnormalizar.** `photoCount`, `unfiledCount` y la cuota se calculan con `COUNT` y `SUM` sobre índices que empiezan por `owner_id`. Con un máximo de 2.000 fotos por usuario cuesta milisegundos, y guardar contadores añadiría bloqueos y riesgo de desincronización.

### DDL de referencia (`0001_init.up.sql`)

```sql
CREATE TABLE users (
  id                BINARY(16)   NOT NULL,
  email             VARCHAR(254) NOT NULL,
  password_hash     VARCHAR(128) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
  email_verified_at DATETIME(6)  NULL,
  created_at        DATETIME(6)  NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  updated_at        DATETIME(6)  NOT NULL DEFAULT CURRENT_TIMESTAMP(6) ON UPDATE CURRENT_TIMESTAMP(6),
  PRIMARY KEY (id),
  UNIQUE KEY uq_users_email (email),
  CONSTRAINT chk_users_email_normalized CHECK (email COLLATE utf8mb4_bin = LOWER(TRIM(email)) COLLATE utf8mb4_bin),
  CONSTRAINT chk_users_email_format     CHECK (email LIKE '_%@_%'),
  CONSTRAINT chk_users_password_hash    CHECK (password_hash LIKE '$argon2id$%')
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_as_ci;

CREATE TABLE sessions (
  id           BINARY(16)    NOT NULL,
  user_id      BINARY(16)    NOT NULL,
  token_hash   BINARY(32)    NOT NULL,
  last_seen_at DATETIME(6)   NOT NULL,
  expires_at   DATETIME(6)   NOT NULL,
  user_agent   VARCHAR(255)  NULL,
  ip_address   VARBINARY(16) NULL,
  created_at   DATETIME(6)   NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  updated_at   DATETIME(6)   NOT NULL DEFAULT CURRENT_TIMESTAMP(6) ON UPDATE CURRENT_TIMESTAMP(6),
  PRIMARY KEY (id),
  UNIQUE KEY uq_sessions_token_hash (token_hash),
  KEY idx_sessions_user_id (user_id),
  KEY idx_sessions_expires_at (expires_at),
  CONSTRAINT fk_sessions_user FOREIGN KEY (user_id) REFERENCES users (id) ON DELETE CASCADE,
  CONSTRAINT chk_sessions_dates CHECK (expires_at > created_at AND last_seen_at >= created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_as_ci;

CREATE TABLE email_tokens (
  id            BINARY(16)  NOT NULL,
  user_id       BINARY(16)  NOT NULL,
  token_purpose ENUM('verify_email','reset_password') NOT NULL,
  token_hash    BINARY(32)  NOT NULL,
  expires_at    DATETIME(6) NOT NULL,
  used_at       DATETIME(6) NULL,
  created_at    DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  updated_at    DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6) ON UPDATE CURRENT_TIMESTAMP(6),
  PRIMARY KEY (id),
  UNIQUE KEY uq_email_tokens_token_hash (token_hash),
  KEY idx_email_tokens_user_purpose (user_id, token_purpose),
  KEY idx_email_tokens_expires_at (expires_at),
  CONSTRAINT fk_email_tokens_user FOREIGN KEY (user_id) REFERENCES users (id) ON DELETE CASCADE,
  CONSTRAINT chk_email_tokens_dates CHECK (expires_at > created_at AND (used_at IS NULL OR used_at >= created_at))
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_as_ci;

CREATE TABLE auth_attempts (
  id           BINARY(16)    NOT NULL,
  attempt_type ENUM('login_failed','verification_resend','password_reset_request') NOT NULL,
  email        VARCHAR(254)  NOT NULL,
  ip_address   VARBINARY(16) NOT NULL,
  created_at   DATETIME(6)   NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  updated_at   DATETIME(6)   NOT NULL DEFAULT CURRENT_TIMESTAMP(6) ON UPDATE CURRENT_TIMESTAMP(6),
  PRIMARY KEY (id),
  KEY idx_auth_attempts_type_email_created (attempt_type, email, created_at),
  KEY idx_auth_attempts_type_ip_created (attempt_type, ip_address, created_at),
  KEY idx_auth_attempts_created_at (created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_as_ci;

CREATE TABLE folders (
  id         BINARY(16)  NOT NULL,
  owner_id   BINARY(16)  NOT NULL,
  name       VARCHAR(60) NOT NULL,
  created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  updated_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6) ON UPDATE CURRENT_TIMESTAMP(6),
  PRIMARY KEY (id),
  UNIQUE KEY uq_folders_owner_id (owner_id, id),
  UNIQUE KEY uq_folders_owner_name (owner_id, name),
  CONSTRAINT fk_folders_owner FOREIGN KEY (owner_id) REFERENCES users (id) ON DELETE RESTRICT,
  CONSTRAINT chk_folders_name CHECK (
    CHAR_LENGTH(name) BETWEEN 1 AND 60
    AND name = TRIM(name)
    AND NOT REGEXP_LIKE(name, '[/\\\\[:cntrl:]]')
  )
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_as_ci;

CREATE TABLE photos (
  id                BINARY(16)        NOT NULL,
  owner_id          BINARY(16)        NOT NULL,
  folder_id         BINARY(16)        NULL,
  storage_key       BINARY(16)        NOT NULL,
  original_filename VARCHAR(255)      NOT NULL,
  mime_type         ENUM('image/jpeg','image/png','image/webp') NOT NULL,
  size_bytes        INT UNSIGNED      NOT NULL,
  width_px          SMALLINT UNSIGNED NOT NULL,
  height_px         SMALLINT UNSIGNED NOT NULL,
  taken_at          DATETIME(6)       NULL,
  created_at        DATETIME(6)       NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  updated_at        DATETIME(6)       NOT NULL DEFAULT CURRENT_TIMESTAMP(6) ON UPDATE CURRENT_TIMESTAMP(6),
  sort_at           DATETIME(6) GENERATED ALWAYS AS (COALESCE(taken_at, created_at)) STORED NOT NULL,
  PRIMARY KEY (id),
  UNIQUE KEY uq_photos_owner_id (owner_id, id),
  UNIQUE KEY uq_photos_storage_key (storage_key),
  KEY idx_photos_owner_sort (owner_id, sort_at, id),
  KEY idx_photos_owner_folder_sort (owner_id, folder_id, sort_at, id),
  KEY idx_photos_owner_mime (owner_id, mime_type),
  CONSTRAINT fk_photos_owner  FOREIGN KEY (owner_id) REFERENCES users (id) ON DELETE RESTRICT,
  CONSTRAINT fk_photos_folder FOREIGN KEY (owner_id, folder_id) REFERENCES folders (owner_id, id) ON DELETE RESTRICT,
  CONSTRAINT chk_photos_size       CHECK (size_bytes BETWEEN 1 AND 15728640),
  CONSTRAINT chk_photos_dimensions CHECK (width_px > 0 AND height_px > 0 AND width_px * height_px <= 50000000)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_as_ci;

CREATE TABLE tags (
  id         BINARY(16)  NOT NULL,
  owner_id   BINARY(16)  NOT NULL,
  name       VARCHAR(40) NOT NULL,
  created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  updated_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6) ON UPDATE CURRENT_TIMESTAMP(6),
  PRIMARY KEY (id),
  UNIQUE KEY uq_tags_owner_id (owner_id, id),
  UNIQUE KEY uq_tags_owner_name (owner_id, name),
  CONSTRAINT fk_tags_owner FOREIGN KEY (owner_id) REFERENCES users (id) ON DELETE RESTRICT,
  CONSTRAINT chk_tags_name CHECK (
    CHAR_LENGTH(name) BETWEEN 1 AND 40
    AND name COLLATE utf8mb4_bin = LOWER(TRIM(name)) COLLATE utf8mb4_bin
    AND REGEXP_LIKE(name, '^[\\p{L}\\p{N} _-]+$')
  )
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_as_ci;

CREATE TABLE photo_tags (
  id         BINARY(16)  NOT NULL,
  owner_id   BINARY(16)  NOT NULL,
  photo_id   BINARY(16)  NOT NULL,
  tag_id     BINARY(16)  NOT NULL,
  created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  updated_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6) ON UPDATE CURRENT_TIMESTAMP(6),
  PRIMARY KEY (id),
  UNIQUE KEY uq_photo_tags_owner_photo_tag (owner_id, photo_id, tag_id),
  KEY idx_photo_tags_owner_tag_photo (owner_id, tag_id, photo_id),
  CONSTRAINT fk_photo_tags_photo FOREIGN KEY (owner_id, photo_id) REFERENCES photos (owner_id, id) ON DELETE CASCADE,
  CONSTRAINT fk_photo_tags_tag   FOREIGN KEY (owner_id, tag_id)   REFERENCES tags (owner_id, id)   ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_as_ci;
```

`0001_init.down.sql` borra las tablas en orden inverso de dependencias: `photo_tags`, `tags`, `photos`, `folders`, `auth_attempts`, `email_tokens`, `sessions` y `users`.

Notas de implementación:
- **`created_at` lo envía siempre la aplicación** (la hora UTC de Go, la misma que va dentro del UUIDv7); el `DEFAULT` queda como red de seguridad. En `photos` es **obligatorio**: MySQL calcula la columna generada `sort_at` antes de aplicar el `DEFAULT CURRENT_TIMESTAMP(6)`, así que sin `created_at` explícito el `INSERT` falla con el error `1292`. Falla de forma ruidosa, nunca guarda una fecha errónea. Comprobado en MySQL 8.4.
- **CHECK y FK con acciones:** MySQL no permite `CHECK` sobre columnas usadas en FK con `CASCADE`. Por eso ninguna `CHECK` toca `owner_id`, `user_id`, `photo_id` ni `tag_id`.
- **Escapes en las expresiones regulares:** dentro de un literal SQL, `\\` es una barra invertida, así que `'[/\\\\[:cntrl:]]'` es la expresión `[/\\[:cntrl:]]`. Las expresiones usan ICU (MySQL 8), que admite `\p{L}`.
- **Prueba de la migración:** se valida en el servicio `mysql-test` con un test que inserta casos inválidos y espera el error `3819` (CHECK violada) o `1452` (FK).

### Entorno Docker (desarrollo y pruebas)

Requisito del proyecto: **todo se levanta y se prueba dentro de Docker**. En la máquina no hace falta instalar Go, Node ni MySQL.

| Servicio de `compose.yaml` | Imagen | Función |
|---|---|---|
| `mysql` | `mysql:8.4` | Base de datos de desarrollo, con volumen persistente y healthcheck |
| `mailpit` | `axllent/mailpit` | SMTP de pruebas (`:1025`) y web para ver los correos (`:8025`) |
| `backend` | `golang:1.23` (dev, recarga con `air`) / `distroless` (build final multi-stage) | API en `:8080`; espera a que `mysql` esté sano y aplica las migraciones al arrancar |
| `frontend` | `node:22-alpine` | Vite en `:5173`, con proxy de `/api` al backend |
| `mysql-test` | `mysql:8.4` con `tmpfs` (perfil `test`) | Base de datos efímera y rápida, solo para los tests de integración |
| `e2e` | `mcr.microsoft.com/playwright` (perfil `test`) | Tests end-to-end contra el stack levantado |

Comandos del `Makefile`, todos a través de `docker compose`:
- `make up` / `make down` / `make logs`: levantar, parar y ver el entorno completo.
- `make migrate`: aplicar las migraciones en el contenedor del backend.
- `make test`: levanta `mysql-test` y ejecuta `go test ./...` y `vitest` dentro de sus contenedores.
- `make e2e`: ejecuta Playwright en su contenedor.
- `make lint`: `golangci-lint` y ESLint en contenedor.

La CI de GitHub Actions ejecuta exactamente esos mismos `make`, así que lo que pasa en local pasa en CI. Los tests de integración usan el servicio `mysql-test` del compose en lugar de testcontainers, para no necesitar acceso al socket de Docker desde dentro de un contenedor.

## Mapa de endpoints

| Método y ruta | Auth | Capability |
|---|---|---|
| `POST /api/v1/auth/register` | No | auth |
| `POST /api/v1/auth/verify-email` | No | auth |
| `POST /api/v1/auth/resend-verification` | No | auth |
| `POST /api/v1/auth/login` | No | auth |
| `POST /api/v1/auth/logout` | Sí | auth |
| `POST /api/v1/auth/logout-all` | Sí | auth |
| `POST /api/v1/auth/forgot-password` | No | auth |
| `POST /api/v1/auth/reset-password` | No | auth |
| `GET /api/v1/me` | Sí | auth |
| `POST /api/v1/photos` (multipart) | Sí | photos |
| `GET /api/v1/photos?cursor=&folder=&tags=` | Sí | photos |
| `GET /api/v1/photos/{id}` | Sí | photos |
| `GET /api/v1/photos/{id}/original` · `/thumbnail` | Sí | photos |
| `DELETE /api/v1/photos/{id}` · `POST /api/v1/photos/bulk-delete` | Sí | photos |
| `GET /api/v1/tags` · `DELETE /api/v1/tags/{id}` | Sí | tags |
| `POST /api/v1/photos/tags` · `POST /api/v1/photos/untag` | Sí | tags |
| `GET/POST /api/v1/folders` · `PATCH/DELETE /api/v1/folders/{id}` | Sí | folders |
| `POST /api/v1/photos/move` | Sí | folders |

La especificación OpenAPI detallada se escribe en la sección 4 del README.

## Risks / Trade-offs

- **Procesar la subida dentro de la petición** puede tardar varios segundos con 20 fotos grandes → se procesa fichero a fichero con límite de concurrencia 4 y timeout de escritura de 120 s. Aceptable para el MVP.
- **Límite de frecuencia en MySQL** no es tan eficiente como Redis → irrelevante con pocos usuarios; la tabla se purga de filas de más de 24 h al arrancar y cada hora.
- **El original conserva su EXIF completo** (incluido GPS) en disco → solo lo descarga su propietario, que ya lo tenía. Quitar el EXIF exigiría recodificar y perder calidad. Documentado como riesgo aceptado.
- **Sin verificación del email no hay acceso** → si el SMTP falla el usuario queda bloqueado; se mitiga con el reenvío y con Mailpit en desarrollo.

## Migration Plan

Proyecto nuevo: una migración inicial `0001_init.up.sql` / `0001_init.down.sql` (golang-migrate, driver `mysql`) con todas las tablas. `make migrate` la aplica dentro del contenedor del backend, y el backend la aplica al arrancar si `AUTO_MIGRATE=true` (activado en el compose de desarrollo).

## Open Questions

- Ninguna bloqueante. Valores ajustables por configuración: cuota por usuario, tamaño máximo por fichero, número de intentos de login.
