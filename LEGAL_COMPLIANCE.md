# LEGAL COMPLIANCE - GDPR, LOPDGDD, ENS & NORMATIVA ESPAÑOLA

> **Proyecto:** ContaPro - Gestión Financiera Personal y Empresarial para España  
> **Versión:** 1.0.0  
> **Fecha:** 14 Junio 2026  
> **Autor:** Legal & Compliance Officer  
> **Estado:** Aprobado

---

## 1. MARCO NORMATIVO APLICABLE

### 1.1 Normativa Europea

| Normativa | Alcance | Obligaciones Clave |
|-----------|---------|-------------------|
| **Reglamento (UE) 2016/679 - GDPR** | Protección de datos personales | Consentimiento, derecho al olvido, portabilidad, brechas |
| **Directiva (UE) 2015/2366 - PSD2** | Servicios de pago | Autenticación reforzada, APIs bancarias (V3) |
| **Reglamento (UE) 910/2014 - eIDAS** | Identificación electrónica | Firmas electrónicas, sellos de tiempo |

### 1.2 Normativa Española

| Normativa | Alcance | Obligaciones Clave |
|-----------|---------|-------------------|
| **Ley Orgánica 3/2018 - LOPDGDD** | Protección de datos | Adaptación nacional del GDPR |
| **Real Decreto 311/2022 - ENS** | Seguridad | Esquema Nacional de Seguridad nivel MEDIO |
| **Ley 34/2002 - LSSI** | Servicios de la sociedad de la información | Cookies, deber de información |
| **Ley 58/2003 - LGT** | Tributaria | Conservación de libros y registros |
| **Real Decreto 1514/2007 - PGC** | Contabilidad | Plan General de Contabilidad |
| **Ley 18/2022 - Crea y Crece** | Factura electrónica | Factura electrónica obligatoria entre empresas |

### 1.3 Niveles de Cumplimiento por Fase

| Fase | GDPR | LOPDGDD | ENS | PSD2 | eIDAS | PGC |
|------|------|---------|-----|------|-------|-----|
| **MVP** | ✅ Básico | ✅ Básico | ⚠️ Preparación | ❌ | ❌ | ⚠️ |
| **V1** | ✅ Completo | ✅ Completo | ✅ Diseño | ❌ | ❌ | ✅ |
| **V2** | ✅ Completo | ✅ Completo | ✅ Implementación | ❌ | ❌ | ✅ |
| **V3** | ✅ Completo | ✅ Completo | ✅ Certificación | ✅ | ✅ | ✅ |

---

## 2. PROTECCIÓN DE DATOS (GDPR + LOPDGDD)

### 2.1 Roles y Responsabilidades

| Rol | Descripción | Entidad |
|-----|-------------|---------|
| **Responsable del Tratamiento** | ContaPro (determina fines y medios) | ContaPro S.L. |
| **Encargado del Tratamiento** | Proveedores cloud (AWS) | AWS Spain |
| **DPO** | Delegado de Protección de Datos | Externo designado |
| **Interesados** | Usuarios de ContaPro | Usuarios finales |

### 2.2 Base Legal del Tratamiento

| Finalidad | Base Legal | Artículo GDPR |
|-----------|-----------|---------------|
| Gestión de la cuenta de usuario | Ejecución de contrato | Art. 6.1.b |
| Procesamiento de transacciones | Ejecución de contrato | Art. 6.1.b |
| Cálculos fiscales | Obligación legal | Art. 6.1.c |
| Comunicaciones de servicio | Interés legítimo | Art. 6.1.f |
| Envío de newsletter | Consentimiento | Art. 6.1.a |
| Mejora del producto | Interés legítimo | Art. 6.1.f |
| Cumplimiento de obligaciones fiscales | Obligación legal | Art. 6.1.c |

### 2.3 Datos Personales Tratados

