# Arquitectura de Enfoca

Este documento describe la arquitectura con el **modelo C4** (contexto, contenedores, componentes y despliegue) y enlaza las **decisiones de arquitectura** (ADR) que la justifican.

- Las **specs** de `openspec/` dicen *qué* hace el sistema; los `design.md` de cada change dan el detalle técnico (DDL, endpoints, riesgos).
- Este documento da la **visión de conjunto**: cómo encajan las piezas y por qué se eligieron.
- [`AGENTS.md`](../../AGENTS.md) convierte esta arquitectura en reglas operativas para el asistente de código (dependencias entre capas, contrato JSON, seguridad del frontend).

Si una decisión cambia, se escribe un ADR nuevo que **sustituye** al anterior (el antiguo queda con estado `Sustituido por ADR-XXXX`) y se actualizan los diagramas y el `design.md` afectado.

**Leyenda de los diagramas:** azul oscuro = persona; azul = contenedor o componente propio; gris = sistema externo; cilindro = almacén de datos. Las líneas discontinuas son relaciones opcionales (solo con consentimiento o solo en un change deseable).

---

## Nivel 1 · Contexto del sistema

Quién usa Enfoca y con qué sistemas externos habla.

```mermaid
flowchart TB
    user["<b>Usuario</b><br/>[Persona]<br/>Guarda, organiza y revisa<br/>sus fotos personales"]
    enfoca["<b>Enfoca</b><br/>[Sistema de software]<br/>Gestor web de fotografías personales:<br/>galería, etiquetas, carpetas,<br/>fotos borrosas y sugerencias con IA"]
    claude["<b>API de Claude</b><br/>[Sistema externo · Anthropic]<br/>Visión: sugiere etiquetas y carpeta<br/>a partir de una miniatura"]

    user -- "Sube, organiza y descarga sus fotos<br/>[HTTPS, navegador]" --> enfoca
    enfoca -. "Envía la miniatura (400 px, sin EXIF)<br/>y los nombres de sus carpetas<br/>[HTTPS, solo con consentimiento]" .-> claude

    classDef person fill:#08427b,stroke:#052e56,color:#fff
    classDef system fill:#1168bd,stroke:#0b4884,color:#fff
    classDef external fill:#999,stroke:#6b6b6b,color:#fff
    class user person
    class enfoca system
    class claude external
```

| Elemento | Responsabilidad | Notas |
|---|---|---|
| Usuario | Persona con cuenta propia. Solo ve lo que ha subido o creado. | No hay roles ni administración: todos los usuarios son iguales y están aislados entre sí ([ADR-0007](adr/0007-aislamiento-por-propietario.md)). |
| Enfoca | Todo el producto: cuentas, fotos, etiquetas, carpetas, nitidez y sugerencias. | Un único sistema desplegable ([ADR-0002](adr/0002-spa-y-api-rest-en-el-mismo-origen.md)). |
| API de Claude | Proveedor de visión para el autoetiquetado (change deseable 2). | Opcional: sin `ANTHROPIC_API_KEY` la funcionalidad se oculta. Nunca recibe originales, nombres de fichero, fechas, emails ni IDs ([ADR-0013](adr/0013-ia-con-claude-tras-un-port.md)). |

**Fuera del sistema, a propósito:** no hay servidor de correo (ni verificación de cuenta ni recuperación de contraseña), ni CDN, ni almacenamiento de objetos en la nube, ni analíticas de terceros.

---

## Nivel 2 · Contenedores

Las piezas que se ejecutan por separado y cómo se comunican.

