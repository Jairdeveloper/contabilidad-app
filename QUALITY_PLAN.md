# QUALITY PLAN - ISO 9001, TESTING & CI/CD

> **Proyecto:** ContaPro - Gestión Financiera Personal y Empresarial para España  
> **Versión:** 1.0.0  
> **Fecha:** 14 Junio 2026  
> **Autor:** QA Lead  
> **Estado:** Aprobado

---

## 1. OBJETIVOS DE CALIDAD

| Objetivo | Métrica | Meta | Frecuencia |
|----------|---------|------|------------|
| Cobertura unitaria | % líneas cubiertas | ≥ 85% | Cada PR |
| Cobertura integración | % líneas cubiertas | ≥ 70% | Cada release |
| Defectos en producción | Severidad crítica+alta | 0 | Continuo |
| Tiempo de respuesta API | Percentil 95 | < 200ms | Diario |
| Tasa de fallos en CI | % builds fallidos | < 5% | Por build |
| Tiempo de reparación (MTTR) | Horas | < 4h | Por incidente |
| Vulnerabilidades críticas | Número | 0 | Continuo |
| Code Smells (SonarQube) | Número | < 10 | Por sprint |
| Deuda técnica | % ratio | < 5% | Cada release |

---

## 2. PIRÁMIDE DE TESTING

```
                    ┌────────────┐
                    │    E2E     │  ← 5% del esfuerzo
                    │  (Cypress) │     Flujos críticos
                    └─────┬──────┘
                          │
                    ┌─────▼──────┐
                    │  INTEGRATION│  ← 20% del esfuerzo
                    │  (Supertest)│     API + DB
                    └─────┬──────┘
                          │
                    ┌─────▼──────┐
                    │   UNIT     │  ← 75% del esfuerzo
                    │  (Jest)    │     Dominio puro
                    └────────────┘
```

---

## 3. ESTRATEGIA DE TESTING POR CAPA

### 3.1 Unit Testing (Jest)

**Stack:** Jest + ts-jest  
**Objetivo:** 85% cobertura mínima  
**Foco:** Domain layer (entidades, value objects, domain services)

```
Cobertura esperada por capa:
├── Domain Layer:     ≥ 95%  (CRÍTICO - lógica de negocio)
├── Application Layer: ≥ 85% (commands, queries, handlers)
├── Infrastructure:   ≥ 60%  (adapters, controladores)
└── Frontend:         ≥ 70%  (componentes, hooks, utils)
```

#### Reglas de Unit Testing

1. **No mockear lo que no posees** — Solo mockear interfaces de puertos (repository, event bus)
2. **Una aserción por test conceptual** — Un test verifica un comportamiento
3. **Nombrar tests como:** `[módulo] - [acción] - [escenario] - [resultado esperado]`
4. **Categorizar tests:** `@unit`, `@integration`, `@e2e`
5. **No testear implementación, testear comportamiento**

#### Ejemplos de Tests Unitarios

```typescript
// 📁 tests/unit/modules/transactions/domain/transaction.entity.spec.ts

describe('Transaction Entity - @unit', () => {
  describe('create()', () => {
    it('should create a valid expense transaction', () => {
      const transaction = Transaction.create({
        amount: Money.create(100, 'EUR'),
        type: TransactionType.EXPENSE,
        accountId: AccountId.generate(),
        categoryId: CategoryId.generate(),
        userId: UserId.generate(),
        description: 'Compra material oficina',
        date: new Date('2026-06-01'),
      });
      
      expect(transaction.isExpense()).toBe(true);
      expect(transaction.amount.getValue()).toBe(100);
      expect(transaction.status).toBe(TransactionStatus.PENDING);
    });

    it('should throw error for negative amount', () => {
      expect(() => {
        Transaction.create({
          amount: Money.create(-100, 'EUR'),
          type: TransactionType.INCOME,
          accountId: AccountId.generate(),
          categoryId: CategoryId.generate(),
          userId: UserId.generate(),
          description: 'Invalid',
          date: new Date(),
        });
      }).toThrow(DomainError);
    });

    it('should calculate split totals correctly', () => {
      const transaction = Transaction.createWithSplit({
        amount: Money.create(200, 'EUR'),
        type: TransactionType.EXPENSE,
        accountId: AccountId.generate(),
        userId: UserId.generate(),
        splits: [
          { categoryId: 'cat-1', amount: 120 },
          { categoryId: 'cat-2', amount: 80 },
        ],
        date: new Date(),
      });
      
      expect(transaction.getSplitTotal()).toBe(200);
      expect(transaction.splits).toHaveLength(2);
    });
  });
});
```

### 3.2 Integration Testing (Supertest + TestContainers)

