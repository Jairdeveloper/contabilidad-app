# PRODUCT REQUIREMENTS DOCUMENT (PRD)

> **Proyecto:** ContaPro - Gestión Financiera Personal y Empresarial para España  
> **Versión:** 1.0.0  
> **Fecha:** 14 Junio 2026  
> **Autor:** Equipo de Producto  
> **Estado:** Aprobado

---

## 1. OBJETIVOS DEL PRODUCTO

### 1.1 Visión
Convertirnos en la plataforma de gestión financiera integral líder en España, ofreciendo una solución única que cubra desde la contabilidad personal básica hasta la gestión fiscal avanzada para autónomos y pequeñas empresas, con cumplimiento normativo español completo.

### 1.2 Misión
Democratizar el acceso a herramientas de contabilidad profesionales, eliminando la complejidad y los costes elevados de las soluciones tradicionales, permitiendo a cualquier persona o negocio gestionar sus finanzas de manera eficiente, segura y conforme a la legislación española.

### 1.3 Objetivos Estratégicos

| # | Objetivo | KPI | Meta |
|---|----------|-----|------|
| O1 | Lanzar MVP en 12 semanas | Funcionalidades core operativas | ≥ 8 módulos funcionales |
| O2 | Alcanzar 1.000 usuarios en primeros 6 meses | Usuarios activos registrados | 1.000 usuarios |
| O3 | Mantener uptime 99.9% | Disponibilidad del servicio | 99.9% mensual |
| O4 | Cobertura de tests ≥ 85% unitario, ≥ 70% integración | % cobertura | ≥ 85% / ≥ 70% |
| O5 | Cumplir normativa ENS nivel MEDIO | Auditoría ENS | Certificación MEDIO |
| O6 | Tiempo de respuesta API < 200ms (p95) | Latencia | < 200ms |
| O7 | NPS ≥ 40 tras V1 | Net Promoter Score | ≥ 40 |

---

## 2. ALCANCE DEL PRODUCTO

### 2.1 Incluido (In Scope)

#### MVP (Semanas 0-12)
1. **Gestión de Ingresos**
   - Registro manual de ingresos
   - Categorización de ingresos
   - Ingresos recurrentes
   - Histórico de ingresos

2. **Gestión de Gastos**
   - Registro manual de gastos
   - Captura de tickets/facturas (foto)
   - Categorización de gastos
   - Gastos recurrentes
   - Histórico de gastos

3. **Categorías Personalizadas**
   - Categorías predefinidas por defecto
   - Creación de categorías personalizadas
   - Jerarquía de categorías (2 niveles)
   - Asignación de color/icono

4. **Gestión de Cuentas**
   - Cuentas bancarias
   - Cuentas de efectivo
   - Tarjetas de crédito
   - Saldo inicial y actual
   - Movimientos por cuenta

5. **Dashboard**
   - Resumen financiero general
   - Gráfico de ingresos vs gastos
   - Saldo por cuenta
   - Gastos por categoría (tarta)
   - Últimos movimientos

6. **Informes Básicos**
   - Informe de ingresos y gastos
   - Informe por categorías
   - Informe por período (mensual/anual)
   - Exportación a PDF y CSV

7. **Autenticación y Usuarios**
   - Registro con email + contraseña
   - Login/Logout
   - Recuperación de contraseña
   - Perfil de usuario

#### V1 (Semanas 12-20) - Añade
8. **Conciliación Bancaria**
   - Importación de extractos bancarios (CSV, OFX, QIF)
   - Coincidencia automática de movimientos
   - Conciliación manual
   - Estado de conciliación

9. **Presupuestos**
   - Creación de presupuestos mensuales/anuales
   - Por categoría
   - Alertas de límite
   - Seguimiento de progreso

10. **Gestión de IVA**
    - IVA soportado
    - IVA repercutido
    - Libro de IVA
    - Resumen trimestral
    - Modelos 303 y 390 (exportación)

11. **Control de IVA para Autónomos**
    - Régimen general
    - Régimen simplificado (estimación directa)
    - Recargo de equivalencia
    - Modelo 130 (pago fraccionado IRPF)
    - Modelo 303 (IVA trimestral)

