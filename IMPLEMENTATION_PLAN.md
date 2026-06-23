# IMPLEMENTATION PLAN - ARQUITECTURA Y PLAN TÉCNICO

> **Proyecto:** ContaPro - Gestión Financiera Personal y Empresarial para España  
> **Versión:** 1.0.0  
> **Fecha:** 14 Junio 2026  
> **Autor:** Software Architecture Team  
> **Estado:** Aprobado

---

## 1. DECISIÓN ARQUITECTÓNICA ESTRATÉGICA

### 1.1 Decisión: Monolito Modular (no microservicios)

**Decisión:** Adoptar **Monolito Modular** con patrones de arquitectura hexagonal, DDD y CQRS para todas las fases hasta V3. Microservicios no recomendados para este producto en este momento.

**Razones:**

| Factor | Microservicios | Monolito Modular | Decisión |
|--------|---------------|------------------|----------|
| Time to Market | ❌ Lento (overhead inicial) | ✅ Rápido | Monolito |
| Complejidad del dominio | ⚠️ Alto (contabilidad requiere transaccionalidad fuerte) | ✅ Consistencia transaccional | Monolito |
| Equipo (6-8 devs) | ❌ Demasiado overhead | ✅ Enfoque en producto | Monolito |
| Escalabilidad requerida | ⚠️ Media (1.000 usuarios iniciales) | ✅ Suficiente con escalado vertical+horizontal | Monolito |
| Despliegue | ❌ Complejo | ✅ Simple | Monolito |
| Observabilidad | ❌ Requiere mucho esfuerzo | ✅ Más simple | Monolito |
| Evolución a futuro | ✅ API lista | ⚠️ Requiere refactor | Monolito (con módulos bien definidos) |

**Estrategia de evolución:**
- MVP a V3: Monolito Modular con bounded contexts bien definidos
- V4+: Evaluar extracción de módulos de alta carga a microservicios (API Gateway, Reportes, OCR)
- Límites claros entre módulos para facilitar futura extracción

### 1.2 Stack Tecnológico

| Capa | Tecnología | Versión | Razón |
|-----|-----------|---------|-------|
| **Frontend** | Next.js 14+ (React) | 14.x | SSR, PWA, SEO, App Router |
| **Backend** | Node.js + TypeScript | 20.x LTS | Tipado fuerte, ecosistema, rendimiento |
| **Framework Backend** | NestJS | 10.x | Módulos, decoradores, DI, OpenAPI |
| **Base de datos principal** | PostgreSQL | 16.x | Transaccional, JSONB, PL/pgSQL, madurez |
| **Event Store** | PostgreSQL + Debezium | - | Event Sourcing sin tecnología adicional |
| **Cache** | Redis | 7.x | Sesiones, caché, colas, rate limiting |
| **ORM** | Prisma | 5.x | Type-safe, migrations, query optimization |
| **Cola de mensajes** | Bull (Redis) | - | Procesamiento asíncrono, OCR, notificaciones |
| **Buscador** | PostgreSQL (trigram) | - | Búsqueda integrada, evita Elasticsearch inicial |
| **Object Storage** | MinIO / S3-compatible | - | Documentos, facturas, backups |
| **Monitoreo** | OpenTelemetry + Grafana + Loki | - | Observabilidad completa |
| **CI/CD** | GitHub Actions | - | Integración nativa con repositorio |
| **Infraestructura** | Docker + Docker Compose | - | MVP; K8s para V2+ |
| **Cloud** | AWS (Madrid Region) | - | Cumplimiento ENS, datos en España |

---

## 2. ARQUITECTURA HEXAGONAL (PORTA Y ADAPTADORES)

### 2.1 Principios

```
                    ┌──────────────────────────────────┐
                    │          APPLICATION              │
                    │    ┌───────────────────────┐      │
                    │    │     DOMAIN LAYER       │      │
                    │    │  (Entidades, Value     │      │
                    │    │   Objects, Aggregate,  │      │
                    │    │   Domain Events,       │      │
                    │    │   Domain Services)     │      │
                    │    └───────────┬───────────┘      │
                    │                │                   │
                    │    ┌───────────▼───────────┐      │
                    │    │   APPLICATION LAYER    │      │
                    │    │  (Commands, Queries,   │      │
                    │    │   Use Cases, DTOs,     │      │
                    │    │   Application Events)  │      │
                    │    └───────────┬───────────┘      │
                    │                │                   │
┌──────────────────────┐  ┌──────────▼───────────┐  ┌──────────────────────┐
│   INBOUND PORTS      │  │   PORT INTERFACES    │  │   OUTBOUND PORTS     │
│ (Controllers, Web,   │◄─┤ (Repository, Service) │──► (Persistence,       │
│  API, CLI, Events)   │  │                      │  │  Messaging, Email,    │
│                      │  │                      │  │  External Services)   │
└──────────────────────┘  └──────────────────────┘  └──────────────────────┘
                                                               │
                                                    ┌──────────▼──────────┐
                                                    │   ADAPTERS           │
                                                    │ - PostgreSQL         │
                                                    │ - Redis              │
                                                    │ - MinIO              │
                                                    │ - Email (SMTP)       │
                                                    │ - External APIs      │
                                                    └─────────────────────┘
```

### 2.2 Estructura de Carpetas (Backend - NestJS)

