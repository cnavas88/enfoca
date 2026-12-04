# ADR-0016 · OpenSpec + TDD guiado por escenarios con harness para el asistente de IA

- **Estado:** Aceptada
- **Fecha:** 2026-11-30
- **Relacionado:** [`AGENTS.md` §2](../../../AGENTS.md), [`openspec/`](../../../openspec/), skill `.claude/skills/tdd/`, [ticket CORE-1.0](../../tickets/CORE-1.0-harness-tdd.md)

## Contexto

La mayor parte del código la escribe un asistente de IA. Sin control, tiende a escribir código antes que tests, tests que pasan sin probar nada o funcionalidades que nadie pidió. En un producto con requisitos de privacidad estrictos eso es inaceptable.

## Decisión

- **Especificación primero (OpenSpec):** cada change tiene propuesta, diseño, tareas y specs con escenarios verificables. Las specs son la fuente de verdad; si cambia el comportamiento, cambia antes la spec (con aprobación).
- **TDD guiado por escenarios:** cada test cita su escenario (`// Scenario: <capability> / <título>`). Ciclo `tdd-baseline` (verde) → `tdd-red` (debe fallar) → `tdd-green` (todo verde) → refactor.
- **Harness que lo impone:** un hook de Claude Code bloquea editar código de producción fuera de las fases `red`, `green` o `refactor` de la sesión actual; `make trace` falla si un test no cita escenario o cita uno inexistente, también en CI.

## Alternativas consideradas

- **TDD por convención** (solo instrucciones en `AGENTS.md`): el asistente se lo salta en cuanto la tarea se complica.
- **Tests después del código**: no garantizan que cada test pruebe algo ni que cada escenario tenga test.

## Consecuencias

- **Positivas:** trazabilidad completa requisito → escenario → test; ningún comportamiento sin especificar; el asistente no puede saltarse el rojo.
- **Negativas:** más ceremonia por cambio y una tarea inicial (1.0) para construir el harness antes de escribir producto.
- **Cómo se verifica:** `make trace`, `make trace-coverage` y `openspec validate --strict` en CI.
