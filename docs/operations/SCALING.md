# Scaling Strategy

## Horizontal Scaling

| Component | MVP Strategy | V2+ Strategy |
|-----------|-------------|--------------|
| Backend API | Vertical (t3.medium → t3.large) | Horizontal (3-5 pods behind ALB) |
| PostgreSQL | Vertical (db.t3.medium) | Read replicas for dashboard/reports |
| Redis | Single instance | Redis Cluster |
| Frontend | Static via CDN | Static via CDN (stateless) |
| OCR | Single Python service | Dedicated worker pool |

## Auto-scaling Triggers

- CPU > 70% for 5 minutes → add pod
- Memory > 80% for 5 minutes → add pod
- Request latency p95 > 300ms → add pod
- Queue depth > 100 → add worker