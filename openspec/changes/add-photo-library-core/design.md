## Context

Proyecto nuevo, sin código previo. Backend Go con API REST bajo `/api/v1`, SPA React servida por Vite en desarrollo y **MySQL 8.4 LTS**. **Todo se ejecuta en Docker**, tanto el desarrollo como las pruebas: en la máquina solo hacen falta Docker, Docker Compose y `make`. Las imágenes son datos personales (a menudo de terceros), así que el diseño prioriza que **sea imposible por construcción** que un usuario llegue a datos de otro, aunque se olvide una comprobación en un handler concreto.

Presupuesto: ~17,75 h para todo el change (incluido el harness TDD), lo que obliga a elegir siempre la opción más simple que cumpla los requisitos de seguridad. Por eso la autenticación es mínima: registro, login y logout, sin envío de emails.

## Goals / Non-Goals

**Goals**
- Aislamiento entre usuarios garantizado en la capa de datos, no solo en los handlers.
- Autenticación mínima pero resistente a los ataques habituales: fuerza bruta, robo de token por XSS, fijación de sesión y CSRF.
- Subida de imágenes que no pueda tumbar el servidor (tamaño, número de ficheros, bombas de descompresión) ni filtrar metadatos sensibles.

**Non-Goals**
- Escalado horizontal, CDN, almacenamiento en S3 (la interfaz `Storage` lo deja preparado, pero no se implementa).
- Procesamiento asíncrono con colas: el MVP procesa la subida dentro de la petición.
- Envío de emails (verificación de cuenta, recuperación de contraseña): no hay SMTP en el proyecto.
- Cuotas y máximos por usuario (fotos, carpetas, etiquetas por foto): a la escala del TFM no compensan su coste.

## Decisions

### Arquitectura hexagonal con gorilla/mux

El backend separa `domain` (reglas puras), `app` (casos de uso), `ports` (interfaces) y `adapters` (HTTP con `gorilla/mux`, MySQL con sqlc, disco, imágenes, argon2id). Las dependencias van siempre hacia dentro y solo `cmd/api` cablea; `depguard` lo comprueba en `make lint`. Así los casos de uso se prueban con fakes en memoria, sin base de datos ni HTTP, que es lo que hace viable el TDD por escenarios. Estructura, reglas y contrato JSON en `AGENTS.md`.

### Sesión con cookie opaca en lugar de JWT

Token aleatorio de 32 bytes (`crypto/rand`) en la cookie `enfoca_session` (`HttpOnly`, `Secure`, `SameSite=Lax`, `Path=/`). En BD se guarda `sha256(token)`, nunca el token, así que un volcado de la BD no permite suplantar a nadie. Ventajas frente a JWT: el logout invalida de verdad (es un `DELETE`) y JavaScript no puede leer el token (mitiga XSS). Coste: una consulta por petición, irrelevante a esta escala.

Caducidad fija: `expires_at = created_at + 30 días`. No hay renovación por uso, así que no se escribe en BD en cada petición. El middleware busca la sesión con `token_hash = ? AND expires_at > NOW(6)`; si encuentra una caducada, la borra en ese momento, y el login borra además las sesiones caducadas del propio usuario. No hace falta ningún job de purga.

`COOKIE_SECURE` (por defecto `true`) permite quitar `Secure` en desarrollo y pruebas, donde Playwright entra por HTTP a un host que no es `localhost` y el navegador descartaría la cookie.

### argon2id para contraseñas

`golang.org/x/crypto/argon2` con parámetros OWASP (m=19 MiB, t=2, p=1), sal de 16 bytes, formato PHC (`$argon2id$v=19$m=19456,t=2,p=1$...`). Se elige frente a bcrypt porque bcrypt trunca a 72 bytes y nuestro máximo son 128 caracteres. Comparación con `subtle.ConstantTimeCompare`. No se iguala el tiempo de respuesta cuando el email no existe: el registro ya revela si un email tiene cuenta (`409`), así que no aportaría nada.

### Límite de intentos en memoria

