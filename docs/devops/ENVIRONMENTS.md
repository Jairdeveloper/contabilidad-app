# Environment Management

## Environment Matrix

| Feature | Development | Staging | Production | DR |
|---------|-------------|---------|------------|-----|
| URL | dev.contapro.com | staging.contapro.com | app.contapro.com | dr.contapro.com |
| DB Size | db.t3.micro | db.t3.small | db.t3.medium + replicas | db.t3.medium |
| Backend Instances | 1 | 1 | 3+ (HA) | 1 (warm) |
| Redis | 1 instance | 1 instance | Cluster | 1 instance |
| Monitoring | Basic | Full | Full + Alerts | Basic |
| Backups | Daily | Daily | Daily + WAL | Daily |
| Deploy | Auto (develop) | Manual (release) | Manual (main) | Manual |

## Promotion Path

```
Development (auto-deploy) → Staging (manual promotion) → Production (approval gate)