## Why

Las fotos personales —muchas de ellas de personas: familia, amigos, menores— acaban dispersas entre el móvil, discos y servicios en la nube, sin orden y sin control sobre quién puede verlas. Enfoca nace para ser **un sitio privado** donde cada persona sube sus fotos, las etiqueta y las ordena en carpetas, con una garantía por encima de cualquier funcionalidad: **nadie más que quien sube una foto puede verla**.

Este change construye el MVP completo (las funcionalidades obligatorias del TFM). Las dos funcionalidades deseables —detección de fotos borrosas y autoetiquetado con IA— van en changes separados (`add-blur-detection`, `add-ai-autotagging`) que se apoyan en este.

## What Changes

- **Cuentas (mínimo)**: registro con email y contraseña (entra directamente), inicio y cierre de sesión. Sin envío de emails.
  - Contraseña de 12 a 128 caracteres, distinta del email, guardada con **argon2id**.
  - Sesión con **cookie opaca HttpOnly** (no JWT, nada en `localStorage`); en BD solo el hash del token. Caduca a los 30 días.
  - **Fuerza bruta acotada**: 5 intentos fallidos para un mismo email en 15 minutos → `429` (contador en memoria).
- **Aislamiento entre usuarios** como capability propia (`access-control`): todo recurso tiene propietario, el propietario sale siempre de la sesión, un recurso ajeno responde `404` igual que uno inexistente, las imágenes solo se sirven por endpoint autenticado y las operaciones en bloque son todo-o-nada.
- **Fotos**: subida de hasta 20 imágenes por petición (JPEG, PNG o WebP comprobados por contenido, 15 MB y 50 megapíxeles máximo por fichero), miniatura sin metadatos, fecha de captura desde EXIF (la **ubicación GPS ni se guarda ni se expone**), galería paginada, detalle, descarga y borrado individual o en bloque.
- **Etiquetas**: etiquetas libres por usuario, asignables y retirables en bloque, con filtro de galería por una o varias etiquetas.
- **Carpetas**: un nivel, crear, renombrar y borrar (las fotos pasan a "Sin carpeta", no se borran), mover fotos en bloque y filtrar la galería por carpeta.
- **Todo en Docker**: el entorno completo (MySQL, backend y frontend) se levanta con `docker compose`, y los tests unitarios, de integración y end-to-end también se ejecutan en contenedores. No hace falta instalar Go, Node ni MySQL en la máquina.
- **Frontend**: pantallas de registro y login, galería con barra de carpetas y filtro de etiquetas, subida por arrastrar y soltar, y detalle de foto.

## Capabilities

### New Capabilities

- `auth`: alta, inicio y cierre de sesión.
- `access-control`: reglas transversales de aislamiento entre usuarios, entrega segura de imágenes, cabeceras de seguridad y protección CSRF.
- `photos`: subida, validación, miniaturas, metadatos, galería, detalle, descarga y borrado de fotos.
- `tags`: etiquetas por usuario y su asignación a fotos.
- `folders`: carpetas de un nivel y la ubicación de cada foto en ellas.

### Modified Capabilities

_Ninguna: es el primer change del proyecto._

## Non-goals

- Envío de emails: verificación del email, recuperación de contraseña y avisos. Candidato a un change futuro.
- Borrar la cuenta, cambiar la contraseña con la sesión iniciada y cerrar todas las sesiones.
- Ocultar si un email ya tiene cuenta (anti-enumeración): el registro responde `409` si existe.
- Segundo factor (2FA), login social (Google, Apple) y "recordarme".
- Cuotas y máximos por usuario (número de fotos, espacio, carpetas, etiquetas por foto).
- Compartir fotos o carpetas con otros usuarios, enlaces públicos o álbumes públicos.
- Carpetas anidadas, renombrar etiquetas, edición de imágenes, vídeo, RAW y HEIC.
- Panel de administración: no existe ningún rol que pueda ver fotos de otros usuarios.


## Impact

- **Estimación: ~17,75 h** de las 30 h del TFM, incluido el harness TDD y con los tests dentro de cada tarea (deja ~4 h para los dos changes opcionales y ~8,25 h de margen para documentación, despliegue e imprevistos). Desglose en `tasks.md`.
- Base de datos MySQL 8.4 nueva con las tablas `users`, `sessions`, `photos`, `tags`, `photo_tags` y `folders`.
- Sin dependencias externas de infraestructura: no hay SMTP ni Redis.
