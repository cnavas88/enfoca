# ADR-0003 · Arquitectura hexagonal en el backend Go con gorilla/mux

- **Estado:** Aceptada
- **Fecha:** 2026-11-29
- **Relacionado:** [`design.md` del core](../../../openspec/changes/add-photo-library-core/design.md#arquitectura-hexagonal-con-gorillamux), [`AGENTS.md` §3](../../../AGENTS.md), [ADR-0016](0016-especificacion-y-tdd-guiado-por-escenarios.md)

## Contexto

Las reglas importantes del producto (aislamiento entre usuarios, validaciones, límites) tienen que probarse escenario a escenario con TDD, rápido y sin infraestructura. Además hay piezas que previsiblemente cambiarán (disco → S3, proveedor de IA) y dependencias externas lentas o no deterministas (MySQL, disco, reloj, API de Claude).

## Decisión

El backend se organiza en **puertos y adaptadores**:

- `domain/<contexto>`: entidades, value objects, reglas y errores tipados. No importa nada del proyecto ni de infraestructura.
- `app/<contexto>`: casos de uso. Importa solo `domain` y `ports`.
- `ports`: interfaces con tipos de dominio (repositorios, `Storage`, `ImageProcessor`, `PasswordHasher`, `Clock`, `IDGenerator`, `LoginLimiter`, `Tagger`).
- `adapters/*`: `http` (gorilla/mux), `mysql` (sqlc), `storage/disk`, `imaging`, `password`, `tagger/claude`. Implementan ports o llaman a `app`; nunca se importan entre sí.
- `cmd/api`: único composition root. Sin variables globales ni `init()` con efectos.

Como router se usa **gorilla/mux**: compatible con `net/http`, variables en la ruta, rutas por método y subrouters para separar rutas públicas y autenticadas.

Las reglas de dependencias se imponen con `depguard` en `golangci-lint` (`make lint`).

## Alternativas consideradas

- **Capas clásicas** (handler → service → repository sin interfaces): menos ficheros, pero los servicios acaban dependiendo de `database/sql` y los tests necesitan BD.
- **Framework completo** (Gin, Echo, Fiber): aportan poco sobre `net/http` para este tamaño y acoplan los handlers a su contexto propio.
- **`net/http` de Go 1.22 sin router**: el `ServeMux` nuevo ya tiene patrones por método, pero gorilla/mux ofrece subrouters y middlewares por grupo de forma más directa.

## Consecuencias

- **Positivas:** cada escenario de `app` se prueba con fakes en memoria en milisegundos; tiempo e IDs inyectados hacen los tests deterministas; cambiar un adaptador no toca el núcleo; el mapeo de errores a HTTP está en un único sitio.
- **Negativas:** más interfaces y ficheros que un backend en capas, y mapeos manuales entre DTO, dominio y filas de sqlc. Se acepta porque la seguridad queda concentrada y probada.
- **Cómo se verifica:** `make lint` (depguard) y la propia estructura de tests por capa de `AGENTS.md`.