**Stack:** Supertest + TestContainers (PostgreSQL)  
**Objetivo:** 70% cobertura mínima  
**Foco:** Application layer (commands, queries con infraestructura real)

```
Tests de integración por módulo:
├── Auth:    Registro, login, refresh token, rate limiting
├── Accounts: CRUD, balance calculation
├── Transactions: CRUD, splits, recurring
├── Reconciliation: CSV import, auto-matching
├── Tax:  Modelo 303 calculation, Model 130
├── Documents: Upload, OCR, search
└── Audit: Event recording, immutability
```

#### Configuración de Integration Testing

```typescript
// 📁 tests/integration/setup.ts
import { Test, TestingModule } from '@nestjs/testing';
import { AppModule } from '../../src/app.module';
import { PrismaService } from '../../src/shared/infrastructure/database/prisma.service';

describe('Transactions Integration - @integration', () => {
  let app: INestApplication;
  let prisma: PrismaService;

  beforeAll(async () => {
    const moduleFixture: TestingModule = await Test.createTestingModule({
      imports: [AppModule],
    }).compile();

    app = moduleFixture.createNestApplication();
    prisma = app.get(PrismaService);
    
    // Usar BD de test con TestContainers
    process.env.DATABASE_URL = await startPostgresContainer();
    
    await app.init();
  });

  afterAll(async () => {
    await app.close();
  });

  describe('POST /api/transactions', () => {
    it('should create a transaction and return 201', async () => {
      const response = await request(app.getHttpServer())
        .post('/api/transactions')
        .set('Authorization', `Bearer ${testToken}`)
        .send({
          amount: 150.50,
          type: 'expense',
          accountId: testAccountId,
          categoryId: testCategoryId,
          description: 'Test transaction',
          date: '2026-06-14',
        })
        .expect(201);

      expect(response.body).toHaveProperty('id');
      expect(response.body.amount).toBe(150.50);
      expect(response.body.type).toBe('expense');
      
      // Verificar que se creó en BD
      const dbTransaction = await prisma.transaction.findUnique({
        where: { id: response.body.id },
      });
      expect(dbTransaction).not.toBeNull();
      
      // Verificar que se creó evento de auditoría
      const auditEvent = await prisma.auditEvent.findFirst({
        where: { aggregateId: response.body.id },
      });
      expect(auditEvent).not.toBeNull();
      expect(auditEvent.eventType).toBe('TransactionCreated');
    });
  });
});
```

### 3.3 E2E Testing (Cypress)

**Stack:** Cypress + Cypress Cloud  
**Objetivo:** Cubrir flujos críticos de usuario  
**Foco:** Happy paths + errores comunes

```
Flujos E2E a testear:
├── Registro → Login → Dashboard
├── Crear cuenta → Crear transacción → Ver en dashboard
├── Crear gasto → Subir factura → Ver documento asociado
├── Importar CSV → Conciliar → Ver informe
├── Crear presupuesto → Superar límite → Ver alerta
├── Generar Modelo 303 → Exportar PDF → Descargar
├── Invitar usuario → Asignar rol → Ver permisos
├── Modo offline → Crear transacción → Sincronizar
└── API key → Autenticar → Rate limiting
```

#### Configuración E2E

```typescript
// 📁 e2e/cypress/e2e/transactions.cy.ts

describe('Transactions E2E', () => {
  beforeEach(() => {
    cy.login('test@example.com', 'password123');
    cy.visit('/dashboard');
  });

  it('should create an expense transaction and show in dashboard', () => {
    // Click en quick-add
    cy.get('[data-cy=quick-add]').click();
    
    // Rellenar formulario
    cy.get('[data-cy=transaction-type]').select('expense');
    cy.get('[data-cy=transaction-amount]').type('75.50');
    cy.get('[data-cy=transaction-category]').select('Alimentación');
    cy.get('[data-cy=transaction-account]').select('Cuenta Principal');
    cy.get('[data-cy=transaction-description]').type('Compra semanal');
    
    // Guardar
    cy.get('[data-cy=save-transaction]').click();
    
    // Verificar en dashboard
    cy.get('[data-cy=recent-transactions]').should('contain', 'Compra semanal');
    cy.get('[data-cy=expense-total]').should('contain', '75.50');
  });

  it('should show validation errors for invalid data', () => {
    cy.get('[data-cy=quick-add]').click();
    cy.get('[data-cy=save-transaction]').click();
    
    cy.get('[data-cy=error-amount]').should('be.visible');
    cy.get('[data-cy=error-category]').should('be.visible');
  });
});
```

### 3.4 Performance Testing (k6)

**Stack:** k6 + Grafana k6 Cloud  
**Frecuencia:** Cada release + mensual

