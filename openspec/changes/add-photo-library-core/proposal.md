## Why

Las fotos personales —muchas de ellas de personas: familia, amigos, menores— acaban dispersas entre el móvil, discos y servicios en la nube, sin orden y sin control sobre quién puede verlas. Enfoca nace para ser **un sitio privado** donde cada persona sube sus fotos, las etiqueta y las ordena en carpetas, con una garantía por encima de cualquier funcionalidad: **nadie más que quien sube una foto puede verla**.

Este change construye el MVP completo (las funcionalidades obligatorias del TFM). Las dos funcionalidades deseables —detección de fotos borrosas y autoetiquetado con IA— van en changes separados (`add-blur-detection`, `add-ai-autotagging`) que se apoyan en este.

## What Changes

- **Cuentas**: registro con email y contraseña, verificación del email por enlace, inicio y cierre de sesión, cierre de todas las sesiones y recuperación de contraseña por email.
  - Contraseña de 12 a 128 caracteres, rechazando contraseñas comunes, guardada con **argon2id**.
  - Sesión con **cookie opaca HttpOnly** (no JWT, nada en `localStorage`); en BD solo el hash del token. Caduca a los 7 días sin uso y a los 30 días como máximo.
  - **Sin enumeración de cuentas**: registro, reenvío de verificación y recuperación responden siempre lo mismo.
  - **Fuerza bruta acotada**: 5 intentos fallidos por cuenta o IP en 15 minutos → `429`.
- **Aislamiento entre usuarios** como capability propia (`access-control`): todo recurso tiene propietario, el propietario sale siempre de la sesión, un recurso ajeno responde `404` igual que uno inexistente, las imágenes solo se sirven por endpoint autenticado y las operaciones en bloque son todo-o-nada.
- **Fotos**: subida de hasta 20 imágenes por petición (JPEG, PNG o WebP comprobados por contenido, 15 MB y 50 megapíxeles máximo por fichero), miniatura sin metadatos, fecha de captura desde EXIF (la **ubicación GPS ni se guarda ni se expone**), galería paginada, detalle, descarga y borrado individual o en bloque. Cuota de 2.000 fotos o 2 GB por usuario.
- **Etiquetas**: etiquetas libres por usuario, asignables y retirables en bloque, con filtro de galería por una o varias etiquetas.
- **Carpetas**: un nivel, crear, renombrar y borrar (las fotos pasan a "Sin carpeta", no se borran), mover fotos en bloque y filtrar la galería por carpeta.
- **Todo en Docker**: el entorno completo (MySQL, Mailpit, backend y frontend) se levanta con `docker compose`, y los tests unitarios, de integración y end-to-end también se ejecutan en contenedores. No hace falta instalar Go, Node ni MySQL en la máquina.
- **Frontend**: pantallas de registro, verificación, login, recuperación, galería con barra de carpetas y filtro de etiquetas, subida por arrastrar y soltar, y detalle de foto.

## Capabilities

### New Capabilities

- `auth`: alta, verificación de email, sesión, cierre de sesión (una o todas) y recuperación de contraseña.
- `access-control`: reglas transversales de aislamiento entre usuarios, entrega segura de imágenes, cabeceras de seguridad y protección CSRF.
- `photos`: subida, validación, miniaturas, metadatos, galería, detalle, descarga y borrado de fotos.
- `tags`: etiquetas por usuario y su asignación a fotos.
- `folders`: carpetas de un nivel y la ubicación de cada foto en ellas.

### Modified Capabilities

_Ninguna: es el primer change del proyecto._

## Non-goals

- Borrar la cuenta desde la aplicación (se haría a mano en BD si se pidiera; candidato a siguiente change).
- Cambiar la contraseña con la sesión iniciada (se cubre con "he olvidado mi contraseña").
- Segundo factor (2FA), login social (Google, Apple) y "recordarme".
- Compartir fotos o carpetas con otros usuarios, enlaces públicos o álbumes públicos.
- Carpetas anidadas, renombrar etiquetas, edición de imágenes, vídeo, RAW y HEIC.
- Panel de administración: no existe ningún rol que pueda ver fotos de otros usuarios.

## Impact

- **Estimación: ~25 h** de las 30 h del TFM (deja ~5 h para los dos changes opcionales). Desglose en `tasks.md`.
- Base de datos MySQL 8.4 nueva con las tablas `users`, `sessions`, `email_tokens`, `auth_attempts`, `photos`, `tags`, `photo_tags` y `folders`.
- Nueva dependencia de infraestructura: servidor SMTP (Mailpit en desarrollo).
- Cambia el stack del README: JWT → cookie de sesión opaca; bcrypt → argon2id.
