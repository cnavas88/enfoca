# ADR-0006 · UUIDv7 generado en Go como clave primaria

- **Estado:** Aceptada
- **Fecha:** 2026-11-29
- **Relacionado:** [`openspec/config.yaml`](../../../openspec/config.yaml) (reglas de `design`), [ADR-0005](0005-mysql-con-sqlc-sin-orm.md)

## Contexto

Los IDs aparecen en las URLs de la API (`/photos/{id}`). Un ID secuencial permite enumerar recursos y estimar cuántos hay. Además, MySQL no tiene `RETURNING`, así que conocer el ID antes del `INSERT` simplifica el código.

## Decisión

Todas las tablas usan `id BINARY(16)` con **UUIDv7** generado en Go (`google/uuid`) a través del port `IDGenerator`. En la API se expone en texto canónico. No hay `AUTO_INCREMENT` ni claves primarias compuestas (la unicidad combinada va en un `UNIQUE`).

## Alternativas consideradas

- **`AUTO_INCREMENT`**: enumerable y obliga a leer el ID tras el `INSERT`.
- **UUIDv4**: no enumerable, pero aleatorio: fragmenta el índice clúster de InnoDB.
- **ULID o Snowflake**: equivalentes a UUIDv7, pero menos estándar.

## Consecuencias

- **Positivas:** IDs no enumerables; ordenados por tiempo, así que los `INSERT` van al final del índice clúster; el ID se conoce antes de guardar; tests deterministas con un `IDGenerator` fake.
- **Negativas:** 16 bytes por clave y en cada índice secundario; menos legibles al depurar. Aceptable a esta escala.
- **Cómo se verifica:** revisión del DDL de las migraciones.
