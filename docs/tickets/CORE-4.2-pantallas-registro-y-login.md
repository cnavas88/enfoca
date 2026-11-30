# CORE-4.2 · Pantallas de registro y login

| Campo | Valor |
|---|---|
| Estado | Pendiente |
| Tipo | Frontend |
| Historias | [HU-01](../historias/HU-01-crear-cuenta-y-entrar.md) |
| Tarea | 4.2 de [`add-photo-library-core/tasks.md`](../../openspec/changes/add-photo-library-core/tasks.md) |
| Estimación | 0,5 h |
| Depende de | [CORE-4.1](CORE-4.1-cliente-api-y-rutas.md), [CORE-2.2](CORE-2.2-registro-y-login.md) |

## Objetivo

Formularios sencillos con validación inmediata y los errores del backend bien mostrados.

## Alcance

- `features/auth`: `RegisterForm`, `LoginForm`, botón de cerrar sesión.

**Fuera de alcance:**

- Recuperar contraseña.

## Escenarios que se prueban primero (TDD)

Cada uno con su test en rojo antes del código; se marcan cuando están en verde.

- [ ] `auth / Contraseña demasiado corta`
- [ ] `auth / Email con formato inválido`
- [ ] `auth / Email ya registrado`
- [ ] `auth / Sexto intento en 15 minutos`

## Diseño técnico

- Validación previa con `shared/validation` (email, 12–128); los `fields` del `422` se pintan junto a su campo.
- `409` → «Ese email ya tiene cuenta»; `429` → mensaje con el tiempo de `Retry-After`.

## Requisitos técnicos y de seguridad

- El campo de contraseña nunca se guarda ni se registra.

## Tests

- React Testing Library: error en cliente sin enviar, error del backend pintado y mensaje de bloqueo.

## Criterio de cierre

Escenarios en verde. Además, la definición de hecho común (ver [índice](README.md#definición-de-hecho)).
