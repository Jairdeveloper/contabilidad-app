# Threat Model

**Status:** ✅ Complete  
**See:** [SECURITY.md Section 7](../../SECURITY.md#7-threat-modeling) for the full STRIDE analysis, DFD diagram, and risk matrix.

## Summary

| Threat | Risk Level | Mitigation |
|--------|-----------|------------|
| SQL Injection | Medium | Prisma ORM, parameterized queries |
| XSS | High | CSP, React sanitization, output encoding |
| Fuga de datos | High | Encryption, RBAC, audit logging |
| DDoS | Medium | Cloudflare, auto-scaling, rate limiting |
| API Abuse | Medium | Rate limiting per key |