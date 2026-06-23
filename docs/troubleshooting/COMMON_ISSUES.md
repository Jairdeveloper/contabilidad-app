# Common Issues & Solutions

## Development

| Issue | Solution |
|-------|----------|
| Port 3000 already in use | `kill $(lsof -t -i:3000)` or change port in `.env` |
| Prisma migration fails | `npx prisma migrate reset` (resets DB) |
| Redis connection refused | `docker compose up -d redis` |
| MinIO not accessible | Check `MINIO_ROOT_USER` and `MINIO_ROOT_PASSWORD` in `.env` |
| TypeScript errors | `npm run typecheck` to see all errors |
| Tests failing locally | Ensure `DATABASE_URL` points to local test DB |

## Production

| Issue | Solution |
|-------|----------|
| High memory usage | Check for memory leaks in background jobs |
| Slow dashboard | Check materialized view refresh status |
| CSV import fails | Validate CSV encoding (UTF-8 required) |
| PDF generation timeout | Check Puppeteer/PDFKit resources |
| Email not sending | Verify SES credentials and DKIM configuration |