# ADR-0014 · Todo en Docker, con el `Makefile` como único punto de entrada

- **Estado:** Aceptada
- **Fecha:** 2026-11-29
- **Relacionado:** [`design.md` del core](../../../openspec/changes/add-photo-library-core/design.md#entorno-docker-desarrollo-y-pruebas), [ticket CORE-1.2](../../tickets/CORE-1.2-entorno-docker.md), [ADR-0016](0016-especificacion-y-tdd-guiado-por-escenarios.md)

## Contexto

El proyecto combina Go, Node, MySQL, sqlc, golang-migrate, linters y Playwright. Instalar y versionar todo eso en cada máquina (y en la CI) es fuente de «en mi máquina funciona». Además, los hooks del asistente de IA necesitan comandos estables para el ciclo TDD.

## Decisión

- **Todo se ejecuta en contenedores**: desarrollo, tests unitarios, integración, e2e, lint y CI. En la máquina solo hacen falta Docker, Docker Compose y `make`.
- `compose.yaml` con los servicios `mysql`, `backend`, `frontend`; perfil `test` con `mysql-test` (en `tmpfs`) y `e2e` (Playwright); perfil `tools` con `go` y `node`, ejecutados con el UID/GID del usuario y cachés en `.cache/`.
- El **`Makefile`** es la única interfaz: `make up`, `test`, `e2e`, `lint`, `migrate`, `trace`, `tdd-*`. La CI ejecuta exactamente los mismos `make`.
- Los tests de integración usan `mysql-test` del compose en lugar de testcontainers.

## Alternativas consideradas

- **Herramientas instaladas en local** (asdf, mise): rápido, pero cada máquina y la CI divergen.
- **Dev Containers**: buena experiencia en VS Code, pero ata a un editor.
- **testcontainers**: exige acceso al socket de Docker desde dentro de un contenedor.

## Consecuencias

- **Positivas:** entorno reproducible; lo que pasa en local pasa en CI; comandos estables para hooks y skill `/tdd`.
- **Negativas:** algo más lento que nativo (arranque de contenedores, volúmenes montados); requiere Docker.
- **Cómo se verifica:** la CI parte de una máquina limpia y solo usa `make`.
