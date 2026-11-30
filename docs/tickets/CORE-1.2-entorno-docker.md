# CORE-1.2 · Entorno Docker completo: mysql, backend, frontend y perfil de test

| Campo | Valor |
|---|---|
| Estado | Pendiente |
| Tipo | Infraestructura |
| Historias | — (infraestructura) |
| Tarea | 1.2 de [`add-photo-library-core/tasks.md`](../../openspec/changes/add-photo-library-core/tasks.md) |
| Estimación | 0,5 h |
| Depende de | [CORE-1.1](CORE-1.1-estructura-repositorio.md) |

## Objetivo

Levantar toda la aplicación con un comando y tener una base de datos efímera para los tests de integración.

## Alcance

- Ampliar `compose.yaml`: `mysql:8.4` con healthcheck y volumen, `backend` (Go con `air`), `frontend` (Vite con proxy de `/api`).
- Perfil `test`: `mysql-test` (tmpfs) y `e2e` (Playwright), con `COOKIE_SECURE=false` y `APP_BASE_URL` igual al origen que usa Playwright (`http://frontend:5173`).
- Dockerfiles multi-stage (backend final en `distroless`).
- Ampliar el `Makefile` con `up`, `down`, `logs`, `migrate`, `e2e`, `lint`.

**Fuera de alcance:**

- Despliegue en producción (README, sección 2.4).

## Escenarios que se prueban primero (TDD)

_Ninguno: es un ticket de infraestructura sin comportamiento del producto._

## Diseño técnico

- El backend espera a que `mysql` esté sano y aplica migraciones al arrancar si `AUTO_MIGRATE=true`.
- Vite hace de proxy de `/api` al backend: mismo origen, sin CORS.

## Requisitos técnicos y de seguridad

- Ningún puerto de MySQL expuesto fuera de la red de Docker salvo en desarrollo.
- Sin secretos en el repositorio: `.env` ignorado.

## Tests

- `make up` levanta todo y `GET /api/v1/me` responde (cuando exista CORE-2.3).
- `make test` usa `mysql-test`.

## Criterio de cierre

`make up`, `make test` y `make down` funcionan desde cero en una máquina con solo Docker y `make`. Además, la definición de hecho común (ver [índice](README.md#definición-de-hecho)).
