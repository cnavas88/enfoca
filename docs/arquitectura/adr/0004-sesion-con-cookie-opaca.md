# ADR-0004 · Sesión con cookie opaca y contraseñas con argon2id

- **Estado:** Aceptada
- **Fecha:** 2026-11-29
- **Relacionado:** [`design.md` del core](../../../openspec/changes/add-photo-library-core/design.md#sesión-con-cookie-opaca-en-lugar-de-jwt), spec `auth`, [`openspec/config.yaml`](../../../openspec/config.yaml) (principio 3)

## Contexto

La autenticación debe ser mínima (registro, login, logout; sin emails) pero resistente a robo de token por XSS, fijación de sesión, CSRF y volcado de la base de datos. Las contraseñas admiten hasta 128 caracteres.

## Decisión

- **Sesión:** token aleatorio de 32 bytes (`crypto/rand`) en la cookie `enfoca_session` con `HttpOnly`, `Secure`, `SameSite=Lax` y `Path=/`. En la BD solo se guarda `sha256(token)`.
- **Caducidad fija** a 30 días, sin renovación por uso (no se escribe en BD en cada petición). Las sesiones caducadas se borran al encontrarlas y en el login del usuario: no hay job de purga.
- **Logout** = `DELETE` de la sesión: invalida de verdad.
- **Contraseñas:** argon2id (`golang.org/x/crypto/argon2`) con parámetros OWASP (m = 19 MiB, t = 2, p = 1), sal de 16 bytes y formato PHC; comparación en tiempo constante.
- `COOKIE_SECURE=false` solo en desarrollo y pruebas sobre HTTP.

## Alternativas consideradas

- **JWT en `localStorage`**: legible desde JavaScript (XSS = robo de sesión) y sin revocación real en el logout.
- **JWT en cookie**: resuelve XSS, pero sigue sin revocación sin una lista negra, que es justo una tabla de sesiones.
- **bcrypt**: trunca a 72 bytes, por debajo del máximo de 128 caracteres de la spec.
- **Proveedor externo (OAuth, Auth0)**: dependencia externa y datos de los usuarios fuera del sistema; desproporcionado para el TFM.

## Consecuencias

- **Positivas:** un volcado de la BD no permite suplantar a nadie; el token no es accesible a scripts; logout efectivo.
- **Negativas:** una consulta a la BD por petición autenticada (irrelevante a esta escala); el registro revela si un email existe (`409`), riesgo aceptado al no haber emails.
- **Cómo se verifica:** escenarios de `auth` (cookie con sus atributos, logout invalida, sesión caducada → `401`); tests del hasher.
