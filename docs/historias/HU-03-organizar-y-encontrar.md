# HU-03 · Organizar mis fotos y encontrarlas después

| Campo | Valor |
|---|---|
| Estado | Pendiente |
| Prioridad | Must |
| Estimación | 4 h (etiquetas 1 h, carpetas 1 h, frontend 2 h) |
| Change | `add-photo-library-core` |
| Capabilities | [`tags`](../../openspec/changes/add-photo-library-core/specs/tags/spec.md), [`folders`](../../openspec/changes/add-photo-library-core/specs/folders/spec.md), [`photos`](../../openspec/changes/add-photo-library-core/specs/photos/spec.md) |
| Tareas | 3.5, 3.6, 4.3, 4.5 |
| Depende de | HU-02 |

## Historia

> **Como** usuario con cientos de fotos de viajes y de familia, **quiero** ordenarlas en carpetas y etiquetarlas con mis propias palabras, **para** encontrar en segundos las fotos de un tema aunque estén mezcladas.

## Criterios de aceptación

1. **Dado** que selecciono 5 fotos, **cuando** les añado `vacaciones` y `2025`, **entonces** las 5 quedan con ambas etiquetas, y escribir `Playa` reutiliza mi etiqueta `playa` existente. _(tags / Etiquetado en bloque; Reutilizar una etiqueta propia)_
2. **Dado** que escribo `pla` en el campo de etiquetas, **cuando** aparece el autocompletado, **entonces** solo se sugieren etiquetas mías. _(tags / Autocompletado)_
3. **Dado** que creo la carpeta `Viajes` y muevo 8 fotos a ella, **cuando** miro la barra lateral, **entonces** veo `Viajes` con su número de fotos. _(folders / Creación correcta; Mover en bloque; Listado)_
4. **Dado** que filtro por la carpeta `Viajes` y las etiquetas `playa` y `atardecer`, **cuando** se carga la galería, **entonces** solo veo las fotos de esa carpeta que tienen las dos etiquetas. _(photos / Filtro por carpeta y etiquetas)_
5. **Dado** que borro la carpeta `Viajes` con 10 fotos, **cuando** confirmo el aviso, **entonces** la carpeta desaparece y las 10 fotos pasan a «Sin carpeta». _(folders / Confirmación de borrado; Borrar carpeta con fotos)_
6. **Dado** que otro usuario también tiene una etiqueta `playa`, **cuando** filtro por la mía, **entonces** nunca aparecen sus fotos. _(tags / Mismo nombre en dos usuarios)_

## Escenarios de la spec

- [ ] `tags / Etiquetado en bloque`
- [ ] `tags / Reutilizar una etiqueta propia`
- [ ] `tags / Autocompletado`
- [ ] `tags / Mismo nombre en dos usuarios`
- [ ] `folders / Creación correcta`
- [ ] `folders / Mover en bloque`
- [ ] `folders / Listado`
- [ ] `folders / Confirmación de borrado`
- [ ] `folders / Borrar carpeta con fotos`
- [ ] `photos / Filtro por carpeta y etiquetas`

## Fuera de alcance

- Carpetas anidadas, renombrar etiquetas y búsqueda por texto libre.
- La gestión fina de etiquetas y carpetas (renombrar, quitar, borrar etiquetas, validaciones de nombre) está en HU-06.

## Notas

- Es una de las 3 historias que aparecen en el README (sección 5). Si cambia, se actualizan los dos sitios.
