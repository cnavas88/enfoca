# CORE-1.0 · Harness TDD: ciclo, trazabilidad, informes y CI

| Campo | Valor |
|---|---|
| Estado | Pendiente |
| Tipo | Infraestructura |
| Historias | — (infraestructura) |
| Tarea | 1.0 de [`add-photo-library-core/tasks.md`](../../openspec/changes/add-photo-library-core/tasks.md) |
| Estimación | 0,75 h |
| Depende de | — |

## Objetivo

Montar las piezas que ejecutan el ciclo TDD y que los hooks de `.claude/` ya esperan. Sin este ticket no se puede escribir código del producto.

## Alcance

- `compose.yaml` con los servicios de herramientas `go` (`golang:1.23`) y `node` (`node:22-alpine`) en el perfil `tools`, ejecutados con el UID/GID del usuario y las cachés en `.cache/`.
- `Makefile` con `test`, `test-backend`, `test-frontend`, `trace`, `trace-coverage`, `tdd-baseline`, `tdd-red`, `tdd-green`, `tdd-refactor`, `tdd-status`.
- `scripts/tdd.sh`, `scripts/trace-scenarios.mjs`, `scripts/tdd-report.mjs` y `.github/workflows/ci.yml`.

**Fuera de alcance:**

- Servicios de la aplicación (mysql, backend, frontend): CORE-1.2.

## Escenarios que se prueban primero (TDD)

_Ninguno: es un ticket de infraestructura sin comportamiento del producto._

## Diseño técnico

- Seguir al pie de la letra el contrato de [`AGENTS.md` §2](../../AGENTS.md): fases, reglas de cada una y formato de `.tdd/state.json` (`phase`, `session_id`, `result`, `trace`, `report`, `at`).
- `test-backend` y `test-frontend` se omiten si aún no existen `backend/go.mod` o `frontend/package.json`, para que la suite de partida funcione con cero tests.
- Los informes van a `reports/tdd/` y el estado a `.tdd/`, ambos ignorados por git.

## Requisitos técnicos y de seguridad

- El ciclo no depende de nada instalado en la máquina salvo Docker, `make`, `bash` y `jq`.
- La CI ejecuta `openspec validate --strict` de cada change, `make trace-coverage` y `make test`.

## Tests

- Es la única pieza que no pasa por el ciclo TDD (es lo que lo hace posible). Se verifica fuera del repo con un módulo Go de prueba: `tdd-baseline` en verde, un test nuevo → `tdd-red` en rojo con informe, código → `tdd-green` en verde.
- Con un fixture: un test sin `// Scenario:` y otro con un escenario inexistente hacen fallar `make trace`.
- Simular la entrada del hook `tdd-guard.sh` en cada fase y comprobar que permite o bloquea según el contrato.

## Criterio de cierre

El ciclo de prueba funciona, `make trace` da 0 errores sobre el repo y la CI pasa en un PR. Además, la definición de hecho común (ver [índice](README.md#definición-de-hecho)).