```
apps/backend/src/
├── main.ts                          # Entry point
├── app.module.ts                    # Root module
│
├── shared/                          # Shared kernel (cross-cutting)
│   ├── domain/
│   │   ├── value-objects/           # Base Value Objects (Money, Date, etc.)
│   │   ├── entities/                # Base Entity
│   │   ├── aggregate-root.ts        # Base Aggregate Root
│   │   ├── domain-event.ts          # Base Domain Event
│   │   └── repository.ts            # Base Repository Interface
│   ├── application/
│   │   ├── use-case.ts              # Base Use Case
│   │   ├── command.ts               # Base Command
│   │   └── query.ts                 # Base Query
│   ├── infrastructure/
│   │   ├── database/                # Database configuration
│   │   ├── cache/                   # Redis configuration
│   │   ├── storage/                 # MinIO/S3 configuration
│   │   ├── event-bus/               # Event bus implementation
│   │   └── messaging/               # Message queue config
│   ├── utils/
│   └── types/
│
├── modules/                         # Bounded Contexts (DDD)
│   │
│   ├── accounts/                    # 📁 Módulo: Gestión de Cuentas
│   │   ├── domain/
│   │   │   ├── entities/
│   │   │   │   ├── account.entity.ts
│   │   │   │   └── account-transaction.entity.ts
│   │   │   ├── value-objects/
│   │   │   │   ├── account-id.ts
│   │   │   │   ├── account-number.ts
│   │   │   │   ├── balance.ts
│   │   │   │   └── iban.ts
│   │   │   ├── events/
│   │   │   │   ├── account-created.event.ts
│   │   │   │   └── balance-changed.event.ts
│   │   │   ├── services/
│   │   │   │   └── account-domain.service.ts
│   │   │   └── repositories/
│   │   │       └── account.repository.ts (interface)
│   │   ├── application/
│   │   │   ├── commands/
│   │   │   │   ├── create-account/
│   │   │   │   │   ├── create-account.command.ts
│   │   │   │   │   └── create-account.handler.ts
│   │   │   │   ├── update-account/
│   │   │   │   ├── delete-account/
│   │   │   │   └── adjust-balance/
│   │   │   ├── queries/
│   │   │   │   ├── get-account/
│   │   │   │   ├── get-accounts/
│   │   │   │   └── get-account-balance/
│   │   │   └── dto/
│   │   │       ├── account.dto.ts
│   │   │       └── create-account.dto.ts
│   │   ├── infrastructure/
│   │   │   ├── persistence/
│   │   │   │   ├── prisma-account.repository.ts
│   │   │   │   ├── account.prisma.mapper.ts
│   │   │   │   └── account.schema.ts (Prisma)
│   │   │   └── controllers/
│   │   │       └── accounts.controller.ts
│   │   └── accounts.module.ts
│   │
│   ├── transactions/                # 📁 Módulo: Transacciones (Ingresos/Gastos)
│   │   ├── domain/
│   │   │   ├── entities/
│   │   │   │   ├── transaction.entity.ts
│   │   │   │   └── recurring-transaction.entity.ts
│   │   │   ├── value-objects/
│   │   │   │   ├── transaction-id.ts
│   │   │   │   ├── amount.ts
│   │   │   │   ├── transaction-type.ts (income/expense enum)
│   │   │   │   └── category-path.ts
│   │   │   ├── events/
│   │   │   │   ├── transaction-created.event.ts
│   │   │   │   └── transaction-categorized.event.ts
│   │   │   └── repositories/
│   │   │       └── transaction.repository.ts
│   │   ├── application/
│   │   │   ├── commands/
│   │   │   │   ├── create-transaction/
│   │   │   │   ├── update-transaction/
│   │   │   │   ├── delete-transaction/
│   │   │   │   ├── categorize-transaction/
│   │   │   │   └── split-transaction/
│   │   │   ├── queries/
│   │   │   │   ├── get-transaction/
│   │   │   │   ├── list-transactions/
│   │   │   │   └── get-transactions-by-account/
│   │   │   └── dto/
│   │   ├── infrastructure/
│   │   │   ├── persistence/
│   │   │   └── controllers/
│   │   └── transactions.module.ts
│   │
│   ├── categories/                  # 📁 Módulo: Categorías
│   ├── budgets/                     # 📁 Módulo: Presupuestos
│   ├── reconciliation/              # 📁 Módulo: Conciliación Bancaria
│   ├── documents/                   # 📁 Módulo: Gestión Documental
│   ├── tax/                         # 📁 Módulo: Fiscalidad (IVA, IRPF, IS)
│   │   ├── domain/
│   │   │   ├── entities/
│   │   │   │   ├── tax-record.entity.ts
│   │   │   │   ├── vat-return.entity.ts
│   │   │   │   ├── income-tax.entity.ts (Modelo 130)
│   │   │   │   └── corporate-tax.entity.ts (Modelo 200)
│   │   │   ├── value-objects/
│   │   │   │   ├── tax-period.ts
│   │   │   │   ├── vat-rate.ts
│   │   │   │   ├── tax-id.ts (NIF/CIF)
│   │   │   │   └── tax-regime.ts
│   │   │   └── services/
│   │   │       ├── vat-calculator.service.ts
│   │   │       ├── income-tax-calculator.service.ts
│   │   │       └── tax-form-generator.service.ts
│   │   ├── application/
│   │   │   ├── commands/
│   │   │   │   ├── calculate-vat/
│   │   │   │   ├── generate-model-303/
│   │   │   │   ├── generate-model-130/
│   │   │   │   └── generate-model-200/
│   │   │   └── queries/
│   │   │       ├── get-vat-summary/
│   │   │       └── get-tax-history/
│   │   └── infrastructure/
│   │       ├── services/
│   │       │   └── pdf-generator.service.ts
│   │       └── controllers/
│   ├── reports/                     # 📁 Módulo: Informes
│   ├── dashboard/                   # 📁 Módulo: Dashboard
│   ├── users/                       # 📁 Módulo: Usuarios y Auth
│   ├── audit/                       # 📁 Módulo: Auditoría (Event Sourcing)
│   └── multi-tenant/                # 📁 Módulo: Multi-tenant (V2)
│
└── config/
    ├── database.config.ts
    ├── cache.config.ts
    ├── storage.config.ts
    ├── security.config.ts
    └── app.config.ts
```

---

## 3. DOMAIN-DRIVEN DESIGN (DDD)

### 3.1 Bounded Contexts

