# Database Runbook

## Common Operations

### Backup
```bash
# Manual backup
pg_dump -h localhost -U contapro -d contapro > backup_$(date +%Y%m%d).sql

# Restore
psql -h localhost -U contapro -d contapro < backup_20260614.sql
```

### Migration
```bash
# Create migration
npx prisma migrate dev --name add_vat_table

# Apply to production
npx prisma migrate deploy

# Rollback
npx prisma migrate resolve --rolled-back "20260614000001_add_vat_table"
```

### Performance
```bash
# Check slow queries
SELECT query, calls, total_time, mean_time 
FROM pg_stat_statements 
ORDER BY mean_time DESC 
LIMIT 10;

# Check active connections
SELECT pid, state, application_name, query 
FROM pg_stat_activity;