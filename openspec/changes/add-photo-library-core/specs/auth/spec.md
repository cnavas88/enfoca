## Purpose

Permite que una persona cree su cuenta en Enfoca, demuestre que el email es suyo, entre con email y contraseña, cierre su sesión (en un dispositivo o en todos) y recupere el acceso si olvida la contraseña. Es la puerta de entrada: sin sesión válida no se accede a ninguna foto, etiqueta ni carpeta. Debe ser sencilla de usar y resistente a fuerza bruta, enumeración de cuentas, robo de sesión y fijación de sesión.

## ADDED Requirements

### Requirement: Registro de una cuenta

El sistema SHALL permitir crear una cuenta con `POST /api/v1/auth/register` y el cuerpo `{"email", "password"}`. El email SHALL normalizarse (sin espacios en los extremos y en minúsculas) antes de guardarlo. La cuenta SHALL crearse sin verificar y el sistema SHALL enviar un email con un enlace de verificación. La respuesta SHALL ser `202` con un mensaje genérico ("Si el email es válido, recibirás un correo para activar tu cuenta") y SHALL NOT incluir sesión ni datos de la cuenta.

#### Scenario: Registro correcto

- **WHEN** se envía `POST /api/v1/auth/register` con `{"email": " Ada@Example.com ", "password": "correcto-caballo-bateria"}` y ese email no existe
- **THEN** la respuesta es `202` con el mensaje genérico, se crea la cuenta con email `ada@example.com` y `email_verified_at` nulo, se envía un email de verificación a `ada@example.com` y no se emite ninguna cookie de sesión

#### Scenario: La contraseña nunca se guarda en claro

- **WHEN** se completa un registro correcto
- **THEN** en la BD solo existe el hash argon2id de la contraseña (formato `$argon2id$...`) y la contraseña no aparece en la BD ni en los logs

### Requirement: Validación de los datos de registro

El sistema SHALL rechazar con `422` y errores por campo, sin crear la cuenta, un registro cuyo email no tenga formato válido o supere 254 caracteres, o cuya contraseña tenga menos de 12 o más de 128 caracteres, o figure en la lista embebida de contraseñas comunes, o sea igual al email.

#### Scenario: Contraseña demasiado corta

- **WHEN** se envía un registro con `"password": "corta123"`
- **THEN** la respuesta es `422` con un error `{"field": "password", "rule": "min_length"}` y no se crea la cuenta

#### Scenario: Contraseña demasiado común

- **WHEN** se envía un registro con `"password": "password1234"`
- **THEN** la respuesta es `422` con un error `{"field": "password", "rule": "common_password"}` y no se crea la cuenta

#### Scenario: Email con formato inválido

- **WHEN** se envía un registro con `"email": "ada-arroba-example"`
- **THEN** la respuesta es `422` con un error `{"field": "email", "rule": "email"}`

### Requirement: Registro sin enumeración de cuentas

El sistema SHALL responder a un registro con un email ya existente exactamente igual que a un registro nuevo (mismo código `202`, mismo cuerpo) y SHALL NOT modificar la cuenta existente. En su lugar SHALL enviar al email existente un aviso de que alguien ha intentado registrarse con él.

#### Scenario: Email ya registrado

- **WHEN** se envía un registro válido con un email que ya pertenece a una cuenta
- **THEN** la respuesta es `202` con el mismo mensaje genérico que un registro nuevo, la contraseña de la cuenta existente no cambia, no se crea otra cuenta y al email llega un aviso "Ya tienes una cuenta en Enfoca"

### Requirement: Verificación del email

El sistema SHALL marcar la cuenta como verificada al recibir `POST /api/v1/auth/verify-email` con `{"token"}` válido. El token SHALL ser aleatorio de 32 bytes, SHALL guardarse solo como hash, SHALL caducar a las 24 horas y SHALL poder usarse una única vez. Un token inválido, caducado o ya usado SHALL responder `400` con `code: "invalid_token"` sin distinguir entre los tres casos.

#### Scenario: Verificación correcta

- **WHEN** se envía `POST /api/v1/auth/verify-email` con el token recibido por email hace 2 horas
- **THEN** la respuesta es `200`, la cuenta queda con `email_verified_at` relleno y el token queda marcado como usado

#### Scenario: Token reutilizado

- **WHEN** se envía por segunda vez el mismo token ya usado
- **THEN** la respuesta es `400` con `code: "invalid_token"`

#### Scenario: Token caducado

- **WHEN** se envía un token emitido hace 25 horas
- **THEN** la respuesta es `400` con `code: "invalid_token"` y la cuenta sigue sin verificar

