# SECURITY PLAN - ISO 27001, OWASP, ENS & NIST

> **Proyecto:** ContaPro - Gestión Financiera Personal y Empresarial para España  
> **Versión:** 1.0.0  
> **Fecha:** 14 Junio 2026  
> **Autor:** Security Engineer  
> **Estado:** Aprobado

---

## 1. POLÍTICA DE SEGURIDAD

### 1.1 Principios Fundamentales

1. **Confidencialidad** — Los datos financieros solo son accesibles por usuarios autorizados
2. **Integridad** — Los datos contables no pueden ser modificados sin trazabilidad
3. **Disponibilidad** — El servicio debe estar disponible 99.9% del tiempo
4. **No repudio** — Todas las operaciones quedan registradas en el log de auditoría
5. **Privacidad por diseño** — La protección de datos se integra desde la arquitectura
6. **Mínimo privilegio** — Cada usuario tiene solo los permisos necesarios
7. **Defensa en profundidad** — Múltiples capas de seguridad

### 1.2 Marco Normativo Aplicable

| Normativa | Nivel | Aplicación |
|-----------|-------|------------|
| **ISO 27001** | Internacional | Sistema de Gestión de Seguridad de la Información (SGSI) |
| **ENS** | España | Esquema Nacional de Seguridad (nivel MEDIO) |
| **OWASP ASVS** | Internacional | Application Security Verification Standard (nivel 2) |
| **OWASP Top 10** | Internacional | Prevención de vulnerabilidades web |
| **NIST SDF** | Internacional | Secure Development Framework (SSDF SP 800-218) |
| **GDPR / RGPD** | UE | Protección de datos personales |
| **LOPDGDD** | España | Ley Orgánica de Protección de Datos |
| **PCI DSS** | Internacional | Si se almacenan datos de tarjetas (no aplica inicialmente) |

---

## 2. GESTIÓN DE SECRETOS

### 2.1 Política de Secretos

| Tipo | Almacenamiento | Rotación | Acceso |
|------|---------------|----------|--------|
| Contraseñas de BD | AWS Secrets Manager | 90 días | Solo backend en runtime |
| API Keys externas | AWS Secrets Manager | 180 días | Solo servicios específicos |
| JWT Secret | AWS Secrets Manager | 30 días | Solo Auth Service |
| Encryption Keys | AWS KMS | 1 año | Solo KMS policy |
| OAuth Client Secrets | AWS Secrets Manager | 180 días | Solo Auth Service |
| SSL/TLS Certificates | AWS Certificate Manager | 1 año | Público (CloudFront/ALB) |

### 2.2 Prohibiciones

- ❌ No almacenar secretos en código fuente
- ❌ No almacenar secretos en variables de entorno de CI/CD
- ❌ No compartir secretos por email, Slack o chat
- ❌ No commitear archivos .env
- ❌ No usar contraseñas hardcodeadas

### 2.3 Detección de Secretos

```yaml
# 📁 .gitleaks.toml
[allowlist]
  description = "Global allowlist"

[[rules]]
  id = "aws-access-key"
  description = "AWS Access Key"
  regex = '''(?:A3T[A-Z0-9]|AKIA|AGPA|AIDA|AROA|AIPA|ANPA|ANVA|ASIA)[A-Z0-9]{16}'''
  tags = ["aws", "key"]

[[rules]]
  id = "private-key"
  description = "Private Key"
  regex = '''-----BEGIN\s?[A-Z ]+PRIVATE\s?KEY-----'''
  tags = ["key", "private"]

[[rules]]
  id = "generic-api-key"
  description = "Generic API Key"
  regex = '''(?i)(?:api[_-]?key|apikey|secret[_-]?key|secretkey)[\s]*[:=][\s]*['"][0-9a-zA-Z]{16,}['"]'''
  tags = ["key", "api"]
```

---

## 3. GESTIÓN DE ACCESOS

### 3.1 Modelo de Control de Acceso (RBAC + ABAC)

