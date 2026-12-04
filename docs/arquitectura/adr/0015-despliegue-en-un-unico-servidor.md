# ADR-0015 · Despliegue en un único servidor con Docker Compose y Caddy

- **Estado:** Propuesta (todavía no hay despliegue real)
- **Fecha:** 2026-11-29
- **Relacionado:** [README §2.4](../../../README.md#24-infraestructura-y-despliegue), [ADR-0002](0002-spa-y-api-rest-en-el-mismo-origen.md), [ADR-0014](0014-todo-en-docker-con-makefile.md)

## Contexto

Es un TFM con pocos usuarios. El despliegue debe mantener las garantías de seguridad (HTTPS, mismo origen, imágenes no públicas) con el mínimo de piezas y coste.

## Decisión

- **Una VPS pequeña** (2 vCPU, 4 GB) con Docker Compose.
- **Caddy** como único punto de entrada: TLS automático con Let's Encrypt, sirve la SPA compilada y redirige `/api/*` al backend por la red interna.
- **Backend** en imagen `distroless` (build multi-stage), sin puertos al exterior. **MySQL** y el **volumen de imágenes** sin puertos expuestos.
- **Secretos** en `.env` del servidor (permisos `600`), fuera del repositorio.
- **Entrega continua:** al etiquetar `v*`, GitHub Actions publica las imágenes en GHCR y hace `docker compose pull && up -d` por SSH. Migraciones al arrancar; vuelta atrás desplegando la etiqueta anterior.
- **Copias:** `mysqldump` diario y copia del volumen de imágenes a almacenamiento externo cifrado, 7 días de retención.

## Alternativas consideradas

- **PaaS** (Fly.io, Render): menos operación, pero volúmenes persistentes más limitados y otro proveedor que recibe las imágenes.
- **Kubernetes o servicios gestionados** (RDS, S3, CloudFront): desproporcionado en coste y complejidad.
- **Nginx**: equivalente, pero sin TLS automático.

## Consecuencias

- **Positivas:** barato y simple; mismo `compose` que en desarrollo; mismo origen sin CORS.
- **Negativas:** punto único de fallo y sin escalado horizontal (fuera de alcance); las copias de seguridad son responsabilidad propia.
- **Cómo se verifica:** comprobación tras desplegar (`GET /api/v1/me` → `401`).
