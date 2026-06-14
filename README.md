# ContaPro - Gestión Financiera Personal y Empresarial para España

> **Estado:** 🚧 En planificación  
> **Versión:** 1.0.0  
> **Licencia:** AGPL v3 + Comercial

---

## 📋 Resumen

ContaPro es una plataforma de **contabilidad y gestión financiera** diseñada específicamente para el mercado español. Cubre desde la contabilidad personal básica hasta la gestión fiscal avanzada para autónomos y pequeñas empresas, con **cumplimiento normativo español completo** (ENS, LOPDGDD, RGPD, modelos AEAT).

## 🎯 Objetivo

Democratizar el acceso a herramientas de contabilidad profesionales, eliminando la complejidad y los costes elevados de las soluciones tradicionales.

## ✨ Funcionalidades Clave

| Módulo | MVP | V1 | V2 | V3 |
|--------|-----|----|----|----|
| Gestión de ingresos/gastos | ✅ | ✅ | ✅ | ✅ |
| Categorías personalizadas | ✅ | ✅ | ✅ | ✅ |
| Dashboard financiero | ✅ | ✅ | ✅ | ✅ |
| Informes y exportación | ✅ | ✅ | ✅ | ✅ |
| Gestión de cuentas | ✅ | ✅ | ✅ | ✅ |
| PWA offline | ✅ | ✅ | ✅ | ✅ |
| Conciliación bancaria | ❌ | ✅ | ✅ | ✅ |
| Presupuestos | ❌ | ✅ | ✅ | ✅ |
| IVA (Modelo 303/130) | ❌ | ✅ | ✅ | ✅ |
| Gestión documental + OCR | ❌ | ✅ | ✅ | ✅ |
| Auditoría completa | ❌ | ✅ | ✅ | ✅ |
| Multiusuario | ❌ | ❌ | ✅ | ✅ |
| Impuesto Sociedades | ❌ | ❌ | ✅ | ✅ |
| API pública | ❌ | ❌ | ❌ | ✅ |
| PSD2 bancario | ❌ | ❌ | ❌ | ✅ |
| ML categorización | ❌ | ❌ | ❌ | ✅ |

## 🏗️ Stack Tecnológico

| Capa | Tecnología |
|------|-----------|
| **Frontend** | Next.js 14 (React), TypeScript, TailwindCSS |
| **Backend** | Node.js 20 LTS, NestJS, TypeScript |
| **Base de datos** | PostgreSQL 16 |
| **Cache** | Redis 7 |
| **ORM** | Prisma 5 |
| **Storage** | MinIO / S3 |
| **OCR** | Python + Tesseract |
| **Infraestructura** | Docker, AWS (Madrid), K8s (V2+) |
| **CI/CD** | GitHub Actions |

## 🏛️ Arquitectura

- **Patrón:** Monolito Modular (evolución a microservicios en V4+)
- **Estilo:** Arquitectura Hexagonal (Ports & Adapters)
- **DDD:** Domain-Driven Design con Bounded Contexts
- **CQRS:** Command Query Responsibility Segregation
- **Event Sourcing:** Parcial (solo módulo de auditoría)
- **Multi-tenant:** Shared DB con tenant_id desde MVP

## 📚 Documentación

| Documento | Descripción |
|-----------|-------------|
| [MASTER_INDEX.md](MASTER_INDEX.md) | Índice maestro de toda la documentación |
| [PRD.md](PRD.md) | Product Requirements Document |
| [MARKET_ANALYSIS.md](MARKET_ANALYSIS.md) | Análisis de mercado y competencia |
| [IMPLEMENTATION_PLAN.md](IMPLEMENTATION_PLAN.md) | Plan de implementación y arquitectura |
| [EXECUTION_PLAN.md](EXECUTION_PLAN.md) | Plan de ejecución (Epics, Features, Tasks) |
| [QUALITY_PLAN.md](QUALITY_PLAN.md) | Plan de calidad y testing |
| [SECURITY.md](SECURITY.md) | Plan de seguridad (ISO 27001, ENS, OWASP) |
| [LEGAL_COMPLIANCE.md](LEGAL_COMPLIANCE.md) | Cumplimiento legal (GDPR, LOPDGDD) |
| [PROJECT_GOVERNANCE.md](PROJECT_GOVERNANCE.md) | Gobernanza del proyecto |
| [ROADMAP.md](ROADMAP.md) | Roadmap del producto |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Guía para contribuidores |
| [CHANGELOG.md](CHANGELOG.md) | Historial de cambios |

## 🚀 Roadmap

```
MVP (Sem 12) → V1 (Sem 20) → V2 (Sem 28) → V3 (Sem 36)
   │              │             │             │
   ▼              ▼             ▼             ▼
  Core          Fiscal +      Empresas +    API + SaaS
  básico        Conciliación  Multiusuario  Multi-tenant
```

## 🛡️ Cumplimiento Normativo

- ✅ **ENS** (Esquema Nacional de Seguridad) - Nivel MEDIO
- ✅ **GDPR / RGPD** - Reglamento General de Protección de Datos
- ✅ **LOPDGDD** - Ley Orgánica de Protección de Datos
- ✅ **ISO 27001** - Sistema de Gestión de Seguridad
- ✅ **OWASP ASVS** - Application Security Verification Standard
- ⚠️ **PSD2** - Directiva de Servicios de Pago (V3)
- ⚠️ **eIDAS** - Identificación Electrónica (V3)

## 🤝 Contribuir

Por favor, lee [CONTRIBUTING.md](CONTRIBUTING.md) para conocer nuestro proceso de contribución y [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) para nuestras normas de convivencia.

## 📄 Licencia

Este proyecto está bajo licencia dual: **AGPL v3** para uso open-source y **licencia comercial** para uso SaaS. Ver [LICENSE.md](LICENSE.md) para más detalles.

## 📧 Contacto

- **Email:** hello@contapro.com
- **Seguridad:** security@contapro.com
- **Privacidad:** dpo@contapro.com

---

<p align="center">Hecho en 🇪🇸 para el mercado español</p>