Se implementa **RBAC (Role-Based Access Control)** como base, con **ABAC (Attribute-Based Access Control)** para casos específicos.

```
Roles del sistema:
├── SUPER_ADMIN     → Acceso total al sistema (solo DevOps/Security)
├── TENANT_ADMIN    → Admin de una organización (gestoría/empresa)
├── ADMIN           → Admin de una cuenta (usuario principal)
├── EDITOR          → Puede crear/editar transacciones
├── VIEWER          → Solo lectura
└── API_USER        → Acceso vía API pública (con límites)
```

### 3.2 Matriz de Permisos

| Recurso | SUPER_ADMIN | TENANT_ADMIN | ADMIN | EDITOR | VIEWER | API_USER |
|---------|-------------|--------------|-------|--------|--------|----------|
| Users:read | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| Users:write | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| Accounts:read | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Accounts:write | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| Transactions:read | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Transactions:write | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| Transactions:delete | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| Categories:write | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| Budgets:write | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| Tax:read | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| Tax:export | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| Audit:read | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| Settings:write | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| API Keys:manage | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |

### 3.3 Autenticación

```mermaid
graph TB
    subgraph "Authentication Flow"
        A[User] --> B[Login Form]
        B --> C{Validate Credentials}
        C -->|Valid| D[Generate JWT Access Token]
        C -->|Invalid| E[Increment Attempt Counter]
        E --> F{Attempts > 5?}
        F -->|Yes| G[Block IP for 15 min]
        F -->|No| B
        
        D --> H[Store Refresh Token in Redis]
        D --> I[Return Access + Refresh Tokens]
        
        I --> J[User makes API request]
        J --> K{Validate JWT}
        K -->|Valid| L[Process Request]
        K -->|Expired| M[Use Refresh Token]
        M --> N{Validate Refresh Token}
        N -->|Valid| D
        N -->|Invalid| O[Force Re-login]
    end
```

### 3.4 Política de Contraseñas

| Requisito | Valor |
|-----------|-------|
| Longitud mínima | 12 caracteres |
| Mayúsculas | Al menos 1 |
| Minúsculas | Al menos 1 |
| Números | Al menos 1 |
| Caracteres especiales | Al menos 1 |
| Historial de contraseñas | Últimas 5 |
| Expiración | 90 días |
| Bloqueo por intentos | 5 intentos fallidos |
| Tiempo de bloqueo | 15 minutos |
| MFA | Opcional (V1+), obligatorio para ADMIN (V2+) |

### 3.5 Sesiones

| Parámetro | Valor |
|-----------|-------|
| Access Token TTL | 15 minutos |
| Refresh Token TTL | 7 días |
| Sesión máxima | 30 días (requiere re-login) |
| Sesiones concurrentes | Permitidas (configurable) |
| Invalidación remota | Sí (Redis blacklist) |
| Rotación de Refresh Token | Sí (cada uso) |

---

## 4. CIFRADO

### 4.1 Cifrado en Tránsito

| Capa | Protocolo | Configuración |
|------|-----------|---------------|
| Cliente → Servidor | TLS 1.3 | HTTPS obligatorio, HSTS |
| API → API | TLS 1.3 | mTLS para servicios internos |
| API → Base de datos | TLS 1.2+ | PostgreSQL SSL mode: verify-full |
| API → Redis | TLS 1.2+ | Redis TLS mode |
| API → MinIO/S3 | HTTPS | S3 over HTTPS |

### 4.2 Cifrado en Reposo

| Componente | Método | Algoritmo |
|-----------|--------|-----------|
| Base de datos | Transparent Data Encryption (TDE) | AES-256 |
| Object Storage (S3) | Server-Side Encryption (SSE-S3) | AES-256 |
| Backups | Client-Side Encryption | AES-256-GCM |
| Datos sensibles en BD | Column-level encryption | AES-256-GCM + KMS |
| Documentos financieros | Client-Side Encryption | AES-256-GCM |

### 4.3 Cifrado de Extremo a Extremo (Datos Sensibles)