| Categoría | Datos | Base Legal | Retención |
|-----------|-------|------------|-----------|
| **Identificación** | Nombre, email, teléfono | Contrato | Vida de la cuenta + 1 año |
| **Financieros** | IBAN, transacciones, saldos | Contrato + Legal | 5 años (fiscal) |
| **Fiscales** | NIF, ingresos, gastos, IVA | Legal | 5 años (fiscal) |
| **Documentos** | Facturas, extractos | Contrato + Legal | 5 años |
| **Técnicos** | IP, user agent, logs | Interés legítimo | 1 año |
| **Cookies** | Preferencias, analytics | Consentimiento | Según tipo |

### 2.4 Derechos de los Usuarios (ARCO+)

| Derecho | Descripción | Implementación | Plazo |
|---------|-------------|---------------|-------|
| **Acceso** | Conocer qué datos tenemos | API `/users/me`, exportación de datos | 30 días |
| **Rectificación** | Corregir datos erróneos | Edición en perfil de usuario | Inmediato |
| **Cancelación** | Eliminar datos (sujeto a retención legal) | Botón "Eliminar cuenta" | 30 días |
| **Oposición** | Oponerse a tratamiento | Desactivar marketing, analytics | Inmediato |
| **Portabilidad** | Recibir datos en formato estructurado | Exportación CSV/JSON completa | 30 días |
| **Limitación** | Restringir tratamiento | Modo "solo almacenamiento" | 30 días |
| **Olvido** | Eliminación completa (excepto obligación legal) | Proceso de borrado completo | 30 días |

### 2.5 Flujo de Solicitud de Derechos

```
Usuario solicita derecho (email/mi cuenta)
        │
        ▼
Sistema registra solicitud (ticket #)
        │
        ▼
Verificación de identidad (2FA si aplica)
        │
        ▼
Validación legal (¿existe obligación de retención?)
        │
        ├── No retención → Procesar solicitud
        │                    │
        │                    ▼
        │               Confirmación al usuario
        │
        └── Sí retención → Informar al usuario
                           │
                           ▼
                     Datos bloqueados (no accesibles, no eliminables)
```

---

## 3. CONSENTIMIENTO Y COOKIES

### 3.1 Política de Cookies

| Tipo | Propósito | Duración | Consentimiento |
|------|-----------|----------|----------------|
| **Técnicas** | Sesión, autenticación, CSRF | Sesión | No requiere |
| **Preferencias** | Idioma, tema, configuración | 1 año | No requiere |
| **Analíticas** | Uso de la app, rendimiento | 13 meses | Requiere |
| **Marketing** | Publicidad personalizada | 13 meses | Requiere |

### 3.2 Banner de Consentimiento

```
┌─────────────────────────────────────────────────────────────┐
│  🍪 Utilizamos cookies para mejorar tu experiencia.         │
│  Algunas son necesarias para el funcionamiento.             │
│                                                             │
│  [✅ Aceptar todas]  [⚙️ Configurar]  [❌ Solo necesarias]  │
│                                                             │
│          Más información en [Política de Cookies]            │
└─────────────────────────────────────────────────────────────┘
```

### 3.3 Registro de Consentimiento

```typescript
// Modelo de datos para consentimiento
interface ConsentRecord {
  userId: UUID;
  consentType: 'cookies_analytics' | 'cookies_marketing' | 'newsletter' | 'terms_v2';
  granted: boolean;
  timestamp: DateTime;
  ipAddress: string;
  userAgent: string;
  version: string; // versión de la política
}
```

---

## 4. RETENCIÓN Y ELIMINACIÓN DE DATOS

### 4.1 Política de Retención

| Tipo de Dato | Período de Retención | Base Legal | Acción al Expirar |
|-------------|---------------------|------------|-------------------|
| Transacciones financieras | 5 años | Ley 58/2003 (LGT) Art. 66-70 | Anonimización |
| Facturas y documentos fiscales | 5 años | Código de Comercio Art. 30 | Anonimización |
| Datos de IVA (Modelo 303) | 5 años | Ley 37/1992 IVA | Anonimización |
| Datos de IRPF (Modelo 130) | 5 años | Ley 35/2006 IRPF | Anonimización |
| Impuesto Sociedades (Modelo 200) | 5 años | Ley 27/2014 IS | Anonimización |
| Registros de auditoría | 5 años | ENS, LOPDGDD | Archivado |
| Datos de cuenta inactiva | 2 años desde última actividad | LOPDGDD Art. 11 | Eliminación |
| Logs de acceso | 1 año | Interés legítimo | Eliminación |
| Cookies analíticas | 13 meses | GDPR | Renovación |
| Datos de contacto marketing | Hasta revocación | Consentimiento | Eliminación |

