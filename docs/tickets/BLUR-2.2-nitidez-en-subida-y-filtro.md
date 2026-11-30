# BLUR-2.2 · Nitidez en la subida, en la API y filtro de borrosas

| Campo | Valor |
|---|---|
| Estado | Pendiente |
| Tipo | Backend |
| Historias | [HU-08](../historias/HU-08-detectar-fotos-borrosas.md) |
| Tarea | 2.2 de [`add-blur-detection/tasks.md`](../../openspec/changes/add-blur-detection/tasks.md) |
| Estimación | 0,25 h |
| Depende de | [BLUR-1.1](BLUR-1.1-migracion-blur.md), [BLUR-2.1](BLUR-2.1-calculo-de-nitidez.md) |

## Objetivo

Puntuar cada foto al subirla y poder ver solo las borrosas.

## Alcance

- Calcular `blur_score` en la subida reutilizando la imagen decodificada.
- Exponer `blurScore` e `isBlurry` en la galería y el detalle.
- Filtro `blurry=true`.

**Fuera de alcance:**

- Orden por nitidez (BLUR-2.3).

## Escenarios que se prueban primero (TDD)

Cada uno con su test en rojo antes del código; se marcan cuando están en verde.

- [ ] `blur-detection / El análisis no bloquea la subida`
- [ ] `blur-detection / Detalle de una foto borrosa`
- [ ] `blur-detection / Filtro de borrosas`
- [ ] `blur-detection / Solo las propias`
- [ ] `blur-detection / Cambio de umbral sin recálculo`

## Diseño técnico

- Si el cálculo falla: `blur_score = NULL` e `isBlurry: false`; la subida sigue.
- `blurry=true` es un `AND blur_score < ?` sobre la consulta normal de la galería (mismo orden y cursor).
- `isBlurry` se calcula con el umbral vigente, nunca se guarda.

## Requisitos técnicos y de seguridad

- El filtro respeta las reglas de propiedad como el resto de la galería.

## Tests

- Unitarios de `app/photo` con un `ImageProcessor` falso que falla; integración del filtro.

## Criterio de cierre

Escenarios en verde y el filtro en la suite A/B. Además, la definición de hecho común (ver [índice](README.md#definición-de-hecho)).