```mermaid
flowchart TB
    user["<b>Usuario</b><br/>[Persona]"]

    subgraph enfoca["Enfoca [Sistema de software]"]
        direction TB
        proxy["<b>Proxy inverso</b><br/>[Contenedor: Caddy]<br/>TLS, sirve la SPA compilada<br/>y redirige /api/* al backend"]
        spa["<b>SPA</b><br/>[Contenedor: React 18 + Vite, JavaScript]<br/>Galería, subida, etiquetas, carpetas<br/>y revisión de sugerencias.<br/>Validaciones previas"]
        api["<b>API REST</b><br/>[Contenedor: Go 1.23, gorilla/mux]<br/>Autenticación, autorización por propietario,<br/>validación, procesado de imágenes<br/>y casos de uso. Hexagonal"]
        db[("<b>Base de datos</b><br/>[Contenedor: MySQL 8.4 LTS]<br/>Usuarios, sesiones, fotos, etiquetas,<br/>carpetas y uso diario de la IA")]
        files[("<b>Almacén de imágenes</b><br/>[Contenedor: volumen de Docker]<br/>Originales y miniaturas<br/>con nombres aleatorios")]
    end

    claude["<b>API de Claude</b><br/>[Sistema externo]"]

    user -- "Usa la aplicación<br/>[HTTPS 443]" --> proxy
    proxy -- "Entrega los ficheros estáticos" --> spa
    spa -- "Llama a /api/v1<br/>[JSON + cookie de sesión, mismo origen;<br/>multipart en la subida]" --> proxy
    proxy -- "Redirige /api/*<br/>[HTTP, red interna]" --> api
    api -- "Lee y escribe<br/>[SQL con sqlc, database/sql]" --> db
    api -- "Guarda y lee ficheros<br/>[sistema de ficheros]" --> files
    api -. "Pide sugerencias<br/>[HTTPS, SDK oficial]" .-> claude

    classDef person fill:#08427b,stroke:#052e56,color:#fff
    classDef container fill:#438dd5,stroke:#2e6295,color:#fff
    classDef external fill:#999,stroke:#6b6b6b,color:#fff
    class user person
    class proxy,spa,api,db,files container
    class claude external
```

| Contenedor | Tecnología | Responsabilidad | Decisiones |
|---|---|---|---|
| Proxy inverso | Caddy | Único punto de entrada. TLS automático, sirve la SPA y redirige `/api/*`. Garantiza que SPA y API comparten origen. En desarrollo hace este papel el proxy de Vite. | [0002](adr/0002-spa-y-api-rest-en-el-mismo-origen.md), [0015](adr/0015-despliegue-en-un-unico-servidor.md) |
| SPA | React 18, Vite, React Router, TanStack Query, Tailwind | Interfaz. Un único punto hace `fetch` (`api/client.js`). No guarda nada persistente en el navegador y vacía la caché en logout o ante un `401`. | [0002](adr/0002-spa-y-api-rest-en-el-mismo-origen.md) |
| API REST | Go 1.23, gorilla/mux, sqlc, argon2id, imaging, goexif, slog | Toda la lógica y toda la seguridad: el backend valida y autoriza siempre, aunque el frontend ya lo haya hecho. | [0003](adr/0003-arquitectura-hexagonal-en-el-backend.md), [0004](adr/0004-sesion-con-cookie-opaca.md), [0007](adr/0007-aislamiento-por-propietario.md), [0009](adr/0009-subida-sincrona-en-la-peticion.md) |
| Base de datos | MySQL 8.4, InnoDB, `utf8mb4` | Fuente de verdad de los datos. Repite como `CHECK` y FK compuestas las reglas de la spec que dependen de una sola fila. | [0005](adr/0005-mysql-con-sqlc-sin-orm.md), [0006](adr/0006-uuidv7-como-clave-primaria.md) |
| Almacén de imágenes | Volumen de Docker en disco local | Bytes de los originales y miniaturas. Nunca se sirve como estático: solo a través de la API. | [0008](adr/0008-imagenes-en-disco-tras-storage.md) |

**Protocolo entre SPA y API:** REST bajo `/api/v1`, todo en JSON (también los errores, con el sobre `{"error": {...}}`), salvo la subida de fotos (`multipart/form-data`) y la entrega de imágenes (bytes). Contrato completo en [`docs/api/openapi.yaml`](../api/openapi.yaml).

