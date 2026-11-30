# IA-2.1 · Puerto `Tagger` y cliente de Claude

| Campo | Valor |
|---|---|
| Estado | Pendiente |
| Tipo | Backend |
| Historias | [HU-11](../historias/HU-11-revisar-sugerencias-ia.md) |
| Tarea | 2.1 de [`add-ai-autotagging/tasks.md`](../../openspec/changes/add-ai-autotagging/tasks.md) |
| Estimación | 1 h |
| Depende de | [CORE-1.4](CORE-1.4-sqlc-y-configuracion.md) |

## Objetivo

Pedir a Claude etiquetas y carpeta para una miniatura, con salida estructurada y límites de privacidad.

## Alcance

- `ports.Tagger`, `testing/fakes.FakeTagger` y `adapters/tagger/claude` con `github.com/anthropics/anthropic-sdk-go/v2`.

**Fuera de alcance:**

- Otros proveedores.

## Escenarios que se prueban primero (TDD)

Cada uno con su test en rojo antes del código; se marcan cuando están en verde.

- [ ] `ai-tagging / Foto con personas`
- [ ] `ai-tagging / Respuesta con etiqueta inválida`
- [ ] `ai-tagging / Contenido de la petición al proveedor`

## Diseño técnico

- Salida estructurada: `{"tags": string[≤5], "folder": string | null}`.
- Prompt de sistema fijo: solo escena, objetos, animales, lugar, actividad, estación o momento del día; prohibido identificar personas o inferir atributos sensibles y transcribir texto.
- Modelo desde `ANTHROPIC_MODEL`.

## Requisitos técnicos y de seguridad

- Solo se envían la miniatura sin EXIF y los nombres de carpetas del usuario; la clave solo vive en el backend.
- Todo lo que devuelve el modelo se revalida con las reglas de `tags` y `folders`.

## Tests

- Los tests nunca llaman a la API real: `FakeTagger` y un servidor HTTP falso que captura la petición para comprobar qué se envía.

## Criterio de cierre

Escenarios en verde. Además, la definición de hecho común (ver [índice](README.md#definición-de-hecho)).