### 4.2 Proceso de Eliminación

```
1. Usuario solicita eliminación de cuenta
2. Sistema verifica:
   ├── ¿Hay obligación legal de retención? (ej: datos fiscales < 5 años)
   │   └── Sí → Bloquear datos (no accesibles, no eliminables)
   │   └── No → Proceder a eliminación
3. Eliminar datos personales no sujetos a retención
4. Anonimizar datos sujetos a retención (no vinculables al usuario)
5. Confirmar eliminación al usuario
6. Registrar la solicitud de ejercicio de derecho
```

### 4.3 Anonimización vs Eliminación

```sql
-- Anonimización: datos fiscales retenidos pero no vinculables
UPDATE transactions 
SET user_id = NULL, 
    description = '[ANONYMIZED]',
    metadata = NULL
WHERE user_id = $1 
  AND transaction_date >= NOW() - INTERVAL '5 years';

-- Eliminación física: datos sin obligación legal
DELETE FROM user_sessions WHERE user_id = $1;
DELETE FROM user_preferences WHERE user_id = $1;
DELETE FROM audit_events WHERE user_id = $1 
  AND created_at < NOW() - INTERVAL '5 years';
```

---

## 5. SEGURIDAD DE DATOS (MEDIDAS TÉCNICAS)

### 5.1 Medidas Técnicas Implementadas

| Medida | Implementación | Normativa |
|--------|---------------|-----------|
| Cifrado en tránsito | TLS 1.3 en todas las comunicaciones | GDPR Art. 32, ENS mp.3 |
| Cifrado en reposo | AES-256, KMS | GDPR Art. 32, ENS mp.6 |
| Pseudonimización | IDs UUID, separación de datos identificativos | GDPR Art. 4(5) |
| Control de acceso | RBAC, MFA | GDPR Art. 32, ENS mp.5 |
| Auditoría de accesos | Logging completo de accesos | GDPR Art. 5(2), ENS ms.2 |
| Copias de seguridad | Diarias, cifradas, georredundantes | GDPR Art. 32, ENS mp.8 |
| Pruebas de penetración | Trimestrales | GDPR Art. 32 |
| Evaluación de impacto DPIA | Previa al tratamiento de datos | GDPR Art. 35 |

### 5.2 Notificación de Brechas de Seguridad

```
Procedimiento de Notificación de Brecha:

1. DETECCIÓN
   ├── Automatizada (SIEM, alertas)
   └── Manual (usuario, empleado, auditor)

2. CLASIFICACIÓN (15 min)
   ├── ¿Datos personales afectados?
   ├── ¿Categorías especiales?
   ├── ¿Volumen de datos?
   └── ¿Riesgo para derechos?

3. CONTENCIÓN (1h)
   ├── Aislar sistemas afectados
   ├── Bloquear accesos
   └── Preservar evidencias

4. NOTIFICACIÓN (72h)
   ├── AEPD: si riesgo para derechos
   ├── Afectados: si alto riesgo
   └── Contenido: naturaleza, categorías, volumen, medidas

5. DOCUMENTACIÓN
   ├── Hechos, efectos, medidas correctoras
   └── Registro interno de brechas
```

---

## 6. CUMPLIMIENTO FISCAL ESPAÑOL

### 6.1 Obligaciones de Conservación

| Documento | Período | Base Legal |
|-----------|---------|------------|
| Libros contables | 5 años | Código de Comercio Art. 30 |
| Facturas emitidas y recibidas | 5 años | RD 1619/2012 Art. 12 |
| Declaraciones tributarias | 5 años | LGT Art. 66 |
| Modelo 303 (IVA) | 5 años | LIVA Art. 100 |
| Modelo 130 (IRPF) | 5 años | LIRPF Art. 104 |
| Modelo 200 (IS) | 5 años | LIS Art. 120 |