12. **Gestión Documental**
    - Subida de facturas (PDF, JPG, PNG)
    - OCR para extracción de datos
    - Organización por categorías/fechas
    - Búsqueda de documentos
    - Almacenamiento seguro

13. **Exportación Avanzada**
    - CSV, Excel, PDF, OFX, QIF
    - Informes personalizados
    - Exportación fiscal (modelos AEAT)

#### V2 (Semanas 20-28) - Añade
14. **Multiusuario**
    - Roles: Admin, Editor, Viewer
    - Compartición de cuentas
    - Permisos granulares
    - Auditoría de acciones por usuario

15. **Gestión Fiscal para Pequeñas Empresas**
    - Libro diario
    - Libro de inventarios
    - Libro de facturas emitidas/recluidas
    - Amortizaciones
    - Cuentas anuales (modelos PGC)
    - Impuesto de Sociedades (Modelo 200)

16. **Informes Financieros Avanzados**
    - Balance de situación
    - Cuenta de resultados (PyG)
    - Flujo de caja
    - Ratios financieros
    - Comparativa inter-períodos

17. **Auditoría de Operaciones**
    - Registro de cambios en asientos
    - Trazabilidad completa
    - Inmutabilidad de asientos contables
    - Log de auditoría

#### V3 (Semanas 28-36) - Añade
18. **API Pública**
    - RESTful API con OpenAPI 3.1
    - Autenticación OAuth 2.0
    - Rate limiting
    - Documentación interactiva (Swagger)
    - SDKs para Python, JavaScript

19. **Arquitectura SaaS Multi-tenant**
    - Aislamiento de datos por tenant
    - Facturación por suscripción
    - Planes: Personal, Autónomo, Empresa
    - Personalización por tenant
    - White-label básico

20. **Importación de Extractor Bancarios Avanzada**
    - Conexión PSD2 con bancos españoles
    - Actualización automática de movimientos
    - Categorización automática con ML
    - Detección de duplicados

21. **Dashboard Avanzado**
    - Widgets personalizables
    - Pronósticos con IA básica
    - Alertas inteligentes
    - Análisis predictivo de gastos

22. **Webhooks**
    - Eventos: transacción creada, conciliación, etc.
    - Integraciones con terceros
    - Automatización de flujos

### 2.2 Excluido (Out of Scope - Futuras versiones)

- Facturación electrónica verificada (SII) → V4
- Módulo de nóminas y RRHH → V4
- Gestión de inventario/almacén → V5
- POS (Punto de Venta) → V5
- CRM completo → V5
- Aplicación móvil nativa (iOS/Android) → V4 (PWA desde MVP)
- Inteligencia Artificial avanzada (predicción compleja) → V4
- Marketplace de integraciones → V4
- Conexión directa con Agencia Tributaria → V4

---

## 3. PERSONAS USUARIO

### 3.1 Persona: Particular / Autónomo (David)

```
Edad: 28-45
Ocupación: Autónomo (diseñador gráfico, consultor, etc.)
Perfil técnico: Medio-bajo
Objetivo: Llevar la contabilidad de su negocio sin gestoría
Frustraciones: 
  - Las herramientas actuales son caras o complejas
  - No entiende los modelos fiscales
  - Gasta horas en tareas administrativas
Necesidades:
  - App intuitiva
  - Gestión de IVA simplificada
  - Modelos 303 y 130 pre-rellenados
  - Precio asequible (10-20€/mes)
```

### 3.2 Persona: Pequeña Empresa (María)

```
Edad: 35-55
Ocupación: Dueña de tienda online / pequeño comercio
Perfil técnico: Medio
Objetivo: Contabilidad completa sin gestoría externa
Frustraciones:
  - QuickBooks es caro y no adaptado a España
  - Holded es complejo para lo que necesita
  - Necesita cumplir con PGC y modelos fiscales
Necesidades:
  - Libro diario y balances
  - Impuesto de Sociedades
  - Conciliación bancaria automática
  - Multiusuario (ella + su asesor)
  - Precio medio (30-60€/mes)
```

### 3.3 Persona: Gestoría / Asesor Fiscal (Carlos)

