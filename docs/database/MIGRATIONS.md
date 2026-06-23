# Database Migrations

**Tool:** Prisma Migrate  
**Location:** `prisma/migrations/`

## Strategy

- All schema changes via Prisma migrations
- Each migration is atomic and reversible
- Migrations are applied automatically in CI/CD pipeline
- Rollback via `prisma migrate resolve --rolled-back`

## Naming Convention

```
YYYYMMDDHHMMSS_description
Example: 20260614000001_create_users_table