# CORE-2.3 · Sesiones con cookie opaca, logout y `GET /me`

| Campo | Valor |
|---|---|
| Estado | Pendiente |
| Tipo | Backend |
| Historias | [HU-01](../historias/HU-01-crear-cuenta-y-entrar.md) |
| Tarea | 2.3 de [`add-photo-library-core/tasks.md`](../../openspec/changes/add-photo-library-core/tasks.md) |
| Estimación | 0,5 h |
| Depende de | [CORE-2.2](CORE-2.2-registro-y-login.md) |

## Objetivo

Que cada petición autenticada sepa quién es el usuario solo a partir de la cookie, y que cerrar sesión invalide de verdad.

## Alcance

- Creación de sesión y cookie `enfoca_session`.
- Middleware que pone el `userID` en el contexto o responde `401 unauthenticated`.
- `POST /api/v1/auth/logout` y `GET /api/v1/me`.

**Fuera de alcance:**

- Cerrar todas las sesiones.

## Escenarios que se prueban primero (TDD)

Cada uno con su test en rojo antes del código; se marcan cuando están en verde.

- [ ] `auth / Petición con sesión válida`
- [ ] `auth / Sesión caducada`
- [ ] `auth / Sin cookie`
- [ ] `auth / Logout invalida el token`

## Diseño técnico

- Token de 32 bytes de `crypto/rand`; en BD solo `SHA-256(token)`; `expires_at` = creación + 30 días.
- Cookie `HttpOnly`, `Secure` (según `COOKIE_SECURE`), `SameSite=Lax`, `Path=/`, `Max-Age` 30 días.
- Búsqueda por `token_hash` y `expires_at > NOW(6)`; una sesión caducada se borra al encontrarla, y el login borra las caducadas del usuario.

## Requisitos técnicos y de seguridad

- El token nunca va en el cuerpo de una respuesta ni en los logs.
- Cada login crea una sesión nueva (sin fijación de sesión).

## Tests

- Unitarios con reloj controlado (día 29 válida, día 31 caducada).
- `httptest`: atributos de la cookie, logout y reutilización de la cookie antigua.
- Integración del repositorio de sesiones contra `mysql-test`.

## Criterio de cierre

Escenarios en verde y endpoints autenticados añadidos a la suite A/B (CORE-5.1). Además, la definición de hecho común (ver [índice](README.md#definición-de-hecho)).
