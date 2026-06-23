# EXECUTION PLAN - EPICS, FEATURES, TASKS Y CRONOGRAMA

> **Proyecto:** ContaPro - Gestión Financiera Personal y Empresarial para España  
> **Versión:** 1.0.0  
> **Fecha:** 14 Junio 2026  
> **Autor:** Technical Lead  
> **Estado:** Aprobado

---

## 1. ESTRUCTURA DE DESCOMPOSICIÓN DEL TRABAJO (WBS)

```
CONTA PRO
│
├── EPIC 1: FUNDACIÓN DEL PROYECTO (Sem 0-2)
│   ├── Feature 1.1: Setup del Repositorio
│   ├── Feature 1.2: Setup de Infraestructura Base
│   ├── Feature 1.3: CI/CD Pipeline
│   └── Feature 1.4: Base de Datos y Migraciones
│
├── EPIC 2: MVP (Sem 2-12)
│   ├── Feature 2.1: Autenticación y Usuarios
│   ├── Feature 2.2: Gestión de Cuentas
│   ├── Feature 2.3: Gestión de Categorías
│   ├── Feature 2.4: Gestión de Transacciones (Ingresos/Gastos)
│   ├── Feature 2.5: Dashboard Básico
│   ├── Feature 2.6: Informes Básicos y Exportación
│   └── Feature 2.7: PWA y Modo Offline
│
├── EPIC 3: V1 - PRODUCTO COMPLETO (Sem 12-20)
│   ├── Feature 3.1: Conciliación Bancaria
│   ├── Feature 3.2: Gestión de Presupuestos
│   ├── Feature 3.3: Módulo de IVA (Modelo 303)
│   ├── Feature 3.4: Gestión Documental y OCR
│   ├── Feature 3.5: Exportación Avanzada
│   └── Feature 3.6: Módulo de Auditoría
│
├── EPIC 4: V2 - EMPRESAS Y FISCALIDAD (Sem 20-28)
│   ├── Feature 4.1: Multiusuario y Roles
│   ├── Feature 4.2: Impuesto de Sociedades (Modelo 200)
│   ├── Feature 4.3: Informes Financieros Avanzados
│   ├── Feature 4.4: Libros Contables (Diario, Inventarios)
│   └── Feature 4.5: Seguridad y Cumplimiento ENS
│
├── EPIC 5: V3 - ECOSISTEMA SAAS (Sem 28-36)
│   ├── Feature 5.1: API Pública
│   ├── Feature 5.2: Multi-tenant SaaS
│   ├── Feature 5.3: Webhooks
│   ├── Feature 5.4: PSD2 Integración Bancaria
│   ├── Feature 5.5: ML Categorización Automática
│   └── Feature 5.6: Dashboard Avanzado
│
└── EPIC 6: OPERACIONES Y MANTENIMIENTO (Continuo)
    ├── Feature 6.1: Monitorización y Alertas
    ├── Feature 6.2: Seguridad Continua
    ├── Feature 6.3: Backup y DR
    └── Feature 6.4: Documentación y Runbooks
```

---

## 2. EPIC 1: FUNDACIÓN DEL PROYECTO (Semanas 0-2)

**Prioridad:** 🔴 Crítica  
**Dependencias:** Ninguna  
**Riesgo:** Bajo  
**Esfuerzo:** 80 horas-hombre

### Feature 1.1: Setup del Repositorio (8h)

