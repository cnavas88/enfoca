# ADR-0005 · MySQL 8.4 con sqlc y golang-migrate, sin ORM

- **Estado:** Aceptada
- **Fecha:** 2026-11-29
- **Relacionado:** [`design.md` del core](../../../openspec/changes/add-photo-library-core/design.md#modelo-de-datos), [README §3](../../../README.md#3-modelo-de-datos), [ADR-0007](0007-aislamiento-por-propietario.md)

## Contexto

Los datos son relacionales (fotos ↔ etiquetas N:M, fotos → carpeta) y el aislamiento entre usuarios se quiere garantizar también en el esquema con claves foráneas compuestas y `CHECK`. El desarrollador conoce bien MySQL.

## Decisión

- **MySQL 8.4 LTS** con InnoDB, `utf8mb4`, `DATETIME(6)` en UTC y collation `utf8mb4_0900_as_ci` para nombres.
- **sqlc** (motor `mysql`) genera código Go tipado a partir de SQL escrito a mano en `backend/queries/`.
- **golang-migrate** con migraciones versionadas `.up.sql` / `.down.sql`; el backend las aplica al arrancar si `AUTO_MIGRATE=true`.
- Las reglas de la spec que dependen solo de la fila se repiten como `CHECK`; las relaciones entre tablas de usuario usan FK compuestas `(owner_id, x_id)`.

## Alternativas consideradas

- **PostgreSQL**: técnicamente equivalente o mejor (`RETURNING`, `ON DELETE SET NULL (col)`), pero el desarrollador es más productivo con MySQL. Las limitaciones de MySQL se resuelven en el diseño (ver «Borrar una carpeta sin perder fotos» en el `design.md`).
- **ORM (GORM, ent)**: oculta las consultas, dificulta comprobar que cada `WHERE` lleva `owner_id` y añade magia que el asistente de IA puede usar mal.
- **SQLite**: más simple, pero peor soporte de concurrencia y de FK compuestas con `CHECK` en el despliegue previsto.

## Consecuencias

- **Positivas:** SQL visible y revisable (clave para el aislamiento); errores de tipos en compilación; el esquema es la segunda barrera de seguridad.
- **Negativas:** sin `RETURNING` ni `ON DELETE SET NULL` en FK compuestas: algunas operaciones necesitan transacción explícita. Los tests de repositorios necesitan un MySQL real (servicio `mysql-test`).
- **Cómo se verifica:** tests de integración de `adapters/mysql` y de migraciones contra `mysql-test`.
