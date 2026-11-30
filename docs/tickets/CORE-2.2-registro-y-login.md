# CORE-2.2 · Registro y login con límite de intentos

| Campo | Valor |
|---|---|
| Estado | Pendiente |
| Tipo | Backend |
| Historias | [HU-01](../historias/HU-01-crear-cuenta-y-entrar.md) |
| Tarea | 2.2 de [`add-photo-library-core/tasks.md`](../../openspec/changes/add-photo-library-core/tasks.md) |
| Estimación | 1 h |
| Depende de | [CORE-2.1](CORE-2.1-hash-de-contrasenas.md), [CORE-1.4](CORE-1.4-sqlc-y-configuracion.md) |

## Objetivo

Que una persona pueda crear su cuenta y entrar, con protección frente a fuerza bruta.

## Alcance

- `POST /api/v1/auth/register` (`201` + sesión, `409 email_taken`, `422`).
- `POST /api/v1/auth/login` (`200` + sesión, `401 invalid_credentials`, `429 too_many_attempts` con `Retry-After`).
- Limitador en memoria: 5 fallos por email en 15 minutos.

**Fuera de alcance:**

- Recuperación de contraseña y verificación de email.

## Escenarios que se prueban primero (TDD)

Cada uno con su test en rojo antes del código; se marcan cuando están en verde.

- [ ] `auth / Registro correcto`
- [ ] `auth / Email ya registrado`
- [ ] `auth / Email con formato inválido`
- [ ] `auth / Credenciales correctas`
- [ ] `auth / Credenciales incorrectas`
- [ ] `auth / Sexto intento en 15 minutos`
- [ ] `auth / El bloqueo caduca`

## Diseño técnico

- `domain/auth`: `Email` (normaliza y valida, máx. 254), errores `ErrEmailTaken`, `ErrInvalidCredentials`, `ErrTooManyAttempts`.
- `app/auth`: `Register` y `Login`; `Login` consulta primero el `LoginLimiter` y no comprueba la contraseña si está bloqueado.
- `adapters/http`: DTO de entrada `{email, password}` y de salida `{user: {id, email, createdAt}}`.

## Requisitos técnicos y de seguridad

- Mismo cuerpo de `401` exista o no el email.
- Un login correcto limpia el contador de ese email.
- El reloj se inyecta (`Clock`) para probar la caducidad del bloqueo.

## Tests

- Unitarios de `app/auth` con fakes y reloj controlado.
- `httptest` de los handlers: códigos, cuerpos y `Retry-After`.
- Integración del repositorio de usuarios contra `mysql-test` (email duplicado por el índice único).

## Criterio de cierre

Escenarios en verde. Detalle completo (junto con CORE-2.1 y CORE-2.3): README, sección 6, Ticket 1. Además, la definición de hecho común (ver [índice](README.md#definición-de-hecho)).