Un mapa en memoria (protegido con `sync.Mutex`) guarda, por email normalizado, las horas de los logins fallidos de los últimos 15 minutos. Con 5 fallos, el login responde `429` con `Retry-After` sin comprobar la contraseña. Un login correcto limpia la entrada de ese email, y las entradas sin fallos recientes se descartan al consultarlas. Sin tabla, sin Redis y sin purga. Al reiniciar el backend se pierde el contador, y con varias réplicas cada una tendría el suyo: ambos aceptables con una sola instancia.

### Aislamiento en la capa de repositorio

Ninguna consulta de sqlc (motor `mysql`) sobre tablas de usuario existe sin `owner_id = ?` en el `WHERE`. Las firmas de los repositorios reciben siempre `ownerID uuid.UUID` como primer parámetro tras el `ctx`, y el handler lo obtiene **solo** del contexto que rellena el middleware de sesión (`auth.UserID(ctx)`). 
Las relaciones cruzadas también se protegen en BD: `photo_tags` y `photos.folder_id` usan **claves foráneas compuestas** con el propietario primero, `(owner_id, id)`, de modo que es imposible a nivel de esquema asociar la etiqueta o carpeta de un usuario a la foto de otro.

### 404 para lo ajeno

Los repositorios devuelven `ErrNotFound` tanto si el ID no existe como si pertenece a otro usuario (es la misma consulta con `owner_id`, así que no se puede distinguir). Los handlers lo traducen a `404 {"error":{"code":"not_found"}}`.

### Almacenamiento de ficheros

Interfaz `Storage { Put, Open, Delete }` con implementación en disco: `DATA_DIR/originals/<storage_key>` y `DATA_DIR/thumbnails/<storage_key>.jpg`, donde `storage_key` es un UUID aleatorio propio de cada foto (no su `id` ni el del usuario). Una sola clave para los dos ficheros: la ruta de la miniatura se deriva y no puede desemparejarse. El nombre original solo se guarda (saneado, máx. 255) como dato para mostrar, nunca en rutas. El directorio está fuera de lo que sirve el servidor web.

Entrega: `GET /api/v1/photos/{id}/original` y `/thumbnail` comprueban propietario y responden con `Content-Type` del tipo validado, `X-Content-Type-Options: nosniff` y `Content-Disposition: inline; filename="<saneado>"`. El original lleva `Cache-Control: private, no-store`; la miniatura, `Cache-Control: private, max-age=86400`, porque nunca cambia para un mismo ID y así el navegador no vuelve a descargar las 50 miniaturas de cada página al hacer scroll. `private` impide que la guarde cualquier caché compartida.

### Validación de imágenes

1. `http.MaxBytesReader` a 20 × 15 MB + margen para la petición entera.
2. Por fichero: leer los primeros 512 bytes y `http.DetectContentType` → solo `image/jpeg`, `image/png`, `image/webp`.
3. `image.DecodeConfig` antes de decodificar: si ancho × alto > 50.000.000 → rechazo (bomba de descompresión).
4. Decodificar, generar miniatura (lado largo 400 px, JPEG calidad 80). La miniatura nace sin metadatos por ser una recodificación.
5. EXIF: solo `DateTimeOriginal` y orientación. Las etiquetas GPS se ignoran y nunca llegan a la BD.

El original se guarda tal cual se subió (sin recodificar, para no perder calidad) y solo es accesible por su propietario.

### CSRF y cabeceras

`SameSite=Lax` bloquea el envío de la cookie en `POST` entre sitios; como segunda barrera, un middleware rechaza con `403` toda petición `POST/PUT/PATCH/DELETE` cuyo `Origin` no sea `APP_BASE_URL`. Cabeceras globales: `Content-Security-Policy: default-src 'self'; img-src 'self' blob:; frame-ancestors 'none'`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: same-origin`.

En desarrollo, Vite hace de proxy de `/api` al backend, así que frontend y API comparten origen y no hace falta CORS. En el perfil `test`, `APP_BASE_URL` apunta al origen por el que entra Playwright (`http://frontend:5173`) para que la comprobación de `Origin` no rechace sus peticiones.

### Borrar una carpeta sin perder fotos

En MySQL, una clave foránea compuesta `(owner_id, folder_id)` no puede usar `ON DELETE SET NULL`, porque intentaría poner también `owner_id` a NULL. La FK usa `ON DELETE RESTRICT` y el borrado se hace en una transacción: `UPDATE photos SET folder_id = NULL WHERE folder_id = ? AND owner_id = ?` y después `DELETE FROM folders WHERE id = ? AND owner_id = ?`. La garantía de esquema (no mezclar usuarios) se mantiene, y borrar una carpeta con fotos sin vaciarla antes falla de forma segura en lugar de perder datos.

