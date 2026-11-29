## Purpose

Permite a cada usuario subir sus fotos a Enfoca, verlas en una galería ordenada, abrir su detalle, descargarlas y borrarlas. La subida debe ser cómoda (varias a la vez, arrastrar y soltar) y a la vez segura: solo imágenes reales, con límites que protejan el servidor y sin exponer metadatos sensibles como la ubicación.

## ADDED Requirements

### Requirement: Subida de una o varias fotos

El sistema SHALL aceptar `POST /api/v1/photos` con `multipart/form-data` y entre 1 y 20 ficheros en el campo `files`. Cada fichero SHALL procesarse de forma independiente y la respuesta SHALL ser `207` con un resultado por fichero en el mismo orden: `{"results": [{"filename", "status": "created", "photo": {...}} | {"filename", "status": "rejected", "error": {"code", "message"}}]}`. Las fotos aceptadas SHALL quedar a nombre del usuario de la sesión y sin carpeta.

#### Scenario: Subida de tres fotos válidas

- **WHEN** Ada sube 3 JPEG válidos de 4 MB cada uno
- **THEN** la respuesta es `207` con 3 resultados `created`, cada uno con `id`, `thumbnailUrl`, `width`, `height`, `takenAt` y `uploadedAt`, y las 3 aparecen en su galería

#### Scenario: Éxito parcial

- **WHEN** Ada sube 2 JPEG válidos y 1 fichero PDF renombrado a `foto.jpg`
- **THEN** la respuesta es `207` con 2 resultados `created` y 1 `rejected` con `code: "unsupported_type"`, y solo se guardan las 2 fotos válidas

#### Scenario: Más de 20 ficheros

- **WHEN** se envían 21 ficheros en una sola petición
- **THEN** la respuesta es `422` con `code: "too_many_files"` y no se guarda ninguno

### Requirement: Solo imágenes reales y de tamaño acotado

El sistema SHALL determinar el tipo de cada fichero por su contenido (firma de bytes), nunca por la extensión ni por el `Content-Type` que envía el cliente, y SHALL aceptar solo JPEG, PNG y WebP. SHALL rechazar un fichero de más de 15 MB (`code: "file_too_large"`), uno con más de 50 megapíxeles (`code: "image_too_large"`, comprobado leyendo las dimensiones antes de decodificar la imagen completa) y uno que no se pueda decodificar (`code: "invalid_image"`). La petición completa SHALL cortarse con `413` si supera 310 MB.

#### Scenario: Extensión engañosa

- **WHEN** se sube un fichero HTML con nombre `gato.png` y `Content-Type: image/png`
- **THEN** el resultado de ese fichero es `rejected` con `code: "unsupported_type"`

#### Scenario: Bomba de descompresión

- **WHEN** se sube un PNG de 200 KB que declara unas dimensiones de 20.000 × 20.000 píxeles
- **THEN** el resultado es `rejected` con `code: "image_too_large"` y el servidor no reserva memoria para decodificarlo

#### Scenario: Fichero demasiado grande

- **WHEN** se sube un JPEG de 16 MB
- **THEN** el resultado de ese fichero es `rejected` con `code: "file_too_large"`

### Requirement: Cuota por usuario

El sistema SHALL limitar a cada usuario a 2.000 fotos y 2 GB de originales en total. Un fichero que haría superar cualquiera de los dos límites SHALL rechazarse con `code: "quota_exceeded"`, y los ficheros de la misma petición que sí caben SHALL guardarse.

#### Scenario: Cuota casi llena

- **WHEN** Ada tiene 1.999 fotos y sube 3 fotos válidas
- **THEN** la primera se guarda y las otras dos se rechazan con `code: "quota_exceeded"`

### Requirement: Miniatura y metadatos sin datos sensibles

Por cada foto aceptada, el sistema SHALL generar una miniatura JPEG cuyo lado largo mida 400 px (o el original si es menor), recodificada y sin metadatos. De los metadatos EXIF solo SHALL extraer la fecha de captura (`DateTimeOriginal`) y la orientación (aplicada a la miniatura). El sistema SHALL NOT guardar en BD ni devolver en la API coordenadas GPS ni ningún otro dato EXIF. Si la foto no trae fecha de captura, `takenAt` SHALL ser `null`.

#### Scenario: Foto con ubicación GPS

- **WHEN** Ada sube un JPEG con fecha de captura y coordenadas GPS en su EXIF
- **THEN** la foto guarda `takenAt` con esa fecha, la miniatura no contiene ningún bloque EXIF y ninguna respuesta de la API ni columna de la BD contiene las coordenadas

#### Scenario: Foto sin EXIF

- **WHEN** Ada sube un PNG sin metadatos
- **THEN** la foto se guarda con `takenAt: null` y se ordena en la galería por su fecha de subida

### Requirement: Galería paginada con filtros

