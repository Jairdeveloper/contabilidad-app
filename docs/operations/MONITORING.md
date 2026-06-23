# Monitoring & Alerting

**See:** [IMPLEMENTATION_PLAN.md Section 13](../../IMPLEMENTATION_PLAN.md#13-observabilidad) for the complete observability stack.

## Stack

| Component | Tool | Purpose |
|-----------|------|---------|
| Metrics | Prometheus + Grafana | System and business KPIs |
| Logs | Winston + Loki | Centralized structured logging |
| Tracing | OpenTelemetry + Jaeger | Distributed tracing |
| Uptime | UptimeRobot | External availability monitoring |
| Errors | Sentry | Error tracking and crash reporting |
| Alerts | Grafana Alerting | Incident notifications |

## Key Monitored Metrics

- API response time (p50, p95, p99)
- Error rate (4xx, 5xx)
- CPU/Memory per service
- Database connections and query performance
- Active users and transactions per minute
- Queue length (Bull/Redis)
- S3/MinIO storage usage