```
Edad: 40-60
Ocupación: Gestor administrativo con múltiples clientes
Perfil técnico: Medio-alto
Objetivo: Gestionar la contabilidad de sus clientes desde una plataforma
Frustraciones:
  - Soluciones fragmentadas (una app para IVA, otra para contabilidad)
  - Falta de trazabilidad
  - Problemas con la conciliación manual
Necesidades:
  - Multi-tenant (un asesor, múltiples empresas)
  - Roles y permisos
  - Certificación fiscal
  - Exportación a modelos AEAT
  - API para integración con su software
  - Precio por cliente (5-15€/cliente/mes)
```

### 3.4 Persona: Particular / Hogar (Ana)

```
Edad: 25-40
Ocupación: Empleada / Freelance
Perfil técnico: Alto (pero no financiero)
Objetivo: Controlar gastos personales y ahorrar
Frustraciones:
  - Apps de control de gastos muy básicas
  - No hay apps españolas con categorización local
  - Quiere presupuestos y alerts
Necesidades:
  - App gratuita o muy barata (0-5€/mes)
  - Categorización automática
  - Presupuestos mensuales
  - Sincronización bancaria
  - Bonita y fácil de usar
```

---

## 4. CASOS DE USO PRINCIPALES

| ID | Caso de Uso | Actor | Prioridad | MVP |
|----|-------------|-------|-----------|-----|
| UC-01 | Registrarse en la aplicación | Todos | P0 | ✅ |
| UC-02 | Iniciar sesión | Todos | P0 | ✅ |
| UC-03 | Registrar un ingreso | Todos | P0 | ✅ |
| UC-04 | Registrar un gasto | Todos | P0 | ✅ |
| UC-05 | Categorizar un movimiento | Todos | P0 | ✅ |
| UC-06 | Crear una categoría personalizada | Todos | P1 | ✅ |
| UC-07 | Ver dashboard financiero | Todos | P0 | ✅ |
| UC-08 | Ver informe de ingresos y gastos | Todos | P0 | ✅ |
| UC-09 | Exportar datos a CSV/PDF | Todos | P1 | ✅ |
| UC-10 | Gestionar cuentas (crear, editar, eliminar) | Todos | P0 | ✅ |
| UC-11 | Recuperar contraseña | Todos | P0 | ✅ |
| UC-12 | Importar extracto bancario | Autónomo/Empresa | P1 | ❌ |
| UC-13 | Conciliar movimientos bancarios | Autónomo/Empresa | P1 | ❌ |
| UC-14 | Crear presupuesto | Todos | P1 | ❌ |
| UC-15 | Generar modelo 303 | Autónomo | P1 | ❌ |
| UC-16 | Generar modelo 130 | Autónomo | P1 | ❌ |
| UC-17 | Subir factura/documento | Todos | P1 | ❌ |
| UC-18 | Extraer datos de factura con OCR | Autónomo/Empresa | P2 | ❌ |
| UC-19 | Invitar usuario a cuenta compartida | Empresa | P2 | ❌ |
| UC-20 | Ver log de auditoría | Empresa/Asesor | P2 | ❌ |
| UC-21 | Generar balance de situación | Empresa | P2 | ❌ |
| UC-22 | Generar cuenta de resultados (PyG) | Empresa | P2 | ❌ |
| UC-23 | Conectar con banco vía PSD2 | Todos | P3 | ❌ |
| UC-24 | Usar API pública | Desarrollador | P3 | ❌ |
| UC-25 | Configurar webhook | Empresa | P3 | ❌ |

---

## 5. HISTORIAS DE USUARIO

### Epic: Gestión de Ingresos

| ID | Historia | Criterios de Aceptación | Prioridad |
|----|----------|------------------------|-----------|
| US-001 | Como usuario, quiero registrar un ingreso manualmente para llevar control de mi dinero entrante | - Formulario con: importe, fecha, categoría, descripción, cuenta<br>- Validación de campos obligatorios<br>- Confirmación visual al guardar<br>- Aparece en el dashboard inmediatamente | P0 |
| US-002 | Como usuario, quiero categorizar mis ingresos para identificar fuentes de ingresos | - Selección de categoría predefinida o personalizada<br>- Posibilidad de crear categoría inline<br>- Cambio de categoría posterior | P0 |
| US-003 | Como usuario, quiero configurar ingresos recurrentes para automatizar su registro | - Frecuencia: diaria, semanal, mensual, anual<br>- Fecha de inicio y fin (opcional)<br>- Próxima fecha de ejecución visible<br>- Notificación antes de ejecución | P1 |