```
┌────────────────────────────────────────────────────────────────────────┐
│                           CONTA PRO SYSTEM                             │
│                                                                        │
│  ┌──────────────┐  ┌────────────────┐  ┌─────────────────────────┐    │
│  │  ACCOUNTING   │  │    TAX/IVA     │  │   DOCUMENT MANAGEMENT   │    │
│  │  (Core)       │  │  (Supporting)  │  │   (Generic)             │    │
│  │               │  │                │  │                         │    │
│  │ - Transactions│  │ - VAT Calc     │  │ - Facturas storage      │    │
│  │ - Accounts    │  │ - Model 303    │  │ - OCR extraction        │    │
│  │ - Categories  │  │ - Model 130    │  │ - Document search       │    │
│  │ - Budgets     │  │ - Model 200    │  │ - Document lifecycle    │    │
│  │ - Reports     │  │ - Tax reports  │  │                         │    │
│  └──────────────┘  └────────────────┘  └─────────────────────────┘    │
│                                                                        │
│  ┌──────────────────┐  ┌────────────────┐  ┌─────────────────────┐    │
│  │  RECONCILIATION   │  │  USER/ACCESS   │  │    AUDIT (Core)     │    │
│  │  (Supporting)     │  │  (Supporting)  │  │                     │    │
│  │                   │  │                │  │ - Event sourcing    │    │
│  │ - Bank import     │  │ - Auth (OAuth) │  │ - Immutable log     │    │
│  │ - Matching        │  │ - Roles (RBAC) │  │ - Trazabilidad      │    │
│  │ - Conciliation    │  │ - Tenants      │  │ - Compliance ENS    │    │
│  │ - Duplicate detect│  │ - Permissions  │  │                     │    │
│  └──────────────────┘  └────────────────┘  └─────────────────────┘    │
│                                                                        │
│  ┌────────────────────┐  ┌────────────────┐                            │
│  │  DASHBOARD/REPORTS │  │  API GATEWAY   │                            │
│  │  (Generic)         │  │  (Generic)     │                            │
│  │                    │  │                │                            │
│  │ - Financial dash   │  │ - REST API     │                            │
│  │ - Charts/Graphics  │  │ - Auth gateway │                            │
│  │ - Export PDF/CSV   │  │ - Rate limit   │                            │
│  │ - Predictions (ML) │  │ - Logging      │                            │
│  └────────────────────┘  └────────────────┘                            │
└────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Context Map

| Context | Tipo | Relaciones |
|---------|------|------------|
| **Accounting** | Core Domain | Corazón del negocio. Depende de: Users, Audit |
| **Tax/IVA** | Supporting | Depende de: Accounting (transacciones) |
| **Reconciliation** | Supporting | Depende de: Accounting (cuentas, transacciones) |
| **Document Management** | Generic | Depende de: Accounting (referencia a transacciones) |
| **User/Access** | Supporting | Depende de: nada (independiente) |
| **Audit** | Core Domain | Depende de: todos los demás (escucha eventos) |
| **Dashboard/Reports** | Generic | Depende de: Accounting, Tax |
| **API Gateway** | Generic | Depende de: todos los demás |

### 3.3 Ubiquitous Language (Lenguaje Ubicuo)

| Término | Definición | Contexto |
|---------|------------|----------|
| Transacción | Movimiento financiero (ingreso o gasto) | Accounting |
| Cuenta | Representación de un medio financiero (banco, efectivo, tarjeta) | Accounting |
| Categoría | Clasificación de transacciones | Accounting |
| Presupuesto | Límite de gasto por categoría/período | Accounting |
| Conciliación | Coincidencia entre movimientos bancarios y registros | Reconciliation |
| Partida | Asiento contable individual (IVA desglosado) | Tax |
| Periodo Fiscal | Trimestre o año natural para declaraciones | Tax |
| Modelo 303 | Declaración trimestral de IVA | Tax |
| Deducible | Gasto que reduce base imponible | Tax |
| Asiento | Registro contable inmutable | Audit |

---

## 4. CQRS (COMMAND QUERY RESPONSIBILITY SEGREGATION)

### 4.1 Estrategia

Se aplica **CQRS básico** (separación de commands y queries a nivel de aplicación, no de base de datos), evolucionando a **CQRS con tablas separadas** solo para los módulos de alto rendimiento (Dashboard, Reportes).

```
                    ┌─────────────────┐
                    │   CLIENTE        │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │   API GATEWAY    │
                    │  (NestJS REST)   │
                    └────────┬────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
     ┌────────▼──────┐ ┌─────▼──────┐ ┌─────▼──────┐
     │  COMMAND BUS   │ │ QUERY BUS  │ │ EVENT BUS   │
     │ (CQRS)         │ │ (CQRS)     │ │ (Events)    │
     └────────┬───────┘ └─────┬──────┘ └─────┬──────┘
              │               │              │
     ┌────────▼───────┐ ┌─────▼──────┐      │
     │  COMMAND        │ │  QUERY      │      │
     │  HANDLERS       │ │  HANDLERS   │      │
     │                 │ │            │      │
     │ (Validación,    │ │ (Lectura   │      │
     │  Reglas        │ │  optimizada)│      │
     │  Persistencia)  │ │            │      │
     └────────┬───────┘ └─────┬──────┘      │
              │               │              │
     ┌────────▼───────────────▼──────┐       │
     │      POSTGRESQL (Write)       │       │
     │  - Tablas normalizadas        │       │
     │  - Constraints transaccionales│       │
     └───────────────────────────────┘       │
                                             │
     ┌───────────────────────────────┐       │
     │      POSTGRESQL / REDIS       │◄──────┘
     │  (Read Models)               │
     │  - Vistas materializadas      │
     │  - Cache de queries           │
     │  - Denormalizado para lectura │
     └───────────────────────────────┘
```

### 4.2 Ejemplo: Flujo CQRS para Transacción

```
CREATE TRANSACTION FLOW:

1. Client → POST /api/transactions
2. API Gateway → Auth Validation
3. Router → CreateTransactionCommand
4. Command Bus → CreateTransactionHandler
5. Handler:
   a. Validate business rules (domain)
   b. Persist to Write DB (Prisma)
   c. Publish TransactionCreated event
6. Event Bus → Notify:
   a. Audit context → Record in Event Store
   b. Dashboard context → Update read model
   c. Tax context → Recalculate quarterly VAT
   d. Budget context → Check budget limits
7. Response → 201 Created + TransactionDTO

GET TRANSACTIONS FLOW:

1. Client → GET /api/transactions?page=1&limit=20
2. API Gateway → Auth Validation
3. Router → ListTransactionsQuery
4. Query Bus → ListTransactionsHandler
5. Handler:
   a. Check cache (Redis)
   b. If miss → Query Read DB / materialized view
   c. Return paginated result
6. Response → 200 OK + PaginatedTransactionList
```

---

## 5. EVENT SOURCING (EVALUACIÓN PARCIAL)

### 5.1 Decisión: Event Sourcing Parcial

**No se aplica Event Sourcing completo** en el sistema principal por el overhead y la complejidad. Sin embargo, se aplica **Event Sourcing específico** en contextos que lo requieren:

| Contexto | ES Completo | ES Parcial | Sin ES | Razón |
|----------|-------------|------------|--------|-------|
| **Auditoría** | ✅ | | | Inmutabilidad y trazabilidad legal requerida |
| **Transacciones contables** | | ✅ | | Historial de cambios, pero estado actual en tabla write |
| **Cuentas** | | | ❌ | Solo necesita estado actual |
| **Presupuestos** | | | ❌ | Solo necesita estado actual |
| **IVA/Tax** | | ✅ | | Historial de cálculos, pero no eventsourcing completo |
| **Documentos** | | | ❌ | Solo almacenamiento |

### 5.2 Patrón de Event Sourcing para Auditoría

```
AUDIT EVENT STORE (PostgreSQL)

TABLE: audit_events
├── id: UUID (PK)
├── aggregate_type: VARCHAR (ej: "Transaction", "Account")
├── aggregate_id: UUID
├── event_type: VARCHAR (ej: "TransactionCreated", "TransactionUpdated")
├── event_data: JSONB (payload completo del evento)
├── metadata: JSONB (usuario, IP, timestamp, correlation_id)
├── version: INTEGER (optimistic concurrency)
├── created_at: TIMESTAMP WITH TIME ZONE
└── immutable: BOOLEAN (siempre true, por constraint de BD)

CONSTRAINTS:
- No se permite UPDATE o DELETE
- CHECK (immutable = true)
- UNIQUE (aggregate_type, aggregate_id, version)
```

### 5.3 Flujo de Event Sourcing

```
1. Command Handler recibe CreateTransactionCommand
2. Validación de reglas de dominio
3. Transacción de base de datos:
   a. INSERT en transactions (write model)
   b. INSERT en audit_events (event store)
   c. Si falla cualquiera → ROLLBACK (garantía transaccional)
