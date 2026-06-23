# API Specification

**Status:** 📝 Planning  
**Standard:** OpenAPI 3.1  
**Full spec:** Will be auto-generated from NestJS decorators using `@nestjs/swagger`

## API Principles

- RESTful design with meaningful HTTP status codes
- Versioned via URL prefix: `/api/v1/`, `/api/v2/`
- JSON request/response bodies
- Consistent error format: `{ error: { code, message, details } }`
- Pagination: cursor-based for lists
- Rate limiting: per API key / per user

## Endpoints Overview (MVP)

### Auth
| Method | Path | Description |
|--------|------|-------------|
| POST | /api/v1/auth/register | Register new user |
| POST | /api/v1/auth/login | Login |
| POST | /api/v1/auth/refresh | Refresh JWT token |
| POST | /api/v1/auth/logout | Invalidate session |
| POST | /api/v1/auth/forgot-password | Send reset email |
| POST | /api/v1/auth/reset-password | Reset password |

### Accounts
| Method | Path | Description |
|--------|------|-------------|
| GET | /api/v1/accounts | List user accounts |
| POST | /api/v1/accounts | Create account |
| GET | /api/v1/accounts/:id | Get account detail |
| PATCH | /api/v1/accounts/:id | Update account |
| DELETE | /api/v1/accounts/:id | Soft delete account |

### Transactions
| Method | Path | Description |
|--------|------|-------------|
| GET | /api/v1/transactions | List transactions (paginated) |
| POST | /api/v1/transactions | Create transaction |
| GET | /api/v1/transactions/:id | Get transaction detail |
| PATCH | /api/v1/transactions/:id | Update transaction |
| DELETE | /api/v1/transactions/:id | Soft delete transaction |
| POST | /api/v1/transactions/:id/split | Split transaction |

### Categories
| Method | Path | Description |
|--------|------|-------------|
| GET | /api/v1/categories | List categories |
| POST | /api/v1/categories | Create category |
| PATCH | /api/v1/categories/:id | Update category |
| DELETE | /api/v1/categories/:id | Delete category |

**Full specification** will be auto-generated at `/api/docs` endpoint in the running application.