# Deployment Strategy

**See:** [IMPLEMENTATION_PLAN.md Section 10](../../IMPLEMENTATION_PLAN.md#10-arquitectura-de-despliegue) for deployment architecture diagrams.

## Overview

| Phase | Infrastructure | Orchestration |
|-------|---------------|---------------|
| MVP-V1 | AWS EC2 (t3.medium) | Docker Compose |
| V2-V3 | AWS EKS (2-5 nodes) | Kubernetes |
| V3+ | AWS EKS (multi-AZ) | Kubernetes + HPA |

## Environments

| Environment | URL | Purpose | Deploy Trigger |
|-------------|-----|---------|---------------|
| Development | dev.contapro.com | Integration testing | PR merge to develop |
| Staging | staging.contapro.com | Pre-production validation | Release branch |
| Production | app.contapro.com | Live service | Merge to main |
| DR | dr.contapro.com | Disaster recovery | Manual failover |

## Deployment Process

1. Build Docker image with unique tag ($GIT_SHA)
2. Push to container registry (ECR)
3. Update Kubernetes manifest / docker-compose
4. Rolling update with health checks
5. Smoke tests post-deploy
6. Monitor for 15 minutes
7. Auto-rollback on failure