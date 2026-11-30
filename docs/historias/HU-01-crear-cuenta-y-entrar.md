# HU-01 · Crear mi cuenta y entrar de forma segura

| Campo | Valor |
|---|---|
| Estado | Pendiente |
| Prioridad | Must |
| Estimación | 2,5 h (backend 2 h y pantallas 0,5 h, con sus tests) |
| Change | `add-photo-library-core` |
| Capabilities | [`auth`](../../openspec/changes/add-photo-library-core/specs/auth/spec.md) |
| Tareas | 2.1, 2.2, 2.3, 4.1, 4.2 |
| Depende de | Migración inicial (tarea 1.3) |

## Historia

> **Como** persona con muchas fotos personales, **quiero** crear una cuenta con mi email y una contraseña y entrar cuando lo necesite, **para** tener un espacio privado al que solo yo pueda acceder.

## Criterios de aceptación

1. **Dado** un email que no tiene cuenta, **cuando** me registro con `" Ada@Example.com "` y una contraseña válida, **entonces** se crea la cuenta `ada@example.com`, entro directamente en la galería y la contraseña solo se guarda como hash argon2id. _(auth / Registro correcto; La contraseña nunca se guarda en claro)_
2. **Dado** el formulario de registro, **cuando** escribo una contraseña de menos de 12 caracteres o un email sin formato válido, **entonces** veo el error junto al campo antes de enviar, y el backend también lo rechaza con `422`. _(auth / Contraseña demasiado corta; Email con formato inválido)_
3. **Dado** un email ya registrado, **cuando** intento registrarlo otra vez, **entonces** se me indica que ya existe y la cuenta original no cambia. _(auth / Email ya registrado)_
4. **Dado** que me equivoco de contraseña 5 veces en 15 minutos, **cuando** lo intento una sexta vez, **entonces** el acceso queda bloqueado y se me dice cuándo volver a intentarlo. _(auth / Sexto intento en 15 minutos; El bloqueo caduca)_
5. **Dado** que cierro sesión, **cuando** alguien reutiliza mi cookie anterior, **entonces** no puede acceder. _(auth / Logout invalida el token)_
6. **Dado** que no tengo sesión, **cuando** abro `/gallery`, **entonces** voy a `/login` sin ver ninguna foto. _(auth / Acceso directo a la galería sin sesión)_

## Escenarios de la spec

- [ ] `auth / Registro correcto`
- [ ] `auth / La contraseña nunca se guarda en claro`
- [ ] `auth / Email ya registrado`
- [ ] `auth / Contraseña demasiado corta`
- [ ] `auth / Email con formato inválido`
- [ ] `auth / Credenciales correctas`
- [ ] `auth / Credenciales incorrectas`
- [ ] `auth / Sexto intento en 15 minutos`
- [ ] `auth / El bloqueo caduca`
- [ ] `auth / Petición con sesión válida`
- [ ] `auth / Sesión caducada`
- [ ] `auth / Sin cookie`
- [ ] `auth / Logout invalida el token`
- [ ] `auth / Acceso directo a la galería sin sesión`
- [ ] `auth / Sesión caducada durante el uso`

## Fuera de alcance

- Recuperar la contraseña, verificar el email y cerrar todas las sesiones (no hay envío de emails).

## Notas

- Es una de las 3 historias que aparecen en el README (sección 5). Si cambia, se actualizan los dos sitios.
- Ticket de backend asociado: README, sección 6, Ticket 1.