El sistema SHALL listar las fotos del usuario con `GET /api/v1/photos`, ordenadas por fecha de captura (o fecha de subida si no hay) de más reciente a más antigua, en páginas de 50 con un cursor opaco (`{"items": [...], "nextCursor": "..." | null}`). SHALL admitir los filtros `folder=<id>`, `folder=none` (fotos sin carpeta) y `tags=<id>,<id>` (fotos que tienen **todas** esas etiquetas), combinables entre sí. Un `folder` o `tags` con un ID inexistente o ajeno SHALL responder `404`.

#### Scenario: Primera página

- **WHEN** Ada tiene 120 fotos y llama a `GET /api/v1/photos`
- **THEN** recibe las 50 más recientes y un `nextCursor` no nulo; con ese cursor recibe las 50 siguientes, y en la tercera página las 20 restantes con `nextCursor: null`

#### Scenario: Filtro por carpeta y etiquetas

- **WHEN** Ada llama a `GET /api/v1/photos?folder=<Viajes>&tags=<playa>,<atardecer>`
- **THEN** recibe solo sus fotos que están en la carpeta Viajes y tienen a la vez las etiquetas playa y atardecer

#### Scenario: Usuario sin fotos

- **WHEN** un usuario recién registrado llama a `GET /api/v1/photos`
- **THEN** recibe `{"items": [], "nextCursor": null}`

### Requirement: Detalle de una foto

El sistema SHALL devolver con `GET /api/v1/photos/{id}` el detalle de una foto propia: `id`, `originalFilename`, `mimeType`, `sizeBytes`, `width`, `height`, `takenAt`, `uploadedAt`, `folder` (`{id, name}` o `null`), `tags` (`[{id, name}]`), `thumbnailUrl` y `originalUrl`. Una foto ajena o inexistente SHALL responder `404`.

#### Scenario: Detalle propio

- **WHEN** Ada pide el detalle de una foto suya en la carpeta Viajes con la etiqueta playa
- **THEN** la respuesta es `200` con todos los campos, `folder: {"id": ..., "name": "Viajes"}` y `tags: [{"id": ..., "name": "playa"}]`

#### Scenario: Detalle ajeno

- **WHEN** Bruno pide el detalle de esa foto de Ada
- **THEN** la respuesta es `404`

### Requirement: Descarga del original y de la miniatura

El sistema SHALL servir el fichero original con `GET /api/v1/photos/{id}/original` y la miniatura con `GET /api/v1/photos/{id}/thumbnail`, solo a su propietario, con el `Content-Type` del tipo validado en la subida y un `Content-Disposition` con el nombre original saneado (sin rutas, comillas ni caracteres de control).

#### Scenario: Descarga propia

- **WHEN** Ada descarga el original de su foto `vacaciones 2025.jpg`
- **THEN** la respuesta es `200`, `Content-Type: image/jpeg`, el cuerpo es idéntico byte a byte al fichero subido y `Content-Disposition` contiene `vacaciones 2025.jpg`

#### Scenario: Descarga ajena

- **WHEN** Bruno intenta descargar el original o la miniatura de esa foto
- **THEN** ambas respuestas son `404`

### Requirement: Borrado de fotos

El sistema SHALL borrar una foto propia con `DELETE /api/v1/photos/{id}` y varias con `POST /api/v1/photos/bulk-delete` y `{"ids": [...]}` (entre 1 y 100 IDs), respondiendo `204`. Borrar una foto SHALL eliminar su registro, sus asociaciones con etiquetas, su fichero original y su miniatura del almacenamiento. El borrado es definitivo (no hay papelera).

#### Scenario: Borrado individual

- **WHEN** Ada borra una foto suya
- **THEN** la respuesta es `204`, la foto deja de aparecer en la galería, su detalle responde `404` y sus dos ficheros ya no existen en disco

#### Scenario: Borrado de una foto ajena

- **WHEN** Bruno llama a `DELETE /api/v1/photos/{id}` con una foto de Ada
- **THEN** la respuesta es `404` y la foto de Ada y sus ficheros siguen existiendo

#### Scenario: Borrado en bloque válido

- **WHEN** Ada envía `bulk-delete` con 10 IDs de fotos suyas
- **THEN** la respuesta es `204` y las 10 fotos y sus ficheros desaparecen

### Requirement: Experiencia de subida y galería en el frontend

El frontend SHALL ofrecer una zona de arrastrar y soltar (y un botón de selección) que valide en el cliente tipo y tamaño antes de enviar, muestre el progreso y, al terminar, el resultado por fichero con el motivo de cada rechazo. La galería SHALL mostrar las miniaturas en cuadrícula con carga de más páginas al llegar al final, permitir selección múltiple y mostrar un estado vacío con la llamada a "Sube tus fotos" cuando no hay fotos.

#### Scenario: Rechazo visible

- **WHEN** Ada arrastra 5 fotos y una es un fichero de 20 MB
- **THEN** la interfaz marca ese fichero como "Demasiado grande (máx. 15 MB)" sin enviarlo y sube las otras 4