---

## Nivel 3 · Componentes de la API REST

El backend sigue una **arquitectura hexagonal** ([ADR-0003](adr/0003-arquitectura-hexagonal-en-el-backend.md)). Las dependencias van siempre hacia dentro: los adaptadores dependen de `app` y de `ports`; `app` depende de `domain` y `ports`; `domain` no depende de nada. Solo `cmd/api` conoce a todos y los cablea.

```mermaid
flowchart TB
    spa["<b>SPA</b><br/>[Contenedor]"]

    subgraph api["API REST [Contenedor: Go]"]
        direction TB

        subgraph driving["Adaptador de entrada"]
            router["<b>Router y middlewares</b><br/>[adapters/http · gorilla/mux]<br/>Sesión → owner en el contexto, Origin (CSRF),<br/>cabeceras de seguridad, MaxBytesReader, logs"]
            handlers["<b>Handlers y DTO</b><br/>[adapters/http]<br/>JSON ↔ casos de uso.<br/>Errores de dominio → HTTP"]
        end

        subgraph core["Núcleo (sin infraestructura)"]
            app["<b>Casos de uso</b><br/>[app/auth · photo · tag · folder · ai]<br/>Orquestan reglas y ports.<br/>ownerID siempre primer parámetro"]
            domain["<b>Dominio</b><br/>[domain/*]<br/>Entidades, value objects, reglas,<br/>errores tipados (ErrNotFound…)"]
            ports["<b>Ports</b><br/>[ports]<br/>Repositorios, Storage, ImageProcessor,<br/>PasswordHasher, Clock, IDGenerator,<br/>LoginLimiter, Tagger"]
        end

        subgraph driven["Adaptadores de salida (implementan ports)"]
            mysql["<b>Repositorios MySQL</b><br/>[adapters/mysql · sqlc]<br/>Toda consulta filtra por owner_id"]
            disk["<b>Storage en disco</b><br/>[adapters/storage/disk]"]
            imaging["<b>Procesador de imágenes</b><br/>[adapters/imaging]<br/>Tipo real, megapíxeles, EXIF sin GPS,<br/>miniatura, nitidez (Laplaciano)"]
            hasher["<b>Hasher</b><br/>[adapters/password · argon2id]"]
            limiter["<b>Limitador de login</b><br/>[en memoria]"]
            tagger["<b>Tagger</b><br/>[adapters/tagger/claude]"]
            sys["<b>Reloj e IDs</b><br/>[UTC, UUIDv7]"]
        end

        main["<b>Composition root</b><br/>[cmd/api]<br/>Config, cableado y arranque"]
    end

    db[("MySQL")]
    files[("Volumen de imágenes")]
    claude["API de Claude<br/>[Sistema externo]"]

    spa -- "JSON /api/v1" --> router
    router --> handlers
    handlers -- "llama" --> app
    app -- "usa" --> domain
    app -- "depende de las interfaces" --> ports
    mysql -. "implementa" .-> ports
    disk -. "implementa" .-> ports
    imaging -. "implementa" .-> ports
    hasher -. "implementa" .-> ports
    limiter -. "implementa" .-> ports
    tagger -. "implementa" .-> ports
    sys -. "implementa" .-> ports
    mysql --> db
    disk --> files
    tagger -. "HTTPS" .-> claude
    main -. "crea y cablea" .-> router
    main -. "crea y cablea" .-> mysql

    classDef container fill:#438dd5,stroke:#2e6295,color:#fff
    classDef component fill:#85bbf0,stroke:#5d82a8,color:#000
    classDef corecomp fill:#1168bd,stroke:#0b4884,color:#fff
    classDef external fill:#999,stroke:#6b6b6b,color:#fff
    class spa container
    class router,handlers,mysql,disk,imaging,hasher,limiter,tagger,sys,main component
    class app,domain,ports corecomp
    class claude external
```

