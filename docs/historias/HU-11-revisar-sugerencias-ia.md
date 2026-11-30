# HU-11 · Recibir y revisar sugerencias de etiquetas y carpeta

| Campo | Valor |
|---|---|
| Estado | Pendiente |
| Prioridad | Could (deseable 2) |
| Estimación | 1,75 h |
| Change | `add-ai-autotagging` |
| Capabilities | [`ai-tagging`](../../openspec/changes/add-ai-autotagging/specs/ai-tagging/spec.md) |
| Tareas | 2.1, 2.3, 3.1 (del change) |
| Depende de | HU-10, HU-03 |

## Historia

> **Como** usuario con muchas fotos sin organizar, **quiero** que la IA me proponga etiquetas y una carpeta para las fotos que elija, y aceptarlas o descartarlas, **para** organizar mucho más rápido sin que nada cambie sin mi permiso.

## Criterios de aceptación

1. **Dado** que selecciono 3 fotos de una playa, **cuando** pulso «Sugerir con IA», **entonces** veo para cada una hasta 5 etiquetas y una carpeta, y ninguna foto cambia todavía. _(ai-tagging / Sugerencias para tres fotos)_
2. **Dado** que la IA falla en una de las 3, **cuando** termina, **entonces** las otras 2 tienen sus sugerencias y la fallida queda marcada. _(ai-tagging / Fallo del proveedor)_
3. **Dado** una foto de un grupo de amigos, **cuando** recibo las sugerencias, **entonces** son genéricas (`personas`, `terraza`) y nunca nombres, edades ni rasgos personales; las etiquetas inválidas se descartan. _(ai-tagging / Foto con personas; Respuesta con etiqueta inválida)_
4. **Dado** las sugerencias en pantalla, **cuando** acepto todas y la carpeta `Playas` no existe, **entonces** se crea, las fotos se mueven a ella con sus etiquetas y desaparecen de la revisión. _(ai-tagging / Aceptar todas)_
5. **Dado** una sugerencia que no me convence, **cuando** la descarto, **entonces** la foto no cambia. _(ai-tagging / Descartar una sugerencia)_
6. **Dado** que hoy ya he analizado 95 fotos, **cuando** pido sugerencias para 10, **entonces** se rechaza la petición entera indicando el límite de 100 al día. _(ai-tagging / Límite alcanzado)_
7. **Dado** que la petición incluye una foto de otro usuario, **cuando** llega al servidor, **entonces** no se analiza ninguna y esa foto nunca llega al proveedor. _(ai-tagging / Foto ajena en la lista)_

## Escenarios de la spec

- [ ] `ai-tagging / Sugerencias para tres fotos`
- [ ] `ai-tagging / Fallo del proveedor`
- [ ] `ai-tagging / Foto con personas`
- [ ] `ai-tagging / Respuesta con etiqueta inválida`
- [ ] `ai-tagging / Aceptar todas`
- [ ] `ai-tagging / Descartar una sugerencia`
- [ ] `ai-tagging / Límite alcanzado`
- [ ] `ai-tagging / Foto ajena en la lista`

## Fuera de alcance

- Aceptar solo una parte de una sugerencia, guardarla para más tarde o analizar al subir sin pedirlo.

## Notas

- Las sugerencias no se guardan: si se sale de la vista de revisión, hay que pedirlas de nuevo (y cuentan en el límite diario).