### Galería paginada por cursor

Orden `sort_at DESC, id DESC`, donde `sort_at` es una columna generada `STORED` = `COALESCE(taken_at, created_at)`. Índices `(owner_id, sort_at, id)` para "Todas" y `(owner_id, folder_id, sort_at, id)` para una carpeta o "Sin carpeta" (`folder_id IS NULL`), de modo que ninguna de las dos vistas ordena en memoria. El filtro por etiquetas resuelve primero los IDs de foto con el índice cubriente `(owner_id, tag_id, photo_id)` de `photo_tags` (`GROUP BY photo_id HAVING COUNT(*) = n`). El cursor es opaco (base64 del par `sort_at`, `id`). 50 fotos por página. Más simple y estable que `OFFSET` cuando se suben o borran fotos entre páginas.

## Modelo de datos

MySQL 8.4, motor InnoDB, `utf8mb4`. Las convenciones son **obligatorias para todas las tablas** (también las de los changes opcionales) y están fijadas en `openspec/config.yaml`:

| Convención | Regla |
|---|---|
| **Identificadores** | Toda tabla tiene `id BINARY(16)` como clave primaria con un **UUIDv7** generado en Go (`github.com/google/uuid`, `uuid.NewV7()`). Es un UUID estándar, pero ordenado por tiempo: las inserciones van al final del índice clúster de InnoDB en lugar de caer en páginas al azar como con UUIDv4. Sigue sin ser predecible para un atacante: incluye 74 bits aleatorios y, además, un ID ajeno siempre responde `404`. No hay claves `AUTO_INCREMENT` ni claves primarias compuestas; las combinaciones que deben ser únicas van en un índice `UNIQUE`. Todas las referencias son UUID `BINARY(16)`. Para consultas manuales se usan `BIN_TO_UUID()` / `UUID_TO_BIN()`. |
| **Fechas de auditoría** | Toda tabla tiene `created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6)` y `updated_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6) ON UPDATE CURRENT_TIMESTAMP(6)`. Siempre en UTC: el DSN lleva `parseTime=true&loc=UTC&time_zone=%27%2B00%3A00%27`. El resto de fechas también son `DATETIME(6)` en UTC (no `TIMESTAMP`, que deja de funcionar en 2038 y depende de la zona horaria de la sesión). |
| **Valores fijos** | Una columna con un conjunto cerrado de valores es `ENUM` (p. ej. el tipo MIME). Si los valores cambian por configuración (por ejemplo el modelo de IA), es `VARCHAR`. |
| **Nombres descriptivos** | Tablas en plural y `snake_case`. Columnas que dicen qué contienen, sin abreviaturas: `storage_key` (no `key`), `token_hash` (no `token`), `original_filename` (no `name`). Las referencias se llaman `<entidad>_id` (`owner_id` para el propietario). Los booleanos empiezan por `is_`, las fechas terminan en `_at` (o `_date` si son solo fecha) y las medidas llevan su unidad (`width_px`, `size_bytes`). |
| **Índices** | (1) Clave primaria en `id`. (2) Toda columna `*_id` forma parte de un índice que permite buscar por ella; en las tablas de usuario el índice empieza por `owner_id` porque todas las consultas filtran por el propietario. (3) Índice en toda columna `ENUM`. (4) Índice en toda columna por la que se filtra, ordena, busca o purga. Nomenclatura: `uq_<tabla>_<columnas>`, `idx_<tabla>_<columnas>`, `fk_<tabla>_<referencia>`, `chk_<tabla>_<regla>`. |
| **Claves compuestas de aislamiento** | Las tablas de usuario tienen `UNIQUE (owner_id, id)` y las FK entre ellas son compuestas con **el propietario primero**: `(owner_id, folder_id) → folders(owner_id, id)`. Así MySQL rechaza mezclar datos de dos usuarios, y el mismo índice sirve a la FK y a las consultas (que siempre filtran por `owner_id`). |
| **Acciones de las FK** | Siempre explícitas. `ON DELETE RESTRICT` hacia `users` en los datos de usuario (borrar cuentas está fuera de alcance) y `ON DELETE CASCADE` solo donde el hijo no tiene sentido sin el padre (sesiones, tokens, `photo_tags`, sugerencias). |
| **CHECK** | Las reglas de la spec que dependen solo de la propia fila se repiten como `CHECK` (MySQL 8.0.16+ las aplica): longitudes, rangos, formatos y fechas coherentes. Es defensa en profundidad: un bug, una migración o un SQL manual no pueden guardar datos inválidos. Las comparaciones de mayúsculas usan `COLLATE utf8mb4_bin`, porque con la collation `_ci` de la columna `'Ada' = 'ada'` siempre es cierto. |
| **Datos secretos** | Ninguna contraseña ni token se guarda en claro. Las contraseñas se guardan con **argon2id** (hash con sal, formato PHC, en `VARCHAR(128) ascii_bin`). Los tokens de sesión se guardan como **SHA-256** (`BINARY(32)`). Es un hash de un solo sentido, no un cifrado reversible: aunque roben la BD y las claves del servidor no se pueden recuperar. Es lo que recomienda OWASP. |
| **Texto** | Collation por defecto `utf8mb4_0900_as_ci`: no distingue mayúsculas pero sí tildes, así que `Viajes` y `viajes` chocan pero `año` y `ano` no. Es una collation **NO PAD** (`'viajes'` y `'viajes '` son distintos), por eso los nombres llevan `CHECK (name = TRIM(name))`. |
| **Tipos ajustados** | Cada columna usa el tipo más pequeño que cubre el límite de la spec: `SMALLINT UNSIGNED` para los píxeles (JPEG y WebP no pasan de 65.535 px por lado), y `INT UNSIGNED` para el tamaño en bytes (máximo 15 MB). No hay columnas monetarias. |

