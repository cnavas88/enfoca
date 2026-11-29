> Presupuesto del change: **~25 h** (de 30 h totales del TFM). Estimación de cada tarea entre corchetes.

## 1. Infraestructura y base de datos (2,5 h)

- [ ] 1.1 Estructura del repositorio `backend/` (Go module, `cmd/api`, `internal/...`) y `frontend/` (Vite + React + Tailwind) [0,5 h]
- [ ] 1.2 Todo en Docker: `compose.yaml` con `mysql:8.4` (healthcheck), `mailpit`, backend (Go con `air`) y frontend (Vite); perfil `test` con `mysql-test` (tmpfs) y `e2e` (Playwright); Dockerfiles multi-stage; `Makefile` con `up`, `down`, `logs`, `migrate`, `test`, `e2e`, `lint`, todos vía `docker compose` [0,5 h]
- [ ] 1.3 Migración `0001_init` según el DDL de referencia de design.md (UUIDv7 `BINARY(16)`, `created_at`/`updated_at`, `ENUM`, claves compuestas con el propietario primero, `CHECK`, índices nombrados) y test de la migración que comprueba que los `CHECK` y las FK rechazan datos inválidos [1 h]
- [ ] 1.4 Configuración de sqlc (motor `mysql`, driver `go-sql-driver/mysql`) y carga de configuración por variables de entorno (`DATABASE_URL`, `APP_BASE_URL`, `DATA_DIR`, `SMTP_*`) [0,5 h]

## 2. Backend: autenticación (7 h)

- [ ] 2.1 Paquete `password`: hash y verificación argon2id en formato PHC, hash ficticio para tiempo constante, lista de 10.000 contraseñas comunes con `go:embed` [1 h]
- [ ] 2.2 Paquete `mail`: interfaz `Mailer`, implementación SMTP y fake en memoria; plantillas de texto de verificación, aviso de cuenta existente, recuperación y contraseña cambiada [1 h]
- [ ] 2.3 Registro con validación, anti-enumeración y envío de verificación; verificación y reenvío de email con tokens hasheados de un solo uso [1,5 h]
- [ ] 2.4 Login con límite de intentos (`auth_attempts`), creación de sesión y cookie; middleware de sesión que rellena `auth.UserID(ctx)` con caducidad por inactividad y absoluta [1,5 h]
- [ ] 2.5 Logout, logout-all y `GET /me` [0,5 h]
- [ ] 2.6 Forgot/reset password: token de 1 h, revocación de todas las sesiones, email de aviso [1 h]
- [ ] 2.7 Middlewares transversales: cabeceras de seguridad, comprobación de `Origin`, logger sin secretos, límite de tamaño de cuerpo; job horario de retención (`auth_attempts` > 24 h, tokens y sesiones caducados) [0,5 h]

## 3. Backend: fotos, etiquetas y carpetas (7 h)

- [ ] 3.1 Interfaz `Storage` con implementación en disco: una `storage_key` aleatoria por foto de la que se derivan las rutas del original y de la miniatura [0,5 h]
- [ ] 3.2 Subida multipart: validación por firma, tamaño, megapíxeles y cuota (con `SELECT … FOR UPDATE` sobre el propietario para evitar carreras); miniatura JPEG 400 px; extracción de fecha EXIF sin GPS; respuesta `207` por fichero [2 h]
- [ ] 3.3 Galería con cursor y filtros `folder`, `folder=none`, `tags`; detalle; entrega de original y miniatura con cabeceras seguras [1,5 h]
- [ ] 3.4 Borrado individual y en bloque (todo o nada) borrando también los ficheros [0,5 h]
- [ ] 3.5 Etiquetas: normalización, asignar/quitar en bloque (límite de 30 por foto con bloqueo del propietario), listado con recuento, borrado [1,25 h]
- [ ] 3.6 Carpetas: CRUD con unicidad sin mayúsculas, límite de 100 (con bloqueo del propietario), mover fotos en bloque, `unfiledCount` [1,25 h]

## 4. Frontend (6 h)

- [ ] 4.1 Cliente de API con `fetch` (`credentials: 'same-origin'`), manejo global de `401` → `/login`, TanStack Query y rutas protegidas [0,75 h]
- [ ] 4.2 Pantallas de registro, "revisa tu correo", verificación, login, he olvidado mi contraseña y restablecer contraseña [1,5 h]
- [ ] 4.3 Galería: cuadrícula con scroll infinito, selección múltiple, estado vacío, barra lateral de carpetas y filtro de etiquetas [1,75 h]
- [ ] 4.4 Subida por arrastrar y soltar con validación en cliente, progreso y resultado por fichero [0,75 h]
- [ ] 4.5 Detalle de foto con etiquetas (autocompletado), carpeta, descarga y borrado; acciones en bloque desde la galería [1,25 h]

## 5. Calidad (2,5 h)

- [ ] 5.1 Tests unitarios de `password`, normalización de etiquetas y validación de imágenes (incluida la bomba de descompresión y el fichero con extensión falsa) [0,5 h]
- [ ] 5.2 Tests de integración de auth contra el servicio `mysql-test` del compose (`make test`): registro, anti-enumeración, verificación, bloqueo por intentos, caducidad de sesión, logout-all, reset [1 h]
- [ ] 5.3 **Suite de aislamiento A/B**: B recibe `404` o listado vacío en cada endpoint con datos de A, más el test que compara las rutas del router con las cubiertas [0,75 h]
- [ ] 5.4 GitHub Actions que ejecuta los mismos `make lint` y `make test` (todo en Docker) en cada pull request [0,25 h]
