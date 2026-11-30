# HU-07 · Que nadie más pueda ver ni tocar mis fotos

| Campo | Valor |
|---|---|
| Estado | Pendiente |
| Prioridad | Must |
| Estimación | 1,5 h (middlewares 0,5 h, suite de aislamiento 0,75 h, migración con FK compuestas incluida en la tarea 1.3) |
| Change | `add-photo-library-core` |
| Capabilities | [`access-control`](../../openspec/changes/add-photo-library-core/specs/access-control/spec.md) |
| Tareas | 1.3, 2.4, 5.1 |
| Depende de | HU-01 |

## Historia

> **Como** persona que sube fotos de su familia y amigos, **quiero** tener la garantía de que ningún otro usuario puede ver, descargar, modificar ni borrar nada mío, **para** confiar en Enfoca con fotos privadas.

Es una historia transversal: sus criterios se cumplen en todos los endpoints y se verifican con la suite de aislamiento A/B.

## Criterios de aceptación

1. **Dado** que otro usuario envía datos con mi ID de usuario, **cuando** crea algo, **entonces** queda a su nombre, nunca al mío. _(access-control / Intento de crear un recurso a nombre de otro)_
2. **Dado** que otro usuario conoce el ID de una carpeta mía, **cuando** intenta borrarla, filtrar por ella o mover sus fotos a ella, **entonces** recibe `404` y nada mío cambia. _(access-control / Borrar la carpeta de otro usuario; Galería con filtro de carpeta ajena; Mover mis fotos a la carpeta de otro)_
3. **Dado** que dos usuarios tienen la etiqueta `playa`, **cuando** cada uno ve su lista, **entonces** solo ve sus propios recuentos. _(access-control / Recuento de etiquetas)_
4. **Dado** un fallo en el código, **cuando** se intenta asociar una foto mía con una etiqueta de otro usuario, **entonces** la propia base de datos lo rechaza. _(access-control / Garantía en el esquema)_
5. **Dado** que tengo sesión abierta y visito una web maliciosa, **cuando** esa web intenta borrar mis fotos, **entonces** el servidor la rechaza. _(access-control / Borrado lanzado desde otra web)_
6. **Dado** cualquier respuesta del servidor, **cuando** llega al navegador, **entonces** lleva las cabeceras de seguridad, y los logs nunca contienen mi contraseña ni mis tokens. _(access-control / Cabeceras en cualquier respuesta; Login fallido en los logs)_
7. **Dado** un endpoint nuevo, **cuando** se añade al proyecto, **entonces** la suite automática comprueba que otro usuario recibe `404` o un listado sin mis datos. _(access-control / Usuario B frente a los datos de A)_

## Escenarios de la spec

- [ ] `access-control / Intento de crear un recurso a nombre de otro`
- [ ] `access-control / Borrar la carpeta de otro usuario`
- [ ] `access-control / Galería con filtro de carpeta ajena`
- [ ] `access-control / Recuento de etiquetas`
- [ ] `access-control / Mover mis fotos a la carpeta de otro`
- [ ] `access-control / Garantía en el esquema`
- [ ] `access-control / Borrado lanzado desde otra web`
- [ ] `access-control / Cabeceras en cualquier respuesta`
- [ ] `access-control / Login fallido en los logs`
- [ ] `access-control / Usuario B frente a los datos de A`

## Notas

- Los escenarios de aislamiento de las imágenes están en HU-02 y HU-04, y el del borrado en bloque en HU-05.
- Ticket de base de datos asociado (FK compuestas): README, sección 6, Ticket 3.
