# Disaster Recovery Plan

## DR Scenarios

| Scenario | RTO | RPO | Action |
|----------|-----|-----|--------|
| Single instance failure | < 5 min | None | Auto-restart via Docker/K8s |
| Availability Zone outage | < 1h | < 15 min | Failover to secondary AZ |
| Region outage | < 4h | < 15 min | Activate DR region |
| Data corruption | < 4h | < 24h | Restore from daily backup |
| Total loss | < 8h | < 24h | Full restore from backups + IaC |

## DR Environment

- **Location:** AWS secondary region (e.g., eu-west-1 Ireland)
- **Database:** Cross-region read replica, promoted on failover
- **Storage:** S3 cross-region replication
- **DNS:** Cloudflare failover (health check based)
- **State:** Warm standby (scaled down, ready to scale up)