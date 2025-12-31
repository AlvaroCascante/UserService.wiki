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

## Resume 
# API Endpoints Documentation

This page provides a complete reference of all REST API endpoints available in the UserService application.

## Table of Contents
- [Authentication](#authentication)
- [Applications](#applications)
- [Users](#users)
- [Persons](#persons)
- [Addresses](#addresses)
- [Phones](#phones)
- [Profiles](#profiles)
- [Default Data](#default-data)
- [JWKS](#jwks)

---

## Authentication

Endpoints for user authentication and password management.

| Path | Method | Role/Ownership | Description |
|------|--------|----------------|-------------|
| `/api/auth/login` | POST | None (public) | Authenticate user and get access tokens for an application |
| `/api/auth/refresh` | POST | None (public) | Refresh access token using refresh token |
| `/api/auth/forgot-password` | POST | None (public) | Request password recovery for a user |
| `/api/auth/reset` | POST | ADMIN | Reset user credentials |

---

## Applications

Manage applications and their associated roles and users.

| Path | Method | Role/Ownership | Description |
|------|--------|----------------|-------------|
| `/api/applications/page` | GET | SYSTEM | Get paginated list of all applications |
| `/api/applications/{id}` | GET | SYSTEM | Get application details by ID |
| `/api/applications/search` | GET | SYSTEM | Search applications by name |
| `/api/applications` | POST | SYSTEM | Create a new application |
| `/api/applications/{id}` | PUT | SYSTEM | Update application details |
| `/api/applications/{id}` | DELETE | SYSTEM | Delete an application |
| `/api/applications/{id}/role` | POST | SYSTEM | Add a role to an application |
| `/api/applications/{id}/user` | POST | SYSTEM | Add a user to an application |
| `/api/applications/{id}/user/{username}` | DELETE | SYSTEM | Remove user from an application |
| `/api/applications/{id}/role/{roleId}` | DELETE | SYSTEM | Remove role from an application |

---

## Users

Manage user accounts and credentials.

| Path | Method | Role/Ownership | Description |
|------|--------|----------------|-------------|
| `/api/users/page` | GET | ADMIN | Get paginated list of all users |
| `/api/users/{id}` | GET | ID ownership | Get user details by ID |
| `/api/users/{idUser}/{idApplication}` | GET | ID ownership | Get user's roles for specific application |
| `/api/users/username/{username}` | GET | ADMIN | Get user by username |
| `/api/users/{id}` | PUT | ADMIN | Update user information |
| `/api/users/{id}` | DELETE | ADMIN | Delete a user |
| `/api/users/{id}/reset-password` | POST | ID ownership | Reset user password |

---

## Persons

Manage person entities and their personal information.

| Path | Method | Role/Ownership | Description |
|------|--------|----------------|-------------|
| `/api/persons/status/{status}` | GET | ADMIN | Get persons by active status |
| `/api/persons/page` | GET | ADMIN | Get paginated list of all persons |
| `/api/persons/{id}` | GET | ID ownership | Get person details by ID |
| `/api/persons/idNumber/{idNumber}` | GET | ID ownership | Get person by identification number |
| `/api/persons/{id}` | PUT | ID ownership | Update person information |
| `/api/persons/{id}` | DELETE | ID ownership | Delete a person |

---

## Addresses

Manage addresses associated with persons.

| Path | Method | Role/Ownership | Description |
|------|--------|----------------|-------------|
| `/api/persons/{idPerson}/address` | POST | ID ownership | Add address to a person |
| `/api/persons/address/{idAddress}` | PUT | ID ownership | Update address information |
| `/api/persons/address/{idAddress}` | DELETE | ID ownership | Delete an address |

---

## Phones

Manage phone numbers associated with persons.

| Path | Method | Role/Ownership | Description |
|------|--------|----------------|-------------|
| `/api/persons/{idPerson}/phone` | POST | ID ownership | Add phone to a person |
| `/api/persons/phone/{idPhone}` | PUT | ID ownership | Update phone information |
| `/api/persons/phone/{idPhone}` | DELETE | ID ownership | Delete a phone |

---

## Profiles

Manage user profiles associated with persons.

| Path | Method | Role/Ownership | Description |
|------|--------|----------------|-------------|
| `/api/persons/{idPerson}/profile` | POST | ID ownership | Add profile to a person |
| `/api/persons/profile/{idProfile}` | PUT | ID ownership | Update profile information |

---

## Default Data

Manage default/reference data used by the application.

| Path | Method | Role/Ownership | Description |
|------|--------|----------------|-------------|
| `/api/default-data/page` | GET | SYSTEM | Get paginated list of default data |
| `/api/default-data/{id}` | GET | SYSTEM | Get default data by ID |
| `/api/default-data/page/category/{category}` | GET | SYSTEM | Get default data by category (paginated) |
| `/api/default-data` | POST | SYSTEM | Create new default data |
| `/api/default-data/{id}` | PUT | SYSTEM | Update default data |
| `/api/default-data/{id}` | DELETE | SYSTEM | Delete default data |

---

## JWKS

Public endpoint for JSON Web Key Set used in token validation.

| Path | Method | Role/Ownership | Description |
|------|--------|----------------|-------------|
| `/.well-known/jwks. json` | GET | None (public) | Get JSON Web Key Set for token validation |

---

## Authorization Notes

- **None (public)**: No authentication required
- **ADMIN**:  Requires ADMIN role
- **SYSTEM**: Requires SYSTEM role
- **ID ownership**: User must own the resource or have appropriate permissions verified through SecurityService

## Common Parameters

Most paginated endpoints support the following query parameters:
- `page`: Page number (default: 0)
- `size`: Page size (default: 10)