| # | Tarea | Subtareas | Esfuerzo | Asignado |
|---|-------|-----------|----------|----------|
| 1.1.1 | Crear repositorio Git | - init repo, .gitignore, .editorconfig | 1h | Tech Lead |
| 1.1.2 | Configurar Git Flow | - branches: main, develop, feature/*, release/*, hotfix/* | 1h | Tech Lead |
| 1.1.3 | Configurar Conventional Commits | - commitlint, husky, lint-staged | 2h | Backend Dev |
| 1.1.4 | Crear estructura de carpetas | - backend (NestJS), frontend (Next.js), docs | 2h | Tech Lead |
| 1.1.5 | Configurar ESLint + Prettier | - reglas compartidas frontend/backend | 2h | Backend Dev |

### Feature 1.2: Setup de Infraestructura Base (32h)

| # | Tarea | Subtareas | Esfuerzo | Asignado |
|---|-------|-----------|----------|----------|
| 1.2.1 | Crear docker-compose.yml | - PostgreSQL, Redis, MinIO, Nginx | 4h | DevOps |
| 1.2.2 | Configurar Dockerfiles | - multi-stage builds para backend y frontend | 4h | DevOps |
| 1.2.3 | Configurar Nginx reverse proxy | - SSL/TLS, rate limiting, static files | 4h | DevOps |
| 1.2.4 | Configurar AWS account | - IAM, S3 buckets, VPC, Security Groups | 8h | DevOps |
| 1.2.5 | Configurar dominios y DNS | - Cloudflare, SSL certificates | 4h | DevOps |
| 1.2.6 | Configurar email service | - AWS SES, templates, DKIM | 4h | DevOps |
| 1.2.7 | Configurar object storage | - MinIO local, S3 para prod | 4h | DevOps |

### Feature 1.3: CI/CD Pipeline (24h)

| # | Tarea | Subtareas | Esfuerzo | Asignado |
|---|-------|-----------|----------|----------|
| 1.3.1 | Configurar GitHub Actions | - CI workflow: lint, test, build | 4h | DevOps |
| 1.3.2 | Configurar CD pipeline | - Deploy to staging, Deploy to production | 8h | DevOps |
| 1.3.3 | Configurar Docker registry | - GitHub Container Registry / ECR | 4h | DevOps |
| 1.3.4 | Configurar SonarQube | - Code quality gates, security scanning | 4h | DevOps |
| 1.3.5 | Configurar Snyk / Dependabot | - Vulnerability scanning en CI | 4h | DevOps |

### Feature 1.4: Base de Datos y Migraciones (16h)

| # | Tarea | Subtareas | Esfuerzo | Asignado |
|---|-------|-----------|----------|----------|
| 1.4.1 | Instalar y configurar Prisma | - Schema, migrations, seed data | 4h | Backend Dev |
| 1.4.2 | Crear esquema base | - Users, Tenants, AuditEvents | 4h | Tech Lead |
| 1.4.3 | Definir índices y constraints | - tenant_id, created_at, unique constraints | 4h | Tech Lead |
| 1.4.4 | Configurar Row Level Security | - RLS policies por tenant | 4h | Backend Dev |

---

## 3. EPIC 2: MVP (Semanas 2-12)

**Prioridad:** 🔴 Crítica  
**Dependencias:** Epic 1  
**Riesgo:** Medio  
**Esfuerzo:** 480 horas-hombre

### Feature 2.1: Autenticación y Usuarios (48h)

| # | Tarea | Subtareas | Esfuerzo | Prioridad |
|---|-------|-----------|----------|-----------|
| 2.1.1 | Backend: Setup NestJS con módulo Users | - Entity, Repository, Controller, Service | 8h | P0 |
| 2.1.2 | Backend: Registro de usuarios | - Validación, bcrypt hashing, email verification | 8h | P0 |
| 2.1.3 | Backend: Login y JWT | - Access + Refresh tokens, Redis session store | 8h | P0 |
| 2.1.4 | Backend: Recuperación de contraseña | - Email token, reset flow | 4h | P0 |
| 2.1.5 | Backend: Rate limiting | - Login attempts, IP-based | 4h | P0 |
| 2.1.6 | Frontend: Página de registro | - Formulario, validación, feedback | 4h | P0 |
| 2.1.7 | Frontend: Página de login | - Formulario, remember me, error handling | 4h | P0 |
| 2.1.8 | Frontend: Perfil de usuario | - Editar perfil, cambiar contraseña | 4h | P1 |
| 2.1.9 | Frontend: Auth guard/layout | - Protected routes, redirect if not logged in | 4h | P0 |

**Criterios de Aceptación:**
- Usuario puede registrarse con email+contraseña
- Usuario recibe email de verificación
- Usuario puede iniciar sesión
- Sesión se mantiene con refresh token (7 días)
- Usuario puede cerrar sesión
- Rate limiting bloquea después de 5 intentos fallidos

### Feature 2.2: Gestión de Cuentas (32h)

| # | Tarea | Subtareas | Esfuerzo | Prioridad |
|---|-------|-----------|----------|-----------|
| 2.2.1 | Backend: Domain entity Account | - Value Objects: AccountId, IBAN, Balance | 4h | P0 |
| 2.2.2 | Backend: Create Account command | - Validación, persistencia | 4h | P0 |
| 2.2.3 | Backend: List/Get Account queries | - Paginated list, get by id | 4h | P0 |
| 2.2.4 | Backend: Update/Delete Account | - Soft delete, balance adjustment | 4h | P1 |
| 2.2.5 | Backend: Account balance calculation | - Con transacciones, saldo actual | 4h | P0 |
| 2.2.6 | Frontend: Account list page | - Tarjetas de cuentas, saldos | 4h | P0 |
| 2.2.7 | Frontend: Create/Edit account form | - Tipo, nombre, IBAN, saldo inicial | 4h | P0 |
| 2.2.8 | Frontend: Account detail view | - Movimientos, saldo, info | 4h | P1 |

### Feature 2.3: Gestión de Categorías (24h)

| # | Tarea | Subtareas | Esfuerzo | Prioridad |
|---|-------|-----------|----------|-----------|
| 2.3.1 | Backend: Domain entity Category | - con jerarquía (parent_id) | 4h | P0 |
| 2.3.2 | Backend: Seed categorías sistema | - 20+ categorías predefinidas | 4h | P0 |
| 2.3.3 | Backend: CRUD Categorías | - Create, Read, Update, Delete | 8h | P0 |
| 2.3.4 | Frontend: Category management | - Árbol, colores, iconos | 4h | P0 |
| 2.3.5 | Frontend: Category selector component | - Dropdown jerárquico con búsqueda | 4h | P0 |

### Feature 2.4: Gestión de Transacciones (120h)

| # | Tarea | Subtareas | Esfuerzo | Prioridad |
|---|-------|-----------|----------|-----------|
| 2.4.1 | Backend: Domain entity Transaction | - Value Objects: Amount, TransactionType | 8h | P0 |
| 2.4.2 | Backend: Create Transaction command | - Validación reglas de negocio, categorización | 8h | P0 |
| 2.4.3 | Backend: List Transactions query | - Filtros: fecha, categoría, cuenta, tipo | 8h | P0 |
| 2.4.4 | Backend: Update/Delete Transaction | - Soft delete, historial de cambios | 8h | P1 |
| 2.4.5 | Backend: Transaction split | - División en múltiples categorías | 8h | P1 |
| 2.4.6 | Backend: Recurring transactions | - CRUD, scheduler, generación automática | 12h | P1 |
| 2.4.7 | Backend: Deducible flag | - Marcado, porcentaje, informe | 4h | P1 |
| 2.4.8 | Frontend: Transaction list | - Tabla con filtros, búsqueda, paginación | 8h | P0 |
| 2.4.9 | Frontend: Create transaction form | - Ingreso/gasto, categoría, cuenta, descripción | 8h | P0 |
| 2.4.10 | Frontend: Edit/Delete transaction | - Modal de edición, confirmación de borrado | 8h | P1 |
| 2.4.11 | Frontend: Transaction split UI | - Interfaz de split visual | 8h | P2 |
| 2.4.12 | Frontend: Recurring transactions UI | - Lista, crear, editar, activar/desactivar | 8h | P1 |
| 2.4.13 | Frontend: Quick-add transaction | - Input rápido desde dashboard | 8h | P0 |

### Feature 2.5: Dashboard Básico (56h)

| # | Tarea | Subtareas | Esfuerzo | Prioridad |
|---|-------|-----------|----------|-----------|
| 2.5.1 | Backend: Dashboard aggregation queries | - SQL queries optimizadas, vistas materializadas | 8h | P0 |
| 2.5.2 | Backend: Dashboard read model | - Cache en Redis, refresh por eventos | 8h | P0 |
| 2.5.3 | Frontend: Dashboard layout | - Grid responsive de widgets | 8h | P0 |
| 2.5.4 | Frontend: Income vs Expense chart | - Chart.js / Recharts, últimos 6 meses | 8h | P0 |
| 2.5.5 | Frontend: Spending by category chart | - Gráfico de tarta/donut | 8h | P0 |
| 2.5.6 | Frontend: Account balances widget | - Tarjetas de resumen por cuenta | 4h | P0 |
| 2.5.7 | Frontend: Recent transactions widget | - Últimos 10 movimientos | 4h | P0 |
| 2.5.8 | Frontend: Quick stats header | - Ingresos/gastos del mes, balance total | 4h | P0 |
| 2.5.9 | Frontend: Date range selector | - Selector de período para todo el dashboard | 4h | P0 |

### Feature 2.6: Informes Básicos y Exportación (40h)

| # | Tarea | Subtareas | Esfuerzo | Prioridad |
|---|-------|-----------|----------|-----------|
| 2.6.1 | Backend: Report generation service | - Agregación de datos, formato | 8h | P0 |
| 2.6.2 | Backend: Income/Expense report | - Por período, por categoría | 8h | P0 |
| 2.6.3 | Backend: Export to CSV | - Generación de CSV con encoding UTF-8 BOM | 4h | P0 |
| 2.6.4 | Backend: Export to PDF | - Generación de PDF con Puppeteer/PDFKit | 8h | P1 |
| 2.6.5 | Frontend: Report list page | - Selección de tipo de informe, parámetros | 4h | P0 |
| 2.6.6 | Frontend: Report view/download | - Vista previa, botón descarga | 4h | P0 |
| 2.6.7 | Frontend: PDF preview | - Visualización inline del PDF | 4h | P1 |

### Feature 2.7: PWA y Modo Offline (32h)

| # | Tarea | Subtareas | Esfuerzo | Prioridad |
|---|-------|-----------|----------|-----------|
| 2.7.1 | Next.js PWA configuration | - next-pwa, manifest.json, service worker | 8h | P0 |
| 2.7.2 | Service Worker setup | - Cache strategies, offline fallback | 8h | P0 |
| 2.7.3 | IndexedDB for offline data | - Almacenamiento local de transacciones | 8h | P1 |
| 2.7.4 | Sync service | - Queue de operaciones offline, sync on reconnect | 4h | P1 |
| 2.7.5 | Offline indicator UI | - Banner de "modo offline", cambios pendientes | 4h | P1 |

---

## 4. EPIC 3: V1 - PRODUCTO COMPLETO (Semanas 12-20)

**Prioridad:** 🟡 Alta  
**Dependencias:** Epic 2  
**Riesgo:** Medio  
**Esfuerzo:** 360 horas-hombre

### Feature 3.1: Conciliación Bancaria (80h)

| # | Tarea | Subtareas | Esfuerzo | Prioridad |
|---|-------|-----------|----------|-----------|
| 3.1.1 | Backend: Import CSV parser | - CSV, OFX, QIF format support | 12h | P1 |
| 3.1.2 | Backend: Bank transaction entity | - Almacenamiento de transacciones importadas | 8h | P1 |
| 3.1.3 | Backend: Auto-matching engine | - Reglas: importe, fecha, descripción, confianza | 16h | P1 |
| 3.1.4 | Backend: Manual reconciliation | - Match/Unmatch operations | 8h | P1 |
| 3.1.5 | Backend: Reconciliation rules CRUD | - Reglas configurables por usuario | 8h | P2 |
| 3.1.6 | Frontend: Upload CSV interface | - Drag & drop, preview, mapping campos | 8h | P1 |
| 3.1.7 | Frontend: Reconciliation view | - Two-column layout, auto-suggestions | 12h | P1 |
| 3.1.8 | Frontend: Reconciliation rules UI | - Crear/editar reglas | 8h | P2 |

### Feature 3.2: Gestión de Presupuestos (40h)

| # | Tarea | Subtareas | Esfuerzo | Prioridad |
|---|-------|-----------|----------|-----------|
| 3.2.1 | Backend: Budget entity | - Límites, períodos, categorías | 8h | P1 |
| 3.2.2 | Backend: CRUD presupuestos | - Create, Read, Update, Delete | 8h | P1 |
| 3.2.3 | Backend: Budget check on transaction | - Al actualizar transacción, recalcular | 8h | P1 |
| 3.2.4 | Backend: Budget alerts | - 80%, 100%, 120% thresholds | 8h | P2 |
| 3.2.5 | Frontend: Budget list | - Progreso, porcentaje, barra de progreso | 4h | P1 |
| 3.2.6 | Frontend: Budget form | - Crear/editar, selección de categoría y período | 4h | P1 |

### Feature 3.3: Módulo de IVA - Modelo 303 (80h)

| # | Tarea | Subtareas | Esfuerzo | Prioridad |
|---|-------|-----------|----------|-----------|
| 3.3.1 | Backend: VAT calculation engine | - IVA soportado, repercutido, tipos impositivos | 16h | P1 |
| 3.3.2 | Backend: VAT period management | - Trimestres, ejercicios fiscales | 4h | P1 |
| 3.3.3 | Backend: Model 303 generation | - Campos AEAT, cálculos base | 16h | P1 |
| 3.3.4 | Backend: Model 130 generation | - Pago fraccionado IRPF | 12h | P2 |
| 3.3.5 | Backend: PDF generation for tax forms | - Formato oficial AEAT-compatible | 8h | P1 |
| 3.3.6 | Backend: Tax regimes support | - General, simplificado, recargo equivalencia | 8h | P2 |
| 3.3.7 | Frontend: Tax dashboard | - Resumen IVA período, estados | 8h | P1 |
| 3.3.8 | Frontend: Model 303 view/export | - Datos precargados, exportar PDF | 8h | P1 |

### Feature 3.4: Gestión Documental y OCR (80h)

| # | Tarea | Subtareas | Esfuerzo | Prioridad |
|---|-------|-----------|----------|-----------|
| 3.4.1 | Backend: Document entity | - Upload, store in MinIO, metadata | 8h | P1 |
| 3.4.2 | Backend: Document upload service | - Multipart, validación tamaño/tipo | 4h | P1 |
| 3.4.3 | Backend: Document link to transaction | - Asociar facturas a transacciones | 4h | P1 |
| 3.4.4 | Backend: OCR service (Python) | - Tesseract, extracción de campos | 12h | P2 |
| 3.4.5 | Backend: OCR queue processing | - Bull queue, async processing | 4h | P2 |
| 3.4.6 | Backend: Document search | - Full text search con trigrams | 8h | P1 |
| 3.4.7 | Frontend: Document upload UI | - Drag & drop, progress, preview | 8h | P1 |
| 3.4.8 | Frontend: Document list | - Grid/list view, filtros, búsqueda | 4h | P1 |
| 3.4.9 | Frontend: Document detail | - Viewer PDF, OCR data preview, link to transaction | 8h | P2 |

### Feature 3.5: Exportación Avanzada (32h)

| # | Tarea | Subtareas | Esfuerzo | Prioridad |
|---|-------|-----------|----------|-----------|
| 3.5.1 | Backend: Excel export | - OpenXML, múltiples hojas, formato | 8h | P2 |
| 3.5.2 | Backend: Custom report builder | - Selección de campos, filtros, orden | 8h | P2 |
| 3.5.3 | Backend: Batch export | - Exportación masiva de documentos | 4h | P2 |
| 3.5.4 | Frontend: Export options UI | - Formato, rango, filtros | 4h | P2 |
| 3.5.5 | Frontend: Scheduled exports | - Exportaciones automáticas periódicas | 8h | P3 |

### Feature 3.6: Módulo de Auditoría (48h)

| # | Tarea | Subtareas | Esfuerzo | Prioridad |
|---|-------|-----------|----------|-----------|
| 3.6.1 | Backend: Audit Event Store schema | - Tabla inmutable con constraints | 4h | P1 |
| 3.6.2 | Backend: Event publishing middleware | - Decorador/interceptor NestJS para eventos | 8h | P1 |
| 3.6.3 | Backend: Audit query service | - Filtros: fecha, usuario, acción, agregado | 8h | P1 |
| 3.6.4 | Backend: Immutable constraint enforcement | - Trigger/rule para evitar UPDATE/DELETE | 4h | P1 |
| 3.6.5 | Backend: Export audit log | - CSV de auditoría | 4h | P2 |
| 3.6.6 | Frontend: Audit log viewer | - Tabla, filtros, detalle del evento | 12h | P1 |
| 3.6.7 | Frontend: Audit export | - Descarga del log filtrado | 4h | P2 |

---

## 5. EPIC 4: V2 - EMPRESAS Y FISCALIDAD (Semanas 20-28)

**Prioridad:** 🟢 Media  
**Dependencias:** Epic 3  
**Riesgo:** Medio  
**Esfuerzo:** 320 horas-hombre

### Feature 4.1: Multiusuario y Roles (64h)

| # | Tarea | Subtareas | Esfuerzo | Prioridad |
|---|-------|-----------|----------|-----------|
| 4.1.1 | Backend: Tenant isolation refactor | - tenant_id en todas las queries | 8h | P2 |
| 4.1.2 | Backend: Invitation system | - Email invite, accept flow | 8h | P2 |
| 4.1.3 | Backend: RBAC implementation | - Policies, guards, decorators | 12h | P2 |
| 4.1.4 | Backend: Permission management | - CRUD permisos, asignación a roles | 8h | P2 |
| 4.1.5 | Frontend: User management UI | - Invitar, listar, cambiar roles | 8h | P2 |
| 4.1.6 | Frontend: Permission-based UI | - Show/hide components según rol | 8h | P2 |
| 4.1.7 | Frontend: Account sharing UI | - Compartir cuenta con permisos | 12h | P2 |

### Feature 4.2: Impuesto de Sociedades (64h)

| # | Tarea | Subtareas | Esfuerzo | Prioridad |
|---|-------|-----------|----------|-----------|
| 4.2.1 | Backend: Modelo 200 engine | - Cálculo base imponible, deducciones | 16h | P2 |
| 4.2.2 | Backend: Amortization module | - Tablas de amortización, métodos | 12h | P2 |
| 4.2.3 | Backend: Provisions and adjustments | - Periodicaciones, correcciones | 8h | P2 |
| 4.2.4 | Backend: Tax credit management | - Deducciones fiscales | 8h | P2 |
| 4.2.5 | Frontend: Corporate tax dashboard | - Resumen anual, datos precargados | 8h | P2 |
| 4.2.6 | Frontend: Modelo 200 export | - PDF compatible AEAT | 12h | P2 |

### Feature 4.3: Informes Financieros Avanzados (64h)

| # | Tarea | Subtareas | Esfuerzo | Prioridad |
|---|-------|-----------|----------|-----------|
| 4.3.1 | Backend: Balance sheet calculation | - Activo, Pasivo, Patrimonio Neto | 12h | P2 |
| 4.3.2 | Backend: P&L statement | - Pérdidas y Ganancias por naturaleza | 12h | P2 |
| 4.3.3 | Backend: Cash flow statement | - Método directo/indirecto | 12h | P2 |
| 4.3.4 | Backend: Financial ratios | - Liquidez, solvencia, rentabilidad | 8h | P2 |
| 4.3.5 | Backend: Inter-period comparison | - Comparativa vs año anterior | 4h | P2 |
| 4.3.6 | Frontend: Financial reports view | - Tablas, gráficos, exportación | 16h | P2 |

### Feature 4.4: Libros Contables (48h)

| # | Tarea | Subtareas | Esfuerzo | Prioridad |
|---|-------|-----------|----------|-----------|
| 4.4.1 | Backend: Libro diario | - Registro cronológico de asientos | 8h | P2 |
| 4.4.2 | Backend: Libro de inventarios | - Balance de comprobación de sumas y saldos | 8h | P2 |
| 4.4.3 | Backend: Libro de facturas emitidas | - Registro legal de facturación | 8h | P2 |
| 4.4.4 | Backend: Libro de facturas recibidas | - Registro legal de gastos | 8h | P2 |
| 4.4.5 | Frontend: Books view | - Navegación por libro, períodos | 8h | P2 |
| 4.4.6 | Frontend: Books export | - Legalización de libros | 8h | P2 |

### Feature 4.5: Seguridad y Cumplimiento ENS (80h)

| # | Tarea | Subtareas | Esfuerzo | Prioridad |
|---|-------|-----------|----------|-----------|
| 4.5.1 | Implementar MFA | - TOTP, recovery codes | 12h | P2 |
| 4.5.2 | Implementar cifrado extremo-a-extremo | - Datos sensibles cifrados en BD | 12h | P2 |
| 4.5.3 | Implementar audit trail completo | - Todos los módulos publican eventos | 8h | P1 |
| 4.5.4 | Implementar session management | - Redis session store, invalidación | 8h | P2 |
| 4.5.5 | Implementar IP whitelist | - Acceso por IP para administradores | 4h | P2 |
| 4.5.6 | Documentación ENS | - SOA, declaración de aplicabilidad | 16h | P2 |
| 4.5.7 | Pentest externo | - Auditoría de seguridad completa | 12h | P2 |
| 4.5.8 | Correcciones de seguridad post-pentest | - Fix de vulnerabilidades | 8h | P2 |

---

## 6. EPIC 5: V3 - ECOSISTEMA SAAS (Semanas 28-36)

**Prioridad:** 🟢 Media  
**Dependencias:** Epic 4  
**Riesgo:** Alto  
**Esfuerzo:** 320 horas-hombre

### Feature 5.1: API Pública (96h)

| # | Tarea | Subtareas | Esfuerzo | Prioridad |
|---|-------|-----------|----------|-----------|
| 5.1.1 | Backend: API Gateway module | - Rutas públicas separadas, versionado | 12h | P3 |
| 5.1.2 | Backend: OAuth 2.0 server | - Authorization code, client credentials flows | 16h | P3 |
| 5.1.3 | Backend: API Key management | - Generación, rotación, revocación | 8h | P3 |
| 5.1.4 | Backend: Rate limiting per key | - Plan-based limits, quotas | 8h | P3 |
| 5.1.5 | Backend: OpenAPI documentation | - Swagger/OpenAPI 3.1 spec completa | 12h | P3 |
| 5.1.6 | Backend: API usage monitoring | - Logging de uso, facturación | 8h | P3 |
| 5.1.7 | SDK: JavaScript/TypeScript | - Cliente npm publishable | 12h | P3 |
| 5.1.8 | SDK: Python | - Cliente pip publishable | 8h | P3 |
| 5.1.9 | Frontend: API docs page | - Redoc viewer interactivo | 8h | P3 |
| 5.1.10 | Frontend: API keys management UI | - Crear, listar, revocar keys | 4h | P3 |

### Feature 5.2: Multi-tenant SaaS (64h)

| # | Tarea | Subtareas | Esfuerzo | Prioridad |
|---|-------|-----------|----------|-----------|
| 5.2.1 | Backend: Tenant provisioning | - Creación auto de tenant, setup inicial | 8h | P3 |
| 5.2.2 | Backend: Subscription management | - Planes, facturación, límites | 12h | P3 |
| 5.2.3 | Backend: Billing integration | - Stripe/Stripe Connect | 12h | P3 |
| 5.2.4 | Backend: Usage-based billing | - Contador de transacciones por plan | 8h | P3 |
| 5.2.5 | Frontend: Subscription page | - Planes, upgrade, downgrade, cancelación | 8h | P3 |
| 5.2.6 | Frontend: Billing history | - Facturas, métodos de pago | 8h | P3 |
| 5.2.7 | Frontend: Admin panel | - Gestión de tenants, usuarios, facturación | 8h | P3 |

### Feature 5.3: Webhooks (32h)

| # | Tarea | Subtareas | Esfuerzo | Prioridad |
|---|-------|-----------|----------|-----------|
| 5.3.1 | Backend: Webhook registration | - CRUD webhooks, secretos | 8h | P3 |
| 5.3.2 | Backend: Webhook dispatcher | - Cola de envío, retry, dead letter | 12h | P3 |
| 5.3.3 | Backend: Event types definition | - Eventos disponibles, payloads | 4h | P3 |
| 5.3.4 | Frontend: Webhook management UI | - Crear, test, logs de envío | 8h | P3 |

### Feature 5.4: PSD2 Integración Bancaria (64h)

| # | Tarea | Subtareas | Esfuerzo | Prioridad |
|---|-------|-----------|----------|-----------|
| 5.4.1 | Backend: PSD2 client library | - Conexión con APIs bancarias españolas | 16h | P3 |
| 5.4.2 | Backend: Bank account linking | - OAuth flow para conectar banco | 12h | P3 |
| 5.4.3 | Backend: Automatic transaction sync | - Polling programado, webhooks | 12h | P3 |
| 5.4.4 | Backend: Transaction categorization ML | - Modelo ML simple, entrenamiento progresivo | 12h | P3 |
| 5.4.5 | Frontend: Bank connection UI | - Selección de banco, login PSD2 | 8h | P3 |
| 5.4.6 | Frontend: Sync status | - Última sincronización, estado | 4h | P3 |

### Feature 5.5: Dashboard Avanzado (32h)

| # | Tarea | Subtareas | Esfuerzo | Prioridad |
|---|-------|-----------|----------|-----------|
| 5.5.1 | Backend: ML prediction service | - Predicción de gastos futuros | 12h | P3 |
| 5.5.2 | Frontend: Customizable widgets | - Drag & drop, configurable | 8h | P3 |
| 5.5.3 | Frontend: Smart alerts | - Alertas personalizables, notificaciones | 8h | P3 |
| 5.5.4 | Frontend: Predictive charts | - Líneas de tendencia, forecasting | 4h | P3 |

---

## 7. EPIC 6: OPERACIONES Y MANTENIMIENTO (Continuo)

**Prioridad:** 🟡 Alta (continua)  
**Dependencias:** Ninguna  
**Riesgo:** Bajo  
**Esfuerzo:** 120 horas-hombre + continuo

### Feature 6.1: Monitorización y Alertas (40h)

| # | Tarea | Subtareas | Esfuerzo | Prioridad |
|---|-------|-----------|----------|-----------|
| 6.1.1 | Setup Prometheus + Grafana | - Dashboards, métricas, alertas | 12h | P0 |
| 6.1.2 | Setup Loki + structured logging | - Logs centralizados, queries | 8h | P1 |
| 6.1.3 | Setup uptime monitoring | - UptimeRobot, pingdom | 4h | P0 |
| 6.1.4 | Setup error tracking | - Sentry | 8h | P0 |
| 6.1.5 | Setup APM tracing | - OpenTelemetry + Jaeger | 8h | P2 |

### Feature 6.2: Seguridad Continua (40h)

| # | Tarea | Subtareas | Esfuerzo | Prioridad |
|---|-------|-----------|----------|-----------|
| 6.2.1 | Dependabot configuration | - Auto-PR para vulnerabilidades | 4h | P0 |
| 6.2.2 | Snyk scanning | - Vulnerability scan en CI | 4h | P0 |
| 6.2.3 | Secrets scanning | - GitLeaks, detect secrets | 4h | P1 |
| 6.2.4 | DAST scanning | - OWASP ZAP, periodic scan | 8h | P2 |
| 6.2.5 | Container scanning | - Trivy, Docker scan | 4h | P1 |
| 6.2.6 | Quarterly pentest | - Auditoría externa trimestral | 16h | P2 |

### Feature 6.3: Backup y Disaster Recovery (24h)

| # | Tarea | Subtareas | Esfuerzo | Prioridad |
|---|-------|-----------|----------|-----------|
| 6.3.1 | Database backup automation | - pg_dump, WAL archiving | 4h | P0 |
| 6.3.2 | S3 backup automation | - Backups a bucket secundario | 4h | P1 |
| 6.3.3 | Disaster recovery plan | - Documentación, runbook | 8h | P1 |
| 6.3.4 | DR drill execution | - Prueba trimestral de restauración | 4h | P2 |
| 6.3.5 | Backup monitoring | - Alertas de fallo de backup | 4h | P1 |

### Feature 6.4: Documentación y Runbooks (16h + continuo)

| # | Tarea | Subtareas | Esfuerzo | Prioridad |
|---|-------|-----------|----------|-----------|
| 6.4.1 | Runbooks de operaciones | - Deploy, rollback, backup, restore | 8h | P1 |
| 6.4.2 | Troubleshooting guide | - Problemas comunes y soluciones | 4h | P1 |
| 6.4.3 | Onboarding documentation | - Setup local, arquitectura, estándares | 4h | P1 |

---

## 8. CRONOGRAMA DETALLADO (GANTT)

```mermaid
gantt
    title ContaPro - Plan de Ejecución (36 semanas)
    dateFormat  YYYY-MM-DD
    axisFormat  %b W%V
    
    section EPIC 1: Fundación
    Setup Repositorio          :a1, 2026-06-15, 2026-06-17
    Setup Infraestructura      :a2, 2026-06-17, 2026-06-24
    CI/CD Pipeline             :a3, 2026-06-24, 2026-06-28
    Base de Datos              :a4, 2026-06-25, 2026-06-29
    
    section EPIC 2: MVP
    Autenticación              :b1, 2026-06-29, 2026-07-10
    Gestión Cuentas            :b2, 2026-07-08, 2026-07-17
    Gestión Categorías         :b3, 2026-07-15, 2026-07-22
    Gestión Transacciones      :b4, 2026-07-17, 2026-08-07
    Dashboard Básico           :b5, 2026-08-05, 2026-08-19
    Informes y Exportación     :b6, 2026-08-14, 2026-08-26
    PWA y Offline              :b7, 2026-08-21, 2026-09-04
    MVP Release                :milestone, 2026-09-07, 0d
    
    section EPIC 3: V1
    Conciliación Bancaria      :c1, 2026-09-07, 2026-09-28
    Presupuestos               :c2, 2026-09-21, 2026-10-05
    IVA - Modelo 303           :c3, 2026-09-28, 2026-10-19
    Gestión Documental y OCR   :c4, 2026-10-05, 2026-10-26
    Exportación Avanzada       :c5, 2026-10-19, 2026-10-30
    Auditoría                  :c6, 2026-10-26, 2026-11-06
    V1 Release                 :milestone, 2026-11-09, 0d
    
    section EPIC 4: V2
    Multiusuario y Roles       :d1, 2026-11-09, 2026-11-27
    Impuesto Sociedades        :d2, 2026-11-23, 2026-12-11
    Informes Avanzados         :d3, 2026-12-04, 2026-12-22
    Libros Contables           :d4, 2026-12-15, 2027-01-02
    Seguridad ENS              :d5, 2027-01-04, 2027-01-18
    V2 Release                 :milestone, 2027-01-25, 0d
    
    section EPIC 5: V3
    API Pública                :e1, 2027-01-25, 2027-02-19
    Multi-tenant SaaS          :e2, 2027-02-12, 2027-03-05
    Webhooks                   :e3, 2027-02-26, 2027-03-12
    PSD2 Bancaria              :e4, 2027-03-05, 2027-03-26
    Dashboard Avanzado         :e5, 2027-03-19, 2027-04-02
    V3 Release                 :milestone, 2027-04-05, 0d
```

---

## 9. MATRIZ DE RIESGOS POR EPIC

| Epic | Riesgo | Probabilidad | Impacto | Plan de Mitigación |
|------|--------|-------------|---------|-------------------|
| E1: Fundación | Bajo | Baja | Medio | Documentación exhaustiva |
| E2: MVP | Medio | Media | Alto | Priorización estricta, feature flags |
| E3: V1 | Medio | Media | Alto | Desarrollo en paralelo de módulos |
| E4: V2 | Medio | Alta | Alto | Contratar asesor fiscal |
| E5: V3 | Alto | Media | Alto | Diseño API desde el inicio |
| E6: Operaciones | Bajo | Baja | Medio | Automatización |

---

## 10. ASIGNACIÓN DE RECURSOS POR FASE

### Semana 0-2 (Fundación)

| Persona | Dedicación | Tareas |
|---------|-----------|--------|
| Tech Lead | 100% | Repositorio, estructura, supervisión |
| DevOps | 100% | Infraestructura, CI/CD |
| Backend Dev | 50% | Base de datos, Prisma |

### Semana 2-12 (MVP) - Equipo completo

| Persona | Dedicación | Módulos |
|---------|-----------|---------|
| Tech Lead | 100% | Coordinación, revisiones, arquitectura |
| Backend Dev 1 | 100% | Auth, Cuentas, Categorías |
| Backend Dev 2 | 100% | Transacciones, Dashboard |
| Backend Dev 3 | 50% | Informes, Exportación, PWA |
| Frontend Dev 1 | 100% | Auth UI, Cuentas UI, Categorías UI |
| Frontend Dev 2 | 100% | Transacciones UI, Dashboard UI |
| Frontend Dev 3 | 50% | Informes UI, PWA, Offline |
| UX/UI Designer | 100% | Diseño de todas las pantallas |
| DevOps | 50% | Despliegues, monitoreo |

### Semana 12-20 (V1)

| Persona | Módulos |
|---------|---------|
| Backend Dev 1 | Conciliación Bancaria |
| Backend Dev 2 | Presupuestos, IVA |
| Backend Dev 3 | Documentos, OCR, Exportación |
| Frontend Dev 1 + 2 | UIs correspondientes |
| QA Lead | Testing de todas las features |
| UX/UI Designer | Mejoras de usabilidad |

### Semana 20-28 (V2)

| Persona | Módulos |
|---------|---------|
| Backend Dev 1 | Multiusuario, RBAC |
| Backend Dev 2 | Impuesto Sociedades, Libros |
| Backend Dev 3 | Informes avanzados, ENS |
| Seguridad Lead | Implementación ENS, pentest |

### Semana 28-36 (V3)

| Persona | Módulos |
|---------|---------|
| Backend Dev 1 | API pública, SDKs |
| Backend Dev 2 | Multi-tenant, facturación |
| Backend Dev 3 | PSD2, Webhooks |
| ML Engineer | Categorización ML |

---

## 11. DEPENDENCIAS CRÍTICAS

```
Feature 2.4 (Transacciones) ← Feature 2.1 (Auth) + Feature 2.2 (Cuentas) + Feature 2.3 (Categorías)
Feature 2.5 (Dashboard) ← Feature 2.4 (Transacciones)
Feature 3.1 (Conciliación) ← Feature 2.2 (Cuentas) + Feature 2.4 (Transacciones)
Feature 3.3 (IVA) ← Feature 2.4 (Transacciones)
Feature 3.4 (Documentos) ← Feature 2.4 (Transacciones)
Feature 4.1 (Multiusuario) ← Feature 2.1 (Auth)
Feature 4.2 (IS) ← Feature 3.3 (IVA) + Feature 4.1 (Multiusuario)
Feature 5.1 (API) ← Feature 4.1 (Multiusuario) + Feature 4.5 (Seguridad)
Feature 5.2 (SaaS) ← Feature 5.1 (API) + Feature 4.1 (Multiusuario)
```

---

## 12. DEFINICIÓN DE "DONE" (DoD)

### Epic Level
- [ ] Todas las features del epic completadas
- [ ] Tests unitarios ≥ 85% cobertura
- [ ] Tests de integración ≥ 70% cobertura
- [ ] Sin vulnerabilidades críticas/altas
- [ ] Documentación técnica actualizada
- [ ] Revisión de arquitectura completada

### Feature Level
- [ ] Código implementado y en PR mergeado
- [ ] Tests unitarios escritos y pasando
- [ ] Tests de integración escritos y pasando
- [ ] E2E test para flujos críticos
- [ ] Sin bugs conocidos de severidad crítica/alta
- [ ] Documentación de la feature completada
- [ ] Código revisado por al menos 1 desarrollador

### Task Level
- [ ] Código implementado
- [ ] Tests unitarios pasando
- [ ] Linting superado
- [ ] Cobertura de código ≥ 80%
- [ ] Sin code smells en SonarQube
- [ ] PR approved