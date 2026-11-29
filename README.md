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
| 1 | [Cuenta y acceso](#1--cuenta-y-acceso) | Imprescindible | Registro con email verificado, login seguro, recuperación de contraseña y cierre de sesiones. |
| 2 | [Subida de imágenes y galería](#2--subida-de-imágenes-y-galería) | Imprescindible | Subir fotos arrastrando y verlas en una galería ordenada y filtrable. |
| 3 | [Etiquetado](#3--etiquetado) | Imprescindible | Etiquetas libres en una o varias fotos y filtro por etiquetas. |
| 4 | [Organización en carpetas](#4--organización-en-carpetas) | Imprescindible | Carpetas de un nivel para ordenar las fotos. |
| 5 | [Fotos borrosas y orden por nitidez](#5--fotos-borrosas-y-orden-por-nitidez) | Deseable | Marca las borrosas y ordena por nitidez para elegir la mejor de una ráfaga. |
| 6 | [Autoetiquetado con IA](#6--autoetiquetado-con-ia) | Deseable | Claude sugiere etiquetas y carpeta; el usuario acepta o descarta. |

Cada funcionalidad se describe a continuación con su valor, lo que puede hacer el usuario y sus reglas. El detalle verificable (requisitos y escenarios) está en las specs de [`openspec/`](openspec/).

#### 1 · Cuenta y acceso

**Para qué.** Que solo el dueño de las fotos pueda entrar a verlas, con un acceso sencillo de usar pero difícil de atacar.

**Crear la cuenta**
- El usuario se registra con su email y una contraseña. El email se guarda sin espacios y en minúsculas, así que `Ada@Example.com` y `ada@example.com` son la misma cuenta.
- La contraseña debe tener entre 12 y 128 caracteres, no puede ser una contraseña común (lista de 10.000) ni igual al email. Los errores se muestran campo a campo.
- La contraseña se guarda con argon2id; nunca en claro ni en los logs.
- Tras registrarse, el usuario siempre ve el mismo mensaje: «Si el email es válido, recibirás un correo para activar tu cuenta». Si el email ya tenía cuenta, no se cambia nada y a ese email llega el aviso «Ya tienes una cuenta en Enfoca». Así nadie puede averiguar qué emails están registrados.

**Activar la cuenta**
- La cuenta se activa con el enlace que llega por email. El enlace caduca a las 24 horas y solo sirve una vez.
- Si el enlace no llega o ha caducado, se puede pedir otro (máximo 3 por hora); el nuevo anula los anteriores.
- Mientras la cuenta no esté activada no se puede iniciar sesión: el login avisa de que falta verificar el email.

**Entrar y mantener la sesión**
- El usuario entra con email y contraseña. Si se equivoca, el mensaje es siempre el mismo, exista o no el email, y la respuesta tarda lo mismo en ambos casos.
- Tras 5 intentos fallidos sobre la misma cuenta, o 20 desde la misma IP, en 15 minutos, el acceso se bloquea temporalmente y se indica cuándo volver a intentarlo.
- La sesión vive en una cookie segura que JavaScript no puede leer. Caduca tras 7 días sin uso y como máximo a los 30 días. Cada login crea una sesión nueva.
- Sin sesión, la aplicación lleva siempre a la pantalla de login; si la sesión caduca mientras se usa, también.

**Cerrar sesión y recuperar el acceso**
- «Cerrar sesión» invalida la sesión en el servidor: aunque alguien hubiera copiado la cookie, deja de servir.
- «Cerrar todas las sesiones» la cierra en todos los dispositivos a la vez (por ejemplo, si se perdió el móvil).
- «He olvidado mi contraseña» envía un enlace por email (máximo 3 por hora) válido 1 hora y de un solo uso. El mensaje es el mismo exista o no la cuenta.
- Al poner la contraseña nueva se cierran todas las sesiones abiertas, la cuenta queda verificada y llega un aviso «Tu contraseña ha cambiado». Después hay que iniciar sesión con la nueva contraseña.

_Specs: [`auth`](openspec/changes/add-photo-library-core/specs/auth/spec.md) y [`access-control`](openspec/changes/add-photo-library-core/specs/access-control/spec.md)._

#### 2 · Subida de imágenes y galería

**Para qué.** Reunir las fotos en un solo sitio y encontrarlas rápido.

**Subir fotos**
- Arrastrando y soltando o con un botón, hasta 20 fotos a la vez, en JPEG, PNG o WebP, de hasta 15 MB y 50 megapíxeles cada una.
- El tipo se comprueba por el contenido real del fichero, no por la extensión.
- Al terminar se muestra el resultado de cada fichero: las válidas se guardan aunque otras se rechacen, y de cada rechazo se dice el motivo (demasiado grande, no es una imagen, cuota superada…).
- Cada usuario tiene una cuota de 2.000 fotos o 2 GB.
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
- Las etiquetas se crean solas al usarlas. Se guardan en minúsculas y sin espacios sobrantes, de modo que «Playa» y « playa » son la misma. Miden de 1 a 40 caracteres (letras, números, espacios, guiones).
- Una foto admite hasta 30 etiquetas.
- Quitar una etiqueta es un clic en su chip.
- Lista de etiquetas con el número de fotos de cada una. Borrar una etiqueta la quita de todas las fotos, sin borrar ninguna foto.
- Las etiquetas son de cada usuario: aunque dos usuarios tengan «playa», nunca se cruzan.

_Spec: [`tags`](openspec/changes/add-photo-library-core/specs/tags/spec.md)._

#### 4 · Organización en carpetas

**Para qué.** Ordenar las fotos por temas o salidas («Viajes», «Doñana 2026»).

- Barra lateral con «Todas», «Sin carpeta» y las carpetas del usuario, cada una con su número de fotos.
- Crear, renombrar y borrar carpetas, de un solo nivel. Nombres de 1 a 60 caracteres, sin repetir dentro del mismo usuario (sin distinguir mayúsculas). Máximo 100 carpetas.
- Mover a una carpeta, o sacar de ella, las fotos seleccionadas. Una foto está como mucho en una carpeta.
- **Borrar una carpeta nunca borra sus fotos**: pasan a «Sin carpeta», y se avisa al confirmar.

_Spec: [`folders`](openspec/changes/add-photo-library-core/specs/folders/spec.md)._

#### 5 · Fotos borrosas y orden por nitidez

**Para qué.** Descartar rápido lo que no sirve y quedarse con la mejor foto de cada ráfaga.

- Al subir cada foto, Enfoca calcula su nitidez en el propio servidor con la varianza del Laplaciano, un método clásico de visión por computador que no necesita IA ni servicios externos: la foto no sale del servidor.
- Las fotos por debajo de un umbral (configurable, 100 por defecto) se marcan como borrosas, con un distintivo en la miniatura.
- La barra lateral muestra «Borrosas (n)». Desde ahí se pueden revisar, «Seleccionar todas» y borrarlas con confirmación. **Nunca se borra nada automáticamente.**
- **Ordenar por nitidez**: en cualquier vista (por ejemplo, la carpeta de una ráfaga) las fotos se ordenan de la más nítida a la menos, con la puntuación visible. El fotógrafo se queda con las primeras y borra el resto en bloque.
- Las fotos subidas antes de activar la funcionalidad se analizan con un comando de mantenimiento.

_Spec: [`blur-detection`](openspec/changes/add-blur-detection/specs/blur-detection/spec.md)._

#### 6 · Autoetiquetado con IA

**Para qué.** Ahorrar el trabajo de etiquetar y ordenar a mano, sin ceder el control ni la privacidad.

- Desactivado por defecto. El usuario lo activa en Ajustes después de leer qué se envía y a quién: «la miniatura de las fotos que elijas se enviará a Anthropic (Claude)… No se envía el original, ni la ubicación, ni tus datos personales». Puede desactivarlo cuando quiera, y al hacerlo se borran sus sugerencias pendientes.
- Selecciona hasta 20 fotos y pulsa «Sugerir con IA». Con un indicador de progreso, Claude devuelve para cada foto hasta 5 etiquetas y una carpeta sugerida (una existente o un nombre nuevo).
- Son **sugerencias**: en la vista de revisión el usuario acepta cada sugerencia completa (etiquetas y carpeta) o la descarta, una a una o todas a la vez. La IA nunca cambia nada por su cuenta.
- Solo describe escena, objetos, animales, lugar y actividad. Tiene prohibido identificar personas o deducir datos sensibles (origen, salud, religión, edad…). Las etiquetas que propone pasan las mismas reglas que las del usuario.
- Límite de 100 fotos analizadas al día por usuario. Si el servidor no tiene la IA configurada, la opción no aparece.

_Spec: [`ai-tagging`](openspec/changes/add-ai-autotagging/specs/ai-tagging/spec.md)._

#### Límites del producto

| Ámbito | Límite |
|---|---|
| Contraseña | De 12 a 128 caracteres; no común ni igual al email |
| Enlace de verificación / de recuperación | 24 h / 1 h, de un solo uso; máximo 3 envíos por hora |
| Intentos de login | Bloqueo con 5 fallos por cuenta o 20 por IP en 15 min |
| Sesión | Caduca tras 7 días sin uso; como máximo 30 días |
| Subida | Hasta 20 fotos por vez; 15 MB y 50 MP por foto; JPEG, PNG o WebP |
| Cuota por usuario | 2.000 fotos o 2 GB |
| Galería | 50 fotos por página |
| Operaciones en bloque | Hasta 100 fotos |
| Etiquetas | De 1 a 40 caracteres; 30 por foto; 10 por operación |
| Carpetas | De 1 a 60 caracteres; 100 por usuario; un nivel |
| Borrosas | Umbral de nitidez 100 (configurable) |
| IA | 20 fotos por petición; 100 al día; hasta 5 etiquetas por foto |

#### Seguridad y privacidad

Enfoca guarda fotos de personas, así que la seguridad es un requisito funcional más: cada usuario solo puede ver, descargar, modificar o borrar lo que él ha subido, y lo ajeno responde `404`, como si no existiera. El detalle de las medidas está en [2.5. Seguridad](#25-seguridad).

#### Fuera de alcance

- Borrar la cuenta desde la aplicación, cambiar la contraseña con la sesión iniciada, 2FA y login social.
- Compartir álbumes públicos o entre usuarios.
- Papelera o recuperación de fotos borradas.
- Detección de fotos duplicadas y agrupación automática de ráfagas (la ráfaga se agrupa con una carpeta o una etiqueta y se ordena por nitidez).
- Búsqueda por texto libre o en lenguaje natural.
- Aceptar solo una parte de una sugerencia de IA (solo etiquetas o solo carpeta).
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
2. **Registro**: email y contraseña, con validación en el propio formulario. Al enviarlo, pantalla **«Revisa tu correo»** con la opción de reenviar el enlace.
3. **Verificación**: al abrir el enlace del email, la cuenta se activa y se lleva al login.
4. **Login**: con el enlace **«He olvidado mi contraseña»**, que pide el email y lleva a la pantalla **Restablecer contraseña** desde el enlace recibido.

**Uso**

5. **Galería vacía**: la primera vez, la llamada «Sube tus fotos» con la zona de arrastrar y soltar.
6. **Subida**: progreso y resultado por fichero, con el motivo de cada rechazo.
7. **Galería**: barra lateral con «Todas», «Sin carpeta», las carpetas y «Borrosas (n)»; barra superior con el filtro de etiquetas y el orden (fecha o nitidez); cuadrícula con selección múltiple para etiquetar, mover, borrar o «Sugerir con IA».
8. **Detalle de foto**: la imagen en grande con sus etiquetas (añadir con autocompletado, quitar con un clic), su carpeta, sus metadatos, el distintivo de borrosa y la descarga del original.

**Ajustes y revisión**

9. **Ajustes**: «Cerrar todas las sesiones», cerrar sesión y el interruptor de autoetiquetado con IA junto al texto de consentimiento.
10. **Revisión de sugerencias de IA**: cada foto con sus etiquetas y carpeta sugeridas, para aceptar o descartar una a una o todas a la vez.

_Las capturas y el vídeo del recorrido se añadirán cuando exista el frontend._

### **1.4. Instrucciones de instalación:**
> Documenta de manera precisa las instrucciones para instalar y poner en marcha el proyecto en local (librerías, backend, frontend, servidor, base de datos, migraciones y semillas de datos, etc.)

**Todo el proyecto se ejecuta dentro de Docker**, tanto para desarrollar como para hacer las pruebas. No hace falta instalar Go, Node.js ni MySQL en la máquina: cada herramienta corre en su contenedor y se lanza a través del `Makefile`.

Requisitos en la máquina:

- Docker y Docker Compose.
- `make`.
- Variable de entorno `ANTHROPIC_API_KEY`, opcional: solo hace falta para el autoetiquetado con IA.

Comandos previstos (_pendientes hasta que exista código_):

| Comando | Qué hace |
|---|---|
| `make up` | Levanta todo el entorno: MySQL, Mailpit, backend (http://localhost:8080) y frontend (http://localhost:5173). |
| `make migrate` | Aplica las migraciones de base de datos dentro del contenedor del backend. |
| `make test` | Levanta una base de datos MySQL efímera de pruebas y ejecuta los tests de backend y frontend en contenedores. |
| `make e2e` | Ejecuta los tests end-to-end con Playwright en su contenedor contra el entorno levantado. |
| `make lint` | Ejecuta los linters de Go y JavaScript en contenedor. |
| `make down` | Para el entorno. |

Los correos de verificación y de recuperación de contraseña llegan a Mailpit, que se consulta en http://localhost:8025. La integración continua ejecuta exactamente los mismos comandos, así que lo que funciona en local funciona en CI.

---

## 2. Arquitectura del Sistema

### **2.1. Diagrama de arquitectura:**
> Usa el formato que consideres más adecuado para representar los componentes principales de la aplicación y las tecnologías utilizadas. Explica si sigue algún patrón predefinido, justifica por qué se ha elegido esta arquitectura, y destaca los beneficios principales que aportan al proyecto y justifican su uso, así como sacrificios o déficits que implica.

Arquitectura cliente-servidor: una SPA en JavaScript consume una API REST escrita en Go, que guarda los datos en MySQL y los ficheros de imagen en disco. Todos los componentes corren como contenedores de Docker.

_Diagrama pendiente._

### **2.2. Descripción de componentes principales:**

> Describe los componentes más importantes, incluyendo la tecnología utilizada

#### Backend (Go)

| Tecnología | Uso | Por qué |
|---|---|---|
| **Go 1.23+** | Lenguaje del backend | Lenguaje de preferencia del desarrollador. Es rápido, tiene buena concurrencia para procesar imágenes y compila a un único binario. |
| **chi** (`go-chi/chi/v5`) | Router HTTP y middlewares | Ligero y compatible con `net/http`, sin la "magia" de un framework completo. |
| **go-sql-driver/mysql** + `database/sql` | Driver de MySQL | El driver de MySQL estándar en Go, maduro y compatible con sqlc y golang-migrate. |
| **sqlc** | Genera código Go tipado a partir de SQL | Se escribe SQL real y se obtienen funciones seguras en tiempo de compilación, sin ORM. |
| **golang-migrate** | Migraciones de base de datos | Migraciones versionadas en ficheros `.sql`. |
| **google/uuid** | Identificadores UUIDv7 | Todas las tablas usan UUID como clave primaria. La versión 7 está ordenada por tiempo, así que no fragmenta el índice clúster de InnoDB como el UUIDv4 aleatorio. |
| **Cookie de sesión opaca** (`crypto/rand` + SHA-256) | Sesiones de usuario | Más segura que un JWT en `localStorage`: JavaScript no puede leer el token, el logout invalida de verdad y "cerrar todas las sesiones" es trivial. En la BD solo se guarda el hash del token. |
| **argon2id** (`golang.org/x/crypto/argon2`) | Hash de contraseñas | Recomendación actual de OWASP. A diferencia de bcrypt, no trunca las contraseñas largas a 72 bytes. |
| **net/smtp** | Envío de emails (verificación y recuperación) | Viene en la librería estándar; detrás de una interfaz `Mailer`, con un fake para los tests. |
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
| **MySQL 8.4 LTS** (InnoDB, `utf8mb4`) | Usuarios, fotos, etiquetas, carpetas y sugerencias de IA | Base de datos con la que el desarrollador se siente más cómodo. Relacional y con claves foráneas, así que las relaciones de muchos a muchos entre fotos y etiquetas y las claves compuestas que garantizan el aislamiento entre usuarios encajan de forma natural. |
| **Sistema de ficheros local** (volumen de Docker) | Originales y miniaturas | Es lo más simple para el MVP. Va detrás de una interfaz `Storage`, así que más adelante se puede cambiar a S3 o MinIO. |

#### Inteligencia artificial

| Tecnología | Uso | Por qué |
|---|---|---|
| **API de Claude (Anthropic)**, modelo `claude-opus-5-5` | Autoetiquetado y carpeta sugerida a partir de la miniatura, solo con el consentimiento del usuario | Entiende bien las imágenes y devuelve salidas estructuradas en JSON (etiquetas y carpeta). El modelo se configura con la variable `ANTHROPIC_MODEL`, así que se puede pasar a uno más barato como `claude-haiku-5-5` si el coste lo pide. |

#### Infraestructura y herramientas

| Tecnología | Uso |
|---|---|
| **Docker + Docker Compose** | **Todo se ejecuta en contenedores**: MySQL, Mailpit, backend y frontend en desarrollo, más una base de datos MySQL efímera y Playwright para las pruebas. Basta un comando para levantarlo todo. |
| **Mailpit** | Servidor SMTP de pruebas con interfaz web, para ver los emails de verificación y recuperación en desarrollo. |
| **OpenSpec** | Especificación de requisitos (ver 2.3). |
| **Makefile** | Punto de entrada único que envuelve los comandos de `docker compose`: `make up`, `make test`, `make e2e`, `make migrate`, `make lint`. |
| **GitHub Actions** | CI: ejecuta los mismos `make lint` y `make test` en Docker en cada pull request. |
| **OpenAPI 3** | Contrato de la API, que se documentará en la sección 4. |

### **2.3. Descripción de alto nivel del proyecto y estructura de ficheros**

> Representa la estructura del proyecto y explica brevemente el propósito de las carpetas principales, así como si obedece a algún patrón o arquitectura específica.

```
enfoca/
├── README.md        # Documentación del proyecto (esta plantilla)
├── prompts.md       # Registro de prompts usados con el asistente de IA
└── openspec/        # Especificación de requisitos (OpenSpec)
    ├── config.yaml  # Contexto, principios de seguridad y convenciones de la API
    ├── specs/       # Specs vigentes (se llenan al archivar los changes)
    └── changes/     # Cambios propuestos: proposal, design, tasks y specs
```

_La estructura del backend y del frontend se añadirá cuando exista código._

#### Metodología: desarrollo guiado por especificaciones (OpenSpec)

Los requisitos se especifican con [OpenSpec](https://github.com/Fission-AI/OpenSpec) antes de escribir código. Cada *change* tiene su propuesta (`proposal.md`), su diseño técnico (`design.md`), sus tareas con estimación (`tasks.md`) y las specs con requisitos y escenarios verificables (`specs/<capability>/spec.md`). Todo está en [`openspec/`](openspec/).

El presupuesto del TFM es de **30 horas**:

| Change | Tipo | Capabilities | Estimación |
|---|---|---|---|
| [`add-photo-library-core`](openspec/changes/add-photo-library-core/) | Obligatorio (MVP) | `auth`, `access-control`, `photos`, `tags`, `folders` | 25 h |
| [`add-blur-detection`](openspec/changes/add-blur-detection/) | Deseable 1 | `blur-detection` | 2 h |
| [`add-ai-autotagging`](openspec/changes/add-ai-autotagging/) | Deseable 2 | `ai-tagging` | 3 h |
| **Total** | | | **30 h** |

Los principios de seguridad y las convenciones de la API están en [`openspec/config.yaml`](openspec/config.yaml), así que el asistente de IA los tiene en cuenta en cada artefacto que genera. Para validar las specs: `openspec validate --strict <change>`.

### **2.4. Infraestructura y despliegue**

> Detalla la infraestructura del proyecto, incluyendo un diagrama en el formato que creas conveniente, y explica el proceso de despliegue que se sigue

En local todo corre con Docker Compose (MySQL, Mailpit, backend y frontend; ver [1.4](#14-instrucciones-de-instalación)) y la CI en GitHub Actions ejecuta los mismos comandos de `make`.

_Diagrama y proceso de despliegue pendientes._

### **2.5. Seguridad**

> Enumera y describe las prácticas de seguridad principales que se han implementado en el proyecto, añadiendo ejemplos si procede

Enfoca guarda fotos de personas, así que la seguridad es un requisito funcional más, no un añadido:

- **Aislamiento total entre usuarios**: cada usuario solo puede ver, descargar, modificar o borrar lo que él ha subido o creado. El propietario de cada dato se obtiene siempre de la sesión, nunca de lo que envía el cliente.
- **Lo ajeno es invisible**: pedir la foto, etiqueta o carpeta de otro usuario responde `404`, igual que si no existiera, para no revelar ni siquiera que existe.
- **Garantía en la base de datos**: claves foráneas compuestas con `owner_id` que hacen imposible asociar la etiqueta o la carpeta de un usuario a la foto de otro, y restricciones `CHECK` que repiten en la BD las reglas de la spec (tamaños, longitudes, formatos).
- **Límites sin trampas**: cuotas y máximos se comprueban bloqueando la fila del usuario (`SELECT … FOR UPDATE`), para que dos peticiones simultáneas no puedan superarlos.
- **Retención mínima**: los intentos de login (que guardan emails e IPs) se borran a las 24 h, y los tokens y sesiones caducados, periódicamente.
- **Imágenes nunca públicas**: no hay URLs estáticas; cada imagen se sirve por un endpoint autenticado que comprueba el propietario, con `Cache-Control: private, no-store`. En disco los ficheros tienen nombres aleatorios.
- **Login sencillo pero robusto**: contraseñas con argon2id; sesión con cookie opaca `HttpOnly`, `Secure` y `SameSite=Lax` (el token no es accesible desde JavaScript y en la BD solo se guarda su hash); caducidad a los 7 días sin uso y a los 30 días como máximo; bloqueo temporal con 5 intentos fallidos por cuenta o 20 por IP en 15 minutos.
- **Sin enumeración de cuentas**: el registro, el reenvío de verificación y la recuperación de contraseña responden igual exista o no el email; si alguien intenta registrar un email que ya tiene cuenta, el aviso llega por correo a su dueño, no a quien lo intenta.
- **Subidas seguras**: el tipo se comprueba por el contenido real del fichero; hay límites de tamaño, de megapíxeles (protección contra bombas de descompresión) y una cuota por usuario.
- **Metadatos**: la ubicación GPS de las fotos ni se guarda ni se expone; las miniaturas se generan sin metadatos.
- **Protecciones web**: comprobación de `Origin` contra CSRF, cabeceras CSP y `nosniff`, y logs sin contraseñas, tokens ni imágenes.
- **Verificable**: una suite de tests automática comprueba que un usuario B recibe `404` en todos los endpoints con datos de un usuario A.

### **2.6. Tests**

> Describe brevemente algunos de los tests realizados

_Pendiente: los tests previstos (unitarios, integración contra el servicio `mysql-test`, suite de aislamiento entre usuarios y end-to-end con Playwright) están definidos en los `tasks.md` de cada change y se describirán aquí cuando existan._

---

## 3. Modelo de Datos

### **3.1. Diagrama del modelo de datos:**

> Recomendamos usar mermaid para el modelo de datos, y utilizar todos los parámetros que permite la sintaxis para dar el máximo detalle, por ejemplo las claves primarias y foráneas.

MySQL 8.4 (InnoDB, `utf8mb4`). Las columnas marcadas como *blur* o *IA* las añaden los changes opcionales. El DDL completo de cada migración está en el `design.md` de su change: [`0001_init`](openspec/changes/add-photo-library-core/design.md#ddl-de-referencia-0001_initupsql), [`0002_blur`](openspec/changes/add-blur-detection/design.md#modelo-de-datos) y [`0003_ai`](openspec/changes/add-ai-autotagging/design.md#modelo-de-datos).

```mermaid
erDiagram
    users ||--o{ sessions : "inicia"
    users ||--o{ email_tokens : "recibe"
    users ||--o{ folders : "posee"
    users ||--o{ photos : "posee"
    users ||--o{ tags : "posee"
    users ||--o{ ai_daily_usage : "consume"
    folders |o--o{ photos : "contiene"
    photos ||--o{ photo_tags : "tiene"
    tags ||--o{ photo_tags : "etiqueta"
    photos ||--o| ai_suggestions : "recibe"

    users {
        binary16 id PK "UUIDv7"
        varchar254 email UK "minúsculas, collation as_ci"
        varchar128 password_hash "argon2id PHC, ascii_bin"
        datetime6 email_verified_at "NULL = sin verificar"
        datetime6 ai_consent_granted_at "IA; NULL = sin consentimiento"
        datetime6 created_at
        datetime6 updated_at
    }
    sessions {
        binary16 id PK "UUIDv7"
        binary16 user_id FK "users ON DELETE CASCADE"
        binary32 token_hash UK "SHA-256 del token"
        datetime6 last_seen_at "caduca tras 7 días sin uso"
        datetime6 expires_at "creación + 30 días"
        varchar255 user_agent "NULL"
        varbinary16 ip_address "NULL, INET6_ATON"
        datetime6 created_at
        datetime6 updated_at
    }
    email_tokens {
        binary16 id PK "UUIDv7"
        binary16 user_id FK "users ON DELETE CASCADE"
        enum token_purpose "verify_email | reset_password"
        binary32 token_hash UK "SHA-256"
        datetime6 expires_at "24 h / 1 h"
        datetime6 used_at "NULL = sin usar"
        datetime6 created_at
        datetime6 updated_at
    }
    auth_attempts {
        binary16 id PK "UUIDv7"
        enum attempt_type "login_failed | verification_resend | password_reset_request"
        varchar254 email "sin FK: puede no existir"
        varbinary16 ip_address
        datetime6 created_at "purga a las 24 h"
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
    ai_suggestions {
        binary16 id PK "UUIDv7"
        binary16 owner_id FK "parte de la FK compuesta"
        binary16 photo_id FK,UK "(owner_id, photo_id) -> photos CASCADE"
        json suggested_tags "array de 0 a 5"
        varchar60 suggested_folder_name "NULL"
        varchar64 model_name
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
| `email_verified_at` | `DATETIME(6) NULL` | | Momento de la verificación; `NULL` = la cuenta no puede iniciar sesión. |
| `ai_consent_granted_at` | `DATETIME(6) NULL` | *IA* | Momento en que se dio el consentimiento de IA; `NULL` = desactivado. |

Relaciones: 1:N con `sessions`, `email_tokens`, `folders`, `photos`, `tags` y `ai_daily_usage`.

#### `sessions`: sesiones abiertas

| Atributo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `user_id` | `BINARY(16)` | FK → `users.id` `ON DELETE CASCADE`; índice | Dueño de la sesión. |
| `token_hash` | `BINARY(32)` | `UNIQUE` | SHA-256 del token de la cookie; el token nunca se guarda. |
| `last_seen_at` | `DATETIME(6)` | | Último uso; la sesión caduca tras 7 días sin uso. |
| `expires_at` | `DATETIME(6)` | índice (purga); CHECK `> created_at` | Caducidad absoluta (creación + 30 días). |
| `user_agent` | `VARCHAR(255) NULL` | | Navegador, truncado a 255 caracteres. |
| `ip_address` | `VARBINARY(16) NULL` | | IPv4 o IPv6 (`INET6_ATON`). |

#### `email_tokens`: enlaces de verificación y recuperación

| Atributo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `user_id` | `BINARY(16)` | FK → `users.id` `ON DELETE CASCADE`; índice `(user_id, token_purpose)` | Cuenta a la que pertenece el enlace. |
| `token_purpose` | `ENUM('verify_email','reset_password')` | índice | Para qué sirve el enlace. |
| `token_hash` | `BINARY(32)` | `UNIQUE` | SHA-256 del token enviado por email. |
| `expires_at` | `DATETIME(6)` | índice (purga) | 24 h para la verificación, 1 h para la recuperación. |
| `used_at` | `DATETIME(6) NULL` | CHECK `>= created_at` | `NULL` = sin usar. Se consume con un `UPDATE … WHERE used_at IS NULL`, de un solo uso y sin carreras. |

#### `auth_attempts`: registro para limitar intentos

| Atributo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `attempt_type` | `ENUM('login_failed','verification_resend','password_reset_request')` | índices `(attempt_type, email, created_at)` y `(attempt_type, ip_address, created_at)` | Qué se intentó. |
| `email` | `VARCHAR(254)` | sin FK a propósito | Email del intento, aunque no tenga cuenta. Así el límite no revela qué emails existen. |
| `ip_address` | `VARBINARY(16)` | | IP de origen. |

Se purga a las 24 h (índice `created_at`), porque guarda datos personales de personas que pueden no ser usuarios.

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

#### `ai_suggestions` (*IA*): sugerencias pendientes

| Atributo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `owner_id` | `BINARY(16)` | parte de la FK compuesta | Propietario. |
| `photo_id` | `BINARY(16)` | `UNIQUE`; FK `(owner_id, photo_id)` → `photos` `CASCADE` | Foto analizada (1:0..1); analizar de nuevo sustituye la sugerencia. |
| `suggested_tags` | `JSON` | CHECK array de como mucho 5 | Etiquetas propuestas. JSON a propósito: es efímero y nunca se busca por él. |
| `suggested_folder_name` | `VARCHAR(60) NULL` | | Carpeta propuesta, por nombre, porque puede no existir todavía. |
| `model_name` | `VARCHAR(64)` | | Modelo que generó la sugerencia (configurable). |

#### `ai_daily_usage` (*IA*): uso diario de la IA

| Atributo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `owner_id` | `BINARY(16)` | FK → `users.id` `RESTRICT` | Usuario. |
| `usage_date` | `DATE` | `UNIQUE (owner_id, usage_date)` | Día natural en UTC. |
| `analyzed_photo_count` | `SMALLINT UNSIGNED` | CHECK `<= 100` | Fotos analizadas ese día. El `CHECK` hace que el incremento atómico falle si se superaría el límite. |


---

## 4. Especificación de la API

> Si tu backend se comunica a través de API, describe los endpoints principales (máximo 3) en formato OpenAPI. Opcionalmente puedes añadir un ejemplo de petición y de respuesta para mayor claridad

_Pendiente._

---

## 5. Historias de Usuario

> Documenta 3 de las historias de usuario principales utilizadas durante el desarrollo, teniendo en cuenta las buenas prácticas de producto al respecto.

**Historia de Usuario 1**

**Historia de Usuario 2**

**Historia de Usuario 3**

---

## 6. Tickets de Trabajo

> Documenta 3 de los tickets de trabajo principales del desarrollo, uno de backend, uno de frontend, y uno de bases de datos. Da todo el detalle requerido para desarrollar la tarea de inicio a fin teniendo en cuenta las buenas prácticas al respecto. 

**Ticket 1**

**Ticket 2**

**Ticket 3**

---

## 7. Pull Requests

> Documenta 3 de las Pull Requests realizadas durante la ejecución del proyecto

**Pull Request 1**

**Pull Request 2**

**Pull Request 3**