```typescript
// Ejemplo de cifrado de datos sensibles a nivel de aplicación
import { KMS } from 'aws-sdk';

export class EncryptionService {
  private kms: KMS;
  private readonly keyId: string;

  constructor() {
    this.kms = new KMS({ region: 'eu-south-2' });
    this.keyId = process.env.KMS_KEY_ID!;
  }

  async encryptSensitiveData(plaintext: string): Promise<string> {
    const result = await this.kms.encrypt({
      KeyId: this.keyId,
      Plaintext: Buffer.from(plaintext, 'utf-8'),
      EncryptionAlgorithm: 'SYMMETRIC_DEFAULT',
    }).promise();
    
    return result.CiphertextBlob!.toString('base64');
  }

  async decryptSensitiveData(ciphertext: string): Promise<string> {
    const result = await this.kms.decrypt({
      CiphertextBlob: Buffer.from(ciphertext, 'base64'),
      EncryptionAlgorithm: 'SYMMETRIC_DEFAULT',
    }).promise();
    
    return result.Plaintext!.toString('utf-8');
  }
}
```

---

## 5. SEGURIDAD EN EL CICLO DE VIDA DEL DESARROLLO (NIST SSDF)

### 5.1 Secure Development Lifecycle

```mermaid
graph LR
    A[Planning] --> B[Design]
    B --> C[Development]
    C --> D[Testing]
    D --> E[Release]
    E --> F[Operations]
    
    A --> G[Threat Modeling]
    B --> H[Security Architecture Review]
    C --> I[SAST + Secrets Scan]
    D --> J[DAST + Penetration Test]
    E --> K[Security Sign-off]
    F --> L[Vulnerability Management]
```

### 5.2 Prácticas de Codificación Segura

| Práctica | Descripción | Referencia |
|----------|-------------|------------|
| **Input Validation** | Validar y sanitizar todo input de usuario | OWASP ASVS V5 |
| **Output Encoding** | Codificar output para prevenir XSS | OWASP ASVS V6 |
| **SQL Injection Prevention** | Usar Prisma (ORM parametrizado) | OWASP ASVS V5.3 |
| **Authentication** | JWT + bcrypt + rate limiting | OWASP ASVS V2 |
| **Session Management** | Redis + secure cookies + httpOnly | OWASP ASVS V3 |
| **Access Control** | RBAC + ABAC, validación en backend | OWASP ASVS V4 |
| **CSRF Protection** | Tokens CSRF en formularios | OWASP ASVS V13 |
| **CORS Configuration** | Whitelist de orígenes permitidos | OWASP ASVS V14 |
| **Secure Headers** | CSP, HSTS, X-Frame-Options, X-Content-Type-Options | OWASP ASVS V14 |
| **Error Handling** | No exponer stack traces en producción | OWASP ASVS V7 |
| **Logging** | No loggear datos sensibles (PII, contraseñas) | OWASP ASVS V7 |
| **File Upload** | Validar tipo, tamaño, scan antivirus | OWASP ASVS V12 |

### 5.3 OWASP Top 10 - Mitigaciones

| # | Vulnerabilidad | Mitigación en ContaPro |
|---|---------------|----------------------|
| 1 | Broken Access Control | RBAC + validación en cada endpoint |
| 2 | Cryptographic Failures | AES-256, TLS 1.3, KMS |
| 3 | Injection | Prisma ORM (parametrizado), validación estricta |
| 4 | Insecure Design | Threat modeling, security review |
| 5 | Security Misconfiguration | IaC, configuraciones auditadas |
| 6 | Vulnerable Components | Dependabot, Snyk, actualización automática |
| 7 | Auth Failures | JWT + MFA + rate limiting |
| 8 | Data Integrity Failures | Audit trail inmutable, firmas digitales |
| 9 | Logging Failures | Logging estructurado, sin PII |
| 10 | SSRF | URL whitelist, validación de destinos |

---

## 6. GESTIÓN DE INCIDENTES

### 6.1 Clasificación de Incidentes