En las tablas se omiten `id`, `created_at` y `updated_at`, que llevan **todas** como se ha descrito. El DDL completo está más abajo.

| Tabla | Columnas | Restricciones e índices |
|---|---|---|
| `users` | `email VARCHAR(254) NOT NULL`, `password_hash VARCHAR(128) ascii_bin NOT NULL` (argon2id) | `uq_users_email`; CHECK: email en minúsculas y sin espacios en los extremos, con formato `_@_`; hash con prefijo `$argon2id$` |
| `sessions` | `user_id → users ON DELETE CASCADE`, `token_hash BINARY(32)` (SHA-256), `expires_at` (creación + 30 días) | `uq_sessions_token_hash`, `idx_sessions_user_expires (user_id, expires_at)` (FK y borrado de las caducadas del usuario); CHECK `expires_at > created_at` |
| `folders` | `owner_id → users ON DELETE RESTRICT`, `name VARCHAR(60)` | `uq_folders_owner_id (owner_id, id)`, `uq_folders_owner_name (owner_id, name)`; CHECK: de 1 a 60 caracteres, sin espacios en los extremos, sin `/`, `\` ni caracteres de control |
| `photos` | `owner_id → users ON DELETE RESTRICT`, `folder_id NULL`, `storage_key BINARY(16)`, `original_filename VARCHAR(255)`, `mime_type ENUM('image/jpeg','image/png','image/webp')`, `size_bytes INT UNSIGNED`, `width_px SMALLINT UNSIGNED`, `height_px SMALLINT UNSIGNED`, `taken_at NULL`, `sort_at` generada `STORED` = `COALESCE(taken_at, created_at)` | `uq_photos_owner_id (owner_id, id)`, `uq_photos_storage_key`, `fk_photos_folder (owner_id, folder_id) → folders(owner_id, id) ON DELETE RESTRICT`, `idx_photos_owner_sort (owner_id, sort_at, id)`, `idx_photos_owner_folder_sort (owner_id, folder_id, sort_at, id)`, `idx_photos_owner_mime (owner_id, mime_type)`; CHECK: de 1 B a 15 MB, dimensiones > 0, como mucho 50 MP |
| `tags` | `owner_id → users ON DELETE RESTRICT`, `name VARCHAR(40)` | `uq_tags_owner_id (owner_id, id)`, `uq_tags_owner_name (owner_id, name)`; CHECK: de 1 a 40 caracteres, en minúsculas, solo letras, dígitos, espacio, `-` y `_` |
| `photo_tags` | `owner_id`, `photo_id`, `tag_id` | `uq_photo_tags_owner_photo_tag (owner_id, photo_id, tag_id)` (unicidad y FK de foto), `idx_photo_tags_owner_tag_photo (owner_id, tag_id, photo_id)` (FK de etiqueta y filtro por etiquetas, índice cubriente), `fk_photo_tags_photo (owner_id, photo_id) → photos(owner_id, id) ON DELETE CASCADE`, `fk_photo_tags_tag (owner_id, tag_id) → tags(owner_id, id) ON DELETE CASCADE` |

`owner_id` en `photo_tags` es una **desnormalización deliberada**. Técnicamente depende solo de `photo_id`, pero es lo que permite que las dos FK compuestas impidan asociar la foto de un usuario con la etiqueta de otro, y además resuelve el filtro por etiquetas sin join con `photos`. La fecha de subida de una foto es su `created_at` (en la API, `uploadedAt`). La miniatura no tiene columna propia: su ruta se deriva de `storage_key`.

**Contadores sin desnormalizar.** `photoCount` y `unfiledCount` se calculan con `COUNT` sobre índices que empiezan por `owner_id`. Con las bibliotecas de unos pocos miles de fotos que se esperan en el TFM cuesta milisegundos, y guardar contadores añadiría bloqueos y riesgo de desincronización.

### DDL de referencia (`0001_init.up.sql`)

```sql
CREATE TABLE users (
  id                BINARY(16)   NOT NULL,
  email             VARCHAR(254) NOT NULL,
  password_hash     VARCHAR(128) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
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
  expires_at   DATETIME(6)   NOT NULL,
  created_at   DATETIME(6)   NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  updated_at   DATETIME(6)   NOT NULL DEFAULT CURRENT_TIMESTAMP(6) ON UPDATE CURRENT_TIMESTAMP(6),
  PRIMARY KEY (id),
  UNIQUE KEY uq_sessions_token_hash (token_hash),
  KEY idx_sessions_user_expires (user_id, expires_at),
  CONSTRAINT fk_sessions_user FOREIGN KEY (user_id) REFERENCES users (id) ON DELETE CASCADE,
  CONSTRAINT chk_sessions_dates CHECK (expires_at > created_at)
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

`0001_init.down.sql` borra las tablas en orden inverso de dependencias: `photo_tags`, `tags`, `photos`, `folders`, `sessions` y `users`.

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
| `POST /api/v1/auth/login` | No | auth |
| `POST /api/v1/auth/logout` | Sí | auth |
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

El contrato OpenAPI completo (todos los endpoints, también los de los changes opcionales) está en [`docs/api/openapi.yaml`](../../../docs/api/openapi.yaml); la sección 4 del README muestra los tres principales.

## Risks / Trade-offs

- **Procesar la subida dentro de la petición** puede tardar varios segundos con 20 fotos grandes → se procesa fichero a fichero con límite de concurrencia 4 y timeout de escritura de 120 s. Aceptable para el MVP.
- **Límite de intentos en memoria** → se pierde al reiniciar y no se comparte entre réplicas; aceptable con una sola instancia.
- **El registro revela si un email ya tiene cuenta** (`409 email_taken`) → riesgo aceptado: sin envío de emails no hay forma sencilla de evitarlo.
- **Sin recuperación de contraseña** → quien la olvide pierde el acceso salvo intervención manual en la BD. Candidato a un change futuro junto con el envío de emails.
- **El original conserva su EXIF completo** (incluido GPS) en disco → solo lo descarga su propietario, que ya lo tenía. Quitar el EXIF exigiría recodificar y perder calidad. Documentado como riesgo aceptado.

## Migration Plan

Proyecto nuevo: una migración inicial `0001_init.up.sql` / `0001_init.down.sql` (golang-migrate, driver `mysql`) con todas las tablas. `make migrate` la aplica dentro del contenedor del backend, y el backend la aplica al arrancar si `AUTO_MIGRATE=true` (activado en el compose de desarrollo).

## Open Questions

- Ninguna bloqueante. Valores ajustables por configuración: tamaño máximo por fichero, número de intentos de login.
