# Technical FAQ

## General

**Q: What tech stack does ContaPro use?**
A: Next.js 14 (frontend), NestJS 10 (backend), PostgreSQL 16 (database), Redis 7 (cache), TypeScript throughout.

**Q: Is there mobile app support?**
A: The app is a PWA (Progressive Web App) with offline support. Native apps are planned for V4+.

**Q: What about multi-language support?**
A: MVP is Spanish-only. Multi-language (English, Catalan, Basque, Galician) planned for V2.

## Architecture

**Q: Why not microservices?**
A: Modular Monolith is faster to build with a small team, provides ACID transactions for financial data, and can be evolved to microservices in V4+.

**Q: How is multi-tenancy handled?**
A: Shared PostgreSQL database with `tenant_id` column isolation. Row Level Security (RLS) provides additional isolation.

**Q: Is Event Sourcing used?**
A: Partially. Only the Audit module uses Event Sourcing for immutable logging. Other modules use standard CRUD with audit events appended.

## Security

**Q: Is the app ENS certified?**
A: Designed for ENS Nivel MEDIO from day 1. Certification process starts in V2.

**Q: How is data encrypted?**
A: AES-256 at rest (KMS), TLS 1.3 in transit, column-level encryption for sensitive fields.

**Q: Where is data stored?**
A: AWS Madrid region (eu-south-2) for production data, ensuring data sovereignty compliance.