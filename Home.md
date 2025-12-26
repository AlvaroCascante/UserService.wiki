# UserService API Documentation

Welcome to the UserService API documentation. This microservice provides comprehensive user, person, and application management with role-based access control.

## Base URL
```
/api
```

## Authentication
Most endpoints require authentication via JWT tokens. Use the `/api/auth/login` endpoint to obtain access tokens.

## Available Endpoint Groups

- [Authentication](Authentication-Endpoints) - Login, token refresh, password recovery
- [User Management](User-Management-Endpoints) - User CRUD operations
- [Person Management](Person-Management-Endpoints) - Person data management
- [Phone Management](Phone-Management-Endpoints) - Phone number management
- [Address Management](Address-Management-Endpoints) - Address management
- [Profile Management](Profile-Management-Endpoints) - User profile management
- [Application Management](Application-Management-Endpoints) - Application and role management
- [Default Data Management](Default-Data-Management-Endpoints) - System default data
- [Execution Tracking](Execution-Tracking-Endpoints) - Execution logs
- [JWKS](JWKS-Endpoint) - Public key discovery

## Security Roles

- **ADMIN**: Administrative access to user and person management
- **SYSTEM**: System-level access to applications and default data
- **USER**: Standard user access with resource-level permissions

## Common Response Format

```json
{
  "data": { },
  "timestamp": "2025-12-26T10:00:00Z"
}
```

## Pagination

Paginated endpoints use the following query parameters:
- `page`: Page number (default: 0)
- `size`: Page size (default: 10)