# Tickets de trabajo

Un ticket por cada tarea de los `tasks.md` de OpenSpec: **33 tickets** (22 del core, 6 de fotos borrosas y 5 de IA). El ID lleva el número de la tarea: `CORE-2.2` es la tarea 2.2 de `add-photo-library-core`, `BLUR-…` de `add-blur-detection` e `IA-…` de `add-ai-autotagging`. Las estimaciones suman exactamente el presupuesto de cada change (17,75 h, 1,5 h y 2,5 h). Con TDD no hay tickets aparte de «escribir tests»: cada ticket incluye los tests de sus escenarios.

Cada ticket enlaza sus historias de [`docs/historias/`](../historias/) y lista los escenarios de la spec que se prueban primero. Todos los escenarios de las specs están en al menos un ticket.

## Tickets

| ID | Ticket | Tipo | Historias | Estimación | Estado |
|---|---|---|---|---|---|
| [CORE-1.0](CORE-1.0-harness-tdd.md) | Harness TDD: ciclo, trazabilidad, informes y CI | Infraestructura | — | 0,75 h | Pendiente |
| [CORE-1.1](CORE-1.1-estructura-repositorio.md) | Estructura del repositorio: backend hexagonal y frontend | Infraestructura | — | 0,5 h | Pendiente |
| [CORE-1.2](CORE-1.2-entorno-docker.md) | Entorno Docker completo: mysql, backend, frontend y perfil de test | Infraestructura | — | 0,5 h | Pendiente |
| [CORE-1.3](CORE-1.3-migracion-inicial.md) | Migración inicial `0001_init` con aislamiento por propietario | Base de datos | HU-07 | 0,75 h | Pendiente |
| [CORE-1.4](CORE-1.4-sqlc-y-configuracion.md) | sqlc y configuración por variables de entorno | Backend | — | 0,5 h | Pendiente |
| [CORE-2.1](CORE-2.1-hash-de-contrasenas.md) | Contraseñas: argon2id y reglas de validez | Backend | HU-01 | 0,5 h | Pendiente |
| [CORE-2.2](CORE-2.2-registro-y-login.md) | Registro y login con límite de intentos | Backend | HU-01 | 1 h | Pendiente |
| [CORE-2.3](CORE-2.3-sesiones-logout-me.md) | Sesiones con cookie opaca, logout y `GET /me` | Backend | HU-01 | 0,5 h | Pendiente |
| [CORE-2.4](CORE-2.4-middlewares-transversales.md) | Middlewares transversales de seguridad | Backend | HU-07 | 0,5 h | Pendiente |
| [CORE-3.1](CORE-3.1-almacenamiento-en-disco.md) | Almacenamiento de ficheros en disco | Backend | HU-02 | 0,5 h | Pendiente |
| [CORE-3.2](CORE-3.2-subida-de-fotos.md) | Subida multipart con validación, miniatura y EXIF sin GPS | Backend | HU-02 | 1,75 h | Pendiente |
| [CORE-3.3](CORE-3.3-galeria-detalle-entrega.md) | Galería con cursor y filtros, detalle y entrega de imágenes | Backend | HU-02, HU-03, HU-04 | 1,5 h | Pendiente |
| [CORE-3.4](CORE-3.4-borrado-de-fotos.md) | Borrado individual y en bloque | Backend | HU-05 | 0,5 h | Pendiente |
| [CORE-3.5](CORE-3.5-etiquetas.md) | Etiquetas: normalización, asignar y quitar en bloque, listado y borrado | Backend | HU-03, HU-06 | 1 h | Pendiente |
| [CORE-3.6](CORE-3.6-carpetas.md) | Carpetas: CRUD, mover fotos en bloque y recuentos | Backend | HU-03, HU-06 | 1 h | Pendiente |
| [CORE-4.1](CORE-4.1-cliente-api-y-rutas.md) | Cliente de API, TanStack Query y rutas protegidas | Frontend | HU-01 | 0,75 h | Pendiente |
| [CORE-4.2](CORE-4.2-pantallas-registro-y-login.md) | Pantallas de registro y login | Frontend | HU-01 | 0,5 h | Pendiente |
| [CORE-4.3](CORE-4.3-galeria.md) | Galería con scroll infinito, selección múltiple y filtros | Frontend | HU-02, HU-03 | 1,75 h | Pendiente |
| [CORE-4.4](CORE-4.4-subida-arrastrar-y-soltar.md) | Subida por arrastrar y soltar | Frontend | HU-02 | 0,75 h | Pendiente |
| [CORE-4.5](CORE-4.5-detalle-y-acciones-en-bloque.md) | Detalle de foto y acciones en bloque | Frontend | HU-03, HU-04, HU-05, HU-06 | 1,25 h | Pendiente |
| [CORE-5.1](CORE-5.1-suite-de-aislamiento.md) | Suite de aislamiento entre usuarios A/B | Calidad | HU-07 | 0,75 h | Pendiente |
| [CORE-5.2](CORE-5.2-ampliar-ci.md) | Ampliar la CI con lint, MySQL y e2e | Calidad | — | 0,25 h | Pendiente |
| [BLUR-1.1](BLUR-1.1-migracion-blur.md) | Migración `0002_blur` | Base de datos | HU-08 | 0,25 h | Pendiente |
| [BLUR-2.1](BLUR-2.1-calculo-de-nitidez.md) | Cálculo de nitidez (varianza del Laplaciano) | Backend | HU-08 | 0,25 h | Pendiente |
| [BLUR-2.2](BLUR-2.2-nitidez-en-subida-y-filtro.md) | Nitidez en la subida, en la API y filtro de borrosas | Backend | HU-08 | 0,25 h | Pendiente |
| [BLUR-2.3](BLUR-2.3-orden-por-nitidez.md) | Orden `sort=sharpness` | Backend | HU-09 | 0,25 h | Pendiente |
| [BLUR-3.1](BLUR-3.1-vista-de-borrosas.md) | Vista «Borrosas» y limpieza en bloque | Frontend | HU-08 | 0,25 h | Pendiente |
| [BLUR-3.2](BLUR-3.2-selector-ordenar-por-nitidez.md) | Selector «Ordenar por nitidez» | Frontend | HU-09 | 0,25 h | Pendiente |
| [IA-1.1](IA-1.1-migracion-ia.md) | Migración `0003_ai` | Base de datos | HU-10 | 0,25 h | Pendiente |
| [IA-2.1](IA-2.1-tagger-claude.md) | Puerto `Tagger` y cliente de Claude | Backend | HU-11 | 1 h | Pendiente |
| [IA-2.2](IA-2.2-consentimiento-ia.md) | Consentimiento de IA | Backend | HU-10 | 0,25 h | Pendiente |
| [IA-2.3](IA-2.3-endpoint-de-sugerencias.md) | `POST /api/v1/ai/suggestions` | Backend | HU-11 | 0,5 h | Pendiente |
| [IA-3.1](IA-3.1-frontend-ia.md) | Ajustes de IA, «Sugerir con IA» y revisión | Frontend | HU-10, HU-11 | 0,5 h | Pendiente |

