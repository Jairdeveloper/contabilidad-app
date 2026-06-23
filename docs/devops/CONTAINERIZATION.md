# Containerization

**See:** [SECURITY.md Section 9.2](../../SECURITY.md#92-seguridad-en-contenedores) for Dockerfile multi-stage build configuration.

## Images

| Service | Base Image | Registry |
|---------|-----------|----------|
| Backend (NestJS) | gcr.io/distroless/nodejs20 | ECR / GHCR |
| Frontend (Next.js) | nginx:alpine | ECR / GHCR |
| OCR (Python) | python:3.11-slim | ECR / GHCR |
| PostgreSQL | postgres:16-alpine | Docker Hub |
| Redis | redis:7-alpine | Docker Hub |
| MinIO | minio/minio:latest | Docker Hub |

## Security

- All images use distroless or alpine base
- Run as non-root user (UID 1000)
- Multi-stage builds to minimize attack surface
- Regular vulnerability scanning (Trivy)
- Image signing (Docker Content Trust)