# Incident Runbook

**See:** [SECURITY.md Section 6](../../SECURITY.md#6-gestión-de-incidentes) for the complete incident response procedures.

## Quick Reference

| Severity | Response Time | Notify |
|----------|--------------|--------|
| SEV-1 (Data breach) | < 15 min | War Room + CTO |
| SEV-2 (Unauthorized access) | < 1h | Security Lead |
| SEV-3 (Critical vulnerability) | < 4h | Create Jira ticket |
| SEV-4 (Low/medium vulnerability) | < 72h | Add to backlog |

## Common Incidents

### High API Latency
1. Check Grafana dashboard for p95 latency
2. Identify slow endpoints
3. Check database query performance
4. Check Redis cache hit rate
5. Scale horizontally if needed

### Database Connection Issues
1. Check RDS connection count
2. Verify connection pooling configuration
3. Check for slow queries
4. Restart connection pool if needed
5. Scale RDS instance if necessary