### 6.2 Formatos de Exportación Fiscal

| Destino | Formato | Contenido | Disponible |
|---------|---------|-----------|------------|
| AEAT (Agencia Tributaria) | PDF, CSV | Modelo 303, 130, 200 | V1 |
| Asesoría/Gestoría | CSV, Excel, PDF | Transacciones, informes | MVP |
| Bancos (conciliación) | CSV, OFX, QIF | Extractos bancarios | V1 |
| Contabilidad (PGC) | PDF, Excel | Libro diario, balances | V2 |

---

## 7. LICENCIAS Y PROPIEDAD INTELECTUAL

### 7.1 Licencia del Proyecto

**Licencia:** [AGPL v3](LICENSE.md) para el core open-source (opcional).  
**Modelo:** Código fuente disponible con licencia comercial para uso SaaS.

| Componente | Licencia | Notas |
|-----------|---------|-------|
| Código backend/frontend | AGPL v3 + Comercial | Dual license |
| Documentación | CC BY-SA 4.0 | Atribución requerida |
| Diseños/UI | Todos los derechos reservados | Propiedad de ContaPro |

### 7.2 Dependencias Open Source

Se mantendrá un inventario actualizado de todas las dependencias open source en:

```bash
# Generar reporte de licencias (comando npm)
npm licenses --production --json > docs/licenses/report.json

# Verificar compatibilidad
npx license-checker --production --onlyAllow "MIT;Apache-2.0;BSD-2-Clause;BSD-3-Clause;ISC;0BSD;CC0-1.0;Unlicense"
```

### 7.3 Licencias NO Permitidas

| Licencia | Motivo | Excepción |
|----------|--------|-----------|
| GPL v2 | Copyleft fuerte, puede afectar SaaS | Solo si es esencial |
| GPL v3 | Copyleft fuerte | Evaluar caso por caso |
| SSPL | No compatible con SaaS comercial | No permitida |
| Licencias sin identificar | Riesgo legal | No permitidas |

---

## 8. TÉRMINOS Y CONDICIONES

### 8.1 Elementos Requeridos

- [x] Identificación del prestador del servicio (nombre, CIF, domicilio)
- [x] Descripción del servicio y funcionalidades
- [x] Condiciones de contratación y precio
- [x] Duración del contrato y condiciones de cancelación
- [x] Política de privacidad y tratamiento de datos
- [x] Propiedad intelectual del contenido generado
- [x] Limitación de responsabilidad
- [x] Legislación aplicable y jurisdicción
- [x] Procedimiento de reclamaciones
- [x] Disponibilidad del servicio (SLA)
- [x] Política de uso aceptable
- [x] Procedimiento de notificación de infracciones

### 8.2 Versiones de Términos

| Versión | Fecha | Cambios |
|---------|-------|---------|
| v1.0.0 | 2026-06-14 | Versión inicial MVP |
| v2.0.0 | 2026-11-09 | Actualización V1: conciliación, IVA, documentos |
| v3.0.0 | 2027-01-25 | Actualización V2: multiusuario, empresas |

---

## 9. EVALUACIÓN DE IMPACTO (DPIA)

### 9.1 ¿Cuándo es necesaria DPIA?

Según GDPR Art. 35 y LOPDGDD, se requiere DPIA cuando:

- [x] Tratamiento de datos financieros (categorías especiales → sí aplica)
- [x] Evaluación sistemática de aspectos financieros (sí aplica)
- [x] Tratamiento a gran escala de datos personales (sí aplica)
- [x] Seguimiento sistemático de usuarios (sí aplica)

**Conclusión:** ✅ **DPIA requerida antes del lanzamiento MVP**

### 9.2 Contenido de la DPIA

| Sección | Estado | Responsable |
|---------|--------|-------------|
| Descripción del tratamiento | ✅ Completada | Product Manager |
| Necesidad y proporcionalidad | ✅ Completada | Legal |
| Evaluación de riesgos | 📝 Pendiente | Security Lead |
| Medidas de mitigación | 📝 Pendiente | Security Lead |
| Consulta a la AEPD | ❌ Solo si riesgo residual alto | Legal |

