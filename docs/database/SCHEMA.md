# Database Schema

**See:** [IMPLEMENTATION_PLAN.md Section 7.2](../../IMPLEMENTATION_PLAN.md#72-esquema-de-base-de-datos-diagrama-er) for the complete ER diagram and table definitions.

## Key Tables

| Table | Module | Notes |
|-------|--------|-------|
| tenants | Multi-tenant | Root entity for SaaS |
| users | Auth | All platform users |
| accounts | Accounting | Bank, cash, credit card accounts |
| categories | Accounting | Hierarchical (parent_id) |
| transactions | Accounting | Core financial records |
| recurring_transactions | Accounting | Automated transaction generation |
| bank_transactions | Reconciliation | Imported bank movements |
| reconciliation_matches | Reconciliation | Links bank → app transactions |
| budgets | Accounting | Spending limits |
| documents | Document Management | File metadata + S3 path |
| tax_records | Tax | Tax calculations (303, 130, 200) |
| audit_events | Audit | Immutable event log |

## Key Patterns

- All tables include `tenant_id` for multi-tenant isolation
- UUID primary keys for all entities
- Soft delete (`deleted_at`) for financial records
- `created_at` / `updated_at` timestamps on all tables
- `audit_events` table has immutability constraints (no UPDATE/DELETE)