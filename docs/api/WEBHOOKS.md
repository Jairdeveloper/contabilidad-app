# Webhooks

**Status:** 📝 Planned (V3)

Webhooks allow external services to receive real-time notifications when events occur in ContaPro.

## Supported Events (V3)

- `transaction.created` - A new transaction was created
- `transaction.updated` - A transaction was modified
- `transaction.deleted` - A transaction was deleted
- `account.balance_changed` - Account balance updated
- `reconciliation.completed` - Bank reconciliation finished
- `budget.threshold_reached` - Budget limit exceeded
- `tax.period_ready` - Tax period ready for filing

## Delivery

- POST to configured URL
- Signed with HMAC-SHA256 secret
- Retry policy: 3 attempts with exponential backoff
- Dead letter queue after failed attempts