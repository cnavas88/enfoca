# CORE-4.1 · Cliente de API, TanStack Query y rutas protegidas

| Campo | Valor |
|---|---|
| Estado | Pendiente |
| Tipo | Frontend |
| Historias | [HU-01](../historias/HU-01-crear-cuenta-y-entrar.md) |
| Tarea | 4.1 de [`add-photo-library-core/tasks.md`](../../openspec/changes/add-photo-library-core/tasks.md) |
| Estimación | 0,75 h |
| Depende de | [CORE-1.1](CORE-1.1-estructura-repositorio.md), [CORE-2.3](CORE-2.3-sesiones-logout-me.md) |

## Objetivo

Un único punto de comunicación con el backend que aplica las reglas de seguridad del frontend.

## Alcance

- `src/api/client.js`: JSON, `credentials: 'same-origin'`, lectura del sobre de error.
- Rutas públicas (`/login`, `/register`) y protegidas, comprobadas con `GET /api/v1/me`.

**Fuera de alcance:**

- Pantallas concretas.

## Escenarios que se prueban primero (TDD)

Cada uno con su test en rojo antes del código; se marcan cuando están en verde.

- [ ] `auth / Acceso directo a la galería sin sesión`
- [ ] `auth / Sesión caducada durante el uso`

## Diseño técnico

- Ante cualquier `401`: `queryClient.clear()` y redirección a `/login`.
- `src/shared/limits.js` con todos los límites de la spec, citando su origen.

## Requisitos técnicos y de seguridad

- Nada en `localStorage`, `sessionStorage` ni IndexedDB.
- Los componentes no llaman a `fetch` directamente.

## Tests

- Vitest con `fetch` simulado: redirección sin sesión y caché vaciada tras un `401`.

## Criterio de cierre

Escenarios en verde. Además, la definición de hecho común (ver [índice](README.md#definición-de-hecho)).
