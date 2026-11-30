# HU-06 · Mantener ordenadas mis etiquetas y carpetas

| Campo | Valor |
|---|---|
| Estado | Pendiente |
| Prioridad | Must |
| Estimación | 1 h |
| Change | `add-photo-library-core` |
| Capabilities | [`tags`](../../openspec/changes/add-photo-library-core/specs/tags/spec.md), [`folders`](../../openspec/changes/add-photo-library-core/specs/folders/spec.md) |
| Tareas | 3.5, 3.6, 4.5 |
| Depende de | HU-03 |

## Historia

> **Como** usuario que ya organiza sus fotos, **quiero** corregir y limpiar mis etiquetas y carpetas (renombrar, quitar, borrar), **para** que la organización siga siendo útil con el tiempo.

## Criterios de aceptación

1. **Dado** que etiqueto con `"  Playa   del  Norte "`, **cuando** se guarda, **entonces** queda como `playa del norte`; y un nombre como `<script>` se rechaza. _(tags / Normalización; Nombre inválido)_
2. **Dado** una foto con la etiqueta `2025`, **cuando** pulso en su chip, **entonces** se quita de esa foto y las demás la conservan. _(tags / Quitar una etiqueta)_
3. **Dado** mis etiquetas, **cuando** abro la lista, **entonces** veo cada una con su número de fotos y puedo borrar una sin borrar ninguna foto. _(tags / Listado; Borrado de etiqueta propia)_
4. **Dado** la carpeta `Viajes`, **cuando** la renombro a `Viajes 2025`, **entonces** sus fotos siguen en ella. _(folders / Renombrado)_
5. **Dado** que ya tengo `Viajes`, **cuando** intento crear `viajes` o un nombre con `/`, **entonces** se rechaza; otro usuario sí puede tener su propia `Viajes`. _(folders / Duplicado del mismo usuario; Nombre inválido; Mismo nombre en otro usuario)_
6. **Dado** 2 fotos en una carpeta, **cuando** las saco de ella, **entonces** pasan a «Sin carpeta». _(folders / Sacar de la carpeta)_

## Escenarios de la spec

- [ ] `tags / Normalización`
- [ ] `tags / Nombre inválido`
- [ ] `tags / Quitar una etiqueta`
- [ ] `tags / Listado`
- [ ] `tags / Borrado de etiqueta propia`
- [ ] `folders / Renombrado`
- [ ] `folders / Duplicado del mismo usuario`
- [ ] `folders / Nombre inválido`
- [ ] `folders / Mismo nombre en otro usuario`
- [ ] `folders / Sacar de la carpeta`

## Fuera de alcance

- Renombrar etiquetas (se quita y se añade la nueva) y carpetas anidadas.