4. Publicación del evento en el bus
5. Los read models se actualizan mediante suscripción a eventos
```

---

## 6. DIAGRAMAS DE ARQUITECTURA

### 6.1 Diagrama C4 - Contexto (Nivel 1)

```mermaid
C4Context
    title Diagrama de Contexto - ContaPro

    Person(autonomo, "Autónomo", "Usuario que gestiona su contabilidad personal y fiscal")
    Person(empresa, "Pequeña Empresa", "Usuario con múltiples empleados y contabilidad avanzada")
    Person(asesor, "Asesor Fiscal", "Gestoría que administra múltiples clientes")
    Person(desarrollador, "Desarrollador Externo", "Integra apps con la API pública de ContaPro")

    System_Boundary(contapro, "Sistema ContaPro") {
        System(pwa, "Aplicación Web (PWA)", "Next.js/React, Interfaz de usuario responsive con modo offline")
        System(api, "API REST", "NestJS/Node.js, Procesa comandos y consultas, CQRS + DDD")
        System(auth, "Auth Service", "OAuth 2.0 + JWT, Gestión de identidad y acceso")
        System(storage, "Data Layer", "PostgreSQL + Redis + MinIO, Persistencia y caché")
        System(ocr, "OCR Service", "Extracción de datos de facturas/documentos")
        System(eventbus, "Event Bus", "RabbitMQ/Bull, Mensajería asíncrona entre módulos")
    }

    System_Ext(bancos, "Bancos Españoles", "APIs PSD2 para importación automática")
    System_Ext(aeat, "AEAT", "Agencia Tributaria Española (exportación modelos)")
    System_Ext(email, "Email Service", "Notificaciones y recuperación de contraseña")
    System_Ext(storage_ext, "S3-compatible Storage", "Backups y almacenamiento de documentos")

    Rel(autonomo, pwa, "Usa", "HTTPS")
    Rel(empresa, pwa, "Usa", "HTTPS")
    Rel(asesor, pwa, "Usa", "HTTPS")
    Rel(desarrollador, api, "Integra vía API", "HTTPS/OAuth")
    
    Rel(pwa, api, "API Calls", "REST/JSON")
    Rel(api, auth, "Valida tokens", "JWT")
    Rel(api, storage, "CRUD", "SQL/Redis Protocol")
    Rel(api, ocr, "Procesa documentos", "gRPC")
    Rel(api, eventbus, "Publica eventos", "AMQP/Redis")
    
    Rel(api, bancos, "Importa extractos", "PSD2 APIs")
    Rel(api, aeat, "Exporta modelos", "PDF/CSV")
    Rel(api, email, "Envía emails", "SMTP")
    Rel(storage, storage_ext, "Backups", "S3 API")

    UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="2")
```

### 6.2 Diagrama C4 - Contenedores (Nivel 2)

```mermaid
C4Container
    title Diagrama de Contenedores - ContaPro

    System_Boundary(frontend, "Frontend") {
        Container(pwa, "PWA Application", "Next.js 14, React, TypeScript", "Interfaz de usuario con modo offline, Service Workers")
        Container(admin, "Admin Panel", "Next.js, React", "Panel de administración multi-tenant")
    }

    System_Boundary(backend, "Backend (Monolito Modular)") {
        Container(api_gateway, "API Gateway", "NestJS, Express", "Routing, Auth, Rate Limiting, Logging")
        Container(command_bus, "Command Bus", "NestJS CQRS", "Procesa comandos (escritura)")
        Container(query_bus, "Query Bus", "NestJS CQRS", "Procesa consultas (lectura)")
        Container(event_bus, "Event Bus", "Bull/Redis", "Eventos del dominio, proyecciones")
        
        Container(accounts_module, "Accounts Module", "NestJS Module", "Gestión de cuentas bancarias y efectivo")
        Container(transactions_module, "Transactions Module", "NestJS Module", "Ingresos, gastos, transacciones recurrentes")
        Container(categories_module, "Categories Module", "NestJS Module", "Categorías personalizadas y jerárquicas")
        Container(budgets_module, "Budgets Module", "NestJS Module", "Presupuestos por categoría y período")
        Container(reconciliation_module, "Reconciliation Module", "NestJS Module", "Conciliación bancaria, matching automático")
        Container(tax_module, "Tax/IVA Module", "NestJS Module", "Cálculos fiscales, Modelos 303, 130, 200")
        Container(documents_module, "Documents Module", "NestJS Module", "Gestión documental, OCR")
        Container(reports_module, "Reports Module", "NestJS Module", "Informes financieros, exportación")
        Container(dashboard_module, "Dashboard Module", "NestJS Module", "Resúmenes, gráficos, KPIs")
        Container(users_module, "Users Module", "NestJS Module", "Registro, login, perfiles, roles")
        Container(audit_module, "Audit Module", "NestJS Module", "Event Sourcing, trazabilidad, log inmutable")
        Container(multitenant_module, "Multi-tenant Module", "NestJS Module", "Aislamiento de datos, planes, facturación")
    }

    System_Boundary(data, "Data Layer") {
        ContainerDb(postgres, "PostgreSQL", "Base de datos principal", "Tablas transaccionales, vistas materializadas")
        ContainerDb(redis, "Redis", "Cache y colas", "Sesiones, caché de queries, colas Bull")
        ContainerDb(minio, "MinIO/S3", "Object Storage", "Documentos, facturas, exportaciones")
        ContainerDb(eventstore, "Audit Event Store", "PostgreSQL (misma BD)", "Eventos inmutables de auditoría")
    }

    System_Boundary(services, "Servicios Externos") {
        ContainerDb(ocr_service, "OCR Service", "Python/Tesseract", "Extracción de datos de documentos escaneados")
    }

    Rel(pwa, api_gateway, "API Calls", "REST/JSON/HTTPS")
    Rel(admin, api_gateway, "API Calls", "REST/JSON/HTTPS")
    
    Rel(api_gateway, command_bus, "Enruta comandos", "In-process")
    Rel(api_gateway, query_bus, "Enruta queries", "In-process")
    Rel(command_bus, accounts_module, "Ejecuta", "In-process")
    Rel(command_bus, transactions_module, "Ejecuta", "In-process")
    Rel(query_bus, reports_module, "Ejecuta", "In-process")
    Rel(event_bus, audit_module, "Escucha eventos", "Redis Pub/Sub")

    Rel(accounts_module, postgres, "CRUD", "Prisma/SQL")
    Rel(transactions_module, postgres, "CRUD", "Prisma/SQL")
    Rel(tax_module, postgres, "CRUD", "Prisma/SQL")
    Rel(reports_module, postgres, "Read (materialized views)", "Prisma/SQL")
    Rel(audit_module, eventstore, "Append-only", "Prisma/SQL (no update/delete)")
    Rel(documents_module, minio, "Store/Retrieve", "S3 API")

    Rel(documents_module, ocr_service, "Procesa documento", "gRPC")
    Rel(transactions_module, redis, "Cache", "Redis Protocol")
    Rel(dashboard_module, redis, "Cache (read models)", "Redis Protocol")
