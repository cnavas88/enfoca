# Backlog de historias de usuario

Todas las historias de Enfoca, una por fichero. Entre todas cubren los **88 escenarios** de las specs de `openspec/`, y cada escenario está exactamente en una historia.

| ID | Historia | Prioridad | Estimación | Change | Estado |
|---|---|---|---|---|---|
| [HU-01](HU-01-crear-cuenta-y-entrar.md) | Crear mi cuenta y entrar de forma segura | Must | 2,5 h | core | Pendiente |
| [HU-02](HU-02-subir-y-ver-fotos.md) | Subir mis fotos y verlas en una galería | Must | 5,5 h | core | Pendiente |
| [HU-03](HU-03-organizar-y-encontrar.md) | Organizar mis fotos y encontrarlas después | Must | 4 h | core | Pendiente |
| [HU-04](HU-04-ver-detalle-y-descargar.md) | Ver una foto en grande y descargar el original | Must | 1 h | core | Pendiente |
| [HU-05](HU-05-borrar-fotos.md) | Borrar las fotos que no quiero conservar | Must | 1 h | core | Pendiente |
| [HU-06](HU-06-gestionar-etiquetas-y-carpetas.md) | Mantener ordenadas mis etiquetas y carpetas | Must | 1 h | core | Pendiente |
| [HU-07](HU-07-privacidad-entre-usuarios.md) | Que nadie más pueda ver ni tocar mis fotos | Must | 1,5 h | core | Pendiente |
| [HU-08](HU-08-detectar-fotos-borrosas.md) | Detectar y limpiar las fotos borrosas | Should | 1 h | blur | Pendiente |
| [HU-09](HU-09-mejor-foto-de-rafaga.md) | Elegir la mejor foto de una ráfaga | Should | 0,5 h | blur | Pendiente |
| [HU-10](HU-10-activar-ia-con-consentimiento.md) | Decidir si uso la IA, sabiendo qué se envía | Could | 0,75 h | IA | Pendiente |
| [HU-11](HU-11-revisar-sugerencias-ia.md) | Recibir y revisar sugerencias de etiquetas y carpeta | Could | 1,75 h | IA | Pendiente |

Changes: core = [`add-photo-library-core`](../../openspec/changes/add-photo-library-core/), blur = [`add-blur-detection`](../../openspec/changes/add-blur-detection/), IA = [`add-ai-autotagging`](../../openspec/changes/add-ai-autotagging/).

**Estimaciones.** Son orientativas para planificar. El presupuesto oficial está en los `tasks.md` de cada change, que además incluyen tareas que no son de ninguna historia (harness, Docker, migraciones, CI).

**Orden recomendado.** HU-01 → HU-07 → HU-02 → HU-04 → HU-05 → HU-03 → HU-06 (MVP), después HU-08 → HU-09 y por último HU-10 → HU-11. La privacidad (HU-07) va pronto porque su suite de aislamiento tiene que acompañar a cada endpoint nuevo.

## Cómo se gestiona

**Estados:** `Pendiente` → `En curso` → `Hecha` (o `Bloqueada`, con el motivo en las notas de la historia).

1. **Empezar una historia:** pasa su estado a `En curso`, en su fichero y en la tabla de arriba.
2. **Desarrollar:** con el ciclo TDD (skill `/tdd`, ver [`AGENTS.md`](../../AGENTS.md)). Cada escenario de la lista se marca `[x]` cuando su test está en verde con `make tdd-green`.
3. **Terminar:** la historia está `Hecha` cuando todos sus escenarios están marcados, se cumplen sus criterios de aceptación y se cumple la definición de hecho:
   - todos los escenarios tienen test que los cita (`make trace` en verde);
   - toda la suite está en verde (`make tdd-green`);
   - la suite de aislamiento A/B cubre los endpoints nuevos;
   - el código cumple las reglas de `AGENTS.md`;
   - las tareas correspondientes están marcadas en `tasks.md`.
4. **Commits y PR:** citan el ticket y su historia: `CORE-3.2 (HU-02): subida multipart con resultado por fichero` (ver [`docs/tickets/`](../tickets/README.md#cómo-se-gestiona)).

**Historias nuevas:** se copia [`_plantilla.md`](_plantilla.md) con el siguiente ID libre. Si la historia trae comportamiento nuevo, primero se añaden sus escenarios a la spec del change (`openspec validate --strict`) y después se enlazan aquí. Un escenario pertenece a una sola historia.

**Tickets.** El trabajo técnico de cada historia está en [`docs/tickets/`](../tickets/): cada ticket indica sus historias y el índice de tickets permite filtrarlos.

**Relación con el README.** HU-01, HU-02 y HU-03 son las tres que muestra el README del TFM (sección 5). Si cambian, se actualizan los dos sitios.