## Orden de trabajo

1. **CORE-1.0 (harness TDD)** primero: sin él, los hooks no dejan escribir código del producto.
2. Infraestructura: CORE-1.1 → CORE-1.2 → CORE-1.3 → CORE-1.4.
3. Backend y frontend siguiendo la columna «Depende de» de cada ticket, en el orden de historias de [`docs/historias/README.md`](../historias/README.md#backlog-de-historias-de-usuario).
4. Después el change de borrosas (BLUR-*) y por último el de IA (IA-*).

## Cómo se gestiona

**Estados:** `Pendiente` → `En curso` → `En revisión` (PR abierto) → `Hecho` (o `Bloqueado`, con el motivo en el ticket).

1. **Empezar:** cambia el estado a `En curso`, en el ticket y en la tabla de arriba. Comprueba que sus dependencias están `Hecho`.
2. **Desarrollar** con el ciclo TDD (skill `/tdd`, ver [`AGENTS.md`](../../AGENTS.md)): los escenarios del ticket primero en rojo, después el código. Marca cada escenario `[x]` cuando su test está en verde.
3. **Abrir el PR:** rama `ticket/CORE-2.2-registro-y-login`, título `CORE-2.2 (HU-01): registro y login con límite de intentos` (los commits, igual). Estado `En revisión`.
4. **Cerrar:** al fusionar el PR, estado `Hecho`, tarea marcada en el `tasks.md` y escenarios marcados también en su historia.

### Definición de hecho

- Todos los escenarios del ticket tienen un test que los cita (`make trace` en verde).
- La suite completa está en verde (`make tdd-green`) y también la CI.
- Los endpoints nuevos están en la suite de aislamiento A/B.
- El código cumple la arquitectura y las reglas de seguridad de [`AGENTS.md`](../../AGENTS.md) (`make lint` en verde).
- La tarea está marcada en su `tasks.md` y los escenarios en su historia.

**Tickets nuevos:** si hace falta trabajo que no está en un `tasks.md`, primero se añade la tarea al `tasks.md` del change (con estimación) y después se crea el ticket con la [plantilla](_plantilla.md) y el ID de esa tarea.

**Relación con el README del TFM.** Los tres tickets que muestra el README (sección 6) agrupan tickets de aquí: el Ticket 1 son CORE-2.1, CORE-2.2 y CORE-2.3; el Ticket 2 es CORE-4.3, y el Ticket 3 es CORE-1.3.