| Nivel | Descripción | Tiempo de respuesta | Ejemplo |
|-------|-------------|---------------------|---------|
| **SEV-1** | Brecha de seguridad con exposición de datos | < 15 min | Fuga de datos financieros |
| **SEV-2** | Intento de acceso no autorizado | < 1h | Ataque de fuerza bruta |
| **SEV-3** | Vulnerabilidad crítica en dependencia | < 4h | CVE crítico en librería |
| **SEV-4** | Vulnerabilidad de baja/media | < 72h | CVE medio en dependencia |

### 6.2 Plan de Respuesta a Incidentes

```mermaid
graph TB
    A[Incident Detected] --> B{Severity?}
    B -->|SEV-1| C[Activate War Room]
    B -->|SEV-2| D[Notify Security Lead]
    B -->|SEV-3| E[Create Jira Ticket]
    B -->|SEV-4| F[Add to Backlog]
    
    C --> G[Contain: Isolate affected systems]
    G --> H[Eradicate: Remove threat]
    H --> I[Recover: Restore from backup]
    I --> J[Post-mortem within 24h]
    
    D --> K[Investigate: Logs, traces]
    K --> L[Block: Update WAF rules]
    L --> M[Report: Document incident]
    
    J --> N[Update Security Policies]
    M --> N
    E --> N
    F --> N
```

### 6.3 Notificación a Autoridades (GDPR)

| Escenario | Plazo | Acción |
|-----------|-------|--------|
| Brecha de datos personales | 72h | Notificar a AEPD |
| Riesgo alto para derechos | Sin demora | Notificar a afectados |
| Brecha documentada | 30 días | Registrar en el log de brechas |

---

## 7. THREAT MODELING

### 7.1 Metodología STRIDE

| Categoría | Amenaza | Mitigación |
|-----------|---------|------------|
| **S**poofing | Suplantación de identidad | MFA, JWT, rate limiting |
| **T**ampering | Modificación de datos contables | Audit trail inmutable, cifrado |
| **R**epudiation | Negación de operaciones | Event Sourcing, logs firmados |
| **I**nformation Disclosure | Exposición de datos financieros | Cifrado E2E, RBAC, TLS |
| **D**enial of Service | Indisponibilidad del servicio | Rate limiting, auto-scaling, WAF |
| **E**levation of Privilege | Escalada de privilegios | RBAC, validación server-side |

### 7.2 Diagrama de Flujo de Datos (DFD)

```mermaid
graph TB
    subgraph "Trust Boundary: Internet"
        A[User Browser] -->|HTTPS| B[Cloudflare CDN]
    end
    
    subgraph "Trust Boundary: DMZ"
        B -->|HTTPS| C[ALB / Nginx]
    end
    
    subgraph "Trust Boundary: Application"
        C -->|HTTPS| D[Next.js PWA]
        C -->|HTTPS| E[NestJS API]
        E --> F[Auth Service]
    end
    
    subgraph "Trust Boundary: Data"
        E -->|TLS| G[PostgreSQL]
        E -->|TLS| H[Redis]
        E -->|HTTPS| I[MinIO/S3]
        F -->|TLS| H
    end
    
    subgraph "Trust Boundary: External"
        E -->|TLS + API Key| J[Banks PSD2]
        E -->|TLS| K[Email Service]
        E -->|TLS| L[OCR Service]
    end
    
    style A fill:#f9f,stroke:#333
    style B fill:#bbf,stroke:#333
    style C fill:#bbf,stroke:#333
    style D fill:#bfb,stroke:#333
    style E fill:#bfb,stroke:#333
    style F fill:#bfb,stroke:#333
    style G fill:#fbb,stroke:#333
    style H fill:#fbb,stroke:#333
    style I fill:#fbb,stroke:#333
```

### 7.3 Matriz de Riesgos