```javascript
// 📁 tests/performance/transactions.k6.js
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '2m', target: 50 },   // Ramp up
    { duration: '5m', target: 100 },  // Load test
    { duration: '2m', target: 200 },  // Stress peak
    { duration: '2m', target: 0 },    // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<200'],
    http_req_failed: ['rate<0.01'],
  },
};

export default function () {
  const res = http.get(`${__ENV.API_URL}/api/transactions?page=1&limit=20`, {
    headers: { Authorization: `Bearer ${__ENV.TOKEN}` },
  });
  
  check(res, {
    'status is 200': (r) => r.status === 200,
    'response time < 200ms': (r) => r.timings.duration < 200,
  });
  
  sleep(1);
}
```

### 3.5 Security Testing

| Tipo | Herramienta | Frecuencia | Integración |
|------|------------|------------|-------------|
| SAST | SonarQube + ESLint security | Cada PR | CI |
| SCA | Snyk / Dependabot | Cada PR + diario | CI + GitHub |
| Secrets | GitLeaks | Cada push | Pre-commit hook |
| Container | Trivy | Cada build | CI |
| DAST | OWASP ZAP | Mensual + release | Pipeline separado |
| Pentest | Externo | Trimestral | Manual |

### 3.6 Mutation Testing (Stryker)

**Stack:** Stryker Mutator  
**Frecuencia:** Mensual (release candidates)  
**Objetivo:** Score de mutación ≥ 80%

```bash
# Configuración Stryker
npx stryker run --mutate "src/modules/**/domain/**/*.ts" \
  --testRunner "jest" \
  --thresholds.high 80 \
  --thresholds.low 60
```

---

## 4. ESTRATEGIA CI/CD

### 4.1 Pipeline CI (por PR)

```mermaid
graph LR
    A[PR Created] --> B[Lint & Format]
    B --> C[Type Check]
    C --> D[Unit Tests]
    D --> E{Build}
    E --> F[SonarQube]
    F --> G{Code Quality Gate}
    G -->|PASS| H[Build Docker]
    G -->|FAIL| I[Block PR]
    H --> J[Publish to Registry]
    J --> K[Deploy to Staging]
    K --> L[Integration Tests]
    L --> M[E2E Tests]
    M --> N[Performance Tests]
    N --> O[Security Scan]
    O -->|PASS| P[PR Ready for Review]
    O -->|FAIL| I
```

### 4.2 Pipeline CD (por merge a main)

```mermaid
graph LR
    A[Merge to main] --> B[Build & Tag]
    B --> C[Run Full Test Suite]
    C --> D[SonarQube Quality Gate]
    D --> E[Build Docker Images]
    E --> F[Push to Registry]
    F --> G[Deploy to Staging]
    G --> H[Smoke Tests]
    H --> I[Deploy to Production]
    I --> J[Health Check]
    J --> K[Monitor for 15 min]
    K --> L{Success?}
    L -->|Yes| M[Slack Notification]
    L -->|No| N[Auto-rollback]
```

### 4.3 GitHub Actions Workflow

```yaml
# 📁 .github/workflows/ci.yml
name: CI Pipeline

on:
  pull_request:
    branches: [main, develop]
  push:
    branches: [main, develop]

jobs:
  quality:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
          POSTGRES_DB: test
        ports:
          - 5432:5432
      redis:
        image: redis:7
        ports:
          - 6379:6379

    steps:
      - uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Lint & Format
        run: |
          npm run lint
          npm run format:check

      - name: Type Check
        run: npm run typecheck

      - name: Unit Tests
        run: npm run test:unit -- --coverage

      - name: Integration Tests
        run: npm run test:integration -- --coverage
        env:
          DATABASE_URL: postgresql://test:test@localhost:5432/test
          REDIS_URL: redis://localhost:6379

      - name: SonarQube Scan
        uses: sonarsource/sonarqube-scan-action@v2
        with:
          args: >
            -Dsonar.qualitygate.wait=true
            -Dsonar.coverage.exclusions=**/*.spec.ts,**/*.test.ts

      - name: Build
        run: npm run build

      - name: Security Scan
        run: |
          npm audit --audit-level=high
          npx snyk test --severity-threshold=high

      - name: Upload Coverage
        uses: codecov/codecov-action@v3
        with:
          files: ./coverage/lcov.info

  deploy-staging:
    needs: quality
    if: github.ref == 'refs/heads/develop'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Build Docker
        run: docker build -t contapro:${{ github.sha }} .
      
      - name: Deploy to Staging
        run: |
          docker tag contapro:${{ github.sha }} ${{ secrets.REGISTRY }}/contapro:${{ github.sha }}
          docker push ${{ secrets.REGISTRY }}/contapro:${{ github.sha }}
          # SSH into staging server and deploy
          ssh ${{ secrets.STAGING_HOST }} "cd /opt/contapro && docker compose pull && docker compose up -d"
```

---