### Epic: Gestión de Gastos

| ID | Historia | Criterios de Aceptación | Prioridad |
|----|----------|------------------------|-----------|
| US-004 | Como usuario, quiero registrar un gasto para controlar mis salidas de dinero | - Formulario con: importe, fecha, categoría, descripción, cuenta<br>- Captura de foto de ticket/factura<br>- Geolocalización opcional | P0 |
| US-005 | Como usuario, quiero dividir un gasto en varias categorías para asignar correctamente | - Selección múltiple de categorías<br>- Porcentaje o importe exacto por categoría<br>- Validación de suma total | P1 |
| US-006 | Como usuario, quiero etiquetar gastos como deducibles para preparar mi declaración | - Checkbox "deducible"<br>- Porcentaje de deducibilidad configurable<br>- Informe específico de deducibles | P1 |

### Epic: Conciliación Bancaria

| ID | Historia | Criterios de Aceptación | Prioridad |
|----|----------|------------------------|-----------|
| US-007 | Como autónomo, quiero importar mi extracto bancario en CSV para conciliar automáticamente | - Subida de archivo CSV/OFX/QIF<br>- Validación de formato<br>- Vista previa de datos importados<br>- Coincidencia automática con reglas configurables | P1 |
| US-008 | Como autónomo, quiero conciliar manualmente movimientos para cuadrar mi contabilidad | - Interfaz de dos columnas (banco vs app)<br>- Coincidencia manual drag & drop<br>- Confirmación de conciliación<br>- Deshacer conciliación | P1 |

### Epic: Gestión Fiscal

| ID | Historia | Criterios de Aceptación | Prioridad |
|----|----------|------------------------|-----------|
| US-009 | Como autónomo, quiero generar el modelo 303 automáticamente para presentar mi IVA trimestral | - Cálculo automático basado en ingresos/gastos<br>- IVA soportado vs repercutido<br>- Exportación a PDF compatible con AEAT<br>- Resumen por trimestre | P1 |
| US-010 | Como autónomo, quiero generar el modelo 130 para mi pago fraccionado de IRPF | - Cálculo basado en ingresos - gastos deducibles<br>- Aplicación de retenciones<br>- Exportación a PDF | P1 |
| US-011 | Como empresa, quiero generar el modelo 200 (Impuesto de Sociedades) para mi declaración anual | - Cálculo de base imponible<br>- Amortizaciones y provisiones<br>- Deducciones y bonificaciones<br>- Exportación a PDF | P2 |

### Epic: Seguridad y Auditoría

| ID | Historia | Criterios de Aceptación | Prioridad |
|----|----------|------------------------|-----------|
| US-012 | Como administrador, quiero ver un log de auditoría de todas las operaciones para cumplir con requisitos legales | - Registro de quién, qué, cuándo y dónde<br>- Inmutabilidad de asientos contables<br>- Filtros por fecha, usuario, acción<br>- Exportación del log | P2 |
| US-013 | Como usuario, quiero que mis datos financieros estén cifrados para garantizar su confidencialidad | - Cifrado en reposo (AES-256)<br>- Cifrado en tránsito (TLS 1.3)<br>- Cifrado de extremo a extremo para datos sensibles | P0 |

---

## 6. REQUISITOS NO FUNCIONALES

| # | Categoría | Requisito | Métrica |
|---|-----------|-----------|---------|
| NF-01 | Rendimiento | Tiempo de carga del dashboard | < 2s |
| NF-02 | Rendimiento | Tiempo de respuesta API (p95) | < 200ms |
| NF-03 | Rendimiento | Importación de 10.000 movimientos | < 30s |
| NF-04 | Disponibilidad | Uptime del servicio | 99.9% |
| NF-05 | Escalabilidad | Usuarios concurrentes | 1.000 inicial, escalable a 10.000 |
| NF-06 | Seguridad | Cifrado en reposo | AES-256 |
| NF-07 | Seguridad | Cifrado en tránsito | TLS 1.3 |
| NF-08 | Seguridad | Autenticación | MFA opcional desde V1 |
| NF-09 | Privacidad | Cumplimiento GDPR/RGPD/LOPDGDD | Requerido |
| NF-10 | Privacidad | ENS nivel MEDIO | Requerido |
| NF-11 | Usabilidad | Tiempo de onboarding | < 5 min |
| NF-12 | Accesibilidad | Cumplimiento WCAG 2.1 AA | Requerido |
| NF-13 | Mantenibilidad | Cobertura de tests unitarios | ≥ 85% |
| NF-14 | Mantenibilidad | Cobertura de tests integración | ≥ 70% |
| NF-15 | Portabilidad | PWA (funcional offline básico) | Desde MVP |
| NF-16 | Auditoría | Log inmutable de operaciones contables | Requerido |

