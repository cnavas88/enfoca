## Purpose

Permite al usuario describir sus fotos con etiquetas libres ("playa", "cumpleaños", "abuela") y encontrarlas después filtrando por ellas. Las etiquetas son privadas de cada usuario: dos usuarios con la etiqueta "playa" tienen dos etiquetas distintas que nunca se cruzan.

## ADDED Requirements

### Requirement: Normalización y validez del nombre

El sistema SHALL normalizar el nombre de una etiqueta quitando los espacios de los extremos, reduciendo los espacios internos repetidos a uno y pasándolo a minúsculas. Tras normalizar, el nombre SHALL tener entre 1 y 40 caracteres y contener solo letras (incluidas tildes y ñ), dígitos, espacios, guiones y guiones bajos; si no, SHALL rechazarse con `422` y `{"field": "tags", "rule": "tag_name"}`.

#### Scenario: Normalización

- **WHEN** Ada etiqueta una foto con `"  Playa   del  Norte "`
- **THEN** la foto queda con la etiqueta `playa del norte`

#### Scenario: Nombre inválido

- **WHEN** Ada intenta etiquetar con `"<script>"`
- **THEN** la respuesta es `422` con `rule: "tag_name"` y no se crea la etiqueta

### Requirement: Las etiquetas son únicas por usuario y se crean al usarlas

Cada usuario SHALL tener como máximo una etiqueta con cada nombre normalizado. Al asignar un nombre que el usuario aún no tiene, el sistema SHALL crear la etiqueta; si ya la tiene, SHALL reutilizarla. Las etiquetas de un usuario SHALL ser completamente independientes de las de otros usuarios aunque compartan nombre.

#### Scenario: Reutilizar una etiqueta propia

- **WHEN** Ada ya tiene la etiqueta `playa` y etiqueta otra foto con `Playa`
- **THEN** ambas fotos quedan asociadas a la misma etiqueta y Ada sigue teniendo una sola etiqueta `playa`

#### Scenario: Mismo nombre en dos usuarios

- **WHEN** Ada y Bruno etiquetan cada uno una foto suya con `playa`
- **THEN** existen dos etiquetas distintas con IDs distintos y el filtro de Ada por su `playa` no devuelve fotos de Bruno

### Requirement: Asignar etiquetas a una o varias fotos

El sistema SHALL añadir etiquetas con `POST /api/v1/photos/tags` y `{"photoIds": [...], "tags": ["nombre", ...]}` (entre 1 y 100 fotos y entre 1 y 10 nombres por petición), respondiendo `200` con las etiquetas resultantes `[{id, name}]`. Asignar una etiqueta que la foto ya tiene SHALL ser idempotente. Una foto SHALL tener como máximo 30 etiquetas; si la operación haría superarlo en alguna foto, SHALL rechazarse entera con `422` y `code: "too_many_tags"`. Si algún `photoId` no existe o es ajeno, SHALL responder `404` sin aplicar nada.

#### Scenario: Etiquetado en bloque

- **WHEN** Ada selecciona 5 fotos y les añade `vacaciones` y `2025`
- **THEN** la respuesta es `200` y las 5 fotos tienen ambas etiquetas

#### Scenario: Etiquetar una foto ajena

- **WHEN** Bruno envía `photoIds` con una foto suya y una de Ada
- **THEN** la respuesta es `404`, ninguna de las dos fotos cambia y no se crea ninguna etiqueta

### Requirement: Quitar etiquetas de una o varias fotos

El sistema SHALL quitar etiquetas con `POST /api/v1/photos/untag` y `{"photoIds": [...], "tagIds": [...]}`, respondiendo `204`. Quitar una etiqueta que la foto no tiene SHALL ser idempotente. La etiqueta SHALL seguir existiendo aunque se quede sin fotos. Si algún ID de foto o etiqueta no existe o es ajeno, SHALL responder `404` sin aplicar nada.

#### Scenario: Quitar una etiqueta

- **WHEN** Ada quita `2025` de 2 de sus fotos
- **THEN** la respuesta es `204`, esas 2 fotos ya no tienen `2025` y las demás fotos con `2025` la conservan

### Requirement: Listado de etiquetas con recuento

El sistema SHALL devolver con `GET /api/v1/tags` todas las etiquetas del usuario ordenadas por nombre, cada una con el número de fotos propias que la tienen: `[{id, name, photoCount}]`.

#### Scenario: Listado

- **WHEN** Ada tiene `playa` en 3 fotos y `montaña` en ninguna
- **THEN** recibe `[{"name": "montaña", "photoCount": 0}, {"name": "playa", "photoCount": 3}]`

### Requirement: Borrar una etiqueta

El sistema SHALL borrar una etiqueta propia con `DELETE /api/v1/tags/{id}`, quitándola de todas las fotos del usuario, sin borrar ninguna foto, y responder `204`. Una etiqueta ajena o inexistente SHALL responder `404`.

#### Scenario: Borrado de etiqueta propia

- **WHEN** Ada borra `playa`, que tenía en 3 fotos
- **THEN** la respuesta es `204`, las 3 fotos siguen existiendo sin esa etiqueta y `playa` desaparece del listado

#### Scenario: Borrado de etiqueta ajena

- **WHEN** Bruno intenta borrar la etiqueta `playa` de Ada por su ID
- **THEN** la respuesta es `404` y las fotos de Ada conservan la etiqueta

### Requirement: Etiquetado desde el frontend

El frontend SHALL permitir añadir etiquetas a la foto abierta en el detalle y a las fotos seleccionadas en la galería, con autocompletado a partir de las etiquetas existentes del usuario, y quitar una etiqueta con un clic en su chip. La galería SHALL ofrecer un filtro por una o varias etiquetas.

#### Scenario: Autocompletado

- **WHEN** Ada escribe `pla` en el campo de etiquetas
- **THEN** se sugiere `playa` entre sus etiquetas existentes y no se sugiere ninguna etiqueta de otro usuario
