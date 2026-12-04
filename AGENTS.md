# AGENTS.md · Enfoca

Instrucciones para cualquier asistente de código (Claude Code las carga desde `CLAUDE.md`). Aquí está la **arquitectura** y el **flujo de trabajo obligatorio**. El *qué* está en las specs; este fichero dice el *cómo*.

## 1. Mapa del proyecto

| Qué | Dónde |
|---|---|
| Requisitos verificables (fuente de verdad) | `openspec/changes/*/specs/<capability>/spec.md` (al archivar: `openspec/specs/`) |
| Diseño técnico, DDL, tareas con estimación | `openspec/changes/*/design.md`, `tasks.md` |
| Contrato de la API (OpenAPI 3.1, derivado de las specs) | `docs/api/openapi.yaml` |
| Diagramas C4 y decisiones de arquitectura (ADR) | `docs/arquitectura/` (un ADR nuevo por decisión que cambie; actualiza los diagramas en el mismo cambio) |
| Historias de usuario (backlog con estado) | `docs/historias/` (índice y reglas en su `README.md`) |
| Tickets de trabajo (uno por tarea de `tasks.md`) | `docs/tickets/` (índice, orden y definición de hecho en su `README.md`) |
| Principios de seguridad y convenciones | `openspec/config.yaml` |
| Documentación del TFM | `README.md`, `prompts.md` |
| Harness TDD | Configurado: `.claude/settings.json`, `.claude/hooks/`, `.claude/skills/tdd/`. Por construir (tarea 1.0 del core): `Makefile`, `compose.yaml`, `scripts/`, CI |

**Todo se ejecuta en Docker** a través del `Makefile` (`make help`). No se instalan Go, Node ni MySQL en la máquina.

> **Estado actual (Entrega 1):** solo documentación y configuración. No hay código del producto. **La primera tarea de código es la 1.0 (Harness TDD)**: hasta que exista `scripts/tdd.sh`, el hook de bloqueo está inactivo y no se escribe código del producto.

## 2. Flujo de trabajo obligatorio: TDD guiado por escenarios

Antes de crear o modificar código de producción, usa la skill **`/tdd`** y sigue su ciclo:

```
escenario en la spec ─► make tdd-baseline ─► test + make tdd-red ─► código + make tdd-green ─► (refactor + make tdd-green)
   (si falta: proponerlo     (verde; si rojo:      (debe FALLAR)          (toda la suite en verde)
    y pedir aprobación)       informe y parar)
```

- **Escenario primero.** Todo test cita al menos un escenario. Si el comportamiento no tiene escenario, se propone en la spec (`openspec validate --strict`) y se pide aprobación al usuario antes de escribir el test.
- **Suite de partida en verde.** Si `make tdd-baseline` sale en rojo, no se desarrolla: se muestra el informe de `reports/tdd/` al usuario.
- **Rojo antes que verde.** Un test nuevo que pasa sin código no prueba nada.
- **Refactor puro:** `make tdd-baseline` → `make tdd-refactor` → refactor → `make tdd-green`.
- El hook `.claude/hooks/tdd-guard.sh` bloquea editar código de producción fuera de las fases `red`/`green`/`refactor` de la sesión actual. **No edites `.tdd/`, no desactives el hook y no debilites tests para ponerlos en verde.**

### Trazabilidad test ↔ escenario

Justo encima de cada test, una línea por escenario cubierto, con la capability y el título **exacto** del escenario:

```go
// Scenario: access-control / Ver la foto de otro usuario
func TestGetPhoto_OtherOwnerIsNotFound(t *testing.T) { ... }
```
```js
// Scenario: auth / Acceso directo a la galería sin sesión
test('redirige a /login sin mostrar fotos', async () => { ... });
```

`make trace` (también en CI) falla si un test no cita escenario o cita uno inexistente. `make trace-coverage` lista los escenarios sin test.

### Contrato del harness (lo que construye la tarea 1.0)

Los hooks de `.claude/` ya están configurados y esperan estas piezas:

