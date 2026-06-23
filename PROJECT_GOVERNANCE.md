# PROJECT GOVERNANCE - ROLES, RACI & GESTIÓN DE CAMBIOS

> **Proyecto:** ContaPro - Gestión Financiera Personal y Empresarial para España  
> **Versión:** 1.0.0  
> **Fecha:** 14 Junio 2026  
> **Autor:** CTO / Product Manager  
> **Estado:** Aprobado

---

## 1. ESTRUCTURA ORGANIZATIVA

### 1.1 Órganos de Gobierno

```
┌─────────────────────────────────────────────────────────┐
│                   STEERING COMMITTEE                      │
│  (CTO, Product Manager, Software Architect, Tech Lead)    │
│  Reunión: Semanal • Decisiones estratégicas              │
├─────────────────────────────────────────────────────────┤
│                                                           │
│  ┌─────────────────┐  ┌─────────────────┐                │
│  │  TECH COMMITTEE  │  │  PRODUCT BOARD   │                │
│  │ (Tech Lead,      │  │ (Product Manager,│                │
│  │  Developers)     │  │  UX, Stakeholder)│                │
│  │ Reunión: Diaria  │  │ Reunión: Quincenal              │
│  │ Decisiones       │  │ Decisiones de                    │
│  │ técnicas         │  │ producto/features                │
│  └─────────────────┘  └─────────────────┘                │
│                                                           │
│  ┌─────────────────┐  ┌─────────────────┐                │
│  │  QA COMMITTEE   │  │  SECURITY BOARD  │                │
│  │ (QA Lead,       │  │ (Security Lead,  │                │
│  │  Developers)    │  │  DevOps, CTO)    │                │
│  │ Reunión: Por     │  │ Reunión: Mensual │                │
│  │ sprint           │  │ Decisiones de    │                │
│  │ Decisiones de    │  │ seguridad        │                │
│  │ calidad          │  │                  │                │
│  └─────────────────┘  └─────────────────┘                │
└─────────────────────────────────────────────────────────┘
```

### 1.2 Roles y Responsabilidades

| Rol | Titular | Responsabilidades Clave |
|-----|---------|------------------------|
| **CTO** | TBD | Visión técnica, estrategia, stack, governance |
| **Product Manager** | TBD | Roadmap, requisitos, priorización, stakeholders |
| **Software Architect** | TBD | Arquitectura, ADRs, estándares, deuda técnica |
| **Tech Lead (Backend)** | TBD | Implementación backend, code review, mentoría |
| **Tech Lead (Frontend)** | TBD | Implementación frontend, UX técnico, PWA |
| **QA Lead** | TBD | Estrategia de testing, calidad, CI/CD quality gates |
| **DevOps Engineer** | TBD | Infraestructura, CI/CD, monitorización, SRE |
| **Security Engineer** | TBD | Seguridad, ENS, OWASP, pentest, threat modeling |
| **UX/UI Designer** | TBD | Diseño de interfaz, prototipado, research |
| **Legal & Compliance** | TBD | GDPR, LOPDGDD, ENS legal, contratos |
| **Technical Writer** | TBD | Documentación técnica, API docs, runbooks |
| **Backend Developer (3x)** | TBD | Implementación de módulos backend |
| **Frontend Developer (2x)** | TBD | Implementación de componentes frontend |

---

## 2. MATRIZ RACI

### 2.1 Por Área de Decisión

| Decisión / Actividad | CTO | PM | Architect | Tech Lead | QA Lead | DevOps | Security | Legal |
|---------------------|-----|----|-----------|-----------|---------|--------|----------|-------|
| **Visión del Producto** | C | R | C | I | I | I | I | C |
| **Roadmap** | A | R | C | C | I | I | I | I |
| **Priorización de Features** | C | R | C | C | C | I | C | I |
| **Arquitectura Técnica** | C | I | R | C | I | C | C | I |
| **Stack Tecnológico** | A | I | R | C | I | C | C | I |
| **ADR (Architecture Decision)** | A | I | R | C | I | C | C | I |
| **Estrategia de Testing** | I | I | C | C | R | I | I | I |
| **CI/CD Pipeline** | I | I | I | C | C | R | C | I |
| **Seguridad / ENS** | A | I | C | C | I | C | R | C |
| **Cumplimiento Legal** | A | I | I | I | I | I | C | R |
| **Calidad / Release** | A | C | I | C | R | C | C | I |
| **Gestión de Riesgos** | R | C | C | C | C | C | C | C |
| **Presupuesto/Recursos** | R | C | I | I | I | C | I | I |
| **Comunicación Externa** | A | R | I | I | I | I | I | C |

**Leyenda:** R = Responsable (hace) • A = Accountable (aprueba) • C = Consulted (consulta previa) • I = Informed (informado posterior)

