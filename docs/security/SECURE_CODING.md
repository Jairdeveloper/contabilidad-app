# Secure Coding Guide

**See:** [SECURITY.md Section 5](../../SECURITY.md#5-seguridad-en-el-ciclo-de-vida-del-desarrollo-nist-ssdf) for complete secure coding practices.

## Key Principles

1. Validate all input (server-side, never trust client)
2. Use parameterized queries (Prisma ORM)
3. Escape all output (React auto-escaping + CSP)
4. Apply principle of least privilege
5. Never log sensitive data (PII, passwords, tokens)
6. Keep dependencies updated (Dependabot + Snyk)
7. Run SAST scans on every PR (SonarQube + ESLint security)