## 5. ESTRATEGIA DE PRUEBAS POR EPIC

| Epic | Unit | Integration | E2E | Performance | Security |
|------|------|-------------|-----|-------------|----------|
| E1: Fundación | - | Base de datos | - | - | - |
| E2: MVP | 90% | 75% | ✅ Flujos core | ✅ Dashboard | ✅ Auth |
| E3: V1 | 85% | 70% | ✅ IVA, conciliación | ✅ Import CSV | ✅ Auditoría |
| E4: V2 | 85% | 70% | ✅ Multiusuario | ✅ Informes | ✅ FULL ENS |
| E5: V3 | 80% | 65% | ✅ API, webhooks | ✅ API stress | ✅ FULL |

---

## 6. AMBIENTES DE PRUEBA

| Ambiente | Propósito | Configuración | Datos |
|----------|-----------|---------------|-------|
| **Local** | Desarrollo | Docker Compose, BD local | Seeds de test |
| **Dev** | Integración continua | K8s 1 nodo, BD compartida | Anónimos sintéticos |
| **Staging** | Pre-producción | K8s 2 nodos, replica set | Copia anonimizada prod |
| **Production** | Producción | K8s multi-AZ, HA | Datos reales |
| **DR** | Disaster recovery | Región secundaria | Réplica asíncrona |

---

## 7. GESTIÓN DE DEFECTOS

### 7.1 Severidad de Defectos

| Severidad | Descripción | Tiempo de respuesta | Tiempo de resolución |
|-----------|-------------|---------------------|---------------------|
| 🔴 **Crítico** | Imposibilidad de usar el sistema, pérdida de datos | < 1h | < 4h |
| 🟠 **Alto** | Funcionalidad principal no disponible | < 4h | < 24h |
| 🟡 **Medio** | Funcionalidad secundaria afectada, workaround existe | < 24h | < 72h |
| 🟢 **Bajo** | Problema estético, mejora menor | < 1 semana | Próximo sprint |

### 7.2 Flujo de Defectos

```
Nuevo → Triaje → Aceptado → Asignado → En progreso → Resuelto → Verificado → Cerrado
                              │                                          │
                              └→ Rechazado (no es defecto)              └→ Reabierto
```

---

## 8. MÉTRICAS DE CALIDAD (DASHBOARD)

```mermaid
graph TB
    subgraph "Quality Dashboard"
        A[Code Coverage: 87%]
        B[Tests Passing: 1,234/1,250]
        C[SonarQube Quality Gate: PASSED]
        D[Vulnerabilities: 0 Critical]
        E[Duplication: 2.3%]
        F[Technical Debt: 4.1%]
        G[Build Time: 12min 34s]
        H[Integration Tests: 98% Pass]
    end
    
    A --> I[Quality Badge: ✅]
    B --> I
    C --> I
    D --> I
    I --> J[Release Candidate: Approved]
    E --> K[Need Refactor: Backend]
```

---

## 9. DOCUMENTACIÓN DE CALIDAD

| Documento | Propósito | Responsable | Actualización |
|-----------|-----------|-------------|---------------|
| Test Plan | Estrategia de testing por release | QA Lead | Por release |
| Test Cases | Casos de prueba detallados | QA Engineer | Por sprint |
| Test Report | Resultados de ejecución | QA Lead | Por release |
| Traceability Matrix | Requisitos ↔ Tests | QA Lead | Por release |
| Bug Report | Lista de defectos activos | Todos | Diario |
| Performance Report | Resultados de load tests | QA Lead | Mensual |
| Security Report | Resultados de seguridad | Security Lead | Trimestral |

---

## 10. DEFINICIÓN DE "DONE" (DoD) EXTENDIDA

### Criterios para considerar una tarea "Done"

- [ ] Código implementado y mergeado a develop
- [ ] Tests unitarios escritos (cobertura ≥ 85%)
- [ ] Tests de integración para casos críticos
- [ ] Sin vulnerabilidades críticas/altas
- [ ] SonarQube Quality Gate pasado
- [ ] Code review aprobado por al menos 1 desarrollador
- [ ] Documentación técnica actualizada (README, JSDoc)
- [ ] Feature flag configurada si aplica
- [ ] Sin regresiones en tests existentes

### Criterios para release

- [ ] Todas las features planificadas completadas
- [ ] Cobertura de tests ≥ 85% (unit) + ≥ 70% (integration)
- [ ] Performance tests pasados (p95 < 200ms)
- [ ] Security scan sin vulnerabilidades críticas
- [ ] Pentest externo realizado (si aplica)
- [ ] Smoke tests en staging pasados
- [ ] CHANGELOG.md actualizado
- [ ] Release branch creado y etiquetado
- [ ] Rollback plan documentado
- [ ] Aprobación del Product Manager + Tech Lead