## Purpose

Permite al usuario ordenar sus fotos en carpetas ("Viajes", "Familia", "Trabajo") de un solo nivel. Cada foto está como mucho en una carpeta, y borrar una carpeta nunca borra fotos. Las carpetas, como todo en Enfoca, son privadas de cada usuario.

## ADDED Requirements

### Requirement: Crear una carpeta

El sistema SHALL crear una carpeta con `POST /api/v1/folders` y `{"name"}`, respondiendo `201` con `{id, name, photoCount: 0, createdAt}`. El nombre SHALL quedar sin espacios en los extremos, tener entre 1 y 60 caracteres y no contener `/`, `\` ni caracteres de control; si no, `422` con `{"field": "name", "rule": "folder_name"}`. Cada usuario SHALL tener como máximo 100 carpetas (`422`, `code: "too_many_folders"`).

#### Scenario: Creación correcta

- **WHEN** Ada crea la carpeta `"  Viajes "`
- **THEN** la respuesta es `201` con `name: "Viajes"` y `photoCount: 0`

#### Scenario: Límite de carpetas

- **WHEN** Ada tiene 100 carpetas e intenta crear otra
- **THEN** la respuesta es `422` con `code: "too_many_folders"`

### Requirement: Nombres únicos por usuario

El sistema SHALL impedir que un usuario tenga dos carpetas con el mismo nombre sin distinguir mayúsculas de minúsculas, respondiendo `409` con `code: "folder_exists"`. Usuarios distintos SHALL poder tener carpetas con el mismo nombre.

#### Scenario: Duplicado del mismo usuario

- **WHEN** Ada tiene `Viajes` e intenta crear `viajes`
- **THEN** la respuesta es `409` con `code: "folder_exists"`

#### Scenario: Mismo nombre en otro usuario

- **WHEN** Ada tiene `Viajes` y Bruno crea `Viajes`
- **THEN** la carpeta de Bruno se crea con `201` y es independiente de la de Ada

### Requirement: Listar carpetas

El sistema SHALL devolver con `GET /api/v1/folders` las carpetas del usuario ordenadas por nombre, cada una con su número de fotos, más el número de fotos sin carpeta: `{"folders": [{id, name, photoCount}], "unfiledCount": n}`.

#### Scenario: Listado

- **WHEN** Ada tiene `Familia` con 4 fotos, `Viajes` con 10 y 6 fotos sin carpeta
- **THEN** recibe ambas carpetas ordenadas por nombre con esos recuentos y `unfiledCount: 6`

### Requirement: Renombrar una carpeta

El sistema SHALL renombrar una carpeta propia con `PATCH /api/v1/folders/{id}` y `{"name"}`, con las mismas reglas de validez y unicidad que al crearla, respondiendo `200` con la carpeta actualizada. Una carpeta ajena o inexistente SHALL responder `404`.

#### Scenario: Renombrado

- **WHEN** Ada renombra `Viajes` a `Viajes 2025`
- **THEN** la respuesta es `200` con el nombre nuevo y las fotos siguen en ella

#### Scenario: Renombrar una carpeta ajena

- **WHEN** Bruno intenta renombrar la carpeta `Viajes` de Ada
- **THEN** la respuesta es `404` y el nombre no cambia

### Requirement: Borrar una carpeta sin perder fotos

El sistema SHALL borrar una carpeta propia con `DELETE /api/v1/folders/{id}`, respondiendo `204`. Las fotos que contenía SHALL pasar a estar sin carpeta y SHALL NOT borrarse. Una carpeta ajena o inexistente SHALL responder `404`.

#### Scenario: Borrar carpeta con fotos

- **WHEN** Ada borra `Viajes`, que contiene 10 fotos
- **THEN** la respuesta es `204`, las 10 fotos siguen existiendo con `folder: null` y aparecen en el filtro `folder=none`

### Requirement: Mover fotos a una carpeta

El sistema SHALL mover fotos con `POST /api/v1/photos/move` y `{"photoIds": [...], "folderId": "<id>" | null}` (entre 1 y 100 fotos), respondiendo `204`. Con `folderId: null` las fotos SHALL quedar sin carpeta. Una foto SHALL estar como máximo en una carpeta: moverla la saca de la anterior. Si alguna foto o la carpeta no existe o es ajena, SHALL responder `404` sin mover nada.

#### Scenario: Mover en bloque

- **WHEN** Ada mueve 8 fotos, 3 de ellas en `Familia`, a `Viajes`
- **THEN** la respuesta es `204`, las 8 están en `Viajes` y `Familia` tiene 3 fotos menos

#### Scenario: Sacar de la carpeta

- **WHEN** Ada mueve 2 fotos con `folderId: null`
- **THEN** las 2 fotos quedan sin carpeta

#### Scenario: Mover a una carpeta ajena

- **WHEN** Bruno intenta mover sus fotos a la carpeta `Viajes` de Ada
- **THEN** la respuesta es `404` y las fotos de Bruno no cambian de carpeta

### Requirement: Carpetas en el frontend

El frontend SHALL mostrar una barra lateral con "Todas", "Sin carpeta" y las carpetas del usuario con sus recuentos; al pulsar una se filtra la galería. SHALL permitir crear, renombrar y borrar carpetas (con confirmación al borrar indicando que las fotos no se borran) y mover las fotos seleccionadas a una carpeta.

#### Scenario: Confirmación de borrado

- **WHEN** Ada pulsa borrar en la carpeta `Viajes` con 10 fotos
- **THEN** se muestra "Se borrará la carpeta Viajes. Sus 10 fotos pasarán a Sin carpeta" y solo se borra si confirma
