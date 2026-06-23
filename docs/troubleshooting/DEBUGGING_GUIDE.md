# Debugging Guide

## Backend Debugging

```bash
# Run backend in debug mode
cd apps/backend && npm run start:debug

# Attach VS Code debugger
# Launch config in .vscode/launch.json
```

## Frontend Debugging

```bash
# Run frontend in dev mode
cd apps/frontend && npm run dev

# Open React DevTools in browser
# Check Service Worker in Chrome DevTools > Application > Service Workers
```

## API Debugging

```bash
# Test API endpoint
curl -X POST http://localhost:3000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@contapro.com","password":"test123"}'

# Check logs
docker compose logs -f backend
```

## Database Debugging

```bash
# Connect to database
psql -h localhost -U contapro -d contapro

# Watch queries
docker compose logs -f postgres