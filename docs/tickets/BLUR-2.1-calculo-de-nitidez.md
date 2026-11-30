# BLUR-2.1 · Cálculo de nitidez (varianza del Laplaciano)

| Campo | Valor |
|---|---|
| Estado | Pendiente |
| Tipo | Backend |
| Historias | [HU-08](../historias/HU-08-detectar-fotos-borrosas.md) |
| Tarea | 2.1 de [`add-blur-detection/tasks.md`](../../openspec/changes/add-blur-detection/tasks.md) |
| Estimación | 0,25 h |
| Depende de | [CORE-3.2](CORE-3.2-subida-de-fotos.md) |

## Objetivo

Puntuar la nitidez de una imagen en el servidor, sin servicios externos.

## Alcance

- Función de nitidez en `internal/adapters/imaging` (arquitectura hexagonal: vive en el adaptador de imágenes).

**Fuera de alcance:**

- Integración en la subida (BLUR-2.2).

## Escenarios que se prueban primero (TDD)

Cada uno con su test en rojo antes del código; se marcan cuando están en verde.

- [ ] `blur-detection / Foto nítida`
- [ ] `blur-detection / Foto movida`

## Diseño técnico

- Redimensionar a 512 px de lado largo, escala de grises, kernel 3×3 `[[0,1,0],[1,-4,1],[0,1,0]]`, varianza de la respuesta.
- Umbral `BLUR_THRESHOLD` (100 por defecto) desde la configuración.

## Requisitos técnicos y de seguridad

- Menos de 50 ms por foto; sin CGO ni OpenCV.

## Tests

- Dos imágenes de prueba: una nítida y la misma con desenfoque gaussiano (puntuación ≥ 100 y < 100).

## Criterio de cierre

Escenarios en verde. Además, la definición de hecho común (ver [índice](README.md#definición-de-hecho)).
