# adrian-os

AI Operating System Premium en VPS — sistema privado, modular y autodocumentado para uso personal + base replicable a futuro.

**Cliente:** Adrian
**Freelancer:** Ustym
**Estado:** Kickoff — pre-Phase 1
**Fecha:** 2026-05-20

---

## Qué es esto

Repo raíz del proyecto AI OS. Contiene infraestructura, automatizaciones, agentes Claude, conocimiento, dashboards y documentación operativa.

No es un chatbot. Es un Operating System privado que centraliza productividad, conocimiento, automatización, inteligencia competitiva, producción de contenido y operación.

## Arquitectura por fases (OS Base, contratado)

| Phase | Tiempo | Pago | Entrega |
|---|---|---|---|
| 1. Core VPS + Knowledge OS | 3 sem | USD 2.200 | VPS hardened, Postgres+pgvector, Redis, Infisical, Coolify, RAG, Command Center |
| 2. Automation Layer | 3 sem | USD 2.000 | n8n + 5 workflows core, skills custom, subagents |
| 3. Content & Ads Intelligence | 3 sem | USD 2.200 | Video analysis, ad library, brief generator, HeyGen + ElevenLabs |
| 4. WhatsApp + Observability + Handover | 2 sem | USD 1.600 | WA Assistant (M11), Glitchtip, cost tracking, Ollama fallback, video handover |

**Total:** USD 8.000 / 11 semanas. Pago por milestone.

L2 Revenue Library + L3 Per-client Replication quedan disponibles si más adelante se entra a modo agencia. No están contratados.

## Estructura del repo

```
adrian-os/
├── docker-compose.yml          # Phase 1 stack
├── .env.example                # variables de entorno (no commitear .env real)
├── docs/
│   ├── architecture.md         # 9 capas + topología de servicios
│   ├── adrs/                   # Architecture Decision Records
│   │   └── ADR-000-stack-decisions.md
│   └── sops/                   # Standard Operating Procedures
│       └── SOP-001-vps-hardening.md
└── README.md                   # este archivo
```

A medida que avancen las phases, se agregan:
- `services/` — código de servicios custom (API, workers, dashboard)
- `n8n-workflows/` — exports JSON de workflows n8n
- `skills/` — Claude skills custom versionadas
- `agents/` — definiciones de subagents
- `tests/` — suites de QA

## Stack resumen

- **OS:** Ubuntu LTS
- **Contenedores:** Docker + Docker Compose, orquestados por Coolify
- **Datos:** PostgreSQL 16 + pgvector + Redis
- **Secretos:** Infisical self-hosted
- **Acceso:** Tailscale SSH (cero SSH público)
- **IA:** Anthropic Claude (principal) + Ollama Llama 3.1 (fallback local, Phase 4)
- **Automatización:** n8n self-hosted (Phase 2)
- **Observabilidad:** Grafana + Prometheus + Uptime Kuma + Glitchtip (Phase 4)
- **Backups:** pgBackRest + Restic → Backblaze B2

Ver `docs/adrs/ADR-000-stack-decisions.md` para el porqué de cada elección.

## Cómo arrancar Phase 1

1. Provisionar VPS (DigitalOcean 8 vCPU / 32GB / 200GB NVMe)
2. Ejecutar `docs/sops/SOP-001-vps-hardening.md` — endurecimiento + Tailscale
3. Instalar Coolify (paso aparte, ver Coolify docs)
4. `cp .env.example .env` y completar variables
5. `docker compose up -d` — levanta el stack base
6. Cargar primeros secretos en Infisical
7. Validar criterios de aceptación Phase 1 (ver `docs/architecture.md`)

## Out of scope (este repo)

- GHL configuración (specialist en paralelo)
- L2 Revenue Systems Library + L3 Per-client Replication (no contratados)
- SaaS multi-tenant comercial
- Publicación automática sin aprobación humana

## Contacto

Workana — kickoff Phase 1 al recibir credenciales VPS + DNS + Anthropic API key + base de conocimiento.
