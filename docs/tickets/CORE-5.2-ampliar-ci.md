# CORE-5.2 · Ampliar la CI con lint, MySQL y e2e

| Campo | Valor |
|---|---|
| Estado | Pendiente |
| Tipo | Calidad |
| Historias | — (infraestructura) |
| Tarea | 5.2 de [`add-photo-library-core/tasks.md`](../../openspec/changes/add-photo-library-core/tasks.md) |
| Estimación | 0,25 h |
| Depende de | [CORE-1.0](CORE-1.0-harness-tdd.md), [CORE-1.2](CORE-1.2-entorno-docker.md) |

## Objetivo

Que la CI ejecute exactamente lo mismo que en local, incluida la integración y los recorridos completos.

## Alcance

- Añadir a `.github/workflows/ci.yml` `make lint`, el servicio `mysql-test` y `make e2e`.

**Fuera de alcance:**

- Despliegue automático (README, sección 2.4).

## Escenarios que se prueban primero (TDD)

_Ninguno: es un ticket de infraestructura sin comportamiento del producto._

## Diseño técnico

- Los mismos comandos de `make` que en local, todo en Docker.

## Requisitos técnicos y de seguridad

- El PR no se puede fusionar con la CI en rojo.

## Tests

- Un PR de prueba con un test roto falla en CI.

## Criterio de cierre

La CI completa en verde en `main`. Además, la definición de hecho común (ver [índice](README.md#definición-de-hecho)).
