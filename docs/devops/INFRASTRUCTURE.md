# Infrastructure as Code

**Tool:** Terraform + AWS  
**Location:** `infrastructure/terraform/`

## Components

| Component | AWS Service | Terraform Module |
|-----------|-------------|-----------------|
| Networking | VPC, Subnets, Security Groups | `modules/networking` |
| Compute | ECS / EKS | `modules/compute` |
| Database | RDS PostgreSQL | `modules/database` |
| Cache | ElastiCache Redis | `modules/cache` |
| Storage | S3 + MinIO | `modules/storage` |
| CDN | CloudFront | `modules/cdn` |
| DNS | Route53 | `modules/dns` |
| Monitoring | CloudWatch | `modules/monitoring` |
| CI/CD | GitHub Actions | CI/CD pipeline (not Terraform) |

## Environments

| Environment | Workspace | State File Location |
|-------------|-----------|---------------------|
| Development | dev | s3://contapro-terraform-state/dev/ |
| Staging | staging | s3://contapro-terraform-state/staging/ |
| Production | prod | s3://contapro-terraform-state/prod/ |
| DR | dr | s3://contapro-terraform-state/dr/ |