# Backup & Recovery Plan

## Strategy

| Component | Backup Type | Frequency | Retention | Location |
|-----------|-------------|-----------|-----------|----------|
| PostgreSQL | pg_dump (full) | Daily | 30 days | S3 (encrypted) |
| PostgreSQL | WAL archiving | Continuous | 7 days | S3 (encrypted) |
| MinIO/S3 | Cross-region replication | Real-time | N/A | Secondary region |
| Redis | RDB snapshots | Hourly | 24h | EBS volume |
| Config | Infrastructure as Code | Git | Permanent | GitHub |

## Recovery Objectives

- **RPO (Recovery Point Objective):** < 15 min
- **RTO (Recovery Time Objective):** < 4 hours
- **DR Test Frequency:** Quarterly