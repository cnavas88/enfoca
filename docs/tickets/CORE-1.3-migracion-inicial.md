# CORE-1.3 · Migración inicial `0001_init` con aislamiento por propietario

| Campo | Valor |
|---|---|
| Estado | Pendiente |
| Tipo | Base de datos |
| Historias | [HU-07](../historias/HU-07-privacidad-entre-usuarios.md) |
| Tarea | 1.3 de [`add-photo-library-core/tasks.md`](../../openspec/changes/add-photo-library-core/tasks.md) |
| Estimación | 0,75 h |
| Depende de | [CORE-1.0](CORE-1.0-harness-tdd.md), [CORE-1.2](CORE-1.2-entorno-docker.md) |

## Objetivo

Crear el esquema completo del MVP de forma que **la propia base de datos haga imposible mezclar datos de dos usuarios** y rechace datos que incumplan la spec.

## Alcance

- `backend/migrations/0001_init.up.sql` y `.down.sql` con `users`, `sessions`, `folders`, `photos`, `tags` y `photo_tags`, según el [DDL de referencia](../../openspec/changes/add-photo-library-core/design.md#ddl-de-referencia-0001_initupsql).

**Fuera de alcance:**

- Columnas de los changes opcionales (`0002_blur`, `0003_ai`).

## Escenarios que se prueban primero (TDD)

Cada uno con su test en rojo antes del código; se marcan cuando están en verde.

- [ ] `access-control / Garantía en el esquema`
- [ ] `access-control / Intento de crear un recurso a nombre de otro`
- [ ] `auth / La contraseña nunca se guarda en claro`
- [ ] `folders / Duplicado del mismo usuario`
- [ ] `tags / Reutilizar una etiqueta propia`

## Diseño técnico

- MySQL 8.4, InnoDB, `utf8mb4`, collation `utf8mb4_0900_as_ci`; `id BINARY(16)` UUIDv7; `created_at`/`updated_at` `DATETIME(6)` UTC.
- Tablas de usuario con `UNIQUE (owner_id, id)` y FK compuestas con el propietario primero: `photos (owner_id, folder_id) → folders`, `photo_tags (owner_id, photo_id) → photos`, `photo_tags (owner_id, tag_id) → tags`.
- `ON DELETE RESTRICT` hacia `users` y `folders`; `CASCADE` en `sessions` y `photo_tags`.
- `sort_at` generada `STORED` = `COALESCE(taken_at, created_at)`; por eso `created_at` se envía siempre desde la aplicación.

## Requisitos técnicos y de seguridad

- `CHECK` con las reglas de la spec: email normalizado, hash `$argon2id$`, tamaño de 1 B a 15 MB, como mucho 50 MP, nombres de carpeta (1–60, sin `/`, `\` ni control) y de etiqueta (1–40, minúsculas, letras, dígitos, espacio, `-` y `_`).
- Índices con nombre (`uq_`, `idx_`, `fk_`, `chk_`), incluidos `(owner_id, sort_at, id)`, `(owner_id, folder_id, sort_at, id)` y `(owner_id, tag_id, photo_id)`.

## Tests

- Integración contra `mysql-test`: `up` → `down` → `up` sin errores.
- Unir la foto de un usuario con la etiqueta de otro en `photo_tags` falla con el error `1452`.
- Cada `CHECK` rechaza un caso inválido con el error `3819`; `Viajes` y `viajes` del mismo usuario chocan, en dos usuarios no.

## Criterio de cierre

`make migrate` aplica la migración y sqlc genera el código sin errores. Detalle completo: README, sección 6, Ticket 3. Además, la definición de hecho común (ver [índice](README.md#definición-de-hecho)).