### 2.2 Por Proceso

| Proceso | R | A | C | I |
|---------|---|---|---|---|
| **Planificación de Sprint** | Tech Lead | PM | Developers | CTO |
| **Code Review** | Developer | Tech Lead | Architect | - |
| **Release Decision** | QA Lead | CTO + PM | Todos | Todos |
| **Incident Response** | On-call | Tech Lead | DevOps, Security | PM |
| **Cambio de Scope** | PM | Steering Committee | Architect, Tech Lead | Todos |
| **Contratación** | Hiring Manager | CTO + PM | Team | - |
| **Formación** | Tech Lead | CTO | Developers | PM |

---

## 3. GESTIÓN DE CAMBIOS

### 3.1 Tipos de Cambio

| Tipo | Descripción | Proceso | Aprobación |
|------|-------------|---------|------------|
| **CRITICAL** | Cambio en arquitectura, stack, ENS, seguridad | Comité de Arquitectura + Seguridad | CTO + Security Lead |
| **MAJOR** | Nueva feature mayor, cambio en API, cambio en BD | Comité Técnico | Tech Lead + Architect |
| **MINOR** | Feature menor, bug fix, mejora UI | Code Review | Tech Lead |
| **PATCH** | Hotfix crítico, vulnerabilidad | Proceso rápido | Tech Lead + QA Lead |

### 3.2 Proceso de Solicitud de Cambio (Change Request)

```
1. SOLICITUD
   ├── Quien: Cualquier miembro del equipo
   ├── Formato: Issue en GitHub con label "change-request"
   └── Contenido: Descripción, motivo, impacto, alternativa

2. TRIAGE (24h)
   ├── Quien: PM + Tech Lead
   ├── Clasificar tipo: CRITICAL | MAJOR | MINOR | PATCH
   └── Asignar prioridad

3. EVALUACIÓN (según tipo)
   ├── Técnica: Impacto en arquitectura, deuda técnica, rendimiento
   ├── Producto: Impacto en roadmap, usuarios, negocio
   ├── Seguridad: Impacto en seguridad, ENS
   └── Legal: Impacto en cumplimiento, GDPR

4. DECISIÓN
   ├── Aprobado → Añadir a backlog / sprint actual
   ├── Rechazado → Documentar motivo
   └── Diferido → Re-evaluar en próxima revisión

5. IMPLEMENTACIÓN
   ├── Feature branch desde develop
   ├── PR con referencia al Change Request
   └── Testing específico del cambio

6. CIERRE
   ├── Documentar en ADR si aplica (cambios CRITICAL)
   ├── Actualizar documentación
   └── Comunicar al equipo
```

### 3.3 Cambios CRITICAL - Lista de Verificación

Antes de aprobar un cambio CRITICAL:

- [ ] ADR documentado y revisado por el equipo
- [ ] Evaluación de impacto en seguridad realizada
- [ ] Impacto en ENS evaluado
- [ ] Impacto en GDPR/LOPDGDD evaluado
- [ ] Prueba de concepto realizada (si aplica)
- [ ] Plan de migración/rollback documentado
- [ ] Coste estimado (tiempo, infraestructura)
- [ ] Comunicación a stakeholders

---

## 4. GESTIÓN DE RIESGOS

### 4.1 Proceso de Gestión de Riesgos

```
IDENTIFICAR → ANALIZAR → EVALUAR → TRATAR → MONITOREAR
    │           │          │         │          │
    ▼           ▼          ▼         ▼          ▼
  Registro   Probabilidad  Matriz   Mitigación  Revisión
  continuo   + Impacto     Riesgo   + Plan      periódica
```

### 4.2 Registro de Riesgos

| # | Riesgo | Prob | Impacto | Nivel | Dueño | Mitigación | Plan B | Estado |
|---|--------|------|---------|-------|-------|-----------|--------|--------|
| R-01 | Complejidad fiscal retrasa desarrollo | Alta | Alto | 🔴 | PM | Asesor fiscal externo, priorizar IVA simple | Extender sprint | Activo |
| R-02 | Cambios normativos (ENS, GDPR) | Media | Alto | 🟡 | Legal | Arquitectura configurable, monitorizar BOE | Actualización rápida | Activo |
| R-03 | Fuga de datos financieros | Baja | Crítico | 🟡 | Security | Cifrado E2E, auditoría, pentest | Notificar AEPD, plan de brecha | Activo |
| R-04 | Baja adopción de usuarios | Media | Alto | 🟡 | PM | UX research, beta cerrada, feedback loop | Pivotar precio/funcionalidad | Activo |
| R-05 | Dependencia de servicios cloud | Baja | Medio | 🟢 | DevOps | Multi-AZ, backups, DR plan | Migrar a otro provider | Activo |
| R-06 | Rotación de personal clave | Baja | Alto | 🟡 | CTO | Documentación, pair programming, knowledge sharing | Contratar externo | Activo |
| R-07 | Costes infraestructura superiores | Media | Medio | 🟡 | DevOps | Monitorización de costes, auto-scaling | Optimizar recursos | Activo |
| R-08 | Problemas con integración PSD2 | Media | Medio | 🟡 | Tech Lead | Empezar con importación manual, PSD2 en V3 | Mantener importación manual | Activo |
| R-09 | Competidores copian funcionalidades | Alta | Medio | 🟡 | PM | Diferenciación en ENS, PWA offline, precio | Innovación continua | Activo |
| R-10 | Retraso en certificación ENS | Media | Alto | 🟡 | Security | Iniciar proceso temprano, asesor ENS externo | Certificación en V2 | Activo |

