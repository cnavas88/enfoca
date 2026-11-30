# CORE-2.1 · Contraseñas: argon2id y reglas de validez

| Campo | Valor |
|---|---|
| Estado | Pendiente |
| Tipo | Backend |
| Historias | [HU-01](../historias/HU-01-crear-cuenta-y-entrar.md) |
| Tarea | 2.1 de [`add-photo-library-core/tasks.md`](../../openspec/changes/add-photo-library-core/tasks.md) |
| Estimación | 0,5 h |
| Depende de | [CORE-1.1](CORE-1.1-estructura-repositorio.md) |

## Objetivo

Que ninguna contraseña se guarde nunca en claro y que solo se acepten contraseñas que cumplen la spec.

## Alcance

- `domain/auth`: value object `Password` (12–128 caracteres, distinta del email).
- `ports.PasswordHasher` y su implementación `adapters/password` con argon2id.

**Fuera de alcance:**

- Lista de contraseñas comunes (eliminada de la spec).

## Escenarios que se prueban primero (TDD)

Cada uno con su test en rojo antes del código; se marcan cuando están en verde.

- [ ] `auth / La contraseña nunca se guarda en claro`
- [ ] `auth / Contraseña demasiado corta`

## Diseño técnico

- argon2id con m=19 MiB, t=2, p=1, sal de 16 bytes, formato PHC (`$argon2id$v=19$m=19456,t=2,p=1$...`).
- Comparación con `subtle.ConstantTimeCompare`.

## Requisitos técnicos y de seguridad

- La contraseña nunca aparece en logs ni en errores.

## Tests

- Unitarios de `Password` (límites 11/12 y 128/129, igual al email) y del hasher (formato PHC, verificación correcta e incorrecta).

## Criterio de cierre

Escenarios en verde con `make tdd-green`. Además, la definición de hecho común (ver [índice](README.md#definición-de-hecho)).
