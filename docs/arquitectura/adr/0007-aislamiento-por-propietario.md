# ADR-0007 · Aislamiento por propietario en repositorio y esquema; lo ajeno es `404`

- **Estado:** Aceptada
- **Fecha:** 2026-11-29
- **Relacionado:** spec `access-control`, [`design.md` del core](../../../openspec/changes/add-photo-library-core/design.md#aislamiento-en-la-capa-de-repositorio), [`openspec/config.yaml`](../../../openspec/config.yaml) (principios 1 y 2), [HU-07](../../historias/HU-07-privacidad-entre-usuarios.md)

## Contexto

Enfoca guarda fotos de personas. Que un usuario vea, descargue o modifique datos de otro es el fallo más grave posible, y el más fácil de introducir: basta con olvidar una comprobación en un handler. El diseño tiene que hacerlo **imposible por construcción**, no depender de la disciplina.

## Decisión

1. **El propietario solo sale de la sesión.** El middleware lo pone en el contexto y los handlers lo leen con `auth.UserID(ctx)`. Los DTO de entrada no tienen campo de propietario: un `ownerId` en el cuerpo se ignora.
2. **`ownerID` es el primer parámetro tras `ctx`** en todos los casos de uso y repositorios.
3. **Toda consulta sobre datos de usuario lleva `owner_id = ?`** en el `WHERE`.
4. **Esquema:** tablas de usuario con `UNIQUE (owner_id, id)` y FK compuestas con el propietario primero `(owner_id, x_id) → x(owner_id, id)`. Es imposible asociar la etiqueta o la carpeta de un usuario a la foto de otro.
5. **Ajeno = inexistente:** el repositorio devuelve `ErrNotFound` en ambos casos (es la misma consulta) y HTTP responde `404 not_found` con el mismo cuerpo. Nunca `403`.
6. **Suite de aislamiento A/B obligatoria:** todo endpoint nuevo con ID o listado se añade a ella en el mismo cambio.

## Alternativas consideradas

- **Comprobación en cada handler** (cargar y comparar `owner_id`): depende de no olvidarla nunca.
- **Row-Level Security de la BD**: MySQL no lo tiene.
- **`403` para lo ajeno**: revela que el recurso existe.

## Consecuencias

- **Positivas:** tres barreras independientes (sesión → firma de los métodos → esquema); los fallos se convierten en `404`, nunca en fugas; verificable automáticamente.
- **Negativas:** FK compuestas impiden `ON DELETE SET NULL` y obligan a transacciones en algunos borrados; índices algo más anchos.
- **Cómo se verifica:** suite A/B de `access-control`, tests de integración de repositorios y revisión de `queries/`.
