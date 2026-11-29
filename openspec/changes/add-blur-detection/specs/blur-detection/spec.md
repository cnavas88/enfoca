## Purpose

Ayuda al usuario a limpiar su biblioteca detectando automáticamente las fotos borrosas en el momento de subirlas y agrupándolas en un filtro para revisarlas y borrarlas en bloque. El análisis es local: la imagen no sale del servidor.

## ADDED Requirements

### Requirement: Puntuación de nitidez al subir

Por cada foto aceptada en `POST /api/v1/photos`, el sistema SHALL calcular una puntuación de nitidez (`blurScore`, número ≥ 0) como la varianza del Laplaciano sobre una copia en escala de grises de 512 px de lado largo, y SHALL considerar borrosa (`isBlurry: true`) toda foto cuya puntuación sea menor que el umbral configurado (`BLUR_THRESHOLD`, 100 por defecto). `isBlurry` SHALL calcularse al consultar a partir de `blurScore` y del umbral vigente, nunca guardarse, de modo que cambiar el umbral se aplica a todas las fotos al instante y sin recalcular nada. El cálculo SHALL hacerse en el servidor sin enviar la imagen a ningún servicio externo. Si el cálculo falla, la foto SHALL guardarse igualmente con `blurScore: null` e `isBlurry: false`.

#### Scenario: Foto nítida

- **WHEN** Ada sube una foto enfocada de un paisaje con mucho detalle
- **THEN** la foto se guarda con un `blurScore` mayor o igual que 100 e `isBlurry: false`

#### Scenario: Foto movida

- **WHEN** Ada sube una foto muy desenfocada
- **THEN** la foto se guarda con un `blurScore` menor que 100 e `isBlurry: true`

#### Scenario: El análisis no bloquea la subida

- **WHEN** el cálculo de nitidez de una foto válida produce un error interno
- **THEN** la foto se guarda con `blurScore: null` e `isBlurry: false` y el resultado de la subida es `created`

#### Scenario: Cambio de umbral sin recálculo

- **WHEN** una foto tiene `blurScore` 120 y se reinicia el backend con `BLUR_THRESHOLD=150`
- **THEN** la foto aparece con `isBlurry: true` y en el filtro `blurry=true` sin ejecutar ningún comando

### Requirement: Nitidez visible en la API

El detalle (`GET /api/v1/photos/{id}`) y cada elemento de la galería SHALL incluir `blurScore` e `isBlurry`. Estos campos SHALL respetar las mismas reglas de propiedad que el resto de la foto.

#### Scenario: Detalle de una foto borrosa

- **WHEN** Ada pide el detalle de una foto suya marcada como borrosa
- **THEN** la respuesta incluye `"isBlurry": true` y su `blurScore`

#### Scenario: Detalle ajeno

- **WHEN** Bruno pide el detalle de esa foto de Ada
- **THEN** la respuesta es `404` y no se revela su puntuación

### Requirement: Filtro de fotos borrosas en la galería

El sistema SHALL admitir el parámetro `blurry=true` en `GET /api/v1/photos` para devolver solo las fotos del usuario con `isBlurry: true`, combinable con `folder` y `tags` y con la misma paginación y orden. Cualquier otro valor de `blurry` SHALL responder `422`.

#### Scenario: Filtro de borrosas

- **WHEN** Ada tiene 100 fotos, 12 de ellas borrosas, y llama a `GET /api/v1/photos?blurry=true`
- **THEN** recibe exactamente esas 12 fotos

#### Scenario: Solo las propias

- **WHEN** Bruno, con 5 fotos borrosas, llama a `GET /api/v1/photos?blurry=true`
- **THEN** recibe solo sus 5 fotos y ninguna de las 12 de Ada

### Requirement: Ordenar por nitidez para elegir la mejor de una ráfaga

El sistema SHALL admitir el parámetro `sort=sharpness` en `GET /api/v1/photos` para devolver las fotos del usuario ordenadas de mayor a menor `blurScore` (las de `blurScore` nulo al final), combinable con `folder`, `tags` y `blurry` y con la misma paginación por cursor. Sin `sort`, o con `sort=date`, se mantiene el orden por fecha. Cualquier otro valor de `sort` SHALL responder `422`. El frontend SHALL ofrecer "Ordenar por nitidez" en la galería y mostrar la puntuación en cada miniatura en ese modo, para que el usuario se quede con las primeras y borre el resto con el borrado en bloque existente.

#### Scenario: Ráfaga ordenada por nitidez

- **WHEN** Ada tiene en la carpeta `Martín pescador` 30 fotos de una ráfaga y llama a `GET /api/v1/photos?folder=<id>&sort=sharpness`
- **THEN** recibe las 30 fotos ordenadas de mayor a menor `blurScore`

#### Scenario: Valor de orden no válido

- **WHEN** se llama a `GET /api/v1/photos?sort=random`
- **THEN** la respuesta es `422` con `{"field": "sort", "rule": "enum"}`

#### Scenario: Ordenar sobre una carpeta ajena

- **WHEN** Bruno llama a `GET /api/v1/photos?folder=<id de una carpeta de Ada>&sort=sharpness`
- **THEN** la respuesta es `404` y no recibe ninguna foto de Ada

### Requirement: Revisión y borrado en bloque desde el frontend

El frontend SHALL mostrar la entrada "Borrosas (n)" en la barra lateral, un distintivo visible en las miniaturas con `isBlurry: true` y, en la vista de borrosas, la acción "Seleccionar todas" que permita borrarlas con el borrado en bloque existente tras una confirmación. El sistema SHALL NOT borrar nunca una foto borrosa sin una acción explícita del usuario.

#### Scenario: Limpieza en bloque

- **WHEN** Ada abre "Borrosas", pulsa "Seleccionar todas", desmarca 2 que quiere conservar y confirma el borrado
- **THEN** se borran las demás fotos seleccionadas y las 2 desmarcadas siguen en su biblioteca

### Requirement: Cálculo para fotos ya existentes

El sistema SHALL ofrecer el comando `enfoca backfill-blur` que calcule la puntuación de todas las fotos con `blurScore` nulo, en lotes de 100, pudiendo interrumpirse y reanudarse sin repetir trabajo.

#### Scenario: Backfill reanudable

- **WHEN** se ejecuta el backfill sobre 500 fotos sin puntuación y se interrumpe tras 300
- **THEN** al volver a ejecutarlo solo procesa las 200 restantes