---

## 7. RIESGOS DEL PROYECTO

| # | Riesgo | Probabilidad | Impacto | Mitigación |
|---|--------|-------------|---------|------------|
| R-01 | Complejidad fiscal española retrasa el desarrollo | Alta | Alto | Priorizar módulo IVA simplificado primero; contratar asesor fiscal |
| R-02 | Cambios normativos durante el desarrollo | Media | Alto | Arquitectura flexible con reglas de negocio configurables |
| R-03 | Competidores establecidos con gran cuota de mercado | Alta | Medio | Diferenciación en UX, precio y cumplimiento español completo |
| R-04 | Dificultad para integrar PSD2 con bancos españoles | Media | Medio | Empezar con importación manual; PSD2 en V3 |
| R-05 | Fuga de datos financieros de usuarios | Baja | Crítico | Cifrado, auditoría, pentesting, seguros |
| R-06 | Baja adopción de usuarios no técnicos | Media | Alto | UX research, onboarding guiado, tutoriales |
| R-07 | Retraso en certificación ENS | Media | Medio | Iniciar proceso de certificación temprano (V1) |
| R-08 | Dependencia de servicios cloud para alta disponibilidad | Baja | Medio | Arquitectura multi-AZ, plan de DR, backup |
| R-09 | Costes de infraestructura SaaS subestima dos | Media | Medio | Monitorización de costes desde día 1, auto-scaling |
| R-10 | Rotación de personal clave | Baja | Alto | Documentación exhaustiva, pair programming, knowledge sharing |

---

## 8. GAP ANALYSIS (Análisis de Brecha vs Competencia)

### 8.1 Matriz de Funcionalidades

| Funcionalidad | ContaPro | Holded | Contasimple | Quipu | Odoo | QuickBooks | Xero |
|---------------|----------|--------|-------------|-------|------|------------|------|
| Gestión ingresos/gastos | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Categorías personalizadas | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Dashboard financiero | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Presupuestos | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Conciliación bancaria | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Importación CSV/OFX | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Conexión PSD2 | ✅ (V3) | ✅ | ✅ | ✅ | ⚠️ | ✅ | ✅ |
| IVA (Modelo 303) | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| IRPF (Modelo 130) | ✅ | ✅ | ✅ | ✅ | ⚠️ | ❌ | ❌ |
| Impuesto Sociedades (200) | ✅ | ✅ | ❌ | ⚠️ | ✅ | ❌ | ❌ |
| Gestión documental | ✅ | ✅ | ✅ | ⚠️ | ✅ | ✅ | ✅ |
| OCR en facturas | ✅ | ✅ | ❌ | ❌ | ⚠️ | ✅ | ✅ |
| Multiusuario | ✅ (V2) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| API pública | ✅ (V3) | ✅ | ❌ | ❌ | ✅ | ✅ | ✅ |
| Auditoría completa | ✅ | ⚠️ | ❌ | ❌ | ⚠️ | ❌ | ❌ |
| ENS cumplimiento | ✅ | ❌ | ⚠️ | ❌ | ❌ | ❌ | ❌ |
| Offline first (PWA) | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| ML categorización automática | ✅ (V3) | ⚠️ | ❌ | ❌ | ❌ | ✅ | ✅ |
| Multi-tenant gestorías | ✅ (V3) | ✅ | ❌ | ⚠️ | ⚠️ | ❌ | ❌ |
| Precio asequible | ✅ | ✅ | ✅ | ✅ | ⚠️ | ❌ | ❌ |

### 8.2 Oportunidades Diferenciadoras Identificadas