| Componente | Paquete | Responsabilidad |
|---|---|---|
| Router y middlewares | `internal/adapters/http` | Rutas públicas y autenticadas (subrouters). El middleware de sesión busca `sha256(token)` y pone el propietario en el contexto; ningún handler lo lee del cuerpo, la query ni la ruta. Comprobación de `Origin`, CSP, `nosniff`, límite de cuerpo y logs sin datos sensibles. |
| Handlers y DTO | `internal/adapters/http` | DTO de entrada y salida explícitos: nunca se serializa una entidad ni una fila de sqlc. Único sitio que traduce errores de dominio a códigos HTTP (`ErrNotFound` → `404 not_found`, `ErrValidation` → `422` con `fields`). |
| Casos de uso | `internal/app/<contexto>` | Registro, login, logout, subida, galería, detalle, borrado, etiquetas, carpetas, consentimiento y sugerencias. Solo importan `domain` y `ports`. |
| Dominio | `internal/domain/<contexto>` | Reglas puras (normalización de etiquetas, longitudes, límites, errores tipados). Sin `net/http` ni `database/sql`. |
| Ports | `internal/ports` | Interfaces con tipos de dominio. Tiempo e IDs inyectados para que los tests sean deterministas. Cada port tiene un fake en memoria en `internal/testing/fakes`. |
| Repositorios MySQL | `internal/adapters/mysql` | Código generado por sqlc + implementación de los repositorios. `owner_id = ?` en cada `WHERE` ([ADR-0007](adr/0007-aislamiento-por-propietario.md)). Paginación por cursor ([ADR-0010](adr/0010-paginacion-por-cursor.md)). |
| Storage en disco | `internal/adapters/storage/disk` | `Put`, `Open`, `Delete` bajo `DATA_DIR`, con `storage_key` aleatoria ([ADR-0008](adr/0008-imagenes-en-disco-tras-storage.md)). |
| Procesador de imágenes | `internal/adapters/imaging` | Validación por contenido, tope de megapíxeles, EXIF (fecha y orientación, nunca GPS), miniatura de 400 px y puntuación de nitidez ([ADR-0012](adr/0012-nitidez-con-varianza-del-laplaciano.md)). |
| Hasher | `internal/adapters/password` | argon2id con parámetros OWASP ([ADR-0004](adr/0004-sesion-con-cookie-opaca.md)). |
| Limitador de login | adaptador en memoria | 5 fallos por email en 15 minutos → `429` ([ADR-0011](adr/0011-limite-de-intentos-en-memoria.md)). |
| Tagger | `internal/adapters/tagger/claude` | Cliente del SDK oficial con salida estructurada; lo que devuelve se revalida en `app` ([ADR-0013](adr/0013-ia-con-claude-tras-un-port.md)). |
| Composition root | `cmd/api` | Lee la configuración, crea los adaptadores, cablea los casos de uso, aplica migraciones si `AUTO_MIGRATE=true` y arranca HTTP. Sin variables globales ni `init()` con efectos. |

Las reglas de dependencias se comprueban con `depguard` en `make lint`.

### Ejemplo de recorrido: subida de fotos

```mermaid
sequenceDiagram
    autonumber
    participant SPA
    participant MW as Middlewares (http)
    participant H as Handler subida (http)
    participant UC as Caso de uso Upload (app)
    participant IMG as ImageProcessor
    participant ST as Storage
    participant REPO as PhotoRepository (mysql)

    SPA->>MW: POST /api/v1/photos (multipart, cookie)
    MW->>MW: Origin válido, MaxBytesReader, sesión → ownerID en ctx
    MW->>H: petición autenticada
    H->>UC: Upload(ctx, ownerID, ficheros)
    loop por fichero (concurrencia 4)
        UC->>IMG: Validate + Thumbnail + EXIF + nitidez
        IMG-->>UC: metadatos (sin GPS) y miniatura
        UC->>ST: Put(original), Put(miniatura) con storage_key aleatoria
        UC->>REPO: Create(ctx, ownerID, foto)
    end
    UC-->>H: resultado por fichero (aceptado o motivo de rechazo)
    H-->>SPA: 207 JSON con un resultado por fichero
```