### Requirement: Reenvío del email de verificación

El sistema SHALL permitir pedir un nuevo enlace con `POST /api/v1/auth/resend-verification` y `{"email"}`, respondiendo siempre `202` con el mismo mensaje exista o no la cuenta, esté o no verificada. Solo si la cuenta existe y no está verificada SHALL enviar un enlace nuevo e invalidar los anteriores. El sistema SHALL limitar los reenvíos a 3 por email cada hora; por encima SHALL seguir respondiendo `202` sin enviar nada.

#### Scenario: Reenvío para cuenta pendiente

- **WHEN** una cuenta sin verificar pide un reenvío
- **THEN** la respuesta es `202`, llega un email con un token nuevo y el token anterior deja de ser válido

#### Scenario: Reenvío para email inexistente

- **WHEN** se pide un reenvío para un email que no tiene cuenta
- **THEN** la respuesta es `202` con el mismo mensaje y no se envía ningún email

### Requirement: Inicio de sesión

El sistema SHALL iniciar sesión con `POST /api/v1/auth/login` y `{"email", "password"}` cuando el email (normalizado) pertenece a una cuenta verificada y la contraseña es correcta, respondiendo `200` con `{"user": {"id", "email", "createdAt"}}` y emitiendo una cookie de sesión nueva. Ante email inexistente o contraseña incorrecta SHALL responder `401` con `code: "invalid_credentials"` y el mismo mensaje en ambos casos, y SHALL calcular un hash igualmente para que el tiempo de respuesta no revele si el email existe.

#### Scenario: Credenciales correctas

- **WHEN** una cuenta verificada envía su email y contraseña correctos
- **THEN** la respuesta es `200` con los datos del usuario, sin la contraseña ni el hash, y una cabecera `Set-Cookie: enfoca_session=...; HttpOnly; Secure; SameSite=Lax; Path=/`

#### Scenario: Contraseña incorrecta y email inexistente responden igual

- **WHEN** se intenta un login con una contraseña incorrecta y, por separado, con un email que no existe
- **THEN** ambas respuestas son `401` con `code: "invalid_credentials"` y el mismo cuerpo, sin cookie de sesión

#### Scenario: Cuenta sin verificar

- **WHEN** una cuenta con la contraseña correcta pero sin verificar intenta iniciar sesión
- **THEN** la respuesta es `403` con `code: "email_not_verified"` y no se emite cookie de sesión

### Requirement: Protección frente a fuerza bruta

El sistema SHALL rechazar con `429`, `code: "too_many_attempts"` y cabecera `Retry-After`, sin comprobar la contraseña, cualquier login cuando en los últimos 15 minutos haya 5 o más intentos fallidos para ese email o 20 o más desde esa IP. Un login correcto SHALL NOT borrar el historial de fallos de otras IP.

#### Scenario: Sexto intento en 15 minutos

- **WHEN** se han producido 5 logins fallidos para `ada@example.com` en los últimos 10 minutos y llega un sexto intento, aunque sea con la contraseña correcta
- **THEN** la respuesta es `429` con `Retry-After` y no se emite sesión

#### Scenario: El bloqueo caduca

- **WHEN** han pasado más de 15 minutos desde el último de esos 5 fallos y se envía la contraseña correcta
- **THEN** la respuesta es `200` y se inicia sesión

### Requirement: Sesión segura con cookie opaca

La sesión SHALL representarse con un token aleatorio de 32 bytes enviado solo en la cookie `enfoca_session` con los atributos `HttpOnly`, `Secure`, `SameSite=Lax` y `Path=/`. La BD SHALL guardar únicamente el hash SHA-256 del token. Cada login SHALL crear una sesión nueva con un token nuevo (nunca reutilizar uno anterior). Una sesión SHALL dejar de ser válida tras 7 días sin uso o 30 días desde su creación, lo que ocurra antes. El sistema SHALL NOT devolver el token en el cuerpo de ninguna respuesta.

#### Scenario: Petición con sesión válida

- **WHEN** se llama a `GET /api/v1/me` con una cookie de sesión creada hace 2 días y usada ayer
- **THEN** la respuesta es `200` con `{"user": {"id", "email", "createdAt"}}`

#### Scenario: Sesión caducada por inactividad

- **WHEN** se llama a `GET /api/v1/me` con una sesión cuyo último uso fue hace 8 días
- **THEN** la respuesta es `401` con `code: "unauthenticated"` y la sesión se borra de la BD

#### Scenario: Sin cookie

- **WHEN** se llama a cualquier endpoint protegido sin cookie o con un token inventado
- **THEN** la respuesta es `401` con `code: "unauthenticated"`