| Pieza | Qué hace |
|---|---|
| `compose.yaml` (perfil `tools`) | Servicios `go` (`golang:1.23`) y `node` (`node:22-alpine`) con el repo montado, ejecutados con el UID/GID del usuario y las cachés en `.cache/` (ignorada por git). |
| `Makefile` | `test`, `test-backend`, `test-frontend` (se omiten si aún no existen `backend/go.mod` o `frontend/package.json`), `trace`, `trace-coverage`, `tdd-baseline`, `tdd-red`, `tdd-green`, `tdd-refactor`, `tdd-status`. |
| `scripts/trace-scenarios.mjs` | Lee los `#### Scenario:` de `openspec/specs/` y `openspec/changes/*/specs/` (sin `archive`), recorre `backend/**/*_test.go`, `frontend/src/**/*.test.{js,jsx}` y `frontend/e2e/**/*.spec.js`, y falla si un test no tiene `// Scenario:` o cita uno inexistente. Ignora `TestMain`. Escribe la traza en JSON. |
| `scripts/tdd.sh <fase>` | Ejecuta la suite (`go test -json`, Vitest con reporter JSON) y la trazabilidad, aplica las reglas de cada fase y escribe `.tdd/state.json`. `baseline`: verde → `baseline`; rojo → `blocked` + informe. `red`: exige que algo falle (test o compilación) y trazabilidad correcta. `green`: exige todo en verde. `refactor`: exige verde. Las fases distintas de `baseline` exigen una suite de partida en verde en la misma sesión. |
| `scripts/tdd-report.mjs` | Genera `reports/tdd/<fecha>-<fase>.md`: resultado, tests en rojo con su escenario, paquetes que no compilan, problemas de trazabilidad y siguiente paso. |
| `.github/workflows/ci.yml` | En cada PR: `openspec validate --strict` de cada change, `make trace-coverage` y `make test` (después también `make lint`, `mysql-test` y `make e2e`). |

Contrato de estado que leen los hooks: `.tdd/session` (lo escribe el hook de `SessionStart` con el `session_id`) y `.tdd/state.json` con `{phase, session_id, result, trace, report, at}`, donde `phase` ∈ `baseline | red | green | refactor | blocked`. El hook `tdd-guard.sh` solo permite editar código de producción con `phase` ∈ `red | green | refactor` y el `session_id` de la sesión actual.

### Tests por capa

| Capa | Tipo de test | Dependencias |
|---|---|---|
| `domain` | Unitario | Ninguna |
| `app` (casos de uso) | Unitario | Fakes de los ports (`internal/testing/fakes`) |
| `adapters/http` | `httptest` contra el router | Casos de uso con fakes |
| `adapters/mysql` y migraciones | Integración | Servicio `mysql-test` |
| Frontend | Vitest + React Testing Library | `fetch` simulado |
| Recorridos completos | Playwright (`make e2e`, fuera del ciclo rápido) | Entorno levantado |

La suite de aislamiento entre usuarios (A/B) de `access-control` es obligatoria: todo endpoint nuevo con ID o listado se añade a ella en el mismo cambio.

## 3. Arquitectura del backend: hexagonal en Go con gorilla/mux

```
backend/
├── cmd/api/main.go          # composition root: lee config, crea adaptadores, cablea casos de uso y arranca HTTP
├── internal/
│   ├── domain/<contexto>/   # auth, photo, tag, folder: entidades, value objects, reglas y errores de dominio
│   ├── app/<contexto>/      # casos de uso (servicios de aplicación)
│   ├── ports/               # interfaces que necesita la aplicación
│   ├── adapters/
│   │   ├── http/            # gorilla/mux: router, handlers, middlewares, DTO JSON, mapeo de errores
│   │   ├── mysql/           # código generado por sqlc + implementaciones de los repositorios
│   │   ├── storage/disk/    # Storage en disco
│   │   ├── imaging/         # validación, EXIF, miniaturas, nitidez
│   │   ├── password/        # argon2id
│   │   └── tagger/claude/   # cliente de la API de Claude (change de IA)
│   └── testing/fakes/       # fakes en memoria de los ports
├── migrations/              # golang-migrate (.up.sql / .down.sql)
└── queries/                 # SQL para sqlc
```

**Reglas de dependencias** (se vigilan con `depguard` en `golangci-lint`, `make lint`):
- `domain` no importa nada del proyecto ni librerías de infraestructura (ni `net/http`, ni `database/sql`).
- `app` importa solo `domain` y `ports`.
- `ports` declara interfaces con tipos de `domain`.
- `adapters/*` implementan `ports` y llaman a `app`; nunca se importan entre sí.
- Solo `cmd/api` conoce a todos y hace el cableado. Nada de variables globales ni `init()` con efectos.

**Ports previstos:** repositorios (`UserRepository`, `SessionRepository`, `PhotoRepository`, `TagRepository`, `FolderRepository`), `Storage`, `ImageProcessor`, `PasswordHasher`, `Clock`, `IDGenerator` (UUIDv7), `LoginLimiter`, `Tagger`. El tiempo y los IDs se inyectan siempre, para que los tests sean deterministas.