---

## Nivel 3 · Componentes de la SPA

```mermaid
flowchart TB
    user["<b>Usuario</b>"]
    subgraph spa["SPA [Contenedor: React + Vite]"]
        direction TB
        routes["<b>Rutas</b><br/>[routes/]<br/>Públicas (login, registro)<br/>y protegidas (galería)"]
        features["<b>Funcionalidades</b><br/>[features/auth · photos · tags · folders · ai]<br/>Componentes y hooks de TanStack Query"]
        validation["<b>Validación previa y límites</b><br/>[shared/validation, shared/limits.js]<br/>Espejo de las reglas de la spec"]
        client["<b>Cliente de la API</b><br/>[api/client.js]<br/>Único fetch: JSON, same-origin,<br/>sobre de error, 401 → clear + /login"]
    end
    api["<b>API REST</b><br/>[Contenedor]"]

    user --> routes
    routes --> features
    features --> validation
    features -- "hooks de TanStack Query" --> client
    client -- "JSON /api/v1 + cookie" --> api

    classDef person fill:#08427b,stroke:#052e56,color:#fff
    classDef container fill:#438dd5,stroke:#2e6295,color:#fff
    classDef component fill:#85bbf0,stroke:#5d82a8,color:#000
    class user person
    class api container
    class routes,features,validation,client component
```

Los componentes no llaman a `fetch`: usan los hooks de `features/*`, que usan `api/client.js`. La validación previa es comodidad, no seguridad: el error del backend se muestra siempre.

---

## Despliegue

**Desarrollo y pruebas** ([ADR-0014](adr/0014-todo-en-docker-con-makefile.md)): todo en Docker Compose, lanzado desde el `Makefile`.

```mermaid
flowchart LR
    dev["Desarrollador<br/>(solo Docker y make)"] -- "make up / test / e2e" --> compose
    subgraph compose["Docker Compose (local y CI)"]
        direction TB
        fe["frontend<br/>node:22-alpine<br/>Vite :5173, proxy /api"]
        be["backend<br/>golang:1.23 + air<br/>:8080"]
        my[("mysql<br/>mysql:8.4<br/>volumen persistente")]
        subgraph test["perfil test"]
            myt[("mysql-test<br/>mysql:8.4 en tmpfs")]
            e2e["e2e<br/>Playwright"]
        end
        subgraph tools["perfil tools"]
            go["go<br/>golang:1.23"]
            node["node<br/>node:22-alpine"]
        end
    end
    fe --> be --> my
    e2e --> fe
    go --> myt
```

