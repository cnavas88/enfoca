> Detalla en esta sección los prompts principales utilizados durante la creación del proyecto, que justifiquen el uso de asistentes de código en todas las fases del ciclo de vida del desarrollo. Esperamos un máximo de 3 por sección, principalmente los de creación inicial o  los de corrección o adición de funcionalidades que consideres más relevantes.
Puedes añadir adicionalmente la conversación completa como link o archivo adjunto si así lo consideras

**Herramienta:** Claude Code (modelo Claude Opus 5.5)

## Índice

1. [Descripción general del producto](#1-descripción-general-del-producto)
2. [Arquitectura del sistema](#2-arquitectura-del-sistema)
3. [Modelo de datos](#3-modelo-de-datos)
4. [Especificación de la API](#4-especificación-de-la-api)
5. [Historias de usuario](#5-historias-de-usuario)
6. [Tickets de trabajo](#6-tickets-de-trabajo)
7. [Pull requests](#7-pull-requests)

---

## 1. Descripción general del producto

**Prompt 1:**

```
Entrega 1 — Documentación técnica (0% código): Configuración inicial de tu Readme.md y Prompts.md. Incluye: ficha del proyecto, descripción general (objetivo y funcionalidades), arquitectura (diagrama y componentes), modelo de datos, especificación de la API, historias de usuario y tickets de trabajo (backend, frontend y base de datos), stack tecnológico y registro inicial de prompts. Recibe feedback: mira qué revisamos en "Proceso de Feedback". Quiero hacer un proyecto sobre fotogradia simple, con las features imprescindiobles: registro, login, subida de imagenes, etiquetado de las mismas, ordenado en carpetas y una deseable que serian: ver cuales son borrosas y auto etiquetado y ordenado con IA dentro de la aplicacion. La aplicacion deberia de tener front end y backeand y deberia de estar hecha en un lenguje de golang que para mi es lo mas comodo el backeand, como front end javascript y me da igual el framework. Quiero primero al descripcion de que va a hacer ese proyecto: empecemos con la ficha del proyecto y la descripcion general con los objetivos y funcionalidades.
```

_Decisiones tomadas en la conversación:_ nombre del proyecto **Enfoca**; autoetiquetado con la API de visión de Claude (Anthropic); detección de fotos borrosas en Go sin IA (varianza del Laplaciano).

**Prompt 2:**

```
Haz de product owner, necesitaria un open spec muy trabajado, pero piensa que es todo para un proyecto de final de master de 30H, trawbajar primero en el open spec de lo obligatorio y despues a parte en las 2 features opcionales. La idea es tener unos requerimientos practicos, sencillos, pero fuertes, con medidas de seguridad (Ya que se manejan fotos de personas) como que nadie puede ver las fotos de otros, solo puedes ver lo que tu subas, etc.. etc... los boundaries y limites bien definidios entre usuarios. Un login y registro sencillo pero robusto y seguro. EMpieza con el open spec y escribelo. ves añadiendo tambien a la descripcion del priyecto lo que vamos haciendo
```

_Decisiones tomadas en la conversación:_ sesión con cookie opaca HttpOnly en lugar de JWT; entran en el MVP la verificación de email, la recuperación de contraseña y cerrar todas las sesiones; borrar la cuenta queda fuera de alcance. _Resultado:_ `openspec/` con 3 changes (`add-photo-library-core`, `add-blur-detection`, `add-ai-autotagging`), validados con `openspec validate --strict`, y el README actualizado (seguridad y privacidad, metodología OpenSpec, stack).

**Prompt 3:**

```
La descripcion del proyecto no esta igual que la spec, falta toda la parte del login, revisalo todo y dame una propuest,a haz como si fueses un product manager experto
```

_Contexto previo:_ en el prompt anterior («hayq que reducir los imprescindibles a 4») se agruparon las funcionalidades sin recortar alcance: cuenta y acceso, subida y galería, etiquetado y carpetas.

_Resultado:_ revisión requisito a requisito entre las specs de OpenSpec y el README. Se reescribe la § 1.2 con una ficha por funcionalidad (para qué, qué puede hacer el usuario, reglas), con todo el detalle de cuenta y acceso, y se añade una tabla de límites del producto. También se completan el recorrido de usuario (1.3) y la lista de fuera de alcance. Para que el problema de las ráfagas descrito en 1.1 tenga respuesta, se añade a `add-blur-detection` el orden por nitidez (`sort=sharpness`, +0,5 h). Para compensar, `add-ai-autotagging` deja de aceptar sugerencias en parte (−0,5 h). Total: 25 + 2 + 3 = 30 h.

---

## 2. Arquitectura del Sistema

### **2.1. Diagrama de arquitectura:**

**Prompt 1:**

**Prompt 2:**

**Prompt 3:**

### **2.2. Descripción de componentes principales:**

**Prompt 1:**

```
Ponme tambien el stack tecnologico
```

_Resultado:_ tablas de stack de backend, frontend, base de datos, IA e infraestructura (sección 2.2 del README). La primera versión usaba PostgreSQL 16, pgx y JWT; después se cambió a MySQL 8.4 (Prompt 3 de la sección 1) y a cookie de sesión opaca (Prompt 2 de la sección 1).

**Prompt 2:**

**Prompt 3:**

### **2.3. Descripción de alto nivel del proyecto y estructura de ficheros**

**Prompt 1:**

```
mueve todo de enfoca-tmp a enfoca y utiliza las plantillas de readme y de promts del siguiente repositorio: https://github.com/LIDR-academy-temp/AI4Devs-finalproject
```

_Resultado:_ el contenido se movió al repositorio `enfoca` y el README y este fichero se reorganizaron sobre las plantillas oficiales del máster (el stack pasa a 2.2, la metodología OpenSpec a 2.3 y las medidas de seguridad a 2.5).

**Prompt 2:**

**Prompt 3:**

### **2.4. Infraestructura y despliegue**

**Prompt 1:**

```
Utiliza mysql para la base de datos ya que me siento mas comodo y tambien añade como descripcion que quiero que todo se haga a traves de docker e iniciado en docker para hacer las pruebas
```

_Resultado:_ PostgreSQL → MySQL 8.4 en el README, en `openspec/config.yaml` y en el diseño de los 3 changes (tipos `BINARY(16)` y `DATETIME(6)`, collation `utf8mb4_0900_as_ci`, alternativas a `RETURNING` y a `ON DELETE SET NULL` en claves compuestas). Se añade el requisito de que todo, incluidas las pruebas, se ejecute en Docker (servicios de `compose.yaml`, `Makefile` y CI).

**Prompt 2:**

**Prompt 3:**

### **2.5. Seguridad**

**Prompt 1:**

**Prompt 2:**

**Prompt 3:**

### **2.6. Tests**

**Prompt 1:**

**Prompt 2:**

**Prompt 3:**

---

### 3. Modelo de Datos

**Prompt 1:**

```
Todas las tablas de la base de datos tienen que tener los siguientes requisitsos si o si: los identificadores tienen que ser UUID, created_at y updated_at como datetime, si los valores son fijos hacerlo como enumerables, los nombres tienen que ser descriptivos y tiene que haber indices para ids, enumerables y seleccionables. Los datos como passwords se tienen que guardar encriptados.
```

_Resultado:_ las convenciones se fijan como reglas de diseño en `openspec/config.yaml` y se aplican al modelo de datos de los 3 changes. Todas las tablas tienen PK UUIDv4 `BINARY(16)` (`auth_attempts`, `photo_tags`, `ai_suggestions` y `ai_daily_usage` dejan el `AUTO_INCREMENT` o la PK compuesta y pasan a `UNIQUE`) y `created_at`/`updated_at` `DATETIME(6)` en UTC. Se usan `ENUM` para `token_purpose`, `attempt_type` y `mime_type`. Hay nombres descriptivos (`login_attempts` → `auth_attempts`, `ai_usage` → `ai_daily_usage`, `original_storage_key`, `ip_address`…) e índices nombrados en IDs, enums y columnas filtrables. Las contraseñas se guardan con hash argon2id y los tokens con SHA-256: un hash de un solo sentido, más seguro que un cifrado reversible.

**Prompt 2:**

```
Actúa como un DBA sénior especializado en [PostgreSQL / MySQL / SQL Server].
Analiza el esquema adjunto siguiendo este orden:
1. Detecta fallos de normalización (1FN, 2FN, 3FN) y decide dónde conviene desnormalizar por rendimiento.
2. Revisa claves primarias, foráneas, restricciones UNIQUE/CHECK y tipos de datos (evitando VARCHAR genéricos o FLOAT en dinero).
3. No reescribas el DDL hasta explicar cada problema y su impacto.
```

_Resultado:_ auditoría del esquema MySQL 8.4 de los 3 changes, con cada problema, su impacto y una recomendación, antes de tocar el diseño. Tras confirmarla («dale») se aplicó:
- UUIDv7 en lugar de UUIDv4.
- Claves compuestas con el propietario primero e índices revisados para que la galería no ordene en memoria.
- `CHECK` en todas las reglas de la propia fila.
- Se eliminan `is_blurry` (dato derivado del umbral) y la clave de la miniatura (una sola `storage_key`).
- Tipos ajustados.
- Bloqueo `FOR UPDATE` contra carreras en las cuotas.
- Job de retención de datos personales.

Se escribió el DDL de las 3 migraciones en los `design.md` y el diagrama mermaid y la descripción de entidades en la sección 3 del README.



**Prompt 3:**
Actúa como ingeniero de rendimiento de bases de datos.
A partir de mis tablas, consultas críticas y planes de ejecución:
1. Identifica escaneos secuenciales evitables, joins costosos o problemas N+1.
2. Propón índices simples, compuestos o parciales explicando el orden de columnas y el coste de escritura.
3. Entrega el SQL listo para ejecutar de forma segura.
---

### 4. Especificación de la API

**Prompt 1:**

**Prompt 2:**

**Prompt 3:**

---

### 5. Historias de Usuario

**Prompt 1:**

**Prompt 2:**

**Prompt 3:**

---

### 6. Tickets de Trabajo

**Prompt 1:**

**Prompt 2:**

**Prompt 3:**

---

### 7. Pull Requests

**Prompt 1:**

**Prompt 2:**

**Prompt 3:**
