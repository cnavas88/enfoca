# CORE-2.4 · Middlewares transversales de seguridad

| Campo | Valor |
|---|---|
| Estado | Pendiente |
| Tipo | Backend |
| Historias | [HU-07](../historias/HU-07-privacidad-entre-usuarios.md) |
| Tarea | 2.4 de [`add-photo-library-core/tasks.md`](../../openspec/changes/add-photo-library-core/tasks.md) |
| Estimación | 0,5 h |
| Depende de | [CORE-1.1](CORE-1.1-estructura-repositorio.md) |

## Objetivo

Aplicar a todas las rutas las protecciones web comunes en un solo sitio.

## Alcance

- Cabeceras de seguridad en todas las respuestas.
- Comprobación de `Origin` en `POST/PUT/PATCH/DELETE`.
- Logger de peticiones sin secretos.
- Límite de tamaño de cuerpo JSON.

**Fuera de alcance:**

- Autenticación (CORE-2.3).

## Escenarios que se prueban primero (TDD)

Cada uno con su test en rojo antes del código; se marcan cuando están en verde.

- [ ] `access-control / Cabeceras en cualquier respuesta`
- [ ] `access-control / Borrado lanzado desde otra web`
- [ ] `access-control / Login fallido en los logs`

## Diseño técnico

- Middlewares de gorilla/mux en `adapters/http`, aplicados al router raíz.
- `Content-Security-Policy: default-src 'self'; img-src 'self' blob:; frame-ancestors 'none'`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: same-origin`.
- `Origin` presente y distinto de `APP_BASE_URL` → `403 forbidden_origin`.

## Requisitos técnicos y de seguridad

- El logger registra método, ruta, estado, duración e ID de usuario; nunca cuerpos, cookies ni cabeceras `Cookie`/`Set-Cookie`.

## Tests

- `httptest`: cabeceras con y sin sesión, `Origin` ajeno rechazado, y un login fallido cuyo log capturado no contiene la contraseña.

## Criterio de cierre

Escenarios en verde. Además, la definición de hecho común (ver [índice](README.md#definición-de-hecho)).
