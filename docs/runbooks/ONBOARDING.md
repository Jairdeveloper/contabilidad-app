# Developer Onboarding

**See:** [PROJECT_GOVERNANCE.md Section 9](../../PROJECT_GOVERNANCE.md#9-onboarding-de-nuevos-miembros) for the complete onboarding plan.

## Quick Start

```bash
# Clone repository
git clone git@github.com:contapro/contapro.git
cd contapro

# Copy environment files
cp apps/backend/.env.example apps/backend/.env
cp apps/frontend/.env.example apps/frontend/.env

# Start development environment
docker compose up -d

# Install dependencies
cd apps/backend && npm install
cd apps/frontend && npm install

# Run database migrations
cd apps/backend && npx prisma migrate dev

# Seed data
npx prisma db seed

# Start development servers
npm run dev  # Starts both backend and frontend
```

## First Day Checklist

- [ ] Read README.md and CONTRIBUTING.md
- [ ] Read MASTER_INDEX.md
- [ ] Set up local development environment
- [ ] Create first PR (documentation or small bug fix)
- [ ] Meet the team in daily standup