```

### 6.3 Diagrama C4 - Componentes del Módulo de Transacciones (Nivel 3)

```mermaid
C4Component
    title Componentes - Módulo de Transacciones

    Container_Boundary(transactions, "Transactions Module") {
        Component(controller, "TransactionsController", "NestJS Controller", "REST endpoints: CRUD transacciones")
        Component(command_handler, "TransactionCommandHandler", "NestJS CommandHandler", "Procesa Create/Update/Delete commands")
        Component(query_handler, "TransactionQueryHandler", "NestJS QueryHandler", "Procesa queries de transacciones")
        Component(domain_service, "TransactionDomainService", "Domain Service", "Reglas de negocio: validación, deducibles, splits")
        Component(repository, "TransactionRepository", "Domain Repository Interface", "Puerto de persistencia")
        Component(prisma_adapter, "PrismaTransactionRepository", "Infrastructure Adapter", "Implementación Prisma del repositorio")
        Component(event_publisher, "TransactionEventPublisher", "Infrastructure Service", "Publica eventos del dominio")
        Component(mapper, "TransactionMapper", "Infrastructure Mapper", "Mapeo entre entidades de dominio y persistencia")
        Component(validator, "TransactionValidator", "Application Service", "Validación de datos de entrada")
    }

    Rel(controller, command_handler, "Enruta comandos", "In-process")
    Rel(controller, query_handler, "Enruta queries", "In-process")
    Rel(command_handler, domain_service, "Valida reglas de negocio", "In-process")
    Rel(command_handler, repository, "Persiste", "Interface")
    Rel(command_handler, event_publisher, "Publica eventos", "In-process")
    Rel(repository, prisma_adapter, "Implementa", "Interface")
    Rel(query_handler, prisma_adapter, "Lee datos", "Interface")
    Rel(prisma_adapter, mapper, "Mapea", "In-process")
    
    Rel(controller, validator, "Valida input", "In-process")
    
    Rel(prisma_adapter, "PostgreSQL", "CRUD", "Prisma/SQL")
```

### 6.4 Diagrama de Secuencia - Creación de Transacción

```mermaid
sequenceDiagram
    participant User as Usuario (PWA)
    participant API as API Gateway
    participant Auth as Auth Service
    participant CMD as Command Bus
    participant Handler as CreateTransactionHandler
    participant Domain as Domain Service
    participant Repo as Transaction Repository (Prisma)
    participant Audit as Audit Module
    participant Tax as Tax Module
    participant Budget as Budget Module
    participant Cache as Redis Cache

    User->>API: POST /api/transactions
    Note over User,API: { amount, category, account, type, description }
    
    API->>Auth: Validate JWT Token
    Auth-->>API: OK (userId, tenantId)
    
    API->>CMD: CreateTransactionCommand
    Note over API,CMD: { amount, categoryId, accountId, type, description, userId, tenantId }
    
    CMD->>Handler: Execute command
    
    Handler->>Domain: validateBusinessRules(transaction)
    Domain-->>Handler: Valid
    
    Handler->>Repo: beginTransaction()
    
    Handler->>Repo: save(transaction)
    Repo-->>Handler: Transaction Entity
    
    Handler->>Audit: recordEvent("TransactionCreated", transaction)
    Audit-->>Handler: EventRecorded
    
    Handler->>Repo: commitTransaction()
    Repo-->>Handler: OK
    
    par Event Propagation
        Handler->>Tax: Notify(transactionCreated)
        Tax-->>Handler: TaxRecalculated
        Handler->>Budget: Notify(transactionCreated)
        Budget-->>Handler: BudgetChecked
        Handler->>Cache: invalidateCache(dashboardKey)
        Cache-->>Handler: CacheInvalidated
    end
    
    Handler-->>CMD: TransactionCreatedResult
    CMD-->>API: 201 Created + TransactionDTO
    
    API-->>User: { id, amount, category, type, description, createdAt }
