## Índice

0. [Ficha del proyecto](#0-ficha-del-proyecto)
1. [Descripción general del producto](#1-descripción-general-del-producto)
2. [Arquitectura del sistema](#2-arquitectura-del-sistema)
3. [Modelo de datos](#3-modelo-de-datos)
4. [Especificación de la API](#4-especificación-de-la-api)
5. [Historias de usuario](#5-historias-de-usuario)
6. [Tickets de trabajo](#6-tickets-de-trabajo)
7. [Pull requests](#7-pull-requests)

---

## 0. Ficha del proyecto

### **0.1. Tu nombre completo:**

Carlos Navas

### **0.2. Nombre del proyecto:**

**Enfoca**

### **0.3. Descripción breve del proyecto:**

Enfoca es una aplicación web para subir tus fotografías, etiquetarlas y organizarlas en carpetas. Además detecta sola las fotos borrosas y usa inteligencia artificial para proponer etiquetas y la carpeta de cada fotografia.

### **0.4. URL del proyecto:**

> Puede ser pública o privada, en cuyo caso deberás compartir los accesos de manera segura. Puedes enviarlos a [alvaro@lidr.co](mailto:alvaro@lidr.co) usando algún servicio como [onetimesecret](https://onetimesecret.com/).

_Pendiente: todavía no hay despliegue._

### 0.5. URL o archivo comprimido del repositorio

> Puedes tenerlo alojado en público o en privado, en cuyo caso deberás compartir los accesos de manera segura. Puedes enviarlos a [alvaro@lidr.co](mailto:alvaro@lidr.co) usando algún servicio como [onetimesecret](https://onetimesecret.com/). También puedes compartir por correo un archivo zip con el contenido

https://github.com/cnavas88/enfoca

---

## 1. Descripción general del producto

> Describe en detalle los siguientes aspectos del producto:

### **1.1. Objetivo:**

> Propósito del producto. Qué valor aporta, qué soluciona, y para quién.

**Propósito.** Que cualquier persona con una biblioteca de fotos grande la tenga ordenada sin hacerlo todo a mano: un espacio privado donde subir sus fotos, encontrarlas por etiquetas o carpetas y quedarse solo con las que valen la pena.

**Problema que resuelve.** Las fotos se acumulan sin orden en el móvil, en discos duros y en servicios en la nube, y clasificarlas a mano es tan tedioso que casi nadie lo hace. El problema es aún mayor para los fotógrafos que disparan en ráfaga: un fotógrafo de fauna hace ráfagas de 30 fotos seguidas del mismo momento, y revisarlas una a una para descartar las movidas o mal enfocadas y quedarse con la más nítida le cuesta muchísimo tiempo. Enfoca quiere ahorrar ese tiempo.

**Valor que aporta.**
- Todas las fotos en un solo sitio, privado para cada usuario: nadie más puede verlas.
- Búsqueda rápida por etiquetas y carpetas.
- Limpieza asistida: las fotos borrosas se marcan solas al subirlas.
- Selección más rápida: dentro de una ráfaga, las fotos se pueden ordenar por nitidez para quedarse con las mejores y borrar el resto de una vez.
- Organización asistida: la IA propone etiquetas y carpeta y el usuario solo confirma.

**Público objetivo.**
- Fotógrafos aficionados de naturaleza, fauna y deporte que disparan en ráfaga y necesitan descartar rápido.
- Usuarios particulares con muchas fotos personales (viajes, familia, eventos).

### **1.2. Características y funcionalidades principales:**

> Enumera y describe las características y funcionalidades específicas que tiene el producto para satisfacer las necesidades identificadas.

#### Resumen

| # | Funcionalidad | Tipo | En una frase |
|---|---|---|---|
| 1 | [Cuenta y acceso](#1--cuenta-y-acceso) | Imprescindible | Registro, login y logout con email y contraseña, mínimo pero seguro. |
| 2 | [Subida de imágenes y galería](#2--subida-de-imágenes-y-galería) | Imprescindible | Subir fotos arrastrando y verlas en una galería ordenada y filtrable. |
| 3 | [Etiquetado](#3--etiquetado) | Imprescindible | Etiquetas libres en una o varias fotos y filtro por etiquetas. |
| 4 | [Organización en carpetas](#4--organización-en-carpetas) | Imprescindible | Carpetas de un nivel para ordenar las fotos. |
| 5 | [Fotos borrosas y orden por nitidez](#5--fotos-borrosas-y-orden-por-nitidez) | Deseable | Marca las borrosas y ordena por nitidez para elegir la mejor de una ráfaga. |
| 6 | [Autoetiquetado con IA](#6--autoetiquetado-con-ia) | Deseable | Claude sugiere etiquetas y carpeta; el usuario acepta o descarta. |

Cada funcionalidad se describe a continuación con su valor, lo que puede hacer el usuario y sus reglas. El detalle verificable (requisitos y escenarios) está en las specs de [`openspec/`](openspec/).

#### 1 · Cuenta y acceso

**Para qué.** Que solo el dueño de las fotos pueda entrar a verlas, con un acceso mínimo pero difícil de atacar.

- El usuario se registra con su email y una contraseña y entra directamente, sin confirmar el email. El email se guarda sin espacios y en minúsculas, así que `Ada@Example.com` y `ada@example.com` son la misma cuenta; si ya existe, se avisa de que el email está registrado.
- La contraseña debe tener entre 12 y 128 caracteres y no puede ser igual al email. Se guarda con argon2id; nunca en claro ni en los logs.
- Para entrar, email y contraseña. Si se equivoca, el mensaje es el mismo tanto si falla el email como la contraseña.
- Tras 5 intentos fallidos con el mismo email en 15 minutos, el acceso se bloquea temporalmente y se indica cuándo volver a intentarlo.
- La sesión vive en una cookie segura que JavaScript no puede leer y caduca a los 30 días. Cada login crea una sesión nueva.
- «Cerrar sesión» invalida la sesión en el servidor: aunque alguien hubiera copiado la cookie, deja de servir.
- Sin sesión, la aplicación lleva siempre a la pantalla de login; si la sesión caduca mientras se usa, también.

_Specs: [`auth`](openspec/changes/add-photo-library-core/specs/auth/spec.md) y [`access-control`](openspec/changes/add-photo-library-core/specs/access-control/spec.md)._

#### 2 · Subida de imágenes y galería

**Para qué.** Reunir las fotos en un solo sitio y encontrarlas rápido.

**Subir fotos**
- Arrastrando y soltando o con un botón, hasta 20 fotos a la vez, en JPEG, PNG o WebP, de hasta 15 MB y 50 megapíxeles cada una.
- El tipo se comprueba por el contenido real del fichero, no por la extensión.
- Al terminar se muestra el resultado de cada fichero: las válidas se guardan aunque otras se rechacen, y de cada rechazo se dice el motivo (demasiado grande, no es una imagen…).
- De cada foto se genera una miniatura y se guardan sus dimensiones y su fecha de captura. **La ubicación GPS nunca se guarda ni se muestra.**

**Galería**
- Cuadrícula de miniaturas, de la foto más reciente a la más antigua por fecha de captura (o de subida, si la foto no la tiene), cargando 50 más al llegar al final.
- Filtros combinables: una carpeta, «Sin carpeta» y una o varias etiquetas (se muestran las fotos que tienen todas).
- Selección múltiple para etiquetar, mover o borrar varias fotos a la vez (hasta 100).
- Detalle de cada foto en grande, con sus etiquetas, carpeta, dimensiones y fecha, y descarga del original.
- El borrado es **definitivo**: elimina la foto y sus ficheros, no hay papelera.
- La primera vez, la galería vacía invita a «Sube tus fotos».

_Spec: [`photos`](openspec/changes/add-photo-library-core/specs/photos/spec.md)._

#### 3 · Etiquetado

**Para qué.** Describir las fotos con palabras propias («playa», «cumpleaños», «martín pescador») y encontrarlas después.

- Añadir etiquetas a la foto abierta o a varias seleccionadas (hasta 10 etiquetas por operación), con autocompletado a partir de las etiquetas que ya existen.
- Las etiquetas se crean solas al usarlas. Se guardan en minúsculas y sin espacios sobrantes, de modo que «Playa» y « playa » son la misma. Miden de 1 a 40 caracteres (letras, números, espacios, `-` y `_`).
- Quitar una etiqueta es un clic en su chip.
- Lista de etiquetas con el número de fotos de cada una. Borrar una etiqueta la quita de todas las fotos, sin borrar ninguna foto.
- Las etiquetas son de cada usuario: aunque dos usuarios tengan «playa», nunca se cruzan.

_Spec: [`tags`](openspec/changes/add-photo-library-core/specs/tags/spec.md)._

#### 4 · Organización en carpetas

**Para qué.** Ordenar las fotos por temas o salidas («Viajes», «Doñana 2026»).

- Barra lateral con «Todas», «Sin carpeta» y las carpetas del usuario, cada una con su número de fotos.
- Crear, renombrar y borrar carpetas, de un solo nivel. Nombres de 1 a 60 caracteres, sin repetir dentro del mismo usuario (sin distinguir mayúsculas).
- Mover a una carpeta, o sacar de ella, las fotos seleccionadas. Una foto está como mucho en una carpeta.
- **Borrar una carpeta nunca borra sus fotos**: pasan a «Sin carpeta», y se avisa al confirmar.

_Spec: [`folders`](openspec/changes/add-photo-library-core/specs/folders/spec.md)._

#### 5 · Fotos borrosas y orden por nitidez

**Para qué.** Descartar rápido lo que no sirve y quedarse con la mejor foto de cada ráfaga.

- Al subir cada foto, Enfoca calcula su nitidez en el propio servidor con la varianza del Laplaciano, un método clásico de visión por computador que no necesita IA ni servicios externos: la foto no sale del servidor.
- Las fotos por debajo de un umbral (configurable, 100 por defecto) se marcan como borrosas, con un distintivo en la miniatura.
- La barra lateral muestra «Borrosas (n)». Desde ahí se pueden revisar, «Seleccionar todas» y borrarlas con confirmación. **Nunca se borra nada automáticamente.**
- **Ordenar por nitidez**: en cualquier vista (por ejemplo, la carpeta de una ráfaga) las fotos se ordenan de la más nítida a la menos, con la puntuación visible. El fotógrafo se queda con las primeras y borra el resto en bloque.

_Spec: [`blur-detection`](openspec/changes/add-blur-detection/specs/blur-detection/spec.md)._

#### 6 · Autoetiquetado con IA

**Para qué.** Ahorrar el trabajo de etiquetar y ordenar a mano, sin ceder el control ni la privacidad.

- Desactivado por defecto. El usuario lo activa en Ajustes después de leer qué se envía y a quién: «la miniatura de las fotos que elijas se enviará a Anthropic (Claude)… No se envía el original, ni la ubicación, ni tus datos personales». Puede desactivarlo cuando quiera.
- Selecciona hasta 20 fotos y pulsa «Sugerir con IA». Con un indicador de progreso, Claude devuelve para cada foto hasta 5 etiquetas y una carpeta sugerida (una existente o un nombre nuevo).
- Son **sugerencias**: aparecen en una vista de revisión donde el usuario acepta cada sugerencia completa (etiquetas y carpeta) o la descarta, una a una o todas a la vez. No se guardan: si sale de la vista, tendrá que pedirlas otra vez. La IA nunca cambia nada por su cuenta.
- Solo describe escena, objetos, animales, lugar y actividad. Tiene prohibido identificar personas o deducir datos sensibles (origen, salud, religión, edad…). Las etiquetas que propone pasan las mismas reglas que las del usuario.
- Límite de 100 fotos analizadas al día por usuario. Si el servidor no tiene la IA configurada, la opción no aparece.

_Spec: [`ai-tagging`](openspec/changes/add-ai-autotagging/specs/ai-tagging/spec.md)._

#### Límites del producto

| Ámbito | Límite |
|---|---|
| Contraseña | De 12 a 128 caracteres; distinta del email |
| Intentos de login | Bloqueo con 5 fallos para un mismo email en 15 min |
| Sesión | Caduca a los 30 días |
| Subida | Hasta 20 fotos por vez; 15 MB y 50 MP por foto; JPEG, PNG o WebP |
| Galería | 50 fotos por página |
| Operaciones en bloque | Hasta 100 fotos |
| Etiquetas | De 1 a 40 caracteres; 10 por operación |
| Carpetas | De 1 a 60 caracteres; un nivel |
| Borrosas | Umbral de nitidez 100 (configurable) |
| IA | 20 fotos por petición; 100 al día; hasta 5 etiquetas por foto |

#### Seguridad y privacidad

Enfoca guarda fotos de personas, así que la seguridad es un requisito funcional más: cada usuario solo puede ver, descargar, modificar o borrar lo que él ha subido, y lo ajeno responde `404`, como si no existiera. El detalle de las medidas está en [2.5. Seguridad](#25-seguridad).

#### Fuera de alcance

- Envío de emails: verificación del email, recuperación de contraseña y avisos.
- Borrar la cuenta, cambiar la contraseña, cerrar todas las sesiones, 2FA y login social.
- Cuotas y máximos por usuario (número de fotos, espacio, carpetas, etiquetas por foto).
- Compartir álbumes públicos o entre usuarios.
- Papelera o recuperación de fotos borradas.
- Detección de fotos duplicadas y agrupación automática de ráfagas (la ráfaga se agrupa con una carpeta o una etiqueta y se ordena por nitidez).
- Búsqueda por texto libre o en lenguaje natural.
- Aceptar solo una parte de una sugerencia de IA (solo etiquetas o solo carpeta) o guardarla para revisarla más tarde.
- Edición de imágenes (recortes, filtros).
- Vídeo, RAW y HEIC.
- Aplicaciones móviles nativas.
- Carpetas anidadas.
- Reconocimiento facial o agrupación por personas.

### **1.3. Diseño y experiencia de usuario:**

> Proporciona imágenes y/o videotutorial mostrando la experiencia del usuario desde que aterriza en la aplicación, pasando por todas las funcionalidades principales.

Recorrido principal del usuario:

**Acceso**
1. **Landing**: explica qué es Enfoca y lleva a registrarse o a iniciar sesión.
2. **Registro**: email y contraseña, con validación en el propio formulario. Al enviarlo se entra directamente en la galería.
3. **Login**: email y contraseña.

**Uso**

4. **Galería vacía**: la primera vez, la llamada «Sube tus fotos» con la zona de arrastrar y soltar.
5. **Subida**: progreso y resultado por fichero, con el motivo de cada rechazo.
6. **Galería**: barra lateral con «Todas», «Sin carpeta», las carpetas y «Borrosas (n)»; barra superior con el filtro de etiquetas y el orden (fecha o nitidez); cuadrícula con selección múltiple para etiquetar, mover, borrar o «Sugerir con IA».
7. **Detalle de foto**: la imagen en grande con sus etiquetas (añadir con autocompletado, quitar con un clic), su carpeta, sus metadatos, el distintivo de borrosa y la descarga del original.

**Ajustes y revisión**

8. **Ajustes**: cerrar sesión y el interruptor de autoetiquetado con IA junto al texto de consentimiento.
9. **Revisión de sugerencias de IA**: cada foto con sus etiquetas y carpeta sugeridas, para aceptar o descartar una a una o todas a la vez.

_Las capturas y el vídeo del recorrido se añadirán cuando exista el frontend._

### **1.4. Instrucciones de instalación:**
> Documenta de manera precisa las instrucciones para instalar y poner en marcha el proyecto en local (librerías, backend, frontend, servidor, base de datos, migraciones y semillas de datos, etc.)

**Todo el proyecto se ejecuta dentro de Docker**, tanto para desarrollar como para hacer las pruebas. No hace falta instalar Go, Node.js ni MySQL en la máquina: cada herramienta corre en su contenedor y se lanza a través del `Makefile`.

Requisitos en la máquina:

- Docker y Docker Compose.
- `make`.
- Variable de entorno `ANTHROPIC_API_KEY`, opcional: solo hace falta para el autoetiquetado con IA.

Comandos previstos (_pendientes hasta que exista código_: los del harness TDD llegan con la tarea 1.0 del core y los de la aplicación con la 1.2):

| Comando | Qué hace |
|---|---|
| `make tdd-baseline` · `tdd-red` · `tdd-green` · `tdd-refactor` | Fases del ciclo TDD (ver [Metodología TDD](#metodología-tdd-guiado-por-escenarios)). |
| `make trace` · `make trace-coverage` | Comprueba que cada test cita un escenario existente; con `-coverage`, lista los escenarios sin test. |
| `make up` | Levanta todo el entorno: MySQL, backend (http://localhost:8080) y frontend (http://localhost:5173). |
| `make migrate` | Aplica las migraciones de base de datos dentro del contenedor del backend. |
| `make test` | Ejecuta los tests de backend (Go) y frontend (Vitest) en contenedores; con la tarea 1.2, también contra una base de datos MySQL efímera. |
| `make e2e` | Ejecuta los tests end-to-end con Playwright en su contenedor contra el entorno levantado. |
| `make lint` | Ejecuta los linters de Go y JavaScript en contenedor. |
| `make down` | Para el entorno. |

En desarrollo y pruebas se usa `COOKIE_SECURE=false`, porque se trabaja por HTTP sin TLS; en cualquier despliegue real la cookie lleva `Secure`. La integración continua ejecuta exactamente los mismos comandos, así que lo que funciona en local funciona en CI.

---

## 2. Arquitectura del Sistema

### **2.1. Diagrama de arquitectura:**
> Usa el formato que consideres más adecuado para representar los componentes principales de la aplicación y las tecnologías utilizadas. Explica si sigue algún patrón predefinido, justifica por qué se ha elegido esta arquitectura, y destaca los beneficios principales que aportan al proyecto y justifican su uso, así como sacrificios o déficits que implica.

Arquitectura cliente-servidor: una SPA en JavaScript consume una API REST en Go que guarda los datos en MySQL y las imágenes en disco. Todos los componentes corren en contenedores de Docker. Frontend y backend se hablan **siempre en JSON** (también los errores), salvo la subida de fotos (`multipart/form-data`, con respuesta JSON) y la entrega de imágenes (bytes).

El backend sigue una **arquitectura hexagonal** (puertos y adaptadores):

```mermaid
flowchart LR
    SPA["SPA React<br/>(validaciones previas)"] -- "JSON /api/v1<br/>cookie de sesión" --> HTTP
    subgraph Backend Go
        HTTP["adapters/http<br/>gorilla/mux, DTO JSON,<br/>middlewares de sesión y seguridad"] --> APP["app<br/>casos de uso"]
        APP --> DOMAIN["domain<br/>entidades y reglas"]
        APP --> PORTS["ports<br/>interfaces"]
        MYSQL["adapters/mysql<br/>sqlc"] -. implementa .-> PORTS
        DISK["adapters/storage/disk"] -. implementa .-> PORTS
        IMG["adapters/imaging<br/>EXIF, miniaturas, nitidez"] -. implementa .-> PORTS
        CLAUDE["adapters/tagger/claude"] -. implementa .-> PORTS
    end
    MYSQL --> DB[("MySQL 8.4")]
    DISK --> FS[("Volumen de imágenes")]
    CLAUDE --> API["API de Claude<br/>(solo miniatura, con consentimiento)"]
```

- **Por qué hexagonal.** Las reglas (aislamiento entre usuarios, validaciones, límites) viven en `domain` y `app`, que no dependen de HTTP ni de MySQL. Así cada escenario de la spec se prueba con fakes en memoria en milisegundos, que es lo que hace viable el TDD, y los adaptadores (disco → S3, Claude → otro proveedor) se cambian sin tocar el núcleo.
- **El backend manda.** Valida y autoriza todo; el frontend solo adelanta validaciones para dar respuesta inmediata.
- **Sacrificios.** Más ficheros e interfaces que un backend en capas simple, y DTO que se mapean a mano. Se acepta porque las reglas de seguridad quedan en un solo sitio y probadas.

Las reglas de dependencias entre capas, el contrato JSON y las reglas de seguridad del frontend están en [`AGENTS.md`](AGENTS.md).

#### Diagramas C4 y decisiones de arquitectura

La arquitectura completa está documentada en [`docs/arquitectura/`](docs/arquitectura/README.md) con el **modelo C4**:

| Nivel | Qué muestra |
|---|---|
| [1 · Contexto](docs/arquitectura/README.md#nivel-1--contexto-del-sistema) | El usuario, Enfoca y la API de Claude (solo con consentimiento). |
| [2 · Contenedores](docs/arquitectura/README.md#nivel-2--contenedores) | Caddy, SPA, API REST, MySQL y el volumen de imágenes, con sus protocolos. |
| [3 · Componentes de la API](docs/arquitectura/README.md#nivel-3--componentes-de-la-api-rest) | Las capas hexagonales, los ports y sus adaptadores, con un diagrama de secuencia de la subida. |
| [3 · Componentes de la SPA](docs/arquitectura/README.md#nivel-3--componentes-de-la-spa) | Rutas, funcionalidades, validación previa y el cliente único de la API. |
| [Despliegue](docs/arquitectura/README.md#despliegue) | Docker Compose en desarrollo, pruebas y CI. |

Cada decisión está justificada en un **ADR** (contexto, decisión, alternativas descartadas y consecuencias) en [`docs/arquitectura/adr/`](docs/arquitectura/README.md#registro-de-decisiones-adr). Las principales:

| ADR | Decisión | Por qué, en una línea |
|---|---|---|
| [0002](docs/arquitectura/adr/0002-spa-y-api-rest-en-el-mismo-origen.md) | Monolito: SPA + API REST JSON en el mismo origen | Lo más simple para 30 h; sin CORS y con la cookie en `SameSite=Lax`. |
| [0003](docs/arquitectura/adr/0003-arquitectura-hexagonal-en-el-backend.md) | Hexagonal en Go con gorilla/mux | Núcleo probado con fakes en milisegundos, que es lo que hace viable el TDD. |
| [0004](docs/arquitectura/adr/0004-sesion-con-cookie-opaca.md) | Cookie opaca + argon2id | Logout real, token inaccesible a JavaScript y BD sin tokens utilizables. |
| [0007](docs/arquitectura/adr/0007-aislamiento-por-propietario.md) | Aislamiento por propietario en repositorio y esquema; lo ajeno es `404` | Imposible por construcción ver datos de otro usuario. |
| [0008](docs/arquitectura/adr/0008-imagenes-en-disco-tras-storage.md) | Imágenes en disco tras `Storage`, solo por la API | Ninguna URL pública; cambiar a S3 es un adaptador nuevo. |
| [0009](docs/arquitectura/adr/0009-subida-sincrona-en-la-peticion.md) | Subida síncrona, sin colas | Sin infraestructura extra; aceptable con pocos usuarios. |
| [0013](docs/arquitectura/adr/0013-ia-con-claude-tras-un-port.md) | Claude tras un port, con consentimiento y sugerencias efímeras | Mínimo de datos a un tercero, nada sin revisar ni validar. |
| [0016](docs/arquitectura/adr/0016-especificacion-y-tdd-guiado-por-escenarios.md) | OpenSpec + TDD guiado por escenarios con harness | El asistente de IA no puede escribir código sin un escenario y un test en rojo. |

### **2.2. Descripción de componentes principales:**

> Describe los componentes más importantes, incluyendo la tecnología utilizada

#### Backend (Go)

| Tecnología | Uso | Por qué |
|---|---|---|
| **Go 1.23+** | Lenguaje del backend | Lenguaje de preferencia del desarrollador. Es rápido, tiene buena concurrencia para procesar imágenes y compila a un único binario. |
| **gorilla/mux** (`github.com/gorilla/mux`) | Router HTTP y middlewares (adaptador `http` de la arquitectura hexagonal) | Router clásico y probado de Go, compatible con `net/http`: variables en la ruta, rutas por método y subrouters para separar lo público de lo autenticado. |
| **go-sql-driver/mysql** + `database/sql` | Driver de MySQL | El driver de MySQL estándar en Go, maduro y compatible con sqlc y golang-migrate. |
| **sqlc** | Genera código Go tipado a partir de SQL | Se escribe SQL real y se obtienen funciones seguras en tiempo de compilación, sin ORM. |
| **golang-migrate** | Migraciones de base de datos | Migraciones versionadas en ficheros `.sql`. |
| **google/uuid** | Identificadores UUIDv7 | Todas las tablas usan UUID como clave primaria. La versión 7 está ordenada por tiempo, así que no fragmenta el índice clúster de InnoDB como el UUIDv4 aleatorio. |
| **Cookie de sesión opaca** (`crypto/rand` + SHA-256) | Sesiones de usuario | Más segura que un JWT en `localStorage`: JavaScript no puede leer el token y el logout invalida de verdad. En la BD solo se guarda el hash del token. |
| **argon2id** (`golang.org/x/crypto/argon2`) | Hash de contraseñas | Recomendación actual de OWASP. A diferencia de bcrypt, no trunca las contraseñas largas a 72 bytes. |
| **disintegration/imaging** | Miniaturas y redimensionado | Funciona en Go puro, sin CGO ni dependencias nativas. |
| **rwcarlsen/goexif** | Lectura de metadatos EXIF | Fecha de captura y orientación de la foto. |
| **Paquete propio `blur`** | Detección de fotos borrosas | Varianza del Laplaciano implementada sobre la librería estándar `image`, sin OpenCV ni CGO. |
| **anthropic-sdk-go** (`github.com/anthropics/anthropic-sdk-go/v2`) | Cliente oficial de la API de Claude | SDK oficial para el autoetiquetado por visión. |
| **log/slog** | Logs estructurados | Viene en la librería estándar. |
| **testing + testify** | Tests unitarios y de integración | Los tests de integración se ejecutan contra un MySQL real y efímero (servicio `mysql-test` de Docker Compose). |

#### Frontend (JavaScript)

| Tecnología | Uso | Por qué |
|---|---|---|
| **React 18 + Vite** | Framework de interfaz y empaquetado | El ecosistema más extendido. Vite arranca al instante en desarrollo. |
| **JavaScript (ES2022)** | Lenguaje | Requisito del proyecto. |
| **React Router** | Navegación entre pantallas | Separa las rutas públicas (login, registro) de las protegidas (galería). |
| **TanStack Query** | Peticiones a la API y caché | Gestiona la carga, los errores y los reintentos sin código repetido. |
| **Tailwind CSS** | Estilos | Permite prototipar rápido y mantener un diseño coherente. |
| **react-dropzone** | Subida arrastrando y soltando | Una zona de subida accesible y probada. |
| **Vitest + React Testing Library** | Tests de componentes | Se integra de forma nativa con Vite. |
| **Playwright** | Tests end-to-end | Recorridos completos: registro, subida, etiquetado. |

#### Base de datos y almacenamiento

| Tecnología | Uso | Por qué |
|---|---|---|
| **MySQL 8.4 LTS** (InnoDB, `utf8mb4`) | Usuarios, sesiones, fotos, etiquetas, carpetas y uso diario de la IA | Base de datos con la que el desarrollador se siente más cómodo. Relacional y con claves foráneas, así que las relaciones de muchos a muchos entre fotos y etiquetas y las claves compuestas que garantizan el aislamiento entre usuarios encajan de forma natural. |
| **Sistema de ficheros local** (volumen de Docker) | Originales y miniaturas | Es lo más simple para el MVP. Va detrás de una interfaz `Storage`, así que más adelante se puede cambiar a S3 o MinIO. |

#### Inteligencia artificial

| Tecnología | Uso | Por qué |
|---|---|---|
| **API de Claude (Anthropic)**, modelo `claude-opus-5-5` | Autoetiquetado y carpeta sugerida a partir de la miniatura, solo con el consentimiento del usuario | Entiende bien las imágenes y devuelve salidas estructuradas en JSON (etiquetas y carpeta). El modelo se configura con la variable `ANTHROPIC_MODEL`, así que se puede pasar a uno más barato como `claude-haiku-5-5` si el coste lo pide. |

#### Infraestructura y herramientas

| Tecnología | Uso |
|---|---|
| **Docker + Docker Compose** | **Todo se ejecuta en contenedores**: MySQL, backend y frontend en desarrollo, más una base de datos MySQL efímera y Playwright para las pruebas. Basta un comando para levantarlo todo. |
| **OpenSpec** | Especificación de requisitos (ver 2.3). |
| **Makefile** | Punto de entrada único que envuelve los comandos de `docker compose`: `make up`, `make test`, `make tdd-*`, `make trace`, `make e2e`, `make migrate`, `make lint`. |
| **Harness TDD** (`AGENTS.md`, skill `/tdd`, hooks de Claude Code) | Obliga al asistente de IA a trabajar en TDD: suite de partida en verde, test del escenario en rojo, código y verde. La configuración ya está en `.claude/`; los scripts que ejecutan el ciclo se construyen en la tarea 1.0. Ver [Metodología TDD](#metodología-tdd-guiado-por-escenarios). |
| **GitHub Actions** | CI: valida las specs, comprueba la trazabilidad test ↔ escenario y ejecuta `make test` en Docker en cada pull request. |
| **OpenAPI 3** | Contrato de la API (los endpoints principales están en la sección 4). |
| **Caddy** (despliegue) | Proxy inverso con TLS automático que sirve la SPA y redirige `/api` al backend en el mismo origen (ver 2.4). |

### **2.3. Descripción de alto nivel del proyecto y estructura de ficheros**

> Representa la estructura del proyecto y explica brevemente el propósito de las carpetas principales, así como si obedece a algún patrón o arquitectura específica.

```
enfoca/
├── README.md              # Documentación del proyecto (esta plantilla)
├── docs/arquitectura/     # Diagramas C4 y decisiones de arquitectura (ADR)
├── docs/api/              # Contrato OpenAPI 3.1 de la API
├── docs/historias/        # Backlog de historias de usuario (una por fichero, con estado)
├── docs/tickets/          # Tickets de trabajo (uno por tarea de tasks.md, con estado)
├── prompts.md             # Registro de prompts usados con el asistente de IA
├── AGENTS.md              # Arquitectura, contrato JSON, seguridad y flujo TDD para asistentes de IA
├── CLAUDE.md              # Carga AGENTS.md en Claude Code
├── .claude/               # Configuración de Claude Code: hooks (guard TDD), skill /tdd y permisos
├── Makefile               # (tarea 1.0) Punto de entrada único (todo vía docker compose)
├── compose.yaml           # (tarea 1.0) Servicios Docker
├── scripts/               # (tarea 1.0) Ciclo TDD, trazabilidad test ↔ escenario e informes
├── .github/workflows/     # (tarea 1.0) CI
├── openspec/              # Especificación de requisitos (OpenSpec)
│   ├── config.yaml        # Contexto, principios de seguridad y convenciones de la API
│   ├── specs/             # Specs vigentes (se llenan al archivar los changes)
│   └── changes/           # Cambios propuestos: proposal, design, tasks y specs
├── backend/               # (tarea 1.1) Go hexagonal: cmd/api, internal/{domain,app,ports,adapters}
└── frontend/              # (tarea 1.1) React + Vite: api/, shared/, features/, routes/
```

El detalle de las carpetas de `backend/` y `frontend/` y las reglas de dependencias están en [`AGENTS.md`](AGENTS.md).

#### Metodología: desarrollo guiado por especificaciones (OpenSpec)

Los requisitos se especifican con [OpenSpec](https://github.com/Fission-AI/OpenSpec) antes de escribir código. Cada *change* tiene su propuesta (`proposal.md`), su diseño técnico (`design.md`), sus tareas con estimación (`tasks.md`) y las specs con requisitos y escenarios verificables (`specs/<capability>/spec.md`). Todo está en [`openspec/`](openspec/).

El presupuesto del TFM es de **30 horas**:

| Change | Tipo | Capabilities | Estimación |
|---|---|---|---|
| [`add-photo-library-core`](openspec/changes/add-photo-library-core/) | Obligatorio (MVP), incluido el harness TDD | `auth`, `access-control`, `photos`, `tags`, `folders` | 17,75 h |
| [`add-blur-detection`](openspec/changes/add-blur-detection/) | Deseable 1 | `blur-detection` | 1,5 h |
| [`add-ai-autotagging`](openspec/changes/add-ai-autotagging/) | Deseable 2 | `ai-tagging` | 2,5 h |
| Margen | | Pull requests, despliegue e imprevistos | 8,25 h |
| **Total** | | | **30 h** |

Los principios de seguridad y las convenciones de la API están en [`openspec/config.yaml`](openspec/config.yaml), así que el asistente de IA los tiene en cuenta en cada artefacto que genera. Para validar las specs: `openspec validate --strict <change>`.

#### Metodología: TDD guiado por escenarios

Cada escenario de la spec es un caso de prueba. El código se escribe con un ciclo TDD estricto que el asistente de IA está obligado a seguir:

1. **Escenario primero.** Si un comportamiento no tiene escenario, se propone en la spec y se aprueba antes de escribir el test.
2. **`make tdd-baseline`**: la suite existente debe estar en verde. Si no, no se desarrolla y se genera un informe en `reports/tdd/`.
3. **Test y `make tdd-red`**: el test nuevo debe **fallar**; un test que pasa sin código no prueba nada.
4. **Código y `make tdd-green`**: toda la suite en verde.
5. **Refactor** con la suite en verde (o `make tdd-refactor` si es un refactor puro).

Cada test cita su escenario con un comentario `// Scenario: <capability> / <título>`, y `make trace` (también en la CI) falla si algún test no cita escenario o cita uno inexistente. Un hook de Claude Code bloquea editar código de producción si en la sesión no hay un test en rojo que lo justifique (o una fase de refactor desde verde), y la skill `/tdd` guía el ciclo paso a paso. En esta entrega solo está la configuración (`AGENTS.md`, `.claude/`); los scripts que ejecutan el ciclo son la primera tarea de código (1.0).

### **2.4. Infraestructura y despliegue**

> Detalla la infraestructura del proyecto, incluyendo un diagrama en el formato que creas conveniente, y explica el proceso de despliegue que se sigue

En local todo corre con Docker Compose (MySQL, backend y frontend; ver [1.4](#14-instrucciones-de-instalación)) y la CI en GitHub Actions ejecuta los mismos comandos de `make`.

_Propuesta de despliegue (todavía no hay despliegue real)._ Para un TFM con pocos usuarios basta **un único servidor** (una VPS pequeña, 2 vCPU y 4 GB de RAM) con Docker Compose. Es la opción más simple que mantiene las garantías de seguridad: todo en el mismo origen, con HTTPS y sin servicios gestionados que configurar.

```mermaid
flowchart LR
    U["Navegador"] -- "HTTPS 443" --> C
    subgraph VPS["VPS · Docker Compose (producción)"]
        C["Caddy<br/>TLS automático (Let's Encrypt)<br/>sirve la SPA compilada"] -- "/api/* (red interna)" --> B["backend Go<br/>imagen distroless"]
        B --> M[("MySQL 8.4<br/>volumen mysql-data")]
        B --> V[("volumen photo-data<br/>originales y miniaturas")]
    end
    B -- "solo con consentimiento" --> A["API de Claude"]
    GH["GitHub Actions"] -- "push de imágenes" --> R["GitHub Container Registry"]
    GH -- "SSH: pull + up" --> VPS
    R -. "docker compose pull" .-> VPS
```

**Componentes**
- **Caddy** como único punto de entrada: obtiene y renueva el certificado TLS, sirve los ficheros estáticos de la SPA y redirige `/api/*` al backend. Frontend y API comparten origen, así que no hace falta CORS, la cookie viaja con `Secure` y `SameSite=Lax`, y la comprobación de `Origin` y la CSP `'self'` funcionan tal cual.
- **Backend** en una imagen `distroless` (build multi-stage), sin shell. Solo es accesible desde la red interna de Docker.
- **MySQL** y los **ficheros de imagen** en volúmenes de Docker, sin puertos expuestos al exterior. Ninguna imagen se sirve como estático: siempre pasan por el endpoint autenticado del backend.
- **Secretos** (`DATABASE_URL`, `ANTHROPIC_API_KEY`) en un fichero `.env` del servidor con permisos `600`, fuera del repositorio.

**Proceso de despliegue**
1. Un pull request solo se fusiona en `main` con la CI en verde (specs, trazabilidad, lint y tests).
2. Al etiquetar una versión (`v*`), GitHub Actions construye las imágenes del backend y de Caddy con la SPA compilada y las publica en GitHub Container Registry con la etiqueta de la versión.
3. El mismo workflow entra por SSH en el servidor y ejecuta `docker compose pull && docker compose up -d`. El backend aplica las migraciones pendientes al arrancar (`AUTO_MIGRATE=true`) antes de aceptar peticiones.
4. Comprobación final: `GET /api/v1/me` responde `401` (la API está viva y exige sesión).
5. **Vuelta atrás:** volver a desplegar la etiqueta anterior. Las migraciones tienen su `down`, pero solo se aplican a mano si hace falta.

**Copias de seguridad:** un `mysqldump` diario y una copia del volumen de imágenes a un almacenamiento externo cifrado, con 7 días de retención.

### **2.5. Seguridad**

> Enumera y describe las prácticas de seguridad principales que se han implementado en el proyecto, añadiendo ejemplos si procede

Enfoca guarda fotos de personas, así que la seguridad es un requisito funcional más, no un añadido:

- **Aislamiento total entre usuarios**: cada usuario solo puede ver, descargar, modificar o borrar lo que él ha subido o creado. El propietario de cada dato se obtiene siempre de la sesión, nunca de lo que envía el cliente.
- **Lo ajeno es invisible**: pedir la foto, etiqueta o carpeta de otro usuario responde `404`, igual que si no existiera, para no revelar ni siquiera que existe.
- **Garantía en la base de datos**: claves foráneas compuestas con `owner_id` que hacen imposible asociar la etiqueta o la carpeta de un usuario a la foto de otro, y restricciones `CHECK` que repiten en la BD las reglas de la spec (tamaños, longitudes, formatos).
- **Datos mínimos**: no se guardan IPs ni navegadores, y las sesiones caducadas se borran.
- **Imágenes nunca públicas**: no hay URLs estáticas; cada imagen se sirve por un endpoint autenticado que comprueba el propietario. El original va con `Cache-Control: private, no-store`; la miniatura, con `private, max-age=86400` para que el navegador no la descargue en cada scroll, sin que la guarde ninguna caché compartida. En disco los ficheros tienen nombres aleatorios.
- **Login mínimo pero robusto**: contraseñas con argon2id; sesión con cookie opaca `HttpOnly`, `Secure` y `SameSite=Lax` (el token no es accesible desde JavaScript y en la BD solo se guarda su hash); caducidad a los 30 días; bloqueo temporal con 5 intentos fallidos para un mismo email en 15 minutos (contador en memoria).
- **Riesgos aceptados por simplicidad**: el registro revela si un email ya tiene cuenta y no hay recuperación de contraseña, porque el proyecto no envía emails.
- **Subidas seguras**: el tipo se comprueba por el contenido real del fichero; hay límites de tamaño, de número de ficheros por subida y de megapíxeles (protección contra bombas de descompresión).
- **Metadatos**: la ubicación GPS de las fotos ni se guarda ni se expone; las miniaturas se generan sin metadatos.
- **Protecciones web**: comprobación de `Origin` contra CSRF, cabeceras CSP y `nosniff`, y logs sin contraseñas, tokens ni imágenes.
- **Verificable**: una suite de tests automática comprueba que un usuario B recibe `404` en todos los endpoints con datos de un usuario A.

### **2.6. Tests**

> Describe brevemente algunos de los tests realizados

Los tests se escriben antes que el código y cada uno cita el escenario de la spec que verifica (ver [Metodología TDD](#metodología-tdd-guiado-por-escenarios)). `make trace-coverage` indica cuántos de los escenarios tienen ya test. Por capa: unitarios de `domain` y `app` con fakes, `httptest` sobre el router, integración de `adapters/mysql` contra el servicio `mysql-test`, Vitest + React Testing Library en el frontend, la suite de aislamiento entre usuarios A/B y recorridos end-to-end con Playwright.

_Los ejemplos concretos se añadirán cuando exista código._

---

## 3. Modelo de Datos

### **3.1. Diagrama del modelo de datos:**

> Recomendamos usar mermaid para el modelo de datos, y utilizar todos los parámetros que permite la sintaxis para dar el máximo detalle, por ejemplo las claves primarias y foráneas.

MySQL 8.4 (InnoDB, `utf8mb4`). Las columnas marcadas como *blur* o *IA* las añaden los changes opcionales. El DDL completo de cada migración está en el `design.md` de su change: [`0001_init`](openspec/changes/add-photo-library-core/design.md#ddl-de-referencia-0001_initupsql), [`0002_blur`](openspec/changes/add-blur-detection/design.md#modelo-de-datos) y [`0003_ai`](openspec/changes/add-ai-autotagging/design.md#modelo-de-datos).

```mermaid
erDiagram
    users ||--o{ sessions : "inicia"
    users ||--o{ folders : "posee"
    users ||--o{ photos : "posee"
    users ||--o{ tags : "posee"
    users ||--o{ ai_daily_usage : "consume"
    folders |o--o{ photos : "contiene"
    photos ||--o{ photo_tags : "tiene"
    tags ||--o{ photo_tags : "etiqueta"

    users {
        binary16 id PK "UUIDv7"
        varchar254 email UK "minúsculas, collation as_ci"
        varchar128 password_hash "argon2id PHC, ascii_bin"
        datetime6 ai_consent_granted_at "IA; NULL = sin consentimiento"
        datetime6 created_at
        datetime6 updated_at
    }
    sessions {
        binary16 id PK "UUIDv7"
        binary16 user_id FK "users ON DELETE CASCADE"
        binary32 token_hash UK "SHA-256 del token"
        datetime6 expires_at "creación + 30 días"
        datetime6 created_at
        datetime6 updated_at
    }
    folders {
        binary16 id PK "UUIDv7"
        binary16 owner_id FK "users ON DELETE RESTRICT"
        varchar60 name "UK (owner_id, name)"
        datetime6 created_at
        datetime6 updated_at
    }
    photos {
        binary16 id PK "UUIDv7"
        binary16 owner_id FK "users ON DELETE RESTRICT"
        binary16 folder_id FK "NULL; (owner_id, folder_id) -> folders"
        binary16 storage_key UK "ruta del original y la miniatura"
        varchar255 original_filename "saneado"
        enum mime_type "image/jpeg | image/png | image/webp"
        int_unsigned size_bytes "1 B a 15 MB"
        smallint_unsigned width_px
        smallint_unsigned height_px "como mucho 50 MP"
        datetime6 taken_at "EXIF; NULL si no hay"
        double blur_score "blur; NULL si no se calculó"
        datetime6 sort_at "generada: COALESCE(taken_at, created_at)"
        datetime6 created_at "= fecha de subida"
        datetime6 updated_at
    }
    tags {
        binary16 id PK "UUIDv7"
        binary16 owner_id FK "users ON DELETE RESTRICT"
        varchar40 name "minúsculas; UK (owner_id, name)"
        datetime6 created_at
        datetime6 updated_at
    }
    photo_tags {
        binary16 id PK "UUIDv7"
        binary16 owner_id FK "parte de las dos FK compuestas"
        binary16 photo_id FK "(owner_id, photo_id) -> photos CASCADE"
        binary16 tag_id FK "(owner_id, tag_id) -> tags CASCADE"
        datetime6 created_at
        datetime6 updated_at
    }
    ai_daily_usage {
        binary16 id PK "UUIDv7"
        binary16 owner_id FK "users ON DELETE RESTRICT"
        date usage_date "UK (owner_id, usage_date), UTC"
        smallint_unsigned analyzed_photo_count "CHECK <= 100"
        datetime6 created_at
        datetime6 updated_at
    }
```

### **3.2. Descripción de entidades principales:**

> Recuerda incluir el máximo detalle de cada entidad, como el nombre y tipo de cada atributo, descripción breve si procede, claves primarias y foráneas, relaciones y tipo de relación, restricciones (unique, not null…), etc.

**Convenciones comunes a todas las tablas**
- **Identificador:** `id BINARY(16)` como clave primaria con un UUIDv7. Es un UUID ordenado por tiempo, así que las inserciones van al final del índice y no fragmentan InnoDB.
- **Fechas de auditoría:** `created_at` y `updated_at` en `DATETIME(6) NOT NULL`, en UTC; `updated_at` se actualiza solo en cada cambio.
- **Obligatoriedad:** todas las columnas son `NOT NULL` salvo las marcadas como `NULL`.
- **Valores fijos:** son `ENUM`.
- **Índices:** hay índice en todo `*_id`, todo `ENUM` y toda columna que se filtra, ordena o purga.
- **Aislamiento entre usuarios:** las tablas de usuario tienen `UNIQUE (owner_id, id)`, y sus relaciones son FK compuestas con el propietario primero, de modo que **la BD impide mezclar datos de dos usuarios**.
- **Validación en la BD:** las reglas de la spec que dependen de la propia fila se repiten como `CHECK`.

#### `users`: cuentas

| Atributo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `email` | `VARCHAR(254)` | `UNIQUE`; CHECK minúsculas, sin espacios en los extremos, formato `_@_` | Email de acceso, normalizado. |
| `password_hash` | `VARCHAR(128) ascii_bin` | CHECK prefijo `$argon2id$` | Hash argon2id en formato PHC. La contraseña nunca se guarda en claro. |
| `ai_consent_granted_at` | `DATETIME(6) NULL` | *IA* | Momento en que se dio el consentimiento de IA; `NULL` = desactivado. |

Relaciones: 1:N con `sessions`, `folders`, `photos`, `tags` y `ai_daily_usage`.

#### `sessions`: sesiones abiertas

| Atributo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `user_id` | `BINARY(16)` | FK → `users.id` `ON DELETE CASCADE`; índice `(user_id, expires_at)` | Dueño de la sesión. |
| `token_hash` | `BINARY(32)` | `UNIQUE` | SHA-256 del token de la cookie; el token nunca se guarda. |
| `expires_at` | `DATETIME(6)` | CHECK `> created_at` | Caducidad (creación + 30 días). Una sesión caducada se borra al intentar usarla. |

#### `folders`: carpetas

| Atributo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `owner_id` | `BINARY(16)` | FK → `users.id` `ON DELETE RESTRICT`; `UNIQUE (owner_id, id)` | Propietario. |
| `name` | `VARCHAR(60)` | `UNIQUE (owner_id, name)` sin distinguir mayúsculas; CHECK de 1 a 60 caracteres, sin espacios en los extremos, sin `/`, `\` ni caracteres de control | Nombre visible. |

Relación 1:N opcional con `photos`. Al borrar una carpeta, sus fotos pasan a «Sin carpeta» en la misma transacción; la FK `RESTRICT` impide perderlas por error.

#### `photos`: fotos

| Atributo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `owner_id` | `BINARY(16)` | FK → `users.id` `RESTRICT`; `UNIQUE (owner_id, id)` | Propietario. |
| `folder_id` | `BINARY(16) NULL` | FK `(owner_id, folder_id)` → `folders(owner_id, id)` `RESTRICT` | Carpeta; `NULL` = sin carpeta. La FK compuesta impide usar la carpeta de otro usuario. |
| `storage_key` | `BINARY(16)` | `UNIQUE` | Clave aleatoria de la que se derivan las rutas del original y de la miniatura en disco. |
| `original_filename` | `VARCHAR(255)` | | Nombre original saneado, solo para mostrar. |
| `mime_type` | `ENUM('image/jpeg','image/png','image/webp')` | índice `(owner_id, mime_type)` | Tipo detectado por el contenido. |
| `size_bytes` | `INT UNSIGNED` | CHECK de 1 B a 15 MB | Tamaño del original. |
| `width_px`, `height_px` | `SMALLINT UNSIGNED` | CHECK > 0 y como mucho 50 MP | Dimensiones. |
| `taken_at` | `DATETIME(6) NULL` | | Fecha de captura EXIF. No se guarda ningún otro dato EXIF (tampoco el GPS). |
| `blur_score` | `DOUBLE NULL` | *blur*; CHECK ≥ 0; índice `(owner_id, blur_score, id)` | Nitidez (varianza del Laplaciano). Es borrosa si queda por debajo del umbral configurado, que se aplica al consultar. |
| `sort_at` | `DATETIME(6)` generada `STORED` | índices `(owner_id, sort_at, id)` y `(owner_id, folder_id, sort_at, id)` | `COALESCE(taken_at, created_at)`: orden de la galería. |

`created_at` es la fecha de subida.

#### `tags`: etiquetas

| Atributo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `owner_id` | `BINARY(16)` | FK → `users.id` `RESTRICT`; `UNIQUE (owner_id, id)` | Propietario. |
| `name` | `VARCHAR(40)` | `UNIQUE (owner_id, name)`; CHECK de 1 a 40 caracteres, minúsculas, solo letras, dígitos, espacio, `-` y `_` | Etiqueta normalizada. |

#### `photo_tags`: etiquetas de cada foto (relación N:M)

| Atributo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `owner_id` | `BINARY(16)` | parte de las dos FK compuestas | Propietario común de la foto y de la etiqueta. |
| `photo_id` | `BINARY(16)` | FK `(owner_id, photo_id)` → `photos` `CASCADE`; `UNIQUE (owner_id, photo_id, tag_id)` | Foto. |
| `tag_id` | `BINARY(16)` | FK `(owner_id, tag_id)` → `tags` `CASCADE`; índice `(owner_id, tag_id, photo_id)` | Etiqueta. |

`owner_id` es una desnormalización deliberada: es lo que hace imposible asociar la foto de un usuario con la etiqueta de otro, y permite filtrar por etiquetas sin join.

#### `ai_daily_usage` (*IA*): uso diario de la IA

| Atributo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `owner_id` | `BINARY(16)` | FK → `users.id` `RESTRICT` | Usuario. |
| `usage_date` | `DATE` | `UNIQUE (owner_id, usage_date)` | Día natural en UTC. |
| `analyzed_photo_count` | `SMALLINT UNSIGNED` | CHECK `<= 100` | Fotos analizadas ese día. El `CHECK` hace que el incremento atómico falle si se superaría el límite. |


---

## 4. Especificación de la API

> Si tu backend se comunica a través de API, describe los endpoints principales (máximo 3) en formato OpenAPI. Opcionalmente puedes añadir un ejemplo de petición y de respuesta para mayor claridad

API REST bajo `/api/v1`. Todo es JSON (peticiones, respuestas y errores), salvo la subida de fotos (`multipart/form-data`) y la entrega de imágenes (bytes). La autenticación es una cookie de sesión `enfoca_session` (`HttpOnly`, `Secure`, `SameSite=Lax`). El mapa completo de endpoints está en el [`design.md` del core](openspec/changes/add-photo-library-core/design.md#mapa-de-endpoints) y el contrato OpenAPI completo, con las 22 operaciones, en [`docs/api/openapi.yaml`](docs/api/openapi.yaml).

Los tres endpoints principales: **registro** (crea la cuenta y la sesión), **subida de fotos** (la operación con más reglas de seguridad) y **galería** (filtros, paginación y aislamiento entre usuarios).

```yaml
openapi: 3.1.0
info:
  title: Enfoca API
  version: 1.0.0
  description: Gestor privado de fotografías. Cada usuario solo ve lo suyo; lo ajeno responde 404.
servers:
  - url: /api/v1
components:
  securitySchemes:
    sessionCookie:
      type: apiKey
      in: cookie
      name: enfoca_session
  schemas:
    Error:
      type: object
      required: [error]
      properties:
        error:
          type: object
          required: [code, message]
          properties:
            code: { type: string, example: invalid_credentials }
            message: { type: string }
            fields:
              type: array
              items:
                type: object
                properties:
                  field: { type: string, example: password }
                  rule: { type: string, example: min_length }
    User:
      type: object
      properties:
        id: { type: string, format: uuid }
        email: { type: string, format: email }
        createdAt: { type: string, format: date-time }
    PhotoSummary:
      type: object
      properties:
        id: { type: string, format: uuid }
        thumbnailUrl: { type: string, example: /api/v1/photos/0193.../thumbnail }
        width: { type: integer, minimum: 1 }
        height: { type: integer, minimum: 1 }
        takenAt: { type: [string, "null"], format: date-time, description: Fecha EXIF; null si no hay }
        uploadedAt: { type: string, format: date-time }
        blurScore: { type: [number, "null"], description: "Change add-blur-detection: varianza del Laplaciano" }
        isBlurry: { type: boolean, description: "Change add-blur-detection: blurScore < BLUR_THRESHOLD" }
  responses:
    Unauthenticated:
      description: Sin sesión o sesión caducada (code unauthenticated)
      content: { application/json: { schema: { $ref: "#/components/schemas/Error" } } }
    NotFound:
      description: No existe o pertenece a otro usuario (code not_found); ambas respuestas son idénticas
      content: { application/json: { schema: { $ref: "#/components/schemas/Error" } } }
    ValidationError:
      description: Datos no válidos, con errores por campo
      content: { application/json: { schema: { $ref: "#/components/schemas/Error" } } }

paths:
  /auth/register:
    post:
      summary: Crear una cuenta e iniciar sesión
      description: >
        Normaliza el email (sin espacios, minúsculas), guarda la contraseña con argon2id
        y abre una sesión nueva. Spec: auth / Registro de una cuenta.
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [email, password]
              properties:
                email: { type: string, format: email, maxLength: 254 }
                password: { type: string, minLength: 12, maxLength: 128, description: Distinta del email }
      responses:
        "201":
          description: Cuenta creada y sesión iniciada
          headers:
            Set-Cookie:
              schema: { type: string }
              example: enfoca_session=<token>; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=2592000
          content:
            application/json:
              schema:
                type: object
                properties:
                  user: { $ref: "#/components/schemas/User" }
        "409":
          description: El email ya tiene cuenta (code email_taken); la cuenta existente no cambia
          content: { application/json: { schema: { $ref: "#/components/schemas/Error" } } }
        "422": { $ref: "#/components/responses/ValidationError" }

  /photos:
    post:
      summary: Subir entre 1 y 20 fotos
      description: >
        Cada fichero se valida por separado por su contenido real (JPEG, PNG o WebP), con un máximo
        de 15 MB y 50 megapíxeles. Se genera una miniatura sin metadatos y nunca se guarda el GPS.
        Las fotos aceptadas quedan a nombre del usuario de la sesión y sin carpeta. Spec: photos.
      security: [{ sessionCookie: [] }]
      requestBody:
        required: true
        content:
          multipart/form-data:
            schema:
              type: object
              required: [files]
              properties:
                files:
                  type: array
                  minItems: 1
                  maxItems: 20
                  items: { type: string, format: binary }
      responses:
        "207":
          description: Un resultado por fichero, en el mismo orden; las válidas se guardan aunque otras se rechacen
          content:
            application/json:
              schema:
                type: object
                properties:
                  results:
                    type: array
                    items:
                      type: object
                      required: [filename, status]
                      properties:
                        filename: { type: string }
                        status: { type: string, enum: [created, rejected] }
                        photo: { $ref: "#/components/schemas/PhotoSummary" }
                        error:
                          type: object
                          properties:
                            code: { type: string, enum: [unsupported_type, file_too_large, image_too_large, invalid_image] }
                            message: { type: string }
        "401": { $ref: "#/components/responses/Unauthenticated" }
        "413": { description: La petición completa supera 310 MB }
        "422": { description: Más de 20 ficheros (code too_many_files); no se guarda ninguno }

    get:
      summary: Galería del usuario, paginada y filtrable
      description: >
        Solo devuelve fotos del usuario de la sesión, de la más reciente a la más antigua por fecha
        de captura (o de subida), en páginas de 50 con cursor opaco. Spec: photos / Galería paginada con filtros.
      security: [{ sessionCookie: [] }]
      parameters:
        - { name: cursor, in: query, schema: { type: string }, description: nextCursor de la página anterior }
        - name: folder
          in: query
          schema: { type: string }
          description: ID de una carpeta propia, o "none" para las fotos sin carpeta
        - name: tags
          in: query
          schema: { type: string }
          description: IDs de etiquetas propias separados por comas; devuelve las fotos que tienen TODAS
        - { name: blurry, in: query, schema: { type: string, enum: ["true"] }, description: "Change add-blur-detection" }
        - { name: sort, in: query, schema: { type: string, enum: [date, sharpness], default: date }, description: "sharpness: change add-blur-detection" }
      responses:
        "200":
          description: Página de resultados
          content:
            application/json:
              schema:
                type: object
                properties:
                  items: { type: array, maxItems: 50, items: { $ref: "#/components/schemas/PhotoSummary" } }
                  nextCursor: { type: [string, "null"] }
        "401": { $ref: "#/components/responses/Unauthenticated" }
        "404": { $ref: "#/components/responses/NotFound" }
        "422": { $ref: "#/components/responses/ValidationError" }
```

**Ejemplo 1 · Registro**

```http
POST /api/v1/auth/register
Content-Type: application/json

{"email": " Ada@Example.com ", "password": "correcto-caballo-bateria"}
```
```http
HTTP/1.1 201 Created
Content-Type: application/json
Set-Cookie: enfoca_session=Q2xhdW…; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=2592000

{"user": {"id": "0193a5c2-7f1e-7c3a-9d41-2b6f0e8a1c55", "email": "ada@example.com", "createdAt": "2026-11-30T10:15:00Z"}}
```

Con una contraseña corta, la misma petición responde `422`:

```json
{"error": {"code": "validation_failed", "message": "Revisa los datos del formulario", "fields": [{"field": "password", "rule": "min_length"}]}}
```

**Ejemplo 2 · Subida con éxito parcial**

```http
POST /api/v1/photos
Cookie: enfoca_session=Q2xhdW…
Content-Type: multipart/form-data; boundary=----enfoca

(files: playa.jpg, atardecer.jpg, foto.jpg ← en realidad un PDF)
```
```json
{
  "results": [
    {"filename": "playa.jpg", "status": "created", "photo": {"id": "0193a5c3-…", "thumbnailUrl": "/api/v1/photos/0193a5c3-…/thumbnail", "width": 4032, "height": 3024, "takenAt": "2026-08-14T19:02:11Z", "uploadedAt": "2026-11-30T10:16:02Z"}},
    {"filename": "atardecer.jpg", "status": "created", "photo": {"id": "0193a5c3-…", "thumbnailUrl": "/api/v1/photos/0193a5c3-…/thumbnail", "width": 3000, "height": 2000, "takenAt": null, "uploadedAt": "2026-11-30T10:16:02Z"}},
    {"filename": "foto.jpg", "status": "rejected", "error": {"code": "unsupported_type", "message": "Solo se admiten JPEG, PNG y WebP"}}
  ]
}
```

**Ejemplo 3 · Galería filtrada, y la misma carpeta pedida por otro usuario**

```http
GET /api/v1/photos?folder=0193a5d0-…&tags=0193a5e1-…,0193a5e2-…
Cookie: enfoca_session=<sesión de Ada>
```
```json
{"items": [{"id": "0193a5c3-…", "thumbnailUrl": "/api/v1/photos/0193a5c3-…/thumbnail", "width": 4032, "height": 3024, "takenAt": "2026-08-14T19:02:11Z", "uploadedAt": "2026-11-30T10:16:02Z", "blurScore": 412.7, "isBlurry": false}], "nextCursor": null}
```
```http
GET /api/v1/photos?folder=0193a5d0-…
Cookie: enfoca_session=<sesión de Bruno>

HTTP/1.1 404 Not Found
{"error": {"code": "not_found", "message": "No encontrado"}}
```

---

## 5. Historias de Usuario

> Documenta 3 de las historias de usuario principales utilizadas durante el desarrollo, teniendo en cuenta las buenas prácticas de producto al respecto.

El backlog completo está en [`docs/historias/`](docs/historias/): 11 historias, una por fichero, con su estado, que entre todas cubren los 88 escenarios de las specs. Aquí se muestran las tres principales (HU-01, HU-02 y HU-03).

Las historias siguen el formato *Como / Quiero / Para* y cumplen INVEST: cada una entrega valor por sí misma y se puede probar. Los criterios de aceptación son escenarios de la spec, así que cada criterio tiene su test (ver [Metodología TDD](#metodología-tdd-guiado-por-escenarios)).

**Historia de Usuario 1 · Crear mi cuenta y entrar de forma segura** ([HU-01](docs/historias/HU-01-crear-cuenta-y-entrar.md))

> **Como** persona con muchas fotos personales, **quiero** crear una cuenta con mi email y una contraseña y entrar cuando lo necesite, **para** tener un espacio privado al que solo yo pueda acceder.

| Prioridad | Estimación | Capability | Depende de |
|---|---|---|---|
| Imprescindible (Must) | 2,5 h (backend 2 h y pantallas 0,5 h, con sus tests) | [`auth`](openspec/changes/add-photo-library-core/specs/auth/spec.md) | Migración inicial (Ticket 3) |

Criterios de aceptación:
1. **Dado** un email que no tiene cuenta, **cuando** me registro con `" Ada@Example.com "` y una contraseña válida, **entonces** se crea la cuenta `ada@example.com`, entro directamente en la galería y la contraseña solo se guarda como hash argon2id. _(auth / Registro correcto; La contraseña nunca se guarda en claro)_
2. **Dado** el formulario de registro, **cuando** escribo una contraseña de menos de 12 caracteres o un email sin formato válido, **entonces** veo el error junto al campo antes de enviar, y el backend también lo rechaza con `422`. _(auth / Contraseña demasiado corta; Email con formato inválido)_
3. **Dado** un email ya registrado, **cuando** intento registrarlo otra vez, **entonces** se me indica que ya existe y la cuenta original no cambia. _(auth / Email ya registrado)_
4. **Dado** que me equivoco de contraseña 5 veces en 15 minutos, **cuando** lo intento una sexta vez, **entonces** el acceso queda bloqueado y se me dice cuándo volver a intentarlo. _(auth / Sexto intento en 15 minutos; El bloqueo caduca)_
5. **Dado** que cierro sesión, **cuando** alguien reutiliza mi cookie anterior, **entonces** no puede acceder. _(auth / Logout invalida el token)_
6. **Dado** que no tengo sesión, **cuando** abro `/gallery`, **entonces** voy a `/login` sin ver ninguna foto. _(auth / Acceso directo a la galería sin sesión)_

Fuera de alcance: recuperar la contraseña, verificar el email, cerrar todas las sesiones.

**Historia de Usuario 2 · Subir mis fotos y verlas en una galería** ([HU-02](docs/historias/HU-02-subir-y-ver-fotos.md))

> **Como** fotógrafo aficionado que vuelve de una salida, **quiero** subir de golpe las fotos de la tarjeta arrastrándolas al navegador y verlas ordenadas por fecha, **para** tenerlas todas en un solo sitio sin pasar una a una.

| Prioridad | Estimación | Capability | Depende de |
|---|---|---|---|
| Imprescindible (Must) | 5,5 h (subida 1,75 h, galería y entrega de imágenes 1,5 h, frontend 2,25 h) | [`photos`](openspec/changes/add-photo-library-core/specs/photos/spec.md), [`access-control`](openspec/changes/add-photo-library-core/specs/access-control/spec.md) | HU1 |

Criterios de aceptación:
1. **Dado** que tengo sesión, **cuando** arrastro 3 JPEG válidos, **entonces** veo el progreso y las 3 aparecen en mi galería con su miniatura. _(photos / Subida de tres fotos válidas)_
2. **Dado** que entre los ficheros hay uno que no es una imagen o pesa más de 15 MB, **cuando** los subo, **entonces** se guardan las válidas y de cada rechazo veo el motivo. _(photos / Éxito parcial; Rechazo visible; Fichero demasiado grande)_
3. **Dado** un fichero con extensión `.png` que en realidad es HTML, **cuando** lo subo, **entonces** se rechaza por su contenido real. _(photos / Extensión engañosa)_
4. **Dado** una foto con GPS en el EXIF, **cuando** la subo, **entonces** se guarda su fecha de captura y la ubicación no aparece en ningún sitio. _(photos / Foto con ubicación GPS)_
5. **Dado** que tengo 120 fotos, **cuando** recorro la galería, **entonces** se cargan de 50 en 50 de la más reciente a la más antigua. _(photos / Primera página)_
6. **Dado** que otro usuario conoce el ID de una de mis fotos, **cuando** pide su detalle, su miniatura o su original, **entonces** recibe `404` y ningún byte de la imagen. _(access-control / Ver la foto de otro usuario; Descargar el original de otro usuario)_

**Historia de Usuario 3 · Organizar mis fotos y encontrarlas después** ([HU-03](docs/historias/HU-03-organizar-y-encontrar.md))

> **Como** usuario con cientos de fotos de viajes y de familia, **quiero** ordenarlas en carpetas y etiquetarlas con mis propias palabras, **para** encontrar en segundos las fotos de un tema aunque estén mezcladas.

| Prioridad | Estimación | Capability | Depende de |
|---|---|---|---|
| Imprescindible (Must) | 4 h (etiquetas 1 h, carpetas 1 h, frontend 2 h) | [`tags`](openspec/changes/add-photo-library-core/specs/tags/spec.md), [`folders`](openspec/changes/add-photo-library-core/specs/folders/spec.md) | HU2 |

Criterios de aceptación:
1. **Dado** que selecciono 5 fotos, **cuando** les añado `vacaciones` y `2025`, **entonces** las 5 quedan con ambas etiquetas, y escribir `Playa` reutiliza mi etiqueta `playa` existente. _(tags / Etiquetado en bloque; Reutilizar una etiqueta propia)_
2. **Dado** que escribo `pla` en el campo de etiquetas, **cuando** aparece el autocompletado, **entonces** solo se sugieren etiquetas mías. _(tags / Autocompletado)_
3. **Dado** que creo la carpeta `Viajes` y muevo 8 fotos a ella, **cuando** miro la barra lateral, **entonces** veo `Viajes` con su número de fotos. _(folders / Creación correcta; Mover en bloque; Listado)_
4. **Dado** que filtro por la carpeta `Viajes` y las etiquetas `playa` y `atardecer`, **cuando** se carga la galería, **entonces** solo veo las fotos de esa carpeta que tienen las dos etiquetas. _(photos / Filtro por carpeta y etiquetas)_
5. **Dado** que borro la carpeta `Viajes` con 10 fotos, **cuando** confirmo el aviso, **entonces** la carpeta desaparece y las 10 fotos pasan a «Sin carpeta». _(folders / Confirmación de borrado; Borrar carpeta con fotos)_
6. **Dado** que otro usuario también tiene una etiqueta `playa`, **cuando** filtro por la mía, **entonces** nunca aparecen sus fotos. _(tags / Mismo nombre en dos usuarios)_

**Definición de hecho (las tres historias):** todos los criterios tienen su test citando el escenario, `make tdd-green` y `make trace` en verde, la suite de aislamiento A/B cubre los endpoints nuevos y el código cumple las reglas de [`AGENTS.md`](AGENTS.md).

---

## 6. Tickets de Trabajo

> Documenta 3 de los tickets de trabajo principales del desarrollo, uno de backend, uno de frontend, y uno de bases de datos. Da todo el detalle requerido para desarrollar la tarea de inicio a fin teniendo en cuenta las buenas prácticas al respecto. 

Todos los tickets del proyecto están en [`docs/tickets/`](docs/tickets/): 33, uno por cada tarea de los `tasks.md`, con su estado y sus escenarios. Aquí se muestran tres, uno de cada tipo; los de backend y frontend agrupan varios tickets de ese índice.

Los tickets se trabajan con el ciclo TDD: primero los tests de los escenarios en rojo, después el código. Todos comparten la definición de hecho de las historias.

**Ticket 1 · [Backend] Registro, login y sesión con cookie opaca** ([CORE-2.1](docs/tickets/CORE-2.1-hash-de-contrasenas.md), [CORE-2.2](docs/tickets/CORE-2.2-registro-y-login.md), [CORE-2.3](docs/tickets/CORE-2.3-sesiones-logout-me.md))

| Tipo | Historia | Tareas | Estimación | Prioridad | Depende de |
|---|---|---|---|---|---|
| Backend | HU1 | 2.1, 2.2, 2.3 del core | 2 h | Must | Ticket 3, tarea 1.0 (harness) |

*Objetivo.* Que una persona pueda registrarse, entrar y salir, y que cada petición autenticada sepa quién es el usuario **solo a partir de la cookie**.

*Alcance.* `POST /api/v1/auth/register`, `POST /api/v1/auth/login`, `POST /api/v1/auth/logout`, `GET /api/v1/me` y el middleware de sesión. **Fuera:** recuperación de contraseña, verificación de email, cerrar todas las sesiones.

*Escenarios que se prueban primero* ([spec `auth`](openspec/changes/add-photo-library-core/specs/auth/spec.md)): Registro correcto · La contraseña nunca se guarda en claro · Email ya registrado · Contraseña demasiado corta · Email con formato inválido · Credenciales correctas · Credenciales incorrectas · Sexto intento en 15 minutos · El bloqueo caduca · Petición con sesión válida · Sesión caducada · Sin cookie · Logout invalida el token.

*Diseño por capas (arquitectura hexagonal, ver [`AGENTS.md`](AGENTS.md)):*
- `domain/auth`: `Email` (normaliza y valida, máx. 254), `Password` (12–128, distinta del email), `User`, `Session` (caduca a los 30 días) y errores `ErrValidation`, `ErrEmailTaken`, `ErrInvalidCredentials`, `ErrTooManyAttempts`.
- `ports`: `UserRepository`, `SessionRepository`, `PasswordHasher`, `LoginLimiter`, `Clock`, `IDGenerator`, `TokenGenerator`.
- `app/auth`: `Register`, `Login`, `Logout`, `CurrentUser`. `Login` consulta primero el limitador: con 5 fallos en 15 minutos responde `ErrTooManyAttempts` **sin comprobar la contraseña**.
- `adapters/password`: argon2id (m=19 MiB, t=2, p=1, sal de 16 bytes, formato PHC).
- `adapters/http`: handlers con gorilla/mux, DTO de entrada y salida (el usuario se expone solo como `{id, email, createdAt}`), cookie `enfoca_session` (`HttpOnly`, `Secure` según `COOKIE_SECURE`, `SameSite=Lax`, `Path=/`, `Max-Age` de 30 días) y middleware que pone el `userID` en el contexto o responde `401 unauthenticated`.
- `adapters/mysql`: queries sqlc sobre `users` y `sessions`. La sesión se busca por `token_hash = SHA-256(token)` y `expires_at > NOW(6)`; si está caducada, se borra.
- Limitador en memoria: mapa protegido con mutex, por email normalizado.

*Requisitos técnicos y de seguridad.*
- El token son 32 bytes de `crypto/rand`; en la BD solo se guarda su SHA-256 y nunca aparece en el cuerpo de una respuesta.
- Cada login y cada registro crean una sesión nueva (sin fijación de sesión).
- Los logs no contienen la contraseña, el token ni las cabeceras `Cookie`/`Set-Cookie`.
- `422` con `fields` en los errores de validación, `409 email_taken`, `401 invalid_credentials` con el mismo cuerpo exista o no el email, y `429 too_many_attempts` con `Retry-After`.

*Tests.* Unitarios de `domain/auth` y de `app/auth` con fakes (reloj controlado para la caducidad y el bloqueo), `httptest` de los handlers (cabeceras de la cookie, códigos y cuerpos) e integración del repositorio contra `mysql-test`.

*Criterio de cierre.* Los 13 escenarios tienen test, `make tdd-green` y `make trace` en verde, y los endpoints autenticados están en la suite de aislamiento A/B.

**Ticket 2 · [Frontend] Galería con scroll infinito, selección múltiple y filtros** ([CORE-4.3](docs/tickets/CORE-4.3-galeria.md))

| Tipo | Historia | Tareas | Estimación | Prioridad | Depende de |
|---|---|---|---|---|---|
| Frontend | HU2, HU3 | 4.3 del core | 1,75 h | Must | Tareas 4.1 (cliente de API) y 3.3 (endpoint de galería) |

*Objetivo.* La pantalla principal: ver las fotos propias, cargar más al llegar al final, filtrar por carpeta y etiquetas y seleccionar varias para actuar sobre ellas.

*Alcance.* Ruta protegida `/gallery`; barra lateral con «Todas», «Sin carpeta» y las carpetas con su número de fotos; filtro de etiquetas en la barra superior; cuadrícula de miniaturas con scroll infinito; selección múltiple (máx. 100) con la barra de acciones; estado vacío. **Fuera:** las acciones en sí (etiquetar, mover, borrar), que son la tarea 4.5, y la subida (4.4).

*Escenarios:* photos / Primera página · photos / Usuario sin fotos · photos / Filtro por carpeta y etiquetas · folders / Listado · auth / Acceso directo a la galería sin sesión · auth / Sesión caducada durante el uso.

*Diseño* (`frontend/src`, ver [`AGENTS.md`](AGENTS.md)):
- `features/photos/useGallery.js`: `useInfiniteQuery` sobre `GET /api/v1/photos` con `cursor`, `folder` y `tags`. La clave de la consulta incluye los filtros y la página siguiente se pide con `nextCursor`.
- `features/folders/useFolders.js`: `GET /api/v1/folders` para la barra lateral (`folders` y `unfiledCount`).
- `features/photos/Gallery.jsx`, `PhotoGrid.jsx`, `PhotoTile.jsx`, `SelectionBar.jsx`, `EmptyState.jsx`; los filtros viven en la URL (`?folder=…&tags=…`) para que recargar la página mantenga la vista.
- Un `IntersectionObserver` sobre un elemento al final de la cuadrícula dispara `fetchNextPage`.
- Las miniaturas son `<img src={photo.thumbnailUrl} loading="lazy">`, siempre la URL que devuelve la API (`/api/v1/photos/{id}/thumbnail`, mismo origen y con la cookie).

*Requisitos de seguridad.*
- No se guarda nada en `localStorage`, `sessionStorage` ni IndexedDB, ni siquiera la selección o los filtros.
- Ante un `401`, el cliente de API vacía la caché (`queryClient.clear()`) y redirige a `/login`, así otra persona en el mismo navegador no ve fotos del usuario anterior.
- Un `404` en un filtro (carpeta o etiqueta inexistente o ajena) muestra «No encontrado» y vuelve a «Todas», sin más detalle.
- Sin `dangerouslySetInnerHTML`; los nombres de carpetas y etiquetas se muestran como texto.

*Tests.* Vitest + React Testing Library con `fetch` simulado: primera página y carga de la siguiente, estado vacío, filtros que llegan a la petición, selección hasta 100 y redirección a `/login` con la caché vaciada al recibir un `401`.

*Criterio de cierre.* Los escenarios tienen test, `make tdd-green` en verde y no hay ningún acceso a almacenamiento del navegador en `features/photos`.

**Ticket 3 · [Base de datos] Migración inicial `0001_init` con aislamiento por propietario** ([CORE-1.3](docs/tickets/CORE-1.3-migracion-inicial.md))

| Tipo | Historia | Tareas | Estimación | Prioridad | Depende de |
|---|---|---|---|---|---|
| Base de datos | HU1, HU2, HU3 | 1.3 del core | 0,75 h | Must | Tareas 1.0 (harness) y 1.2 (servicio `mysql-test`) |

*Objetivo.* Crear el esquema completo del MVP de forma que **la propia base de datos haga imposible mezclar datos de dos usuarios** y rechace datos que incumplan la spec.

*Alcance.* `backend/migrations/0001_init.up.sql` y `0001_init.down.sql` (golang-migrate) con las tablas `users`, `sessions`, `folders`, `photos`, `tags` y `photo_tags`, siguiendo el [DDL de referencia](openspec/changes/add-photo-library-core/design.md#ddl-de-referencia-0001_initupsql) y el [modelo de datos](#3-modelo-de-datos).

*Escenarios:* access-control / Garantía en el esquema · access-control / Intento de crear un recurso a nombre de otro · auth / La contraseña nunca se guarda en claro · folders / Duplicado del mismo usuario · tags / Reutilizar una etiqueta propia.

*Requisitos técnicos.*
- MySQL 8.4, InnoDB, `utf8mb4`, collation `utf8mb4_0900_as_ci`.
- `id BINARY(16)` con UUIDv7 generado en Go; `created_at` y `updated_at` en `DATETIME(6)` UTC en todas las tablas.
- Tablas de usuario con `UNIQUE (owner_id, id)` y FK compuestas con el propietario primero: `photos (owner_id, folder_id) → folders`, `photo_tags (owner_id, photo_id) → photos` y `photo_tags (owner_id, tag_id) → tags`.
- `ON DELETE` explícito: `RESTRICT` hacia `users` y hacia `folders` (borrar una carpeta mueve antes sus fotos a «Sin carpeta» en la misma transacción); `CASCADE` en `sessions` y `photo_tags`.
- `CHECK` con las reglas de la spec: email normalizado, hash con prefijo `$argon2id$`, tamaño de 1 B a 15 MB, como mucho 50 MP, nombres de carpeta (1–60, sin `/`, `\` ni caracteres de control) y de etiqueta (1–40, minúsculas, letras, dígitos, espacio, `-` y `_`).
- Índices con nombre (`uq_`, `idx_`, `fk_`, `chk_`), incluidos los de la galería `(owner_id, sort_at, id)` y `(owner_id, folder_id, sort_at, id)` y el cubriente `(owner_id, tag_id, photo_id)`.
- `sort_at` es una columna generada `STORED` = `COALESCE(taken_at, created_at)`, y por eso `created_at` se envía siempre desde la aplicación.
- La migración `down` borra en orden inverso de dependencias y deja la base de datos vacía.

*Tests (integración contra `mysql-test`).* `up` → `down` → `up` sin errores. Insertar una fila de `photo_tags` que une la foto de un usuario con la etiqueta de otro falla con el error `1452` (FK). Cada `CHECK` rechaza un caso inválido con el error `3819`. Dos carpetas `Viajes` y `viajes` del mismo usuario chocan en el índice único, pero la misma en dos usuarios no.

*Criterio de cierre.* La migración se aplica con `make migrate`, los tests pasan con `make tdd-green` y sqlc genera el código sin errores.

---

## 7. Pull Requests

> Documenta 3 de las Pull Requests realizadas durante la ejecución del proyecto

**Pull Request 1**

**Pull Request 2**

**Pull Request 3**
