# User Management Endpoints

This page documents all endpoints related to user management in the UserService API.

## Base URL
```
/api/users
```

## Endpoints

### 1. Get Users Page (Paginated)

**Endpoint:** `GET /api/users/page`

**Authorization:** `@PreAuthorize("hasRole('ADMIN')")`

**Description:** Retrieves a paginated list of all users. 

**Query Parameters:**
- `page` (optional, default: "0") - Page number
- `size` (optional, default: "10") - Page size

**Response:** `200 OK`
```json
{
  "data": {
    "content": [... ],
    "page": 0,
    "size": 10,
    "totalElements": 100,
    "totalPages": 10
  }
}
```

**JSON View:** `User.UserList`

---

### 2. Get User by ID

**Endpoint:** `GET /api/users/{id}`

**Authorization:** `@PreAuthorize("@securityService.canAccessIdUser(authentication, #id)")`

**Description:** Retrieves a specific user by their UUID.

**Path Parameters:**
- `id` (UUID) - User ID

**Response:** `200 OK`
```json
{
  "data": {
    "id": "uuid",
    "username": "john.doe",
    "person": {... },
    ... 
  }
}
```

**Error Response:** `404 Not Found` - User not found

**JSON View:** `User.UserDetail`

---

### 3. Get User Application Details

**Endpoint:** `GET /api/users/{idUser}/{idApplication}`

**Authorization:** `@PreAuthorize("@securityService.canAccessIdUser(authentication, #idUser)")`

**Description:** Retrieves all application roles for a specific user and application.

**Path Parameters:**
- `idUser` (UUID) - User ID
- `idApplication` (UUID) - Application ID

**Response:** `200 OK`
```json
{
  "data": [...]
}
```

**JSON View:** `User.UserDetail`

---

### 4. Get User by Username

**Endpoint:** `GET /api/users/username/{username}`

**Authorization:** `@PreAuthorize("hasRole('ADMIN')")`

**Description:** Retrieves a user by their username.

**Path Parameters:**
- `username` (String) - Username

**Response:** `200 OK`
```json
{
  "data": {
    "id": "uuid",
    "username": "john.doe",
    ... 
  }
}
```

**Error Response:** `404 Not Found` - User not found

**JSON View:** `User.UserDetail`

---

### 5. Update User

**Endpoint:** `PUT /api/users/{id}`

**Authorization:** `@PreAuthorize("hasRole('ADMIN')")`

**Description:** Updates an existing user's information.

**Path Parameters:**
- `id` (UUID) - User ID

**Request Body:** `UserUpdateRequest`
```json
{
  "email": "newemail@example.com",
  "isActive": true,
  ... 
}
```

**Response:** `200 OK`
```json
{
  "data": {
    "id": "uuid",
    "username": "john. doe",
    ... 
  }
}
```

**JSON View:** `User.UserDetail`

---

### 6. Delete User

**Endpoint:** `DELETE /api/users/{id}`

**Authorization:** `@PreAuthorize("hasRole('ADMIN')")`

**Description:** Deletes a user by their UUID.

**Path Parameters:**
- `id` (UUID) - User ID

**Response:** `204 No Content`

**Error Response:** `404 Not Found` - User not found

---

### 7. Reset Password

**Endpoint:** `POST /api/users/{id}/reset-password`

**Authorization:** `@PreAuthorize("@securityService.canAccessIdUser(authentication, #id)")`

**Description:** Allows a user to reset their own password.

**Path Parameters:**
- `id` (UUID) - User ID

**Request Body:** `ChangePasswordRequest`
```json
{
  "newPassword":  "NewSecurePassword123!"
}
```

**Response:** `204 No Content`

**Validation:**
- Request body must be valid according to `ChangePasswordRequest` validation rules

---

### 8. Reset User (Admin)

**Endpoint:** `PUT /api/users/reset`

**Authorization:** `@PreAuthorize("hasRole('ADMIN')")`

**Description:** Allows an administrator to reset a user's account (typically resets password or reactivates account).

**Request Body:** `ResetUserRequest`
```json
{
  "username":  "john.doe"
}
```

**Response:** `204 No Content`

**Validation:**
- Request body must be valid according to `ResetUserRequest` validation rules
- Authenticated user must have ADMIN role

---

## Models

### UserUpdateRequest
Fields vary based on implementation, typically includes:
- `email` (String, optional)
- `isActive` (Boolean, optional)
- Other user-specific fields

### ChangePasswordRequest
- `newPassword` (String, required) - New password for the user

### ResetUserRequest
- `username` (String, required) - Username of the user to reset

---

## Security Notes

- Most endpoints require authentication
- Admin-only endpoints:  `GET /page`, `GET /username/{username}`, `PUT /{id}`, `DELETE /{id}`, `PUT /reset`
- User-specific access controlled by `@securityService` methods for personal data access
- Password reset endpoints have different authorization levels (self-service vs admin)

---

## Related Endpoints

- [Authentication Endpoints](./Auth-Endpoints) - For login and token management
- [Person Management Endpoints](./Person-Management-Endpoints) - For person-related operations
```