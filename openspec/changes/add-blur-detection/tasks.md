> Presupuesto del change: **1,5 h**. Depende de `add-photo-library-core`.

## 1. Base de datos

- [ ] 1.1 Migración `0002_blur` con `blur_score`, su `CHECK` y el índice `(owner_id, blur_score, id)` (DDL en design.md); regenerar sqlc [0,25 h]

## 2. Backend

- [ ] 2.1 Cálculo de nitidez en el adaptador de imágenes (`internal/adapters/imaging`, arquitectura hexagonal): redimensionado a 512 px, escala de grises, Laplaciano 3×3 y varianza; umbral desde `BLUR_THRESHOLD` [0,25 h]
- [ ] 2.2 Integrarlo en la subida reutilizando la imagen decodificada, con fallo silencioso; exponer `blurScore` e `isBlurry` (calculado con el umbral vigente); filtro `blurry=true` como `blur_score < umbral` [0,25 h]
- [ ] 2.3 Orden `sort=sharpness` con cursor sobre `(blur_score, id)`, combinable con los filtros, y `422` para valores no válidos [0,25 h]

## 3. Frontend

- [ ] 3.1 Entrada "Borrosas (n)" en la barra lateral, distintivo en miniaturas y "Seleccionar todas" + borrado con confirmación [0,25 h]
- [ ] 3.2 Selector "Ordenar por nitidez" en la galería con la puntuación visible en cada miniatura [0,25 h]

Con TDD, los tests de cada tarea se escriben dentro de ella (por ejemplo, las dos imágenes de prueba, nítida y desenfocada, en la 2.1) y cada endpoint o filtro nuevo se añade a la suite de aislamiento A/B en su propia tarea.
