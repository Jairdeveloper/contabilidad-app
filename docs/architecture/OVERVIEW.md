# Architecture Overview

> **Ver:** 1.0.0 | **Última actualización:** 14 Junio 2026

---

## Core Architecture Decisions

See the [IMPLEMENTATION_PLAN.md](../../IMPLEMENTATION_PLAN.md) for complete architecture documentation including:

| Document | Location |
|----------|----------|
| Hexagonal Architecture | [IMPLEMENTATION_PLAN.md Section 2](../../IMPLEMENTATION_PLAN.md#2-arquitectura-hexagonal-porta-y-adaptadores) |
| C4 Models (Context, Container, Component) | [IMPLEMENTATION_PLAN.md Section 6](../../IMPLEMENTATION_PLAN.md#6-diagramas-de-arquitectura) |
| ADR Log | [IMPLEMENTATION_PLAN.md Section 11](../../IMPLEMENTATION_PLAN.md#11-architecture-decision-records-adr) |
| Module Dependencies | [IMPLEMENTATION_PLAN.md Section 12](../../IMPLEMENTATION_PLAN.md#12-matriz-de-dependencias-entre-módulos) |
| Database Schema (ERD) | [IMPLEMENTATION_PLAN.md Section 7.2](../../IMPLEMENTATION_PLAN.md#72-esquema-de-base-de-datos-diagrama-er) |
| Deployment Architecture | [IMPLEMENTATION_PLAN.md Section 10](../../IMPLEMENTATION_PLAN.md#10-arquitectura-de-despliegue) |

## Summary

- **Pattern:** Modular Monolith (Hexagonal + DDD + CQRS)
- **Backend:** NestJS 10, TypeScript, Node.js 20 LTS
- **Frontend:** Next.js 14, React, TypeScript, PWA
- **Database:** PostgreSQL 16 (single DB, shared tenant schema)
- **Cache/Queue:** Redis 7
- **Storage:** MinIO / S3-compatible
- **Auth:** OAuth 2.0 + JWT (Access + Refresh tokens)
- **Event Sourcing:** Partial (Audit module only)
- **Multi-tenant:** Shared DB with tenant_id (evolves to schema-per-tenant in V2+)