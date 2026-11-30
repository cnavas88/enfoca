# CORE-1.4 · sqlc y configuración por variables de entorno

| Campo | Valor |
|---|---|
| Estado | Pendiente |
| Tipo | Backend |
| Historias | — (infraestructura) |
| Tarea | 1.4 de [`add-photo-library-core/tasks.md`](../../openspec/changes/add-photo-library-core/tasks.md) |
| Estimación | 0,5 h |
| Depende de | [CORE-1.3](CORE-1.3-migracion-inicial.md) |

## Objetivo

Tener el acceso a datos tipado y la configuración centralizada antes de los casos de uso.

## Alcance

- `sqlc.yaml` (motor `mysql`, driver `go-sql-driver/mysql`) que genera en `internal/adapters/mysql`.
- Carga de configuración en `cmd/api`: `DATABASE_URL`, `APP_BASE_URL`, `DATA_DIR`, `COOKIE_SECURE`, `AUTO_MIGRATE`, `BLUR_THRESHOLD`, `ANTHROPIC_API_KEY`, `ANTHROPIC_MODEL`.

**Fuera de alcance:**

- Queries concretas: cada ticket añade las suyas.

## Escenarios que se prueban primero (TDD)

_Ninguno: es un ticket de infraestructura sin comportamiento del producto._

## Diseño técnico

- La configuración se valida al arrancar y se pasa por parámetro (sin variables globales).
- DSN con `parseTime=true&loc=UTC&time_zone=%27%2B00%3A00%27`.

## Requisitos técnicos y de seguridad

- Ningún secreto en los logs al arrancar.

## Tests

- Unitario de la carga de configuración: valores por defecto y errores por variable obligatoria ausente (cita el escenario del primer ticket que la usa, CORE-2.2).

## Criterio de cierre

`sqlc generate` sin errores en contenedor y el backend arranca con la configuración de `compose.yaml`. Además, la definición de hecho común (ver [índice](README.md#definición-de-hecho)).
