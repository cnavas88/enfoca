## Purpose

Garantiza la promesa central de Enfoca: **cada usuario solo puede ver, descargar, modificar o borrar lo que él mismo ha subido o creado**. Define una sola vez las fronteras entre usuarios que todas las demás capabilities (fotos, etiquetas, carpetas y las futuras de IA y borrosas) deben respetar —por eso las demás specs no repiten el escenario «otro usuario recibe 404»—, cómo se entregan las imágenes sin exponerlas y las protecciones web transversales.

## ADDED Requirements

### Requirement: Todo dato de usuario tiene un propietario

Cada foto, fichero de imagen, etiqueta, carpeta y sesión SHALL pertenecer a exactamente un usuario (`owner_id` no nulo), asignado en el momento de crearlo a partir de la sesión. El sistema SHALL ignorar cualquier `owner_id`, `userId` o campo equivalente que llegue en el cuerpo, la query o la ruta de una petición.

#### Scenario: Intento de crear un recurso a nombre de otro

- **WHEN** Bruno, autenticado, envía `POST /api/v1/folders` con `{"name": "Viaje", "ownerId": "<id de Ada>"}`
- **THEN** la carpeta se crea con Bruno como propietario y no aparece en ninguna consulta de Ada

### Requirement: Un recurso ajeno es indistinguible de uno inexistente

Toda petición que lea, modifique, descargue o borre un recurso por su ID SHALL responder `404` con `{"error": {"code": "not_found"}}` cuando el recurso pertenece a otro usuario, con el mismo código y el mismo cuerpo que si el ID no existiera. El sistema SHALL NOT responder `403` ni ningún otro código o mensaje que permita deducir que el recurso existe.

#### Scenario: Ver la foto de otro usuario

- **WHEN** Bruno llama a `GET /api/v1/photos/{id}` con el ID de una foto de Ada
- **THEN** la respuesta es `404` con `code: "not_found"`, idéntica a la de `GET /api/v1/photos/{uuid-que-no-existe}`

#### Scenario: Borrar la carpeta de otro usuario

- **WHEN** Bruno llama a `DELETE /api/v1/folders/{id}` con el ID de una carpeta de Ada
- **THEN** la respuesta es `404` y la carpeta de Ada sigue intacta con todas sus fotos

### Requirement: Los listados solo contienen datos propios

Todo listado (galería de fotos, etiquetas, carpetas y sus recuentos) SHALL incluir exclusivamente recursos del usuario de la sesión, sin importar los filtros o parámetros que se envíen.

#### Scenario: Galería con filtro de carpeta ajena

- **WHEN** Bruno llama a `GET /api/v1/photos?folder=<id de carpeta de Ada>`
- **THEN** la respuesta es `404` con `code: "not_found"` y no se devuelve ninguna foto de Ada

#### Scenario: Recuento de etiquetas

- **WHEN** Ada y Bruno tienen ambos una etiqueta `playa`, Ada con 3 fotos y Bruno con 10, y Ada llama a `GET /api/v1/tags`
- **THEN** Ada ve `playa` con recuento 3 y ningún dato de la etiqueta de Bruno

### Requirement: Las imágenes solo se entregan a su propietario

Los ficheros originales y las miniaturas SHALL servirse únicamente a través de `GET /api/v1/photos/{id}/original` y `GET /api/v1/photos/{id}/thumbnail`, que exigen sesión y comprueban el propietario. No SHALL existir ninguna ruta estática, URL pública ni URL predecible que dé acceso a un fichero de imagen. Las respuestas de imagen SHALL llevar `X-Content-Type-Options: nosniff` y `Cache-Control: private, no-store` en el original o `Cache-Control: private, max-age=86400` en la miniatura (que nunca cambia para un mismo ID; `private` impide que la guarden proxies compartidos). Los ficheros SHALL guardarse en disco con un nombre aleatorio, nunca con el nombre original ni con el ID de usuario.

#### Scenario: Descargar el original de otro usuario

- **WHEN** Bruno llama a `GET /api/v1/photos/{id}/original` con el ID de una foto de Ada
- **THEN** la respuesta es `404` y no se envía ningún byte de la imagen

#### Scenario: Petición de imagen sin sesión

- **WHEN** alguien sin cookie de sesión llama a `GET /api/v1/photos/{id}/thumbnail` con un ID válido
- **THEN** la respuesta es `401` y no se envía la imagen

