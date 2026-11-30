# CORE-5.1 · Suite de aislamiento entre usuarios A/B

| Campo | Valor |
|---|---|
| Estado | Pendiente |
| Tipo | Calidad |
| Historias | [HU-07](../historias/HU-07-privacidad-entre-usuarios.md) |
| Tarea | 5.1 de [`add-photo-library-core/tasks.md`](../../openspec/changes/add-photo-library-core/tasks.md) |
| Estimación | 0,75 h |
| Depende de | [CORE-3.6](CORE-3.6-carpetas.md) |

## Objetivo

Una red de seguridad automática: el usuario B nunca obtiene nada del usuario A, en ningún endpoint.

## Alcance

- Suite que crea A y B, da a A una foto, etiqueta y carpeta, y recorre todos los endpoints con ID o listado como B.

**Fuera de alcance:**

- Endpoints de los changes opcionales (se añaden en sus tickets).

## Escenarios que se prueban primero (TDD)

Cada uno con su test en rojo antes del código; se marcan cuando están en verde.

- [ ] `access-control / Usuario B frente a los datos de A`
- [ ] `access-control / Intento de crear un recurso a nombre de otro`

## Diseño técnico

- Tabla de casos (método, ruta, cuerpo) que se amplía con cada endpoint nuevo; esperado: `404` o listado sin datos de A.

## Requisitos técnicos y de seguridad

- Un fallo de esta suite bloquea el merge en CI.

## Tests

- Integración contra `mysql-test`.

## Criterio de cierre

Todos los endpoints del core en la tabla y en verde. Además, la definición de hecho común (ver [índice](README.md#definición-de-hecho)).