---

## 10. DELEGADO DE PROTECCIÓN DE DATOS (DPO)

### 10.1 Designación del DPO

**Requerido por:** GDPR Art. 37 + LOPDGDD Art. 34  
**Razón:** Tratamiento de datos financieros a gran escala

| Aspecto | Detalle |
|---------|---------|
| DPO designado | Externo (Consultora especializada) |
| Contacto | dpo@contapro.com |
| Publicación | AEPD (Registro de DPO) |
| Independencia | Garantizada por contrato |
| Reporta a | Dirección (no a equipo de producto) |

### 10.2 Funciones del DPO

1. Informar y asesorar sobre cumplimiento normativo
2. Supervisar el cumplimiento del GDPR y LOPDGDD
3. Cooperar con la AEPD
4. Actuar como punto de contacto
5. Evaluar DPIAs
6. Formación del personal

---

## 11. REGISTRO DE ACTIVIDADES DE TRATAMIENTO (RAT)

### 11.1 Actividades de Tratamiento

| # | Actividad | Base Legal | Categorías | Destinatarios | Plazo |
|---|-----------|-----------|------------|---------------|-------|
| RAT-01 | Gestión de usuarios | Ejecución contrato | Identificativos | - | Vida cuenta + 1 año |
| RAT-02 | Gestión de transacciones | Ejecución contrato + Legal | Financieros | AEAT (si requerido) | 5 años |
| RAT-03 | Gestión fiscal | Obligación legal | Fiscales, financieros | AEAT (exportación) | 5 años |
| RAT-04 | Gestión documental | Ejecución contrato + Legal | Financieros, personales | OCR service | 5 años |
| RAT-05 | Auditoría de seguridad | Interés legítimo | Técnicos | - | 5 años |
| RAT-06 | Marketing y comunicaciones | Consentimiento | Identificativos | Email service | Hasta revocación |

---

## 12. ANÁLISIS DE RIESGOS LEGALES

| Riesgo | Probabilidad | Impacto | Mitigación |
|--------|-------------|---------|------------|
| Multas AEPD por incumplimiento GDPR | Baja | Alto (20M€ o 4% facturación) | DPO, DPIA, medidas técnicas |
| Incumplimiento ENS | Media | Alto (pérdida de clientes empresa) | Auditoría ENS temprana, medidas desde diseño |
| Retención insuficiente de datos fiscales | Media | Medio (sanciones AEAT) | Política de retención implementada |
| Vulneración de datos (brecha) | Baja | Crítico (reputacional + multas) | Cifrado, auditoría, IR plan |
| Uso de licencias incompatibles | Baja | Medio (reclamaciones) | License checker en CI |
| Cambios normativos | Media | Alto (coste de adaptación) | Arquitectura flexible, asesoría legal continua |

---

## 13. CONTACTOS LEGALES

| Entidad | Contacto | Propósito |
|---------|----------|-----------|
| **AEPD** | www.aepd.es | Protección de datos, brechas |
| **AEAT** | www.agenciatributaria.es | Consultas fiscales |
| **CCN-CERT** | www.ccn-cert.cni.es | Guías ENS |
| **Oficina de DPO** | dpo@contapro.com | Consultas de privacidad |
| **Asesoría Legal** | legal@contapro.com | Consultas legales generales |

---

## 14. CHECKLIST DE CUMPLIMIENTO LEGAL

Previo al lanzamiento:

- [x] Redactar Política de Privacidad
- [x] Redactar Términos y Condiciones
- [x] Redactar Política de Cookies
- [x] Designar DPO
- [x] Realizar DPIA (Evaluación de Impacto)
- [ ] Registrar actividades de tratamiento (RAT)
- [x] Implementar mecanismos de consentimiento
- [x] Implementar derechos ARCO+
- [x] Configurar notificación de brechas
- [x] Establecer política de retención
- [x] Verificar licencias de dependencias
- [x] Redactar aviso legal (LSSI)
- [ ] Publicar en AEPD el DPO (si aplica)
- [ ] Realizar auditoría ENS inicial