#### Scenario: Cabeceras de la imagen propia

- **WHEN** Ada descarga la miniatura de su foto
- **THEN** la respuesta es `200` con `Content-Type: image/jpeg`, `Cache-Control: private, max-age=86400` y `X-Content-Type-Options: nosniff`, y la del original lleva `Cache-Control: private, no-store`

### Requirement: Las operaciones en bloque son todo o nada

Toda operación que reciba una lista de IDs (borrar, etiquetar, quitar etiquetas, mover a carpeta) SHALL comprobar que **todos** pertenecen al usuario antes de aplicar nada. Si alguno no existe o es ajeno, SHALL responder `404` con `code: "not_found"` y SHALL NOT modificar ninguno de los recursos de la lista.

#### Scenario: Borrado en bloque con una foto ajena infiltrada

- **WHEN** Bruno envía `POST /api/v1/photos/bulk-delete` con 3 IDs de fotos suyas y 1 ID de una foto de Ada
- **THEN** la respuesta es `404`, no se borra ninguna de las 4 fotos y la foto de Ada sigue intacta

### Requirement: No se pueden mezclar recursos de distintos usuarios

El sistema SHALL impedir, tanto en la aplicación como en el esquema de BD (claves foráneas compuestas con `owner_id`), que una foto quede asociada a una etiqueta o carpeta de otro usuario.

#### Scenario: Mover mis fotos a la carpeta de otro

- **WHEN** Bruno envía `POST /api/v1/photos/move` con IDs de fotos suyas y el `folderId` de una carpeta de Ada
- **THEN** la respuesta es `404` y las fotos de Bruno siguen en su carpeta original

#### Scenario: Garantía en el esquema

- **WHEN** se intenta insertar directamente en BD una fila de `photo_tags` que une una foto de Bruno con una etiqueta de Ada
- **THEN** MySQL rechaza la inserción por violación de clave foránea

### Requirement: Protección CSRF

El sistema SHALL rechazar con `403` y `code: "forbidden_origin"` toda petición `POST`, `PUT`, `PATCH` o `DELETE` cuya cabecera `Origin` esté presente y no coincida con el origen configurado de la aplicación (`APP_BASE_URL`). Junto con la cookie `SameSite=Lax`, esto impide que otra web ejecute acciones con la sesión del usuario.

#### Scenario: Borrado lanzado desde otra web

- **WHEN** llega `DELETE /api/v1/photos/{id}` con la cookie de Ada y `Origin: https://malicioso.example`
- **THEN** la respuesta es `403` y la foto no se borra

### Requirement: Cabeceras de seguridad

Todas las respuestas del backend SHALL incluir `Content-Security-Policy` que al menos contenga `default-src 'self'` y `frame-ancestors 'none'`, `X-Content-Type-Options: nosniff` y `Referrer-Policy: same-origin`.

#### Scenario: Cabeceras en cualquier respuesta

- **WHEN** se llama a `GET /api/v1/me` con o sin sesión
- **THEN** la respuesta incluye las tres cabeceras con esos valores

### Requirement: Los logs no contienen secretos ni datos de imagen

El sistema SHALL NOT escribir en los logs contraseñas, tokens de sesión, valores de cookies, cabeceras `Cookie`/`Set-Cookie` ni contenido de ficheros de imagen. Los logs de petición SHALL registrar método, ruta, código de estado, duración e ID de usuario.

#### Scenario: Login fallido en los logs

- **WHEN** se produce un login con contraseña incorrecta
- **THEN** el log registra el intento fallido con la ruta y el código `401`, pero no contiene la contraseña enviada

### Requirement: Batería de tests de aislamiento

El proyecto SHALL incluir una suite automática de tests de integración que cree dos usuarios (A y B), dé a A al menos una foto, etiqueta y carpeta, y verifique que B recibe `404` (o un listado sin datos de A) en **cada** endpoint que acepta un ID o devuelve un listado. La suite SHALL ejecutarse en CI y un fallo SHALL bloquear el merge. Todo endpoint nuevo que acepte un ID o devuelva un listado SHALL añadirse a la suite en el mismo pull request.

#### Scenario: Usuario B frente a los datos de A

- **WHEN** la suite recorre todos los endpoints con ID o listado autenticada como B
- **THEN** cada endpoint con un ID de A responde `404` y cada listado de B no contiene ningún dato de A