### 4.3 Matriz de Riesgos

```
Impacto
  │
  │  CRITICAL    ● R-03
  │  HIGH        ● R-01  ● R-04, R-06
  │  MEDIUM      ● R-05  ● R-02, R-07, R-08, R-09, R-10
  │  LOW         
  │
  └───────────────────────────────── Probabilidad
     LOW       MEDIUM      HIGH
```

---

## 5. GESTIÓN DE VERSIONES

### 5.1 Semantic Versioning

```
MAJOR.MINOR.PATCH
  │      │      └── PATCH: Bug fixes, hotfixes (v1.0.1)
  │      └──────── MINOR: New features, no breaking changes (v1.1.0)
  └─────────────── MAJOR: Breaking changes (v2.0.0)
```

### 5.2 Release Cycle

| Tipo | Frecuencia | Ejemplo | Proceso |
|------|-----------|---------|---------|
| **Major** | Cada 8-10 semanas | v1.0.0 → v2.0.0 | Release branch, full QA, UAT |
| **Minor** | Cada 2-4 semanas | v1.0.0 → v1.1.0 | Feature freeze, QA, staging |
| **Patch** | Según necesidad | v1.0.0 → v1.0.1 | Hotfix branch, CI rápido |
| **Hotfix** | Crítico/urgente | v1.0.0 → v1.0.1 | Emergencia, bypass QA parcial |

### 5.3 Release Process

```
1. FEATURE FREEZE (3 días antes de release)
   ├── No se aceptan nuevas features
   ├── Solo bug fixes y documentación
   └── Congelar traducciones

2. RELEASE CANDIDATE
   ├── Crear release branch: release/vX.Y.Z
   ├── Ejecutar test suite completo
   ├── Performance tests
   ├── Security scan
   ├── Smoke tests en staging
   └── CHANGELOG actualizado

3. QA VALIDATION
   ├── Regression testing
   ├── E2E tests críticos
   ├── UAT (User Acceptance Testing) con stakeholders
   └── Aprobación QA Lead

4. RELEASE SIGN-OFF
   ├── PM: funcionalidades completadas
   ├── Tech Lead: código listo
   ├── QA Lead: calidad aceptable
   ├── Security: sin vulnerabilidades críticas
   └── CTO: aprobación final

5. DEPLOYMENT
   ├── Tag: vX.Y.Z
   ├── Deploy a producción (ventana: martes/jueves 10-12am)
   ├── Smoke tests post-deploy
   ├── Monitorización 30 min
   └── Notificar al equipo

6. POST-RELEASE
   ├── Retrospectiva
   ├── Actualizar ROADMAP.md
   ├── Cerrar milestone en GitHub
   └── Planificar siguiente release
```

### 5.4 Rollback Plan

```yaml
rollback_plan:
  trigger:
    - Error 5xx > 1% tras deploy
    - Performance degradation > 50%
    - Critical bug descubierto post-deploy
  
  steps:
    1. Tag current version as failed
    2. Rollback to previous version: `git revert HEAD && git push`
    3. Docker: deploy previous image tag
    4. Database: run rollback migration if needed
    5. Smoke tests to confirm rollback
    6. Notify team in Slack
  
  time_goal: "Recovery < 15 min"
```

---

## 6. COMUNICACIONES

### 6.1 Canales y Frecuencia

| Reunión | Frecuencia | Duración | Asistentes | Propósito |
|---------|-----------|----------|------------|-----------|
| **Daily Standup** | Diaria | 15 min | Todo el equipo | Qué hice, qué haré, blockers |
| **Sprint Planning** | Quincenal | 2h | Equipo desarrollo + PM | Planificar sprint |
| **Sprint Review** | Quincenal | 1h | Todo el equipo + stakeholders | Demo de lo completado |
| **Sprint Retro** | Quincenal | 1h | Equipo desarrollo | Mejora continua |
| **Tech Committee** | Semanal | 1h | Tech Lead, Architect, Devs | Decisiones técnicas |
| **Product Board** | Quincenal | 1h | PM, UX, CTO | Revisión de roadmap |
| **Security Board** | Mensual | 1h | Security, DevOps, CTO | Seguridad y cumplimiento |
| **Steering Committee** | Semanal | 30min | CTO, PM, Architect, Tech Lead | Decisiones estratégicas |
| **1:1 con manager** | Semanal | 30min | Manager + report | Crecimiento, feedback |

