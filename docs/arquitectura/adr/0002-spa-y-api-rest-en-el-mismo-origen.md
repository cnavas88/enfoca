# ADR-0002 · Monolito: SPA + API REST JSON en el mismo origen

- **Estado:** Aceptada
- **Fecha:** 2026-11-29
- **Relacionado:** [`AGENTS.md` §4–5](../../../AGENTS.md), [`docs/api/openapi.yaml`](../../api/openapi.yaml), [ADR-0004](0004-sesion-con-cookie-opaca.md)

## Contexto

El producto es una aplicación web para un usuario a la vez, con pocos usuarios en total y un presupuesto de 30 horas. El frontend tiene que ser JavaScript (requisito del TFM) y el backend Go (preferencia del desarrollador). La sesión va en una cookie `HttpOnly` y hay comprobación de `Origin` y CSP `'self'`.

## Decisión

- **Un único backend** (monolito modular, organizado por contextos `auth`, `photo`, `tag`, `folder`, `ai`) que expone una **API REST** bajo `/api/v1`.
- **Una SPA** en React + Vite que consume esa API.
- **Todo en JSON**: peticiones, respuestas y errores con un sobre común `{"error": {"code", "message", "fields"}}`. Excepciones: subida (`multipart/form-data`, responde JSON) y entrega de imágenes (bytes).
- **Mismo origen**: en producción, Caddy sirve la SPA y redirige `/api/*`; en desarrollo lo hace el proxy de Vite. No hay CORS.
- **DTO explícitos** en el adaptador HTTP: nunca se serializan entidades ni filas de la BD.

## Alternativas consideradas

- **Microservicios** (auth, fotos, IA por separado): coste operativo y de desarrollo desproporcionado para el tamaño del producto.
- **Renderizado en servidor** (plantillas Go o Next.js): el requisito pide JavaScript en el frontend y una SPA con arrastrar y soltar y acciones en bloque encaja mejor.
- **GraphQL**: más flexible para el cliente, pero añade esquema, resolvers y control de autorización por campo; REST con pocos endpoints es suficiente.
- **SPA y API en orígenes distintos**: obligaría a CORS con credenciales y a `SameSite=None`, debilitando la protección CSRF.

## Consecuencias

- **Positivas:** un solo artefacto de backend que desplegar; la cookie viaja con `SameSite=Lax` sin configuración extra; el contrato es fácil de probar con `httptest` y de documentar en OpenAPI.
- **Negativas:** no se puede escalar una parte por separado (aceptado, ver [ADR-0015](0015-despliegue-en-un-unico-servidor.md)); el mapeo DTO ↔ dominio se escribe a mano.
- **Cómo se verifica:** tests de `adapters/http` comprueban `Content-Type` y sobre de error; la suite A/B comprueba que no se filtran campos internos.
