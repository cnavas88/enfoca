> Presupuesto del change: **17,75 h**. Con TDD, los tests de cada funcionalidad se escriben dentro de su propia tarea (y su estimación los incluye): no hay tareas aparte de «escribir tests».

## 1. Infraestructura y base de datos

- [ ] 1.0 **Harness TDD** según el contrato de AGENTS.md §2 (los hooks y la skill de `.claude/` ya están configurados): `compose.yaml` con las herramientas `go` y `node`, `Makefile` con `test*`, `trace*` y `tdd-*`, `scripts/tdd.sh`, `scripts/trace-scenarios.mjs`, `scripts/tdd-report.mjs` y CI de GitHub Actions (specs, trazabilidad y tests). Se verifica con un ciclo de prueba baseline → red → green fuera del repo. Es la primera tarea de código y no pasa por el ciclo TDD, porque es lo que lo hace posible [0,75 h]
- [ ] 1.1 Estructura del repositorio según AGENTS.md: `backend/` hexagonal (Go module, `cmd/api`, `internal/{domain,app,ports,adapters,testing/fakes}`, `.golangci.yml` con `depguard` que impone las dependencias entre capas) y `frontend/` (Vite + React + Tailwind, Vitest) [0,5 h]
- [ ] 1.2 Todo en Docker: ampliar el `compose.yaml` de la tarea 1.0 con `mysql:8.4` (healthcheck), backend (Go con `air`) y frontend (Vite); perfil `test` con `mysql-test` (tmpfs) y `e2e` (Playwright), con `COOKIE_SECURE=false` y `APP_BASE_URL` del origen de Playwright; Dockerfiles multi-stage; ampliar el `Makefile` de la tarea 1.0 con `up`, `down`, `logs`, `migrate`, `e2e`, `lint`, todos vía `docker compose` [0,5 h]
- [ ] 1.3 Migración `0001_init` según el DDL de referencia de design.md (UUIDv7 `BINARY(16)`, `created_at`/`updated_at`, `ENUM`, claves compuestas con el propietario primero, `CHECK`, índices nombrados) y test de la migración que comprueba que los `CHECK` y las FK rechazan datos inválidos [0,75 h]
- [ ] 1.4 Configuración de sqlc (motor `mysql`, driver `go-sql-driver/mysql`) y carga de configuración por variables de entorno (`DATABASE_URL`, `APP_BASE_URL`, `DATA_DIR`, `COOKIE_SECURE`) [0,5 h]

## 2. Backend: autenticación

- [ ] 2.1 Paquete `password`: hash y verificación argon2id en formato PHC; reglas de 12–128 caracteres y distinta del email [0,5 h]
- [ ] 2.2 Registro (`201` + sesión, `409 email_taken`) y login con el limitador en memoria (5 fallos por email en 15 min → `429` con `Retry-After`) [1 h]
- [ ] 2.3 Sesiones: creación con cookie, middleware que rellena `auth.UserID(ctx)` con caducidad fija de 30 días (borra la caducada al encontrarla), logout y `GET /me` [0,5 h]
- [ ] 2.4 Middlewares transversales: cabeceras de seguridad, comprobación de `Origin`, logger sin secretos, límite de tamaño de cuerpo [0,5 h]

## 3. Backend: fotos, etiquetas y carpetas

- [ ] 3.1 Interfaz `Storage` con implementación en disco: una `storage_key` aleatoria por foto de la que se derivan las rutas del original y de la miniatura [0,5 h]
- [ ] 3.2 Subida multipart: validación por firma, tamaño y megapíxeles; miniatura JPEG 400 px; extracción de fecha EXIF sin GPS; respuesta `207` por fichero [1,75 h]
- [ ] 3.3 Galería con cursor y filtros `folder`, `folder=none`, `tags`; detalle; entrega de original (`no-store`) y miniatura (`private, max-age=86400`) con cabeceras seguras [1,5 h]
- [ ] 3.4 Borrado individual y en bloque (todo o nada) borrando también los ficheros [0,5 h]
- [ ] 3.5 Etiquetas: normalización, asignar/quitar en bloque, listado con recuento, borrado [1 h]
- [ ] 3.6 Carpetas: CRUD con unicidad sin mayúsculas, mover fotos en bloque, `unfiledCount` [1 h]

## 4. Frontend

- [ ] 4.1 Cliente de API con `fetch` (`credentials: 'same-origin'`), manejo global de `401` → `/login`, TanStack Query y rutas protegidas [0,75 h]
- [ ] 4.2 Pantallas de registro y login [0,5 h]
- [ ] 4.3 Galería: cuadrícula con scroll infinito, selección múltiple, estado vacío, barra lateral de carpetas y filtro de etiquetas [1,75 h]
- [ ] 4.4 Subida por arrastrar y soltar con validación en cliente, progreso y resultado por fichero [0,75 h]
- [ ] 4.5 Detalle de foto con etiquetas (autocompletado), carpeta, descarga y borrado; acciones en bloque desde la galería [1,25 h]

## 5. Calidad

- [ ] 5.1 **Suite de aislamiento A/B**: B recibe `404` o listado vacío en cada endpoint con datos de A [0,75 h]
- [ ] 5.2 Ampliar la CI de la tarea 1.0 (que ya valida specs, trazabilidad y `make test`) con `make lint`, `mysql-test` y `make e2e` [0,25 h]
