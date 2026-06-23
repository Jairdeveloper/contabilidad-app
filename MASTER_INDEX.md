# MASTER INDEX - ContaPro: Gestión Financiera Personal y Empresarial para España

> **Versión:** 1.0.0  
> **Última actualización:** 14 Junio 2026  
> **Estado:** Planificación Completa

---

## 1. ESTRUCTURA DEL REPOSITORIO

```
proyect1/
├── README.md                          # Presentación del proyecto
├── CONTRIBUTING.md                    # Guía para contribuidores
├── CODE_OF_CONDUCT.md                 # Código de conducta
├── CHANGELOG.md                       # Historial de cambios
├── SECURITY.md                        # Política de seguridad (ISO 27001, OWASP, ENS)
├── LICENSE.md                         # Licencia del proyecto
├── ROADMAP.md                         # Roadmap del producto
├── MASTER_INDEX.md                    # ← ESTE DOCUMENTO
│
├── PRD.md                             # Product Requirements Document
├── MARKET_ANALYSIS.md                 # Análisis de mercado y competencia
├── IMPLEMENTATION_PLAN.md             # Plan de implementación técnica
├── EXECUTION_PLAN.md                  # Plan de ejecución (Epics, Features, Tasks)
├── QUALITY_PLAN.md                    # Plan de calidad (ISO 9001)
├── LEGAL_COMPLIANCE.md                # Cumplimiento legal (GDPR, LOPDGDD, ENS)
├── PROJECT_GOVERNANCE.md              # Gobernanza del proyecto
│
└── docs/
    ├── architecture/
    │   ├── OVERVIEW.md                # Visión general de arquitectura
    │   ├── HEXAGONAL_ARCH.md          # Arquitectura hexagonal
    │   ├── C4_MODELS.md               # Diagramas C4
    │   ├── ADR_LOG.md                 # Architecture Decision Records
    │   └── MODULE_DEPENDENCIES.md     # Diagramas de módulos y dependencias
    │
    ├── api/
    │   ├── API_SPECIFICATION.md       # Especificación de API REST/GraphQL
    │   ├── API_SECURITY.md            # Seguridad en API
    │   └── WEBHOOKS.md               # Webhooks y eventos
    │
    ├── security/
    │   ├── THREAT_MODEL.md            # Threat Modeling
    │   ├── SECURE_CODING.md           # Guía de codificación segura
    │   ├── ACCESS_CONTROL.md          # Control de acceso (RBAC/ABAC)
    │   └── INCIDENT_RESPONSE.md       # Plan de respuesta a incidentes
    │
    ├── database/
    │   ├── SCHEMA.md                  # Esquema de base de datos
    │   ├── MIGRATIONS.md              # Estrategia de migraciones
    │   ├── DATA_RETENTION.md          # Política de retención de datos
    │   └── BACKUP_RECOVERY.md         # Plan de backup y recuperación
    │
    ├── operations/
    │   ├── DEPLOYMENT.md              # Estrategia de despliegue
    │   ├── MONITORING.md              # Monitorización y alertas
    │   ├── SCALING.md                 # Estrategia de escalado
    │   └── DISASTER_RECOVERY.md       # Plan de recuperación ante desastres
    │
    ├── devops/
    │   ├── CI_CD_PIPELINE.md          # Pipeline CI/CD
    │   ├── INFRASTRUCTURE.md          # Infraestructura como código
    │   ├── CONTAINERIZATION.md        # Docker/Kubernetes
    │   └── ENVIRONMENTS.md            # Gestión de entornos
    │
    ├── runbooks/
    │   ├── ONBOARDING.md              # Onboarding de desarrolladores
    │   ├── RELEASE_PROCESS.md         # Proceso de release
    │   ├── INCIDENT_RUNBOOK.md        # Runbook de incidentes
    │   └── DATABASE_RUNBOOK.md        # Runbook de base de datos
    │
    └── troubleshooting/
        ├── COMMON_ISSUES.md           # Problemas comunes
        ├── DEBUGGING_GUIDE.md         # Guía de debugging
        └── FAQ.md                     # Preguntas frecuentes técnicas
```

---

## 2. MAPA DE DOCUMENTOS POR FASE

| Fase | Documento | Archivo | Estado |
|------|-----------|---------|--------|
| F1: Análisis del Producto | PRD | `PRD.md` | ✅ |
| F1: Análisis del Producto | Market Analysis | `MARKET_ANALYSIS.md` | ✅ |
| F1: Análisis del Producto | Gap Analysis | `PRD.md` (incluido) | ✅ |
| F2: Plan de Implementación | Implementation Plan | `IMPLEMENTATION_PLAN.md` | ✅ |
| F2: Plan de Implementación | ADR Log | `docs/architecture/ADR_LOG.md` | ✅ |
| F2: Plan de Implementación | C4 Models | `docs/architecture/C4_MODELS.md` | ✅ |
| F3: Plan de Ejecución | Execution Plan | `EXECUTION_PLAN.md` | ✅ |
| F3: Plan de Ejecución | Roadmap | `ROADMAP.md` | ✅ |
| F4: Estándares de Desarrollo | Security Plan | `SECURITY.md` | ✅ |
| F4: Estándares de Desarrollo | Secure Coding | `docs/security/SECURE_CODING.md` | ✅ |
| F4: Estándares de Desarrollo | Threat Model | `docs/security/THREAT_MODEL.md` | ✅ |
| F5: Calidad del Software | Quality Plan | `QUALITY_PLAN.md` | ✅ |
| F6: Gestión de Repositorio | README | `README.md` | ✅ |
| F6: Gestión de Repositorio | CONTRIBUTING | `CONTRIBUTING.md` | ✅ |
| F6: Gestión de Repositorio | CODE_OF_CONDUCT | `CODE_OF_CONDUCT.md` | ✅ |
| F6: Gestión de Repositorio | CHANGELOG | `CHANGELOG.md` | ✅ |
| F6: Gestión de Repositorio | LICENSE | `LICENSE.md` | ✅ |
| F7: Cumplimiento Legal | Legal Compliance | `LEGAL_COMPLIANCE.md` | ✅ |
| F8: Documentación Técnica | Docs completos | `docs/` | ✅ |
| F9: Gobernanza del Proyecto | Project Governance | `PROJECT_GOVERNANCE.md` | ✅ |