**Producción (propuesta)** ([ADR-0015](adr/0015-despliegue-en-un-unico-servidor.md)): un único servidor con Docker Compose. El diagrama y el proceso de despliegue están en la [sección 2.4 del README](../../README.md#24-infraestructura-y-despliegue).

---

## Atributos de calidad y cómo se consiguen

| Atributo | Prioridad | Cómo lo resuelve la arquitectura |
|---|---|---|
| **Privacidad y aislamiento** | Máxima | Propietario solo desde la sesión, `owner_id` en cada consulta, FK compuestas, `404` para lo ajeno, imágenes solo por endpoint autenticado, suite A/B obligatoria ([0004](adr/0004-sesion-con-cookie-opaca.md), [0007](adr/0007-aislamiento-por-propietario.md), [0008](adr/0008-imagenes-en-disco-tras-storage.md)). |
| **Verificabilidad** | Muy alta | Núcleo hexagonal probado con fakes en milisegundos; cada test cita su escenario y la CI lo comprueba ([0003](adr/0003-arquitectura-hexagonal-en-el-backend.md), [0016](adr/0016-especificacion-y-tdd-guiado-por-escenarios.md)). |
| **Simplicidad** (30 h de presupuesto) | Muy alta | Un monolito, una BD, disco local, sin colas ni Redis, sesiones sin job de purga ([0002](adr/0002-spa-y-api-rest-en-el-mismo-origen.md), [0009](adr/0009-subida-sincrona-en-la-peticion.md), [0011](adr/0011-limite-de-intentos-en-memoria.md)). |
| **Robustez ante entradas hostiles** | Alta | Límites de tamaño y número, tipo por contenido, tope de megapíxeles, revalidación de lo que devuelve la IA ([0009](adr/0009-subida-sincrona-en-la-peticion.md), [0013](adr/0013-ia-con-claude-tras-un-port.md)). |
| **Evolución** | Media | Los ports permiten cambiar disco → S3, Claude → otro proveedor o el limitador en memoria → Redis sin tocar el núcleo. |
| **Escalabilidad** | Baja (fuera de alcance) | Una sola instancia. Los puntos que habría que cambiar para escalar están identificados en los ADR 0008, 0009 y 0011. |

---

## Registro de decisiones (ADR)

Formato: [MADR](https://adr.github.io/madr/) simplificado (contexto, decisión, alternativas, consecuencias). Ver [ADR-0001](adr/0001-registrar-decisiones-con-adr.md).

| ADR | Decisión | Estado |
|---|---|---|
| [0001](adr/0001-registrar-decisiones-con-adr.md) | Registrar las decisiones de arquitectura con ADR | Aceptada |
| [0002](adr/0002-spa-y-api-rest-en-el-mismo-origen.md) | Monolito: SPA + API REST JSON en el mismo origen | Aceptada |
| [0003](adr/0003-arquitectura-hexagonal-en-el-backend.md) | Arquitectura hexagonal en el backend Go con gorilla/mux | Aceptada |
| [0004](adr/0004-sesion-con-cookie-opaca.md) | Sesión con cookie opaca y contraseñas con argon2id | Aceptada |
| [0005](adr/0005-mysql-con-sqlc-sin-orm.md) | MySQL 8.4 con sqlc y golang-migrate, sin ORM | Aceptada |
| [0006](adr/0006-uuidv7-como-clave-primaria.md) | UUIDv7 generado en Go como clave primaria | Aceptada |
| [0007](adr/0007-aislamiento-por-propietario.md) | Aislamiento por propietario en repositorio y esquema; lo ajeno es `404` | Aceptada |
| [0008](adr/0008-imagenes-en-disco-tras-storage.md) | Imágenes en disco detrás de `Storage`, servidas solo por la API | Aceptada |
| [0009](adr/0009-subida-sincrona-en-la-peticion.md) | Procesar la subida dentro de la petición, sin colas | Aceptada |
| [0010](adr/0010-paginacion-por-cursor.md) | Galería paginada por cursor opaco | Aceptada |
| [0011](adr/0011-limite-de-intentos-en-memoria.md) | Límite de intentos de login en memoria | Aceptada |
| [0012](adr/0012-nitidez-con-varianza-del-laplaciano.md) | Nitidez con varianza del Laplaciano en Go puro | Aceptada |
| [0013](adr/0013-ia-con-claude-tras-un-port.md) | IA con Claude detrás de un port, con consentimiento y sugerencias efímeras | Aceptada |
| [0014](adr/0014-todo-en-docker-con-makefile.md) | Todo en Docker, con el `Makefile` como único punto de entrada | Aceptada |
| [0015](adr/0015-despliegue-en-un-unico-servidor.md) | Despliegue en un único servidor con Docker Compose y Caddy | Propuesta |
| [0016](adr/0016-especificacion-y-tdd-guiado-por-escenarios.md) | OpenSpec + TDD guiado por escenarios con harness para el asistente de IA | Aceptada |

Para añadir una decisión: copiar [`adr/_plantilla.md`](adr/_plantilla.md) con el siguiente número libre, enlazarla en esta tabla y, si afecta a los diagramas, actualizarlos en el mismo cambio.