```

---

## 7. ARQUITECTURA DE BASE DE DATOS

### 7.1 Estrategia General

- **Base de datos única (PostgreSQL)** para todos los bounded contexts
- **Esquemas por módulo** para aislamiento lógico (no físico)
- **Vistas materializadas** para read models (dashboard, reportes)
- **Migraciones con Prisma** para control de versiones
- **Particionamiento por tenant** (tenantId en todas las tablas)

### 7.2 Esquema de Base de Datos (Diagrama ER)

```mermaid
erDiagram
    TENANTS {
        uuid id PK
        string name
        string plan_type
        boolean is_active
        jsonb settings
        datetime created_at
        datetime updated_at
    }

    USERS {
        uuid id PK
        uuid tenant_id FK
        string email
        string password_hash
        string full_name
        string role
        boolean is_active
        boolean mfa_enabled
        datetime last_login_at
        datetime created_at
    }

    ACCOUNTS {
        uuid id PK
        uuid tenant_id FK
        uuid user_id FK
        string name
        string type "bank | cash | credit_card"
        string iban
        decimal balance
        string currency "EUR"
        boolean is_active
        datetime created_at
    }

    CATEGORIES {
        uuid id PK
        uuid tenant_id FK
        uuid parent_id FK "self-reference"
        string name
        string icon
        string color
        string type "income | expense | both"
        boolean is_system "predefined"
        integer sort_order
        datetime created_at
    }

    TRANSACTIONS {
        uuid id PK
        uuid tenant_id FK
        uuid account_id FK
        uuid category_id FK
        uuid user_id FK "creator"
        decimal amount
        string type "income | expense"
        string description
        date transaction_date
        boolean is_recurring
        jsonb split_details "for split transactions"
        boolean is_deductible
        decimal deductible_percentage
        datetime created_at
        datetime updated_at
        datetime deleted_at "soft delete"
    }

    RECURRING_TRANSACTIONS {
        uuid id PK
        uuid tenant_id FK
        uuid transaction_template_id FK
        string frequency "daily | weekly | monthly | yearly"
        integer interval_value
        date start_date
        date end_date
        date next_execution
        boolean is_active
        datetime created_at
    }

    RECONCILIATION_RULES {
        uuid id PK
        uuid tenant_id FK
        string name
        string field "description | amount | date"
        string match_type "exact | contains | regex"
        string match_value
        boolean auto_apply
        uuid category_id FK "auto-categorize"
        datetime created_at
    }

    RECONCILIATION_MATCHES {
        uuid id PK
        uuid transaction_id FK
        uuid bank_transaction_id FK
        decimal confidence
        string status "pending | confirmed | rejected"
        uuid reconciled_by FK "user_id"
        datetime reconciled_at
    }

    BANK_TRANSACTIONS {
        uuid id PK
        uuid tenant_id FK
        uuid account_id FK
        string external_id
        decimal amount
        date transaction_date
        string description
        string reference
        string raw_data JSONB
        datetime imported_at
        boolean is_duplicate
    }

    BUDGETS {
        uuid id PK
        uuid tenant_id FK
        uuid category_id FK
        decimal limit_amount
        string period "monthly | quarterly | yearly"
        date start_date
        date end_date
        decimal spent_amount "denormalized"
        datetime created_at
    }

    DOCUMENTS {
        uuid id PK
        uuid tenant_id FK
        uuid transaction_id FK "optional link"
        string filename
        string mime_type
        string storage_path "MinIO/S3 path"
        bigint file_size
        jsonb ocr_data
        datetime created_at
        datetime deleted_at "soft delete"
    }

    TAX_RECORDS {
        uuid id PK
        uuid tenant_id FK
        string tax_type "vat | income_tax | corporate_tax"
        string model_type "303 | 130 | 200 | 390"
        string period_key "2026-1T"
        jsonb calculation_data
        decimal total_amount
        boolean is_filed
        date filed_date
        datetime created_at
    }

    AUDIT_EVENTS {
        uuid id PK
        uuid tenant_id FK
        string aggregate_type
        uuid aggregate_id
        string event_type
        jsonb event_data
        jsonb metadata
        integer version
        uuid user_id FK
        string ip_address
        string user_agent
        datetime created_at "IMMUTABLE"
    }

    TENANTS ||--o{ USERS : has
    TENANTS ||--o{ ACCOUNTS : has
    TENANTS ||--o{ CATEGORIES : has
    TENANTS ||--o{ TRANSACTIONS : has
    TENANTS ||--o{ AUDIT_EVENTS : has
    USERS ||--o{ TRANSACTIONS : creates
    ACCOUNTS ||--o{ TRANSACTIONS : contains
    CATEGORIES ||--o{ TRANSACTIONS : classifies
    CATEGORIES ||--o{ CATEGORIES : parent_of
    TRANSACTIONS ||--o{ DOCUMENTS : attached
    TRANSACTIONS ||--o{ RECONCILIATION_MATCHES : matched
    BANK_TRANSACTIONS ||--o{ RECONCILIATION_MATCHES : matched_to
```

### 7.3 Vistas Materializadas (Read Models)

```sql
-- Dashboard mensual (actualizado por eventos)
CREATE MATERIALIZED VIEW mv_monthly_dashboard AS
SELECT 
    t.tenant_id,
    DATE_TRUNC('month', t.transaction_date) AS month,
    SUM(CASE WHEN t.type = 'income' THEN t.amount ELSE 0 END) AS total_income,
    SUM(CASE WHEN t.type = 'expense' THEN t.amount ELSE 0 END) AS total_expense,
    COUNT(*) AS transaction_count,
    COUNT(DISTINCT t.category_id) AS categories_used
FROM transactions t
WHERE t.deleted_at IS NULL
GROUP BY t.tenant_id, DATE_TRUNC('month', t.transaction_date);

-- Balance por cuenta
CREATE MATERIALIZED VIEW mv_account_balance AS
SELECT 
    a.id AS account_id,
    a.tenant_id,
    a.name AS account_name,
    a.balance AS initial_balance,
    COALESCE(SUM(CASE WHEN t.type = 'income' THEN t.amount ELSE 0 END), 0) AS total_income,
    COALESCE(SUM(CASE WHEN t.type = 'expense' THEN t.amount ELSE 0 END), 0) AS total_expense,
    a.balance + 
    COALESCE(SUM(CASE WHEN t.type = 'income' THEN t.amount ELSE -t.amount END), 0) AS current_balance
FROM accounts a
LEFT JOIN transactions t ON t.account_id = a.id AND t.deleted_at IS NULL
GROUP BY a.id, a.tenant_id, a.name, a.balance;
```

---

## 8. ARQUITECTURA DE SEGURIDAD

### 8.1 Gestión de Acceso (RBAC)

```mermaid
graph TB
    subgraph Roles
        ADMIN[Admin]
        EDITOR[Editor]
        VIEWER[Viewer]
        TENANT_ADMIN[Tenant Admin]
    end

    subgraph Permisos
        TRANSACTIONS_READ[transactions:read]
        TRANSACTIONS_WRITE[transactions:write]
        TRANSACTIONS_DELETE[transactions:delete]
        ACCOUNTS_READ[accounts:read]
        ACCOUNTS_WRITE[accounts:write]
        USERS_MANAGE[users:manage]
        TAX_READ[tax:read]
        TAX_EXPORT[tax:export]
        AUDIT_READ[audit:read]
        SETTINGS_MANAGE[settings:manage]
    end

    ADMIN --> TRANSACTIONS_READ
    ADMIN --> TRANSACTIONS_WRITE
    ADMIN --> TRANSACTIONS_DELETE
    ADMIN --> ACCOUNTS_READ
    ADMIN --> ACCOUNTS_WRITE
    ADMIN --> USERS_MANAGE
    ADMIN --> TAX_READ
    ADMIN --> TAX_EXPORT
    ADMIN --> AUDIT_READ
    ADMIN --> SETTINGS_MANAGE

    EDITOR --> TRANSACTIONS_READ
    EDITOR --> TRANSACTIONS_WRITE
    EDITOR --> ACCOUNTS_READ
    EDITOR --> TAX_READ
    EDITOR --> TAX_EXPORT
    EDITOR --> AUDIT_READ

    VIEWER --> TRANSACTIONS_READ
    VIEWER --> ACCOUNTS_READ
    VIEWER --> TAX_READ
    VIEWER --> AUDIT_READ

    TENANT_ADMIN --> ADMIN
    TENANT_ADMIN --> USERS_MANAGE
    TENANT_ADMIN --> SETTINGS_MANAGE
```

### 8.2 Autenticación y Sesiones

```
┌─────────────────────────────────────────────────────┐
│               AUTH FLOW                              │
│                                                      │
│ 1. Registro: email + password (bcrypt + salt)        │
│ 2. Login: validate credentials → JWT (access + refresh)│
│ 3. JWT Access Token: 15 min (corto)                  │
│ 4. JWT Refresh Token: 7 días (seguro)                │
│ 5. MFA (V1+): TOTP (Google Authenticator)            │
│ 6. Session Management: Redis (invalidación remota)   │
│ 7. Rate Limiting: 5 login attempts/min               │
│ 8. IP Tracking: registro de IPs para detección       │
│                                                      │
│ JWT Payload:                                          │
│ {                                                      │
│   sub: uuid,                                          │
│   tenant_id: uuid,                                     │
│   role: "admin"|"editor"|"viewer",                     │
│   email: string,                                       │
│   iat: timestamp,                                      │
│   exp: timestamp                                       │
│ }                                                      │
└─────────────────────────────────────────────────────┘
```

---

## 9. ARQUITECTURA PARA SAAS MULTI-TENANT (V2+)

### 9.1 Estrategia de Aislamiento

| Estrategia | Descripción | Elegida |
|-------------|-------------|---------|
| **Database per Tenant** | BD separada por cliente | ❌ (coste alto para autónomos) |
| **Schema per Tenant** | Schema PostgreSQL por tenant | ❌ (difícil migraciones masivas) |
| **Shared DB + Tenant ID** | Misma BD, columna tenant_id | ✅ (MVP y V1, evoluciona a V2) |

**Estrategia elegida:** Shared database con aislamiento por `tenant_id` para MVP-V1, evaluación de Schema per Tenant para V2 si los requisitos de aislamiento ENS lo requieren.

### 9.2 Modelo de Datos Multi-tenant

```sql
-- Todas las tablas incluyen tenant_id como FK
-- Todos los queries incluyen WHERE tenant_id = CURRENT_TENANT

-- Middleware Prisma que inyecta tenant_id automáticamente
-- Función RLS (Row Level Security) en PostgreSQL como respaldo

ALTER TABLE transactions ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON transactions
    USING (tenant_id = current_setting('app.current_tenant_id')::uuid);
```

---

## 10. ARQUITECTURA DE DESPLIEGUE

### 10.1 MVP (Docker Compose)

```mermaid
graph TB
    subgraph "Servidor (AWS EC2 / t3.medium)"
        subgraph "Docker Compose"
            NGINX[nginx: reverse proxy + SSL]
            PWA[Frontend PWA]
            API[Backend NestJS]
            PG[PostgreSQL 16]
            REDIS[Redis 7]
            MINIO[MinIO S3]
            OCR[OCR Service Python]
        end
    end
    
    subgraph "Externo"
        CF[Cloudflare CDN]
        SES[AWS SES - Email]
        S3[AWS S3 - Backups]
    end

    User((Usuario)) --> CF
    CF --> NGINX
    NGINX --> PWA
    NGINX --> API
    API --> PG
    API --> REDIS
    API --> MINIO
    API --> OCR
    PG --> S3
    MINIO --> S3
```

### 10.2 V2+ (Kubernetes)

```mermaid
graph TB
    subgraph "AWS Region: eu-south-2 (Spain)"
        subgraph "EKS Cluster"
            subgraph "Frontend"
                PWA_POD[PWA Pods]
                CF_INGRESS[ALB Ingress]
            end
            
            subgraph "Backend"
                API_POD[API NestJS Pods]
                OCR_POD[OCR Service Pods]
            end
            
            subgraph "Data"
                PG_RDS[AWS RDS PostgreSQL]
                ELASTICACHE[ElastiCache Redis]
                S3_BUCKET[S3 Bucket]
            end
            
            subgraph "Observabilidad"
                PROM[Prometheus]
                GRAFANA[Grafana]
                LOKI[Loki]
            end
        end
        
        subgraph "Multi-AZ"
            AZ1[Availability Zone A]
            AZ2[Availability Zone B]
        end
    end

    CF[Cloudflare] --> ALB[ALB]
    ALB --> API_POD
    ALB --> PWA_POD
    API_POD --> PG_RDS
    API_POD --> ELASTICACHE
    API_POD --> S3_BUCKET
```

---

## 11. ARQUITECTURE DECISION RECORDS (ADR)

### ADR-001: Monolito Modular vs Microservicios

**Contexto:** Decidir entre arquitectura monolítica o microservicios para el sistema de contabilidad.

**Decisión:** Monolito Modular con bounded contexts en módulos NestJS.

**Consecuencias:** 
- Positivas: Menor complejidad, despliegue simple, consistencia transaccional, equipo pequeño viable
- Negativas: Futura extracción a microservicios requerirá refactor, escalado menos granular
- Mitigación: Límites de módulos estrictos, interfaces de repositorio, eventos para comunicación

### ADR-002: Arquitectura Hexagonal + DDD + CQRS

**Contexto:** Necesidad de separar claramente la lógica de negocio (dominio contable-fiscal) de la infraestructura.

**Decisión:** Adoptar arquitectura hexagonal con DDD para modelado de dominio y CQRS para separación de lecturas/escrituras.

**Consecuencias:**
- Positivas: Aislamiento completo del dominio, fácil testeo, flexibilidad de infraestructura, evolución a microservicios más fácil
- Negativas: Mayor número de archivos y boilerplate, requiere disciplina del equipo
- Mitigación: Generación de scaffolds con CLI, guías de estilo de código

### ADR-003: Event Sourcing Parcial (solo auditoría)

**Contexto:** Requisito de trazabilidad completa e inmutabilidad para cumplimiento fiscal y ENS.

**Decisión:** Event Sourcing solo para el módulo de Auditoría. Estado actual (Write Model) en tablas normales.

**Consecuencias:**
- Positivas: Trazabilidad total sin el overhead de event sourcing completo
- Negativas: No hay reconstrucción de estado desde eventos para el dominio principal
- Mitigación: El modelo de escritura se mantiene en tablas transaccionales; eventos solo para auditoría

### ADR-004: PostgreSQL como base de datos principal

**Contexto:** Necesidad de transaccionalidad ACID fuerte (contabilidad), datos estructurados, y soporte para JSONB.

**Decisión:** PostgreSQL 16 como base de datos principal y única.

**Consecuencias:**
- Positivas: Transaccionalidad ACID, madurez, PL/pgSQL, JSONB, búsqueda trigram, sin dependencias adicionales
- Negativas: Escalado vertical antes que horizontal, no nativa para schema-per-tenant
- Mitigación: Partitioning, índices adecuados, caching con Redis

### ADR-005: TypeScript (Node.js/NestJS) para backend

**Contexto:** Elección del lenguaje/framework para el backend.

**Decisión:** TypeScript con Node.js 20 LTS y NestJS 10.

**Consecuencias:**
- Positivas: Tipado fuerte, mismo lenguaje frontend/backend, ecosistema amplio, NestJS proporciona estructura modular
- Negativas: Node.js no es ideal para CPU intensivo (OCR), pero se delega a servicio Python
- Mitigación: Servicio OCR separado en Python/gRPC

### ADR-006: Next.js + React para frontend

**Contexto:** Elección del framework frontend con requisitos de PWA y modo offline.

**Decisión:** Next.js 14 con App Router, React, TailwindCSS, Service Workers.

**Consecuencias:**
- Positivas: SSR (SEO para landing pages), PWA out of the box, App Router moderno, TypeScript
- Negativas: Bundle size mayor que vanilla React, más complejidad que Create React App
- Mitigación: Code splitting, lazy loading, optimización de imágenes

### ADR-007: Autenticación con OAuth 2.0 + JWT

**Contexto:** Sistema de autenticación para usuarios finales y API.

**Decisión:** OAuth 2.0 con JWT (access + refresh tokens), bcrypt para contraseñas, Redis para sesiones.

**Consecuencias:**
- Positivas: Stateless (JWT), escalable, refresh tokens seguros, compatible con API pública
- Negativas: JWT no revocable individualmente (mitigado con Redis blacklist)
- Mitigación: Access tokens cortos (15 min), refresh tokens en Redis para invalidación

### ADR-008: Event Store en PostgreSQL (no BD separada)

**Contexto:** Almacenamiento de eventos de auditoría.

**Decisión:** Misma PostgreSQL, tabla `audit_events` con constraints de inmutabilidad, en lugar de Event Store específico (EventStoreDB, etc.).

**Consecuencias:**
- Positivas: Sin dependencias adicionales, consistencia transaccional con write model, backups unificados
- Negativas: No tiene las características avanzadas de EventStoreDB (proyecciones, subscriptions)
- Mitigación: PostgreSQL NOTIFY, Debezium para CDC si se necesita en V3+

### ADR-009: API pública con OpenAPI 3.1

**Contexto:** Exposición de API para desarrolladores externos y ecosistema.

**Decisión:** OpenAPI 3.1 specification, autenticación OAuth 2.0, rate limiting, documentación Swagger/Redoc.

**Consecuencias:**
- Positivas: Documentación interactiva, SDKs generables, estándar de la industria
- Negativas: Overhead de mantenimiento de especificación
- Mitigación: NestJS Swagger module genera especificación automáticamente desde decoradores

### ADR-010: Infraestructura SaaS multi-tenant

**Contexto:** Modelo de negocio SaaS con múltiples clientes (autónomos, empresas, gestorías).

**Decisión:** Shared database con tenant_id desde el día 1, preparado para Schema-per-Tenant en V2+.

**Consecuencias:**
- Positivas: Arquitectura preparada para SaaS desde MVP, aislamiento lógico
- Negativas: Riesgo de "noisy neighbor" en BD compartida
- Mitigación: Connection pooling, query optimization, caching, futura migración a schema-per-tenant

---

## 12. MATRIZ DE DEPENDENCIAS ENTRE MÓDULOS

| Módulo | Depende de | Dependencias de él |
|--------|------------|-------------------|
| 🟦 Users | - | Todos (auth) |
| 🟦 Accounts | Users | Transactions, Reconciliation |
| 🟦 Categories | Users | Transactions, Budgets, Reports |
| 🟦 Transactions | Users, Accounts, Categories | Documents, Reconciliation, Tax, Budgets, Reports, Audit, Dashboard |
| 🟦 Budgets | Users, Categories, Transactions | Reports, Dashboard |
| 🟦 Reconciliation | Users, Accounts, Transactions | Reports |
| 🟦 Tax | Users, Transactions | Reports, Audit |
| 🟦 Documents | Users, Transactions | - |
| 🟦 Reports | Users, Transactions, Budgets, Tax | Dashboard, Export |
| 🟦 Dashboard | Users, Transactions, Budgets, Reports | - |
| 🟦 Audit | Todos (escucha eventos) | - |
| 🟦 Multi-tenant | Users | Todos (desde V2) |

**Leyenda:** 🟦 = Módulo NestJS

### 12.1 Reglas de Dependencia

1. Los módulos pueden depender de interfaces de repositorio de otros módulos
2. Los módulos NO deben depender de implementaciones concretas de otros módulos
3. La comunicación entre módulos debe ser mediante eventos (Event Bus)
4. Prohibido el acceso directo a tablas de BD de otro módulo
5. Cada módulo es dueño de sus tablas en BD

---

## 13. OBSERVABILIDAD

### 13.1 Stack

| Componente | Tecnología | Función |
|-----------|-----------|---------|
| Logs | Winston + Loki | Logging estructurado centralizado |
| Métricas | Prometheus + Grafana | KPIs de negocio y sistema |
| Trazas | OpenTelemetry | Distributed tracing entre servicios |
| Alertas | Grafana Alerting | Notificaciones de incidencias |
| APM | OpenTelemetry + Jaeger | Rendimiento de transacciones |
| Uptime | UptimeRobot / Grafana | Monitorización de disponibilidad |

### 13.2 KPIs de Sistema Monitorizados

| Métrica | Alerta | Acción |
|---------|--------|--------|
| CPU > 80% | Warning | Auto-scaling, optimización |
| Memoria > 85% | Warning | Auto-scaling, memory leak check |
| API latency p95 > 400ms | Critical | Revisar queries, cache |
| Error rate > 1% | Critical | Rollback, incident response |
| Disk usage > 85% | Warning | Limpieza, archivo |
| DB connections > 80% | Critical | Pool tuning, scaling |
| 5xx errors > 0.1% | Critical | Incident response inmediato |

---

## 14. PLAN DE EVOLUCIÓN ARQUITECTÓNICA

### 14.1 MVP → V1 (Semanas 0-20)

```
Estado: Monolito Modular completo
- 1 instancia de backend
- 1 instancia de base de datos
- 1 instancia de Redis
- 1 instancia de MinIO
- Docker Compose en servidor único (t3.medium)
- Sin clustering
- Sin multi-AZ
```

### 14.2 V1 → V2 (Semanas 20-28)

```
Estado: Monolito Modular con escalado horizontal
- 2-3 instancias de backend (load balanced)
- 1 base de datos RDS (single instance, Multi-AZ standby)
- 1 Redis cluster
- 1 MinIO cluster (distributed mode)
- Kubernetes en 2 nodos
- Multi-AZ en BD
```

### 14.3 V2 → V3 (Semanas 28-36)

```
Estado: Monolito Modular con servicios especializados
- 3-5 instancias de backend
- Extracción de OCR Service a deployment separado
- Extracción de PDF Generation a deployment separado
- RDS con read replicas para dashboard/reports
- Redis cluster con persistencia
- K8s con 3-5 nodos
- Blue/Green deployment
```

### 14.4 V3+ (Futuro)

```
Estado: Posible transición a microservicios si escala lo requiere
- API Gateway → microservicio
- Reports → microservicio (CPU intensivo)
- OCR → microservicio (ya separado)
- Backend core → Monolito con posibilidad de extraer Tax y Reconciliation
```

---

## 15. CONCLUSIONES ARQUITECTÓNICAS

1. **Monolito Modular** es la decisión correcta para el momento del producto (MVP rápido, equipo pequeño, dominio complejo)
2. **Arquitectura Hexagonal + DDD** garantiza que el dominio contable-fiscal esté aislado y testeable
3. **CQRS** proporciona la separación necesaria para optimizar lecturas (dashboard, reportes) sin afectar escrituras
4. **Event Sourcing parcial** en auditoría cumple requisitos legales sin el overhead de eventosourcing completo
5. **Multi-tenant desde el día 1** en la capa de datos (tenant_id) evita refactors costosos
6. **PostgreSQL única** reduce la complejidad operativa inicial
7. **La deuda técnica se gestionará** mediante ADRs y revisiones arquitectónicas trimestrales