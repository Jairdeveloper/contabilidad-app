# CONTRIBUTING - Guía para Contribuidores

> **Proyecto:** ContaPro  
> **Última actualización:** 14 Junio 2026

---

## Proceso de Contribución

1. **Fork** el repositorio
2. Crea una **branch** desde `develop`: `feature/descripcion-corta`
3. Sigue los **estándares de código**
4. Añade **tests** para tu código
5. Asegura que **todos los tests pasan**
6. Actualiza la **documentación**
7. Crea un **Pull Request** a `develop`

## Convenciones

### Git Flow

```
main        → Producción
develop     → Integración
feature/*   → Nuevas features
release/*   → Preparación de release
hotfix/*    → Correcciones urgentes
```

### Conventional Commits

```
feat:         Nueva funcionalidad
fix:          Corrección de bug
docs:         Documentación
style:        Formato, estilos (sin cambio lógico)
refactor:     Refactorización de código
test:         Tests
chore:        Tareas de mantenimiento
security:     Cambios de seguridad
perf:         Mejoras de rendimiento
```

**Formato:** `tipo(alcance): descripción corta`

Ejemplos:
- `feat(transactions): add transaction split functionality`
- `fix(auth): resolve rate limiting on login`
- `docs(api): update OpenAPI specification`

### Code Style

- TypeScript estricto (`strict: true`)
- ESLint + Prettier (configuraciones en repositorio)
- 2 espacios de indentación
- 120 caracteres máximo por línea
- Nombres en inglés para código
- Comentarios JSDoc para funciones públicas

## Pull Request Checklist

- [ ] Código sigue los estándares (linting pasa)
- [ ] Tests unitarios añadidos/actualizados
- [ ] Tests de integración para nuevos endpoints
- [ ] Cobertura de tests ≥ 85%
- [ ] Sin vulnerabilidades (Snyk pasa)
- [ ] Documentación actualizada
- [ ] CHANGELOG.md actualizado
- [ ] PR description clara con screenshot si aplica

## Code Review

Todos los PRs requieren al menos 1 approval:
- **Features:** 2 approvals (Tech Lead + otro developer)
- **Hotfix:** 1 approval (Tech Lead)
- **Docs:** 1 approval (Technical Writer o Tech Lead)

## Dependencias

No añadir dependencias sin aprobación del Tech Lead.  
Toda dependencia debe tener licencia compatible (MIT, Apache-2.0, BSD).

## Reportar Issues

Usar las plantillas de GitHub:
- 🐛 **Bug report:** `bug_report.md`
- ✨ **Feature request:** `feature_request.md`
- 🔒 **Security report:** Email a security@contapro.com (no GitHub issues)