# ADR-000 — Decisiones de stack iniciales

**Fecha:** 2026-05-20
**Estado:** Aceptado (pendiente kickoff Phase 1)
**Contexto:** Adrian contrata OS Base (Phases 1-4, USD 8.000 / 11 sem). Este ADR fija las decisiones de stack que se asumen en todas las phases.

---

## Decisiones

### 1. Ubuntu LTS como SO base
**Decisión:** Ubuntu 22.04 LTS o superior.
**Por qué:** LTS = 5 años de soporte de seguridad. Base estándar para Docker. Compatibilidad con Tailscale, Coolify, pgBackRest probada.

### 2. Docker Compose sobre Kubernetes
**Decisión:** Docker Compose para todo el stack.
**Por qué:** Adrian es un solo VPS, no un cluster. Kubernetes agrega complejidad sin beneficio en este tamaño. Compose es reproducible, versionable y debuggable.

### 3. Coolify sobre Dokploy
**Decisión:** Coolify como panel de despliegue.
**Por qué:** Comunidad más grande, integración con GitHub PR-deploys, soporte multi-stack maduro. Dokploy es viable pero menos probado a Mayo 2026.

### 4. PostgreSQL 16 + pgvector sobre Qdrant
**Decisión:** Postgres con pgvector para embeddings.
**Por qué:** Cero servicios extra que mantener. Performance suficiente para <10M embeddings (Adrian no se acerca a ese número en Phase 1-2). Qdrant queda como opción Phase 3+ si retrieval crece.

### 5. Redis para colas, cache y jobs
**Decisión:** Redis 7 self-hosted.
**Por qué:** n8n lo necesita para workers (Phase 2). Cache de embeddings para evitar re-cómputo. Sin alternativa razonable.

### 6. Infisical sobre HashiCorp Vault
**Decisión:** Infisical self-hosted.
**Por qué:** UI más simple, scopes por servicio, rotación incluida. Vault enterprise es overkill y caro; Vault OSS no tiene UI buena.

### 7. Tailscale SSH sobre SSH público
**Decisión:** Acceso vía Tailscale exclusivamente. Puerto 22 cerrado al público.
**Por qué:** Reduce superficie de ataque a cero externos. ACLs por dispositivo. Free tier cubre el uso de Adrian.

### 8. pgBackRest + Restic + Backblaze B2
**Decisión:** pgBackRest para Postgres, Restic para ficheros, Backblaze B2 como storage externo.
**Por qué:** pgBackRest es el estándar Postgres (point-in-time recovery). Restic = cifrado + deduplicación. B2 = USD 5/mes vs S3 USD 23/mes para el mismo storage.

### 9. Cloudflare DNS + proxy
**Decisión:** Cloudflare como DNS y reverse proxy frontal.
**Por qué:** Free tier incluye DDoS protection, SSL auto, caché. Combinable con Coolify para certificados internos.

### 10. Anthropic Claude principal + Ollama Llama 3.1 fallback
**Decisión:** Claude API para razonamiento complejo, Ollama local para clasificación + resúmenes triviales.
**Por qué:** 30-40% de la factura Anthropic son tareas donde Llama 3.1 70B basta. Ollama en el mismo VPS = latencia menor que API call. Activación en Phase 4.

### 11. n8n self-hosted sobre Make.com
**Decisión:** n8n como orquestador (Phase 2).
**Por qué:** Make cobra por operación → costo crece con cada workflow nuevo. n8n self-hosted = 0 marginal cost. Versionado Git real. MCP oficial existe.

### 12. Grafana + Prometheus + Glitchtip + Uptime Kuma
**Decisión:** Stack de observabilidad full self-hosted (Phase 4).
**Por qué:** Grafana ve métricas (CPU, latencia). Glitchtip ve errores con stack trace (Sentry-compatible). Uptime Kuma ve uptime externo. Healthchecks.io ping crons. Cada uno cubre un eje distinto.

### 13. Aprobación humana en acciones sensibles
**Decisión:** Publicación, campañas pagadas, outreach, cambios de producción y dinero pasan SIEMPRE por revisión humana.
**Por qué:** IA equivocada en publicación = daño reputacional; en ads = dinero quemado; en outreach = baneo de cuenta. Sin excepciones.

---

## Lo que NO se decidió aquí (decisión diferida)

- **Storage multimedia externo** — S3-compatible vs volumen local con backup. Decisión en Phase 3 cuando se sepa el volumen real de assets.
- **STT vendor (AssemblyAI vs Deepgram)** — Phase 3.
- **Reverse proxy interno (Traefik vs Caddy)** — Coolify maneja esto por defecto. Reevaluar si se necesita configuración custom.
- **MCPs específicos a instalar** — n8n MCP + Playwright + Filesystem + GitHub + Postgres confirmados. Sequential-thinking + Brave/Perplexity a decidir según uso real.
