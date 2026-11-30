# IA-3.1 · Ajustes de IA, «Sugerir con IA» y revisión

| Campo | Valor |
|---|---|
| Estado | Pendiente |
| Tipo | Frontend |
| Historias | [HU-10](../historias/HU-10-activar-ia-con-consentimiento.md), [HU-11](../historias/HU-11-revisar-sugerencias-ia.md) |
| Tarea | 3.1 de [`add-ai-autotagging/tasks.md`](../../openspec/changes/add-ai-autotagging/tasks.md) |
| Estimación | 0,5 h |
| Depende de | [IA-2.3](IA-2.3-endpoint-de-sugerencias.md), [CORE-4.5](CORE-4.5-detalle-y-acciones-en-bloque.md) |

## Objetivo

Activar la IA de forma informada y revisar sus sugerencias antes de aplicarlas.

## Alcance

- Ajustes con el texto de consentimiento y el interruptor.
- Botón «Sugerir con IA» sobre la selección, con progreso.
- Vista de revisión: aceptar o descartar cada sugerencia o todas.

**Fuera de alcance:**

- Aceptar solo una parte de una sugerencia.

## Escenarios que se prueban primero (TDD)

Cada uno con su test en rojo antes del código; se marcan cuando están en verde.

- [ ] `ai-tagging / Activación informada`
- [ ] `ai-tagging / Aceptar todas`
- [ ] `ai-tagging / Descartar una sugerencia`

## Diseño técnico

- Aceptar: buscar la carpeta por nombre en `GET /api/v1/folders` o crearla (si `409`, releer la lista), y después `POST /api/v1/photos/move` y `POST /api/v1/photos/tags`, agrupando por carpeta para «aceptar todas».
- Descartar solo la quita de la vista.
- Con `aiAvailable: false` no se muestra nada de IA.

## Requisitos técnicos y de seguridad

- Las sugerencias solo viven en memoria de la vista; nada en el almacenamiento del navegador.

## Tests

- React Testing Library con `fetch` simulado: texto de consentimiento, secuencia de llamadas al aceptar y descartar sin llamadas.

## Criterio de cierre

Escenarios en verde. Además, la definición de hecho común (ver [índice](README.md#definición-de-hecho)).
