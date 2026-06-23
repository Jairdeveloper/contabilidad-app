# Module Dependencies

See [IMPLEMENTATION_PLAN.md Section 12](../../IMPLEMENTATION_PLAN.md#12-matriz-de-dependencias-entre-módulos) for the complete module dependency matrix.

## Key Rules

1. Modules depend on repository interfaces, not implementations
2. No direct database table access across modules
3. Inter-module communication via events (Event Bus)
4. Each module owns its database tables