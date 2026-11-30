# CORE-1.1 · Estructura del repositorio: backend hexagonal y frontend

| Campo | Valor |
|---|---|
| Estado | Pendiente |
| Tipo | Infraestructura |
| Historias | — (infraestructura) |
| Tarea | 1.1 de [`add-photo-library-core/tasks.md`](../../openspec/changes/add-photo-library-core/tasks.md) |
| Estimación | 0,5 h |
| Depende de | [CORE-1.0](CORE-1.0-harness-tdd.md) |

## Objetivo

Dejar el esqueleto de `backend/` y `frontend/` con la arquitectura de `AGENTS.md`, para que cada ticket siguiente solo añada piezas en su sitio.

## Alcance

- `backend/`: módulo Go, `cmd/api/main.go` (arranque vacío), `internal/{domain,app,ports,adapters,testing/fakes}`, `migrations/`, `queries/`.
- `.golangci.yml` con `depguard` que impone las dependencias entre capas (`domain` no importa nada del proyecto; `app` solo `domain` y `ports`; los `adapters` no se importan entre sí).
- `frontend/`: Vite + React 18 + Tailwind + Vitest + React Testing Library, con `src/{api,shared,features,routes}`.

**Fuera de alcance:**

- Ninguna funcionalidad: solo estructura y configuración.

## Escenarios que se prueban primero (TDD)

_Ninguno: es un ticket de infraestructura sin comportamiento del producto._

## Diseño técnico

- Estructura de carpetas exactamente como en [`AGENTS.md` §3 y §5](../../AGENTS.md).
- `make lint` ejecuta `golangci-lint` y ESLint en contenedor.

## Requisitos técnicos y de seguridad

- Ninguna dependencia de red en tiempo de test.
- ESLint con la regla que prohíbe `dangerouslySetInnerHTML` y el acceso a `localStorage`/`sessionStorage`.

## Tests

- `make tdd-baseline` en verde con los proyectos vacíos.
- `make lint` falla si un paquete de `domain` importa uno de `adapters` (comprobar con un import temporal fuera del repo).

## Criterio de cierre

`make lint` y `make tdd-baseline` en verde. Además, la definición de hecho común (ver [índice](README.md#definición-de-hecho)).