| Amenaza | Probabilidad | Impacto | Riesgo | Mitigación |
|---------|-------------|---------|--------|------------|
| SQL Injection | Baja | Crítico | Medio | Prisma ORM, parametrización |
| XSS | Media | Alto | Alto | CSP, output encoding, React sanitization |
| CSRF | Media | Medio | Medio | SameSite cookies, CSRF tokens |
| Fuga de datos por error humano | Media | Crítico | Alto | Cifrado, RBAC, auditoría |
| Ataque DDoS | Baja | Alto | Medio | Cloudflare, rate limiting, auto-scaling |
| Robo de sesión | Baja | Alto | Medio | JWT corto, refresh token rotación |
| API abuse | Media | Medio | Medio | Rate limiting por API key |
| Dependency confusion | Baja | Alto | Medio | Package lock, Snyk, verified publishers |

---

## 8. CUMPLIMIENTO ENS (ESQUEMA NACIONAL DE SEGURIDAD)

### 8.1 Nivel de Seguridad: MEDIO

El sistema se clasifica como **nivel MEDIO** según ENS (RD 311/2022) por:

- [Dimensión] **Disponibilidad**: Datos financieros importantes para el negocio
- [Dimensión] **Integridad**: Requisitos de precisión contable y fiscal
- [Dimensión] **Confidencialidad**: Datos financieros y personales sensibles
- [Dimensión] **Trazabilidad**: Obligación legal de auditoría de operaciones
- [Dimensión] **Autenticidad**: Verificación de identidad de usuarios

### 8.2 Medidas ENS Aplicables

| Categoría | Medida | Implementación |
|-----------|--------|---------------|
| **org.1** | Política de Seguridad | Este documento |
| **org.2** | Normativa de Seguridad | Políticas internas |
| **org.3** | Procedimientos de Seguridad | Runbooks |
| **org.4** | Proceso de Autorización | RBAC + aprobación |
| **op.1** | Análisis de Riesgos | Threat modeling trimestral |
| **op.2** | Gestión de Personal | Formación, NDA, roles |
| **op.3** | Gestión de Activos | Inventario de activos |
| **op.4** | Gestión de Incidentes | IR plan (sección 6) |
| **op.5** | Continuidad de Negocio | DR plan |
| **op.6** | Monitorización | Prometheus + Grafana |
| **mp.1** | Protección de Instalaciones | AWS Security Groups |
| **mp.2** | Protección de Hardware | AWS managed services |
| **mp.3** | Protección de Comunicaciones | TLS 1.3, VPN |
| **mp.4** | Protección de Soportes | Cifrado, destrucción segura |
| **mp.5** | Protección de Aplicaciones | OWASP ASVS nivel 2 |
| **mp.6** | Protección de Datos | Cifrado, clasificación |
| **mp.7** | Protección de Servicios | WAF, rate limiting |
| **mp.8** | Protección de Equipos | Hardening, parches |
| **ms.1** | Gestión de Incidencias | SIEM, alertas |
| **ms.2** | Registro de Actividad | Audit trail |
| **ms.3** | Gestión de Vulnerabilidades | Snyk, pentest |

### 8.3 Documentación ENS Requerida

| Documento | Estado | Responsable |
|-----------|--------|-------------|
| Política de Seguridad (PS) | ✅ Este documento | Security Lead |
| Declaración de Aplicabilidad (DA) | 📝 Pendiente | Security Lead |
| Análisis de Riesgos | 📝 Pendiente | Security Lead |
| Plan de Adecuación | 📝 Pendiente | Security Lead |
| Informe de Auditoría ENS | 📝 Pendiente (V2) | Auditor externo |
| SOA (Statement of Applicability) | 📝 Pendiente | Security Lead |

---

## 9. SEGURIDAD EN LA INFRAESTRUCTURA

### 9.1 Hardening de Servidores

```yaml
# 📁 ansible/hardening.yml
- name: Apply security hardening
  hosts: all
  tasks:
    - name: Disable root SSH login
      lineinfile:
        path: /etc/ssh/sshd_config
        regexp: '^PermitRootLogin'
        line: 'PermitRootLogin no'
    
    - name: Configure fail2ban
      service:
        name: fail2ban
        state: started
        enabled: yes
    
    - name: Set kernel parameters
      sysctl:
        name: "{{ item.name }}"
        value: "{{ item.value }}"
      loop:
        - { name: 'net.ipv4.tcp_syncookies', value: '1' }
        - { name: 'net.ipv4.conf.all.rp_filter', value: '1' }
        - { name: 'net.ipv4.conf.all.accept_redirects', value: '0' }
    
    - name: Install and configure auditd
      service:
        name: auditd
        state: started
        enabled: yes
```