1. **Cumplimiento ENS + LOPDGDD + GDPR completo**  
   Ningún competidor directo ofrece certificación ENS. ContaPro lo hará desde V1.

2. **PWA con modo offline**  
   Permite usar la app sin conexión, sincronizando cuando se recupera. Diferenciador clave.

3. **Auditoría completa e inmutable**  
   Para cumplir con requisitos fiscales y legales. Ni QuickBooks ni Xero lo ofrecen en España.

4. **API pública con SDK**  
   Permitirá que gestorías y desarrolladores integren ContaPro con sus sistemas.

5. **Categorización automática con ML**  
   Aprendizaje progresivo de los patrones del usuario.

6. **Modelo de precios flexible**  
   Plan gratuita (personal), plan autónomo (10-20€), plan empresa (30-60€), plan gestoría (por cliente).

7. **Funcionalidad fiscal completa española**  
   Modelos 303, 130, 200, 347, 390, 111, 115, 123... Todos los modelos AEAT relevantes.

### 8.3 Debilidades de la Competencia que Explotar

| Competidor | Debilidad | Nuestra Ventaja |
|------------|-----------|-----------------|
| **Holded** | Caro para autónomos, curva de aprendizaje alta | Precio menor, UX más simple, PWA offline |
| **Contasimple** | Interfaz anticuada, sin API, sin auditoría | UX moderna, API pública, auditoría completa |
| **Quipu** | Sin Impuesto Sociedades, sin API, OCR limitado | Impuesto Sociedades, API, OCR avanzado |
| **Odoo** | Complejo de configurar, caro por módulos | Setup instantáneo, todo incluido en el plan |
| **QuickBooks** | No adaptado a España, sin modelos AEAT, caro | 100% adaptado a España, modelos AEAT incluidos, más barato |
| **Xero** | No adaptado a España, sin soporte local | Soporte local, modelos fiscales españoles |

---

## 9. ROADMAP DEL PRODUCTO

### 9.1 Timeline Visual

```
Semana 0    4    8    12   16   20   24   28   32   36
|----|----|----|----|----|----|----|----|----|----|
[PLANIFICACIÓN]                                   
     [DESARROLLO MVP]                            
          [MVP LAUNCH]                            
               [V1 DEVELOPMENT]                   
                    [V1 LAUNCH]                   
                         [V2 DEVELOPMENT]          
                              [V2 LAUNCH]          
                                   [V3 DEVELOPMENT] 
                                        [V3 LAUNCH]
```

### 9.2 Hitos Detallados

| Hito | Fecha | Duración | Entregables |
|------|-------|----------|-------------|
| **Planificación** | Sem 0-2 | 2 sem | Documentación completa, arquitectura, diseño UX/UI |
| **MVP Alpha** | Sem 3-8 | 6 sem | Funcionalidades core operativas, testing interno |
| **MVP Beta** | Sem 9-10 | 2 sem | Beta cerrada con 50 usuarios |
| **MVP Launch** | Sem 11-12 | 2 sem | Lanzamiento público, correcciones post-lanzamiento |
| **V1 Development** | Sem 13-18 | 6 sem | Conciliación, IVA, presupuestos, documentos |
| **V1 Launch** | Sem 19-20 | 2 sem | Lanzamiento V1, campaña marketing |
| **V2 Development** | Sem 21-26 | 6 sem | Multiusuario, fiscal empresas, informes avanzados |
| **V2 Launch** | Sem 27-28 | 2 sem | Lanzamiento V2, planes SaaS |
| **V3 Development** | Sem 29-34 | 6 sem | API pública, PSD2, ML, webhooks |
| **V3 Launch** | Sem 35-36 | 2 sem | Lanzamiento V3, ecosistema desarrolladores |

### 9.3 Release Plan

| Release | Versión | Fecha | Funcionalidades |
|---------|---------|-------|-----------------|
| MVP | v0.1.0 | Sem 12 | Ingresos, gastos, categorías, cuentas, dashboard, informes básicos, auth |
| V1-RC1 | v1.0.0-rc.1 | Sem 18 | Todo MVP + conciliación, IVA, presupuestos, documentos, OCR |
| V1 | v1.0.0 | Sem 20 | Release candidate estable + correcciones |
| V1.1 | v1.1.0 | Sem 22 | Modelo 130, mejoras OCR, exportación avanzada |
| V2-RC1 | v2.0.0-rc.1 | Sem 26 | Todo V1 + multiusuario, fiscal empresas, auditoría |
| V2 | v2.0.0 | Sem 28 | Release estable V2 |
| V3-RC1 | v3.0.0-rc.1 | Sem 34 | Todo V2 + API, webhooks, PSD2, ML |
| V3 | v3.0.0 | Sem 36 | Release estable V3 |

