# Architecture Decision Record (ADR) Log

See [IMPLEMENTATION_PLAN.md Section 11](../../IMPLEMENTATION_PLAN.md#11-architecture-decision-records-adr) for the complete list of ADRs.

## ADR Index

| ADR# | Title | Decision | Status |
|------|-------|----------|--------|
| ADR-001 | Modular Monolith vs Microservices | Modular Monolith | Accepted |
| ADR-002 | Hexagonal Architecture + DDD + CQRS | Adopted | Accepted |
| ADR-003 | Event Sourcing (partial) | Audit only | Accepted |
| ADR-004 | PostgreSQL as main database | PostgreSQL 16 | Accepted |
| ADR-005 | TypeScript (Node.js/NestJS) for backend | NestJS 10 | Accepted |
| ADR-006 | Next.js + React for frontend | Next.js 14 | Accepted |
| ADR-007 | Authentication with OAuth 2.0 + JWT | JWT + Refresh tokens | Accepted |
| ADR-008 | Event Store in PostgreSQL | Same DB, immutable table | Accepted |
| ADR-009 | Public API with OpenAPI 3.1 | OpenAPI 3.1 + Swagger | Accepted |
| ADR-010 | SaaS Multi-tenant infrastructure | Shared DB + tenant_id | Accepted |