### Requirement: Cierre de sesión

El sistema SHALL cerrar la sesión actual con `POST /api/v1/auth/logout`, borrándola de la BD y respondiendo `204` con una cookie `enfoca_session` vacía y caducada. A partir de ese momento el token antiguo SHALL ser rechazado aunque alguien lo hubiera copiado.

#### Scenario: Logout invalida el token

- **WHEN** un usuario hace logout y después se reutiliza el valor de su cookie anterior en `GET /api/v1/me`
- **THEN** el logout responde `204` y la petición posterior responde `401`

### Requirement: Cerrar todas las sesiones

El sistema SHALL permitir a un usuario autenticado cerrar todas sus sesiones abiertas (en cualquier dispositivo, incluida la actual) con `POST /api/v1/auth/logout-all`, respondiendo `204`. Esta operación SHALL afectar solo a las sesiones del propio usuario.

#### Scenario: Cierre en todos los dispositivos

- **WHEN** Ada tiene sesión en el portátil y en el móvil y llama a `logout-all` desde el portátil
- **THEN** la respuesta es `204` y tanto la cookie del portátil como la del móvil responden `401` en la siguiente petición

#### Scenario: No afecta a otros usuarios

- **WHEN** Ada llama a `logout-all` mientras Bruno tiene una sesión abierta
- **THEN** la sesión de Bruno sigue siendo válida

### Requirement: Solicitud de recuperación de contraseña

El sistema SHALL aceptar `POST /api/v1/auth/forgot-password` con `{"email"}` y responder siempre `202` con el mismo mensaje exista o no la cuenta. Solo si existe una cuenta con ese email SHALL enviarle un enlace con un token aleatorio de 32 bytes, guardado como hash, válido 1 hora y de un solo uso, invalidando los tokens de recuperación anteriores. El sistema SHALL limitar las solicitudes a 3 por email cada hora; por encima SHALL responder `202` sin enviar nada.

#### Scenario: Email existente

- **WHEN** se pide recuperar la contraseña de una cuenta existente
- **THEN** la respuesta es `202` y llega un email con un enlace a `/reset-password?token=...`

#### Scenario: Email inexistente

- **WHEN** se pide recuperar la contraseña de un email sin cuenta
- **THEN** la respuesta es `202` con el mismo cuerpo y no se envía ningún email

### Requirement: Restablecimiento de contraseña

El sistema SHALL cambiar la contraseña con `POST /api/v1/auth/reset-password` y `{"token", "password"}` cuando el token es válido, aplicando las mismas reglas de contraseña que el registro. Al hacerlo SHALL marcar el token como usado, SHALL cerrar **todas** las sesiones de esa cuenta, SHALL marcar el email como verificado (se ha demostrado su posesión) y SHALL enviar un email de aviso del cambio. NO SHALL iniciar sesión automáticamente. Un token inválido, caducado o usado SHALL responder `400` con `code: "invalid_token"`.

#### Scenario: Restablecimiento correcto

- **WHEN** se envía un token de recuperación emitido hace 20 minutos y una contraseña nueva válida
- **THEN** la respuesta es `204`, la contraseña antigua deja de funcionar, la nueva funciona en el login, todas las sesiones previas responden `401` y llega un email "Tu contraseña ha cambiado"

#### Scenario: Token caducado

- **WHEN** se envía un token de recuperación emitido hace 61 minutos
- **THEN** la respuesta es `400` con `code: "invalid_token"` y la contraseña no cambia

#### Scenario: Contraseña nueva que no cumple las reglas

- **WHEN** se envía un token válido con `"password": "123456789012"` (contraseña común)
- **THEN** la respuesta es `422` con `{"field": "password", "rule": "common_password"}` y el token sigue sin usar

### Requirement: Rutas del frontend protegidas

El frontend SHALL mostrar las pantallas de galería, subida y detalle solo con sesión válida, comprobándolo con `GET /api/v1/me`; ante un `401` de cualquier llamada SHALL redirigir a `/login`. El frontend SHALL NOT guardar tokens, contraseñas ni datos de sesión en `localStorage`, `sessionStorage` ni cookies accesibles desde JavaScript.

#### Scenario: Acceso directo a la galería sin sesión

- **WHEN** un visitante sin sesión abre `/gallery`
- **THEN** se le redirige a `/login` sin haber mostrado ninguna foto

#### Scenario: Sesión caducada durante el uso

- **WHEN** la sesión caduca y el usuario pulsa en una foto
- **THEN** la API responde `401` y el frontend redirige a `/login`