---

## 10. MÉTRICAS DE ÉXITO DEL PRODUCTO

| Métrica | MVP | V1 | V2 | V3 |
|---------|-----|----|----|----|
| Usuarios registrados | 100 | 500 | 2.000 | 5.000 |
| Usuarios activos (DAU) | 30 | 150 | 600 | 1.500 |
| Ingresos mensuales | 0€ | 2.000€ | 15.000€ | 40.000€ |
| Tasa de retención (D30) | 60% | 65% | 70% | 75% |
| NPS | 30 | 35 | 40 | 45 |
| Transacciones registradas/mes | 5.000 | 50.000 | 200.000 | 500.000 |
| Tiempo medio de uso/día | 5 min | 8 min | 10 min | 12 min |
| CSAT (Customer Satisfaction) | 4.0/5 | 4.2/5 | 4.3/5 | 4.5/5 |

---

## 11. ANÁLISIS DAFO DEL PRODUCTO

### Fortalezas
- Cumplimiento normativo español completo (ENS, LOPDGDD, GDPR)
- PWA offline first
- UX moderna y simple
- Precio competitivo
- API pública desde V3

### Debilidades
- Marca nueva sin reconocimiento
- Sin red de distribución establecida
- Equipo pequeño inicialmente
- Sin integraciones PSD2 hasta V3

### Oportunidades
- Mercado español de contabilidad poco explotado por soluciones modernas
- Crecimiento del autoempleo en España
- Digitalización obligatoria (factura electrónica)
- Falta de competidores con ENS
- APIs bancarias PSD2

### Amenazas
- Holded y Quipu ya establecidos
- Posible entrada de grandes players (Google, Microsoft)
- Cambios regulatorios
- Crisis económica afectando gasto en software
- Competidores bajando precios agresivamente

---

## 12. SUPUESTOS Y RESTRICCIONES

### Supuestos
- El mercado español valora el cumplimiento normativo por encima del precio
- Los autónomos prefieren una solución integral frente a múltiples herramientas
- La PWA con modo offline es suficiente para el mercado objetivo (no requiere app nativa inicialmente)
- Los usuarios están dispuestos a pagar por funcionalidad fiscal completa

### Restricciones
- Presupuesto inicial limitado (startup)
- Equipo reducido (máximo 6-8 desarrolladores)
- Tiempo de desarrollo ajustado (12 semanas para MVP)
- Cumplimiento ENS obligatorio para clientes empresa
- RGPD/LOPDGDD requiere DPO y evaluación de impacto
- Los datos financieros requieren infraestructura en UE/España

---

## 13. GLOSARIO

| Término | Definición |
|---------|------------|
| AEAT | Agencia Estatal de Administración Tributaria |
| ENS | Esquema Nacional de Seguridad |
| LOPDGDD | Ley Orgánica de Protección de Datos y Garantía de Derechos Digitales |
| RGPD | Reglamento General de Protección de Datos (GDPR en inglés) |
| PSD2 | Payment Services Directive 2 (Directiva de Servicios de Pago) |
| PGC | Plan General de Contabilidad |
| IVA | Impuesto sobre el Valor Añadido |
| IRPF | Impuesto sobre la Renta de las Personas Físicas |
| Modelo 303 | Declaración trimestral de IVA |
| Modelo 130 | Pago fraccionado de IRPF para autónomos |
| Modelo 200 | Declaración del Impuesto de Sociedades |
| SII | Suministro Inmediato de Información del IVA |
| OCR | Reconocimiento Óptico de Caracteres |
| PWA | Progressive Web Application |
| CQRS | Command Query Responsibility Segregation |
| DDD | Domain-Driven Design |
| ES | Event Sourcing |
| Multi-tenant | Arquitectura que sirve a múltiples clientes desde una misma instancia |