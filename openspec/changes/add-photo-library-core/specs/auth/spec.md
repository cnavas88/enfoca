## Purpose

Permite que una persona cree su cuenta en Enfoca, entre con email y contraseña y cierre su sesión. Es la puerta de entrada: sin sesión válida no se accede a ninguna foto, etiqueta ni carpeta. Es deliberadamente mínima (sin emails, sin verificación ni recuperación de contraseña) pero resistente a fuerza bruta, robo de sesión y fijación de sesión.

## ADDED Requirements

### Requirement: Registro de una cuenta

El sistema SHALL crear una cuenta con `POST /api/v1/auth/register` y el cuerpo `{"email", "password"}`. El email SHALL normalizarse (sin espacios en los extremos y en minúsculas) antes de guardarlo. La contraseña SHALL guardarse solo como hash argon2id. Al crear la cuenta, el sistema SHALL iniciar sesión directamente, respondiendo `201` con `{"user": {"id", "email", "createdAt"}}` y una cookie de sesión nueva. Si el email ya pertenece a una cuenta, SHALL responder `409` con `code: "email_taken"` sin modificar la cuenta existente.

#### Scenario: Registro correcto

- **WHEN** se envía `POST /api/v1/auth/register` con `{"email": " Ada@Example.com ", "password": "correcto-caballo-bateria"}` y ese email no existe
- **THEN** la respuesta es `201` con `email: "ada@example.com"`, sin la contraseña ni el hash, y una cabecera `Set-Cookie: enfoca_session=...`

#### Scenario: La contraseña nunca se guarda en claro

- **WHEN** se completa un registro correcto
- **THEN** en la BD solo existe el hash argon2id de la contraseña (formato `$argon2id$...`) y la contraseña no aparece en la BD ni en los logs

#### Scenario: Email ya registrado

- **WHEN** se envía un registro con `ADA@example.com` y ya existe la cuenta `ada@example.com`
- **THEN** la respuesta es `409` con `code: "email_taken"`, no se emite cookie y la contraseña de la cuenta existente no cambia

### Requirement: Validación de los datos de registro

El sistema SHALL rechazar con `422` y errores por campo, sin crear la cuenta, un registro cuyo email no tenga formato válido o supere 254 caracteres, o cuya contraseña tenga menos de 12 o más de 128 caracteres o sea igual al email.

#### Scenario: Contraseña demasiado corta

- **WHEN** se envía un registro con `"password": "corta123"`
- **THEN** la respuesta es `422` con un error `{"field": "password", "rule": "min_length"}` y no se crea la cuenta

#### Scenario: Email con formato inválido

- **WHEN** se envía un registro con `"email": "ada-arroba-example"`
- **THEN** la respuesta es `422` con un error `{"field": "email", "rule": "email"}`

### Requirement: Inicio de sesión

El sistema SHALL iniciar sesión con `POST /api/v1/auth/login` y `{"email", "password"}` cuando el email (normalizado) pertenece a una cuenta y la contraseña es correcta, respondiendo `200` con `{"user": {"id", "email", "createdAt"}}` y emitiendo una cookie de sesión nueva. Ante email inexistente o contraseña incorrecta SHALL responder `401` con `code: "invalid_credentials"` y el mismo mensaje en ambos casos.

#### Scenario: Credenciales correctas

- **WHEN** una cuenta envía su email y contraseña correctos
- **THEN** la respuesta es `200` con los datos del usuario, sin la contraseña ni el hash, y una cabecera `Set-Cookie: enfoca_session=...; HttpOnly; Secure; SameSite=Lax; Path=/`

#### Scenario: Credenciales incorrectas

- **WHEN** se intenta un login con una contraseña incorrecta
- **THEN** la respuesta es `401` con `code: "invalid_credentials"` y no se emite cookie de sesión

### Requirement: Protección frente a fuerza bruta

El sistema SHALL contar en memoria los logins fallidos por email normalizado y SHALL rechazar con `429`, `code: "too_many_attempts"` y cabecera `Retry-After`, sin comprobar la contraseña, cualquier login para un email con 5 o más fallos en los últimos 15 minutos. El contador no se persiste: se pierde al reiniciar el backend (riesgo aceptado).

#### Scenario: Sexto intento en 15 minutos

- **WHEN** se han producido 5 logins fallidos para `ada@example.com` en los últimos 10 minutos y llega un sexto intento, aunque sea con la contraseña correcta
- **THEN** la respuesta es `429` con `Retry-After` y no se emite sesión

#### Scenario: El bloqueo caduca

- **WHEN** han pasado más de 15 minutos desde el último de esos 5 fallos y se envía la contraseña correcta
- **THEN** la respuesta es `200` y se inicia sesión

### Requirement: Sesión segura con cookie opaca

La sesión SHALL representarse con un token aleatorio de 32 bytes enviado solo en la cookie `enfoca_session` con los atributos `HttpOnly`, `Secure`, `SameSite=Lax` y `Path=/` (`Secure` solo se omite con `COOKIE_SECURE=false`, en desarrollo y pruebas). La BD SHALL guardar únicamente el hash SHA-256 del token. Cada login o registro SHALL crear una sesión nueva con un token nuevo. Una sesión SHALL caducar 30 días después de crearse. El sistema SHALL NOT devolver el token en el cuerpo de ninguna respuesta.

#### Scenario: Petición con sesión válida

- **WHEN** se llama a `GET /api/v1/me` con una cookie de sesión creada hace 2 días
- **THEN** la respuesta es `200` con `{"user": {"id", "email", "createdAt"}}`

#### Scenario: Sesión caducada

- **WHEN** se llama a `GET /api/v1/me` con una sesión creada hace 31 días
- **THEN** la respuesta es `401` con `code: "unauthenticated"` y la sesión se borra de la BD

#### Scenario: Sin cookie

- **WHEN** se llama a cualquier endpoint protegido sin cookie o con un token inventado
- **THEN** la respuesta es `401` con `code: "unauthenticated"`

### Requirement: Cierre de sesión

El sistema SHALL cerrar la sesión actual con `POST /api/v1/auth/logout`, borrándola de la BD y respondiendo `204` con una cookie `enfoca_session` vacía y caducada. A partir de ese momento el token antiguo SHALL ser rechazado aunque alguien lo hubiera copiado.

#### Scenario: Logout invalida el token

- **WHEN** un usuario hace logout y después se reutiliza el valor de su cookie anterior en `GET /api/v1/me`
- **THEN** el logout responde `204` y la petición posterior responde `401`

### Requirement: Rutas del frontend protegidas

El frontend SHALL mostrar las pantallas de galería, subida y detalle solo con sesión válida, comprobándolo con `GET /api/v1/me`; ante un `401` de cualquier llamada SHALL redirigir a `/login`. El frontend SHALL NOT guardar tokens, contraseñas ni datos de sesión en `localStorage`, `sessionStorage` ni cookies accesibles desde JavaScript.

#### Scenario: Acceso directo a la galería sin sesión

- **WHEN** un visitante sin sesión abre `/gallery`
- **THEN** se le redirige a `/login` sin haber mostrado ninguna foto

#### Scenario: Sesión caducada durante el uso

- **WHEN** la sesión caduca y el usuario pulsa en una foto
- **THEN** la API responde `401` y el frontend redirige a `/login`