**Errores:** el dominio define errores tipados (`ErrNotFound`, `ErrValidation{Fields}`, `ErrConflict`, `ErrTooManyAttempts`…). Solo `adapters/http` los traduce a códigos HTTP y al sobre de error.

## 4. Contrato frontend ↔ backend: JSON

- Peticiones y respuestas con `Content-Type: application/json; charset=utf-8`, incluidos **todos los errores**:
  `{"error": {"code": "<snake_case>", "message": "<texto>", "fields": [{"field", "rule"}]}}`.
- **Excepciones:** la subida de fotos (`multipart/form-data`, con respuesta JSON) y la entrega del original o la miniatura (bytes de imagen).
- Prefijo `/api/v1`, campos en `camelCase`, fechas ISO-8601 UTC, IDs UUID en texto.
- **DTO explícitos en `adapters/http`.** Nunca se serializa una entidad de dominio ni una fila de sqlc: así no se pueden filtrar `owner_id`, `password_hash`, `token_hash` ni `storage_key`. Los DTO de entrada no tienen campos de propietario: un `ownerId` en el cuerpo simplemente se ignora.
- Cuerpos JSON con tamaño máximo (`http.MaxBytesReader`); JSON mal formado → `400`; validación → `422` con `fields`.
- **El backend manda:** valida siempre todo, aunque el frontend ya lo haya validado.

## 5. Arquitectura del frontend: React + Vite (JavaScript)

```
frontend/src/
├── api/client.js            # ÚNICO punto que hace fetch: JSON, credentials 'same-origin', sobre de error, 401 → /login
├── shared/
│   ├── validation/          # validaciones previas, espejo de las reglas de la spec
│   └── limits.js            # todos los límites (12–128, 40, 60, 15 MB, 20 ficheros…) en un solo sitio, citando su spec
├── features/<auth|photos|tags|folders|ai>/   # componentes, hooks de TanStack Query y validación de cada funcionalidad
└── routes/                  # rutas públicas (login, registro) y protegidas
```

- Los componentes no llaman a `fetch`: usan hooks de `features/*` que usan `api/client.js`.
- **Validación previa** (formato, longitudes, tipo y tamaño de fichero, número de ficheros) para dar respuesta inmediata. Es comodidad, no seguridad: el error del backend siempre se muestra aunque el frontend crea que el dato era válido.

## 6. Seguridad (fotos de personas)

### Backend
- El propietario sale **solo** de la sesión: el middleware lo pone en el contexto y los handlers lo leen con `auth.UserID(ctx)`. `ownerID` es el primer parámetro tras `ctx` en casos de uso y repositorios, y toda consulta sobre datos de usuario filtra por `owner_id`.
- Ajeno = inexistente: `404 not_found` con el mismo cuerpo. Nunca `403` para recursos de otro usuario.
- Las imágenes solo salen por `GET /api/v1/photos/{id}/original|thumbnail`, con comprobación de propietario y las cabeceras de `access-control`.
- Logs sin contraseñas, tokens, cookies, cabeceras `Cookie`/`Set-Cookie` ni contenido de imágenes.

### Frontend: nunca exponer fotos ni datos de otros usuarios
- Solo se muestra lo que devuelve la API para la sesión actual. Las URLs de imagen son siempre `/api/v1/photos/{id}/thumbnail|original` (mismo origen, con la cookie); no se construyen URLs públicas, ni se guardan, ni se comparten.
- **Nada persistente en el navegador:** ni `localStorage`, ni `sessionStorage`, ni IndexedDB, ni Cache API para datos, tokens o imágenes. Las URLs `blob:` de la previsualización de subida se revocan (`URL.revokeObjectURL`) al terminar.
- **`queryClient.clear()` en logout, ante cualquier `401` y al cambiar de usuario**, para que otra persona en el mismo navegador no vea la caché de la anterior.
- Sin `dangerouslySetInnerHTML`, sin scripts, fuentes ni analíticas de terceros (la CSP es `'self'`), sin `console.log` de datos de usuario.
- Los mensajes de error no revelan nada de recursos ajenos: un `404` se muestra como «No encontrado».

## 7. Convenciones

- Artefactos y documentación en **español**; identificadores, rutas y código en **inglés**.
- Base de datos: las convenciones de `openspec/config.yaml` y del DDL de `design.md` (UUIDv7 `BINARY(16)`, `created_at`/`updated_at`, FK compuestas con el propietario primero, `CHECK`).
- Un commit o PR por tarea de `tasks.md`, con la suite en verde y `make trace` correcto.
- Si cambias el comportamiento, cambia antes la spec (y pide aprobación). Si cambias el diseño, actualiza `design.md` y el README.
