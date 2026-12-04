# ADR-0001 · Registrar las decisiones de arquitectura con ADR

- **Estado:** Aceptada
- **Fecha:** 2026-11-29
- **Relacionado:** [`docs/arquitectura/README.md`](../README.md), `openspec/changes/*/design.md`

## Contexto

Enfoca es un TFM que se desarrolla con un asistente de IA en sesiones separadas. Las decisiones técnicas estaban repartidas entre los `design.md` de cada change, el README y `AGENTS.md`. Sin un registro único, el asistente (o un revisor) no sabe qué está decidido, por qué, ni qué alternativas ya se descartaron, y tiende a reabrir decisiones cerradas.

## Decisión

Cada decisión con impacto en la arquitectura se registra como un ADR numerado en `docs/arquitectura/adr/`, con formato [MADR](https://adr.github.io/madr/) simplificado: contexto, decisión, alternativas y consecuencias.

- Los ADR son **inmutables** una vez aceptados: si la decisión cambia, se escribe uno nuevo y el antiguo pasa a `Sustituida por ADR-XXXX`.
- El detalle técnico (DDL, endpoints, parámetros) sigue en los `design.md`; el ADR enlaza a él y explica el *porqué*.
- Los diagramas C4 de [`docs/arquitectura/README.md`](../README.md) se actualizan en el mismo cambio que el ADR que los afecta.

## Alternativas consideradas

- **Solo los `design.md` de OpenSpec**: tienen el detalle, pero están por change y se archivan con él; no dan una vista transversal ni conservan el historial de decisiones sustituidas.
- **Una sección del README**: crece sin control y mezcla documentación del producto con justificación técnica.

## Consecuencias

- **Positivas:** un sitio único para el «por qué»; el asistente puede consultar una decisión concreta sin leer todo el diseño.
- **Negativas:** algo de duplicación con los `design.md`. Se mitiga enlazando en lugar de copiar el detalle.
- **Cómo se verifica:** revisión en cada PR que cambie el diseño.