### 6.2 Herramientas de Comunicación

| Herramienta | Propósito |
|------------|-----------|
| Slack | Comunicación diaria, alertas, notificaciones |
| GitHub | Issues, PRs, code review, project boards |
| Notion / Confluence | Documentación, wiki, knowledge base |
| Linear / Jira | Sprint management, issue tracking |
| Google Meet | Videollamadas, dailies, demos |
| Miro | Diagramas, retrospectivas, brainstorming |

---

## 7. ESTÁNDARES DEL EQUIPO

### 7.1 Código de Conducta

Ver [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)

### 7.2 Expectativas del Equipo

- **Horario:** Flexible, con superposición 10:00-14:00 CET
- **Disponibilidad:** Responder en Slack en < 4h en horario laboral
- **On-call:** Rotación semanal para incidentes SEV-1/SEV-2
- **Vacaciones:** Mínimo 2 semanas de preaviso, coordinación con el equipo
- **Formación:** 4h/semana dedicadas a aprendizaje

### 7.3 Toma de Decisiones

| Tipo de Decisión | Método |
|-----------------|--------|
| **Técnicas (no críticas)** | RFC (Request for Comments) → Decisión del Tech Lead |
| **Técnicas (críticas)** | ADR → Steering Committee |
| **De producto** | Product Board |
| **Estratégicas** | Steering Committee |
| **Por desacuerdo** | Escalar a CTO, cuyo voto es decisorio |

---

## 8. MÉTRICAS DE EQUIPO

| Métrica | Objetivo | Frecuencia |
|---------|----------|------------|
| Velocity (story points/sprint) | Estabilizar tras 3 sprints | Por sprint |
| Bug rate (bugs/feature) | < 0.5 | Por release |
| Code review time | < 24h | Continuo |
| PR merge time (desde creación) | < 48h | Continuo |
| Deploy frequency | ≥ 1/semana | Continuo |
| MTTR (Mean Time to Resolve) | < 4h | Por incidente |
| Change failure rate | < 5% | Por release |
| Employee NPS | ≥ 50 | Trimestral |
| Sprint predictability | ≥ 80% | Por sprint |

---

## 9. ONBOARDING DE NUEVOS MIEMBROS

### 9.1 Plan de Onboarding (5 días)

| Día | Actividades | Responsable |
|-----|-------------|-------------|
| **Día 1** | Setup local, leer documentación, conocer al equipo | Tech Lead |
| **Día 2** | PRD, arquitectura, estándares, contribuir a docs | Tech Lead |
| **Día 3** | Primer task guiado (bug fácil), familiarizarse con CI | Mentor asignado |
| **Día 4** | Segundo task, code review de PR existente, pair programming | Mentor |
| **Día 5** | Task independiente, demo al equipo, feedback | Todo el equipo |

### 9.2 Checklist de Onboarding

- [ ] Acceso a GitHub (repo + teams)
- [ ] Acceso a Slack (canales: general, dev, alerts)
- [ ] Acceso a herramientas: Linear, Notion, Figma
- [ ] Entorno de desarrollo local funcionando
- [ ] Leer README.md y CONTRIBUTING.md
- [ ] Leer MASTER_INDEX.md y documentos clave
- [ ] Revisión de seguridad (contraseñas, MFA)
- [ ] Asignación de mentor
- [ ] Primer PR mergeado
- [ ] Revisión de 30 días

---

## 10. DESPEDIDA Y TRANSFERENCIA DE CONOCIMIENTO

Cuando un miembro del equipo se marcha:

1. **Preaviso:** Mínimo 2 semanas
2. **Transferencia:** Documentar tareas en progreso, PRs abiertos
3. **Handover:** Sesiones de transferencia con el equipo
4. **Documentación:** Actualizar documentación técnica
5. **Accesos:** Revocar accesos el último día
6. **Entrevista de salida:** Feedback anónimo

---

## 11. GESTIÓN DE CONFLICTOS

| Tipo | Primer paso | Segundo paso | Tercer paso |
|------|-------------|-------------|-------------|
| Técnico | Discusión en PR/issue | RFC al Tech Lead | Decisión de Architect/CTO |
| Prioridades | Discusión con PM | Product Board | Steering Committee |
| Interpersonal | 1:1 con manager | Mediación con RRHH | Escalar a dirección |
| Calidad vs Velocidad | QA + Tech Lead | Steering Committee | Decisión CTO |