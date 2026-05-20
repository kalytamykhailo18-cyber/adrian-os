# Architecture — adrian-os

## Visión general

Sistema en 9 capas, deployment en un VPS Ubuntu LTS, accesible privadamente vía Tailscale. Construido en 4 phases (OS Base) — capacidad para extender a L2 Revenue Library + L3 Per-client Replication más adelante si Adrian decide entrar al modo agencia.

## Las 9 capas

| Capa | Componentes | Función |
|---|---|---|
| 1. Acceso y seguridad | Tailscale SSH, ufw firewall, 2FA, Infisical | Acceso privado, secretos rotables |
| 2. Infra y despliegue | Ubuntu LTS, Docker Compose, Coolify | Servicios reproducibles, mantenibles |
| 3. Datos | PostgreSQL 16 + pgvector + Redis | Persistencia, embeddings, colas |
| 4. Automatización | n8n + workflows + schedules (Phase 2) | Orquestación central |
| 5. IA / Agentes | Claude Code + Skills + Subagents + MCPs + Ollama fallback | Razonamiento + dev + fallback barato |
| 6. Aplicaciones | Command Center + Knowledge OS + WhatsApp Assistant (Phase 4) | Uso diario por Adrian |
| 7. Integraciones | Meta Ads, YouTube, TikTok, Gemini, Twelve Labs (Phase 3) | Fuentes externas + inteligencia |
| 8. Observabilidad | Grafana + Prometheus + Uptime Kuma + Glitchtip (Phase 4) | Salud, errores con stack, costos |
| 9. Backups | pgBackRest + Restic + Backblaze B2 | Recuperación con restore probado |

## Diagrama lógico — flujo de datos

```mermaid
flowchart LR
    INPUT["Entrada<br/>voz, notas, URLs, APIs"] --> N8N[n8n Ingesta]
    N8N --> NORM[Normalización]
    NORM --> STORE[(Postgres + pgvector)]
    STORE --> AGENT["Agentes Claude<br/>Skills + MCPs"]
    AGENT --> DECISION{Acción o propuesta}
    DECISION -->|Trivial| AUTO[Acción automática]
    DECISION -->|Sensible| HUMAN[Aprobación humana]
    AUTO --> DASH[Dashboards]
    HUMAN --> DASH
    DASH --> METRICS[Métricas + Aprendizaje]
    METRICS --> STORE
```

## Topología de servicios (Phase 1)

```mermaid
flowchart TB
    subgraph VPS["VPS Ubuntu LTS"]
        subgraph DOCKER["Docker Compose"]
            PG[("PostgreSQL 16<br/>+ pgvector")]
            RD[("Redis 7")]
            IF["Infisical<br/>secrets"]
        end
        COOLIFY["Coolify Panel"]
        TS["Tailscale SSH"]
        UFW["ufw firewall"]
    end
    ADRIAN["Adrian"] -->|Tailscale| TS
    TS --> COOLIFY
    COOLIFY -.gestiona.-> DOCKER
    UFW -.permite solo<br/>Tailscale + HTTPS.-> TS
    IF -.lee.-> PG
    IF -.cache.-> RD
```

## Criterios de aceptación por Phase

### Phase 1
- VPS accesible vía Tailscale (SSH público cerrado)
- Docker Compose levanta el stack sin error
- Coolify operativo y accesible vía Tailscale
- Claude Code remoto responde
- RAG ingiere un PDF y lo recupera con búsqueda semántica
- Backup nocturno + 1 restore exitoso documentado
- Infisical guardando primeros secretos
- Command Center muestra estado básico del sistema

### Phase 2
- n8n corriendo 5 workflows core sin error
- WF-01 (Idea Inbox), WF-02 (Document Ingestion), WF-03 (Video Analysis), WF-04 (Ad Swipe), WF-05 (Offer Builder) operativos
- Skills custom respondiendo en test (offer-architect, niche-analyzer, funnel-map, content-idea-generator)
- Subagents Architect/Offer/Funnel/Content respondiendo

### Phase 3
- 1 video real analizado con hook extraído
- 1 ad real desglosado con claim + ángulo + CTA
- 1 brief creativo generado
- Integración Meta Ad Library activa
- 1 avatar HeyGen entregado con voz ElevenLabs

### Phase 4
- WhatsApp Assistant respondiendo con base en RAG
- Error simulado capturado por Glitchtip con stack
- Cost tracking dispara alerta de prueba
- Ollama responde clasificación local
- Backup automático validado mensualmente
- Documentación + video handover entregados
- Adrian opera el sistema 1 semana sin Ustym

## Seguridad — principios

- **Acceso:** Tailscale + SSH key, no password
- **Secretos:** Infisical con scopes por servicio, rotación trimestral
- **MCPs:** mínimo privilegio, scope por carpeta
- **APIs externas:** tokens con scope mínimo
- **Acciones sensibles:** aprobación humana obligatoria
- **Logs:** cada acción importante registrada
- **Backup:** restore mensual probado en staging
