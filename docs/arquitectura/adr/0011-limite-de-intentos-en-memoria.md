# ADR-0011 · Límite de intentos de login en memoria

- **Estado:** Aceptada
- **Fecha:** 2026-11-29
- **Relacionado:** spec `auth`, [`design.md` del core](../../../openspec/changes/add-photo-library-core/design.md#límite-de-intentos-en-memoria)

## Contexto

El login debe resistir fuerza bruta: con 5 fallos para un mismo email en 15 minutos se bloquea temporalmente. Hay una sola instancia del backend.

## Decisión

Port `LoginLimiter` con implementación **en memoria**: un mapa protegido por `sync.Mutex` con las horas de los fallos de cada email normalizado en los últimos 15 minutos. Con 5 fallos responde `429` con `Retry-After` sin comprobar la contraseña. Un login correcto limpia la entrada; las entradas antiguas se descartan al consultarlas. El reloj se inyecta (`Clock`).

## Alternativas consideradas

- **Tabla en MySQL**: persistente y compartida, pero escrituras en cada fallo y un job de purga.
- **Redis**: lo habitual con varias réplicas, pero otro servicio que no hace falta.
- **Límite por IP**: el producto no guarda IPs (minimización de datos) y detrás de NAT castiga a inocentes.

## Consecuencias

- **Positivas:** cero infraestructura y trivial de probar con un reloj fake.
- **Negativas:** el contador se pierde al reiniciar y no se comparte entre réplicas. Si se escala, se cambia el adaptador por uno con Redis sin tocar el caso de uso.
- **Cómo se verifica:** escenarios de bloqueo de `auth` con reloj simulado.