### 9.2 Seguridad en Contenedores

```dockerfile
# 📁 Dockerfile (multi-stage build)
# Stage 1: Build
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
RUN npm run build

# Stage 2: Production (distroless)
FROM gcr.io/distroless/nodejs20-debian12
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package.json ./

# Security: run as non-root
USER 1000:1000

EXPOSE 3000
CMD ["dist/main.js"]
```

### 9.3 Network Security

```hcl
# 📁 terraform/security_groups.tf
resource "aws_security_group" "api" {
  name        = "contapro-api-sg"
  description = "Security group for ContaPro API"
  vpc_id      = aws_vpc.main.id

  ingress {
    description = "HTTPS from ALB"
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    security_groups = [aws_security_group.alb.id]
  }

  ingress {
    description = "Health check from ALB"
    from_port   = 3000
    to_port     = 3000
    protocol    = "tcp"
    security_groups = [aws_security_group.alb.id]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_security_group" "database" {
  name        = "contapro-db-sg"
  description = "Security group for ContaPro database"
  vpc_id      = aws_vpc.main.id

  ingress {
    description = "PostgreSQL from API"
    from_port   = 5432
    to_port     = 5432
    protocol    = "tcp"
    security_groups = [aws_security_group.api.id]
  }
}
```

---

## 10. AUDITORÍA Y CUMPLIMIENTO

### 10.1 Log de Auditoría

| Evento | Registrado | Retención |
|--------|-----------|-----------|
| Inicio de sesión | ✅ | 2 años |
| Cambio de contraseña | ✅ | 2 años |
| Creación/Modificación de transacción | ✅ | 5 años (legal) |
| Eliminación de transacción | ✅ | 5 años (legal) |
| Cambio de roles/permisos | ✅ | 2 años |
| Exportación de datos | ✅ | 2 años |
| Acceso a API | ✅ | 1 año |
| Cambios en configuración | ✅ | 2 años |
| Intentos fallidos de autenticación | ✅ | 1 año |

### 10.2 Periodicidad de Auditorías

| Tipo | Frecuencia | Realizado por |
|------|------------|---------------|
| Revisión de logs | Diaria | Automatizado (SIEM) |
| Escaneo de vulnerabilidades | Semanal | Automatizado |
| Revisión de accesos | Mensual | Security Lead |
| Prueba de penetración | Trimestral | Externo |
| Auditoría ENS | Anual | Auditor acreditado |
| Auditoría ISO 27001 | Anual | Auditor acreditado |
| Revisión de cumplimiento GDPR | Anual | DPO |

---

## 11. PLAN DE FORMACIÓN EN SEGURIDAD

| Rol | Formación | Frecuencia |
|-----|-----------|------------|
| Todos los empleados | Seguridad básica, phishing, contraseñas | Anual |
| Desarrolladores | OWASP Top 10, Secure Coding | Semestral |
| DevOps | Hardening, network security, IAM | Semestral |
| Product Managers | Privacidad por diseño, GDPR | Anual |
| Security Team | Threat modeling, nuevas amenazas | Trimestral |

---

## 12. CONTACTOS DE SEGURIDAD

| Rol | Persona | Email | Teléfono |
|-----|---------|-------|----------|
| Security Lead | TBD | security@contapro.com | - |
| DPO (Data Protection Officer) | TBD | dpo@contapro.com | - |
| Incident Response | TBD | security@contapro.com | 24/7 |
| Bug Bounty | TBD | security@contapro.com | - |

**Reportar vulnerabilidades:** security@contapro.com (cifrado PGP disponible)
**Tiempo de respuesta esperado:** < 24h para reportes de seguridad