---

## 3. MATRIZ DE DECISIONES ARQUITECTÓNICAS (ADR)

| ADR# | Decisión | Estado |
|------|----------|--------|
| ADR-001 | Monolito Modular vs Microservicios | Aceptada |
| ADR-002 | Arquitectura Hexagonal + DDD + CQRS | Aceptada |
| ADR-003 | Event Sourcing parcial (solo auditoría) | Aceptada |
| ADR-004 | PostgreSQL como base de datos principal | Aceptada |
| ADR-005 | TypeScript (Node.js) para backend | Aceptada |
| ADR-006 | Next.js + React para frontend | Aceptada |
| ADR-007 | Autenticación con OAuth 2.0 + JWT | Aceptada |
| ADR-008 | Event Store para trazabilidad fiscal | Aceptada |
| ADR-009 | API pública con OpenAPI 3.1 | Aceptada |
| ADR-010 | Infraestructura SaaS multi-tenant | Aceptada |

---

## 4. CUMPLIMIENTO NORMATIVO

| Normativa | Aplica | Documento asociado |
|-----------|--------|-------------------|
| ISO 9001 (Calidad) | ✅ | `QUALITY_PLAN.md` |
| ISO 27001 (Seguridad) | ✅ | `SECURITY.md` |
| OWASP ASVS | ✅ | `SECURITY.md` / `docs/security/` |
| OWASP Top 10 | ✅ | `SECURITY.md` |
| NIST SDF | ✅ | `SECURITY.md` |
| GDPR (UE) | ✅ | `LEGAL_COMPLIANCE.md` |
| RGPD España | ✅ | `LEGAL_COMPLIANCE.md` |
| ENS (Esquema Nacional de Seguridad) | ✅ | `LEGAL_COMPLIANCE.md` |
| LOPDGDD | ✅ | `LEGAL_COMPLIANCE.md` |
| PSD2 | ⚠️ Parcial | `LEGAL_COMPLIANCE.md` |
| eIDAS | ⚠️ Parcial | `LEGAL_COMPLIANCE.md` |

---

## 5. MÉTRICAS OBJETIVO DEL PROYECTO

| Métrica | Objetivo |
|---------|----------|
| Cobertura de tests unitarios | ≥ 85% |
| Cobertura de tests de integración | ≥ 70% |
| Tiempo de respuesta API (p95) | < 200ms |
| Disponibilidad (SLA) | 99.9% |
| Tiempo máximo de inactividad/mes | < 43 min |
| Tiempo de recuperación (RTO) | < 4 horas |
| Punto de recuperación (RPO) | < 15 min |
| Tiempo de onboarding desarrollador | < 3 días |
| Vulnerabilidades críticas | 0 en producción |

---

## 6. EQUIPO RECOMENDADO

| Rol | Dedicación | Fase |
|-----|-----------|------|
| Product Manager | 100% | Todo el proyecto |
| Software Architect | 100% | F1-F4 |
| Tech Lead (Backend) | 100% | F2-F9 |
| Tech Lead (Frontend) | 100% | F2-F9 |
| Desarrolladores Backend (3) | 100% | F3-F9 |
| Desarrolladores Frontend (2) | 100% | F3-F9 |
| QA Lead | 100% | F3-F9 |
| DevOps Engineer | 100% | F4-F9 |
| Security Engineer | 50% | F4-F9 |
| Legal & Compliance | 25% | F1, F7 |
| Technical Writer | 50% | F6-F9 |
| UX/UI Designer | 100% | F2-F4 |

---

## 7. HITOS PRINCIPALES

| Hito | Fecha estimada | Entregable |
|------|---------------|------------|
| Planificación completa | Semana 0-2 | Documentación |
| MVP funcional | Semana 8-12 | App con funcionalidades core |
| V1 (Production Ready) | Semana 16-20 | Producto completo |
| V2 (SaaS Multi-tenant) | Semana 24-28 | Multi-tenant + facturación |
| V3 (Ecosistema API) | Semana 32-36 | API pública + marketplace |

---

## 8. ENLACES RÁPIDOS

- [Volver al README](README.md)
- [Documento de Requisitos del Producto](PRD.md)
- [Análisis de Mercado](MARKET_ANALYSIS.md)
- [Plan de Implementación](IMPLEMENTATION_PLAN.md)
- [Plan de Ejecución](EXECUTION_PLAN.md)
- [Plan de Calidad](QUALITY_PLAN.md)
- [Plan de Seguridad](SECURITY.md)
- [Cumplimiento Legal](LEGAL_COMPLIANCE.md)
- [Gobernanza del Proyecto](PROJECT_GOVERNANCE.md)
- [Arquitectura Hexagonal](docs/architecture/HEXAGONAL_ARCH.md)
- [Diagramas C4](docs/architecture/C4_MODELS.md)
- [ADR Log](docs/architecture/ADR_LOG.md)
- [Guía de Contribución](CONTRIBUTING.md)
- [Roadmap](ROADMAP.md)